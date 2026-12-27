# Leçon 1 — Paramètres de type

> Les génériques sont arrivés en Go 1.18 (mars 2022), treize ans après le langage. Ce retard
> n'était pas un oubli : l'équipe Go a refusé plusieurs conceptions jugées trop coûteuses en
> complexité. Ce qu'on a obtenu est volontairement **modeste**. Cette leçon apprend à s'en
> servir, et tout autant à **ne pas** s'en servir.

## Objectifs

1. Écrire une fonction générique et un type générique.
2. Comprendre ce que fait l'**inférence de type**, et quand elle échoue.
3. Distinguer ce qu'apporte un générique de ce qu'apporte une interface.
4. Savoir refuser un générique qui n'apporte rien.

## Explication

### Le problème que les génériques résolvent

Au niveau 1, on a écrit des fonctions comme celle-ci :

```go
func ContainsInt(xs []int, v int) bool {
	for _, x := range xs {
		if x == v {
			return true
		}
	}
	return false
}
```

Puis la même pour `string`. Puis pour `float64`. Le corps est **identique**, seul le type
change. Trois solutions existaient avant 1.18, toutes mauvaises :

| Solution | Défaut |
|---|---|
| Copier-coller par type | duplication, corrections à faire N fois |
| `func Contains(xs []any, v any) bool` | un `[]int` n'est **pas** un `[]any` (il faut le recopier), et on perd tout contrôle de type |
| Générer le code (`go generate`) | un outil de plus, du code illisible à relire |

Les trois contournements côte à côte. La version `any` cumule deux défauts : il faut recopier le
slice, et une erreur de type (`"2"` au lieu de `2`) passe la compilation pour rendre un `false`
trompeur.

#### Programme complet

```go
package main

import "fmt"

// Solution 1 : une copie par type.
func ContainsInt(xs []int, v int) bool {
	for _, x := range xs {
		if x == v {
			return true
		}
	}
	return false
}

func ContainsString(xs []string, v string) bool {
	for _, x := range xs {
		if x == v {
			return true
		}
	}
	return false
}

// Solution 2 : tout passer par any.
func ContainsAny(xs []any, v any) bool {
	for _, x := range xs {
		if x == v {
			return true
		}
	}
	return false
}

func main() {
	ns := []int{1, 2, 3}
	fmt.Println(ContainsInt(ns, 2), ContainsString([]string{"a", "b"}, "c"))

	// ContainsAny(ns, 2) // ERREUR : cannot use ns (variable of type []int) as []any value in argument to ContainsAny
	boxed := make([]any, len(ns)) // il faut recopier, élément par élément
	for i, n := range ns {
		boxed[i] = n
	}
	fmt.Println(ContainsAny(boxed, 2))
	fmt.Println(ContainsAny(boxed, "2")) // erreur de type NON détectée : false
}
```

Sortie :

```
true false
true
false
```

### Un paramètre de type

```go
func Contains[T comparable](xs []T, v T) bool {
	for _, x := range xs {
		if x == v {
			return true
		}
	}
	return false
}
```

Entre crochets, **avant** les paramètres ordinaires : la **liste des paramètres de type**.

- `T` est un **paramètre de type** : un nom qui désigne un type, à fixer plus tard.
- `comparable` est sa **contrainte** : l'ensemble des types autorisés pour `T`. Ici, ceux qui
  acceptent `==`. Sans elle, `x == v` ne compilerait pas : le compilateur doit pouvoir
  vérifier le corps de la fonction **une seule fois**, pour tous les `T` possibles.

C'est la différence de fond avec les *templates* C++ : en Go, le corps est vérifié contre la
contrainte, pas contre chaque type réel. Une fonction générique qui compile fonctionne pour
**tous** les types qui satisfont la contrainte.

Le corps est vérifié **avant** tout appel : les deux lignes en commentaire sont refusées même si
personne n'appelle jamais la fonction, parce qu'elles ne sont pas valables pour tous les `T`
permis par la contrainte.

#### Programme complet

```go
package main

import "fmt"

// Contains accepte tout T comparable avec ==.
func Contains[T comparable](xs []T, v T) bool {
	for _, x := range xs {
		if x == v {
			return true
		}
	}
	return false
}

// First n'exige rien de T : any suffit.
func First[T any](xs []T) T {
	// _ = xs[0] == xs[1] // ERREUR : invalid operation: xs[0] == xs[1] (incomparable types in type set)
	// _ = xs[0] + xs[1] // ERREUR : operator + not defined on xs[0] (variable of type T constrained by any)
	return xs[0]
}

type point struct{ x, y int }

func main() {
	fmt.Println(Contains([]int{1, 2, 3}, 2))
	fmt.Println(Contains([]string{"a", "b"}, "c"))
	fmt.Println(Contains([]point{{1, 2}, {3, 4}}, point{3, 4})) // un type à nous

	// Un slice n'a pas de == : il ne satisfait pas la contrainte.
	// Contains([][]int{{1}}, []int{1}) // ERREUR : []int does not satisfy comparable

	fmt.Println(First([][]int{{1}, {2}})) // any accepte aussi les slices
}
```

Sortie :

```
true
false
true
[1]
```

### Instancier

```go
Contains[int]([]int{1, 2, 3}, 2)        // instanciation explicite
Contains([]int{1, 2, 3}, 2)             // T inféré : int
Contains([]string{"a", "b"}, "c")       // T inféré : string
```

Fournir un argument de type à `Contains` s'appelle l'**instanciation**. Le résultat,
`Contains[int]`, est une fonction ordinaire, non générique — on peut même la ranger dans une
variable :

```go
f := Contains[string]            // f est de type func([]string, string) bool
g := Contains                    // ✗ ne compile pas : une fonction générique n'est pas une valeur
```

#### Programme complet

```go
package main

import "fmt"

func Contains[T comparable](xs []T, v T) bool {
	for _, x := range xs {
		if x == v {
			return true
		}
	}
	return false
}

// exists reçoit une fonction ORDINAIRE : une instanciation convient.
func exists(find func([]string, string) bool, v string) bool {
	return find([]string{"go", "rust"}, v)
}

func main() {
	fmt.Println(Contains[int]([]int{1, 2, 3}, 2)) // explicite
	fmt.Println(Contains([]int{1, 2, 3}, 2))      // inféré, même appel

	f := Contains[string] // une fonction ordinaire, rangée dans une variable
	fmt.Printf("%T\n", f)
	fmt.Println(f([]string{"a"}, "a"))

	fmt.Println(exists(Contains[string], "go"))

	// g := Contains // ERREUR : cannot use generic function Contains without instantiation

	// L'argument explicite est contrôlé comme les autres.
	// Contains[[]int](nil, nil) // ERREUR : []int does not satisfy comparable
}
```

Sortie :

```
true
true
func([]string, string) bool
true
true
```

### L'inférence de type

Le plus souvent, on n'écrit pas les crochets à l'appel : le compilateur **infère** `T` à
partir des arguments. Le mécanisme est une unification : il aligne les types des paramètres
(`[]T`, `T`) sur ceux des arguments (`[]int`, `int`) et en déduit `T = int`.

L'inférence échoue dans deux situations à connaître :

```go
// 1. T n'apparaît que dans le résultat : aucun argument pour le déduire.
func Zero[T any]() T { var z T; return z }
Zero()          // ✗ cannot infer T
Zero[int]()     // ✓

// 2. Des arguments contradictoires.
Contains([]int{1, 2}, int64(2))   // ✗ T vaudrait int ET int64
```

L'inférence ne regarde pas que les arguments d'un appel : quand une fonction générique est
**affectée** à une variable dont le type est déjà connu, ce type suffit à la fixer. Go 1.27 a
étendu cette règle à tous les contextes où une fonction générique est affectée ou convertie
vers un type de fonction.

```go
var f func([]string, string) bool = Contains   // ✓ T = string, déduit du type de f
```

Et une situation qui **réussit** de façon surprenante, avec des constantes non typées
(niveau 1, leçon 2). Depuis Go 1.21 :

```go
func Max[T int | float64](a, b T) T { … }
Max(1, 2.5)     // T = float64 : les deux constantes sont non typées,
                // le compilateur choisit le type par défaut le plus « large »
```

#### Programme complet

```go
package main

import "fmt"

func Contains[T comparable](xs []T, v T) bool {
	for _, x := range xs {
		if x == v {
			return true
		}
	}
	return false
}

func Zero[T any]() T { var z T; return z }

func Max[T int | float64](a, b T) T {
	if a > b {
		return a
	}
	return b
}

// Convert a deux paramètres : seul From peut être inféré ; To s'écrit en premier.
func Convert[To, From int | float64](v From) To { return To(v) }

func main() {
	fmt.Println(Contains([]int{1, 2}, 2)) // []T ↔ []int, donc T = int

	// 1. T seulement dans le résultat.
	// Zero() // ERREUR : in call to Zero, cannot infer T
	fmt.Printf("%d %q %t\n", Zero[int](), Zero[string](), Zero[bool]())

	// 2. Arguments contradictoires.
	// Contains([]int{1, 2}, int64(2)) // ERREUR : type int64 of int64(2) does not match inferred type int for T

	// 3. Constantes non typées de sortes différentes : la plus « large » gagne.
	m := Max(1, 2.5)
	fmt.Printf("%v %T\n", m, m)
	i, f := 1, 2.5
	// Max(i, f) // ERREUR : type float64 of f does not match inferred type int for T
	fmt.Println(Max(float64(i), f)) // avec des variables : conversion explicite

	// 4. Instanciation partielle : To est donné, From est inféré.
	n := Convert[int](3.7)
	fmt.Printf("%v %T\n", n, n)

	// 5. Le type de la variable fixe T.
	var has func([]string, string) bool = Contains
	fmt.Println(has([]string{"go"}, "go"))
}
```

Sortie :

```
true
0 "" false
2.5 float64
2.5
3 int
true
```

### Un type générique

Les types aussi peuvent prendre des paramètres :

```go
type Stack[T any] struct {
	items []T
}

func (s *Stack[T]) Push(v T) {
	s.items = append(s.items, v)
}

func (s *Stack[T]) Pop() (T, bool) {
	var zero T
	if len(s.items) == 0 {
		return zero, false
	}
	v := s.items[len(s.items)-1]
	s.items = s.items[:len(s.items)-1]
	return v, true
}
```

Trois points de syntaxe :

1. Le récepteur s'écrit `*Stack[T]` : le type n'existe pas sans son paramètre. On peut
   renommer le paramètre dans le récepteur (`*Stack[E]`), mais on ne le fait pas.
2. `var zero T` est la façon **usuelle** d'obtenir la zéro-valeur d'un type inconnu
   (`*new(T)` convient aussi, en moins lisible). `nil` n'est pas une valeur valide pour un `T`
   quelconque, `0` non plus.
3. Pour **utiliser** le type, il faut l'instancier : `Stack[int]{}`, `var s Stack[string]`.
   L'inférence ne s'applique pas aux littéraux de type.

`Stack[int]` et `Stack[string]` sont **deux types distincts**, aussi distincts que `int` et
`string`. On ne peut pas affecter l'un à l'autre, et on ne peut pas mettre les deux dans un
même slice — sauf via une interface.

Une méthode n'écrit pas la contrainte dans son récepteur : `*Stack[T]`, jamais `*Stack[T any]`. La
contrainte appartient à la déclaration du type.

#### Programme complet

```go
package main

import "fmt"

// Stack est une pile de T.
type Stack[T any] struct {
	items []T
}

func (s *Stack[T]) Push(v T) { s.items = append(s.items, v) }

func (s *Stack[T]) Pop() (T, bool) {
	var zero T // zéro-valeur d'un type inconnu
	// return nil, false // ERREUR : cannot use nil as T value in return statement
	if len(s.items) == 0 {
		return zero, false
	}
	v := s.items[len(s.items)-1]
	s.items = s.items[:len(s.items)-1]
	return v, true
}

func (s *Stack[T]) Len() int { return len(s.items) }

// sizer : ce que toutes les piles ont en commun.
type sizer interface{ Len() int }

func main() {
	var names Stack[string] // la zéro-valeur est utilisable
	names.Push("Ada")
	names.Push("Alan")
	fmt.Println(names.Pop())

	nums := Stack[int]{}
	nums.Push(42)
	v, ok := nums.Pop()
	fmt.Println(v+1, ok) // v est un int, pas un any
	v, ok = nums.Pop()
	fmt.Println(v, ok)

	// s := Stack{} // ERREUR : cannot use generic type Stack[T any] without instantiation
	// nums = names // ERREUR : cannot use names (variable of struct type Stack[string]) as Stack[int] value in assignment

	fmt.Printf("%T %T\n", names, nums)
	for _, s := range []sizer{&names, &nums} { // ensemble, via une interface
		fmt.Print(s.Len(), " ")
	}
	fmt.Println()
}
```

Sortie :

```
Alan true
43 true
0 false
main.Stack[string] main.Stack[int]
1 0
```

### Ce que coûte un générique à l'exécution

Rien de spectaculaire, dans un sens comme dans l'autre. Le compilateur Go n'écrit **ni** une
copie par type (comme C++), **ni** une seule version qui manipule tout par pointeur (comme
Java). Il regroupe les types par **forme mémoire** (*GC shape*) : tous les pointeurs partagent
une même version compilée, `int` et `int64` en ont chacun une. Les appels de méthode sur `T`
passent par un dictionnaire, comme une interface.

Conséquence pratique : **un générique n'est pas une optimisation.** On l'écrit pour la
sûreté de type et l'absence de duplication, jamais en espérant aller plus vite qu'une
interface. Si la vitesse compte, on mesure (niveau 11).

On peut voir ce regroupement : `go tool nm` liste les fonctions présentes dans le binaire, et le
compilateur nomme les formes `go.shape.…`. Le `//go:noinline` empêche ici le compilateur de recopier
la fonction dans `main`, ce qui la ferait disparaître de la liste. C'est un détail
d'**implémentation** : il peut changer d'une version de Go à l'autre.

#### Programme complet

```go
package main

import "fmt"

type user struct{ name string }
type order struct{ id int }
type celsius float64

//go:noinline
func Last[T any](xs []T) T { return xs[len(xs)-1] }

func main() {
	fmt.Println(Last([]int{1, 2}))
	fmt.Println(Last([]int64{3, 4}))
	fmt.Println(Last([]float64{1.5}))
	fmt.Println(Last([]celsius{21.5}))       // même forme que float64
	fmt.Println(Last([]*user{{"Ada"}}).name) // les pointeurs…
	fmt.Println(Last([]*order{{id: 7}}).id)  // … partagent une seule forme
	fmt.Println(Last([]string{"x", "y"}))
}
```

Sortie :

```
$ go run .
2
4
1.5
21.5
Ada
7
y
$ go build -o prog . && go tool nm prog | grep -o 'main\.Last.*' | sort
main.Last[go.shape.*uint8]
main.Last[go.shape.float64]
main.Last[go.shape.int64]
main.Last[go.shape.int]
main.Last[go.shape.string]
```

### Générique ou interface ?

C'est la question qui compte vraiment, et la réponse officielle tient en une règle :

> **Si on n'a besoin que d'appeler des méthodes sur une valeur, une interface suffit.**

```go
// Inutilement générique :
func PrintOne[T fmt.Stringer](x T) { fmt.Println(x.String()) }

// Équivalent, plus simple :
func PrintOne(x fmt.Stringer) { fmt.Println(x.String()) }
```

Attention, l'équivalence ne vaut pas pour un **slice** : un `[]Celsius` n'est pas un
`[]fmt.Stringer`. `func PrintAll[T fmt.Stringer](xs []T)` accepte le premier directement ; avec
`[]fmt.Stringer`, l'appelant devrait recopier son slice. C'est la première ligne du tableau.

Le générique se justifie quand **le type lui-même** doit être préservé dans la signature :

| Situation | Générique justifié ? |
|---|---|
| Une fonction sur des slices, maps ou channels de n'importe quel type d'élément | **oui** — `[]T` en entrée, `[]T` en sortie |
| Une structure de données (pile, file, arbre, cache) | **oui** — `Pop()` doit rendre un `T`, pas un `any` |
| Le résultat doit avoir le **même type** que l'argument | **oui** — `Max(a, b T) T` |
| On appelle seulement des méthodes | **non** — une interface |
| Le code ne marche que pour deux types | **non** — deux fonctions sont plus lisibles |
| « Au cas où on en aurait besoin plus tard » | **non** — jamais |

Le signal d'alarme : un paramètre de type qui n'apparaît **qu'une fois** dans la signature.
`func F[T any](x T)` n'apporte rien par rapport à `func F(x any)` — sauf de la complexité.

Le `~float64` de `Hottest` se lit « tout type construit sur `float64` » : c'est le sujet de la leçon 2.

#### Programme complet

```go
package main

import "fmt"

type Celsius float64

func (c Celsius) String() string { return fmt.Sprintf("%.1f°C", float64(c)) }

// On n'appelle qu'une méthode : une interface suffit.
func PrintOne(x fmt.Stringer) { fmt.Println(x.String()) }

// Un SLICE de n'importe quel Stringer : le générique évite la recopie.
func PrintAll[T fmt.Stringer](xs []T) {
	for _, x := range xs {
		fmt.Print(x.String(), " ")
	}
	fmt.Println()
}

func PrintSlice(xs []fmt.Stringer) {
	for _, x := range xs {
		fmt.Print(x.String(), " ")
	}
	fmt.Println()
}

// Le résultat a le type de l'argument : seul un générique sait le dire.
func Hottest[T ~float64](xs []T) T {
	best := xs[0]
	for _, x := range xs[1:] {
		if x > best {
			best = x
		}
	}
	return best
}

func main() {
	temps := []Celsius{19.5, 23, 21}

	PrintOne(temps[0])
	PrintAll(temps)

	// PrintSlice(temps) // ERREUR : cannot use temps (variable of type []Celsius) as []fmt.Stringer value in argument to PrintSlice
	boxed := make([]fmt.Stringer, len(temps))
	for i, t := range temps {
		boxed[i] = t
	}
	PrintSlice(boxed)

	h := Hottest(temps)
	fmt.Printf("%v %T\n", h, h) // un Celsius, avec sa méthode String
}
```

Sortie :

```
19.5°C
19.5°C 23.0°C 21.0°C 
19.5°C 23.0°C 21.0°C 
23.0°C main.Celsius
```

### `any` comme contrainte n'est pas `any` comme type

```go
func A(x any)          // x est une INTERFACE : couple (type, valeur), boxing possible
func B[T any](x T)     // x est un T CONCRET : à l'appel B(3), x est un vrai int
```

Dans `A`, on a perdu le type : il faut une assertion pour retrouver l'`int`. Dans `B`, le
type est connu du compilateur à chaque site d'appel. Même mot, deux rôles. Le mot `any` est
un alias de `interface{}` (niveau 2, leçon 4) : en position de contrainte, il veut dire
« aucune exigence ».

La différence se voit dès qu'on **réutilise** la valeur : `A` rend une interface, `B` rend le type
d'origine.

#### Programme complet

```go
package main

import "fmt"

func A(x any) any            { return x } // type perdu
func B[T any](x T) T         { return x } // type conservé
func Same[T any](a, b T) []T { return []T{a, b} }

func main() {
	a := A(3)
	b := B(3)

	// fmt.Println(a + 1) // ERREUR : invalid operation: a + 1 (mismatched types any and untyped int)
	fmt.Println(a.(int) + 1) // il faut une assertion, qui peut paniquer
	fmt.Println(b + 1)       // b est un int

	// Avec any, rien ne relie deux arguments ; avec T, ils ont le même type.
	n := 1
	s := "deux"
	fmt.Println([]any{n, s})
	// Same(n, s) // ERREUR : type string of s does not match inferred type int for T
	fmt.Println(Same("un", s))

	// T peut lui-même être l'interface any.
	mixed := Same[any](n, s)
	fmt.Printf("%T %T\n", Same(1, 2), mixed)
}
```

Sortie :

```
4
4
[1 deux]
[un deux]
[]int []interface {}
```

## Exemple

```go
package main

import (
	"errors"
	"fmt"
	"strconv"
	"strings"
)

// Map applique f à chaque élément. Deux paramètres de type : l'entrée et la sortie
// peuvent différer, et la signature le dit.
func Map[T, U any](xs []T, f func(T) U) []U {
	out := make([]U, 0, len(xs))
	for _, x := range xs {
		out = append(out, f(x))
	}
	return out
}

// Filter garde les éléments pour lesquels keep est vrai. Le type de sortie
// est EXACTEMENT celui d'entrée : c'est ce qu'aucune interface ne sait exprimer.
func Filter[T any](xs []T, keep func(T) bool) []T {
	var out []T
	for _, x := range xs {
		if keep(x) {
			out = append(out, x)
		}
	}
	return out
}

// Stack est une pile typée : Pop rend un T, pas un any.
type Stack[T any] struct {
	items []T
}

func (s *Stack[T]) Push(v T) { s.items = append(s.items, v) }

func (s *Stack[T]) Pop() (T, error) {
	var zero T
	if len(s.items) == 0 {
		return zero, errors.New("pile vide")
	}
	v := s.items[len(s.items)-1]
	s.items = s.items[:len(s.items)-1]
	return v, nil
}

func (s *Stack[T]) Len() int { return len(s.items) }

// evalRPN évalue une expression en notation polonaise inverse : "3 4 + 2 *" → 14.
func evalRPN(expr string) (int, error) {
	var st Stack[int]
	for _, tok := range strings.Fields(expr) {
		switch tok {
		case "+", "-", "*":
			b, errB := st.Pop()
			a, errA := st.Pop()
			if err := errors.Join(errA, errB); err != nil {
				return 0, fmt.Errorf("opérateur %q : %w", tok, err)
			}
			switch tok {
			case "+":
				st.Push(a + b)
			case "-":
				st.Push(a - b)
			case "*":
				st.Push(a * b)
			}
		default:
			n, err := strconv.Atoi(tok)
			if err != nil {
				return 0, fmt.Errorf("jeton %q : %w", tok, err)
			}
			st.Push(n)
		}
	}
	if st.Len() != 1 {
		return 0, fmt.Errorf("expression mal formée : %d valeurs restantes", st.Len())
	}
	v, _ := st.Pop()
	return v, nil
}

func main() {
	words := []string{"go", "rust", "c", "zig", "python"}

	lengths := Map(words, func(s string) int { return len(s) }) // T=string, U=int inférés
	fmt.Println(lengths)

	short := Filter(words, func(s string) bool { return len(s) <= 3 })
	fmt.Println(short)

	upper := Map(short, strings.ToUpper) // une fonction ordinaire convient aussi
	fmt.Printf("%q\n", upper)

	for _, e := range []string{"3 4 + 2 *", "1 +", "2 x *"} {
		v, err := evalRPN(e)
		if err != nil {
			fmt.Printf("%-10s → erreur : %v\n", e, err)
			continue
		}
		fmt.Printf("%-10s → %d\n", e, v)
	}

	var names Stack[string]
	names.Push("alice")
	fmt.Printf("%T %d\n", names, names.Len())
}
```

Sortie :

```
[2 4 1 3 6]
[go c zig]
["GO" "C" "ZIG"]
3 4 + 2 *  → 14
1 +        → erreur : opérateur "+" : pile vide
2 x *      → erreur : jeton "x" : strconv.Atoi: parsing "x": invalid syntax
main.Stack[string] 1
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `Map[T, U any]` | Deux paramètres de type qui partagent une contrainte : on peut les grouper comme des paramètres ordinaires. |
| `make([]U, 0, len(xs))` | On connaît la taille finale : préallocation (niveau 1, leçon 6). Un générique reste du Go ordinaire. |
| `Filter` retourne `[]T` | Le point clé : l'appelant récupère un `[]string`, pas un `[]any` à convertir. |
| `Map(short, strings.ToUpper)` | `strings.ToUpper` est de type `func(string) string` : `U` est inféré à `string`. |
| `var zero T` | La manière usuelle d'écrire « la zéro-valeur de T ». |
| `var st Stack[int]` | La zéro-valeur d'une `Stack` est utilisable : son slice nil accepte `append`. |
| `errors.Join(errA, errB)` | Rend `nil` si les deux sont nil — une seule vérification pour deux `Pop`. |
| `%T` sur `names` | Affiche `main.Stack[string]` : l'argument de type fait partie du nom du type. |

## Erreurs fréquentes

1. **Générique là où une interface suffit** : `func Log[T fmt.Stringer](v T)`. Le signal :
   `T` n'apparaît qu'une fois.
2. **Oublier la contrainte** et s'étonner que `a == b` ou `a < b` ne compile pas avec `any`.
3. **Retourner `nil` pour un `T`** : `return nil, err` ne compile pas si `T` peut être `int`.
   Il faut `var zero T`.
4. **Croire qu'on peut écrire `Stack{}`** : l'inférence ne marche pas sur les littéraux de type.
5. **Essayer de stocker une fonction générique non instanciée** dans une variable.
6. **Penser que `Stack[int]` et `Stack[int64]` sont compatibles.** Ce sont deux types sans
   aucun lien.
7. **Généraliser trop tôt** : écrire `Map`, `Filter`, `Reduce` génériques pour les utiliser
   une seule fois, là où une boucle de quatre lignes était plus claire.

#### Programme complet

```go
package main

import "fmt"

type Stack[T any] struct{ items []T }

func (s *Stack[T]) Push(v T) { s.items = append(s.items, v) }

// 1. T n'apparaît qu'une fois, nu : générique inutile.
func LogGeneric[T fmt.Stringer](v T) { fmt.Println("log:", v) }
func Log(v fmt.Stringer)             { fmt.Println("log:", v) }

// 2. any ne donne ni == ni <.
func Less[T any](a, b T) bool {
	// return a < b // ERREUR : invalid operation: a < b (type parameter T cannot use operator <)
	return false
}

// 3. Pas de nil pour un T quelconque.
func Find[T any](xs []T, ok func(T) bool) (T, error) {
	for _, x := range xs {
		if ok(x) {
			return x, nil
		}
	}
	// return nil, fmt.Errorf("introuvable") // ERREUR : cannot use nil as T value in return statement
	var zero T
	return zero, fmt.Errorf("introuvable")
}

type id int

func (i id) String() string { return fmt.Sprintf("#%d", int(i)) }

func main() {
	LogGeneric(id(1))
	Log(id(1)) // même résultat, signature plus simple

	fmt.Println(Less(1, 2)) // compile, mais ne compare rien

	n, err := Find([]int{1, 3}, func(n int) bool { return n%2 == 0 })
	fmt.Println(n, err)

	// 4. Pas d'inférence pour un littéral de type.
	// s := Stack{items: []int{1}} // ERREUR : cannot use generic type Stack[T any] without instantiation

	// 5. Une fonction générique n'est pas une valeur.
	// f := Find // ERREUR : cannot use generic function Find without instantiation

	// 6. Deux instanciations n'ont aucun lien.
	a := Stack[int]{}
	a.Push(1)
	// var b Stack[int64] = a // ERREUR : cannot use a (variable of struct type Stack[int]) as Stack[int64] value in variable declaration
	fmt.Println(a.items)
}
```

Sortie :

```
log: #1
log: #1
false
0 introuvable
[1]
```

## Bonnes pratiques Go

- **Écrire d'abord la version concrète.** Généraliser seulement quand une deuxième version
  identique apparaît.
- Nommer les paramètres de type d'une lettre majuscule : `T`, `K`/`V` pour clé et valeur,
  `E` pour un élément, `S` pour un type slice. Un nom long n'est justifié que s'il y en a
  beaucoup.
- Laisser l'inférence travailler : écrire `Map(xs, f)`, pas `Map[string, int](xs, f)`.
- Préférer une interface quand on n'a besoin que de comportements.
- Préférer une boucle quand le générique ne sert qu'une fois.
- Ne jamais rendre générique « pour la performance ».

La même opération, avant et après le moment où le générique se justifie : tant qu'une seule version
existe, elle reste concrète.

#### Programme complet

```go
package main

import "fmt"

// Une seule utilisation dans le programme : une version concrète suffit.
func totalCents(prices []int) int {
	sum := 0
	for _, p := range prices {
		sum += p
	}
	return sum
}

// Troisième copie du même corps : on généralise. K et V pour clé et valeur.
func Keys[K comparable, V any](m map[K]V) []K {
	keys := make([]K, 0, len(m))
	for k := range m {
		keys = append(keys, k)
	}
	return keys
}

// Set : une structure de données, usage légitime. E pour un élément.
type Set[E comparable] map[E]struct{}

func (s Set[E]) Add(v E)           { s[v] = struct{}{} }
func (s Set[E]) Contains(v E) bool { _, ok := s[v]; return ok }

func main() {
	fmt.Println(totalCents([]int{250, 175}))

	ports := map[string]int{"http": 80}
	names := map[int]string{443: "https"}
	fmt.Println(Keys(ports), Keys(names)) // l'inférence travaille : pas de crochets

	seen := Set[string]{}
	seen.Add("go")
	fmt.Println(seen.Contains("go"), seen.Contains("c"))
}
```

Sortie :

```
425
[http] [443]
true false
```

## Ce que je dois retenir

- Les paramètres de type se déclarent **entre crochets** avant les paramètres ordinaires.
- Chaque paramètre de type a une **contrainte**, et le corps est vérifié contre elle, une seule fois.
- L'**inférence** déduit les arguments de type des arguments ordinaires ; elle échoue quand
  `T` n'apparaît que dans le résultat.
- `var zero T` donne la zéro-valeur.
- `Stack[int]` et `Stack[string]` sont des types distincts.
- Un générique se justifie quand **le type doit être préservé** ; sinon, une interface ou du code concret.
- Un générique n'est pas une optimisation.

---

➡️ [Exercices](exercices.md)
