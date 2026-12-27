# Leçon 6 — Domain-Driven Design

> Le *Domain-Driven Design* (DDD) est une approche de conception pour les logiciels dont la difficulté est
> dans le **métier** plutôt que dans la technique : des règles nombreuses, qui changent, et que les
> experts expriment avec leurs propres mots. Il apporte deux choses. Un **vocabulaire tactique** (valeur,
> entité, agrégat, événement) pour écrire un domaine dont les règles ne peuvent pas être contournées. Et
> une idée **stratégique**, les contextes bornés, pour découper un grand système là où le sens des mots
> change. Cette leçon prend les deux, et laisse de côté le reste.

## Objectifs

1. Écrire le code avec le **langage du métier** (langage ubiquitaire).
2. Distinguer **objets valeur** et **entités**, et rendre les valeurs valides par construction.
3. Concevoir un **agrégat** : une racine, des invariants, une frontière de cohérence transactionnelle.
4. Protéger les invariants avec la visibilité des paquets Go.
5. Enregistrer des **événements de domaine**.
6. Reconnaître des **contextes bornés**, et quand le DDD n'est pas utile.

## Explication

### Le langage ubiquitaire

Les bibliothécaires disent « emprunter », « rendre », « prolonger », « pénalité », « exemplaire »,
« cote ». Le code dit `Borrow`, `Return`, `Renew`, `Fines`, `CopyID` — pas `UpdateLoanStatus`,
`SetDueDate` ou `ItemRecord`. Quand un expert dit « on ne peut pas prolonger un emprunt en retard », on
doit trouver cette phrase presque mot pour mot dans `Renew`. Le langage est le même dans les
conversations, les tickets, les tests et le code : c'est ce qui rend les règles **vérifiables par
quelqu'un qui ne lit pas le Go**.

(Le code reste en anglais, par convention de l'écosystème ; ce qui compte est la correspondance un
pour un des termes.)

La phrase de l'expert : « on ne peut pas prêter un livre de la réserve, sauf à un chercheur, et alors pour trois jours seulement ». Première version : juste, et illisible pour lui. Seconde : il peut la relire.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"time"
)

// AVANT : des mots techniques, des codes. Où est la phrase du bibliothécaire ?
func updateStatus(itemType, userType int, now time.Time) (time.Time, bool) {
	if itemType == 2 && userType != 7 {
		return time.Time{}, false
	}
	if itemType == 2 {
		return now.Add(72 * time.Hour), true
	}
	return now.Add(504 * time.Hour), true
}

// APRÈS : les mots du métier.
type Shelf string

const (
	OpenShelves  Shelf = "libre accès"
	ClosedStacks Shelf = "réserve"
)

type Reader struct {
	Name       string
	Researcher bool
}

const (
	usualLoan      = 21 * 24 * time.Hour
	researcherLoan = 3 * 24 * time.Hour
)

var ErrClosedStacks = errors.New("livre de la réserve : prêt aux chercheurs seulement")

// LendTo rend la date de retour.
func LendTo(r Reader, from Shelf, now time.Time) (time.Time, error) {
	switch {
	case from == OpenShelves:
		return now.Add(usualLoan), nil
	case r.Researcher:
		return now.Add(researcherLoan), nil
	default:
		return time.Time{}, ErrClosedStacks
	}
}

func main() {
	now := time.Date(2026, 3, 1, 10, 0, 0, 0, time.UTC)
	_, ok := updateStatus(2, 1, now)
	fmt.Println(ok, "← refusé, mais pourquoi ?")

	for _, r := range []Reader{{"ada", true}, {"bob", false}} {
		for _, s := range []Shelf{OpenShelves, ClosedStacks} {
			due, err := LendTo(r, s, now)
			if err != nil {
				fmt.Printf("%s, %s : %v\n", r.Name, s, err)
				continue
			}
			fmt.Printf("%s, %s : à rendre le %s\n", r.Name, s, due.Format(time.DateOnly))
		}
	}
}
```

Sortie :

```
false ← refusé, mais pourquoi ?
ada, libre accès : à rendre le 2026-03-22
ada, réserve : à rendre le 2026-03-04
bob, libre accès : à rendre le 2026-03-22
bob, réserve : livre de la réserve : prêt aux chercheurs seulement
```

### Objets valeur et entités

| | Objet **valeur** | **Entité** |
|---|---|---|
| Identité | aucune : défini par sa valeur | une identité qui persiste quand ses attributs changent |
| Égalité | par valeur (`==` sur une struct comparable) | par identifiant |
| Mutabilité | immuable : les opérations rendent de nouvelles valeurs | modifiée au fil du temps, par ses méthodes |
| Exemples | `CopyID`, `Money`, une période, une adresse | un adhérent, un emprunt |

Les objets valeur règlent une classe entière de bugs en Go : une `string` peut contenir n'importe quoi,
un `CopyID` **non** — il ne s'obtient que par `ParseCopyID`, qui valide (le champ non exporté interdit
`CopyID{"n'importe quoi"}` hors du paquet). Une fois la valeur construite, plus personne n'a à la
revérifier. Une seule exception, que Go n'interdit pas : la valeur zéro `CopyID{}`, à traiter comme
« absent ». `Money` empêche d'additionner des euros avec un nombre de jours, et de calculer en
`float64` (N4 L3).

Une période de prêt, objet valeur : comparable, immuable, valide par construction. Attention avec `time.Time` : `==` compare aussi le fuseau et l'horloge monotone (N4 L2) ; le constructeur **normalise** pour que l'égalité par valeur ait un sens.

#### Programme complet

```go
// Fichier : lending/lending.go
package lending

import (
	"errors"
	"time"
)

var ErrPeriod = errors.New("la fin doit suivre le début")

// Period : une VALEUR. Champs non exportés, aucune méthode ne modifie le récepteur.
type Period struct{ from, to time.Time }

func NewPeriod(from, to time.Time) (Period, error) {
	from, to = from.UTC().Round(0), to.UTC().Round(0) // Round(0) retire l'horloge monotone
	if !to.After(from) {
		return Period{}, ErrPeriod
	}
	return Period{from, to}, nil
}

func (p Period) Contains(t time.Time) bool { return !t.Before(p.from) && t.Before(p.to) }
func (p Period) Overlaps(o Period) bool    { return p.from.Before(o.to) && o.from.Before(p.to) }

// Extend rend une NOUVELLE période.
func (p Period) Extend(d time.Duration) (Period, error) { return NewPeriod(p.from, p.to.Add(d)) }
func (p Period) String() string {
	return p.from.Format(time.DateOnly) + " → " + p.to.Format(time.DateOnly)
}

// Loan : une ENTITÉ. Son identité survit aux changements ; ses champs changent par ses méthodes.
type Loan struct {
	id     string
	period Period
}

func NewLoan(id string, p Period) *Loan { return &Loan{id, p} }
func (l *Loan) ID() string              { return l.id }
func (l *Loan) Period() Period          { return l.period }
func (l *Loan) SameAs(o *Loan) bool     { return l.id == o.id }
func (l *Loan) Renew(d time.Duration) error {
	p, err := l.period.Extend(d)
	if err != nil {
		return err
	}
	l.period = p
	return nil
}
```

```go
// Fichier : main.go
package main

import (
	"fmt"
	"time"

	"exemple/lending"
)

func main() {
	const day = 24 * time.Hour
	start := time.Date(2026, 3, 1, 9, 0, 0, 0, time.UTC)
	p, _ := lending.NewPeriod(start, start.Add(21*day))
	paris := start.In(time.FixedZone("Paris", 3600))
	q, _ := lending.NewPeriod(paris, paris.Add(21*day))
	fmt.Println("valeurs égales :", p == q, "| dates brutes == :", start == paris)

	longer, _ := p.Extend(7 * day)
	fmt.Println(p, "|", longer, "| p inchangée")
	_, err := p.Extend(-30 * day)
	fmt.Println(err)
	fmt.Println(p.Contains(start), p.Contains(start.Add(21*day)), p.Overlaps(longer))

	a, b := lending.NewLoan("L1", p), lending.NewLoan("L1", p) // deux chargements du même prêt
	fmt.Println("après prolongation :", b.Renew(7*day), a.Period() == b.Period(), "| même entité :", a.SameAs(b))

	// lending.Period{from: start} // ERREUR : cannot refer to unexported field from in struct literal of type lending.Period
	var zero lending.Period // la valeur zéro reste constructible : à traiter comme « absente »
	fmt.Println(zero == lending.Period{}, zero.Contains(start))
}
```

Sortie :

```
valeurs égales : true | dates brutes == : false
2026-03-01 → 2026-03-22 | 2026-03-01 → 2026-03-29 | p inchangée
la fin doit suivre le début
true false true
après prolongation : <nil> false | même entité : true
true false
```

### L'agrégat

Un **agrégat** est un groupe d'objets (une entité racine et ce qu'elle contient) qui forme une unité de
cohérence :

- on n'y accède **que par la racine** (`Member`) ; les objets internes (`loan`) ne sont pas visibles de
  l'extérieur ;
- la racine garantit les **invariants** (« 3 emprunts au plus », « plus d'emprunt au-delà de 5 € de
  pénalités », « une prolongation au plus, jamais en retard ») : aucune séquence d'appels publics ne peut
  les violer ;
- c'est l'unité de **chargement et d'enregistrement** : on charge un adhérent entier, on le modifie par ses
  méthodes, on l'enregistre entier, **dans une transaction** (N8 L4). Un agrégat = une transaction ;
- les références vers un **autre** agrégat se font par **identifiant** (`CopyID`), pas par pointeur.

En Go, la protection est assurée par le **paquet** : les champs de `Member` ne sont pas exportés, donc
`ada.loans = nil` ne compile pas en dehors de `lending`. C'est pour cela que l'exemple teste depuis un
paquet externe (`lending_test`) : il ne voit que ce qu'un autre paquet verrait.

Choisir la **taille** d'un agrégat est la décision difficile. Trop gros (une `Library` qui contient tous
les adhérents), et chaque emprunt verrouille toute la bibliothèque. Trop petit, et les invariants qui
couvrent plusieurs objets ne peuvent plus être garantis (la leçon 1, défi : « un exemplaire n'a qu'un
emprunteur » couvre l'exemplaire **et** l'adhérent). Règle pratique : un agrégat aussi petit que possible,
autour d'un invariant qui doit être **immédiatement** vrai ; les règles entre agrégats acceptent souvent
une cohérence **à terme**, par événements (leçon 8).

Un autre agrégat : un panier de réservations. L'invariant porte sur l'**ensemble** (au plus 3 titres, sans doublon, plus rien après validation) ; aucun élément ne peut donc le garantir seul. Remarquer que `Titles` rend une copie : rendre la slice interne ouvrirait une porte de derrière.

#### Programme complet

```go
// Fichier : basket/basket.go
package basket

import (
	"errors"
	"slices"
)

var (
	ErrFull      = errors.New("3 titres au plus")
	ErrDuplicate = errors.New("titre déjà présent")
	ErrConfirmed = errors.New("panier déjà validé")
	ErrEmpty     = errors.New("panier vide")
)

// Basket est la racine : tout passe par elle.
type Basket struct {
	memberID  string // un AUTRE agrégat : son identifiant, pas un pointeur
	lines     []line
	confirmed bool
}

type line struct{ title string } // interne : invisible du reste du programme

func New(memberID string) *Basket { return &Basket{memberID: memberID} }

func (b *Basket) Add(title string) error {
	switch {
	case b.confirmed:
		return ErrConfirmed
	case len(b.lines) >= 3:
		return ErrFull
	case slices.Contains(b.lines, line{title}):
		return ErrDuplicate
	}
	b.lines = append(b.lines, line{title})
	return nil
}

func (b *Basket) Confirm() error {
	if b.confirmed {
		return ErrConfirmed
	}
	if len(b.lines) == 0 {
		return ErrEmpty
	}
	b.confirmed = true
	return nil
}

func (b *Basket) MemberID() string { return b.memberID }

// Titles rend une COPIE.
func (b *Basket) Titles() []string {
	out := make([]string, len(b.lines))
	for i, l := range b.lines {
		out[i] = l.title
	}
	return out
}
```

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/basket"
)

func main() {
	b := basket.New("ada")
	fmt.Println("valider vide :", b.Confirm())
	for _, t := range []string{"Nana", "Nana", "Germinal", "La Curée", "L'Argent"} {
		fmt.Println(t, ":", b.Add(t))
	}
	ts := b.Titles()
	ts[0] = "pirate" // ne modifie que la copie
	fmt.Println(b.Titles())
	fmt.Println("valider :", b.Confirm(), "| ajouter ensuite :", b.Add("X"))
	// b.lines = nil // ERREUR : b.lines undefined (cannot refer to unexported field lines)
}
```

Sortie :

```
valider vide : panier vide
Nana : <nil>
Nana : titre déjà présent
Germinal : <nil>
La Curée : <nil>
L'Argent : 3 titres au plus
[Nana Germinal La Curée]
valider : <nil> | ajouter ensuite : panier déjà validé
```

### Les événements de domaine

Quand quelque chose d'important arrive (« exemplaire rendu avec 28 jours de retard »), l'agrégat
**l'enregistre** sous la forme d'un événement, nommé au passé dans le langage du métier. Il ne l'envoie
pas lui-même (il ne connaît ni courriel ni file de messages) : le service les récupère après coup
(`PullEvents`), les enregistre avec l'agrégat dans la même transaction, et ils seront publiés plus tard
(leçon 8, *outbox*). D'autres parties du système réagissent : notifier l'adhérent, mettre à jour des
statistiques, débloquer une réservation.

Les événements sont ici des **types**, un par fait : plus précis qu'un nom et un texte. Le service enregistre l'état et les événements ensemble, et ne vide la liste qu'après un enregistrement réussi.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"time"
)

// Des faits, au passé. Une interface scellée (méthode non exportée) en ferme la liste au paquet.
type Event interface{ isEvent() }

type LateReturn struct {
	Member, Copy string
	Days         int
}
type MemberSuspended struct {
	Member string
	Until  time.Time
}

func (LateReturn) isEvent()      {}
func (MemberSuspended) isEvent() {}

type Member struct {
	id     string
	late   int // retours en retard
	events []Event
}

func (m *Member) ReturnLate(copyID string, days int, now time.Time) {
	m.late++
	m.events = append(m.events, LateReturn{m.id, copyID, days})
	if m.late == 2 {
		m.events = append(m.events, MemberSuspended{m.id, now.AddDate(0, 1, 0)})
	}
}

// Store écrit l'état ET les événements, ou rien : une transaction (leçon 8 : l'outbox).
type Store struct {
	late   map[string]int
	outbox []Event
	broken bool
}

func (s *Store) Save(m *Member) error {
	if s.broken {
		return errors.New("base injoignable")
	}
	s.late[m.id] = m.late
	s.outbox = append(s.outbox, m.events...)
	m.events = nil // seulement après succès
	return nil
}

func handle(e Event) string { // un abonné : il réagit à ce qui le concerne
	switch e := e.(type) {
	case LateReturn:
		return fmt.Sprintf("statistiques : %s, %d jours", e.Copy, e.Days)
	case MemberSuspended:
		return fmt.Sprintf("courriel à %s : suspension jusqu'au %s", e.Member, e.Until.Format(time.DateOnly))
	default:
		return fmt.Sprintf("ignoré : %T", e)
	}
}

func main() {
	now := time.Date(2026, 3, 1, 0, 0, 0, 0, time.UTC)
	st := &Store{late: map[string]int{}, broken: true}
	ada := &Member{id: "ada"}
	ada.ReturnLate("EX-1", 4, now)
	fmt.Println(st.Save(ada), "→ conservés :", len(ada.events), "publiés :", len(st.outbox))

	st.broken = false
	ada.ReturnLate("EX-2", 9, now)
	fmt.Println(st.Save(ada), "→ conservés :", len(ada.events), "publiés :", len(st.outbox))
	for _, e := range st.outbox {
		fmt.Println(" ", handle(e))
	}
}
```

Sortie :

```
base injoignable → conservés : 1 publiés : 0
<nil> → conservés : 0 publiés : 3
  statistiques : EX-1, 4 jours
  statistiques : EX-2, 9 jours
  courriel à ada : suspension jusqu'au 2026-04-01
```

### Les contextes bornés

Dans une bibliothèque, « livre » désigne au **catalogue** une œuvre (titre, auteurs, résumé, ISBN), et au
**prêt** un exemplaire physique (une cote, un état, un emprunteur). Un seul type `Book` qui servirait les
deux grossirait de champs que chaque partie ignore, et chaque changement de l'un menacerait l'autre.

Un **contexte borné** est une frontière à l'intérieur de laquelle un modèle et ses mots ont un sens unique.
Le catalogue et le prêt sont deux contextes, chacun avec son modèle ; ils communiquent par des
identifiants (« l'exemplaire EX-1 est un exemplaire de l'œuvre ISBN 978… ») et des événements, pas en
partageant des structs ou des tables. En Go, un contexte borné correspond naturellement à un paquet (ou un
groupe de paquets) — et c'est la base du **monolithe modulaire** de la leçon 7.

Le mot « livre » dans deux paquets, avec deux sens et deux types. Le seul lien est l'ISBN. (Le défi de la leçon va plus loin : réaction au retrait d'une œuvre, et test d'indépendance.)

#### Programme complet

```go
// Fichier : catalog/catalog.go
// Package catalog : ici, un livre est une ŒUVRE.
package catalog

import "fmt"

type Book struct {
	ISBN    string
	Title   string
	Authors []string
}

func (b Book) Notice() string { return fmt.Sprintf("%s, par %s", b.Title, b.Authors[0]) }
```

```go
// Fichier : shelving/shelving.go
// Package shelving : ici, un livre est un OBJET, avec un poids et une place.
package shelving

import "errors"

type Book struct {
	ISBN  string // la référence vers l'autre contexte : une valeur, pas un type importé
	Grams int
}

var ErrTooHeavy = errors.New("étagère surchargée")

type Shelf struct {
	Max   int
	books []Book
}

func (s *Shelf) Put(b Book) error {
	total := b.Grams
	for _, x := range s.books {
		total += x.Grams
	}
	if total > s.Max {
		return ErrTooHeavy
	}
	s.books = append(s.books, b)
	return nil
}
```

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/catalog"
	"exemple/shelving"
)

func main() {
	work := catalog.Book{ISBN: "9782070360420", Title: "La Peste", Authors: []string{"Albert Camus"}}
	fmt.Println(work.Notice())

	s := &shelving.Shelf{Max: 500}
	for range 3 { // trois exemplaires de la même œuvre
		fmt.Println(s.Put(shelving.Book{ISBN: work.ISBN, Grams: 200}))
	}
	// s.Put(work) // ERREUR : cannot use work (variable of struct type catalog.Book) as shelving.Book value in argument to s.Put
}
```

Sortie :

```
$ go run .
La Peste, par Albert Camus
<nil>
<nil>
étagère surchargée
$ go list -f '{{.ImportPath}} → {{join .Imports " "}}' ./catalog ./shelving
exemple/catalog → fmt
exemple/shelving → errors
```

### Quand ne pas le faire

- **Un domaine pauvre** (CRUD, administration de données, intégration technique) : agrégats et objets
  valeur ajoutent des types et des conversions sans protéger aucune règle.
- **Le DDD « complet »** avec usines, répertoires, services de domaine, services d'application, couches
  anti-corruption pour un service de dix règles : le vocabulaire tactique ne vaut que là où les invariants
  sont réels.
- **Des objets valeur pour tout** (`FirstName`, `LastName`, `Comment`…) : seulement pour les valeurs qui
  ont des **règles** (format, plage, unité).

La partie la plus rentable, presque toujours : le langage du métier dans le code, des objets valeur pour
les quelques notions qui ont des règles, et des invariants protégés par la visibilité du paquet.

Où mettre un objet valeur ? Là où il y a une règle. Un commentaire n'en a pas : une `string` suffit.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"strings"
)

// Un ISBN-13 a une vraie règle (sa clé de contrôle) : il mérite un type.
type ISBN struct{ digits string }

func ParseISBN(s string) (ISBN, error) {
	d := strings.NewReplacer("-", "", " ", "").Replace(s)
	if len(d) != 13 {
		return ISBN{}, errors.New("ISBN : 13 chiffres attendus")
	}
	sum := 0
	for i := range len(d) {
		if d[i] < '0' || d[i] > '9' {
			return ISBN{}, errors.New("ISBN : chiffres seulement")
		}
		n := int(d[i] - '0')
		if i%2 == 1 {
			n *= 3
		}
		sum += n
	}
	if sum%10 != 0 {
		return ISBN{}, errors.New("ISBN : clé de contrôle fausse")
	}
	return ISBN{d}, nil
}

func (i ISBN) String() string { return i.digits }

// Un avis de lecteur : aucune règle sur le texte. « type Comment struct{ v string } » n'apporterait rien.
type Review struct {
	Book    ISBN
	Comment string
}

func main() {
	for _, s := range []string{"978-2-07-036042-0", "978-2-07-036042-1", "42", "978-2-07-O36042-0"} {
		id, err := ParseISBN(s)
		if err != nil {
			fmt.Println(s, ":", err)
			continue
		}
		fmt.Printf("%+v\n", Review{id, "à lire"})
	}
}
```

Sortie :

```
{Book:9782070360420 Comment:à lire}
978-2-07-036042-1 : ISBN : clé de contrôle fausse
42 : ISBN : 13 chiffres attendus
978-2-07-O36042-0 : ISBN : chiffres seulement
```

## Exemple

Le contexte « prêt » : deux objets valeur, un agrégat `Member` qui protège trois invariants, et ses
événements. La fonction d'exemple est écrite **depuis un autre paquet** (`lending_test`) ; sa sortie est
vérifiée par `go test`.

```go
// Fichier : lending/values.go
// Package lending : le contexte « prêt ». Langage du métier : emprunter, rendre, prolonger, pénalité.
package lending

import (
	"errors"
	"fmt"
	"strings"
)

// CopyID : objet VALEUR. Défini par sa valeur, immuable, valide par construction.
type CopyID struct{ v string }

func ParseCopyID(s string) (CopyID, error) {
	s = strings.TrimSpace(s)
	if num, ok := strings.CutPrefix(s, "EX-"); !ok || num == "" {
		return CopyID{}, fmt.Errorf("cote d'exemplaire %q : %w (EX-…)", s, ErrInvalid)
	}
	return CopyID{s}, nil
}

func (c CopyID) String() string { return c.v }

// Money : montant en centimes. Les opérations rendent de NOUVELLES valeurs.
type Money struct{ cents int64 }

func Cents(c int64) Money                { return Money{c} }
func (m Money) Add(o Money) Money        { return Money{m.cents + o.cents} }
func (m Money) GreaterThan(o Money) bool { return m.cents > o.cents }

func (m Money) String() string {
	c, sign := m.cents, ""
	if c < 0 { // sans ce cas, -5 centimes s'écrirait « 0,-5 € »
		c, sign = -c, "-"
	}
	return fmt.Sprintf("%s%d,%02d €", sign, c/100, c%100)
}

var ErrInvalid = errors.New("valeur invalide")
```

```go
// Fichier : lending/member.go
package lending

import (
	"errors"
	"fmt"
	"time"
)

var (
	ErrTooManyLoans  = errors.New("nombre maximal d'emprunts atteint")
	ErrUnpaidFines   = errors.New("pénalités impayées au-delà du seuil")
	ErrNotBorrowed   = errors.New("exemplaire non emprunté par cet adhérent")
	ErrRenewalDenied = errors.New("prolongation refusée")
)

const (
	MaxLoans    = 3
	LoanPeriod  = 21 * 24 * time.Hour
	MaxRenewals = 1
)

// Non exportées : une VARIABLE exportée serait modifiable par n'importe quel paquet.
var (
	finePerDay = Cents(20)  // 0,20 € par jour entamé
	fineLimit  = Cents(500) // au-delà de 5 €, plus d'emprunt
)

// loan : ENTITÉ interne à l'agrégat (identité : la cote de l'exemplaire). Invisible de l'extérieur.
type loan struct {
	copy     CopyID
	due      time.Time
	renewals int
}

// Event : ce qui s'est passé, dans le langage du métier. Collecté par l'agrégat (leçon 8).
type Event struct {
	Name string
	At   time.Time
	Data string
}

// Member : RACINE de l'agrégat. Tous les changements passent par ses méthodes,
// qui garantissent les invariants. Les champs non exportés empêchent tout contournement.
type Member struct {
	id     string
	loans  []loan
	fines  Money
	events []Event
}

func NewMember(id string) *Member { return &Member{id: id} }

func (m *Member) ID() string     { return m.id }
func (m *Member) LoanCount() int { return len(m.loans) }
func (m *Member) Fines() Money   { return m.fines }

// PullEvents rend les événements enregistrés et vide la liste.
func (m *Member) PullEvents() []Event {
	ev := m.events
	m.events = nil
	return ev
}

func (m *Member) record(name string, at time.Time, data string) {
	m.events = append(m.events, Event{name, at, data})
}

// Borrow : invariants « 3 au plus » et « pénalités sous le seuil ».
func (m *Member) Borrow(c CopyID, now time.Time) error {
	if len(m.loans) >= MaxLoans {
		return ErrTooManyLoans
	}
	if m.fines.GreaterThan(fineLimit) {
		return fmt.Errorf("%w (%s)", ErrUnpaidFines, m.fines)
	}
	m.loans = append(m.loans, loan{copy: c, due: now.Add(LoanPeriod)})
	m.record("ExemplaireEmprunté", now, c.String())
	return nil
}

// Return : calcule et ajoute la pénalité de retard.
func (m *Member) Return(c CopyID, now time.Time) (Money, error) {
	for i, l := range m.loans {
		if l.copy != c {
			continue
		}
		m.loans = append(m.loans[:i], m.loans[i+1:]...)
		fine := Cents(0)
		if late := now.Sub(l.due); late > 0 {
			days := int64((late + 24*time.Hour - 1) / (24 * time.Hour))
			fine = Money{days * finePerDay.cents}
			m.fines = m.fines.Add(fine)
		}
		m.record("ExemplaireRendu", now, fmt.Sprintf("%s pénalité=%s", c, fine))
		return fine, nil
	}
	return Cents(0), ErrNotBorrowed
}

// Renew : une prolongation au plus, et jamais d'un emprunt déjà en retard.
func (m *Member) Renew(c CopyID, now time.Time) error {
	for i := range m.loans {
		l := &m.loans[i]
		if l.copy != c {
			continue
		}
		switch {
		case l.renewals >= MaxRenewals:
			return fmt.Errorf("%w : déjà prolongé", ErrRenewalDenied)
		case now.After(l.due):
			return fmt.Errorf("%w : emprunt en retard", ErrRenewalDenied)
		}
		l.renewals++
		l.due = l.due.Add(LoanPeriod)
		m.record("EmpruntProlongé", now, c.String())
		return nil
	}
	return ErrNotBorrowed
}
```

```go
// Fichier : lending/example_test.go
// Un test du paquet EXTERNE (lending_test) : il ne voit que ce qu'un autre paquet verrait.
package lending_test

import (
	"fmt"
	"time"

	"exemple/lending"
)

func Example() {
	day := func(d int) time.Time { return time.Date(2026, 3, d, 10, 0, 0, 0, time.UTC) }
	cp := func(s string) lending.CopyID { c, _ := lending.ParseCopyID(s); return c }

	if _, err := lending.ParseCopyID("42"); err != nil {
		fmt.Println("valeur :", err)
	}

	ada := lending.NewMember("ada")
	for _, c := range []string{"EX-1", "EX-2", "EX-3", "EX-4"} {
		fmt.Printf("emprunt %s : %v\n", c, ada.Borrow(cp(c), day(1)))
	}
	fmt.Println("prolongation EX-1 :", ada.Renew(cp("EX-1"), day(10)))
	fmt.Println("prolongation EX-1 :", ada.Renew(cp("EX-1"), day(11)))

	// EX-2 rendu avec 28 jours de retard (attendu le 22 mars, rendu le 19 avril).
	fine, _ := ada.Return(cp("EX-2"), day(1).AddDate(0, 0, 49))
	fmt.Println("pénalité EX-2 :", fine, "— total dû :", ada.Fines())
	fmt.Println("emprunt EX-5 :", ada.Borrow(cp("EX-5"), day(1).AddDate(0, 0, 49)))

	// ada.loans = nil   → ne compile pas : l'invariant ne peut pas être contourné de l'extérieur.

	for _, e := range ada.PullEvents() {
		fmt.Printf("événement %s %s %s\n", e.At.Format("01-02"), e.Name, e.Data)
	}
	fmt.Println("événements restants :", len(ada.PullEvents()))
	// Output:
	// valeur : cote d'exemplaire "42" : valeur invalide (EX-…)
	// emprunt EX-1 : <nil>
	// emprunt EX-2 : <nil>
	// emprunt EX-3 : <nil>
	// emprunt EX-4 : nombre maximal d'emprunts atteint
	// prolongation EX-1 : <nil>
	// prolongation EX-1 : prolongation refusée : déjà prolongé
	// pénalité EX-2 : 5,60 € — total dû : 5,60 €
	// emprunt EX-5 : pénalités impayées au-delà du seuil (5,60 €)
	// événement 03-01 ExemplaireEmprunté EX-1
	// événement 03-01 ExemplaireEmprunté EX-2
	// événement 03-01 ExemplaireEmprunté EX-3
	// événement 03-10 EmpruntProlongé EX-1
	// événement 04-19 ExemplaireRendu EX-2 pénalité=5,60 €
	// événements restants : 0
}
```
`go test ./...` passe.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `CopyID{v string}` + `ParseCopyID` | Valeur valide par construction ; hors du paquet, la seule autre valeur possible est la valeur zéro `CopyID{}`. |
| `Money` et ses méthodes | Les opérations rendent de nouvelles valeurs ; aucune arithmétique en `float64`. |
| `loan` non exporté | Entité interne à l'agrégat : invisible et inaccessible de l'extérieur. |
| `Member` aux champs non exportés | La seule façon de changer un adhérent est d'appeler ses méthodes ; `ada.loans = nil` ne compile pas. |
| `Borrow`, `Return`, `Renew` | Les invariants, dans les mots du métier ; chaque refus est une erreur nommée. |
| Pénalité 5,60 € = 28 jours × 0,20 € | Rendu le 19 avril, attendu le 22 mars : 28 jours entamés. |
| `EX-5` refusé | L'invariant « pénalités sous le seuil » joue immédiatement après le retour. |
| `record` et `PullEvents` | L'agrégat note ce qui s'est passé ; il ne publie rien lui-même. Les événements sont vidés une fois lus. |
| Test dans `lending_test` | Il vérifie le comportement **tel qu'un autre paquet le voit**. |

## Erreurs fréquentes

1. **Des noms techniques** (`UpdateStatus`, `SetDue`) à la place des mots du métier.
2. **Des champs exportés** sur un agrégat : n'importe quel paquet contourne les invariants.
3. **Des valeurs primitives partout** (`string` pour une cote, `float64` pour de l'argent).
4. **Un agrégat géant** qui verrouille tout, ou **trop petit** pour garantir ses invariants.
5. **Des pointeurs entre agrégats** au lieu d'identifiants.
6. **Un agrégat qui envoie lui-même** courriels ou messages.
7. **Un seul modèle** pour des contextes où les mots n'ont pas le même sens.
8. **Tout le vocabulaire DDD** appliqué à un domaine sans règles.

Les erreurs 2 et 3 : un agrégat aux champs exportés, et de l'argent en `float64`.

#### Programme complet

```go
package main

import "fmt"

// FAUTE : tout est exporté. La règle existe, et rien n'oblige à passer par elle.
type OpenMember struct {
	Loans []string
	Fines float64
}

func (m *OpenMember) Borrow(b string) bool {
	if len(m.Loans) >= 3 || m.Fines > 0.30 {
		return false
	}
	m.Loans = append(m.Loans, b)
	return true
}

type Cents int64

func main() {
	m := &OpenMember{Loans: []string{"a", "b", "c"}}
	fmt.Println("par la méthode :", m.Borrow("d"))
	m.Loans = append(m.Loans, "d") // n'importe quel paquet peut écrire cette ligne
	fmt.Println("en direct      :", len(m.Loans), "emprunts")

	n := &OpenMember{}
	for range 3 {
		n.Fines += 0.10 // trois pénalités de 10 centimes : le seuil de 30 n'est pas DÉPASSÉ
	}
	fmt.Println(n.Fines, "→ emprunt accepté :", n.Borrow("a"))
	var c Cents
	for range 3 {
		c += 10
	}
	fmt.Println(c, "→ seuil dépassé :", c > 30)
}
```

Sortie :

```
par la méthode : false
en direct      : 4 emprunts
0.30000000000000004 → emprunt accepté : false
30 → seuil dépassé : false
```

## Bonnes pratiques Go

- Le langage du métier dans les noms de types, méthodes et erreurs.
- Objets valeur avec champ non exporté et constructeur qui valide, pour les notions qui ont des règles.
- Agrégat : racine aux champs non exportés, méthodes qui garantissent les invariants, testé depuis un
  paquet externe.
- Un agrégat chargé et enregistré entier, dans une transaction.
- Événements de domaine enregistrés par l'agrégat, récupérés et publiés par le service.
- Un contexte borné par paquet (ou groupe de paquets) ; échanges par identifiants et événements.

Un agrégat testé de l'extérieur, comme le verrait un autre paquet, avec une séquence d'opérations **quelconque** : après chacune, l'invariant doit tenir.

#### Programme complet

```go
// Fichier : quota.go
// Package quota : un crédit d'heures de salle de travail, 10 au plus par semaine.
package quota

import "errors"

var ErrQuota = errors.New("quota dépassé")

type Quota struct{ used int }

const Max = 10

func (q *Quota) Book(hours int) error {
	if hours < 1 {
		return errors.New("au moins une heure")
	}
	if hours > Max-q.used { // et non q.used+hours > Max : aucun débordement possible
		return ErrQuota
	}
	q.used += hours
	return nil
}

func (q *Quota) Cancel(hours int) error {
	if hours < 1 || hours > q.used {
		return errors.New("annulation impossible")
	}
	q.used -= hours
	return nil
}

func (q *Quota) Left() int { return Max - q.used }
```

```go
// Fichier : quota_test.go
package quota_test

import (
	"math"
	"math/rand/v2"
	"testing"

	"exemple"
)

func TestInvariant(t *testing.T) {
	r := rand.New(rand.NewPCG(1, 2)) // graine fixe : un échec se rejoue
	q := &quota.Quota{}
	values := []int{math.MinInt, -1, 0, 1, 3, 7, 10, 11, math.MaxInt}
	for step := range 10_000 {
		h := values[r.IntN(len(values))]
		if r.IntN(2) == 0 {
			q.Book(h)
		} else {
			q.Cancel(h)
		}
		if left := q.Left(); left < 0 || left > quota.Max {
			t.Fatalf("étape %d, valeur %d : reste %d", step, h, left)
		}
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestInvariant
--- PASS: TestInvariant (0.00s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- Langage ubiquitaire : les mots des experts, un pour un, dans le code.
- Valeur : sans identité, immuable, valide par construction. Entité : une identité qui persiste.
- Agrégat : une racine, des invariants, une transaction ; on n'y touche que par la racine.
- En Go, la visibilité du paquet protège les invariants.
- Contexte borné : là où un mot a un seul sens ; un paquet en Go.

---

➡️ [Exercices](exercices.md)
