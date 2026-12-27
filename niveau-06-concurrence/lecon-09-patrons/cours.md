# Leçon 9 — Patrons de concurrence

> Les huit leçons précédentes ont fourni les briques : goroutines, channels, `select`,
> `WaitGroup`, verrous, `context`. Cette leçon les assemble en **patrons** — des formes
> éprouvées qu'on retrouve dans tout service Go : le **pipeline**, le **worker pool**, le
> **fan-out/fan-in**, et leur version industrielle, **`errgroup`**. Connaître ces formes, c'est
> lire en trois secondes un code concurrent qu'on n'a pas écrit.

## Objectifs

1. Construire un pipeline dont chaque étage ferme sa sortie et respecte l'annulation.
2. Écrire un worker pool à N goroutines (fan-out) qui fusionne ses résultats (fan-in).
3. Utiliser `errgroup` : première erreur, annulation des autres, limite de concurrence.
4. Choisir le bon patron, et savoir quand n'en utiliser aucun.

## Explication

### Le pipeline

Une suite d'étages reliés par des channels ; chaque étage est une fonction qui **reçoit** un
`<-chan` et **rend** un `<-chan` :

```go
func stage(ctx context.Context, in <-chan A) <-chan B {
	out := make(chan B)
	go func() {
		defer close(out)                 // 1. l'étage ferme sa sortie (leçon 3)
		for a := range in {              // 2. il s'arrête quand l'amont a fermé
			select {
			case out <- transform(a):
			case <-ctx.Done():           // 3. il s'arrête si l'aval a abandonné
				return
			}
		}
	}()
	return out
}
```

Les trois règles du pipeline :

1. **Chaque étage ferme sa sortie** : la fin se propage vers l'aval.
2. **Chaque étage écoute l'annulation** : si le consommateur final s'arrête (erreur, délai),
   l'annulation remonte vers l'amont et **toutes** les goroutines se terminent. Sans le `case
   <-ctx.Done()`, un étage resterait bloqué pour toujours sur un envoi que plus personne ne lit —
   la fuite classique des pipelines.
3. **Chaque étage rend `<-chan`** : l'appelant ne peut ni écrire, ni fermer.

Un échange sur un channel n'est pas gratuit : de l'ordre de la centaine de nanosecondes. Un pipeline n'est utile que si
chaque étage a un travail **conséquent** par élément — sinon, envoyer des **lots**.

#### Programme complet

```go
package main

import (
	"context"
	"fmt"
	"runtime"
	"strings"
	"time"
)

// source émet 0, 1, 2… jusqu'à l'annulation : un flux sans fin.
func source(ctx context.Context) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for n := 0; ; n++ {
			select {
			case out <- n:
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}

// stage est l'étage générique : il ferme sa sortie, suit son entrée et écoute ctx.
func stage[A, B any](ctx context.Context, in <-chan A, f func(A) B) <-chan B {
	out := make(chan B)
	go func() {
		defer close(out)
		for a := range in {
			select {
			case out <- f(a):
			case <-ctx.Done():
				return
			}
		}
	}()
	return out
}

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	squares := stage(ctx, source(ctx), func(n int) int { return n * n })
	bars := stage(ctx, squares, func(n int) string { return strings.Repeat("#", n) })

	for s := range bars {
		if len(s) > 10 {
			break // le consommateur s'arrête alors que la source est infinie
		}
		fmt.Printf("%q\n", s)
	}
	fmt.Println("goroutines avant cancel :", runtime.NumGoroutine())
	cancel() // l'annulation atteint tous les étages
	time.Sleep(20 * time.Millisecond)
	fmt.Println("goroutines après cancel :", runtime.NumGoroutine())
}
```

Sortie :

```
""
"#"
"####"
"#########"
goroutines avant cancel : 4
goroutines après cancel : 1
```

### Le worker pool (fan-out / fan-in)

Pour paralléliser un étage coûteux : N goroutines lisent **le même** channel d'entrée (*fan-out* :
chaque élément est pris par **un seul** worker), et écrivent sur **un** channel de sortie commun
(*fan-in*), fermé par un coordinateur quand tous les workers ont fini (leçon 3).

```go
for range workers {
	wg.Go(func() {
		for j := range jobs {        // les workers se partagent les tâches
			out <- process(j)
		}
	})
}
go func() { wg.Wait(); close(out) }()
```

Différence avec « une goroutine par tâche » (leçon 1) : le nombre de goroutines est **borné**, quel
que soit le nombre de tâches. C'est indispensable dès que les tâches consomment une ressource limitée
(descripteurs de fichiers, connexions à une base, mémoire).

**L'ordre est perdu** : les résultats arrivent dans l'ordre de **fin**, pas d'entrée. Si l'ordre
compte, transporter un indice et trier ou ranger à la fin (exemple).

Combien de workers ? Pour du **calcul**, de l'ordre de `GOMAXPROCS` (leçon 1). Pour des **E/S**
(réseau, disque), davantage, limité par la ressource en aval (une base qui accepte 20 connexions →
au plus 20 workers). On **mesure**.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

type answer struct{ index, value int }

// pool applique f aux entrées avec un nombre fixe de workers.
func pool(in []int, workers int, f func(int) int) (values []int, arrival []int) {
	jobs := make(chan answer)
	out := make(chan answer)
	var wg sync.WaitGroup
	for range workers { // fan-out : tous lisent jobs
		wg.Go(func() {
			for j := range jobs {
				out <- answer{j.index, f(j.value)}
			}
		})
	}
	go func() { // alimente les workers, puis annonce la fin
		defer close(jobs)
		for i, v := range in {
			jobs <- answer{i, v}
		}
	}()
	go func() { wg.Wait(); close(out) }() // fan-in : une seule fermeture, après tous les envois

	values = make([]int, len(in))
	for a := range out {
		arrival = append(arrival, a.index)
		values[a.index] = a.value // l'indice rétablit l'ordre
	}
	return values, arrival
}

func main() {
	in := []int{40, 5, 20, 1} // durées en millisecondes
	f := func(ms int) int { time.Sleep(time.Duration(ms) * time.Millisecond); return ms * 10 }

	values, arrival := pool(in, 4, f)
	fmt.Println("4 workers, arrivée :", arrival)
	fmt.Println("rangés             :", values)
	_, arrival = pool(in, 1, f)
	fmt.Println("1 worker,  arrivée :", arrival) // un seul worker : ordre d'entrée
}
```

Sortie :

```
4 workers, arrivée : [3 1 2 0]
rangés             : [400 50 200 10]
1 worker,  arrivée : [0 1 2 3]
```

### Le sémaphore

Variante plus simple quand on lance déjà une goroutine par tâche mais qu'on veut en limiter le
nombre **actif** : un channel bufferisé de capacité N (leçon 5, exercice intermédiaire). Ou
`errgroup.SetLimit`, ci-dessous.

#### Programme complet

```go
package main

import (
	"context"
	"fmt"
	"sync"
	"sync/atomic"
	"time"
)

// Semaphore : N jetons. Acquire attend une place, ou l'annulation.
type Semaphore chan struct{}

func (s Semaphore) Acquire(ctx context.Context) error {
	select {
	case s <- struct{}{}:
		return nil
	case <-ctx.Done():
		return ctx.Err()
	}
}

func (s Semaphore) Release() { <-s }

func main() {
	sem := make(Semaphore, 3)
	var active atomic.Int32
	var over atomic.Bool
	var wg sync.WaitGroup
	for range 30 { // 30 goroutines existent, 3 travaillent
		wg.Go(func() {
			if sem.Acquire(context.Background()) != nil {
				return
			}
			defer sem.Release()
			if active.Add(1) > 3 {
				over.Store(true)
			}
			time.Sleep(time.Millisecond)
			active.Add(-1)
		})
	}
	wg.Wait()
	fmt.Println("plus de 3 actives :", over.Load())

	for range 3 {
		sem.Acquire(context.Background())
	}
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Millisecond)
	defer cancel()
	fmt.Println("plein :", sem.Acquire(ctx))
}
```

Sortie :

```
plus de 3 actives : false
plein : context deadline exceeded
```

### `errgroup` : le patron industriel

Le module `golang.org/x/sync` (maintenu par l'équipe Go, hors bibliothèque standard) fournit
`errgroup` :

```go
g, ctx := errgroup.WithContext(ctx)
g.SetLimit(8)                            // au plus 8 goroutines actives (g.Go bloque au-delà)
for _, item := range items {
	g.Go(func() error {
		return process(ctx, item)        // une erreur annule ctx pour toutes les autres
	})
}
if err := g.Wait(); err != nil {         // attend TOUTES les goroutines, rend la PREMIÈRE erreur
	return err
}
```

Il réunit en quelques lignes ce que la leçon 8 construisait à la main (`WaitGroup` +
`WithCancelCause`) : attente de toutes les goroutines, **première erreur** rendue, **annulation** du
contexte partagé dès cette erreur, et limite de concurrence. `g.TryGo` lance seulement si la limite
n'est pas atteinte.

Deux précisions :

- `Wait` attend **toutes** les goroutines, même après la première erreur : les autres doivent donc
  **respecter `ctx`**, sinon `Wait` attend leur fin normale.
- Les erreurs suivantes sont **perdues**. Si toutes comptent, collecter dans un slice (une case par
  tâche) et `errors.Join`.

Ajouter la dépendance : `go get golang.org/x/sync`.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require golang.org/x/sync v0.22.0
```

```go
// Fichier : main.go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"

	"golang.org/x/sync/errgroup"
)

var errDown = errors.New("serveur B en panne")

func call(ctx context.Context, d time.Duration, err error) error {
	select {
	case <-time.After(d):
		return err
	case <-ctx.Done():
		return ctx.Err()
	}
}

func main() {
	// Première erreur rendue ; les autres tâches sont annulées, et attendues.
	g, ctx := errgroup.WithContext(context.Background())
	ends := make([]error, 3)
	start := time.Now()
	for i, t := range []struct {
		d   time.Duration
		err error
	}{{time.Hour, nil}, {10 * time.Millisecond, errDown}, {time.Hour, nil}} {
		g.Go(func() error {
			ends[i] = call(ctx, t.d, t.err)
			return ends[i]
		})
	}
	fmt.Println("Wait :", g.Wait(), "| en moins d'une seconde :", time.Since(start) < time.Second)
	fmt.Println("fins :", ends)
	fmt.Println("cause du contexte :", context.Cause(ctx))

	// TryGo : lance seulement s'il reste une place.
	var h errgroup.Group // zéro-valeur : pas de contexte, pas d'annulation
	h.SetLimit(2)
	release := make(chan struct{})
	for i := range 3 {
		ok := h.TryGo(func() error { <-release; return nil })
		fmt.Println("TryGo", i, ok)
	}
	close(release)
	fmt.Println(h.Wait())

	// Après un Wait sans erreur, le contexte est annulé aussi : ne pas le réutiliser.
	g2, ctx2 := errgroup.WithContext(context.Background())
	g2.Go(func() error { return nil })
	fmt.Println(g2.Wait(), "|", ctx2.Err())
}
```

Sortie :

```
Wait : serveur B en panne | en moins d'une seconde : true
fins : [context canceled serveur B en panne context canceled]
cause du contexte : serveur B en panne
TryGo 0 true
TryGo 1 true
TryGo 2 false
<nil>
<nil> | context canceled
```

### Choisir

| Besoin | Patron |
|---|---|
| quelques tâches indépendantes, toutes nécessaires, arrêt à la première erreur | **`errgroup`** |
| beaucoup de tâches, ressource limitée | **`errgroup` + `SetLimit`** ou **worker pool** |
| flux continu d'éléments, plusieurs transformations successives | **pipeline** |
| un étage coûteux dans un pipeline | **worker pool** pour cet étage |
| une seule tâche en arrière-plan | une goroutine + `context` |
| du travail rapide et en petite quantité | **aucun** — une boucle |

Le dernier cas est le plus fréquent. La concurrence a un coût de lecture, de test et de débogage :
elle se justifie par un gain mesuré ou par une structure naturellement concurrente (serveur).

Le dernier cas du tableau, mesuré : le même travail minuscule, en boucle puis avec un worker pool.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func loop(xs []int) (sum int) {
	for _, x := range xs {
		sum += x * x
	}
	return sum
}

func pooled(xs []int, workers int) (sum int) {
	in, out := make(chan int), make(chan int)
	var wg sync.WaitGroup
	for range workers {
		wg.Go(func() {
			for x := range in {
				out <- x * x
			}
		})
	}
	go func() {
		for _, x := range xs {
			in <- x
		}
		close(in)
		wg.Wait()
		close(out)
	}()
	for v := range out {
		sum += v
	}
	return sum
}

func main() {
	xs := make([]int, 200_000)
	for i := range xs {
		xs[i] = i
	}
	start := time.Now()
	a := loop(xs)
	dLoop := time.Since(start)
	start = time.Now()
	b := pooled(xs, 4)
	dPool := time.Since(start)
	fmt.Println("même somme :", a == b)
	fmt.Println("la boucle est au moins 50 fois plus rapide :", dPool > 50*dLoop)
}
```

Sortie :

```
même somme : true
la boucle est au moins 50 fois plus rapide : true
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27

require golang.org/x/sync v0.22.0
```

```go
// Fichier : main.go
package main

import (
	"cmp"
	"context"
	"crypto/sha256"
	"errors"
	"fmt"
	"slices"
	"strings"
	"sync"

	"golang.org/x/sync/errgroup"
)

type job struct {
	id   int
	text string
}

type result struct {
	id    int
	words int
	sum   string
}

// ---- 1. Pipeline : générer → transformer → collecter, chaque étage ferme sa sortie. ----

func generate(ctx context.Context, texts []string) <-chan job {
	out := make(chan job)
	go func() {
		defer close(out)
		for i, t := range texts {
			select {
			case out <- job{id: i, text: t}:
			case <-ctx.Done(): // le consommateur a abandonné : on arrête de produire
				return
			}
		}
	}()
	return out
}

// ---- 2. Worker pool : N goroutines lisent le même channel (fan-out),
//         écrivent sur un channel commun (fan-in), fermé par un coordinateur. ----

func workerPool(ctx context.Context, jobs <-chan job, workers int) <-chan result {
	out := make(chan result)
	var wg sync.WaitGroup
	for range workers {
		wg.Go(func() {
			for j := range jobs {
				r := result{id: j.id, words: len(strings.Fields(j.text)),
					sum: fmt.Sprintf("%x", sha256.Sum256([]byte(j.text)))[:8]}
				select {
				case out <- r:
				case <-ctx.Done():
					return
				}
			}
		})
	}
	go func() {
		wg.Wait()
		close(out)
	}()
	return out
}

// ---- 3. errgroup : la même chose, avec arrêt à la première erreur et limite de concurrence. ----

var ErrEmpty = errors.New("texte vide")

func analyze(ctx context.Context, texts []string, limit int) ([]result, error) {
	g, ctx := errgroup.WithContext(ctx) // ctx est annulé à la première erreur
	g.SetLimit(limit)                   // au plus `limit` goroutines actives
	results := make([]result, len(texts))
	for i, t := range texts {
		g.Go(func() error {
			if err := ctx.Err(); err != nil { // déjà annulé : inutile de commencer
				return err
			}
			if strings.TrimSpace(t) == "" {
				return fmt.Errorf("texte %d : %w", i, ErrEmpty)
			}
			results[i] = result{id: i, words: len(strings.Fields(t))}
			return nil
		})
	}
	if err := g.Wait(); err != nil { // attend TOUTES les goroutines, rend la première erreur
		return nil, err
	}
	return results, nil
}

func main() {
	texts := []string{"le chat dort", "go est simple", "un deux trois quatre", "fin"}

	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	var got []result
	for r := range workerPool(ctx, generate(ctx, texts), 3) {
		got = append(got, r)
	}
	slices.SortFunc(got, func(a, b result) int { return cmp.Compare(a.id, b.id) }) // l'ordre d'arrivée est quelconque
	for _, r := range got {
		fmt.Printf("#%d %d mots %s\n", r.id, r.words, r.sum)
	}

	res, err := analyze(context.Background(), texts, 2)
	fmt.Println(len(res), "analysés, erreur :", err)

	_, err = analyze(context.Background(), []string{"a", " ", "b"}, 2)
	fmt.Println("erreur :", err, "| vide ?", errors.Is(err, ErrEmpty))
}
```

Sortie (`go get golang.org/x/sync` au préalable) :

```
#0 3 mots f15433f0
#1 3 mots 0f18b063
#2 4 mots 117d6bf5
#3 1 mots a383bcb7
4 analysés, erreur : <nil>
erreur : texte 1 : texte vide | vide ? true
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `generate` | Premier étage : ferme sa sortie, et abandonne si `ctx` est annulé — un générateur qui ignorerait `ctx` resterait bloqué pour toujours si le consommateur s'arrêtait tôt. |
| `workerPool(…, 3)` | Trois goroutines seulement, quel que soit le nombre de textes. Les quatre textes sont répartis entre elles. |
| `select` sur `out <- r` et `ctx.Done()` | Un worker ne reste jamais bloqué sur un résultat que plus personne n'attend. |
| `wg.Wait()` puis `close(out)` | Fan-in : plusieurs émetteurs, un coordinateur qui ferme (leçon 3). |
| `slices.SortFunc` par `id` | Les résultats arrivent dans l'ordre de fin ; on rétablit l'ordre d'entrée. |
| `errgroup.WithContext` + `SetLimit(2)` | Au plus deux analyses simultanées ; la première erreur annule `ctx`. |
| `if err := ctx.Err(); err != nil` en tête | Une tâche lancée après l'annulation ne commence même pas. |
| `results[i] = …` | Une case par tâche (leçon 5) : pas de verrou. |
| `errors.Is(err, ErrEmpty)` | L'erreur rendue par `Wait` est celle de la goroutine, avec son contexte. |

## Erreurs fréquentes

1. **Un étage de pipeline qui n'écoute pas `ctx`** : fuite dès que l'aval s'arrête tôt.
2. **Un étage qui oublie de fermer sa sortie** : l'aval attend pour toujours.
3. **Un worker qui ferme le channel de sortie** commun : les autres paniquent.
4. **Une goroutine par tâche sans limite** sur des millions de tâches ou une ressource limitée.
5. **Supposer l'ordre des résultats** d'un worker pool.
6. **`errgroup` avec des tâches qui ignorent `ctx`** : `Wait` attend la fin de tout, l'annulation ne
   sert à rien.
7. **Croire que `errgroup` rend toutes les erreurs.**
8. **Un pipeline pour du travail minuscule** : plus lent que la boucle.

Erreurs 2 et 3.

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"sync"
	"time"
)

func main() {
	out := make(chan int)
	var wg sync.WaitGroup
	for i := range 3 {
		wg.Go(func() {
			time.Sleep(time.Duration(i) * 10 * time.Millisecond)
			out <- i
			if os.Args[1] == "worker" {
				close(out) // ✗ les autres workers vont encore envoyer
			}
		})
	}
	if os.Args[1] == "worker" {
		for range out {
		}
		time.Sleep(100 * time.Millisecond)
		return
	}
	for v := range out { // ✗ personne ne ferme out
		_ = v
	}
	fmt.Println("jamais atteint")
}
```

Sortie :

```
$ go build -o prog .
$ ./prog oubli 2>&1 | grep -E '^fatal|^goroutine 1 '
fatal error: all goroutines are asleep - deadlock!
goroutine 1 [chan receive]:
$ ./prog worker 2>&1 | grep '^panic:'
panic: send on closed channel [recovered, repanicked]
```

## Bonnes pratiques Go

- Étage de pipeline : `defer close(out)`, `range in`, `select` avec `ctx.Done()`, rend `<-chan`.
- Worker pool : nombre de workers **mesuré**, résultats indexés si l'ordre compte.
- `errgroup.WithContext` + `SetLimit` comme choix par défaut pour « N tâches, arrêt à la première erreur ».
- Toute fonction lancée dans un groupe reçoit et respecte le `ctx` du groupe.
- Commencer séquentiel ; paralléliser sur mesure.

Une fonction de façade : l'appelant ne voit ni channel ni goroutine.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require golang.org/x/sync v0.22.0
```

```go
// Fichier : main.go
package main

import (
	"context"
	"errors"
	"fmt"

	"golang.org/x/sync/errgroup"
)

// ForEach applique f à chaque élément, au plus limit à la fois ; résultats dans l'ordre,
// arrêt à la première erreur.
func ForEach[T, R any](ctx context.Context, in []T, limit int, f func(context.Context, T) (R, error)) ([]R, error) {
	g, ctx := errgroup.WithContext(ctx)
	g.SetLimit(limit)
	out := make([]R, len(in))
	for i, v := range in {
		g.Go(func() error {
			if err := ctx.Err(); err != nil {
				return err // déjà annulé : ne pas commencer
			}
			r, err := f(ctx, v)
			if err != nil {
				return fmt.Errorf("élément %d : %w", i, err)
			}
			out[i] = r
			return nil
		})
	}
	if err := g.Wait(); err != nil {
		return nil, err
	}
	return out, nil
}

func main() {
	inv := func(_ context.Context, n int) (int, error) {
		if n == 0 {
			return 0, errors.New("division par zéro")
		}
		return 1000 / n, nil
	}
	fmt.Println(ForEach(context.Background(), []int{1, 2, 4, 5}, 2, inv))
	fmt.Println(ForEach(context.Background(), []int{1, 0, 4}, 2, inv))

	ctx, cancel := context.WithCancel(context.Background())
	cancel()
	fmt.Println(ForEach(ctx, []int{1, 2}, 2, inv))
}
```

Sortie :

```
[1000 500 250 200] <nil>
[] élément 1 : division par zéro
[] context canceled
```

## Ce que je dois retenir

- **Pipeline** : étages reliés par channels ; chacun ferme sa sortie et écoute l'annulation.
- **Worker pool** : N goroutines sur un même channel d'entrée (fan-out), une sortie commune fermée
  par un coordinateur (fan-in).
- **`errgroup`** : `WithContext`, `Go`, `SetLimit`, `Wait` → première erreur + annulation des autres.
- L'ordre des résultats d'un pool n'est pas garanti.
- Le nombre de goroutines doit être **borné** quand les tâches sont nombreuses ou les ressources limitées.

---

➡️ [Exercices](exercices.md)
