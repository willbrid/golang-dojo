# Leçon 6 — Benchmarks

> « C'est plus rapide » est une affirmation qui se **mesure**. Le paquet `testing` contient un
> outil de mesure de performance aussi intégré que les tests : les benchmarks. Cette leçon
> apprend à en écrire de fiables avec `b.Loop` (Go 1.24), à lire leur sortie, et surtout à se
> méfier de ses propres mesures. Le niveau 11 ira plus loin (profilage) ; ici on pose la règle
> qui gouvernera toute la suite : **mesurer avant d'optimiser**.

## Objectifs

1. Écrire un benchmark avec `b.Loop` et le lancer.
2. Lire `ns/op`, `B/op`, `allocs/op`.
3. Éviter les pièges classiques : préparation mesurée, résultat éliminé par le compilateur, bruit.
4. Comparer deux versions avec plusieurs mesures et `benchstat`.

## Explication

### Un benchmark

```go
func BenchmarkSlug(b *testing.B) {
	for b.Loop() {
		Slug("Ça, c'est l'été !")
	}
}
```

- Dans un `_test.go`, une fonction `BenchmarkXxx(b *testing.B)`.
- Le corps à mesurer est dans une boucle `for b.Loop() { … }` : l'outil décide **combien de
  fois** l'exécuter pour obtenir une mesure stable (environ une seconde par défaut).
- `go test` ne lance **pas** les benchmarks par défaut. Il faut `-bench` :

```bash
go test -run '^$' -bench . -benchmem ./...
```

`-run '^$'` désactive les tests (aucun nom ne correspond à « vide ») ; `-bench .` lance tous les
benchmarks ; `-benchmem` ajoute les allocations.

Les temps affichés dans cette leçon ont été mesurés sur la machine de rédaction, avec des durées de mesure
raccourcies (`-benchtime`) : seuls les ordres de grandeur comptent.

#### Programme complet

```go
// Fichier : slug.go
package slug

import "strings"

func Slug(s string) string { return strings.Join(strings.Fields(strings.ToLower(s)), "-") }
```

```go
// Fichier : slug_test.go
package slug

import (
	"strings"
	"testing"
)

func TestSlug(t *testing.T) { // exécuté par « go test », pas les benchmarks
	if got := Slug("A b"); got != "a-b" {
		t.Errorf("Slug = %q", got)
	}
}

func BenchmarkSlug(b *testing.B) {
	for b.Loop() {
		Slug("Bonjour le Monde")
	}
}

func BenchmarkUpper(b *testing.B) { // -benchtime 1000x : exactement 1000 tours
	for b.Loop() {
		strings.ToUpper("bonjour")
	}
}
```

Sortie :

```
$ go test .
ok  	exemple	(cached)
$ go test -run '^$' -bench . -benchmem -benchtime 200ms .
goos: linux
goarch: amd64
pkg: exemple
cpu: Intel(R) Core(TM) i5-8265U CPU @ 1.60GHz
BenchmarkSlug-8    	  894786	       257.2 ns/op	      80 B/op	       3 allocs/op
BenchmarkUpper-8   	 5291601	        44.55 ns/op	       8 B/op	       1 allocs/op
PASS
ok  	exemple	0.005s
$ go test -run '^$' -bench Upper -benchtime 1000x .
goos: linux
goarch: amd64
pkg: exemple
cpu: Intel(R) Core(TM) i5-8265U CPU @ 1.60GHz
BenchmarkUpper-8   	    1000	        69.10 ns/op
PASS
ok  	exemple	0.005s
```

### `b.Loop` (Go 1.24) et l'ancienne forme `b.N`

Avant Go 1.24, on écrivait :

```go
for i := 0; i < b.N; i++ {
	Slug("…")
}
```

Cette forme a deux pièges que `b.Loop` supprime :

1. **La préparation était mesurée** si on oubliait `b.ResetTimer()` après elle. Avec `b.Loop`,
   tout ce qui précède la boucle est exclu automatiquement : la fonction de benchmark n'est
   exécutée **qu'une fois**, et seul le corps de la boucle est répété.
2. **Le compilateur pouvait supprimer l'appel** : si le résultat n'est pas utilisé et que la
   fonction n'a pas d'effet de bord, l'optimiseur a le droit de ne rien calculer, et l'on mesure
   une boucle vide (« 0.3 ns/op » est le signe classique). On contournait avec une variable
   globale « puits ». `b.Loop` empêche cette élimination : les arguments et les résultats des
   appels écrits dans son corps sont gardés vivants. (La condition doit s'écrire exactement
   `b.Loop()`.)

Tout le code neuf utilise `b.Loop`. On rencontre encore `b.N` partout.

Les trois premiers benchmarks mesurent un corps d'environ 1 ms précédé d'une préparation de 50 ms : seule la forme
`b.N` sans `ResetTimer` la compte. Les deux suivants mesurent un calcul dont le résultat est ignoré.

#### Programme complet

```go
package loop

import (
	"testing"
	"time"
)

func prepare() { time.Sleep(50 * time.Millisecond) }
func work()    { time.Sleep(time.Millisecond) }

var calls int // nombre d'exécutions de BenchmarkPrepN

func BenchmarkPrepN(b *testing.B) {
	calls++
	prepare() // comptée : pas de b.ResetTimer()
	for i := 0; i < b.N; i++ {
		work()
	}
	b.Logf("fonction exécutée %d fois ; b.N = %d", calls, b.N)
}

func BenchmarkPrepReset(b *testing.B) {
	prepare()
	b.ResetTimer()
	for i := 0; i < b.N; i++ {
		work()
	}
}

func BenchmarkPrepLoop(b *testing.B) {
	prepare() // jamais comptée, et exécutée une seule fois
	for b.Loop() {
		work()
	}
}

func square(n int) int { return n * n }

func BenchmarkUnusedN(b *testing.B) {
	for i := 0; i < b.N; i++ {
		square(i) // résultat inutilisé : le compilateur supprime le calcul
	}
}

func BenchmarkUnusedLoop(b *testing.B) {
	i := 0
	for b.Loop() {
		square(i) // gardé vivant
		i++
	}
}
```

Sortie :

```
$ go test -run '^$' -bench . -benchtime 100ms .
goos: linux
goarch: amd64
pkg: exemple
cpu: Intel(R) Core(TM) i5-8265U CPU @ 1.60GHz
BenchmarkPrepN-8        	      44	   2360500 ns/op
--- BENCH: BenchmarkPrepN-8
    loop_test.go:19: fonction exécutée 1 fois ; b.N = 1
    loop_test.go:19: fonction exécutée 2 fois ; b.N = 2
    loop_test.go:19: fonction exécutée 3 fois ; b.N = 3
    loop_test.go:19: fonction exécutée 4 fois ; b.N = 6
    loop_test.go:19: fonction exécutée 5 fois ; b.N = 12
    loop_test.go:19: fonction exécutée 6 fois ; b.N = 21
    loop_test.go:19: fonction exécutée 7 fois ; b.N = 33
    loop_test.go:19: fonction exécutée 8 fois ; b.N = 44
BenchmarkPrepReset-8    	     100	   1141354 ns/op
BenchmarkPrepLoop-8     	     100	   1130736 ns/op
BenchmarkUnusedN-8      	322644282	         0.4053 ns/op
BenchmarkUnusedLoop-8   	76022068	         1.946 ns/op
PASS
ok  	exemple	0.005s
```

### Lire la sortie

```
BenchmarkJoin/builder/n=1000-8   197860   6041 ns/op   6912 B/op   1 allocs/op
```

| Champ | Sens |
|---|---|
| `BenchmarkJoin/builder/n=1000` | nom, avec sous-benchmarks (`b.Run`, comme `t.Run`) |
| `-8` | `GOMAXPROCS` pendant la mesure |
| `197860` | nombre d'itérations exécutées |
| `6041 ns/op` | temps moyen par itération |
| `6912 B/op` | octets alloués sur le tas par itération |
| `1 allocs/op` | nombre d'allocations par itération |

Les deux dernières colonnes sont souvent **plus parlantes** que le temps : elles ne varient
presque pas d'une mesure à l'autre, et chaque allocation coûte du temps d'allocation **et** du travail
pour le ramasse-miettes (niveau 11). Réduire `allocs/op` est l'optimisation la plus fréquente.

Trois fonctions, trois profils d'allocation : aucune, une petite, une grosse par itération.
`b.ReportAllocs()` équivaut à `-benchmem` pour un seul benchmark, et `b.SetBytes` ajoute un débit en MB/s.

#### Programme complet

```go
package read

import (
	"bytes"
	"strconv"
	"testing"
)

func BenchmarkRead(b *testing.B) {
	data := bytes.Repeat([]byte("abcdefgh"), 512) // 4096 octets

	b.Run("sans allocation", func(b *testing.B) {
		b.ReportAllocs()
		b.SetBytes(int64(len(data)))
		for b.Loop() {
			bytes.Count(data, []byte("h"))
		}
	})
	b.Run("petite", func(b *testing.B) {
		b.ReportAllocs()
		for b.Loop() {
			strconv.Itoa(123456) // une chaîne de 6 octets, arrondie à 8
		}
	})
	b.Run("copie", func(b *testing.B) {
		b.ReportAllocs()
		b.SetBytes(int64(len(data)))
		for b.Loop() {
			bytes.Clone(data)
		}
	})
}
```

Sortie :

```
$ go test -run '^$' -bench . -benchtime 100ms .
goos: linux
goarch: amd64
pkg: exemple
cpu: Intel(R) Core(TM) i5-8265U CPU @ 1.60GHz
BenchmarkRead/sans_allocation-8         	 1583162	        77.27 ns/op	53009.88 MB/s	       0 B/op	       0 allocs/op
BenchmarkRead/petite-8                  	 2789626	        40.28 ns/op	       8 B/op	       1 allocs/op
BenchmarkRead/copie-8                   	   59616	      3753 ns/op	1091.32 MB/s	    4096 B/op	       1 allocs/op
PASS
ok  	exemple	0.005s
```

### Le bruit

Mesurer **cinq fois** le même code, sans rien changer, sur la machine de rédaction :

```
BenchmarkJoin/builder/n=1000-8   201925   5944 ns/op
BenchmarkJoin/builder/n=1000-8   206730   5759 ns/op
BenchmarkJoin/builder/n=1000-8   208368   6824 ns/op
BenchmarkJoin/builder/n=1000-8   165872   6670 ns/op
BenchmarkJoin/builder/n=1000-8   178180   6194 ns/op
```

De 5 759 à 6 824 ns : **18 % d'écart** sans aucune modification. Une « amélioration de 10 % »
mesurée une seule fois ne veut donc **rien dire**. Les causes : autres programmes, fréquence
variable du processeur (turbo, économie d'énergie, échauffement), placement en mémoire, cache.

Pour réduire le bruit : machine au repos, sur secteur, et **plusieurs mesures** (`-count=10`).

Le même code mesuré cinq fois ; le programme calcule lui-même l'écart entre la plus petite et la plus grande
valeur. `testing.Benchmark` lance un benchmark depuis un programme ordinaire.

#### Programme complet

```go
package main

import (
	"flag"
	"fmt"
	"slices"
	"strings"
	"testing"
)

func main() {
	testing.Init() // déclare les drapeaux -test.* ; sans cela, une seconde par mesure
	flag.Set("test.benchtime", "200ms")
	words := strings.Fields(strings.Repeat("mot ", 1000))
	var ns []int64
	var allocs []int64
	for range 5 {
		r := testing.Benchmark(func(b *testing.B) {
			b.ReportAllocs()
			for b.Loop() {
				strings.Join(words, ",")
			}
		})
		ns = append(ns, r.NsPerOp())
		allocs = append(allocs, r.AllocsPerOp())
	}
	lo, hi := slices.Min(ns), slices.Max(ns)
	fmt.Println("ns/op     :", ns)
	fmt.Printf("écart     : %d %%\n", (hi-lo)*100/lo)
	fmt.Println("allocs/op :", allocs) // stable, lui
}
```

Sortie :

```
ns/op     : [10646 9143 9029 9148 9053]
écart     : 17 %
allocs/op : [1 1 1 1 1]
```

### Comparer : `benchstat`

`benchstat` (module `golang.org/x/perf`) est l'outil officiel de comparaison :

```bash
go install golang.org/x/perf/cmd/benchstat@latest

go test -run '^$' -bench . -benchmem -count=10 ./join > avant.txt
# … modifier le code …
go test -run '^$' -bench . -benchmem -count=10 ./join > apres.txt
benchstat avant.txt apres.txt
```

Il affiche, pour chaque benchmark et chaque métrique, la **médiane** avant et après, l'écart
autour de la médiane (`± x %`), la variation (`-37.5 %`), et une **valeur p** (`p=0.000 n=10`) :
la probabilité d'observer un écart au moins aussi grand si les deux versions étaient en réalité
aussi rapides l'une que l'autre. Si la différence n'est pas statistiquement
significative, il affiche `~` au lieu d'un pourcentage : **on ne conclut rien**.

C'est la seule façon honnête de dire « c'est plus rapide ». Dans un projet open source, une
*pull request* d'optimisation sans sortie de `benchstat` est en général renvoyée.

Le programme refait, en réduit, ce que `benchstat` automatise : deux séries, une médiane chacune, et l'examen du
recouvrement des séries. Cette règle est grossière (avec trop peu de mesures, elle voit une différence là où il
n'y en a pas) : pour une vraie décision, utiliser `benchstat`.

#### Programme complet

```go
package main

import (
	"flag"
	"fmt"
	"slices"
	"strings"
	"testing"
)

func plus(ws []string) (s string) {
	for _, w := range ws {
		s += w
	}
	return s
}

func builder(ws []string) string {
	var b strings.Builder
	for _, w := range ws {
		b.WriteString(w)
	}
	return b.String()
}

// series mesure f n fois et rend les ns/op triés.
func series(n int, f func()) []int64 {
	var out []int64
	for range n {
		r := testing.Benchmark(func(b *testing.B) {
			for b.Loop() {
				f()
			}
		})
		out = append(out, r.NsPerOp())
	}
	slices.Sort(out)
	return out
}

func compare(name string, before, after []int64) {
	mb, ma := before[len(before)/2], after[len(after)/2]
	overlap := before[0] <= after[len(after)-1] && after[0] <= before[len(before)-1]
	if overlap {
		fmt.Printf("%-18s séries mêlées : on ne conclut rien\n", name)
		return
	}
	fmt.Printf("%-18s médiane %d → %d ns/op (%+d %%)\n", name, mb, ma, (ma-mb)*100/mb)
}

func main() {
	testing.Init()
	flag.Set("test.benchtime", "50ms")
	ws := slices.Repeat([]string{"mot"}, 200)
	a := series(9, func() { plus(ws) })
	b := series(9, func() { builder(ws) })
	c := series(9, func() { builder(ws) })
	compare("plus → builder", a, b)
	compare("builder → builder", b, c)
}
```

Sortie :

```
plus → builder     médiane 25137 → 1699 ns/op (-93 %)
builder → builder  séries mêlées : on ne conclut rien
```

### Les sous-benchmarks et les tailles

Une performance dépend de la **taille de l'entrée**. Un benchmark utile mesure plusieurs
tailles, avec `b.Run` :

```go
for _, n := range []int{10, 1000} {
	b.Run(fmt.Sprintf("n=%d", n), func(b *testing.B) { … })
}
```

Ce qui est 2× plus lent à n = 10 peut être 200× plus rapide à n = 1 000 : c'est la différence
entre un coût constant et une complexité (l'exemple ci-dessous le montre).

La recherche linéaire gagne sur une petite liste, la recherche dichotomique sur une grande.

#### Programme complet

```go
package find

import (
	"fmt"
	"slices"
	"testing"
)

func BenchmarkFind(b *testing.B) {
	for _, n := range []int{4, 64, 4096} {
		xs := make([]int, n)
		for i := range xs {
			xs[i] = 2 * i
		}
		target := xs[n-1] // le dernier : pire cas de la recherche linéaire
		b.Run(fmt.Sprintf("linéaire/n=%d", n), func(b *testing.B) {
			for b.Loop() {
				_ = slices.Index(xs, target)
			}
		})
		b.Run(fmt.Sprintf("dichotomie/n=%d", n), func(b *testing.B) {
			for b.Loop() {
				_, _ = slices.BinarySearch(xs, target)
			}
		})
	}
}
```

Sortie :

```
$ go test -run '^$' -bench . -benchtime 100ms .
goos: linux
goarch: amd64
pkg: exemple
cpu: Intel(R) Core(TM) i5-8265U CPU @ 1.60GHz
BenchmarkFind/linéaire/n=4-8          	20612904	         4.858 ns/op
BenchmarkFind/dichotomie/n=4-8        	23136110	         5.422 ns/op
BenchmarkFind/linéaire/n=64-8         	 5255746	        23.43 ns/op
BenchmarkFind/dichotomie/n=64-8       	15596330	         7.574 ns/op
BenchmarkFind/linéaire/n=4096-8       	   88240	      1334 ns/op
BenchmarkFind/dichotomie/n=4096-8     	10173518	        12.10 ns/op
PASS
ok  	exemple	0.005s
```

### Ce qu'un micro-benchmark ne dit pas

Un benchmark mesure du code **isolé**, avec des caches chauds et des données identiques à
chaque tour. Le gain mesuré peut disparaître dans le programme réel (où la fonction représente
0,1 % du temps). D'où l'ordre de travail du niveau 11 : **profiler** le programme réel pour
trouver ce qui compte, **puis** écrire un benchmark de cette partie, **puis** optimiser.

La même fonction de tri, mesurée sur une entrée toujours identique puis sur mille entrées différentes : dans le
premier cas, le processeur finit par prédire les branchements, et la mesure est trop flatteuse. Aucune des deux ne dit
quelle part du temps du programme réel ce tri représente.

#### Programme complet

```go
package micro

import (
	"math/rand/v2"
	"slices"
	"testing"
)

func inputs(n, size int) [][]int {
	rng := rand.New(rand.NewPCG(1, 2))
	out := make([][]int, n)
	for i := range out {
		out[i] = make([]int, size)
		for j := range out[i] {
			out[i][j] = rng.IntN(1000)
		}
	}
	return out
}

func benchSort(b *testing.B, in [][]int) {
	buf := make([]int, len(in[0]))
	i := 0
	for b.Loop() {
		copy(buf, in[i%len(in)])
		slices.Sort(buf)
		i++
	}
}

func BenchmarkSort(b *testing.B) {
	b.Run("toujours la même entrée", func(b *testing.B) { benchSort(b, inputs(1, 50)) })
	b.Run("mille entrées", func(b *testing.B) { benchSort(b, inputs(1000, 50)) })
}
```

Sortie :

```
$ go test -run '^$' -bench . -benchtime 200ms .
goos: linux
goarch: amd64
pkg: exemple
cpu: Intel(R) Core(TM) i5-8265U CPU @ 1.60GHz
BenchmarkSort/toujours_la_même_entrée-8           	  618535	       382.7 ns/op
BenchmarkSort/mille_entrées-8                     	  172032	      1355 ns/op
PASS
ok  	exemple	0.005s
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : join/join.go
// Package join assemble des mots de trois façons, pour les comparer.
package join

import "strings"

// Plus concatène avec +=.
func Plus(words []string) string {
	s := ""
	for i, w := range words {
		if i > 0 {
			s += ","
		}
		s += w
	}
	return s
}

// Builder utilise un strings.Builder préalloué.
func Builder(words []string) string {
	n := len(words)
	for _, w := range words {
		n += len(w)
	}
	var b strings.Builder
	b.Grow(n)
	for i, w := range words {
		if i > 0 {
			b.WriteByte(',')
		}
		b.WriteString(w)
	}
	return b.String()
}

// Join délègue à la bibliothèque standard.
func Join(words []string) string { return strings.Join(words, ",") }
```

```go
// Fichier : join/join_test.go
package join

import (
	"fmt"
	"testing"
)

func words(n int) []string {
	w := make([]string, n)
	for i := range w {
		w[i] = fmt.Sprintf("mot%d", i)
	}
	return w
}

// TestSame : avant de comparer des vitesses, vérifier que les trois font la même chose.
func TestSame(t *testing.T) {
	in := words(50)
	if Plus(in) != Join(in) || Builder(in) != Join(in) {
		t.Fatal("les trois implémentations divergent")
	}
}

func BenchmarkJoin(b *testing.B) {
	for _, n := range []int{10, 1000} {
		in := words(n) // préparation : hors de toute mesure
		for _, impl := range []struct {
			name string
			f    func([]string) string
		}{{"plus", Plus}, {"builder", Builder}, {"join", Join}} {
			b.Run(fmt.Sprintf("%s/n=%d", impl.name, n), func(b *testing.B) {
				for b.Loop() {
					impl.f(in)
				}
			})
		}
	}
}
```

Sortie de `go test -run '^$' -bench . -benchmem ./join` sur la machine de rédaction
(Intel i5-8265U, 8 cœurs logiques) :

```
BenchmarkJoin/plus/n=10-8         	 1922366	       620.6 ns/op	     584 B/op	      18 allocs/op
BenchmarkJoin/builder/n=10-8      	15268082	        84.26 ns/op	      64 B/op	       1 allocs/op
BenchmarkJoin/join/n=10-8         	11524382	       106.0 ns/op	      64 B/op	       1 allocs/op
BenchmarkJoin/plus/n=1000-8       	    1141	   1176745 ns/op	 7187041 B/op	    1998 allocs/op
BenchmarkJoin/builder/n=1000-8    	  197860	      6041 ns/op	    6912 B/op	       1 allocs/op
BenchmarkJoin/join/n=1000-8       	  142346	     10744 ns/op	    6912 B/op	       1 allocs/op
```

Et en retirant le `b.Grow(n)` de `Builder` (cinq mesures, n = 1 000) : environ **9 500 ns/op,
24 824 B/op, 14 allocs/op** au lieu de ~6 000 ns, 6 912 B et 1 allocation.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `TestSame` | Un benchmark d'une fonction **fausse** ne sert à rien : on vérifie d'abord l'équivalence. |
| `in := words(n)` avant `b.Run` | La préparation n'est jamais mesurée. Avec `b.Loop`, même placée dans la fonction du sous-benchmark mais avant la boucle, elle ne le serait pas non plus. |
| `b.Run("plus/n=10")` | Nom hiérarchique : `-bench 'Join/builder'` filtre une implémentation. |
| `plus` à n = 1 000 | 7 Mo alloués et 1 998 allocations **par appel** : la signature d'un coût quadratique (N4 L1). 200× plus lent que `builder`. |
| `builder` contre `join` | `builder` gagne ici… parce qu'il est **spécialisé** (séparateur d'un octet). L'écart (6 µs contre 11 µs) est réel, mais le gain ne justifierait presque jamais de remplacer `strings.Join`, plus lisible. |
| Sans `Grow` | 14 allocations : une première, puis 13 agrandissements du buffer (qui double tant qu'il est petit, puis grandit moins vite, N1 L6). Le `Grow` est l'optimisation **mesurée** qui compte ici. |

## Erreurs fréquentes

1. **Une mesure unique** présentée comme une preuve.
2. **Mesurer la préparation** (avec `b.N` sans `ResetTimer`).
3. **Résultat inutilisé éliminé par le compilateur** (forme `b.N`) : des `0.3 ns/op` suspects.
4. **Benchmarker du code faux** : pas de test d'équivalence.
5. **Une seule taille d'entrée.**
6. **Comparer des mesures prises sur des machines ou à des moments différents.**
7. **Optimiser sans profil** : gagner 50 % sur 0,1 % du temps total.
8. **Ignorer `allocs/op`**, qui est souvent la vraie explication.

La version « optimisée » est plus rapide… parce qu'elle est fausse. Sans le test d'équivalence, le benchmark
seul conduirait à la garder.

#### Programme complet

```go
package dedup

import (
	"slices"
	"testing"
)

// Dedup retire les doublons d'une liste, triée ou non.
func Dedup(xs []int) []int {
	s := slices.Clone(xs)
	slices.Sort(s)
	return slices.Compact(s)
}

// FastDedup « gagne » le tri… mais Compact ne retire que les doublons voisins.
func FastDedup(xs []int) []int { return slices.Compact(slices.Clone(xs)) }

var input = []int{5, 3, 5, 1, 3, 9, 1, 7, 5, 2, 8, 2}

func BenchmarkDedup(b *testing.B) {
	for b.Loop() {
		Dedup(input)
	}
}

func BenchmarkFastDedup(b *testing.B) {
	for b.Loop() {
		FastDedup(input)
	}
}

func TestSame(t *testing.T) { // 4. à écrire AVANT de comparer des vitesses
	got := FastDedup(input)
	slices.Sort(got)
	if want := Dedup(input); !slices.Equal(got, want) {
		t.Errorf("FastDedup = %v, attendu %v", got, want)
	}
}
```

Sortie :

```
$ go test -run '^$' -bench . -benchtime 100ms .
goos: linux
goarch: amd64
pkg: exemple
cpu: Intel(R) Core(TM) i5-8265U CPU @ 1.60GHz
BenchmarkDedup-8       	  839043	       142.8 ns/op
BenchmarkFastDedup-8   	 1673914	        71.85 ns/op
PASS
ok  	exemple	0.005s
$ go test .
--- FAIL: TestSame (0.00s)
    dedup_test.go:36: FastDedup = [1 1 2 2 3 3 5 5 5 7 8 9], attendu [1 2 3 5 7 8 9]
FAIL
FAIL	exemple	0.004s
FAIL
```

## Bonnes pratiques Go

- `for b.Loop()` dans tout benchmark neuf.
- `-benchmem` toujours ; `-count=10` pour comparer ; `benchstat` pour conclure.
- Plusieurs tailles d'entrée, en sous-benchmarks.
- Un test d'équivalence à côté de chaque benchmark comparatif.
- Machine au repos, mêmes conditions avant et après.
- Garder le code simple tant qu'une mesure ne prouve pas le contraire.

#### Programme complet

```go
// Fichier : repeat.go
// Package repeat fabrique des lignes répétées.
package repeat

import "strings"

func Simple(s string, n int) string { return strings.Repeat(s+"\n", n) }

// Manual évite la concaténation initiale ; vaut-elle sa complexité ?
func Manual(s string, n int) string {
	var b strings.Builder
	b.Grow(n * (len(s) + 1))
	for range n {
		b.WriteString(s)
		b.WriteByte('\n')
	}
	return b.String()
}
```

```go
// Fichier : repeat_test.go
package repeat

import (
	"fmt"
	"testing"
)

var impls = []struct {
	name string
	f    func(string, int) string
}{{"simple", Simple}, {"manual", Manual}}

func TestEquivalent(t *testing.T) {
	for _, n := range []int{0, 1, 7} {
		if a, b := Simple("ab", n), Manual("ab", n); a != b {
			t.Errorf("n=%d : %q et %q", n, a, b)
		}
	}
}

func BenchmarkRepeat(b *testing.B) {
	for _, n := range []int{1, 1000} {
		for _, im := range impls {
			b.Run(fmt.Sprintf("%s/n=%d", im.name, n), func(b *testing.B) {
				for b.Loop() {
					im.f("ligne", n)
				}
			})
		}
	}
}
```

Sortie :

```
$ go test .
ok  	exemple	(cached)
$ go test -run '^$' -bench . -benchmem -benchtime 50ms -count 2 .
goos: linux
goarch: amd64
pkg: exemple
cpu: Intel(R) Core(TM) i5-8265U CPU @ 1.60GHz
BenchmarkRepeat/simple/n=1-8         	 1556919	        36.31 ns/op	       8 B/op	       1 allocs/op
BenchmarkRepeat/simple/n=1-8         	 1877944	        31.94 ns/op	       8 B/op	       1 allocs/op
BenchmarkRepeat/manual/n=1-8         	 2108932	        27.53 ns/op	       8 B/op	       1 allocs/op
BenchmarkRepeat/manual/n=1-8         	 1995261	        29.63 ns/op	       8 B/op	       1 allocs/op
BenchmarkRepeat/simple/n=1000-8      	   52657	      1411 ns/op	    6152 B/op	       2 allocs/op
BenchmarkRepeat/simple/n=1000-8      	   36060	      1682 ns/op	    6152 B/op	       2 allocs/op
BenchmarkRepeat/manual/n=1000-8      	   10000	      6850 ns/op	    6144 B/op	       1 allocs/op
BenchmarkRepeat/manual/n=1000-8      	   10000	      6882 ns/op	    6144 B/op	       1 allocs/op
PASS
ok  	exemple	0.005s
```

## Ce que je dois retenir

- `func BenchmarkXxx(b *testing.B) { for b.Loop() { … } }`.
- `go test -run '^$' -bench . -benchmem`.
- `ns/op`, `B/op`, `allocs/op` — les allocations varient bien moins que le temps.
- Le bruit dépasse facilement 10 % : `-count=10` et `benchstat`.
- `~` dans `benchstat` = aucune différence démontrée.
- Mesurer, **puis** optimiser — jamais l'inverse.

---

➡️ [Exercices](exercices.md)
