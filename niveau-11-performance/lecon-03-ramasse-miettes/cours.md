# Leçon 3 — Le ramasse-miettes

> Go libère la mémoire tout seul : un ramasse-miettes (*garbage collector*, GC) parcourt régulièrement
> les objets encore utilisés et récupère les autres. Ce confort a un prix, payé en **temps processeur** et
> en **mémoire**, et ce prix se règle. Avec deux variables d'environnement (`GOGC`, `GOMEMLIMIT`), le même
> programme mesuré ici passe de 3 s à 0,9 s — ou s'effondre à 10 s. Cette leçon explique le fonctionnement
> du GC de Go, ce qu'il coûte, comment le lire et comment le régler.

## Objectifs

1. Comprendre le principe du GC de Go : concurrent, marquage tricolore, sans compactage.
2. Savoir quand un cycle se déclenche (`GOGC`) et ce que fait une limite mémoire (`GOMEMLIMIT`).
3. Lire `GODEBUG=gctrace=1` et mesurer avec `runtime/metrics`.
4. Connaître le vrai coût du GC : le temps processeur, pas les pauses.
5. Situer les nouveautés activées par défaut en Go 1.27, et mesurer leur effet.

## Explication

### Ce que fait le GC

Le GC de Go est un collecteur **par marquage et balayage**, **concurrent** :

1. **Marquage.** En partant des **racines** (variables globales, piles de toutes les goroutines), il suit
   chaque pointeur et marque les objets atteignables. L'algorithme est dit **tricolore** : blanc (pas
   encore vu), gris (vu, mais ses pointeurs restent à suivre), noir (vu, et tous ses pointeurs suivis). À la
   fin, les objets restés blancs sont inatteignables.
2. **Balayage.** La mémoire des objets blancs est rendue à l'allocateur.

Le marquage se fait **pendant** que le programme continue de tourner. Pour que le programme ne cache pas
un objet au collecteur en déplaçant un pointeur pendant le marquage, une **barrière d'écriture** est
activée : chaque écriture de pointeur prévient le GC. Il n'y a que deux **pauses** très courtes (*stop the
world*), au début et à la fin du marquage : mesurées ici, de l'ordre de **0,1 à 0,4 ms**.

Le GC de Go **ne déplace pas** les objets (pas de compactage) et n'est **pas générationnel** (il ne traite
pas à part les objets jeunes). D'où l'importance de l'analyse d'échappement (leçon 2) : un objet qui reste
sur la pile n'est jamais vu par le GC.

Un marqueur tricolore en miniature. On y voit une boucle d'objets inutiles récupérée sans difficulté, puis ce qui arrive quand le programme déplace un pointeur **pendant** le marquage, avec et sans barrière d'écriture.

#### Programme complet

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

type heap struct {
	refs    map[string][]string // objet → objets qu'il référence
	color   map[string]string   // absent = blanc
	grey    []string
	barrier bool
}

func (h *heap) shade(o string) {
	if h.color[o] == "" {
		h.color[o] = "gris"
		h.grey = append(h.grey, o)
	}
}

// step noircit un objet gris, et grise ceux qu'il référence.
func (h *heap) step() bool {
	if len(h.grey) == 0 {
		return false
	}
	o := h.grey[0]
	h.grey = h.grey[1:]
	for _, r := range h.refs[o] {
		h.shade(r)
	}
	h.color[o] = "noir"
	return true
}

// move : le PROGRAMME retire la référence from→x et la range dans to.
func (h *heap) move(x, from, to string) {
	h.refs[from] = slices.DeleteFunc(h.refs[from], func(s string) bool { return s == x })
	h.refs[to] = append(h.refs[to], x)
	if h.barrier {
		h.shade(x) // la barrière prévient le GC
	}
}

func run(barrier bool, mutate bool) []string {
	h := &heap{barrier: barrier, color: map[string]string{}, refs: map[string][]string{
		"racine": {"a", "b"}, "a": {}, "b": {"x"}, "x": {},
		"mort1": {"mort2"}, "mort2": {"mort1"}, // un cycle, mais plus personne n'y mène
	}}
	h.shade("racine")
	h.step() // racine est noire ; a et b sont gris
	h.step() // a est noir : le GC n'y reviendra pas
	if mutate {
		h.move("x", "b", "a") // x passe de b (gris) à a (noir)
	}
	for h.step() {
	}
	var white []string
	for _, o := range slices.Sorted(maps.Keys(h.refs)) {
		if h.color[o] == "" {
			white = append(white, o)
		}
	}
	return white
}

func main() {
	fmt.Println("programme immobile           → récupérés :", run(false, false))
	fmt.Println("x déplacé, sans barrière     → récupérés :", run(false, true), "← x est encore utilisé !")
	fmt.Println("x déplacé, barrière activée  → récupérés :", run(true, true))
}
```

Sortie :

```
programme immobile           → récupérés : [mort1 mort2]
x déplacé, sans barrière     → récupérés : [mort1 mort2 x] ← x est encore utilisé !
x déplacé, barrière activée  → récupérés : [mort1 mort2]
```

### Le coût réel : le processeur, pas les pauses

Les pauses font peur, mais elles sont minuscules. Le vrai coût, c'est le **travail** de marquage : le GC
réquisitionne environ un quart des processeurs pendant un cycle, et quand le programme alloue plus vite
que le GC ne marque, il fait **aider** les goroutines qui allouent (*mark assist*), qui ralentissent
d'autant. Ce coût est proportionnel :

- au **nombre de cycles**, donc à la **vitesse d'allocation** ;
- à la **taille du tas vivant** (ce qu'il faut parcourir à chaque cycle) et au nombre de **pointeurs**.

Mesuré sur l'exemple (500 000 objets vivants, 20 millions d'objets éphémères), avec `GOGC=100` : 33
cycles, **2,2 ms** de pauses au total… et **43 %** du temps processeur consacré au GC.

Le même appel `runtime.GC()` coûte plus ou moins cher selon ce qui est **vivant**. Les déchets, eux, ne coûtent rien au marquage. (Les durées dépendent de la machine : on n'affiche que les rapports.)

#### Programme complet

```go
package main

import (
	"fmt"
	"runtime"
	"slices"
	"time"
)

type node struct {
	next *node
	pad  [6]int64
}

func build(n int) []*node {
	s := make([]*node, n)
	for i := range s {
		s[i] = &node{}
	}
	return s
}

func gcTime() time.Duration {
	runtime.GC() // un premier cycle, pour repartir d'un tas balayé
	var ds []time.Duration
	for range 5 {
		start := time.Now()
		runtime.GC()
		ds = append(ds, time.Since(start))
	}
	return slices.Min(ds)
}

func main() {
	small := build(20_000)
	tSmall := gcTime()
	big := build(3_000_000)
	tBig := gcTime()
	runtime.KeepAlive(big)
	big = nil // 3 millions de déchets
	tDead := gcTime()
	runtime.KeepAlive(small)

	fmt.Println("3 000 000 objets vivants coûtent au moins 5 fois plus que 20 000 :", tBig > 5*tSmall)
	fmt.Println("une fois morts, ils ne coûtent plus rien                       :", tDead < tBig/5)
}
```

Sortie :

```
3 000 000 objets vivants coûtent au moins 5 fois plus que 20 000 : true
une fois morts, ils ne coûtent plus rien                       : true
```

### Quand un cycle commence : `GOGC`

Le GC démarre un cycle quand le tas atteint un **objectif** calculé à partir du tas vivant au cycle
précédent :

> objectif = tas vivant + (tas vivant + racines) × `GOGC`/100

Les racines (piles des goroutines, variables globales) comptent depuis Go 1.18 ; dans la plupart des
programmes, elles sont petites devant le tas vivant, et l'on retient « tas vivant × (1 + `GOGC`/100) ».

Avec `GOGC=100` (la valeur par défaut), on laisse le tas **doubler** avant le cycle suivant. Plus `GOGC` est
grand, moins il y a de cycles, plus le programme consomme de mémoire. Mesuré :

| Réglage | Durée | Cycles | Pauses (total) | Mémoire (pic) | CPU du GC |
|---|---|---|---|---|---|
| `GOGC=50` | 3,07 s | 69 | 4,9 ms | 63 Mio | 51 % |
| `GOGC=100` (défaut) | 1,85 s | 33 | 2,2 ms | 93 Mio | 43 % |
| `GOGC=200` | 1,28 s | 17 | 1,3 ms | 123 Mio | 31 % |
| `GOGC=400` | 0,92 s | 8 | 0,6 ms | 214 Mio | 21 % |

C'est un **échange** mémoire contre processeur, presque linéaire : doubler `GOGC` divise à peu près par
deux le nombre de cycles. `GOGC=off` désactive le GC (utile seulement avec une limite mémoire).

`runtime/metrics` donne le tas vivant et l'objectif du prochain cycle : on vérifie la formule. `debug.SetGCPercent` règle la même chose que la variable `GOGC`, depuis le programme.

#### Programme complet

```go
package main

import (
	"fmt"
	"runtime"
	"runtime/debug"
	"runtime/metrics"
)

func read(name string) uint64 {
	s := []metrics.Sample{{Name: name}}
	metrics.Read(s)
	return s[0].Value.Uint64()
}

var sink []byte

func main() {
	live := make([][]byte, 40)
	for i := range live {
		live[i] = make([]byte, 1<<20) // 40 Mio vivants
	}
	var counts []uint64
	for _, percent := range []int{50, 100, 200, 400} {
		debug.SetGCPercent(percent)
		runtime.GC()
		alive, goal := read("/gc/heap/live:bytes"), read("/gc/heap/goal:bytes")
		before := read("/gc/cycles/total:gc-cycles")
		for range 8 << 10 { // 800 Mio de déchets
			sink = make([]byte, 100<<10)
		}
		counts = append(counts, read("/gc/cycles/total:gc-cycles")-before)
		fmt.Printf("GOGC=%-3d vivant %d Mio, objectif %3d Mio (×%.1f)\n",
			percent, alive>>20, goal>>20, float64(goal)/float64(alive))
	}
	fmt.Println("pour 800 Mio alloués, GOGC=50 lance au moins 4 fois plus de cycles que GOGC=400 :", counts[0] >= 4*counts[3])
	runtime.KeepAlive(live)
}
```

Sortie :

```
GOGC=50  vivant 40 Mio, objectif  60 Mio (×1.5)
GOGC=100 vivant 40 Mio, objectif  80 Mio (×2.0)
GOGC=200 vivant 40 Mio, objectif 121 Mio (×3.0)
GOGC=400 vivant 40 Mio, objectif 202 Mio (×5.0)
pour 800 Mio alloués, GOGC=50 lance au moins 4 fois plus de cycles que GOGC=400 : true
```

### Une limite de mémoire : `GOMEMLIMIT`

`GOMEMLIMIT` (Go 1.19, ou `debug.SetMemoryLimit`) fixe une limite **souple** à la mémoire du *runtime* :
quand on s'en approche, le GC se déclenche plus tôt que ne le dirait `GOGC`. Deux usages :

- **`GOGC=off` + `GOMEMLIMIT`** : pas de cycle tant qu'on est loin de la limite, beaucoup de cycles près
  d'elle. Utile pour un programme qui doit tenir dans un conteneur de taille connue ;
- **`GOGC` normal + `GOMEMLIMIT`** : la limite comme garde-fou, pour ne pas dépasser la mémoire du
  conteneur et être tué (*OOM killer*).

Le danger : une limite **proche du tas vivant**. Le GC tourne alors presque sans arrêt pour rester sous la
limite. Mesuré, avec 32 Mio d'objets vivants :

| Réglage | Durée | Cycles | CPU du GC |
|---|---|---|---|
| `GOGC=off`, `GOMEMLIMIT=80MiB` | 6,4 s | 203 | 57 % |
| `GOGC=100`, `GOMEMLIMIT=40MiB` | **9,9 s** | **326** | 61 % |

Le programme est cinq fois plus lent qu'avec les réglages par défaut. Le *runtime* plafonne le temps du GC
(environ la moitié du processeur) pour ne pas bloquer complètement le programme, ce qui évite l'arrêt total
mais pas la lenteur. Règle : une limite à **une marge confortable au-dessus** du tas vivant (par exemple
80 à 90 % de la mémoire du conteneur), jamais au ras.

`GOGC=off` seul : aucun cycle, la mémoire ne fait que monter. Avec une limite, le GC se réveille à son approche.

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
	"runtime"
	"runtime/debug"
)

var sink []byte

func churn(mib int) {
	for range mib {
		sink = make([]byte, 1<<20)
	}
}

func main() {
	debug.SetGCPercent(-1) // GOGC=off
	const limit = 100 << 20
	for _, l := range []int64{math.MaxInt64, limit} {
		debug.SetMemoryLimit(l) // GOMEMLIMIT ; MaxInt64 = pas de limite
		runtime.GC()
		debug.FreeOSMemory()
		var before, after runtime.MemStats
		runtime.ReadMemStats(&before)
		churn(500)
		runtime.ReadMemStats(&after)
		used := after.Sys - after.HeapReleased // ce que la limite encadre, selon la doc de SetMemoryLimit
		fmt.Printf("limite activée=%-5t cycles>0=%-5t mémoire sous 110 Mio=%-5t au moins 500 Mio=%t\n",
			l == limit, after.NumGC > before.NumGC, used < 110<<20, used >= 500<<20)
	}
}
```

Sortie :

```
limite activée=false cycles>0=false mémoire sous 110 Mio=false au moins 500 Mio=true
limite activée=true  cycles>0=true  mémoire sous 110 Mio=true  au moins 500 Mio=false
```

### Lire le GC : `GODEBUG=gctrace=1`

Avec `GODEBUG=gctrace=1`, chaque cycle écrit une ligne sur la sortie d'erreur :

```
gc 11 @0.263s 10%: 0.027+27+0.022 ms clock, 0.21+3.6/45/100+0.18 ms cpu, 67->73->40 MB, 78 MB goal, 0 MB stacks, 0 MB globals, 8 P
```

| Champ | Sens |
|---|---|
| `gc 11 @0.263s` | 11ᵉ cycle, 0,263 s après le démarrage |
| `10%` | part du temps passé dans le GC depuis le démarrage |
| `0.027+27+0.022 ms clock` | pause de début, marquage concurrent, pause de fin (temps réel) |
| `0.21+3.6/45/100+0.18 ms cpu` | temps processeur : pause, puis marquage par les goroutines qui allouent (*assist*) / en arrière-plan / en temps libre, puis pause |
| `67->73->40 MB` | tas au début du cycle → à la fin → **vivant** après marquage |
| `78 MB goal` | l'objectif de ce cycle (≈ 39 × 2, avec `GOGC=100`) |
| `8 P` | `GOMAXPROCS` |

Le chiffre le plus utile est le **tas vivant** (ici 40 Mio) : c'est la mémoire réellement utilisée par le
programme ; le reste est l'espace laissé au GC.

Pour mesurer dans le programme lui-même : `runtime.ReadMemStats` (simple, mais elle marque une courte
pause) et `runtime/metrics` (le paquet moderne, sans pause : `/cpu/classes/gc/total:cpu-seconds`,
`/gc/heap/live:bytes`…). L'exemple utilise les deux.

Un petit lecteur pour la ligne ci-dessus : chaque champ retrouve son nom, et l'on vérifie que les pauses ne pèsent presque rien.

#### Programme complet

```go
package main

import (
	"fmt"
	"log"
)

const line = "gc 11 @0.263s 10%: 0.027+27+0.022 ms clock, 0.21+3.6/45/100+0.18 ms cpu, 67->73->40 MB, 78 MB goal, 0 MB stacks, 0 MB globals, 8 P"

type trace struct {
	Cycle, Percent                         int
	At                                     float64
	Stop1, Mark, Stop2                     float64 // ms, temps réel
	CPU1, Assist, Background, Idle, CPU2   float64 // ms, temps processeur
	Start, End, Live, Goal, Stacks, Global int     // Mio
	Procs                                  int
}

func parse(s string) (t trace, err error) {
	_, err = fmt.Sscanf(s, "gc %d @%fs %d%%: %f+%f+%f ms clock, %f+%f/%f/%f+%f ms cpu, %d->%d->%d MB, %d MB goal, %d MB stacks, %d MB globals, %d P",
		&t.Cycle, &t.At, &t.Percent, &t.Stop1, &t.Mark, &t.Stop2,
		&t.CPU1, &t.Assist, &t.Background, &t.Idle, &t.CPU2,
		&t.Start, &t.End, &t.Live, &t.Goal, &t.Stacks, &t.Global, &t.Procs)
	return t, err
}

func main() {
	t, err := parse(line)
	if err != nil {
		log.Fatal(err)
	}
	pauses := t.Stop1 + t.Stop2
	fmt.Printf("cycle %d, à %.3f s\n", t.Cycle, t.At)
	fmt.Printf("pauses : %.3f ms ; marquage concurrent : %.0f ms (%.0f fois plus)\n", pauses, t.Mark, t.Mark/pauses)
	fmt.Printf("travail demandé au programme (assist) : %.1f ms\n", t.Assist)
	fmt.Printf("alloué pendant le marquage : %d Mio ; récupéré : %d Mio\n", t.End-t.Start, t.End-t.Live)
	fmt.Printf("tas vivant : %d Mio → prochain objectif avec GOGC=100 : environ %d Mio\n", t.Live, 2*t.Live)
}
```

Sortie :

```
cycle 11, à 0.263 s
pauses : 0.049 ms ; marquage concurrent : 27 ms (551 fois plus)
travail demandé au programme (assist) : 3.6 ms
alloué pendant le marquage : 6 Mio ; récupéré : 33 Mio
tas vivant : 40 Mio → prochain objectif avec GOGC=100 : environ 80 Mio
```

### Go 1.27 : ce qui est activé par défaut

Deux évolutions récentes du *runtime* sont **activées par défaut** dans Go 1.27 (on le vérifie dans les
sources de la distribution, `internal/buildcfg`) :

- **le GC « Green Tea »** (expérience en Go 1.25, activé par défaut depuis Go 1.26), qui marque les petits objets **par page mémoire** plutôt qu'objet par objet,
  pour mieux profiter des caches du processeur ;
- **l'allocateur spécialisé par taille** (`sizespecializedmalloc`, activé par défaut depuis Go 1.27), avec des chemins d'allocation
  compilés pour chaque classe de taille.

On peut les désactiver à la compilation pour comparer :
`GOEXPERIMENT=nogreenteagc,nosizespecializedmalloc go build`. Mesuré sur l'exemple, trois exécutions
chacune :

| Construction | Durée |
|---|---|
| défaut (les deux activés) | 1,97 – 2,07 s |
| sans Green Tea | 1,93 – 1,99 s |
| sans l'allocateur spécialisé | 2,31 – 2,34 s |
| sans les deux | 2,20 – 2,21 s |

Sur cette charge, l'allocateur spécialisé fait gagner environ **12 %** ; Green Tea n'apporte **rien de
mesurable** (ses gains annoncés portent sur des tas de petits objets à forte densité de pointeurs, sur
beaucoup de cœurs). Une nouveauté du *runtime* n'améliore pas tous les programmes : on mesure le sien.

`runtime.Version` indique les expériences qui diffèrent des réglages par défaut : utile pour ne pas confondre deux binaires qu'on compare.

#### Programme complet

```go
package main

import (
	"fmt"
	"runtime"
	"strings"
)

func main() {
	version, experiments, found := strings.Cut(runtime.Version(), "-X:")
	if !found {
		experiments = "(réglages par défaut)"
	}
	major := strings.Join(strings.Split(version, ".")[:2], ".")
	fmt.Println(major, experiments)
}
```

Sortie :

```
$ go run .
go1.27 (réglages par défaut)
$ GOEXPERIMENT=nogreenteagc go run .
go1.27 nogreenteagc
$ GOEXPERIMENT=nogreenteagc,nosizespecializedmalloc go run .
go1.27 nogreenteagc,nosizespecializedmalloc
```

### Ce qu'on règle, et ce qu'on change dans le code

- **Régler** : `GOMEMLIMIT` dans tout conteneur (à 80–90 % de sa limite mémoire), `GOGC` plus haut si la
  mémoire est abondante et le processeur rare. Mesurer avant et après.
- **Changer le code** : le levier le plus puissant est d'**allouer moins** (leçon 2 : moins d'échappements ;
  leçon 6 : préallouer ; leçon 8 : réutiliser). Moins d'allocations = moins de cycles. Et un tas vivant
  avec **moins de pointeurs** (des slices de valeurs plutôt que de pointeurs, des identifiants plutôt que
  des références) se marque plus vite.

Au démarrage d'un service, journaliser les réglages **réellement** en vigueur évite bien des surprises (une variable oubliée dans le conteneur, une unité fausse).

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
	"runtime"
	"runtime/metrics"
)

func settings() string {
	s := []metrics.Sample{{Name: "/gc/gogc:percent"}, {Name: "/gc/gomemlimit:bytes"}}
	metrics.Read(s)
	gogc := fmt.Sprint(s[0].Value.Uint64())
	if s[0].Value.Uint64() == math.MaxUint64 {
		gogc = "off"
	}
	limit := "aucune"
	if l := s[1].Value.Uint64(); l < math.MaxInt64 {
		limit = fmt.Sprintf("%d Mio", l>>20)
	}
	return fmt.Sprintf("GOGC=%s GOMEMLIMIT=%s", gogc, limit)
}

func main() {
	fmt.Println(settings(), "| GOMAXPROCS connu :", runtime.GOMAXPROCS(0) > 0)
}
```

Sortie :

```
$ go run .
GOGC=100 GOMEMLIMIT=aucune | GOMAXPROCS connu : true
$ GOGC=200 GOMEMLIMIT=400MiB go run .
GOGC=200 GOMEMLIMIT=400 Mio | GOMAXPROCS connu : true
$ GOGC=off GOMEMLIMIT=1GiB go run .
GOGC=off GOMEMLIMIT=1024 Mio | GOMAXPROCS connu : true
```

## Exemple

Une charge typique : un ensemble d'objets vivants qui se renouvelle, et beaucoup d'objets éphémères. Le
programme mesure le nombre de cycles, les pauses, le pic de mémoire et la part du processeur consacrée au GC.
On le lance avec différents réglages : `GOGC=200 ./gcload`, `GOMEMLIMIT=80MiB GOGC=off ./gcload`,
`GODEBUG=gctrace=1 ./gcload`.

```go
package main

import (
	"fmt"
	"math/rand/v2"
	"runtime"
	"runtime/metrics"
	"time"
)

type node struct {
	id   int64
	next *node
	data [6]int64 // 64 octets au total
}

var sink *node

func main() {
	rng := rand.New(rand.NewPCG(1, 2))
	live := make([]*node, 500_000) // ≈ 32 Mio vivants en permanence
	for i := range live {
		live[i] = &node{id: int64(i)}
	}
	var before runtime.MemStats
	runtime.ReadMemStats(&before)
	samples := []metrics.Sample{{Name: "/cpu/classes/gc/total:cpu-seconds"}, {Name: "/cpu/classes/total:cpu-seconds"}}
	metrics.Read(samples)
	gc0, tot0 := samples[0].Value.Float64(), samples[1].Value.Float64()

	start := time.Now()
	var peak uint64
	for i := range 20_000_000 { // 20 millions d'objets éphémères…
		n := &node{id: int64(i)}
		sink = n
		if i%10 == 0 { // … dont un sur dix remplace un objet vivant
			live[rng.IntN(len(live))] = n
		}
		if i%1_000_000 == 0 {
			var m runtime.MemStats
			runtime.ReadMemStats(&m)
			peak = max(peak, m.HeapSys-m.HeapReleased)
		}
	}
	elapsed := time.Since(start)
	var after runtime.MemStats
	runtime.ReadMemStats(&after)
	metrics.Read(samples)
	gcCPU := samples[0].Value.Float64() - gc0
	totCPU := samples[1].Value.Float64() - tot0
	fmt.Printf("durée=%-7v cycles=%-4d pause-totale=%-9v pause-max=%-9v tas-pic≈%3d Mio  CPU-GC=%4.1f %%\n",
		elapsed.Round(10*time.Millisecond), after.NumGC-before.NumGC,
		time.Duration(after.PauseTotalNs-before.PauseTotalNs).Round(10*time.Microsecond),
		time.Duration(slicesMax(after.PauseNs[:])).Round(time.Microsecond),
		peak>>20, gcCPU/totCPU*100)
	runtime.KeepAlive(live)
}

func slicesMax(xs []uint64) uint64 {
	var m uint64
	for _, x := range xs {
		m = max(m, x)
	}
	return m
}
```

Les tableaux de l'explication sont les mesures de ce programme (une ligne par exécution, les valeurs
varient légèrement d'une fois à l'autre). Par exemple, avec `GOGC=100` :

```
durée=1.85s   cycles=33   pause-totale=2.16ms    pause-max=138µs     tas-pic≈ 93 Mio  CPU-GC=42.7 %
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `live` : 500 000 `*node` | Le tas **vivant** que chaque cycle doit parcourir (≈ 32 Mio de données). |
| `node` de 64 octets avec un pointeur | Des objets avec pointeurs : le GC doit les suivre. |
| 20 millions de `&node{…}` dans `sink` | Le flux d'allocations qui déclenche les cycles ; `sink` empêche l'analyse d'échappement de les garder sur la pile. |
| Un sur dix remplace un objet vivant | Le tas vivant se renouvelle : les anciens objets deviennent des déchets. |
| `runtime.ReadMemStats` | Cycles, pauses, pic (`HeapSys - HeapReleased`) ; pause brève à chaque appel, donc rarement. |
| `runtime/metrics` | La part de CPU du GC, sans pause. |
| `runtime.KeepAlive(live)` | Garantit que `live` reste vivant jusqu'à la fin de la mesure. |

## Erreurs fréquentes

1. **Craindre les pauses** et ignorer le temps processeur du GC.
2. **Régler `GOGC` sans mesurer** l'effet sur la mémoire **et** sur le temps.
3. **Pas de `GOMEMLIMIT` dans un conteneur** : le programme dépasse la mémoire et se fait tuer.
4. **Un `GOMEMLIMIT` au ras du tas vivant** : le GC tourne sans arrêt.
5. **Appeler `runtime.GC()` « pour aider »** : un cycle de plus, rarement utile.
6. **Juger la mémoire sur la taille totale du tas** plutôt que sur le tas **vivant**.
7. **Supposer qu'une nouvelle version du *runtime* accélère tout** sans mesure.

L'erreur 6 : la taille du tas contient aussi les déchets pas encore ramassés. Le chiffre qui parle du programme est le tas **vivant**.

#### Programme complet

```go
package main

import (
	"fmt"
	"runtime"
	"runtime/metrics"
)

var sink []byte

func report(when string) {
	s := []metrics.Sample{{Name: "/gc/heap/live:bytes"}, {Name: "/memory/classes/heap/objects:bytes"}}
	metrics.Read(s)
	fmt.Printf("%-24s vivant %2d Mio, occupé par des objets (déchets compris) au moins 10 Mio de plus : %t\n",
		when, s[0].Value.Uint64()>>20, s[1].Value.Uint64() > s[0].Value.Uint64()+10<<20)
}

func main() {
	keep := make([]byte, 20<<20)
	runtime.GC()
	report("après un cycle")
	for range 15 {
		sink = make([]byte, 1<<20) // 15 Mio de déchets, sous l'objectif : aucun cycle
	}
	report("après 15 Mio de déchets")
	runtime.GC() // ici pour la démonstration (voir l'erreur 5)
	report("après un cycle")
	runtime.KeepAlive(keep)
}
```

Sortie :

```
après un cycle           vivant 20 Mio, occupé par des objets (déchets compris) au moins 10 Mio de plus : false
après 15 Mio de déchets  vivant 20 Mio, occupé par des objets (déchets compris) au moins 10 Mio de plus : true
après un cycle           vivant 21 Mio, occupé par des objets (déchets compris) au moins 10 Mio de plus : false
```

## Bonnes pratiques Go

- `GOMEMLIMIT` à 80–90 % de la mémoire du conteneur ; `GOGC` par défaut sauf mesure contraire.
- Lire `gctrace` ou `runtime/metrics` pour connaître le tas vivant et la part de CPU du GC.
- Réduire les allocations sur les chemins chauds : c'est le levier principal.
- Préférer des structures avec peu de pointeurs pour les grands ensembles vivants.
- Comparer les expériences du *runtime* (`GOEXPERIMENT`) sur sa propre charge.

« Peu de pointeurs » vaut aussi pour les chaînes : une `string` contient un pointeur. Un million de petites chaînes peut tenir dans **un seul** bloc d'octets et une slice de positions, deux objets que le GC n'a pas à parcourir. (Pour des structs, voir l'exercice 2.)

#### Programme complet

```go
package main

import (
	"fmt"
	"runtime"
	"slices"
	"strconv"
	"time"
)

// Strings range des chaînes bout à bout. Immuable une fois construite.
type Strings struct {
	data []byte
	ends []uint32 // fin de chaque chaîne ; 4 Gio de texte au plus
}

func (s *Strings) Add(v string) {
	s.data = append(s.data, v...)
	s.ends = append(s.ends, uint32(len(s.data)))
}

func (s *Strings) At(i int) string { // une copie : l'appelant ne retient pas tout le bloc
	start := uint32(0)
	if i > 0 {
		start = s.ends[i-1]
	}
	return string(s.data[start:s.ends[i]])
}

func gcTime() time.Duration {
	runtime.GC()
	var ds []time.Duration
	for range 5 {
		start := time.Now()
		runtime.GC()
		ds = append(ds, time.Since(start))
	}
	return slices.Min(ds)
}

func main() {
	const n = 2_000_000
	base := gcTime()

	plain := make([]string, n)
	for i := range plain {
		plain[i] = "titre-" + strconv.Itoa(i)
	}
	tPlain := gcTime() - base
	want := plain[123_456]
	runtime.KeepAlive(plain)
	plain = nil

	packed := &Strings{}
	for i := range n {
		packed.Add("titre-" + strconv.Itoa(i))
	}
	tPacked := gcTime() - base
	fmt.Println(packed.At(0), packed.At(123_456) == want)
	fmt.Println("le marquage du bloc unique est au moins 5 fois moins cher :", tPacked < tPlain/5)
	runtime.KeepAlive(packed)
}
```

Sortie :

```
titre-0 true
le marquage du bloc unique est au moins 5 fois moins cher : true
```

## Ce que je dois retenir

- GC concurrent, tricolore, sans compactage ni générations ; pauses de l'ordre de 0,1 ms.
- Le coût réel est le processeur, proportionnel aux allocations et au tas vivant.
- `GOGC` : le tas peut croître de `GOGC` % avant le cycle suivant ; mémoire contre processeur.
- `GOMEMLIMIT` : une limite souple ; jamais au ras du tas vivant.
- Green Tea (défaut depuis Go 1.26) et l'allocateur spécialisé par taille (Go 1.27) : leur effet se mesure,
  charge par charge.

---

➡️ [Exercices](exercices.md)
