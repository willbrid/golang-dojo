# Leçon 10 — Organisation d'un projet Go

> Dernière leçon du niveau 2. Elle synthétise les précédentes : packages, visibilité,
> interfaces, modules. Elle prépare le **projet 1**.

## Objectifs

1. Structurer un projet Go réel, du script de 200 lignes au service complet.
2. Comprendre ce que valent réellement `cmd/`, `internal/` et `pkg/`.
3. Savoir découper par **domaine** plutôt que par couche technique — et pourquoi.
4. Reconnaître la sur-structuration, aussi coûteuse que l'absence de structure.

## Explication

### Aucune structure imposée

Contrairement à Rails, Django ou Spring, Go **n'impose aucune arborescence**. L'équipe Go
publie en revanche un guide court, *Organizing a Go module*
(`go.dev/doc/modules/layout`), qui décrit les formes de base : package seul, commande seule,
code sous `internal/`, plusieurs commandes. Ce qui suit est compatible avec lui.

Le dépôt `golang-standards/project-layout`, très étoilé, n'est **pas officiel** et l'équipe Go
s'en est explicitement distanciée. Il décrit ce que font certains grands projets, ce qui n'en
fait pas une recommandation pour un projet de 2 000 lignes.

La règle réelle est celle de la leçon 8 : **structurer quand la douleur apparaît**, pas avant.

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/engine"
	"exemple/very/deep/words"
)

func main() {
	// La commande go se moque des noms de répertoires : seuls comptent le chemin
	// d'import et quelques noms réservés (internal, vendor, testdata, préfixes _ et .).
	fmt.Println(engine.Start(), words.Count("un deux trois"))
}
```

```go
// Fichier : engine/engine.go
package engine

func Start() string { return "démarré" }
```

```go
// Fichier : very/deep/words/words.go
package words

import "strings"

func Count(s string) int { return len(strings.Fields(s)) }
```

```go
// Fichier : _draft/draft.go
package draft // préfixe _ : ignoré par go build ./... et go list ./...

func Broken() int { return "pas un int" }
```

Sortie :

```
$ go list ./...
exemple
exemple/engine
exemple/very/deep/words
$ go run .
démarré 3
```

### Quatre stades de croissance

**Stade 1 — un fichier.** Jusqu'à ~300 lignes.
```
outil/
├── go.mod
└── main.go
```
C'est parfaitement acceptable. Beaucoup d'outils en ligne de commande n'ont jamais besoin de
plus.

**Stade 2 — plusieurs fichiers, un seul package.** Jusqu'à ~1 000 lignes.
```
outil/
├── go.mod
├── main.go        analyse des arguments, orchestration, sortie
├── stats.go       le calcul
└── scan.go        la lecture
```
Le découpage est purement organisationnel : tout est dans `package main`, tout se voit. C'est
exactement ce que demande le **projet 1**.

**Stade 3 — plusieurs packages.** Quand une partie du code mérite son propre vocabulaire, ou
doit être testable indépendamment.
```
projet/
├── go.mod
├── main.go
└── internal/
    ├── catalog/
    └── format/
```

**Stade 4 — plusieurs binaires.**
```
projet/
├── cmd/
│   ├── server/main.go
│   └── migrate/main.go
└── internal/
```

`cmd/` devient vraiment utile à partir de **deux** exécutables, ou quand le dépôt mêle des
commandes et des packages importables. Avec un seul exécutable, `main.go` à la racine est plus
simple et tout aussi correct. (Le guide officiel conseille `cmd/` pour un projet de serveur, qui
accumule souvent d'autres répertoires que du Go : les deux choix se défendent.)

Le stade 4 en miniature : deux commandes partagent le même code interne.

#### Programme complet

```go
// Fichier : cmd/greet/main.go
// Commande greet : salue chaque nom reçu.
package main

import (
	"fmt"
	"os"

	"exemple/internal/names"
)

func main() {
	for _, n := range names.Unique(os.Args[1:]) {
		fmt.Println("bonjour", n)
	}
}
```

```go
// Fichier : cmd/stats/main.go
// Commande stats : compte les noms.
package main

import (
	"fmt"
	"os"

	"exemple/internal/names"
)

func main() {
	args := os.Args[1:]
	fmt.Println(len(args), "noms,", len(names.Unique(args)), "différents")
}
```

```go
// Fichier : internal/names/names.go
// Package names traite des listes de noms.
package names

// Unique retourne les noms sans doublon, dans l'ordre d'apparition.
func Unique(list []string) []string {
	seen := map[string]bool{}
	var out []string
	for _, n := range list {
		if !seen[n] {
			seen[n] = true
			out = append(out, n)
		}
	}
	return out
}
```

Sortie :

```
$ go run ./cmd/greet Ada
bonjour Ada
$ go run ./cmd/stats Ada Alan Ada
3 noms, 2 différents
$ go list ./...
exemple/cmd/greet
exemple/cmd/stats
exemple/internal/names
```

### `internal/`, `pkg/` : ce qu'ils valent

**`internal/` est un mécanisme de la commande `go`** (leçon 8) : il empêche réellement l'import
depuis l'extérieur. C'est le seul des trois qui a une sémantique. **À utiliser massivement** :
tout ce qui n'est pas une API publique délibérée devrait y vivre. Sans lui, chaque type
exporté devient un engagement de compatibilité involontaire.

**`pkg/` n'est qu'une convention de nommage**, sans aucun effet. Il est très discuté :

- *Pour* : il signale « ceci est réutilisable par l'extérieur », en miroir d'`internal/`.
- *Contre* : il ajoute un niveau à tous les chemins d'import sans rien garantir, et beaucoup
  de projets y mettent tout par mimétisme, ce qui lui retire tout sens.

**Recommandation :** ne pas utiliser `pkg/` par défaut. Un projet applicatif met son code sous
`internal/`. Une bibliothèque met ses packages à la racine — comme le fait la bibliothèque
standard.

Un second module, `client`, essaie d'importer les deux.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple.com/projet

go 1.27
```

```go
// Fichier : pkg/api/api.go
package api

import "exemple.com/projet/internal/core" // permis : même module

func Answer() int { return core.Compute() }
```

```go
// Fichier : internal/core/core.go
package core

func Compute() int { return 42 }
```

```go.mod
// Fichier : client/go.mod
module exemple.com/client

go 1.27

require exemple.com/projet v0.0.0

replace exemple.com/projet => ../
```

```go
// Fichier : client/good/main.go
package main

import (
	"fmt"

	"exemple.com/projet/pkg/api" // pkg n'a aucun sens particulier : un nom comme un autre
)

func main() { fmt.Println(api.Answer()) }
```

```go
// Fichier : client/bad/main.go
package main

import (
	"fmt"

	"exemple.com/projet/internal/core"
)

func main() { fmt.Println(core.Compute()) }
```

Sortie :

```
$ cd client && go run ./good
42
$ cd client && go build ./bad
package exemple.com/client/bad
	bad/main.go:6:2: use of internal package exemple.com/projet/internal/core not allowed
```

### Découper par domaine, pas par couche

C'est **la** décision structurante, et la plus contre-intuitive pour qui vient de Java ou de
Rails.

```
✘ Par couche technique                ✔ Par domaine
internal/                             internal/
├── models/                           ├── user/
│   ├── user.go                       │   ├── user.go        (le type)
│   ├── order.go                      │   ├── service.go     (la logique)
│   └── product.go                    │   └── store.go       (la persistance)
├── services/                         ├── order/
│   ├── user.go                       │   ├── order.go
│   └── order.go                      │   ├── service.go
└── repositories/                     │   └── store.go
    ├── user.go                       └── catalog/
    └── order.go
```

Pourquoi le second résiste mieux :

1. **Cohésion.** Tout ce qui concerne l'utilisateur est au même endroit. Une modification
   touche un répertoire, pas trois.
2. **Cycles.** Le découpage par couche crée des cycles dès que `models` a besoin d'un service.
   Le découpage par domaine dirige naturellement les dépendances.
3. **Encapsulation réelle.** `user` peut avoir des types non exportés utilisés par sa logique
   et son stockage — impossible quand ils sont dans trois packages différents, ce qui force à
   tout exporter.
4. **Suppression.** Retirer une fonctionnalité, c'est supprimer un répertoire.

L'honnêteté oblige à nuancer : sur un projet de quatre types et deux écrans, le découpage par
couche fonctionne très bien et se lit facilement. Le problème n'apparaît qu'à partir de
quelques milliers de lignes — mais il apparaît **toujours**, et la migration est douloureuse.

Le panier a besoin d'un prix. Il le demande par une petite interface, et `main` relie les deux domaines.

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/internal/cart"
	"exemple/internal/catalog"
)

func main() {
	products := catalog.New()
	products.SetPrice("livre", 1500)

	c := cart.New(products) // *catalog.Catalog satisfait l'interface de cart
	fmt.Println(c.Add("livre", 2), c.Add("gomme", 1))
	fmt.Println(c.Total())
}
```

```go
// Fichier : internal/catalog/catalog.go
// Package catalog connaît les produits et leurs prix.
package catalog

type Catalog struct{ prices map[string]int }

func New() *Catalog { return &Catalog{prices: map[string]int{}} }

func (c *Catalog) SetPrice(name string, cents int) { c.prices[name] = cents }

func (c *Catalog) Price(name string) (int, bool) { p, ok := c.prices[name]; return p, ok }
```

```go
// Fichier : internal/cart/cart.go
// Package cart gère le panier d'un client.
package cart

import "fmt"

type pricer interface {
	Price(name string) (int, bool)
}

type line struct{ qty, unit int } // privé, et partagé par toute la logique du domaine

type Cart struct {
	prices pricer
	lines  map[string]line
}

func New(p pricer) *Cart { return &Cart{prices: p, lines: map[string]line{}} }

func (c *Cart) Add(name string, qty int) error {
	unit, ok := c.prices.Price(name)
	if !ok {
		return fmt.Errorf("produit inconnu : %s", name)
	}
	c.lines[name] = line{qty: c.lines[name].qty + qty, unit: unit}
	return nil
}

func (c *Cart) Total() (cents int) {
	for _, l := range c.lines {
		cents += l.qty * l.unit
	}
	return cents
}
```

Sortie :

```
<nil> produit inconnu : gomme
3000
```

### `main` doit être mince

```go
func main() {
	if err := run(); err != nil {
		fmt.Fprintln(os.Stderr, "erreur :", err)
		os.Exit(1)
	}
}

func run() error {
	cfg, err := config.Load()
	if err != nil {
		return fmt.Errorf("configuration : %w", err)
	}
	// … câblage des dépendances …
	return srv.Start()
}
```

Ce patron `main` + `run() error` est un idiome répandu et vaut d'être adopté tout de suite.
Raisons :

- **`os.Exit` n'exécute aucun `defer`** (leçon 7). En le confinant à `main`, tous les `defer`
  de `run` s'exécutent normalement.
- `run()` retourne une erreur, donc elle est **testable** ; `main` ne l'est pas.
- La gestion du code de sortie est concentrée en un seul endroit.

Le rôle de `main` est le **câblage** : lire la configuration, construire les dépendances, les
brancher, démarrer. Aucune logique métier.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"os"
)

func main() {
	if err := run(); err != nil {
		fmt.Fprintln(os.Stderr, "erreur :", err)
		os.Exit(1) // plus rien à libérer ici
	}
}

func run() error {
	defer fmt.Println("connexion fermée") // s'exécute, car run RETOURNE son erreur
	fmt.Println("connexion ouverte")
	return serve(0)
}

func serve(port int) error {
	if port == 0 {
		return errors.New("port non configuré")
	}
	return nil
}
```

Sortie :

```
connexion ouverte
connexion fermée
erreur : port non configuré
```

### Où vont les tests, la configuration, les données

- **Tests** : à côté du code, dans le même répertoire (`user_test.go` près de `user.go`).
  Pas de répertoire `tests/`. Détail au niveau 5.
- **Configuration** : lue depuis l'environnement, avec des valeurs par défaut dans le code.
  Un package `config` dédié, chargé une fois dans `run()`.
- **Fichiers de données** (migrations SQL, gabarits, ressources) : à côté du code qui les
  utilise, embarqués dans le binaire avec `//go:embed` (niveau 4). Un binaire Go autonome qui
  dépend de fichiers externes perd une grande partie de son intérêt.
- **Documentation** : `README.md` à la racine, commentaire `// Package x …` dans chaque
  package, éventuellement un `doc.go`.

`//go:embed` (niveau 4) copie un fichier dans le binaire à la compilation ; `go test` est le sujet
du niveau 5.

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"fmt"
	"os"

	"exemple/internal/config"
	"exemple/internal/greeting"
)

func main() {
	cfg := config.Load()
	msg, err := greeting.For(cfg.Lang)
	if err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
	fmt.Println(msg)
}
```

```go
// Fichier : internal/config/config.go
// Package config lit la configuration dans l'environnement.
package config

import (
	"cmp"
	"os"
)

type Config struct{ Lang string }

func Load() Config {
	return Config{Lang: cmp.Or(os.Getenv("GREETING_LANG"), "fr")} // valeur par défaut : fr
}
```

```go
// Fichier : internal/greeting/greeting.go
// Package greeting fournit des salutations par langue.
package greeting

import (
	_ "embed"
	"fmt"
	"strings"
)

//go:embed greetings.txt
var data string // le fichier de données vit à côté du code qui l'utilise

func For(lang string) (string, error) {
	for l := range strings.Lines(data) {
		code, text, _ := strings.Cut(strings.TrimSpace(l), "=")
		if code == lang {
			return text, nil
		}
	}
	return "", fmt.Errorf("langue inconnue : %q", lang)
}
```

```
# Fichier : internal/greeting/greetings.txt
fr=bonjour
en=hello
```

```go
// Fichier : internal/greeting/greeting_test.go
package greeting

import "testing"

func TestFor(t *testing.T) { // le test aussi est à côté
	if got, err := For("fr"); err != nil || got != "bonjour" {
		t.Errorf("For(fr) = %q, %v", got, err)
	}
	if _, err := For("xx"); err == nil {
		t.Error("For(xx) : une erreur était attendue")
	}
}
```

Sortie :

```
$ go test ./...
?   	exemple	[no test files]
?   	exemple/internal/config	[no test files]
ok  	exemple/internal/greeting	0.005s
$ go run .
bonjour
$ GREETING_LANG=en go run .
hello
```

### Trois structures qui marchent

**Outil en ligne de commande**
```
wordstat/
├── go.mod
├── README.md
├── main.go
├── stats.go
└── stats_test.go
```

**Service HTTP de taille moyenne**
```
service/
├── go.mod
├── main.go
└── internal/
    ├── config/
    ├── http/            handlers, middleware, routage
    ├── user/            domaine : type, logique, stockage
    ├── order/
    └── storage/         accès base partagé (pool, migrations)
```

**Bibliothèque**
```
slugify/
├── go.mod
├── README.md
├── LICENSE
├── slugify.go           API publique à la racine
├── slugify_test.go
└── internal/
    └── tables/          détails d'implémentation, non importables
```

La troisième forme, la bibliothèque : l'API à la racine, les détails sous `internal/`.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple.com/roman

go 1.27
```

```go
// Fichier : roman.go
// Package roman écrit des nombres en chiffres romains.
package roman

import (
	"fmt"
	"strings"

	"exemple.com/roman/internal/tables"
)

// Format écrit n en chiffres romains. n doit être compris entre 1 et 3999.
func Format(n int) (string, error) {
	if n < 1 || n > 3999 {
		return "", fmt.Errorf("roman : %d hors de [1,3999]", n)
	}
	var b strings.Builder
	for _, s := range tables.Symbols {
		for n >= s.Value {
			b.WriteString(s.Text)
			n -= s.Value
		}
	}
	return b.String(), nil
}
```

```go
// Fichier : internal/tables/tables.go
// Package tables contient les symboles, du plus grand au plus petit.
package tables

type Symbol struct {
	Value int
	Text  string
}

var Symbols = []Symbol{
	{1000, "M"}, {900, "CM"}, {500, "D"}, {400, "CD"}, {100, "C"}, {90, "XC"},
	{50, "L"}, {40, "XL"}, {10, "X"}, {9, "IX"}, {5, "V"}, {4, "IV"}, {1, "I"},
}
```

```go
// Fichier : example/main.go
package main

import (
	"fmt"

	"exemple.com/roman"
)

func main() {
	fmt.Println(roman.Format(2026))
	fmt.Println(roman.Format(4000))
}
```

Sortie :

```
$ go doc .
package roman // import "exemple.com/roman"

Package roman écrit des nombres en chiffres romains.

func Format(n int) (string, error)
$ go run ./example
MMXXVI <nil>
 roman : 4000 hors de [1,3999]
```

### Les pièges de la sur-structuration

Un projet de 500 lignes réparti sur douze packages coûte plus qu'il ne rapporte :

- chaque frontière de package force à **exporter** des identifiants qui auraient dû rester
  privés ;
- les cycles apparaissent et il faut inventer des interfaces pour les casser ;
- le moindre ajout demande de choisir un package, et la réponse n'est jamais évidente ;
- la navigation devient plus lente qu'avec un seul fichier de 500 lignes.

**Signal fiable :** si l'on hésite plus de dix secondes sur l'endroit où mettre une nouvelle
fonction, le découpage est mauvais — trop fin, ou fondé sur le mauvais critère.

La bonne trajectoire est **un seul package jusqu'à ce que ce soit douloureux**, puis découper
selon la ligne de fracture qui s'est révélée d'elle-même. Un découpage tardif et juste vaut
mieux qu'un découpage précoce et faux.

Deux versions du même programme. La première a trois packages, donc trois identifiants exportés pour
un seul appelant :

#### Programme complet : version trop découpée

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/formatter"
	"exemple/parser"
	"exemple/summer"
)

func main() { fmt.Println(formatter.Format(summer.Sum(parser.Parse("3 4 5")))) }
```

```go
// Fichier : parser/parser.go
package parser

import (
	"strconv"
	"strings"
)

func Parse(s string) (nums []int) {
	for _, f := range strings.Fields(s) {
		if n, err := strconv.Atoi(f); err == nil {
			nums = append(nums, n)
		}
	}
	return nums
}
```

```go
// Fichier : summer/summer.go
package summer

func Sum(nums []int) (total int) {
	for _, n := range nums {
		total += n
	}
	return total
}
```

```go
// Fichier : formatter/formatter.go
package formatter

import "fmt"

func Format(n int) string { return fmt.Sprintf("total = %d", n) }
```

Sortie :

```
total = 12
```

La seconde tient dans un seul package : rien n'est exporté, tout se lit d'un trait. Un fichier
`parse.go` à côté de `main.go` suffirait si elle grandissait.

#### Programme complet : version à plat

```go
package main

import (
	"fmt"
	"strconv"
	"strings"
)

func main() { fmt.Printf("total = %d\n", sum(parse("3 4 5"))) }

func parse(s string) (nums []int) {
	for _, f := range strings.Fields(s) {
		if n, err := strconv.Atoi(f); err == nil {
			nums = append(nums, n)
		}
	}
	return nums
}

func sum(nums []int) (total int) {
	for _, n := range nums {
		total += n
	}
	return total
}
```

Sortie :

```
total = 12
```

## Exemple

```
biblio/
├── go.mod                       module github.com/willbrid/biblio
├── README.md
├── main.go                      ~40 lignes : main + run
└── internal/
    ├── config/
    │   └── config.go            lecture de l'environnement, valeurs par défaut
    ├── catalog/                 DOMAINE : livres
    │   ├── catalog.go           le type et ses opérations
    │   ├── isbn.go              validation
    │   └── store.go             persistance en mémoire
    └── cli/
        ├── cli.go               analyse des sous-commandes
        └── render.go            affichage tabulaire
```

```go
// main.go — mince, testable, sans logique.
package main

import (
	"fmt"
	"os"

	"github.com/willbrid/biblio/internal/catalog"
	"github.com/willbrid/biblio/internal/cli"
	"github.com/willbrid/biblio/internal/config"
)

func main() {
	if err := run(os.Args[1:], os.Stdout, os.Stderr); err != nil {
		fmt.Fprintln(os.Stderr, "erreur :", err)
		os.Exit(1) // seul endroit du programme où os.Exit apparaît
	}
}

// run contient tout le câblage. Elle prend ses entrées/sorties en paramètres,
// ce qui la rend testable sans toucher au système (niveau 5).
func run(args []string, stdout, stderr *os.File) error {
	cfg, err := config.Load()
	if err != nil {
		return fmt.Errorf("configuration : %w", err)
	}

	cat := catalog.New(catalog.WithMaxBooks(cfg.MaxBooks))

	app := cli.New(cat, stdout, stderr)
	return app.Run(args)
}
```

```go
// internal/catalog/catalog.go
// Package catalog gère le référentiel de livres et ses règles métier.
// Une phrase, sans « et » : le découpage est probablement bon.
package catalog

// Le domaine ne connaît NI l'affichage, NI la ligne de commande, NI la config.
// Il ne dépend que de la bibliothèque standard. C'est ce qui le rend testable
// et réutilisable — et c'est le point de départ du niveau 10 (architecture).
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `main` + `run() error` | `os.Exit` confiné à `main` : tous les `defer` de `run` s'exécutent. |
| `run(args, stdout, stderr)` | Les entrées/sorties sont des **paramètres**, pas des globales. La fonction devient testable sans processus. |
| Un seul `os.Exit` | Facile à auditer : un `grep os.Exit` doit retourner une seule ligne. |
| `internal/` partout | Rien n'est une API publique : le projet garde toute liberté d'évolution. |
| `catalog` sans dépendance | Le domaine ne connaît ni la CLI, ni la configuration. Les dépendances vont **vers** lui, jamais l'inverse. |
| `cli` dépend de `catalog` | La couche externe dépend du cœur, pas le contraire. C'est le principe qui sera formalisé au niveau 10. |
| `WithMaxBooks(...)` | Options fonctionnelles (niveau 1, leçon 11) : la configuration entre dans le domaine sans qu'il connaisse le package `config`. |

## Erreurs fréquentes

1. **Copier `project-layout` sur un projet de 300 lignes** : douze répertoires vides.
2. **`cmd/` par mimétisme** sur un petit outil à un seul binaire : un niveau de chemin pour rien.
3. **Ne rien mettre sous `internal/`** : tout devient une API publique involontaire.
4. **Découper par couche technique** : cycles et absence de cohésion à mesure que le projet grossit.
5. **Un package par type** : friction maximale, exports forcés.
6. **`main()` de 300 lignes** avec la logique métier dedans.
7. **`os.Exit` dispersé** : les `defer` ne s'exécutent pas, et le flux devient impossible à suivre.
8. **Variables globales de configuration** : rend tout le code dépendant d'un état implicite et intestable.
9. **Répertoire `tests/`** : ce n'est pas la convention Go.
10. **Structurer avant d'avoir mal.**

#### Programme complet

```go
package main

import "fmt"

// 8. Configuration globale : le résultat dépend d'un état invisible dans la signature.
var taxRate = 20

func priceGlobal(net int) int { return net + net*taxRate/100 }

// La même règle, avec ses dépendances visibles
type Pricing struct{ TaxRate int }

func (p Pricing) Price(net int) int { return net + net*p.TaxRate/100 }

func discountCampaign() { taxRate = 0 } // du code lointain modifie la globale

func main() {
	fmt.Println(priceGlobal(1000))
	discountCampaign()
	fmt.Println(priceGlobal(1000)) // même appel, autre résultat

	fr, ch := Pricing{TaxRate: 20}, Pricing{TaxRate: 8}
	fmt.Println(fr.Price(1000), ch.Price(1000)) // deux configurations côte à côte
}
```

Sortie :

```
1200
1000
1200 1080
```

## Bonnes pratiques Go

- Commencer **plat**, découper quand la douleur se manifeste.
- `internal/` par défaut ; `pkg/` seulement avec une raison explicite ; `cmd/` à partir de deux binaires.
- Découper par **domaine**, pas par couche.
- `main` mince, patron `run() error`, un seul `os.Exit`.
- Entrées/sorties et dépendances passées en **paramètres**, jamais en globales.
- Le cœur métier ne dépend de rien d'extérieur.
- Un commentaire de package d'une phrase — si elle contient « et », interroger le découpage.
- Ressources embarquées dans le binaire plutôt que fichiers externes.

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"fmt"
	"io"
	"os"

	"exemple/internal/duration"
)

func main() {
	if err := run(os.Args[1:], os.Stdout); err != nil {
		fmt.Fprintln(os.Stderr, "erreur :", err)
		os.Exit(1) // le seul os.Exit du programme
	}
}

// run reçoit ses arguments et sa sortie : aucune globale.
func run(args []string, stdout io.Writer) error {
	if len(args) == 0 {
		return fmt.Errorf("usage : total <minutes>…")
	}
	total, err := duration.Sum(args)
	if err != nil {
		return err
	}
	_, err = fmt.Fprintln(stdout, duration.Format(total))
	return err
}
```

```go
// Fichier : internal/duration/duration.go
// Package duration additionne des durées en minutes.
package duration

import (
	"fmt"
	"strconv"
)

// Sum additionne des nombres de minutes écrits en texte.
func Sum(minutes []string) (int, error) {
	total := 0
	for _, m := range minutes {
		n, err := strconv.Atoi(m)
		if err != nil {
			return 0, fmt.Errorf("durée %q : %w", m, err)
		}
		total += n
	}
	return total, nil
}

// Format écrit une durée sous la forme 1h05.
func Format(minutes int) string { return fmt.Sprintf("%dh%02d", minutes/60, minutes%60) }
```

Sortie :

```
$ go run . 12 30
0h42
$ go run . 12 x
erreur : durée "x" : strconv.Atoi: parsing "x": invalid syntax
$ go run .
erreur : usage : total <minutes>…
```

## Ce que je dois retenir

- Go **n'impose aucune structure** ; `project-layout` n'est pas officiel.
- Quatre stades : un fichier → plusieurs fichiers → plusieurs packages → plusieurs binaires.
- **`internal/` est réel** (contrôlé par la commande `go`), **`pkg/` n'est qu'un nom**.
- Découper **par domaine** ; le découpage par couche crée cycles et exports inutiles.
- `main` mince + `run() error` : testable, et les `defer` s'exécutent.
- La sur-structuration coûte autant que l'absence de structure.

---

## 🎓 Fin du niveau 2

Prochaines étapes :
1. **Évaluation cumulative** des niveaux 1 et 2 (à demander au professeur).
2. **[Projet 1 — `wordstat`](../../projets/projet-01-cli-simple/)**.
3. Puis le [niveau 3 — Go moderne et génériques](../../niveau-03-go-moderne-generiques/).

➡️ [Exercices](exercices.md)
