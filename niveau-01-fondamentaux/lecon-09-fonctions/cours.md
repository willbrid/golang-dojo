# Leçon 9 — Fonctions

## Objectifs

1. Déclarer des fonctions et comprendre que **tout est passé par valeur** en Go.
2. Utiliser les retours multiples et les résultats nommés à bon escient.
3. Écrire des fonctions variadiques et connaître leur piège.
4. Maîtriser la portée lexicale et le masquage (*shadowing*).

## Explication

### Signature : le nom avant le type

```go
func add(a int, b int) int       { return a + b }
func add(a, b int) int           { return a + b }   // types groupés
func divmod(a, b int) (int, int) { return a / b, a % b }
func greet(msg string)           { fmt.Println(msg) }  // aucun résultat
```

Le nom précède le type (`a int`, pas `int a`) : c'est l'inverse du C, et c'est délibéré —
une déclaration se lit de gauche à droite, y compris pour les types complexes.

Quelques faits :
- Pas de **surcharge** : deux fonctions ne peuvent pas partager un nom dans un package.
  C'est volontaire — savoir quelle fonction est appelée ne demande jamais de résoudre une
  surcharge mentalement.
- Pas d'**arguments par défaut**, pas d'arguments nommés à l'appel. L'équivalent idiomatique
  est le patron « options fonctionnelles », vu au niveau 3.
- La **récursivité** fonctionne normalement ; la pile d'une goroutine démarre petite (quelques Ko)
  et grandit dynamiquement, donc une récursion profonde est possible — jusqu'à une limite
  d'1 Go par défaut sur un système 64 bits, au-delà de laquelle le programme s'arrête sur `stack overflow`.

#### Programme complet

```go
package main

import "fmt"

func add(a, b int) int           { return a + b }
func divmod(a, b int) (int, int) { return a / b, a % b }
func greet(msg string)           { fmt.Println(msg) } // aucun résultat

// Pas de surcharge : une autre opération, même voisine, porte un autre nom.
func addFloats(a, b float64) float64 { return a + b }

// Pas d'arguments par défaut : une seconde fonction porte la valeur habituelle.
func indent(s string) string            { return indentWith(s, 2) }
func indentWith(s string, n int) string { return fmt.Sprintf("%*s%s", n, "", s) }

// Récursive : elle s'appelle elle-même, sur un problème plus petit.
func factorial(n int) int {
	if n <= 1 {
		return 1
	}
	return n * factorial(n-1)
}

// depth descend n fois, pour montrer que la pile grandit à la demande.
func depth(n int) int {
	if n == 0 {
		return 0
	}
	return 1 + depth(n-1)
}

func main() {
	fmt.Println(add(2, 3), addFloats(0.5, 0.25))
	fmt.Println(divmod(17, 5))
	greet("bonjour")
	// x := greet("bonjour") // ERREUR : greet("bonjour") (no value) used as value
	fmt.Printf("%q %q\n", indent("a"), indentWith("a", 4))
	fmt.Println(factorial(10), depth(1_000_000))
}
```

Sortie :

```
5 0.75
3 2
bonjour
"  a" "    a"
3628800 1000000
```

### Tout est passé par valeur

Les arguments sont **copiés**. Copier un `int` est gratuit ; copier une struct de 200 octets
ne l'est pas.

```go
func double(n int) { n *= 2 }   // modifie une copie : sans effet chez l'appelant
```

Cas particulier essentiel : slices, maps et channels contiennent un **pointeur interne**.
Les copier duplique leur descripteur (quelques mots machine), pas leur contenu :

```go
func fill(s []int)              { s[0] = 99 }        // VISIBLE par l'appelant
func grow(s []int)              { s = append(s, 1) } // invisible : réaffecte la copie locale
func setKey(m map[string]int)   { m["k"] = 1 }       // VISIBLE
```

La distinction est celle de la leçon 6 : modifier le **contenu** partagé est visible,
remplacer le **descripteur** ne l'est pas. Les pointeurs (niveau 2) complètent le tableau.

#### Programme complet

```go
package main

import "fmt"

func double(n int)            { n *= 2; fmt.Println("dans double :", n) }
func fill(s []int)            { s[0] = 99 }
func grow(s []int)            { s = append(s, 1); fmt.Println("dans grow   :", s) }
func setKey(m map[string]int) { m["k"] = 1 }
func zero(a [3]int)           { a[0] = 0; fmt.Println("dans zero   :", a) }

// La façon idiomatique de « modifier » : retourner la nouvelle valeur.
func doubled(n int) int      { return n * 2 }
func appended(s []int) []int { return append(s, 1) }

func main() {
	n := 21
	double(n)
	fmt.Println("après       :", n)

	s := []int{1, 2, 3}
	fill(s)
	grow(s)
	fmt.Println("après       :", s) // 99 : visible ; le 1 ajouté : non

	a := [3]int{1, 2, 3}
	zero(a) // un tableau, lui, est copié en entier
	fmt.Println("après       :", a)

	m := map[string]int{}
	setKey(m)
	fmt.Println("map         :", m)

	n = doubled(n)
	s = appended(s)
	fmt.Println(n, s)
}
```

Sortie :

```
dans double : 42
après       : 21
dans grow   : [99 2 3 1]
après       : [99 2 3]
dans zero   : [0 2 3]
après       : [1 2 3]
map         : map[k:1]
42 [99 2 3 1]
```

### Retours multiples

```go
func divmod(a, b int) (int, int) {
	return a / b, a % b
}
q, r := divmod(17, 5)     // 3, 2
q, _ = divmod(17, 5)      // le « trou noir » _ ignore explicitement le second
```

Go autorise autant de résultats qu'on veut. Deux idiomes s'appuient dessus :

- **`(T, bool)`** — « valeur, présente ? ». C'est ce que produit `v, ok := m[k]` (leçon 7).
  On l'utilise quand l'absence est un cas **normal**, pas une anomalie.
- **`(T, error)`** — « valeur, ce qui a échoué ». C'est la convention centrale de Go, et
  elle remplace les exceptions. Elle fait l'objet de la **leçon 10**, juste après celle-ci.

Convention absolue : quand il y a une erreur, elle est **le dernier résultat**.

Au-delà de trois résultats, une struct nommée devient plus lisible qu'une liste de valeurs
anonymes — et elle survit mieux aux évolutions.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

func divmod(a, b int) (int, int) { return a / b, a % b }

// Absence normale : (T, bool)
func firstEven(nums []int) (int, bool) {
	for _, n := range nums {
		if n%2 == 0 {
			return n, true
		}
	}
	return 0, false
}

// Échec possible : (T, error), l'erreur en dernier (leçon 10)
func safeDiv(a, b int) (int, error) {
	if b == 0 {
		return 0, errors.New("division par zéro")
	}
	return a / b, nil
}

func sub(a, b int) int { return a - b }

func main() {
	q, r := divmod(17, 5)
	fmt.Println(q, r)
	_, r = divmod(20, 6) // on ne garde que le reste
	fmt.Println(r)
	// x := divmod(17, 5) // ERREUR : assignment mismatch: 1 variable but divmod returns 2 values

	// Les résultats d'un appel peuvent alimenter directement un autre appel.
	fmt.Println(sub(divmod(17, 5)))

	fmt.Println(firstEven([]int{3, 8, 5}))
	fmt.Println(firstEven([]int{3, 5}))

	if _, err := safeDiv(1, 0); err != nil {
		fmt.Println("échec :", err)
	}
}
```

Sortie :

```
3 2
2
1
8 true
0 false
échec : division par zéro
```

### Résultats nommés

```go
func split(sum int) (x, y int) {
	x = sum * 4 / 9
	y = sum - x
	return          // « naked return » : retourne x et y
}
```

Deux usages légitimes :
1. **Documenter** une signature ambiguë : `func find() (index int, found bool)` se lit mieux
   que `(int, bool)`. La documentation générée par `go doc` en profite.
2. Permettre à un `defer` de **modifier** la valeur retournée — technique vue au niveau 2.

Le `return` nu, en revanche, est déconseillé au-delà de quelques lignes : il oblige le
lecteur à remonter chercher ce qui est réellement retourné. Nommer les résultats, oui ;
retourner à vide dans une fonction de quarante lignes, non.

À noter : les résultats nommés sont initialisés à leur **zéro-valeur** dès l'entrée dans la
fonction.

#### Programme complet

```go
package main

import "fmt"

// Le return nu renvoie x et y : acceptable, la fonction tient en trois lignes.
func split(sum int) (x, y int) {
	x = sum * 4 / 9
	y = sum - x
	return
}

// Les noms documentent ; les return restent explicites.
func find(nums []int, target int) (index int, found bool) {
	fmt.Println("à l'entrée :", index, found) // zéro-valeurs
	for i, n := range nums {
		if n == target {
			return i, true // affecte index et found, puis sort
		}
	}
	return -1, false
}

func main() {
	fmt.Println(split(17))
	fmt.Println(find([]int{4, 8, 15}, 15))
	fmt.Println(find([]int{4, 8, 15}, 7))
}
```

Sortie :

```
7 10
à l'entrée : 0 false
2 true
à l'entrée : 0 false
-1 false
```

### Fonctions variadiques

```go
func sum(nums ...int) int {
	total := 0
	for _, n := range nums {   // nums est un []int ordinaire
		total += n
	}
	return total
}

sum()               // 0 — nums est un slice nil, ce qui fonctionne parfaitement
sum(1, 2, 3)        // 6
xs := []int{1, 2, 3}
sum(xs...)          // 6 — « étalement » d'un slice existant
```

Points techniques :
- Le paramètre variadique doit être **le dernier** de la signature.
- À l'intérieur, c'est un slice. Sans argument, il vaut `nil` — et `range`, `len` et
  `append` fonctionnent sur un slice nil (leçon 6).
- **`sum(xs...)` ne copie pas `xs`** : la fonction reçoit un slice qui partage le même
  tableau sous-jacent. Si elle le modifie, l'appelant le voit. C'est le piège d’aliasing de
  la leçon 6 déguisé.
- `fmt.Println(a ...any)` est l'exemple canonique de la bibliothèque standard.

Une fonction variadique ne remplace **pas** des arguments optionnels : `f(a, b, opts ...int)`
où `opts` vaudrait « la précision » est illisible. Le bon outil sera le patron des options
fonctionnelles (niveau 3).

#### Programme complet

```go
package main

import "fmt"

func sum(nums ...int) int {
	total := 0
	for _, n := range nums {
		total += n
	}
	return total
}

// Un paramètre fixe d'abord, le variadique en dernier.
func label(name string, nums ...int) string {
	return fmt.Sprintf("%s (%d valeurs, nil=%t) : %d", name, len(nums), nums == nil, sum(nums...))
}

func negate(nums ...int) {
	for i := range nums {
		nums[i] = -nums[i]
	}
}

func main() {
	xs := []int{1, 2, 3}
	fmt.Println(label("aucune"))
	fmt.Println(label("trois", 1, 2, 3))
	fmt.Println(label("étalé", xs...))

	// fmt.Println(sum(0, xs...)) // ERREUR : too many arguments in call to sum

	// Arguments séparés : un nouveau tableau est créé. Étalement : xs est partagé.
	negate(xs[0], xs[1], xs[2])
	fmt.Println(xs)
	negate(xs...)
	fmt.Println(xs)

	// []int n'est pas []any : pour Println, xs est UN argument, pas trois.
	fmt.Println(xs, len(xs))
	args := []any{1, "deux", 3.5}
	fmt.Println(args...)
}
```

Sortie :

```
aucune (0 valeurs, nil=true) : 0
trois (3 valeurs, nil=false) : 6
étalé (3 valeurs, nil=false) : 6
[1 2 3]
[-1 -2 -3]
[-1 -2 -3] 3
1 deux 3.5
```

### Portée lexicale et masquage

```go
var global = "package"          // visible dans tout le package

func f() {
	x := "fonction"
	if true {
		x := "bloc"             // NOUVELLE variable qui masque la précédente
		fmt.Println(x)          // "bloc"
	}
	fmt.Println(x)              // "fonction"
}
```

Chaque paire d'accolades ouvre une portée. Une variable est visible de sa déclaration
jusqu'à la fin de son bloc. Le **masquage** (*shadowing*) est légal et parfois utile, mais
c'est une source de bugs classiques :

```go
data, err := load()
if err != nil { return err }

if cond {
	data, err := transform(data)   // ← masque LES DEUX ; le résultat est perdu
	_ = data
	_ = err
}
// ici, data est toujours la valeur d'origine
```

Le compilateur ne dit rien : les deux variables sont bien utilisées **à l'intérieur** du
bloc. L'analyseur `shadow` (à activer dans `golangci-lint`, sous `govet`) le détecte ; `go vet` seul, non. La parade
est d'utiliser `=` et de déclarer `var err error` avant, ou de restructurer.

Règle de lecture : `:=` **déclare toujours au moins une nouvelle variable dans le bloc
courant**. Dans `a, err := f()`, si `a` est nouveau et `err` existe déjà dans **le même**
bloc, `err` est réaffecté — mais dans un bloc **imbriqué**, les deux sont neufs.

#### Programme complet

```go
package main

import (
	"fmt"
	"strconv"
)

var level = "package"

func main() {
	fmt.Println(level) // pas encore masquée : la variable du package
	level := "fonction"
	if true {
		level := "bloc"
		fmt.Println(level)
	}
	fmt.Println(level)

	// Le bug : n et err sont NEUFS dans le bloc
	n, err := strconv.Atoi("1")
	if err == nil {
		n, err := strconv.Atoi("42")
		_, _ = n, err
	}
	fmt.Println("masqué   :", n)

	// La correction : = affecte les variables existantes
	if err == nil {
		n, err = strconv.Atoi("42")
	}
	fmt.Println("affecté  :", n, err)

	// Même bloc : m est neuve, err est réutilisée (une seule variable err)
	m, err := strconv.Atoi("x")
	fmt.Println("même bloc:", m, err != nil)

	// Même les noms intégrés se masquent.
	len := 3
	fmt.Println(len)
}
```

Sortie :

```
package
bloc
fonction
masqué   : 1
affecté  : 42 <nil>
même bloc: 0 true
3
```

### Conception : ce qui distingue une bonne fonction

- **Une responsabilité.** Si le nom contient « And », c'est probablement deux fonctions.
- **Pas d'effet de bord caché.** Une fonction qui modifie son argument doit le dire dans son
  nom (`SortInPlace`) ou sa documentation.
- **Pure quand c'est possible.** Une fonction qui ne dépend que de ses paramètres est
  testable en une ligne (niveau 5) et sûre en concurrence (niveau 6).
- **Calcul séparé des entrées/sorties.** C'est le point le plus rentable de tout le niveau 1 :
  une fonction qui calcule *et* affiche est presque intestable.

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
)

// Median est pure : elle ne dépend que de son paramètre et ne modifie rien.
// ok vaut false si nums est vide.
func Median(nums []float64) (median float64, ok bool) {
	if len(nums) == 0 {
		return 0, false
	}
	sorted := slices.Clone(nums) // sans cette copie, l'appelant verrait ses données triées
	slices.Sort(sorted)
	mid := len(sorted) / 2
	if len(sorted)%2 == 1 {
		return sorted[mid], true
	}
	return (sorted[mid-1] + sorted[mid]) / 2, true
}

// ScaleInPlace multiplie chaque élément par k. Elle modifie nums : son nom le dit.
func ScaleInPlace(nums []float64, k float64) {
	for i := range nums {
		nums[i] *= k
	}
}

// main se charge des affichages ; les calculs sont ailleurs.
func main() {
	nums := []float64{9, 1, 5, 3}
	m, _ := Median(nums)
	fmt.Println(m, nums)
	ScaleInPlace(nums, 10)
	fmt.Println(nums)
	_, ok := Median(nil)
	fmt.Println(ok)
}
```

Sortie :

```
4 [9 1 5 3]
[90 10 50 30]
false
```

## Exemple

```go
package main

import (
	"fmt"
	"strings"
)

// Compute retourne les statistiques d'un jeu de valeurs.
// Quatre résultats NOMMÉS : sans les noms, l'appelant devrait deviner l'ordre
// de (int, int, int, bool). Au niveau 2, on verra qu'une struct serait encore
// plus lisible au-delà de trois ou quatre résultats.
// Le dernier résultat suit l'idiome (T, bool) : un jeu vide n'est pas une
// anomalie, c'est simplement un cas sans statistiques.
func Compute(nums ...int) (count, lo, hi int, ok bool) {
	if len(nums) == 0 {
		return 0, 0, 0, false
	}
	lo, hi = nums[0], nums[0]
	for _, n := range nums {
		lo = min(lo, n) // min et max sont intégrés depuis Go 1.21
		hi = max(hi, n)
	}
	return len(nums), lo, hi, true
}

// Mean est séparée de Compute : une fonction, une responsabilité.
func Mean(nums ...int) (float64, bool) {
	if len(nums) == 0 {
		return 0, false
	}
	sum := 0
	for _, n := range nums {
		sum += n
	}
	return float64(sum) / float64(len(nums)), true // conversion AVANT la division
}

// indexOf illustre les résultats nommés à visée documentaire :
// (index int, found bool) se lit mieux que (int, bool).
func indexOf(words []string, target string) (index int, found bool) {
	for i, w := range words {
		if strings.EqualFold(w, target) {
			return i, true
		}
	}
	return -1, false // -1 : un indice impossible, donc inutilisable par accident
}

// pad ne modifie pas son entrée : elle retourne une nouvelle valeur.
func pad(s string, width int) string {
	if len(s) >= width {
		return s
	}
	return s + strings.Repeat(" ", width-len(s))
}

func main() {
	values := []int{7, 2, 9, 4}

	// Étalement d'un slice existant dans un paramètre variadique
	if n, lo, hi, ok := Compute(values...); ok {
		avg, _ := Mean(values...)
		fmt.Printf("%s n=%d min=%d max=%d moyenne=%.2f\n", pad("stats", 8), n, lo, hi, avg)
	}

	if _, _, _, ok := Compute(); !ok {
		fmt.Println("aucune valeur : pas de statistiques")
	}

	words := []string{"go", "Rust", "python"}
	if i, found := indexOf(words, "RUST"); found {
		fmt.Printf("trouvé à l'indice %d\n", i)
	}
}
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `Compute(nums ...int) (count, lo, hi int, ok bool)` | Variadique **et** retours multiples nommés. Le `bool` dit « il y avait des données », ce qui n'est pas une erreur. |
| `Compute(values...)` | Étalement d'un slice. Attention : `nums` partage le tableau de `values`. |
| Quatre résultats nommés | À la limite du raisonnable : au-delà, une struct s'impose (niveau 2). Les noms tiennent lieu de documentation. |
| `Mean` séparée | Une fonction, une responsabilité. Elle recalcule la somme : c'est un coût assumé pour la clarté, et il serait mesuré avant d'être optimisé (niveau 11). |
| `float64(sum) / float64(len(nums))` | Conversion **avant** la division : `float64(sum/len(nums))` aurait déjà tronqué (leçon 3). |
| `(index int, found bool)` | Résultats nommés à visée documentaire. Le corps utilise quand même des `return` explicites. |
| `return -1, false` | `-1` est un indice impossible : même si l'appelant oublie de tester `found`, il ne l'utilisera pas par accident sans planter. |
| `pad` sans effet de bord | Retourne une nouvelle chaîne, n'en modifie aucune. Les chaînes sont immuables de toute façon (leçon 8). |
| `if _, _, _, ok := …` | Trois `_` : la valeur ne nous intéresse pas, seul le drapeau compte. Un peu lourd — encore un argument pour la struct du niveau 2. |

## Erreurs fréquentes

1. **Croire qu'une fonction peut modifier son paramètre valeur.** `func double(n int)` ne change rien chez l'appelant.
2. **Croire que `append` dans une fonction est visible** par l'appelant : non, le descripteur local est réaffecté.
3. **`f(xs...)` cru copiant** : il partage le tableau sous-jacent.
4. **Paramètre variadique ailleurs qu'en dernier** : ne compile pas.
5. **`return` nu dans une longue fonction** : le lecteur ne sait plus ce qui sort.
6. **Masquer une variable avec `:=` dans un bloc imbriqué** : bug silencieux, non détecté par `go vet`.
7. **Fonction qui calcule *et* affiche** : intestable, non réutilisable.
8. **Fonction trop longue.** Go n'impose pas de limite, mais au-delà d'une cinquantaine de lignes il y a presque toujours deux responsabilités.
9. **Chercher la surcharge** : elle n'existe pas. Il faut des noms distincts (`Parse`, `ParseWithBase`) ou des génériques (niveau 3).

#### Programme complet

```go
package main

import "fmt"

func addAll(dst []int, nums ...int) { dst = append(dst, nums...) }

func fixed(dst []int, nums ...int) []int { return append(dst, nums...) }

// 9. Pas de surcharge : deux noms.
func Parse(s string) int { return ParseWithBase(s, 10) }

func ParseWithBase(s string, base int) int {
	n := 0
	for _, r := range s { // chiffres décimaux seulement, sans contrôle : simple illustration
		n = n*base + int(r-'0')
	}
	return n
}

func main() {
	// 2. append dans la fonction : invisible
	list := []int{1}
	addAll(list, 2, 3)
	fmt.Println(list)
	list = fixed(list, 2, 3)
	fmt.Println(list)

	// Variante plus sournoise : s'il reste de la capacité, l'ajout écrit dans le tableau partagé.
	base := make([]int, 1, 4)
	addAll(base, 7)
	fmt.Println(base, base[:2])

	fmt.Println(Parse("101"), ParseWithBase("101", 2))
}
```

Sortie :

```
[1]
[1 2 3]
[0] [0 7]
101 5
```

## Bonnes pratiques Go

- Une fonction, une responsabilité, un nom qui la décrit sans « And ».
- Types groupés quand ils sont identiques : `func f(a, b, c int)`.
- Résultats nommés seulement quand ils clarifient ; `return` explicite dans le corps.
- Plus de trois résultats → une struct.
- Variadique pour un nombre réellement variable d'arguments, pas pour simuler des options.
- Documenter tout effet de bord, ou mieux : ne pas en avoir.
- Commentaire de documentation sur toute fonction exportée, commençant par son nom.
- Séparer systématiquement le calcul de l'affichage.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

// Initials retourne les initiales des mots de name, en majuscules.
func Initials(name string) string {
	var b strings.Builder
	for _, w := range strings.Fields(name) {
		for _, r := range w { // première rune du mot
			b.WriteString(strings.ToUpper(string(r)))
			break
		}
	}
	return b.String()
}

// Longest retourne le plus long des mots, et ok=false s'il n'y en a aucun.
func Longest(words ...string) (word string, ok bool) {
	for _, w := range words {
		if !ok || len(w) > len(word) {
			word, ok = w, true
		}
	}
	return word, ok
}

func main() { // seul endroit qui affiche
	fmt.Println(Initials("ada  lovelace"), Initials("élise dupont"))
	if w, ok := Longest(strings.Fields("un deux trois")...); ok {
		fmt.Println(w)
	}
	_, ok := Longest()
	fmt.Println(ok)
}
```

Sortie :

```
AL ÉD
trois
false
```

## Ce que je dois retenir

- **Tout est passé par valeur** ; slices, maps et channels copient un descripteur, pas leur contenu.
- Les **retours multiples** portent deux idiomes : `(T, bool)` et `(T, error)`.
- L'erreur, quand il y en a une, est **toujours le dernier résultat**.
- Le variadique est un slice à l'intérieur ; **`f(xs...)` partage** le tableau sous-jacent.
- Les résultats nommés documentent ; le `return` nu nuit dès que la fonction s'allonge.
- Le **masquage** par `:=` dans un bloc imbriqué est un bug silencieux et fréquent.

➡️ [Exercices](exercices.md)
