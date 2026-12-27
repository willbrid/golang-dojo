# Leçon 9 — Résilience

> Dès qu'un service en appelle un autre (une base, une API, un courtier), il hérite de ses pannes. Une
> dépendance lente fait s'accumuler les requêtes en attente ; une dépendance tombée fait tomber, en
> cascade, tout ce qui l'appelle sans précaution ; et des réessais mal faits transforment une panne de
> deux secondes en dix minutes de saturation. Cette leçon donne les quatre outils de base — **délais,
> réessais avec *jitter*, disjoncteur, idempotence** — et surtout les règles qui décident quand les
> utiliser.

## Objectifs

1. Donner un **budget de délai** à chaque opération, et le propager.
2. Réessayer **seulement** ce qui peut l'être : opérations idempotentes, erreurs passagères.
3. Calculer les attentes : exponentielle bornée et *full jitter*.
4. Écrire un **disjoncteur** (fermé, ouvert, semi-ouvert).
5. Rendre un `POST` rejouable avec une **clé d'idempotence**.
6. Connaître les cloisons (*bulkheads*) et le mode dégradé.

## Explication

### D'abord, des délais

Sans délai, un appel à une dépendance qui ne répond plus attend **indéfiniment** ; la goroutine, sa
connexion, la requête HTTP entrante qui l'attend restent bloquées, et le service tombe à court de
ressources sans erreur visible (N8 L5 pour le même mécanisme côté base). Règles :

- **chaque appel sortant a un délai**, porté par le `context` (N6 L8, N7 L7) ;
- le délai d'un appel est **plus court** que le délai de la requête qui l'a déclenché : une requête HTTP de
  2 s ne peut pas attendre 3 s une dépendance ;
- avec des réessais, il y a **deux** délais : par tentative (court) et global (le budget de l'appelant).
  `Retry` s'arrête dès que le contexte global est annulé.

Le budget se transmet par le contexte : un délai enfant ne peut que **raccourcir** celui du parent. On le voit dans une bulle `synctest`, donc sans attendre.

#### Programme complet

```go
package budget

import (
	"context"
	"errors"
	"testing"
	"testing/synctest"
	"time"
)

var errSlowCatalog = errors.New("catalogue trop lent")

// call simule une dépendance qui répond après d.
func call(ctx context.Context, d time.Duration) error {
	select {
	case <-time.After(d):
		return nil
	case <-ctx.Done():
		return context.Cause(ctx) // la raison précise, si on en a donné une
	}
}

func TestBudget(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		left := func(ctx context.Context) time.Duration { d, _ := ctx.Deadline(); return time.Until(d) }

		request, cancel := context.WithTimeout(t.Context(), 2*time.Second) // la requête entrante
		defer cancel()

		// 1. Un enfant plus court : son propre délai, et sa propre cause.
		c1, cancel1 := context.WithTimeoutCause(request, 500*time.Millisecond, errSlowCatalog)
		defer cancel1()
		t.Logf("catalogue : budget %v → %v", left(c1), call(c1, 10*time.Second))

		// 2. Un enfant « plus long » : il reçoit ce qui RESTE à la requête, pas 3 s.
		c2, cancel2 := context.WithTimeout(request, 3*time.Second)
		defer cancel2()
		t.Logf("base      : budget %v → %v", left(c2), call(c2, time.Second))

		// 3. Avant un travail long, regarder s'il vaut la peine de commencer.
		if rest := left(request); rest < time.Second {
			t.Logf("rapport   : %v restantes, on renonce tout de suite", rest)
		}
	})
}
```

Sortie :

```
$ go test -v .
=== RUN   TestBudget
    budget_test.go:33: catalogue : budget 500ms → catalogue trop lent
    budget_test.go:38: base      : budget 1.5s → <nil>
    budget_test.go:42: rapport   : 500ms restantes, on renonce tout de suite
--- PASS: TestBudget (0.00s)
PASS
ok  	exemple	(cached)
```

### Réessayer, mais pas n'importe quoi

On réessaie une opération quand **deux** conditions sont réunies :

1. **L'erreur est passagère** : délai dépassé, connexion refusée ou coupée, `503 Service Unavailable`,
   `429 Too Many Requests` (en respectant `Retry-After`), `40001`/`40P01` en base (N8 L4). Pas un `400`, un
   `404`, une erreur de validation ou d'autorisation : réessayer donnera le même résultat. Le type
   `Permanent` de l'exemple le dit explicitement.
2. **L'opération est idempotente** : la répéter a le même effet que l'exécuter une fois. Un `GET`, un `PUT`,
   un `DELETE` le sont par définition HTTP. Un `POST` (« créer un emprunt ») ne l'est **pas** : si la
   première tentative a réussi mais que la réponse s'est perdue, la réessayer crée un second emprunt. Il
   faut alors une **clé d'idempotence** (voir plus bas).

Le nombre de tentatives est **borné** (3 à 5) ; au-delà, la panne n'est pas passagère.

Les deux conditions, sous forme de fonctions. Il faut répondre **oui** aux deux.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"net"
	"net/http"
)

// transient : l'erreur a-t-elle une chance de disparaître toute seule ?
func transient(status int, err error) bool {
	if err != nil {
		if errors.Is(err, context.Canceled) {
			return false // l'appelant est parti : plus personne n'attend la réponse
		}
		var ne net.Error
		return errors.As(err, &ne) || errors.Is(err, context.DeadlineExceeded)
	}
	switch status {
	case http.StatusTooManyRequests, http.StatusBadGateway, http.StatusServiceUnavailable, http.StatusGatewayTimeout:
		return true
	}
	return false
}

// repeatable : refaire l'opération a-t-il le même effet que la faire une fois ?
func repeatable(r *http.Request) bool {
	switch r.Method {
	case http.MethodGet, http.MethodHead, http.MethodOptions, http.MethodPut, http.MethodDelete:
		return true
	}
	return r.Header.Get("Idempotency-Key") != ""
}

func main() {
	refused := &net.OpError{Op: "dial", Net: "tcp", Err: errors.New("connection refused")}
	for _, c := range []struct {
		method, key string
		status      int
		err         error
	}{
		{"GET", "", 503, nil},
		{"GET", "", 404, nil},
		{"GET", "", 0, refused},
		{"GET", "", 0, context.Canceled},
		{"PUT", "", 0, context.DeadlineExceeded},
		{"POST", "", 0, context.DeadlineExceeded}, // a-t-il eu lieu ? on ne sait pas
		{"POST", "cle-1", 0, context.DeadlineExceeded},
		{"POST", "cle-1", 422, nil},
	} {
		req, _ := http.NewRequest(c.method, "http://example.org/loans", nil)
		if c.key != "" {
			req.Header.Set("Idempotency-Key", c.key)
		}
		what := fmt.Sprint(c.status)
		if c.err != nil {
			what = c.err.Error()
		}
		t, r := transient(c.status, c.err), repeatable(req)
		fmt.Printf("%-4s clé=%-6q %-38s passagère=%-5t rejouable=%-5t → réessayer : %t\n", c.method, c.key, what, t, r, t && r)
	}
}
```

Sortie :

```
GET  clé=""     503                                    passagère=true  rejouable=true  → réessayer : true
GET  clé=""     404                                    passagère=false rejouable=true  → réessayer : false
GET  clé=""     dial tcp: connection refused           passagère=true  rejouable=true  → réessayer : true
GET  clé=""     context canceled                       passagère=false rejouable=true  → réessayer : false
PUT  clé=""     context deadline exceeded              passagère=true  rejouable=true  → réessayer : true
POST clé=""     context deadline exceeded              passagère=true  rejouable=false → réessayer : false
POST clé="cle-1" context deadline exceeded              passagère=true  rejouable=true  → réessayer : true
POST clé="cle-1" 422                                    passagère=false rejouable=true  → réessayer : false
```

### Attendre : exponentielle et *jitter*

Entre deux tentatives, on attend de plus en plus longtemps (exponentielle : 100 ms, 200 ms, 400 ms…, bornée
à quelques secondes), pour laisser la dépendance récupérer. Et on **tire au hasard** l'attente dans
`[0, plafond]` (*full jitter*). Pourquoi l'aléa : quand une dépendance tombe, **tous** ses clients échouent
au même instant ; sans aléa, ils réessaient tous **au même instant** 100 ms plus tard, la refont tomber, et
recommencent ensemble 200 ms plus tard — un troupeau qui piétine (*thundering herd*). Simulé dans
l'exemple, 100 clients :

| | Tranches de 10 ms occupées | Pic de réessais simultanés |
|---|---|---|
| sans *jitter* | 1 | **100** |
| *full jitter* | 10 | 13 |

L'aléa étale la charge des réessais sur toute la fenêtre. L'exemple injecte le générateur aléatoire
(`rand.New(rand.NewPCG(1, 2))`) et la fonction d'attente, pour que le test soit **déterministe** et
instantané.

Le plafond double puis se bloque ; l'attente réelle est tirée en dessous. En moyenne, le *full jitter* attend donc la **moitié** du plafond : en tenir compte pour couvrir une panne d'une durée donnée.

#### Programme complet

```go
package main

import (
	"fmt"
	"math/rand/v2"
	"time"
)

// ceiling : min(max, base × 2^(n-1)), pour le n-ième réessai.
func ceiling(base, max time.Duration, n int) time.Duration {
	d := base
	for i := 1; i < n && d < max; i++ {
		d *= 2
	}
	return min(d, max)
}

func fullJitter(c time.Duration, r *rand.Rand) time.Duration {
	return time.Duration(r.Int64N(int64(c) + 1))
}

func main() {
	const base, limit = 100 * time.Millisecond, 2 * time.Second
	r := rand.New(rand.NewPCG(1, 2)) // graine fixe, pour une sortie reproductible
	var worst, total time.Duration
	for n := 1; n <= 7; n++ {
		c := ceiling(base, limit, n)
		var sum time.Duration
		lo, hi := c, time.Duration(0)
		for range 10_000 {
			d := fullJitter(c, r)
			sum += d
			lo, hi = min(lo, d), max(hi, d)
		}
		worst += c
		total += c / 2
		ok := lo >= 0 && hi <= c && lo < c/100 && hi > c-c/100
		mean := float64(sum) / 10_000 / float64(c)
		fmt.Printf("réessai %d : plafond %-6v tirages dans [0, plafond] : %t, moyenne ≈ %.1f × plafond\n", n, c, ok, mean)
	}
	fmt.Println("7 réessais : au pire", worst, "d'attente, en moyenne", total)
}
```

Sortie :

```
réessai 1 : plafond 100ms  tirages dans [0, plafond] : true, moyenne ≈ 0.5 × plafond
réessai 2 : plafond 200ms  tirages dans [0, plafond] : true, moyenne ≈ 0.5 × plafond
réessai 3 : plafond 400ms  tirages dans [0, plafond] : true, moyenne ≈ 0.5 × plafond
réessai 4 : plafond 800ms  tirages dans [0, plafond] : true, moyenne ≈ 0.5 × plafond
réessai 5 : plafond 1.6s   tirages dans [0, plafond] : true, moyenne ≈ 0.5 × plafond
réessai 6 : plafond 2s     tirages dans [0, plafond] : true, moyenne ≈ 0.5 × plafond
réessai 7 : plafond 2s     tirages dans [0, plafond] : true, moyenne ≈ 0.5 × plafond
7 réessais : au pire 7.1s d'attente, en moyenne 3.55s
```

### Le disjoncteur

Quand une dépendance est réellement en panne, même des réessais bien espacés la sollicitent pour rien, et
chaque appelant attend son délai avant d'échouer. Le **disjoncteur** (*circuit breaker*) coupe le circuit :

```
            échecs consécutifs ≥ seuil
  FERMÉ ─────────────────────────────────► OUVERT ──── refus immédiat (ErrOpen)
    ▲                                        │
    │ essai réussi                           │ délai de refroidissement écoulé
    │                                        ▼
    └───────────────────────────────── SEMI-OUVERT ── un seul appel d'essai
                 essai échoué ─────────► OUVERT
```

- **Fermé** : les appels passent ; on compte les échecs consécutifs.
- **Ouvert** : on refuse **sans essayer**, instantanément. L'appelant passe tout de suite en mode dégradé
  (valeur en cache, réponse partielle, message « service momentanément indisponible ») au lieu d'attendre.
- **Semi-ouvert** : après le délai, **un** appel d'essai. Réussi : on referme. Échoué : on rouvre.

Un disjoncteur protège à la fois la dépendance (qui récupère sans être assaillie) et l'appelant (qui ne
gaspille plus ses ressources à attendre).

L'état semi-ouvert face à la concurrence : dix appels arrivent ensemble après le refroidissement, **un seul** sert d'essai. Les autres reçoivent tout de suite la réponse dégradée.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"sync"
	"sync/atomic"
	"time"
)

var ErrOpen = errors.New("disjoncteur ouvert")

// Breaker réduit à l'essentiel ; le refroidissement est déclenché à la main par Cool.
type Breaker struct {
	mu       sync.Mutex
	state    string // "fermé", "ouvert", "semi-ouvert"
	failures int
}

func (b *Breaker) allow() bool {
	b.mu.Lock()
	defer b.mu.Unlock()
	switch b.state {
	case "fermé":
		return true
	case "semi-ouvert":
		b.state = "ouvert" // l'essai est pris : les suivants seront refusés
		return true
	default:
		return false
	}
}

func (b *Breaker) report(err error) {
	b.mu.Lock()
	defer b.mu.Unlock()
	if err == nil {
		b.state, b.failures = "fermé", 0
		return
	}
	if b.failures++; b.failures >= 3 {
		b.state = "ouvert"
	}
}

func (b *Breaker) Cool() { b.mu.Lock(); defer b.mu.Unlock(); b.state = "semi-ouvert" }

func (b *Breaker) Do(op func() error) error {
	if !b.allow() {
		return ErrOpen
	}
	err := op()
	b.report(err)
	return err
}

func main() {
	b := &Breaker{state: "fermé"}
	for range 3 {
		b.Do(func() error { return errors.New("panne") })
	}
	fmt.Println("après 3 échecs :", b.Do(func() error { return nil }))

	b.Cool()
	var tried, degraded atomic.Int64
	probing, release := make(chan struct{}), make(chan struct{})
	var wg sync.WaitGroup
	title := func() string { // l'appelant : une réponse dans tous les cas
		err := b.Do(func() error {
			tried.Add(1)
			close(probing)
			<-release
			return nil
		})
		if errors.Is(err, ErrOpen) {
			degraded.Add(1)
			return "ISBN 978…"
		}
		return "La Peste"
	}
	wg.Go(func() { title() })
	<-probing // l'essai est en cours
	for range 9 {
		wg.Go(func() { title() })
	}
	for degraded.Load() < 9 { // les 9 autres n'attendent pas la fin de l'essai
		time.Sleep(time.Millisecond)
	}
	close(release)
	wg.Wait()
	fmt.Printf("10 appels : %d essai, %d réponses dégradées\n", tried.Load(), degraded.Load())
	fmt.Println("ensuite :", b.Do(func() error { return nil }))
}
```

Sortie :

```
après 3 échecs : disjoncteur ouvert
10 appels : 1 essai, 9 réponses dégradées
ensuite : <nil>
```

### L'idempotence côté serveur : `Idempotency-Key`

Pour rendre un `POST` réessayable, le client génère une **clé** unique par opération (un UUID) et l'envoie
dans l'en-tête `Idempotency-Key`. Le serveur mémorise la réponse associée à la clé ; une requête qui
rejoue la même clé reçoit la **même** réponse, sans réexécution. Le cas difficile est la requête rejouée
**pendant** que la première s'exécute encore (le client a abandonné et réessayé) : la seconde doit
**attendre** la fin de la première, pas la réexécuter. Mesuré dans l'exemple : trois envois de la même clé,
dont deux simultanés, **une** exécution, trois réponses identiques.

Le client HTTP de Go connaît cette convention : la documentation de `http.Transport` précise qu'il peut
réessayer de lui-même, sur une connexion réutilisée, une requête idempotente ; et il tient pour telle toute
requête qui porte un en-tête `Idempotency-Key` ou `X-Idempotency-Key`. N'envoyer cet en-tête qu'à un serveur
qui l'honore.

En production, le stockage des clés est **partagé** entre instances (table en base avec contrainte
d'unicité sur la clé, N8 L4), les clés expirent (24 h), et une clé est liée au client qui l'a envoyée.

Deux précautions que le middleware de l'exemple ne prend pas : la clé est liée au **client**, et une clé réutilisée avec un **autre corps** est refusée. Sans la seconde, un client bogué recevrait la réponse d'une autre opération, sans le savoir.

#### Programme complet

```go
package main

import (
	"crypto/sha256"
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
	"sync"
)

type id struct{ client, key string }

type entry struct {
	fingerprint [sha256.Size]byte
	status      int
	body        string
}

type server struct {
	mu   sync.Mutex // un seul verrou, tenu pendant l'opération : simple, mais tout est sérialisé
	seen map[id]entry
	next int
}

func (s *server) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	body, err := io.ReadAll(http.MaxBytesReader(w, r.Body, 1<<16))
	if err != nil {
		http.Error(w, "corps illisible", http.StatusBadRequest)
		return
	}
	k := id{r.Header.Get("X-Client"), r.Header.Get("Idempotency-Key")}
	if k.key == "" {
		http.Error(w, "Idempotency-Key obligatoire", http.StatusBadRequest)
		return
	}
	fp := sha256.Sum256(append([]byte(r.Method+" "+r.URL.Path+"\n"), body...))

	s.mu.Lock()
	defer s.mu.Unlock()
	e, replay := s.seen[k]
	switch {
	case replay && e.fingerprint != fp:
		http.Error(w, "clé déjà utilisée pour une autre demande", http.StatusUnprocessableEntity)
		return
	case replay:
		w.Header().Set("Idempotent-Replayed", "true")
	default:
		s.next++ // l'opération
		e = entry{fp, http.StatusCreated, fmt.Sprintf("emprunt n°%d", s.next)}
		s.seen[k] = e
	}
	w.WriteHeader(e.status)
	io.WriteString(w, e.body)
}

func main() {
	s := &server{seen: map[id]entry{}}
	for _, c := range []struct{ client, key, body string }{
		{"app-1", "k1", `{"book":"a"}`},
		{"app-1", "k1", `{"book":"a"}`}, // rejeu
		{"app-1", "k1", `{"book":"b"}`}, // autre demande, même clé
		{"app-2", "k1", `{"book":"a"}`}, // autre client
		{"app-1", "", `{"book":"a"}`},
	} {
		req := httptest.NewRequest("POST", "/loans", strings.NewReader(c.body))
		req.Header.Set("X-Client", c.client)
		req.Header.Set("Idempotency-Key", c.key)
		rec := httptest.NewRecorder()
		s.ServeHTTP(rec, req)
		fmt.Printf("%s %-4q %s → %d rejeu=%-6q %s\n", c.client, c.key, c.body, rec.Code,
			rec.Header().Get("Idempotent-Replayed"), strings.TrimSpace(rec.Body.String()))
	}
}
```

Sortie :

```
app-1 "k1" {"book":"a"} → 201 rejeu=""     emprunt n°1
app-1 "k1" {"book":"a"} → 201 rejeu="true" emprunt n°1
app-1 "k1" {"book":"b"} → 422 rejeu=""     clé déjà utilisée pour une autre demande
app-2 "k1" {"book":"a"} → 201 rejeu=""     emprunt n°2
app-1 ""   {"book":"a"} → 400 rejeu=""     Idempotency-Key obligatoire
```

### Cloisons et mode dégradé

- **Cloison** (*bulkhead*) : limiter le nombre d'appels simultanés vers **chaque** dépendance (un
  sémaphore, N6 L11). Une dépendance lente ne peut alors immobiliser qu'une part bornée des goroutines ; les
  requêtes qui n'en ont pas besoin continuent d'être servies.
- **Mode dégradé** : décider, pour chaque dépendance, ce qu'on fait sans elle. Le catalogue est tombé :
  afficher l'ISBN au lieu du titre (leçon 7). Le service de courriel est tombé : l'emprunt réussit quand
  même, l'événement attend dans l'*outbox* (leçon 8). C'est une décision **métier**, à prendre avant la
  panne.

Le catalogue est bloqué. Sans cloison, les 100 requêtes qui en dépendent attendraient toutes. Ici, 3 attendent, 97 passent en mode dégradé, et la page d'accueil n'est pas touchée.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"sync"
	"sync/atomic"
	"time"
)

var ErrBusy = errors.New("cloison pleine")

type Bulkhead chan struct{}

func NewBulkhead(n int) Bulkhead { return make(Bulkhead, n) }

func (b Bulkhead) Do(op func() error) error {
	select {
	case b <- struct{}{}:
		defer func() { <-b }()
		return op()
	default:
		return ErrBusy
	}
}

func main() {
	catalog, members := NewBulkhead(3), NewBulkhead(3) // une par dépendance

	ctx, cancel := context.WithTimeout(context.Background(), 200*time.Millisecond)
	defer cancel()
	stuck := func() error { <-ctx.Done(); return ctx.Err() } // le catalogue ne répond plus

	var waited, degraded atomic.Int64
	bookPage := func() string {
		err := catalog.Do(stuck)
		switch {
		case errors.Is(err, ErrBusy):
			degraded.Add(1)
			return "ISBN 978…" // décidé à l'avance avec le métier
		case err != nil:
			waited.Add(1)
			return "ISBN 978…"
		}
		return "La Peste"
	}

	var wg sync.WaitGroup
	for range 100 {
		wg.Go(func() { bookPage() })
	}
	for degraded.Load() < 97 {
		time.Sleep(time.Millisecond)
	}
	// Pendant ce temps, l'autre dépendance a toute sa place.
	fmt.Println("accueil :", members.Do(func() error { return nil }))
	fmt.Println("catalogue encore bloqué :", ctx.Err() == nil)
	wg.Wait()
	fmt.Printf("ont attendu le délai : %d ; servies tout de suite en mode dégradé : %d\n", waited.Load(), degraded.Load())
}
```

Sortie :

```
accueil : <nil>
catalogue encore bloqué : true
ont attendu le délai : 3 ; servies tout de suite en mode dégradé : 97
```

### Quand ne pas le faire

- **Réessayer à plusieurs niveaux** : le client réessaie 3 fois, la passerelle 3 fois, le service 3 fois
  sa base — une panne produit 27 tentatives. Réessayer à **un** niveau, de préférence le plus proche de
  l'appelant final.
- **Réessayer une opération non idempotente** sans clé.
- **Un disjoncteur devant une dépendance locale et fiable**, ou avec des seuils jamais mesurés : il
  s'ouvrira sur une simple pointe et créera sa propre panne.
- **Masquer les pannes** : réessais et mode dégradé rendent la panne invisible pour l'utilisateur, pas pour
  l'exploitation. Chaque réessai, chaque ouverture du disjoncteur doit être compté (leçon 10).

Les réessais empilés se **multiplient** : trois niveaux, trois tentatives chacun.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

var errDown = errors.New("base en panne")

func retry(attempts int, op func() error) (err error) {
	for range attempts {
		if err = op(); err == nil {
			return nil
		}
	}
	return err
}

func main() {
	for _, plan := range []struct {
		name                     string
		client, gateway, service int
	}{
		{"3 niveaux", 3, 3, 3},
		{"1 niveau ", 3, 1, 1},
	} {
		queries := 0
		database := func() error { queries++; return errDown }
		service := func() error { return retry(plan.service, database) }
		gateway := func() error { return retry(plan.gateway, service) }
		err := retry(plan.client, gateway)
		fmt.Printf("%s : 1 clic → %2d requêtes sur la base en panne (%v)\n", plan.name, queries, err)
	}
}
```

Sortie :

```
3 niveaux : 1 clic → 27 requêtes sur la base en panne (base en panne)
1 niveau  : 1 clic →  3 requêtes sur la base en panne (base en panne)
```

## Exemple

Les quatre mécanismes, testés de façon déterministe (aléa et horloge injectés). La fonction d'exemple de
test vérifie la sortie.

```go
// Fichier : resil/retry.go
// Package resil : réessais, disjoncteur, idempotence.
package resil

import (
	"context"
	"errors"
	"math/rand/v2"
	"time"
)

// Backoff calcule l'attente avant la tentative n (n = 1 pour le premier réessai) :
// exponentielle bornée, puis « full jitter » : un tirage uniforme dans [0, plafond].
type Backoff struct {
	Base, Max time.Duration
	Rand      *rand.Rand // nil en production ; un générateur à graine fixe rend un test déterministe
}

func (b Backoff) Delay(n int) time.Duration {
	ceil := b.Base << (n - 1) // Base × 2^(n-1)
	if ceil > b.Max || ceil <= 0 {
		ceil = b.Max
	}
	draw := rand.Int64N // le générateur global est sûr en concurrence ; un *rand.Rand partagé ne l'est pas
	if b.Rand != nil {
		draw = b.Rand.Int64N
	}
	return time.Duration(draw(int64(ceil) + 1))
}

// Permanent marque une erreur qu'il est inutile de réessayer (400, 404, validation…).
type Permanent struct{ Err error }

func (p Permanent) Error() string { return p.Err.Error() }
func (p Permanent) Unwrap() error { return p.Err }

// Retry exécute op au plus attempts fois. Il s'arrête sur succès, sur erreur permanente,
// ou quand ctx est annulé (le budget global de l'appelant).
func Retry(ctx context.Context, attempts int, b Backoff, sleep func(context.Context, time.Duration) error,
	op func(ctx context.Context) error) error {
	var err error
	for i := 1; i <= attempts; i++ {
		if err = op(ctx); err == nil {
			return nil
		}
		var p Permanent
		if errors.As(err, &p) || i == attempts {
			return err
		}
		if serr := sleep(ctx, b.Delay(i)); serr != nil {
			return errors.Join(serr, err) // budget épuisé : on rend aussi la dernière cause
		}
	}
	return err
}

// Sleep : l'attente réelle, interrompue par l'annulation.
func Sleep(ctx context.Context, d time.Duration) error {
	t := time.NewTimer(d)
	defer t.Stop()
	select {
	case <-ctx.Done():
		return ctx.Err()
	case <-t.C:
		return nil
	}
}
```

```go
// Fichier : resil/breaker.go
package resil

import (
	"errors"
	"sync"
	"time"
)

var ErrOpen = errors.New("disjoncteur ouvert : appel refusé sans essayer")

type State int

const (
	Closed   State = iota // normal : les appels passent
	Open                  // trop d'échecs : refus immédiat
	HalfOpen              // après le délai : un essai pour voir
)

func (s State) String() string { return [...]string{"fermé", "ouvert", "semi-ouvert"}[s] }

// Breaker s'ouvre après Threshold échecs consécutifs, reste ouvert Cooldown, puis laisse
// passer UN appel d'essai : succès → fermé, échec → ouvert de nouveau.
type Breaker struct {
	Threshold int
	Cooldown  time.Duration
	Now       func() time.Time

	mu       sync.Mutex
	state    State
	failures int
	openedAt time.Time
	probing  bool
}

func (b *Breaker) State() State {
	b.mu.Lock()
	defer b.mu.Unlock()
	return b.state
}

func (b *Breaker) Do(op func() error) error {
	b.mu.Lock()
	if b.state == Open && b.Now().Sub(b.openedAt) >= b.Cooldown {
		b.state = HalfOpen
	}
	if b.state == Open || (b.state == HalfOpen && b.probing) {
		b.mu.Unlock()
		return ErrOpen
	}
	if b.state == HalfOpen {
		b.probing = true // un seul essai à la fois
	}
	b.mu.Unlock()

	err := errPanic // si op panique, record est tout de même appelée, et compte un échec
	defer func() { b.record(err) }()
	err = op()
	return err
}

var errPanic = errors.New("l'opération a paniqué")

// record note le résultat et choisit l'état suivant.
func (b *Breaker) record(err error) {
	b.mu.Lock()
	defer b.mu.Unlock()
	b.probing = false
	if err == nil {
		b.state, b.failures = Closed, 0
		return
	}
	b.failures++
	if b.state == HalfOpen || b.failures >= b.Threshold {
		b.state, b.openedAt = Open, b.Now()
	}
}
```

```go
// Fichier : resil/idempotency.go
package resil

import (
	"bytes"
	"context"
	"net/http"
	"net/http/httptest"
	"sync"
)

type stored struct {
	done   chan struct{} // fermé quand la première exécution est terminée
	status int
	body   []byte
}

// Idempotent : un POST rejoué avec la même clé Idempotency-Key rend la MÊME réponse,
// sans réexécuter le handler — y compris si les deux arrivent en même temps.
// Simplification : seuls le statut et le corps sont transmis, pas les en-têtes posés par next.
// (En production : stockage partagé entre instances, avec expiration, et clé liée au client.)
func Idempotent(next http.Handler) http.Handler {
	var mu sync.Mutex
	seen := map[string]*stored{}
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		key := r.Header.Get("Idempotency-Key")
		if key == "" || r.Method != http.MethodPost {
			next.ServeHTTP(w, r)
			return
		}
		mu.Lock()
		s, dup := seen[key]
		if !dup {
			s = &stored{done: make(chan struct{})}
			seen[key] = s
		}
		mu.Unlock()
		if !dup {
			rec := httptest.NewRecorder() // capturer la réponse pour la rejouer
			func() {
				defer close(s.done) // même si next panique : ne laisser personne attendre pour rien
				s.status = http.StatusInternalServerError
				// Contexte détaché : si le client raccroche, l'opération va au bout, et c'est son vrai
				// résultat (pas une annulation) que recevra le rejeu.
				next.ServeHTTP(rec, r.WithContext(context.WithoutCancel(r.Context())))
				s.status, s.body = rec.Code, rec.Body.Bytes()
			}()
		} else {
			select { // la première exécution est peut-être encore en cours
			case <-s.done:
			case <-r.Context().Done():
				return
			}
			w.Header().Set("Idempotent-Replayed", "true")
		}
		w.WriteHeader(s.status)
		bytes.NewReader(s.body).WriteTo(w)
	})
}
```

```go
// Fichier : resil/example_test.go
package resil_test

import (
	"context"
	"errors"
	"fmt"
	"math/rand/v2"
	"net/http"
	"net/http/httptest"
	"slices"
	"strings"
	"sync"
	"sync/atomic"
	"time"

	"exemple/resil"
)

func Example() {
	ctx := context.Background()
	rng := rand.New(rand.NewPCG(1, 2)) // aléa déterministe
	backoff := resil.Backoff{Base: 100 * time.Millisecond, Max: 2 * time.Second, Rand: rng}

	// 1. Réessais : une dépendance qui échoue deux fois, puis répond.
	calls := 0
	var waited []time.Duration
	fakeSleep := func(_ context.Context, d time.Duration) error { waited = append(waited, d); return nil }
	err := resil.Retry(ctx, 5, backoff, fakeSleep, func(context.Context) error {
		if calls++; calls < 3 {
			return errors.New("503")
		}
		return nil
	})
	fmt.Printf("réessais : %d appels, attentes %v, err=%v\n", calls, round(waited), err)

	// Une erreur permanente n'est pas réessayée.
	calls = 0
	err = resil.Retry(ctx, 5, backoff, fakeSleep, func(context.Context) error {
		calls++
		return resil.Permanent{Err: errors.New("404 : livre inconnu")}
	})
	fmt.Printf("permanente : %d appel, err=%v\n", calls, err)

	// 2. Le troupeau : 100 clients échouent au même instant et réessaient.
	for _, jitter := range []bool{false, true} {
		buckets := map[int]int{} // nombre de réessais par tranche de 10 ms
		for range 100 {
			d := 100 * time.Millisecond // sans jitter : exactement la même attente
			if jitter {
				d = backoff.Delay(1)
			}
			buckets[int(d/(10*time.Millisecond))]++
		}
		peak := slices.Max(mapsValues(buckets))
		fmt.Printf("troupeau, jitter=%v : %d tranche(s) de 10 ms occupée(s), pic %d réessais simultanés\n",
			jitter, len(buckets), peak)
	}

	// 3. Disjoncteur, avec une horloge simulée.
	now := time.Date(2026, 3, 1, 0, 0, 0, 0, time.UTC)
	br := &resil.Breaker{Threshold: 3, Cooldown: 30 * time.Second, Now: func() time.Time { return now }}
	down := errors.New("catalogue en panne")
	var trace []string
	for i := range 5 {
		err := br.Do(func() error { return down })
		trace = append(trace, fmt.Sprintf("%d:%s", i+1, short(err)))
	}
	fmt.Println("disjoncteur :", strings.Join(trace, " "), "→", br.State())
	now = now.Add(31 * time.Second)
	fmt.Println("après 31 s, essai réussi :", br.Do(func() error { return nil }), "→", br.State())

	// 4. Idempotence : le même POST, deux fois en même temps, puis une troisième fois.
	var executed atomic.Int64
	h := resil.Idempotent(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		n := executed.Add(1)
		time.Sleep(20 * time.Millisecond) // le traitement prend du temps
		w.WriteHeader(http.StatusCreated)
		fmt.Fprintf(w, "emprunt n°%d", n)
	}))
	var wg sync.WaitGroup
	bodies := make([]string, 3)
	for i := range 3 {
		if i == 2 {
			wg.Wait() // la troisième arrive après les deux premières
		}
		wg.Go(func() {
			req := httptest.NewRequest("POST", "/loans", nil)
			req.Header.Set("Idempotency-Key", "cle-123")
			rec := httptest.NewRecorder()
			h.ServeHTTP(rec, req)
			bodies[i] = fmt.Sprintf("%d %s", rec.Code, rec.Body)
		})
	}
	wg.Wait()
	fmt.Printf("idempotence : exécutions=%d, réponses=%q\n", executed.Load(), bodies)
	// Output:
	// réessais : 3 appels, attentes [77ms 123ms], err=<nil>
	// permanente : 1 appel, err=404 : livre inconnu
	// troupeau, jitter=false : 1 tranche(s) de 10 ms occupée(s), pic 100 réessais simultanés
	// troupeau, jitter=true : 10 tranche(s) de 10 ms occupée(s), pic 13 réessais simultanés
	// disjoncteur : 1:échec 2:échec 3:échec 4:refusé 5:refusé → ouvert
	// après 31 s, essai réussi : <nil> → fermé
	// idempotence : exécutions=1, réponses=["201 emprunt n°1" "201 emprunt n°1" "201 emprunt n°1"]
}

func round(ds []time.Duration) []time.Duration {
	out := make([]time.Duration, len(ds))
	for i, d := range ds {
		out[i] = d.Round(time.Millisecond)
	}
	return out
}

func mapsValues(m map[int]int) []int {
	var v []int
	for _, x := range m {
		v = append(v, x)
	}
	return v
}

func short(err error) string {
	if errors.Is(err, resil.ErrOpen) {
		return "refusé"
	}
	return "échec"
}
```
`go test -race ./...` passe.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `Backoff.Delay` | Plafond exponentiel `Base × 2^(n-1)` borné à `Max`, puis tirage uniforme dans `[0, plafond]`. |
| `Rand` injecté | Le test est déterministe : mêmes attentes à chaque exécution (`77ms`, `123ms`). En production, le laisser `nil` : un `*rand.Rand` n'est pas sûr en concurrence. |
| `sleep` injecté | Le test des réessais est instantané ; en production, `resil.Sleep`, interrompu par `ctx`. |
| `Permanent` + `errors.As` | Une erreur marquée permanente arrête les réessais dès le premier appel. |
| `errors.Join(serr, err)` | Budget épuisé : l'appelant reçoit l'annulation **et** la dernière cause. |
| Simulation du troupeau | 100 réessais dans la même tranche de 10 ms sans aléa ; pic de 13 avec. |
| `Breaker` | Trois échecs ouvrent ; les appels 4 et 5 sont refusés sans essayer ; après 31 s, un essai réussi referme. |
| `probing` | En semi-ouvert, un seul essai à la fois : les autres appelants sont refusés pendant l'essai. Remis à faux par `defer` : sans cela, une panique pendant l'essai bloquerait le disjoncteur pour toujours. |
| Simplification du `Breaker` | Un appel lent, commencé avant l'ouverture et terminé pendant l'essai, est compté comme s'il était l'essai. Les bibliothèques numérotent les périodes pour l'ignorer. |
| Quelles erreurs compter | Toutes, ici. Dans un client réel, un 404 ne doit pas compter : la dépendance a répondu (exercice intermédiaire). |
| `Idempotent` | La première requête s'exécute et sa réponse est capturée ; les suivantes attendent `done` et la rejouent. |
| `Idempotent-Replayed: true` | Le client peut savoir qu'il reçoit une réponse rejouée. |
| `exécutions=1` | Trois envois de la même clé (deux simultanés) : un seul emprunt. |

## Erreurs fréquentes

1. **Pas de délai** sur les appels sortants.
2. **Réessayer les erreurs permanentes** (400, 404) ou les `POST` sans clé d'idempotence.
3. **Des réessais sans attente**, ou à intervalles fixes et synchronisés (pas de *jitter*).
4. **Des réessais à chaque niveau** de la chaîne d'appels.
5. **Un délai par tentative plus long que le budget global.**
6. **Un disjoncteur jamais refermé**, ou qui laisse passer toutes les requêtes en semi-ouvert.
7. **Une clé d'idempotence stockée en mémoire** d'une seule instance derrière un répartiteur de charge.
8. **Aucun mode dégradé décidé** : l'erreur de la dépendance remonte telle quelle à l'utilisateur.

Une attente avec `time.Sleep` ignore l'annulation : l'appelant est parti, la boucle continue. Et dans un `select`, vérifier aussi l'annulation **avant** de réessayer. Mesuré dans une bulle `synctest`.

#### Programme complet

```go
package wait

import (
	"context"
	"errors"
	"testing"
	"testing/synctest"
	"time"
)

var errDown = errors.New("panne")

// FAUTE : time.Sleep dort jusqu'au bout.
func retryDeaf(_ context.Context, op func() error) (err error) {
	for range 5 {
		if err = op(); err == nil {
			return nil
		}
		time.Sleep(2 * time.Second)
	}
	return err
}

// CORRIGÉ : l'annulation interrompt l'attente, et on n'attend pas après la dernière tentative.
func retry(ctx context.Context, op func() error) error {
	for i := 1; ; i++ {
		err := op()
		if err == nil || i == 5 {
			return err
		}
		select {
		case <-time.After(2 * time.Second):
		case <-ctx.Done():
			return errors.Join(ctx.Err(), err)
		}
	}
}

func TestCancel(t *testing.T) {
	for name, f := range map[string]func(context.Context, func() error) error{"sourde": retryDeaf, "attentive": retry} {
		t.Run(name, func(t *testing.T) {
			synctest.Test(t, func(t *testing.T) {
				ctx, cancel := context.WithTimeout(t.Context(), 3*time.Second)
				defer cancel()
				start, calls := time.Now(), 0
				err := f(ctx, func() error { calls++; return errDown })
				t.Logf("rendue après %v, %d appels, %q", time.Since(start), calls, err)
			})
		})
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestCancel
=== RUN   TestCancel/sourde
    wait_test.go:47: rendue après 10s, 5 appels, "panne"
=== RUN   TestCancel/attentive
    wait_test.go:47: rendue après 3s, 2 appels, "context deadline exceeded\npanne"
--- PASS: TestCancel (0.00s)
    --- PASS: TestCancel/sourde (0.00s)
    --- PASS: TestCancel/attentive (0.00s)
PASS
ok  	exemple	(cached)
```

## Bonnes pratiques Go

- `context.WithTimeout` sur chaque appel sortant ; budget par tentative < budget global.
- Réessais bornés, exponentiels, avec *full jitter* ; seulement sur erreurs passagères d'opérations
  idempotentes ; `Retry-After` respecté.
- Aléa et horloge injectés pour tester réessais et disjoncteurs sans attendre.
- Disjoncteur par dépendance, seuils mesurés ; ouverture et refus comptés en métriques.
- `Idempotency-Key` pour les `POST` réessayables, stockée de façon partagée, avec expiration.
- Une cloison (sémaphore) par dépendance lente ; un mode dégradé décidé à l'avance.

Compter ce qui se passe : une panne masquée à l'utilisateur ne doit pas l'être à l'exploitation. Un petit décorateur rassemble délai, mode dégradé et compteurs autour d'une dépendance quelconque.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"sync/atomic"
	"time"
)

type Guard[T any] struct {
	Name     string
	Timeout  time.Duration
	Fallback func(error) (T, error) // décidé à l'avance, par dépendance

	OK, Failed, TimedOut, Degraded atomic.Int64
}

func (g *Guard[T]) Call(ctx context.Context, op func(context.Context) (T, error)) (T, error) {
	cctx, cancel := context.WithTimeout(ctx, g.Timeout)
	defer cancel()
	v, err := op(cctx)
	switch {
	case err == nil:
		g.OK.Add(1)
		return v, nil
	case ctx.Err() != nil: // c'est l'APPELANT qui est parti : ni panne, ni mode dégradé
		return v, err
	case errors.Is(err, context.DeadlineExceeded):
		g.TimedOut.Add(1)
	default:
		g.Failed.Add(1)
	}
	if g.Fallback == nil {
		return v, err
	}
	g.Degraded.Add(1)
	return g.Fallback(err)
}

func (g *Guard[T]) String() string {
	return fmt.Sprintf("%s : ok=%d échecs=%d délais=%d dégradés=%d",
		g.Name, g.OK.Load(), g.Failed.Load(), g.TimedOut.Load(), g.Degraded.Load())
}

func main() {
	g := &Guard[string]{Name: "catalogue", Timeout: 20 * time.Millisecond,
		Fallback: func(error) (string, error) { return "titre indisponible", nil }}
	ctx := context.Background()

	fmt.Println(g.Call(ctx, func(context.Context) (string, error) { return "La Peste", nil }))
	fmt.Println(g.Call(ctx, func(context.Context) (string, error) { return "", errors.New("statut 503") }))
	fmt.Println(g.Call(ctx, func(c context.Context) (string, error) { <-c.Done(); return "", c.Err() }))
	gone, cancel := context.WithCancel(ctx)
	cancel()
	_, err := g.Call(gone, func(c context.Context) (string, error) { return "", c.Err() })
	fmt.Println(err)
	fmt.Println(g)
}
```

Sortie :

```
La Peste <nil>
titre indisponible <nil>
titre indisponible <nil>
context canceled
catalogue : ok=1 échecs=1 délais=1 dégradés=2
```

## Ce que je dois retenir

- Délai d'abord : sans lui, rien d'autre ne fonctionne.
- Réessayer = erreur passagère **et** opération idempotente ; un seul niveau de réessais.
- Exponentielle bornée + *full jitter* : sinon le troupeau des réessais refait tomber la dépendance.
- Disjoncteur : fermé, ouvert (refus immédiat), semi-ouvert (un essai).
- Clé d'idempotence : un `POST` rejoué rend la même réponse, sans réexécution.

---

➡️ [Exercices](exercices.md)
