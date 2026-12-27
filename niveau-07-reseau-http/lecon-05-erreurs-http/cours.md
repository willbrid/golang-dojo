# Leçon 5 — Erreurs HTTP

> Dans un service, les erreurs naissent au fond — base de données, règle métier, validation — et
> doivent ressortir en haut sous la forme d'un **statut** et d'un **message** utiles au client. Deux
> fautes sont fréquentes : décider du statut à vingt endroits différents (incohérences garanties), et
> laisser filer le texte d'une erreur interne jusqu'au client (`pq: connection refused to
> 10.0.3.7:5432` : une adresse interne offerte à un attaquant). Cette leçon construit **un** modèle
> d'erreur, traduit **à un seul endroit**.

## Objectifs

1. Garder le domaine indépendant de HTTP : des erreurs **métier**, pas des statuts.
2. Traduire erreur → statut en un seul point, avec `errors.Is`/`errors.As`.
3. Rendre un corps d'erreur structuré (RFC 9457, *problem details*).
4. Ne jamais exposer un détail interne au client, mais toujours le journaliser.

## Explication

### Le domaine ne connaît pas HTTP

Le paquet métier (`account`) exprime **ce qui s'est passé** — compte introuvable, solde insuffisant,
entrée invalide — avec les outils du niveau 2 (leçon 6) : des **sentinelles** (`ErrNotFound`), des
**types d'erreur** (`*ValidationError`) qui portent des données, et l'enveloppement `%w` pour le
contexte. Il n'importe pas `net/http` et ne parle pas de 404. Le même domaine pourrait servir une CLI,
un service gRPC (leçon 12), une tâche de fond.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

var ErrFull = errors.New("salle complète") // sentinelle : un cas, sans donnée

// SeatError porte des données : il faut un type.
type SeatError struct{ Row, Max int }

func (e *SeatError) Error() string {
	return fmt.Sprintf("rang %d inexistant (maximum %d)", e.Row, e.Max)
}

type room struct{ free, rows int }

func (r *room) book(row int) error {
	if row < 1 || row > r.rows {
		return &SeatError{row, r.rows}
	}
	if r.free == 0 {
		return ErrFull
	}
	r.free--
	return nil
}

// reserve ajoute du contexte ; %w garde l'erreur d'origine reconnaissable.
func reserve(r *room, name string, row int) error {
	if err := r.book(row); err != nil {
		return fmt.Errorf("réservation de %s : %w", name, err)
	}
	return nil
}

func main() { // le même domaine, servi ici par une CLI : aucun 404 en vue
	r := &room{free: 1, rows: 5}
	for _, req := range []struct {
		name string
		row  int
	}{{"awa", 2}, {"bob", 9}, {"cléo", 3}} {
		err := reserve(r, req.name, req.row)
		if se, ok := errors.AsType[*SeatError](err); ok {
			fmt.Printf("%v | choisissez un rang de 1 à %d\n", err, se.Max)
			continue
		}
		fmt.Printf("%v | complet : %t\n", err, errors.Is(err, ErrFull))
	}
}
```

Sortie :

```
<nil> | complet : false
réservation de bob : rang 9 inexistant (maximum 5) | choisissez un rang de 1 à 5
réservation de cléo : salle complète | complet : true
```

### La traduction, à un seul endroit

La couche HTTP traduit avec une fonction unique :

```go
switch {
case errors.As(err, &verr):                       return 422
case errors.Is(err, account.ErrNotFound):         return 404
case errors.Is(err, account.ErrInsufficient):     return 409
default:                                          return 500
}
```

`errors.Is` et `errors.As` traversent les enveloppes `%w` : le domaine peut ajouter tout le contexte
qu'il veut (`retrait de 1000 sur "alice" (solde 100) : solde insuffisant`) sans casser la traduction.

Le cas `default` est le plus important : **toute erreur non reconnue est une erreur interne**, 500,
sans détail. Une erreur de base de données, un fichier absent, un bug — le client n'a rien à en savoir,
et ne peut rien y faire.

Depuis Go 1.26, `errors.AsType[T]` évite de déclarer la variable à l'avance ; `errors.As`, employé plus haut, fait la même chose. L'ordre des `case` compte quand une erreur en enveloppe plusieurs.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"io/fs"
	"net/http"
)

var (
	ErrNoStock = errors.New("stock épuisé")
	ErrClosed  = errors.New("boutique fermée")
)

type QuantityError struct{ Got int }

func (e *QuantityError) Error() string { return fmt.Sprint("quantité invalide : ", e.Got) }

func statusOf(err error) int {
	if err == nil {
		return http.StatusOK
	}
	if _, ok := errors.AsType[*QuantityError](err); ok {
		return http.StatusUnprocessableEntity
	}
	switch {
	case errors.Is(err, ErrNoStock):
		return http.StatusConflict
	case errors.Is(err, ErrClosed):
		return http.StatusServiceUnavailable
	default: // inconnue : interne, sans détail
		return http.StatusInternalServerError
	}
}

func main() {
	for _, err := range []error{
		nil,
		&QuantityError{-2},
		fmt.Errorf("commande 7 : %w", fmt.Errorf("vis : %w", ErrNoStock)), // deux enveloppes
		errors.Join(ErrClosed, ErrNoStock),                                // les deux : le premier case gagne
		fmt.Errorf("commande 8 : %v", ErrNoStock),                         // ✗ %v : le lien est perdu
		fs.ErrNotExist,
		context.DeadlineExceeded, // non prévu ici ; la leçon 7 le traduit en 504
	} {
		fmt.Println(statusOf(err), "←", fmt.Sprintf("%q", fmt.Sprint(err)))
	}
}
```

Sortie :

```
200 ← "<nil>"
422 ← "quantité invalide : -2"
409 ← "commande 7 : vis : stock épuisé"
409 ← "boutique fermée\nstock épuisé"
500 ← "commande 8 : stock épuisé"
500 ← "file does not exist"
500 ← "context deadline exceeded"
```

### Des handlers qui **rendent** leur erreur

Avec `http.HandlerFunc`, chaque handler écrit lui-même ses erreurs (`http.Error` + `return`, leçon 2).
Un adaptateur maison inverse la responsabilité :

```go
type HandlerFunc func(w http.ResponseWriter, r *http.Request) error

func Adapt(h HandlerFunc) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if err := h(w, r); err != nil {
			writeProblem(w, err)        // la SEULE écriture d'erreur du service
		}
	})
}
```

Le handler fait `return err` comme n'importe quelle fonction Go ; plus de `return` oublié après un
`http.Error`, et le format d'erreur est uniforme par construction. C'est le patron le plus répandu
dans les services Go qui n'utilisent pas de framework.

Limite : si le handler a **déjà commencé** à écrire avant de rendre une erreur, il est trop tard pour
le statut (leçon 2). Règle : un handler qui rend une erreur n'a rien écrit.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"net/http"
	"net/http/httptest"
	"strconv"
)

type handler func(w http.ResponseWriter, r *http.Request) error

var errBadInput = errors.New("entrée invalide")

func adapt(h handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		err := h(w, r)
		switch {
		case err == nil:
		case errors.Is(err, errBadInput):
			http.Error(w, "entrée invalide", http.StatusBadRequest)
		default:
			http.Error(w, "erreur interne", http.StatusInternalServerError)
		}
	})
}

// Style habituel : chaque erreur demande une écriture ET un return.
func halfClassic(w http.ResponseWriter, r *http.Request) {
	n, err := strconv.Atoi(r.URL.Query().Get("n"))
	if err != nil {
		http.Error(w, "entrée invalide", http.StatusBadRequest)
		// ✗ return oublié : le compilateur ne dit rien
	}
	fmt.Fprint(w, n/2)
}

// Style « rend son erreur » : impossible de continuer par oubli, `return` porte l'erreur.
func half(w http.ResponseWriter, r *http.Request) error {
	n, err := strconv.Atoi(r.URL.Query().Get("n"))
	if err != nil {
		return fmt.Errorf("%w : n : %w", errBadInput, err)
	}
	fmt.Fprint(w, n/2)
	return nil
}

func main() {
	for _, target := range []string{"/?n=10", "/?n=dix"} {
		classic, adapted := httptest.NewRecorder(), httptest.NewRecorder()
		halfClassic(classic, httptest.NewRequest("GET", target, nil))
		adapt(half).ServeHTTP(adapted, httptest.NewRequest("GET", target, nil))
		fmt.Printf("%-8s classique %d %-22q adapté %d %q\n", target, classic.Code, classic.Body, adapted.Code, adapted.Body)
	}
}
```

Sortie :

```
/?n=10   classique 200 "5"                    adapté 200 "5"
/?n=dix  classique 400 "entrée invalide\n0"   adapté 400 "entrée invalide\n"
```

### Le format : *problem details* (RFC 9457)

Plutôt que d'inventer un format, la RFC 9457 en propose un, avec le type de média
`application/problem+json` :

```json
{
  "type": "/problems/insufficient-funds",
  "title": "Solde insuffisant",
  "status": 409,
  "detail": "…",
  "fields": {"amount": "doit être positif"}
}
```

- `type` : un identifiant stable de la catégorie d'erreur (une URI, qui peut pointer vers une page de
  documentation) — c'est sur **lui** que les clients se branchent, jamais sur le texte ;
- `title` : un résumé lisible, identique pour toutes les occurrences du type ;
- `status` : le statut HTTP, répété dans le corps ;
- `detail` : une explication propre à **cette** occurrence (sans secret) ;
- des membres d'**extension** libres, comme `fields` pour les erreurs de validation champ par champ.

Côté serveur, le corps ; côté client, le branchement sur `type` — jamais sur le titre, qui peut être reformulé ou traduit.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"fmt"
	"net/http"
	"net/http/httptest"
)

type problem struct {
	Type   string `json:"type"`
	Title  string `json:"title"`
	Status int    `json:"status"`
	Detail string `json:"detail,omitempty"`
	// Membre d'extension, propre à ce type de problème.
	Balance *int64 `json:"balance,omitempty"`
}

func (p problem) write(w http.ResponseWriter) {
	w.Header().Set("Content-Type", "application/problem+json")
	w.WriteHeader(p.Status)
	json.NewEncoder(w).Encode(p)
}

// explain est le code d'un CLIENT de l'API.
func explain(res *http.Response) string {
	if res.Header.Get("Content-Type") != "application/problem+json" {
		return "réponse sans format d'erreur : " + res.Status
	}
	var p problem
	if err := json.NewDecoder(res.Body).Decode(&p); err != nil {
		return "corps illisible"
	}
	switch p.Type {
	case "/problems/insufficient-funds":
		return fmt.Sprintf("il vous reste %d centimes", *p.Balance)
	default: // type inconnu : le titre et le statut suffisent
		return fmt.Sprintf("%s (%d)", p.Title, p.Status)
	}
}

func main() {
	for _, p := range []problem{
		{Type: "/problems/insufficient-funds", Title: "Solde insuffisant", Status: 409,
			Detail: "le retrait demandé dépasse le solde", Balance: new(int64(1250))},
		{Type: "/problems/maintenance", Title: "Service en maintenance", Status: 503},
	} {
		rec := httptest.NewRecorder()
		p.write(rec)
		fmt.Print(rec.Body)
		fmt.Println("→", explain(rec.Result()))
	}
}
```

Sortie :

```
{"type":"/problems/insufficient-funds","title":"Solde insuffisant","status":409,"detail":"le retrait demandé dépasse le solde","balance":1250}
→ il vous reste 1250 centimes
{"type":"/problems/maintenance","title":"Service en maintenance","status":503}
→ Service en maintenance (503)
```

### Ne rien fuiter, tout journaliser

| Va au client | Va au journal |
|---|---|
| le type, le titre, le statut | le texte complet de l'erreur, avec son contexte |
| les erreurs de validation (c'est **son** entrée) | la pile (si panique) |
| un identifiant de requête (leçon 3) pour le support | l'identifiant de requête, pour relier les deux |

Jamais chez le client : texte d'erreur de base de données (requêtes SQL, noms de tables), chemins de
fichiers, adresses internes, versions de bibliothèques, piles d'appels. Ce sont des informations de
**reconnaissance** pour un attaquant.

Les erreurs 4xx sont des erreurs **du client** : inutile de les journaliser en erreur (au plus en
debug, ou en métrique). Les 5xx sont **nos** erreurs : journal + métrique + alerte.

Le journal utilise `log/slog`, détaillé au niveau 12 : des paires clé-valeur, un niveau par ligne. Relier les deux colonnes par l'identifiant de requête est l'objet de l'exercice E3.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"log/slog"
	"net/http"
	"net/http/httptest"
	"os"
	"strings"
)

var errNotFound = errors.New("facture introuvable")

func respond(log *slog.Logger, w http.ResponseWriter, r *http.Request, err error) {
	if errors.Is(err, errNotFound) { // 4xx : la faute du client, niveau debug
		log.Debug("requête refusée", "path", r.URL.Path, "err", err)
		http.Error(w, "facture introuvable", http.StatusNotFound)
		return
	}
	log.Error("requête en échec", "path", r.URL.Path, "err", err) // tout le détail reste ici
	http.Error(w, "erreur interne", http.StatusInternalServerError)
}

func main() {
	log := slog.New(slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{
		Level: slog.LevelInfo, // les lignes Debug ne sortent pas
		ReplaceAttr: func(_ []string, a slog.Attr) slog.Attr { // sans l'heure, pour une sortie stable
			if a.Key == slog.TimeKey {
				return slog.Attr{}
			}
			return a
		},
	}))
	for _, err := range []error{
		fmt.Errorf("facture 9 : %w", errNotFound),
		errors.New("open /srv/data/factures.db: permission denied"),
	} {
		rec := httptest.NewRecorder()
		respond(log, rec, httptest.NewRequest("GET", "/invoices/9", nil), err)
		fmt.Printf("client : %d %q, fuite : %t\n", rec.Code, rec.Body, strings.Contains(rec.Body.String(), "/srv"))
	}
}
```

Sortie :

```
client : 404 "facture introuvable\n", fuite : false
level=ERROR msg="requête en échec" path=/invoices/9 err="open /srv/data/factures.db: permission denied"
client : 500 "erreur interne\n", fuite : false
```

### 404 ou 403 ?

Quand un utilisateur demande une ressource qui existe mais ne lui appartient pas, répondre **403**
révèle qu'elle existe. Pour des ressources sensibles, on répond **404** — comme si elle n'existait pas.
C'est une décision de sécurité, à prendre consciemment.

Le programme se met à la place d'un curieux qui essaie des identifiants. Écrire le côté serveur est l'exercice E4.

#### Programme complet

```go
package main

import "fmt"

func main() {
	// Les documents 3, 4 et 8 existent et appartiennent à quelqu'un d'autre.
	private := map[int]bool{3: true, 4: true, 8: true}

	answers := map[string]func(id int) int{
		"403 si interdit": func(id int) int {
			if private[id] {
				return 403
			}
			return 404
		},
		"404 toujours": func(int) int { return 404 },
	}
	for _, policy := range []string{"403 si interdit", "404 toujours"} {
		var known []int
		for id := 1; id <= 10; id++ { // l'attaquant n'observe que le statut
			if answers[policy](id) != 404 {
				known = append(known, id)
			}
		}
		fmt.Printf("%-16s documents dont l'existence est révélée : %v\n", policy, known)
	}
}
```

Sortie :

```
403 si interdit  documents dont l'existence est révélée : [3 4 8]
404 toujours     documents dont l'existence est révélée : []
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : account/account.go
// Package account est le DOMAINE : il ne connaît pas HTTP.
package account

import (
	"errors"
	"fmt"
	"sync"
)

var (
	ErrNotFound     = errors.New("compte introuvable")
	ErrInsufficient = errors.New("solde insuffisant")
)

// ValidationError décrit une entrée invalide, champ par champ.
type ValidationError struct {
	Fields map[string]string
}

func (e *ValidationError) Error() string { return fmt.Sprintf("entrée invalide : %v", e.Fields) }

type Service struct {
	mu       sync.Mutex
	balances map[string]int64 // protégé par mu : les handlers sont concurrents (leçon 1)
}

func NewService(b map[string]int64) *Service { return &Service{balances: b} }

func (s *Service) Withdraw(id string, amount int64) (int64, error) {
	fields := map[string]string{}
	if id == "" {
		fields["account"] = "requis"
	}
	if amount <= 0 {
		fields["amount"] = "doit être positif"
	}
	if len(fields) > 0 {
		return 0, &ValidationError{Fields: fields}
	}
	s.mu.Lock()
	defer s.mu.Unlock()
	bal, ok := s.balances[id]
	if !ok {
		return 0, fmt.Errorf("retrait sur %q : %w", id, ErrNotFound)
	}
	if bal < amount {
		return 0, fmt.Errorf("retrait de %d sur %q (solde %d) : %w", amount, id, bal, ErrInsufficient)
	}
	if id == "panne" {
		return 0, errors.New("pq: connection refused to 10.0.3.7:5432") // une erreur d'infrastructure
	}
	s.balances[id] = bal - amount
	return s.balances[id], nil
}
```

```go
// Fichier : web/errors.go
// Package web traduit les erreurs du domaine en réponses HTTP.
package web

import (
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"net/http"

	"exemple/account"
)

// Problem suit la forme « problem details » (RFC 9457).
type Problem struct {
	Type   string            `json:"type"`
	Title  string            `json:"title"`
	Status int               `json:"status"`
	Detail string            `json:"detail,omitempty"`
	Fields map[string]string `json:"fields,omitempty"`
}

// toProblem est le SEUL endroit où une erreur devient un statut.
func toProblem(err error) Problem {
	var verr *account.ValidationError
	switch {
	case errors.As(err, &verr):
		return Problem{Type: "/problems/validation", Title: "Entrée invalide", Status: http.StatusUnprocessableEntity, Fields: verr.Fields}
	case errors.Is(err, account.ErrNotFound):
		return Problem{Type: "/problems/not-found", Title: "Compte introuvable", Status: http.StatusNotFound}
	case errors.Is(err, account.ErrInsufficient):
		return Problem{Type: "/problems/insufficient-funds", Title: "Solde insuffisant", Status: http.StatusConflict}
	default:
		// Tout le reste est un problème interne : AUCUN détail ne part chez le client.
		return Problem{Type: "/problems/internal", Title: "Erreur interne", Status: http.StatusInternalServerError}
	}
}

// HandlerFunc est un handler qui RENVOIE son erreur au lieu de l'écrire.
type HandlerFunc func(w http.ResponseWriter, r *http.Request) error

// Adapt convertit un HandlerFunc en http.Handler : la réponse d'erreur est écrite ici, une fois.
func Adapt(log io.Writer, h HandlerFunc) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		err := h(w, r)
		if err == nil {
			return
		}
		p := toProblem(err)
		if p.Status >= 500 {
			fmt.Fprintf(log, "%s %s : %v\n", r.Method, r.URL.Path, err) // le détail va au JOURNAL
		}
		w.Header().Set("Content-Type", "application/problem+json")
		w.WriteHeader(p.Status)
		json.NewEncoder(w).Encode(p)
	})
}

type withdrawal struct {
	Account string `json:"account"`
	Amount  int64  `json:"amount"`
}

// Withdraw n'a qu'une préoccupation : traduire HTTP ↔ domaine. Les erreurs remontent.
func Withdraw(svc *account.Service) HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) error {
		var in withdrawal
		dec := json.NewDecoder(http.MaxBytesReader(w, r.Body, 1<<12))
		dec.DisallowUnknownFields()
		if err := dec.Decode(&in); err != nil {
			return &account.ValidationError{Fields: map[string]string{"body": "JSON invalide"}}
		}
		bal, err := svc.Withdraw(in.Account, in.Amount)
		if err != nil {
			return err
		}
		w.Header().Set("Content-Type", "application/json")
		json.NewEncoder(w).Encode(map[string]int64{"balance": bal})
		return nil // la réponse est partie : une erreur d'écriture (client parti) n'est plus à traduire
	}
}
```

```go
// Fichier : web/errors_test.go
package web

import (
	"bytes"
	"net/http/httptest"
	"strings"
	"testing"

	"exemple/account"
)

func TestWithdraw(t *testing.T) {
	var log bytes.Buffer
	svc := account.NewService(map[string]int64{"alice": 100, "panne": 50})
	h := Adapt(&log, Withdraw(svc))
	tests := []struct {
		name, body string
		wantStatus int
		wantBody   string
	}{
		{"ok", `{"account":"alice","amount":30}`, 200, `{"balance":70}`},
		{"validation", `{"account":"","amount":-1}`, 422,
			`{"type":"/problems/validation","title":"Entrée invalide","status":422,"fields":{"account":"requis","amount":"doit être positif"}}`},
		{"introuvable", `{"account":"bob","amount":1}`, 404,
			`{"type":"/problems/not-found","title":"Compte introuvable","status":404}`},
		{"solde", `{"account":"alice","amount":1000}`, 409,
			`{"type":"/problems/insufficient-funds","title":"Solde insuffisant","status":409}`},
		{"interne", `{"account":"panne","amount":1}`, 500,
			`{"type":"/problems/internal","title":"Erreur interne","status":500}`},
		{"json", `{"amount":`, 422,
			`{"type":"/problems/validation","title":"Entrée invalide","status":422,"fields":{"body":"JSON invalide"}}`},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			rec := httptest.NewRecorder()
			h.ServeHTTP(rec, httptest.NewRequest("POST", "/withdraw", strings.NewReader(tt.body)))
			if got := strings.TrimSpace(rec.Body.String()); rec.Code != tt.wantStatus || got != tt.wantBody {
				t.Errorf("= %d %s\nattendu %d %s", rec.Code, got, tt.wantStatus, tt.wantBody)
			}
		})
	}
	if !strings.Contains(log.String(), "10.0.3.7") {
		t.Errorf("le détail interne doit être journalisé : %q", log.String())
	}
}
```

`go test -race ./...` passe. Remarquer la ligne « interne » : le client reçoit un 500 générique, et le
test vérifie que l'adresse `10.0.3.7` est dans le **journal**, et nulle part dans la réponse.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `account` n'importe pas `net/http` | Le domaine reste réutilisable et se teste sans HTTP. |
| `ValidationError` avec `Fields` | Toutes les erreurs d'entrée en une fois, champ par champ : le client corrige tout d'un coup. |
| `%w` dans le domaine | Le contexte (« retrait de 1000 sur alice ») est conservé pour le journal, sans gêner `errors.Is`. |
| `toProblem` | **Le** point de traduction. Ajouter un cas = une ligne, et tous les handlers en profitent. |
| `default` → 500 sans détail | L'erreur `pq: connection refused …` ne sort jamais vers le client. |
| Journal seulement pour les 5xx | Les erreurs client ne polluent pas le journal d'erreurs. |
| `Adapt` | Les handlers font `return err` ; l'écriture d'erreur est centralisée. |
| JSON illisible → `ValidationError` | Une seule forme d'erreur d'entrée pour le client. Le statut est donc 422, là où la leçon 2 rendait 400 : les deux se défendent, l'important est de n'en choisir qu'un par API. |
| `mu` dans `Service` | Lire le solde puis l'écrire doit être **une** section critique, sinon deux retraits simultanés passent tous les deux (N6 L6). |
| `application/problem+json` | Le type de média de la RFC : les clients peuvent le reconnaître. |

## Erreurs fréquentes

1. **Des statuts HTTP dans le domaine** (`return 404`, ou `ErrNotFound` défini dans le paquet HTTP).
2. **`err.Error()` envoyé au client.**
3. **Comparer des messages d'erreur** (`strings.Contains(err.Error(), "not found")`) au lieu de `errors.Is`.
4. **Des formats d'erreur différents** selon les routes.
5. **Tout en 500**, ou tout en 400.
6. **Ne pas journaliser les 500**, ou les journaliser sans identifiant de requête.
7. **Écrire une partie de la réponse puis rendre une erreur.**
8. **403 qui révèle l'existence** d'une ressource privée.

Erreur 5, vue par un test qui parcourt des erreurs de natures différentes : « tout en 500 » alerte pour une faute de frappe du client, « tout en 400 » cache une panne.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

var errInput = errors.New("âge négatif")

func main() {
	errDB := errors.New("base injoignable")
	policies := []struct {
		name string
		of   func(error) int
	}{
		{"tout en 500", func(error) int { return 500 }},
		{"tout en 400", func(error) int { return 400 }},
		{"traduit", func(err error) int {
			if errors.Is(err, errInput) {
				return 422
			}
			return 500
		}},
	}
	for _, p := range policies {
		alerts, missed := 0, 0
		for _, err := range []error{errInput, errInput, errInput, errDB} { // 3 fautes du client, 1 panne
			ours := p.of(err) >= 500
			switch {
			case ours && errors.Is(err, errInput):
				alerts++
			case !ours && !errors.Is(err, errInput):
				missed++
			}
		}
		fmt.Printf("%-12s fausses alertes : %d, pannes passées inaperçues : %d\n", p.name, alerts, missed)
	}
}
```

Sortie :

```
tout en 500  fausses alertes : 3, pannes passées inaperçues : 0
tout en 400  fausses alertes : 0, pannes passées inaperçues : 1
traduit      fausses alertes : 0, pannes passées inaperçues : 0
```

## Bonnes pratiques Go

- Domaine : sentinelles et types d'erreur, `%w`, aucune notion de transport.
- Transport : une fonction unique erreur → statut + corps.
- Handlers qui rendent `error`, adaptés une fois.
- RFC 9457 pour le format ; `type` stable comme contrat.
- 5xx : journal complet + identifiant de requête ; client : message générique + identifiant.
- Un test par catégorie d'erreur, dont un qui vérifie l'**absence** de fuite.

Un test par catégorie, dont un qui vérifie l'absence de fuite.

#### Programme complet

```go
// Fichier : problem.go
package web

import (
	"encoding/json"
	"errors"
	"io"
	"net/http"
)

var ErrLocked = errors.New("dossier verrouillé") // viendrait du paquet de domaine

func Fail(journal io.Writer, w http.ResponseWriter, err error) {
	status, typ := http.StatusInternalServerError, "/problems/internal"
	if errors.Is(err, ErrLocked) {
		status, typ = http.StatusConflict, "/problems/locked"
	}
	if status >= 500 {
		io.WriteString(journal, err.Error())
	}
	w.Header().Set("Content-Type", "application/problem+json")
	w.WriteHeader(status)
	json.NewEncoder(w).Encode(map[string]any{"type": typ, "status": status, "title": http.StatusText(status)})
}
```

```go
// Fichier : problem_test.go
package web

import (
	"bytes"
	"errors"
	"fmt"
	"net/http/httptest"
	"strings"
	"testing"
)

func TestFail(t *testing.T) {
	const secret = "/srv/data/clients.db"
	for _, tt := range []struct {
		name   string
		err    error
		status int
		typ    string
		logged bool
	}{
		{"connue", fmt.Errorf("dossier %s : %w", secret, ErrLocked), 409, "/problems/locked", false},
		{"inconnue", errors.New("open " + secret + ": no such file"), 500, "/problems/internal", true},
	} {
		t.Run(tt.name, func(t *testing.T) {
			var journal bytes.Buffer
			rec := httptest.NewRecorder()
			Fail(&journal, rec, tt.err)
			if rec.Code != tt.status || !strings.Contains(rec.Body.String(), tt.typ) {
				t.Errorf("= %d %s", rec.Code, rec.Body)
			}
			if strings.Contains(rec.Body.String(), secret) {
				t.Errorf("fuite vers le client : %s", rec.Body)
			}
			if got := strings.Contains(journal.String(), secret); got != tt.logged {
				t.Errorf("détail journalisé = %t", got)
			}
		})
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestFail
=== RUN   TestFail/connue
=== RUN   TestFail/inconnue
--- PASS: TestFail (0.00s)
    --- PASS: TestFail/connue (0.00s)
    --- PASS: TestFail/inconnue (0.00s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- Le domaine dit **ce qui** s'est passé ; la couche HTTP décide du **statut**.
- Traduction **à un seul endroit**, par `errors.Is`/`errors.As` ; défaut = 500.
- Handlers `func(w, r) error` + adaptateur = réponses d'erreur uniformes.
- *Problem details* (RFC 9457) : `type`, `title`, `status`, `detail`, extensions.
- Aucun détail interne au client ; tout dans le journal.

---

➡️ [Exercices](exercices.md)
