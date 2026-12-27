# Leçon 11 — Types fonction et closures

## Objectifs

1. Traiter les fonctions comme des **valeurs** : les stocker, les passer, les retourner.
2. Déclarer des **types fonction** nommés et comprendre ce qu'ils apportent.
3. Maîtriser les **closures** : ce qu'elles capturent, où vit la variable capturée.
4. Reconnaître les patrons qui en découlent — fonctions d'ordre supérieur, décorateurs,
   options fonctionnelles.

## Explication

### Une fonction est une valeur comme une autre

```go
func add(a, b int) int { return a + b }

var op func(int, int) int   // zéro-valeur : nil
op = add
fmt.Println(op(2, 3))       // 5
fmt.Printf("%T\n", op)      // func(int, int) int
```

Le **type** d'une fonction est sa signature : paramètres et résultats, sans les noms.
`func(int, int) int` est un type à part entière. On peut donc en faire :

- une variable, comme ci-dessus ;
- un **paramètre** : `func Apply(nums []int, f func(int) int) []int` ;
- un **résultat** : `func Multiplier(n int) func(int) int` ;
- un **champ de struct** : `type Handler struct{ OnError func(error) }` — les structs sont au
  programme du niveau 2, mais l'usage se comprend dès maintenant ;
- un élément de slice ou une valeur de map : `map[string]func() error` — le remplaçant
  idiomatique du `switch` géant sur des noms de commandes.

Appeler une variable de fonction valant `nil` **panique**. Quand une fonction peut
légitimement être absente (un rappel optionnel), il faut tester :

```go
if h.OnError != nil {
	h.OnError(err)
}
```

#### Programme complet

```go
package main

import "fmt"

func add(a, b int) int { return a + b }
func mul(a, b int) int { return a * b }

// Un paramètre de type fonction
func apply(nums []int, f func(int) int) []int {
	out := make([]int, 0, len(nums))
	for _, n := range nums {
		out = append(out, f(n))
	}
	return out
}

// Un résultat de type fonction
func multiplier(n int) func(int) int {
	return func(x int) int { return n * x }
}

// Un rappel facultatif : tester nil avant d'appeler
func process(items []string, onItem func(string)) int {
	for _, it := range items {
		if onItem != nil {
			onItem(it)
		}
	}
	return len(items)
}

func main() {
	var op func(int, int) int
	fmt.Println(op == nil)
	op = add
	fmt.Println(op(2, 3))
	op = mul
	fmt.Println(op(2, 3))
	fmt.Printf("%T\n", op)

	fmt.Println(apply([]int{1, 2, 3}, multiplier(10)))

	ops := map[string]func(int, int) int{"+": add, "*": mul} // valeurs d'une map
	fmt.Println(ops["+"](4, 5), ops["*"](4, 5))

	fmt.Println(process([]string{"a", "b"}, nil))
	process([]string{"a", "b"}, func(s string) { fmt.Println("reçu", s) })

	// Une fonction ne se compare qu'à nil.
	// fmt.Println(op == add) // ERREUR : invalid operation: op == add (func can only be compared to nil)
}
```

Sortie :

```
true
5
6
func(int, int) int
[10 20 30]
9 20
2
reçu a
reçu b
```

### Fonctions anonymes

```go
// Déclarée puis appelée
f := func(a, b int) int { return a * b }
fmt.Println(f(3, 4))

// Appelée immédiatement
func() { fmt.Println("hop") }()

// Passée directement en argument
slices.SortFunc(people, func(a, b Person) int {
	return cmp.Compare(a.Age, b.Age)
})
```

Une fonction anonyme n'a pas de nom mais possède un type. C'est la forme la plus courante :
la bibliothèque standard en attend partout (`sort`, `slices`, `strings.TrimFunc`,
`http.HandlerFunc`, `filepath.WalkDir`…).

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"slices"
	"strings"
	"unicode"
)

func main() {
	f := func(a, b int) int { return a * b }
	fmt.Println(f(3, 4))

	// Appelée sur place : utile pour calculer une valeur avec des variables qui ne débordent pas
	kind := func(n int) string {
		if n%2 == 0 {
			return "pair"
		}
		return "impair"
	}(7)
	fmt.Println(kind)

	// Passées en argument à la bibliothèque standard
	words := []string{"rouge", "bleu", "or", "vert"}
	slices.SortFunc(words, func(a, b string) int {
		// d'abord la longueur ; à égalité, l'ordre alphabétique
		return cmp.Or(cmp.Compare(len(a), len(b)), cmp.Compare(a, b))
	})
	fmt.Println(words)

	i := slices.IndexFunc(words, func(s string) bool { return strings.Contains(s, "g") })
	fmt.Println(words[i])

	fmt.Println(strings.TrimFunc("123abc456", func(r rune) bool { return unicode.IsDigit(r) }))
	fmt.Println(strings.TrimFunc("123abc456", unicode.IsDigit)) // la fonction existe déjà : la passer telle quelle

	// Récursive : la variable doit être déclarée avant.
	var fact func(int) int
	fact = func(n int) int {
		if n <= 1 {
			return 1
		}
		return n * fact(n-1)
	}
	fmt.Println(fact(5))
}
```

Sortie :

```
12
impair
[or bleu vert rouge]
rouge
abc
abc
120
```

### Types fonction nommés

```go
type Validator func(string) error
type Middleware func(http.Handler) http.Handler
type Comparator[T any] func(a, b T) int
```

Déclarer un type pour une signature apporte trois choses :

1. **La lisibilité.** `func Chain(ms ...Middleware) Middleware` se lit ; la version dépliée
   ne se lit pas.
2. **La documentation.** Le type porte un nom et un commentaire, `go doc` l'affiche.
3. **Des méthodes.** Un type fonction peut avoir des méthodes — mécanisme au cœur de
   `net/http` :

```go
type HandlerFunc func(ResponseWriter, *Request)

func (f HandlerFunc) ServeHTTP(w ResponseWriter, r *Request) { f(w, r) }
```

Cette astuce permet à une simple fonction de satisfaire une interface. On la retrouvera au
niveau 2 (interfaces) et au niveau 7 (HTTP) ; c'est l'un des idiomes les plus élégants de Go.

Attention : un type fonction nommé et sa signature sous-jacente restent **assignables** l'un
à l'autre. `var v Validator = maFonction` fonctionne si la signature correspond — pas besoin
de conversion.

La syntaxe `func (v Validator) …` déclare une **méthode** : le niveau 2 lui consacre une leçon. Ici,
il suffit de voir qu'un type fonction peut en porter.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"strings"
)

// Validator vérifie une chaîne. Il retourne nil si elle est acceptée.
type Validator func(string) error

// Check est une méthode : v est la fonction elle-même.
func (v Validator) Check(s string) string {
	if err := v(s); err != nil {
		return fmt.Sprintf("%q refusé : %v", s, err)
	}
	return fmt.Sprintf("%q accepté", s)
}

func notBlank(s string) error {
	if strings.TrimSpace(s) == "" {
		return errors.New("vide")
	}
	return nil
}

func firstError(s string, vs ...Validator) error {
	for _, v := range vs {
		if err := v(s); err != nil {
			return err
		}
	}
	return nil
}

func main() {
	var v Validator = notBlank // même signature : aucune conversion
	fmt.Println(v.Check("go"))
	fmt.Println(v.Check("  "))
	fmt.Println(Validator(notBlank).Check("x")) // conversion explicite, pour appeler la méthode

	noDigit := func(s string) error {
		if strings.ContainsAny(s, "0123456789") {
			return errors.New("contient un chiffre")
		}
		return nil
	}
	fmt.Println(firstError("abc1", notBlank, noDigit)) // fonctions ordinaires acceptées
	fmt.Printf("%T %T\n", v, notBlank)
}
```

Sortie :

```
"go" accepté
"  " refusé : vide
"x" accepté
contient un chiffre
main.Validator func(string) error
```

### Closures : capture par référence

Une fonction anonyme **capture les variables de son environnement**, par référence et non
par copie.

```go
func counter() func() int {
	count := 0                  // survit au retour de counter !
	return func() int {
		count++                 // capture count par RÉFÉRENCE
		return count
	}
}

c := counter()
fmt.Println(c(), c(), c())      // 1 2 3
c2 := counter()
fmt.Println(c2())               // 1 — chaque closure a son propre count
```

`count` est déclaré dans `counter` mais référencé après son retour. Le compilateur détecte
qu'il **s'échappe** de la fonction et l'alloue sur le **tas** au lieu de la pile
(*escape analysis*, niveau 11). C'est automatique et sûr — contrairement au C, où retourner
un pointeur vers une variable locale est un bug grave.

Deux conséquences à retenir :

- **La capture est par référence.** Si la variable change après la création de la closure,
  la closure voit la nouvelle valeur.
- **Une closure peut allouer.** Si elle s'échappe — retournée, stockée —, elle et ses
  variables capturées vont sur le tas. Appelée sur place, elle n'alloue généralement rien. Ce
  n'est pas une raison de s'en priver, mais dans une boucle très chaude, cela se mesure
  (niveau 11).

Le piège classique de la variable de boucle a été corrigé en Go 1.22 (leçon 5), mais il
reste entier pour une variable déclarée **hors** de la boucle :

```go
var fns []func()
x := 0
for i := range 3 {
	x = i
	fns = append(fns, func() { fmt.Print(x) })  // capture LA MÊME variable x
}
for _, f := range fns { f() }                   // affiche 222, pas 012
```

#### Programme complet

```go
package main

import "fmt"

func counter() func() int {
	count := 0
	return func() int {
		count++
		return count
	}
}

// Deux closures créées ensemble partagent la même variable.
func account() (deposit func(int), balance func() int) {
	total := 0
	return func(n int) { total += n }, func() int { return total }
}

func main() {
	c1, c2 := counter(), counter()
	fmt.Println(c1(), c1(), c1())
	fmt.Println(c2()) // son propre count

	deposit, balance := account()
	deposit(50)
	deposit(20)
	fmt.Println(balance())

	// Capture de la variable, pas de sa valeur
	name := "Ada"
	greet := func() string { return "bonjour " + name }
	name = "Alan"
	fmt.Println(greet())

	// Une variable extérieure à la boucle : partagée
	var fns []func() int
	x := 0
	for i := range 3 {
		x = i
		fns = append(fns, func() int { return x })
	}
	for _, f := range fns {
		fmt.Print(f(), " ")
	}
	fmt.Println()

	// La variable de boucle, ou une copie locale : une par tour
	fns = nil
	for i := range 3 {
		square := i * i
		fns = append(fns, func() int { return square + i })
	}
	for _, f := range fns {
		fmt.Print(f(), " ")
	}
	fmt.Println()
}
```

Sortie :

```
1 2 3
1
70
bonjour Alan
2 2 2 
0 2 6
```

### Trois patrons qui en découlent

**1. Fonction d'ordre supérieur** — une fonction qui en prend ou en retourne une autre.

```go
func Filter(nums []int, keep func(int) bool) []int
func Map(nums []int, f func(int) int) []int
```

Go n'a pas de `map`/`filter`/`reduce` intégrés sur les slices — c'est un choix assumé de
minimalisme. Depuis Go 1.23, le paquet `slices` et les itérateurs en fournissent une partie
(niveau 3).

**2. Fonction paramétrée** — une closure qui capture une configuration.

```go
func minLength(n int) Validator {
	return func(s string) error {
		if len([]rune(s)) < n {
			return fmt.Errorf("longueur < %d", n)
		}
		return nil
	}
}
```

**3. Décorateur** — une fonction qui en enveloppe une autre pour ajouter un comportement.

```go
func WithLogging(next func(string) error) func(string) error {
	return func(s string) error {
		fmt.Println("appel avec", s)
		err := next(s)
		fmt.Println("résultat :", err)
		return err
	}
}
```

C'est exactement la structure des **middlewares HTTP** du niveau 7. Reconnaître le patron
ici fait gagner beaucoup de temps plus tard.

#### Programme complet

```go
package main

import (
	"fmt"
	"unicode/utf8"
)

// 1. Ordre supérieur
func Filter(nums []int, keep func(int) bool) []int {
	var out []int
	for _, n := range nums {
		if keep(n) {
			out = append(out, n)
		}
	}
	return out
}

func Map(nums []int, f func(int) int) []int {
	out := make([]int, len(nums))
	for i, n := range nums {
		out[i] = f(n)
	}
	return out
}

// 2. Fonction paramétrée : n est capturé
func minLength(n int) func(string) error {
	return func(s string) error {
		if utf8.RuneCountInString(s) < n {
			return fmt.Errorf("moins de %d caractères", n)
		}
		return nil
	}
}

func greaterThan(limit int) func(int) bool {
	return func(n int) bool { return n > limit }
}

// 3. Décorateur : même signature à l'entrée et à la sortie
func WithLogging(name string, next func(string) error) func(string) error {
	return func(s string) error {
		err := next(s)
		fmt.Printf("%s(%q) → %v\n", name, s, err)
		return err
	}
}

func WithCount(calls map[string]int, name string, next func(string) error) func(string) error {
	return func(s string) error {
		calls[name]++
		return next(s)
	}
}

func main() {
	nums := []int{1, 5, 8, 12}
	big := Filter(nums, greaterThan(4))
	fmt.Println(big, Map(big, func(n int) int { return n * n }), nums)

	calls := map[string]int{}
	check := WithLogging("minLength", WithCount(calls, "minLength", minLength(3))) // empilés
	for _, s := range []string{"été", "go"} {
		_ = check(s) // le résultat est déjà affiché par le décorateur
	}
	fmt.Println(calls)
}
```

Sortie :

```
[5 8 12] [25 64 144] [1 5 8 12]
minLength("été") → <nil>
minLength("go") → moins de 3 caractères
map[minLength:2]
```

### Aperçu : les options fonctionnelles

Go n'a pas d'arguments par défaut (leçon 9). L'idiome qui les remplace repose entièrement
sur les types fonction :

```go
type Option func(*Server)

func WithPort(p int) Option    { return func(s *Server) { s.port = p } }
func WithTimeout(d int) Option { return func(s *Server) { s.timeout = d } }

func NewServer(opts ...Option) *Server {
	s := &Server{port: 8080, timeout: 30} // valeurs par défaut
	for _, opt := range opts {
		opt(s)
	}
	return s
}

srv := NewServer(WithPort(9000))
```

Ce patron est partout dans l'écosystème Go (gRPC, OpenTelemetry, la plupart des clients de
bases de données). Il sera repris en détail au niveau 3, une fois les structs et les
pointeurs acquis. Il est présenté ici pour montrer **à quoi servent** les types fonction.

Le programme complète l'extrait avec une struct `Server` minimale. `&Server{…}` et `*Server`
(l'adresse d'une struct) sont expliqués au niveau 2.

#### Programme complet

```go
package main

import "fmt"

type Server struct {
	host    string
	port    int
	timeout int // en secondes
}

// Option modifie un Server en construction.
type Option func(*Server)

func WithPort(p int) Option    { return func(s *Server) { s.port = p } }
func WithTimeout(d int) Option { return func(s *Server) { s.timeout = d } }

func NewServer(host string, opts ...Option) *Server {
	s := &Server{host: host, port: 8080, timeout: 30}
	for _, opt := range opts {
		opt(s)
	}
	return s
}

func main() {
	fmt.Printf("%+v\n", *NewServer("a.local"))
	fmt.Printf("%+v\n", *NewServer("b.local", WithPort(9000)))
	fmt.Printf("%+v\n", *NewServer("c.local", WithTimeout(5), WithPort(1), WithPort(2))) // la dernière gagne

	// Les options sont des valeurs : on peut les choisir à l'exécution.
	var opts []Option
	if debug := true; debug {
		opts = append(opts, WithTimeout(3600))
	}
	fmt.Printf("%+v\n", *NewServer("d.local", opts...))
}
```

Sortie :

```
{host:a.local port:8080 timeout:30}
{host:b.local port:9000 timeout:30}
{host:c.local port:2 timeout:5}
{host:d.local port:8080 timeout:3600}
```

## Exemple

```go
package main

import (
	"fmt"
	"strings"
)

// Transform décrit une transformation de chaîne.
// Le type nommé rend les signatures suivantes lisibles.
type Transform func(string) string

// Compose retourne une Transform appliquant ts dans l'ordre.
// Le slice est copié à la construction : modifier ts après coup ne change pas
// le comportement de la transformation déjà construite.
func Compose(ts ...Transform) Transform {
	fns := make([]Transform, len(ts))
	copy(fns, ts)
	return func(s string) string {
		for _, t := range fns {
			s = t(s)
		}
		return s
	}
}

// replaceAll est une fonction PARAMÉTRÉE : elle capture old et new.
func replaceAll(old, new string) Transform {
	return func(s string) string { return strings.ReplaceAll(s, old, new) }
}

// withTrace est un DÉCORATEUR : il enveloppe une Transform.
func withTrace(name string, next Transform) Transform {
	return func(s string) string {
		out := next(s)
		fmt.Printf("  %-12s %q → %q\n", name, s, out)
		return out
	}
}

// Apply est une fonction d'ORDRE SUPÉRIEUR.
func Apply(items []string, t Transform) []string {
	out := make([]string, len(items)) // l'entrée n'est jamais modifiée
	for i, s := range items {
		out[i] = t(s)
	}
	return out
}

func main() {
	slug := Compose(
		withTrace("trim", strings.TrimSpace),
		withTrace("lower", strings.ToLower),
		withTrace("dashes", replaceAll(" ", "-")),
	)

	fmt.Println("résultat :", slug("  Bonjour Le Monde  "))

	// Une map de fonctions remplace un switch sur des noms de commandes.
	commands := map[string]Transform{
		"upper": strings.ToUpper,
		"reverse": func(s string) string {
			r := []rune(s)
			for i, j := 0, len(r)-1; i < j; i, j = i+1, j-1 {
				r[i], r[j] = r[j], r[i]
			}
			return string(r)
		},
	}
	if cmd, ok := commands["upper"]; ok {
		fmt.Println(Apply([]string{"go", "rust"}, cmd))
	}

	// Closure : chaque compteur a son propre état
	next := counter()
	fmt.Println(next(), next(), next())
}

func counter() func() int {
	n := 0
	return func() int { n++; return n }
}
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `type Transform func(string) string` | Sans ce type, `Compose(ts ...func(string) string) func(string) string` serait illisible. |
| `strings.TrimSpace` passée directement | Une fonction de la stdlib satisfait `Transform` sans conversion : les types fonction nommés restent assignables depuis leur signature. |
| `copy(fns, ts)` | Sans cette copie, la closure capturerait le slice de l'appelant : le modifier changerait la transformation **à distance**. Aliasing (leçon 6) déguisé en question de conception. |
| `replaceAll(old, new)` | Fonction paramétrée : la configuration est capturée, pas repassée à chaque appel. |
| `withTrace` | Décorateur : même signature en entrée et en sortie, donc empilable indéfiniment. |
| `map[string]Transform` | Remplace un `switch` sur des noms : extensible sans toucher au code existant. |
| `Apply` alloue un nouveau slice | Contrat clair : l'entrée n'est jamais modifiée. |

## Erreurs fréquentes

1. **Appeler une variable de fonction `nil`** → panique. Tester les rappels optionnels.
2. **Croire que la closure capture une copie** : elle capture la **variable**.
3. **Capturer une variable déclarée hors de la boucle** : toutes les closures voient la même.
4. **Croire que le correctif de Go 1.22 règle tous les cas de capture** : il ne concerne que la variable de boucle.
5. **Capturer un slice ou une map sans le copier** quand la valeur retournée est censée être stable.
6. **Empiler des closures sans nécessité** : trois niveaux d'indirection pour remplacer un `if` rendent le code plus difficile à déboguer, pas plus élégant.
7. **Oublier qu'une closure qui s'échappe alloue** dans une boucle exécutée des millions de fois.
8. **Utiliser un type fonction là où une interface serait plus claire** : une fonction pour un comportement, une interface pour un objet à plusieurs comportements (niveau 2).

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
)

func contains(allowed []string) func(string) bool { // 5. garde le slice de l'appelant
	return func(s string) bool { return slices.Contains(allowed, s) }
}

func containsSafe(allowed []string) func(string) bool {
	allowed = slices.Clone(allowed) // la closure capture une copie, à elle seule
	return func(s string) bool { return slices.Contains(allowed, s) }
}

func main() {
	roles := []string{"admin", "dev"}
	shared, safe := contains(roles), containsSafe(roles)
	roles[0] = "invité"
	fmt.Println(shared("admin"), safe("admin"))

	// 1. Appeler une fonction nil panique ; recover (niveau 2) sert ici à le montrer.
	defer func() { fmt.Println("panique :", recover()) }()
	hooks := map[string]func(){}
	hooks["absent"]() // une clé absente donne la zéro-valeur : nil
}
```

Sortie :

```
false true
panique : runtime error: invalid memory address or nil pointer dereference
```

## Bonnes pratiques Go

- Déclarer un **type nommé** dès qu'une signature apparaît deux fois ou dépasse trois paramètres.
- Documenter ce que la fonction reçue est censée faire, et si elle peut être `nil`.
- Copier les slices et maps capturés quand la closure est retournée à un tiers.
- Préférer une fonction nommée à une fonction anonyme de plus de dix lignes.
- Une `map[string]func(...)` plutôt qu'un `switch` de vingt cas sur des chaînes.
- Réserver le décorateur aux comportements transversaux (journalisation, mesure, réessai),
  pas à la logique métier.
- Ne pas reproduire `map`/`filter`/`reduce` partout : en Go, une boucle explicite est
  souvent plus lisible qu'un enchaînement de fonctions d'ordre supérieur.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"slices"
)

// Operation applique une opération à deux entiers. Elle ne vaut jamais nil dans une table.
type Operation func(a, b int) (int, error)

var errDivZero = errors.New("division par zéro")

func add(a, b int) (int, error) { return a + b, nil }

func div(a, b int) (int, error) {
	if b == 0 {
		return 0, errDivZero
	}
	return a / b, nil
}

// calc utilise une table plutôt qu'un long switch : ajouter une opération = ajouter une entrée.
func calc(table map[string]Operation, name string, a, b int) (int, error) {
	op, ok := table[name]
	if !ok {
		return 0, fmt.Errorf("opération inconnue : %q", name)
	}
	return op(a, b)
}

func main() {
	table := map[string]Operation{"add": add, "div": div}
	fmt.Println(calc(table, "add", 6, 3))
	fmt.Println(calc(table, "div", 6, 0))
	fmt.Println(calc(table, "pow", 6, 3))

	// Une boucle explicite reste souvent la forme la plus claire.
	total := 0
	for _, n := range slices.Repeat([]int{1, 2, 3}, 2) {
		if n%2 == 1 {
			total += n * n
		}
	}
	fmt.Println(total)
}
```

Sortie :

```
9 <nil>
0 division par zéro
0 opération inconnue : "pow"
20
```

## Ce que je dois retenir

- Une fonction est une **valeur** : variable, paramètre, résultat, champ, entrée de map.
- Le **type** d'une fonction est sa signature ; un type nommé le rend lisible et peut
  porter des **méthodes**.
- Une **closure capture les variables par référence** ; si elle survit à la fonction, elles s'échappent vers le tas.
- Chaque closure créée a son propre environnement — sauf si elle capture une variable
  partagée déclarée à l'extérieur.
- Appeler une fonction `nil` panique.
- Trois patrons en découlent : ordre supérieur, fonction paramétrée, décorateur — et les
  **options fonctionnelles**, qui remplacent les arguments par défaut absents de Go.

➡️ [Exercices](exercices.md)
