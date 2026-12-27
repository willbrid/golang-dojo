# Leçon 1 — `net/http` : le serveur

> Beaucoup de langages ont besoin d'un framework pour servir du HTTP. En Go, la bibliothèque
> standard suffit pour des services de production : le serveur de `net/http` est concurrent, gère
> HTTP/1.1 et HTTP/2, et depuis Go 1.22 son routeur comprend les méthodes et les paramètres de chemin.
> Toute l'architecture repose sur **une** interface d'**une** méthode — c'est la plus belle
> illustration de la leçon sur les petites interfaces (N2 L4).

## Objectifs

1. Comprendre `http.Handler`, `http.HandlerFunc` et `http.ServeMux`.
2. Router avec les motifs Go 1.22+ : méthode, jokers `{id}`, `{chemin...}`, priorité.
3. Démarrer un serveur, et savoir que chaque requête est servie dans sa propre goroutine.
4. Tester des handlers avec `net/http/httptest`, sans ouvrir de port.

## Explication

### Une interface

```go
type Handler interface {
	ServeHTTP(w http.ResponseWriter, r *http.Request)
}
```

Tout ce qui sait répondre à une requête est un `Handler` : un routeur, un fichier statique, un
middleware (leçon 3), votre propre type. `r` décrit la requête (méthode, URL, en-têtes, corps) ; `w`
est l'endroit où l'on écrit la réponse — c'est un `io.Writer` (N4 L5), avec en plus les en-têtes et
le statut.

Écrire un type pour chaque route serait lourd. `http.HandlerFunc` adapte une **fonction** :

```go
type HandlerFunc func(http.ResponseWriter, *http.Request)

func (f HandlerFunc) ServeHTTP(w http.ResponseWriter, r *http.Request) { f(w, r) }
```

Un type **fonction** avec une méthode (N1 L11 + N2 L3) : une fonction de la bonne signature devient
un `Handler` par simple conversion. Ce petit adaptateur est au cœur de tout l'écosystème HTTP de Go.

#### Programme complet

```go
package main

import (
	"fmt"
	"net/http"
	"net/http/httptest"
)

// Counter est un Handler parce qu'il a la méthode ServeHTTP ; rien d'autre à déclarer.
type Counter struct{ hits int }

func (c *Counter) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	c.hits++ // une seule requête à la fois dans ce programme ; sinon : verrou ou atomique
	fmt.Fprintf(w, "%s %s : visite %d", r.Method, r.URL.Path, c.hits)
}

func hello(w http.ResponseWriter, r *http.Request) { fmt.Fprint(w, "bonjour") }

// call appelle un handler sans réseau (httptest, plus bas dans cette leçon).
func call(h http.Handler, path string) string {
	rec := httptest.NewRecorder()
	h.ServeHTTP(rec, httptest.NewRequest("GET", path, nil))
	return rec.Body.String()
}

func main() {
	c := &Counter{}
	fmt.Println(call(c, "/a"))
	fmt.Println(call(c, "/b"))

	// hello est une fonction ; la conversion en fait un Handler.
	fmt.Println(call(http.HandlerFunc(hello), "/"))
	// call(hello, "/") // ERREUR : cannot use hello (value of type func(w http.ResponseWriter, r *http.Request)) as http.Handler value in argument to call: func(w http.ResponseWriter, r *http.Request) does not implement http.Handler (missing method ServeHTTP)
}
```

Sortie :

```
GET /a : visite 1
GET /b : visite 2
bonjour
```

### Le routeur : `http.ServeMux`

```go
mux := http.NewServeMux()
mux.HandleFunc("GET /notes/{id}", getNote)
mux.HandleFunc("POST /notes", createNote)
mux.Handle("/static/", http.FileServer(http.Dir("public"))) // sert public/static/… (sinon : http.StripPrefix)
```

Depuis **Go 1.22**, un motif peut contenir :

| Élément | Exemple | Effet |
|---|---|---|
| une **méthode** | `"POST /notes"` | ne correspond qu'à cette méthode (`GET` accepte aussi `HEAD`) |
| un **joker** | `"/notes/{id}"` | un segment, lu avec `r.PathValue("id")` |
| un joker **final** | `"/files/{path...}"` | tout le reste du chemin |
| `{$}` | `"/{$}"` | uniquement la racine exacte (sinon `/` correspond à **tout**) |
| un **hôte** | `"api.example.com/"` | ne correspond qu'à cet hôte |

Deux comportements automatiques :

- une route qui existe pour une **autre** méthode rend **405 Method Not Allowed**, avec un en-tête
  `Allow` qui liste les méthodes acceptées ;
- une route inconnue rend **404**.

**Priorité** : quand deux motifs correspondent, le plus **spécifique** gagne (`/notes/new` l'emporte
sur `/notes/{id}`), quel que soit l'ordre d'enregistrement. Deux motifs aussi spécifiques l'un que
l'autre et qui se chevauchent font **paniquer** l'enregistrement — au démarrage, ce qui est voulu.

Ce routeur couvre la grande majorité des besoins. Les routeurs tiers (`chi`, `gorilla/mux`) restent
utiles pour des cas plus riches, mais ne sont plus nécessaires par défaut.

Les hôtes et la précédence entre motifs sont repris dans les exercices ; ici, chaque élément de motif séparément.

#### Programme complet

```go
package main

import (
	"fmt"
	"net/http"
	"net/http/httptest"
)

func main() {
	mux := http.NewServeMux()
	handle := func(pattern string) {
		mux.HandleFunc(pattern, func(w http.ResponseWriter, r *http.Request) {
			// r.Pattern : le motif qui a été choisi.
			fmt.Fprintf(w, "[%s] id=%q reste=%q", r.Pattern, r.PathValue("id"), r.PathValue("reste"))
		})
	}
	handle("GET /users/{id}")
	handle("POST /users")
	handle("/docs/{reste...}")
	handle("/admin/") // finit par / : tout le sous-arbre
	handle("/{$}")

	for _, req := range [][2]string{
		{"GET", "/users/7"}, {"HEAD", "/users/7"}, {"DELETE", "/users/7"}, {"GET", "/users"}, {"POST", "/users"},
		{"GET", "/docs/go/spec.html"}, {"GET", "/admin/logs/1"}, {"GET", "/admin"}, {"GET", "/"}, {"GET", "/nulle-part"},
	} {
		rec := httptest.NewRecorder()
		mux.ServeHTTP(rec, httptest.NewRequest(req[0], req[1], nil))
		out := rec.Body.String()
		switch rec.Code {
		case http.StatusMethodNotAllowed:
			out = "Allow: " + rec.Header().Get("Allow")
		case http.StatusTemporaryRedirect:
			out = "Location: " + rec.Header().Get("Location")
		case http.StatusNotFound:
			out = "(inconnue)"
		}
		fmt.Printf("%-6s %-19s %d %s\n", req[0], req[1], rec.Code, out)
	}
}
```

Sortie :

```
GET    /users/7            200 [GET /users/{id}] id="7" reste=""
HEAD   /users/7            200 [GET /users/{id}] id="7" reste=""
DELETE /users/7            405 Allow: GET, HEAD
GET    /users              405 Allow: POST
POST   /users              200 [POST /users] id="" reste=""
GET    /docs/go/spec.html  200 [/docs/{reste...}] id="" reste="go/spec.html"
GET    /admin/logs/1       200 [/admin/] id="" reste=""
GET    /admin              307 Location: /admin/
GET    /                   200 [/{$}] id="" reste=""
GET    /nulle-part         404 (inconnue)
```

### Démarrer

```go
log.Fatal(http.ListenAndServe(":8080", mux))
```

Pour la production, on construit un `http.Server` avec des **délais** (leçon 9) — la ligne ci-dessus
n'en a aucun. Et on l'arrête proprement avec `Shutdown` (leçon 7).

Le programme choisit un port libre, démarre, s'appelle lui-même, puis s'arrête ; la forme complète est à la leçon 7.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"io"
	"net"
	"net/http"
	"time"
)

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) { io.WriteString(w, "ok") })

	ln, err := net.Listen("tcp", "127.0.0.1:0") // port 0 : le système en choisit un libre
	if err != nil {
		panic(err)
	}
	srv := &http.Server{Handler: mux, ReadHeaderTimeout: 5 * time.Second}
	done := make(chan error, 1)
	go func() { done <- srv.Serve(ln) }() // Serve bloque, comme ListenAndServe

	resp, err := http.Get("http://" + ln.Addr().String() + "/health")
	if err != nil {
		panic(err)
	}
	body, _ := io.ReadAll(resp.Body)
	resp.Body.Close()
	fmt.Println(resp.Status, resp.Proto, string(body))

	// Un port déjà pris : ListenAndServe rend l'erreur, d'où le log.Fatal habituel.
	fmt.Println("port occupé :", http.ListenAndServe(ln.Addr().String(), mux) != nil)

	srv.Shutdown(context.Background())
	fmt.Println("Serve a rendu ErrServerClosed :", errors.Is(<-done, http.ErrServerClosed))
}
```

Sortie :

```
200 OK HTTP/1.1 ok
port occupé : true
Serve a rendu ErrServerClosed : true
```

### Une goroutine par requête

Le serveur sert **chaque connexion dans sa propre goroutine** (niveau 6, leçon 1). En HTTP/1.1, les
requêtes d'une même connexion y sont traitées l'une après l'autre ; en HTTP/2, où une connexion en
transporte plusieurs à la fois, chaque requête a sa propre goroutine. Conséquences :

- les handlers s'exécutent **en parallèle** : tout état partagé (une map, un compteur) doit être
  protégé (N6 L6) — l'exemple utilise un `Mutex` ;
- un handler lent ne bloque pas les autres ;
- une panique dans un handler est récupérée par le serveur, qui ferme **cette** connexion et
  journalise la pile (N6 L12) — le programme continue.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"log"
	"net/http"
	"net/http/httptest"
	"sync"
	"time"
)

type Presence struct {
	mu   sync.Mutex
	seen map[string]int // protégé par mu
}

func (p *Presence) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	name := r.URL.Query().Get("nom")
	switch name {
	case "lent":
		time.Sleep(200 * time.Millisecond)
	case "bug":
		panic("handler défaillant")
	}
	p.mu.Lock()
	p.seen[name]++
	p.mu.Unlock()
}

func main() {
	p := &Presence{seen: map[string]int{}}
	srv := httptest.NewUnstartedServer(p)
	srv.Config.ErrorLog = log.New(io.Discard, "", 0) // fait taire la pile de la panique, pour ce programme
	srv.Start()
	defer srv.Close()

	get := func(name string) error {
		resp, err := http.Get(srv.URL + "/?nom=" + name)
		if err == nil {
			resp.Body.Close()
		}
		return err
	}

	start := time.Now()
	var wg sync.WaitGroup
	wg.Go(func() { get("lent") })
	var fast time.Duration
	wg.Go(func() {
		for range 50 {
			get("awa")
		}
		fast = time.Since(start)
	})
	wg.Wait()
	fmt.Println("50 requêtes servies pendant la lente :", fast < 200*time.Millisecond)

	fmt.Println("panique, vue du client : erreur =", get("bug") != nil)
	fmt.Println("le serveur répond encore : erreur =", get("awa") != nil)
	p.mu.Lock()
	fmt.Println(p.seen)
	p.mu.Unlock()
}
```

Sortie :

```
50 requêtes servies pendant la lente : true
panique, vue du client : erreur = true
le serveur répond encore : erreur = false
map[awa:51 lent:1]
```

### Tester sans réseau : `httptest`

```go
req := httptest.NewRequest("GET", "/notes/1", nil)   // une requête fabriquée
rec := httptest.NewRecorder()                         // un ResponseWriter qui enregistre
handler.ServeHTTP(rec, req)
resp := rec.Result()                                  // statut, en-têtes, corps
```

Un handler est une fonction : on l'appelle directement, sans ouvrir de port, en quelques
microsecondes. Pour un test de bout en bout à travers le vrai réseau local, `httptest.NewServer(h)`
démarre un serveur sur un port libre et fournit son URL (`srv.URL`).

#### Programme complet

```go
// Fichier : greet.go
package greet

import (
	"fmt"
	"net/http"
)

func Greet(w http.ResponseWriter, r *http.Request) {
	name := r.PathValue("name")
	if len(name) > 20 {
		http.Error(w, "nom trop long", http.StatusBadRequest)
		return
	}
	w.Header().Set("Content-Language", "fr")
	fmt.Fprintf(w, "bonjour %s", name)
}
```

```go
// Fichier : greet_test.go
package greet

import (
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
)

func TestGreet(t *testing.T) {
	for _, tt := range []struct {
		name, want string
		status     int
	}{
		{"awa", "bonjour awa", 200},
		{strings.Repeat("a", 21), "nom trop long\n", 400},
	} {
		req := httptest.NewRequest("GET", "/", nil)
		req.SetPathValue("name", tt.name) // sans routeur : on fixe le joker soi-même
		rec := httptest.NewRecorder()
		Greet(rec, req)
		if rec.Code != tt.status || rec.Body.String() != tt.want {
			t.Errorf("%q : %d %q", tt.name, rec.Code, rec.Body)
		}
	}
}

// À travers le routeur et une vraie connexion locale.
func TestGreetServer(t *testing.T) {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /hello/{name}", Greet)
	srv := httptest.NewServer(mux)
	defer srv.Close()
	resp, err := http.Get(srv.URL + "/hello/awa")
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	body, _ := io.ReadAll(resp.Body)
	if string(body) != "bonjour awa" || resp.Header.Get("Content-Language") != "fr" {
		t.Errorf("%q, en-têtes %v", body, resp.Header)
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestGreet
--- PASS: TestGreet (0.00s)
=== RUN   TestGreetServer
--- PASS: TestGreetServer (0.00s)
PASS
ok  	exemple	(cached)
```

### Le handler comme méthode d'un type

L'exemple attache l'état (les notes, le verrou) à un type `Server` et enregistre ses **méthodes**
comme handlers (`s.mux.HandleFunc("GET /notes", s.list)` — une valeur de méthode, N2 L3). C'est la
forme la plus courante : pas de variable globale, et chaque test crée son propre `Server` neuf.

#### Programme complet

```go
package main

import (
	"fmt"
	"net/http"
	"net/http/httptest"
	"sync/atomic"
)

// App porte l'état et les dépendances ; ses méthodes sont les handlers.
type App struct {
	name string
	hits atomic.Int64
}

func NewApp(name string) *App { return &App{name: name} }

func (a *App) Routes() http.Handler {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /{$}", a.home) // valeur de méthode : a est lié
	mux.HandleFunc("GET /hits", a.count)
	return mux
}

func (a *App) home(w http.ResponseWriter, _ *http.Request) {
	a.hits.Add(1)
	fmt.Fprint(w, "bienvenue sur ", a.name)
}

func (a *App) count(w http.ResponseWriter, _ *http.Request) { fmt.Fprint(w, a.hits.Load()) }

func main() {
	get := func(h http.Handler, path string) string {
		rec := httptest.NewRecorder()
		h.ServeHTTP(rec, httptest.NewRequest("GET", path, nil))
		return rec.Body.String()
	}
	one, two := NewApp("alpha").Routes(), NewApp("beta").Routes()
	fmt.Println(get(one, "/"), "|", get(one, "/"), "|", get(two, "/"))
	fmt.Println("visites :", get(one, "/hits"), "et", get(two, "/hits")) // aucun état partagé
}
```

Sortie :

```
bienvenue sur alpha | bienvenue sur alpha | bienvenue sur beta
visites : 2 et 1
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : notes/server.go
// Package notes est un petit service HTTP de notes en mémoire.
package notes

import (
	"fmt"
	"io"
	"net/http"
	"strconv"
	"strings"
	"sync"
)

// Server garde les notes et sait se router lui-même.
type Server struct {
	mu    sync.Mutex
	notes map[int]string // protégé par mu
	next  int            // protégé par mu
	mux   *http.ServeMux
}

func NewServer() *Server {
	s := &Server{notes: map[int]string{}, next: 1, mux: http.NewServeMux()}
	// Motifs Go 1.22+ : méthode, chemin, jokers nommés.
	s.mux.HandleFunc("GET /health", s.health)
	s.mux.HandleFunc("GET /notes", s.list)
	s.mux.HandleFunc("POST /notes", s.create)
	s.mux.HandleFunc("GET /notes/{id}", s.get)
	s.mux.HandleFunc("DELETE /notes/{id}", s.delete)
	return s
}

// ServeHTTP fait de *Server un http.Handler : il délègue au routeur.
func (s *Server) ServeHTTP(w http.ResponseWriter, r *http.Request) { s.mux.ServeHTTP(w, r) }

func (s *Server) health(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintln(w, "ok")
}

func (s *Server) list(w http.ResponseWriter, r *http.Request) {
	var b strings.Builder
	s.mu.Lock()
	for id := 1; id < s.next; id++ {
		if n, ok := s.notes[id]; ok {
			fmt.Fprintf(&b, "%d\t%s\n", id, n)
		}
	}
	s.mu.Unlock()
	io.WriteString(w, b.String()) // hors verrou : un client lent ne bloque pas les autres (N6 L6)
}

func (s *Server) create(w http.ResponseWriter, r *http.Request) {
	b, err := io.ReadAll(io.LimitReader(r.Body, 1<<16)) // corps borné (N4 L5) ; la leçon 2 détaille
	text := strings.TrimSpace(string(b))
	if err != nil || text == "" {
		http.Error(w, "corps vide ou illisible", http.StatusBadRequest)
		return
	}
	s.mu.Lock()
	id := s.next
	s.notes[id] = text
	s.next++
	s.mu.Unlock()
	w.Header().Set("Location", fmt.Sprintf("/notes/%d", id))
	w.WriteHeader(http.StatusCreated)
	fmt.Fprintln(w, id)
}

func (s *Server) get(w http.ResponseWriter, r *http.Request) {
	id, err := strconv.Atoi(r.PathValue("id"))
	if err != nil {
		http.Error(w, "identifiant invalide", http.StatusBadRequest)
		return
	}
	s.mu.Lock()
	n, ok := s.notes[id]
	s.mu.Unlock()
	if !ok {
		http.NotFound(w, r)
		return
	}
	fmt.Fprintln(w, n)
}

func (s *Server) delete(w http.ResponseWriter, r *http.Request) {
	id, err := strconv.Atoi(r.PathValue("id"))
	if err != nil {
		http.Error(w, "identifiant invalide", http.StatusBadRequest)
		return
	}
	s.mu.Lock()
	delete(s.notes, id)
	s.mu.Unlock()
	w.WriteHeader(http.StatusNoContent)
}
```

```go
// Fichier : notes/server_test.go
package notes

import (
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
)

func do(t *testing.T, h http.Handler, method, target, body string) *http.Response {
	t.Helper()
	req := httptest.NewRequest(method, target, strings.NewReader(body))
	rec := httptest.NewRecorder()
	h.ServeHTTP(rec, req)
	return rec.Result()
}

func bodyOf(t *testing.T, resp *http.Response) string {
	t.Helper()
	b, err := io.ReadAll(resp.Body)
	if err != nil {
		t.Fatal(err)
	}
	return string(b)
}

func TestNotes(t *testing.T) {
	s := NewServer()

	resp := do(t, s, "POST", "/notes", "acheter-du-pain")
	if resp.StatusCode != http.StatusCreated || resp.Header.Get("Location") != "/notes/1" {
		t.Fatalf("POST : %d %q", resp.StatusCode, resp.Header.Get("Location"))
	}

	tests := []struct {
		name, method, target string
		wantStatus           int
		wantBody             string
	}{
		{"lire", "GET", "/notes/1", 200, "acheter-du-pain\n"},
		{"absente", "GET", "/notes/99", 404, "404 page not found\n"},
		{"id invalide", "GET", "/notes/abc", 400, "identifiant invalide\n"},
		{"liste", "GET", "/notes", 200, "1\tacheter-du-pain\n"},
		{"mauvaise méthode", "PUT", "/notes/1", 405, "Method Not Allowed\n"},
		{"route inconnue", "GET", "/inconnu", 404, "404 page not found\n"},
		{"santé", "GET", "/health", 200, "ok\n"},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			resp := do(t, s, tt.method, tt.target, "")
			if got := bodyOf(t, resp); resp.StatusCode != tt.wantStatus || got != tt.wantBody {
				t.Errorf("%s %s = %d %q, attendu %d %q", tt.method, tt.target, resp.StatusCode, got, tt.wantStatus, tt.wantBody)
			}
		})
	}

	resp = do(t, s, "PUT", "/notes/1", "")
	if allow := resp.Header.Get("Allow"); allow != "DELETE, GET, HEAD" {
		t.Errorf("Allow = %q", allow)
	}
	if resp := do(t, s, "DELETE", "/notes/1", ""); resp.StatusCode != http.StatusNoContent {
		t.Errorf("DELETE : %d", resp.StatusCode)
	}
}

// Avec un vrai serveur sur un port local : le même handler, à travers le réseau.
func TestRealServer(t *testing.T) {
	srv := httptest.NewServer(NewServer())
	defer srv.Close()
	resp, err := http.Get(srv.URL + "/health")
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	if got := bodyOf(t, resp); got != "ok\n" {
		t.Errorf("GET /health = %q", got)
	}
}
```

Sortie de `go test -race -v ./notes` (extrait) :

```
--- PASS: TestNotes (0.00s)
    --- PASS: TestNotes/lire (0.00s)
    --- PASS: TestNotes/absente (0.00s)
    --- PASS: TestNotes/id_invalide (0.00s)
    --- PASS: TestNotes/liste (0.00s)
    --- PASS: TestNotes/mauvaise_méthode (0.00s)
    --- PASS: TestNotes/route_inconnue (0.00s)
    --- PASS: TestNotes/santé (0.00s)
--- PASS: TestRealServer (0.00s)
```

Pour l'essayer à la main, un `main` de trois lignes suffit :
`http.ListenAndServe("127.0.0.1:8080", notes.NewServer())`, puis
`curl -i -X POST --data 'test' localhost:8080/notes`.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `*Server` a une méthode `ServeHTTP` | Il **est** un `http.Handler` : on peut le passer à `ListenAndServe`, à `httptest`, à un middleware. |
| `"GET /notes/{id}"` | Méthode et joker dans le motif ; `r.PathValue("id")` lit le segment. |
| `strconv.Atoi` sur l'identifiant | Le joker accepte n'importe quel texte : la validation reste à faire, d'où le cas « id invalide ». |
| `io.LimitReader(r.Body, 1<<16)` | Jamais de lecture non bornée d'un corps (N4 L5). |
| `w.Header().Set(…)` **avant** `w.WriteHeader(201)` | Les en-têtes doivent être fixés avant le statut (leçon 2). |
| `http.Error`, `http.NotFound` | Réponses d'erreur texte standard. La leçon 5 construira un modèle d'erreur JSON. |
| Le `Mutex` | Les handlers tournent en parallèle ; `-race` le vérifie dans les tests. |
| `PUT` → 405 et `Allow: DELETE, GET, HEAD` | Comportement automatique du routeur 1.22+ ; `GET` implique `HEAD`. |
| `httptest.NewRecorder` | Le test appelle le handler directement : aucun port, aucune goroutine réseau. |
| `httptest.NewServer` | Le même handler derrière un vrai socket local, pour un test de bout en bout. |

## Erreurs fréquentes

1. **État global** partagé par les handlers (`var notes = map…`) : non testable et souvent non protégé.
2. **Accès concurrent non protégé** à l'état dans les handlers.
3. **`"/"` qui capture tout** alors qu'on voulait la racine seule : `"/{$}"`.
4. **Oublier de valider** un paramètre de chemin.
5. **`http.ListenAndServe` sans délais** en production (leçon 9).
6. **Tester en démarrant le vrai `main`** au lieu d'appeler le handler.
7. **Écrire le statut après le corps** (leçon 2).
8. **Un routeur tiers par habitude** alors que `ServeMux` suffit.

Erreurs 3 et 4.

#### Programme complet

```go
package main

import (
	"fmt"
	"net/http"
	"net/http/httptest"
	"strconv"
)

func main() {
	text := func(s string) http.HandlerFunc {
		return func(w http.ResponseWriter, _ *http.Request) { fmt.Fprint(w, s) }
	}
	get := func(h http.Handler, path string) string {
		rec := httptest.NewRecorder()
		h.ServeHTTP(rec, httptest.NewRequest("GET", path, nil))
		return fmt.Sprint(rec.Code, " ", rec.Body)
	}

	greedy, exact := http.NewServeMux(), http.NewServeMux()
	greedy.Handle("/", text("accueil"))
	exact.Handle("/{$}", text("accueil"))
	fmt.Printf("/     : %q\n/{$}  : %q\n", get(greedy, "/faute-de-frappe"), get(exact, "/faute-de-frappe"))

	items := []string{"vis", "clou"}
	mux := http.NewServeMux()
	mux.HandleFunc("GET /items/{i}", func(w http.ResponseWriter, r *http.Request) {
		i, err := strconv.Atoi(r.PathValue("i")) // le joker accepte n'importe quel texte
		if err != nil || i < 0 || i >= len(items) {
			http.Error(w, "indice invalide", http.StatusBadRequest)
			return
		}
		fmt.Fprint(w, items[i])
	})
	for _, p := range []string{"/items/1", "/items/x", "/items/-1", "/items/99"} {
		fmt.Printf("%s : %q\n", p, get(mux, p))
	}
}
```

Sortie :

```
/     : "200 accueil"
/{$}  : "404 404 page not found\n"
/items/1 : "200 clou"
/items/x : "400 indice invalide\n"
/items/-1 : "400 indice invalide\n"
/items/99 : "400 indice invalide\n"
```

## Bonnes pratiques Go

- Un type qui porte l'état et les dépendances ; ses méthodes sont les handlers ; un constructeur qui
  enregistre les routes.
- Motifs avec méthode (`"GET /…"`) et jokers ; `r.PathValue` + validation.
- Un test `httptest` par handler, en table.
- Aucun état global ; un `Server` neuf par test.
- `http.Server` avec délais et `Shutdown` en production (leçons 7 et 9).

#### Programme complet

```go
// Fichier : todo.go
package todo

import (
	"fmt"
	"io"
	"net/http"
	"strings"
	"sync"
)

// Server porte l'état ; il est lui-même un http.Handler.
type Server struct {
	http.Handler // le routeur, embarqué (N2 L5)
	mu           sync.Mutex
	items        []string // protégé par mu
}

func New() *Server {
	s := &Server{}
	mux := http.NewServeMux()
	mux.HandleFunc("GET /items", s.list)
	mux.HandleFunc("POST /items", s.add)
	s.Handler = mux
	return s
}

func (s *Server) list(w http.ResponseWriter, _ *http.Request) {
	s.mu.Lock()
	text := strings.Join(s.items, ",")
	s.mu.Unlock()
	fmt.Fprint(w, text) // on écrit sur le réseau hors verrou
}

func (s *Server) add(w http.ResponseWriter, r *http.Request) {
	b, err := io.ReadAll(io.LimitReader(r.Body, 100))
	if err != nil || len(b) == 0 {
		http.Error(w, "élément vide", http.StatusBadRequest)
		return
	}
	s.mu.Lock()
	s.items = append(s.items, string(b))
	s.mu.Unlock()
	w.WriteHeader(http.StatusCreated)
}
```

```go
// Fichier : todo_test.go
package todo

import (
	"net/http/httptest"
	"strings"
	"testing"
)

func TestServer(t *testing.T) {
	tests := []struct {
		name     string
		requests [][2]string // méthode, corps ; toutes sur /items
		status   int         // de la dernière
		body     string
	}{
		{"vide", [][2]string{{"GET", ""}}, 200, ""},
		{"ajout", [][2]string{{"POST", "pain"}}, 201, ""},
		{"ajout puis liste", [][2]string{{"POST", "pain"}, {"POST", "lait"}, {"GET", ""}}, 200, "pain,lait"},
		{"corps vide", [][2]string{{"POST", ""}}, 400, "élément vide\n"},
		{"méthode refusée", [][2]string{{"PUT", "x"}}, 405, "Method Not Allowed\n"},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			s := New() // un serveur neuf par test : aucun état hérité
			var rec *httptest.ResponseRecorder
			for _, r := range tt.requests {
				rec = httptest.NewRecorder()
				s.ServeHTTP(rec, httptest.NewRequest(r[0], "/items", strings.NewReader(r[1])))
			}
			if rec.Code != tt.status || rec.Body.String() != tt.body {
				t.Errorf("%d %q, attendu %d %q", rec.Code, rec.Body, tt.status, tt.body)
			}
		})
	}
}
```

Sortie :

```
$ go test -race -v .
=== RUN   TestServer
=== RUN   TestServer/vide
=== RUN   TestServer/ajout
=== RUN   TestServer/ajout_puis_liste
=== RUN   TestServer/corps_vide
=== RUN   TestServer/méthode_refusée
--- PASS: TestServer (0.00s)
    --- PASS: TestServer/vide (0.00s)
    --- PASS: TestServer/ajout (0.00s)
    --- PASS: TestServer/ajout_puis_liste (0.00s)
    --- PASS: TestServer/corps_vide (0.00s)
    --- PASS: TestServer/méthode_refusée (0.00s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- `http.Handler` : `ServeHTTP(w, r)` ; `http.HandlerFunc` adapte une fonction.
- `ServeMux` 1.22+ : `"MÉTHODE /chemin/{joker}"`, `{reste...}`, `{$}` ; 405 et `Allow` automatiques ;
  le plus spécifique gagne.
- Une goroutine par requête : protéger l'état partagé.
- `httptest.NewRecorder` pour tester un handler, `httptest.NewServer` pour un test de bout en bout.

---

➡️ [Exercices](exercices.md)
