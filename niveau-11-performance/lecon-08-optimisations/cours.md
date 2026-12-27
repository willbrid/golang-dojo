# Leçon 8 — Optimisations qui valent le coup

> Les leçons précédentes ont appris à mesurer et à trouver le goulot. Reste à décider **quoi faire**. Toutes
> les optimisations ne se valent pas. Certaines divisent le temps par dix pour trois lignes changées, d'autres
> compliquent le code pour un gain invisible. Cette leçon les range par rendement et mesure chacune sur un
> même exemple : écrire des lignes dans un fichier, construire une réponse. Elle se termine par ce qu'il ne
> faut pas faire, et par la question qui clôt le niveau : **quand s'arrêter**.

## Objectifs

- Estimer le gain maximal d'une optimisation avant de l'écrire (loi d'Amdahl).
- Essayer les optimisations dans l'ordre de leur rendement : E/S, allocations, réutilisation, parallélisme.
- Utiliser `bufio`, les fonctions `Append*` et la préallocation.
- Utiliser `sync.Pool` correctement, et savoir quand il ne sert à rien.
- Reconnaître les fausses optimisations, et savoir quand s'arrêter.

## Explication

### Avant d'optimiser : combien peut-on gagner ?

Si une partie du programme prend une fraction p du temps total, et qu'on la rend s fois plus rapide, le gain
global est de :

```
gain = 1 / ((1 − p) + p / s)
```

C'est la **loi d'Amdahl**. Quelques exemples :

| Ce qu'on accélère | Gain global |
|---|---|
| ×10 sur une partie qui fait 10 % du temps | ×1,1 |
| ×2 sur une partie qui fait 80 % du temps | ×1,7 |
| une partie qui fait 10 % du temps, rendue infiniment rapide | ×1,11 au mieux |

Le profil (leçons 4 et 5) donne p. Avant toute optimisation, faire le calcul. Si le gain maximal ne se
verrait pas de bout en bout (leçon 7), ne pas l'écrire.

La loi, dans les deux sens : le gain qu'on peut espérer, et l'accélération qu'il **faudrait** pour atteindre un objectif, si elle existe.

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
)

// gain global quand une fraction p du temps devient s fois plus rapide.
func gain(p, s float64) float64 { return 1 / ((1 - p) + p/s) }

// needed : accélération s nécessaire sur la fraction p pour un gain global g ; +Inf si impossible.
func needed(p, g float64) float64 {
	rest := 1/g - (1 - p) // ce que la partie optimisée a le droit de prendre
	if rest <= 0 {
		return math.Inf(1)
	}
	return p / rest
}

func main() {
	fmt.Printf("p=10 %% ×10  → ×%.2f\n", gain(0.10, 10))
	fmt.Printf("p=80 %% ×2   → ×%.2f\n", gain(0.80, 2))
	fmt.Printf("p=10 %% ×∞   → ×%.2f\n", gain(0.10, math.Inf(1)))

	for _, p := range []float64{0.40, 0.60, 0.90} { // objectif : deux fois plus rapide
		if s := needed(p, 2); math.IsInf(s, 1) {
			fmt.Printf("objectif ×2, poste de %.0f %% : impossible en ne touchant que lui (×%.2f au mieux)\n", p*100, gain(p, s))
		} else {
			fmt.Printf("objectif ×2, poste de %.0f %% : le rendre %.1f fois plus rapide\n", p*100, s)
		}
	}
}
```

Sortie :

```
p=10 % ×10  → ×1.10
p=80 % ×2   → ×1.67
p=10 % ×∞   → ×1.11
objectif ×2, poste de 40 % : impossible en ne touchant que lui (×1.67 au mieux)
objectif ×2, poste de 60 % : le rendre 6.0 fois plus rapide
objectif ×2, poste de 90 % : le rendre 2.2 fois plus rapide
```

### L'ordre des optimisations

Du meilleur rendement au plus faible :

1. **Ne pas faire le travail.** Un meilleur algorithme, un index, un cache bien borné, une requête SQL qui
   ne charge que ce qu'il faut (N8 L8). Rien ne bat un travail supprimé.
2. **Les entrées-sorties.** Un appel système coûte de l'ordre de la microseconde, un aller-retour réseau
   des centaines de microsecondes à des millisecondes. On regroupe :
   - un `bufio.Writer` devant un fichier ou une connexion ;
   - des insertions par lots (N8 L8) ;
   - une seule requête au lieu de N (le N+1, N8 L8).
3. **Les allocations.** On préalloue (leçon 6), on construit les octets avec `strconv.Append*` au lieu de
   `fmt` (leçon 2), et on **réutilise** un tampon dans une boucle (`line = AppendRec(line[:0], r)`).
4. **La réutilisation entre appels** avec `sync.Pool`, pour de **gros** objets temporaires dans du code
   concurrent.
5. **Le parallélisme**, pour un travail de calcul **assez gros** et indépendant.
6. **Les micro-optimisations** : ordre des champs, faux partage (leçon 6). Seulement là où le profil
   les désigne.

Le premier rang en pratique : répondre à 1 000 questions « combien de ventes entre le jour a et le jour b ? ». On compte les additions, pas les nanosecondes.

#### Programme complet

```go
package main

import (
	"fmt"
	"math/rand/v2"
)

func main() {
	r := rand.New(rand.NewPCG(1, 2))
	const days = 10_000
	sales := make([]int, days)
	for i := range sales {
		sales[i] = r.IntN(100)
	}
	type query struct{ a, b int }
	queries := make([]query, 1000)
	for i := range queries {
		a := r.IntN(days)
		queries[i] = query{a, a + r.IntN(days-a)}
	}

	adds, want := 0, 0
	for _, q := range queries { // direct : on peut l'accélérer, le paralléliser…
		for _, s := range sales[q.a:q.b] {
			want += s
			adds++
		}
	}
	fmt.Println("somme directe    :", adds, "additions")

	adds, got := 0, 0
	prefix := make([]int, days+1) // … ou ne plus faire le travail : les sommes cumulées
	for i, s := range sales {
		prefix[i+1] = prefix[i] + s
		adds++
	}
	for _, q := range queries {
		got += prefix[q.b] - prefix[q.a]
		adds += 2
	}
	fmt.Println("sommes cumulées  :", adds, "additions")
	fmt.Println("même résultat    :", got == want)
}
```

Sortie :

```
somme directe    : 2507707 additions
sommes cumulées  : 12000 additions
même résultat    : true
```

### Les entrées-sorties

`fmt.Fprintf(f, …)` sur un `*os.File` fait **un appel système par ligne**. Placer un `bufio.Writer` (tampon
de 4 Kio par défaut) devant le fichier divise ce nombre par ~170 dans l'exemple. Le code d'écriture ne change
pas. Il faut seulement penser au `Flush` final et vérifier son erreur.

C'est presque toujours la première optimisation à faire quand un programme écrit beaucoup. Elle est aussi la
plus oubliée, car le code « a l'air » efficace.

La taille du tampon règle le nombre d'appels. Au-delà de quelques dizaines de Kio, le gain devient négligeable : le plus gros est déjà fait par les 4 premiers Kio.

#### Programme complet

```go
package main

import (
	"bufio"
	"fmt"
	"io"
	"os"
)

type counter struct {
	io.Writer
	calls int
}

func (c *counter) Write(p []byte) (int, error) { c.calls++; return c.Writer.Write(p) }

func write(w io.Writer) error {
	for i := range 10_000 {
		if _, err := fmt.Fprintf(w, "%05d;article;12.50\n", i); err != nil {
			return err
		}
	}
	return nil
}

func run() error {
	f, err := os.CreateTemp("", "demo")
	if err != nil {
		return err
	}
	defer os.Remove(f.Name())
	defer f.Close()

	direct := &counter{Writer: f}
	if err := write(direct); err != nil {
		return err
	}
	fmt.Printf("sans tampon      : %5d appels système\n", direct.calls)
	for _, size := range []int{512, 4 << 10, 64 << 10} {
		c := &counter{Writer: f}
		bw := bufio.NewWriterSize(c, size)
		if err := write(bw); err != nil {
			return err
		}
		if err := bw.Flush(); err != nil {
			return err
		}
		fmt.Printf("tampon de %5d  : %5d appels système\n", size, c.calls)
	}
	return nil
}

func main() {
	if err := run(); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}
```

Sortie :

```
sans tampon      : 10000 appels système
tampon de   512  :   391 appels système
tampon de  4096  :    49 appels système
tampon de 65536  :     4 appels système
```

### `sync.Pool`

Un `sync.Pool` garde des objets temporaires pour les réutiliser au lieu de les réallouer (N6 L7).
Ses règles :

- **Remettre l'objet dans son état initial** après `Get` (`buf.Reset()`). Le pool rend un objet déjà
  utilisé.
- **Ne plus toucher à l'objet après `Put`.** Une autre goroutine peut l'avoir déjà repris. Un `[]byte` rendu
  à l'appelant qui pointe dans un tampon remis au pool est un bug grave : les données changent sous ses
  yeux. Dans l'exemple, `send` doit avoir fini d'utiliser les octets avant de rendre la main.
- **Ne pas garder les objets géants.** Si une requête sur mille construit une réponse de 10 Mo et remet le
  tampon au pool, ce tampon de 10 Mo resservira pour des réponses de 1 Kio. La mémoire reste occupée pour
  rien. On jette les objets trop gros au lieu de les rendre (`if buf.Cap() <= 64<<10`). C'est ce que fait `fmt` lui-même pour ses tampons internes, avec la même limite de 64 Kio (voir `free` dans `$(go env GOROOT)/src/fmt/print.go`). Le prix à payer : les rares grosses réponses sont réallouées à chaque fois. L'exercice E4 et le défi mesurent ce compromis.
- **Mettre des pointeurs dans le pool** (`*bytes.Buffer`, pas `bytes.Buffer`). Sinon, la conversion en `any`
  alloue à chaque `Put` (leçon 2).
- **Le pool n'est pas un cache.** Le GC peut le vider : un objet survit au plus deux cycles s'il n'est pas
  repris. On ne s'en sert jamais pour garder des données.

Le pool est utile pour les objets **gros** (des tampons de plusieurs Kio) et **fréquents**, dans du code
**concurrent** : il garde un cache par processeur, et `Get` ne prend aucun verrou dans le cas courant (le
défi de la leçon 6 l'a vérifié). Pour un petit objet, le gain mesuré est de quelques nanosecondes.

Deux des règles, vérifiées : sans remise à zéro, les données du précédent utilisateur ressortent ; et mettre une valeur plutôt qu'un pointeur alloue à chaque `Put`. (Ce que coûte un usage **après** `Put` est l'exercice 3.)

#### Programme complet

```go
package main

import (
	"bytes"
	"fmt"
	"sync"
	"testing"
)

var pool = sync.Pool{New: func() any { return new(bytes.Buffer) }}

func render(name string, reset bool) string {
	buf := pool.Get().(*bytes.Buffer)
	defer pool.Put(buf)
	if reset {
		buf.Reset()
	}
	buf.WriteString("bonjour " + name)
	return buf.String() // une COPIE : elle reste valable après le Put
}

func main() {
	leaked := false
	for range 100 { // le pool rend presque toujours le même tampon, sans le garantir
		render("ada (carte 4242)", true)
		if out := render("bob", false); out != "bonjour bob" {
			leaked = true
		}
	}
	fmt.Println("sans Reset, bob reçoit parfois les données d'ada :", leaked)

	values := sync.Pool{New: func() any { return make([]byte, 0, 1024) }}
	pointers := sync.Pool{New: func() any { b := make([]byte, 0, 1024); return &b }}
	fmt.Println("pool de []byte  :", testing.AllocsPerRun(1000, func() {
		b := values.Get().([]byte)
		values.Put(b[:0])
	}), "allocation par usage")
	fmt.Println("pool de *[]byte :", testing.AllocsPerRun(1000, func() {
		b := pointers.Get().(*[]byte)
		*b = (*b)[:0]
		pointers.Put(b)
	}), "allocation par usage")
}
```

Sortie :

```
sans Reset, bob reçoit parfois les données d'ada : true
pool de []byte  : 1 allocation par usage
pool de *[]byte : 0 allocation par usage
```

### Le parallélisme

Lancer une goroutine et attendre sa fin coûte de l'ordre de quelques centaines de nanosecondes : l'exemple mesure environ 3 µs pour 8 goroutines. Paralléliser
n'est donc rentable que si chaque part de travail dure **bien plus** que ce coût. De plus, un calcul limité
par la **bande passante mémoire** (parcourir un grand tableau) ne va pas plus vite avec 8 cœurs, qui se
partagent le même bus mémoire. L'exemple le mesure.

Une forme raisonnable : séquentiel sous un seuil, et jamais plus de goroutines que de processeurs utilisables.

#### Programme complet

```go
package main

import (
	"fmt"
	"runtime"
	"slices"
	"sync"
	"time"
)

const minChunk = 32 << 10 // à fixer d'après une mesure, pas d'après cet exemple

func sum(s []int64) (t int64) {
	for _, x := range s {
		t += x
	}
	return t
}

// split : nombre de parts, borné par la taille du travail ET par les processeurs.
func split(n int) int { return max(1, min(n/minChunk, runtime.GOMAXPROCS(0))) }

func parallel(s []int64, parts int) int64 {
	if parts == 1 {
		return sum(s)
	}
	res := make([]int64, parts)
	var wg sync.WaitGroup
	for p := range parts {
		wg.Go(func() { res[p] = sum(s[p*len(s)/parts : (p+1)*len(s)/parts]) })
	}
	wg.Wait()
	return sum(res)
}

func best(f func()) time.Duration {
	var ds []time.Duration
	for range 200 {
		start := time.Now()
		f()
		ds = append(ds, time.Since(start))
	}
	return slices.Min(ds)
}

func main() {
	small := make([]int64, 1000)
	for i := range small {
		small[i] = int64(i)
	}
	seq, par := best(func() { sum(small) }), best(func() { parallel(small, 8) })
	fmt.Println("1 000 éléments, 8 goroutines : plus LENT que la boucle simple :", par > seq)
	fmt.Println("avec le seuil, nombre de parts pour 1 000 éléments :", split(1000))
	fmt.Println("jamais plus de parts que de processeurs :", split(1<<30) == runtime.GOMAXPROCS(0))
	fmt.Println("même résultat quel que soit le découpage :", parallel(small, 1) == parallel(small, 7))
}
```

Sortie :

```
1 000 éléments, 8 goroutines : plus LENT que la boucle simple : true
avec le seuil, nombre de parts pour 1 000 éléments : 1
jamais plus de parts que de processeurs : true
même résultat quel que soit le découpage : true
```

### Ce qu'il ne faut pas faire

- **Optimiser sans profil**, ou garder une optimisation qu'aucune mesure ne justifie : c'est la règle du
  niveau.
- **`unsafe` pour éviter une copie** `string` ↔ `[]byte`. Une `string` construite ainsi peut changer si les
  octets changent, ce qui casse une garantie du langage, et le gain est rarement mesurable. Le compilateur
  évite déjà la copie dans les cas courants : `m[string(b)]`, une comparaison `string(b) == "x"`, une boucle
  `for … range []byte(s)`.
- **Mettre en pool de petits objets** « par principe ».
- **Des caches sans borne ni expiration** : c'est la fuite mémoire de la leçon 5 (E5).
- **Une goroutine par petit morceau de travail.**
- **Dérouler les boucles à la main, deviner l'*inlining*, remplacer les interfaces par des `switch`** :
  le compilateur fait déjà une partie de ce travail, et PGO (leçon 4) s'occupe du reste là où le profil le
  justifie.
- **Sacrifier la lisibilité d'un code froid.** Un code appelé une fois par requête et qui prend 1 % du temps
  doit rester simple.

Ce que casse une `string` construite par `unsafe` : elle change quand les octets changent, et une map ne la retrouve plus.

#### Programme complet

```go
package main

import (
	"fmt"
	"testing"
	"unsafe"
)

func main() {
	b := []byte("ada")
	key := unsafe.String(&b[0], len(b)) // sans copie… et sans la garantie d'immuabilité
	m := map[string]int{key: 1}
	fmt.Println("avant :", key, m["ada"])
	b[0] = 'i' // le tampon est réutilisé pour autre chose
	_, byOld := m["ada"]
	_, byNew := m["ida"]
	fmt.Println("après :", key, "| retrouvée par « ada » :", byOld, "| par « ida » :", byNew, "| taille :", len(m))

	// Et c'était inutile : la forme ordinaire n'alloue pas non plus pour une recherche.
	c := []byte("bob")
	safe := map[string]int{"bob": 2}
	n := 0
	fmt.Println("m[string(b)] :", testing.AllocsPerRun(1000, func() { n += safe[string(c)] }), "allocation")
}
```

Sortie :

```
avant : ada 1
après : ida | retrouvée par « ada » : false | par « ida » : false | taille : 1
m[string(b)] : 0 allocation
```

### Quand s'arrêter

On s'arrête quand l'**objectif** est atteint : un p99 sous 50 ms, un traitement de nuit sous une heure, une
facture de machines divisée par deux. On s'arrête aussi quand le profil ne montre plus de poste dominant :
le temps est réparti sur cent fonctions qui en prennent chacune 1 %.

Sans objectif chiffré, on ne s'arrête jamais. Sans mesure, on ne sait pas si on l'a atteint.

La décision, écrite comme une fonction : d'abord l'objectif, ensuite ce que la loi d'Amdahl permet encore.

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
	"time"
)

type item struct {
	name  string
	share float64 // part du temps, d'après le profil
}

func next(p99, goal time.Duration, profile []item) string {
	if p99 <= goal {
		return "s'arrêter : objectif atteint"
	}
	top := slices.MaxFunc(profile, func(a, b item) int {
		switch {
		case a.share < b.share:
			return -1
		case a.share > b.share:
			return 1
		}
		return 0
	})
	if best := 1 / (1 - top.share); best < 1.1 { // même rendu gratuit, ce poste ne changerait rien
		return fmt.Sprintf("profil plat (%s : ×%.2f au mieux) : revoir la conception, ou l'objectif", top.name, best)
	}
	return fmt.Sprintf("s'occuper de %s (%.0f %%)", top.name, top.share*100)
}

func main() {
	const goal = 50 * time.Millisecond
	ms := time.Millisecond
	fmt.Println(next(180*ms, goal, []item{{"SQL en N+1", 0.70}, {"JSON", 0.15}, {"tri", 0.05}}))
	fmt.Println(next(62*ms, goal, []item{{"SQL", 0.25}, {"JSON", 0.40}, {"tri", 0.10}}))
	fmt.Println(next(44*ms, goal, []item{{"SQL", 0.38}, {"JSON", 0.17}, {"tri", 0.15}}))
	fmt.Println(next(70*ms, goal, []item{{"SQL", 0.05}, {"JSON", 0.04}, {"tri", 0.03}}))
}
```

Sortie :

```
s'occuper de SQL en N+1 (70 %)
s'occuper de JSON (40 %)
s'arrêter : objectif atteint
profil plat (SQL : ×1.05 au mieux) : revoir la conception, ou l'objectif
```

## Exemple

Le même travail écrit de plusieurs façons. On écrit 10 000 lignes `id;nom;prix` dans un fichier, et on
construit une réponse dans un tampon.

```go
// Fichier : opt.go
// Package opt : les optimisations qui valent le coup, dans l'ordre où les essayer.
package opt

import (
	"bufio"
	"bytes"
	"fmt"
	"io"
	"strconv"
	"sync"
)

type Rec struct {
	ID    int64
	Name  string
	Price int64 // en centimes
}

// --- 1. Les entrées-sorties : un appel système par ligne, ou un tampon ---

// CountingWriter compte les appels à Write (sur un fichier, chacun est un appel système).
type CountingWriter struct {
	W     io.Writer
	Calls int
}

func (c *CountingWriter) Write(p []byte) (int, error) {
	c.Calls++
	return c.W.Write(p)
}

// WriteNaive : fmt.Fprintf directement sur la destination.
func WriteNaive(w io.Writer, recs []Rec) error {
	for _, r := range recs {
		if _, err := fmt.Fprintf(w, "%d;%s;%d.%02d\n", r.ID, r.Name, r.Price/100, r.Price%100); err != nil {
			return err
		}
	}
	return nil
}

// WriteBuffered : le même code derrière un bufio.Writer.
func WriteBuffered(w io.Writer, recs []Rec) error {
	bw := bufio.NewWriter(w)
	if err := WriteNaive(bw, recs); err != nil {
		return err
	}
	return bw.Flush()
}

// AppendRec ajoute la ligne de r à dst, sans fmt ni allocation.
func AppendRec(dst []byte, r Rec) []byte {
	dst = strconv.AppendInt(dst, r.ID, 10)
	dst = append(dst, ';')
	dst = append(dst, r.Name...)
	dst = append(dst, ';')
	dst = strconv.AppendInt(dst, r.Price/100, 10)
	dst = append(dst, '.')
	if c := r.Price % 100; c < 10 {
		dst = append(dst, '0')
	}
	dst = strconv.AppendInt(dst, r.Price%100, 10)
	return append(dst, '\n')
}

// WriteAppend : un tampon, et des lignes construites sans fmt.
func WriteAppend(w io.Writer, recs []Rec) error {
	bw := bufio.NewWriter(w)
	var line []byte
	for _, r := range recs {
		line = AppendRec(line[:0], r)
		if _, err := bw.Write(line); err != nil {
			return err
		}
	}
	return bw.Flush()
}

// --- 2. sync.Pool : réutiliser de gros tampons temporaires ---

// Render construit une réponse de n lignes dans un tampon, et la passe à send.
func Render(buf *bytes.Buffer, recs []Rec, send func([]byte)) {
	var line [64]byte
	for _, r := range recs {
		buf.Write(AppendRec(line[:0], r))
	}
	send(buf.Bytes())
}

func RenderAlloc(recs []Rec, send func([]byte)) {
	var buf bytes.Buffer
	Render(&buf, recs, send)
}

// RenderGrow : sans pool, mais avec une estimation de la taille finale.
func RenderGrow(recs []Rec, send func([]byte)) {
	var buf bytes.Buffer
	buf.Grow(len(recs) * 32)
	Render(&buf, recs, send)
}

var bufPool = sync.Pool{New: func() any { return new(bytes.Buffer) }}

func RenderPooled(recs []Rec, send func([]byte)) {
	buf := bufPool.Get().(*bytes.Buffer)
	buf.Reset()
	Render(buf, recs, send)
	if buf.Cap() <= 64<<10 { // ne pas garder les tampons géants (voir le texte)
		bufPool.Put(buf)
	}
}

// --- 3. Un petit objet : le pool gagne peu ---

type Point struct{ X, Y, Z float64 }

var pointPool = sync.Pool{New: func() any { return new(Point) }}

//go:noinline
func use(p *Point) float64 { return p.X + p.Y + p.Z }

// --- 4. Paralléliser : seulement si le travail est assez gros ---

func Sum(s []int64) (t int64) {
	for _, x := range s {
		t += x
	}
	return
}

// SumParallel découpe s en parts égales, une goroutine par part.
func SumParallel(s []int64, parts int) int64 {
	res := make([]int64, parts)
	var wg sync.WaitGroup
	size := (len(s) + parts - 1) / parts
	for p := range parts {
		lo, hi := min(p*size, len(s)), min((p+1)*size, len(s))
		wg.Go(func() { res[p] = Sum(s[lo:hi]) }) // une écriture par goroutine : pas de faux partage gênant
	}
	wg.Wait()
	return Sum(res)
}
```

```go
// Fichier : opt_test.go
package opt

import (
	"bytes"
	"fmt"
	"os"
	"path/filepath"
	"testing"
)

func recs(n int) []Rec {
	s := make([]Rec, n)
	for i := range s {
		s[i] = Rec{ID: int64(i), Name: fmt.Sprintf("article-%d", i%1000), Price: int64(i * 37 % 100000)}
	}
	return s
}

func TestSameOutput(t *testing.T) {
	r := recs(1000)
	var a, b, c bytes.Buffer
	WriteNaive(&a, r)
	WriteBuffered(&b, r)
	WriteAppend(&c, r)
	if a.String() != b.String() || a.String() != c.String() {
		t.Fatal("sorties différentes")
	}
	if got := string(AppendRec(nil, Rec{7, "x", 5})); got != "7;x;0.05\n" {
		t.Fatalf("AppendRec = %q", got)
	}
}

func TestSyscalls(t *testing.T) {
	r := recs(10_000)
	for _, tc := range []struct {
		name string
		f    func(*CountingWriter, []Rec) error
	}{
		{"naïf", func(w *CountingWriter, r []Rec) error { return WriteNaive(w, r) }},
		{"bufio", func(w *CountingWriter, r []Rec) error { return WriteBuffered(w, r) }},
		{"bufio + append", func(w *CountingWriter, r []Rec) error { return WriteAppend(w, r) }},
	} {
		var buf bytes.Buffer
		cw := &CountingWriter{W: &buf}
		tc.f(cw, r)
		fmt.Printf("%-15s %6d appels à Write pour %d lignes\n", tc.name, cw.Calls, len(r))
	}
}

func BenchmarkWrite(b *testing.B) {
	r := recs(10_000)
	f, err := os.Create(filepath.Join(b.TempDir(), "out.csv"))
	if err != nil {
		b.Fatal(err)
	}
	defer f.Close()
	for _, tc := range []struct {
		name string
		f    func(*os.File, []Rec) error
	}{
		{"naif", func(f *os.File, r []Rec) error { return WriteNaive(f, r) }},
		{"bufio", func(f *os.File, r []Rec) error { return WriteBuffered(f, r) }},
		{"bufio+append", func(f *os.File, r []Rec) error { return WriteAppend(f, r) }},
	} {
		b.Run(tc.name, func(b *testing.B) {
			for b.Loop() {
				f.Seek(0, 0)
				if err := tc.f(f, r); err != nil {
					b.Fatal(err)
				}
			}
		})
	}
}

func BenchmarkRender(b *testing.B) {
	for _, n := range []int{10, 200} {
		r := recs(n)
		b.Run(fmt.Sprintf("alloc-%d", n), func(b *testing.B) {
			b.RunParallel(func(pb *testing.PB) {
				total := 0 // un compteur par goroutine : pas de variable globale partagée (leçon 6)
				send := func(p []byte) { total += len(p) }
				for pb.Next() {
					RenderAlloc(r, send)
				}
			})
		})
		b.Run(fmt.Sprintf("grow-%d", n), func(b *testing.B) {
			b.RunParallel(func(pb *testing.PB) {
				total := 0
				send := func(p []byte) { total += len(p) }
				for pb.Next() {
					RenderGrow(r, send)
				}
			})
		})
		b.Run(fmt.Sprintf("pool-%d", n), func(b *testing.B) {
			b.RunParallel(func(pb *testing.PB) {
				total := 0
				send := func(p []byte) { total += len(p) }
				for pb.Next() {
					RenderPooled(r, send)
				}
			})
		})
	}
}

var (
	sinkF float64
	sinkP *Point
)

func BenchmarkSmall(b *testing.B) {
	b.Run("new", func(b *testing.B) {
		for b.Loop() {
			p := &Point{1, 2, 3}
			sinkF = use(p)
			sinkP = p // l'objet survit à l'itération : il doit vivre sur le tas
		}
	})
	b.Run("pool", func(b *testing.B) {
		for b.Loop() {
			p := pointPool.Get().(*Point)
			*p = Point{1, 2, 3}
			sinkF = use(p)
			pointPool.Put(p)
		}
	})
}

var sinkI int64

func BenchmarkSum(b *testing.B) {
	for _, n := range []int{1_000, 100_000, 10_000_000} {
		s := make([]int64, n)
		for i := range s {
			s[i] = int64(i)
		}
		b.Run(fmt.Sprintf("seq-%d", n), func(b *testing.B) {
			for b.Loop() {
				sinkI = Sum(s)
			}
		})
		b.Run(fmt.Sprintf("par8-%d", n), func(b *testing.B) {
			for b.Loop() {
				sinkI = SumParallel(s, 8)
			}
		})
	}
}

func TestSumParallel(t *testing.T) {
	s := []int64{1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11}
	for parts := 1; parts <= 16; parts++ {
		if got := SumParallel(s, parts); got != 66 {
			t.Fatalf("parts=%d : %d", parts, got)
		}
	}
}
```

```
$ go test -v -run 'Same|Syscalls|SumParallel'
--- PASS: TestSameOutput (0.00s)
naïf             10000 appels à Write pour 10000 lignes
bufio               58 appels à Write pour 10000 lignes
bufio + append      58 appels à Write pour 10000 lignes
--- PASS: TestSyscalls (0.01s)
--- PASS: TestSumParallel (0.00s)
```

Les benchmarks (`go test -bench . -benchmem -count 5`, médianes) :

| 10 000 lignes dans un fichier | Temps | Allocations |
|---|---|---|
| `fmt.Fprintf` sur le fichier | 9,50 ms | 26 977 |
| `bufio.Writer` + `fmt.Fprintf` | 2,86 ms (×3,3) | 26 979 |
| `bufio.Writer` + `AppendRec` | 0,55 ms (×17) | 4 |

| Construire une réponse (8 goroutines) | 10 lignes | 200 lignes |
|---|---|---|
| `bytes.Buffer` neuf | 281 ns, 3 allocations | 8,96 µs, 8 allocations |
| neuf, avec `Grow` | 304 ns, 1 allocation | 4,43 µs, 1 allocation |
| `sync.Pool` | 142 ns, 0 allocation | 2,77 µs, 0 allocation |

| Un objet de 24 octets | Temps |
|---|---|
| `&Point{…}` sur le tas | 21,2 ns |
| `sync.Pool` | 16,8 ns |

| Somme de n `int64` | séquentielle | 8 goroutines |
|---|---|---|
| n = 1 000 | 0,39 µs | 3,5 µs (×9 plus **lent**) |
| n = 100 000 | 46,5 µs | 32,3 µs (×1,4) |
| n = 10 000 000 | 10,4 ms | 8,9 ms (×1,2) |

**Lecture :**

- **Les E/S d'abord.** Le tampon divise par 170 le nombre d'appels à `Write` et le temps par 3,3, sans
  toucher au code d'écriture.
- **Puis les allocations.** Une fois les appels système regroupés, le premier poste devient `fmt`, qui alloue
  près de trois objets par ligne. `AppendRec` gagne encore ×5. Au total, ×17 et presque plus aucune
  allocation.
- **`Grow` avant le pool.** Pour 200 lignes, estimer la taille finale divise le temps par 2. C'est une ligne de
  code, sans aucun risque. Le pool gagne encore ×1,6 en supprimant la dernière allocation, mais il apporte ses
  règles : remise à zéro, pas d'usage après `Put`, plafond de taille.
- **Pour un petit objet, le pool gagne 4 ns.** C'est réel, mais il faut des dizaines de millions d'objets par
  seconde pour que cela compte. Avec un pool, on risque aussi d'utiliser un objet après l'avoir rendu.
- **Le parallélisme.** Sur 1 000 éléments, lancer et attendre 8 goroutines coûte 9 fois plus que la somme
  elle-même. Sur 10 millions, le gain plafonne à ×1,2 alors qu'il y a 8 fils matériels. Les 80 Mo du tableau
  passent par le même bus mémoire, et une somme attend la mémoire bien plus qu'elle ne calcule (leçon 6). Le
  meilleur gain (×1,4) est atteint à 100 000 éléments : le tableau (800 Kio) tient alors dans le L3 de la machine (6 Mio, leçon 6).

## Explication du code

| Élément | Rôle |
|---|---|
| `CountingWriter` | Compte les appels à `Write`. Sur un `*os.File`, chacun est un appel système `write`. |
| `WriteBuffered` | Le code naïf, derrière un `bufio.Writer`. Le `Flush` final est obligatoire, et son erreur doit être vérifiée : c'est souvent là que l'écriture échoue réellement (disque plein). |
| `AppendRec(dst, r)` | Construit la ligne dans `dst` sans `fmt`. L'appelant fournit le tampon et le réutilise (`line[:0]`). C'est la convention des fonctions `Append*` de la bibliothèque standard. |
| `var line [64]byte` dans `Render` | Un tableau local de taille fixe, qui reste sur la pile (leçon 2) : `AppendRec` n'alloue pas tant que la ligne y tient. |
| `RenderGrow` | `buf.Grow(len(recs) * 32)` : une estimation suffit. Si elle est trop basse, `bytes.Buffer` grandit normalement. |
| `RenderPooled` | `Get`, `Reset`, travail, puis `Put` seulement si le tampon n'est pas devenu géant. `send` doit avoir fini d'utiliser les octets avant de rendre la main. |
| `SumParallel` | Une goroutine par part, et chacune écrit **une seule fois** sa case de `res`. Il n'y a pas de course, et le faux partage est négligeable (8 écritures au total). |
| `total` dans les benchmarks parallèles | Un compteur **par goroutine**. Une variable globale partagée entre les goroutines d'un `RunParallel` fausserait la mesure par du faux partage, et serait une course. |

## Erreurs fréquentes

1. **Optimiser une partie qui fait 5 % du temps** sans faire le calcul d'Amdahl.
2. **Écrire ligne par ligne dans un fichier ou une connexion** sans `bufio`.
3. **Oublier le `Flush`**, ou ignorer son erreur.
4. **Utiliser un objet après l'avoir rendu au pool**, ou rendre à l'appelant des octets qui pointent dans un
   tampon du pool.
5. **Remettre au pool des tampons géants**, qui gardent la mémoire occupée.
6. **Mettre en pool de petits objets**, ou des objets qui ne sont pas temporaires.
7. **Paralléliser un petit travail**, ou un travail limité par la mémoire, en espérant ×8.
8. **`unsafe` pour gagner une copie.**

L'erreur 3 : avec un tampon, l'échec de l'écriture n'apparaît qu'au `Flush`. Un `defer bw.Flush()` le passe sous silence, et le fichier est tronqué sans que personne le sache.

#### Programme complet

```go
package main

import (
	"bufio"
	"errors"
	"fmt"
	"io"
)

// disk accepte cap octets, puis se déclare plein.
type disk struct{ free int }

var errFull = errors.New("plus de place sur le disque")

func (d *disk) Write(p []byte) (int, error) {
	n := min(len(p), d.free)
	d.free -= n
	if n < len(p) {
		return n, errFull
	}
	return n, nil
}

func exportBad(w io.Writer) error {
	bw := bufio.NewWriter(w)
	defer bw.Flush() // FAUTE : son erreur est perdue
	for i := range 100 {
		if _, err := fmt.Fprintln(bw, "ligne", i); err != nil {
			return err
		}
	}
	return nil
}

func exportGood(w io.Writer) error {
	bw := bufio.NewWriter(w)
	for i := range 100 {
		fmt.Fprintln(bw, "ligne", i) // après un échec, bufio garde l'erreur et n'écrit plus rien
	}
	return bw.Flush() // … et la rend ici : une seule vérification suffit
}

func main() {
	fmt.Println("defer bw.Flush() :", exportBad(&disk{free: 500}))
	fmt.Println("return bw.Flush():", exportGood(&disk{free: 500}))
	fmt.Println("avec la place    :", exportGood(&disk{free: 5000}))
}
```

Sortie :

```
defer bw.Flush() : <nil>
return bw.Flush(): plus de place sur le disque
avec la place    : <nil>
```

## Bonnes pratiques Go

- Un objectif chiffré, un profil, le calcul d'Amdahl, puis la modification, puis la mesure.
- `bufio.Writer`/`bufio.Reader` devant toute E/S faite par petits morceaux.
- Des fonctions `AppendX(dst []byte, …) []byte` pour les chemins chauds qui produisent des octets.
- `Grow`/`make(…, 0, n)` dès qu'une taille est estimable : le gain est souvent l'essentiel de celui d'un pool,
  sans ses risques.
- `sync.Pool` pour des tampons gros et fréquents en code concurrent, avec `Reset`, un plafond de taille, et
  des pointeurs.
- Paralléliser des morceaux de travail d'au moins quelques dizaines de microsecondes, et mesurer le gain réel.
- Garder une trace de chaque optimisation : le benchmark qui la justifie, dans le dépôt.

Une optimisation livrée avec ses preuves : l'ancienne version reste dans les tests, comme référence. Un test compare les deux, un autre fixe le nombre d'allocations.

#### Programme complet

```go
// Fichier : duration.go
package duration

import "strconv"

// Append ajoute « 1h05 » ou « 7 min » à dst (min : nombre de minutes, positif ou nul).
func Append(dst []byte, min int) []byte {
	if min < 60 {
		dst = strconv.AppendInt(dst, int64(min), 10)
		return append(dst, " min"...)
	}
	dst = strconv.AppendInt(dst, int64(min/60), 10)
	dst = append(dst, 'h')
	if min%60 < 10 {
		dst = append(dst, '0')
	}
	return strconv.AppendInt(dst, int64(min%60), 10)
}
```

```go
// Fichier : duration_test.go
package duration

import (
	"fmt"
	"testing"
)

// reference : la version d'origine, simple. Elle ne sert plus qu'ici.
func reference(min int) string {
	if min < 60 {
		return fmt.Sprintf("%d min", min)
	}
	return fmt.Sprintf("%dh%02d", min/60, min%60)
}

func TestSameAsReference(t *testing.T) {
	const upTo = 10_000
	for m := range upTo {
		if got, want := string(Append(nil, m)), reference(m); got != want {
			t.Fatalf("%d : %q, attendu %q", m, got, want)
		}
	}
	t.Logf("%d valeurs identiques, p. ex. %s et %s", upTo, Append(nil, 7), Append(nil, 65))
}

func TestNoAllocation(t *testing.T) {
	buf := make([]byte, 0, 32)
	if n := testing.AllocsPerRun(1000, func() { buf = Append(buf[:0], 65) }); n != 0 {
		t.Fatalf("%v allocations", n)
	}
}

func BenchmarkAppend(b *testing.B) {
	buf := make([]byte, 0, 32)
	for b.Loop() {
		buf = Append(buf[:0], 65)
	}
}

func BenchmarkReference(b *testing.B) {
	for b.Loop() {
		reference(65)
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestSameAsReference
    duration_test.go:23: 10000 valeurs identiques, p. ex. 7 min et 1h05
--- PASS: TestSameAsReference (0.00s)
=== RUN   TestNoAllocation
--- PASS: TestNoAllocation (0.00s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- Amdahl : le gain global est borné par la part du temps qu'on accélère.
- L'ordre : supprimer le travail, regrouper les E/S, réduire les allocations, réutiliser, paralléliser.
- `bufio` : ×3,3 sans changer le code d'écriture ; avec `Append*`, ×17 au total.
- `Grow` d'abord (×2), `sync.Pool` ensuite (×1,6 de plus), avec ses règles.
- Le parallélisme ne paie que pour un gros travail de calcul (×9 plus lent sur 1 000 éléments ; ×1,2 au
  plus sur un parcours limité par la mémoire).
- On s'arrête quand l'objectif est atteint, ou quand le profil est plat.

---

➡️ [Exercices](exercices.md)
