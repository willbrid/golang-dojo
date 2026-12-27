# Leçon 4 — Conception d'API REST

> Une API publique est un **contrat** : une fois des clients branchés dessus, chaque nom de champ,
> chaque statut, chaque URL devient très coûteux à changer. Cette leçon ne parle presque pas de Go —
> elle parle des décisions qui rendent une API prévisible, évolutive et agréable à consommer. Le code
> Go, lui, reste ce qu'on a vu aux leçons 1 à 3.

## Objectifs

1. Modéliser des **ressources** et leur associer les bons verbes et statuts.
2. Comprendre l'**idempotence** et ses conséquences.
3. Paginer correctement (par curseur plutôt que par décalage).
4. Faire évoluer une API sans casser ses clients (versionnement).

## Explication

### Des ressources, pas des actions

Une API REST expose des **ressources** (des noms) et utilise les **méthodes HTTP** comme verbes :

| Requête | Sens | Succès |
|---|---|---|
| `GET /v1/tasks` | lister | 200 |
| `POST /v1/tasks` | créer | 201 + `Location` + la ressource créée |
| `GET /v1/tasks/42` | lire | 200 (404 si absente) |
| `PUT /v1/tasks/42` | **remplacer** entièrement | 200 ou 204 |
| `PATCH /v1/tasks/42` | modifier **partiellement** | 200 + la ressource modifiée |
| `DELETE /v1/tasks/42` | supprimer | 204 |

Les URL sont des **noms au pluriel**, en minuscules, avec des tirets (`/v1/user-groups`) ; jamais de
verbe (`/v1/getTasks`, `/v1/deleteTask?id=42`). Les sous-ressources s'imbriquent sur un niveau
(`/v1/projects/7/tasks`), rarement plus.

Une action qui n'entre pas dans ce moule (« archiver », « envoyer ») se modélise soit comme un
changement d'état (`PATCH /v1/tasks/42` avec `{"archived": true}`), soit comme une sous-ressource
créée (`POST /v1/invoices/9/sendings`). C'est un choix à faire **une fois** et à appliquer partout.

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
	route := func(pattern string, status int, does string) {
		mux.HandleFunc(pattern, func(w http.ResponseWriter, r *http.Request) {
			if status == http.StatusCreated {
				w.Header().Set("Location", r.URL.Path+"/43")
			}
			w.WriteHeader(status)
			if status != http.StatusNoContent {
				fmt.Fprint(w, does)
			}
		})
	}
	// Un nom, plusieurs verbes : la même URL sert à lire, remplacer, modifier et supprimer.
	route("GET /v1/tasks", 200, "liste")
	route("POST /v1/tasks", 201, "créée")
	route("GET /v1/tasks/{id}", 200, "lue")
	route("PUT /v1/tasks/{id}", 200, "remplacée")
	route("PATCH /v1/tasks/{id}", 200, "modifiée")
	route("DELETE /v1/tasks/{id}", 204, "")
	route("GET /v1/projects/{pid}/tasks", 200, "tâches du projet") // sous-ressource
	route("POST /v1/invoices/{id}/sendings", 201, "envoi créé")    // une action devenue ressource

	for _, c := range [][2]string{
		{"GET", "/v1/tasks"}, {"POST", "/v1/tasks"}, {"GET", "/v1/tasks/42"}, {"PUT", "/v1/tasks/42"},
		{"PATCH", "/v1/tasks/42"}, {"DELETE", "/v1/tasks/42"}, {"GET", "/v1/projects/7/tasks"},
		{"POST", "/v1/invoices/9/sendings"}, {"DELETE", "/v1/tasks"},
	} {
		rec := httptest.NewRecorder()
		mux.ServeHTTP(rec, httptest.NewRequest(c[0], c[1], nil))
		fmt.Printf("%-6s %-24s %d %-18.18s %s%s\n", c[0], c[1], rec.Code, rec.Body,
			rec.Header().Get("Location"), rec.Header().Get("Allow"))
	}
}
```

Sortie :

```
GET    /v1/tasks                200 liste              
POST   /v1/tasks                201 créée              /v1/tasks/43
GET    /v1/tasks/42             200 lue                
PUT    /v1/tasks/42             200 remplacée          
PATCH  /v1/tasks/42             200 modifiée           
DELETE /v1/tasks/42             204                    
GET    /v1/projects/7/tasks     200 tâches du projet   
POST   /v1/invoices/9/sendings  201 envoi créé         /v1/invoices/9/sendings/43
DELETE /v1/tasks                405 Method Not Allowed GET, HEAD, POST
```

### Méthodes sûres et idempotentes

| Méthode | Sûre (ne modifie rien) | Idempotente (N appels = 1 appel) |
|---|---|---|
| GET, HEAD | oui | oui |
| PUT, DELETE | non | **oui** |
| POST | non | **non** |
| PATCH | non | pas forcément |

L'idempotence compte parce que **le réseau perd des réponses** : un client qui n'a pas reçu la réponse
à son `DELETE` peut le renvoyer sans risque. L'idempotence porte sur l'**effet** (la ressource est
supprimée), pas sur la réponse : un second `DELETE` peut rendre 204 ou 404. Cette leçon choisit 204, plus
simple pour un client qui réessaie. Un `POST` renvoyé crée **deux** ressources — d'où, pour les opérations sensibles
(paiement), une **clé d'idempotence** fournie par le client (`Idempotency-Key`), que le serveur mémorise
pour rejouer la même réponse (N5 L3, exercice du paiement ; niveau 10).

Chaque opération est rejouée trois fois, comme le ferait un client qui n'a pas reçu la réponse.

#### Programme complet

```go
package main

import "fmt"

type store struct {
	items map[int]string
	next  int
}

func (s *store) put(id int, v string) int { s.items[id] = v; return 200 }

func (s *store) post(v string) int { s.next++; s.items[s.next] = v; return 201 }

// del rend 404 au second appel : l'EFFET reste le même, donc DELETE reste idempotent.
func (s *store) del(id int) int {
	if _, ok := s.items[id]; !ok {
		return 404
	}
	delete(s.items, id)
	return 204
}

// appendTo est un PATCH « ajoute à la fin » : légal, mais pas idempotent.
func (s *store) appendTo(id int, v string) int { s.items[id] += v; return 200 }

func main() {
	ops := []struct {
		name string
		do   func(*store) int
	}{
		{"PUT", func(s *store) int { return s.put(1, "relire") }},
		{"DELETE", func(s *store) int { return s.del(1) }},
		{"POST", func(s *store) int { return s.post("lire") }},
		{"PATCH", func(s *store) int { return s.appendTo(1, "!") }},
	}
	for _, op := range ops {
		s := &store{items: map[int]string{1: "lire"}, next: 1}
		var codes []int
		var after1 string
		for i := range 3 {
			codes = append(codes, op.do(s))
			if i == 0 {
				after1 = fmt.Sprint(s.items)
			}
		}
		fmt.Printf("%-6s statuts %v, idempotent : %-5t %s → %s\n", op.name, codes, after1 == fmt.Sprint(s.items), after1, fmt.Sprint(s.items))
	}
}
```

Sortie :

```
PUT    statuts [200 200 200], idempotent : true  map[1:relire] → map[1:relire]
DELETE statuts [204 404 404], idempotent : true  map[] → map[]
POST   statuts [201 201 201], idempotent : false map[1:lire 2:lire] → map[1:lire 2:lire 3:lire 4:lire]
PATCH  statuts [200 200 200], idempotent : false map[1:lire!] → map[1:lire!!!]
```

### PATCH : distinguer « absent » de « zéro »

`{"done": false}` et `{}` ne veulent pas dire la même chose : le premier change `done`, le second ne
le touche pas. Décodé dans un `bool`, les deux donnent `false`. En Go, on utilise des **pointeurs**
dans la struct de décodage : `nil` = champ absent, pointeur vers `false` = valeur fournie.

Un cas à connaître : `{"done": null}` donne aussi un pointeur `nil`. Avec de simples pointeurs, « mis à `null` » et « absent » se confondent ; si l'API doit permettre d'**effacer** un champ, il faut un type qui note le passage du décodeur.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"fmt"
)

type task struct {
	Title string
	Done  bool
	Note  string
}

// field note s'il a été vu : UnmarshalJSON n'est appelée que si le champ est présent, null compris.
type field[T any] struct {
	Set, Null bool
	V         T
}

func (f *field[T]) UnmarshalJSON(b []byte) error {
	f.Set, f.Null = true, string(b) == "null"
	return json.Unmarshal(b, &f.V) // null laisse la valeur zéro
}

type patch struct {
	Title *string       `json:"title"`
	Done  *bool         `json:"done"`
	Note  field[string] `json:"note"`
}

func (p patch) apply(t task) task {
	if p.Title != nil {
		t.Title = *p.Title
	}
	if p.Done != nil {
		t.Done = *p.Done
	}
	if p.Note.Set {
		t.Note = p.Note.V // "" si null : la note est effacée
	}
	return t
}

func main() {
	before := task{"lire", true, "page 12"}
	for _, body := range []string{`{}`, `{"done":false}`, `{"done":null}`, `{"title":"relire"}`, `{"note":null}`, `{"note":"p. 40"}`} {
		var p patch
		if err := json.Unmarshal([]byte(body), &p); err != nil {
			panic(err)
		}
		fmt.Printf("%-20s done fourni : %-5t → %+v\n", body, p.Done != nil, p.apply(before))
	}
}
```

Sortie :

```
{}                   done fourni : false → {Title:lire Done:true Note:page 12}
{"done":false}       done fourni : true  → {Title:lire Done:false Note:page 12}
{"done":null}        done fourni : false → {Title:lire Done:true Note:page 12}
{"title":"relire"}   done fourni : false → {Title:relire Done:true Note:page 12}
{"note":null}        done fourni : false → {Title:lire Done:true Note:}
{"note":"p. 40"}     done fourni : false → {Title:lire Done:true Note:p. 40}
```

### Le format des réponses

- **JSON**, `Content-Type: application/json`, une convention de nommage unique (`snake_case` ou
  `camelCase`, mais une seule) ;
- les collections dans un objet (`{"items": [...]}`) plutôt qu'un tableau nu : on pourra ajouter
  `next_cursor`, `total`… sans casser les clients ;
- des tableaux **jamais `null`** (N4 L6) ;
- des dates en **RFC 3339 UTC** (N4 L4) ; des identifiants `int64` en chaîne si des clients JavaScript
  sont visés (N4 L3) ; des montants en **entiers de centimes** (N4 L3) ;
- des erreurs dans un format unique (leçon 5).

#### Programme complet

```go
package main

import (
	"encoding/json"
	"fmt"
	"time"
)

type Order struct {
	ID         int64     `json:"id,string"` // au-delà de 2^53, un nombre JavaScript perd des unités
	TotalCents int64     `json:"total_cents"`
	CreatedAt  time.Time `json:"created_at"`
	Tags       []string  `json:"tags"`
}

type list[T any] struct {
	Items      []T    `json:"items"`
	NextCursor string `json:"next_cursor,omitempty"`
}

// newList garantit [] plutôt que null.
func newList[T any](items []T, next string) list[T] {
	if items == nil {
		items = []T{}
	}
	return list[T]{items, next}
}

func show(v any) {
	b, err := json.Marshal(v)
	fmt.Println(string(b), err)
}

func main() {
	zone := time.FixedZone("UTC+2", 2*3600)
	o := Order{
		ID: 9007199254740993, TotalCents: 1999,
		CreatedAt: time.Date(2026, 3, 1, 10, 30, 0, 0, zone).UTC(), // toujours UTC en sortie
		Tags:      []string{},
	}
	show(newList([]Order{o}, "42"))
	show(newList[Order](nil, ""))
	show(list[Order]{}) // ✗ sans le constructeur

	fmt.Println("vu par un client en float64 :", int64(float64(o.ID)), "au lieu de", o.ID)
}
```

Sortie :

```
{"items":[{"id":"9007199254740993","total_cents":1999,"created_at":"2026-03-01T08:30:00Z","tags":[]}],"next_cursor":"42"} <nil>
{"items":[]} <nil>
{"items":null} <nil>
vu par un client en float64 : 9007199254740992 au lieu de 9007199254740993
```

### Pagination : décalage contre curseur

**Décalage** (`?offset=40&limit=20`) : simple, mais lent sur de grandes tables (la base parcourt les 40
premières lignes pour les jeter, niveau 8), et **instable** — si une ligne est insérée ou supprimée
entre deux pages, le client voit un élément en double ou en saute un.

**Curseur** (`?cursor=…&limit=20`) : le serveur rend avec chaque page un jeton opaque qui désigne
« après le dernier élément vu » (ici l'identifiant, souvent encodé en base64 pour rester opaque). La
page suivante commence **après** ce point : stable sous insertion, et efficace en base (un `WHERE id >
?` indexé). C'est le choix par défaut pour une API publique.

Toujours **borner** `limit` (ici 1 à 100) : sans borne, un client demande un million d'éléments.

La liste est triée du plus récent au plus ancien ; un élément est **inséré** entre deux pages. (La suppression est le sujet de l'exercice E4.)

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
)

// Les identifiants, du plus récent au plus ancien.
func byOffset(ids []int, offset, limit int) []int {
	lo := min(offset, len(ids))
	return ids[lo:min(lo+limit, len(ids))]
}

// before : curseur, « les éléments d'identifiant plus petit que celui-ci ». 0 = début.
func byCursor(ids []int, before, limit int) []int {
	i := 0
	if before > 0 {
		i = slices.IndexFunc(ids, func(id int) bool { return id < before })
		if i < 0 {
			return nil
		}
	}
	return ids[i:min(i+limit, len(ids))]
}

func main() {
	const limit = 3
	ids := []int{6, 5, 4, 3, 2, 1}
	p1 := byOffset(ids, 0, limit)
	c1 := byCursor(ids, 0, limit)

	ids = slices.Insert(slices.Clone(ids), 0, 7) // une nouveauté arrive entre les deux pages

	fmt.Println("décalage :", p1, byOffset(ids, limit, limit), "← 4 est rendu deux fois")
	fmt.Println("curseur  :", c1, byCursor(ids, c1[limit-1], limit))

	fmt.Println("suite    :", byCursor(ids, 1, limit), "fin de liste")
	fmt.Println("limit demandée 1000000 → retenue", min(1000000, 100))
}
```

Sortie :

```
décalage : [6 5 4] [4 3 2] ← 4 est rendu deux fois
curseur  : [6 5 4] [3 2 1]
suite    : [] fin de liste
limit demandée 1000000 → retenue 100
```

### Filtrer, trier, choisir les champs

Par paramètres de requête, sur une liste **blanche** : `?done=false`, `?sort=-created_at`. Ne jamais
passer un paramètre de tri ou de filtre tel quel à une requête SQL (injection, niveau 8).

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"maps"
	"net/url"
	"slices"
	"strings"
)

type task struct {
	ID      int
	Title   string
	Created int
}

// La liste blanche : seules ces clés existent. Une clé inconnue est refusée, jamais transmise.
var sorters = map[string]func(a, b task) int{
	"created_at": func(a, b task) int { return cmp.Compare(a.Created, b.Created) },
	"title":      func(a, b task) int { return strings.Compare(a.Title, b.Title) },
}

func sortTasks(ts []task, spec string) error {
	key, desc := strings.CutPrefix(spec, "-")
	compare, ok := sorters[key]
	if !ok {
		return fmt.Errorf("sort : %q inconnu, valeurs possibles %v", key, slices.Sorted(maps.Keys(sorters)))
	}
	slices.SortFunc(ts, func(a, b task) int {
		c := compare(a, b)
		if desc {
			c = -c
		}
		return cmp.Or(c, cmp.Compare(a.ID, b.ID)) // départage : ordre stable d'une page à l'autre
	})
	return nil
}

func main() {
	tasks := []task{{1, "lire", 30}, {2, "écrire", 10}, {3, "cuire", 30}}
	for _, raw := range []string{"sort=title", "sort=-created_at", "sort=password", "sort=id;drop"} {
		q, err := url.ParseQuery(raw)
		if err != nil {
			fmt.Println(raw, "→ 400 :", err)
			continue
		}
		if err := sortTasks(tasks, q.Get("sort")); err != nil {
			fmt.Println(raw, "→ 400 :", err)
			continue
		}
		fmt.Println(raw, "→", tasks)
	}
}
```

Sortie :

```
sort=title → [{3 cuire 30} {1 lire 30} {2 écrire 10}]
sort=-created_at → [{1 lire 30} {3 cuire 30} {2 écrire 10}]
sort=password → 400 : sort : "password" inconnu, valeurs possibles [created_at title]
sort=id;drop → 400 : invalid semicolon separator in query
```

### Versionner

Une API publique change. Les changements **compatibles** (ajouter un champ dans une réponse, un
paramètre facultatif, une route) ne cassent personne — à condition que les clients ignorent les champs
inconnus. Les changements **incompatibles** (renommer ou supprimer un champ, changer un type ou un
statut) exigent une **nouvelle version** :

- par le chemin : `/v1/tasks`, `/v2/tasks` — le plus simple et le plus visible ;
- par un en-tête (`Accept: application/vnd.exemple.v2+json`) — plus « pur », plus difficile à tester
  et à déboguer.

On garde l'ancienne version le temps que les clients migrent, en l'annonçant dépréciée (en-têtes
`Deprecation` et `Sunset`). Le niveau 13 (leçon 6) traite la compatibilité dans la durée.

Le même vieux client, face à trois évolutions du serveur.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"fmt"
)

// Ce que connaît un client écrit au début de la v1.
type oldTask struct {
	ID   int    `json:"id"`
	Name string `json:"name"`
}

func main() {
	for _, c := range []struct{ change, body string }{
		{"origine", `{"id":1,"name":"lire"}`},
		{"champ ajouté", `{"id":1,"name":"lire","due":"2026-05-01"}`},
		{"champ renommé", `{"id":1,"title":"lire"}`},
		{"type changé", `{"id":"1","name":"lire"}`},
	} {
		var t oldTask
		err := json.Unmarshal([]byte(c.body), &t)
		verdict := "compatible"
		switch {
		case err != nil:
			verdict = "incompatible : " + err.Error()
		case t.Name == "":
			verdict = "incompatible, et SANS erreur : le nom est vide"
		}
		fmt.Printf("%-13s %s\n", c.change, verdict)
	}
}
```

Sortie :

```
origine       compatible
champ ajouté  compatible
champ renommé incompatible, et SANS erreur : le nom est vide
type changé   incompatible : json: cannot unmarshal string into Go struct field oldTask.id of type int
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : tasks/api.go
// Package tasks expose une ressource REST /v1/tasks.
package tasks

import (
	"cmp"
	"encoding/json"
	"fmt"
	"net/http"
	"slices"
	"strconv"
	"sync"
)

type Task struct {
	ID    int    `json:"id"`
	Title string `json:"title"`
	Done  bool   `json:"done"`
}

// Page : une liste paginée par CURSEUR. next_cursor est vide sur la dernière page.
type Page struct {
	Items      []Task `json:"items"`
	NextCursor string `json:"next_cursor,omitempty"`
}

type API struct {
	mu    sync.Mutex
	tasks map[int]Task // protégé par mu
	next  int
	mux   *http.ServeMux
}

func New() *API {
	a := &API{tasks: map[int]Task{}, next: 1, mux: http.NewServeMux()}
	a.mux.HandleFunc("GET /v1/tasks", a.list)
	a.mux.HandleFunc("POST /v1/tasks", a.create)
	a.mux.HandleFunc("GET /v1/tasks/{id}", a.get)
	a.mux.HandleFunc("PATCH /v1/tasks/{id}", a.patch)
	a.mux.HandleFunc("DELETE /v1/tasks/{id}", a.delete)
	return a
}

func (a *API) ServeHTTP(w http.ResponseWriter, r *http.Request) { a.mux.ServeHTTP(w, r) }

func writeJSON(w http.ResponseWriter, status int, v any) {
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	json.NewEncoder(w).Encode(v)
}

func decode(w http.ResponseWriter, r *http.Request, v any) bool {
	dec := json.NewDecoder(http.MaxBytesReader(w, r.Body, 1<<16))
	dec.DisallowUnknownFields()
	if err := dec.Decode(v); err != nil {
		http.Error(w, "JSON invalide : "+err.Error(), http.StatusBadRequest)
		return false
	}
	return true
}

func pathID(w http.ResponseWriter, r *http.Request) (int, bool) {
	id, err := strconv.Atoi(r.PathValue("id"))
	if err != nil || id < 1 {
		http.Error(w, "identifiant invalide", http.StatusBadRequest)
		return 0, false
	}
	return id, true
}

// GET /v1/tasks?limit=2&cursor=3&done=false
func (a *API) list(w http.ResponseWriter, r *http.Request) {
	q := r.URL.Query()
	limit := 20
	if s := q.Get("limit"); s != "" {
		n, err := strconv.Atoi(s)
		if err != nil || n < 1 || n > 100 {
			http.Error(w, "limit : entier de 1 à 100", http.StatusBadRequest)
			return
		}
		limit = n
	}
	after := 0 // le curseur est l'id de la dernière tâche de la page précédente
	if s := q.Get("cursor"); s != "" {
		n, err := strconv.Atoi(s)
		if err != nil || n < 0 {
			http.Error(w, "cursor invalide", http.StatusBadRequest)
			return
		}
		after = n
	}
	filter := q.Get("done") // "", "true" ou "false"

	a.mu.Lock()
	var all []Task
	for _, t := range a.tasks {
		if t.ID > after && (filter == "" || strconv.FormatBool(t.Done) == filter) {
			all = append(all, t)
		}
	}
	a.mu.Unlock()
	slices.SortFunc(all, func(x, y Task) int { return cmp.Compare(x.ID, y.ID) })

	page := Page{Items: []Task{}} // jamais null (N4 L6)
	if len(all) > limit {
		page.Items = all[:limit]
		page.NextCursor = strconv.Itoa(all[limit-1].ID)
	} else if all != nil {
		page.Items = all
	}
	writeJSON(w, http.StatusOK, page)
}

func (a *API) create(w http.ResponseWriter, r *http.Request) {
	var in struct {
		Title string `json:"title"`
	}
	if !decode(w, r, &in) {
		return
	}
	if in.Title == "" {
		http.Error(w, "title requis", http.StatusUnprocessableEntity)
		return
	}
	a.mu.Lock()
	t := Task{ID: a.next, Title: in.Title}
	a.tasks[t.ID] = t
	a.next++
	a.mu.Unlock()
	w.Header().Set("Location", fmt.Sprintf("/v1/tasks/%d", t.ID))
	writeJSON(w, http.StatusCreated, t)
}

func (a *API) get(w http.ResponseWriter, r *http.Request) {
	id, ok := pathID(w, r)
	if !ok {
		return
	}
	a.mu.Lock()
	t, found := a.tasks[id]
	a.mu.Unlock()
	if !found {
		http.Error(w, "tâche introuvable", http.StatusNotFound)
		return
	}
	writeJSON(w, http.StatusOK, t)
}

// PATCH : mise à jour PARTIELLE. Des pointeurs distinguent « absent » de « valeur zéro ».
func (a *API) patch(w http.ResponseWriter, r *http.Request) {
	id, ok := pathID(w, r)
	if !ok {
		return
	}
	var in struct {
		Title *string `json:"title"`
		Done  *bool   `json:"done"`
	}
	if !decode(w, r, &in) {
		return
	}
	if in.Title != nil && *in.Title == "" {
		http.Error(w, "title ne peut pas être vide", http.StatusUnprocessableEntity)
		return
	}
	a.mu.Lock()
	t, found := a.tasks[id]
	if found {
		if in.Title != nil {
			t.Title = *in.Title
		}
		if in.Done != nil {
			t.Done = *in.Done
		}
		a.tasks[id] = t
	}
	a.mu.Unlock() // avant d'écrire la réponse : pas d'E/S réseau sous verrou (N6 L6)
	if !found {
		http.Error(w, "tâche introuvable", http.StatusNotFound)
		return
	}
	writeJSON(w, http.StatusOK, t)
}

// DELETE est idempotent ; on choisit de rendre 204 même si la tâche est déjà supprimée.
func (a *API) delete(w http.ResponseWriter, r *http.Request) {
	id, ok := pathID(w, r)
	if !ok {
		return
	}
	a.mu.Lock()
	delete(a.tasks, id)
	a.mu.Unlock()
	w.WriteHeader(http.StatusNoContent)
}
```

```go
// Fichier : tasks/api_test.go
package tasks

import (
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
)

func call(t *testing.T, h http.Handler, method, target, body string) (int, string) {
	t.Helper()
	rec := httptest.NewRecorder()
	h.ServeHTTP(rec, httptest.NewRequest(method, target, strings.NewReader(body)))
	return rec.Code, rec.Body.String()
}

func TestTasksAPI(t *testing.T) {
	a := New()
	for _, title := range []string{"lire", "écrire", "relire"} {
		if code, _ := call(t, a, "POST", "/v1/tasks", `{"title":"`+title+`"}`); code != 201 {
			t.Fatalf("POST %s : %d", title, code)
		}
	}
	steps := []struct {
		method, target, body string
		wantCode             int
		wantBody             string
	}{
		{"GET", "/v1/tasks?limit=2", "", 200,
			`{"items":[{"id":1,"title":"lire","done":false},{"id":2,"title":"écrire","done":false}],"next_cursor":"2"}`},
		{"GET", "/v1/tasks?limit=2&cursor=2", "", 200, `{"items":[{"id":3,"title":"relire","done":false}]}`},
		{"PATCH", "/v1/tasks/2", `{"done":true}`, 200, `{"id":2,"title":"écrire","done":true}`},
		{"GET", "/v1/tasks?done=true", "", 200, `{"items":[{"id":2,"title":"écrire","done":true}]}`},
		{"PATCH", "/v1/tasks/2", `{"title":""}`, 422, "title ne peut pas être vide"},
		{"GET", "/v1/tasks?limit=0", "", 400, "limit : entier de 1 à 100"},
		{"DELETE", "/v1/tasks/1", "", 204, ""},
		{"DELETE", "/v1/tasks/1", "", 204, ""},
		{"GET", "/v1/tasks/1", "", 404, "tâche introuvable"},
		{"GET", "/v1/tasks?cursor=99", "", 200, `{"items":[]}`},
	}
	for _, s := range steps {
		code, body := call(t, a, s.method, s.target, s.body)
		if code != s.wantCode || strings.TrimSpace(body) != s.wantBody {
			t.Errorf("%s %s = %d %s\nattendu %d %s", s.method, s.target, code, body, s.wantCode, s.wantBody)
		}
	}
}
```

`go test -race ./tasks` passe : le test est une **conversation** avec l'API, étape par étape, qui sert
aussi de documentation de son comportement.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `/v1/` dans toutes les routes | Version dès le premier jour : ajouter `/v2/` plus tard ne casse rien. |
| `POST` → 201 + `Location` + la tâche | Le client connaît immédiatement l'identifiant et l'URL de ce qu'il a créé. |
| `Page{Items: []Task{}}` | La liste vide s'encode `[]`, jamais `null`. |
| Curseur = dernier `id` de la page | `next_cursor` absent (`omitempty`) sur la dernière page : le client sait qu'il a fini. |
| Tri par `id` avant de couper | Sans ordre stable, la pagination n'a pas de sens (les maps sont non ordonnées, N1 L7). |
| `limit` borné à 100 | Un client ne peut pas demander tout d'un coup. |
| `PATCH` avec `*string` et `*bool` | `{"done":true}` ne touche pas au titre ; `{"title":""}` est **refusé** (422), alors qu'avec un `string` on ne saurait pas s'il a été fourni. |
| `DELETE` deux fois → 204 deux fois | Idempotence : le client peut réessayer sans crainte. |
| `decode` avec `MaxBytesReader` et `DisallowUnknownFields` | Chaque route d'écriture lit son corps de la même façon (leçon 2). |

## Erreurs fréquentes

1. **Des verbes dans les URL** (`/getTasks`, `/tasks/delete`).
2. **`POST` pour tout**, y compris la lecture.
3. **`200` pour une création**, ou sans `Location`.
4. **`DELETE` qui rend 404** au second appel, sans le documenter : permis par HTTP, mais un client qui
   réessaie doit savoir que ce 404 veut dire « déjà supprimé ».
5. **`PATCH` avec des types valeur** : impossible de distinguer « absent » de « zéro ».
6. **Pagination par décalage** sur de grandes collections, ou **sans borne** sur `limit`.
7. **Tableau JSON nu** en réponse de liste : impossible d'ajouter des métadonnées.
8. **Renommer un champ** dans une version publiée.
9. **Pas de version** dans l'URL de départ.

Erreur 7 : le jour où il faut ajouter `next_cursor`, le tableau nu ne laisse aucune place.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"fmt"
)

func main() {
	// Le client de la première API lit un tableau nu…
	var ids []int
	fmt.Println(json.Unmarshal([]byte(`[1,2]`), &ids), ids)
	// … et casse quand le serveur doit l'envelopper.
	fmt.Println(json.Unmarshal([]byte(`{"items":[1,2],"next_cursor":"2"}`), &ids))

	// Enveloppée dès le départ, la liste accepte l'ajout : le vieux client l'ignore.
	var page struct {
		Items []int `json:"items"`
	}
	fmt.Println(json.Unmarshal([]byte(`{"items":[1,2],"next_cursor":"2"}`), &page), page.Items)
}
```

Sortie :

```
<nil> [1 2]
json: cannot unmarshal object into Go value of type []int
<nil> [1 2]
```

## Bonnes pratiques Go

- Une route par couple méthode + ressource, avec les motifs 1.22+.
- Une struct d'entrée par opération (création, modification), distincte de la struct de sortie.
- Des fonctions communes (`writeJSON`, `decode`, `pathID`) pour un comportement uniforme.
- Un test « conversation » par ressource, qui documente le contrat.
- Écrire la spécification (OpenAPI) ou au minimum un tableau des routes, statuts et formats.

Pourquoi une struct d'entrée distincte : si l'on décode directement dans la struct stockée, le client peut écrire des champs qui ne le regardent pas.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"fmt"
	"io"
	"strings"
)

type User struct { // la ressource, telle que stockée
	ID    int    `json:"id"`
	Name  string `json:"name"`
	Admin bool   `json:"admin"`
}

type createUser struct { // ce que le client a le droit de fournir
	Name string `json:"name"`
}

// decode est commune à toutes les routes : même rigueur partout.
func decode[T any](r io.Reader) (T, error) {
	var v T
	dec := json.NewDecoder(r)
	dec.DisallowUnknownFields()
	err := dec.Decode(&v)
	return v, err
}

func main() {
	const body = `{"name":"mallory","admin":true}`

	bad, err := decode[User](strings.NewReader(body))
	fmt.Printf("struct unique    : %+v %v\n", bad, err)

	in, err := decode[createUser](strings.NewReader(body))
	fmt.Printf("struct d'entrée  : %+v %v\n", in, err)

	in, err = decode[createUser](strings.NewReader(`{"name":"awa"}`))
	fmt.Printf("créé             : %+v %v\n", User{ID: 1, Name: in.Name}, err)
}
```

Sortie :

```
struct unique    : {ID:0 Name:mallory Admin:true} <nil>
struct d'entrée  : {Name:mallory} json: unknown field "admin"
créé             : {ID:1 Name:awa Admin:false} <nil>
```

## Ce que je dois retenir

- Ressources au pluriel, méthodes HTTP comme verbes ; pas de verbe dans l'URL.
- GET/PUT/DELETE idempotents ; POST non (clé d'idempotence si nécessaire).
- 201 + `Location` à la création, 204 à la suppression, 404 / 409 / 422 selon le cas.
- PATCH : pointeurs pour distinguer absent et zéro.
- Pagination par **curseur**, `limit` borné, réponses enveloppées (`{"items": …}`).
- Versionner (`/v1/`) ; n'ajouter que des changements compatibles dans une version.

---

➡️ [Exercices](exercices.md)
