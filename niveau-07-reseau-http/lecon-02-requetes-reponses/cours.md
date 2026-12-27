# Leçon 2 — Requêtes et réponses

> Un handler fait toujours la même chose : **lire** une requête (méthode, chemin, paramètres,
> en-têtes, corps), **décider**, puis **écrire** une réponse (statut, en-têtes, corps). Chacune de
> ces étapes a ses pièges — un corps non borné, un en-tête écrit trop tard, un statut perdu, une
> réponse qui ne part qu'à la fin. Cette leçon les passe en revue, avec le JSON comme format d'échange.

## Objectifs

1. Lire paramètres de chemin, de requête, en-têtes et corps — en bornant le corps.
2. Écrire une réponse dans le bon ordre : en-têtes, statut, corps.
3. Choisir les bons statuts.
4. Streamer une réponse avec `http.ResponseController`.

## Explication

### Lire la requête

| Donnée | Accès |
|---|---|
| méthode | `r.Method` (souvent déjà filtrée par le motif, leçon 1) |
| paramètre de chemin | `r.PathValue("id")` |
| paramètres de requête (`?page=2&tri=nom`) | `r.URL.Query().Get("page")` — `""` si absent |
| plusieurs valeurs (`?tag=a&tag=b`) | `r.URL.Query()["tag"]` |
| en-tête | `r.Header.Get("Content-Type")` — insensible à la casse |
| corps | `r.Body`, un `io.ReadCloser` |
| formulaire | `r.ParseForm()` puis `r.FormValue("nom")` |
| contexte (annulation, valeurs) | `r.Context()` (leçon 7) |

Tout ce qui vient de la requête est **contrôlé par le client** : chaque valeur doit être validée
(type, plage, longueur) avant usage.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
)

func inspect(w http.ResponseWriter, r *http.Request) {
	q := r.URL.Query()
	fmt.Fprintf(w, "méthode %s, id %q\n", r.Method, r.PathValue("id"))
	fmt.Fprintf(w, "page %q, tags %q, absent %q, présent %t\n", q.Get("page"), q["tag"], q.Get("zzz"), q.Has("zzz"))
	fmt.Fprintf(w, "en-tête %q\n", r.Header.Get("x-client")) // casse sans importance
	if r.Header.Get("Content-Type") == "application/x-www-form-urlencoded" {
		if err := r.ParseForm(); err != nil {
			http.Error(w, "formulaire illisible", http.StatusBadRequest)
			return
		}
		// FormValue regarde le corps puis l'URL ; PostForm, le corps seul.
		fmt.Fprintf(w, "formulaire %q, page %q / %q\n", r.FormValue("nom"), r.FormValue("page"), r.PostForm.Get("page"))
		return
	}
	body, _ := io.ReadAll(r.Body)
	fmt.Fprintf(w, "corps %q\n", body)
}

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("/items/{id}", inspect)
	send := func(ctype, body string) {
		req := httptest.NewRequest("POST", "/items/42?page=2&tag=a&tag=b", strings.NewReader(body))
		req.Header.Set("X-Client", "mobile")
		req.Header.Set("Content-Type", ctype)
		rec := httptest.NewRecorder()
		mux.ServeHTTP(rec, req)
		fmt.Println(rec.Body)
	}
	send("text/plain", "bonjour")
	send("application/x-www-form-urlencoded", "nom=Awa+Diop&ville=Dakar")
}
```

Sortie :

```
méthode POST, id "42"
page "2", tags ["a" "b"], absent "", présent false
en-tête "mobile"
corps "bonjour"

méthode POST, id "42"
page "2", tags ["a" "b"], absent "", présent false
en-tête "mobile"
formulaire "Awa Diop", page "2" / ""
```

### Le corps : toujours borné

`r.Body` est un flux d'une taille inconnue — un client peut envoyer des gigaoctets. On le borne avec
`http.MaxBytesReader`, conçu pour le HTTP :

```go
r.Body = http.MaxBytesReader(w, r.Body, 1<<20)   // 1 Mio
```

Au-delà, la lecture échoue avec une `*http.MaxBytesError` (testable avec `errors.As`, N2 L6) et le
serveur ferme la connexion après la réponse. Mieux que `io.LimitReader` ici : `LimitReader` couperait
silencieusement, alors que `MaxBytesReader` rend une erreur et permet de répondre **413 Content Too Large**.

Pour du JSON, on combine avec ce qu'on a vu au niveau 4 (leçon 6) : `json.NewDecoder(r.Body)`,
`DisallowUnknownFields()`, puis une **validation métier** séparée du décodage.

Le serveur ferme lui-même `r.Body` à la fin du handler : pas besoin de `defer r.Body.Close()` côté
serveur (c'est différent côté **client**, leçon 6).

Trois familles de réponse : corps trop gros, JSON inacceptable, données refusées par la règle métier. Un détail souvent oublié : `Decode` s'arrête après la **première** valeur JSON ; pour refuser ce qui suit, on tente une seconde lecture, qui doit rendre `io.EOF`.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
)

type user struct {
	Name string `json:"name"`
	Age  int    `json:"age"`
}

func decode(w http.ResponseWriter, r *http.Request) (user, int, error) {
	r.Body = http.MaxBytesReader(w, r.Body, 40)
	dec := json.NewDecoder(r.Body)
	dec.DisallowUnknownFields()
	var u user
	if err := dec.Decode(&u); err != nil {
		if _, tooBig := errors.AsType[*http.MaxBytesError](err); tooBig {
			return u, http.StatusRequestEntityTooLarge, err
		}
		return u, http.StatusBadRequest, err
	}
	if err := dec.Decode(new(any)); !errors.Is(err, io.EOF) {
		return u, http.StatusBadRequest, errors.New("données après le JSON")
	}
	if u.Age < 0 { // validation métier, séparée du décodage
		return u, http.StatusUnprocessableEntity, errors.New("âge négatif")
	}
	return u, http.StatusOK, nil
}

func main() {
	for _, body := range []string{
		`{"name":"Awa","age":30}`,
		`{"name":"Awa","age":-1}`,
		`{"name":"Awa","age":"30"}`,
		`{"name":"Awa","role":"admin"}`,
		`{"name":"Awa"}{"name":"Bob"}`,
		`{"name":"` + strings.Repeat("a", 50) + `"}`,
		``,
	} {
		_, code, err := decode(httptest.NewRecorder(), httptest.NewRequest("POST", "/", strings.NewReader(body)))
		fmt.Println(code, err)
	}
}
```

Sortie :

```
200 <nil>
422 âge négatif
400 json: cannot unmarshal string into Go struct field user.age of type int
400 json: unknown field "role"
400 données après le JSON
413 http: request body too large
400 EOF
```

### Écrire la réponse : l'ordre compte

```go
w.Header().Set("Content-Type", "application/json")   // 1. les en-têtes
w.WriteHeader(http.StatusCreated)                      // 2. le statut — fige les en-têtes
json.NewEncoder(w).Encode(v)                           // 3. le corps
```

Le **premier** `Write` ou `WriteHeader` **fige** la ligne de statut et les en-têtes (leur envoi effectif
sur le réseau peut attendre que le buffer se vide). Après :

- un `w.Header().Set(…)` n'a **plus aucun effet** ;
- un second `WriteHeader` est ignoré, avec un avertissement dans le journal du serveur :
  `http: superfluous response.WriteHeader call from …` ;
- un `Write` sans `WriteHeader` préalable envoie implicitement **200**.

Conséquence pratique : une fois le corps commencé, il est **trop tard** pour signaler une erreur par
le statut. D'où l'habitude de tout préparer (valider, calculer, encoder dans un buffer si nécessaire)
**avant** d'écrire.

Si `Content-Type` n'est pas fixé, le serveur le **devine** à partir des 512 premiers octets
(`http.DetectContentType`) : un JSON peut partir en `text/plain`. Toujours le fixer.

#### Programme complet

```go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"net/http"
	"net/http/httptest"
)

func ordered(w http.ResponseWriter, _ *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(http.StatusCreated)
	json.NewEncoder(w).Encode(map[string]int{"id": 1})
}

func implicit(w http.ResponseWriter, _ *http.Request) { fmt.Fprint(w, `{"id":1}`) } // 200, type deviné

// late découvre l'erreur trop tard ; early prépare tout avant d'écrire.
func late(w http.ResponseWriter, _ *http.Request) {
	fmt.Fprintln(w, "ligne 1")
	http.Error(w, "calcul impossible", http.StatusInternalServerError)
}

func early(w http.ResponseWriter, _ *http.Request) {
	var buf bytes.Buffer
	fmt.Fprintln(&buf, "ligne 1")
	if err := fmt.Errorf("calcul impossible"); err != nil { // la même erreur
		http.Error(w, err.Error(), http.StatusInternalServerError)
		return
	}
	buf.WriteTo(w)
}

func main() {
	for _, h := range []struct {
		name string
		f    http.HandlerFunc
	}{{"ordered", ordered}, {"implicit", implicit}, {"late", late}, {"early", early}} {
		rec := httptest.NewRecorder()
		h.f(rec, httptest.NewRequest("GET", "/", nil))
		res := rec.Result()
		fmt.Printf("%-8s %d %s %q\n", h.name, res.StatusCode, res.Header.Get("Content-Type"), rec.Body)
	}
}
```

Sortie :

```
ordered  201 application/json "{\"id\":1}\n"
implicit 200 text/plain; charset=utf-8 "{\"id\":1}"
late     200 text/plain; charset=utf-8 "ligne 1\ncalcul impossible\n"
early    500 text/plain; charset=utf-8 "calcul impossible\n"
```

### Les statuts à connaître

| Code | Nom | Quand |
|---|---|---|
| 200 | OK | succès avec corps |
| 201 | Created | ressource créée (avec `Location`) |
| 204 | No Content | succès sans corps (suppression) |
| 301 / 302 / 307 / 308 | redirections | 307/308 conservent la méthode et le corps |
| 304 | Not Modified | cache valide (`ETag`, `If-None-Match`) |
| 400 | Bad Request | requête mal formée (JSON illisible, paramètre invalide) |
| 401 | Unauthorized | **non authentifié** (identité inconnue) |
| 403 | Forbidden | authentifié, mais **pas autorisé** |
| 404 | Not Found | ressource inexistante |
| 405 | Method Not Allowed | méthode non acceptée (automatique, leçon 1) |
| 409 | Conflict | conflit d'état (doublon, version obsolète) |
| 413 | Content Too Large | corps trop gros |
| 415 | Unsupported Media Type | `Content-Type` non accepté |
| 422 | Unprocessable Content | bien formé mais invalide selon les règles métier |
| 429 | Too Many Requests | limite de débit (N6 L11) |
| 500 | Internal Server Error | bug ou panne côté serveur |
| 503 | Service Unavailable | surcharge, maintenance (N6 L11) |
| 504 | Gateway Timeout | une dépendance n'a pas répondu à temps |

Les constantes `http.StatusXxx` évitent les nombres magiques. La leçon 5 construira la correspondance
systématique entre erreurs du domaine et statuts.

Un petit magasin de documents dont chaque requête mène à un statut différent.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
)

var docs = map[string]string{"plan": "awa"} // document → propriétaire

func put(w http.ResponseWriter, r *http.Request) {
	user := r.Header.Get("X-User") // identité simulée ; la vraie est à la leçon 8
	name := r.PathValue("name")
	body, _ := io.ReadAll(r.Body)
	owner, exists := docs[name]
	switch {
	case user == "":
		w.WriteHeader(http.StatusUnauthorized) // qui êtes-vous ?
	case r.Header.Get("Content-Type") != "text/plain":
		w.WriteHeader(http.StatusUnsupportedMediaType)
	case len(body) == 0:
		w.WriteHeader(http.StatusBadRequest)
	case strings.Contains(string(body), "secret"):
		w.WriteHeader(http.StatusUnprocessableEntity) // lisible, mais refusé par la règle métier
	case exists && owner != user:
		w.WriteHeader(http.StatusForbidden) // je sais qui vous êtes : non
	case exists && r.Header.Get("If-None-Match") == "*":
		w.WriteHeader(http.StatusConflict) // création demandée, mais le document existe
	case exists:
		w.WriteHeader(http.StatusNoContent)
	default:
		docs[name] = user
		w.Header().Set("Location", "/docs/"+name)
		w.WriteHeader(http.StatusCreated)
	}
}

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("PUT /docs/{name}", put)
	for _, c := range []struct{ user, ctype, name, body, cond string }{
		{"", "text/plain", "plan", "v2", ""},
		{"awa", "image/png", "plan", "v2", ""},
		{"awa", "text/plain", "plan", "", ""},
		{"awa", "text/plain", "plan", "un secret", ""},
		{"bob", "text/plain", "plan", "v2", ""},
		{"awa", "text/plain", "plan", "v2", "*"},
		{"awa", "text/plain", "plan", "v2", ""},
		{"bob", "text/plain", "notes", "v1", ""},
	} {
		req := httptest.NewRequest("PUT", "/docs/"+c.name, strings.NewReader(c.body))
		req.Header.Set("X-User", c.user)
		req.Header.Set("Content-Type", c.ctype)
		req.Header.Set("If-None-Match", c.cond)
		rec := httptest.NewRecorder()
		mux.ServeHTTP(rec, req)
		fmt.Println(rec.Code, http.StatusText(rec.Code), rec.Header().Get("Location"))
	}
}
```

Sortie :

```
401 Unauthorized 
415 Unsupported Media Type 
400 Bad Request 
422 Unprocessable Entity 
403 Forbidden 
409 Conflict 
204 No Content 
201 Created /docs/notes
```

### Streamer : `http.ResponseController`

Par défaut, la réponse est **bufferisée** : le client ne reçoit rien tant que le buffer (quelques Kio) n'est
pas plein ou que le handler n'a pas fini. Pour envoyer au fil de l'eau (progression, événements,
gros export) :

```go
rc := http.NewResponseController(w)    // Go 1.20
fmt.Fprintln(w, "étape 1")
rc.Flush()                             // envoyer maintenant
```

`ResponseController` remplace l'ancienne assertion `w.(http.Flusher)` (l'interface optionnelle du
défi de N2 L4) et fonctionne même quand `w` est enveloppé par un middleware. Il permet aussi de
modifier les délais de **cette** requête (`SetWriteDeadline`) — utile pour un long téléchargement.

Un handler qui streame doit écouter `r.Context().Done()` : il est annulé quand le client se
déconnecte (leçon 7).

Le client note l'instant où chaque ligne arrive : avec `Flush`, la première précède la fin du handler ; sans, tout arrive ensemble.

#### Programme complet

```go
package main

import (
	"bufio"
	"fmt"
	"net/http"
	"net/http/httptest"
	"time"
)

func steps(flush bool) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		rc := http.NewResponseController(w)
		// Un délai propre à cette requête, quel que soit WriteTimeout (leçon 9).
		if err := rc.SetWriteDeadline(time.Now().Add(time.Minute)); err != nil {
			fmt.Println("délai :", err)
		}
		for i := range 3 {
			fmt.Fprintln(w, "étape", i+1)
			if flush {
				rc.Flush()
			}
			select {
			case <-time.After(50 * time.Millisecond):
			case <-r.Context().Done():
				return
			}
		}
	}
}

// firstLine rend le temps d'attente de la première ligne.
func firstLine(h http.Handler) time.Duration {
	srv := httptest.NewServer(h)
	defer srv.Close()
	start := time.Now()
	resp, err := http.Get(srv.URL)
	if err != nil {
		panic(err)
	}
	defer resp.Body.Close()
	sc := bufio.NewScanner(resp.Body)
	sc.Scan()
	first := time.Since(start)
	n := 1
	for sc.Scan() {
		n++
	}
	fmt.Println(n, "lignes reçues")
	return first
}

func main() {
	fmt.Println("avec Flush, première ligne avant 50 ms :", firstLine(steps(true)) < 50*time.Millisecond)
	fmt.Println("sans Flush, après la fin du handler    :", firstLine(steps(false)) >= 150*time.Millisecond)

	// Un ResponseWriter qui ne sait pas faire : erreur, pas de panique.
	rec := struct{ http.ResponseWriter }{httptest.NewRecorder()}
	fmt.Println(http.NewResponseController(rec).Flush())
}
```

Sortie :

```
3 lignes reçues
avec Flush, première ligne avant 50 ms : true
3 lignes reçues
sans Flush, après la fin du handler    : true
feature not supported
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : api/api.go
// Package api montre la lecture d'une requête et l'écriture d'une réponse.
package api

import (
	"encoding/json"
	"errors"
	"fmt"
	"net/http"
	"strconv"
	"strings"
	"time"
)

type Order struct {
	Item     string `json:"item"`
	Quantity int    `json:"quantity"`
}

type Receipt struct {
	ID       int    `json:"id"`
	Item     string `json:"item"`
	Quantity int    `json:"quantity"`
	Currency string `json:"currency"`
}

const maxBody = 1 << 20 // 1 Mio

// writeJSON : statut, en-tête et corps, dans CET ordre.
func writeJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(status)
	json.NewEncoder(w).Encode(v) // l'erreur d'écriture vers le client n'a plus de recours ici
}

// CreateOrder lit un corps JSON borné et strict, un paramètre de requête et un en-tête.
func CreateOrder(w http.ResponseWriter, r *http.Request) {
	if ct := r.Header.Get("Content-Type"); !strings.HasPrefix(ct, "application/json") {
		http.Error(w, "Content-Type application/json attendu", http.StatusUnsupportedMediaType)
		return
	}
	r.Body = http.MaxBytesReader(w, r.Body, maxBody)
	dec := json.NewDecoder(r.Body)
	dec.DisallowUnknownFields()
	var o Order
	if err := dec.Decode(&o); err != nil {
		var tooBig *http.MaxBytesError
		if errors.As(err, &tooBig) {
			http.Error(w, fmt.Sprintf("corps limité à %d octets", tooBig.Limit), http.StatusRequestEntityTooLarge)
			return
		}
		http.Error(w, "JSON invalide : "+err.Error(), http.StatusBadRequest)
		return
	}
	if o.Item == "" || o.Quantity < 1 {
		http.Error(w, "item requis et quantity ≥ 1", http.StatusUnprocessableEntity)
		return
	}
	currency := r.URL.Query().Get("currency") // paramètre facultatif : ?currency=EUR
	if currency == "" {
		currency = "EUR"
	}
	writeJSON(w, http.StatusCreated, Receipt{ID: 1, Item: o.Item, Quantity: o.Quantity, Currency: currency})
}

// Countdown diffuse une ligne par seconde (streaming) ; s'arrête si le client part.
func Countdown(w http.ResponseWriter, r *http.Request) {
	n, err := strconv.Atoi(r.URL.Query().Get("from"))
	if err != nil || n < 0 || n > 10 {
		http.Error(w, "from doit être un entier entre 0 et 10", http.StatusBadRequest)
		return
	}
	w.Header().Set("Content-Type", "text/plain; charset=utf-8")
	rc := http.NewResponseController(w)
	for i := n; i >= 0; i-- {
		fmt.Fprintln(w, i)
		if err := rc.Flush(); err != nil { // envoyer MAINTENANT, sans attendre la fin du handler
			return
		}
		if i == 0 {
			return
		}
		select {
		case <-time.After(time.Second):
		case <-r.Context().Done(): // le client s'est déconnecté
			return
		}
	}
}
```

```go
// Fichier : api/api_test.go
package api

import (
	"net/http/httptest"
	"strings"
	"testing"
	"testing/synctest"
	"time"
)

func TestCreateOrder(t *testing.T) {
	big := `{"item":"` + strings.Repeat("x", 2<<20) + `","quantity":1}`
	tests := []struct {
		name, target, ctype, body string
		wantStatus                int
		wantBody                  string
	}{
		{"ok", "/orders", "application/json", `{"item":"clavier","quantity":2}`, 201,
			`{"id":1,"item":"clavier","quantity":2,"currency":"EUR"}` + "\n"},
		{"devise", "/orders?currency=XOF", "application/json", `{"item":"clavier","quantity":1}`, 201,
			`{"id":1,"item":"clavier","quantity":1,"currency":"XOF"}` + "\n"},
		{"mauvais type", "/orders", "text/plain", `{}`, 415, "Content-Type application/json attendu\n"},
		{"champ inconnu", "/orders", "application/json", `{"item":"a","quantity":1,"prix":3}`, 400,
			"JSON invalide : json: unknown field \"prix\"\n"},
		{"quantité nulle", "/orders", "application/json", `{"item":"a","quantity":0}`, 422,
			"item requis et quantity ≥ 1\n"},
		{"trop gros", "/orders", "application/json", big, 413, "corps limité à 1048576 octets\n"},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			req := httptest.NewRequest("POST", tt.target, strings.NewReader(tt.body))
			req.Header.Set("Content-Type", tt.ctype)
			rec := httptest.NewRecorder()
			CreateOrder(rec, req)
			if rec.Code != tt.wantStatus || rec.Body.String() != tt.wantBody {
				t.Errorf("= %d %q\nattendu %d %q", rec.Code, rec.Body.String(), tt.wantStatus, tt.wantBody)
			}
		})
	}
}

// Pas de vrai serveur ici : une socket réelle bloquerait la bulle synctest.
// On appelle le handler directement ; le Recorder implémente Flush.
func TestCountdown(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		rec := httptest.NewRecorder()
		start := time.Now()
		Countdown(rec, httptest.NewRequest("GET", "/countdown?from=3", nil))
		if got := rec.Body.String(); got != "3\n2\n1\n0\n" {
			t.Errorf("corps = %q", got)
		}
		if !rec.Flushed {
			t.Error("la réponse n'a jamais été vidée (Flush)")
		}
		if d := time.Since(start); d != 3*time.Second {
			t.Errorf("durée = %v, attendu 3s (virtuelles)", d)
		}
	})
}
```

`go test -race -v ./api` : les six cas de `TestCreateOrder` et `TestCountdown` passent ; ce dernier
vérifie, en **temps virtuel**, que le compte à rebours dure exactement 3 secondes et a bien été vidé.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| Vérification du `Content-Type` en premier | 415 avant même de lire le corps. |
| `http.MaxBytesReader` + `errors.As(err, &tooBig)` | Un corps de 2 Mio produit 413, avec la limite dans le message. |
| `DisallowUnknownFields` | `"prix"` est rejeté : une faute de frappe du client ne passe pas inaperçue (N4 L6). |
| 400 contre 422 | JSON illisible ou inattendu → 400 ; JSON correct mais quantité nulle → 422. |
| `r.URL.Query().Get("currency")` | Paramètre facultatif, avec une valeur par défaut. |
| `writeJSON` | L'ordre en-têtes → statut → corps, écrit **une fois** dans une fonction utilitaire. |
| `http.NewResponseController(w).Flush()` | Chaque ligne part immédiatement. |
| `select` sur `r.Context().Done()` | Le compte à rebours s'arrête si le client se déconnecte. |
| `TestCountdown` sans serveur | `synctest` ne virtualise pas les sockets réelles (une bulle autour d'un `httptest.NewServer` reste bloquée) : on appelle le handler directement, avec un `Recorder` qui sait faire `Flush`. Go 1.27 offre une autre voie : `httptest.NewTestServer(t, handler)`, un serveur sur un réseau **en mémoire**. |

## Erreurs fréquentes

1. **Corps non borné** : `io.ReadAll(r.Body)` sans limite.
2. **En-tête fixé après le premier `Write`** : ignoré sans erreur.
3. **Deux `WriteHeader`** (une erreur détectée après un succès partiel) : `superfluous response.WriteHeader call`.
4. **`Content-Type` oublié**.
5. **Oublier `return`** après `http.Error` : le handler continue et écrit une seconde réponse.
6. **400 pour tout** : distinguer 400, 401, 403, 404, 409, 422.
7. **Faire confiance au client** : paramètres non validés.
8. **Un streaming sans `Flush`** : le client reçoit tout à la fin.

Erreurs 2 et 7 : l'en-tête ignoré en silence, et la valeur du client utilisée telle quelle.

#### Programme complet

```go
package main

import (
	"fmt"
	"net/http"
	"net/http/httptest"
	"strconv"
	"strings"
)

func tooLate(w http.ResponseWriter, _ *http.Request) {
	fmt.Fprint(w, "ok")
	w.Header().Set("Cache-Control", "no-store") // ✗ les en-têtes sont figés
}

// repeat fait confiance à n : ?n=1000000000 réclamerait 1 Go.
func repeat(w http.ResponseWriter, r *http.Request) {
	n, err := strconv.Atoi(r.URL.Query().Get("n"))
	if err != nil || n < 0 || n > 10 { // sans cette borne : panique si n < 0, mémoire épuisée si n est énorme
		http.Error(w, "n : entier de 0 à 10", http.StatusBadRequest)
		return
	}
	fmt.Fprint(w, strings.Repeat("a", n))
}

func main() {
	rec := httptest.NewRecorder()
	tooLate(rec, httptest.NewRequest("GET", "/", nil))
	fmt.Printf("Cache-Control reçu : %q\n", rec.Result().Header.Get("Cache-Control"))

	for _, n := range []string{"3", "-1", "1000000000", "x", ""} {
		rec := httptest.NewRecorder()
		repeat(rec, httptest.NewRequest("GET", "/?n="+n, nil))
		fmt.Printf("n=%-10s → %d %q\n", n, rec.Code, rec.Body)
	}
}
```

Sortie :

```
Cache-Control reçu : ""
n=3          → 200 "aaa"
n=-1         → 400 "n : entier de 0 à 10\n"
n=1000000000 → 400 "n : entier de 0 à 10\n"
n=x          → 400 "n : entier de 0 à 10\n"
n=           → 400 "n : entier de 0 à 10\n"
```

## Bonnes pratiques Go

- Valider tôt, répondre tôt, `return` après chaque réponse d'erreur.
- `MaxBytesReader` systématique sur les corps.
- Une fonction `writeJSON` (et une `writeError`, leçon 5) pour tout le service.
- Fixer `Content-Type` explicitement.
- `http.ResponseController` pour le streaming et les délais par requête.
- Tester chaque statut, y compris les erreurs, avec `httptest`.

#### Programme complet

```go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"log"
	"net/http"
	"net/http/httptest"
)

// writeJSON encode d'abord en mémoire : si l'encodage échoue, on peut encore répondre 500.
func writeJSON(w http.ResponseWriter, status int, v any) {
	var buf bytes.Buffer
	if err := json.NewEncoder(&buf).Encode(v); err != nil {
		log.Println("encodage :", err)
		http.Error(w, "erreur interne", http.StatusInternalServerError)
		return
	}
	w.Header().Set("Content-Type", "application/json; charset=utf-8")
	w.WriteHeader(status)
	buf.WriteTo(w)
}

func main() {
	log.SetFlags(0)
	log.SetOutput(printer{})
	for _, v := range []any{
		map[string]string{"état": "prêt"},
		map[string]any{"canal": make(chan int)}, // non encodable
	} {
		rec := httptest.NewRecorder()
		writeJSON(rec, http.StatusOK, v)
		fmt.Printf("%d %s %q\n", rec.Code, rec.Header().Get("Content-Type"), rec.Body)
	}
}

type printer struct{}

func (printer) Write(p []byte) (int, error) { return fmt.Print("journal : ", string(p)) }
```

Sortie :

```
200 application/json; charset=utf-8 "{\"état\":\"prêt\"}\n"
journal : encodage : json: unsupported type: chan int
500 text/plain; charset=utf-8 "erreur interne\n"
```

## Ce que je dois retenir

- Lire : `PathValue`, `URL.Query()`, `Header.Get`, `Body` (borné par `MaxBytesReader`).
- Écrire : en-têtes, **puis** `WriteHeader`, **puis** corps ; après le premier octet, trop tard.
- Un `Write` sans statut = 200 ; un second `WriteHeader` est ignoré.
- 400 mal formé, 422 invalide, 401 non authentifié, 403 interdit, 409 conflit, 413 trop gros.
- `http.NewResponseController(w).Flush()` pour streamer.

---

➡️ [Exercices](exercices.md)
