# Leçon 1 — Séparation des responsabilités

> Un handler HTTP de quarante lignes qui lit le JSON, vérifie les règles métier, consulte l'horloge,
> modifie une map globale et écrit la réponse fonctionne parfaitement. Puis on veut tester la règle
> « pas plus de trois emprunts » : il faut un serveur HTTP. Puis l'appeler depuis une tâche de nuit : il
> faut fabriquer une fausse requête. Puis remplacer la map par PostgreSQL : il faut tout réécrire. Cette
> leçon sépare ce qui change pour des raisons différentes, et apprend à **lire** l'architecture d'un
> programme Go dans ses imports.

## Objectifs

1. Reconnaître les trois responsabilités d'un service : **transport** (HTTP, CLI, messages), **règles
   métier**, **stockage et services externes**.
2. Isoler les règles dans un paquet de domaine qui n'importe aucune technologie.
3. Diriger les dépendances **vers** le domaine.
4. Rendre les règles testables : horloge et stockage passés en paramètre ou injectés.
5. Savoir quand une séparation ne vaut pas son coût.

## Explication

### Ce qui change pour des raisons différentes

Dans le handler « tout-en-un » de l'exemple (paquet `avant`), trois choses cohabitent :

| Responsabilité | Change quand… |
|---|---|
| Lire le JSON, choisir un statut HTTP | l'API évolue (version, format), ou on ajoute une CLI, une file de messages |
| « 3 emprunts au plus, aucun en retard, prêt de 21 jours » | la bibliothèque change ses règles |
| La map protégée par un mutex | on passe à PostgreSQL, on ajoute un cache |

Mélangées, chaque modification touche les trois, et chaque test doit les mettre en place toutes les trois.
Le principe est ancien et simple : **regrouper ce qui change ensemble, séparer ce qui change pour des
raisons différentes**.

La même règle de renouvellement, mélangée puis séparée. Dans la seconde version, deux présentations se partagent une seule règle.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"errors"
	"fmt"
	"strings"
)

type Loan struct {
	Book     string
	Renewals int
	Reserved bool // quelqu'un d'autre attend ce livre
}

// MÉLANGÉ : lire la demande, décider, écrire la réponse. Trois raisons de modifier cette fonction.
func renewMixed(body string, loans map[string]*Loan) string {
	var in struct {
		Book string `json:"book"`
	}
	if json.Unmarshal([]byte(body), &in) != nil {
		return `{"error":"JSON invalide"}`
	}
	l := loans[in.Book]
	if l == nil {
		return `{"error":"inconnu"}`
	}
	if l.Reserved || l.Renewals >= 2 {
		return `{"error":"refusé"}`
	}
	l.Renewals++
	return `{"ok":true}`
}

// SÉPARÉ, 1 : la règle. Elle change quand la bibliothèque change d'avis.
var (
	ErrReserved = errors.New("livre réservé")
	ErrTooMany  = errors.New("déjà renouvelé 2 fois")
)

func (l *Loan) Renew() error {
	switch {
	case l.Reserved:
		return ErrReserved
	case l.Renewals >= 2:
		return ErrTooMany
	}
	l.Renewals++
	return nil
}

// SÉPARÉ, 2 : les présentations. Elles changent quand l'API ou l'écran change.
func asJSON(err error) string {
	if err != nil {
		b, _ := json.Marshal(map[string]string{"error": err.Error()})
		return string(b)
	}
	return `{"ok":true}`
}

func asText(err error) string {
	if err != nil {
		return "REFUS : " + strings.ToUpper(err.Error())
	}
	return "renouvelé"
}

func main() {
	loans := map[string]*Loan{"Nana": {Book: "Nana"}}
	fmt.Println(renewMixed(`{"book":"Nana"}`, loans), renewMixed(`{`, loans))

	for _, l := range []Loan{{Book: "Nana"}, {Book: "Germinal", Renewals: 2}, {Book: "La Curée", Reserved: true}} {
		err := l.Renew() // la règle s'appelle sans JSON, sans map, sans serveur
		fmt.Printf("%-9s %-34s %s\n", l.Book, asJSON(err), asText(err))
	}
}
```

Sortie :

```
{"ok":true} {"error":"JSON invalide"}
Nana      {"ok":true}                        renouvelé
Germinal  {"error":"déjà renouvelé 2 fois"}  REFUS : DÉJÀ RENOUVELÉ 2 FOIS
La Curée  {"error":"livre réservé"}          REFUS : LIVRE RÉSERVÉ
```

### Le domaine au centre

Les règles vont dans un paquet de **domaine** (`loan`) qui :

- ne connaît **ni** `net/http` **ni** `database/sql` : il exprime les règles avec des types Go ordinaires
  et des erreurs métier (`ErrTooManyLoans`) ;
- reçoit tout ce qui est « extérieur » : la date courante en **paramètre** (`Borrow(bookID, now)`), le
  stockage par une **interface** qu'il déclare lui-même (`Members`, côté consommateur, N2 L4) ;
- se teste en quelques microsecondes, sans serveur ni base, à n'importe quelle date simulée.

Autour, des paquets **d'adaptation** traduisent : `httpapi` (HTTP ↔ domaine, erreurs → statuts, N7 L5),
`memstore` (domaine ↔ stockage). Demain, `pgstore` (N8 L7) ou `cli` s'ajouteront sans toucher `loan`.

#### Programme complet

```go
// Fichier : loan/loan.go
// Package loan : le domaine. Ses imports le prouvent : que des types ordinaires.
package loan

import (
	"errors"
	"time"
)

var ErrClosed = errors.New("bibliothèque fermée")

// Holidays est ce dont le domaine a besoin du monde extérieur, dit avec SES mots.
type Holidays interface {
	IsClosed(day time.Time) bool
}

// DueDate : 21 jours, repoussés au prochain jour ouvert. L'horloge et le calendrier sont fournis.
func DueDate(now time.Time, h Holidays) (time.Time, error) {
	if h.IsClosed(now) {
		return time.Time{}, ErrClosed
	}
	due := now.AddDate(0, 0, 21)
	for range 30 { // borne : un calendrier fermé en permanence ne doit pas boucler
		if !h.IsClosed(due) {
			return due, nil
		}
		due = due.AddDate(0, 0, 1)
	}
	return time.Time{}, ErrClosed
}
```

```go
// Fichier : main.go
package main

import (
	"errors"
	"fmt"
	"time"

	"exemple/loan"
)

// Un adaptateur : ici un calendrier en dur ; demain une table SQL ou une API, sans toucher loan.
type sundaysAnd map[string]bool

func (s sundaysAnd) IsClosed(d time.Time) bool {
	return d.Weekday() == time.Sunday || s[d.Format("01-02")]
}

func main() {
	closed := sundaysAnd{"05-01": true, "05-02": true}
	for _, day := range []string{"2026-03-02", "2026-04-10", "2026-03-01"} {
		now, _ := time.Parse(time.DateOnly, day) // n'importe quelle date, sans attendre
		due, err := loan.DueDate(now, closed)
		if errors.Is(err, loan.ErrClosed) {
			fmt.Println(day, "→", err)
			continue
		}
		fmt.Println(day, "→", due.Format("2006-01-02 (Monday)"))
	}
}
```

Sortie :

```
2026-03-02 → 2026-03-23 (Monday)
2026-04-10 → 2026-05-04 (Monday)
2026-03-01 → bibliothèque fermée
```

### Les dépendances pointent vers le domaine

Le sens des imports **est** l'architecture. `go list` l'affiche (mesuré sur l'exemple) :

```
exemple/avant    → encoding/json net/http sync time
exemple/httpapi  → encoding/json errors exemple/loan net/http
exemple/loan     → context errors fmt time
exemple/memstore → context exemple/loan slices sync
```

`httpapi` et `memstore` importent `loan` ; `loan` n'importe rien du projet. Si un jour `loan` importe
`net/http` ou `memstore`, la frontière est franchie : le domaine dépend d'un détail technique, et le
compilateur Go refusera même certains retours en arrière (les cycles d'imports sont interdits). La leçon
7 vérifie ces règles automatiquement par un test.

`go list` montre les imports **directs** ; avec `-deps`, tout ce qui est tiré indirectement. C'est cette seconde liste qui dit si le domaine est vraiment isolé.

#### Programme complet

```go
// Fichier : loan/loan.go
package loan

import "errors"

var ErrTooMany = errors.New("trop d'emprunts")

func Check(current int) error {
	if current >= 3 {
		return ErrTooMany
	}
	return nil
}
```

```go
// Fichier : web/web.go
package web

import (
	"errors"
	"net/http"

	"exemple/loan"
)

// Status traduit vers HTTP. Cette fonction vit ici, pas dans loan.
func Status(err error) int {
	switch {
	case err == nil:
		return http.StatusCreated
	case errors.Is(err, loan.ErrTooMany):
		return http.StatusConflict
	default:
		return http.StatusInternalServerError
	}
}
```

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/loan"
	"exemple/web"
)

func main() {
	for _, n := range []int{0, 3} {
		err := loan.Check(n)
		fmt.Println(n, "emprunts →", web.Status(err), err)
	}
}
```

Sortie :

```
$ go run .
0 emprunts → 201 <nil>
3 emprunts → 409 trop d'emprunts
$ go list -f '{{.ImportPath}} → {{join .Imports " "}}' ./...
exemple → exemple/loan exemple/web fmt
exemple/loan → errors
exemple/web → errors exemple/loan net/http
$ go list -deps ./loan | grep -c '^net/http$'
0
$ go list -deps ./web | grep -c '^net/http$'
1
```

### Le « service » : orchestrer sans décider

Entre le transport et le domaine, `loan.Service` **orchestre** un cas d'usage : charger l'adhérent,
appeler la règle avec l'heure courante, enregistrer. Il ne contient aucune règle (elles sont dans
`Member.Borrow`) et aucun détail HTTP. La leçon 2 précise ce qui va dans chaque couche.

**Attention à la concurrence.** Charger, décider, enregistrer : entre `Get` et `Save`, une autre requête peut lire le même état. Le mutex de `memstore` protège chaque **appel**, pas la séquence (N6 L6). Dans le handler tout-en-un, un seul verrou couvrait tout ; en séparant, on a perdu cette garantie, et le détecteur de courses n'en dit rien. Le service de l'exemple a ce défaut : il convient à un seul utilisateur à la fois. La correction est une opération **atomique** du stockage, à qui le service confie ce qu'il faut faire. La leçon 2 en fait une transaction.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"sync"
)

type Member struct{ Loans []string }

var ErrTooMany = errors.New("trop d'emprunts")

// Borrow : la règle. Pure, juste… et insuffisante seule face à la concurrence.
func (m *Member) Borrow(book string) error {
	if len(m.Loans) >= 1 {
		return ErrTooMany
	}
	m.Loans = append(m.Loans, book)
	return nil
}

type Store struct {
	mu     sync.Mutex
	member Member
	pause  func() // pour rendre l'entrelacement certain dans cette démonstration
}

func (s *Store) Get() Member {
	s.mu.Lock()
	defer s.mu.Unlock()
	return Member{Loans: append([]string(nil), s.member.Loans...)}
}
func (s *Store) Save(m Member) { s.mu.Lock(); defer s.mu.Unlock(); s.member = m }

// Update : lire, appliquer fn, écrire, sous UN verrou. Rien n'est écrit si fn échoue.
func (s *Store) Update(fn func(*Member) error) error {
	s.mu.Lock()
	defer s.mu.Unlock()
	m := Member{Loans: append([]string(nil), s.member.Loans...)}
	if err := fn(&m); err != nil {
		return err
	}
	s.member = m
	return nil
}

// Deux façons d'orchestrer. Aucune ne contient la règle.
func borrowUnsafe(s *Store, book string) error {
	m := s.Get()
	s.pause() // les deux requêtes ont lu le même état
	if err := m.Borrow(book); err != nil {
		return err
	}
	s.Save(m)
	return nil
}

func borrow(s *Store, book string) error {
	return s.Update(func(m *Member) error { return m.Borrow(book) })
}

func two(s *Store, f func(*Store, string) error) (accepted int) {
	var wg sync.WaitGroup
	var mu sync.Mutex
	for _, b := range []string{"Nana", "Germinal"} {
		wg.Go(func() {
			if f(s, b) == nil {
				mu.Lock()
				accepted++
				mu.Unlock()
			}
		})
	}
	wg.Wait()
	return accepted
}

func main() {
	var both sync.WaitGroup
	both.Add(2)
	s := &Store{pause: func() { both.Done(); both.Wait() }}
	n := two(s, borrowUnsafe)
	fmt.Printf("Get puis Save : %d demandes acceptées, %d emprunt enregistré (maximum : 1)\n", n, len(s.Get().Loans))

	s = &Store{}
	n = two(s, borrow)
	fmt.Printf("Update        : %d demande acceptée, %d emprunt enregistré\n", n, len(s.Get().Loans))
}
```

Sortie :

```
Get puis Save : 2 demandes acceptées, 1 emprunt enregistré (maximum : 1)
Update        : 1 demande acceptée, 1 emprunt enregistré
```

### Quand ne pas le faire

Séparer a un coût : plus de paquets, plus de fichiers, des traductions entre types. Ce coût ne se justifie
pas pour :

- un **script** ou un outil interne de 200 lignes qu'on jettera ;
- un service **sans règles** : un proxy, un exportateur de métriques, un CRUD qui ne fait que recopier des
  champs entre HTTP et la base. Il n'y a pas de domaine à isoler ; trois couches qui se contentent de
  passer les valeurs à la suivante sont du bruit ;
- un **prototype** dont on ne sait pas encore s'il vivra.

Le bon moment pour séparer est souvent celui où la première règle métier apparaît, ou celui où l'on doit
la tester. Commencer simple (un paquet), séparer quand la douleur est réelle, et le faire **avant** que le
paquet ne fasse 3 000 lignes.

Un outil sans règle : lire, additionner, afficher. Une seule fonction suffit. Elle prend un `io.Reader` et un `io.Writer` : c'est assez pour la tester.

#### Programme complet

```go
package main

import (
	"encoding/csv"
	"errors"
	"fmt"
	"io"
	"log"
	"maps"
	"os"
	"slices"
)

// summarize compte les emprunts par adhérent. Pas de domaine, pas de service, pas d'interface maison :
// il n'y a rien à protéger d'un changement de transport.
func summarize(r io.Reader, w io.Writer) error {
	count := map[string]int{}
	cr := csv.NewReader(r)
	cr.FieldsPerRecord = 2
	for {
		rec, err := cr.Read()
		if errors.Is(err, io.EOF) {
			break
		}
		if err != nil {
			return err
		}
		count[rec[0]]++
	}
	for _, m := range slices.Sorted(maps.Keys(count)) {
		if _, err := fmt.Fprintf(w, "%s\t%d\n", m, count[m]); err != nil {
			return err
		}
	}
	return nil
}

func main() {
	if err := summarize(os.Stdin, os.Stdout); err != nil {
		log.Fatal(err)
	}
	// Le jour où l'on demande « et facturer au-delà de 3, sauf les enfants », une RÈGLE apparaît :
	// c'est le moment d'en faire une fonction à part, testée seule.
}
```

Sortie :

```
ada	2
bob	1
```

## Exemple

Le même comportement deux fois : tout dans un handler (`avant`), puis séparé en domaine, service,
stockage et HTTP.

```go
// Fichier : avant/handler.go
// Package avant : TOUT dans un handler. Ça marche — et rien ne se teste ni ne se réutilise.
package avant

import (
	"encoding/json"
	"net/http"
	"sync"
	"time"
)

var (
	mu    sync.Mutex
	loans = map[string][]time.Time{} // adhérent → dates de retour prévues
)

func Borrow(w http.ResponseWriter, r *http.Request) {
	var in struct {
		BookID string `json:"book_id"`
	}
	if err := json.NewDecoder(r.Body).Decode(&in); err != nil || in.BookID == "" {
		http.Error(w, "requête invalide", http.StatusBadRequest)
		return
	}
	member := r.PathValue("id")
	mu.Lock()
	defer mu.Unlock()
	if len(loans[member]) >= 3 { // règle métier, enfouie dans du HTTP
		http.Error(w, "trop d'emprunts", http.StatusConflict)
		return
	}
	for _, due := range loans[member] {
		if time.Now().After(due) { // horloge non injectable : la règle est très difficile à tester
			http.Error(w, "emprunt en retard", http.StatusConflict)
			return
		}
	}
	due := time.Now().Add(21 * 24 * time.Hour)
	loans[member] = append(loans[member], due)
	w.WriteHeader(http.StatusCreated)
	json.NewEncoder(w).Encode(map[string]any{"book_id": in.BookID, "due": due})
}
```

```go
// Fichier : loan/loan.go
// Package loan est le DOMAINE : les règles du prêt. Il n'importe ni net/http ni database/sql.
package loan

import (
	"errors"
	"fmt"
	"time"
)

const (
	MaxLoans   = 3
	LoanPeriod = 21 * 24 * time.Hour
)

var (
	ErrTooManyLoans = errors.New("nombre maximal d'emprunts atteint")
	ErrOverdue      = errors.New("un emprunt est en retard")
	ErrNotFound     = errors.New("adhérent introuvable")
	ErrInvalid      = errors.New("demande invalide")
)

type Loan struct {
	BookID string
	Due    time.Time
}

type Member struct {
	ID    string
	Loans []Loan
}

// Borrow applique les règles et enregistre l'emprunt. « Maintenant » est un paramètre :
// la règle se teste à n'importe quelle date, sans attendre trois semaines.
func (m *Member) Borrow(bookID string, now time.Time) (Loan, error) {
	if bookID == "" {
		return Loan{}, fmt.Errorf("%w : livre manquant", ErrInvalid)
	}
	if len(m.Loans) >= MaxLoans {
		return Loan{}, ErrTooManyLoans
	}
	for _, l := range m.Loans {
		if now.After(l.Due) {
			return Loan{}, fmt.Errorf("%w : %s attendu le %s", ErrOverdue, l.BookID, l.Due.Format(time.DateOnly))
		}
	}
	l := Loan{BookID: bookID, Due: now.Add(LoanPeriod)}
	m.Loans = append(m.Loans, l)
	return l, nil
}
```

```go
// Fichier : loan/service.go
package loan

import (
	"context"
	"time"
)

// Members est ce dont le service a besoin du stockage — déclaré ici, côté consommateur.
type Members interface {
	Get(ctx context.Context, id string) (Member, error)
	Save(ctx context.Context, m Member) error
}

// Service orchestre : charger, appliquer la règle, enregistrer.
type Service struct {
	members Members
	now     func() time.Time
}

func NewService(members Members, now func() time.Time) *Service {
	return &Service{members: members, now: now}
}

func (s *Service) Borrow(ctx context.Context, memberID, bookID string) (Loan, error) {
	m, err := s.members.Get(ctx, memberID)
	if err != nil {
		return Loan{}, err
	}
	l, err := m.Borrow(bookID, s.now())
	if err != nil {
		return Loan{}, err
	}
	return l, s.members.Save(ctx, m)
}
```

```go
// Fichier : loan/loan_test.go
package loan

import (
	"errors"
	"testing"
	"time"
)

var day0 = time.Date(2026, 3, 1, 10, 0, 0, 0, time.UTC)

func TestBorrowRules(t *testing.T) {
	m := Member{ID: "ada"}
	for _, b := range []string{"a", "b", "c"} {
		if _, err := m.Borrow(b, day0); err != nil {
			t.Fatal(err)
		}
	}
	if _, err := m.Borrow("d", day0); !errors.Is(err, ErrTooManyLoans) {
		t.Fatalf("4e emprunt : %v", err)
	}
	late := Member{ID: "bob", Loans: []Loan{{BookID: "x", Due: day0}}}
	if _, err := late.Borrow("y", day0.Add(time.Hour)); !errors.Is(err, ErrOverdue) {
		t.Fatalf("retard : %v", err)
	}
	if _, err := late.Borrow("y", day0.Add(-time.Hour)); err != nil {
		t.Fatalf("pas encore en retard : %v", err)
	}
}
```

```go
// Fichier : memstore/memstore.go
// Package memstore : un stockage en mémoire qui satisfait loan.Members. Il importe loan
// (pour ses types et ses erreurs) ; loan, lui, ne sait pas que memstore existe.
package memstore

import (
	"context"
	"slices"
	"sync"

	"exemple/loan"
)

type Store struct {
	mu      sync.Mutex
	members map[string]loan.Member
}

func New(ids ...string) *Store {
	s := &Store{members: map[string]loan.Member{}}
	for _, id := range ids {
		s.members[id] = loan.Member{ID: id}
	}
	return s
}

func (s *Store) Get(_ context.Context, id string) (loan.Member, error) {
	s.mu.Lock()
	defer s.mu.Unlock()
	m, ok := s.members[id]
	if !ok {
		return loan.Member{}, loan.ErrNotFound
	}
	m.Loans = slices.Clone(m.Loans) // une copie : l'appelant ne modifie pas le stockage par accident
	return m, nil
}

func (s *Store) Save(_ context.Context, m loan.Member) error {
	s.mu.Lock()
	defer s.mu.Unlock()
	s.members[m.ID] = m
	return nil
}
```

```go
// Fichier : httpapi/httpapi.go
// Package httpapi : la traduction HTTP ↔ domaine, et rien d'autre.
package httpapi

import (
	"encoding/json"
	"errors"
	"net/http"

	"exemple/loan"
)

func Routes(svc *loan.Service) http.Handler {
	mux := http.NewServeMux()
	mux.HandleFunc("POST /members/{id}/loans", func(w http.ResponseWriter, r *http.Request) {
		var in struct {
			BookID string `json:"book_id"`
		}
		if err := json.NewDecoder(http.MaxBytesReader(w, r.Body, 1<<10)).Decode(&in); err != nil {
			http.Error(w, "JSON invalide", http.StatusBadRequest)
			return
		}
		l, err := svc.Borrow(r.Context(), r.PathValue("id"), in.BookID)
		if err != nil {
			http.Error(w, err.Error(), status(err))
			return
		}
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusCreated)
		json.NewEncoder(w).Encode(map[string]any{"book_id": l.BookID, "due": l.Due})
	})
	return mux
}

// status : la seule traduction erreur du domaine → statut HTTP (N7 L5).
func status(err error) int {
	switch {
	case errors.Is(err, loan.ErrInvalid):
		return http.StatusUnprocessableEntity
	case errors.Is(err, loan.ErrNotFound):
		return http.StatusNotFound
	case errors.Is(err, loan.ErrTooManyLoans), errors.Is(err, loan.ErrOverdue):
		return http.StatusConflict
	default:
		return http.StatusInternalServerError
	}
}
```

```go
// Fichier : httpapi/httpapi_test.go
package httpapi

import (
	"net/http/httptest"
	"strings"
	"testing"
	"time"

	"exemple/loan"
	"exemple/memstore"
)

func TestBorrowHTTP(t *testing.T) {
	now := time.Date(2026, 3, 1, 10, 0, 0, 0, time.UTC)
	h := Routes(loan.NewService(memstore.New("ada"), func() time.Time { return now }))
	codes := []int{}
	for _, body := range []string{`{"book_id":"a"}`, `{"book_id":"b"}`, `{"book_id":"c"}`, `{"book_id":"d"}`, `{"book_id":""}`, `{`} {
		rec := httptest.NewRecorder()
		h.ServeHTTP(rec, httptest.NewRequest("POST", "/members/ada/loans", strings.NewReader(body)))
		codes = append(codes, rec.Code)
	}
	rec := httptest.NewRecorder()
	h.ServeHTTP(rec, httptest.NewRequest("POST", "/members/inconnu/loans", strings.NewReader(`{"book_id":"a"}`)))
	codes = append(codes, rec.Code)
	want := []int{201, 201, 201, 409, 422, 400, 404}
	for i := range want {
		if codes[i] != want[i] {
			t.Fatalf("statuts = %v, attendu %v", codes, want)
		}
	}
}
```
`go test -race ./...` passe : `loan` sans serveur ni stockage, `httpapi` avec le vrai domaine et le
stockage en mémoire. Le paquet `avant`, lui, n'a pas de test : pour en écrire un, il faut passer par HTTP,
manipuler la map globale, et contourner `time.Now()` pour tester le retard : écrire une date passée dans la
map, ou simuler l'horloge avec `testing/synctest` (N6 L4).

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `avant.Borrow` | Lecture JSON, règles, horloge, stockage global et réponse dans une seule fonction. |
| `var loans = map…` global | État partagé par tous les tests, impossible à isoler. |
| `loan.Member.Borrow(bookID, now)` | La règle, pure : elle ne lit ni l'horloge ni le stockage. |
| Erreurs du domaine (`ErrTooManyLoans`…) | Le domaine dit **ce qui** s'est passé ; `httpapi.status` décide du statut. |
| `loan.Members` déclarée dans `loan` | L'interface appartient au consommateur ; `memstore` s'y conforme. |
| `Service.now func() time.Time` | L'horloge est une dépendance comme une autre : injectée. |
| `memstore.Get` rend une **copie** des emprunts | L'appelant ne modifie pas l'état stocké sans `Save`. |
| `TestBorrowRules` | Trois règles testées à des dates arbitraires, en microsecondes. |
| `TestBorrowHTTP` | Le transport testé avec le vrai domaine : statuts 201, 409, 422, 400, 404. |

## Erreurs fréquentes

1. **Des règles métier dans les handlers**, ou dans les requêtes SQL.
2. **Un domaine qui importe `net/http`** (pour un statut) ou un paquet de stockage.
3. **`time.Now()` au milieu d'une règle** : on ne la teste plus aux dates qui comptent sans détour.
4. **Un état global** (`var store = …`) au lieu d'une dépendance passée au constructeur.
5. **Des couches qui ne font que recopier** les valeurs à la couche suivante, sans aucune règle.
6. **Séparer par type technique** (`models/`, `controllers/`, `utils/`) au lieu de séparer par
   responsabilité et par domaine.
7. **Attendre que le fichier fasse 3 000 lignes** pour séparer.

Les erreurs 3 et 4 : l'horloge et l'état cachés dans la règle. La correction tient dans la signature.

#### Programme complet

```go
package main

import (
	"fmt"
	"time"
)

// FAUTE : deux dépendances invisibles, l'horloge et une variable globale.
var lastVisit = map[string]time.Time{}

func isActiveHidden(member string) bool {
	return time.Since(lastVisit[member]) < 365*24*time.Hour
}

// CORRIGÉ : tout ce dont la règle dépend est dans sa signature.
func isActive(last, now time.Time) bool { return now.Before(last.AddDate(1, 0, 0)) }

func main() {
	lastVisit["ada"] = time.Now().Add(-time.Hour)
	fmt.Println("version cachée, ada :", isActiveHidden("ada"), "| zoé, jamais venue :", isActiveHidden("zoé"))

	last := time.Date(2024, 2, 29, 9, 0, 0, 0, time.UTC) // un 29 février : le cas à tester
	for _, now := range []time.Time{
		last.AddDate(0, 6, 0),
		time.Date(2025, 3, 1, 8, 59, 59, 0, time.UTC),
		time.Date(2025, 3, 1, 9, 0, 0, 0, time.UTC),
	} {
		fmt.Println(now.Format(time.DateTime), isActive(last, now))
	}
}
```

Sortie :

```
version cachée, ada : true | zoé, jamais venue : false
2024-08-29 09:00:00 true
2025-03-01 08:59:59 true
2025-03-01 09:00:00 false
```

## Bonnes pratiques Go

- Un paquet de domaine par concept métier, nommé d'après le métier (`loan`), sans import technique.
- Les adaptateurs (`httpapi`, `pgstore`, `cli`) importent le domaine, jamais l'inverse.
- Horloge, aléa, identifiants, stockage : passés en paramètre ou injectés.
- Lire régulièrement `go list -f '{{.ImportPath}} → {{join .Imports " "}}' ./...`.
- Commencer simple, séparer quand la première règle mérite un test.

Horloge, identifiants, stockage : trois dépendances injectées, un résultat entièrement prévisible.

#### Programme complet

```go
package main

import (
	"crypto/rand"
	"errors"
	"fmt"
	"time"
)

type Reservation struct {
	ID      string
	Book    string
	Expires time.Time
}

type Saver interface{ Save(Reservation) error }

type Desk struct {
	saver Saver
	now   func() time.Time
	newID func() string
}

func NewDesk(s Saver, now func() time.Time, newID func() string) *Desk {
	return &Desk{saver: s, now: now, newID: newID}
}

func (d *Desk) Reserve(book string) (Reservation, error) {
	if book == "" {
		return Reservation{}, errors.New("livre manquant")
	}
	r := Reservation{ID: d.newID(), Book: book, Expires: d.now().Add(48 * time.Hour)}
	if err := d.saver.Save(r); err != nil {
		return Reservation{}, fmt.Errorf("réserver %q : %w", book, err)
	}
	return r, nil
}

type memory []Reservation

func (m *memory) Save(r Reservation) error { *m = append(*m, r); return nil }

type broken struct{}

func (broken) Save(Reservation) error { return errors.New("disque plein") }

func main() {
	// En test : tout est fixé, on compare la réservation entière.
	at := time.Date(2026, 3, 1, 10, 0, 0, 0, time.UTC)
	fixed := func() time.Time { return at }
	var m memory
	got, err := NewDesk(&m, fixed, func() string { return "R1" }).Reserve("Nana")
	want := Reservation{"R1", "Nana", time.Date(2026, 3, 3, 10, 0, 0, 0, time.UTC)}
	fmt.Println(got == want, len(m) == 1, err)
	_, err = NewDesk(broken{}, fixed, rand.Text).Reserve("Nana")
	fmt.Println(err)

	// En production : les vraies dépendances, choisies à un seul endroit.
	r, _ := NewDesk(&m, time.Now, rand.Text).Reserve("Germinal")
	fmt.Println(len(r.ID) >= 26, r.Expires.After(time.Now()))
}
```

Sortie :

```
true true <nil>
réserver "Nana" : disque plein
true true
```

## Ce que je dois retenir

- Trois responsabilités : transport, règles, stockage/services externes ; elles changent pour des raisons
  différentes.
- Le domaine au centre, sans technologie ; les dépendances pointent vers lui.
- Les imports **sont** l'architecture.
- Une règle qui reçoit « maintenant » en paramètre se teste à n'importe quelle date.
- Ne pas séparer ce qui n'a pas de règles ; séparer dès qu'une règle mérite d'être testée seule.

---

➡️ [Exercices](exercices.md)
