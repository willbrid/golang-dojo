# Module 6 — Conception d'API durable

> Le code d'un service se réécrit ; son API, elle, se traîne pendant des années, parce que d'autres en
> dépendent. Ces utilisateurs sont souvent inconnus : un autre service, un client mobile qu'on ne peut pas
> forcer à se mettre à jour, un module importé par des centaines de projets. Ce module traite de ce qui
> rend une API **durable** :
> - savoir exactement ce qui la casse ;
> - la faire évoluer sans casser ;
> - retirer proprement ce qui doit disparaître ;
> - assumer une version majeure quand elle est inévitable.
>
> Il le fait pour une bibliothèque Go, avec l'outil `apidiff` et `go fix`, et pour une API sur le fil (JSON),
> en mesurant ce que voit un ancien client.

## Objectifs

- Savoir quels changements d'une API Go sont compatibles, et les vérifier avec `apidiff`.
- Concevoir une API qui pourra évoluer : nouvelles fonctions, interfaces optionnelles, options.
- Déprécier avec la convention `Deprecated:`, et faire migrer les utilisateurs par `go fix`.
- Décider d'une version majeure, et la publier sous un nouveau chemin de module.
- Faire évoluer un format d'échange (JSON) sans casser les anciens clients.

## Explication

### Ce qui casse une API Go

La promesse de compatibilité de Go (go.dev/doc/go1compat) dit ce qu'une évolution compatible a le droit de
faire. La même règle vaut pour un module en version v1 ou plus (N2 L9) : une version mineure ou corrective ne
doit pas casser un programme qui compilait.

L'exemple part d'un paquet `geo` v1.0.0. Une version candidate y apporte des changements qui semblent
anodins. L'outil `apidiff` (`golang.org/x/exp/cmd/apidiff`) les classe :

```
Incompatible changes:
- Distance: changed from func(Point, Point) float64 to func(Point, Point, ...Unit) float64
- Nearest: changed from func(Store, Point, []string) (string, error) to func(context.Context, Store, Point, []string) (string, error)
- Store.Delete: added
Compatible changes:
- DistanceIn: added
- Kilometers: added
- Miles: added
- Point.Alt: added
- Unit: added
```

Puis un **client** écrit pour v1, du code ordinaire, est compilé contre la candidate :

```
client2/client.go:19:43: cannot use geo.Distance (value of type func(a geo.Point, b geo.Point, unit ...geo.Unit) float64) as func(a geo.Point, b geo.Point) float64 value in variable declaration
client2/client.go:22:37: too few values in struct literal of type geo.Point
client2/client.go:23:57: not enough arguments in call to geo.Nearest
```

| Changement | Qui casse | Compatible ? |
|---|---|---|
| ajouter une fonction, un type, une constante | personne | oui |
| ajouter un **paramètre variadique** | qui utilise la fonction comme **valeur** (`var f func(a, b Point) float64 = geo.Distance`) | **non**, même si tous les appels compilent encore |
| ajouter un paramètre (`ctx`) | tous les appelants | non |
| ajouter une **méthode à une interface** | tous ceux qui l'**implémentent** | non |
| ajouter un champ à une struct | ceux qui écrivent des littéraux **sans noms de champs** (`geo.Point{45.76, 4.84}`) | oui, selon la promesse de Go (et `go vet` signale ces littéraux) |
| renommer, retirer, changer un type | tout le monde | non |

Le cas du champ est instructif. `apidiff` le classe compatible, et la promesse de Go l'autorise. Pourtant, le
client qui avait écrit `geo.Point{45.76, 4.84}` ne compile plus. `go vet` l'avait prévenu dès v1 (« struct
literal uses unkeyed fields »). La compatibilité est un **contrat** à deux parties : l'auteur ne casse pas ce
que la règle protège, et l'utilisateur n'écrit pas ce qu'elle ne protège pas.

Au-delà de la signature, **tout comportement observable** finit par être utilisé par quelqu'un : l'ordre
d'une liste, le texte d'une erreur, une durée, un champ toujours rempli. Changer l'un d'eux est un changement
d'API, même si `apidiff` ne dit rien.

Le tableau, vérifié par le compilateur lui-même. Le programme compile en mémoire (avec `go/types`, N9 L4) un client écrit pour v1 contre des versions modifiées une à une du paquet `geo`, et affiche la première erreur.

#### Programme complet

```go
package main

import (
	"fmt"
	"go/ast"
	"go/parser"
	"go/token"
	"go/types"
	"strings"
)

const v1 = `package geo
type Point struct { Lat, Lon float64 }
type Store interface { Get(name string) Point }
const Max = 10
func Distance(a, b Point) float64 { return 0 }
func Near(s Store) string { return "" }
`

const client = `package client
import "geo"
type mem struct{}
func (mem) Get(string) geo.Point { return geo.Point{48.8, 2.3} } // littéral sans noms
var metric func(a, b geo.Point) float64 = geo.Distance           // fonction utilisée comme valeur
var _ = geo.Distance(geo.Point{}, geo.Point{Lat: 1})             // appel ordinaire
var _ = geo.Near(mem{})                                          // implémentation de Store
var buf [geo.Max]int
`

type only struct{ pkg *types.Package } // un importeur qui ne connaît que geo

func (o only) Import(string) (*types.Package, error) { return o.pkg, nil }

func check(path, src string, imp types.Importer) (*types.Package, error) {
	fset := token.NewFileSet()
	f, err := parser.ParseFile(fset, path+".go", src, 0)
	if err != nil {
		return nil, err
	}
	conf := types.Config{Importer: imp}
	return conf.Check(path, fset, []*ast.File{f}, nil)
}

func main() {
	for _, c := range []struct{ change, old, new string }{
		{"aucun", "", ""},
		{"fonction ajoutée", "const Max", "func New() {}\nconst Max"},
		{"paramètre variadique ajouté", "(a, b Point) float64", "(a, b Point, unit ...int) float64"},
		{"méthode ajoutée à l'interface", "Get(name string) Point", "Get(name string) Point; Delete(string)"},
		{"champ ajouté", "Lat, Lon float64", "Lat, Lon, Alt float64"},
		{"constante modifiée", "Max = 10", "Max = 20"},
	} {
		geo, err := check("geo", strings.Replace(v1, c.old, c.new, 1), nil)
		if err != nil {
			panic(err)
		}
		_, err = check("client", client, only{geo})
		if err == nil {
			fmt.Printf("%-30s compile\n", c.change)
			continue
		}
		fmt.Printf("%-30s %v\n", c.change, err)
	}
}
```

Sortie :

```
aucun                          compile
fonction ajoutée               compile
paramètre variadique ajouté    client.go:5:43: cannot use geo.Distance (value of type func(a geo.Point, b geo.Point, unit ...int) float64) as func(a geo.Point, b geo.Point) float64 value in variable declaration
méthode ajoutée à l'interface  client.go:7:18: cannot use mem{} (value of struct type mem) as geo.Store value in argument to geo.Near: mem does not implement geo.Store (missing method Delete)
champ ajouté                   client.go:4:62: too few values in struct literal of type geo.Point
constante modifiée             compile
```

### Évoluer sans casser

La version v1.1.0 de l'exemple apporte les **mêmes** fonctionnalités que la candidate, sans rien casser.
`apidiff` ne trouve que des ajouts :

| Besoin | La candidate (incompatible) | La v1.1.0 (compatible) |
|---|---|---|
| une distance en miles | paramètre variadique sur `Distance` | une fonction **nouvelle**, `DistanceIn(a, b, unit)` |
| l'annulation | `ctx` ajouté à `Nearest` | `NearestContext(ctx, …)`, et `Nearest` qui l'appelle avec `context.Background()` |
| supprimer un point | `Delete` ajouté à l'interface `Store` | une interface **optionnelle** `Deleter`, et `geo.Delete(s, nom)` qui vérifie par assertion de type si `s` sait le faire |

Ce sont les trois techniques de base. On ajoute au lieu de modifier. Les capacités nouvelles passent par des
interfaces **optionnelles**, que la bibliothèque standard utilise partout : `io.WriterTo`, `http.Flusher`,
`io.ReaderFrom` (module 2).

Et on prévoit l'évolution **dès la première version** :

- **N'exporter que le nécessaire.** Ce qui n'est pas exporté peut changer librement, et `internal/` aussi
  (N10 L7).
- **Accepter des interfaces petites, renvoyer des types concrets** (N10 L4). On ajoute une méthode à une
  struct sans rien casser, pas à une interface.
- **Prévoir la place des paramètres futurs** : une struct d'options (`Options{…}`, à laquelle on ajoute des
  champs), ou des options fonctionnelles (`New(addr, WithTimeout(…))`).
- **`context.Context` dès le début** pour toute fonction qui fait des E/S. L'ajouter plus tard oblige à
  doubler la fonction.
- **Des erreurs comparables** (`ErrNotFound`, `errors.Is`) plutôt qu'un texte que les appelants
  analyseraient.

Les trois techniques dans un seul paquet imaginaire : une fonction nouvelle qui généralise l'ancienne, une capacité optionnelle découverte par assertion de type, et une struct d'options dont la valeur zéro garde l'ancien comportement.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"strings"
)

// v1.0
type Sink interface{ Write(line string) error }

func Send(s Sink, line string) error { return SendWith(s, line, SendOptions{}) }

// v1.1 : une fonction de plus, et des options extensibles (zéro = comportement de v1.0).
type SendOptions struct {
	Upper  bool
	Prefix string // ajouté en v1.2 : les littéraux nommés existants compilent toujours
}

func SendWith(s Sink, line string, o SendOptions) error {
	if o.Upper {
		line = strings.ToUpper(line)
	}
	return s.Write(o.Prefix + line)
}

// v1.1 : une capacité optionnelle ; Sink ne change pas.
type BatchSink interface{ WriteBatch(lines []string) error }

// SendAll utilise le lot si s sait le faire, et retombe sur l'ancienne méthode sinon.
func SendAll(s Sink, lines []string) error {
	if b, ok := s.(BatchSink); ok {
		return b.WriteBatch(lines)
	}
	var errs []error
	for _, l := range lines {
		errs = append(errs, s.Write(l))
	}
	return errors.Join(errs...)
}

type old struct{ calls int } // écrit par un utilisateur de v1.0, jamais modifié

func (o *old) Write(string) error { o.calls++; return nil }

type fast struct{ old } // un utilisateur qui adopte la nouvelle capacité

func (f *fast) WriteBatch([]string) error { f.calls++; return nil }

type screen struct{}

func (screen) Write(l string) error { fmt.Println("  →", l); return nil }

func main() {
	Send(screen{}, "comme en v1.0")
	SendWith(screen{}, "avec options", SendOptions{Upper: true, Prefix: "# "})
	lines := []string{"a", "b", "c"}
	o, f := &old{}, &fast{}
	fmt.Println(SendAll(o, lines), "; ancienne implémentation :", o.calls, "appels")
	fmt.Println(SendAll(f, lines), "; nouvelle capacité       :", f.calls, "appel")
}
```

Sortie :

```
  → comme en v1.0
  → # AVEC OPTIONS
<nil> ; ancienne implémentation : 3 appels
<nil> ; nouvelle capacité       : 1 appel
```

### Déprécier

Ce qui doit disparaître est d'abord **déprécié**. Selon la convention officielle, un paragraphe du
commentaire de documentation commence par `Deprecated:` et dit quoi utiliser à la place. Les outils le
reconnaissent :

```
$ staticcheck ./clientr/
clientr/client.go:23:9: example.com/api/release/geo.Nearest is deprecated: utiliser NearestContext, qui accepte l'annulation. Nearest sera retirée en v2.  (SA1019)
```

Et quand la fonction dépréciée n'est qu'une **délégation** à la nouvelle, la directive `//go:fix inline`
(N5 L8) permet à `go fix` de **réécrire le code des utilisateurs** :

```
$ go fix -diff ./clientr/
+import "context"
…
-	return geo.Nearest(s, geo.Point{Lat: 43.6, Lon: 1.44}, []string{"paris", "lyon"})
+	return geo.NearestContext(context.Background(), s, geo.Point{Lat: 43.6, Lon: 1.44}, []string{"paris", "lyon"})
```

La migration se fait sans aucune erreur humaine, et l'import est ajouté. C'est la meilleure façon de préparer
une version majeure : quand elle sortira, les utilisateurs auront déjà quitté l'ancienne fonction.

Une dépréciation a un **calendrier**, annoncé dans les notes de version (N12 L1). Une fonction dépréciée
reste au moins une version mineure, ou plusieurs mois, avant de disparaître dans une majeure. Elle ne
disparaît jamais dans une mineure.

Un renommage complet : la fonction, son commentaire `Deprecated:`, et ce que `go fix` propose à l'utilisateur. L'ancien nom continue de fonctionner tant que personne n'a migré.

#### Programme complet

```go
// Fichier : text/text.go
// Package text : la bibliothèque.
package text

import "strings"

// Shorten coupe s à n runes au plus, et ajoute suffix s'il a coupé.
func Shorten(s string, n int, suffix string) string {
	r := []rune(s)
	if len(r) <= n {
		return s
	}
	return strings.TrimSpace(string(r[:n])) + suffix
}

// Cut coupe s à n runes au plus.
//
// Deprecated: utiliser [Shorten], qui choisit le suffixe. Cut sera retirée en v2.
//
//go:fix inline
func Cut(s string, n int) string { return Shorten(s, n, "…") }
```

```go
// Fichier : app/main.go
package main

import (
	"fmt"

	"exemple/text"
)

func main() {
	title := "Une longue histoire"
	fmt.Println(text.Cut(title, 10))
}
```

Sortie :

```
$ go fix -diff ./app | grep '^[-+][^-+]'
-	fmt.Println(text.Cut(title, 10))
+	fmt.Println(text.Shorten(title, 10, "…"))
```

### La version majeure

Quand un changement incompatible est vraiment nécessaire (une conception à refaire, plusieurs dépréciations à
retirer), on publie une **version majeure**. En Go, elle a un **autre chemin de module** : `module
example.com/api/v2`, et `import "example.com/api/v2/geo"` (N2 L9). Les deux versions coexistent, dans le même
programme si besoin, et chaque utilisateur migre à son rythme.

Une majeure a un coût **pour chaque utilisateur** : il doit changer ses imports et son code. On la réserve aux
cas où les techniques précédentes ne suffisent plus. On la prépare par des dépréciations et `go fix`. On
continue de publier des correctifs de sécurité pour la v1 pendant un temps annoncé.

`apidiff` en CI, contre la dernière étiquette publiée, empêche de publier par erreur une incompatibilité dans
une mineure : la CI échoue, et l'on choisit entre une nouvelle fonction et une majeure.

Les deux versions dans le même programme. En vrai, chacune est un module (`example.com/api` et `example.com/api/v2`) ; ici, deux paquets d'un même module suffisent à montrer la règle : deux chemins d'import, donc deux types différents, qu'on convertit à la frontière (`%T` n'affiche que le nom du paquet, identique pour les deux).

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"context"
	"fmt"

	"exemple/geo"
	geo2 "exemple/geo/v2"
)

// newCode est déjà passé à la v2.
func newCode(p geo2.Point) (string, error) { return geo2.Name(context.Background(), p) }

func main() {
	p := geo.Point{Lat: 48.85, Lon: 2.35} // du code qui utilise encore la v1
	fmt.Println(geo.Name(p))

	// newCode(p) ne compile pas : geo.Point et geo2.Point sont deux types.
	// Les champs sont identiques, une conversion suffit :
	fmt.Println(newCode(geo2.Point(p)))
	fmt.Printf("%T et %T\n%v\n", p, geo2.Point(p), any(p) == any(geo2.Point(p)))
}
```

```go
// Fichier : geo/geo.go
// Package geo : la v1, désormais une couche au-dessus de la v2.
package geo

import (
	"context"

	geo2 "exemple/geo/v2"
)

type Point struct{ Lat, Lon float64 }

// Deprecated: utiliser exemple/geo/v2.
func Name(p Point) string {
	n, _ := geo2.Name(context.Background(), geo2.Point(p))
	return n
}
```

```go
// Fichier : geo/v2/geo.go
// Package geo : la v2, avec un contexte et une erreur.
package geo

import (
	"context"
	"fmt"
)

type Point struct{ Lat, Lon float64 }

func Name(ctx context.Context, p Point) (string, error) {
	if err := ctx.Err(); err != nil {
		return "", err
	}
	return fmt.Sprintf("%.2f N, %.2f E", p.Lat, p.Lon), nil
}
```

Sortie :

```
48.85 N, 2.35 E
48.85 N, 2.35 E <nil>
geo.Point et geo.Point
false
```

### Les API sur le fil

Pour une API HTTP/JSON (ou gRPC, N7 L12), le « client » est un programme qu'on ne recompile pas. Mesuré dans
l'exemple, un ancien client qui décode les réponses d'un serveur plus récent :

| Changement côté serveur | Client tolérant (défaut d'`encoding/json`) | Client strict (`DisallowUnknownFields`) |
|---|---|---|
| champ **ajouté** (`currency`) | fonctionne | **erreur** : `unknown field "currency"` |
| champ **renommé** (`total` → `amount`) | **`Total: 0`, aucune erreur** | erreur |
| type **changé** (`1250` → `"12.50"`) | erreur | erreur |
| valeur d'énumération **ajoutée** (`refunded`) | décodé, sans erreur | décodé, sans erreur |

- **Le renommage est le pire** : un client tolérant ne voit pas d'erreur, et affiche un total de 0. Une donnée
  fausse en silence vaut moins qu'une erreur.
- **Un client strict** est sûr, mais il casse au **moindre** ajout. Pour un client qui lit les réponses d'un
  serveur qui évolue, c'est le mauvais réglage. On le réserve aux **entrées** qu'on contrôle, comme les
  fichiers de configuration (N12 L5).
- **Une valeur d'énumération nouvelle** passe le décodage, mais le `switch` du client tombe dans un cas
  inattendu. Un client bien écrit a un cas « inconnu » qui ne plante pas.

D'où les règles d'un format durable :
- **on ajoute, on ne renomme jamais, on ne change jamais un type** ;
- **un champ nouveau est optionnel**, et son absence a un sens (ancien client, ancien serveur) ;
- **les clients tolèrent l'inconnu** (champs, valeurs d'énumération), et les serveurs produisent exactement ce
  qu'ils documentent ;
- **en gRPC, un numéro de champ n'est jamais réutilisé**, même après la suppression du champ.

Pour un vrai changement de sens, on ajoute un **nouveau champ** (`amount_cents`) à côté de l'ancien pendant la
transition, ou une nouvelle version de l'API (`/v2/orders`).

Un client durable : il ignore les champs inconnus, prévoit une valeur d'énumération qu'il ne connaît pas, et **vérifie la présence** des champs dont il dépend. Cette dernière règle transforme le pire cas (un renommage silencieux) en erreur visible.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"errors"
	"fmt"
)

type Status string

// Label a un cas pour l'inconnu : le serveur ajoutera des statuts.
func (s Status) Label() string {
	switch s {
	case "pending":
		return "en attente"
	case "paid":
		return "payée"
	}
	return "statut inconnu (" + string(s) + ")"
}

type Order struct {
	ID       int
	Status   Status
	Total    int
	Currency string
}

func Decode(b []byte) (Order, error) {
	var w struct { // le format du fil, séparé du type utilisé par le programme
		ID       *int    `json:"id"`
		Status   *Status `json:"status"`
		Total    *int    `json:"total"`
		Currency string  `json:"currency"` // plus récent, optionnel : son absence a un sens
	}
	if err := json.Unmarshal(b, &w); err != nil {
		return Order{}, err
	}
	if w.ID == nil || w.Status == nil || w.Total == nil {
		return Order{}, errors.New("champ obligatoire absent (id, status ou total)")
	}
	if w.Currency == "" {
		w.Currency = "EUR" // un serveur plus ancien
	}
	return Order{*w.ID, *w.Status, *w.Total, w.Currency}, nil
}

func main() {
	for _, body := range []string{
		`{"id":1,"status":"paid","total":1250}`,
		`{"id":1,"status":"paid","total":1250,"currency":"CHF","vat":77}`,
		`{"id":1,"status":"refunded","total":0}`,
		`{"id":1,"status":"paid","amount":1250}`,
	} {
		o, err := Decode([]byte(body))
		if err != nil {
			fmt.Println("refusé :", err)
			continue
		}
		fmt.Println(o.Status.Label(), o.Total, o.Currency)
	}
}
```

Sortie :

```
payée 1250 EUR
payée 1250 CHF
statut inconnu (refunded) 0 EUR
refusé : champ obligatoire absent (id, status ou total)
```

## Exemple

Un module avec la v1.0.0 de `geo`, la version candidate (incompatible), la v1.1.0 (compatible), deux clients
et le test du format JSON.

```go.mod
// Fichier : go.mod
module example.com/api

go 1.27
```

```go
// Fichier : v1/geo/geo.go
// Package geo : la version v1.0.0 publiée.
package geo

import "errors"

// Point est un point en coordonnées géographiques (degrés).
type Point struct {
	Lat, Lon float64
}

// Store mémorise des points nommés.
type Store interface {
	Get(name string) (Point, error)
	Put(name string, p Point) error
}

var ErrNotFound = errors.New("geo : point inconnu")

// Distance renvoie la distance en kilomètres entre deux points.
func Distance(a, b Point) float64 { return haversine(a, b) }

// Nearest renvoie le nom du point de s le plus proche de p parmi names.
func Nearest(s Store, p Point, names []string) (string, error) {
	best, bestD := "", -1.0
	for _, n := range names {
		q, err := s.Get(n)
		if err != nil {
			return "", err
		}
		if d := Distance(p, q); bestD < 0 || d < bestD {
			best, bestD = n, d
		}
	}
	return best, nil
}
```

```go
// Fichier : v1/geo/haversine.go
package geo

import "math"

func haversine(a, b Point) float64 {
	const r = 6371.0
	rad := math.Pi / 180
	dLat, dLon := (b.Lat-a.Lat)*rad, (b.Lon-a.Lon)*rad
	h := math.Sin(dLat/2)*math.Sin(dLat/2) + math.Cos(a.Lat*rad)*math.Cos(b.Lat*rad)*math.Sin(dLon/2)*math.Sin(dLon/2)
	return 2 * r * math.Asin(math.Sqrt(h))
}
```

```go
// Fichier : candidate/geo/geo.go
// Package geo : une version candidate, avec plusieurs changements à classer.
package geo

import (
	"context"
	"errors"
)

// Point : un champ AJOUTÉ (l'altitude).
type Point struct {
	Lat, Lon float64
	Alt      float64 // mètres
}

// Store : une méthode AJOUTÉE à l'interface.
type Store interface {
	Get(name string) (Point, error)
	Put(name string, p Point) error
	Delete(name string) error
}

var ErrNotFound = errors.New("geo : point inconnu")

// Unit : un type AJOUTÉ.
type Unit int

const (
	Kilometers Unit = iota
	Miles
)

// Distance : un paramètre variadique AJOUTÉ, « compatible » en apparence.
func Distance(a, b Point, unit ...Unit) float64 {
	d := haversine(a, b)
	if len(unit) > 0 && unit[0] == Miles {
		return d / 1.609344
	}
	return d
}

// Nearest : un premier paramètre context.Context AJOUTÉ.
func Nearest(ctx context.Context, s Store, p Point, names []string) (string, error) {
	best, bestD := "", -1.0
	for _, n := range names {
		if err := ctx.Err(); err != nil {
			return "", err
		}
		q, err := s.Get(n)
		if err != nil {
			return "", err
		}
		if d := Distance(p, q); bestD < 0 || d < bestD {
			best, bestD = n, d
		}
	}
	return best, nil
}

// DistanceIn : une fonction AJOUTÉE.
func DistanceIn(a, b Point, u Unit) float64 { return Distance(a, b, u) }
```

```go
// Fichier : candidate/geo/haversine.go
package geo

import "math"

func haversine(a, b Point) float64 {
	const r = 6371.0
	rad := math.Pi / 180
	dLat, dLon := (b.Lat-a.Lat)*rad, (b.Lon-a.Lon)*rad
	h := math.Sin(dLat/2)*math.Sin(dLat/2) + math.Cos(a.Lat*rad)*math.Cos(b.Lat*rad)*math.Sin(dLon/2)*math.Sin(dLon/2)
	return 2 * r * math.Asin(math.Sqrt(h))
}
```

```go
// Fichier : release/geo/geo.go
// Package geo : la version v1.1.0, compatible avec v1.0.0.
package geo

import (
	"context"
	"errors"
)

// Point est un point en coordonnées géographiques (degrés).
//
// Depuis v1.1.0, Alt donne l'altitude en mètres. Ajouter un champ est permis par la promesse de
// compatibilité de Go : les littéraux sans noms de champs (geo.Point{1, 2}) ne sont pas protégés,
// et go vet les signale.
type Point struct {
	Lat, Lon float64
	Alt      float64
}

// Store mémorise des points nommés. L'interface ne change JAMAIS dans une version mineure :
// les implémentations des utilisateurs cesseraient de compiler.
type Store interface {
	Get(name string) (Point, error)
	Put(name string, p Point) error
}

// Deleter est une capacité optionnelle d'un Store (v1.1.0).
type Deleter interface {
	Delete(name string) error
}

var (
	ErrNotFound     = errors.New("geo : point inconnu")
	ErrNotSupported = errors.New("geo : opération non prise en charge par ce Store")
)

// Delete supprime name de s si s sait le faire (v1.1.0).
func Delete(s Store, name string) error {
	if d, ok := s.(Deleter); ok {
		return d.Delete(name)
	}
	return ErrNotSupported
}

// Unit est une unité de distance (v1.1.0).
type Unit int

const (
	Kilometers Unit = iota
	Miles
)

// Distance renvoie la distance en kilomètres entre deux points. Sa signature ne change pas.
func Distance(a, b Point) float64 { return haversine(a, b) }

// DistanceIn renvoie la distance dans l'unité u (v1.1.0).
func DistanceIn(a, b Point, u Unit) float64 {
	if u == Miles {
		return haversine(a, b) / 1.609344
	}
	return haversine(a, b)
}

// Nearest renvoie le nom du point de s le plus proche de p parmi names.
//
// Deprecated: utiliser NearestContext, qui accepte l'annulation. Nearest sera retirée en v2.
//
//go:fix inline
func Nearest(s Store, p Point, names []string) (string, error) {
	return NearestContext(context.Background(), s, p, names)
}

// NearestContext est Nearest avec un contexte (v1.1.0).
func NearestContext(ctx context.Context, s Store, p Point, names []string) (string, error) {
	best, bestD := "", -1.0
	for _, n := range names {
		if err := ctx.Err(); err != nil {
			return "", err
		}
		q, err := s.Get(n)
		if err != nil {
			return "", err
		}
		if d := Distance(p, q); bestD < 0 || d < bestD {
			best, bestD = n, d
		}
	}
	return best, nil
}
```

```go
// Fichier : release/geo/haversine.go
package geo

import "math"

func haversine(a, b Point) float64 {
	const r = 6371.0
	rad := math.Pi / 180
	dLat, dLon := (b.Lat-a.Lat)*rad, (b.Lon-a.Lon)*rad
	h := math.Sin(dLat/2)*math.Sin(dLat/2) + math.Cos(a.Lat*rad)*math.Cos(b.Lat*rad)*math.Sin(dLon/2)*math.Sin(dLon/2)
	return 2 * r * math.Asin(math.Sqrt(h))
}
```

```go
// Fichier : client/client.go
// Package client : un utilisateur de geo v1, écrit comme on écrit du code ordinaire.
package client

import "example.com/api/v1/geo"

// memStore : une implémentation de geo.Store, écrite par l'utilisateur.
type memStore map[string]geo.Point

func (m memStore) Get(n string) (geo.Point, error) {
	p, ok := m[n]
	if !ok {
		return geo.Point{}, geo.ErrNotFound
	}
	return p, nil
}

func (m memStore) Put(n string, p geo.Point) error { m[n] = p; return nil }

var metric func(a, b geo.Point) float64 = geo.Distance // une valeur de fonction

func Closest() (string, error) {
	s := memStore{"paris": {48.85, 2.35}, "lyon": geo.Point{45.76, 4.84}} // littéraux sans noms de champs
	return geo.Nearest(s, geo.Point{Lat: 43.6, Lon: 1.44}, []string{"paris", "lyon"})
}
```

```go
// Fichier : clientr/client.go
// Package client : un utilisateur de geo v1, écrit comme on écrit du code ordinaire.
package clientr

import "example.com/api/release/geo"

// memStore : une implémentation de geo.Store, écrite par l'utilisateur.
type memStore map[string]geo.Point

func (m memStore) Get(n string) (geo.Point, error) {
	p, ok := m[n]
	if !ok {
		return geo.Point{}, geo.ErrNotFound
	}
	return p, nil
}

func (m memStore) Put(n string, p geo.Point) error { m[n] = p; return nil }

var metric func(a, b geo.Point) float64 = geo.Distance // une valeur de fonction

func Closest() (string, error) {
	s := memStore{"paris": {Lat: 48.85, Lon: 2.35}, "lyon": geo.Point{Lat: 45.76, Lon: 4.84}}
	return geo.Nearest(s, geo.Point{Lat: 43.6, Lon: 1.44}, []string{"paris", "lyon"})
}
```

```go
// Fichier : wire/doc.go
// Package wire : la compatibilité d'un format d'échange.
package wire
```

```go
// Fichier : wire/wire_test.go
package wire

import (
	"bytes"
	"encoding/json"
	"fmt"
	"testing"
)

// Ce que l'ANCIEN client sait décoder (v1 de l'API HTTP).
type orderV1 struct {
	ID     int    `json:"id"`
	Status string `json:"status"` // "pending" ou "paid"
	Total  int    `json:"total"`
}

func decode(body string, strict bool) (orderV1, error) {
	var o orderV1
	dec := json.NewDecoder(bytes.NewReader([]byte(body)))
	if strict {
		dec.DisallowUnknownFields()
	}
	err := dec.Decode(&o)
	return o, err
}

// Ce que le serveur RÉCENT renvoie, selon le changement fait.
func TestOldClientNewServer(t *testing.T) {
	for _, tc := range []struct{ change, body string }{
		{"aucun", `{"id":1,"status":"paid","total":1250}`},
		{"champ ajouté", `{"id":1,"status":"paid","total":1250,"currency":"EUR"}`},
		{"champ renommé", `{"id":1,"status":"paid","amount":1250}`},
		{"type changé", `{"id":1,"status":"paid","total":"12.50"}`},
		{"valeur d'énumération ajoutée", `{"id":1,"status":"refunded","total":1250}`},
	} {
		for _, strict := range []bool{false, true} {
			o, err := decode(tc.body, strict)
			fmt.Printf("%-30s strict=%-5v → %+v, erreur : %v\n", tc.change, strict, o, err)
		}
	}
}
```

(`clientr` est le client de `client`, recompilé contre la v1.1.0, avec des littéraux nommés. Compilé tel quel,
il échoue : `too few values in struct literal of type geo.Point`, à cause du champ `Alt`.)

```
$ apidiff example.com/api/v1/geo example.com/api/candidate/geo
Incompatible changes:
- Distance: changed from func(Point, Point) float64 to func(Point, Point, ...Unit) float64
- Nearest: changed from func(Store, Point, []string) (string, error) to func(context.Context, Store, Point, []string) (string, error)
- Store.Delete: added
Compatible changes:
- DistanceIn: added
- Kilometers: added
- Miles: added
- Point.Alt: added
- Unit: added
$ apidiff example.com/api/v1/geo example.com/api/release/geo
Compatible changes:
- Delete: added
- Deleter: added
- DistanceIn: added
- ErrNotSupported: added
- Kilometers: added
- Miles: added
- NearestContext: added
- Point.Alt: added
- Unit: added
$ go vet ./client/
client/client.go:22:25: example.com/api/v1/geo.Point struct literal uses unkeyed fields
client/client.go:22:48: example.com/api/v1/geo.Point struct literal uses unkeyed fields
$ go test -v ./wire/
aucun                          strict=false → {ID:1 Status:paid Total:1250}, erreur : <nil>
aucun                          strict=true  → {ID:1 Status:paid Total:1250}, erreur : <nil>
champ ajouté                   strict=false → {ID:1 Status:paid Total:1250}, erreur : <nil>
champ ajouté                   strict=true  → {ID:1 Status:paid Total:1250}, erreur : json: unknown field "currency"
champ renommé                  strict=false → {ID:1 Status:paid Total:0}, erreur : <nil>
champ renommé                  strict=true  → {ID:1 Status:paid Total:0}, erreur : json: unknown field "amount"
type changé                    strict=false → {ID:1 Status:paid Total:0}, erreur : json: cannot unmarshal string into Go struct field orderV1.total of type int
type changé                    strict=true  → {ID:1 Status:paid Total:0}, erreur : json: cannot unmarshal string into Go struct field orderV1.total of type int
valeur d'énumération ajoutée   strict=false → {ID:1 Status:refunded Total:1250}, erreur : <nil>
valeur d'énumération ajoutée   strict=true  → {ID:1 Status:refunded Total:1250}, erreur : <nil>
```

## Explication du code

| Élément | Rôle |
|---|---|
| `v1/geo`, `candidate/geo`, `release/geo` | Trois versions du même paquet, dans un seul module, pour que `apidiff` et le compilateur les comparent. En vrai, on compare deux étiquettes Git. |
| `type Deleter interface{ Delete(string) error }` | Une capacité optionnelle : un `Store` existant reste un `Store`, et ceux qui savent supprimer le disent en implémentant `Deleter`. |
| `geo.Delete(s, name)` et `s.(Deleter)` | L'assertion de type découvre la capacité à l'exécution ; sans elle, `ErrNotSupported`. |
| `Deprecated:` | Un paragraphe du commentaire de documentation, au format reconnu par `gopls`, pkg.go.dev et `staticcheck` (SA1019) ; `go doc` l'affiche tel quel. |
| `//go:fix inline` | Le corps de `Nearest` est une délégation : `go fix` peut le recopier à la place de chaque appel. |
| `var metric … = geo.Distance` dans le client | La façon la plus discrète de dépendre de la **signature exacte** d'une fonction. |
| `DisallowUnknownFields` | Le client strict du test : refuse tout champ qu'il ne connaît pas. |

## Erreurs fréquentes

1. **Ajouter un paramètre** (même variadique) à une fonction publiée.
2. **Ajouter une méthode à une interface publiée** dans une version mineure.
3. **Exporter des types et des champs « au cas où »** : chacun devient une promesse.
4. **Supprimer ou renommer** sans dépréciation préalable.
5. **Une dépréciation sans remplacement**, ou sans calendrier.
6. **Une version majeure sans `/v2` dans le chemin du module** (N2 L9).
7. **Renommer un champ JSON**, ou changer son type, en croyant que les clients suivront.
8. **Des clients stricts** sur des réponses qui évoluent ; des `switch` sans cas pour les valeurs inconnues.
9. **Réutiliser un numéro de champ protobuf.**

Une promesse involontaire : le **texte** d'une erreur. La v1.1 améliore son message, sans toucher à aucune signature, et casse le client qui lisait ce texte. Celui qui utilise `errors.Is` ne voit rien passer.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"strings"
)

var ErrNotFound = errors.New("introuvable")

func findV10(id int) error { return ErrNotFound }
func findV11(id int) error {
	return fmt.Errorf("commande %d absente du dépôt%w", id, silent{ErrNotFound})
}

// silent garde l'erreur comparable sans répéter son texte.
type silent struct{ err error }

func (silent) Error() string   { return "" }
func (s silent) Unwrap() error { return s.err }

func fragile(err error) bool { return strings.Contains(err.Error(), "introuvable") }
func solid(err error) bool   { return errors.Is(err, ErrNotFound) }

func main() {
	for _, v := range []struct {
		name string
		find func(int) error
	}{{"v1.0", findV10}, {"v1.1", findV11}} {
		err := v.find(42)
		fmt.Printf("%s %-32q par le texte : %-5v par errors.Is : %v\n", v.name, err, fragile(err), solid(err))
	}
}
```

Sortie :

```
v1.0 "introuvable"                    par le texte : true  par errors.Is : true
v1.1 "commande 42 absente du dépôt"   par le texte : false par errors.Is : true
```

## Bonnes pratiques Go

- Le minimum exporté ; `internal/` pour le reste ; des types concrets en retour.
- Ajouter des fonctions plutôt que modifier des signatures ; interfaces optionnelles pour les nouvelles
  capacités ; options extensibles.
- `context.Context` et des erreurs comparables dès la première version.
- `Deprecated:` avec le remplacement et le calendrier ; `//go:fix inline` quand la migration est mécanique.
- `apidiff` en CI contre la dernière étiquette ; une majeure seulement quand c'est inévitable, préparée par des
  dépréciations.
- Sur le fil : ajouts seulement, champs optionnels, clients tolérants, numéros de champs jamais réutilisés.

Un test qui fige l'API publique, en plus d'`apidiff`. Chaque ligne `var _ …` est vérifiée par le compilateur : changer une signature, ou retirer une méthode, empêche le test de compiler. L'exemple `ExampleOpen` sert de documentation, et son résultat est vérifié.

#### Programme complet

```go
// Fichier : kv.go
// Package kv : un petit magasin, avec le minimum d'identifiants exportés.
package kv

import (
	"context"
	"errors"
)

// ErrNotFound est renvoyée (comparable par errors.Is) quand la clé n'existe pas.
var ErrNotFound = errors.New("kv : clé inconnue")

// Options : la valeur zéro de chaque champ veut dire « par défaut ».
type Options struct {
	MaxKeys int // 0 : sans limite
}

// DB est un type concret : on pourra lui ajouter des méthodes.
type DB struct {
	m    map[string]string
	opts Options
}

// Open prépare un magasin vide. Il accepte un contexte dès la première version.
func Open(ctx context.Context, o Options) (*DB, error) {
	return &DB{m: map[string]string{}, opts: o}, ctx.Err()
}

func (db *DB) Set(ctx context.Context, k, v string) error {
	if _, ok := db.m[k]; !ok && db.opts.MaxKeys > 0 && len(db.m) >= db.opts.MaxKeys {
		return errors.New("kv : plein")
	}
	db.m[k] = v
	return ctx.Err()
}

func (db *DB) Get(ctx context.Context, k string) (string, error) {
	v, ok := db.m[k]
	if !ok {
		return "", ErrNotFound
	}
	return v, ctx.Err()
}
```

```go
// Fichier : api_test.go
package kv_test // l'API vue de l'extérieur

import (
	"context"
	"errors"
	"fmt"
	"testing"

	"exemple"
)

// Les signatures promises en v1. Ne modifier ces lignes que pour une version majeure.
var (
	_ func(context.Context, kv.Options) (*kv.DB, error)     = kv.Open
	_ func(*kv.DB, context.Context, string, string) error   = (*kv.DB).Set
	_ func(*kv.DB, context.Context, string) (string, error) = (*kv.DB).Get
	_ interface {
		Get(context.Context, string) (string, error)
	} = (*kv.DB)(nil)
	_ = kv.Options{MaxKeys: 1}
)

func TestZeroOptionsMeanNoLimit(t *testing.T) {
	db, _ := kv.Open(t.Context(), kv.Options{})
	for i := range 1000 {
		if err := db.Set(t.Context(), fmt.Sprint(i), ""); err != nil {
			t.Fatal(err)
		}
	}
}

func ExampleOpen() {
	ctx := context.Background()
	db, _ := kv.Open(ctx, kv.Options{MaxKeys: 1})
	fmt.Println(db.Set(ctx, "a", "1"), db.Set(ctx, "b", "2"))
	_, err := db.Get(ctx, "b")
	fmt.Println(errors.Is(err, kv.ErrNotFound))
	// Output:
	// <nil> kv : plein
	// true
}
```

Sortie :

```
$ go test -v .
=== RUN   TestZeroOptionsMeanNoLimit
--- PASS: TestZeroOptionsMeanNoLimit (0.00s)
=== RUN   ExampleOpen
--- PASS: ExampleOpen (0.00s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- Un paramètre variadique ajouté, un `ctx` ajouté, une méthode d'interface ajoutée : trois incompatibilités
  qu'`apidiff` détecte.
- Un champ ajouté est compatible selon Go, mais casse les littéraux sans noms, que `go vet` signale.
- Évoluer, c'est ajouter : nouvelles fonctions, interfaces optionnelles.
- `Deprecated:` et `//go:fix inline` : `go fix` migre le code des utilisateurs.
- En JSON, un champ renommé donne une donnée fausse en silence : on ajoute, on ne renomme jamais.

---

➡️ [Exercices](exercices.md)
