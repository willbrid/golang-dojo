# Leçon 8 — Corrigé

> ⚠️ À ne lire qu'après avoir essayé.

## E1 — `lostcancel`

```
the cancel function returned by context.WithTimeout should be called, not discarded, to avoid a context leak
```

Si la fonction rend le contexte en ignorant `cancel` par `_`, le message est le même. Si `cancel` a un
nom mais ne sert jamais, le programme ne compile pas (`declared and not used: cancel`). S'il ne sert que
sur certains chemins (`if b { cancel() }`), `vet` le voit aussi : `the cancel function is not used on all
paths (possible context leak)`. Mais `_ = cancel` suffit à le faire taire, sans rien réparer. Quand un contexte doit vivre plus longtemps que la fonction
qui le crée, elle rend **le contexte et `cancel`** (comme les fonctions `With…` elles-mêmes), et
c'est l'**appelant** qui devient responsable du `defer cancel()`.

## E2 — Réparer `fetch`

```go
func fetch(ctx context.Context, d time.Duration, v string) <-chan string {
	ch := make(chan string, 1)
	go func() {
		select {
		case <-time.After(d):
			ch <- v
		case <-ctx.Done(): // annulé : on s'arrête sans rien envoyer
		}
	}()
	return ch
}

func withTimeout(ctx context.Context, limit time.Duration, start func(context.Context) <-chan string) (string, error) {
	ctx, cancel := context.WithTimeout(ctx, limit)
	defer cancel()    // ← annule fetch dès qu'on cesse d'attendre
	res := start(ctx) // fetch reçoit le contexte dérivé, celui qu'on annule
	select {
	case v := <-res:
		return v, nil
	case <-ctx.Done():
		return "", ctx.Err()
	}
}
```

L'appel devient :

```go
v, err := withTimeout(ctx, 100*time.Millisecond, func(ctx context.Context) <-chan string {
	return fetch(ctx, time.Hour, "x")
})
```

La signature a changé pour une raison : si `withTimeout` recevait encore un channel déjà créé, `fetch`
tournerait avec le contexte de l'**appelant**, et le `cancel` de `withTimeout`, qui n'annule que son
propre contexte dérivé, ne l'atteindrait jamais. Une fois `fetch`
annulée au `return` de `withTimeout`, le `time.Sleep(time.Hour)` du test `synctest` devient
**inutile** : plus aucune goroutine ne reste bloquée. Le test qui exigeait une rustine passe
désormais sans elle — c'était le signe que le code avait un défaut.

## E3 — Une boucle de calcul annulable

```go
func countPrimes(ctx context.Context, lo, hi int) (int, error) {
	n := 0
	for x := max(lo, 2); x < hi; x++ {
		if x%10_000 == 0 {
			if err := ctx.Err(); err != nil {
				return n, err
			}
		}
		if isPrime(x) {
			n++
		}
	}
	return n, nil
}
```

Le délai de réaction est au plus le temps de traiter 10 000 nombres : mesuré, 8 à 10 ms autour de
1 000 000 avec une division successive jusqu'à la racine. Tester à **chaque** nombre fonctionne aussi, et
le surcoût ne se voit pas ici : `ctx.Err()` sur un `WithCancel` coûte environ 3 ns (une lecture atomique),
contre presque 1 µs par nombre testé. Il ne deviendrait sensible que dans une boucle dont le corps dure
lui-même quelques nanosecondes. Le bon intervalle équilibre réactivité et coût : quelques millisecondes
de réaction suffisent presque toujours.

## E4 — La chaîne coupée

`context.Background()` **coupe** la chaîne : `loadUser` ne sera jamais annulé, même si le client
s'est déconnecté ou si le délai global est dépassé. Correction : `loadUser(ctx, id)`.

```go
func TestHandleRespectsCancel(t *testing.T) {
	ctx, cancel := context.WithCancel(context.Background())
	cancel() // déjà annulé
	err := Handle(ctx, "42")
	if !errors.Is(err, context.Canceled) {
		t.Fatalf("Handle(ctx annulé) = %v, attendu context.Canceled", err)
	}
}
```

Ce test exige que `loadUser` (ou son faux) vérifie son contexte : c'est un bon test pour **toute**
fonction qui accepte un `ctx`.

## E5 — Clé de valeur

Avec des clés `"id"` de type `string`, `trace` écrase la valeur d'`auth` (ou l'inverse) : `ctx.Value`
rend la valeur la plus proche dans la chaîne. Correction :

```go
package auth

type userKey struct{}

func WithUser(ctx context.Context, u User) context.Context {
	return context.WithValue(ctx, userKey{}, u)
}

func UserFrom(ctx context.Context) (User, bool) {
	u, ok := ctx.Value(userKey{}).(User)
	return u, ok
}
```

`go vet` ne signale **pas** la clé `string`. `staticcheck` la signale avec la règle `SA1029`
(« should not use built-in type string as key for value; define your own type to avoid collisions »).
Un exemple de plus où les outils se complètent (N5 L8).

## Exercice intermédiaire — Recherche avec budget

```go
func Search(ctx context.Context, query string) ([]Result, error) {
	ctx, cancel := context.WithTimeout(ctx, 200*time.Millisecond)
	defer cancel()
	ctx, cancelCause := context.WithCancelCause(ctx)
	defer cancelCause(nil)

	sources := []source{web, images, news}
	results := make([][]Result, len(sources))
	var wg sync.WaitGroup
	for i, src := range sources {
		wg.Go(func() {
			r, err := src(ctx, query)
			if err != nil {
				cancelCause(err) // annule les autres, la première erreur devient la cause
				return
			}
			results[i] = r
		})
	}
	wg.Wait() // AUCUNE goroutine ne survit au retour

	if err := context.Cause(ctx); err != nil {
		return nil, fmt.Errorf("recherche %q : %w", query, err)
	}
	return slices.Concat(results...), nil
}
```

- **`wg.Wait()` avant de rendre** : même en cas d'erreur, on attend que les autres sources aient
  **constaté** l'annulation et soient sorties. C'est ce qui garantit la contrainte 4, et c'est
  pourquoi les sources **doivent** respecter leur contexte (sinon `Search` attendrait leur fin
  normale).
- **`cancelCause(err)`** : seule la **première** cause est retenue ; les appels suivants n'ont pas
  d'effet. Le `defer cancelCause(nil)` libère le contexte dans le cas nominal.
- **`context.Cause(ctx)`** à la fin : `nil` si tout a réussi ; l'erreur de la source fautive ; ou
  `DeadlineExceeded` si le budget a expiré (le délai du parent est respecté lui aussi, puisque le
  contexte en dérive). `errors.Is(err, context.DeadlineExceeded)` fonctionne grâce au `%w`.
- Avec `synctest`, le cas « parent avec un délai de 50 ms » vérifie que `Search` rend à **50 ms**
  exactement (et non 200) : un enfant ne peut pas allonger le délai de son parent.
- La leçon 9 montrera `errgroup.WithContext`, qui fait exactement ce `WaitGroup` + `WithCancelCause`.

## Défi — Implémenter `WithTimeout`

```go
type timeoutCtx struct {
	parent context.Context
	done   chan struct{}
	once   sync.Once
	mu     sync.Mutex
	err    error // protégé par mu
	dl     time.Time
	timer  *time.Timer
	stop   func() bool // désinscription d'AfterFunc
}

func MyWithTimeout(parent context.Context, d time.Duration) (context.Context, context.CancelFunc) {
	c := &timeoutCtx{parent: parent, done: make(chan struct{}), dl: time.Now().Add(d)}
	c.mu.Lock() // les rappels peuvent se déclencher AVANT la fin de ces deux affectations
	c.timer = time.AfterFunc(d, func() { c.finish(context.DeadlineExceeded) })
	c.stop = context.AfterFunc(parent, func() { c.finish(parent.Err()) })
	c.mu.Unlock()
	return c, func() { c.finish(context.Canceled) }
}

func (c *timeoutCtx) finish(err error) {
	c.once.Do(func() {
		c.mu.Lock()
		c.err = err
		timer, stop := c.timer, c.stop
		c.mu.Unlock()
		close(c.done)
		timer.Stop()
		stop()
	})
}

func (c *timeoutCtx) Deadline() (time.Time, bool) { return c.dl, true }
func (c *timeoutCtx) Done() <-chan struct{}       { return c.done }
func (c *timeoutCtx) Value(k any) any             { return c.parent.Value(k) }
func (c *timeoutCtx) Err() error {
	c.mu.Lock()
	defer c.mu.Unlock()
	return c.err
}
```

- **Le piège trouvé par `-race`.** La première version de ce corrigé affectait `c.timer` et `c.stop`
  sans verrou. Si le parent est **déjà annulé**, `context.AfterFunc` lance le rappel immédiatement,
  dans une autre goroutine, qui lit `c.stop`… pendant que `MyWithTimeout` est encore en train de
  l'affecter. Le test passait sans `-race` ; avec `-race`, il échouait :
  `WARNING: DATA RACE … Read at … by goroutine 12: s.(*timeoutCtx).finish.1()`. Un rappel enregistré
  peut s'exécuter **avant** que la fonction d'enregistrement ait rendu la main : tout ce qu'il lit doit
  être protégé. Corrigé ci-dessus ; 20 exécutions consécutives sous `-race` passent.
- `sync.Once` rend `finish` idempotente : le premier événement (délai, `cancel`, parent) gagne, les
  autres ne font rien — pas de « close of closed channel ».
- `context.AfterFunc` évite une goroutine qui attendrait `parent.Done()` pour toujours.
- Ce que la vraie implémentation fait de plus : si le parent a un délai **plus court**, `WithDeadline`
  se contente de `WithCancel` (inutile d'armer une minuterie qui ne servira jamais) ; `Deadline()` rend
  le plus proche des deux délais ; elle gère les causes ; et elle s'intègre aux contextes de la
  bibliothèque standard sans goroutine supplémentaire. Ici, `Deadline()` est faux si le parent expire
  avant nous — un bug que le test comparatif doit faire apparaître.

## Quiz

1. Un channel fermé quand le contexte est annulé ou expire.
2. `nil`, `context.Canceled` ou `context.DeadlineExceeded`.
3. Pour libérer la minuterie et le lien avec le parent ; sinon, fuite.
4. Non : il est annulé au plus tard en même temps que son parent.
5. Le propager aux fonctions appelées, écouter `Done()` dans ses attentes, et rendre une erreur
   enveloppant `ctx.Err()` (ou la cause) quand il est annulé.
6. En premier paramètre ; il appartient à un appel, pas à un objet de longue durée.
7. Quand on n'a pas encore de contexte à transmettre (code en cours de migration) — jamais `nil`.
8. À connaître la raison d'une annulation, au-delà de `Canceled`/`DeadlineExceeded`.
9. Des données de requête qui traversent les couches (identifiant, identité, traçage) ; jamais des
   dépendances, des paramètres ou des options.
10. Pour qu'aucun autre paquet ne puisse utiliser la même clé et écraser la valeur.
