# Module 2 — Serveurs haute performance

> Un serveur Go s'écrit avec une goroutine par connexion et des lectures bloquantes. C'est le code le plus
> simple qui soit, et il tient pourtant des dizaines de milliers de connexions avec une poignée de fils
> système. Ce module ouvre le capot : ce que fait le *runtime* sous un `conn.Read`, ce que coûte une
> connexion, comment éviter de copier les données dans l'espace utilisateur, et comment tenir un **budget
> d'allocation** sur le chemin chaud, en sachant ce que `net/http` dépense déjà de son côté.

## Objectifs

- Expliquer comment le *runtime* multiplexe des milliers de goroutines bloquées en E/S sur quelques fils
  (le *netpoller*).
- Mesurer le coût d'une connexion, en mémoire et en fils.
- Exploiter les copies sans passage par l'espace utilisateur (`sendfile`) que `io.Copy` sait déclencher, et
  savoir ce qui les empêche.
- Fixer un budget d'allocation par requête et le faire respecter par un test.
- Situer le gain d'une optimisation du handler dans le coût total du serveur.

## Explication

### Une goroutine par connexion, et le *netpoller*

```go
for {
	c, _ := ln.Accept()
	go handle(c) // lit avec c.Read, bloque, répond, recommence
}
```

Sous Linux, un descripteur réseau ouvert par Go est en mode **non bloquant**, et enregistré auprès d'`epoll`
(`kqueue` sous BSD et macOS, des ports de complétion sous Windows). Quand une goroutine appelle `c.Read` et
qu'il n'y a rien à lire :

1. l'appel système répond « rien pour l'instant » (`EAGAIN`) ;
2. le *runtime* **gare** la goroutine, sans bloquer le fil système qui l'exécutait ;
3. ce fil exécute d'autres goroutines ;
4. quand `epoll` signale que le descripteur est prêt, la goroutine redevient exécutable et reprend son `Read`.

C'est le **netpoller**. Le code garde l'apparence d'une lecture bloquante, et le *runtime* fait la boucle
d'événements.

Mesuré dans l'exemple :

| | Avant | Après 10 000 connexions ouvertes et inactives |
|---|---|---|
| goroutines | 2 | 10 002 |
| fils système | 8 | **11** |
| mémoire du *runtime* | 8 Mio | 113 Mio |

Le nombre de fils ne suit pas le nombre de connexions : il reste lié à `GOMAXPROCS` (8 ici), plus quelques
fils de service. Une connexion coûte environ **11 Kio**, client et serveur réunis puisque les deux sont dans le
même processus :
- environ 4 Kio de pile pour la goroutine serveur (2 Kio au départ, doublés par la profondeur de
  `ReadString`) ;
- un tampon `bufio` de 4 Kio ;
- les structures de connexion des deux côtés.

Un aller-retour sur chacune des 10 000 connexions prend 276 ms, sans qu'un fil de plus soit créé.

Conséquence : **une bibliothèque de boucle d'événements n'est presque jamais nécessaire en Go**. Le modèle
goroutine-par-connexion passe à des dizaines de milliers de connexions. Au-delà de quelques centaines de
milliers, le coût mémoire par connexion devient le sujet. On réduit alors les tampons par connexion (un
tampon prêté seulement pendant la lecture, au lieu d'un `bufio` permanent), et on vérifie les limites du
système (`ulimit -n`, ports éphémères).

Les appels système qui **ne** passent **pas** par le netpoller (lecture de fichiers ordinaires, certains
appels bloquants, cgo) bloquent bien leur fil. Le *runtime* en crée alors un autre pour continuer à exécuter
les goroutines. Un service qui lit beaucoup de fichiers sur un disque lent peut ainsi voir son nombre de fils
grimper.

La même observation en petit et sans réseau : 1 000 goroutines bloquées en lecture sur des connexions, avec seulement deux processeurs logiques. L'état `IO wait` est celui d'une goroutine garée par le *netpoller*. Le programme répond ensuite sur une connexion, ce qui n'en réveille qu'une.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"net"
	"os"
	"runtime"
	"strconv"
	"strings"
	"time"
)

func threads() int {
	b, _ := os.ReadFile("/proc/self/status") // Linux
	for l := range strings.Lines(string(b)) {
		if v, ok := strings.CutPrefix(l, "Threads:"); ok {
			n, _ := strconv.Atoi(strings.TrimSpace(v))
			return n
		}
	}
	return 0
}

func waiting() int { // combien de goroutines sont garées en attente d'E/S ?
	buf := make([]byte, 4<<20)
	return strings.Count(string(buf[:runtime.Stack(buf, true)]), "[IO wait")
}

func main() {
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		fmt.Println(err)
		return
	}
	awake := make(chan byte, 1000)
	go func() {
		for {
			c, err := ln.Accept()
			if err != nil {
				return
			}
			go func() {
				var b [1]byte
				if _, err := io.ReadFull(c, b[:]); err == nil { // semble bloquant ; le fil, lui, est rendu
					awake <- b[0]
				}
			}()
		}
	}()
	var conns []net.Conn
	for range 1000 {
		c, err := net.Dial("tcp", ln.Addr().String())
		if err != nil {
			fmt.Println(err)
			return
		}
		conns = append(conns, c)
	}
	time.Sleep(100 * time.Millisecond)
	fmt.Println("goroutines en attente d'E/S :", waiting()) // 1 000 lectures, et Accept
	fmt.Println("moins de 20 fils système    :", threads() < 20)
	conns[500].Write([]byte("x"))
	fmt.Printf("réveillée : %c ; encore en attente : %d\n", <-awake, waiting())
}
```

Sortie :

```
goroutines en attente d'E/S : 1001
moins de 20 fils système    : true
réveillée : x ; encore en attente : 1000
```

### Ne pas copier : `io.Copy` et `sendfile`

`io.Copy(dst, src)` cherche d'abord si `src` implémente `io.WriterTo`, ou `dst` `io.ReaderFrom`. Un
`*net.TCPConn` implémente `ReadFrom`. Quand `src` est un `*os.File`, il utilise sous Linux l'appel système
**`sendfile`** : le noyau envoie les pages du fichier vers la socket **sans les recopier** dans la mémoire du
processus. Mesuré dans l'exemple (512 Mio vers une connexion locale, trois exécutions) :

| | Débit | Processeur (envoi et réception, même processus) | Appels système d'envoi |
|---|---|---|---|
| `io.Copy(conn, fichier)` | 2 144 à 2 274 Mio/s | 411 à 455 ms | 1 147 `sendfile` |
| copie par tampon de 32 Kio | 1 269 à 1 352 Mio/s | 574 à 609 ms | environ 16 700 `write` (plus autant de `read` du fichier) |

`sendfile` est **1,7 fois plus rapide**, et moins coûteux en processeur. Ce qui l'empêche :

- **envelopper** la connexion ou le fichier dans un type qui cache leur type concret : un `io.Writer` qui
  compte les octets, un middleware qui enveloppe le `ResponseWriter` sans exposer `ReadFrom`. L'exemple le
  fait exprès avec `struct{ io.Writer }{c}` ;
- **TLS** : les données doivent être chiffrées dans le processus, il n'y a plus de copie directe possible
  (sauf avec le chiffrement par le noyau, hors du périmètre de ce cours) ;
- **la compression** à la volée.

`http.ServeContent` et `http.ServeFile` utilisent `io.CopyN`, donc `io.Copy`. Un fichier statique servi en
HTTP/1 clair bénéficie ainsi de `sendfile`, à condition qu'aucun middleware ne cache le `ResponseWriter`. Un
middleware qui enveloppe le `ResponseWriter` (N7 L3) doit pour cela exposer lui-même `ReadFrom`, en le
déléguant au `ResponseWriter` d'origine. La méthode `Unwrap()` ne suffit **pas** : seul
`http.ResponseController` la suit (vidage, prise de contrôle de la connexion, délais), `io.Copy` l'ignore.

Quelle méthode `io.Copy` choisit-il ? Trois types qui notent ce qu'on leur appelle le montrent, y compris l'enveloppe qui cache tout. Le programme vérifie aussi que `*net.TCPConn` et `*os.File` portent bien les méthodes citées.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"net"
	"os"
	"strings"
)

type plain struct{ writes int }

func (p *plain) Write(b []byte) (int, error) { p.writes++; return len(b), nil }

type smart struct { // comme *net.TCPConn : sait recevoir directement d'une source
	plain
	readFrom int
}

func (s *smart) ReadFrom(r io.Reader) (int64, error) {
	s.readFrom++
	n, err := io.Copy(io.Discard, r) // un vrai ReadFrom appellerait sendfile ici
	return n, err
}

// source cache WriteTo, que strings.Reader possède.
func source(n int) io.Reader { return struct{ io.Reader }{strings.NewReader(strings.Repeat("x", n))} }

func main() {
	const n = 100 << 10
	p := &plain{}
	io.Copy(p, source(n))
	fmt.Println("ni ReadFrom ni WriteTo :", p.writes, "Write (tampon de 32 Kio)")

	s := &smart{}
	io.Copy(s, source(n))
	fmt.Println("ReadFrom présent       :", s.readFrom, "ReadFrom,", s.writes, "Write")

	s = &smart{}
	io.Copy(struct{ io.Writer }{s}, source(n))
	fmt.Println("le même, enveloppé     :", s.readFrom, "ReadFrom,", s.writes, "Write")

	p = &plain{}
	io.Copy(p, strings.NewReader(strings.Repeat("x", n)))
	fmt.Println("WriteTo sur la source  :", p.writes, "Write, sans tampon intermédiaire")

	_, conn := any((*net.TCPConn)(nil)).(io.ReaderFrom)
	_, file := any((*os.File)(nil)).(io.WriterTo)
	fmt.Println("*net.TCPConn a ReadFrom :", conn, "; *os.File a WriteTo :", file)
}
```

Sortie :

```
ni ReadFrom ni WriteTo : 4 Write (tampon de 32 Kio)
ReadFrom présent       : 1 ReadFrom, 0 Write
le même, enveloppé     : 0 ReadFrom, 4 Write
WriteTo sur la source  : 1 Write, sans tampon intermédiaire
*net.TCPConn a ReadFrom : true ; *os.File a WriteTo : true
```

### Le budget d'allocation

Un **budget d'allocation** est un nombre maximal d'allocations par requête sur le chemin chaud, vérifié par un
test. Le test échoue si une modification fait dépasser le budget, même si elle ne change rien aux réponses.
`testing.AllocsPerRun` mesure les allocations d'une fonction, en moyenne sur N exécutions. Ces tests se lancent
**sans** `-race` : le détecteur de courses ajoute ses propres allocations (`Naive` passe de 3 à 4) et vide une
partie des `sync.Pool`.

L'exemple compare trois versions du même handler, qui renvoient la **même** réponse octet pour octet (un test
le vérifie) :

| Handler | Allocations du handler | Temps du handler |
|---|---|---|
| `Naive` : `json.NewEncoder(w).Encode(b)` | 3 | 601 ns |
| `Pooled` : encodage à la main dans un tampon réutilisé | 3 | 400 ns |
| `Fast` : JSON encodé **une fois**, à l'écriture du livre | **0** | 49 ns |

Le test de budget a fait son travail **dès la première écriture** : `Pooled` avait été écrit avec un budget de
1 allocation, et le test a échoué (« 3 allocations, budget 1 »). Le `json.Marshal` qui échappe le titre alloue,
lui. Le budget est maintenant fixé à la valeur mesurée, 3, et l'exercice E2 demande de le ramener à 0.

Encoder à l'**écriture** plutôt qu'à la lecture est la meilleure optimisation des trois. Elle vaut pour une
donnée beaucoup plus lue qu'écrite, et elle ne demande aucune astuce, seulement de déplacer le travail.

Où se cachent les allocations d'une petite fonction, et le budget qui les compte. Chaque ligne change une seule chose. Le dernier cas montre la règle « encoder à l'écriture ».

#### Programme complet

```go
package main

import (
	"fmt"
	"strconv"
	"testing"
)

type Book struct {
	ID    int64
	Title string
}

var (
	b    = Book{ID: 1234, Title: "Le Petit Prince"}
	buf  = make([]byte, 0, 128)
	done = append(strconv.AppendInt(nil, b.ID, 10), " Le Petit Prince"...) // encodé une fois
	sink []byte
)

func main() {
	for _, tc := range []struct {
		name   string
		f      func()
		budget float64
	}{
		{"Sprintf puis []byte", func() { sink = []byte(fmt.Sprintf("%d %s", b.ID, b.Title)) }, 4},
		{"Appendf, nouveau tampon", func() { sink = fmt.Appendf(nil, "%d %s", b.ID, b.Title) }, 3},
		{"AppendInt, tampon réutilisé", func() {
			buf = strconv.AppendInt(buf[:0], b.ID, 10)
			buf = append(append(buf, ' '), b.Title...)
			sink = buf
		}, 0},
		{"déjà encodé", func() { sink = done }, 0},
		{"régression", func() { sink = []byte(string(done)) }, 0}, // une ligne anodine, un budget dépassé
	} {
		got := testing.AllocsPerRun(1000, tc.f)
		verdict := "ok"
		if got > tc.budget {
			verdict = "BUDGET DÉPASSÉ"
		}
		fmt.Printf("%-29s %v allocation(s), budget %v : %s\n", tc.name, got, tc.budget, verdict)
	}
}
```

Sortie :

```
Sprintf puis []byte           4 allocation(s), budget 4 : ok
Appendf, nouveau tampon       3 allocation(s), budget 3 : ok
AppendInt, tampon réutilisé   0 allocation(s), budget 0 : ok
déjà encodé                   0 allocation(s), budget 0 : ok
régression                    1 allocation(s), budget 0 : BUDGET DÉPASSÉ
```

### Le handler n'est pas tout le serveur

Mesuré côté **serveur**, avec un client dans un autre processus, sur 20 000 requêtes en connexion
persistante :

| Handler | Allocations du processus serveur par requête |
|---|---|
| `Naive` | 22,4 |
| `Pooled` | 22,5 |
| `Fast` | 19,3 |

`net/http` lui-même alloue **environ 19 fois par requête** : la requête, ses en-têtes, le contexte, le
`ResponseWriter`… Passer le handler de 3 à 0 allocations retire 14 % des allocations du serveur, pas 100 %.
C'est la loi d'Amdahl (N11 L8). Avant de supprimer les dernières allocations d'un handler, on mesure ce que
le reste coûte.

Si `net/http` lui-même devient le poste principal du profil, les leviers sont ailleurs :
- des connexions persistantes (éviter la poignée de main TCP et TLS à chaque requête) ;
- des réponses en lot plutôt qu'une requête par élément ;
- HTTP/2, qui multiplexe les requêtes ;
- dans des cas extrêmes, un protocole binaire sur TCP brut (N7 L10).

La loi d'Amdahl appliquée aux nombres de la section. La seconde partie calcule ce que rapporterait, en temps, un handler rendu gratuit, selon la part qu'il représente.

#### Programme complet

```go
package main

import "fmt"

// gain : le facteur obtenu sur le tout quand une part est accélérée d'un facteur k.
func gain(part, k float64) float64 { return 1 / (1 - part + part/k) }

func main() {
	const naive, fast = 22.4, 19.3 // allocations du serveur par requête, mesurées dans l'exemple
	fmt.Printf("handler à 0 allocation : %.0f %% des allocations du serveur en moins\n", 100*(naive-fast)/naive)

	fmt.Println("part du handler   10 fois plus rapide   gratuit")
	for _, part := range []float64{.01, .10, .50, .90} {
		fmt.Printf("%12.0f %%   %17.2fx   %6.2fx\n", part*100, gain(part, 10), gain(part, 1e12))
	}
}
```

Sortie :

```
handler à 0 allocation : 14 % des allocations du serveur en moins
part du handler   10 fois plus rapide   gratuit
           1 %                1.01x     1.01x
          10 %                1.10x     1.11x
          50 %                1.82x     2.00x
          90 %                5.26x    10.00x
```

### Le reste de la liste

- **Pas de goroutine ni de minuterie par requête** sans nécessité. `time.AfterFunc` par requête crée une
  minuterie ; un `context.WithTimeout` aussi. On les annule (`defer cancel()`) pour les libérer tout de suite.
- **Des tampons réutilisés** pour les gros objets temporaires (`sync.Pool`, N11 L8), des tailles bornées.
- **`GOMEMLIMIT`** près de la mémoire allouée au conteneur, et `GOGC` ajusté si le GC domine le profil
  (N11 L3).
- **Limiter la concurrence** (N6 L11) plutôt que d'accepter un nombre illimité de requêtes en cours : la
  latence d'un serveur saturé explose (N11 L7).
- **Les délais du serveur** (N7 L9) : une connexion lente ne doit pas garder une goroutine et un tampon
  indéfiniment.

Deux points de la liste mesurés : ce qu'une minuterie par requête alloue, et l'effet d'une concurrence bornée. Quand tout le monde entre, chaque requête est ralentie par les autres ; quand on borne, les requêtes de trop sont refusées tout de suite.

#### Programme complet

```go
package main

import (
	"context"
	"fmt"
	"runtime"
	"sync"
	"sync/atomic"
	"testing"
	"time"
)

func main() {
	ctx := context.Background()
	fmt.Println("WithTimeout + cancel :", testing.AllocsPerRun(1000, func() {
		_, cancel := context.WithTimeout(ctx, time.Minute)
		cancel() // libère la minuterie tout de suite, au lieu d'attendre une minute
	}) > 0)

	slots := make(chan struct{}, runtime.GOMAXPROCS(0))
	var inside, peak, served, refused atomic.Int64
	handle := func() {
		select {
		case slots <- struct{}{}:
			defer func() { <-slots }()
		default:
			refused.Add(1) // 503 et Retry-After, dans un vrai serveur
			return
		}
		n := inside.Add(1)
		for p := peak.Load(); n > p && !peak.CompareAndSwap(p, n); p = peak.Load() {
		}
		time.Sleep(20 * time.Millisecond)
		inside.Add(-1)
		served.Add(1)
	}
	var wg sync.WaitGroup
	for range 500 {
		wg.Go(handle)
	}
	wg.Wait()
	fmt.Println("au plus GOMAXPROCS en cours :", peak.Load() <= int64(runtime.GOMAXPROCS(0)))
	fmt.Println("servies + refusées          :", served.Load()+refused.Load())
	fmt.Println("certaines refusées          :", refused.Load() > 0)
}
```

Sortie :

```
WithTimeout + cancel : true
au plus GOMAXPROCS en cours : true
servies + refusées          : 500
certaines refusées          : true
```

## Exemple

Trois programmes et un paquet. `conns` ouvre 10 000 connexions, `sendfile` compare les deux façons d'envoyer
un fichier, et le paquet `netx` contient les trois handlers et leur budget. `server` et `client` mesurent
les allocations du serveur réel.

```go.mod
// Fichier : go.mod
module example.com/hp

go 1.27
```

```go
// Fichier : cmd/conns/main.go
// Commande conns : 10 000 connexions TCP ouvertes et inactives, une goroutine chacune côté serveur.
// Que coûte une connexion ? Combien de fils système le runtime utilise-t-il ?
package main

import (
	"bufio"
	"fmt"
	"log"
	"net"
	"os"
	"runtime"
	"runtime/metrics"
	"strings"
	"sync"
	"time"
)

func threads() string {
	b, _ := os.ReadFile("/proc/self/status")
	for l := range strings.Lines(string(b)) {
		if strings.HasPrefix(l, "Threads:") {
			return strings.TrimSpace(strings.TrimPrefix(l, "Threads:"))
		}
	}
	return "?"
}

func mem() (total, stacks uint64) {
	s := []metrics.Sample{{Name: "/memory/classes/total:bytes"}, {Name: "/memory/classes/heap/stacks:bytes"}}
	metrics.Read(s)
	return s[0].Value.Uint64(), s[1].Value.Uint64()
}

func main() {
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		log.Fatal(err)
	}
	var accepted sync.WaitGroup
	const n = 10_000
	accepted.Add(n)
	go func() {
		for {
			c, err := ln.Accept()
			if err != nil {
				return
			}
			accepted.Done()
			go func() { // une goroutine par connexion, en lecture bloquante : le style idiomatique
				r := bufio.NewReaderSize(c, 4096)
				for {
					line, err := r.ReadString('\n')
					if err != nil {
						c.Close()
						return
					}
					c.Write([]byte(line))
				}
			}()
		}
	}()
	runtime.GC()
	t0, s0 := mem()
	fmt.Printf("avant : goroutines %d, fils %s, mémoire du runtime %d Mio\n", runtime.NumGoroutine(), threads(), t0>>20)
	conns := make([]net.Conn, 0, n)
	start := time.Now()
	for range n {
		c, err := net.Dial("tcp", ln.Addr().String())
		if err != nil {
			log.Fatal(err)
		}
		conns = append(conns, c)
	}
	accepted.Wait()
	time.Sleep(200 * time.Millisecond) // chaque goroutine serveur est entrée dans son Read
	runtime.GC()
	t1, s1 := mem()
	fmt.Printf("après %d connexions (%v) : goroutines %d, fils %s, mémoire %d Mio\n",
		n, time.Since(start).Round(time.Millisecond), runtime.NumGoroutine(), threads(), t1>>20)
	fmt.Printf("par connexion (client + serveur dans ce processus) : %.1f Kio, dont piles %.1f Kio\n",
		float64(t1-t0)/n/1024, float64(s1-s0)/n/1024)
	// Une requête sur chacune : elles sont servies par le netpoller, sans un fil par connexion.
	start = time.Now()
	buf := make([]byte, 64)
	for _, c := range conns {
		c.Write([]byte("ping\n"))
		c.Read(buf)
	}
	fmt.Printf("un aller-retour sur chacune : %v ; fils ensuite : %s\n", time.Since(start).Round(time.Millisecond), threads())
}
```

```go
// Fichier : cmd/sendfile/main.go
// Commande sendfile : envoyer un fichier de 512 Mio sur une connexion TCP locale, avec io.Copy
// (qui délègue au noyau : sendfile) ou par une copie dans un tampon de l'espace utilisateur.
package main

import (
	"fmt"
	"io"
	"log"
	"net"
	"os"
	"path/filepath"
	"syscall"
	"time"
)

const size = 512 << 20

func cpu() time.Duration {
	var ru syscall.Rusage
	syscall.Getrusage(syscall.RUSAGE_SELF, &ru)
	return time.Duration(ru.Utime.Nano() + ru.Stime.Nano())
}

func main() {
	dir, _ := os.MkdirTemp("", "sendfile")
	defer os.RemoveAll(dir)
	path := filepath.Join(dir, "gros.bin")
	f, _ := os.Create(path)
	f.Truncate(size) // un fichier creux : les pages viennent du cache, la mesure porte sur la copie
	f.Close()

	mode := os.Args[1]
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		log.Fatal(err)
	}
	done := make(chan int64)
	go func() { // le client : lit et jette
		c, err := net.Dial("tcp", ln.Addr().String())
		if err != nil {
			log.Fatal(err)
		}
		n, _ := io.Copy(io.Discard, c)
		done <- n
	}()
	c, _ := ln.Accept()
	src, _ := os.Open(path)
	c0, t0 := cpu(), time.Now()
	var n int64
	switch mode {
	case "io.Copy":
		n, err = io.Copy(c, src) // *net.TCPConn implémente ReaderFrom : sendfile sous Linux
	case "tampon":
		// Cacher les types concrets empêche io.Copy de trouver ReaderFrom/WriterTo : copie par tampon.
		n, err = io.Copy(struct{ io.Writer }{c}, struct{ io.Reader }{src})
	}
	if err != nil {
		log.Fatal(err)
	}
	c.Close()
	<-done
	el, used := time.Since(t0), cpu()-c0
	fmt.Printf("%-8s %d Mio en %v (%.0f Mio/s), processeur %v\n", mode, n>>20, el.Round(time.Millisecond),
		float64(n>>20)/el.Seconds(), used.Round(time.Millisecond))
}
```

```go
// Fichier : netx/books.go
// Package netx : un handler au chemin chaud, et son budget d'allocation.
package netx

import (
	"encoding/json"
	"net/http"
	"strconv"
	"sync"
)

type Book struct {
	ID    int64  `json:"id"`
	Title string `json:"title"`
	Price int64  `json:"price"` // centimes
}

// Store garde les livres, et, pour le chemin chaud, leur représentation JSON déjà encodée.
type Store struct {
	books   map[int64]Book
	encoded map[int64][]byte
}

func NewStore(books []Book) *Store {
	s := &Store{books: map[int64]Book{}, encoded: map[int64][]byte{}}
	for _, b := range books {
		s.books[b.ID] = b
		j, _ := json.Marshal(b) // encodé une fois, à l'écriture, avec le vrai encodeur JSON
		s.encoded[b.ID] = append(j, '\n')
	}
	return s
}

// Naive : le handler qu'on écrit d'abord.
func (s *Store) Naive(w http.ResponseWriter, r *http.Request) {
	id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
	if err != nil {
		http.Error(w, "identifiant invalide", http.StatusBadRequest)
		return
	}
	b, ok := s.books[id]
	if !ok {
		http.NotFound(w, r)
		return
	}
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(b)
}

var contentType = []string{"application/json"} // une slice partagée, jamais modifiée

// Fast : même réponse, octet pour octet, sans encodage à chaque requête.
func (s *Store) Fast(w http.ResponseWriter, r *http.Request) {
	id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
	if err != nil {
		http.Error(w, "identifiant invalide", http.StatusBadRequest)
		return
	}
	j, ok := s.encoded[id]
	if !ok {
		http.NotFound(w, r)
		return
	}
	w.Header()["Content-Type"] = contentType // évite la normalisation et l'allocation de Set
	w.Write(j)
}

// Pooled : encoder à chaque requête (si la réponse change), mais dans un tampon réutilisé.
var bufPool = sync.Pool{New: func() any { b := make([]byte, 0, 256); return &b }}

func (s *Store) Pooled(w http.ResponseWriter, r *http.Request) {
	id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
	if err != nil {
		http.Error(w, "identifiant invalide", http.StatusBadRequest)
		return
	}
	b, ok := s.books[id]
	if !ok {
		http.NotFound(w, r)
		return
	}
	bp := bufPool.Get().(*[]byte)
	out := append((*bp)[:0], `{"id":`...)
	out = strconv.AppendInt(out, b.ID, 10)
	out = append(out, `,"title":`...)
	out = appendJSONString(out, b.Title)
	out = append(out, `,"price":`...)
	out = strconv.AppendInt(out, b.Price, 10)
	out = append(out, "}\n"...)
	w.Header()["Content-Type"] = contentType
	w.Write(out)
	*bp = out
	bufPool.Put(bp)
}

// appendJSONString encode une chaîne comme encoding/json (échappement de <, >, & compris).
func appendJSONString(dst []byte, s string) []byte {
	j, _ := json.Marshal(s) // simple et sûr ; voir l'exercice E2 pour l'écrire sans allocation
	return append(dst, j...)
}
```

```go
// Fichier : netx/books_test.go
package netx

import (
	"net/http"
	"net/http/httptest"
	"testing"
)

// discard : un ResponseWriter minimal, pour mesurer le HANDLER seul (httptest.NewRecorder alloue lui-même).
type discard struct{ h http.Header }

func (d *discard) Header() http.Header         { return d.h }
func (d *discard) Write(p []byte) (int, error) { return len(p), nil }
func (d *discard) WriteHeader(int)             {}

func store() *Store {
	return NewStore([]Book{{1, "Le Petit Prince", 899}, {2, "Ça & <là>", 1250}})
}

func request() *http.Request {
	r := httptest.NewRequest("GET", "/books/2", nil)
	r.SetPathValue("id", "2")
	return r
}

func TestSameBytes(t *testing.T) {
	s := store()
	var outs []string
	for _, h := range []http.HandlerFunc{s.Naive, s.Fast, s.Pooled} {
		rec := httptest.NewRecorder()
		h(rec, request())
		outs = append(outs, rec.Body.String()+rec.Header().Get("Content-Type"))
	}
	if outs[0] != outs[1] || outs[0] != outs[2] {
		t.Fatalf("réponses différentes :\n%q", outs)
	}
	t.Logf("%q", outs[0])
}

// Le budget : un test qui échoue si le chemin chaud se met à allouer.
func TestAllocationBudget(t *testing.T) {
	s := store()
	r := request()
	w := &discard{h: http.Header{}}
	for _, tc := range []struct {
		name   string
		h      http.HandlerFunc
		budget float64
	}{{"Naive", s.Naive, 3}, {"Fast", s.Fast, 0}, {"Pooled", s.Pooled, 3}} {
		got := testing.AllocsPerRun(1000, func() { tc.h(w, r) })
		t.Logf("%-7s %v allocation(s) par requête (budget %v)", tc.name, got, tc.budget)
		if got > tc.budget {
			t.Errorf("%s : %v allocations, budget %v", tc.name, got, tc.budget)
		}
	}
}

func BenchmarkHandlers(b *testing.B) {
	s := store()
	r := request()
	for _, tc := range []struct {
		name string
		h    http.HandlerFunc
	}{{"Naive", s.Naive}, {"Fast", s.Fast}, {"Pooled", s.Pooled}} {
		b.Run(tc.name, func(b *testing.B) {
			w := &discard{h: http.Header{}}
			for b.Loop() {
				tc.h(w, r)
			}
		})
	}
}
```

```go
// Fichier : cmd/server/main.go
// Commande server : sert /books/{id} avec un handler donné, et rapporte les allocations du
// PROCESSUS SERVEUR par requête (net/http compris), mesurées par runtime/metrics.
package main

import (
	"fmt"
	"log"
	"net"
	"net/http"
	"os"
	"runtime/metrics"
	"sync/atomic"

	"example.com/hp/netx"
)

func mallocs() uint64 {
	s := []metrics.Sample{{Name: "/gc/heap/allocs:objects"}}
	metrics.Read(s)
	return s[0].Value.Uint64()
}

func main() {
	s := netx.NewStore([]netx.Book{{ID: 1, Title: "Le Petit Prince", Price: 899}, {ID: 2, Title: "Ça & <là>", Price: 1250}})
	h := map[string]http.HandlerFunc{"naive": s.Naive, "fast": s.Fast, "pooled": s.Pooled}[os.Args[1]]
	var n atomic.Int64
	var start uint64
	mux := http.NewServeMux()
	mux.HandleFunc("GET /books/{id}", func(w http.ResponseWriter, r *http.Request) {
		if n.Add(1) == 1000 { // après l'échauffement
			start = mallocs()
		}
		h(w, r)
	})
	mux.HandleFunc("GET /report", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "%.1f", float64(mallocs()-start)/float64(n.Load()-1000))
	})
	ln, err := net.Listen("tcp", "127.0.0.1:18321")
	if err != nil {
		log.Fatal(err)
	}
	http.Serve(ln, mux)
}
```

```go
// Fichier : cmd/client/main.go
// Commande client : 21 000 requêtes en connexion persistante, puis lit le rapport du serveur.
package main

import (
	"fmt"
	"io"
	"log"
	"net/http"
)

func main() {
	for range 21_000 {
		resp, err := http.Get("http://127.0.0.1:18321/books/2")
		if err != nil {
			log.Fatal(err)
		}
		io.Copy(io.Discard, resp.Body)
		resp.Body.Close()
	}
	resp, err := http.Get("http://127.0.0.1:18321/report")
	if err != nil {
		log.Fatal(err)
	}
	b, _ := io.ReadAll(resp.Body)
	fmt.Println(string(b))
}
```

```
$ go run ./cmd/conns
avant : goroutines 2, fils 8, mémoire du runtime 8 Mio
après 10000 connexions (2.403s) : goroutines 10002, fils 11, mémoire 113 Mio
par connexion (client + serveur dans ce processus) : 10.9 Kio, dont piles 4.0 Kio
un aller-retour sur chacune : 276ms ; fils ensuite : 11
$ for i in 1 2 3; do ./sendfile io.Copy; ./sendfile tampon; done
io.Copy  512 Mio en 225ms (2274 Mio/s), processeur 411ms
tampon   512 Mio en 379ms (1352 Mio/s), processeur 574ms
io.Copy  512 Mio en 239ms (2144 Mio/s), processeur 455ms
tampon   512 Mio en 397ms (1290 Mio/s), processeur 600ms
io.Copy  512 Mio en 237ms (2164 Mio/s), processeur 430ms
tampon   512 Mio en 404ms (1269 Mio/s), processeur 609ms
$ strace -f -c -e trace=sendfile,read,write,splice ./sendfile io.Copy      # extrait
 68,14    0,672572          10     65548         1 read
 31,86    0,314468         274      1147       511 sendfile
$ strace -f -c -e trace=sendfile,read,write,splice ./sendfile tampon       # extrait
 80,42    1,212559          14     81934         2 read
 19,58    0,295247          17     16685       146 write
$ go test -v ./netx/
    books_test.go:37: "{\"id\":2,\"title\":\"Ça \\u0026 \\u003clà\\u003e\",\"price\":1250}\napplication/json"
--- PASS: TestSameBytes (0.00s)
    books_test.go:51: Naive   3 allocation(s) par requête (budget 3)
    books_test.go:51: Fast    0 allocation(s) par requête (budget 0)
    books_test.go:51: Pooled  3 allocation(s) par requête (budget 3)
--- PASS: TestAllocationBudget (0.00s)
ok  	example.com/hp/netx	0.007s
$ go test -run XXX -bench Handlers -benchmem -count 5 ./netx/      # médianes
BenchmarkHandlers/Naive-8     601.0 ns/op   80 B/op   3 allocs/op
BenchmarkHandlers/Pooled-8    400.4 ns/op   64 B/op   3 allocs/op
BenchmarkHandlers/Fast-8       49.5 ns/op    0 B/op   0 allocs/op
$ ./server naive & ./client     # puis fast, puis pooled
naive   allocations du serveur par requête : 22.4
fast    allocations du serveur par requête : 19.3
pooled  allocations du serveur par requête : 22.5
```

(Les `read` de `strace` comptent aussi ceux du client, qui est dans le même processus : 65 548 dans les deux
cas. La différence est côté émetteur. Les `sendfile` en erreur, 511, sont des `EAGAIN` : la socket était
pleine, et le netpoller a garé la goroutine jusqu'à ce qu'elle se vide.)

## Explication du code

| Élément | Rôle |
|---|---|
| `/proc/self/status`, ligne `Threads:` | Le nombre de fils système du processus, lu directement au noyau. |
| `/memory/classes/heap/stacks:bytes` | La mémoire des piles de goroutines (`runtime/metrics`, N11 L3). |
| `f.Truncate(size)` | Un fichier creux de 512 Mio : pas de disque à lire, les pages viennent du cache. La mesure porte sur la copie seule. |
| `struct{ io.Writer }{c}` | Une enveloppe qui cache `*net.TCPConn` : `io.Copy` ne voit plus `ReadFrom` et copie par tampon. C'est exactement ce que fait, sans le vouloir, un middleware maladroit. |
| `syscall.Getrusage` | Le temps processeur (utilisateur et système) du processus. |
| `NewStore` encode chaque livre une fois | Le travail est fait à l'écriture ; `Fast` n'a plus qu'à écrire des octets. |
| `w.Header()["Content-Type"] = contentType` | Évite `Set`, qui normalise la clé et alloue une slice à chaque appel. Possible parce que la clé est déjà au format canonique et que la slice partagée n'est jamais modifiée. |
| `discard` | Un `ResponseWriter` qui n'alloue rien, pour mesurer le handler **seul**. `httptest.NewRecorder` alloue ses propres tampons. |
| `testing.AllocsPerRun(1000, …)` | La moyenne des allocations sur 1 000 appels : c'est le budget vérifié. |
| `/gc/heap/allocs:objects` dans `server` | Le nombre total d'objets alloués par le processus, lu avant et après la charge. |

## Erreurs fréquentes

1. **Chercher une bibliothèque de boucle d'événements** pour tenir 10 000 connexions : le *runtime* le fait
   déjà.
2. **Un tampon de 64 Kio par connexion** « pour la performance », multiplié par 100 000 connexions.
3. **Envelopper un `io.Writer`** sur le chemin d'un gros transfert, et perdre `sendfile` sans le savoir.
4. **Optimiser le handler à zéro allocation** quand le serveur en fait 19 par requête de toute façon.
5. **Pas de test de budget** : les allocations reviennent au premier changement anodin.
6. **Mesurer avec `httptest.NewRecorder`** et lui attribuer ses propres allocations.
7. **Des appels bloquants hors du netpoller** (fichiers sur un disque lent, cgo) dans chaque requête, et un
   nombre de fils qui grimpe.

L'erreur 6 : attribuer au handler les allocations du banc de mesure. Le même handler, vide, mesuré avec trois `ResponseWriter`.

#### Programme complet

```go
package main

import (
	"fmt"
	"net/http"
	"net/http/httptest"
	"testing"
)

type discard struct{ h http.Header }

func (d discard) Header() http.Header         { return d.h }
func (d discard) Write(p []byte) (int, error) { return len(p), nil }
func (d discard) WriteHeader(int)             {}

var body = []byte("ok\n")

func handler(w http.ResponseWriter, r *http.Request) { w.Write(body) } // 0 allocation

func main() {
	r := httptest.NewRequest("GET", "/", nil)
	show := func(name string, f func()) {
		fmt.Printf("%-34s %v allocation(s)\n", name, testing.AllocsPerRun(1000, f))
	}
	show("NewRecorder à chaque tour", func() { handler(httptest.NewRecorder(), r) })
	show("NewRecorder et NewRequest", func() { handler(httptest.NewRecorder(), httptest.NewRequest("GET", "/", nil)) })
	var w http.ResponseWriter = discard{http.Header{}}
	show("ResponseWriter minimal", func() { handler(w, r) }) // le handler seul
}
```

Sortie :

```
NewRecorder à chaque tour          8 allocation(s)
NewRecorder et NewRequest          17 allocation(s)
ResponseWriter minimal             0 allocation(s)
```

## Bonnes pratiques Go

- Goroutine par connexion, lectures bloquantes, délais du serveur : le modèle par défaut.
- `io.Copy` entre types concrets pour les gros transferts ; si une enveloppe est nécessaire, elle expose
  `ReadFrom` (pour `sendfile`) et `Unwrap` (pour `http.ResponseController`).
- Un test `AllocsPerRun` par chemin chaud, avec un budget égal à la mesure ; on le baisse quand on optimise.
- Déplacer le travail vers l'écriture (pré-encodage, pré-calcul) quand les données sont beaucoup plus lues
  qu'écrites.
- Mesurer les allocations **du serveur entier** avant d'optimiser le handler.

Le serveur de base, avec les pratiques de la leçon : une goroutine par connexion, un tampon de taille bornée, un délai renouvelé à chaque lecture, et une fermeture dans tous les cas. Un client muet est déconnecté.

#### Programme complet

```go
package main

import (
	"bufio"
	"errors"
	"fmt"
	"io"
	"net"
	"os"
	"time"
)

const idle = 50 * time.Millisecond // très court, pour la démonstration

func serve(c net.Conn) (reason string) {
	defer c.Close()
	r := bufio.NewReaderSize(c, 1024) // aussi la longueur maximale d'une ligne
	for {
		c.SetReadDeadline(time.Now().Add(idle)) // à renouveler avant CHAQUE lecture
		line, err := r.ReadSlice('\n')
		switch {
		case errors.Is(err, os.ErrDeadlineExceeded):
			return "inactif"
		case errors.Is(err, bufio.ErrBufferFull):
			return "ligne trop longue"
		case err != nil:
			return err.Error()
		}
		if _, err := c.Write(line); err != nil {
			return err.Error()
		}
	}
}

func main() {
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		fmt.Println(err)
		return
	}
	reasons := make(chan string)
	go func() {
		for {
			c, err := ln.Accept()
			if err != nil {
				return
			}
			go func() { reasons <- serve(c) }()
		}
	}()
	for _, tc := range []struct {
		name string
		talk func(net.Conn)
	}{
		{"poli", func(c net.Conn) {
			io.WriteString(c, "bonjour\n")
			line, _ := bufio.NewReader(c).ReadString('\n')
			fmt.Print("écho : ", line)
			c.Close()
		}},
		{"muet", func(c net.Conn) {}},
		{"bavard", func(c net.Conn) { c.Write(make([]byte, 2000)) }},
	} {
		c, err := net.Dial("tcp", ln.Addr().String())
		if err != nil {
			fmt.Println(err)
			return
		}
		tc.talk(c)
		fmt.Printf("%-7s fin : %s\n", tc.name, <-reasons)
		c.Close()
	}
}
```

Sortie :

```
écho : bonjour
poli    fin : EOF
muet    fin : inactif
bavard  fin : ligne trop longue
```

## Ce que je dois retenir

- Le netpoller gare les goroutines bloquées en E/S : 10 000 connexions, 11 fils, environ 11 Kio par
  connexion.
- `io.Copy(conn, fichier)` utilise `sendfile` : 1,7 fois plus rapide ; une enveloppe ou TLS l'empêche.
- Un budget d'allocation est un test, et il a attrapé une erreur dès sa première exécution.
- Encoder à l'écriture : 0 allocation et 49 ns, contre 3 allocations et 601 ns.
- `net/http` fait environ 19 allocations par requête : le handler n'est qu'une partie du coût.

---

➡️ [Exercices](exercices.md)
