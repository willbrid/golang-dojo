# Leçon 3 — Middleware

> Journaliser chaque requête, attribuer un identifiant, récupérer les paniques, vérifier
> l'authentification, mesurer la latence : ces besoins concernent **toutes** les routes. Les écrire
> dans chaque handler serait absurde. Un **middleware** est un handler qui en enveloppe un autre —
> c'est le décorateur de la leçon 5 du niveau 2, appliqué à `http.Handler`. En Go, il n'y a ni
> framework ni annotation : une fonction `Handler → Handler` suffit.

## Objectifs

1. Écrire un middleware et composer plusieurs middlewares dans le bon ordre.
2. Capturer le statut et la taille d'une réponse sans casser `http.ResponseController`.
3. Propager une donnée de requête (identifiant) par le contexte.
4. Transformer une panique en réponse 500 propre.

## Explication

### La forme

```go
func Logging(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		next.ServeHTTP(w, r)                           // appeler le handler enveloppé
		log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
	})
}
```

Un middleware reçoit le handler **suivant** et rend un nouveau handler. Il peut agir **avant** l'appel
(lire, refuser, enrichir la requête), **après** (mesurer, journaliser), ou **ne pas appeler** `next`
(refuser une requête non authentifiée, leçon 8). Il ne connaît rien des routes.

Un middleware **configurable** est une fonction qui **rend** un middleware :

```go
func Logging(out io.Writer) func(http.Handler) http.Handler { … }
```

C'est la même idée que les options fonctionnelles (N1 L11) : la configuration est capturée par la
closure.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"os"
	"strings"
)

type middleware = func(http.Handler) http.Handler

// around agit avant et après ; la configuration (out, tag) est capturée par la closure.
func around(out io.Writer, tag string) middleware {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			fmt.Fprintln(out, tag, "avant", r.URL.Path)
			next.ServeHTTP(w, r)
			fmt.Fprintln(out, tag, "après")
		})
	}
}

// onlyLocal n'appelle pas toujours next : il peut répondre à sa place.
func onlyLocal(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if !strings.HasPrefix(r.URL.Path, "/public/") {
			http.Error(w, "chemin privé", http.StatusForbidden)
			return
		}
		next.ServeHTTP(w, r)
	})
}

func main() {
	app := http.HandlerFunc(func(w http.ResponseWriter, _ *http.Request) {
		fmt.Println("   handler")
		fmt.Fprint(w, "contenu")
	})
	h := around(os.Stdout, "[a]")(onlyLocal(app))
	for _, path := range []string{"/public/x", "/prive"} {
		rec := httptest.NewRecorder()
		h.ServeHTTP(rec, httptest.NewRequest("GET", path, nil))
		fmt.Printf("→ %d %q\n", rec.Code, rec.Body)
	}
}
```

Sortie :

```
[a] avant /public/x
   handler
[a] après
→ 200 "contenu"
[a] avant /prive
[a] après
→ 403 "chemin privé\n"
```

### Composer, et l'ordre

```go
h := A(B(C(mux)))
```

La requête traverse A, puis B, puis C, puis le routeur ; la réponse remonte C, B, A. A est le **plus
extérieur**. Une fonction `Chain(h, A, B, C)` rend cette composition lisible dans l'ordre de traversée.

L'ordre a des conséquences précises :

| Si… | alors… |
|---|---|
| `Recover` est **à l'intérieur** de `Logging` | la panique devient un 500 **avant** que `Logging` mesure : le journal affiche 500 |
| `Recover` est **à l'extérieur** de `Logging` | `Logging` est interrompu par la panique et ne journalise rien |
| `RequestID` est **à l'extérieur** de `Logging` | le journal contient l'identifiant |
| l'authentification est **avant** la journalisation | les requêtes refusées ne sont pas journalisées — voulu ? |

Règle habituelle, de l'extérieur vers l'intérieur : identifiant → journalisation/métriques → récupération
→ délais et limites → authentification → routeur.

#### Programme complet

```go
package main

import (
	"fmt"
	"net/http"
	"net/http/httptest"
	"slices"
	"strings"
)

func trace(log *[]string, name string) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			*log = append(*log, name+"↓")
			next.ServeHTTP(w, r)
			*log = append(*log, name+"↑")
		})
	}
}

// chain(h, A, B, C) = A(B(C(h))) : on applique donc le dernier d'abord.
func chain(h http.Handler, mws ...func(http.Handler) http.Handler) http.Handler {
	for _, mw := range slices.Backward(mws) {
		h = mw(h)
	}
	return h
}

func main() {
	var log []string
	a, b, c := trace(&log, "A"), trace(&log, "B"), trace(&log, "C")
	h := http.HandlerFunc(func(http.ResponseWriter, *http.Request) { log = append(log, "handler") })

	run := func(h http.Handler) string {
		log = nil
		h.ServeHTTP(httptest.NewRecorder(), httptest.NewRequest("GET", "/", nil))
		return strings.Join(log, " ")
	}
	fmt.Println(run(a(b(c(h)))))
	fmt.Println(run(chain(h, a, b, c)) == run(a(b(c(h)))))
	fmt.Println(run(chain(h, c, a)))

	// Un middleware pour une partie des routes seulement : on enveloppe la route, pas le routeur.
	mux := http.NewServeMux()
	mux.Handle("/admin", chain(h, b))
	mux.Handle("/", h)
	get := func(p string) string {
		log = nil
		chain(mux, a).ServeHTTP(httptest.NewRecorder(), httptest.NewRequest("GET", p, nil))
		return strings.Join(log, " ")
	}
	fmt.Println("/admin :", get("/admin"), "| / :", get("/"))
}
```

Sortie :

```
A↓ B↓ C↓ handler C↑ B↑ A↑
true
C↓ A↓ handler A↑ C↑
/admin : A↓ B↓ handler B↑ A↑ | / : A↓ handler A↑
```

### Capturer le statut

`http.ResponseWriter` n'a aucune méthode pour **lire** le statut écrit. Pour le journaliser, on
**enveloppe** le `ResponseWriter` dans un type qui intercepte `WriteHeader` et `Write` (en embarquant
l'original, N2 L5) :

```go
type statusRecorder struct {
	http.ResponseWriter
	status int
}

func (s *statusRecorder) WriteHeader(code int) { s.status = code; s.ResponseWriter.WriteHeader(code) }
```

Deux pièges :

- un handler qui écrit sans appeler `WriteHeader` envoie un **200 implicite** : il faut l'intercepter
  dans `Write` aussi ;
- l'enveloppe **masque** les interfaces optionnelles du `ResponseWriter` d'origine (`http.Flusher`,
  `http.Hijacker`…) — le problème du décorateur vu en N4 L5 (défi). Depuis Go 1.20, il suffit d'ajouter
  une méthode **`Unwrap() http.ResponseWriter`** : `http.ResponseController` (leçon 2) sait alors
  descendre jusqu'au vrai `ResponseWriter`.

#### Programme complet

```go
package main

import (
	"fmt"
	"net/http"
	"net/http/httptest"
)

type recorder struct {
	http.ResponseWriter // Header() vient d'ici (N2 L5)
	status, bytes       int
}

func (r *recorder) WriteHeader(code int) {
	if r.status == 0 { // seul le premier compte
		r.status = code
	}
	r.ResponseWriter.WriteHeader(code)
}

func (r *recorder) Write(p []byte) (int, error) {
	if r.status == 0 {
		r.status = http.StatusOK
	}
	n, err := r.ResponseWriter.Write(p)
	r.bytes += n
	return n, err
}

// Status : un handler qui n'écrit rien du tout répond 200 lui aussi.
func (r *recorder) Status() int { return max(r.status, http.StatusOK) }

func (r *recorder) Unwrap() http.ResponseWriter { return r.ResponseWriter }

func main() {
	handlers := []struct {
		name string
		f    http.HandlerFunc
	}{
		{"explicite", func(w http.ResponseWriter, _ *http.Request) { http.Error(w, "non", http.StatusTeapot) }},
		{"implicite", func(w http.ResponseWriter, _ *http.Request) { fmt.Fprint(w, "salut") }},
		{"muet", func(http.ResponseWriter, *http.Request) {}},
	}
	for _, h := range handlers {
		rec := &recorder{ResponseWriter: httptest.NewRecorder()}
		h.f(rec, httptest.NewRequest("GET", "/", nil))
		fmt.Printf("%-9s statut %d, %d octets, Flush : %v\n",
			h.name, rec.Status(), rec.bytes, http.NewResponseController(rec).Flush()) // passe par Unwrap
	}
}
```

Sortie :

```
explicite statut 418, 4 octets, Flush : <nil>
implicite statut 200, 5 octets, Flush : <nil>
muet      statut 200, 0 octets, Flush : <nil>
```

### Transmettre une donnée : le contexte

Un middleware ne peut pas ajouter de paramètre au handler. Il transmet ce qu'il sait (identifiant de
requête, utilisateur authentifié) par le **contexte** de la requête, avec une clé de type non exporté
et des accesseurs typés (N6 L8) :

```go
next.ServeHTTP(w, r.WithContext(context.WithValue(r.Context(), requestIDKey{}, id)))
```

`r.WithContext` rend une **copie** superficielle de la requête avec le nouveau contexte. C'est un des
rares usages **légitimes** des valeurs de contexte : une donnée de requête qui traverse toutes les
couches.

#### Programme complet

```go
package main

import (
	"context"
	"fmt"
	"net/http"
	"net/http/httptest"
)

type langKey struct{}

// Lang rend la langue choisie par le middleware, ou "fr".
func Lang(ctx context.Context) string {
	if l, ok := ctx.Value(langKey{}).(string); ok {
		return l
	}
	return "fr"
}

func withLang(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		lang := r.URL.Query().Get("lang")
		if lang != "en" && lang != "fr" { // entrée client : liste blanche
			next.ServeHTTP(w, r)
			return
		}
		r2 := r.WithContext(context.WithValue(r.Context(), langKey{}, lang))
		next.ServeHTTP(w, r2)
		fmt.Println("  r inchangée :", Lang(r.Context()), "| copie :", Lang(r2.Context()), "| même URL :", r.URL == r2.URL)
	})
}

func main() {
	hello := map[string]string{"fr": "bonjour", "en": "hello"}
	h := withLang(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprint(w, hello[Lang(r.Context())])
	}))
	for _, target := range []string{"/?lang=en", "/", "/?lang=zz"} {
		rec := httptest.NewRecorder()
		h.ServeHTTP(rec, httptest.NewRequest("GET", target, nil))
		fmt.Println(target, "→", rec.Body)
	}
}
```

Sortie :

```
  r inchangée : fr | copie : en | même URL : true
/?lang=en → hello
/ → bonjour
/?lang=zz → bonjour
```

### Récupérer une panique

Le serveur `net/http` récupère déjà les paniques (leçon 1, E4)… mais en **coupant la connexion** sans
réponse. Un middleware de récupération répond un vrai **500**, journalise la pile avec l'identifiant de
requête, et alimente une métrique. Si le handler avait déjà commencé à écrire, il est trop tard pour le
statut (leçon 2) : le client garde le statut parti, et seul le journal dit la vérité. Une exception : `http.ErrAbortHandler`, une panique **volontaire**
qui signifie « abandonner cette réponse » ; on la relance telle quelle.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"log"
	"net/http"
	"net/http/httptest"
	"runtime/debug"
	"strings"
)

func recoverer(report func(v any, stack string)) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			defer func() {
				v := recover()
				if v == nil {
					return
				}
				if v == http.ErrAbortHandler {
					panic(v) // abandon volontaire : le serveur coupe la connexion, sans journal
				}
				report(v, string(debug.Stack()))
				http.Error(w, "erreur interne", http.StatusInternalServerError)
			}()
			next.ServeHTTP(w, r)
		})
	}
}

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("/bug", func(http.ResponseWriter, *http.Request) { panic("indice hors bornes") })
	mux.HandleFunc("/tard", func(w http.ResponseWriter, _ *http.Request) {
		fmt.Fprint(w, "début… ")
		panic("trop tard")
	})
	mux.HandleFunc("/abandon", func(http.ResponseWriter, *http.Request) { panic(http.ErrAbortHandler) })

	h := recoverer(func(v any, stack string) {
		fmt.Printf("  journal : %v (pile : %t)\n", v, strings.Contains(stack, "main.main.func"))
	})(mux)
	srv := httptest.NewUnstartedServer(h)
	srv.Config.ErrorLog = log.New(io.Discard, "", 0)
	srv.Start()
	defer srv.Close()

	for _, path := range []string{"/bug", "/tard", "/abandon"} {
		resp, err := http.Get(srv.URL + path)
		if err != nil {
			fmt.Println(path, "→ connexion coupée")
			continue
		}
		body, _ := io.ReadAll(resp.Body)
		resp.Body.Close()
		fmt.Printf("%s → %d %q\n", path, resp.StatusCode, body)
	}
}
```

Sortie :

```
  journal : indice hors bornes (pile : true)
/bug → 500 "erreur interne\n"
  journal : trop tard (pile : true)
/tard → 200 "début… erreur interne\n"
/abandon → connexion coupée
```

### Bibliothèques

L'écosystème offre des middlewares prêts à l'emploi (compression, CORS, limites de débit, traçage avec
OpenTelemetry, niveau 12). Tous ont la même forme `func(http.Handler) http.Handler` et se composent avec
les vôtres. Écrire les trois de cette leçon soi-même permet de comprendre — et de déboguer — ceux qu'on
importera.

La forme commune suffit pour composer du code qui ne se connaît pas. La bibliothèque standard fournit elle-même un tel middleware : la méthode `Handler` d'`http.CrossOriginProtection` (Go 1.25) refuse les requêtes de modification envoyées par un navigateur depuis un autre site. On la range dans la chaîne à côté des siens.

#### Programme complet

```go
package main

import (
	"fmt"
	"net/http"
	"net/http/httptest"
)

type Middleware func(http.Handler) http.Handler

func chain(h http.Handler, ms ...Middleware) http.Handler {
	for i := len(ms) - 1; i >= 0; i-- {
		h = ms[i](h) // le premier de la liste est le plus à l'extérieur
	}
	return h
}

// version : un middleware écrit ici.
func version(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("X-Version", "1")
		next.ServeHTTP(w, r)
	})
}

func main() {
	app := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { fmt.Fprint(w, "enregistré") })
	h := chain(app, version, http.NewCrossOriginProtection().Handler) // l'un est à nous, l'autre non

	for _, site := range []string{"same-origin", "cross-site"} {
		r := httptest.NewRequest("POST", "/", nil)
		r.Header.Set("Sec-Fetch-Site", site) // posé par le navigateur
		rec := httptest.NewRecorder()
		h.ServeHTTP(rec, r)
		fmt.Println(site, "→", rec.Code, "; X-Version :", rec.Header().Get("X-Version"))
	}
}
```

Sortie :

```
same-origin → 200 ; X-Version : 1
cross-site → 403 ; X-Version : 1
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : mw/mw.go
// Package mw rassemble des middlewares HTTP : des fonctions Handler → Handler.
package mw

import (
	"context"
	"crypto/rand"
	"fmt"
	"io"
	"net/http"
	"runtime/debug"
	"time"
)

// Middleware enveloppe un handler pour lui ajouter un comportement.
type Middleware func(http.Handler) http.Handler

// Chain applique les middlewares dans l'ordre de lecture : Chain(h, A, B) = A(B(h)).
// A est donc le plus EXTÉRIEUR : il voit la requête en premier et la réponse en dernier.
func Chain(h http.Handler, mws ...Middleware) http.Handler {
	for i := len(mws) - 1; i >= 0; i-- {
		h = mws[i](h)
	}
	return h
}

// ---- Identifiant de requête, propagé par le contexte (N6 L8). ----

type requestIDKey struct{}

func RequestID(ctx context.Context) string {
	id, _ := ctx.Value(requestIDKey{}).(string)
	return id
}

// WithRequestID réutilise l'en-tête X-Request-ID s'il est fourni (par un proxy), sinon en crée un.
func WithRequestID(newID func() string) Middleware {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			id := r.Header.Get("X-Request-ID")
			if id == "" || len(id) > 64 {
				id = newID()
			}
			w.Header().Set("X-Request-ID", id)
			next.ServeHTTP(w, r.WithContext(context.WithValue(r.Context(), requestIDKey{}, id)))
		})
	}
}

// RandomID : au moins 128 bits d'aléa cryptographique (N4 L3).
func RandomID() string { return rand.Text() }

// ---- Journalisation : il faut CAPTURER le statut, que http.ResponseWriter ne rend pas. ----

type statusRecorder struct {
	http.ResponseWriter
	status int
	bytes  int
}

func (s *statusRecorder) WriteHeader(code int) {
	if s.status == 0 {
		s.status = code
	}
	s.ResponseWriter.WriteHeader(code)
}

func (s *statusRecorder) Write(p []byte) (int, error) {
	if s.status == 0 {
		s.status = http.StatusOK // un Write sans WriteHeader vaut 200 (leçon 2)
	}
	n, err := s.ResponseWriter.Write(p)
	s.bytes += n
	return n, err
}

// Unwrap permet à http.ResponseController (Flush, délais) de traverser l'enveloppe.
func (s *statusRecorder) Unwrap() http.ResponseWriter { return s.ResponseWriter }

func Logging(out io.Writer, now func() time.Time) Middleware {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			start := now()
			rec := &statusRecorder{ResponseWriter: w}
			next.ServeHTTP(rec, r)
			fmt.Fprintf(out, "%s %s %s %d %dB %v\n",
				RequestID(r.Context()), r.Method, r.URL.Path, rec.status, rec.bytes, now().Sub(start))
		})
	}
}

// ---- Récupération : une panique devient un 500 propre, avec la pile journalisée (N6 L12). ----

func Recover(out io.Writer) Middleware {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			defer func() {
				if v := recover(); v != nil {
					if v == http.ErrAbortHandler { // signal volontaire d'abandon : à relancer tel quel
						panic(v)
					}
					fmt.Fprintf(out, "%s panique : %v\n%s", RequestID(r.Context()), v, debug.Stack())
					http.Error(w, "erreur interne", http.StatusInternalServerError)
				}
			}()
			next.ServeHTTP(w, r)
		})
	}
}
```

```go
// Fichier : mw/mw_test.go
package mw

import (
	"bytes"
	"fmt"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
	"time"
)

func TestChain(t *testing.T) {
	var logs, panics bytes.Buffer
	clock := time.Date(2026, 11, 1, 10, 0, 0, 0, time.UTC)
	now := func() time.Time { clock = clock.Add(5 * time.Millisecond); return clock } // chaque lecture avance de 5 ms

	mux := http.NewServeMux()
	mux.HandleFunc("GET /hello", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "bonjour (%s)", RequestID(r.Context()))
	})
	mux.HandleFunc("GET /boom", func(w http.ResponseWriter, r *http.Request) {
		var m map[string]int
		m["x"]++ // panique
	})

	h := Chain(mux,
		WithRequestID(func() string { return "req-1" }),
		Logging(&logs, now),
		Recover(&panics),
	)

	for _, tc := range []struct {
		path, reqID, wantBody string
		wantStatus            int
	}{
		{"/hello", "", "bonjour (req-1)", 200},
		{"/hello", "proxy-42", "bonjour (proxy-42)", 200},
		{"/boom", "", "erreur interne\n", 500},
		{"/absent", "", "404 page not found\n", 404},
	} {
		req := httptest.NewRequest("GET", tc.path, nil)
		if tc.reqID != "" {
			req.Header.Set("X-Request-ID", tc.reqID)
		}
		rec := httptest.NewRecorder()
		h.ServeHTTP(rec, req)
		if rec.Code != tc.wantStatus || rec.Body.String() != tc.wantBody {
			t.Errorf("%s = %d %q, attendu %d %q", tc.path, rec.Code, rec.Body.String(), tc.wantStatus, tc.wantBody)
		}
	}

	want := "req-1 GET /hello 200 15B 5ms\n" +
		"proxy-42 GET /hello 200 18B 5ms\n" +
		"req-1 GET /boom 500 15B 5ms\n" +
		"req-1 GET /absent 404 19B 5ms\n"
	if logs.String() != want {
		t.Errorf("journal :\n%s\nattendu :\n%s", logs.String(), want)
	}
	if !strings.Contains(panics.String(), "assignment to entry in nil map") {
		t.Errorf("la panique n'a pas été journalisée : %q", panics.String())
	}
}
```

`go test -race ./mw` passe : le journal contient exactement

```
req-1 GET /hello 200 15B 5ms
proxy-42 GET /hello 200 18B 5ms
req-1 GET /boom 500 15B 5ms
req-1 GET /absent 404 19B 5ms
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `type Middleware func(http.Handler) http.Handler` | Un type fonction nommé (N1 L11) : les signatures restent lisibles. |
| `Chain` qui parcourt à l'envers | Pour que `Chain(h, A, B, C)` donne `A(B(C(h)))` : on lit les middlewares dans l'ordre de traversée. |
| `WithRequestID(newID)` | Le générateur est **injecté** : le test obtient `req-1` de façon déterministe ; en production, `RandomID` (`crypto/rand`). |
| Réutiliser `X-Request-ID` reçu (≤ 64 caractères) | Un proxy ou un service appelant peut fournir l'identifiant : la même requête garde le même identifiant à travers plusieurs services. La longueur est bornée : c'est une entrée client. |
| `statusRecorder` avec `Write` et `WriteHeader` | Capture le 200 implicite **et** les statuts explicites. |
| `Unwrap()` | Sans elle, un handler qui streame (leçon 2) perdrait la capacité de `Flush` derrière ce middleware. |
| Horloge injectée dans `Logging` | Le journal du test est **exact** (5 ms), pas « à peu près ». |
| `Recover` à l'intérieur de `Logging` | La panique de `/boom` est journalisée comme un 500, avec l'identifiant. |
| `http.ErrAbortHandler` relancé | On ne transforme pas un abandon volontaire en 500. |
| `/absent` → 404 journalisé | Les middlewares voient **toutes** les requêtes, y compris celles que le routeur rejette. |

## Erreurs fréquentes

1. **Mauvais ordre** : `Recover` à l'extérieur de `Logging`, identifiant ajouté après le journal.
2. **Oublier le 200 implicite** dans le `statusRecorder` : statut journalisé à 0.
3. **Pas d'`Unwrap`** : `Flush` et les délais par requête cessent de fonctionner.
4. **Données passées par variables globales** au lieu du contexte.
5. **Clé de contexte de type `string`** (collisions, N6 L8).
6. **Faire confiance à un `X-Request-ID` client** sans en borner la longueur.
7. **Récupérer les paniques sans journaliser la pile.**
8. **Un middleware qui lit le corps** (`io.ReadAll(r.Body)`) sans le remettre : le handler reçoit un corps vide.

Erreur 8 : le corps consommé par un middleware, puis remis en place.

#### Programme complet

```go
package main

import (
	"bytes"
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
)

func audit(restore bool) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			b, err := io.ReadAll(http.MaxBytesReader(w, r.Body, 1<<10)) // borné : on le garde en mémoire
			if err != nil {
				http.Error(w, "corps trop gros", http.StatusRequestEntityTooLarge)
				return
			}
			fmt.Println("audit :", len(b), "octets")
			if restore {
				r.Body = io.NopCloser(bytes.NewReader(b))
			}
			next.ServeHTTP(w, r)
		})
	}
}

func main() {
	echo := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { io.Copy(w, r.Body) })
	for _, restore := range []bool{false, true} {
		rec := httptest.NewRecorder()
		audit(restore)(echo).ServeHTTP(rec, httptest.NewRequest("POST", "/", strings.NewReader("bonjour")))
		fmt.Printf("restauré %t → le handler a lu %q\n", restore, rec.Body)
	}
}
```

Sortie :

```
audit : 7 octets
restauré false → le handler a lu ""
audit : 7 octets
restauré true → le handler a lu "bonjour"
```

## Bonnes pratiques Go

- `func(http.Handler) http.Handler` ; configuration par closure.
- Une fonction `Chain` et un ordre documenté.
- Enveloppes de `ResponseWriter` avec `Unwrap`.
- Contexte pour les données de requête, avec accesseurs typés.
- Dépendances (horloge, sortie, générateur) injectées : chaque middleware se teste seul.

Un middleware testé seul, avec une horloge injectée.

#### Programme complet

```go
// Fichier : slow.go
package slow

import (
	"net/http"
	"time"
)

// Warn appelle report pour toute requête qui dure plus de limit.
func Warn(limit time.Duration, now func() time.Time, report func(path string, d time.Duration)) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			start := now()
			defer func() { // defer : mesuré même si next panique
				if d := now().Sub(start); d > limit {
					report(r.URL.Path, d)
				}
			}()
			next.ServeHTTP(w, r)
		})
	}
}
```

```go
// Fichier : slow_test.go
package slow

import (
	"fmt"
	"net/http"
	"net/http/httptest"
	"slices"
	"testing"
	"time"
)

func TestWarn(t *testing.T) {
	clock := time.Date(2026, 1, 1, 0, 0, 0, 0, time.UTC)
	var reports []string
	mw := Warn(time.Second, func() time.Time { return clock },
		func(p string, d time.Duration) { reports = append(reports, fmt.Sprint(p, " ", d)) })

	// Le handler « dure » ce que dit la requête, en avançant l'horloge : aucune vraie attente.
	h := mw(http.HandlerFunc(func(_ http.ResponseWriter, r *http.Request) {
		d, _ := time.ParseDuration(r.URL.Query().Get("d"))
		clock = clock.Add(d)
	}))
	for _, target := range []string{"/rapide?d=10ms", "/limite?d=1s", "/lente?d=3s"} {
		h.ServeHTTP(httptest.NewRecorder(), httptest.NewRequest("GET", target, nil))
	}
	if want := []string{"/lente 3s"}; !slices.Equal(reports, want) {
		t.Errorf("signalements = %q, attendu %q", reports, want)
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestWarn
--- PASS: TestWarn (0.00s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- Middleware = `Handler → Handler` ; agit avant, après, ou à la place de `next`.
- `A(B(C(h)))` : A voit la requête en premier et la réponse en dernier ; l'ordre change le comportement.
- Pour lire le statut, envelopper le `ResponseWriter` (et intercepter le 200 implicite) ; ajouter `Unwrap`.
- Données de requête par `r.WithContext(context.WithValue(…))`.
- Récupération : 500 + pile journalisée ; relancer `http.ErrAbortHandler`.

---

➡️ [Exercices](exercices.md)
