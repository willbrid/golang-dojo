# Leçon 6 — Code idiomatique

> Contribuer à un projet open source Go, c'est d'abord passer une **revue de code**. Le code
> qui fonctionne mais « ne ressemble pas à du Go » y est renvoyé avec des commentaires laconiques :
> *« receiver name should be a reflection of its identity »*, *« error strings should not be
> capitalized »*, *« accept interfaces, return structs »*. Cette leçon rassemble ces règles,
> explique **d'où elles viennent**, et apprend à relire du code comme un relecteur.

## Objectifs

1. Connaître les conventions que vérifient les relecteurs de projets Go.
2. Comprendre la raison de chacune — pour savoir quand une exception est justifiée.
3. Savoir relire du code et formuler une remarque de revue utile.

## Explication

### Les deux textes de référence

L'équipe Go publie deux documents que tout relecteur connaît :

- **Effective Go** (`go.dev/doc/effective_go`) — le style général du langage. Écrit en 2009,
  il n'a pas été mis à jour pour les génériques ni les modules ; ses principes restent valides.
- **Go Code Review Comments** (`go.dev/wiki/CodeReviewComments`) — la liste des remarques
  les plus fréquentes en revue, avec leur justification.

Les lire **en entier** une fois fait partie de cette leçon (voir exercices). Ce qui suit en
est la synthèse, regroupée par thème, avec les renvois aux leçons où chaque règle est née.

Deux règles prises dans ces textes, appliquées. *Effective Go*, section *Getters* : un champ `owner`
se lit par `Owner()` et s'écrit par `SetOwner()`. *Code Review Comments*, section *Declaring Empty
Slices* : préférer `var t []string` à `t := []string{}`, sauf quand la différence se voit, comme en
JSON (niveau 4, leçon 6).

#### Programme complet

```go
package main

import (
	"encoding/json"
	"fmt"
)

type File struct{ owner string }

func (f *File) Owner() string        { return f.owner } // pas GetOwner
func (f *File) SetOwner(name string) { f.owner = name }

func longNames(names []string) []string {
	var long []string // slice nil : prêt pour append
	for _, n := range names {
		if len(n) > 4 {
			long = append(long, n)
		}
	}
	return long
}

func main() {
	var f File
	f.SetOwner("Ada")
	fmt.Println(f.Owner())

	none := longNames([]string{"Ada"})
	fmt.Println(len(none), none == nil, longNames([]string{"Grace"}))

	// L'exception citée par le texte : nil et vide diffèrent en JSON.
	a, _ := json.Marshal(none)
	b, _ := json.Marshal([]string{})
	fmt.Println(string(a), string(b))
}
```

Sortie :

```
Ada
0 true [Grace]
null []
```

### Formatage : ne pas en discuter

`gofmt` décide. Aucune revue Go ne débat d'indentation ou d'accolades. Un code non formaté est
refusé **avant** lecture. `goimports` (ou `gopls` dans l'éditeur) fait la même chose et gère en
plus les imports : groupe stdlib, ligne vide, groupe externe.

Ce que `gofmt` corrige, et ce qu'il ne corrige pas : il ne touche ni aux noms ni à la structure. Le
paquet `go/format`, utilisé ici, applique la même mise en forme que la commande.

#### Programme complet

```go
package main

import (
	"fmt"
	"go/format"
)

const src = `package demo
import ("os";"fmt")
func   Get_name( u *User )string{
if u==nil {return ""}
    x:=fmt.Sprint( os.Args , u.name )
	return x}`

func main() {
	out, err := format.Source([]byte(src))
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Print(string(out))

	_, err = format.Source([]byte("package demo\nfunc f() {"))
	fmt.Println("code invalide :", err != nil)
}
```

Sortie :

```
package demo

import (
	"fmt"
	"os"
)

func Get_name(u *User) string {
	if u == nil {
		return ""
	}
	x := fmt.Sprint(os.Args, u.name)
	return x
}
code invalide : true
```

### Nommage

| Règle | Mauvais | Bon | Raison |
|---|---|---|---|
| Courts quand la portée est courte | `for index := range items` | `for i := range items` | la longueur d'un nom suit la distance entre sa déclaration et son usage |
| Pas de répétition du paquet | `user.UserService` | `user.Service` | on lit toujours `paquet.Nom` |
| Acronymes en casse uniforme | `UserId`, `HttpServer`, `parseUrl` | `UserID`, `HTTPServer`, `parseURL` | lisibilité, cohérence avec la stdlib |
| Pas de `Get` pour un accesseur | `u.GetName()` | `u.Name()` | le setter, lui, s'appelle `SetName` |
| Récepteur : 1 à 2 lettres, constant | `func (this *Server)`, `self` | `func (s *Server)` | ce n'est pas un objet au sens Java ; le même nom dans toutes les méthodes |
| Paquet : un mot court, en minuscules | `utils`, `common`, `helpers`, `stringUtils` | `strconv`, `user`, `slug` | un paquet qui s'appelle `utils` ne dit rien de ce qu'il contient (niveau 2, leçon 8) |
| Interface à une méthode : verbe + `er` | `IReader`, `ReaderInterface` | `Reader` | |
| Variable d'erreur | `e`, `error1` | `err` ; sentinelle `ErrNotFound` ; type `NotFoundError` | |

Lire surtout les **appels** dans `main` : c'est là que le bégaiement s'entend.

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"errors"
	"fmt"

	"exemple/user"
)

func main() {
	s := user.NewStore() // et non user.NewUserStore
	id := s.Add("Ada")
	u, err := s.Find(id)
	fmt.Println(u.Name(), err)

	u.SetName("Ada L.")
	fmt.Println(u.Name(), u.AvatarURL())

	_, err = s.Find(99)
	fmt.Println(err, errors.Is(err, user.ErrNotFound))
}
```

```go
// Fichier : user/user.go
// Package user gère les comptes en mémoire.
package user

import (
	"errors"
	"fmt"
)

// ErrNotFound signale un identifiant inconnu.
var ErrNotFound = errors.New("utilisateur introuvable")

// User est un compte.
type User struct {
	id   int // et non userId
	name string
}

// Name rend le nom : pas de préfixe Get.
func (u *User) Name() string { return u.name }

// SetName remplace le nom.
func (u *User) SetName(name string) { u.name = name }

// AvatarURL rend l'adresse de l'avatar : URL en capitales.
func (u *User) AvatarURL() string { return fmt.Sprintf("https://exemple.com/a/%d.png", u.id) }

// Finder est une interface à une méthode : verbe + er.
type Finder interface {
	Find(id int) (*User, error)
}

// Store range les comptes.
type Store struct{ users []*User }

var _ Finder = (*Store)(nil)

// NewStore rend un Store vide.
func NewStore() *Store { return &Store{} }

// Add enregistre un compte et rend son identifiant.
func (s *Store) Add(name string) int {
	s.users = append(s.users, &User{id: len(s.users) + 1, name: name})
	return len(s.users)
}

// Find rend le compte id, ou ErrNotFound.
func (s *Store) Find(id int) (*User, error) {
	for _, u := range s.users { // u, s : portée courte, nom court
		if u.id == id {
			return u, nil
		}
	}
	return nil, ErrNotFound
}
```

Sortie :

```
Ada <nil>
Ada L. https://exemple.com/a/1.png
utilisateur introuvable true
```

### Erreurs (niveaux 1, leçon 10 et 2, leçon 6)

- Message en **minuscules**, **sans ponctuation finale** : il sera enchaîné
  (`lecture config : ouverture : fichier introuvable`).
- Ajouter le **contexte** à chaque remontée : `fmt.Errorf("chargement de %q : %w", path, err)`.
- Ne pas journaliser **et** retourner : l'erreur serait écrite deux fois. On fait l'un ou l'autre.
- Traiter l'erreur **d'abord**, garder le chemin normal **non indenté** :

```go
// Non idiomatique
if err == nil {
	… 30 lignes …
} else {
	return err
}

// Idiomatique : early return, le « chemin heureux » reste à gauche
if err != nil {
	return err
}
… 30 lignes …
```

- Pas de `panic` pour une erreur attendue (niveau 2, leçon 7).
- `_ = f()` doit être un **choix**, commenté si ce n'est pas évident.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"io/fs"
	"os"
	"strconv"
	"strings"
)

var errEmpty = errors.New("fichier vide")

// loadPort : les erreurs sortent tôt, le chemin normal reste à gauche.
func loadPort(path string) (int, error) {
	data, err := os.ReadFile(path)
	if err != nil {
		return 0, fmt.Errorf("lecture du port : %w", err) // contexte ajouté, rien d'affiché
	}
	s := strings.TrimSpace(string(data))
	if s == "" {
		return 0, fmt.Errorf("port dans %q : %w", path, errEmpty)
	}
	port, err := strconv.Atoi(s)
	if err != nil {
		return 0, fmt.Errorf("port dans %q : %w", path, err)
	}
	return port, nil
}

func main() {
	_ = os.WriteFile("vide.txt", nil, 0o644) // démonstration : échec sans intérêt ici
	_ = os.WriteFile("mauvais.txt", []byte("80a\n"), 0o644)
	_ = os.WriteFile("bon.txt", []byte("8080\n"), 0o644)

	// Un seul endroit décide quoi faire de l'erreur : ici, main l'affiche.
	for _, p := range []string{"absent.txt", "vide.txt", "mauvais.txt", "bon.txt"} {
		port, err := loadPort(p)
		switch {
		case errors.Is(err, fs.ErrNotExist):
			fmt.Println("valeur par défaut :", err)
		case err != nil:
			fmt.Println("erreur :", err)
		default:
			fmt.Println("port", port)
		}
	}
}
```

Sortie :

```
valeur par défaut : lecture du port : open absent.txt: no such file or directory
erreur : port dans "vide.txt" : fichier vide
erreur : port dans "mauvais.txt" : strconv.Atoi: parsing "80a": invalid syntax
port 8080
```

### Commentaires de documentation

- Tout identifiant **exporté** a un commentaire qui commence par **son nom** :
  `// Parse lit une configuration depuis r.` — c'est ce qu'affiche `go doc`.
- Le paquet a un commentaire `// Package config …` dans **un** de ses fichiers (souvent `doc.go`).
- Commenter le **pourquoi**, pas le **quoi** : `i++ // incrémente i` n'apporte rien ;
  `// on saute l'en-tête CSV` en apporte.
- Les phrases sont complètes, avec un point final (contrairement aux messages d'erreur).

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"fmt"
	"strings"

	"exemple/config"
)

func main() {
	c, err := config.Parse(strings.NewReader("clé;port\n;8080\n"))
	fmt.Println(c.Port(), err)
}
```

```go
// Fichier : config/config.go
// Package config lit les réglages exportés par le tableur.
//
// Le format est une ligne d'en-tête puis une ligne de valeurs, séparées par
// des points-virgules.
package config

import (
	"bufio"
	"errors"
	"io"
	"strings"
)

// Config contient les réglages. Sa zéro-valeur désigne le port "80".
type Config struct{ port string }

// Port rend le port d'écoute, "80" s'il n'est pas défini.
func (c Config) Port() string {
	if c.port == "" {
		return "80"
	}
	return c.port
}

// Parse lit une configuration depuis r. Elle rend une erreur si la ligne de
// valeurs manque ou ne contient pas deux colonnes.
func Parse(r io.Reader) (Config, error) {
	sc := bufio.NewScanner(r)
	sc.Scan() // l'en-tête du tableur ne contient aucun réglage
	if !sc.Scan() {
		return Config{}, errors.New("ligne de valeurs manquante")
	}
	_, port, ok := strings.Cut(sc.Text(), ";")
	if !ok {
		return Config{}, errors.New("deux colonnes attendues")
	}
	return Config{port: port}, nil
}
```

Sortie :

```
$ go doc ./config
package config // import "exemple/config"

Package config lit les réglages exportés par le tableur.

Le format est une ligne d'en-tête puis une ligne de valeurs, séparées par des
points-virgules.

type Config struct{ ... }
    func Parse(r io.Reader) (Config, error)
$ go doc ./config Config.Port
package config // import "exemple/config"

func (c Config) Port() string
    Port rend le port d'écoute, "80" s'il n'est pas défini.

$ go run .
8080 <nil>
```

### Conception d'API

| Règle | Leçon d'origine |
|---|---|
| **Rendre la zéro-valeur utile** : `var b bytes.Buffer`, `var mu sync.Mutex` fonctionnent sans constructeur | N2 L2 |
| Accepter des interfaces, rendre des types concrets | N2 L4 |
| Interfaces petites, définies côté consommateur | N2 L4 |
| Pas de type pointeur concret retourné dans une variable `error` | N2 L4 |
| Récepteurs tous valeur ou tous pointeur, pour un même type | N2 L3 |
| `(T, bool)` ou `(T, error)` plutôt que des valeurs magiques (`-1`, `""`) | N1 L10 |
| Pas de générique qui n'apporte rien | N3 L1 |
| `context.Context` en **premier** paramètre, jamais dans une struct | N6 L8 |
| Pas d'état global mutable ; `init()` avec parcimonie | N2 L8 |
| Paramètres nombreux → struct d'options ou options fonctionnelles | N1 L11 |

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"io"
	"os"
	"strings"
)

// Options regroupe les réglages : ajouter un champ ne casse aucun appelant.
type Options struct {
	Prefix string
	Width  int // 0 : largeur 10
}

// Report est utilisable sans constructeur : sa zéro-valeur est un rapport vide.
type Report struct {
	lines []string
	opts  Options
}

// New rend un type concret, pas une interface.
func New(o Options) *Report { return &Report{opts: o} }

func (r *Report) Add(line string) { r.lines = append(r.lines, line) }

// Longest rend un booléen plutôt qu'une valeur magique quand le rapport est vide.
func (r *Report) Longest() (string, bool) {
	best := ""
	for _, l := range r.lines {
		if len(l) > len(best) {
			best = l
		}
	}
	return best, len(r.lines) > 0
}

// Render accepte une petite interface : fichier, tampon, réseau…
func (r *Report) Render(w io.Writer) error {
	width := cmp.Or(r.opts.Width, 10)
	for _, l := range r.lines {
		if _, err := fmt.Fprintf(w, "%s%-*s|\n", r.opts.Prefix, width, l); err != nil {
			return fmt.Errorf("écriture du rapport : %w", err)
		}
	}
	return nil
}

func main() {
	var r Report // zéro-valeur utile
	fmt.Println(r.Longest())
	r.Add("bonjour")
	if err := r.Render(os.Stdout); err != nil {
		fmt.Println(err)
	}

	p := New(Options{Prefix: "> "})
	p.Add("a")
	p.Add("abc")
	var sb strings.Builder // autre zéro-valeur utile, autre io.Writer
	if err := p.Render(&sb); err != nil {
		fmt.Println(err)
	}
	fmt.Print(sb.String())
	fmt.Println(p.Longest())
}
```

Sortie :

```
 false
bonjour   |
> a         |
> abc       |
abc true
```

### Taille et forme

- **Ligne d'œil** : le chemin normal d'une fonction se lit en descendant le bord gauche ; les
  cas d'erreur sortent tôt vers la droite.
- **Pas de `else` après un `return`.**
- Une fonction qui ne tient pas sur un écran fait probablement deux choses.
- Préférer `switch` sans expression à une chaîne de `if/else if`.
- Déclarer les variables au plus près de leur usage ; `:=` dans les `if` pour borner la portée
  (`if v, ok := m[k]; ok { … }`).
- Un `bool` en paramètre est souvent illisible à l'appel (`Render(true, false)`) : un type
  nommé ou deux fonctions.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

// Avant : imbrication, else après return, chaîne de if, booléen muet.
func labelBefore(ages map[string]int, name string, upper bool) string {
	age, ok := ages[name]
	if ok {
		var s string
		if age < 13 {
			s = "enfant"
		} else if age < 18 {
			s = "ado"
		} else {
			s = "adulte"
		}
		if upper {
			return strings.ToUpper(s)
		} else {
			return s
		}
	} else {
		return "inconnu"
	}
}

// Case nomme ce que le booléen taisait.
type Case int

const (
	Lower Case = iota
	Upper
)

func category(age int) string {
	switch {
	case age < 13:
		return "enfant"
	case age < 18:
		return "ado"
	}
	return "adulte"
}

func label(ages map[string]int, name string, c Case) string {
	age, ok := ages[name]
	if !ok {
		return "inconnu"
	}
	s := category(age)
	if c == Upper {
		return strings.ToUpper(s)
	}
	return s
}

func main() {
	ages := map[string]int{"Ada": 36, "Tom": 9, "Zoé": 15}
	for _, n := range []string{"Ada", "Tom", "Zoé", "Bob"} {
		before, after := labelBefore(ages, n, true), label(ages, n, Upper)
		fmt.Println(after, before == after)
	}
	if age, ok := ages["Zoé"]; ok { // portée bornée au if
		fmt.Println(age)
	}
}
```

Sortie :

```
ADULTE true
ENFANT true
ADO true
inconnu true
15
```

### Quand la règle cède

Ces conventions sont des **valeurs par défaut**. Un relecteur expérimenté accepte une
exception argumentée : un nom long dans une fonction de 200 lignes de calcul scientifique, un
`panic` dans un `MustCompile` appelé à l'initialisation, une interface côté fournisseur quand
elle **est** le produit (`database/sql/driver`). Ce qu'il refuse, c'est l'exception **non
consciente**.

#### Programme complet

```go
package main

import (
	"fmt"
	"regexp"
	"strconv"
)

// Exception consciente à « pas de panic » : un motif constant faux est une faute
// du programmeur, à découvrir au démarrage. Le préfixe Must l'annonce.
var version = regexp.MustCompile(`^v(\d+)\.(\d+)$`)

// Parse : la donnée vient de l'extérieur, la règle normale s'applique.
func Parse(s string) (major, minor int, err error) {
	m := version.FindStringSubmatch(s)
	if m == nil {
		return 0, 0, fmt.Errorf("version %q invalide", s)
	}
	if major, err = strconv.Atoi(m[1]); err != nil {
		return 0, 0, fmt.Errorf("version %q : %w", s, err)
	}
	if minor, err = strconv.Atoi(m[2]); err != nil {
		return 0, 0, fmt.Errorf("version %q : %w", s, err)
	}
	return major, minor, nil
}

// MustParse est réservée aux constantes du programme.
func MustParse(s string) (major, minor int) {
	major, minor, err := Parse(s)
	if err != nil {
		panic(err)
	}
	return major, minor
}

func main() {
	fmt.Println(MustParse("v1.27"))
	_, _, err := Parse("1.27")
	fmt.Println(err)

	defer func() { fmt.Println("panique :", recover()) }()
	MustParse("bêta")
}
```

Sortie :

```
1 27
version "1.27" invalide
panique : version "bêta" invalide
```

### Formuler une remarque de revue

Une bonne remarque dit **quoi**, **pourquoi**, et propose **une piste** — exactement la
méthode de cette formation :

> ❌ « C'est pas idiomatique. »
>
> ✅ « `GetName` → `Name` : en Go les accesseurs ne prennent pas de préfixe `Get` (voir
> Effective Go, *Getters*). Ça rendra l'appel `u.Name()` cohérent avec la stdlib. »

Et distinguer la gravité : un bug, une violation de convention et une préférence personnelle
ne pèsent pas pareil. Beaucoup de projets préfixent les remarques mineures par `nit:` (*nitpick*)
pour dire « à corriger si tu veux, ça ne bloque pas ».

Ne pas dépenser de remarque humaine sur ce qu'un outil trouve seul : lancer d'abord `gofmt -l` et
`go vet`. Sur ce fichier, `gofmt -l` n'affiche rien (il est bien formaté) et `go vet` signale le verbe `%d`
appliqué à une chaîne. Il reste à
la relecture ce qu'aucun des deux ne voit : la division par zéro quand `scores` est vide
(**bloquant** : `average` doit rendre `(int, bool)` ou une erreur), et le nom `calc_it`
(**nit** : les noms Go s'écrivent en MixedCaps).

#### Programme complet

```go
package main

import "fmt"

func average(scores []int) int {
	sum := 0
	for _, s := range scores {
		sum += s
	}
	return sum / len(scores)
}

func calc_it(name string, scores []int) string {
	return fmt.Sprintf("%d : %d", name, average(scores))
}

func main() {
	fmt.Println(calc_it("Ada", []int{12, 16}))
}
```

Sortie :

```
$ gofmt -l .
$ go vet .
main.go:14:22: fmt.Sprintf format %d has arg name of wrong type string
$ go run .
%!d(string=Ada) : 14
```

## Exemple

Un code « qui marche », puis sa version relue. **Lire d'abord la première version, noter
soi-même les problèmes, et seulement ensuite lire la seconde.**

```go
// Version d'origine — fonctionne, mais une revue la renverrait.
package utils

import "errors"
import "strings"
import "fmt"

type UserStruct struct {
	userId   int
	UserName string
}

func (this *UserStruct) GetUserName() string {
	return this.UserName
}

func FindUser(users []UserStruct, name string) (UserStruct, error) {
	var found bool = false
	var result UserStruct
	for index := 0; index < len(users); index++ {
		if strings.ToLower(users[index].UserName) == strings.ToLower(name) {
			found = true
			result = users[index]
		}
	}
	if found == true {
		return result, nil
	} else {
		fmt.Println("user not found")
		return result, errors.New("User not found.")
	}
}
```

```go
package main

import (
	"errors"
	"fmt"
	"strings"
)

// ErrNotFound est retournée quand aucun utilisateur ne correspond.
var ErrNotFound = errors.New("utilisateur introuvable")

// User est un utilisateur de l'annuaire.
type User struct {
	id   int
	name string
}

// Name rend le nom de l'utilisateur.
func (u *User) Name() string { return u.name }

// FindUser rend le premier utilisateur dont le nom correspond à name,
// sans tenir compte de la casse.
func FindUser(users []User, name string) (User, error) {
	for _, u := range users {
		if strings.EqualFold(u.name, name) {
			return u, nil
		}
	}
	return User{}, fmt.Errorf("%q : %w", name, ErrNotFound)
}

func main() {
	users := []User{{1, "Awa"}, {2, "Inès"}, {3, "awa"}}

	u, err := FindUser(users, "AWA")
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(u.id, u.Name())

	_, err = FindUser(users, "Zoé")
	fmt.Println(err, errors.Is(err, ErrNotFound))
}
```

Sortie :

```
1 Awa
"Zoé" : utilisateur introuvable true
```

## Explication du code

| Remarque de revue | Gravité |
|---|---|
| **Bug** : la boucle d'origine ne s'arrête pas au premier trouvé et rend donc le **dernier** — `"awa"` (id 3) au lieu de `"Awa"`. Le `return` dans la boucle corrige et clarifie. | bloquant |
| **Bug** : `strings.ToLower(a) == strings.ToLower(b)` peut allouer deux chaînes à chaque comparaison et échoue sur certains caractères Unicode (`ς` et `σ`, par exemple) ; `strings.EqualFold` est fait pour ça. | bloquant |
| Fonction de bibliothèque qui **affiche** (`fmt.Println`) en plus de retourner l'erreur : journaliser **ou** retourner. | bloquant |
| Paquet `utils` → un nom qui dit ce qu'il contient (`user`, `directory`). | important |
| `UserStruct` → `User` ; `userId` → `id` (ou `ID` si exporté). | important |
| `this` → `u` ; `GetUserName` → `Name`. | important |
| Message d'erreur `"User not found."` → minuscule, sans point, avec la valeur cherchée. Sentinelle exportée pour `errors.Is`. | important |
| `var found bool = false`, `if found == true`, `else` après `return` : bruit. | nit |
| Trois `import` séparés → un bloc groupé ; `gofmt`/`goimports` l'auraient fait. | nit |
| `for index := 0; index < len(users); index++` → `for _, u := range users`. | nit |
| Commentaires de documentation absents sur les identifiants exportés. | important |

Remarquer l'ordre : **d'abord les bugs**. Une revue qui commence par des `nit:` en ratant le bug
de la boucle a échoué.

## Erreurs fréquentes

1. **Importer le style d'un autre langage** : `this`, `GetX`, `IFoo`, classes de base
   simulées par embedding, `utils`.
2. **Bégaiement** : `config.ConfigLoader`, `http.HTTPServer`.
3. **Corriger le style en ratant le bug** pendant une revue.
4. **Commentaires qui paraphrasent le code.**
5. **Over-engineering** : interfaces, fabriques et génériques pour une seule implémentation.
6. **Réponses défensives en revue** au lieu d'argumenter ou de corriger.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

// Style importé d'ailleurs : interface préfixée, fabrique, accesseurs, « this ».
type IGreeter interface{ GetGreeting() string }

type GreeterImpl struct{ name string }

func (this *GreeterImpl) GetGreeting() string { return "Bonjour " + this.name }

type GreeterFactory struct{}

func (this *GreeterFactory) CreateGreeter(name string) IGreeter { return &GreeterImpl{name: name} }

// Le même service en Go.
func Greeting(name string) string { return "Bonjour " + name }

// contains cache un bug sous un style irréprochable : la revue doit le voir d'abord.
func contains(words []string, w string) bool {
	for _, x := range words {
		return strings.EqualFold(x, w) // BUG : sort au premier tour, toujours
	}
	return false
}

func containsFixed(words []string, w string) bool {
	for _, x := range words {
		if strings.EqualFold(x, w) {
			return true
		}
	}
	return false
}

func main() {
	factory := &GreeterFactory{}
	fmt.Println(factory.CreateGreeter("Ada").GetGreeting())
	fmt.Println(Greeting("Ada"))

	words := []string{"go", "c"}
	fmt.Println(contains(words, "C"), containsFixed(words, "C"))
}
```

Sortie :

```
Bonjour Ada
Bonjour Ada
false true
```

## Bonnes pratiques Go

- `gofmt` (ou `goimports`) à chaque sauvegarde, `go vet` avant chaque commit.
- Lire **Effective Go** et **Code Review Comments** une fois en entier, puis y revenir quand
  une remarque de revue cite une section.
- Lire du code de la bibliothèque standard : `go doc -src strings.EqualFold`. C'est le
  meilleur corpus de Go idiomatique qui existe.
- En revue : bugs d'abord, puis conception, puis conventions, puis `nit:`.
- *Clear is better than clever* : le code clair l'emporte sur le code astucieux.

*Clear is better than clever* : les deux fonctions rendent le même résultat, une seule se relit sans
effort. `go doc -src` montre que la bibliothèque standard choisit aussi la version claire.

#### Programme complet

```go
package main

import "fmt"

// Astucieux : échange par XOR, sans variable temporaire.
func reverseClever(b []byte) {
	for i, j := 0, len(b)-1; i < j; i, j = i+1, j-1 {
		b[i] ^= b[j]
		b[j] ^= b[i]
		b[i] ^= b[j]
	}
}

// Clair.
func reverse(b []byte) {
	for i, j := 0, len(b)-1; i < j; i, j = i+1, j-1 {
		b[i], b[j] = b[j], b[i]
	}
}

func main() {
	x, y := []byte("golang"), []byte("golang")
	reverseClever(x)
	reverse(y)
	fmt.Println(string(x), string(y))
}
```

Sortie :

```
$ go run .
gnalog gnalog
$ go doc -src slices.Contains
package slices // import "slices"

// Contains reports whether v is present in s.
func Contains[S ~[]E, E comparable](s S, v E) bool {
	return Index(s, v) >= 0
}
```

## Ce que je dois retenir

- `gofmt` n'est pas négociable.
- Noms courts pour les portées courtes ; pas de bégaiement ; acronymes en casse uniforme ;
  pas de `Get` ; récepteur d'une ou deux lettres.
- Erreurs : minuscules, contexte, `%w`, journaliser **ou** retourner, early return.
- Doc : commence par le nom de l'identifiant ; commenter le pourquoi.
- Zéro-valeur utile, interfaces petites côté consommateur, types concrets en retour.
- En revue : quoi, pourquoi, piste ; bugs d'abord.

---

➡️ [Exercices](exercices.md)
