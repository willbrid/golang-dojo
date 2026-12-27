# Leçon 8 — Packages et visibilité

## Objectifs

1. Découper un programme en packages et comprendre ce qui les délimite.
2. Maîtriser la visibilité par la casse, et ce qu'elle protège réellement.
3. Éviter les cycles d'import — contrainte stricte de Go, et pourquoi elle est saine.
4. Connaître `internal/`, `init()`, les imports nommés et l'import anonyme.

## Explication

### Le package est le répertoire

Rappel du niveau 1 : tous les fichiers `.go` d'un même répertoire appartiennent au **même**
package, et ils se voient mutuellement **sans import**. Le découpage en fichiers est un
confort de lecture ; le découpage en **répertoires** est le vrai découpage architectural.

```
monprojet/
├── go.mod                  module github.com/user/monprojet
├── main.go                 package main
├── store/
│   ├── store.go            package store
│   └── memory.go           package store  ← même package que store.go
└── api/
    └── handler.go          package api
```

```go
import "github.com/user/monprojet/store"

s := store.New()
```

Le chemin d'import est **chemin du module + chemin relatif du répertoire**. Le nom utilisé
dans le code est le nom déclaré par `package`, pas le dernier segment du chemin — ils sont
identiques par convention, et s'en écarter est une source de confusion.

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/store"
	"exemple/text" // chemin : exemple/text ; nom déclaré dans le package : text
)

func main() {
	s := store.New()
	s.Put("b", "deux")
	s.Put("a", "un")
	fmt.Println(s.Keys())
	fmt.Println(text.Title("go"))
}
```

```go
// Fichier : store/store.go
// Package store range des chaînes par clé.
package store

type Store struct{ items map[string]string }

func New() *Store { return &Store{items: map[string]string{}} }

func (s *Store) Put(k, v string) { s.items[k] = v }
```

```go
// Fichier : store/keys.go
package store // même répertoire, même package : Store et items sont visibles sans import

import (
	"maps"
	"slices"
)

func (s *Store) Keys() []string { return slices.Sorted(maps.Keys(s.items)) }
```

```go
// Fichier : text/text.go
// Package text met en forme du texte.
package text

import "strings"

func Title(s string) string { return "== " + strings.ToUpper(s) + " ==" }
```

Sortie :

```
[a b]
== GO ==
```

### La visibilité tient en une règle

**Un identifiant commençant par une majuscule est exporté ; sinon il est interne au package.**

```go
package store

type User struct {
	ID   int      // exporté
	Name string   // exporté
	salt []byte   // NON exporté : invisible hors du package
}

func New() *Store       { … }   // exporté
func validate(u User) error { … } // interne
```

Cela s'applique aux types, fonctions, méthodes, champs, constantes et variables. Il n'y a ni
`public`, ni `private`, ni `protected`, ni `friend`. Le **package** est l'unité
d'encapsulation : à l'intérieur, tout est accessible ; à l'extérieur, seuls les identifiants
exportés le sont.

Conséquence de conception : **l'encapsulation en Go se pense au niveau du package**, pas du
type. Deux types du même package peuvent tripatouiller mutuellement leurs champs privés —
c'est voulu, et c'est pourquoi un package doit rester cohérent.

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/account"
)

func main() {
	a := account.Open("Alice", 100)
	fmt.Println(a.Owner, a.Balance())
	a.Owner = "Alicia" // champ exporté : modifiable par tous
	// a.balance = 1_000_000 // ERREUR : a.balance undefined (type *account.Account has no field or method balance, but does have method Balance)
	// a.audit() // ERREUR : a.audit undefined (cannot refer to unexported method audit)

	b := account.Open("Bob", 0)
	account.Transfer(a, b, 30)
	fmt.Println(a.Balance(), b.Balance())

	// %+v lit les champs non exportés pour les AFFICHER ; il ne permet pas de les modifier.
	fmt.Printf("%+v\n", *b)
}
```

```go
// Fichier : account/account.go
// Package account gère des comptes.
package account

type Account struct {
	Owner   string // exporté
	balance int    // non exporté
}

func Open(owner string, initial int) *Account { return &Account{Owner: owner, balance: initial} }

func (a *Account) Balance() int { return a.balance }

func (a *Account) audit() bool { return a.balance >= 0 }

// Transfer touche aux champs privés de DEUX comptes : permis, on est dans leur package.
func Transfer(from, to *Account, amount int) bool {
	if amount <= 0 || amount > from.balance {
		return false
	}
	from.balance -= amount
	to.balance += amount
	return from.audit() && to.audit()
}
```

Sortie :

```
Alice 100
70 30
{Owner:Bob balance:30}
```

### Nommer un package

Le nom du package **fait partie** du nom de tout ce qu'il exporte. `store.New()`,
`http.Client`, `bytes.Buffer` se lisent comme des phrases.

Règles :
- **Court, en minuscules, un seul mot**, sans souligné ni majuscule : `store`, `httputil`,
  `strconv`.
- **Pas de bégaiement** : `store.StoreUser` est mauvais, `store.User` est bon.
  `http.HTTPServer` serait absurde ; c'est `http.Server`.
- **Pas de fourre-tout** : `util`, `common`, `helpers`, `base`, `misc` ne disent rien de ce
  qu'ils contiennent et grossissent indéfiniment. Si un package s'appelle `util`, c'est qu'on
  n'a pas décidé de son rôle.
- Le nom décrit **ce que le package fournit**, pas ce qu'il contient : `list`, pas `lists` ;
  `sort`, pas `sorting`.

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/basket"
)

func main() {
	b := basket.New() // et non basket.NewBasket()
	b.Add(basket.Item{Name: "pain", Cents: 120})
	b.Add(basket.Item{Name: "lait", Cents: 95})
	fmt.Println(b.Len(), "articles,", b.Total(), "centimes")
}
```

```go
// Fichier : basket/basket.go
// Package basket représente un panier d'achat.
package basket

// Item est un article. Vu du dehors : basket.Item, sans bégaiement.
type Item struct {
	Name  string
	Cents int
}

// Basket est un panier. Sa zéro-valeur est vide et utilisable.
type Basket struct{ items []Item }

// New crée un panier vide.
func New() *Basket { return &Basket{} }

// Add ajoute un article.
func (b *Basket) Add(it Item) { b.items = append(b.items, it) }

// Len retourne le nombre d'articles.
func (b *Basket) Len() int { return len(b.items) }

// Total retourne le prix total, en centimes.
func (b *Basket) Total() (sum int) {
	for _, it := range b.items {
		sum += it.Cents
	}
	return sum
}
```

Sortie :

```
2 articles, 215 centimes
```

### Les cycles d'import sont interdits

```
package a  →  importe b
package b  →  importe a          ← ERREUR : import cycle not allowed
```

Go refuse **catégoriquement** les cycles d'import, à la compilation. Ce n'est pas une
limitation à contourner : c'est une contrainte qui force à réfléchir au sens des dépendances.

Trois façons de casser un cycle :

1. **Extraire ce qui est partagé** dans un troisième package dont les deux dépendent.
   C'est presque toujours la bonne réponse — le cycle révèle qu'un concept commun n'a pas été
   nommé.
2. **Inverser une dépendance avec une interface**, définie côté consommateur (leçon 4).
   `a` définit l'interface dont il a besoin ; `b` l'implémente sans le savoir et sans importer `a`.
3. **Fusionner** les deux packages, s'ils sont en réalité un seul concept découpé arbitrairement.

Un cycle n'est jamais un problème d'outillage : c'est un problème de conception rendu visible.

Premier programme : le cycle, et le refus de la commande `go`.

#### Programme complet : le cycle

```go
// Fichier : order/order.go
package order

import "exemple/user"

type Order struct {
	ID    int
	Owner user.User
}
```

```go
// Fichier : user/user.go
package user

import "exemple/order" // order importe déjà user

type User struct{ Name string }

func Count(orders []order.Order) int { return len(orders) }
```

Sortie :

```
$ go build ./...
package exemple/order
	imports exemple/user from order.go
	imports exemple/order from user.go: import cycle not allowed
```

Second programme : le même besoin sans cycle. `user` déclare l'interface qui lui suffit, et
n'importe plus `order`.

#### Programme complet : le cycle cassé par une interface

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/order"
	"exemple/user"
)

func main() {
	alice := user.User{Name: "Alice"}
	book := &order.Book{}
	book.Add(order.Order{ID: 1, Owner: alice})
	book.Add(order.Order{ID: 2, Owner: user.User{Name: "Bob"}})
	fmt.Println(user.Summary(alice, book)) // main connaît les deux et les relie
}
```

```go
// Fichier : user/user.go
package user

import "fmt"

type User struct{ Name string }

// orderCounter décrit le besoin de ce package. *order.Book le satisfait sans le savoir.
type orderCounter interface {
	CountFor(name string) int
}

func Summary(u User, c orderCounter) string {
	return fmt.Sprintf("%s : %d commande(s)", u.Name, c.CountFor(u.Name))
}
```

```go
// Fichier : order/order.go
package order

import "exemple/user" // une seule flèche : order → user

type Order struct {
	ID    int
	Owner user.User
}

type Book struct{ orders []Order }

func (b *Book) Add(o Order) { b.orders = append(b.orders, o) }

func (b *Book) CountFor(name string) (n int) {
	for _, o := range b.orders {
		if o.Owner.Name == name {
			n++
		}
	}
	return n
}
```

Sortie :

```
Alice : 1 commande(s)
```

### `internal/` : la visibilité à l'échelle du projet

Un répertoire nommé `internal` crée une barrière :

```
github.com/user/monprojet/
├── internal/
│   └── auth/           importable UNIQUEMENT depuis github.com/user/monprojet/…
└── pkg/
    └── client/         importable par n'importe qui
```

Un package sous `internal/` n'est importable que par du code situé dans l'arborescence dont la
racine est le **parent** d'`internal`. La commande `go` le vérifie à chaque compilation
(`use of internal package … not allowed`).

C'est le seul mécanisme de Go pour dire « exporté, mais pas pour vous ». Il est
**extrêmement utile** : tout ce qui n'est pas destiné à être une API publique stable devrait
y vivre. Beaucoup de projets Go professionnels mettent 90 % de leur code sous `internal/`.

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/api" // api a le droit d'utiliser api/internal/token
)

func main() { fmt.Println(api.Login("alice")) }
```

```go
// Fichier : api/api.go
package api

import "exemple/api/internal/token"

func Login(user string) string { return "jeton " + token.For(user) }
```

```go
// Fichier : api/internal/token/token.go
package token // importable sous api/ seulement

import "fmt"

func For(user string) string { return fmt.Sprintf("%x", user) }
```

```go
// Fichier : tools/tools.go
package tools

import _ "exemple/api/internal/token" // même module, mais hors de api/ : refusé
```

Sortie :

```
$ go run . ; go build ./tools
jeton 616c696365
package exemple/tools
	tools/tools.go:3:8: use of internal package exemple/api/internal/token not allowed
```

### Imports : les formes à connaître

```go
import (
	"fmt"                                  // standard
	"os"

	"github.com/user/projet/store"         // interne au projet

	"github.com/lib/pq"                    // tiers
)

import mrand "math/rand"                   // import NOMMÉ : lève une collision
import _ "github.com/lib/pq"               // import ANONYME : pour ses effets de bord
import . "fmt"                             // import POINT : à PROSCRIRE
```

- **Import nommé** : indispensable quand deux packages portent le même nom
  (`math/rand` et `crypto/rand`), ou quand le nom est trop générique.
- **Import anonyme (`_`)** : le package est chargé pour ses `init()` uniquement. Cas typique :
  l'enregistrement d'un pilote SQL (`database/sql` niveau 8) ou d'un format d'image.
  **C'est un effet de bord invisible** : il mérite toujours un commentaire.
- **Import point (`.`)** : injecte les identifiants dans l'espace de noms courant. Rend le
  code illisible (« d'où vient cette fonction ? ») et casse les outils. À ne jamais utiliser
  hors de cas très particuliers en test.

`gofmt` trie les imports à l'intérieur de chaque groupe ; `goimports` les ajoute et les retire
en plus. La seule convention officielle est de placer la bibliothèque standard dans le premier
groupe ; séparer ensuite tiers et projet par une ligne vide est un usage répandu, dont l'ordre
varie selon les équipes.

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"bytes"
	crand "crypto/rand" // import nommé : deux packages s'appellent rand
	"fmt"
	"image"
	_ "image/png" // import anonyme : enregistre le décodeur PNG auprès du package image
	"math/rand"

	"exemple/pngdata"
)

func main() {
	r := rand.New(rand.NewSource(1))
	fmt.Println(r.Intn(100) < 100)

	key := make([]byte, 8)
	n, err := crand.Read(key)
	fmt.Println(n, err)

	// Sans la ligne _ "image/png" : « image: unknown format ».
	cfg, format, err := image.DecodeConfig(bytes.NewReader(pngdata.Square()))
	fmt.Println(cfg.Width, cfg.Height, format, err)
}
```

```go
// Fichier : pngdata/pngdata.go
// Package pngdata fabrique une petite image PNG de démonstration.
package pngdata

import (
	"bytes"
	"image"
	"image/png"
)

func Square() []byte {
	var b bytes.Buffer
	if err := png.Encode(&b, image.NewGray(image.Rect(0, 0, 4, 4))); err != nil {
		panic(err) // image fixe : un échec serait un bug
	}
	return b.Bytes()
}
```

Sortie :

```
true
8 <nil>
4 4 png <nil>
```

### `init()` : à utiliser avec méfiance

```go
func init() {
	// exécutée automatiquement avant main(), après l'initialisation des variables
}
```

Un package peut avoir plusieurs `init()`, dans plusieurs fichiers. Ils s'exécutent après
l'initialisation des variables de package, dans l'ordre des fichiers — c'est-à-dire un ordre
sur lequel il ne faut **pas** compter.

Problèmes : `init()` s'exécute même si la fonctionnalité n'est jamais utilisée, ne peut pas
retourner d'erreur (donc panique en cas de problème), et rend les tests difficiles car on ne
peut pas la désactiver.

**Préférer une initialisation explicite** : une fonction `New()` appelée depuis `main`, ou
`sync.OnceValue` (niveau 6) pour une initialisation paresseuse. `init()` se justifie
essentiellement pour l'**enregistrement dans un registre** — pilotes SQL, formats d'image,
handlers de sérialisation — c'est-à-dire le cas où l'import anonyme a du sens.

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/codec"
	_ "exemple/codec/upper" // s'enregistre tout seul
)

var ready = announce("variable de main")

func announce(what string) bool { fmt.Println("initialisation :", what); return true }

func init() { announce("init de main") }

func main() {
	fmt.Println("main commence", ready)
	fmt.Println(codec.Names())
	fmt.Println(codec.Encode("upper", "go"))
	fmt.Println(codec.Encode("inconnu", "go"))
}
```

```go
// Fichier : codec/codec.go
// Package codec tient un registre de transformations de texte.
package codec

import (
	"fmt"
	"maps"
	"slices"
)

var registry = map[string]func(string) string{}

// Register ajoute une transformation. Elle est prévue pour être appelée depuis un init.
func Register(name string, f func(string) string) { registry[name] = f }

func Names() []string { return slices.Sorted(maps.Keys(registry)) }

func Encode(name, s string) (string, error) {
	f, ok := registry[name]
	if !ok {
		return "", fmt.Errorf("codec %q non enregistré", name)
	}
	return f(s), nil
}
```

```go
// Fichier : codec/upper/upper.go
// Package upper enregistre le codec « upper ».
package upper

import (
	"fmt"
	"strings"

	"exemple/codec"
)

func init() {
	fmt.Println("initialisation : init de upper")
	codec.Register("upper", strings.ToUpper)
}
```

Sortie :

```
initialisation : init de upper
initialisation : variable de main
initialisation : init de main
main commence true
[upper]
GO <nil>
 codec "inconnu" non enregistré
```

### Ce qui fait un bon découpage

Un package doit avoir une **raison d'exister formulable en une phrase**. Signaux d'alerte :

- il s'appelle `util`, `common` ou `models` ;
- il contient un seul type et trois lignes — le découpage est trop fin, cela crée des cycles
  et de la friction sans bénéfice ;
- il contient quarante fichiers sans rapport — trop grossier ;
- on n'arrive pas à décider dans quel package mettre une nouvelle fonction.

Le découpage **par couche technique** (`models`, `services`, `handlers`) est le réflexe des
développeurs venus de Java ou de Rails. Il fonctionne sur un petit projet, mais tend à créer
des packages sans cohésion et des cycles. Le découpage **par domaine** (`user`, `billing`,
`inventory`, chacun contenant son modèle, sa logique et son stockage) résiste mieux à la
croissance. C'est le sujet de la leçon 10 et du niveau 10.

Un découpage par domaine : chaque package se décrit en une phrase, et tout ce qui concerne la
facturation est au même endroit.

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/billing"
	"exemple/inventory"
)

func main() {
	stock := inventory.New()
	stock.Receive("vis", 100)

	if err := stock.Take("vis", 30); err != nil {
		fmt.Println(err)
		return
	}
	inv := billing.Invoice{Customer: "Alice"}
	inv.Add("vis", 30, 5)
	fmt.Println(inv.Text())
	fmt.Println(stock.Take("vis", 500))
}
```

```go
// Fichier : inventory/inventory.go
// Package inventory suit les quantités en stock.
package inventory

import "fmt"

type Stock struct{ qty map[string]int }

func New() *Stock { return &Stock{qty: map[string]int{}} }

func (s *Stock) Receive(sku string, n int) { s.qty[sku] += n }

func (s *Stock) Take(sku string, n int) error {
	if s.qty[sku] < n {
		return fmt.Errorf("stock insuffisant : %s, %d demandés, %d disponibles", sku, n, s.qty[sku])
	}
	s.qty[sku] -= n
	return nil
}
```

```go
// Fichier : billing/billing.go
// Package billing établit les factures.
package billing

import "fmt"

type Invoice struct {
	Customer string
	lines    []line
}

type line struct { // détail interne : inutile de l'exporter
	sku        string
	qty, cents int
}

func (i *Invoice) Add(sku string, qty, unitCents int) {
	i.lines = append(i.lines, line{sku, qty, unitCents})
}

func (i *Invoice) total() (sum int) {
	for _, l := range i.lines {
		sum += l.qty * l.cents
	}
	return sum
}

func (i *Invoice) Text() string {
	t := i.total()
	return fmt.Sprintf("%s : %d ligne(s), %d,%02d €", i.Customer, len(i.lines), t/100, t%100)
}
```

Sortie :

```
Alice : 1 ligne(s), 1,50 €
stock insuffisant : vis, 500 demandés, 70 disponibles
```

## Exemple

Arborescence :

```
biblio/
├── go.mod                       module exemple.com/biblio
├── main.go                      package main
├── internal/
│   └── catalog/
│       ├── catalog.go           package catalog
│       └── isbn.go              package catalog
└── format/
    └── format.go                package format
```

```go
// internal/catalog/catalog.go
// Package catalog gère le référentiel de livres.
// Il est sous internal/ : aucune application extérieure ne peut en dépendre,
// ce qui laisse toute liberté pour le faire évoluer.
package catalog

import (
	"errors"
	"fmt"
	"maps"
	"slices"
)

var ErrNotFound = errors.New("livre introuvable")

// Book est exporté : c'est le vocabulaire du package.
type Book struct {
	ISBN   string
	Title  string
	Author string
	copies int // NON exporté : l'invariant « jamais négatif » est protégé
}

func (b Book) Copies() int { return b.copies }

// Catalog est le type principal. Le nom du package évite le bégaiement :
// on écrira catalog.Catalog… ce qui bégaie justement. Voir la remarque plus bas.
type Catalog struct {
	books map[string]*Book
}

func New() *Catalog { return &Catalog{books: make(map[string]*Book)} }

func (c *Catalog) Add(b Book, copies int) error {
	if err := validISBN(b.ISBN); err != nil { // fonction interne, non exportée
		return fmt.Errorf("ajout de %q : %w", b.Title, err)
	}
	if copies < 0 {
		return fmt.Errorf("nombre d'exemplaires négatif : %d", copies)
	}
	b.copies = copies
	c.books[b.ISBN] = &b
	return nil
}

func (c *Catalog) Borrow(isbn string) error {
	b, ok := c.books[isbn]
	if !ok {
		return fmt.Errorf("emprunt de %s : %w", isbn, ErrNotFound)
	}
	if b.copies == 0 {
		return fmt.Errorf("emprunt de %s : aucun exemplaire disponible", isbn)
	}
	b.copies--
	return nil
}

// All retourne les livres triés par ISBN : ordre déterministe.
func (c *Catalog) All() []Book {
	out := make([]Book, 0, len(c.books))
	for _, k := range slices.Sorted(maps.Keys(c.books)) {
		out = append(out, *c.books[k]) // copie : l'appelant ne peut pas casser l'invariant
	}
	return out
}
```

```go
// internal/catalog/isbn.go — MÊME package, autre fichier.
package catalog

import (
	"errors"
	"strings"
)

// validISBN n'est pas exportée : elle appartient à l'implémentation.
// Elle est visible depuis catalog.go sans aucun import.
func validISBN(s string) error {
	s = strings.ReplaceAll(s, "-", "")
	if len(s) != 13 {
		return errors.New("un ISBN doit comporter 13 chiffres")
	}
	for _, r := range s {
		if r < '0' || r > '9' {
			return errors.New("un ISBN ne contient que des chiffres")
		}
	}
	return nil
}
```

```go
// format/format.go — package indépendant, SANS dépendance vers catalog.
// C'est ce qui évite le cycle : format ne connaît que ce dont il a besoin.
package format

import (
	"fmt"
	"strings"
)

// Row est l'interface définie CÔTÉ CONSOMMATEUR (leçon 4) : format décrit
// ce dont il a besoin, pas ce que catalog fournit.
type Row interface {
	Columns() []string
}

func Table(header []string, rows []Row) string {
	var b strings.Builder
	fmt.Fprintln(&b, strings.Join(header, " | "))
	for _, r := range rows {
		fmt.Fprintln(&b, strings.Join(r.Columns(), " | "))
	}
	return b.String()
}
```

```go
// main.go
package main

import (
	"fmt"
	"os"

	"exemple.com/biblio/format"
	"exemple.com/biblio/internal/catalog"
)

// bookRow adapte catalog.Book à format.Row.
// L'adaptation se fait ICI, dans main, qui connaît les deux — donc ni catalog
// ni format ne dépendent l'un de l'autre. Aucun cycle possible.
type bookRow struct{ b catalog.Book }

func (r bookRow) Columns() []string {
	return []string{r.b.ISBN, r.b.Title, r.b.Author, fmt.Sprint(r.b.Copies())}
}

func main() {
	c := catalog.New()
	if err := c.Add(catalog.Book{ISBN: "9781234567897", Title: "Le Go", Author: "A. B."}, 3); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
	if err := c.Add(catalog.Book{ISBN: "abc", Title: "Invalide"}, 1); err != nil {
		fmt.Fprintln(os.Stderr, "refusé :", err)
	}

	rows := make([]format.Row, 0)
	for _, b := range c.All() {
		rows = append(rows, bookRow{b})
	}
	fmt.Print(format.Table([]string{"ISBN", "Titre", "Auteur", "Ex."}, rows))

	// b.copies = 99   ← impossible depuis main : champ non exporté
}
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `internal/catalog` | Aucun projet extérieur ne peut l'importer : liberté totale d'évolution. |
| `validISBN` dans un autre fichier | Même package, donc visible sans import. Le découpage en fichiers est purement organisationnel. |
| `copies` non exporté + `Copies()` | L'invariant est protégé **par le package**, pas par le type. |
| `All()` retourne des copies | L'appelant ne peut pas modifier l'état interne. |
| `format.Row` définie côté consommateur | `format` ne dépend pas de `catalog`. Sans cela, un cycle apparaîtrait dès que `catalog` voudrait s'afficher. |
| `bookRow` dans `main` | L'adaptation vit là où les deux mondes se rencontrent — le point le plus haut. C'est le patron d'adaptateur. |
| `catalog.Catalog` | **Bégaiement assumé, et c'est un défaut.** Le package aurait dû s'appeler `books` avec un type `Catalog`, ou le type s'appeler simplement `catalog.New()` retournant un type non exporté derrière une interface. À noter comme un vrai point de revue de code. |

## Erreurs fréquentes

1. **Package `util` / `common` / `helpers`** : fourre-tout qui grossit sans fin.
2. **Bégaiement** : `store.StoreClient`, `user.UserService`.
3. **Créer un cycle** puis chercher à le contourner au lieu de corriger la conception.
4. **Tout exporter par réflexe** : plus rien n'est protégeable, et chaque champ devient une API publique à maintenir.
5. **Ne rien mettre sous `internal/`** : tout le projet devient une API publique involontaire.
6. **Découper trop tôt** : dix packages de trente lignes créent plus de friction que de clarté.
7. **Logique dans `init()`** : difficile à tester, impossible à désactiver, ne peut pas retourner d'erreur.
8. **Import point** : on ne sait plus d'où viennent les identifiants.
9. **Import anonyme non commenté** : le lecteur ne comprend pas pourquoi il est là.
10. **Nom de package différent du nom du répertoire** : source de confusion permanente.

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/config"
)

func main() {
	// 4. Tout est exporté : rien n'empêche une valeur absurde.
	loose := config.Loose{Port: 8080}
	loose.Port = -1
	fmt.Println(loose.Port)

	// Avec un champ non exporté, la seule entrée est contrôlée.
	_, err := config.New(-1)
	fmt.Println(err)
	c, err := config.New(8080)
	fmt.Println(c.Port(), err)

	// 7. Une initialisation explicite peut échouer proprement ; un init ne peut que paniquer.
	if _, err := config.Load(map[string]int{}); err != nil {
		fmt.Println("démarrage refusé :", err)
	}
}
```

```go
// Fichier : config/config.go
// Package config valide la configuration du service.
package config

import (
	"errors"
	"fmt"
)

type Loose struct{ Port int }

type Config struct{ port int }

func New(port int) (*Config, error) {
	if port < 1 || port > 65535 {
		return nil, fmt.Errorf("port %d hors de [1,65535]", port)
	}
	return &Config{port: port}, nil
}

func (c *Config) Port() int { return c.port }

func Load(values map[string]int) (*Config, error) {
	port, ok := values["port"]
	if !ok {
		return nil, errors.New("clé port absente")
	}
	return New(port)
}
```

Sortie :

```
-1
port -1 hors de [1,65535]
8080 <nil>
démarrage refusé : clé port absente
```

## Bonnes pratiques Go

- Un package = une raison d'exister, formulable en une phrase.
- Nom court, singulier, minuscule, sans souligné. Le nom du package fait partie du nom des identifiants.
- **Tout sous `internal/`** sauf ce qui est délibérément une API publique.
- Exporter le minimum ; il est facile d'exporter plus tard, impossible de retirer.
- Casser les cycles en extrayant un package commun ou en inversant avec une interface.
- Commentaire de package (`// Package x …`) dans un seul fichier, souvent `doc.go`.
- Éviter `init()` ; préférer une initialisation explicite.
- Découper quand la douleur apparaît, pas par anticipation.

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/internal/temperature"
)

func main() {
	var log temperature.Log
	for _, c := range []float64{12.5, 19, 15.5} {
		log.Record(c)
	}
	fmt.Println(log.Max())
}
```

```go
// Fichier : internal/temperature/doc.go
// Package temperature conserve des relevés de température.
//
// Il vit sous internal/ : son API peut encore changer sans casser personne.
package temperature
```

```go
// Fichier : internal/temperature/log.go
package temperature

// Log est une suite de relevés en degrés Celsius. Sa zéro-valeur est vide et utilisable.
type Log struct{ values []float64 }

// Record ajoute un relevé.
func (l *Log) Record(celsius float64) { l.values = append(l.values, celsius) }

// Max retourne le relevé le plus élevé, et false s'il n'y en a aucun.
func (l *Log) Max() (celsius float64, ok bool) {
	for _, v := range l.values {
		if !ok || v > celsius {
			celsius, ok = v, true
		}
	}
	return celsius, ok
}
```

Sortie :

```
$ go run . && go doc ./internal/temperature
19 true
package temperature // import "exemple/internal/temperature"

Package temperature conserve des relevés de température.

Il vit sous internal/ : son API peut encore changer sans casser personne.

type Log struct{ ... }
```

## Ce que je dois retenir

- **Un package = un répertoire** ; les fichiers d'un même répertoire se voient sans import.
- **La casse de la première lettre** est le seul mécanisme de visibilité.
- L'encapsulation se pense **au niveau du package**, pas du type.
- Les **cycles d'import sont interdits** : un cycle révèle un défaut de conception.
- **`internal/`** restreint l'import au projet lui-même : à utiliser massivement.
- `init()` et l'import anonyme sont des mécanismes à effet de bord, à réserver aux registres.
- Pas de `util`, pas de bégaiement, pas de découpage prématuré.

➡️ [Exercices](exercices.md)
