# Leçon 4 — `slices`, `maps`, `cmp`

> Les trois paquets de cette leçon sont le premier **fruit** des génériques : ajoutés en Go 1.21
> et complétés depuis (`cmp.Or` et `slices.Concat` en 1.22, les itérateurs en 1.23), ils remplacent des centaines de boucles écrites à la main dans chaque base de
> code. Les lire, c'est aussi lire du code générique écrit par l'équipe Go — un modèle de
> conception à imiter.

## Objectifs

1. Connaître les fonctions de `slices`, `maps` et `cmp` qu'on utilise tous les jours.
2. Comprendre **lesquelles modifient** le slice reçu, et ce que ça implique pour l'aliasing.
3. Trier sur plusieurs critères avec `slices.SortFunc` et `cmp.Or`.
4. Savoir quand une boucle reste préférable.

## Explication

### `slices` : les opérations courantes

Le paquet travaille sur des slices **ordinaires**, via une signature récurrente :

```go
func Index[S ~[]E, E comparable](s S, v E) int
```

Deux paramètres de type : `S` est le type slice, `E` le type d'élément. Pourquoi pas
simplement `s []E` ? Pour **préserver le type défini** de l'appelant : si `type IDs []int`,
`slices.Clone(ids)` rend un `IDs`, pas un `[]int`. Retenir ce patron `S ~[]E` : c'est la
bonne façon d'écrire une fonction générique qui rend un slice.

Les fonctions se rangent en familles :

| Famille | Fonctions | Modifie `s` ? |
|---|---|---|
| Recherche | `Contains`, `Index`, `IndexFunc`, `ContainsFunc` | non |
| Recherche triée | `BinarySearch`, `BinarySearchFunc` — **suppose** `s` trié | non |
| Comparaison | `Equal`, `EqualFunc`, `Compare` | non |
| Extremums | `Min`, `Max`, `MinFunc`, `MaxFunc` — **paniquent** sur un slice vide | non |
| Tri | `Sort`, `SortFunc`, `SortStableFunc`, `IsSorted` | **oui**, en place |
| Réarrangement | `Reverse` | **oui**, en place |
| Copie | `Clone`, `Concat`, `Repeat` | non — nouveau tableau |
| Édition | `Insert`, `Delete`, `DeleteFunc`, `Replace`, `Compact`, `CompactFunc` | **oui** — et rendent le nouveau slice |
| Capacité | `Grow`, `Clip` | rendent un nouveau slice |

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
	"strings"
)

type IDs []int

func main() {
	s := IDs{3, 1, 4, 1, 5}

	// Recherche.
	fmt.Println(slices.Contains(s, 4), slices.Index(s, 1), slices.Index(s, 9))
	fmt.Println(slices.IndexFunc(s, func(n int) bool { return n > 3 }))
	fmt.Println(slices.ContainsFunc([]string{"a", "Go"}, func(w string) bool { return w != strings.ToLower(w) }))

	// Comparaison et extremums.
	fmt.Println(slices.Equal(s, IDs{3, 1, 4, 1, 5}), slices.Compare([]int{1, 2}, []int{1, 3}))
	fmt.Println(slices.Min(s), slices.Max(s))

	// Copie : le type défini est préservé (S ~[]E).
	c := slices.Clone(s)
	fmt.Printf("%T\n", c)
	fmt.Println(slices.Concat(s, IDs{9}), slices.Repeat([]string{"ab"}, 3))

	// Tri et renversement : EN PLACE. c change, s non.
	slices.Sort(c)
	fmt.Println(c, slices.IsSorted(c), s)
	pos, found := slices.BinarySearch(c, 4) // c est trié : la recherche est valable
	fmt.Println(pos, found)
	slices.Reverse(c)
	fmt.Println(c)

	// Édition : on réaffecte.
	c = slices.Insert(c, 1, 100, 200)
	c = slices.Replace(c, 0, 1, 7, 7)
	c = slices.Compact(c) // doublons voisins
	c = slices.DeleteFunc(c, func(n int) bool { return n >= 100 })
	fmt.Println(c)

	// Capacité.
	g := slices.Grow([]int{1}, 50)
	fmt.Println(len(g), cap(g) >= 51, cap(slices.Clip(g)))
}
```

Sortie :

```
true 1 -1
2
true
true -1
1 5
main.IDs
[3 1 4 1 5 9] [ab ab ab]
[1 1 3 4 5] true [3 1 4 1 5]
3 true
[5 4 3 1 1]
[7 4 3 1]
1 true 1
```

### Les fonctions d'édition : la règle d'`append`

`Insert`, `Delete`, `Compact` suivent **exactement** la règle d'`append` (niveau 1, leçon 6) :
elles travaillent dans le tableau existant si la capacité le permet, et **rendent** le slice
à utiliser. On écrit donc toujours :

```go
s = slices.Delete(s, i, j)   // jamais slices.Delete(s, i, j) seul
```

Et l'ancien slice ? Mesuré :

```go
s := []int{1, 2, 3, 4, 5}
t := slices.Delete(s, 1, 3)
fmt.Println(t, s)   // [1 4 5] [1 4 5 0 0]
```

`t` et `s` partagent le tableau. Depuis Go 1.22, `Delete` **met à zéro** les cases libérées
(`0 0`) : sans cela, une `[]*Image` garderait des références vers des images supprimées, et
le ramasse-miettes ne pourrait pas les libérer. Mais toute autre variable qui pointait sur le
même tableau voit désormais des zéros. Règle : **après une édition, n'utiliser que le slice
retourné.**

Écrire `slices.Delete(w, 0, 1)` seul, sans `_ =`, compile aussi ; mais `go vet` le signale
(`result of slices.Delete call not used`).

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
)

func main() {
	s := []int{1, 2, 3, 4, 5}
	alias := s[3:] // une autre vue du même tableau

	t := slices.Delete(s, 1, 3)
	fmt.Println(t, s, alias) // les cases libérées sont à zéro, alias le voit aussi

	// Insert réutilise le tableau tant que la capacité suffit…
	t = slices.Insert(t, 1, 9)
	fmt.Println(t, s, cap(t))
	// … et en alloue un autre sinon.
	u := slices.Insert(t, 0, 7, 8, 9)
	u[0] = -1
	fmt.Println(u, s)

	// Ignorer le résultat laisse une longueur fausse.
	w := []string{"a", "b", "c"}
	_ = slices.Delete(w, 0, 1)
	fmt.Printf("%q\n", w)

	// Travailler sur une copie protège l'original.
	orig := []int{1, 2, 3}
	kept := slices.Delete(slices.Clone(orig), 0, 1)
	fmt.Println(orig, kept)
}
```

Sortie :

```
[1 4 5] [1 4 5 0 0] [0 0]
[1 9 4 5] [1 9 4 5 0] 5
[-1 8 9 1 9 4 5] [1 9 4 5 0]
["b" "c" ""]
[1 2 3] [2 3]
```

### Trier : `Sort`, `SortFunc`, et la fonction de comparaison

`slices.Sort` trie tout type `cmp.Ordered`. Pour tout le reste, ou pour un autre ordre,
`slices.SortFunc` prend une fonction de comparaison qui rend un **entier** :

- négatif si `a` vient avant `b` ;
- zéro si équivalents ;
- positif si `a` vient après `b`.

C'est exactement ce que rend `cmp.Compare`. On écrit donc presque toujours :

```go
slices.SortFunc(users, func(a, b User) int {
	return cmp.Compare(a.Age, b.Age)
})
```

**Ne pas écrire `return a.Age - b.Age`** : sur des entiers proches des bornes, la
soustraction déborde (niveau 1, leçon 3) et inverse le signe. `cmp.Compare` ne déborde
jamais.

Pour un ordre **décroissant**, inverser les arguments : `cmp.Compare(b.Age, a.Age)`.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"math"
	"slices"
	"strings"
)

type User struct {
	Name string
	Age  int
}

func byAge(a, b User) int { return cmp.Compare(a.Age, b.Age) }

func main() {
	fmt.Println(cmp.Compare(1, 2), cmp.Compare(2, 2), cmp.Compare(3, 2))

	ns := []float64{3, 1.5, 2}
	slices.Sort(ns)
	fmt.Println(ns)

	users := []User{{"Ada", 36}, {"Alan", 41}, {"Grace", 30}}
	slices.SortFunc(users, byAge)
	fmt.Println(users)
	slices.SortFunc(users, func(a, b User) int { return cmp.Compare(b.Age, a.Age) }) // décroissant
	fmt.Println(users)

	// strings.Compare a déjà la bonne signature.
	words := []string{"go", "c", "rust"}
	slices.SortFunc(words, strings.Compare)
	fmt.Println(words)

	// La soustraction déborde : 1 paraît plus petit que MinInt.
	a, b := 1, math.MinInt
	fmt.Println(a-b < 0, cmp.Compare(a, b))

	// Le même comparateur sert ailleurs.
	fmt.Println(slices.MinFunc(users, byAge).Name, slices.IsSortedFunc(users, byAge))
}
```

Sortie :

```
-1 0 1
[1.5 2 3]
[{Grace 30} {Ada 36} {Alan 41}]
[{Alan 41} {Ada 36} {Grace 30}]
[c go rust]
true 1
Grace false
```

### Plusieurs critères : `cmp.Or`

`cmp.Or` (Go 1.22) rend son premier argument **non nul**. Combiné à `cmp.Compare`, c'est
l'idiome du tri multicritère :

```go
slices.SortFunc(users, func(a, b User) int {
	return cmp.Or(
		cmp.Compare(a.City, b.City),   // d'abord par ville
		cmp.Compare(b.Age, a.Age),     // puis par âge décroissant
		cmp.Compare(a.Name, b.Name),   // enfin par nom
	)
})
```

Le premier critère qui départage gagne. Lisible, sans `if` imbriqués. `cmp.Or` sert aussi
pour les valeurs par défaut : `port := cmp.Or(os.Getenv("PORT"), "8080")`.

Tous les arguments de `cmp.Or` sont évalués, même si le premier suffit : c'est un appel de fonction
ordinaire. Négligeable pour des comparaisons de nombres ; pour un critère coûteux, garder un `if`.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"os"
	"slices"
)

type User struct {
	Name, City string
	Age        int
}

func main() {
	fmt.Println(cmp.Or(0, 0, 3, 5), cmp.Or("", "défaut"), cmp.Or(0, 0))

	users := []User{
		{"Zoé", "Lyon", 30},
		{"Ada", "Paris", 36},
		{"Marc", "Lyon", 41},
		{"Bob", "Lyon", 30},
	}
	slices.SortFunc(users, func(a, b User) int {
		return cmp.Or(
			cmp.Compare(a.City, b.City), // ville croissante
			cmp.Compare(b.Age, a.Age),   // âge décroissant
			cmp.Compare(a.Name, b.Name), // nom croissant : départage tout
		)
	})
	for _, u := range users {
		fmt.Println(u.City, u.Age, u.Name)
	}

	// Valeur par défaut d'un réglage.
	fmt.Println("port", cmp.Or(os.Getenv("DEMO_PORT_ABSENT"), "8080"))
}
```

Sortie :

```
3 défaut 0
Lyon 41 Marc
Lyon 30 Bob
Lyon 30 Zoé
Paris 36 Ada
port 8080
```

### Tri stable

`slices.SortFunc` n'est **pas stable** : deux éléments équivalents peuvent changer d'ordre
relatif. `slices.SortStableFunc` l'est, un peu plus lentement. On a besoin de stabilité quand
on trie successivement sur plusieurs critères, ou quand l'ordre d'origine porte une
information (ordre d'arrivée). Avec `cmp.Or` et un dernier critère discriminant, on s'en passe
généralement.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"slices"
)

type ticket struct {
	arrival  int // ordre d'arrivée
	priority int
}

func byPriority(a, b ticket) int { return cmp.Compare(a.priority, b.priority) }

func main() {
	var queue []ticket
	for i := range 40 {
		queue = append(queue, ticket{arrival: i, priority: i % 2})
	}
	inOrder := func(ts []ticket) bool { // à priorité égale, l'arrivée croît-elle ?
		for i := 1; i < len(ts); i++ {
			if ts[i-1].priority == ts[i].priority && ts[i-1].arrival > ts[i].arrival {
				return false
			}
		}
		return true
	}

	stable := slices.Clone(queue)
	slices.SortStableFunc(stable, byPriority)
	fmt.Println("stable    :", inOrder(stable))

	plain := slices.Clone(queue)
	slices.SortFunc(plain, byPriority)
	fmt.Println("non stable :", inOrder(plain)) // aucune garantie

	total := slices.Clone(queue)
	slices.SortFunc(total, func(a, b ticket) int {
		return cmp.Or(byPriority(a, b), cmp.Compare(a.arrival, b.arrival))
	})
	fmt.Println("ordre total :", inOrder(total)) // plus d'égalité : stabilité inutile
}
```

Sortie :

```
stable    : true
non stable : false
ordre total : true
```

### Les chaînes ne se trient pas « alphabétiquement »

```go
words := []string{"Éclair", "abricot", "Banane", "cerise"}
slices.Sort(words)   // [Banane abricot cerise Éclair]
```

`<` sur des chaînes compare les **octets** : toutes les majuscules ASCII (65–90) précèdent
toutes les minuscules (97–122), et `É` (encodé `0xC3 0x89`) vient après tout l'ASCII. Pour un
tri insensible à la casse, comparer `strings.ToLower` des deux. Pour un vrai tri
**linguistique** (où `é` se range près de `e`), il faut le paquet `golang.org/x/text/collate`
— la bibliothèque standard ne le fait pas.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"slices"
	"strings"
)

func main() {
	words := []string{"Éclair", "abricot", "Banane", "cerise"}

	slices.Sort(words)
	fmt.Println(words)
	fmt.Println("premiers octets :", words[0][0], words[1][0], words[3][0])

	// Sans tenir compte de la casse, avec l'original pour départager.
	slices.SortFunc(words, func(a, b string) int {
		return cmp.Or(
			strings.Compare(strings.ToLower(a), strings.ToLower(b)),
			strings.Compare(a, b),
		)
	})
	fmt.Println(words) // é reste après z : il faudrait x/text/collate
}
```

Sortie :

```
[Banane abricot cerise Éclair]
premiers octets : 66 97 195
[abricot Banane cerise Éclair]
```

### `maps` : moins de fonctions, mêmes principes

| Fonction | Rôle |
|---|---|
| `maps.Clone(m)` | copie **superficielle** ; `Clone(nil)` rend `nil` |
| `maps.Copy(dst, src)` | copie les entrées de `src` dans `dst` (écrase) |
| `maps.Equal(a, b)`, `EqualFunc` | mêmes clés, mêmes valeurs |
| `maps.DeleteFunc(m, f)` | supprime les entrées pour lesquelles `f` est vrai |
| `maps.Keys`, `maps.Values`, `maps.All` | rendent des **itérateurs** — leçon 5 |

« Superficielle » : cloner une `map[string][]int` duplique la table, mais chaque valeur est
un slice qui **partage** son tableau avec l'original. Le tableau *[Copié ou
partagé ?](../../ressources/copie-ou-partage.md)* s'applique entrée par entrée.

Supprimer pendant une boucle `range` sur une map est autorisé en Go, mais `maps.DeleteFunc`
dit l'intention en une ligne.

#### Programme complet

```go
package main

import (
	"fmt"
	"maps"
	"strings"
)

func main() {
	stock := map[string]int{"clavier": 12, "souris": 0, "écran": 3}

	c := maps.Clone(stock)
	c["clavier"] = 99
	fmt.Println(stock["clavier"], c["clavier"]) // tables distinctes

	maps.Copy(c, map[string]int{"souris": 5, "câble": 1}) // écrase souris, ajoute câble
	fmt.Println(c)

	fmt.Println(maps.Equal(stock, c), maps.Equal(stock, maps.Clone(stock)))
	fmt.Println(maps.EqualFunc(
		map[int]string{1: "GO"}, map[int]string{1: "go"},
		func(a, b string) bool { return strings.EqualFold(a, b) },
	))

	maps.DeleteFunc(stock, func(_ string, n int) bool { return n == 0 })
	fmt.Println(stock)

	// Copie superficielle : les slices sont partagés.
	tags := map[string][]string{"go": {"rapide"}}
	t := maps.Clone(tags)
	t["go"][0] = "simple"
	fmt.Println(tags)

	var none map[string]int
	fmt.Println(maps.Clone(none) == nil)
}
```

Sortie :

```
12 99
map[clavier:99 câble:1 souris:5 écran:3]
false true
true
map[clavier:12 écran:3]
map[go:[simple]]
true
```

### `cmp` : trois choses

| | |
|---|---|
| `cmp.Ordered` | la contrainte (leçon 2) |
| `cmp.Compare(a, b) int`, `cmp.Less(a, b) bool` | comparaison à ordre total, NaN compris |
| `cmp.Or(vals...)` | le premier non nul |

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"math"
)

// Ordered : la contrainte.
func Between[T cmp.Ordered](v, lo, hi T) bool {
	return !cmp.Less(v, lo) && !cmp.Less(hi, v)
}

func main() {
	fmt.Println(Between(5, 1, 10), Between("m", "a", "f"))

	fmt.Println(cmp.Compare("a", "b"), cmp.Less("a", "b"))

	// Ordre total : NaN est égal à lui-même et inférieur à tout le reste.
	nan := math.NaN()
	fmt.Println(cmp.Compare(nan, nan), cmp.Less(nan, math.Inf(-1)), nan < math.Inf(-1))

	fmt.Println(cmp.Or(0, 42), cmp.Or("", "", "fin"))
	fmt.Println(cmp.Or(false, true)) // tout type comparable
}
```

Sortie :

```
true false
-1 true
0 true false
42 fin
true
```

### Ce que ces paquets remplacent

| Avant (Go ≤ 1.20) | Maintenant |
|---|---|
| `sort.Slice(s, func(i, j int) bool { … })` | `slices.SortFunc(s, func(a, b T) int { … })` |
| `sort.Ints(s)`, `sort.Strings(s)` | `slices.Sort(s)` |
| `sort.SearchInts` | `slices.BinarySearch` |
| boucle `for` + `==` | `slices.Contains`, `slices.Index` |
| `append([]T(nil), s...)` | `slices.Clone(s)` |
| `append(s[:i], s[i+1:]...)` | `slices.Delete(s, i, i+1)` |
| `reflect.DeepEqual` sur deux slices | `slices.Equal` |

`sort.Slice` passait des **indices** et utilisait la réflexion ; `slices.SortFunc` passe des
**valeurs**, est typé, et plus rapide. Le paquet `sort` n'est pas déprécié, mais tout code
neuf utilise `slices`.

Nuance sur la dernière ligne du tableau : `reflect.DeepEqual` distingue un slice nil d'un slice vide,
`slices.Equal` les considère égaux.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"reflect"
	"slices"
	"sort"
)

func main() {
	type item struct{ price int }
	a := []item{{3}, {1}, {2}}
	b := slices.Clone(a)

	sort.Slice(a, func(i, j int) bool { return a[i].price < a[j].price })            // indices
	slices.SortFunc(b, func(x, y item) int { return cmp.Compare(x.price, y.price) }) // valeurs
	fmt.Println(a, b, slices.Equal(a, b))

	ns, ms := []int{3, 1, 2}, []int{3, 1, 2}
	sort.Ints(ns)
	slices.Sort(ms)

	i := sort.SearchInts(ns, 4) // rend 3 : à l'appelant de vérifier
	j, found := slices.BinarySearch(ms, 4)
	fmt.Println(i, i < len(ns) && ns[i] == 4, j, found)

	old := append([]int(nil), ns...)
	fmt.Println(old, slices.Clone(ns))

	old = append(old[:1], old[2:]...)
	fmt.Println(old, slices.Delete(slices.Clone(ns), 1, 2))

	var none []int
	fmt.Println(reflect.DeepEqual(none, []int{}), slices.Equal(none, []int{}))
}
```

Sortie :

```
[{1} {2} {3}] [{1} {2} {3}] true
3 false 3 false
[1 2 3] [1 2 3]
[1 3] [1 3]
false true
```

### Quand garder la boucle

`slices` ne rend pas les boucles obsolètes. Une boucle reste préférable quand :

- on fait **plusieurs choses** en un passage (compter, filtrer et sommer à la fois) ;
- on a besoin de **s'arrêter** sur une condition complexe ;
- la fonction anonyme passée à `IndexFunc` serait plus longue que la boucle elle-même.

Le critère n'est pas « moins de lignes » mais « intention plus visible ».

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
)

type order struct {
	total int
	paid  bool
}

func main() {
	orders := []order{{120, true}, {80, false}, {300, true}, {45, false}}

	// Trois résultats en un passage : la boucle est la plus claire.
	paid, due, biggest := 0, 0, 0
	for _, o := range orders {
		if o.paid {
			paid++
		} else {
			due += o.total
		}
		biggest = max(biggest, o.total)
	}
	fmt.Println(paid, due, biggest)

	// Arrêt sur une condition cumulée : boucle encore.
	budget, n := 250, 0
	for _, o := range orders {
		if o.total > budget {
			break
		}
		budget -= o.total
		n++
	}
	fmt.Println(n, budget)

	// Une question simple : la fonction dit l'intention.
	fmt.Println(slices.ContainsFunc(orders, func(o order) bool { return !o.paid }))
}
```

Sortie :

```
2 125 300
2 50
true
```

## Exemple

```go
package main

import (
	"cmp"
	"fmt"
	"maps"
	"slices"
	"strings"
)

type Employee struct {
	Name   string
	Team   string
	Salary int
	Skills []string
}

func main() {
	staff := []Employee{
		{"Inès", "back", 52000, []string{"go", "sql"}},
		{"Marc", "front", 48000, []string{"ts"}},
		{"Awa", "back", 61000, []string{"go", "k8s"}},
		{"Zoé", "front", 48000, []string{"ts", "go"}},
		{"Bilal", "back", 52000, []string{"go"}},
	}

	// Tri multicritère : équipe, puis salaire décroissant, puis nom.
	slices.SortFunc(staff, func(a, b Employee) int {
		return cmp.Or(
			cmp.Compare(a.Team, b.Team),
			cmp.Compare(b.Salary, a.Salary),
			cmp.Compare(a.Name, b.Name),
		)
	})
	for _, e := range staff {
		fmt.Printf("%-6s %-5s %d\n", e.Name, e.Team, e.Salary)
	}

	// Recherche par prédicat.
	i := slices.IndexFunc(staff, func(e Employee) bool { return slices.Contains(e.Skills, "k8s") })
	fmt.Println("k8s :", staff[i].Name)

	// Extremum par fonction : MaxFunc rend le PREMIER maximum en cas d'égalité.
	richest := slices.MaxFunc(staff, func(a, b Employee) int { return cmp.Compare(a.Salary, b.Salary) })
	fmt.Println("max :", richest.Name)

	// Supprimer en place les profils sans Go — et ne garder que le slice rendu.
	gophers := slices.DeleteFunc(slices.Clone(staff), func(e Employee) bool {
		return !slices.Contains(e.Skills, "go")
	})
	fmt.Println("gophers :", len(gophers), "sur", len(staff))

	// Compter les compétences, puis supprimer les rares.
	count := map[string]int{}
	for _, e := range staff {
		for _, s := range e.Skills {
			count[s]++
		}
	}
	frequent := maps.Clone(count)
	maps.DeleteFunc(frequent, func(_ string, n int) bool { return n < 2 })
	fmt.Println(count, frequent) // fmt trie les clés de map à l'affichage

	// Dédoublonner : Compact n'enlève que les doublons ADJACENTS, d'où le tri préalable.
	var all []string
	for _, e := range staff {
		all = append(all, e.Skills...)
	}
	slices.Sort(all)
	all = slices.Compact(all)
	fmt.Println(strings.Join(all, ","))

	// Recherche dichotomique dans un slice trié.
	pos, found := slices.BinarySearch(all, "rust")
	fmt.Println(pos, found)
}
```

Sortie :

```
Awa    back  61000
Bilal  back  52000
Inès   back  52000
Marc   front 48000
Zoé    front 48000
k8s : Awa
max : Awa
gophers : 4 sur 5
map[go:4 k8s:1 sql:1 ts:2] map[go:4 ts:2]
go,k8s,sql,ts
2 false
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `cmp.Or(cmp.Compare…, …)` | Trois critères, aucun `if`. Le dernier (le nom) rend l'ordre **total** : la stabilité ne compte plus. |
| `cmp.Compare(b.Salary, a.Salary)` | Arguments inversés = ordre décroissant. |
| `slices.IndexFunc` + `slices.Contains` | Une recherche dans une recherche, sans boucle explicite. On ne vérifie pas `i == -1` ici parce qu'on **sait** que les données contiennent un `k8s` — en vrai code, il le faudrait. |
| `slices.DeleteFunc(slices.Clone(staff), …)` | `DeleteFunc` modifie en place : sans `Clone`, `staff` serait abîmé (et ses dernières cases mises à zéro). |
| `maps.Clone` puis `DeleteFunc` | On garde `count` intact. |
| `slices.Sort` puis `Compact` | `Compact` fonctionne comme la commande `uniq` : seulement les voisins. |
| `BinarySearch` → `2 false` | Pas trouvé : `2` est la position où il **faudrait** insérer `"rust"` pour garder l'ordre. |

## Erreurs fréquentes

1. **Ignorer le résultat** de `Delete`, `Insert`, `Compact` : `slices.Delete(s, 0, 1)` seul ne
   fait pas ce qu'on croit.
2. **Continuer à utiliser l'ancien slice** après une édition : il contient des zéros en fin.
3. **`DeleteFunc` sur les données de l'appelant** sans `Clone` dans une fonction qui n'est
   pas censée les modifier.
4. **`return a - b`** dans une fonction de comparaison : débordement possible.
5. **`Compact` sur un slice non trié** en espérant un dédoublonnage complet.
6. **`BinarySearch` sur un slice non trié** : aucun plantage, juste des réponses fausses.
7. **`slices.Max` sur un slice vide** : panique.
8. **Croire que `maps.Clone` est une copie profonde.**
9. **Trier des chaînes françaises avec `slices.Sort`** et s'étonner de `Éclair` en dernier.

#### Programme complet

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

// keepEven devrait laisser xs intact… et l'abîme.
func keepEven(xs []int) []int {
	return slices.DeleteFunc(xs, func(n int) bool { return n%2 != 0 })
}

func keepEvenSafe(xs []int) []int { return keepEven(slices.Clone(xs)) }

func main() {
	// 2 et 3. Données de l'appelant modifiées.
	data := []int{1, 2, 3, 4}
	fmt.Println(keepEvenSafe(data), data)
	fmt.Println(keepEven(data), data)

	// 5. Compact sans tri.
	fmt.Println(slices.Compact([]int{1, 2, 1, 1}))

	// 6. Recherche dichotomique sur un slice non trié : réponse fausse.
	mess := []int{5, 1, 4, 2, 3}
	_, found := slices.BinarySearch(mess, 5)
	fmt.Println(found, slices.Contains(mess, 5))

	// 7. Max d'un slice vide : panique. Tester d'abord.
	var none []int
	if len(none) > 0 {
		fmt.Println(slices.Max(none))
	}
	defer func() { fmt.Println("panique :", recover()) }()

	// 8. Copie superficielle.
	m := map[string][]int{"a": {1}}
	maps.Clone(m)["a"][0] = 99
	fmt.Println(m)

	_ = slices.Max(none)
}
```

Sortie :

```
[2 4] [1 2 3 4]
[2 4] [2 4 0 0]
[1 2 1]
false true
map[a:[99]]
panique : slices.Max: empty list
```

## Bonnes pratiques Go

- `slices` et `maps` dans tout code neuf ; `sort` seulement pour maintenir l'existant.
- `cmp.Compare` dans toutes les fonctions de comparaison ; `cmp.Or` pour enchaîner les critères.
- Toujours **réaffecter** le résultat d'une fonction d'édition.
- Signature `func F[S ~[]E, E any](s S) S` quand on écrit soi-même une fonction qui rend un slice.
- Une boucle quand elle est plus claire que la composition de trois fonctions.
- Lire le code source de `slices` (`go doc -src slices.Compact`) : c'est court et instructif.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"slices"
	"strings"
)

type Tags []string

// Normalize rend les étiquettes distinctes, en minuscules et triées, sans toucher à tags.
// S ~[]E rend à l'appelant SON type de slice.
func Normalize[S ~[]E, E ~string](tags S) S {
	out := make(S, 0, len(tags))
	for _, t := range tags {
		if t = E(strings.ToLower(string(t))); !slices.Contains(out, t) {
			out = append(out, t)
		}
	}
	slices.Sort(out)
	return out
}

type book struct {
	title string
	year  int
}

func main() {
	tags := Tags{"Go", "sql", "GO"}
	n := Normalize(tags)
	fmt.Printf("%T %v (origine : %v)\n", n, n, tags)

	books := []book{{"B", 2015}, {"A", 2015}, {"C", 1999}}
	slices.SortFunc(books, func(a, b book) int {
		return cmp.Or(cmp.Compare(b.year, a.year), cmp.Compare(a.title, b.title))
	})
	books = slices.Insert(books, 1, book{"D", 2015}) // toujours réaffecter
	fmt.Println(books)
}
```

Sortie :

```
main.Tags [go sql] (origine : [Go sql GO])
[{A 2015} {D 2015} {B 2015} {C 1999}]
```

## Ce que je dois retenir

- `slices` : recherche, tri, édition, copie ; `maps` : clone, copie, égalité, suppression ;
  `cmp` : `Compare`, `Less`, `Or`, `Ordered`.
- Les fonctions d'édition suivent la règle d'`append` : **réaffecter**, et ne plus toucher l'ancien slice.
- `slices.Delete` remet à zéro les cases libérées (Go 1.22+).
- Comparateur : négatif / zéro / positif, écrit avec `cmp.Compare`, enchaîné avec `cmp.Or`.
- `S ~[]E` préserve le type défini de l'appelant.
- `Compact` = voisins seulement ; `BinarySearch` = slice trié seulement.
- Le tri de chaînes est un tri d'**octets**.

---

🧵 **Fil rouge :** `slices.Clone`, `maps.Clone` et l'ancien slice après `Delete` sont trois nouvelles lignes pour *[Copié ou partagé ?](../../ressources/copie-ou-partage.md)*.

➡️ [Exercices](exercices.md)
