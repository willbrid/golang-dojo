# Leçon 7 — Monolithe modulaire et microservices

> « Faut-il des microservices ? » est souvent posé trop tôt, et pour de mauvaises raisons. Un appel de
> fonction coûte quelques nanosecondes et ne tombe jamais en panne ; le même appel à travers
> le réseau coûte des dizaines de microsecondes, peut échouer de mille façons, et oblige à versionner une
> API. Cette leçon défend un défaut raisonnable — le **monolithe modulaire** : un seul binaire, découpé en
> modules aux frontières **vérifiées** — et donne les critères qui justifient d'en extraire un service.

## Objectifs

1. Découper un monolithe en modules : une API publique par module, des détails dans `internal/`.
2. Laisser le compilateur et les tests **vérifier** les frontières.
3. Isoler les données de chaque module.
4. Mesurer ce que coûte une frontière réseau.
5. Savoir quand extraire un module en service, et comment préparer l'extraction.

## Explication

### Le monolithe modulaire

Un seul programme, un seul déploiement, mais découpé en **modules** qui correspondent aux contextes bornés
de la leçon 6 (catalogue, prêt, adhérents, facturation…). Chaque module :

- expose une **API publique** (un paquet, ici `catalog`) : les seuls types et fonctions que les autres
  modules ont le droit d'utiliser ;
- cache tout le reste dans `catalog/internal/…` ;
- **possède ses données** : ses tables (idéalement un schéma PostgreSQL par module), que les autres ne lisent
  ni n'écrivent jamais directement ;
- communique avec les autres par leur API publique (appels de fonction) ou par **événements** (leçon 8).

On obtient l'essentiel des bénéfices d'une architecture de services (équipes et code indépendants,
frontières claires, possibilité d'extraction future) **sans** leurs coûts (réseau, déploiements
coordonnés, transactions distribuées).

Deux modules dans un seul binaire : `billing` ne connaît de `members` que son API publique, et chacun possède ses données.

#### Programme complet

```go
// Fichier : members/members.go
// Package members : l'API publique du module « adhérents ».
package members

import "errors"

var ErrUnknown = errors.New("adhérent inconnu")

// Info est le type PUBLIÉ : ce que les autres modules ont le droit de savoir.
type Info struct {
	Name  string
	Child bool
}

type record struct { // interne : l'adresse n'intéresse personne d'autre
	Info
	address string
}

type Module struct{ data map[string]record }

func New() *Module {
	return &Module{map[string]record{
		"ada": {Info{"Ada", false}, "12 rue des Lilas"},
		"tim": {Info{"Tim", true}, "3 place du Marché"},
	}}
}

func (m *Module) Lookup(id string) (Info, error) {
	r, ok := m.data[id]
	if !ok {
		return Info{}, ErrUnknown
	}
	return r.Info, nil
}
```

```go
// Fichier : billing/billing.go
// Package billing : le module « facturation ». Il possède les montants dus.
package billing

import (
	"fmt"

	"exemple/members"
)

type directory interface {
	Lookup(id string) (members.Info, error)
}

type Module struct {
	dir directory
	due map[string]int // centimes
}

func New(d directory) *Module { return &Module{dir: d, due: map[string]int{}} }

// Fine : 20 centimes par jour, gratuit pour les enfants.
func (m *Module) Fine(id string, days int) (string, error) {
	who, err := m.dir.Lookup(id) // un appel de fonction : ni délai, ni panne, ni version d'API
	if err != nil {
		return "", fmt.Errorf("facturer %q : %w", id, err)
	}
	if !who.Child {
		m.due[id] += 20 * days
	}
	return fmt.Sprintf("%s doit %d centimes", who.Name, m.due[id]), nil
}
```

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/billing"
	"exemple/members"
)

func main() {
	b := billing.New(members.New()) // l'assemblage : un seul endroit, un seul processus
	for _, id := range []string{"ada", "tim", "ada", "zoé"} {
		fmt.Println(b.Fine(id, 3))
	}
	// members.New().data["ada"] = members.Info{} // ERREUR : cannot refer to unexported field data
}
```

Sortie :

```
Ada doit 60 centimes <nil>
Tim doit 0 centimes <nil>
Ada doit 120 centimes <nil>
 facturer "zoé" : adhérent inconnu
```

### `internal/` : une frontière que le compilateur garde

En Go, un paquet dont le chemin contient `internal` ne peut être importé que par le code situé **sous le
parent** de ce `internal` (N2 L8). `exemple/catalog/internal/store` est importable par `exemple/catalog`
et ses sous-paquets, **pas** par `exemple/lending`. Mesuré :

```
package exemple/lending
	lending/hack.go:3:8: use of internal package exemple/catalog/internal/store not allowed
```

C'est un outil d'architecture de premier ordre, propre à Go : la frontière n'est pas une convention que
chacun doit respecter, c'est une erreur de compilation.

Ce qu'`internal/` ne garde **pas** : les imports entre APIs publiques (le prêt peut importer `catalog`,
et le catalogue `lending`, sans cycle direct) ni l'accès aux tables d'un autre module. Pour ces règles-là,
un **test d'architecture** (`go list -deps`, comme au défi de la leçon 6) et, côté base, des **droits**
(un rôle PostgreSQL par module, qui n'a accès qu'à son schéma).

Le même import, écrit à deux endroits : autorisé sous le parent de `internal`, refusé ailleurs.

#### Programme complet

```go
// Fichier : catalog/internal/index/index.go
package index

func Find(q string) string { return "résultat pour " + q }
```

```go
// Fichier : catalog/admin/admin.go
// Package admin est SOUS catalog/ : il a le droit.
package admin

import "exemple/catalog/internal/index"

func Reindex() string { return index.Find("tout") }
```

```go
// Fichier : catalog/catalog.go
package catalog

import "exemple/catalog/internal/index"

func Search(q string) string { return index.Find(q) }
```

```go
// Fichier : cmd/ok/main.go
package main

import (
	"fmt"

	"exemple/catalog"
	"exemple/catalog/admin"
)

func main() { fmt.Println(catalog.Search("nana"), "|", admin.Reindex()) }
```

```go
// Fichier : cmd/interdit/main.go
package main

import (
	"fmt"

	"exemple/catalog/internal/index" // hors de catalog/ : refusé
)

func main() { fmt.Println(index.Find("nana")) }
```

Sortie :

```
$ go run ./cmd/ok
résultat pour nana | résultat pour tout
$ go build ./cmd/interdit
package exemple/cmd/interdit
	cmd/interdit/main.go:6:2: use of internal package exemple/catalog/internal/index not allowed
```

### Les données appartiennent au module

La règle la plus importante, et la plus souvent violée : **un module ne lit pas les tables d'un autre**.
Une jointure SQL entre `lending.loans` et `catalog.works` couple les deux modules plus sûrement que
n'importe quel import : on ne peut plus changer le schéma du catalogue sans casser le prêt, ni extraire
le catalogue sans réécrire la requête. Les alternatives : appeler l'API du module, ou garder dans le
module consommateur une **copie** des données dont il a besoin, tenue à jour par événements (leçon 8).

Deuxième solution du texte : la **copie locale**. Le prêt garde les titres dont il a besoin et les met à jour quand le catalogue annonce un changement. Lecture immédiate, même catalogue arrêté ; en échange, un court retard est possible.

#### Programme complet

```go
package main

import "fmt"

// ----- module catalogue : propriétaire des titres -----

type TitleChanged struct{ ISBN, Title string } // ce que le module PUBLIE

type Catalog struct {
	titles map[string]string
	subs   []func(TitleChanged)
}

func (c *Catalog) Subscribe(f func(TitleChanged)) {
	for isbn, t := range c.titles { // rattrapage : l'abonné part d'un état complet
		f(TitleChanged{isbn, t})
	}
	c.subs = append(c.subs, f)
}

func (c *Catalog) Rename(isbn, title string) {
	c.titles[isbn] = title
	for _, f := range c.subs {
		f(TitleChanged{isbn, title})
	}
}

// ----- module prêt : sa copie, dans SES données -----

type Lending struct {
	titles map[string]string // copie partielle, en lecture seule du point de vue métier
	queue  []TitleChanged    // reçus, pas encore appliqués : le « à terme » de la cohérence
}

func (l *Lending) On(e TitleChanged) { l.queue = append(l.queue, e) }

func (l *Lending) Apply() {
	for _, e := range l.queue {
		l.titles[e.ISBN] = e.Title // idempotent : rejouer le même événement ne change rien
	}
	l.queue = nil
}

func (l *Lending) Receipt(isbn string) string { return "emprunt de « " + l.titles[isbn] + " »" }

func main() {
	cat := &Catalog{titles: map[string]string{"1": "La Peste"}}
	lend := &Lending{titles: map[string]string{}}
	cat.Subscribe(lend.On)
	lend.Apply()
	fmt.Println(lend.Receipt("1")) // aucun appel au catalogue

	cat.Rename("1", "La Peste (édition annotée)")
	fmt.Println("avant application :", lend.Receipt("1"))
	lend.Apply()
	fmt.Println("après             :", lend.Receipt("1"))
}
```

Sortie :

```
emprunt de « La Peste »
avant application : emprunt de « La Peste »
après             : emprunt de « La Peste (édition annotée) »
```

### Ce que coûte une frontière réseau

L'exemple consomme le **même** module catalogue de deux façons : par appel de fonction, et par HTTP sur la
machine locale (le meilleur cas réseau possible). Mesuré :

| Assemblage | Temps par reçu | Allocations |
|---|---|---|
| en mémoire | ≈ 190 à 240 ns | 3 |
| HTTP local | ≈ 80 à 90 µs (≈ 400 fois plus) | 83 |

Et ce n'est que la partie mesurable. Une frontière réseau ajoute aussi :

- des **pannes partielles** : le service est tombé, lent, ou répond une fois sur deux (`connection
  refused` dans l'exemple — une erreur qui n'existait pas en mémoire) ; il faut délais, réessais,
  disjoncteurs (leçon 9) ;
- la perte des **transactions** : deux modules en mémoire partagent une transaction ; deux services
  non. La cohérence devient « à terme », par événements et compensations (leçon 8) ;
- le **versionnement** d'API : on ne déploie plus les deux côtés ensemble (N7 L4, niveau 13) ;
- l'**observabilité** distribuée : une requête traverse plusieurs processus (leçon 10) ;
- l'**exploitation** : un déploiement, une configuration, une surveillance de plus par service.

Au-delà du temps, ce que l'appelant doit désormais traiter : trois pannes qui n'existent pas dans un appel de fonction, dont une **ambiguë**. Quand le délai expire, l'opération a peut-être eu lieu.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"net"
	"net/http"
	"net/http/httptest"
	"sync/atomic"
	"time"
)

type Counter struct{ n atomic.Int64 }

func (c *Counter) Reserve() { c.n.Add(1) } // en mémoire : fait, ou pas appelé

func call(ctx context.Context, url string) error {
	req, err := http.NewRequestWithContext(ctx, http.MethodPost, url, nil)
	if err != nil {
		return err
	}
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return fmt.Errorf("statut %d", resp.StatusCode)
	}
	return nil
}

func main() {
	var c Counter
	c.Reserve()
	fmt.Println("en mémoire :", c.n.Load())

	var delay atomic.Int64
	release := make(chan struct{})
	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, _ *http.Request) {
		if delay.Load() == 2 {
			http.Error(w, "surcharge", http.StatusServiceUnavailable)
			return
		}
		c.Reserve() // le travail est fait…
		if delay.Load() == 1 {
			<-release // …mais la réponse tarde
		}
	}))

	delay.Store(1)
	ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
	err := call(ctx, srv.URL)
	cancel()
	fmt.Println("lent       :", errors.Is(err, context.DeadlineExceeded), "| réservations :", c.n.Load(), "← faite, malgré l'erreur")
	close(release)

	delay.Store(2)
	fmt.Println("surchargé  :", call(context.Background(), srv.URL))

	srv.Close()
	err = call(context.Background(), srv.URL)
	var op *net.OpError
	fmt.Println("arrêté     :", errors.As(err, &op) && op.Op == "dial")
}
```

Sortie :

```
en mémoire : 1
lent       : true | réservations : 2 ← faite, malgré l'erreur
surchargé  : statut 503
arrêté     : true
```

### Quand extraire un service

Des raisons qui tiennent :

- un module a des **besoins de ressources** très différents (calcul intensif, mémoire énorme) et doit
  être mis à l'échelle seul ;
- une **équipe** distincte possède le module, avec son propre rythme de déploiement, et le couplage de
  déploiement coûte réellement ;
- un **besoin d'isolation** : sécurité (paiements, données de santé), tolérance aux pannes (un module
  fragile ne doit pas faire tomber le reste) ;
- une **technologie** différente est réellement nécessaire.

Des raisons qui ne tiennent pas : « c'est moderne », « pour que le code soit propre » (les modules le
font), « pour scaler » sans mesure, « une équipe par service » quand il n'y a qu'une équipe.

Le monolithe modulaire **prépare** l'extraction : si les modules communiquent par des interfaces
déclarées côté consommateur (leçon 4) et ne partagent pas de tables, extraire un module revient à écrire
un adaptateur HTTP ou gRPC côté fournisseur et un client côté consommateur — et à **changer
l'assemblage** dans `main`. L'exemple le montre : le module de prêt ne change pas d'une ligne.

Le jour de l'extraction, un réglage choisit l'assemblage. Le client retraduit le 404 dans l'erreur du module : pour l'appelant, rien n'a changé, pas même `errors.Is`.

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
	"time"
)

var ErrUnknown = errors.New("œuvre inconnue")

type titles interface { // déclarée par le consommateur
	Title(ctx context.Context, isbn string) (string, error)
}

// 1. Le module, en mémoire.
type local map[string]string

func (l local) Title(_ context.Context, isbn string) (string, error) {
	t, ok := l[isbn]
	if !ok {
		return "", ErrUnknown
	}
	return t, nil
}

// 2. L'adaptateur du fournisseur : le même module, derrière HTTP.
func serve(l local) http.Handler {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /works/{isbn}", func(w http.ResponseWriter, r *http.Request) {
		t, err := l.Title(r.Context(), r.PathValue("isbn"))
		if err != nil {
			http.Error(w, err.Error(), http.StatusNotFound)
			return
		}
		io.WriteString(w, t)
	})
	return mux
}

// 3. Le client du consommateur.
type remote struct {
	base string
	http *http.Client
}

func (c remote) Title(ctx context.Context, isbn string) (string, error) {
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, c.base+"/works/"+url.PathEscape(isbn), nil)
	if err != nil {
		return "", err
	}
	resp, err := c.http.Do(req)
	if err != nil {
		return "", err
	}
	defer resp.Body.Close()
	switch resp.StatusCode {
	case http.StatusOK:
		b, err := io.ReadAll(io.LimitReader(resp.Body, 1<<10))
		return string(b), err
	case http.StatusNotFound:
		return "", ErrUnknown // l'erreur du métier, pas celle du protocole
	default:
		return "", fmt.Errorf("catalogue : statut %d", resp.StatusCode)
	}
}

// L'assemblage : la SEULE ligne de code qui change est ici.
func assemble(catalogURL string, data local) titles {
	if catalogURL == "" {
		return data
	}
	return remote{catalogURL, &http.Client{Timeout: 2 * time.Second}}
}

func receipt(src titles, isbn string) string { // le consommateur, inchangé
	t, err := src.Title(context.Background(), isbn)
	if errors.Is(err, ErrUnknown) {
		return "ISBN " + isbn
	}
	if err != nil {
		return "erreur : " + err.Error()
	}
	return t
}

func main() {
	data := local{"1": "La Peste"}
	srv := httptest.NewServer(serve(data))
	defer srv.Close()
	for _, u := range []string{"", srv.URL} {
		src := assemble(u, data)
		fmt.Printf("%-12T %s | %s\n", src, receipt(src, "1"), receipt(src, "2"))
	}
}
```

Sortie :

```
main.local   La Peste | ISBN 2
main.remote  La Peste | ISBN 2
```

### Quand ne pas le faire

- **Un module par entité** (`users`, `books`, `loans` séparés alors qu'ils forment un seul contexte) : des
  appels incessants entre modules pour la moindre opération.
- **Des microservices dès le départ** pour un produit dont on ne connaît pas encore les frontières : elles
  bougeront, et déplacer une frontière entre services coûte bien plus qu'entre paquets.
- **Un monolithe « modulaire » qui partage ses tables** : il a le couplage du monolithe et la complexité
  des modules.

Un module par entité : afficher une seule ligne demande un appel par entité et par emprunt. Le même travail dans un seul module « prêt » tient en un appel.

#### Programme complet

```go
package main

import "fmt"

var calls int // appels qui traversent une frontière de module

type users struct{ m map[int]string }
type books struct{ m map[int]string }
type loans struct{ rows [][2]int }

func (u users) Name(id int) string  { calls++; return u.m[id] }
func (b books) Title(id int) string { calls++; return b.m[id] }
func (l loans) All() [][2]int       { calls++; return l.rows }

func bySmallModules(u users, b books, l loans) (out []string) {
	for _, r := range l.All() {
		out = append(out, u.Name(r[0])+" : "+b.Title(r[1]))
	}
	return out
}

// Un seul contexte : les trois données vivent ensemble, une seule question est posée.
type lending struct {
	u users
	b books
	l loans
}

func (x lending) Lines() (out []string) {
	calls++
	for _, r := range x.l.rows {
		out = append(out, x.u.m[r[0]]+" : "+x.b.m[r[1]])
	}
	return out
}

func main() {
	u := users{map[int]string{1: "ada", 2: "bob"}}
	b := books{map[int]string{1: "Nana", 2: "Germinal", 3: "L'Argent"}}
	l := loans{[][2]int{{1, 1}, {1, 2}, {2, 3}}}

	lines := bySmallModules(u, b, l)
	fmt.Println(lines, "→ appels :", calls)
	calls = 0
	lines = lending{u, b, l}.Lines()
	fmt.Println(lines, "→ appels :", calls)
	fmt.Println("pour 100 lignes : 201 contre 1 ; à travers un réseau, la différence se compte en dizaines de ms")
}
```

Sortie :

```
[ada : Nana ada : Germinal bob : L'Argent] → appels : 7
[ada : Nana ada : Germinal bob : L'Argent] → appels : 1
pour 100 lignes : 201 contre 1 ; à travers un réseau, la différence se compte en dizaines de ms
```

## Exemple

Deux modules : le catalogue (API publique + détail `internal`) et le prêt, qui déclare son besoin. Les
tests montrent le même comportement en mémoire et à travers HTTP, une panne qui n'existe qu'à travers le
réseau, et le benchmark mesure l'écart.

```go
// Fichier : catalog/internal/store/store.go
// Détail interne du module catalogue. Le compilateur interdit tout import depuis
// l'extérieur de catalog/ : la règle « internal » de Go.
package store

import "sync"

type Store struct {
	mu     sync.RWMutex
	titles map[string]string
}

func New(seed map[string]string) *Store { return &Store{titles: seed} }

func (s *Store) Title(isbn string) (string, bool) {
	s.mu.RLock()
	defer s.mu.RUnlock()
	t, ok := s.titles[isbn]
	return t, ok
}
```

```go
// Fichier : catalog/catalog.go
// Package catalog : l'API PUBLIQUE du module. C'est tout ce que les autres modules voient.
package catalog

import (
	"context"
	"errors"

	"exemple/catalog/internal/store"
)

var ErrUnknownWork = errors.New("œuvre inconnue")

type Module struct{ store *store.Store }

func New(seed map[string]string) *Module { return &Module{store: store.New(seed)} }

func (m *Module) Title(_ context.Context, isbn string) (string, error) {
	if t, ok := m.store.Title(isbn); ok {
		return t, nil
	}
	return "", ErrUnknownWork
}
```

```go
// Fichier : catalog/httpapi/httpapi.go
// Le même module, exposé en HTTP : ce qu'on écrirait le jour où on l'extrait en service.
package httpapi

import (
	"encoding/json"
	"errors"
	"net/http"

	"exemple/catalog"
)

func Handler(m *catalog.Module) http.Handler {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /works/{isbn}", func(w http.ResponseWriter, r *http.Request) {
		t, err := m.Title(r.Context(), r.PathValue("isbn"))
		if errors.Is(err, catalog.ErrUnknownWork) {
			http.Error(w, err.Error(), http.StatusNotFound)
			return
		}
		if err != nil {
			http.Error(w, "erreur interne", http.StatusInternalServerError)
			return
		}
		w.Header().Set("Content-Type", "application/json")
		json.NewEncoder(w).Encode(map[string]string{"title": t})
	})
	return mux
}
```

```go
// Fichier : lending/lending.go
// Package lending : un autre module. Il déclare ce dont il a besoin du catalogue,
// sans savoir si la réponse viendra d'un appel de fonction ou du réseau.
package lending

import (
	"context"
	"fmt"
)

type titleSource interface {
	Title(ctx context.Context, isbn string) (string, error)
}

type Module struct{ titles titleSource }

func New(t titleSource) *Module { return &Module{titles: t} }

// Receipt : le reçu d'emprunt, qui affiche le titre de l'œuvre.
func (m *Module) Receipt(ctx context.Context, member, isbn string) (string, error) {
	t, err := m.titles.Title(ctx, isbn)
	if err != nil {
		return "", fmt.Errorf("reçu pour %s : %w", isbn, err)
	}
	return fmt.Sprintf("%s a emprunté « %s »", member, t), nil
}
```

```go
// Fichier : lending/catalogclient/client.go
// Client HTTP du catalogue : satisfait l'interface titleSource de lending.
package catalogclient

import (
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"net/url"
)

type Client struct {
	Base string
	HTTP *http.Client
}

func (c Client) Title(ctx context.Context, isbn string) (string, error) {
	req, err := http.NewRequestWithContext(ctx, "GET", c.Base+"/works/"+url.PathEscape(isbn), nil)
	if err != nil {
		return "", err
	}
	resp, err := c.HTTP.Do(req)
	if err != nil {
		return "", err // une erreur qui n'existait pas en mémoire : le réseau
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return "", fmt.Errorf("catalogue : statut %d", resp.StatusCode)
	}
	var body struct {
		Title string `json:"title"`
	}
	if err := json.NewDecoder(resp.Body).Decode(&body); err != nil {
		return "", err
	}
	return body.Title, nil
}
```

```go
// Fichier : lending/lending_test.go
package lending_test

import (
	"context"
	"net/http"
	"net/http/httptest"
	"testing"

	"exemple/catalog"
	"exemple/catalog/httpapi"
	"exemple/lending"
	"exemple/lending/catalogclient"
)

var seed = map[string]string{"9782070360420": "La Peste"}

// Les deux assemblages : le même module catalogue, en mémoire ou derrière HTTP.
func inProcess(testing.TB) *lending.Module { return lending.New(catalog.New(seed)) }

func overHTTP(tb testing.TB) *lending.Module {
	srv := httptest.NewServer(httpapi.Handler(catalog.New(seed)))
	tb.Cleanup(srv.Close)
	return lending.New(catalogclient.Client{Base: srv.URL, HTTP: srv.Client()})
}

func TestSameBehaviour(t *testing.T) {
	for name, build := range map[string]func(testing.TB) *lending.Module{"mémoire": inProcess, "HTTP": overHTTP} {
		t.Run(name, func(t *testing.T) {
			got, err := build(t).Receipt(t.Context(), "ada", "9782070360420")
			if err != nil || got != "ada a emprunté « La Peste »" {
				t.Fatalf("%q %v", got, err)
			}
			if _, err := build(t).Receipt(t.Context(), "ada", "000"); err == nil {
				t.Fatal("œuvre inconnue : erreur attendue")
			}
		})
	}
}

func TestOnlyHTTPCanFailThisWay(t *testing.T) {
	srv := httptest.NewServer(http.NotFoundHandler())
	srv.Close() // le service est tombé
	m := lending.New(catalogclient.Client{Base: srv.URL, HTTP: srv.Client()})
	_, err := m.Receipt(context.Background(), "ada", "9782070360420")
	t.Log(err)
	if err == nil {
		t.Fatal("erreur réseau attendue")
	}
}

func BenchmarkReceipt(b *testing.B) {
	for name, build := range map[string]func(testing.TB) *lending.Module{"memoire": inProcess, "http": overHTTP} {
		b.Run(name, func(b *testing.B) {
			m := build(b)
			for b.Loop() {
				if _, err := m.Receipt(b.Context(), "ada", "9782070360420"); err != nil {
					b.Fatal(err)
				}
			}
		})
	}
}
```
`go test -race ./...` passe. La panne simulée produit :

```
reçu pour 9782070360420 : Get "http://127.0.0.1:43571/works/9782070360420": dial tcp 127.0.0.1:43571: connect: connection refused
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `catalog/internal/store` | Le détail du module ; importable seulement depuis `catalog/…`. |
| `catalog.Module` | L'API publique : ce que les autres modules ont le droit d'utiliser. |
| `catalog/httpapi` | Le même module exposé en HTTP : l'adaptateur qu'on écrit le jour de l'extraction. |
| `lending.titleSource` | Le besoin du prêt, déclaré côté consommateur : appel de fonction ou client HTTP, peu importe. |
| `catalogclient.Client` | Satisfait `titleSource` en passant par le réseau ; ajoute ses propres erreurs. |
| `inProcess` / `overHTTP` | Deux assemblages ; le module de prêt est identique. |
| `TestSameBehaviour` | La même suite contre les deux : mêmes reçus, et une erreur dans les deux cas pour une œuvre inconnue. L'**identité** de cette erreur, elle, se perd : `errors.Is(err, catalog.ErrUnknownWork)` est vrai en mémoire, faux à travers HTTP, tant que le client ne retraduit pas le 404. |
| `TestOnlyHTTPCanFailThisWay` | Une classe d'erreurs nouvelle, que le code appelant doit désormais gérer. |
| `BenchmarkReceipt` | ≈ 190 ns contre ≈ 80 µs : le coût minimal d'une frontière réseau. |

## Erreurs fréquentes

1. **Des microservices pour des raisons de mode** ou d'« organisation du code ».
2. **Des modules qui lisent les tables des autres** (jointures entre modules).
3. **Pas de frontière vérifiée** : la modularité tient à la discipline de chacun, et s'érode.
4. **Un découpage par entité technique** plutôt que par contexte métier.
5. **Extraire un service sans délais ni réessais** côté client (leçon 9).
6. **Croire qu'un appel réseau se comporte comme un appel de fonction** : latence, pannes partielles,
   absence de transaction.
7. **Un « monolithe distribué »** : des services qui doivent être déployés ensemble, qui partagent une base,
   ou s'appellent en chaîne synchrone pour chaque requête.

Le « monolithe distribué » : une page qui appelle cinq services **en chaîne**. Les délais s'ajoutent et les disponibilités se multiplient. Hypothèse du calcul : des pannes indépendantes.

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
	"time"
)

func main() {
	const each = 0.999 // chaque service répond 99,9 % du temps
	for _, n := range []int{1, 5, 20} {
		a := math.Pow(each, float64(n))
		down := time.Duration((1 - a) * float64(30*24*time.Hour)).Round(time.Minute)
		fmt.Printf("%2d services en chaîne : %.2f %% → %v d'indisponibilité par mois\n", n, a*100, down)
	}

	lat := []time.Duration{20, 35, 10, 40, 15} // ms
	var sum, longest time.Duration
	for _, l := range lat {
		sum += l * time.Millisecond
		longest = max(longest, l*time.Millisecond)
	}
	fmt.Println("en série :", sum, "| indépendants et lancés ensemble (N6 L9) :", longest)
}
```

Sortie :

```
 1 services en chaîne : 99.90 % → 43m0s d'indisponibilité par mois
 5 services en chaîne : 99.50 % → 3h36m0s d'indisponibilité par mois
20 services en chaîne : 98.02 % → 14h16m0s d'indisponibilité par mois
en série : 120ms | indépendants et lancés ensemble (N6 L9) : 40ms
```

## Bonnes pratiques Go

- Un module par contexte borné ; une API publique ; le reste dans `internal/`.
- Frontières vérifiées : `internal/` par le compilateur, un test d'architecture pour le reste.
- Un schéma de base par module, aucun accès croisé.
- Communication par interfaces côté consommateur et par événements.
- Extraire un service sur des critères mesurables (ressources, équipes, isolation), et préparer l'extraction
  par la conception plutôt que de la faire tôt.

Le test d'architecture d'un module, réduit à une règle. **Piège** : `go test` garde les résultats en cache et ne surveille que les fichiers lus par le test lui-même, pas ceux que lit la commande `go list`. Sans précaution, le test resterait vert, en cache, après l'ajout d'un import interdit. Parcourir l'arborescence dans le test suffit à le rendre sensible aux changements ; sinon, `go test -count=1`.

#### Programme complet

```go
// Fichier : catalog/catalog.go
package catalog

func Title(string) string { return "La Peste" }
```

```go
// Fichier : lending/lending.go
package lending

func Lend() string { return "prêté" }
```

```go
// Fichier : arch_test.go
package arch

import (
	"io/fs"
	"os/exec"
	"path/filepath"
	"slices"
	"strings"
	"testing"
)

func TestCatalogIsIndependent(t *testing.T) {
	// Lecture de l'arborescence : c'est ce qui invalide le résultat en cache.
	if err := filepath.WalkDir(".", func(_ string, _ fs.DirEntry, err error) error { return err }); err != nil {
		t.Fatal(err)
	}
	out, err := exec.Command("go", "list", "-deps", "./catalog/...").Output()
	if err != nil {
		t.Fatal(err)
	}
	if slices.Contains(strings.Fields(string(out)), "exemple/lending") {
		t.Error("catalog dépend de lending")
	}
}
```

Sortie :

```
$ go test .
ok  	exemple	0.005s
$ echo 'package catalog; import _ "exemple/lending"' > catalog/oups.go
$ go test .
--- FAIL: TestCatalogIsIndependent (0.01s)
    arch_test.go:22: catalog dépend de lending
FAIL
FAIL	exemple	0.013s
FAIL
```

## Ce que je dois retenir

- Le monolithe modulaire est un défaut raisonnable : frontières de services, coûts d'un seul programme.
- `internal/` est une frontière gardée par le compilateur.
- Les données appartiennent à leur module ; pas de jointure entre modules.
- Une frontière réseau coûte des centaines de fois plus cher, et apporte pannes, versions et cohérence à
  terme.
- Bien découpé, un module s'extrait en changeant l'assemblage, pas le code des autres modules.

---

➡️ [Exercices](exercices.md)
