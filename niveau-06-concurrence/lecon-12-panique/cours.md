# Leçon 12 — Panique et goroutines

> Au niveau 2 (leçon 7), `recover` arrêtait une panique dans un `defer`. Une règle avait été
> annoncée sans être démontrée : **`recover` ne protège que sa propre goroutine**. Dans un
> programme concurrent, c'est décisif : une seule goroutine qui panique, n'importe où, **arrête
> tout le processus** — tous les clients d'un serveur, toutes les tâches en cours. Cette leçon
> montre pourquoi, et comment construire des frontières qui contiennent une panique sans en cacher
> la cause.

## Objectifs

1. Comprendre pourquoi une panique non récupérée dans une goroutine tue le programme.
2. Placer `recover` au bon endroit : à l'entrée de chaque goroutine qu'on veut protéger.
3. Transformer une panique en erreur **avec sa pile**.
4. Superviser un worker : redémarrer avec un plafond et une attente croissante.

## Explication

### Une panique tue le processus

```go
func main() {
	defer func() { recover() }()     // ne sert à rien pour l'autre goroutine
	go func() { panic("boum") }()
	time.Sleep(time.Second)
}
```

```
panic: boum

goroutine 7 [running]:
main.main.func2()
…
exit status 2
```

Une panique remonte la pile **de la goroutine** qui panique, en exécutant ses `defer`. Si elle
atteint le sommet de cette pile sans être récupérée, le runtime **arrête le programme entier**. Il n'y a
pas de relation parent-enfant entre goroutines : celle qui a lancé `go func()` n'est pas « au-dessus »
dans la pile de l'autre. Son `defer`/`recover` ne voit rien.

Conséquence : **toute goroutine qui exécute du code susceptible de paniquer — y compris du code
qu'on n'a pas écrit — est un point de défaillance du processus entier**.

C'est vrai aussi des goroutines lancées par des bibliothèques : `errgroup` (v0.22, mesuré) ne
récupère pas les paniques — une panique dans `g.Go` tue le programme, et le `recover` de `main` n'y
peut rien.

Une panique récupérée dans sa propre goroutine, puis une autre qui ne l'est pas. (Le `recover` placé dans `main` est l'objet de l'exercice E1.)

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"time"
)

func task(protected bool) {
	defer fmt.Println("tâche : defer exécuté") // les defer de CETTE goroutine s'exécutent
	if protected {
		defer func() { fmt.Println("tâche : récupéré", recover()) }()
	}
	var p *struct{ n int }
	p.n++ // panique : déréférencement nil
}

func main() {
	go task(len(os.Args) == 1)
	time.Sleep(50 * time.Millisecond)
	fmt.Println("fin normale de main") // jamais atteint si la panique n'est pas récupérée
}
```

Sortie :

```
$ go build -o prog .
$ ./prog
tâche : récupéré runtime error: invalid memory address or nil pointer dereference
tâche : defer exécuté
fin normale de main
$ ./prog sans 2>&1 | grep -E '^panic:|^tâche|^fin'
tâche : defer exécuté
panic: runtime error: invalid memory address or nil pointer dereference
```

### Le `recover` à l'entrée de la goroutine

Pour protéger une goroutine, le `defer`/`recover` doit être **dans** sa fonction, en premier :

```go
go func() {
	defer func() {
		if r := recover(); r != nil {
			// la goroutine s'arrête, le programme continue
		}
	}()
	travail()
}()
```

On l'encapsule dans une fonction utilitaire (`safe`, `Go` dans l'exemple) pour ne pas le répéter.
C'est exactement ce que fait `net/http` : chaque requête est servie dans sa goroutine, protégée par un
`recover` qui journalise la panique et coupe **cette** connexion seulement (niveau 7).

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
)

// guard s'utilise avec defer : recover doit être appelé DIRECTEMENT par la fonction différée.
func guard(name string) {
	if r := recover(); r != nil {
		fmt.Printf("%s : arrêtée (%v)\n", name, r)
	}
}

func helper() any { return recover() }

func main() {
	var wg sync.WaitGroup
	results := make([]string, 3)
	for i, divisor := range []int{2, 0, 5} {
		wg.Go(func() {
			defer guard(fmt.Sprint("tâche ", i)) // en premier dans la goroutine
			results[i] = fmt.Sprint(10 / divisor)
		})
	}
	wg.Wait() // wg.Go appelle Done même si la tâche a paniqué puis récupéré
	fmt.Printf("%q\n", results)

	// Un niveau d'appel de trop : recover rend nil.
	func() {
		defer func() { fmt.Println("récupéré directement :", recover()) }()
		defer func() { fmt.Println("via une autre fonction :", helper()) }()
		panic("boum")
	}()
}
```

Sortie :

```
tâche 1 : arrêtée (runtime error: integer divide by zero)
["5" "" "2"]
via une autre fonction : <nil>
récupéré directement : boum
```

### Ne pas cacher la panique

Récupérer une panique n'est **pas** la corriger. Une panique signale un **bug** (N2 L7) : accès hors
bornes, map nil, déréférencement nil, invariant violé. La récupérer sans rien dire, c'est transformer
un plantage visible en corruption silencieuse.

Une frontière de récupération correcte :

1. **capture la pile** au moment de la panique (`runtime/debug.Stack()`, dans le `defer`) — après,
   elle est perdue ;
2. **transforme** la panique en **erreur** typée (`*PanicError`), que l'appelant peut tester avec
   `errors.As` ;
3. **journalise** avec la pile (niveau 12) et alimente une métrique : une panique en production doit
   déclencher une alerte et un correctif.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"io/fs"
	"runtime/debug"
	"strings"
)

type PanicError struct {
	Value any
	Stack []byte
}

func (e *PanicError) Error() string { return fmt.Sprintf("panique : %v", e.Value) }

// Unwrap laisse errors.Is atteindre une erreur passée à panic.
func (e *PanicError) Unwrap() error {
	err, _ := e.Value.(error)
	return err
}

func parse(xs []int) int { return xs[3] } // un bug : hors bornes

func protect(f func()) (err error) {
	defer func() {
		if r := recover(); r != nil {
			err = &PanicError{r, debug.Stack()} // ici, la pile contient encore parse
		}
	}()
	f()
	return nil
}

func main() {
	err := protect(func() { parse([]int{1}) })
	fmt.Println(err)
	var pe *PanicError
	if errors.As(err, &pe) {
		fmt.Println("la pile nomme le coupable :", strings.Contains(string(pe.Stack), "main.parse"))
	}
	late := debug.Stack() // trop tard : la pile de la panique a disparu
	fmt.Println("après coup :", strings.Contains(string(late), "main.parse"))

	err = protect(func() { panic(fmt.Errorf("lecture : %w", fs.ErrNotExist)) })
	fmt.Println(err, "|", errors.Is(err, fs.ErrNotExist))
	fmt.Println(protect(func() {}))
}
```

Sortie :

```
panique : runtime error: index out of range [3] with length 1
la pile nomme le coupable : true
après coup : false
panique : lecture : file does not exist | true
<nil>
```

### Où placer les frontières

| Frontière | Pourquoi |
|---|---|
| entrée de chaque **requête** d'un serveur | un bug sur une requête ne doit pas faire tomber les autres (`net/http` le fait déjà) |
| entrée de chaque **tâche** d'un worker pool | une tâche corrompue ne doit pas tuer le pool |
| entrée des goroutines de **longue durée** (boucles de service) | pour les **superviser** |
| **pas** dans chaque fonction | ce serait cacher des bugs ; les frontières sont rares et explicites |

Et **jamais** pour du flux de contrôle normal : une erreur attendue est une `error`, pas une panique.

Une seule frontière, à l'entrée de chaque requête ; les fonctions internes n'en ont pas.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"sync"
)

var errEmpty = errors.New("nom vide")

// lookup : une situation attendue est une erreur, pas une panique.
func lookup(name string) (int, error) {
	if name == "" {
		return 0, errEmpty
	}
	ages := map[string]int{"awa": 30, "bob": 0}
	return 100 / ages[name], nil // bug pour un âge nul ; pas de recover ici
}

// serve est la frontière : une requête qui panique rend une réponse, les autres continuent.
func serve(name string) (reply string) {
	defer func() {
		if r := recover(); r != nil {
			reply = fmt.Sprintf("500 erreur interne (%v)", r)
		}
	}()
	n, err := lookup(name)
	if err != nil {
		return "400 " + err.Error()
	}
	return fmt.Sprint("200 ", n)
}

func main() {
	names := []string{"awa", "", "bob", "awa"}
	replies := make([]string, len(names))
	var wg sync.WaitGroup
	for i, n := range names {
		wg.Go(func() { replies[i] = serve(n) })
	}
	wg.Wait()
	for i, r := range replies {
		fmt.Printf("%q → %s\n", names[i], r)
	}
}
```

Sortie :

```
"awa" → 200 3
"" → 400 nom vide
"bob" → 500 erreur interne (runtime error: integer divide by zero)
"awa" → 200 3
```

### Ce qu'on ne peut pas récupérer

Certaines erreurs fatales du runtime **ne sont pas des paniques** et ne passent pas par `recover` :
`fatal error: concurrent map writes`, `fatal error: all goroutines are asleep - deadlock!`,
`fatal error: sync: unlock of unlocked mutex`, l'épuisement de la mémoire, le débordement de pile.
Aucune frontière ne les arrête. Ils se préviennent (`-race`, conception), ils ne se rattrapent pas.

Deux erreurs fatales, sous un `recover` pourtant bien placé. (La map concurrente et le débordement de pile sont l'objet de l'exercice E4.)

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"sync"
)

func main() {
	defer func() { fmt.Println("récupéré :", recover()) }()
	switch os.Args[1] {
	case "panique":
		var wg sync.WaitGroup
		wg.Done() // une panique ordinaire
	case "verrou":
		var mu sync.Mutex
		mu.Unlock() // une erreur fatale
	case "blocage":
		<-make(chan int)
	}
}
```

Sortie :

```
$ go build -o prog .
$ ./prog panique
récupéré : sync: negative WaitGroup counter
$ ./prog verrou 2>&1 | grep -E '^fatal|récup'
fatal error: sync: unlock of unlocked mutex
$ ./prog blocage 2>&1 | grep -E '^fatal|récup'
fatal error: all goroutines are asleep - deadlock!
```

### Superviser

Un **superviseur** relance un worker qui s'est arrêté sur une erreur ou une panique — l'idée vient du
monde Erlang (« let it crash ») :

- **un plafond** de redémarrages : un worker qui échoue toujours (disque plein, configuration fausse)
  ne doit pas être relancé à l'infini ;
- **une attente croissante** entre deux essais (*backoff*), pour ne pas boucler à 100 % de CPU ni
  marteler une dépendance en panne ;
- **un arrêt** sur annulation du contexte ;
- **une remontée** finale de l'erreur quand on abandonne.

Le redémarrage a du sens si l'échec est **transitoire** (connexion perdue, ressource temporairement
indisponible) ou si l'état du worker est reconstruit à chaque démarrage. Relancer un worker dont l'état
partagé a été laissé incohérent par la panique ne fait que propager la corruption.

Le superviseur est testé en temps virtuel : les attentes se lisent exactement.

#### Programme complet

```go
// Fichier : supervise.go
package supervise

import (
	"context"
	"fmt"
	"time"
)

// run exécute f et transforme une panique en erreur.
func run(ctx context.Context, f func(context.Context) error) (err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("panique : %v", r)
		}
	}()
	return f(ctx)
}

// Policy fixe les limites d'un superviseur.
type Policy struct {
	Restarts       int
	First, Ceiling time.Duration // première attente, attente maximale
}

// Supervise relance f après un échec : plafond, attente doublée mais bornée, arrêt sur ctx, erreur remontée.
func (p Policy) Supervise(ctx context.Context, f func(context.Context) error) error {
	wait := p.First
	for n := 0; ; n++ {
		err := run(ctx, f)
		if err == nil {
			return nil
		}
		if n == p.Restarts {
			return fmt.Errorf("abandon après %d redémarrages : %w", n, err)
		}
		select {
		case <-time.After(wait):
			wait = min(wait*2, p.Ceiling)
		case <-ctx.Done():
			return fmt.Errorf("arrêté : %w", context.Cause(ctx))
		}
	}
}
```

```go
// Fichier : supervise_test.go
package supervise

import (
	"context"
	"errors"
	"testing"
	"testing/synctest"
	"time"
)

var errDisk = errors.New("disque plein")

func TestSupervise(t *testing.T) {
	p := Policy{Restarts: 5, First: time.Second, Ceiling: 4 * time.Second}

	t.Run("échec transitoire", func(t *testing.T) {
		synctest.Test(t, func(t *testing.T) {
			var at []time.Duration
			start := time.Now()
			err := p.Supervise(t.Context(), func(context.Context) error {
				at = append(at, time.Since(start))
				if len(at) < 4 {
					panic("connexion perdue")
				}
				return nil
			})
			t.Log("essais à", at, "erreur", err)
		})
	})
	t.Run("échec permanent", func(t *testing.T) {
		synctest.Test(t, func(t *testing.T) {
			start := time.Now()
			err := p.Supervise(t.Context(), func(context.Context) error { return errDisk })
			if !errors.Is(err, errDisk) {
				t.Errorf("err = %v", err)
			}
			t.Log(err, "en", time.Since(start)) // 1+2+4+4+4 s
		})
	})
	t.Run("annulation", func(t *testing.T) {
		synctest.Test(t, func(t *testing.T) {
			ctx, cancel := context.WithTimeout(t.Context(), 2*time.Second)
			defer cancel()
			t.Log(p.Supervise(ctx, func(context.Context) error { return errDisk }))
		})
	})
}
```

Sortie :

```
$ go test -v .
=== RUN   TestSupervise
=== RUN   TestSupervise/échec_transitoire
    supervise_test.go:27: essais à [0s 1s 3s 7s] erreur <nil>
=== RUN   TestSupervise/échec_permanent
    supervise_test.go:37: abandon après 5 redémarrages : disque plein en 15s
=== RUN   TestSupervise/annulation
    supervise_test.go:44: arrêté : context deadline exceeded
--- PASS: TestSupervise (0.00s)
    --- PASS: TestSupervise/échec_transitoire (0.00s)
    --- PASS: TestSupervise/échec_permanent (0.00s)
    --- PASS: TestSupervise/annulation (0.00s)
PASS
ok  	exemple	(cached)
```

## Exemple

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"runtime/debug"
	"strings"
	"sync"
	"time"
)

// PanicError transporte une panique récupérée, avec la pile de la goroutine qui a paniqué.
type PanicError struct {
	Value any
	Stack []byte
}

func (e *PanicError) Error() string { return fmt.Sprintf("panique : %v", e.Value) }

// safe exécute f et transforme une panique en erreur. Le recover est DANS la goroutine
// qui exécute f : c'est la seule place où il peut fonctionner.
func safe(f func() error) (err error) {
	defer func() {
		if r := recover(); r != nil {
			err = &PanicError{Value: r, Stack: debug.Stack()}
		}
	}()
	return f()
}

// Go lance f dans une goroutine protégée et rend son erreur (panique comprise) sur un channel.
func Go(wg *sync.WaitGroup, f func() error) <-chan error {
	errc := make(chan error, 1)
	wg.Go(func() { errc <- safe(f) })
	return errc
}

// supervise relance worker après une erreur ou une panique, au plus maxRestarts fois,
// avec une attente croissante ; s'arrête quand ctx est annulé.
func supervise(ctx context.Context, name string, maxRestarts int, worker func(context.Context) error) error {
	backoff := time.Millisecond
	for attempt := 0; ; attempt++ {
		err := safe(func() error { return worker(ctx) })
		if err == nil || ctx.Err() != nil {
			return err
		}
		if attempt == maxRestarts {
			return fmt.Errorf("%s : abandon après %d redémarrages : %w", name, maxRestarts, err)
		}
		fmt.Printf("%s : redémarrage %d après « %v »\n", name, attempt+1, err)
		select {
		case <-time.After(backoff):
			backoff *= 2
		case <-ctx.Done():
			return ctx.Err()
		}
	}
}

func main() {
	// 1. Une panique dans une goroutine protégée devient une erreur ; le programme continue.
	var wg sync.WaitGroup
	e1 := Go(&wg, func() error { return nil })
	e2 := Go(&wg, func() error {
		var m map[string]int
		m["x"] = 1 // panique : assignment to entry in nil map
		return nil
	})
	wg.Wait()
	fmt.Println("tâche 1 :", <-e1)
	err := <-e2
	fmt.Println("tâche 2 :", err)
	var pe *PanicError
	if errors.As(err, &pe) {
		fmt.Println("pile capturée :", strings.Contains(string(pe.Stack), "main.main.func"))
	}

	// 2. Un superviseur : un worker qui panique deux fois puis réussit.
	calls := 0
	err = supervise(context.Background(), "indexeur", 3, func(ctx context.Context) error {
		calls++
		if calls <= 2 {
			panic(fmt.Sprintf("index corrompu (essai %d)", calls))
		}
		return nil
	})
	fmt.Println("indexeur :", err, "après", calls, "essais")

	// 3. Un worker qui échoue toujours : le superviseur abandonne.
	err = supervise(context.Background(), "export", 2, func(ctx context.Context) error {
		return errors.New("disque plein")
	})
	fmt.Println(err)
}
```

Sortie :

```
tâche 1 : <nil>
tâche 2 : panique : assignment to entry in nil map
pile capturée : true
indexeur : redémarrage 1 après « panique : index corrompu (essai 1) »
indexeur : redémarrage 2 après « panique : index corrompu (essai 2) »
indexeur : <nil> après 3 essais
export : redémarrage 1 après « disque plein »
export : redémarrage 2 après « disque plein »
export : abandon après 2 redémarrages : disque plein
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `safe` avec résultat nommé `err` | Le `defer` peut remplacer la valeur de retour par l'erreur de panique (N2 L7). |
| `debug.Stack()` **dans** le `defer` | La pile de la panique n'existe qu'à cet instant ; c'est elle qui permettra de corriger le bug. |
| `*PanicError` | Une erreur typée : `errors.As` la distingue d'une erreur ordinaire. |
| `Go` : `wg.Go(func() { errc <- safe(f) })` | Le `recover` s'exécute **dans** la goroutine de `f`. Le channel de capacité 1 rend l'erreur sans risque de fuite. |
| La map nil | Un vrai bug, récupéré : le programme continue, la cause est conservée. |
| `supervise` | Plafond, attente doublée à chaque échec, sortie sur `ctx.Done()`, erreur finale enveloppée. |
| `calls` sans verrou | `supervise` appelle le worker **séquentiellement**, dans sa propre goroutine : pas d'accès concurrent. |

## Erreurs fréquentes

1. **Un `recover` dans `main`** en croyant protéger les goroutines.
2. **Lancer du code tiers dans une goroutine non protégée** dans un serveur long.
3. **Récupérer sans journaliser** ni capturer la pile : le bug devient invisible.
4. **Des `recover` partout** : on cache les bugs au lieu de les corriger.
5. **Utiliser panique/`recover` comme mécanisme d'erreur.**
6. **Croire qu'on peut récupérer `concurrent map writes`** ou un interblocage.
7. **Un superviseur sans plafond ni attente** : boucle infinie de redémarrages.
8. **Relancer un worker après une panique qui a laissé un état partagé incohérent.**

Erreur 3 : le même bug, avalé en silence puis signalé.

#### Programme complet

```go
package main

import (
	"fmt"
	"runtime/debug"
	"strings"
)

func total(prices map[string]int, cart []string) (sum int) {
	for _, item := range cart {
		p, ok := prices[item]
		if !ok {
			panic("prix inconnu : " + item) // invariant violé : un bug en amont
		}
		sum += p
	}
	return sum
}

// silent avale la panique : l'appelant reçoit 0, comme pour un panier vide.
func silent(prices map[string]int, cart []string) (sum int) {
	defer func() { recover() }() // ✗
	return total(prices, cart)
}

// reported rend une erreur et garde de quoi corriger.
func reported(prices map[string]int, cart []string) (sum int, err error) {
	defer func() {
		if r := recover(); r != nil {
			stack := string(debug.Stack())
			i := strings.Index(stack, "main.total(")
			fmt.Println("journal :", r, "| dans", stack[i:i+len("main.total")])
			err = fmt.Errorf("calcul impossible : %v", r)
		}
	}()
	return total(prices, cart), nil
}

func main() {
	prices := map[string]int{"vis": 2}
	cart := []string{"vis", "clou"}
	fmt.Println("facture silencieuse :", silent(prices, cart), "— fausse, et personne ne le sait")
	fmt.Println(reported(prices, cart))
}
```

Sortie :

```
facture silencieuse : 0 — fausse, et personne ne le sait
journal : prix inconnu : clou | dans main.total
0 calcul impossible : prix inconnu : clou
```

## Bonnes pratiques Go

- Une frontière de récupération à l'entrée de chaque requête, tâche ou goroutine de longue durée — et
  nulle part ailleurs.
- Panique → `*PanicError` avec la pile → journal + métrique + alerte.
- Superviser avec plafond, *backoff* et contexte.
- Préférer **prévenir** : `-race`, tests, fuzzing — une panique en production est un bug à corriger.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"runtime/debug"
	"sync"
	"sync/atomic"
)

// PanicError transporte la valeur et la pile d'une panique récupérée.
type PanicError struct {
	Value any
	Stack []byte
}

func (e *PanicError) Error() string { return fmt.Sprintf("panique : %v", e.Value) }

// Boundary est la frontière du programme : un seul endroit récupère, compte et signale.
type Boundary struct {
	panics atomic.Int64                      // métrique
	Report func(name string, pe *PanicError) // journal et alerte
}

func (b *Boundary) Do(name string, f func() error) (err error) {
	defer func() {
		if r := recover(); r != nil {
			pe := &PanicError{r, debug.Stack()}
			b.panics.Add(1)
			b.Report(name, pe)
			err = pe
		}
	}()
	return f()
}

func main() {
	var mu sync.Mutex
	var alerts []string // protégé par mu
	b := &Boundary{Report: func(name string, pe *PanicError) {
		mu.Lock()
		defer mu.Unlock()
		alerts = append(alerts, fmt.Sprintf("%s : %v (pile présente : %t)", name, pe, len(pe.Stack) > 0))
	}}

	jobs := []func() error{
		func() error { return nil },
		func() error { return errors.New("fichier absent") }, // attendu : une erreur, pas une alerte
		func() error { var s []int; s[0] = 1; return nil },   // un bug : une alerte
	}
	errs := make([]error, len(jobs))
	var wg sync.WaitGroup
	for i, job := range jobs {
		wg.Go(func() { errs[i] = b.Do(fmt.Sprint("job-", i), job) })
	}
	wg.Wait()
	for i, err := range errs {
		_, bug := errors.AsType[*PanicError](err)
		fmt.Println(i, err, "| bug :", bug)
	}
	fmt.Println("paniques :", b.panics.Load(), "| alertes :", alerts)
}
```

Sortie :

```
0 <nil> | bug : false
1 fichier absent | bug : false
2 panique : runtime error: index out of range [0] with length 0 | bug : true
paniques : 1 | alertes : [job-2 : panique : runtime error: index out of range [0] with length 0 (pile présente : true)]
```

## Ce que je dois retenir

- Une panique non récupérée dans **n'importe quelle** goroutine arrête **tout** le programme.
- `recover` ne fonctionne que dans un `defer` de la goroutine qui panique.
- Une frontière : `defer` + `recover` à l'entrée de la goroutine, pile capturée, erreur typée.
- Les erreurs fatales du runtime (map concurrente, interblocage) ne se récupèrent pas.
- Superviser = redémarrer avec plafond, attente croissante et arrêt sur annulation.

---

➡️ [Exercices](exercices.md)
