# Leçon 5 — Exemples exécutables

> Sur pkg.go.dev, sous la documentation de `strings.Cut`, un bloc « Example » montre un
> programme et sa sortie. Ce programme n'a pas été écrit dans la documentation : c'est une
> fonction de **test**, exécutée par `go test`, dont la sortie est **vérifiée**. Une
> documentation qui ne peut pas mentir — c'est l'un des meilleurs outils de l'écosystème, et
> l'un des moins utilisés.

## Objectifs

1. Écrire des fonctions `Example` et les faire vérifier par `go test`.
2. Respecter les conventions de nommage qui les rattachent à un identifiant.
3. Lire les exemples d'un paquet avec `go doc -ex` (Go 1.27).
4. Savoir quand un exemple remplace avantageusement un test, et quand non.

## Explication

### Une fonction `Example`

Dans un fichier `_test.go` :

```go
func ExampleSlug() {
	fmt.Println(slug.Slug("Ça, c'est l'été !"))
	// Output: ca-c-est-l-ete
}
```

- Le nom commence par `Example`, la fonction n'a **ni paramètre ni résultat**.
- Le commentaire final `// Output:` contient la sortie standard attendue.
- `go test` exécute la fonction, capture ce qu'elle écrit sur `os.Stdout`, et compare au
  commentaire (seuls les espaces au tout début et à la toute fin de la sortie sont ignorés). Une
  différence = un échec :

```
--- FAIL: ExampleSlug (0.00s)
got:
ca-cest-lete
want:
ca-c-est-l-ete
```

Sans commentaire `// Output:`, l'exemple est **compilé** mais pas exécuté : utile pour un
exemple qui dépend du réseau ou de l'heure, et qui doit au moins rester valide.

Trois exemples : un vérifié, un faux exprès, et un sans `// Output:`, compilé mais absent de la liste `RUN`.

#### Programme complet

```go
// Fichier : wrap.go
// Package wrap entoure du texte.
package wrap

// Quote entoure s de guillemets français.
func Quote(s string) string { return "« " + s + " »" }
```

```go
// Fichier : example_test.go
package wrap_test

import (
	"fmt"
	"time"

	"exemple"
)

func ExampleQuote() {
	fmt.Println(wrap.Quote("Go"))
	// Output: « Go »
}

func ExampleQuote_wrong() {
	fmt.Println(wrap.Quote("Go"))
	fmt.Println(wrap.Quote(""))
	// Output:
	// « Go »
	// «»
}

func ExampleQuote_now() { // dépend de l'heure : compilé, jamais exécuté
	fmt.Println(wrap.Quote(time.Now().Format(time.Kitchen)))
}
```

Sortie :

```
$ go test -v .
=== RUN   ExampleQuote
--- PASS: ExampleQuote (0.00s)
=== RUN   ExampleQuote_wrong
--- FAIL: ExampleQuote_wrong (0.00s)
got:
« Go »
«  »
want:
« Go »
«»
FAIL
FAIL	exemple	0.007s
FAIL
```

### Le nom décide où l'exemple apparaît

| Nom de la fonction | Rattaché à |
|---|---|
| `Example()` | le paquet lui-même |
| `ExampleSlug()` | la fonction `Slug` |
| `ExampleQueue()` | le type `Queue` |
| `ExampleQueue_Push()` | la méthode `Queue.Push` |
| `ExampleSlug_accents()` | `Slug`, avec le **suffixe** « accents » (suffixe en **minuscule**) |

Plusieurs exemples pour un même identifiant se distinguent par un suffixe en minuscules.
`go vet` signale un exemple qui se réfère à un identifiant inexistant
(`ExampleSlugg refers to unknown identifier: Slugg`) — une faute de frappe ne passe pas.

`go doc -ex` (vu plus bas) montre le rattachement ; `go vet` refuse un nom qui ne correspond à rien.

#### Programme complet

```go
// Fichier : stack.go
// Package stack fournit une pile de chaînes.
package stack

// Stack est une pile. Sa zéro-valeur est une pile vide utilisable.
type Stack struct{ items []string }

// Push empile s.
func (s *Stack) Push(v string) { s.items = append(s.items, v) }

// Len rend la hauteur de la pile.
func (s *Stack) Len() int { return len(s.items) }

// Of crée une pile à partir de vs.
func Of(vs ...string) *Stack { return &Stack{items: vs} }
```

```go
// Fichier : example_test.go
package stack_test

import (
	"fmt"

	"exemple"
)

func Example() { // le paquet
	s := stack.Of("a")
	s.Push("b")
	fmt.Println(s.Len())
	// Output: 2
}

func ExampleOf() { // la fonction Of
	fmt.Println(stack.Of("a", "b", "c").Len())
	// Output: 3
}

func ExampleOf_empty() { // Of, suffixe « empty »
	fmt.Println(stack.Of().Len())
	// Output: 0
}

func ExampleStack() { // le type Stack
	var s stack.Stack // zéro-valeur utilisable
	fmt.Println(s.Len())
	// Output: 0
}

func ExampleStack_Push() { // la méthode Stack.Push
	var s stack.Stack
	s.Push("a")
	fmt.Println(s.Len())
	// Output: 1
}
```

```
# Fichier : typo.txt
package stack_test

func ExampleOff()        {} // faute de frappe
func ExampleStack_Pop()  {} // méthode inexistante
func ExampleOf_Empty()   {} // suffixe en majuscule
```

Sortie :

```
$ go test -v . | grep RUN
=== RUN   Example
=== RUN   ExampleOf
=== RUN   ExampleOf_empty
=== RUN   ExampleStack
=== RUN   ExampleStack_Push
$ go doc -ex . | grep Example
    func ExampleOf()
    func ExampleOf_empty()
    func ExampleStack()
    func Example()
$ go doc -ex Stack.Push
package stack // import "exemple"

func (s *Stack) Push(v string)
    Push empile s.

    func ExampleStack_Push()
$ cp typo.txt typo_test.go; go vet . 2>&1 | grep refers
typo_test.go:3:1: ExampleOff refers to unknown identifier: Off
typo_test.go:4:1: ExampleStack_Pop refers to unknown field or method: Stack.Pop
typo_test.go:5:1: ExampleOf_Empty refers to unknown field or method: Of.Empty
```

### Sortie non ordonnée

Quand l'ordre de la sortie n'est pas déterministe (itération sur une map), on écrit :

```go
// Unordered output:
// b 2
// a 1
```

`go test` compare alors les lignes **indépendamment de leur ordre**. Mais un exemple de
documentation devrait plutôt montrer la bonne pratique : trier avant d'afficher.

#### Programme complet

```go
// Fichier : colors.go
// Package colors associe des couleurs à leur code.
package colors

// Codes rend les couleurs connues.
func Codes() map[string]string {
	return map[string]string{"rouge": "#f00", "vert": "#0f0", "bleu": "#00f"}
}
```

```go
// Fichier : example_test.go
package colors_test

import (
	"fmt"
	"maps"
	"slices"

	"exemple"
)

func ExampleCodes_unordered() { // correct, mais le lecteur recopiera un ordre instable
	for name, code := range colors.Codes() {
		fmt.Println(name, code)
	}
	// Unordered output:
	// bleu #00f
	// rouge #f00
	// vert #0f0
}

func ExampleCodes() { // préférable : l'ordre est imposé
	codes := colors.Codes()
	for _, name := range slices.Sorted(maps.Keys(codes)) {
		fmt.Println(name, codes[name])
	}
	// Output:
	// bleu #00f
	// rouge #f00
	// vert #0f0
}
```

Sortie :

```
$ go test -v .
=== RUN   ExampleCodes_unordered
--- PASS: ExampleCodes_unordered (0.00s)
=== RUN   ExampleCodes
--- PASS: ExampleCodes (0.00s)
PASS
ok  	exemple	(cached)
```

### Un exemple est écrit pour un **lecteur**

Un exemple est lu sur pkg.go.dev, dans l'éditeur, par `go doc` — par quelqu'un qui découvre le
paquet. Il doit donc :

- s'écrire dans un paquet **externe** (`package slug_test`) : le lecteur voit `slug.Slug(…)`,
  exactement ce qu'il écrira ;
- montrer **un** usage, typique, complet (avec la gestion d'erreur réelle, pas `_`) ;
- tenir en un écran ;
- avoir une sortie **parlante** (`fmt.Println(got)`, pas `fmt.Println(got == want)`).

Un **exemple complet** (*whole file example*) : un fichier `example_xxx_test.go` qui contient un
seul `Example`, plus des types ou fonctions auxiliaires. pkg.go.dev l'affiche alors comme un
programme entier, avec ses déclarations.

Un exemple complet : un seul `Example` dans le fichier, un type auxiliaire, aucun test. `go doc -ex` le
présente alors avec ses déclarations.

#### Programme complet

```go
// Fichier : load.go
// Package load lit des réglages ligne par ligne.
package load

import (
	"bufio"
	"fmt"
	"io"
	"strings"
)

// Each appelle f pour chaque ligne « clé=valeur » de r, et s'arrête à la première erreur.
func Each(r io.Reader, f func(key, value string) error) error {
	sc := bufio.NewScanner(r)
	for n := 1; sc.Scan(); n++ {
		k, v, ok := strings.Cut(sc.Text(), "=")
		if !ok {
			return fmt.Errorf("ligne %d : « = » attendu", n)
		}
		if err := f(k, v); err != nil {
			return fmt.Errorf("ligne %d : %w", n, err)
		}
	}
	return sc.Err()
}
```

```go
// Fichier : example_test.go
package load_test

import (
	"fmt"
	"log"
	"strings"

	"exemple"
)

// settings collecte les valeurs lues.
type settings struct{ host, port string }

func (s *settings) set(key, value string) error {
	switch key {
	case "host":
		s.host = value
	case "port":
		s.port = value
	default:
		return fmt.Errorf("clé inconnue : %s", key)
	}
	return nil
}

// Remplir une struct à partir d'un texte.
func Example() {
	var s settings
	if err := load.Each(strings.NewReader("host=api\nport=8080"), s.set); err != nil {
		log.Fatal(err)
	}
	fmt.Println(s.host, s.port)
	// Output: api 8080
}
```

Sortie :

```
$ go test .
ok  	exemple	(cached)
$ go doc -ex . Example
package main

import (
	"fmt"
	"log"
	"strings"

	"exemple"
)

// settings collecte les valeurs lues.
type settings struct{ host, port string }

func (s *settings) set(key, value string) error {
	switch key {
	case "host":
		s.host = value
	case "port":
		s.port = value
	default:
		return fmt.Errorf("clé inconnue : %s", key)
	}
	return nil
}

// Remplir une struct à partir d'un texte.
func main() {
	var s settings
	if err := load.Each(strings.NewReader("host=api\nport=8080"), s.set); err != nil {
		log.Fatal(err)
	}
	fmt.Println(s.host, s.port)
}

Output: api 8080
```

### Lire les exemples : `go doc -ex` (Go 1.27)

```bash
$ go doc -ex strings.Cut
func Cut(s, sep string) (before, after string, found bool)
    Cut slices s around the first instance of sep, …

    func ExampleCut()

$ go doc -ex strings.ExampleCut
package main
…                         ← l'exemple, présenté comme un programme complet
```

Le drapeau `-ex` liste les exemples d'un identifiant, et affiche le programme d'un exemple
nommé. La documentation devient disponible hors ligne, avec du code qui compile.

#### Programme complet

```go
// Le programme affiché par go doc -ex se recopie et s'exécute tel quel ;
// en voici un second, adapté à d'autres valeurs.
package main

import (
	"fmt"
	"strings"
)

func main() {
	show := func(s, prefix string) {
		after, found := strings.CutPrefix(s, prefix)
		fmt.Printf("CutPrefix(%q, %q) = %q, %v\n", s, prefix, after, found)
	}
	show("--verbose", "--")
	show("fichier.txt", "--")
}
```

Sortie :

```
$ go doc -ex strings.ExampleCutPrefix
package main

import (
	"fmt"
	"strings"
)

func main() {
	show := func(s, prefix string) {
		after, found := strings.CutPrefix(s, prefix)
		fmt.Printf("CutPrefix(%q, %q) = %q, %v\n", s, prefix, after, found)
	}
	show("Gopher", "Go")
	show("Gopher", "ph")
}

Output: 
CutPrefix("Gopher", "Go") = "pher", true
CutPrefix("Gopher", "ph") = "Gopher", false
$ go run .
CutPrefix("--verbose", "--") = "verbose", true
CutPrefix("fichier.txt", "--") = "fichier.txt", false
```

### Exemple ou test ?

| Un exemple… | Un test… |
|---|---|
| documente un usage typique | vérifie aussi les cas limites et les erreurs |
| est lu par un humain | est lu par la machine |
| compare une sortie texte | compare n'importe quoi, avec un message ciblé |
| un ou deux par identifiant important | autant que nécessaire |

Un exemple **complète** les tests ; il ne les remplace pas. Mais un paquet public sans aucun
exemple se prive de la meilleure documentation possible : celle qui est garantie à jour.

La même fonction : l'exemple montre l'usage courant, le test parcourt les limites.

#### Programme complet

```go
// Fichier : clamp.go
// Package clamp borne des valeurs.
package clamp

// Clamp ramène n dans [lo, hi]. Elle panique si lo > hi.
func Clamp(n, lo, hi int) int {
	if lo > hi {
		panic("clamp: bornes inversées")
	}
	return max(lo, min(n, hi))
}
```

```go
// Fichier : example_test.go
package clamp_test

import (
	"fmt"

	"exemple"
)

func ExampleClamp() {
	fmt.Println(clamp.Clamp(120, 0, 100))
	// Output: 100
}
```

```go
// Fichier : clamp_test.go
package clamp_test

import (
	"testing"

	"exemple"
)

func TestClamp(t *testing.T) {
	for _, tt := range []struct{ n, lo, hi, want int }{
		{5, 0, 10, 5}, {-1, 0, 10, 0}, {11, 0, 10, 10},
		{0, 0, 10, 0}, {10, 0, 10, 10}, {7, 3, 3, 3},
	} {
		if got := clamp.Clamp(tt.n, tt.lo, tt.hi); got != tt.want {
			t.Errorf("Clamp(%d, %d, %d) = %d, attendu %d", tt.n, tt.lo, tt.hi, got, tt.want)
		}
	}
}

func TestClampPanics(t *testing.T) {
	defer func() {
		if recover() == nil {
			t.Error("bornes inversées : panique attendue")
		}
	}()
	clamp.Clamp(1, 10, 0)
}
```

Sortie :

```
$ go test -v .
=== RUN   TestClamp
--- PASS: TestClamp (0.00s)
=== RUN   TestClampPanics
--- PASS: TestClampPanics (0.00s)
=== RUN   ExampleClamp
--- PASS: ExampleClamp (0.00s)
PASS
ok  	exemple	(cached)
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : queue/queue.go
// Package queue fournit une file FIFO de capacité fixe.
package queue

import "errors"

// ErrFull est retournée par Push quand la file est pleine.
var ErrFull = errors.New("file pleine")

// Queue est une file FIFO de capacité fixe. Sa zéro-valeur n'est pas utilisable :
// créer une Queue avec New.
type Queue[T any] struct {
	buf     []T
	head, n int
}

// New crée une file pouvant contenir capacity éléments.
func New[T any](capacity int) *Queue[T] {
	return &Queue[T]{buf: make([]T, capacity)}
}

// Push ajoute v en fin de file, ou rend ErrFull.
func (q *Queue[T]) Push(v T) error {
	if q.n == len(q.buf) {
		return ErrFull
	}
	q.buf[(q.head+q.n)%len(q.buf)] = v
	q.n++
	return nil
}

// Pop retire et rend l'élément de tête ; ok vaut false si la file est vide.
func (q *Queue[T]) Pop() (v T, ok bool) {
	if q.n == 0 {
		return v, false
	}
	v = q.buf[q.head]
	var zero T
	q.buf[q.head] = zero
	q.head = (q.head + 1) % len(q.buf)
	q.n--
	return v, true
}

// Len rend le nombre d'éléments présents.
func (q *Queue[T]) Len() int { return q.n }
```

```go
// Fichier : queue/example_test.go
package queue_test

import (
	"errors"
	"fmt"

	"exemple/queue"
)

// Une file de capacité 2 : le troisième Push échoue.
func Example() {
	q := queue.New[string](2)
	for _, job := range []string{"compiler", "tester", "publier"} {
		if err := q.Push(job); err != nil {
			fmt.Printf("%s refusé : %v\n", job, err)
		}
	}
	for q.Len() > 0 {
		job, _ := q.Pop()
		fmt.Println("traité :", job)
	}
	// Output:
	// publier refusé : file pleine
	// traité : compiler
	// traité : tester
}

func ExampleQueue_Push() {
	q := queue.New[int](1)
	fmt.Println(q.Push(1))
	err := q.Push(2)
	fmt.Println(errors.Is(err, queue.ErrFull))
	// Output:
	// <nil>
	// true
}

func ExampleQueue_Pop() {
	q := queue.New[int](3)
	q.Push(42)
	v, ok := q.Pop()
	fmt.Println(v, ok)
	v, ok = q.Pop() // file vide : zéro-valeur et false
	fmt.Println(v, ok)
	// Output:
	// 42 true
	// 0 false
}
```

Sortie de `go test -v -run Example ./queue` :

```
=== RUN   Example
--- PASS: Example (0.00s)
=== RUN   ExampleQueue_Push
--- PASS: ExampleQueue_Push (0.00s)
=== RUN   ExampleQueue_Pop
--- PASS: ExampleQueue_Pop (0.00s)
PASS
ok  	exemple/queue	0.003s
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `example_test.go` | Nom conventionnel du fichier d'exemples d'un paquet. |
| `package queue_test` | Le lecteur voit `queue.New`, `queue.ErrFull` : le code qu'il copiera. |
| `Example()` | Rattaché au paquet : c'est la vitrine en tête de la documentation. |
| `ExampleQueue_Push` | Rattaché à la méthode `Push` du type `Queue` (le nom ignore le paramètre de type). |
| Le commentaire au-dessus de `Example` | Affiché comme introduction de l'exemple sur pkg.go.dev. |
| `// Output:` sur plusieurs lignes | Une ligne de commentaire par ligne de sortie. |
| `fmt.Println(q.Push(1))` → `<nil>` | Un exemple peut montrer ce qu'on voit réellement, y compris `<nil>`. |
| Le cas de la file vide | La documentation de `Pop` dit ce qui se passe ; l'exemple le **montre**, et le garantit. |

## Erreurs fréquentes

1. **Oublier `// Output:`** : l'exemple compile mais n'est jamais vérifié.
2. **Un `// Output:` qui n'est pas le dernier commentaire** de la fonction, ou qui ne commence pas
   le bloc de commentaires : il n'est pas reconnu. (La casse, elle, est indifférente.)
3. **Une sortie non déterministe** (map, heure) avec `// Output:` : exemple instable.
4. **Un suffixe en majuscule** (`ExampleSlug_Accents`) : interprété comme une méthode `Accents`
   de `Slug` — `go vet` le signale.
5. **Des exemples dans le paquet interne** : le lecteur voit des appels sans préfixe.
6. **Des exemples qui ignorent les erreurs** avec `_` : le lecteur copiera ce style.
7. **Des exemples qui servent de tests de cas limites** : illisibles en documentation.

Les deux exemples affichent un résultat faux. Le premier n'est jamais exécuté, et rien ne le signale. Le second
ne le serait pas non plus, mais l'analyseur `tests` de `go vet`, que `go test` lance aussi, refuse le commentaire
mal placé ; `-vet=off` montre ce qui arriverait sans lui.

#### Programme complet

```go
// Fichier : sum.go
package sum

func Sum(a, b int) int { return a - b } // faux exprès
```

```go
// Fichier : example_test.go
package sum_test

import (
	"fmt"

	"exemple"
)

func ExampleSum() { // 1. pas de commentaire Output
	fmt.Println(sum.Sum(2, 3)) // devrait afficher 5
}

func ExampleSum_comment() { // 2. Output n'est pas le dernier commentaire
	fmt.Println(sum.Sum(2, 3))
	// Output: 5

	// Merci d'avoir lu.
}
```

Sortie :

```
$ go test -v .
# exemple_test
# [exemple_test]
./example_test.go:15:2: output comment block must be the last comment block
FAIL	exemple [build failed]
FAIL
$ go test -vet=off -v .
testing: warning: no tests to run
PASS
ok  	exemple	(cached) [no tests to run]
```

## Bonnes pratiques Go

- Un `Example()` pour chaque paquet public, et un exemple pour chaque identifiant central.
- `package xxx_test`, fichier `example_test.go`.
- Toujours `// Output:` quand la sortie est déterministe.
- Un usage typique et complet par exemple, lisible en un écran.
- Consulter les exemples de la stdlib avec `go doc -ex` avant de chercher ailleurs.

#### Programme complet

```go
// Fichier : slugify.go
// Package slugify transforme des titres en identifiants.
package slugify

import (
	"errors"
	"strings"
)

// ErrEmpty est rendue quand il ne reste rien du titre.
var ErrEmpty = errors.New("titre vide")

// Make met title en minuscules, mots séparés par des tirets.
func Make(title string) (string, error) {
	s := strings.Join(strings.Fields(strings.ToLower(title)), "-")
	if s == "" {
		return "", ErrEmpty
	}
	return s, nil
}
```

```go
// Fichier : example_test.go
package slugify_test

import (
	"errors"
	"fmt"

	"exemple"
)

// L'usage courant, erreur traitée.
func Example() {
	s, err := slugify.Make("Bonjour le Monde")
	if err != nil {
		fmt.Println("titre refusé :", err)
		return
	}
	fmt.Println("/articles/" + s)
	// Output: /articles/bonjour-le-monde
}

// Reconnaître un titre vide.
func ExampleMake_empty() {
	_, err := slugify.Make("   ")
	fmt.Println(errors.Is(err, slugify.ErrEmpty))
	// Output: true
}
```

Sortie :

```
$ go test -v .
=== RUN   Example
--- PASS: Example (0.00s)
=== RUN   ExampleMake_empty
--- PASS: ExampleMake_empty (0.00s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- `func ExampleXxx()` + `// Output:` = documentation **vérifiée** par `go test`.
- Sans `// Output:`, l'exemple est seulement compilé.
- Le nom rattache l'exemple : `Example`, `ExampleF`, `ExampleT`, `ExampleT_M`, suffixe `_minuscule`.
- `// Unordered output:` pour une sortie sans ordre (mais mieux vaut trier).
- `go doc -ex` liste et affiche les exemples (Go 1.27).
- Un exemple complète les tests, il ne les remplace pas.

---

➡️ [Exercices](exercices.md)
