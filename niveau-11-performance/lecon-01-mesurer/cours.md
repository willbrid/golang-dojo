# Leçon 1 — Mesurer

> « Cette version est plus rapide » est une affirmation sur des **mesures**, et les mesures d'un
> programme sont bruitées : la même fonction, mesurée deux fois sur le même portable, a varié ici de
> 40 %. Une optimisation de 10 % « constatée » sur une seule exécution peut n'être que du bruit — ou
> masquer une régression. Cette leçon apprend à écrire des benchmarks qui mesurent ce qu'on croit
> mesurer, à quantifier le bruit, et à **comparer** deux versions avec un test statistique, comme le fait
> l'outil officiel `benchstat`.

## Objectifs

1. Écrire un benchmark correct avec `b.Loop`, et savoir ce qu'il mesure.
2. Lire `ns/op`, `B/op`, `allocs/op`.
3. Connaître les sources de bruit et les réduire.
4. Répéter les mesures (`-count`) et les résumer par la médiane et l'étendue.
5. Comparer deux séries par un test de rang, et conclure « pas de différence démontrée » quand c'est le cas.
6. Distinguer micro-benchmark et mesure de bout en bout.

## Explication

### Un benchmark correct

```go
func BenchmarkJoin(b *testing.B) {
	for b.Loop() {
		Join(parts)
	}
}
```

`b.Loop` (Go 1.24, N5 L6) fait tourner la boucle assez longtemps pour une mesure stable, n'inclut dans le
chronomètre que ce qui est **dans** la boucle (la préparation au-dessus est exclue), et empêche le
compilateur d'éliminer l'appel dont le résultat n'est pas utilisé. Les anciennes formes
(`for i := 0; i < b.N; i++`) restent valides mais demandent ces précautions à la main (`b.ResetTimer`,
affecter le résultat à une variable globale).

Ce qu'on mesure doit **ressembler** au cas réel : des données de taille et de forme réalistes, préparées hors
de la boucle, et le code écrit comme il le sera en production.

Pour empêcher l'élimination, `b.Loop` garde en vie les arguments et les résultats des appels, ainsi que les
variables affectées, **entre les accolades de la boucle**. Conséquence : écrire directement le calcul dans
`for b.Loop() { … }` peut le ralentir. La somme de 100 000 entiers y prend ici 155 µs, contre 60 µs quand la
même boucle est dans une fonction `sum` appelée depuis le benchmark (N9 L4). Mesurer donc un **appel de
fonction**, comme ci-dessus. (Avant Go 1.26, `b.Loop` empêchait aussi l'*inlining* de cet appel ; ce n'est plus
le cas.)

`testing.Benchmark` lance un benchmark depuis un programme ordinaire. On s'en sert pour compter combien de fois la **préparation** est exécutée, et pour voir si son temps entre dans la mesure.

#### Programme complet

```go
package main

import (
	"flag"
	"fmt"
	"testing"
	"time"
)

var setups int

func prepare() []int {
	setups++
	time.Sleep(30 * time.Millisecond) // une préparation coûteuse
	return make([]int, 1000)
}

func sum(xs []int) (t int) {
	for _, x := range xs {
		t += x
	}
	return t
}

func withLoop(b *testing.B) {
	xs := prepare()
	for b.Loop() {
		sum(xs)
	}
}

var sink int

func oldStyle(b *testing.B) { // correct aussi, mais toutes les précautions sont à la main
	xs := prepare()
	b.ResetTimer()
	for i := 0; i < b.N; i++ {
		sink = sum(xs)
	}
}

func setupMeasured(b *testing.B) { // FAUTE : la préparation est dans la boucle
	for b.Loop() {
		sum(prepare())
	}
}

func main() {
	testing.Init()
	flag.Set("test.benchtime", "100ms")
	for _, c := range []struct {
		name string
		f    func(*testing.B)
	}{{"b.Loop", withLoop}, {"b.N + ResetTimer", oldStyle}, {"préparation mesurée", setupMeasured}} {
		setups = 0
		r := testing.Benchmark(c.f)
		fmt.Printf("%-20s moins de 10 µs par tour : %-5t  préparation exécutée une seule fois : %t\n",
			c.name, r.NsPerOp() < 10_000, setups == 1)
	}
}
```

Sortie :

```
b.Loop               moins de 10 µs par tour : true   préparation exécutée une seule fois : true
b.N + ResetTimer     moins de 10 µs par tour : true   préparation exécutée une seule fois : false
préparation mesurée  moins de 10 µs par tour : false  préparation exécutée une seule fois : false
```

### Lire une ligne

```
BenchmarkConcat-8    26470    46421 ns/op    135328 B/op    198 allocs/op
```

- `-8` : la valeur de `GOMAXPROCS` (le nombre de processeurs utilisables) ;
- `26470` : le nombre d'itérations exécutées ;
- `ns/op` : le temps moyen par itération ;
- `B/op` et `allocs/op` (avec `-benchmem`) : la mémoire allouée **sur le tas** et le nombre d'allocations
  par itération. Ce sont souvent les chiffres les plus parlants, et ils sont **stables** : ils ne varient
  presque pas d'une exécution à l'autre, contrairement au temps.

Pour joindre 100 chaînes (mesuré) :

| Version | Temps (médiane) | Mémoire | Allocations |
|---|---|---|---|
| `s += p` | 45 840 ns | 135 328 o | 198 |
| `strings.Builder` | 1 942 ns | 3 312 o | 8 |
| `strings.Join` | 1 310 ns | 1 408 o | 1 |

`+=` recopie toute la chaîne à chaque tour (une nouvelle chaîne de plus en plus longue) ; `Builder` agrandit
un tampon en doublant sa capacité (8 allocations) ; `Join` calcule d'abord la taille totale et alloue
**une** fois.

`testing.BenchmarkResult` contient ce que la ligne affiche. À partir de là, un petit calcul dit ce que cela représente à un débit donné.

#### Programme complet

```go
package main

import (
	"fmt"
	"testing"
	"time"
)

func main() {
	r := testing.BenchmarkResult{ // les valeurs brutes derrière la ligne ci-dessus
		N:         26470,
		T:         26470 * 46421 * time.Nanosecond,
		MemAllocs: 26470 * 198,
		MemBytes:  26470 * 135328,
		Bytes:     1408,                                   // b.SetBytes(1408) : taille traitée par tour
		Extra:     map[string]float64{"morceaux/op": 100}, // b.ReportMetric(100, "morceaux/op")
	}
	fmt.Println("BenchmarkConcat-8", r.String(), r.MemString())
	fmt.Println("durée totale mesurée :", r.T.Round(time.Millisecond))

	const perSecond = 2000 // appels par seconde dans le service
	fmt.Printf("à %d appels/s : %.0f %% d'un processeur, %d Mio alloués par seconde\n", perSecond,
		float64(r.NsPerOp())*perSecond/1e9*100, r.AllocedBytesPerOp()*perSecond>>20)
}
```

Sortie :

```
BenchmarkConcat-8    26470	     46421 ns/op	  30.33 MB/s	       100.0 morceaux/op   135328 B/op	     198 allocs/op
durée totale mesurée : 1.229s
à 2000 appels/s : 9 % d'un processeur, 258 Mio alloués par seconde
```

### Le bruit

La même mesure de `Join`, dix fois de suite, a varié de 1 167 à 1 640 ns (±18 % autour de la médiane). Les
causes, sur une machine ordinaire :

- la **fréquence du processeur** varie (turbo, économie d'énergie, échauffement) — sur un portable, c'est
  souvent la première cause ;
- les **autres programmes** (navigateur, éditeur, indexation) et les interruptions du système ;
- le **ramasse-miettes** et l'ordonnanceur de Go eux-mêmes ;
- l'**état des caches** et l'alignement du code (deux binaires presque identiques peuvent différer de
  quelques pour cent pour une simple question de placement).

Réduire le bruit : machine au repos, sur secteur ; plusieurs exécutions (`-count 10`) ; une durée par mesure
suffisante (`-benchtime`) ; et, pour comparer, alterner ou répéter les séries plutôt que de mesurer A le
matin et B l'après-midi. On ne **supprime** pas le bruit : on le **quantifie**, et on en tient compte.

La même fonction mesurée vingt fois : le temps change à chaque fois, les allocations jamais.

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
	"strings"
	"testing"
	"time"
)

func main() {
	parts := strings.Fields(strings.Repeat("élément ", 100))
	var out string
	work := func() { out = strings.Join(parts, ",") }

	var times []time.Duration
	allocs := map[float64]int{}
	for range 20 {
		const n = 20_000
		start := time.Now()
		for range n {
			work()
		}
		times = append(times, time.Since(start)/n)
		allocs[testing.AllocsPerRun(100, work)]++
	}
	slices.Sort(times)
	fmt.Println("octets joints :", len(out))
	fmt.Println("20 temps identiques :", times[0] == times[19])
	fmt.Println("plus rapide ≤ médiane ≤ plus lente :", times[0] <= times[10] && times[10] <= times[19])
	fmt.Println("allocations par appel (valeur : nombre de séries) :", allocs)
}
```

Sortie :

```
octets joints : 999
20 temps identiques : false
plus rapide ≤ médiane ≤ plus lente : true
allocations par appel (valeur : nombre de séries) : map[1:20]
```

### Comparer : la médiane et un test de rang

Une moyenne est déformée par les valeurs extrêmes (une exécution perturbée par un processus de fond), et
les temps d'exécution ne suivent pas une loi normale : ils ont une « queue » vers le haut. D'où deux
choix, qui sont ceux de `benchstat` (l'outil officiel de l'équipe Go, `golang.org/x/perf/cmd/benchstat`) :

- résumer chaque série par sa **médiane** et son étendue ;
- comparer deux séries par un **test de Mann-Whitney** : il range toutes les mesures ensemble et regarde si
  celles d'une série sont systématiquement aux premiers rangs. La **p-valeur** est la probabilité
  d'observer un déséquilibre au moins aussi grand si les deux versions étaient en réalité identiques. Sous 0,05, on retient la
  différence ; au-dessus, on conclut « **pas de différence démontrée** » — ce qui n'est pas « pas de
  différence », mais « le bruit pourrait suffire à l'expliquer ».

L'exemple implémente ce calcul (quelques dizaines de lignes) et l'applique aux mesures ci-dessus. Le cas
le plus instructif est le premier : le **même** code mesuré deux fois donne des médianes de 1 310 et 1 277
ns, soit un « gain » de 2,5 % qui n'existe pas (p = 0,36). Sans le test, on aurait pu publier cette
« optimisation ».

En pratique : `go test -bench . -count 10 > avant.txt`, modification, `go test -bench . -count 10 >
apres.txt`, puis `benchstat avant.txt apres.txt` (installé par `go install
golang.org/x/perf/cmd/benchstat@latest`). Il affiche la médiane, l'intervalle de confiance, la variation
et la p-valeur, ou `~` quand la différence n'est pas significative.

Combien de mesures faut-il ? On fabrique des séries bruitées dont la **vraie** différence est connue, et on compte combien de fois le test la trouve. (L'effet inverse, trouver une différence qui n'existe pas, est l'exercice 5.)

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
	"math/rand/v2"
	"slices"
)

// pValue : test de Mann-Whitney, approximation normale, sans égalités (les tirages sont continus).
func pValue(a, b []float64) float64 {
	u := 0.0
	for _, x := range a {
		for _, y := range b {
			if x > y {
				u++
			}
		}
	}
	n, m := float64(len(a)), float64(len(b))
	z := (math.Abs(u-n*m/2) - 0.5) / math.Sqrt(n*m*(n+m+1)/12)
	return math.Erfc(max(z, 0) / math.Sqrt2)
}

// series : un temps de base, plus un bruit qui ne fait que RALENTIR (queue vers le haut).
func series(r *rand.Rand, n int, base float64) []float64 {
	s := make([]float64, n)
	for i := range s {
		s[i] = base * (1 + 0.08*r.ExpFloat64())
	}
	return s
}

func main() {
	// Pourquoi la médiane : une seule mesure perturbée.
	xs := []float64{100, 101, 99, 102, 100, 900}
	mean := 0.0
	for _, x := range xs {
		mean += x / float64(len(xs))
	}
	slices.Sort(xs)
	fmt.Printf("moyenne %.0f, médiane %.1f\n", mean, (xs[2]+xs[3])/2)

	r := rand.New(rand.NewPCG(1, 2))
	fmt.Println("part des cas où la différence est démontrée (p < 0,05) :")
	fmt.Println("mesures   gain réel 3 %   gain réel 10 %")
	for _, n := range []int{4, 10, 20, 50} {
		found := [2]int{}
		for i, gain := range []float64{0.03, 0.10} {
			for range 2000 {
				if pValue(series(r, n, 100), series(r, n, 100*(1-gain))) < 0.05 {
					found[i]++
				}
			}
		}
		fmt.Printf("%7d %13d %% %14d %%\n", n, found[0]/20, found[1]/20)
	}
}
```

Sortie :

```
moyenne 234, médiane 100.5
part des cas où la différence est démontrée (p < 0,05) :
mesures   gain réel 3 %   gain réel 10 %
      4             6 %             44 %
     10            22 %             89 %
     20            45 %             99 %
     50            81 %            100 %
```

### Micro et macro

Un micro-benchmark mesure une fonction isolée, dans des conditions idéales : données chaudes en cache, rien
d'autre ne tourne. Il est indispensable pour comparer deux implémentations, mais il ne dit pas si cette
fonction **compte** dans le service : un gain de 30 % sur une fonction qui représente 0,1 % du temps d'une
requête ne se verra jamais. Il faut aussi des mesures **de bout en bout** (un test de charge sur le service,
leçon 7) et des **profils** (leçons 4 et 5) pour savoir où le temps passe réellement.

#### Programme complet

```go
package main

import (
	"fmt"
	"time"
)

type phase struct {
	name string
	d    time.Duration
}

func total(ps []phase) (t time.Duration) {
	for _, p := range ps {
		t += p.d
	}
	return t
}

func main() {
	us := time.Microsecond
	request := []phase{{"réseau et HTTP", 300 * us}, {"requête SQL", 4000 * us}, {"JSON", 180 * us}, {"strings.Join", 2 * us}}
	before := total(request)
	for i, p := range request { // on rend CHAQUE phase 30 % plus rapide, une à la fois
		after := make([]phase, len(request))
		copy(after, request)
		after[i].d = p.d * 70 / 100
		fmt.Printf("−30 %% sur %-15s : %v → %v, soit −%.2f %% de bout en bout\n",
			p.name, before, total(after), float64(before-total(after))/float64(before)*100)
	}
}
```

Sortie :

```
−30 % sur réseau et HTTP  : 4.482ms → 4.392ms, soit −2.01 % de bout en bout
−30 % sur requête SQL     : 4.482ms → 3.282ms, soit −26.77 % de bout en bout
−30 % sur JSON            : 4.482ms → 4.428ms, soit −1.20 % de bout en bout
−30 % sur strings.Join    : 4.482ms → 4.4814ms, soit −0.01 % de bout en bout
```

## Exemple

Trois façons de joindre des chaînes, leurs benchmarks, puis un comparateur qui résume et compare les
séries mesurées (recopiées dans le programme pour que sa sortie soit reproductible).

```go
// Fichier : join.go
package join

import "strings"

// Concat : la version naïve, une nouvelle chaîne à chaque tour.
func Concat(parts []string) string {
	s := ""
	for i, p := range parts {
		if i > 0 {
			s += ","
		}
		s += p
	}
	return s
}

// Builder : un seul tampon, agrandi au besoin.
func Builder(parts []string) string {
	var b strings.Builder
	for i, p := range parts {
		if i > 0 {
			b.WriteByte(',')
		}
		b.WriteString(p)
	}
	return b.String()
}

// Join : la bibliothèque standard, qui calcule la taille totale d'abord.
func Join(parts []string) string { return strings.Join(parts, ",") }
```

```go
// Fichier : join_test.go
package join

import (
	"fmt"
	"testing"
)

var parts = func() []string {
	p := make([]string, 100)
	for i := range p {
		p[i] = fmt.Sprintf("élément-%d", i)
	}
	return p
}()

func BenchmarkConcat(b *testing.B) {
	for b.Loop() {
		Concat(parts)
	}
}

func BenchmarkBuilder(b *testing.B) {
	for b.Loop() {
		Builder(parts)
	}
}

func BenchmarkJoin(b *testing.B) {
	for b.Loop() {
		Join(parts)
	}
}
```

`go test -bench . -benchmem -count 10` produit dix lignes par benchmark ; les valeurs `ns/op` de deux telles
séries sont reprises ci-dessous.

```go
package main

import (
	"cmp"
	"fmt"
	"math"
	"slices"
)

// Les mesures de BenchmarkJoin, BenchmarkBuilder et BenchmarkConcat (ns/op), deux séries
// de 10 exécutions, recopiées telles quelles depuis la sortie de go test -count 10.
var (
	join1   = []float64{1176, 1167, 1203, 1640, 1308, 1204, 1534, 1464, 1531, 1311}
	join2   = []float64{1292, 1262, 1309, 1603, 1324, 1304, 1183, 1167, 1195, 1171}
	builder = []float64{2148, 2081, 1929, 1922, 2682, 2160, 1903, 1827, 1955, 1837}
	concat  = []float64{46421, 47018, 49277, 44390, 44682, 45266, 46240, 45662, 44757, 46019}
)

func median(xs []float64) float64 {
	s := slices.Sorted(slices.Values(xs))
	n := len(s)
	if n%2 == 1 {
		return s[n/2]
	}
	return (s[n/2-1] + s[n/2]) / 2
}

// mannWhitney rend la p-valeur bilatérale du test de Mann-Whitney (approximation normale) :
// la probabilité d'observer un tel écart de RANGS si les deux séries venaient de la même loi.
// Il ne suppose pas que les mesures suivent une loi normale — ce qu'elles ne font pas.
func mannWhitney(a, b []float64) float64 {
	type obs struct {
		v float64
		a bool
	}
	var all []obs
	for _, v := range a {
		all = append(all, obs{v, true})
	}
	for _, v := range b {
		all = append(all, obs{v, false})
	}
	slices.SortFunc(all, func(x, y obs) int { return cmp.Compare(x.v, y.v) })
	var ra float64 // somme des rangs de a (rang moyen en cas d'égalité)
	for i := 0; i < len(all); {
		j := i
		for j < len(all) && all[j].v == all[i].v {
			j++
		}
		rank := float64(i+j+1) / 2
		for k := i; k < j; k++ {
			if all[k].a {
				ra += rank
			}
		}
		i = j
	}
	n1, n2 := float64(len(a)), float64(len(b))
	u := ra - n1*(n1+1)/2
	mean, sd := n1*n2/2, math.Sqrt(n1*n2*(n1+n2+1)/12)
	z := (math.Abs(u-mean) - 0.5) / sd // correction de continuité
	return math.Erfc(z / math.Sqrt2)
}

func compare(name string, a, b []float64) {
	ma, mb := median(a), median(b)
	p := mannWhitney(a, b)
	verdict := fmt.Sprintf("%+.1f %%", (mb-ma)/ma*100)
	if p > 0.05 {
		verdict = "~ (pas de différence démontrée)"
	}
	fmt.Printf("%-22s %8.0f ns → %8.0f ns   p=%.3f   %s\n", name, ma, mb, p, verdict)
}

func main() {
	for _, s := range []struct {
		name string
		xs   []float64
	}{{"Join (série 1)", join1}, {"Join (série 2)", join2}, {"Builder", builder}, {"Concat", concat}} {
		fmt.Printf("%-15s médiane %7.0f ns   étendue %6.0f – %6.0f (±%2.0f %%)\n", s.name, median(s.xs),
			slices.Min(s.xs), slices.Max(s.xs), (slices.Max(s.xs)-slices.Min(s.xs))/2/median(s.xs)*100)
	}
	fmt.Println()
	compare("Join, série 1 → 2", join1, join2) // le MÊME code mesuré deux fois
	compare("Builder → Join", builder, join1)
	compare("Concat → Builder", concat, builder)
}
```

Sortie :

```
Join (série 1)  médiane    1310 ns   étendue   1167 –   1640 (±18 %)
Join (série 2)  médiane    1277 ns   étendue   1167 –   1603 (±17 %)
Builder         médiane    1942 ns   étendue   1827 –   2682 (±22 %)
Concat          médiane   45840 ns   étendue  44390 –  49277 (± 5 %)

Join, série 1 → 2          1310 ns →     1277 ns   p=0.364   ~ (pas de différence démontrée)
Builder → Join             1942 ns →     1310 ns   p=0.000   -32.6 %
Concat → Builder          45840 ns →     1942 ns   p=0.000   -95.8 %
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `parts` préparé hors des benchmarks | La préparation n'est pas mesurée. |
| `for b.Loop()` | Mesure, répétition et protection contre l'élimination de code. |
| Trois versions de la même fonction | Même résultat, coûts très différents : `B/op` et `allocs/op` l'expliquent. |
| `median` | Un résumé robuste aux valeurs extrêmes. |
| Étendue (±%) | Le bruit, chiffré : ±17 à ±22 % sur ce portable. |
| `mannWhitney` | Rangs, rang moyen en cas d'égalité, approximation normale avec correction de continuité ; `math.Erfc` donne la p-valeur bilatérale. |
| `p > 0.05` → `~` | La conclusion honnête : pas de différence démontrée. |
| « Join, série 1 → 2 » | Le même code : un écart apparent de 2,5 %, statistiquement nul. |
| « Concat → Builder » | −95,8 %, p ≈ 0 : une vraie différence, qu'aucun bruit n'explique. |

## Erreurs fréquentes

1. **Conclure sur une seule exécution.**
2. **Comparer des moyennes** sans regarder la dispersion.
3. **Mesurer la préparation** avec le code mesuré.
4. **Un benchmark que le compilateur peut éliminer** (résultat inutilisé, sans `b.Loop`).
5. **Des données irréalistes** (10 éléments quand la production en a 10 000, ou l'inverse).
6. **Mesurer A et B à des moments différents** sur une machine dont la charge change.
7. **Ignorer `allocs/op`**, souvent l'explication du temps.
8. **Optimiser une fonction sans savoir si elle compte** dans le temps total.

Une forme sournoise d'erreur 5 : la fonction mesurée **modifie** ses données. Dès le deuxième tour, on trie une slice déjà triée. On compte les comparaisons, qui, elles, ne dépendent pas de la machine.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"math/rand/v2"
	"slices"
)

func main() {
	const n = 10_000
	r := rand.New(rand.NewPCG(1, 2))
	data := make([]int, n)
	for i := range data {
		data[i] = r.IntN(1_000_000)
	}
	comparisons := 0
	sort := func(s []int) {
		slices.SortFunc(s, func(a, b int) int { comparisons++; return cmp.Compare(a, b) })
	}

	shared := slices.Clone(data)
	for lap := 1; lap <= 3; lap++ { // FAUTE : la même slice à chaque tour
		comparisons = 0
		sort(shared)
		fmt.Printf("même slice,  tour %d : %6d comparaisons\n", lap, comparisons)
	}
	for lap := 1; lap <= 3; lap++ { // CORRIGÉ : une copie fraîche (son coût est mesuré, mais il est petit)
		comparisons = 0
		sort(slices.Clone(data))
		fmt.Printf("copie neuve, tour %d : %6d comparaisons\n", lap, comparisons)
	}
}
```

Sortie :

```
même slice,  tour 1 : 139271 comparaisons
même slice,  tour 2 :  10011 comparaisons
même slice,  tour 3 :  10011 comparaisons
copie neuve, tour 1 : 139271 comparaisons
copie neuve, tour 2 : 139271 comparaisons
copie neuve, tour 3 : 139271 comparaisons
```

## Bonnes pratiques Go

- `b.Loop`, `-benchmem`, `-count 10` au minimum, machine au repos.
- Médiane et étendue ; comparaison par `benchstat` (ou un test de rang) ; conclure `~` sans gêne.
- Benchmarks avec des données réalistes, versionnés avec le code, relancés avant toute affirmation.
- `B/op` et `allocs/op` comme indicateurs stables ; le temps comme confirmation.
- Profils et tests de charge pour savoir quoi mesurer.

Puisque les allocations sont stables, un **test ordinaire** peut les surveiller : il échoue le jour où une modification en ajoute. Un seuil de temps, lui, échouerait au hasard.

#### Programme complet

```go
// Fichier : slug.go
package slug

import "strings"

// Make rend « Le Petit Prince » → « le-petit-prince ».
func Make(title string) string {
	var b strings.Builder
	b.Grow(len(title))
	dash := false
	for _, r := range strings.ToLower(title) {
		if r == ' ' {
			dash = b.Len() > 0
			continue
		}
		if dash {
			b.WriteByte('-')
			dash = false
		}
		b.WriteRune(r)
	}
	return b.String()
}
```

```go
// Fichier : slug_test.go
package slug

import "testing"

func TestMake(t *testing.T) {
	if got := Make(" Le Petit  Prince "); got != "le-petit-prince" {
		t.Fatalf("%q", got)
	}
}

// Budget : une allocation pour ToLower, une pour le Builder.
func TestMakeAllocs(t *testing.T) {
	const budget = 2
	got := testing.AllocsPerRun(1000, func() { Make("Le Petit Prince") })
	t.Logf("%v allocations par appel, budget %d", got, budget)
	if got > budget {
		t.Fatalf("budget dépassé : %v allocations", got)
	}
}

// Le temps, lui, se mesure ; il ne se teste pas.
func BenchmarkMake(b *testing.B) {
	b.ReportAllocs()
	for b.Loop() {
		Make("Le Petit Prince")
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestMake
--- PASS: TestMake (0.00s)
=== RUN   TestMakeAllocs
    slug_test.go:15: 2 allocations par appel, budget 2
--- PASS: TestMakeAllocs (0.00s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- Une mesure est bruitée : ici ±20 %. On la répète et on la résume par la médiane.
- `B/op` et `allocs/op` sont presque déterministes et expliquent souvent `ns/op`.
- On compare par un test statistique ; p > 0,05 = pas de différence démontrée.
- `benchstat` est l'outil standard pour cela.
- Un micro-benchmark dit **combien** ; un profil dit **où** ; un test de charge dit **si ça compte**.

---

➡️ [Exercices](exercices.md)
