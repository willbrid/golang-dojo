# Leçon 6 — Client HTTP

> Un service appelle presque toujours d'autres services. Le client HTTP de Go tient en une ligne —
> `http.Get(url)` — et cette ligne contient quatre bugs de production : **aucun délai**, un statut
> d'erreur qui n'est **pas** une erreur, un corps qui doit être **fermé**, et aucune politique de
> **réessai**. Cette leçon écrit un client correct, et explique ce que fait le `Transport` en dessous.

## Objectifs

1. Configurer `http.Client` avec des délais, et comprendre le rôle du `Transport`.
2. Envoyer des requêtes avec contexte, et toujours fermer le corps.
3. Traiter les statuts non 2xx comme des erreurs, explicitement.
4. Réessayer seulement ce qui est réessayable, avec *backoff* et *jitter*.

## Explication

### `http.Get` et le client par défaut

`http.Get` utilise `http.DefaultClient`, qui n'a **aucun délai**. Un serveur distant qui accepte la
connexion puis ne répond jamais bloque la goroutine appelante **pour toujours** — et dans un service,
chaque requête entrante qui fait cet appel ajoute une goroutine bloquée (une fuite, N6 L10). Règle : ne
jamais utiliser `http.DefaultClient` (ni `http.Get`, `http.Post`) dans du code de production.

```go
client := &http.Client{Timeout: 10 * time.Second}
```

`Client.Timeout` borne **tout** l'appel : connexion, envoi, redirections, attente des en-têtes, et
**lecture du corps**. Un délai plus fin par appel passe par le **contexte** de la requête (leçon 7).

Le serveur envoie ses en-têtes puis se tait : `Get` a déjà rendu la main, et c'est la **lecture du corps** que le délai interrompt.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"time"
)

func main() {
	fmt.Println("délai de DefaultClient :", http.DefaultClient.Timeout, "(aucun)")

	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		io.WriteString(w, "début")
		http.NewResponseController(w).Flush()
		<-r.Context().Done() // le reste ne viendra jamais
	}))
	defer srv.Close()

	client := &http.Client{Timeout: 100 * time.Millisecond}
	resp, err := client.Get(srv.URL)
	if err != nil {
		panic(err)
	}
	defer resp.Body.Close()
	fmt.Println("Get :", resp.Status)

	body, err := io.ReadAll(resp.Body)
	fmt.Printf("corps : %q\nerreur : %v\ndélai : %t\n", body, err, errors.Is(err, context.DeadlineExceeded))
}
```

Sortie :

```
délai de DefaultClient : 0s (aucun)
Get : 200 OK
corps : "début"
erreur : context deadline exceeded (Client.Timeout or context cancellation while reading body)
délai : true
```

### Un client, réutilisé

Un `http.Client` est **sûr pour un usage concurrent** et doit être **réutilisé** : il porte un
`Transport` qui maintient un **pool de connexions** (*keep-alive*). C'est le `Transport` qui possède le
pool, pas le `Client` : un `http.Client` dont le champ `Transport` est `nil` utilise
`http.DefaultTransport`, partagé par tout le programme. Le vrai gaspillage est donc de créer un
**`Transport`** par requête : une connexion TCP (et une poignée de main TLS) à chaque appel, plus des
connexions inactives que personne ne réutilisera.

Le `Transport` se règle pour les cas exigeants (`MaxIdleConnsPerHost`, défaut 2, souvent trop bas pour
un service qui appelle beaucoup le même hôte ; délais de connexion, de TLS, d'attente des en-têtes).
On crée **un** client par service distant, configuré une fois.

#### Programme complet

```go
package main

import (
	"fmt"
	"net"
	"net/http"
	"net/http/httptest"
	"sync/atomic"
	"time"
)

// connections compte les connexions TCP ouvertes par 20 appels successifs.
func connections(clientFor func() *http.Client) int32 {
	var opened atomic.Int32
	srv := httptest.NewUnstartedServer(http.HandlerFunc(func(http.ResponseWriter, *http.Request) {}))
	srv.Config.ConnState = func(_ net.Conn, s http.ConnState) {
		if s == http.StateNew {
			opened.Add(1)
		}
	}
	srv.Start()
	defer srv.Close()
	for range 20 {
		c := clientFor()
		resp, err := c.Get(srv.URL)
		if err != nil {
			panic(err)
		}
		resp.Body.Close()
		if t, ok := c.Transport.(*http.Transport); ok {
			defer t.CloseIdleConnections()
		}
	}
	return opened.Load()
}

// newTransport part des réglages par défaut (proxy, HTTP/2, délais) et n'en change que deux.
func newTransport() *http.Transport {
	t := http.DefaultTransport.(*http.Transport).Clone()
	t.MaxIdleConnsPerHost = 50 // 0 = défaut = http.DefaultMaxIdleConnsPerHost
	t.ResponseHeaderTimeout = 5 * time.Second
	return t
}

func main() {
	shared := &http.Client{Transport: newTransport(), Timeout: 10 * time.Second}
	fmt.Println("un client réutilisé         :", connections(func() *http.Client { return shared }))
	fmt.Println("un Transport neuf par appel :", connections(func() *http.Client {
		return &http.Client{Transport: newTransport()}
	}))
	fmt.Println("connexions gardées par hôte, par défaut :", http.DefaultMaxIdleConnsPerHost)
}
```

Sortie :

```
un client réutilisé         : 1
un Transport neuf par appel : 20
connexions gardées par hôte, par défaut : 2
```

### Requête avec contexte

```go
req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
req.Header.Set("Accept", "application/json")
resp, err := client.Do(req)
```

Le contexte permet d'annuler l'appel quand l'appelant n'en a plus besoin (le client de **notre**
service s'est déconnecté, leçon 7). Les paramètres d'URL s'encodent avec `url.QueryEscape` ou
`url.Values` — jamais par concaténation brute (`"Saint-Étienne"` contient un caractère non ASCII,
`"Le Mans"` une espace).

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"net/url"
	"strings"
	"time"
)

func main() {
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if r.URL.Path == "/lent" {
			<-r.Context().Done()
			return
		}
		b, _ := io.ReadAll(r.Body)
		fmt.Fprintf(w, "%s ville=%q accept=%q corps=%q longueur=%d", r.Method,
			r.URL.Query().Get("ville"), r.Header.Get("Accept"), b, r.ContentLength)
	}))
	defer srv.Close()
	client := &http.Client{Timeout: 5 * time.Second}

	do := func(ctx context.Context, method, target string, body io.Reader) {
		req, err := http.NewRequestWithContext(ctx, method, target, body)
		if err != nil { // méthode ou URL invalide : rien n'est parti
			fmt.Println("requête :", err)
			return
		}
		req.Header.Set("Accept", "text/plain")
		resp, err := client.Do(req)
		if err != nil {
			fmt.Println("délai :", errors.Is(err, context.DeadlineExceeded), "annulée :", errors.Is(err, context.Canceled))
			return
		}
		defer resp.Body.Close()
		b, _ := io.ReadAll(resp.Body)
		fmt.Println(string(b))
	}

	ctx := context.Background()
	do(ctx, "GET", srv.URL+"/?ville="+url.QueryEscape("Le Mans"), nil)
	// La longueur est connue d'avance pour strings.Reader, bytes.Reader et bytes.Buffer.
	do(ctx, "POST", srv.URL, strings.NewReader("bonjour"))
	do(ctx, "GET", "http://exemple .fr", nil)

	short, cancel := context.WithTimeout(ctx, 50*time.Millisecond)
	defer cancel()
	do(short, "GET", srv.URL+"/lent", nil)

	gone, cancel2 := context.WithCancel(ctx)
	time.AfterFunc(50*time.Millisecond, cancel2)
	do(gone, "GET", srv.URL+"/lent", nil)
}
```

Sortie :

```
GET ville="Le Mans" accept="text/plain" corps="" longueur=0
POST ville="" accept="text/plain" corps="bonjour" longueur=7
requête : parse "http://exemple .fr": invalid character " " in host name
délai : true annulée : false
délai : false annulée : true
```

### Le statut n'est pas une erreur

`client.Do` rend une erreur pour un problème de transport (réseau, délai, annulation) ou de politique du
client (trop de redirections, refus de `CheckRedirect`), **jamais** à cause du statut.
Un **404** ou un **500** est une réponse **réussie** du point de vue du client HTTP : `err == nil`.
Il faut tester `resp.StatusCode` soi-même, et le transformer en erreur typée (`*StatusError`) que
l'appelant pourra examiner avec `errors.As`.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"net/http"
	"net/http/httptest"
	"net/url"
	"time"
)

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("/panne", func(w http.ResponseWriter, _ *http.Request) { http.Error(w, "non", 503) })
	mux.Handle("/boucle", http.RedirectHandler("/boucle", http.StatusFound))
	mux.Handle("/ancien", http.RedirectHandler("/nouveau", http.StatusFound))
	mux.HandleFunc("/nouveau", func(http.ResponseWriter, *http.Request) {})
	srv := httptest.NewServer(mux)
	defer srv.Close()

	follow := &http.Client{Timeout: 5 * time.Second}
	stay := &http.Client{Timeout: 5 * time.Second,
		// Ne pas suivre : rend la réponse 3xx elle-même, sans erreur.
		CheckRedirect: func(*http.Request, []*http.Request) error { return http.ErrUseLastResponse }}

	get := func(name string, c *http.Client, path string) {
		resp, err := c.Get(srv.URL + path)
		if err != nil {
			if ue, ok := errors.AsType[*url.Error](err); ok { // Do enveloppe toujours dans *url.Error
				fmt.Printf("%-10s erreur pendant %q : %v\n", name, ue.Op, ue.Err)
			}
			return
		}
		defer resp.Body.Close()
		fmt.Printf("%-10s %d, err == nil, URL finale %s\n", name, resp.StatusCode, resp.Request.URL.Path)
	}
	get("panne", follow, "/panne") // ← une « réussite » pour le client HTTP
	get("absent", follow, "/zzz")
	get("suivie", follow, "/ancien")
	get("pas suivie", stay, "/ancien")
	get("boucle", follow, "/boucle") // politique du client : 10 redirections au plus
	srv.Close()
	resp, err := follow.Get(srv.URL)
	fmt.Println("serveur arrêté : réponse", resp, "| erreur", err != nil)
}
```

Sortie :

```
panne      503, err == nil, URL finale /panne
absent     404, err == nil, URL finale /zzz
suivie     200, err == nil, URL finale /nouveau
pas suivie 302, err == nil, URL finale /ancien
boucle     erreur pendant "Get" : stopped after 10 redirects
serveur arrêté : réponse <nil> | erreur true
```

### Fermer le corps — et ce qui a changé en Go 1.27

```go
resp, err := client.Do(req)
if err != nil {
	return err
}
defer resp.Body.Close()
```

**Toujours** fermer `resp.Body`, même si on ne le lit pas, même pour une réponse d'erreur. Un corps non
fermé garde la connexion occupée : elle ne retourne jamais dans le pool. Mesuré sur 20 requêtes :

| Traitement du corps | Connexions TCP ouvertes |
|---|---|
| lu entièrement puis fermé | 1 |
| fermé sans être lu (Go 1.27) | 1 |
| ni lu ni fermé | **20** |

Pendant des années, la consigne était de **lire tout le corps** avant de le fermer (`io.Copy(io.Discard,
resp.Body)`), sans quoi la connexion n'était pas réutilisée. Depuis Go 1.27, `Close` **draine le corps
lui-même**, de façon asynchrone, jusqu'à une limite raisonnable : la documentation précise qu'une
lecture complète manuelle n'est plus nécessaire dans la plupart des cas. On rencontrera encore
beaucoup de `io.Copy(io.Discard, …)` dans le code existant ; il reste utile pour un corps qu'on sait
volumineux. Ce qui ne change pas : sans `Close`, rien ne se passe.

Et toujours **borner** la lecture d'un corps distant (`io.LimitReader`) : un service distant défaillant
ou malveillant peut renvoyer des gigaoctets.

Compter les connexions est l'exercice E2. Ici : fermer dans une boucle, et borner la lecture en **détectant** le dépassement — `io.LimitReader` seul tronque sans prévenir.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"strconv"
	"strings"
	"time"
)

const maxBody = 1000

// fetch est une fonction, pas le corps d'une boucle : defer s'exécute donc à CHAQUE appel.
func fetch(c *http.Client, url string) ([]byte, error) {
	resp, err := c.Get(url)
	if err != nil {
		return nil, err // resp est nil : rien à fermer
	}
	defer resp.Body.Close()
	b, err := io.ReadAll(io.LimitReader(resp.Body, maxBody+1)) // un octet de plus que permis
	if err != nil {
		return nil, err
	}
	if len(b) > maxBody {
		return nil, fmt.Errorf("corps de plus de %d octets", maxBody)
	}
	return b, nil
}

func main() {
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		n, _ := strconv.Atoi(r.URL.Query().Get("n"))
		io.WriteString(w, strings.Repeat("x", n))
	}))
	defer srv.Close()
	c := &http.Client{Timeout: 5 * time.Second}

	for _, n := range []int{10, 1000, 1001, 1 << 20} {
		b, err := fetch(c, srv.URL+"/?n="+strconv.Itoa(n))
		fmt.Println(n, "→", len(b), err)
	}

	resp, err := c.Get(srv.URL + "/?n=10")
	if err != nil {
		panic(err)
	}
	resp.Body.Close()
	_, err = io.ReadAll(resp.Body)
	fmt.Println("lire après Close :", err)
}
```

Sortie :

```
10 → 10 <nil>
1000 → 1000 <nil>
1001 → 0 corps de plus de 1000 octets
1048576 → 0 corps de plus de 1000 octets
lire après Close : http: read on closed response body
```

### Réessayer, mais pas n'importe quoi

| Situation | Réessayer ? |
|---|---|
| erreur réseau (connexion refusée, coupée) | oui, si la méthode est **idempotente** |
| 502, 503, 504 | oui |
| 429 Too Many Requests | oui, en respectant `Retry-After` |
| 500 | souvent (c'est peut-être transitoire), avec un plafond |
| 4xx (400, 401, 404, 422…) | **non** : la même requête échouera de la même façon |
| contexte annulé ou expiré | **non** : l'appelant a abandonné |
| `POST` non idempotent | **non**, sauf avec une clé d'idempotence (leçon 4) |

Entre deux tentatives : une attente **exponentielle** (100 ms, 200 ms, 400 ms…) **avec jitter** (une
part aléatoire). Sans jitter, mille clients qui ont échoué en même temps réessaient tous en même temps
et recréent le pic qui a fait tomber le service (la tempête de réessais, N6 L11). L'attente elle-même
doit écouter le contexte. Et le nombre de tentatives est **plafonné** : trois ou quatre, pas plus.

Le niveau 10 (leçon 9) généralisera : budgets de réessais, disjoncteurs.

Le tableau, écrit en code, puis le calendrier des attentes. `rand.New` avec une graine fixe rend la sortie reproductible ; en production, `rand.N` suffit.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"math/rand/v2"
	"net/http"
	"time"
)

func shouldRetry(method string, hasKey bool, status int, err error) bool {
	idempotent := hasKey
	switch method {
	case http.MethodGet, http.MethodHead, http.MethodPut, http.MethodDelete, http.MethodOptions:
		idempotent = true
	}
	switch {
	case !idempotent, errors.Is(err, context.Canceled), errors.Is(err, context.DeadlineExceeded):
		return false
	case err != nil:
		return true // réseau
	}
	return status == http.StatusTooManyRequests || status >= 500 && status != http.StatusNotImplemented
}

// backoff : moitié fixe, moitié aléatoire, doublée à chaque essai, plafonnée.
func backoff(rng *rand.Rand, attempt int, base, ceiling time.Duration) time.Duration {
	d := min(base<<attempt, ceiling)
	return d/2 + time.Duration(rng.Int64N(int64(d/2)))
}

func main() {
	reset := errors.New("connection reset by peer")
	for _, c := range []struct {
		method string
		key    bool
		status int
		err    error
	}{
		{"GET", false, 0, reset}, {"POST", false, 0, reset}, {"POST", true, 0, reset},
		{"GET", false, 503, nil}, {"GET", false, 429, nil}, {"GET", false, 404, nil}, {"GET", false, 501, nil},
		{"GET", false, 0, context.Canceled},
	} {
		fmt.Printf("%-4s clé=%-5t statut=%-3d err=%v → %t\n", c.method, c.key, c.status, c.err, shouldRetry(c.method, c.key, c.status, c.err))
	}
	rng := rand.New(rand.NewPCG(1, 2))
	for attempt := range 6 {
		fmt.Print(backoff(rng, attempt, 100*time.Millisecond, time.Second).Round(time.Millisecond), " ")
	}
	fmt.Println()
}
```

Sortie :

```
GET  clé=false statut=0   err=connection reset by peer → true
POST clé=false statut=0   err=connection reset by peer → false
POST clé=true  statut=0   err=connection reset by peer → true
GET  clé=false statut=503 err=<nil> → true
GET  clé=false statut=429 err=<nil> → true
GET  clé=false statut=404 err=<nil> → false
GET  clé=false statut=501 err=<nil> → false
GET  clé=false statut=0   err=context canceled → false
88ms 162ms 357ms 719ms 617ms 521ms
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : weather/client.go
// Package weather est un client de l'API (fictive) de météo.
package weather

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"math/rand/v2"
	"net/http"
	"net/url"
	"time"
)

// StatusError : une réponse HTTP non 2xx. Le client HTTP de Go NE la considère PAS comme une erreur.
type StatusError struct {
	Code int
	Body string // début du corps, pour le diagnostic
}

func (e *StatusError) Error() string { return fmt.Sprintf("statut %d : %s", e.Code, e.Body) }

type Forecast struct {
	City  string  `json:"city"`
	TempC float64 `json:"temp_c"`
}

type Client struct {
	base    string
	http    *http.Client
	retries int
	sleep   func(context.Context, time.Duration) error // injectable : pas de vraie attente en test
}

func New(base string) *Client {
	return &Client{
		base: base,
		http: &http.Client{
			Timeout: 10 * time.Second, // délai TOTAL d'une tentative : connexion + en-têtes + corps
		},
		retries: 3,
		sleep:   sleepCtx,
	}
}

func sleepCtx(ctx context.Context, d time.Duration) error {
	t := time.NewTimer(d)
	defer t.Stop()
	select {
	case <-t.C:
		return nil
	case <-ctx.Done():
		return ctx.Err()
	}
}

// retryable : erreurs réseau et statuts transitoires seulement. Jamais un 4xx (sauf 429).
// Le dépassement de Client.Timeout satisfait lui aussi errors.Is(err, context.DeadlineExceeded) :
// ce client choisit de ne pas le réessayer, pour ne pas attendre 4 × 10 s un service qui se tait.
func retryable(err error) bool {
	var se *StatusError
	if errors.As(err, &se) {
		return se.Code == http.StatusTooManyRequests || se.Code >= 500
	}
	return err != nil && !errors.Is(err, context.Canceled) && !errors.Is(err, context.DeadlineExceeded)
}

// Forecast est un GET : idempotent, donc on peut réessayer sans risque.
func (c *Client) Forecast(ctx context.Context, city string) (Forecast, error) {
	u := c.base + "/v1/forecast?city=" + url.QueryEscape(city)
	var lastErr error
	for attempt := range c.retries + 1 {
		if attempt > 0 {
			// backoff exponentiel avec jitter : 100 ms, 200 ms, 400 ms… ± aléa (N6 L10 : livelock)
			d := (100 * time.Millisecond << (attempt - 1)) / 2
			d += rand.N(d)
			if err := c.sleep(ctx, d); err != nil {
				return Forecast{}, err
			}
		}
		f, err := c.once(ctx, u)
		if err == nil || ctx.Err() != nil || !retryable(err) {
			return f, err // ctx.Err() : l'appelant n'attend plus, quelle que soit l'erreur
		}
		lastErr = err
	}
	return Forecast{}, fmt.Errorf("prévision pour %q après %d tentatives : %w", city, c.retries+1, lastErr)
}

func (c *Client) once(ctx context.Context, u string) (Forecast, error) {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, u, nil)
	if err != nil {
		return Forecast{}, err
	}
	req.Header.Set("Accept", "application/json")
	resp, err := c.http.Do(req)
	if err != nil {
		return Forecast{}, err // erreur réseau, délai, annulation
	}
	defer resp.Body.Close() // TOUJOURS : sinon la connexion n'est jamais réutilisée

	if resp.StatusCode != http.StatusOK {
		b, _ := io.ReadAll(io.LimitReader(resp.Body, 200))
		return Forecast{}, &StatusError{Code: resp.StatusCode, Body: string(b)}
	}
	var f Forecast
	if err := json.NewDecoder(io.LimitReader(resp.Body, 1<<20)).Decode(&f); err != nil {
		return Forecast{}, fmt.Errorf("réponse illisible : %w", err)
	}
	return f, nil
}
```

```go
// Fichier : weather/client_test.go
package weather

import (
	"context"
	"errors"
	"fmt"
	"net/http"
	"net/http/httptest"
	"sync/atomic"
	"testing"
	"time"
)

// flaky répond `failures` fois avec `code`, puis correctement.
func flaky(failures int32, code int) (*httptest.Server, *atomic.Int32) {
	var calls atomic.Int32
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		n := calls.Add(1)
		if n <= failures {
			http.Error(w, "indisponible", code)
			return
		}
		fmt.Fprintf(w, `{"city":%q,"temp_c":21.5}`, r.URL.Query().Get("city"))
	}))
	return srv, &calls
}

func newTestClient(base string) (*Client, *[]time.Duration) {
	c := New(base)
	var waits []time.Duration
	c.sleep = func(ctx context.Context, d time.Duration) error { waits = append(waits, d); return ctx.Err() }
	return c, &waits
}

func TestForecastRetries(t *testing.T) {
	tests := []struct {
		name      string
		failures  int32
		code      int
		wantCalls int32
		wantErr   bool
	}{
		{"succès direct", 0, 0, 1, false},
		{"deux 503 puis succès", 2, 503, 3, false},
		{"toujours 503", 10, 503, 4, true},
		{"404 : pas de réessai", 10, 404, 1, true},
		{"429 : réessai", 1, 429, 2, false},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			srv, calls := flaky(tt.failures, tt.code)
			defer srv.Close()
			c, waits := newTestClient(srv.URL)
			f, err := c.Forecast(t.Context(), "Saint-Étienne")
			if (err != nil) != tt.wantErr || calls.Load() != tt.wantCalls {
				t.Fatalf("err = %v, appels = %d ; attendu erreur=%v, %d appels", err, calls.Load(), tt.wantErr, tt.wantCalls)
			}
			if !tt.wantErr && f.City != "Saint-Étienne" {
				t.Errorf("ville = %q (encodage de l'URL ?)", f.City)
			}
			for i, d := range *waits { // chaque attente est dans [base/2, base)
				base := 100 * time.Millisecond << i
				if d < base/2 || d >= base {
					t.Errorf("attente %d = %v hors de [%v, %v)", i, d, base/2, base)
				}
			}
			var se *StatusError
			if tt.wantErr && !errors.As(err, &se) {
				t.Errorf("erreur %v : StatusError attendue", err)
			}
		})
	}
}

func TestForecastCanceled(t *testing.T) {
	srv, calls := flaky(10, 503)
	defer srv.Close()
	ctx, cancel := context.WithCancel(t.Context())
	c, _ := newTestClient(srv.URL)
	c.sleep = func(context.Context, time.Duration) error { cancel(); return context.Canceled }
	if _, err := c.Forecast(ctx, "Lyon"); !errors.Is(err, context.Canceled) || calls.Load() != 1 {
		t.Errorf("err = %v, appels = %d", err, calls.Load())
	}
}
```

`go test -race ./weather` passe : six scénarios, sans aucune vraie attente — la fonction d'attente est
injectée (N5 L3) et le test vérifie que chaque délai tombe dans l'intervalle attendu.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `&http.Client{Timeout: 10 * time.Second}` | Un délai total par tentative ; jamais `DefaultClient`. |
| Un seul `http.Client` dans `Client` | Créé une fois, réutilisé : son pool de connexions sert à tous les appels. |
| `url.QueryEscape(city)` | « Saint-Étienne » arrive intact côté serveur — le test le vérifie. |
| `NewRequestWithContext` | L'annulation de l'appelant interrompt l'appel en cours. |
| `defer resp.Body.Close()` juste après l'erreur | Sur tous les chemins, y compris les statuts d'erreur. |
| `StatusError` | Le statut devient une erreur typée ; l'appelant peut tester `se.Code`. |
| `io.LimitReader` sur le corps | Jamais plus de 1 Mio lu depuis un service distant. |
| `retryable` | Réseau, 429 et 5xx oui ; 4xx et annulation non. |
| Attente `[d/2, d)` doublée à chaque fois | *Backoff* exponentiel avec *jitter* ; vérifié par le test. |
| `sleep` injecté | Le test des réessais dure 10 ms au lieu de plusieurs secondes. |
| `TestForecastCanceled` | Une annulation pendant l'attente arrête tout : un seul appel, `context.Canceled`. |

## Erreurs fréquentes

1. **`http.Get` / `http.DefaultClient`** sans délai.
2. **Un `http.Transport` créé par requête** (souvent avec son `Client`) : plus de pool de connexions.
3. **Corps non fermé** : connexions perdues, puis épuisement des sockets.
4. **`err == nil` ⇒ succès** : un 500 passe pour une réponse valide.
5. **Lire un corps distant sans limite.**
6. **Réessayer un 4xx**, ou un `POST` sans clé d'idempotence.
7. **Réessayer sans attente, ou sans jitter**, ou sans plafond.
8. **URL construite par concaténation** sans encodage.

Erreur 7 : mille clients échouent à la même milliseconde. Combien reviennent ensemble ?

#### Programme complet

```go
package main

import (
	"fmt"
	"math/rand/v2"
	"slices"
)

func main() {
	const clients, delay = 1000, 200 // millisecondes
	rng := rand.New(rand.NewPCG(1, 2))
	peak := func(wait func() int) int {
		perMs := make([]int, delay+1)
		for range clients {
			perMs[wait()]++
		}
		return slices.Max(perMs)
	}
	fmt.Println("sans jitter, pic par milliseconde :", peak(func() int { return delay }))
	fmt.Println("moitié fixe, moitié aléatoire     :", peak(func() int { return delay/2 + rng.IntN(delay/2) }))
	fmt.Println("entièrement aléatoire             :", peak(func() int { return rng.IntN(delay) }))
}
```

Sortie :

```
sans jitter, pic par milliseconde : 1000
moitié fixe, moitié aléatoire     : 18
entièrement aléatoire             : 12
```

## Bonnes pratiques Go

- Un `http.Client` par dépendance distante, avec `Timeout`, créé une fois.
- `NewRequestWithContext` toujours ; contexte propagé depuis l'appelant.
- `defer resp.Body.Close()` immédiatement après la vérification de l'erreur.
- Statuts non 2xx → erreur typée.
- Lectures bornées ; décodage strict.
- Réessais : idempotents seulement, transitoires seulement, *backoff* + *jitter* + plafond + contexte.
- Tests avec `httptest.NewServer` simulant les pannes.

#### Programme complet

```go
// Fichier : rates.go
// Package rates est le client d'un service (fictif) de taux de change.
package rates

import (
	"context"
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"net/url"
	"time"
)

type Client struct {
	base string
	http *http.Client // un seul, partagé par tous les appels
}

func New(base string) *Client {
	return &Client{base: base, http: &http.Client{Timeout: 5 * time.Second}}
}

func (c *Client) Rate(ctx context.Context, currency string) (float64, error) {
	u := c.base + "/rate?" + url.Values{"currency": {currency}}.Encode()
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, u, nil)
	if err != nil {
		return 0, err
	}
	resp, err := c.http.Do(req)
	if err != nil {
		return 0, fmt.Errorf("taux %s : %w", currency, err)
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return 0, fmt.Errorf("taux %s : %s", currency, resp.Status)
	}
	var out struct {
		Rate *float64 `json:"rate"`
	}
	if err := json.NewDecoder(io.LimitReader(resp.Body, 1<<16)).Decode(&out); err != nil {
		return 0, fmt.Errorf("taux %s : réponse illisible : %w", currency, err)
	}
	if out.Rate == nil { // {} se décode sans erreur : 0 serait pris pour un vrai taux
		return 0, fmt.Errorf("taux %s : champ rate absent", currency)
	}
	return *out.Rate, nil
}
```

```go
// Fichier : rates_test.go
package rates

import (
	"context"
	"errors"
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
	"time"
)

func TestRate(t *testing.T) {
	for _, tt := range []struct {
		name, body string
		status     int
		wantErr    string // "" : succès
	}{
		{"ok", `{"rate":655.957}`, 200, ""},
		{"panne", `oups`, 503, "503 Service Unavailable"},
		{"HTML au lieu de JSON", `<html>`, 200, "illisible"},
		{"champ absent", `{}`, 200, "absent"},
	} {
		t.Run(tt.name, func(t *testing.T) {
			srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, _ *http.Request) {
				w.WriteHeader(tt.status)
				io.WriteString(w, tt.body)
			}))
			defer srv.Close()
			got, err := New(srv.URL).Rate(t.Context(), "XOF")
			switch {
			case tt.wantErr == "" && (err != nil || got != 655.957):
				t.Errorf("= %v, %v", got, err)
			case tt.wantErr != "" && (err == nil || !strings.Contains(err.Error(), tt.wantErr)):
				t.Errorf("err = %v, attendu …%s…", err, tt.wantErr)
			}
		})
	}
}

func TestRateDeadline(t *testing.T) {
	srv := httptest.NewServer(http.HandlerFunc(func(_ http.ResponseWriter, r *http.Request) { <-r.Context().Done() }))
	defer srv.Close()
	ctx, cancel := context.WithTimeout(t.Context(), 20*time.Millisecond)
	defer cancel()
	if _, err := New(srv.URL).Rate(ctx, "XOF"); !errors.Is(err, context.DeadlineExceeded) {
		t.Errorf("err = %v", err)
	}
}
```

Sortie :

```
$ go test -race -v .
=== RUN   TestRate
=== RUN   TestRate/ok
=== RUN   TestRate/panne
=== RUN   TestRate/HTML_au_lieu_de_JSON
=== RUN   TestRate/champ_absent
--- PASS: TestRate (0.01s)
    --- PASS: TestRate/ok (0.01s)
    --- PASS: TestRate/panne (0.00s)
    --- PASS: TestRate/HTML_au_lieu_de_JSON (0.00s)
    --- PASS: TestRate/champ_absent (0.00s)
=== RUN   TestRateDeadline
--- PASS: TestRateDeadline (0.02s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- `http.DefaultClient` n'a aucun délai : ne pas l'utiliser.
- Réutiliser le client (pool de connexions du `Transport`).
- `client.Do` ne rend jamais d'erreur à cause du statut ; **tester le statut**.
- **Toujours `Close`** le corps ; depuis Go 1.27, `Close` draine lui-même, la lecture complète manuelle n'est plus nécessaire en général.
- Réessayer ce qui est idempotent et transitoire, avec *backoff* exponentiel, *jitter* et plafond.

---

➡️ [Exercices](exercices.md)
