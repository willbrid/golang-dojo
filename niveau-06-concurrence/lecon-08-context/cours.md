# Leçon 8 — `context`

> Les leçons 3 et 4 ont buté deux fois sur la même limite : un délai dépassé **abandonne
> l'attente** mais **n'arrête pas le travail**. Un client HTTP qui se déconnecte, un utilisateur
> qui annule, un budget de temps épuisé : dans tous ces cas, il faut que **toute la chaîne
> d'appels** — et toutes les goroutines qu'elle a lancées — apprenne qu'il faut s'arrêter. C'est le
> rôle de `context.Context`, présent dans presque toute signature de fonction d'un service Go.

## Objectifs

1. Créer des contextes annulables, avec délai, avec cause.
2. Écrire une fonction qui **respecte** l'annulation, et propager le contexte.
3. Connaître les règles d'usage : premier paramètre, jamais stocké, `cancel` toujours appelé.
4. Utiliser les valeurs de contexte **avec parcimonie**.

## Explication

### Ce qu'est un contexte

```go
type Context interface {
	Deadline() (deadline time.Time, ok bool)
	Done() <-chan struct{}     // fermé quand le contexte est annulé ou expiré
	Err() error                // nil, context.Canceled ou context.DeadlineExceeded
	Value(key any) any
}
```

Le cœur est `Done()` : un channel **fermé** à l'annulation — exactement le `quit` de la leçon 4.
Une fermeture est vue par **toutes** les goroutines qui l'écoutent. `context` n'invente rien de
nouveau ; il standardise ce patron et le rend **composable**.

#### Programme complet

```go
package main

import (
	"context"
	"fmt"
	"sync"
	"time"
)

func show(name string, ctx context.Context) {
	_, has := ctx.Deadline()
	fmt.Printf("%-11s délai fixé %-5t Done nil %-5t Err %v\n", name, has, ctx.Done() == nil, ctx.Err())
}

func main() {
	root := context.Background()
	show("racine", root) // Done() nil : une réception bloquerait pour toujours

	ctx, cancel := context.WithCancel(root)
	defer cancel()
	show("annulable", ctx)

	timed, cancelTimed := context.WithTimeout(ctx, time.Hour)
	defer cancelTimed()
	show("avec délai", timed)

	// Une seule fermeture réveille toutes les goroutines qui écoutent.
	var wg sync.WaitGroup
	seen := make([]error, 5)
	for i := range seen {
		wg.Go(func() {
			<-ctx.Done()
			seen[i] = ctx.Err()
		})
	}
	cancel()
	cancel() // appels suivants : sans effet
	wg.Wait()
	fmt.Println(seen)
	show("annulé", ctx)
}
```

Sortie :

```
racine      délai fixé false Done nil true  Err <nil>
annulable   délai fixé false Done nil false Err <nil>
avec délai  délai fixé true  Done nil false Err <nil>
[context canceled context canceled context canceled context canceled context canceled]
annulé      délai fixé false Done nil false Err context canceled
```

### Créer des contextes

On part toujours d'une racine, puis on **dérive** :

| Fonction | Annulé quand |
|---|---|
| `context.Background()` | jamais — la racine, dans `main`, les tests, l'initialisation |
| `context.TODO()` | jamais — racine provisoire : « je n'ai pas encore de contexte à passer ici » |
| `context.WithCancel(parent)` | on appelle `cancel()`, ou le parent est annulé |
| `context.WithTimeout(parent, d)` | après `d`, ou `cancel()`, ou le parent |
| `context.WithDeadline(parent, t)` | à l'instant `t`, ou… |
| `context.WithCancelCause(parent)` | `cancel(err)` — avec une **cause** lisible par `context.Cause(ctx)` |
| `context.WithTimeoutCause(parent, d, err)` | après `d`, avec la cause `err` |
| `context.WithoutCancel(parent)` | jamais, mais garde les **valeurs** du parent (pour un travail qui doit survivre à la requête, comme un journal d'audit) |

Les contextes forment un **arbre** : annuler un parent annule tous ses descendants ; un enfant
**ne peut pas** survivre à son parent (un `WithTimeout(parent, time.Hour)` est annulé dès que le
parent l'est). Un enfant peut seulement **raccourcir** le délai de son parent, jamais l'allonger.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"
)

type key struct{}

func main() {
	root := context.WithValue(context.Background(), key{}, "req-7")
	parent, cancelParent := context.WithTimeout(root, time.Minute)
	defer cancelParent()

	// Un enfant peut raccourcir le délai, jamais l'allonger.
	short, cancel1 := context.WithTimeout(parent, time.Second)
	defer cancel1()
	long, cancel2 := context.WithTimeout(parent, time.Hour)
	defer cancel2()
	fixed, cancel3 := context.WithDeadline(parent, time.Now().Add(30*time.Second))
	defer cancel3()
	for _, c := range []context.Context{short, long, fixed} {
		d, _ := c.Deadline()
		fmt.Println("reste environ", time.Until(d).Round(time.Second))
	}

	// WithoutCancel : garde les valeurs, ignore l'annulation du parent.
	audit := context.WithoutCancel(parent)

	cancel1() // annuler un enfant ne touche ni le parent ni ses frères
	fmt.Println("après cancel1 :", short.Err(), "|", parent.Err(), "|", long.Err())
	cancelParent() // annuler le parent annule tous les descendants
	fmt.Println("après cancelParent :", long.Err(), "|", fixed.Err(), "|", audit.Err(), audit.Value(key{}))

	// Avec une cause.
	c1, stop := context.WithCancelCause(root)
	stop(errors.New("client déconnecté"))
	fmt.Println(c1.Err(), "/", context.Cause(c1))
	c2, cancel4 := context.WithTimeoutCause(root, time.Millisecond, errors.New("budget de 1ms dépassé"))
	defer cancel4()
	<-c2.Done()
	fmt.Println(c2.Err(), "/", context.Cause(c2))
}
```

Sortie :

```
reste environ 1s
reste environ 1m0s
reste environ 30s
après cancel1 : context canceled | <nil> | <nil>
après cancelParent : context canceled | context canceled | <nil> req-7
context canceled / client déconnecté
context deadline exceeded / budget de 1ms dépassé
```

### Toujours appeler `cancel`

```go
ctx, cancel := context.WithTimeout(ctx, 2*time.Second)
defer cancel()
```

Les fonctions `With…` rendent une fonction `cancel` qui libère les ressources du contexte (sa
minuterie, son lien avec le parent). Ne pas l'appeler est une **fuite**, jusqu'à l'expiration du délai
ou l'annulation du parent — donc, avec `WithCancel` et un parent qui n'est jamais annulé, pour toujours. `go vet` le signale (`lostcancel`) :

```
the cancel function returned by context.WithTimeout should be called, not discarded, to avoid a context leak
```

`defer cancel()` juste après la création, même si le délai doit expirer de lui-même.

Le programme mesure la mémoire retenue par 10 000 contextes dont le parent reste vivant. `go vet` ne signale que la seconde boucle, celle qui jette `cancel`.

#### Programme complet

```go
package main

import (
	"context"
	"fmt"
	"runtime"
	"time"
)

func heap() uint64 {
	runtime.GC()
	var m runtime.MemStats
	runtime.ReadMemStats(&m)
	return m.HeapAlloc
}

func main() {
	parent, stop := context.WithCancel(context.Background()) // vit aussi longtemps que le service
	defer stop()

	before := heap()
	for range 10_000 {
		_, cancel := context.WithTimeout(parent, time.Hour)
		cancel() // détache l'enfant du parent et arrête la minuterie
	}
	after := heap()
	clean := max(after, before) - before

	before = heap()
	for range 10_000 {
		_, _ = context.WithTimeout(parent, time.Hour) // ✗ retenu une heure par le parent
	}
	leaked := heap() - before

	fmt.Println("avec cancel, moins de 100 Ko retenus :", clean < 100_000)
	fmt.Println("sans cancel, plus de 1 Mo retenu     :", leaked > 1_000_000)
	runtime.KeepAlive(parent)
}
```

Sortie :

```
$ go vet .
main.go:31:6: the cancel function returned by context.WithTimeout should be called, not discarded, to avoid a context leak
$ go run .
avec cancel, moins de 100 Ko retenus : true
sans cancel, plus de 1 Mo retenu     : true
```

### Respecter l'annulation

Recevoir un `ctx` crée une **obligation** : s'arrêter quand il est annulé. Concrètement :

- passer `ctx` à toutes les fonctions appelées qui en acceptent un (`http.NewRequestWithContext`,
  `db.QueryContext`… niveaux 7 et 8) — c'est la **propagation** ;
- dans une attente, ajouter un cas `<-ctx.Done()` au `select` ;
- dans une longue boucle de calcul, tester régulièrement `ctx.Err() != nil` ;
- rendre une erreur qui **enveloppe** `ctx.Err()` (ou `context.Cause(ctx)`), pour que l'appelant
  puisse tester `errors.Is(err, context.DeadlineExceeded)`.

```go
select {
case res := <-work:
	return res, nil
case <-ctx.Done():
	return zero, ctx.Err()
}
```

Un contexte ne **tue** rien : il **demande** l'arrêt. Une fonction qui ignore son `ctx` continue
jusqu'au bout, et l'annulation ne sert à rien. C'est une coopération.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"
)

// wait : une attente respecte ctx avec select.
func wait(ctx context.Context, d time.Duration) error {
	select {
	case <-time.After(d):
		return nil
	case <-ctx.Done():
		return fmt.Errorf("attente de %v interrompue : %w", d, ctx.Err())
	}
}

// sum : un calcul respecte ctx en le consultant de temps en temps.
func sum(ctx context.Context, n int) (total int, err error) {
	for i := range n {
		if i%100_000 == 0 {
			if err := ctx.Err(); err != nil {
				return total, fmt.Errorf("calcul interrompu : %w", err)
			}
		}
		total += i
	}
	return total, nil
}

// both propage : le même ctx va aux deux étapes.
func both(ctx context.Context) error {
	if err := wait(ctx, 5*time.Millisecond); err != nil {
		return err
	}
	_, err := sum(ctx, 1<<62) // des siècles sans annulation
	return err
}

// deaf reçoit un ctx et l'ignore : l'annulation n'y peut rien.
func deaf(_ context.Context) { time.Sleep(80 * time.Millisecond) }

func main() {
	for _, f := range []func(context.Context) error{
		func(ctx context.Context) error { return wait(ctx, time.Hour) },
		both,
	} {
		ctx, cancel := context.WithTimeout(context.Background(), 30*time.Millisecond)
		err := f(ctx)
		cancel()
		fmt.Println(err, "|", errors.Is(err, context.DeadlineExceeded))
	}

	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Millisecond)
	defer cancel()
	start := time.Now()
	deaf(ctx)
	fmt.Println("deaf a duré 80 ms malgré un délai de 10 ms :", time.Since(start) >= 80*time.Millisecond)
}
```

Sortie :

```
attente de 1h0m0s interrompue : context deadline exceeded | true
calcul interrompu : context deadline exceeded | true
deaf a duré 80 ms malgré un délai de 10 ms : true
```

### La cause

`ctx.Err()` ne dit que `context canceled` ou `context deadline exceeded`. Avec `WithCancelCause`
et `context.Cause(ctx)` (Go 1.20), on sait **pourquoi** : `"arrêt du service"`, `"client
déconnecté"`, `"budget de 1ms dépassé"`. Si aucune cause n'a été fournie, `Cause` rend la même
valeur que `ctx.Err()` : envelopper `context.Cause(ctx)` avec `%w` permet alors de tester
`context.DeadlineExceeded` ou `context.Canceled`. Attention : si une cause **a** été fournie, elle
les remplace, et `errors.Is(err, context.DeadlineExceeded)` devient faux. Pour garder les deux :
`fmt.Errorf("%w : %w", ctx.Err(), context.Cause(ctx))`.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"
)

var ErrShutdown = errors.New("arrêt du service")

func check(name string, err error) {
	fmt.Printf("%-13s %q  Canceled %t  Deadline %t  Shutdown %t\n", name, err,
		errors.Is(err, context.Canceled), errors.Is(err, context.DeadlineExceeded), errors.Is(err, ErrShutdown))
}

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	fmt.Println("avant :", ctx.Err(), context.Cause(ctx))
	cancel()
	check("sans cause", context.Cause(ctx)) // la même valeur que ctx.Err()

	ctx2, cancel2 := context.WithCancelCause(context.Background())
	cancel2(ErrShutdown)
	cancel2(errors.New("trop tard")) // seule la première cause compte
	check("Err seul", ctx2.Err())
	check("Cause seule", context.Cause(ctx2))
	check("les deux", fmt.Errorf("%w : %w", ctx2.Err(), context.Cause(ctx2)))

	ctx3, cancel3 := context.WithTimeoutCause(context.Background(), time.Millisecond, ErrShutdown)
	defer cancel3()
	<-ctx3.Done()
	check("délai + cause", context.Cause(ctx3)) // DeadlineExceeded est masqué

	// La cause se transmet aux descendants.
	child, cancelChild := context.WithCancel(ctx2)
	defer cancelChild()
	fmt.Println("enfant :", child.Err(), "/", context.Cause(child))
}
```

Sortie :

```
avant : <nil> <nil>
sans cause    "context canceled"  Canceled true  Deadline false  Shutdown false
Err seul      "context canceled"  Canceled true  Deadline false  Shutdown false
Cause seule   "arrêt du service"  Canceled false  Deadline false  Shutdown true
les deux      "context canceled : arrêt du service"  Canceled true  Deadline false  Shutdown true
délai + cause "arrêt du service"  Canceled false  Deadline false  Shutdown true
enfant : context canceled / arrêt du service
```

### Les règles d'usage

Elles viennent de la documentation du paquet et de *Go Code Review Comments* :

1. **`ctx` est le premier paramètre**, nommé `ctx` : `func Fetch(ctx context.Context, id string)`.
2. **Ne jamais stocker un contexte dans une struct** : il appartient à **un appel**, pas à un objet
   qui vit plus longtemps. Exception tolérée : une struct qui *représente* une opération (une requête).
3. **Ne jamais passer `nil`** : `context.TODO()` si l'on n'a pas encore de contexte.
4. **Une fonction qui fait des E/S ou peut être longue accepte un `ctx`.** Une fonction de calcul
   pur et rapide n'en a pas besoin.
5. Dans un test : `t.Context()` (Go 1.24), annulé automatiquement à la fin du test (N5 L1).

#### Programme complet

```go
// Fichier : store.go
package store

import (
	"context"
	"fmt"
	"time"
)

// Store vit longtemps : il ne contient PAS de contexte.
type Store struct{ latency time.Duration }

// Load fait des E/S : ctx en premier paramètre, propre à cet appel.
func (s *Store) Load(ctx context.Context, id string) (string, error) {
	select {
	case <-time.After(s.latency):
		return Normalize(id), nil
	case <-ctx.Done():
		return "", fmt.Errorf("charger %s : %w", id, ctx.Err())
	}
}

// Normalize est un calcul pur et rapide : pas de ctx.
func Normalize(id string) string { return "client-" + id }
```

```go
// Fichier : store_test.go
package store

import (
	"context"
	"errors"
	"testing"
	"testing/synctest"
	"time"
)

func TestLoad(t *testing.T) {
	s := &Store{latency: time.Millisecond}
	got, err := s.Load(t.Context(), "42") // annulé juste avant les fonctions de Cleanup
	if got != "client-42" || err != nil {
		t.Errorf("Load = %q, %v", got, err)
	}
}

// Deux appels au même Store, deux contextes : c'est pour cela qu'on ne le stocke pas.
func TestLoadPerCallDeadline(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		s := &Store{latency: time.Minute}
		short, cancel := context.WithTimeout(t.Context(), time.Second)
		defer cancel()
		if _, err := s.Load(short, "1"); !errors.Is(err, context.DeadlineExceeded) {
			t.Errorf("err = %v, attendu DeadlineExceeded", err)
		}
		if _, err := s.Load(t.Context(), "2"); err != nil {
			t.Errorf("second appel : %v", err)
		}
	})
}
```

Sortie :

```
$ go test -v .
=== RUN   TestLoad
--- PASS: TestLoad (0.00s)
=== RUN   TestLoadPerCallDeadline
--- PASS: TestLoadPerCallDeadline (0.00s)
PASS
ok  	exemple	(cached)
```

### Les valeurs de contexte, avec parcimonie

`context.WithValue(ctx, key, val)` attache une valeur à la chaîne d'appels. La tentation est d'y
mettre tout ce qu'on n'a pas envie de passer en paramètre. La règle :

> **Seulement des données « de requête » qui traversent les couches** — identifiant de requête,
> identité authentifiée, informations de traçage. **Jamais** des paramètres de fonction, des
> dépendances (base de données, logger) ni des options.

Une valeur de contexte est invisible dans la signature, non typée à la lecture, et absente si
quelqu'un a oublié de la mettre. La clé doit être d'un **type non exporté** propre au paquet
(`type requestIDKey struct{}`), sinon deux paquets qui utilisent la clé `"id"` s'écrasent. Et on
fournit des fonctions typées pour la lire et l'écrire.

#### Programme complet

```go
package main

import (
	"context"
	"fmt"
)

type traceKey struct{} // non exporté : aucun autre paquet ne peut fabriquer cette clé
type otherKey struct{}

func WithTrace(ctx context.Context, id string) context.Context {
	return context.WithValue(ctx, traceKey{}, id)
}

func Trace(ctx context.Context) string {
	if id, ok := ctx.Value(traceKey{}).(string); ok {
		return id
	}
	return "sans trace"
}

func handler(ctx context.Context) { service(ctx) } // la valeur traverse sans être nommée
func service(ctx context.Context) { fmt.Println("[" + Trace(ctx) + "] travail") }

func main() {
	ctx := WithTrace(context.Background(), "t-1")
	handler(ctx)
	handler(context.Background()) // oubliée : seul l'accesseur évite la panique

	// La valeur la plus proche l'emporte ; le contexte parent n'est pas modifié.
	inner := WithTrace(ctx, "t-2")
	handler(inner)
	handler(ctx)

	// Deux types struct{} distincts sont deux clés distinctes.
	fmt.Println(ctx.Value(otherKey{}))
}
```

Sortie :

```
[t-1] travail
[sans trace] travail
[t-2] travail
[t-1] travail
<nil>
```

## Exemple

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"
)

// slowQuery simule un appel à une base : il dure d, sauf si ctx est annulé avant.
// C'est le comportement attendu de TOUTE fonction qui reçoit un context.
func slowQuery(ctx context.Context, name string, d time.Duration) (string, error) {
	select {
	case <-time.After(d):
		return "résultat de " + name, nil
	case <-ctx.Done():
		return "", fmt.Errorf("%s : %w", name, context.Cause(ctx))
	}
}

// process enchaîne des étapes ; chacune reçoit le MÊME ctx, propagé.
func process(ctx context.Context, steps []time.Duration) error {
	for i, d := range steps {
		if _, err := slowQuery(ctx, fmt.Sprint("étape ", i+1), d); err != nil {
			return err
		}
	}
	return nil
}

// worker est une boucle de service qui s'arrête quand ctx est annulé (remplace le quit de la leçon 4).
func worker(ctx context.Context, jobs <-chan int, done chan<- int) {
	n := 0
	defer func() { done <- n }()
	for {
		select {
		case <-jobs:
			n++
		case <-ctx.Done():
			return
		}
	}
}

// Une clé de contexte : type non exporté, pour qu'aucun autre paquet ne puisse la heurter.
type requestIDKey struct{}

func withRequestID(ctx context.Context, id string) context.Context {
	return context.WithValue(ctx, requestIDKey{}, id)
}

func requestID(ctx context.Context) string {
	id, _ := ctx.Value(requestIDKey{}).(string)
	return id
}

func main() {
	// 1. Un délai global pour toute une opération : 3 étapes de 40 ms dans un budget de 100 ms.
	ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
	defer cancel()
	err := process(ctx, []time.Duration{40 * time.Millisecond, 40 * time.Millisecond, 40 * time.Millisecond})
	fmt.Println("process :", err)
	fmt.Println("délai dépassé ?", errors.Is(err, context.DeadlineExceeded))

	// 2. Annulation explicite, avec une cause.
	ctx2, cancel2 := context.WithCancelCause(context.Background())
	jobs, done := make(chan int), make(chan int)
	go worker(ctx2, jobs, done)
	for i := range 5 {
		jobs <- i
	}
	cancel2(errors.New("arrêt du service"))
	fmt.Println("worker arrêté après", <-done, "tâches ; cause :", context.Cause(ctx2))

	// 3. Un enfant ne survit jamais à son parent.
	parent, cancelParent := context.WithCancel(context.Background())
	child, cancelChild := context.WithTimeout(parent, time.Hour)
	defer cancelChild()
	cancelParent()
	fmt.Println("enfant :", child.Err())

	// 4. Une valeur de requête, avec une clé typée.
	rctx := withRequestID(context.Background(), "req-42")
	fmt.Printf("identifiant : %q, absent : %q\n", requestID(rctx), requestID(context.Background()))
}
```

Sortie :

```
process : étape 3 : context deadline exceeded
délai dépassé ? true
worker arrêté après 5 tâches ; cause : arrêt du service
enfant : context canceled
identifiant : "req-42", absent : ""
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `slowQuery` : `select` sur le travail **et** sur `ctx.Done()` | La fonction respecte l'annulation : elle s'arrête au plus tôt au lieu de finir ses 40 ms. |
| Erreur enveloppant `context.Cause(ctx)` | L'appelant peut tester `errors.Is(err, context.DeadlineExceeded)`, et le message dit quelle étape a été interrompue. |
| Budget de 100 ms pour 3 × 40 ms | Les étapes 1 et 2 réussissent (80 ms), l'étape 3 est interrompue à 100 ms. Un seul délai couvre toute l'opération, quel que soit le nombre d'étapes. |
| `process` passe **le même** `ctx` à chaque étape | La propagation : le délai global s'applique à tout ce qui est appelé en dessous. |
| `worker` écoute `ctx.Done()` | La boucle de service de la leçon 4, où `quit` est remplacé par le contexte. |
| `cancel2(errors.New("arrêt du service"))` | La cause est récupérable par `context.Cause` ; `ctx2.Err()` ne dirait que `context canceled`. |
| L'enfant d'une heure annulé avec son parent | L'arbre des contextes : on ne peut pas survivre à son parent. |
| `defer cancel()` / `defer cancelChild()` | Toujours, même quand le délai expirera tout seul. |
| `requestIDKey struct{}` | Clé de type non exporté ; lecteur typé `requestID(ctx)` qui rend `""` si absent. |

## Erreurs fréquentes

1. **Ne pas appeler `cancel`** (`go vet` : `lostcancel`).
2. **Recevoir un `ctx` et l'ignorer** : l'annulation ne sert à rien.
3. **Créer un `context.Background()` au milieu de la chaîne** au lieu de propager celui reçu : la
   chaîne d'annulation est coupée.
4. **Stocker un contexte dans une struct** de longue durée.
5. **Passer `nil`** comme contexte.
6. **Mettre des dépendances ou des paramètres** dans les valeurs de contexte.
7. **Une clé de valeur de type `string`** : collisions entre paquets.
8. **Comparer `err == context.DeadlineExceeded`** alors que l'erreur est enveloppée : `errors.Is`.
9. **Un travail qui doit survivre à la requête** (audit, envoi différé) lancé avec le contexte de la
   requête : il est annulé avec elle. `context.WithoutCancel`.

Erreurs 5, 8 et 9.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"
)

func query(ctx context.Context) error {
	<-ctx.Done()
	return fmt.Errorf("requête : %w", ctx.Err())
}

func audit(ctx context.Context) string {
	if ctx.Err() != nil {
		return "perdu (" + ctx.Err().Error() + ")"
	}
	return "écrit"
}

func main() {
	func() {
		defer func() { fmt.Println("nil :", recover()) }()
		context.WithCancel(nil) // ✗ context.TODO() si l'on n'a rien à passer
	}()

	ctx, cancel := context.WithTimeout(context.Background(), time.Millisecond)
	defer cancel()
	err := query(ctx)
	fmt.Println("== :", err == context.DeadlineExceeded, "| errors.Is :", errors.Is(err, context.DeadlineExceeded))

	// La requête est finie, son contexte annulé : le journal d'audit doit survivre.
	fmt.Println("audit avec ctx              :", audit(ctx))
	detached, cancel2 := context.WithTimeout(context.WithoutCancel(ctx), time.Second) // un nouveau délai, propre
	defer cancel2()
	fmt.Println("audit avec WithoutCancel(ctx) :", audit(detached))
}
```

Sortie :

```
nil : cannot create context from nil parent
== : false | errors.Is : true
audit avec ctx              : perdu (context deadline exceeded)
audit avec WithoutCancel(ctx) : écrit
```

## Bonnes pratiques Go

- `ctx context.Context` en premier paramètre de toute fonction d'E/S ou potentiellement longue.
- `ctx, cancel := context.With…(ctx, …)` suivi de `defer cancel()`.
- Propager le contexte reçu ; ne créer de racine qu'à l'entrée du programme (`main`, test, serveur).
- `select` avec `<-ctx.Done()` dans toute attente.
- `WithCancelCause` / `Cause` pour des erreurs d'annulation explicites.
- Valeurs de contexte : données de requête seulement, clés de type non exporté, accesseurs typés.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"
)

var errStopped = errors.New("arrêt demandé par l'opérateur")

func sleep(ctx context.Context, d time.Duration) error {
	select {
	case <-time.After(d):
		return nil
	case <-ctx.Done():
		return fmt.Errorf("%w : %w", ctx.Err(), context.Cause(ctx))
	}
}

// poll appelle probe jusqu'au succès ; chaque essai a son propre délai, dérivé du ctx reçu.
func poll(ctx context.Context, every time.Duration, probe func(context.Context) error) (int, error) {
	for try := 1; ; try++ {
		err := func() error {
			pctx, cancel := context.WithTimeout(ctx, 20*time.Millisecond)
			defer cancel() // à chaque tour, pas à la fin de poll
			return probe(pctx)
		}()
		if err == nil {
			return try, nil
		}
		if err := sleep(ctx, every); err != nil {
			return try, fmt.Errorf("après %d essais : %w", try, err)
		}
	}
}

func main() { // la seule racine du programme
	calls := 0
	n, err := poll(context.Background(), time.Millisecond, func(ctx context.Context) error {
		if calls++; calls < 3 {
			return sleep(ctx, time.Hour) // sonde muette : coupée à 20 ms
		}
		return nil
	})
	fmt.Println(n, err)

	ctx, cancel := context.WithCancelCause(context.Background())
	_, err = poll(ctx, time.Hour, func(context.Context) error {
		cancel(errStopped)
		return errors.New("pas prêt")
	})
	fmt.Println(err)
	fmt.Println(errors.Is(err, context.Canceled), errors.Is(err, errStopped))
}
```

Sortie :

```
3 <nil>
après 1 essais : context canceled : arrêt demandé par l'opérateur
true true
```

## Ce que je dois retenir

- `ctx.Done()` est un channel fermé à l'annulation ; `ctx.Err()` dit pourquoi (`Canceled`/`DeadlineExceeded`).
- Contextes en **arbre** : annuler un parent annule les descendants.
- `WithCancel`, `WithTimeout`, `WithDeadline`, `…Cause` ; **toujours** `defer cancel()`.
- Un contexte **demande** l'arrêt ; la fonction doit écouter `Done()`.
- Premier paramètre, jamais stocké, jamais nil, toujours propagé.
- `WithValue` : rarement, avec une clé typée non exportée.

---

➡️ [Exercices](exercices.md)
