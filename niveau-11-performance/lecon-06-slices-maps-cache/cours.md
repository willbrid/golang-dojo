# Leçon 6 — Slices, maps et cache

> Deux programmes qui font exactement les mêmes opérations peuvent différer d'un facteur 15, simplement
> parce que l'un lit la mémoire dans l'ordre et l'autre non. Un processeur moderne passe l'essentiel de son
> temps à **attendre la mémoire** : il la lit par lignes de 64 octets, garde les lignes récentes dans ses
> caches, et anticipe les lectures séquentielles. Cette leçon mesure ce que cela implique pour les slices
> et les maps de Go — préallocation, valeurs contre pointeurs, ordre de parcours, choix de la structure,
> disposition des champs, partage entre cœurs.

## Objectifs

1. Préallouer slices et maps quand la taille est connue, et mesurer le gain.
2. Préférer les données **contiguës** (slices de valeurs) aux données dispersées (pointeurs).
3. Parcourir la mémoire dans l'ordre où elle est rangée.
4. Choisir entre slice et map à partir d'une mesure, pas d'une règle apprise.
5. Comprendre l'alignement des champs et le faux partage.

## Explication

### Ce que fait le matériel

La mémoire principale est lente (de l'ordre de 100 ns par accès isolé). Le processeur la lit par **lignes de
cache** de 64 octets, conservées dans des caches de plus en plus grands et lents (L1 : quelques dizaines de
Kio, environ 1 ns ; L2 ; L3 : quelques Mio partagés). Deux conséquences :

- lire **un** octet amène ses 63 voisins dans le cache : lire ensuite les voisins est presque gratuit ;
- un parcours **séquentiel** est détecté et anticipé (*prefetching*) : les lignes suivantes arrivent avant
  qu'on les demande. Un parcours **aléatoire** (sauts de pointeur en pointeur) ne l'est pas.

Tout ce qui suit découle de ces deux faits. Mesuré sur la machine du cours (Intel i5-8265U, 8 fils), médiane
de trois exécutions.

Une même boucle suit la même quantité de « liens », d'abord dans l'ordre de la mémoire, puis au hasard. Chaque saut dépend du précédent : le processeur ne peut rien anticiper.

#### Programme complet

```go
package main

import (
	"fmt"
	"math/rand/v2"
	"slices"
	"time"
	"unsafe"
)

const n = 1 << 21 // 2 millions de cases de 64 octets : 128 Mio, bien plus que les caches

type line struct {
	next int32
	_    [60]byte // une case = une ligne de cache
}

func walk(cells []line) (steps int) {
	for i, first := int32(0), true; first || i != 0; first = false {
		i = cells[i].next
		steps++
	}
	return steps
}

func best(cells []line) time.Duration {
	var ds []time.Duration
	for range 3 {
		start := time.Now()
		if walk(cells) != n {
			panic("circuit incomplet")
		}
		ds = append(ds, time.Since(start))
	}
	return slices.Min(ds)
}

func main() {
	fmt.Println("une case occupe", unsafe.Sizeof(line{}), "octets")
	cells := make([]line, n)
	for i := range cells {
		cells[i].next = int32((i + 1) % n) // la case suivante
	}
	sequential := best(cells)

	order := rand.New(rand.NewPCG(1, 2)).Perm(n)
	for i, from := range order {
		cells[from].next = int32(order[(i+1)%n]) // un circuit au hasard, qui passe aussi partout
	}
	random := best(cells)
	fmt.Println("au hasard, au moins 5 fois plus lent :", random > 5*sequential)
}
```

Sortie :

```
une case occupe 64 octets
au hasard, au moins 5 fois plus lent : true
```

### Préallouer

`append` sur une slice pleine en alloue une **nouvelle**, plus grande (environ deux fois pour les petites,
moins pour les grandes), et y **recopie** tout. Une map qui grossit se réorganise de même.

| Opération (n éléments) | Sans préallocation | Avec | Gain |
|---|---|---|---|
| slice, `append` × 1 000 000 | 16,3 ms, 41,7 Mo, 38 allocations | 3,0 ms, 8,0 Mo, 1 allocation | ×5 |
| map, 100 000 insertions | 9,4 ms, 4,7 Mo, 532 allocations | 5,0 ms, 2,4 Mo, 258 allocations | ×1,9 |

Quand la taille finale est connue (ou bornée), `make([]T, 0, n)` et `make(map[K]V, n)`. Quand elle ne l'est
pas, une estimation suffit souvent. Et pour une slice destinée à être agrandie dans une boucle chaude, une
slice **réutilisée** (`s = s[:0]`) évite toute allocation (leçon 8).

Quand la taille exacte n'est pas connue, une estimation fait déjà l'essentiel. Et ajouter un **bloc** d'un coup (`append(s, xs...)`) ne coûte qu'un agrandissement.

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
	"testing"
)

const n = 10_000

var sink []int

func fill(s []int) {
	for i := range n {
		s = append(s, i)
	}
	sink = s
}

func main() {
	block := make([]int, n)
	reused := make([]int, 0, n)
	m := make(map[int]int)
	for _, c := range []struct {
		name string
		f    func()
	}{
		{"sans préallocation", func() { fill(nil) }},
		{"estimation trop basse (n/2)", func() { fill(make([]int, 0, n/2)) }},
		{"taille exacte", func() { fill(make([]int, 0, n)) }},
		{"slices.Grow", func() { fill(slices.Grow([]int(nil), n)) }},
		{"append d'un bloc", func() { sink = append([]int(nil), block...) }},
		{"slice réutilisée (s[:0])", func() { fill(reused[:0]) }},
		{"map vidée par clear, réutilisée", func() {
			clear(m) // garde la place déjà allouée
			for i := range n {
				m[i] = i
			}
		}},
	} {
		fmt.Printf("%-32s %2.0f allocation(s)\n", c.name, testing.AllocsPerRun(20, c.f))
	}
}
```

Sortie :

```
sans préallocation               16 allocation(s)
estimation trop basse (n/2)       4 allocation(s)
taille exacte                     1 allocation(s)
slices.Grow                       1 allocation(s)
append d'un bloc                  1 allocation(s)
slice réutilisée (s[:0])          0 allocation(s)
map vidée par clear, réutilisée   0 allocation(s)
```

### Contigu ou dispersé

Une `[]Book` range les livres **côte à côte** : la boucle lit la mémoire dans l'ordre. Une `[]*Book` range
des **pointeurs** côte à côte, mais chaque livre est ailleurs, alloué séparément ; si l'ordre des pointeurs
ne suit pas l'ordre en mémoire (ce qui arrive dès que les objets ont été créés, triés ou supprimés au fil de
l'eau), chaque accès est un saut.

| Somme d'un champ sur 1 000 000 livres de 32 octets | Temps |
|---|---|
| `[]Book` (valeurs) | 3,8 ms |
| `[]*Book` (pointeurs, ordre mélangé) | 15,6 ms (×4) |

S'y ajoute le coût pour le ramasse-miettes (leçon 3, E2) : un million de pointeurs à suivre contre un seul
objet sans pointeur. Slices de **valeurs** pour les grands ensembles ; pointeurs quand il faut partager ou
modifier un élément en place depuis plusieurs endroits, ou pour de très grosses structs qu'on ne veut pas
copier.

`container/list` alloue un maillon par élément, plus la valeur rangée dans un `any`. Quand les éléments doivent se suivre dans un ordre à eux, des **indices** dans une slice remplacent les pointeurs.

#### Programme complet

```go
package main

import (
	"container/list"
	"fmt"
	"slices"
	"time"
)

const n = 1_000_000

func best(f func() int) (time.Duration, int) {
	var ds []time.Duration
	sum := 0
	for range 5 {
		start := time.Now()
		sum = f()
		ds = append(ds, time.Since(start))
	}
	return slices.Min(ds), sum
}

// node : une liste chaînée rangée dans une slice ; next est un indice (−1 : fin).
type node struct {
	value int
	next  int32
}

func main() {
	l := list.New()
	s := make([]int, n)
	nodes := make([]node, n)
	for i := range n {
		l.PushBack(i)
		s[i] = i
		nodes[i] = node{i, int32(i + 1)}
	}
	nodes[n-1].next = -1

	tList, a := best(func() (t int) {
		for e := l.Front(); e != nil; e = e.Next() {
			t += e.Value.(int)
		}
		return t
	})
	tSlice, b := best(func() (t int) {
		for _, x := range s {
			t += x
		}
		return t
	})
	tIndex, c := best(func() (t int) {
		for i := int32(0); i >= 0; i = nodes[i].next {
			t += nodes[i].value
		}
		return t
	})
	fmt.Println("mêmes sommes :", a == b && b == c)
	fmt.Println("container/list au moins 3 fois plus lent que la slice   :", tList > 3*tSlice)
	fmt.Println("liste par indices plus rapide que container/list        :", tIndex < tList)
}
```

Sortie :

```
mêmes sommes : true
container/list au moins 3 fois plus lent que la slice   : true
liste par indices plus rapide que container/list        : true
```

### L'ordre de parcours

Un tableau à deux dimensions `[N][N]int32` est rangé **ligne par ligne**. Le parcourir ligne par ligne lit la
mémoire dans l'ordre ; colonne par colonne, chaque accès saute de N × 4 octets, donc d'une ligne de cache à une
autre.

| Somme de 2048 × 2048 `int32` | Temps |
|---|---|
| par lignes (`m[i][j]`, j varie le plus vite) | 3,7 ms |
| par colonnes (`m[i][j]`, i varie le plus vite) | 55,4 ms (×15) |

Même nombre d'opérations, même résultat. C'est la mesure la plus spectaculaire de cette leçon, et la règle la
plus simple : **la boucle intérieure parcourt l'indice qui varie le plus vite en mémoire**.

L'exemple classique : le produit de deux matrices. Il suffit d'échanger les deux boucles intérieures pour ne plus parcourir `b` par colonnes.

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
	"time"
)

const n = 512

type matrix [n][n]float64

func ijk(a, b, c *matrix) {
	for i := range n {
		for j := range n {
			t := 0.0
			for k := range n {
				t += a[i][k] * b[k][j] // b lu par COLONNE
			}
			c[i][j] = t
		}
	}
}

func ikj(a, b, c *matrix) {
	for i := range n {
		for k := range n {
			x := a[i][k]
			for j := range n {
				c[i][j] += x * b[k][j] // b et c lus par LIGNE
			}
		}
	}
}

func main() {
	a, b := new(matrix), new(matrix)
	for i := range n {
		for j := range n {
			a[i][j], b[i][j] = float64(i%7), float64(j%5)
		}
	}
	var results [2]*matrix
	var times [2]time.Duration
	for v, f := range []func(a, b, c *matrix){ijk, ikj} {
		var ds []time.Duration
		for range 3 {
			c := new(matrix)
			start := time.Now()
			f(a, b, c)
			ds = append(ds, time.Since(start))
			results[v] = c
		}
		times[v] = slices.Min(ds)
	}
	fmt.Println("même résultat :", *results[0] == *results[1])
	fmt.Println("i-k-j au moins 1,5 fois plus rapide que i-j-k :", 2*times[0] > 3*times[1])
}
```

Sortie :

```
même résultat : true
i-k-j au moins 1,5 fois plus rapide que i-j-k : true
```

### Slice ou map : mesurer

L'idée reçue veut qu'une petite slice parcourue linéairement batte une map. Mesuré, avec des clés `string` et
dans le pire cas pour la slice (l'élément cherché est le dernier) :

| Éléments | Recherche linéaire | Map |
|---|---|---|
| 4 | 17,4 ns | 12,9 ns |
| 8 | 35,4 ns | 14,6 ns |
| 16 | 34,0 ns | 11,7 ns |
| 64 | 264 ns | 18,6 ns |

Ici la map gagne **dès 4 éléments** : chaque comparaison de chaîne coûte, et les maps de Go (réécrites en
Go 1.24 sur le modèle des *Swiss tables*, une organisation par groupes qui compare plusieurs clés à la fois)
sont très rapides pour les petites tailles. Avec des clés entières et un élément trouvé tôt, la slice
gagnerait sans doute. Pas de règle : on mesure **avec ses clés et sa distribution réelle de recherches**. La
slice garde d'autres avantages : ordre déterministe, moins de mémoire, parcours rapide.

La vitesse n'est pas le seul critère. La même donnée, 1 000 paires, sous trois formes : la mémoire allouée, et l'ordre du parcours.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"slices"
	"testing"
)

type pair struct {
	key   int64
	value int64
}

const n = 1000

var (
	sinkS []pair
	sinkM map[int64]int64
)

func toSlice() {
	s := make([]pair, 0, n)
	for i := range int64(n) {
		s = append(s, pair{i * 7919 % 10007, i})
	}
	slices.SortFunc(s, func(a, b pair) int { return cmp.Compare(a.key, b.key) })
	sinkS = s
}

func toMap() {
	m := make(map[int64]int64, n)
	for i := range int64(n) {
		m[i*7919%10007] = i
	}
	sinkM = m
}

func main() {
	for _, c := range []struct {
		name string
		f    func()
	}{{"slice triée", toSlice}, {"map", toMap}} {
		r := testing.Benchmark(func(b *testing.B) {
			b.ReportAllocs()
			for b.Loop() {
				c.f()
			}
		})
		fmt.Printf("%-12s %2d Kio alloués pour %d Kio de données\n", c.name, r.AllocedBytesPerOp()>>10, n*16>>10)
	}

	// Chercher dans une slice triée : dichotomie, environ log2(n) comparaisons.
	comparisons := 0
	i, found := slices.BinarySearchFunc(sinkS, 7919, func(p pair, k int64) int {
		comparisons++
		return cmp.Compare(p.key, k)
	})
	fmt.Println("dichotomie :", found, sinkS[i].value, sinkM[7919], "en", comparisons, "comparaisons")

	first := func() (k int64) {
		for k = range sinkM {
			break
		}
		return k
	}
	different := false
	for k := first(); !different; { // l'ordre d'une map change d'un parcours à l'autre
		different = first() != k
	}
	fmt.Println("parcours : slice toujours triée, map dans un ordre variable :", different)
}
```

Sortie :

```
slice triée  16 Kio alloués pour 15 Kio de données
map          36 Kio alloués pour 15 Kio de données
dichotomie : true 1 1 en 11 comparaisons
parcours : slice toujours triée, map dans un ordre variable : true
```

### L'alignement des champs

Le compilateur aligne chaque champ selon son type (en 64 bits, un `int64` commence à une adresse multiple
de 8). Entre un
`bool` et un `int64`, il insère donc 7 octets de **rembourrage**.

```go
type Padded struct { A bool; B int64; C bool; D int64; E bool } // 40 octets (mesuré)
type Packed struct { B int64; D int64; A bool; C bool; E bool } // 24 octets
```

Même contenu, 40 % de mémoire en moins, donc plus d'éléments par ligne de cache. Ranger les champs du plus
grand au plus petit suffit. Ne vaut la peine que pour des structs présentes en très grand nombre ; l'analyseur
`fieldalignment` (de `golang.org/x/tools`) les signale.

Où sont les trous ? La réflexion (N9) donne la position de chaque champ.

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
)

type Padded struct {
	A bool
	B int64
	C bool
	D int64
	E bool
}

type Packed struct {
	B int64
	D int64
	A bool
	C bool
	E bool
}

type Tail struct { // un champ de taille nulle en DERNIER coûte, lui aussi
	N int64
	_ struct{}
}

func layout(v any) {
	t := reflect.TypeOf(v)
	fmt.Printf("%s : %d octets\n", t.Name(), t.Size())
	end := uintptr(0)
	for f := range t.Fields() {
		if gap := f.Offset - end; gap > 0 {
			fmt.Printf("   … %d octets perdus\n", gap)
		}
		fmt.Printf("  %2d : %s %s (%d)\n", f.Offset, f.Name, f.Type, f.Type.Size())
		end = f.Offset + f.Type.Size()
	}
	if gap := t.Size() - end; gap > 0 {
		fmt.Printf("   … %d octets perdus à la fin\n", gap)
	}
}

func main() {
	layout(Padded{})
	layout(Packed{})
	layout(Tail{})
	fmt.Println("pour 10 millions d'éléments :", 10_000_000*(reflect.TypeFor[Padded]().Size()-reflect.TypeFor[Packed]().Size())>>20, "Mio de différence")
}
```

Sortie :

```
Padded : 40 octets
   0 : A bool (1)
   … 7 octets perdus
   8 : B int64 (8)
  16 : C bool (1)
   … 7 octets perdus
  24 : D int64 (8)
  32 : E bool (1)
   … 7 octets perdus à la fin
Packed : 24 octets
   0 : B int64 (8)
   8 : D int64 (8)
  16 : A bool (1)
  17 : C bool (1)
  18 : E bool (1)
   … 5 octets perdus à la fin
Tail : 16 octets
   0 : N int64 (8)
   8 : _ struct {} (0)
   … 8 octets perdus à la fin
pour 10 millions d'éléments : 152 Mio de différence
```

### Le faux partage

Huit goroutines incrémentent chacune **son** compteur ; aucune donnée n'est partagée. Mais si les huit
compteurs (8 octets chacun) tiennent dans **une** ligne de cache de 64 octets, les cœurs se disputent cette
ligne : chaque écriture l'invalide dans les caches des autres.

| 8 goroutines × 1 000 000 incréments | Temps |
|---|---|
| `[8]int64` : une ligne de cache pour tous | 8,2 ms |
| chaque compteur rembourré à 64 octets | 2,1 ms (×4) |

C'est le **faux partage** (*false sharing*) : un partage matériel sans partage logique. Il n'apparaît pas dans
le code, ni dans le détecteur de *data races* (il n'y en a pas), seulement dans les mesures. Remède : séparer
les données écrites par des cœurs différents (rembourrage, ou un compteur local par goroutine fusionné à la
fin, ce qui est encore mieux).

Combien rembourrer ? 64 octets suffisent ici. Mais certains processeurs chargent les lignes **par paires**
(le préchargeur anticipe la ligne voisine), et le défi de cette leçon mesure, sur la même machine, des compteurs
atomiques encore ralentis ×2,7 avec 64 octets et libérés avec 128. C'est la valeur choisie par la bibliothèque
standard pour les caches par processeur de `sync.Pool` (« 128 mod (cache line size) = 0 », dit son code
source). Dans le doute : 128 octets, et une mesure.

Il ne se voit pas dans le code, mais il se **calcule** : deux variables se gênent si leurs adresses tombent dans la même ligne de 64 octets.

#### Programme complet

```go
package main

import (
	"fmt"
	"unsafe"
)

const lineSize = 64

type worker struct { // 24 octets : utile, mais mal aligné pour un usage concurrent
	done, errors, bytes int64
}

type isolated struct {
	worker
	_ [128 - unsafe.Sizeof(worker{})%128]byte
}

// conflicts compte les paires d'éléments voisins qui ont au moins une ligne en commun.
func conflicts(n int, size uintptr, base uintptr) (c int) {
	for i := range n - 1 {
		lastOfI := (base + uintptr(i+1)*size - 1) / lineSize
		firstOfNext := (base + uintptr(i+1)*size) / lineSize
		if lastOfI == firstOfNext {
			c++
		}
	}
	return c
}

func main() {
	a := make([]worker, 8)
	b := make([]isolated, 8)
	fmt.Printf("[]worker   : %3d octets par élément, des voisins partagent une ligne : %t\n",
		unsafe.Sizeof(a[0]), conflicts(len(a), unsafe.Sizeof(a[0]), uintptr(unsafe.Pointer(&a[0]))) > 0)
	// Pour isolated, seule la partie utile est écrite : on compare les 24 octets de tête.
	used := unsafe.Sizeof(worker{})
	c := 0
	for i := range len(b) - 1 {
		end := (uintptr(unsafe.Pointer(&b[i])) + used - 1) / lineSize
		next := uintptr(unsafe.Pointer(&b[i+1])) / lineSize
		if end == next {
			c++
		}
	}
	fmt.Printf("[]isolated : %3d octets par élément, des voisins partagent une ligne : %t\n", unsafe.Sizeof(b[0]), c > 0)
}
```

Sortie :

```
[]worker   :  24 octets par élément, des voisins partagent une ligne : true
[]isolated : 128 octets par élément, des voisins partagent une ligne : false
```

### Quand ne pas s'en soucier

Ces effets comptent dans les **boucles chaudes** sur de **grands** volumes. Pour une liste de 20 éléments
dans un handler HTTP, ni l'ordre des champs ni la préallocation ne se verront jamais face au réseau. Le profil
(leçons 4 et 5) dit où cela compte.

Vingt éléments, dans une requête qui attend une base de données pendant 2 ms : le gain de la préallocation est réel, et invisible.

#### Programme complet

```go
package main

import (
	"flag"
	"fmt"
	"testing"
	"time"
)

type loan struct{ ID, Member, Book int64 }

var sink []loan

func build(capacity int) {
	s := make([]loan, 0, capacity)
	for i := range int64(20) {
		s = append(s, loan{i, i, i})
	}
	sink = s
}

func main() {
	testing.Init()
	flag.Set("test.benchtime", "200ms")
	measure := func(capacity int) time.Duration {
		return time.Duration(testing.Benchmark(func(b *testing.B) {
			for b.Loop() {
				build(capacity)
			}
		}).NsPerOp())
	}
	grow, exact := measure(0), measure(20)
	const request = 2 * time.Millisecond
	fmt.Println("préallouer est plus rapide          :", exact < grow)
	fmt.Println("gain inférieur à 0,1 % de la requête :", grow-exact < request/1000)
}
```

Sortie :

```
préallouer est plus rapide          : true
gain inférieur à 0,1 % de la requête : true
```

## Exemple

Les six mesures, en une série de benchmarks. Les tableaux ci-dessus en sont les résultats.

```go
// Fichier : mem.go
// Package mem : ce que coûtent vraiment les structures de données.
package mem

import (
	"math/rand/v2"
	"sync"
)

// --- 1. Préallouer ---

func AppendGrow(n int) []int {
	var s []int
	for i := range n {
		s = append(s, i)
	}
	return s
}

func AppendPrealloc(n int) []int {
	s := make([]int, 0, n)
	for i := range n {
		s = append(s, i)
	}
	return s
}

func MapGrow(n int) map[int]int {
	m := map[int]int{}
	for i := range n {
		m[i] = i
	}
	return m
}

func MapPrealloc(n int) map[int]int {
	m := make(map[int]int, n)
	for i := range n {
		m[i] = i
	}
	return m
}

// --- 2. Valeurs contiguës ou pointeurs dispersés ---

type Book struct {
	ID    int64
	Price int64
	Pages int64
	Year  int64
}

func Values(n int) []Book {
	s := make([]Book, n)
	for i := range s {
		s[i] = Book{ID: int64(i), Price: int64(i % 100)}
	}
	return s
}

// Pointers alloue chaque livre séparément, puis mélange l'ordre : les objets sont dispersés.
func Pointers(n int) []*Book {
	s := make([]*Book, n)
	for i := range s {
		s[i] = &Book{ID: int64(i), Price: int64(i % 100)}
	}
	rng := rand.New(rand.NewPCG(1, 2))
	rng.Shuffle(n, func(i, j int) { s[i], s[j] = s[j], s[i] })
	return s
}

func SumValues(s []Book) (t int64) {
	for i := range s {
		t += s[i].Price
	}
	return
}

func SumPointers(s []*Book) (t int64) {
	for _, b := range s {
		t += b.Price
	}
	return
}

// --- 3. Parcours par lignes ou par colonnes ---

const N = 2048

type Matrix [N][N]int32

func SumRows(m *Matrix) (t int64) {
	for i := range N {
		for j := range N {
			t += int64(m[i][j])
		}
	}
	return
}

func SumCols(m *Matrix) (t int64) {
	for j := range N {
		for i := range N {
			t += int64(m[i][j])
		}
	}
	return
}

// --- 4. Petite slice ou map ---

type kv struct {
	k string
	v int
}

func FindSlice(s []kv, k string) int {
	for _, e := range s {
		if e.k == k {
			return e.v
		}
	}
	return -1
}

// --- 5. Alignement des champs ---

type Padded struct {
	A bool
	B int64
	C bool
	D int64
	E bool
}

type Packed struct {
	B int64
	D int64
	A bool
	C bool
	E bool
}

// --- 6. Faux partage ---

type counters struct{ n [8]int64 } // 8 compteurs dans la même ligne de cache de 64 octets

type paddedCounter struct {
	n int64
	_ [56]byte // chaque compteur occupe sa propre ligne de cache
}

func CountShared(workers, per int) int64 {
	var c counters
	var wg sync.WaitGroup
	for w := range workers {
		wg.Go(func() {
			for range per {
				c.n[w]++
			}
		})
	}
	wg.Wait()
	var t int64
	for _, x := range c.n {
		t += x
	}
	return t
}

func CountPadded(workers, per int) int64 {
	var c [8]paddedCounter
	var wg sync.WaitGroup
	for w := range workers {
		wg.Go(func() {
			for range per {
				c[w].n++
			}
		})
	}
	wg.Wait()
	var t int64
	for _, x := range c {
		t += x.n
	}
	return t
}
```

```go
// Fichier : mem_test.go
package mem

import (
	"fmt"
	"testing"
	"unsafe"
)

var (
	sinkS []int
	sinkM map[int]int
	sinkI int64
	sinkN int
)

func BenchmarkAppend(b *testing.B) {
	b.Run("grow", func(b *testing.B) {
		for b.Loop() {
			sinkS = AppendGrow(1_000_000)
		}
	})
	b.Run("prealloc", func(b *testing.B) {
		for b.Loop() {
			sinkS = AppendPrealloc(1_000_000)
		}
	})
}

func BenchmarkMap(b *testing.B) {
	b.Run("grow", func(b *testing.B) {
		for b.Loop() {
			sinkM = MapGrow(100_000)
		}
	})
	b.Run("prealloc", func(b *testing.B) {
		for b.Loop() {
			sinkM = MapPrealloc(100_000)
		}
	})
}

func BenchmarkSum(b *testing.B) {
	vals, ptrs := Values(1_000_000), Pointers(1_000_000)
	b.Run("valeurs", func(b *testing.B) {
		for b.Loop() {
			sinkI = SumValues(vals)
		}
	})
	b.Run("pointeurs", func(b *testing.B) {
		for b.Loop() {
			sinkI = SumPointers(ptrs)
		}
	})
}

func BenchmarkMatrix(b *testing.B) {
	m := new(Matrix)
	b.Run("lignes", func(b *testing.B) {
		for b.Loop() {
			sinkI = SumRows(m)
		}
	})
	b.Run("colonnes", func(b *testing.B) {
		for b.Loop() {
			sinkI = SumCols(m)
		}
	})
}

func BenchmarkLookup(b *testing.B) {
	for _, n := range []int{4, 8, 16, 64} {
		s := make([]kv, n)
		m := make(map[string]int, n)
		for i := range n {
			k := fmt.Sprintf("clé-%d", i)
			s[i], m[k] = kv{k, i}, i
		}
		target := s[n-1].k // le pire cas pour la slice : le dernier élément
		b.Run(fmt.Sprintf("slice-%d", n), func(b *testing.B) {
			for b.Loop() {
				sinkN = FindSlice(s, target)
			}
		})
		b.Run(fmt.Sprintf("map-%d", n), func(b *testing.B) {
			for b.Loop() {
				sinkN = m[target]
			}
		})
	}
}

func BenchmarkFalseSharing(b *testing.B) {
	b.Run("partage", func(b *testing.B) {
		for b.Loop() {
			sinkI = CountShared(8, 1_000_000)
		}
	})
	b.Run("rembourre", func(b *testing.B) {
		for b.Loop() {
			sinkI = CountPadded(8, 1_000_000)
		}
	})
}

func TestSizes(t *testing.T) {
	t.Logf("Padded=%d octets, Packed=%d octets", unsafe.Sizeof(Padded{}), unsafe.Sizeof(Packed{}))
}
```

```sh
go test -run Sizes -v          # Padded=40 octets, Packed=24 octets
go test -bench . -benchmem -count 3
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `AppendPrealloc` : `make([]int, 0, n)` | Une allocation au lieu de 38, et aucune recopie. |
| `MapPrealloc` : `make(map[int]int, n)` | La map ne se réorganise pas en grandissant. |
| `Pointers` mélange l'ordre | Reproduit la situation réelle d'objets créés et réordonnés au fil de l'eau. |
| `SumRows` / `SumCols` | Même calcul, ordre d'accès différent : ×15. |
| `FindSlice` cherche le **dernier** élément | Le pire cas pour la slice ; à adapter à sa distribution réelle. |
| `unsafe.Sizeof` | Mesure la taille réelle, rembourrage compris. |
| `paddedCounter` avec `_ [56]byte` | 8 + 56 = 64 octets : un compteur par ligne de cache. |
| `wg.Go` (N6 L5) | Les huit goroutines tournent vraiment en parallèle (8 fils). |

## Erreurs fréquentes

1. **Ne pas préallouer** une slice dont la taille est connue.
2. **Des slices de pointeurs** pour de grands ensembles de petites structs.
3. **Parcourir un tableau à deux dimensions par colonnes.**
4. **Appliquer une règle** (« petite slice > map ») sans mesurer avec ses données.
5. **Des compteurs par goroutine côte à côte** dans un tableau partagé.
6. **Réordonner les champs de toutes les structs** « pour la performance », au détriment de la lisibilité, là
   où cela ne compte pas.

Une slice de valeurs a son piège : `for _, x := range s` **copie** chaque élément. Pour de grosses structs, c'est du temps perdu ; et modifier `x` ne modifie rien.

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
	"time"
)

type big struct {
	Price int
	Body  [1 << 10]byte // 1 Kio
}

//go:noinline
func price(b big) int { return b.Price } // reçoit une copie

//go:noinline
func pricePtr(b *big) int { return b.Price }

func best(f func()) time.Duration {
	var ds []time.Duration
	for range 5 {
		start := time.Now()
		f()
		ds = append(ds, time.Since(start))
	}
	return slices.Min(ds)
}

func main() {
	s := make([]big, 20_000)
	for _, x := range s {
		x.Price = 10 // modifie la copie
	}
	fmt.Println("après range par valeur :", s[0].Price)
	for i := range s {
		s[i].Price = 10
	}
	fmt.Println("après range par indice :", s[0].Price)

	n := 0
	copies := best(func() {
		for _, x := range s {
			n += price(x)
		}
	})
	index := best(func() {
		for i := range s {
			n += pricePtr(&s[i])
		}
	})
	fmt.Println("par indice, au moins 3 fois plus rapide :", copies > 3*index, n > 0)
}
```

Sortie :

```
après range par valeur : 0
après range par indice : 10
par indice, au moins 3 fois plus rapide : true true
```

## Bonnes pratiques Go

- `make([]T, 0, n)`, `make(map[K]V, n)` quand n est connu ou estimable.
- Slices de valeurs pour les grands ensembles ; indices plutôt que pointeurs entre éléments.
- La boucle intérieure suit l'ordre de la mémoire.
- Choisir slice ou map par un benchmark avec les vraies clés.
- Champs du plus grand au plus petit pour les structs nombreuses.
- Données écrites par des cœurs différents : séparées (ou locales, puis fusionnées).

Quand une boucle chaude ne lit qu'**un** champ, séparer les champs chauds des champs froids : chaque ligne de cache lue ne contient alors que des données utiles.

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
	"time"
)

const n = 1_000_000

type product struct { // 128 octets : deux lignes de cache par produit
	Price int64
	Cold  [15]int64 // description, dates… rarement lus
}

// catalog : les champs chauds dans leur propre slice, au même indice.
type catalog struct {
	prices []int64
	cold   [][15]int64
}

func best(f func() int64) (time.Duration, int64) {
	var ds []time.Duration
	var sum int64
	for range 5 {
		start := time.Now()
		sum = f()
		ds = append(ds, time.Since(start))
	}
	return slices.Min(ds), sum
}

func main() {
	ps := make([]product, n)
	c := catalog{prices: make([]int64, n), cold: make([][15]int64, n)}
	for i := range ps {
		ps[i].Price, c.prices[i] = int64(i), int64(i)
	}
	together, a := best(func() (t int64) {
		for i := range ps {
			t += ps[i].Price
		}
		return t
	})
	split, b := best(func() (t int64) {
		for _, p := range c.prices {
			t += p
		}
		return t
	})
	fmt.Println("même somme :", a == b)
	fmt.Println("mémoire parcourue :", n*128>>20, "Mio contre", n*8>>20, "Mio")
	fmt.Println("champs séparés, au moins 3 fois plus rapide :", together > 3*split)
}
```

Sortie :

```
même somme : true
mémoire parcourue : 122 Mio contre 7 Mio
champs séparés, au moins 3 fois plus rapide : true
```

## Ce que je dois retenir

- Le processeur lit par lignes de 64 octets et anticipe les accès séquentiels : la localité est reine.
- Préallouer évite allocations et recopies (×5 mesuré pour une slice).
- Contigu bat dispersé (×4) ; l'ordre de parcours peut coûter ×15.
- Slice ou map : on mesure ; ici la map gagne dès 4 clés `string`.
- Le faux partage ralentit des goroutines qui ne partagent rien logiquement (×4).

---

➡️ [Exercices](exercices.md)
