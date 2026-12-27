# Leçon 6 — `Mutex` et `RWMutex`

> Les channels font circuler la propriété des données. Mais quand plusieurs goroutines doivent
> lire et modifier **le même état** — un cache, un compteur, une table de sessions —, la solution
> la plus simple est un **verrou** : une seule goroutine à la fois dans la section critique. Le
> proverbe de la leçon 2 n'interdit pas les verrous ; il dit seulement de ne pas en mettre
> partout. Cette leçon apprend à les placer **juste**.

## Objectifs

1. Protéger un état partagé avec `sync.Mutex`, et encapsuler verrou et données ensemble.
2. Choisir entre `Mutex` et `RWMutex`, en le mesurant.
3. Éviter les pièges : verrou oublié, copie, réentrance, « vérifier puis agir », données qui s'échappent.
4. Savoir quand préférer un channel, et ce qu'est `sync.Map`.

## Explication

### Le verrou

```go
var mu sync.Mutex
mu.Lock()
// section critique : une seule goroutine à la fois ici
mu.Unlock()
```

`Lock` bloque tant qu'une autre goroutine détient le verrou. Comme `Wait` et les channels, le
déverrouillage établit une relation du modèle mémoire : ce qui a été écrit avant `Unlock` est visible
par la goroutine qui obtient ensuite le verrou. La zéro-valeur d'un `Mutex` est un verrou ouvert, prêt
à l'emploi.

La forme idiomatique :

```go
mu.Lock()
defer mu.Unlock()
```

`defer` garantit le déverrouillage sur **tous** les chemins, y compris un retour anticipé ou une
panique. Un `Unlock` oublié bloque définitivement toutes les goroutines suivantes.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var mu sync.Mutex // zéro-valeur : verrou ouvert
	var wg sync.WaitGroup
	total := 0
	var log []int

	for i := range 1000 {
		wg.Go(func() {
			mu.Lock()
			defer mu.Unlock() // rendu aussi en cas de retour anticipé
			total += i
			if i%250 != 0 {
				return
			}
			log = append(log, i)
		})
	}
	wg.Wait()
	fmt.Println("total :", total, "| relevés :", len(log))

	// Une panique récupérée : le defer a rendu le verrou.
	func() {
		defer func() { fmt.Println("récupéré :", recover()) }()
		mu.Lock()
		defer mu.Unlock()
		panic("section critique interrompue")
	}()
	fmt.Println("verrou libre :", mu.TryLock()) // TryLock : essaie sans attendre
	fmt.Println("déjà pris   :", mu.TryLock())
	mu.Unlock()
}
```

Sortie :

```
total : 499500 | relevés : 4
récupéré : section critique interrompue
verrou libre : true
déjà pris   : false
```

### Encapsuler

Le verrou n'a de sens qu'avec les données qu'il protège. La convention :

```go
type Counter struct {
	mu     sync.Mutex
	counts map[string]int // protégé par mu
}
```

- verrou et données dans la **même** struct, champs **non exportés** ;
- le verrou **juste au-dessus** des champs qu'il protège, avec un commentaire ;
- **toutes** les méthodes qui touchent les données prennent le verrou ;
- récepteurs **pointeurs** : une copie de `Counter` copierait le verrou (`go vet` : `copylocks`).

Ne **jamais** exporter le verrou ni rendre une référence vers les données protégées : une méthode
qui rend `c.counts` laisse l'appelant lire la map sans verrou pendant que d'autres l'écrivent. On rend
une **copie** (`maps.Clone`, `slices.Clone`).

#### Programme complet

```go
package main

import (
	"fmt"
	"maps"
	"slices"
	"sync"
)

// Inventory est utilisable par plusieurs goroutines ; sa zéro-valeur aussi.
type Inventory struct {
	mu    sync.Mutex
	stock map[string]int // protégé par mu
	log   []string       // protégé par mu
}

func (inv *Inventory) Add(ref string, n int) {
	inv.mu.Lock()
	defer inv.mu.Unlock()
	if inv.stock == nil {
		inv.stock = map[string]int{}
	}
	inv.stock[ref] += n
	inv.log = append(inv.log, ref)
}

// Snapshot rend des copies : l'appelant peut les lire et les modifier sans verrou.
func (inv *Inventory) Snapshot() (map[string]int, []string) {
	inv.mu.Lock()
	defer inv.mu.Unlock()
	return maps.Clone(inv.stock), slices.Clone(inv.log)
}

func main() {
	var inv Inventory
	var wg sync.WaitGroup
	for range 100 {
		wg.Go(func() { inv.Add("vis", 2) })
		wg.Go(func() { inv.Snapshot() }) // lecture concurrente : sans danger
	}
	wg.Wait()

	stock, log := inv.Snapshot()
	stock["vis"] = -1 // ne touche que la copie
	again, _ := inv.Snapshot()
	fmt.Println(stock, again, len(log))
}
```

Sortie :

```
map[vis:-1] map[vis:200] 100
```

### Les erreurs fatales

| Erreur | Effet |
|---|---|
| `Unlock` d'un verrou non verrouillé | `fatal error: sync: unlock of unlocked mutex` — pas une panique : **non récupérable** |
| `Lock` deux fois dans la même goroutine | interblocage : un `Mutex` Go n'est **pas réentrant** |
| copier un `Mutex` verrouillé | la copie est verrouillée pour toujours |

La non-réentrance surprend ceux qui viennent de Java : une méthode verrouillée qui appelle une autre
méthode verrouillée du même objet s'interbloque. La solution idiomatique : des méthodes **internes**
non verrouillées (`incLocked`) appelées par les méthodes publiques, qui seules prennent le verrou.

Chaque argument déclenche une erreur ; aucune n'est récupérée par le `defer`.

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"sync"
)

type stack struct {
	mu    sync.Mutex
	items []int
}

// pushLocked suppose mu déjà pris : les méthodes publiques verrouillent, elle non.
func (s *stack) pushLocked(v int) { s.items = append(s.items, v) }

func (s *stack) Push(v int) {
	s.mu.Lock()
	defer s.mu.Unlock()
	s.pushLocked(v)
}

func (s *stack) PushAll(vs ...int) {
	s.mu.Lock()
	defer s.mu.Unlock()
	for _, v := range vs {
		s.pushLocked(v) // s.Push(v) s'interbloquerait ici
	}
}

func main() {
	defer func() {
		if r := recover(); r != nil {
			fmt.Println("récupéré :", r)
		}
	}()
	var mu sync.Mutex
	switch len(os.Args) {
	case 1:
		var s stack
		s.Push(1)
		s.PushAll(2, 3)
		fmt.Println(s.items)
	default:
		switch os.Args[1] {
		case "unlock":
			mu.Unlock()
		case "twice":
			mu.Lock()
			mu.Lock()
		case "copy":
			mu.Lock()
			other := mu // ✗ copie d'un verrou verrouillé
			mu.Unlock()
			other.Lock()
		}
	}
}
```

Sortie :

```
$ go vet .
main.go:53:13: assignment copies lock value to other: sync.Mutex
$ go build -o prog .
$ ./prog unlock 2>&1 | grep -E '^fatal|récup'
fatal error: sync: unlock of unlocked mutex
$ ./prog twice 2>&1 | grep -E '^fatal|récup'
fatal error: all goroutines are asleep - deadlock!
$ ./prog copy 2>&1 | grep -E '^fatal|récup'
fatal error: all goroutines are asleep - deadlock!
$ ./prog
[1 2 3]
```

### Granularité

Une section critique doit être **courte** : chaque nanoseconde passée sous verrou est une
nanoseconde où les autres attendent. Règles :

- jamais d'E/S (fichier, réseau, `fmt.Println`) sous verrou ;
- jamais d'envoi sur un channel ni d'appel à une fonction inconnue (un *callback*) sous verrou —
  c'est la recette de l'interblocage ;
- calculer **avant**, verrouiller pour l'échange, déverrouiller.

À l'inverse, des verrous trop fins (un par champ) créent des incohérences : deux champs qui doivent
changer ensemble doivent être protégés par le **même** verrou. Un verrou protège un **invariant**,
pas une variable.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func slow(n int) int { time.Sleep(10 * time.Millisecond); return n * n } // calcul ou E/S

// run lance 10 tâches ; under indique si le travail lent se fait sous le verrou.
func run(under bool) (time.Duration, int) {
	var mu sync.Mutex
	var wg sync.WaitGroup
	sum := 0
	start := time.Now()
	for i := range 10 {
		wg.Go(func() {
			if under {
				mu.Lock()
				defer mu.Unlock()
				sum += slow(i)
				return
			}
			v := slow(i) // calculer avant…
			mu.Lock()
			sum += v // …verrouiller pour l'échange
			mu.Unlock()
		})
	}
	wg.Wait()
	return time.Since(start), sum
}

// Range protège un invariant sur DEUX champs : min <= max. Un seul verrou pour les deux.
type Range struct {
	mu       sync.Mutex
	min, max int // protégés par mu ; min <= max
}

func (r *Range) Shift(d int) {
	r.mu.Lock()
	defer r.mu.Unlock()
	r.min += d
	r.max += d
}

func (r *Range) Width() int {
	r.mu.Lock()
	defer r.mu.Unlock()
	return r.max - r.min
}

func main() {
	d1, s1 := run(true)
	d2, s2 := run(false)
	fmt.Println("mêmes sommes :", s1 == s2, s1)
	fmt.Println("sous verrou, au moins 100 ms :", d1 >= 100*time.Millisecond)
	fmt.Println("hors verrou, 5 fois plus rapide ou mieux :", d1 > 5*d2)

	r := &Range{min: 10, max: 15}
	var wg sync.WaitGroup
	bad := make([]bool, 200)
	for i := range bad {
		wg.Go(func() { r.Shift(i) })
		wg.Go(func() { bad[i] = r.Width() != 5 })
	}
	wg.Wait()
	n := 0
	for _, b := range bad {
		if b {
			n++
		}
	}
	fmt.Println("largeurs incohérentes observées :", n)
}
```

Sortie :

```
mêmes sommes : true 285
sous verrou, au moins 100 ms : true
hors verrou, 5 fois plus rapide ou mieux : true
largeurs incohérentes observées : 0
```

### « Vérifier puis agir »

```go
if _, ok := cache.Get(k); !ok {   // 1. verrou pris et rendu
	cache.Set(k, compute())         // 2. verrou pris et rendu
}
```

Chaque opération est sûre, la **séquence** ne l'est pas : deux goroutines peuvent toutes deux voir la
clé absente et calculer. Une séquence qui doit être atomique doit se faire sous **un seul** verrou —
ou, si le calcul est long, se faire hors verrou et être **revérifiée** sous verrou avant l'écriture
(c'est `GetOrCompute` dans l'exemple). Ce problème n'est **pas** une *data race* : `-race` ne le
voit pas. C'est une erreur de logique, à trouver en relisant.

Le programme compte les calculs faits pour une seule clé demandée par 50 goroutines. `-race` reste muet dans les trois cas.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

type Cache struct {
	mu    sync.Mutex
	data  map[string]int // protégé par mu
	calls int            // protégé par mu : nombre de calculs
}

func (c *Cache) compute() int {
	time.Sleep(5 * time.Millisecond)
	c.mu.Lock()
	c.calls++
	n := c.calls
	c.mu.Unlock()
	return n // une valeur différente à chaque calcul
}

func (c *Cache) get(k string) (int, bool) {
	c.mu.Lock()
	defer c.mu.Unlock()
	v, ok := c.data[k]
	return v, ok
}

// Naive : deux sections critiques séparées ; la dernière écriture écrase les autres.
func (c *Cache) Naive(k string) int {
	if v, ok := c.get(k); ok {
		return v
	}
	v := c.compute()
	c.mu.Lock()
	c.data[k] = v
	c.mu.Unlock()
	return v
}

// Recheck : calcul hors verrou, puis nouvelle vérification avant d'écrire.
func (c *Cache) Recheck(k string) int {
	if v, ok := c.get(k); ok {
		return v
	}
	v := c.compute()
	c.mu.Lock()
	defer c.mu.Unlock()
	if old, ok := c.data[k]; ok {
		return old // quelqu'un a été plus rapide : tout le monde rend SA valeur
	}
	c.data[k] = v
	return v
}

func distinct(f func(string) int) int {
	vals := make([]int, 50)
	var wg sync.WaitGroup
	for i := range vals {
		wg.Go(func() { vals[i] = f("clé") })
	}
	wg.Wait()
	seen := map[int]bool{}
	for _, v := range vals {
		seen[v] = true
	}
	return len(seen)
}

func main() {
	a := &Cache{data: map[string]int{}}
	n := distinct(a.Naive)
	fmt.Println("naïf      : plusieurs calculs", a.calls > 1, "| réponses toutes égales", n == 1)

	b := &Cache{data: map[string]int{}}
	n = distinct(b.Recheck)
	fmt.Println("revérifié : plusieurs calculs", b.calls > 1, "| réponses toutes égales", n == 1)
}
```

Sortie :

```
naïf      : plusieurs calculs true | réponses toutes égales false
revérifié : plusieurs calculs true | réponses toutes égales true
```

### `RWMutex`

`sync.RWMutex` distingue lecteurs et écrivains :

- `RLock`/`RUnlock` : **plusieurs** lecteurs en même temps ;
- `Lock`/`Unlock` : un écrivain, **seul**, sans aucun lecteur.

Il ne paie que si les lectures sont **très** majoritaires **et** concurrentes. Mesuré sur la machine
de rédaction (lecture d'une map, 8 goroutines en parallèle avec `b.RunParallel`) :

| Verrou | sans concurrence | 8 lecteurs en parallèle |
|---|---|---|
| `Mutex` | ~28 ns | ~71 ns |
| `RWMutex` (`RLock`) | ~26 ns | ~45 ns |

Un gain réel sous contention de lecture, **aucun** sans concurrence — et `RWMutex` est plus complexe
à raisonner (un lecteur qui prend `RLock` deux fois peut s'interbloquer si un écrivain attend entre
les deux). Commencer par `Mutex`, passer à `RWMutex` sur **mesure**.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

type Settings struct {
	mu   sync.RWMutex
	vals map[string]string // protégé par mu
}

func (s *Settings) Get(k string) string {
	s.mu.RLock() // partagé : plusieurs lecteurs à la fois
	defer s.mu.RUnlock()
	return s.vals[k]
}

func (s *Settings) Set(k, v string) {
	s.mu.Lock() // exclusif
	defer s.mu.Unlock()
	s.vals[k] = v
}

func main() {
	s := &Settings{vals: map[string]string{"langue": "fr"}}
	var wg sync.WaitGroup
	for range 100 {
		wg.Go(func() { s.Get("langue") })
	}
	wg.Go(func() { s.Set("langue", "wo") })
	wg.Wait()
	fmt.Println(s.Get("langue"))

	var mu sync.RWMutex
	mu.RLock()
	fmt.Println("second lecteur admis :", mu.TryRLock())
	fmt.Println("écrivain admis       :", mu.TryLock())

	// Un écrivain qui attend bloque les NOUVEAUX lecteurs : voilà pourquoi un RLock imbriqué est dangereux.
	done := make(chan struct{})
	go func() { mu.Lock(); mu.Unlock(); close(done) }()
	time.Sleep(20 * time.Millisecond)
	fmt.Println("lecteur admis pendant qu'un écrivain attend :", mu.TryRLock())
	mu.RUnlock()
	mu.RUnlock()
	<-done
	fmt.Println("l'écrivain est passé")
}
```

Sortie :

```
wo
second lecteur admis : true
écrivain admis       : false
lecteur admis pendant qu'un écrivain attend : false
l'écrivain est passé
```

### `sync.Map`

`sync.Map` est une map sûre pour la concurrence, **non typée** (`any`), optimisée pour deux cas
précis : des clés écrites une fois puis lues souvent (cache qui ne fait que grandir), ou des
goroutines qui travaillent sur des ensembles de clés **disjoints**. Pour tout le reste, une `map`
ordinaire protégée par un `Mutex` est plus simple, typée, et souvent plus rapide. La documentation le
dit elle-même.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var m sync.Map // zéro-valeur utilisable ; clés et valeurs de type any
	var wg sync.WaitGroup
	for i := range 10 {
		wg.Go(func() { m.Store(i, i*i) }) // clés disjointes
	}
	wg.Wait()

	v, ok := m.Load(7)
	fmt.Println(v, ok, v.(int)+1) // assertion de type nécessaire
	_, ok = m.Load("7")           // le compilateur accepte n'importe quel type de clé
	fmt.Println(ok)

	// LoadOrStore : « vérifier puis agir » en une seule opération.
	actual, loaded := m.LoadOrStore(7, -1)
	fmt.Println(actual, loaded)
	actual, loaded = m.LoadOrStore(99, "neuf")
	fmt.Println(actual, loaded)

	m.Delete(99)
	n := 0
	m.Range(func(k, v any) bool { n++; return true }) // ordre quelconque ; pas de len
	fmt.Println(n, "entrées")
}
```

Sortie :

```
49 true 50
false
49 true
neuf false
10 entrées
```

### Verrou ou channel ?

| Situation | Outil |
|---|---|
| protéger un état partagé (cache, compteur, table) | **Mutex** |
| transférer la propriété d'une donnée | **channel** |
| coordonner des étapes, signaler un événement | **channel** |
| distribuer du travail | **channel** |
| un compteur ou un drapeau isolé | `atomic` (leçon 7) |

Les deux ne s'opposent pas. Le critère du wiki officiel de Go (page « Use a sync.Mutex or a
channel? ») : utiliser ce qui est **le plus expressif ou le plus simple**.

Le même compteur des deux façons : avec le verrou, l'état est partagé ; avec le channel, une seule goroutine le possède. Ici, le verrou est plus simple.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
)

type mutexCounter struct {
	mu sync.Mutex
	n  int // protégé par mu
}

func (c *mutexCounter) Inc() { c.mu.Lock(); defer c.mu.Unlock(); c.n++ }

// chanCounter : l'état n vit dans une goroutine ; on lui parle par channels.
type chanCounter struct {
	inc  chan struct{}
	read chan int
}

func newChanCounter() chanCounter {
	c := chanCounter{inc: make(chan struct{}), read: make(chan int)}
	go func() {
		n := 0
		for {
			select {
			case _, ok := <-c.inc:
				if !ok {
					close(c.read)
					return
				}
				n++
			case c.read <- n:
			}
		}
	}()
	return c
}

func main() {
	var m mutexCounter
	c := newChanCounter()
	var wg sync.WaitGroup
	for range 500 {
		wg.Go(m.Inc)
		wg.Go(func() { c.inc <- struct{}{} })
	}
	wg.Wait()
	fmt.Println("verrou :", m.n, "| channel :", <-c.read)
	close(c.inc) // sans cela, la goroutine propriétaire fuirait

	// Transférer une donnée : ici, c'est le channel qui est naturel.
	docs := make(chan []byte)
	go func() { docs <- []byte("rapport"); close(docs) }()
	for d := range docs {
		d[0] = 'R' // le récepteur est devenu propriétaire
		fmt.Println(string(d))
	}
}
```

Sortie :

```
verrou : 500 | channel : 500
Rapport
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : stats/stats.go
// Package stats compte des événements par clé, depuis plusieurs goroutines.
package stats

import (
	"maps"
	"sync"
)

// Counter est sûr pour un usage concurrent. Sa zéro-valeur est prête à l'emploi.
// Le verrou et les données qu'il protège sont dans la même struct, non exportés :
// aucun appelant ne peut toucher aux données sans passer par les méthodes.
type Counter struct {
	mu     sync.Mutex
	counts map[string]int // protégé par mu
}

func (c *Counter) Inc(key string) {
	c.mu.Lock()
	defer c.mu.Unlock()
	if c.counts == nil {
		c.counts = make(map[string]int)
	}
	c.counts[key]++
}

func (c *Counter) Get(key string) int {
	c.mu.Lock()
	defer c.mu.Unlock()
	return c.counts[key]
}

// Snapshot rend une COPIE : rendre c.counts laisserait l'appelant lire la map
// sans verrou pendant que d'autres l'écrivent.
func (c *Counter) Snapshot() map[string]int {
	c.mu.Lock()
	defer c.mu.Unlock()
	return maps.Clone(c.counts)
}

// Cache : beaucoup de lectures, peu d'écritures → RWMutex.
type Cache struct {
	mu   sync.RWMutex
	data map[string]string
}

func NewCache() *Cache { return &Cache{data: make(map[string]string)} }

func (c *Cache) Get(k string) (string, bool) {
	c.mu.RLock() // plusieurs lecteurs simultanés autorisés
	defer c.mu.RUnlock()
	v, ok := c.data[k]
	return v, ok
}

func (c *Cache) Set(k, v string) {
	c.mu.Lock() // exclusif : attend que tous les lecteurs aient fini
	defer c.mu.Unlock()
	c.data[k] = v
}

// GetOrCompute : le piège du « vérifier puis agir ». Le calcul se fait HORS du verrou
// (il peut être long), puis on revérifie sous verrou d'écriture.
func (c *Cache) GetOrCompute(k string, compute func() string) string {
	if v, ok := c.Get(k); ok {
		return v
	}
	v := compute() // sans verrou : deux goroutines peuvent calculer la même clé
	c.mu.Lock()
	defer c.mu.Unlock()
	if old, ok := c.data[k]; ok { // une autre goroutine a gagné entre-temps : garder sa valeur
		return old
	}
	c.data[k] = v
	return v
}
```

```go
// Fichier : stats/stats_test.go
package stats

import (
	"fmt"
	"sync"
	"testing"
)

func TestCounterConcurrent(t *testing.T) {
	var c Counter
	var wg sync.WaitGroup
	for g := range 50 {
		wg.Go(func() {
			for range 1000 {
				c.Inc("total")
				c.Inc(fmt.Sprint("g", g%5))
			}
		})
	}
	wg.Wait()
	if got := c.Get("total"); got != 50_000 {
		t.Errorf("total = %d, attendu 50000", got)
	}
	snap := c.Snapshot()
	snap["total"] = 0 // modifier la copie ne touche pas le compteur
	if c.Get("total") != 50_000 {
		t.Error("Snapshot a rendu la map interne au lieu d'une copie")
	}
}

func TestGetOrComputeKeepsFirst(t *testing.T) {
	c := NewCache()
	var mu sync.Mutex // protège calls : les appels à compute sont concurrents
	calls := 0
	var wg sync.WaitGroup
	results := make([]string, 20)
	for i := range 20 {
		wg.Go(func() {
			results[i] = c.GetOrCompute("k", func() string {
				mu.Lock()
				calls++
				n := calls
				mu.Unlock()
				return fmt.Sprint("valeur-", n)
			})
		})
	}
	wg.Wait()
	for _, r := range results[1:] {
		if r != results[0] {
			t.Fatalf("résultats différents : %q et %q", results[0], r)
		}
	}
	t.Logf("compute appelé %d fois pour 20 appels concurrents", calls)
}

// mutexCache : même cache avec un Mutex simple, pour comparer.
type mutexCache struct {
	mu   sync.Mutex
	data map[string]string
}

func (c *mutexCache) Get(k string) (string, bool) {
	c.mu.Lock()
	defer c.mu.Unlock()
	v, ok := c.data[k]
	return v, ok
}

func BenchmarkGetMutex(b *testing.B) {
	c := &mutexCache{data: map[string]string{"k": "v"}}
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			c.Get("k")
		}
	})
}

func BenchmarkGetRWMutex(b *testing.B) {
	c := NewCache()
	c.Set("k", "v")
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			c.Get("k")
		}
	})
}
```

Sortie de `go test -race -v ./stats` (extrait) :

```
--- PASS: TestCounterConcurrent (0.21s)
    stats_test.go:54: compute appelé 3 fois pour 20 appels concurrents
--- PASS: TestGetOrComputeKeepsFirst (0.00s)
PASS
```

Le nombre d'appels à `compute` varie d'une exécution à l'autre (de 1 à 20) : c'est le prix d'un
calcul hors verrou. Ce qui ne varie **jamais**, et que le test vérifie, c'est que les 20 appelants
obtiennent **la même** valeur.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `var c Counter` sans constructeur | Zéro-valeur utile : la map est créée paresseusement, **sous verrou**. |
| `defer c.mu.Unlock()` partout | Aucun chemin ne peut oublier de déverrouiller. |
| `Snapshot` rend `maps.Clone` | La map interne ne sort jamais du verrou ; le test le vérifie en modifiant la copie. |
| 50 goroutines × 1 000 `Inc` | `-race` silencieux et total exact : 50 000. Sans le verrou, le test échoue **et** `-race` le signale. |
| `RLock` dans `Get`, `Lock` dans `Set` | Lectures parallèles, écriture exclusive. |
| `GetOrCompute` | `compute` est appelé **hors** verrou (il peut être long), puis la clé est **revérifiée** sous verrou d'écriture : la première valeur écrite gagne, les autres calculs sont jetés. |
| Le compteur `calls` dans le test | Les appels à `compute` sont concurrents : leur compteur a besoin de **son** verrou. |
| `b.RunParallel` | Lance le corps du benchmark sur `GOMAXPROCS` goroutines : c'est ainsi qu'on mesure la contention. |

## Erreurs fréquentes

1. **Oublier de verrouiller dans une méthode** (« elle ne fait que lire »). Une lecture concurrente
   d'une écriture est une race.
2. **Rendre une référence** aux données protégées (map, slice, pointeur).
3. **Copier une struct qui contient un verrou** (récepteur valeur, passage par valeur).
4. **Verrouiller deux fois** dans la même goroutine.
5. **E/S, channel ou callback sous verrou.**
6. **« Vérifier puis agir »** en deux sections critiques séparées.
7. **`RWMutex` par défaut**, sans mesure.
8. **`sync.Map` partout** à la place d'une map typée.
9. **Deux verrous pris dans des ordres différents** par deux goroutines : interblocage (leçon 10).

Erreurs 1 et 2, vues par le détecteur de races.

#### Programme complet

```go
package main

import (
	"fmt"
	"maps"
	"os"
	"sync"
)

type Scores struct {
	mu   sync.Mutex
	data map[string]int // protégé par mu
}

func (s *Scores) Add(k string) { s.mu.Lock(); defer s.mu.Unlock(); s.data[k]++ }

func (s *Scores) BadLen() int { return len(s.data) } // ✗ « elle ne fait que lire »

func (s *Scores) BadAll() map[string]int { s.mu.Lock(); defer s.mu.Unlock(); return s.data } // ✗ référence

func (s *Scores) All() map[string]int { s.mu.Lock(); defer s.mu.Unlock(); return maps.Clone(s.data) }

func main() {
	s := &Scores{data: map[string]int{}}
	var wg sync.WaitGroup
	wg.Go(func() {
		for i := range 100 {
			s.Add(fmt.Sprint(i))
		}
	})
	wg.Go(func() {
		switch os.Args[1] {
		case "lecture":
			s.BadLen()
		case "fuite":
			_ = s.BadAll()["1"]
		default:
			_ = s.All()["1"]
		}
	})
	wg.Wait()
	fmt.Println(len(s.All()), "scores")
}
```

Sortie :

```
$ go build -race -o prog .
$ ./prog lecture 2>&1 | grep -E 'DATA RACE|exit' | sort -u
WARNING: DATA RACE
$ ./prog fuite 2>&1 | grep -E 'DATA RACE' | sort -u
WARNING: DATA RACE
$ ./prog juste
100 scores
```

## Bonnes pratiques Go

- Verrou et données dans la même struct, non exportés, commentaire « protégé par mu ».
- `Lock` + `defer Unlock` ; sections critiques courtes.
- Méthodes publiques qui verrouillent, méthodes internes `…Locked` qui supposent le verrou pris.
- Rendre des copies.
- `Mutex` par défaut ; `RWMutex` et `sync.Map` sur mesure.
- Toujours tester sous `-race`, avec beaucoup de goroutines et d'itérations.

#### Programme complet

```go
// Fichier : registry.go
package registry

import (
	"fmt"
	"slices"
	"sync"
)

// Registry associe des noms à des adresses. Utilisable par plusieurs goroutines.
type Registry struct {
	mu    sync.Mutex
	addrs map[string][]string // protégé par mu
}

func New() *Registry { return &Registry{addrs: map[string][]string{}} }

// Register ajoute addr ; une adresse déjà connue est une erreur.
func (r *Registry) Register(name, addr string) error {
	r.mu.Lock()
	defer r.mu.Unlock()
	if r.hasLocked(name, addr) { // vérifier ET agir sous le même verrou
		return fmt.Errorf("%s : %s déjà enregistrée", name, addr)
	}
	r.addrs[name] = append(r.addrs[name], addr)
	return nil
}

// hasLocked suppose r.mu pris.
func (r *Registry) hasLocked(name, addr string) bool {
	return slices.Contains(r.addrs[name], addr)
}

// Addrs rend une copie triée.
func (r *Registry) Addrs(name string) []string {
	r.mu.Lock()
	out := slices.Clone(r.addrs[name])
	r.mu.Unlock()
	slices.Sort(out) // le tri se fait hors verrou
	return out
}
```

```go
// Fichier : registry_test.go
package registry

import (
	"fmt"
	"sync"
	"testing"
)

func TestConcurrentRegister(t *testing.T) {
	r := New()
	errs := make([]error, 200)
	var wg sync.WaitGroup
	for i := range errs {
		wg.Go(func() {
			errs[i] = r.Register("api", fmt.Sprintf("10.0.0.%d", i%100)) // chaque adresse deux fois
			r.Addrs("api")
		})
	}
	wg.Wait()
	failed := 0
	for _, err := range errs {
		if err != nil {
			failed++
		}
	}
	if n := len(r.Addrs("api")); n != 100 || failed != 100 {
		t.Errorf("%d adresses et %d refus, attendu 100 et 100", n, failed)
	}
}
```

Sortie :

```
$ go test -race -v .
=== RUN   TestConcurrentRegister
--- PASS: TestConcurrentRegister (0.01s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- `Lock`/`defer Unlock` ; zéro-valeur utilisable ; jamais copié.
- Un verrou protège un **invariant** ; tout accès aux données passe par lui.
- Pas réentrant ; `Unlock` en trop = erreur fatale.
- Rien de lent ni d'inconnu sous verrou.
- « Vérifier puis agir » exige une seule section critique (ou une revérification).
- `RWMutex` : gain seulement sous forte contention de lecture.
- Verrou pour un état partagé, channel pour transférer ou coordonner.

---

➡️ [Exercices](exercices.md)
