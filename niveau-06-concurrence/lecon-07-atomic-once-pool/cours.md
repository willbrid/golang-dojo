# Leçon 7 — `atomic`, `Once`, `Pool`

> Trois outils pour trois besoins précis, tous plus spécialisés qu'un `Mutex` : un **compteur**
> ou un **pointeur** partagé sans verrou (`sync/atomic`), une initialisation **unique** et
> paresseuse (`sync.Once`, `OnceValue`), et la **réutilisation** d'objets temporaires pour
> soulager le ramasse-miettes (`sync.Pool`). Chacun est simple à utiliser, et chacun a une façon
> précise d'être mal utilisé.

## Objectifs

1. Utiliser les types atomiques (`atomic.Int64`, `atomic.Bool`, `atomic.Pointer[T]`) et savoir où
   s'arrête leur garantie.
2. Initialiser une ressource une seule fois avec `sync.OnceValue` / `OnceFunc` / `Once`.
3. Réutiliser des objets avec `sync.Pool`, et le mesurer.

## Explication

### `sync/atomic` : une opération indivisible

Une opération **atomique** s'exécute d'un seul bloc, sans qu'aucune autre goroutine puisse en voir
un état intermédiaire. `n++` n'est pas atomique (lire, ajouter, écrire : leçon 1) ; `n.Add(1)` l'est.

Depuis Go 1.19, on utilise les **types** atomiques plutôt que les anciennes fonctions sur pointeurs :

| Type | Méthodes principales |
|---|---|
| `atomic.Int32`, `Int64`, `Uint32`, `Uint64` | `Load`, `Store`, `Add`, `Swap`, `CompareAndSwap`, `And`, `Or` |
| `atomic.Bool` | `Load`, `Store`, `Swap`, `CompareAndSwap` |
| `atomic.Pointer[T]` | `Load`, `Store`, `Swap`, `CompareAndSwap` |
| `atomic.Value` | ancienne forme non typée de `Pointer`, à éviter dans le code neuf |

Leur zéro-valeur vaut 0 / false / nil, et ils ne se copient pas (`go vet` le signale). Le
modernisateur `atomictypes` de `go fix` convertit l'ancienne forme (`atomic.AddInt64(&n, 1)`).

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

func main() {
	var hits atomic.Int64 // zéro-valeur : 0
	var stopped atomic.Bool
	var flags atomic.Uint32
	var name atomic.Pointer[string] // zéro-valeur : nil

	var wg sync.WaitGroup
	for i := range 32 {
		wg.Go(func() {
			hits.Add(2)
			flags.Or(1 << i) // allume le bit i ; rend l'ancienne valeur
		})
	}
	wg.Wait()
	fmt.Println(hits.Load(), stopped.Load(), name.Load() == nil)
	fmt.Printf("%#x\n", flags.Load())

	flags.And(0xff) // ne garde que les 8 bits de poids faible
	fmt.Printf("%#x\n", flags.Load())

	fmt.Println(hits.Add(-4))               // Add rend la NOUVELLE valeur
	fmt.Println(hits.Swap(0), hits.Load())  // Swap rend l'ANCIENNE
	fmt.Println(hits.CompareAndSwap(0, 10)) // vaut 0 : remplacé
	fmt.Println(hits.CompareAndSwap(0, 99)) // vaut 10 : refusé
	fmt.Println(stopped.Swap(true))         // false : cet appel est le premier à arrêter
	fmt.Println(stopped.Swap(true))         // true : déjà arrêté

	s := "worker-1"
	name.Store(&s)
	fmt.Println(*name.Load())
}
```

Sortie :

```
64 false true
0xffffffff
0xff
60
60 0
true
false
false
true
worker-1
```

### Ce qu'un atomique ne fait pas

Chaque opération atomique est sûre **isolément**. Deux opérations successives ne forment **pas** une
opération atomique :

```go
if n.Load() < max {   // 1
	n.Add(1)          // 2 — une autre goroutine a pu incrémenter entre 1 et 2
}
```

C'est encore « vérifier puis agir » (leçon 6). Pour ce cas précis, la boucle **CAS**
(*compare-and-swap*) :

```go
for {
	old := n.Load()
	if old >= max {
		return false
	}
	if n.CompareAndSwap(old, old+1) {   // réussit seulement si personne n'a changé n entre-temps
		return true
	}
	// sinon : quelqu'un est passé avant, on recommence
}
```

Dès qu'un invariant porte sur **plusieurs** variables, ou que la logique dépasse ce schéma, un
`Mutex` est plus clair et plus sûr. Les atomiques sont l'outil des **compteurs**, des **drapeaux** et
de la **publication de pointeurs** — pas des structures de données.

Pour ne pas donner la réponse de l'exercice E2, l'exemple porte sur une autre mise à jour : doubler une valeur.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
	"time"
)

// doubleBad : deux opérations atomiques, une séquence qui ne l'est pas.
func doubleBad(n *atomic.Int64) {
	v := n.Load()
	time.Sleep(time.Millisecond) // rend l'entrelacement presque certain
	n.Store(v * 2)
}

// doubleCAS recommence tant qu'une autre goroutine a changé n entre-temps.
func doubleCAS(n *atomic.Int64) (retries int) {
	for {
		v := n.Load()
		time.Sleep(time.Millisecond)
		if n.CompareAndSwap(v, v*2) {
			return retries
		}
		retries++
	}
}

func main() {
	var bad, good, retries atomic.Int64
	bad.Store(1)
	good.Store(1)
	var wg sync.WaitGroup
	for range 10 {
		wg.Go(func() { doubleBad(&bad) })
		wg.Go(func() { retries.Add(int64(doubleCAS(&good))) })
	}
	wg.Wait()
	fmt.Println("attendu 1024 ; Load puis Store juste :", bad.Load() == 1024)
	fmt.Println("CAS :", good.Load(), "| des essais ont été refaits :", retries.Load() > 0)
}
```

Sortie :

```
attendu 1024 ; Load puis Store juste : false
CAS : 1024 | des essais ont été refaits : true
```

### Publier une valeur immuable : `atomic.Pointer`

Un cas d'usage remarquable : une configuration lue à chaque requête et rechargée rarement.

```go
var cfg atomic.Pointer[Config]
cfg.Store(&Config{…})          // publication
c := cfg.Load()                // lecture, sans verrou
```

La règle qui rend cela correct : **la valeur pointée n'est jamais modifiée** après publication. Pour
changer la configuration, on en construit une **nouvelle** et on publie le nouveau pointeur. Un
lecteur voit l'ancienne ou la nouvelle, jamais un mélange — et il doit faire **un seul** `Load` par
traitement, pour ne pas voir deux versions dans la même requête.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

type Limits struct { // immuable une fois publiée
	Min, Max int // invariant : Max == Min + 10
}

var current atomic.Pointer[Limits]

func update(f func(Limits) Limits) {
	for {
		old := current.Load()
		next := f(*old) // travaille sur une copie
		if current.CompareAndSwap(old, &next) {
			return
		}
	}
}

func main() {
	current.Store(&Limits{0, 10})
	var torn atomic.Int64
	var wg sync.WaitGroup
	for range 100 {
		wg.Go(func() {
			update(func(l Limits) Limits { l.Min++; l.Max++; return l })
		})
		wg.Go(func() {
			l := current.Load() // UN seul Load : les deux champs viennent de la même version
			if l.Max-l.Min != 10 {
				torn.Add(1)
			}
		})
	}
	wg.Wait()
	fmt.Println(*current.Load(), "| versions mélangées :", torn.Load())
}
```

Sortie :

```
{100 110} | versions mélangées : 0
```

### `sync.Once` et ses descendants

Initialiser une ressource coûteuse **une seule fois**, au premier usage, même si cent goroutines la
demandent en même temps :

| Fonction | Rôle |
|---|---|
| `sync.OnceValue(f)` (Go 1.21) | rend une fonction qui appelle `f` la première fois et rend ensuite toujours **son résultat** |
| `sync.OnceValues(f)` | idem pour une fonction qui rend `(T, error)` |
| `sync.OnceFunc(f)` | idem pour une fonction sans résultat |
| `sync.Once` (`once.Do(f)`) | la forme historique, sur laquelle les trois précédentes sont construites |

```go
var loadConfig = sync.OnceValues(func() (*Config, error) {
	return parseFile("config.toml")
})

cfg, err := loadConfig()   // le fichier n'est lu qu'au premier appel
```

Garanties : `f` s'exécute une seule fois ; tous les appelants concurrents **attendent** qu'elle ait
fini ; ce qu'elle a écrit leur est visible. Attention : avec `OnceValues`, une **erreur** est aussi
mémorisée — un échec au premier appel est définitif. Si l'on veut pouvoir réessayer, `Once` n'est pas
le bon outil.

Et si `f` panique, `OnceValue`/`OnceFunc` repaniquent à chaque appel suivant (le `Once` historique,
lui, considère `f` comme exécutée et ne la relance pas).

`OnceValue` remplace avantageusement `init()` (N2 L8) pour une ressource coûteuse : elle n'est payée
que si elle sert.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"sync"
)

func main() {
	calls := 0 // écrit seulement dans la fonction passée à OnceValue
	answer := sync.OnceValue(func() int {
		calls++
		return 42
	})
	fmt.Println("avant le premier appel :", calls) // paresseux
	var wg sync.WaitGroup
	for range 50 {
		wg.Go(func() { answer() })
	}
	wg.Wait()
	fmt.Println(answer(), "| calculs :", calls)

	tries := 0
	load := sync.OnceValues(func() (string, error) {
		tries++
		return "", errors.New("fichier absent")
	})
	_, err1 := load()
	_, err2 := load() // pas de nouvel essai : l'erreur est mémorisée
	fmt.Println(err1, "|", err2, "| essais :", tries)

	hello := sync.OnceFunc(func() { fmt.Println("affiché une seule fois") })
	hello()
	hello()

	// Panique : OnceFunc repanique à chaque appel ; Once considère la fonction comme exécutée.
	try := func(f func()) (r any) {
		defer func() { r = recover() }()
		f()
		return nil
	}
	boom := func() { panic("échec") }
	of := sync.OnceFunc(boom)
	fmt.Println("OnceFunc :", try(of), try(of))
	var once sync.Once
	fmt.Println("Once     :", try(func() { once.Do(boom) }), try(func() { once.Do(boom) }))
}
```

Sortie :

```
avant le premier appel : 0
42 | calculs : 1
fichier absent | fichier absent | essais : 1
affiché une seule fois
OnceFunc : échec échec
Once     : échec <nil>
```

### `sync.Pool` : réutiliser des objets temporaires

Un serveur qui alloue un buffer de 4 Kio par requête produit beaucoup de travail pour le
ramasse-miettes (niveau 11). `sync.Pool` garde des objets **inutilisés** pour les resservir :

```go
var bufPool = sync.Pool{New: func() any { return new(bytes.Buffer) }}

b := bufPool.Get().(*bytes.Buffer)   // un objet réutilisé, ou neuf via New
b.Reset()                             // TOUJOURS réinitialiser : il contient l'ancien contenu
defer bufPool.Put(b)
```

Règles :

- un pool est un **cache**, pas un stock : le ramasse-miettes peut **vider** le pool à tout moment.
  Ne jamais y garder quelque chose dont on a besoin (connexions, état) ;
- **réinitialiser** à la prise (ou au dépôt) — sinon des données d'une requête fuient dans la
  suivante, ce qui est aussi une faille de sécurité ;
- ne **plus utiliser** un objet après l'avoir rendu, ni rendre une référence vers son contenu
  (`b.Bytes()` partage le tableau interne ; `b.String()` copie) ;
- éviter d'y remettre des objets **devenus énormes** (un buffer qui a grossi à 100 Mo pour une
  requête exceptionnelle resterait en circulation) : tester la capacité avant `Put` ;
- `Get` rend un `any` : une assertion de type est nécessaire.

Et surtout : **mesurer**. Le gain n'existe que si l'allocation évitée est significative et fréquente.

#### Programme complet

```go
package main

import (
	"bytes"
	"fmt"
	"runtime"
	"sync"
	"testing"
)

const maxKept = 1 << 16 // au-delà, le buffer est laissé au ramasse-miettes

var created int // modifié par New ; ici une seule goroutine

var pool = sync.Pool{New: func() any { created++; return new(bytes.Buffer) }}

func get() *bytes.Buffer {
	b := pool.Get().(*bytes.Buffer) // Get rend un any
	b.Reset()                       // toujours : il contient l'ancien contenu
	return b
}

func put(b *bytes.Buffer) {
	if b.Cap() <= maxKept {
		pool.Put(b)
	}
}

func main() {
	// b.Bytes() partage la mémoire du buffer ; b.String() la copie.
	b := get()
	b.WriteString("secret d'Awa")
	shared, copied := b.Bytes(), b.String()
	b.Reset()
	b.WriteString("SECRET DE BOB")
	fmt.Printf("Bytes : %q | String : %q\n", shared, copied)
	put(b)

	// Le ramasse-miettes peut vider le pool (deux cycles suffisent en pratique).
	before := created
	runtime.GC()
	runtime.GC()
	put(get())
	fmt.Println("objets recréés après deux GC :", created-before)

	// Mesurer : allocations par opération, avec et sans pool.
	chunk := make([]byte, 4096)
	with := testing.AllocsPerRun(1000, func() { b := get(); b.Write(chunk); put(b) })
	without := testing.AllocsPerRun(1000, func() { b := new(bytes.Buffer); b.Write(chunk) })
	fmt.Println("allocations avec pool :", with, "| sans :", without)
}
```

Sortie :

```
Bytes : "SECRET DE BO" | String : "secret d'Awa"
objets recréés après deux GC : 1
allocations avec pool : 0 | sans : 1
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : svc/svc.go
// Package svc illustre les primitives fines de sync et sync/atomic.
package svc

import (
	"bytes"
	"fmt"
	"sync"
	"sync/atomic"
)

// Config est IMMUABLE une fois publiée : on la remplace en entier, on ne la modifie jamais.
type Config struct {
	Greeting string
	MaxItems int
}

// Server compte ses requêtes avec un atomique et lit sa configuration sans verrou.
type Server struct {
	requests atomic.Int64
	cfg      atomic.Pointer[Config]
}

func NewServer(c *Config) *Server {
	s := &Server{}
	s.cfg.Store(c)
	return s
}

// Reload publie une nouvelle configuration ; les lecteurs voient l'ancienne OU la nouvelle, jamais un mélange.
func (s *Server) Reload(c *Config) { s.cfg.Store(c) }

func (s *Server) Handle(name string) string {
	s.requests.Add(1)
	c := s.cfg.Load() // un seul Load par requête : toute la requête voit la même config
	return render(c.Greeting, name)
}

func (s *Server) Requests() int64 { return s.requests.Load() }

// bufPool réutilise des buffers entre requêtes pour éviter une allocation à chaque fois.
var bufPool = sync.Pool{
	New: func() any { return new(bytes.Buffer) },
}

func render(greeting, name string) string {
	b := bufPool.Get().(*bytes.Buffer)
	b.Reset() // un objet du pool garde son ancien contenu : toujours le réinitialiser
	defer bufPool.Put(b)
	fmt.Fprintf(b, "%s, %s !", greeting, name)
	return b.String() // String COPIE le contenu : on peut rendre b au pool sans risque
}

// renderNoPool : la même chose sans pool, pour comparer.
func renderNoPool(greeting, name string) string {
	var b bytes.Buffer
	fmt.Fprintf(&b, "%s, %s !", greeting, name)
	return b.String()
}

// loadDictionary est coûteux ; sync.OnceValue garantit UN seul calcul, même sous concurrence,
// et le fait paresseusement, au premier usage.
var loadDictionary = sync.OnceValue(func() map[string]bool {
	loads.Add(1)
	d := map[string]bool{}
	for _, w := range []string{"go", "rust", "zig"} {
		d[w] = true
	}
	return d
})

var loads atomic.Int32

func Known(word string) bool { return loadDictionary()[word] }
```

```go
// Fichier : svc/svc_test.go
package svc

import (
	"sync"
	"testing"
)

func TestServerConcurrent(t *testing.T) {
	s := NewServer(&Config{Greeting: "Bonjour"})
	var wg sync.WaitGroup
	for i := range 100 {
		wg.Go(func() {
			for range 100 {
				got := s.Handle("Awa")
				if got != "Bonjour, Awa !" && got != "Salut, Awa !" {
					t.Errorf("Handle = %q : configuration incohérente", got)
				}
			}
			if i == 50 {
				s.Reload(&Config{Greeting: "Salut"})
			}
		})
	}
	wg.Wait()
	if n := s.Requests(); n != 10_000 {
		t.Errorf("Requests = %d, attendu 10000", n)
	}
}

func TestKnownLoadsOnce(t *testing.T) {
	var wg sync.WaitGroup
	for range 50 {
		wg.Go(func() { Known("go") })
	}
	wg.Wait()
	if !Known("go") || Known("java") {
		t.Error("dictionnaire incorrect")
	}
	if n := loads.Load(); n != 1 {
		t.Errorf("dictionnaire chargé %d fois, attendu 1", n)
	}
}

func BenchmarkRenderPool(b *testing.B) {
	for b.Loop() {
		render("Bonjour", "Awa")
	}
}

func BenchmarkRenderNoPool(b *testing.B) {
	for b.Loop() {
		renderNoPool("Bonjour", "Awa")
	}
}

func BenchmarkCounterAtomic(b *testing.B) {
	var n atomicCounter
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			n.v.Add(1)
		}
	})
}

func BenchmarkCounterMutex(b *testing.B) {
	var n mutexCounter
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			n.mu.Lock()
			n.v++
			n.mu.Unlock()
		}
	})
}
```

```go
// Fichier : svc/bench_types_test.go
package svc

import (
	"sync"
	"sync/atomic"
)

type atomicCounter struct{ v atomic.Int64 }

type mutexCounter struct {
	mu sync.Mutex
	v  int64
}
```

`go test -race ./svc` passe. Benchmarks sur la machine de rédaction :

```
BenchmarkRenderPool-8      	 6714320	       183.6 ns/op	      48 B/op	       3 allocs/op
BenchmarkRenderNoPool-8    	 4800622	       251.2 ns/op	     160 B/op	       5 allocs/op
BenchmarkCounterAtomic-8   	62976997	        17.67 ns/op	       0 B/op	       0 allocs/op
BenchmarkCounterMutex-8    	20988498	        52.85 ns/op	       0 B/op	       0 allocs/op
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `requests atomic.Int64` | Un compteur incrémenté par toutes les requêtes : le cas d'école de l'atomique. Le test vérifie exactement 10 000. |
| `cfg atomic.Pointer[Config]` | Lecture sans verrou sur le chemin chaud ; `Reload` remplace la config **entière**. |
| `c := s.cfg.Load()` une fois | Toute la requête utilise la même version. |
| Le test vérifie deux salutations possibles | Avant ou après `Reload` ; jamais une valeur incohérente. |
| `bufPool` + `Reset` + `defer Put` | Le patron complet. `b.String()` **copie** : on peut rendre `b` en toute sécurité. |
| Pool : 3 allocations au lieu de 5, 48 o au lieu de 160 o | Le buffer n'est plus alloué ; restent les allocations de `fmt` et de la chaîne résultat. Gain ≈ 27 % sur ce cas minuscule. |
| `sync.OnceValue` | Le dictionnaire est chargé **une fois** pour 50 appelants concurrents — le test le vérifie avec un compteur… atomique. |
| Atomique ≈ 3× plus rapide que `Mutex` | Pour un compteur sous contention à 8 cœurs. Pour une struct de plusieurs champs, l'atomique n'est simplement pas applicable. |

## Erreurs fréquentes

1. **Enchaîner deux opérations atomiques** en croyant obtenir une opération atomique.
2. **Mélanger accès atomiques et non atomiques** à la même variable : c'est une race.
3. **Modifier la valeur pointée** par un `atomic.Pointer` après publication.
4. **Plusieurs `Load` dans un même traitement** : on peut voir deux versions.
5. **`OnceValues` avec une erreur transitoire** : l'échec est mémorisé pour toujours.
6. **Oublier `Reset`** sur un objet du pool : fuite de données entre requêtes.
7. **Utiliser un objet après `Put`**, ou rendre `b.Bytes()` d'un buffer remis au pool.
8. **`sync.Pool` comme pool de connexions** : il peut être vidé à tout moment.
9. **Un pool sans mesure** : complexité sans gain.

Erreurs 2 et 3, signalées par `-race` ; l'erreur 4 est une incohérence logique, que `-race` ne voit pas.

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"sync"
	"sync/atomic"
)

type cfg struct{ user, host string }

func main() {
	var wg sync.WaitGroup
	switch os.Args[1] {
	case "mixte":
		var n int64
		wg.Go(func() { atomic.AddInt64(&n, 1) })
		wg.Go(func() { n++ }) // ✗ accès non atomique ; impossible avec atomic.Int64
		wg.Wait()
	case "modifie":
		var p atomic.Pointer[cfg]
		p.Store(&cfg{"awa", "a"})
		wg.Go(func() { p.Load().user = "bob" }) // ✗ modifie la valeur publiée
		wg.Go(func() { _ = p.Load().user })
		wg.Wait()
	case "deuxload":
		var p atomic.Pointer[cfg]
		p.Store(&cfg{"awa", "a"})
		user := p.Load().user
		p.Store(&cfg{"bob", "b"}) // une autre goroutine publierait ici
		host := p.Load().host     // ✗ second Load : une autre version
		fmt.Println("configuration qui n'a jamais existé :", user, host)
	}
}
```

Sortie :

```
$ go build -race -o prog .
$ ./prog mixte 2>&1 | grep 'DATA RACE' | sort -u
WARNING: DATA RACE
$ ./prog modifie 2>&1 | grep 'DATA RACE' | sort -u
WARNING: DATA RACE
$ ./prog deuxload
configuration qui n'a jamais existé : awa b
```

## Bonnes pratiques Go

- Types atomiques (`atomic.Int64`…) plutôt que fonctions ; jamais copiés.
- Atomiques pour compteurs, drapeaux et pointeurs vers des valeurs immuables ; `Mutex` pour le reste.
- `sync.OnceValue(s)` pour l'initialisation paresseuse d'une ressource coûteuse.
- `sync.Pool` seulement sur un chemin chaud, mesuré, avec `Reset` systématique.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"sync"
	"sync/atomic"
)

// Service réunit les trois outils, chacun dans son rôle.
type Service struct {
	requests atomic.Int64               // compteur
	draining atomic.Bool                // drapeau
	routes   atomic.Pointer[[]string]   // valeur immuable, remplacée en entier
	stops    func() map[string]struct{} // initialisation paresseuse et unique
}

func NewService() *Service {
	s := &Service{}
	s.routes.Store(&[]string{"/"})
	s.stops = sync.OnceValue(func() map[string]struct{} {
		m := map[string]struct{}{}
		for w := range strings.FieldsSeq("le la les un une") {
			m[w] = struct{}{}
		}
		return m
	})
	return s
}

func (s *Service) Handle(word string) string {
	if s.draining.Load() {
		return "arrêt en cours"
	}
	s.requests.Add(1)
	if _, stop := s.stops()[word]; stop {
		return "ignoré"
	}
	return fmt.Sprintf("traité (%d routes)", len(*s.routes.Load()))
}

func main() {
	s := NewService()
	fmt.Println(s.Handle("chat"), "|", s.Handle("le"))
	s.routes.Store(&[]string{"/", "/admin"})
	fmt.Println(s.Handle("chat"))
	s.draining.Store(true)
	fmt.Println(s.Handle("chat"), "| requêtes :", s.requests.Load())
}
```

Sortie :

```
traité (1 routes) | ignoré
traité (2 routes)
arrêt en cours | requêtes : 3
```

## Ce que je dois retenir

- Une opération atomique est indivisible ; deux opérations atomiques ne le sont pas ensemble.
- `CompareAndSwap` en boucle pour une mise à jour conditionnelle simple.
- `atomic.Pointer[T]` : publier des valeurs **immuables**, remplacées en entier.
- `OnceValue` / `OnceValues` / `OnceFunc` : une exécution, paresseuse, visible de tous ; l'erreur est mémorisée.
- `sync.Pool` : un cache d'objets temporaires, vidable à tout moment ; `Reset` et mesure.

---

➡️ [Exercices](exercices.md)
