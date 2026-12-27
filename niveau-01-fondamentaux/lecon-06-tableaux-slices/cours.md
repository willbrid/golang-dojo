# Leçon 6 — Tableaux et slices

> **La leçon la plus importante du niveau 1.** Les slices sont partout en Go, et leur
> mécanique — partage d'un tableau sous-jacent — est la première source de bugs subtils
> chez les débutants. À lire deux fois.

## Objectifs

1. Distinguer un **tableau** (`[5]int`) d'un **slice** (`[]int`) et savoir lequel utiliser.
2. Expliquer les trois champs d'un slice : pointeur, longueur, capacité.
3. Prédire le comportement d'`append` — quand il réalloue et quand il écrase.
4. Reconnaître les trois pièges classiques : aliasing, sous-slice, capture de mémoire.

## Explication

### Le tableau : taille fixe, valeur copiable

```go
var a [5]int              // [0 0 0 0 0]
b := [3]string{"x", "y", "z"}
c := [...]int{1, 2, 3}    // taille déduite : [3]int
```

**La taille fait partie du type.** `[3]int` et `[4]int` sont deux types différents, aussi
incompatibles que `int` et `string`. Un tableau est une **valeur** : l'affecter ou le
passer à une fonction **copie tous ses éléments**.

```go
x := [3]int{1, 2, 3}
y := x        // COPIE complète
y[0] = 99
fmt.Println(x[0], y[0])   // 1 99
```

En pratique, on utilise rarement des tableaux directement : ils servent de support aux
slices, et pour des tailles fixes connues (`[32]byte` pour un hash, `[16]byte` pour un UUID).

#### Programme complet

```go
package main

import "fmt"

// reset reçoit une COPIE du tableau : l'original de l'appelant ne change pas.
func reset(a [3]int) {
	a[0] = 0
	fmt.Println("dans reset :", a)
}

func main() {
	var a [5]int
	b := [3]string{"x", "y", "z"}
	c := [...]int{1, 2, 3}          // taille déduite
	d := [5]int{1: 10, 4: 40}       // indices donnés : les autres valent 0
	fmt.Println(a, b, c, d, len(d)) // len d'un tableau fait partie de son type

	// Une valeur : l'affectation et l'appel copient tout.
	x := [3]int{1, 2, 3}
	y := x
	y[0] = 99
	fmt.Println(x, y)
	reset(x)
	fmt.Println("après      :", x)

	// Comparable, puisque ses éléments le sont.
	fmt.Println(x == [3]int{1, 2, 3}, x == y)

	// La taille fait partie du type.
	fmt.Printf("%T %T\n", c, d)
	// c = [4]int{1, 2, 3, 4} // ERREUR : cannot use [4]int{…} (value of type [4]int) as [3]int value in assignment
	// fmt.Println(c[3]) // ERREUR : invalid argument: index 3 out of bounds [0:3]
}
```

Sortie :

```
[0 0 0 0 0] [x y z] [1 2 3] [0 10 0 0 40] 5
[1 2 3] [99 2 3]
dans reset : [0 2 3]
après      : [1 2 3]
true false
[3]int [5]int
```

### Le slice : une vue sur un tableau

Un slice n'est **pas** un tableau dynamique : c'est une **fenêtre** sur un tableau
sous-jacent. En interne, c'est une structure de trois champs :

```
type slice struct {
	ptr *T    // pointeur vers le premier élément visible
	len int   // nombre d'éléments visibles
	cap int   // nombre d'éléments disponibles à partir de ptr
}
```

```go
s := []int{1, 2, 3}                  // len=3 cap=3
s2 := make([]int, 3)                 // [0 0 0]      len=3 cap=3
s3 := make([]int, 0, 10)             // []           len=0 cap=10
var s4 []int                         // nil          len=0 cap=0
```

`len` = ce qu'on voit. `cap` = ce qu'on peut atteindre sans réallouer.

Le slice `nil` mérite une note : il est **parfaitement utilisable**. `len(nil slice)` vaut
0, `range` dessus ne fait rien, `append` fonctionne. `var s []int` est donc l'idiome
préféré à `s := []int{}` — même comportement, moins à lire. (Ni l'un ni l'autre n'alloue de
tableau.) Seule différence observable : `s == nil` est vrai pour l'un, faux pour l'autre (et l'encodage JSON produit
`null` au lieu de `[]`).

#### Programme complet

```go
package main

import "fmt"

func show(name string, s []int) {
	fmt.Printf("%-3s %v len=%d cap=%d nil=%v\n", name, s, len(s), cap(s), s == nil)
}

func main() {
	show("s1", []int{1, 2, 3})
	show("s2", make([]int, 3))
	show("s3", make([]int, 0, 10))
	var s4 []int
	show("s4", s4)
	show("s5", []int{})

	// Le slice nil s'utilise tel quel.
	for range s4 {
		fmt.Println("jamais affiché")
	}
	s4 = append(s4, 7)
	show("s4", s4)

	// Un slice est une fenêtre sur un tableau : modifier l'un se voit dans l'autre.
	arr := [4]int{10, 20, 30, 40}
	view := arr[:]
	view[1] = 99
	fmt.Println(arr, view)

	// Le passer à une fonction copie le descripteur, pas les éléments.
	double(view)
	fmt.Println(arr)

	// range donne l'indice et une COPIE de l'élément.
	for i, v := range view {
		v++         // sans effet sur view
		view[i] = i // modifie view
		_ = v
	}
	fmt.Println(view)
}

func double(s []int) {
	for i := range s {
		s[i] *= 2
	}
}
```

Sortie :

```
s1  [1 2 3] len=3 cap=3 nil=false
s2  [0 0 0] len=3 cap=3 nil=false
s3  [] len=0 cap=10 nil=false
s4  [] len=0 cap=0 nil=true
s5  [] len=0 cap=0 nil=false
s4  [7] len=1 cap=1 nil=false
[10 99 30 40] [10 99 30 40]
[20 198 60 80]
[0 1 2 3]
```

### Découper : `s[low:high]`

```go
s := []int{0, 1, 2, 3, 4, 5}
fmt.Println(s[1:4])    // [1 2 3]  — high est EXCLU
fmt.Println(s[:3])     // [0 1 2]
fmt.Println(s[3:])     // [3 4 5]
fmt.Println(s[:])      // tout
```

**Un sous-slice ne copie rien.** Il crée un nouveau descripteur qui pointe dans le **même**
tableau. Ce qui donne le premier piège :

```go
s := []int{0, 1, 2, 3, 4, 5}
part := s[1:3]         // [1 2]
part[0] = 99
fmt.Println(s)         // [0 99 2 3 4 5]  ← s est modifié !
```

C'est l'**aliasing**. Ce n'est pas un bug de Go : c'est le principe même du slice, et c'est
ce qui rend `s[i+1:]` gratuit dans une boucle. Mais il faut le savoir.

Détail à connaître : `s[1:3]` a `len=2` mais `cap=5` — la capacité va du début de la
fenêtre jusqu'à la fin du tableau sous-jacent. C'est ce qui rend le piège d'`append`
possible (plus bas).

#### Programme complet

```go
package main

import "fmt"

func main() {
	s := []int{0, 1, 2, 3, 4, 5}
	fmt.Println(s[1:4], s[:3], s[3:], s[:])

	// len = high-low, cap = cap(s)-low
	part := s[1:3]
	fmt.Println(len(part), cap(part))

	// Aliasing : le même tableau sous les deux noms
	part[0] = 99
	fmt.Println(s, part)

	// On peut « rouvrir » la fenêtre jusqu'à la capacité.
	fmt.Println(part[:5])

	// Deux fenêtres qui se recouvrent partagent les éléments communs.
	left, right := s[:4], s[2:]
	left[3] = -3
	fmt.Println(right)

	// Consommer un slice par le début : aucune copie.
	for rest := s; len(rest) > 0; rest = rest[1:] {
		fmt.Print(rest[0], " ")
	}
	fmt.Println()

	// Hors de la capacité : panique (ici rattrapée ; voir niveau 2, leçon 7).
	defer func() { fmt.Println("panique :", recover()) }()
	n := 10
	fmt.Println(s[:n])
}
```

Sortie :

```
[1 2 3] [0 1 2] [3 4 5] [0 1 2 3 4 5]
2 5
[0 99 2 3 4 5] [99 2]
[99 2 3 4 5]
[2 -3 4 5]
0 99 2 -3 4 5 
panique : runtime error: slice bounds out of range [:10] with capacity 6
```

### `append` : le cœur du sujet

```go
s := make([]int, 0, 2)     // len=0 cap=2
s = append(s, 1)           // len=1 cap=2 — écrit dans le tableau existant
s = append(s, 2)           // len=2 cap=2
s = append(s, 3)           // len=3 cap=4 — PLUS DE PLACE : nouveau tableau, copie
```

Règle : si `len < cap`, `append` écrit sur place. Sinon il **alloue un nouveau tableau,
copie les éléments**, et retourne un slice pointant vers ce nouveau tableau.

D'où l'obligation absolue de réaffecter :

```go
append(s, 1)         // ← ERREUR de compilation : append(s, 1) … is not used
s = append(s, 1)     // ← correct
```

La croissance est amortie : historiquement le double sous 256 éléments, puis ~1,25× ; les
détails exacts sont un choix d'implémentation, **jamais garanti par la spécification**. Ne
jamais écrire de code qui en dépend.

**Le piège d'`append` sur un sous-slice** — celui qui coûte des heures de débogage :

```go
s := []int{0, 1, 2, 3, 4, 5}
part := s[1:3]              // len=2 cap=5
part = append(part, 99)     // len < cap → écrit DANS s !
fmt.Println(s)              // [0 1 2 99 4 5]  ← s[3] écrasé
```

La parade est le **slice à trois indices**, `s[low:high:max]`, qui borne la capacité :

```go
part := s[1:3:3]            // len=2 cap=2
part = append(part, 99)     // cap atteinte → réalloue, s est intact
```

À utiliser dès qu'on retourne un sous-slice depuis une fonction : c'est la différence entre
« ça fonctionne » et « c'est correct ».

#### Programme complet

```go
package main

import "fmt"

func show(name string, s []int) {
	fmt.Printf("%-7s %v len=%d cap=%d\n", name, s, len(s), cap(s))
}

func main() {
	s := make([]int, 0, 2)
	s = append(s, 1)
	s = append(s, 2)
	full := s        // même tableau que s
	s = append(s, 3) // plus de place : nouveau tableau
	s[0] = 100
	show("s", s)
	show("full", full) // l'ancien tableau n'a pas changé

	// append(s, 4) // ERREUR : append(s, 4) (value of type []int) is not used

	// Plusieurs valeurs, ou un slice entier avec « ... »
	s = append(s, 4, 5)
	s = append(s, []int{6, 7}...)
	show("s", s)

	// Le piège : append sur un sous-slice qui a de la capacité
	base := []int{0, 1, 2, 3, 4, 5}
	part := base[1:3]
	part = append(part, 99)
	show("base", base) // base[3] écrasé
	show("part", part)

	// La parade : borner la capacité avec le troisième indice
	base = []int{0, 1, 2, 3, 4, 5}
	part = base[1:3:3]
	show("part", part)
	part = append(part, 99)
	show("base", base) // intact
	fmt.Println("séparés :", &part[0] != &base[1])
}
```

Sortie :

```
s       [100 2 3] len=3 cap=4
full    [1 2] len=2 cap=2
s       [100 2 3 4 5 6 7] len=7 cap=8
base    [0 1 2 99 4 5] len=6 cap=6
part    [1 2 99] len=3 cap=5
part    [1 2] len=2 cap=2
base    [0 1 2 3 4 5] len=6 cap=6
séparés : true
```

### `copy` : quand on veut vraiment dupliquer

```go
dst := make([]int, len(src))
n := copy(dst, src)          // retourne le nombre d'éléments copiés = min(len(dst), len(src))
```

`copy` ne redimensionne jamais la destination. Oublier de l'allouer à la bonne taille
(`var dst []int` puis `copy(dst, src)`) copie **zéro** élément, sans erreur : bug silencieux
classique.

Depuis Go 1.21, `slices.Clone(src)` fait la même chose plus lisiblement.

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
)

func main() {
	src := []int{1, 2, 3}

	dst := make([]int, len(src))
	n := copy(dst, src)
	dst[0] = 99
	fmt.Println(n, src, dst)

	// Destination trop courte : on ne copie que ce qui tient.
	short := make([]int, 2)
	fmt.Println(copy(short, src), short)

	// Destination nil : zéro élément, sans erreur.
	var empty []int
	fmt.Println(copy(empty, src), empty)

	// La forme moderne
	clone := slices.Clone(src)
	clone[1] = -1
	fmt.Println(src, clone)

	// copy accepte des zones qui se recouvrent : décaler vers la droite est sûr.
	s := []int{1, 2, 3, 4, 0}
	copy(s[1:], s)
	fmt.Println(s)

	// Et une chaîne vers un slice d'octets.
	b := make([]byte, 5)
	copy(b, "salut !")
	fmt.Println(string(b))
}
```

Sortie :

```
3 [1 2 3] [99 2 3]
2 [1 2]
0 []
[1 2 3] [1 -1 3]
[1 1 2 3 4]
salut
```

### La fuite de mémoire par sous-slice

```go
func firstBytes(data []byte) []byte {
	return data[:10]     // garde en vie TOUT le tableau de 100 Mo
}
```

Le sous-slice pointe dans le grand tableau : tant qu'il est vivant, le ramasse-miettes ne
peut rien libérer. Pour un gros tableau, il faut copier : `return slices.Clone(data[:10])`.
Ce cas est réel et se rencontre en production (parsing de gros fichiers, buffers réseau).

Le programme mesure la mémoire encore utilisée une fois le gros tampon abandonné. `runtime.KeepAlive`
garantit que le petit slice est toujours vivant au moment de la mesure ; sans lui, le compilateur
pourrait le considérer comme inutile et fausser le résultat.

#### Programme complet

```go
package main

import (
	"fmt"
	"runtime"
	"slices"
)

func headLeaky(data []byte) []byte { return data[:10] }

func headCopy(data []byte) []byte { return slices.Clone(data[:10]) }

// heapMB renvoie la mémoire vivante, en mégaoctets entiers.
func heapMB() uint64 {
	runtime.GC()
	var m runtime.MemStats
	runtime.ReadMemStats(&m)
	return m.HeapAlloc / 1_000_000
}

func main() {
	data := make([]byte, 100_000_000)
	head := headLeaky(data)
	data = nil
	fmt.Println("sous-slice :", len(head), "octets utiles,", heapMB(), "Mo retenus, cap", cap(head))
	runtime.KeepAlive(head)

	data = make([]byte, 100_000_000)
	head = headCopy(data)
	data = nil
	fmt.Println("copie      :", len(head), "octets utiles,", heapMB(), "Mo retenus")
	runtime.KeepAlive(head)
}
```

Sortie :

```
sous-slice : 10 octets utiles, 100 Mo retenus, cap 100000000
copie      : 10 octets utiles, 0 Mo retenus
```

### La stdlib moderne : le paquet `slices` (Go 1.21+)

```go
slices.Contains(s, 3)          slices.Sort(s)
slices.Index(s, 3)             slices.SortFunc(s, cmp)
slices.Reverse(s)              slices.Max(s) / slices.Min(s)
slices.Equal(a, b)             slices.Clone(s)
slices.Insert(s, i, vals...)   slices.Delete(s, i, j)
slices.BinarySearch(s, v)      slices.Compact(s)   // retire les doublons ADJACENTS
```

Avant Go 1.21 il fallait tout écrire à la main ou passer par `sort.Slice`. Beaucoup de code
et de tutoriels en ligne datent d'avant : **connaître `slices` est un marqueur de code
moderne**. On y reviendra au niveau 3 (ces fonctions sont génériques).

Trois précautions : `BinarySearch` suppose un slice **trié** ; `Insert`, `Delete` et `Compact`
retournent le nouveau slice, à réaffecter comme avec `append` ; `Max` et `Min` **paniquent** sur un
slice vide.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"slices"
)

// byLength compare deux mots par longueur, puis par ordre alphabétique.
func byLength(a, b string) int {
	return cmp.Or(cmp.Compare(len(a), len(b)), cmp.Compare(a, b))
}

func main() {
	s := []int{3, 1, 2, 3}
	fmt.Println(slices.Contains(s, 3), slices.Index(s, 3), slices.Index(s, 9))
	fmt.Println(slices.Max(s), slices.Min(s))

	c := slices.Clone(s)
	slices.Sort(c) // trie sur place
	fmt.Println(s, c, slices.Equal(s, c))
	slices.Reverse(c)
	fmt.Println(c)

	slices.Sort(c)
	fmt.Println(slices.BinarySearch(c, 2)) // indice, trouvé
	fmt.Println(slices.BinarySearch(c, 9)) // indice où l'insérer, absent

	c = slices.Insert(c, 1, 10, 11)
	fmt.Println(c)
	c = slices.Delete(c, 1, 3) // supprime les indices 1 et 2
	fmt.Println(c)
	fmt.Println(slices.Compact(c)) // doublons adjacents
	fmt.Println(slices.Compact([]int{1, 2, 1}))

	words := []string{"poire", "kiwi", "fraise", "noix"}
	slices.SortFunc(words, byLength)
	fmt.Println(words)
}
```

Sortie :

```
true 0 -1
3 1
[3 1 2 3] [1 2 3 3] false
[3 3 2 1]
1 true
4 false
[1 10 11 2 3 3]
[1 2 3 3]
[1 2 3]
[1 2 1]
[kiwi noix poire fraise]
```

## Exemple

Aucune fonction passée en paramètre ici : les types fonction arrivent à la leçon 11.

```go
package main

import (
	"fmt"
	"slices"
)

// Evens retourne un NOUVEAU slice avec les nombres pairs.
// L'original n'est jamais modifié : contrat explicite et sans surprise.
func Evens(nums []int) []int {
	out := make([]int, 0, len(nums)) // préallocation : une seule allocation
	for _, n := range nums {
		if n%2 == 0 {
			out = append(out, n)
		}
	}
	return out
}

// EvensInPlace filtre SANS allouer, en réutilisant le tableau sous-jacent.
// Attention : l'appelant perd l'original. Le nom doit le dire.
func EvensInPlace(nums []int) []int {
	out := nums[:0] // len=0, même tableau, même capacité
	for _, n := range nums {
		if n%2 == 0 {
			out = append(out, n)
		}
	}
	return out
}

func describe(label string, s []int) {
	fmt.Printf("%-14s %v len=%d cap=%d\n", label, s, len(s), cap(s))
}

func main() {
	base := []int{1, 2, 3, 4, 5, 6}
	describe("base", base)

	even := Evens(base)
	describe("even", even)
	describe("base après", base) // inchangé

	// Aliasing : le sous-slice partage la mémoire
	window := base[1:3]
	describe("window", window) // cap = 5, pas 2 !
	window[0] = 99
	describe("base modifié", base)

	// Le piège d'append sur un sous-slice
	part := base[1:3]
	part = append(part, 42) // len(2) < cap(5) : écrit DANS base
	describe("part", part)
	describe("base écrasé", base)

	// La parade : borner la capacité, ou copier franchement
	safe := slices.Clone(base[1:3])
	safe[0] = -1
	describe("safe", safe)
	describe("base intact", base)

	bounded := base[1:3:3]       // len=2 cap=2
	bounded = append(bounded, 7) // capacité atteinte → réalloue
	describe("bounded", bounded)
	describe("base intact", base)

	// EvensInPlace DÉTRUIT son entrée : à n'utiliser qu'en connaissance de cause
	scratch := []int{1, 2, 3, 4, 5, 6}
	describe("in place", EvensInPlace(scratch))
	describe("scratch", scratch) // les premiers éléments ont été réécrits
}
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `make([]int, 0, len(nums))` | `len=0`, `cap` suffisante : `append` ne réallouera jamais. Sur un million d'éléments, l'écart est mesurable. |
| `base[1:3:3]` | Le troisième indice **borne la capacité** : `append` est alors forcé de réallouer, et l'original est protégé. |
| `out := nums[:0]` | Astuce idiomatique : longueur nulle, même tableau. On réécrit par-dessus l'original en le parcourant — c'est sûr car on n'écrit jamais plus loin qu'on n'a lu. |
| `cap(window)` = 5 | La capacité s'étend jusqu'à la fin du tableau sous-jacent, pas jusqu'à la fin de la fenêtre. |
| `slices.Clone` | Copie explicite : l'appelant est protégé. |
| Nommage `EvensInPlace` | Une fonction qui modifie son argument **doit** le dire dans son nom. Contrat implicite = bug futur. |
| `scratch` après l'appel | L'entrée est réécrite sur place : c'est le prix de l'absence d'allocation. |

## Erreurs fréquentes

1. **Oublier `s = append(s, x)`.** `append(s, x)` seul ne compile pas ; affecter le résultat à une **autre** variable (`t := append(s, x)`) compile, et laisse `s` à son ancienne longueur.
2. **Croire qu'un sous-slice copie.** Il partage. Toujours.
3. **`append` sur un sous-slice** qui écrase les éléments suivants de l'original. Parade : `s[a:b:b]`.
4. **`copy(dst, src)` avec `dst` non alloué** : copie 0 élément, silencieusement.
5. **Retourner `data[:n]` d'un gros buffer** : empêche le GC de libérer le reste.
6. **Comparer deux slices avec `==`** : ne compile pas (sauf contre `nil`). Utiliser `slices.Equal`.
7. **`s := []int{}` par réflexe** : préférer `var s []int`, la forme recommandée par les *Go Code Review Comments* — sauf si l'on tient au `[]` en JSON.
8. **Modifier un slice pendant un `range`** : la longueur est figée au début de la boucle.
9. **Utiliser un tableau `[N]int` en paramètre de fonction** : copie complète à chaque appel. Passer un slice.

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
)

func addOne(s []int) { s = append(s, 1) } // le résultat ne remonte pas à l'appelant

func addOneOK(s []int) []int { return append(s, 1) }

func main() {
	// 1. Le résultat d'append doit revenir jusqu'à la bonne variable.
	var s []int
	addOne(s)
	fmt.Println(len(s))
	s = addOneOK(s)
	fmt.Println(len(s))

	// 6. Pas de == entre slices
	a, b := []int{1, 2}, []int{1, 2}
	// fmt.Println(a == b) // ERREUR : invalid operation: a == b (slice can only be compared to nil)
	fmt.Println(slices.Equal(a, b), slices.Equal([]int{}, nil)) // un slice nil et un slice vide sont « égaux »

	// 8. range fixe la longueur au départ : ajouter pendant le parcours ne l'allonge pas.
	turns := 0
	for _, v := range a {
		a = append(a, v*10)
		turns++
	}
	fmt.Println(turns, a)

	// Supprimer en parcourant vers l'avant saute des éléments ; filtrer est plus sûr.
	nums := []int{2, 4, 5, 6}
	for i := 0; i < len(nums); i++ {
		if nums[i]%2 == 0 {
			nums = slices.Delete(nums, i, i+1) // le suivant prend la place i… et sera sauté
		}
	}
	fmt.Println(nums) // le 4 est resté

	nums = []int{2, 4, 5, 6}
	odd := nums[:0]
	for _, n := range nums {
		if n%2 != 0 {
			odd = append(odd, n)
		}
	}
	fmt.Println(odd)
}
```

Sortie :

```
0
1
true true
2 [1 2 10 20]
[4 5]
[5]
```

## Bonnes pratiques Go

- **Slice par défaut**, tableau seulement pour une taille fixe imposée par le domaine.
- `var s []T` plutôt que `s := []T{}`.
- **Préallouer** avec `make([]T, 0, n)` dès que la taille finale est connue ou estimable.
- Documenter si une fonction modifie son slice d'entrée — ou, mieux, ne pas le faire.
- `s[a:b:b]` quand on retourne une vue sur un slice qu'on ne contrôle pas.
- Utiliser le paquet `slices` plutôt que de réécrire `Contains`, `Index` ou un tri.
- Ne jamais dépendre du facteur de croissance d'`append` : il n'est pas spécifié.

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
)

// Squares retourne un nouveau slice ; nums n'est pas modifié.
func Squares(nums []int) []int {
	out := make([]int, 0, len(nums)) // taille finale connue : une seule allocation
	for _, n := range nums {
		out = append(out, n*n)
	}
	return out
}

// Firsts retourne une vue sur les n premiers éléments, à capacité bornée :
// un append de l'appelant ne peut pas écraser la suite de s.
func Firsts(s []int, n int) []int {
	n = min(n, len(s))
	return s[:n:n]
}

func main() {
	nums := []int{4, 2, 3}
	fmt.Println(Squares(nums), nums)

	top := append(Firsts(nums, 2), 100)
	fmt.Println(top, nums)

	// Ni boucle ni tri à la main.
	sorted := slices.Sorted(slices.Values(nums)) // un nouveau slice trié (itérateurs : niveau 3)
	fmt.Println(sorted, nums, slices.Contains(nums, 3))

	var none []int // le slice « vide » idiomatique
	fmt.Println(len(Squares(none)))
}
```

Sortie :

```
[16 4 9] [4 2 3]
[4 2 100] [4 2 3]
[2 3 4] [4 2 3] true
0
```

## Ce que je dois retenir

- Un tableau est une **valeur de taille fixe** qui se copie ; sa taille fait partie de son type.
- Un slice est une **vue** {pointeur, len, cap} sur un tableau sous-jacent.
- **Découper ne copie jamais.** Le partage de mémoire est le comportement normal.
- `append` écrit sur place si `len < cap`, sinon **réalloue et copie** → toujours réaffecter.
- `cap` d'un sous-slice s'étend jusqu'à la **fin du tableau**, d'où le piège d'`append`.
- `s[low:high:max]` borne la capacité ; `slices.Clone` copie franchement.
- Un slice `nil` est utilisable : `len`, `range`, `append` fonctionnent dessus.

🧵 **Fil rouge :** cette leçon ajoute une ligne au tableau *[Copié ou partagé ?](../../ressources/copie-ou-partage.md)* — c'est le moment de le relire.

➡️ [Exercices](exercices.md)
