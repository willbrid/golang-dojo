# Leçon 2 — Contraintes de type

> Au niveau 2, une interface était un **ensemble de méthodes**. Pour écrire `a + b` ou
> `a < b` sur un `T`, ce n'est plus suffisant : aucune méthode ne dit « ce type supporte `<` ».
> Go 1.18 a donc élargi la définition. Une interface est désormais un **ensemble de types**.
> Toute la leçon découle de ce changement de point de vue.

## Objectifs

1. Comprendre une interface comme un **ensemble de types** (*type set*).
2. Écrire des contraintes avec des **unions** et l'opérateur `~`.
3. Connaître `any`, `comparable`, `cmp.Ordered` et leurs pièges.
4. Combiner méthodes et types dans une même contrainte.

## Explication

### Une interface définit un ensemble de types

Relisons l'interface du niveau 2 autrement :

```go
type Stringer interface{ String() string }
```

Ancienne lecture : « une liste de méthodes ». Nouvelle lecture : « **l'ensemble de tous les
types** qui ont une méthode `String() string` ». C'est le même objet ; seule la formulation
change. Mais la nouvelle permet d'écrire des interfaces qui énumèrent des types :

```go
type Integer interface {
	int | int8 | int16 | int32 | int64
}
```

`Integer` est l'ensemble de ces cinq types, ni plus ni moins. Le `|` est une **union**.

Une fonction contrainte par `Integer` peut utiliser **toute opération que les cinq types
supportent** : `+`, `-`, `*`, `/`, `%`, `<`, `==`, la conversion vers `float64`… C'est la
règle unique de la leçon : **une opération est permise sur `T` si elle l'est pour chaque type
de l'ensemble.**

```go
func Sum[T Integer](xs []T) T {
	var s T
	for _, x := range xs {
		s += x // ✓ les cinq types supportent +
	}
	return s
}
```

L'union n'est pas limitée aux nombres : tout type peut y figurer. Ce qui compte ensuite, c'est ce
que **tous** ont en commun. `float64(x)` est par exemple permis sur `Integer`, parce que chacun
des cinq types se convertit.

#### Programme complet

```go
package main

import "fmt"

type Integer interface {
	int | int8 | int16 | int32 | int64
}

func Sum[T Integer](xs []T) T {
	var s T
	for _, x := range xs {
		s += x // + existe pour les cinq types
	}
	return s
}

// Even utilise % et == : tous les entiers les ont.
func Even[T Integer](x T) bool { return x%2 == 0 }

// Ratio convertit : permis, car chaque type de l'ensemble se convertit en float64.
func Ratio[T Integer](a, b T) float64 { return float64(a) / float64(b) }

// Half : un seul type sans %, et l'opération est refusée pour tous.
func Half[T int | float64](x T) T {
	// _ = x % 2 // ERREUR : invalid operation: operator % not defined on x (variable of type T constrained by int | float64)
	return x / 2 // / existe pour les deux (entière pour int !)
}

func main() {
	fmt.Println(Sum([]int{1, 2, 3}), Sum([]int8{10, 20}))
	fmt.Println(Even(4), Even(int64(7)), Ratio(1, 4))
	fmt.Println(Half(5), Half(5.0))

	// Un type hors de l'ensemble est refusé à l'appel.
	// Sum([]string{"a"}) // ERREUR : string does not satisfy Integer
	// Sum([]uint{1}) // ERREUR : uint does not satisfy Integer
}
```

Sortie :

```
6 30
true false 0.25
2 2.5
```

### L'opérateur `~` : le type sous-jacent

```go
type Celsius float64

type Float interface{ float32 | float64 }
func Avg[T Float](xs []T) T { … }

Avg([]Celsius{20, 22})   // ✗ Celsius does not satisfy Float (possibly missing ~ for float64 in Float)
```

`Celsius` est un **type défini** (niveau 1, leçon 2) : distinct de `float64`, même s'il en a
la représentation. L'union `float32 | float64` ne le contient pas. La correction :

```go
type Float interface{ ~float32 | ~float64 }
```

`~float64` signifie « **tout type dont le type sous-jacent est `float64`** » : `float64`
lui-même, `Celsius`, `time.Duration` pour `~int64`, etc. Dans une bibliothèque, on écrit
**presque toujours** `~` : sans lui, on refuse les types définis de ses utilisateurs, qui
sont précisément ce que Go encourage.

Restriction : `~T` exige que `T` soit son propre type sous-jacent. `~Celsius` ne compile pas.

#### Programme complet

```go
package main

import (
	"fmt"
	"time"
)

type Celsius float64

type Strict interface{ float32 | float64 }
type Float interface{ ~float32 | ~float64 }

func AvgStrict[T Strict](xs []T) T { return avg(xs) }
func Avg[T Float](xs []T) T        { return avg(xs) }

func avg[T Float](xs []T) T {
	var s T
	for _, x := range xs {
		s += x
	}
	return s / T(len(xs))
}

// Longest accepte int64 et tout type construit dessus, dont time.Duration.
func Longest[T ~int64](a, b T) T {
	if a > b {
		return a
	}
	return b
}

// type Bad interface{ ~Celsius } // ERREUR : invalid use of ~ (underlying type of Celsius is float64)

func main() {
	temps := []Celsius{20, 22}
	fmt.Println(AvgStrict([]float64{20, 22}))
	// AvgStrict(temps) // ERREUR : Celsius does not satisfy Strict (possibly missing ~ for float64 in Strict)

	m := Avg(temps)
	fmt.Printf("%v %T\n", m, m) // le résultat reste un Celsius

	fmt.Println(Longest(90*time.Second, time.Minute))
}
```

Sortie :

```
21
21 main.Celsius
1m30s
```

### Les interfaces de contrainte ne sont pas des types ordinaires

```go
var n Integer   // ✗ cannot use type Integer outside a type constraint: interface contains type constraints
```

Une interface qui contient des unions ou des `~` ne peut servir **que** de contrainte. On ne
peut pas en faire une variable, un paramètre ordinaire, un élément de slice. Raison : une
variable `Integer` serait une boîte (type, valeur), et `n + m` sur deux boîtes contenant un
`int8` et un `int64` n'aurait pas de sens.

On distingue donc deux familles :

| Interface | Exemple | Utilisable comme type ? | Comme contrainte ? |
|---|---|---|---|
| **de base** : seulement des méthodes | `io.Reader`, `error`, `any` | oui | oui |
| **générale** : contient des types | `Integer`, `cmp.Ordered` | **non** | oui |

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"io"
	"strings"
)

type Integer interface{ ~int | ~int8 | ~int64 }

// Interface de base : type ordinaire ET contrainte.
func size(r io.Reader) int {
	b, err := io.ReadAll(r)
	if err != nil {
		return -1
	}
	return len(b)
}

func sizes[T io.Reader](rs []T) []int {
	var out []int
	for _, r := range rs {
		out = append(out, size(r))
	}
	return out
}

// Interface générale : contrainte seulement.
func Add[T Integer](a, b T) T { return a + b }

func main() {
	var r io.Reader = strings.NewReader("bonjour") // variable : permis
	fmt.Println(size(r))
	fmt.Println(sizes([]*strings.Reader{strings.NewReader("a"), strings.NewReader("bcd")}))

	// var n Integer // ERREUR : cannot use type Integer outside a type constraint: interface contains type constraints
	// var xs []cmp.Ordered // ERREUR : cannot use type cmp.Ordered outside a type constraint: interface contains type constraints
	fmt.Println(Add(1, 2), Add(int8(3), 4), cmp.Compare("a", "b"))

	// Ce que la règle évite : additionner un int8 et un int64.
	// Add(int8(1), int64(2)) // ERREUR : type int64 of int64(2) does not match inferred type int8 for T
}
```

Sortie :

```
7
[1 3]
3 7 -1
```

### Combiner types et méthodes

Une contrainte peut exiger les deux à la fois. Le `;` (ou un retour à la ligne) signifie
**intersection** :

```go
type Level int
func (l Level) String() string { … }

type IntStringer interface {
	~int
	String() string
}
```

Est accepté tout type dont le sous-jacent est `int` **et** qui a une méthode `String()`.
`Level` oui, `int` non (pas de méthode). Dans le corps, on peut à la fois écrire `x + 1` et
`x.String()`.

#### Programme complet

```go
package main

import "fmt"

type IntStringer interface {
	~int            // ligne 1 : le sous-jacent…
	String() string // ligne 2 : … ET la méthode
}

type Level int

func (l Level) String() string { return fmt.Sprintf("niveau %d", int(l)) }

type Plain int // sous-jacent int, mais pas de méthode

type Name string // la méthode, mais pas le bon sous-jacent

func (n Name) String() string { return string(n) }

// Up utilise les deux moitiés de la contrainte.
func Up[T IntStringer](x T) string {
	x++               // grâce à ~int
	return x.String() // grâce à String()
}

func main() {
	fmt.Println(Up(Level(2)))

	// Up(3) // ERREUR : int does not satisfy IntStringer (missing method String)
	// Up(Plain(3)) // ERREUR : in call to Up, T (type Plain) does not satisfy IntStringer (missing method String)
	// Up(Name("a")) // ERREUR : in call to Up, T (type Name) does not satisfy IntStringer
	fmt.Println(Plain(3), Name("a"))
}
```

Sortie :

```
niveau 3
3 a
```

### Contraintes en ligne

Quand une contrainte ne sert qu'une fois, on l'écrit directement dans les crochets — le
mot-clé `interface{}` est alors facultatif :

```go
func Abs[T ~int | ~float64](x T) T {
	if x < 0 {
		return -x
	}
	return x
}
```

La forme courte et la forme longue sont équivalentes. Une contrainte réutilisée mérite un nom ; un
paramètre peut aussi en citer un autre, comme `S ~[]E` : « `S` est un slice de `E`, type défini
compris ».

#### Programme complet

```go
package main

import "fmt"

// Forme courte.
func Abs[T ~int | ~float64](x T) T {
	if x < 0 {
		return -x
	}
	return x
}

// Forme longue, strictement équivalente.
func AbsLong[T interface{ ~int | ~float64 }](x T) T {
	if x < 0 {
		return -x
	}
	return x
}

// S est contraint par E : on préserve le type de slice de l'appelant.
func Tail[S ~[]E, E any](s S) S { return s[1:] }

// Sans S, le type défini est perdu.
func TailPlain[E any](s []E) []E { return s[1:] }

type IDs []int

func main() {
	fmt.Println(Abs(-3), Abs(-2.5), AbsLong(-3))

	ids := IDs{1, 2, 3}
	fmt.Printf("%T %v\n", Tail(ids), Tail(ids))
	fmt.Printf("%T %v\n", TailPlain(ids), TailPlain(ids))
}
```

Sortie :

```
3 2.5 3
main.IDs [2 3]
[]int [2 3]
```

### `comparable` : les types qui ont `==`

`comparable` est une contrainte prédéclarée : tous les types sur lesquels `==` et `!=` sont
définis. Booléens, nombres, chaînes, pointeurs, channels, tableaux et structs **de
comparables**, interfaces. **Pas** les slices, maps et fonctions (niveau 1, leçon 7 : ce sont
eux qui ne peuvent pas servir de clé de map).

Elle sert surtout pour les **clés de map** : `func Keys[K comparable, V any](m map[K]V)`.

Le piège : les **interfaces** satisfont `comparable` depuis Go 1.20. Or comparer deux
interfaces qui contiennent des slices compile… et panique :

```go
func Eq[T comparable](a, b T) bool { return a == b }

var a, b any = []int{1}, []int{1}
Eq(a, b)   // panic: runtime error: comparing uncomparable type []int
```

`comparable` garantit que `==` **compile**, pas qu'il réussit. C'est exactement la garantie
qu'offrait déjà `==` sur deux `any`, au niveau 2.

Un test comme « comparer une clé `any` » n'échoue donc qu'à l'exécution, et seulement si les deux
types dynamiques sont **identiques** : comparer un `[]int` à un `int` rend simplement `false`. Le
`defer`/`recover` (niveau 2, leçon 7) n'est là que pour montrer la panique sans arrêter le programme.

#### Programme complet

```go
package main

import "fmt"

func Eq[T comparable](a, b T) bool { return a == b }

// Count : comparable est exigé par la CLÉ de la map.
func Count[K comparable](xs []K) map[K]int {
	m := map[K]int{}
	for _, x := range xs {
		m[x]++
	}
	return m
}

type point struct{ x, y int }
type tagged struct{ tags []string }

func try(a, b any) {
	defer func() {
		if r := recover(); r != nil {
			fmt.Println("panique :", r)
		}
	}()
	fmt.Println(Eq(a, b)) // T = any : permis depuis Go 1.20
}

func main() {
	n := 1
	fmt.Println(Eq(1, 1), Eq("a", "b"), Eq(point{1, 2}, point{1, 2}), Eq(&n, &n), Eq([2]int{1, 2}, [2]int{1, 3}))
	fmt.Println(Count([]string{"go", "c", "go"}))

	// Eq([]int{1}, []int{1}) // ERREUR : []int does not satisfy comparable
	// Eq(tagged{}, tagged{}) // ERREUR : tagged does not satisfy comparable
	fmt.Println(len(tagged{}.tags))

	try(1, 1)
	try([]int{1}, 1)        // types dynamiques différents : false
	try([]int{1}, []int{1}) // même type, non comparable : panique
}
```

Sortie :

```
true false true true false
map[c:1 go:2]
0
true
false
panique : runtime error: comparing uncomparable type []int
```

### `cmp.Ordered` : les types qui ont `<`

Le paquet `cmp` (Go 1.21) définit :

```go
type Ordered interface {
	~int | ~int8 | ~int16 | ~int32 | ~int64 |
		~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 | ~uintptr |
		~float32 | ~float64 |
		~string
}
```

Tous les types qui supportent `<`, `<=`, `>`, `>=`. Remarquer `~string` : les chaînes sont
ordonnées (ordre des octets, pas l'ordre alphabétique d'un dictionnaire français).

**Le piège des flottants** : `NaN` (*not a number*, le résultat de `0.0/0.0` ou de
`math.Sqrt(-1)`) n'est ni plus petit, ni plus grand, ni égal à quoi que ce soit — y compris
lui-même. Une fonction écrite avec `<` ou `>` donne alors un résultat qui **dépend de l'ordre
des arguments** :

```go
func Max[T cmp.Ordered](a, b T) T {
	if a > b {
		return a
	}
	return b
}

Max(math.NaN(), 1)   // 1     (NaN > 1 est faux → on rend b)
Max(1, math.NaN())   // NaN   (1 > NaN est faux → on rend b)
```

Le paquet `cmp` fournit `cmp.Compare` et `cmp.Less`, qui définissent un ordre **total** :
NaN y est plus petit que tout autre nombre. Et les fonctions prédéclarées `min` et `max` (Go
1.21) rendent NaN dès qu'un argument l'est. Morale : pour comparer dans du code générique,
**préférer `cmp.Compare`** à `<` dès que `T` peut être un flottant.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"math"
)

func Max[T cmp.Ordered](a, b T) T {
	if a > b {
		return a
	}
	return b
}

// MaxTotal utilise l'ordre total de cmp : NaN plus petit que tout.
func MaxTotal[T cmp.Ordered](a, b T) T {
	if cmp.Compare(a, b) > 0 {
		return a
	}
	return b
}

type Grade string

func main() {
	fmt.Println(Max(3, 7), Max(2.5, 1.5), Max("abc", "abd"), Max(Grade("A"), Grade("B")))
	fmt.Println(Max("Zoé", "abricot"), Max("zèbre", "étable")) // ordre des octets

	nan := math.NaN()
	fmt.Println(nan == nan, nan < 1, nan > 1)

	fmt.Println("avec >       :", Max(nan, 1), Max(1, nan)) // dépend de l'ordre !
	fmt.Println("cmp.Compare  :", MaxTotal(nan, 1), MaxTotal(1, nan))
	fmt.Println("max du langage :", max(nan, 1), max(1, nan)) // NaN se propage

	fmt.Println(cmp.Compare(nan, 1), cmp.Compare(nan, nan), cmp.Less(nan, math.Inf(-1)))

	// Max(true, false) // ERREUR : bool does not satisfy cmp.Ordered
}
```

Sortie :

```
7 2.5 abd B
abricot étable
false false false
avec >       : 1 NaN
cmp.Compare  : 1 1
max du langage : NaN NaN
-1 0 true
```

### Ce qu'on ne peut pas faire dans une contrainte

- La règle « permise pour tous » joue dans les deux sens : `len(x)` compile pour
  `~string | ~[]byte` (les deux ont une longueur), pas pour `~int | ~string`. Et `%` est
  refusé dès qu'un flottant est dans l'ensemble. En cas de doute, le compilateur tranche —
  et son message nomme la contrainte fautive.
- Pas de champ de struct : `interface{ ~struct{ Name string } }` est accepté, mais `x.Name`
  ne compile pas. Les génériques Go ne savent pas exprimer « a un champ `Name` » — c'est une
  **méthode** qu'il faut.
- Pas d'union qui contient une interface à méthodes : `int | fmt.Stringer` est refusé.

Ces limites sont voulues : les concepteurs ont préféré un système simple, vérifiable une
seule fois, à un système expressif.

#### Programme complet

```go
package main

import "fmt"

// Permis : string et []byte ont tous deux une longueur et des octets.
func Spaces[T ~string | ~[]byte](x T) int {
	n := 0
	for i := 0; i < len(x); i++ {
		if x[i] == ' ' {
			n++
		}
	}
	return n
}

func Size[T ~int | ~string](x T) string {
	// _ = len(x) // ERREUR : invalid argument: x (variable of type T constrained by ~int | ~string) for built-in len
	return fmt.Sprint(x)
}

// Pas d'accès à un champ, même si tous les types de l'ensemble l'ont.
func Hello[T ~struct{ Name string }](x T) string {
	// return x.Name // ERREUR : x.Name undefined (type T has no field or method Name)
	return "?"
}

// type Mixed interface{ int | fmt.Stringer } // ERREUR : cannot use fmt.Stringer in union (fmt.Stringer contains methods)

// La solution pour « a un nom » : une méthode, donc une interface ordinaire.
type Named interface{ Name() string }

type user struct{ name string }

func (u user) Name() string { return u.name }

func Greet(n Named) string { return "Bonjour " + n.Name() }

func main() {
	fmt.Println(Spaces("a b c"), Spaces([]byte("a b")))
	fmt.Println(Size(12), Size("ab"))
	fmt.Println(Hello(struct{ Name string }{"Ada"}))
	fmt.Println(Greet(user{"Ada"}))
}
```

Sortie :

```
2 1
12 ab
?
Bonjour Ada
```

## Exemple

```go
package main

import (
	"cmp"
	"fmt"
	"math"
	"time"
)

// Number : tous les numériques, y compris les types définis par l'utilisateur.
type Number interface {
	~int | ~int8 | ~int16 | ~int32 | ~int64 |
		~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 |
		~float32 | ~float64
}

// Mean : la moyenne, calculée en float64 pour ne pas tronquer les entiers.
func Mean[T Number](xs []T) (float64, bool) {
	if len(xs) == 0 {
		return 0, false
	}
	var sum float64
	for _, x := range xs {
		sum += float64(x) // conversion permise : chaque type de Number se convertit en float64
	}
	return sum / float64(len(xs)), true
}

// Clamp borne v à [lo, hi]. cmp.Compare plutôt que < : ordre total, NaN compris.
func Clamp[T cmp.Ordered](v, lo, hi T) T {
	if cmp.Compare(v, lo) < 0 {
		return lo
	}
	if cmp.Compare(v, hi) > 0 {
		return hi
	}
	return v
}

// Labeled : un entier qui sait se nommer. Intersection d'un ensemble de types et d'une méthode.
type Labeled interface {
	~int
	String() string
}

type Priority int

const (
	Low Priority = iota
	Medium
	High
)

func (p Priority) String() string {
	switch p {
	case Low:
		return "basse"
	case Medium:
		return "moyenne"
	case High:
		return "haute"
	}
	return fmt.Sprintf("Priority(%d)", int(p))
}

// Next rend la valeur suivante, bornée : arithmétique ET méthode sur le même T.
func Next[T Labeled](x, last T) (T, string) {
	if x < last {
		x++
	}
	return x, x.String()
}

type Celsius float64

func main() {
	m1, _ := Mean([]int{1, 2, 4})
	m2, _ := Mean([]Celsius{19.5, 21, 22.5})
	m3, _ := Mean([]time.Duration{time.Second, 3 * time.Second}) // ~int64
	_, ok := Mean([]float64{})
	fmt.Printf("%.3f %.1f %v %v\n", m1, m2, time.Duration(m3), ok)

	fmt.Println(Clamp(15, 0, 10), Clamp("m", "a", "f"), Clamp(Celsius(-3), 0, 30))
	fmt.Println(Clamp(math.NaN(), 0, 1)) // NaN < 0 pour cmp.Compare : on rend lo

	p, label := Next(Medium, High)
	fmt.Println(int(p), label)
	p, label = Next(p, High)
	fmt.Println(int(p), label)
}
```

Sortie :

```
2.333 21.0 2s false
10 f 0
0
2 haute
2 haute
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `~int \| … \| ~float64` | Le `~` admet `Celsius` et `time.Duration` ; sans lui, les deux appels correspondants ne compileraient pas. |
| `float64(x)` | Permis parce que **chaque** type de l'ensemble se convertit en `float64`. |
| `(float64, bool)` | La moyenne d'une liste vide n'existe pas : on le dit dans la signature (niveau 1, leçon 10) plutôt que de diviser par zéro. |
| `cmp.Compare` | Ordre total : `Clamp(NaN, 0, 1)` rend `0` de façon déterministe. Avec `<`, il rendrait NaN. |
| `Clamp("m", "a", "f")` | `~string` fait partie de `cmp.Ordered` : les chaînes s'ordonnent octet par octet. |
| `Labeled` | Deux lignes = intersection : sous-jacent `int` **et** méthode `String`. |
| `x++` et `x.String()` | Le corps de `Next` mélange arithmétique (permise par `~int`) et appel de méthode. |

## Erreurs fréquentes

1. **Oublier le `~`** et refuser les types définis des utilisateurs (`Celsius`, `Duration`).
2. **Utiliser une contrainte comme un type** : `var n Number`, `[]Number`.
3. **Croire que `comparable` garantit un `==` sans panique** — faux pour les interfaces.
4. **Comparer des flottants génériques avec `<`** quand NaN est possible.
5. **Écrire sa propre contrainte `Ordered`** alors que `cmp.Ordered` existe. Idem pour
   `Integer`, `Float` : le paquet `golang.org/x/exp/constraints` les fournit, mais pour une
   bibliothèque, mieux vaut copier trois lignes que d'ajouter une dépendance expérimentale.
6. **Vouloir accéder à un champ** de struct via une contrainte : il faut une méthode.
7. **Des contraintes trop larges** : `Number` alors que le code n'a de sens que pour des
   entiers (un `%` sur un `float64` ne compile pas — le compilateur le dira, heureusement).

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"time"
)

type Number interface{ ~int | ~int64 | ~float64 }

// SumStrict oublie le ~ : seuls les trois types exacts passent.
func SumStrict[T int | int64 | float64](xs []T) T {
	var s T
	for _, x := range xs {
		s += x
	}
	return s
}

func Sum[T Number](xs []T) T {
	var s T
	for _, x := range xs {
		s += x
	}
	return s
}

// IsOdd n'a de sens que pour des entiers : la contrainte doit le dire.
func IsOdd[T ~int | ~int64](x T) bool { return x%2 != 0 }

func main() {
	ds := []time.Duration{time.Second, 500 * time.Millisecond}

	// 1. Sans ~, les types définis sont refusés.
	// SumStrict(ds) // ERREUR : time.Duration does not satisfy int | int64 | float64 (possibly missing ~ for int64 in int | int64 | float64)
	fmt.Println(SumStrict([]int{1, 2}), Sum(ds))

	// 2. Une contrainte n'est pas un type.
	// var xs []Number // ERREUR : cannot use type Number outside a type constraint: interface contains type constraints

	// 5. cmp.Ordered existe : ne pas l'écrire soi-même.
	fmt.Println(cmp.Compare(ds[0], ds[1]))

	// 7. La bonne contrainte arrête l'appel absurde.
	// IsOdd(2.5) // ERREUR : float64 does not satisfy ~int | ~int64
	fmt.Println(IsOdd(3))
}
```

Sortie :

```
3 1.5s
1
true
```

## Bonnes pratiques Go

- `any` quand aucune opération n'est requise, `comparable` pour `==` et les clés de map,
  `cmp.Ordered` pour `<`. Ces trois-là couvrent la grande majorité des cas.
- **Toujours `~`** dans les unions d'une bibliothèque.
- Une contrainte personnalisée ne s'exporte que si les utilisateurs en ont besoin pour écrire
  leurs propres fonctions ; sinon elle reste en ligne ou non exportée.
- Pour comparer génériquement : `cmp.Compare`, `cmp.Less`, `min`, `max`.
- Une contrainte avec méthodes et types mélangés est rare ; si on en écrit une, se demander
  si une interface ordinaire ne suffirait pas.

Les trois contraintes courantes, du moins au plus exigeant : on choisit la **plus faible** qui permet
d'écrire le corps.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
)

// Aucune opération sur E : any.
func Last[E any](xs []E) (E, bool) {
	if len(xs) == 0 {
		var zero E
		return zero, false
	}
	return xs[len(xs)-1], true
}

// == seulement : comparable.
func Distinct[E comparable](xs []E) int {
	seen := map[E]bool{}
	for _, x := range xs {
		seen[x] = true
	}
	return len(seen)
}

// Un ordre : cmp.Ordered, et cmp.Compare plutôt que <.
func IsSorted[E cmp.Ordered](xs []E) bool {
	for i := 1; i < len(xs); i++ {
		if cmp.Compare(xs[i-1], xs[i]) > 0 {
			return false
		}
	}
	return true
}

func main() {
	fmt.Println(Last([]string{"a", "b"}))
	fmt.Println(Distinct([]int{1, 2, 1}))
	fmt.Println(IsSorted([]float64{1, 2, 3}), IsSorted([]string{"b", "a"}))
	fmt.Println(min(3, 1, 2), max("a", "b")) // pour deux valeurs, le langage suffit
}
```

Sortie :

```
b true
2
true false
1 b
```

## Ce que je dois retenir

- Une interface est un **ensemble de types** ; une méthode, une union, un `~` restreignent cet ensemble.
- Une opération est permise sur `T` si elle l'est pour **tous** les types de l'ensemble.
- `~T` = tout type de **sous-jacent** `T`.
- Les interfaces contenant des types ne servent **que** de contraintes.
- `comparable` : `==` compile, mais peut paniquer sur des interfaces.
- `cmp.Ordered` : `<` existe, mais NaN casse l'ordre ; `cmp.Compare` le répare.

---

➡️ [Exercices](exercices.md)
