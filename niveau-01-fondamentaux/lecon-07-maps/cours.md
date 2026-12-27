# Leçon 7 — Maps

## Objectifs

1. Créer, lire, écrire et supprimer dans une map en toute sûreté.
2. Maîtriser l'idiome `v, ok := m[k]` et savoir quand il est indispensable.
3. Comprendre pourquoi l'ordre d'itération est aléatoire, et comment produire une sortie déterministe.
4. Connaître les contraintes sur les clés, et le comportement d'une map `nil`.

## Explication

### Création

```go
var m map[string]int          // nil ! lecture OK, ÉCRITURE = PANIQUE
m1 := make(map[string]int)    // vide et utilisable
m2 := make(map[string]int, 100) // avec une taille estimée : évite des réallocations
m3 := map[string]int{         // littéral
	"alice": 30,
	"bob":   25,             // virgule OBLIGATOIRE quand } est à la ligne suivante
}
```

La map `nil` est un piège asymétrique, à retenir absolument :

```go
var m map[string]int
fmt.Println(m["x"])    // 0     — lecture : OK
fmt.Println(len(m))    // 0     — OK
for k := range m { }   //       — OK, zéro tour
delete(m, "x")         //       — OK, ne fait rien
m["x"] = 1             // PANIQUE : assignment to entry in nil map
```

Contrairement au slice `nil` sur lequel `append` fonctionne, on ne peut **pas** écrire dans
une map `nil`. C'est la première cause de panique chez les débutants, en général via une map
qu'on a déclarée sans l'initialiser :

```go
var counts map[string]int   // nil
counts["a"]++               // PANIQUE : assignment to entry in nil map
```

Toujours créer la map avant d'y écrire — avec `make` ou un littéral. Au niveau 2, on verra
que le cas le plus fréquent est une map **champ d'un type** qu'on a oublié d'initialiser à la
construction.

#### Programme complet

```go
package main

import "fmt"

// tryWrite écrit dans m et affiche la panique au lieu d'arrêter le programme (niveau 2, leçon 7).
func tryWrite(m map[string]int) {
	defer func() {
		if p := recover(); p != nil {
			fmt.Println("panique :", p)
		}
	}()
	m["x"] = 1
	fmt.Println("écriture réussie :", m)
}

func main() {
	var m map[string]int            // nil
	m1 := make(map[string]int)      // vide
	m2 := make(map[string]int, 100) // vide, avec de la place prévue
	m3 := map[string]int{
		"alice": 30,
		"bob":   25, // virgule obligatoire
	}
	fmt.Println(m == nil, m1 == nil, m2 == nil)
	fmt.Println(len(m), len(m1), len(m2), len(m3)) // la capacité prévue ne compte pas dans len

	// La map nil : tout est permis, sauf écrire.
	fmt.Println(m["x"], len(m))
	for k := range m {
		fmt.Println("jamais affiché", k)
	}
	delete(m, "x")
	tryWrite(m)
	tryWrite(m1)

	fmt.Println(m3) // fmt trie les clés à l'affichage ; range, non (voir plus bas)
}
```

Sortie :

```
true false false
0 0 0 2
0 0
panique : assignment to entry in nil map
écriture réussie : map[x:1]
map[alice:30 bob:25]
```

### Lecture : la zéro-valeur masque l'absence

```go
m := map[string]int{"alice": 30}
fmt.Println(m["bob"])   // 0 — pas d'erreur, pas de panique
```

Lire une clé absente retourne la **zéro-valeur** du type de valeur. Impossible donc de
distinguer « bob a 0 » de « bob n'existe pas »… sauf avec l'idiome à deux résultats :

```go
if age, ok := m["bob"]; ok {
	fmt.Println("trouvé :", age)
} else {
	fmt.Println("absent")
}
```

C'est la « virgule ok ». Elle est indispensable dès que la zéro-valeur est une valeur
légitime. Pour un `map[string]bool` utilisé en ensemble, `m[k]` seul suffit et se lit mieux.

#### Programme complet

```go
package main

import "fmt"

func describe(ages map[string]int, name string) string {
	age, ok := ages[name]
	if !ok {
		return name + " : inconnu"
	}
	return fmt.Sprint(name, " : ", age, " an(s)")
}

func main() {
	ages := map[string]int{"alice": 30, "bébé": 0}

	fmt.Println(ages["bébé"], ages["bob"]) // indiscernables
	fmt.Println(describe(ages, "bébé"))
	fmt.Println(describe(ages, "bob"))

	if _, ok := ages["alice"]; ok { // seule la présence compte
		fmt.Println("alice est connue")
	}

	// Quand la zéro-valeur veut dire « non », la forme courte suffit.
	admins := map[string]bool{"alice": true}
	fmt.Println(admins["alice"], admins["bob"])

	// La zéro-valeur est aussi ce qui rend ces deux idiomes possibles.
	counts := map[string]int{}
	counts["go"]++ // 0 + 1
	groups := map[int][]string{}
	groups[2] = append(groups[2], "go") // append sur un slice nil
	fmt.Println(counts, groups)
}
```

Sortie :

```
0 0
bébé : 0 an(s)
bob : inconnu
alice est connue
true false
map[go:1] map[2:[go]]
```

### Écriture, suppression, taille

```go
m["carol"] = 35        // ajoute ou remplace
delete(m, "alice")     // supprime ; sur une clé absente : ne fait rien, aucune erreur
n := len(m)            // nombre de paires
clear(m)               // Go 1.21+ : vide la map en gardant sa capacité
```

#### Programme complet

```go
package main

import "fmt"

func main() {
	m := map[string]int{"alice": 30}
	m["carol"] = 35 // ajoute
	m["alice"] = 31 // remplace
	fmt.Println(m, len(m))

	delete(m, "alice")
	delete(m, "inconnu") // sans effet, sans erreur
	fmt.Println(m)

	// Supprimer pendant le parcours est permis par la spécification.
	n := map[int]bool{1: true, 2: true, 3: true, 4: true}
	for k := range n {
		if k%2 == 0 {
			delete(n, k)
		}
	}
	fmt.Println(n)

	// clear vide la map ; m reste utilisable. (Sur un slice, clear met les éléments à zéro.)
	clear(m)
	m["dave"] = 1
	fmt.Println(m, len(m))
	s := []int{1, 2, 3}
	clear(s)
	fmt.Println(s)
}
```

Sortie :

```
map[alice:31 carol:35] 2
map[carol:35]
map[1:true 3:true]
map[dave:1] 1
[0 0 0]
```

### L'ordre d'itération est **délibérément** aléatoire

```go
for k, v := range m {
	fmt.Println(k, v)     // ordre imprévisible, qui peut changer à CHAQUE parcours
}
```

Ce n'est pas un effet de bord de l'implémentation : le runtime Go **randomise
volontairement** le point de départ. La raison est pédagogique et défensive — empêcher tout
code de dépendre d'un ordre que la spécification ne garantit pas. Sans cette randomisation,
un programme marcherait par chance pendant deux ans puis casserait à la mise à jour de Go.

Pour une sortie déterministe, il faut trier les clés :

```go
keys := make([]string, 0, len(m))
for k := range m {
	keys = append(keys, k)
}
slices.Sort(keys)             // Go 1.21+
for _, k := range keys {
	fmt.Println(k, m[k])
}

// Plus court depuis Go 1.23 (itérateurs) :
for _, k := range slices.Sorted(maps.Keys(m)) {
	fmt.Println(k, m[k])
}
```

Le second exemple utilise `maps.Keys`, qui retourne un **itérateur** (`iter.Seq`), et
`slices.Sorted`, qui le consomme en slice trié. C'est l'idiome moderne, à connaître :
beaucoup de code en ligne est antérieur.

#### Programme complet

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

// order parcourt m et renvoie les clés dans l'ordre rencontré.
func order(m map[string]int) string {
	out := ""
	for k := range m {
		out += k
	}
	return out
}

func main() {
	m := map[string]int{"a": 1, "b": 2, "c": 3, "d": 4, "e": 5, "f": 6}

	// Parcourir 1000 fois la MÊME map : combien d'ordres différents ?
	seen := map[string]bool{}
	for range 1000 {
		seen[order(m)] = true
	}
	fmt.Println("plusieurs ordres observés :", len(seen) > 1)

	// Version explicite
	keys := make([]string, 0, len(m))
	for k := range m {
		keys = append(keys, k)
	}
	slices.Sort(keys)
	for _, k := range keys {
		fmt.Print(k, "=", m[k], " ")
	}
	fmt.Println()

	// Version courte (Go 1.23+)
	for _, k := range slices.Sorted(maps.Keys(m)) {
		fmt.Print(k, "=", m[k], " ")
	}
	fmt.Println()

	// Pour des tests ou du débogage : fmt affiche une map triée par clé (depuis Go 1.12).
	fmt.Println(m)
}
```

Sortie :

```
plusieurs ordres observés : true
a=1 b=2 c=3 d=4 e=5 f=6 
a=1 b=2 c=3 d=4 e=5 f=6 
map[a:1 b:2 c:3 d:4 e:5 f:6]
```

### Contraintes sur les clés

Le type de clé doit être **comparable** avec `==` :

| Clé valide | Clé invalide |
|---|---|
| `string`, tous les numériques, `bool` | `[]T` (slice) |
| pointeurs, channels | `map[K]V` |
| tableaux `[N]T` dont les éléments sont comparables | fonctions |

```go
m := map[[2]int]string{{1, 2}: "point"}   // OK : un TABLEAU est comparable
// m2 := map[[]int]string{}               // ERREUR : invalid map key type
```

Au niveau 2 s'ajouteront les **structs** (comparables si tous leurs champs le sont) et les
**interfaces** (qui compilent toujours mais peuvent paniquer à l'exécution si la valeur
dynamique n'est pas comparable).

Une subtilité à connaître dès maintenant : `NaN` comme clé flottante est pathologique,
puisque `NaN != NaN` — l'entrée ne peut plus être ni lue ni supprimée par sa clé (seuls
`range` et `clear` l'atteignent). Éviter les flottants en clés.

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
)

func main() {
	// Un tableau est une clé valide : pratique pour des coordonnées.
	grid := map[[2]int]string{{0, 0}: "départ", {2, 1}: "arrivée"}
	fmt.Println(grid[[2]int{2, 1}])

	// bad := map[[]int]string{} // ERREUR : invalid map key type []int

	// Une clé composée, sous forme de texte, quand un tableau ne convient pas
	price := map[string]int{}
	price["pomme|bio"] = 3
	fmt.Println(price["pomme|bio"])

	// NaN : chaque écriture crée une nouvelle entrée, qu'aucune lecture ne retrouve.
	f := map[float64]int{}
	f[math.NaN()] = 1
	f[math.NaN()] = 2
	_, ok := f[math.NaN()]
	delete(f, math.NaN())
	fmt.Println(len(f), ok)
	clear(f)
	fmt.Println(len(f))
}
```

Sortie :

```
arrivée
3
2 false
0
```

### Ce qu'une map n'est pas

- **Pas ordonnée**, ni par insertion ni par clé.
- **Pas sûre en concurrence.** Deux goroutines qui écrivent simultanément déclenchent
  `fatal error: concurrent map writes` — une erreur fatale non récupérable, pas une panique
  ordinaire. Le runtime détecte ce cas **quand il le peut**, sans garantie. Solutions au niveau 6 :
  `sync.Mutex` ou `sync.Map`.
- **Pas adressable** : `&m["k"]` ne compile pas, et `m["k"].Field = 1` non plus quand la
  valeur est une struct. Il faut lire, modifier, réécrire — ou stocker des pointeurs
  (`map[string]*User`).

#### Programme complet

```go
package main

import "fmt"

func addOne(m map[string]int) { m["n"]++ } // la map est partagée avec l'appelant

func main() {
	// Pas adressable
	m := map[string][2]int{"p": {1, 2}}
	// fmt.Println(&m["p"]) // ERREUR : invalid operation: cannot take address of m["p"] (map index expression of type [2]int)
	// m["p"][0] = 9 // ERREUR : cannot assign to m["p"][0] (neither addressable nor a map index expression)

	// Lire, modifier, réécrire
	p := m["p"]
	p[0] = 9
	m["p"] = p
	fmt.Println(m)

	// Une valeur slice, elle, partage son tableau : ses éléments se modifient directement.
	lists := map[string][]int{"a": {1, 2}}
	lists["a"][0] = 100
	fmt.Println(lists)

	// Pas une copie : affecter une map, ou la passer, partage la même table.
	counts := map[string]int{"n": 1}
	alias := counts
	addOne(alias)
	fmt.Println(counts["n"])

	// Pas comparable (sauf à nil)
	// fmt.Println(counts == alias) // ERREUR : invalid operation: counts == alias (map can only be compared to nil)
	fmt.Println(counts == nil)
}
```

Sortie :

```
map[p:[9 2]]
map[a:[100 2]]
2
false
```

### L'ensemble (`set`)

Go n'a pas de type ensemble. La convention est une map dont la valeur ne sert à rien :

```go
set := map[string]bool{}
set["a"] = true
if set["a"] { … }              // lisible : une clé absente donne false
delete(set, "a")
```

Une seconde forme existe, `map[T]struct{}`, qui n'occupe aucun octet par valeur. Elle utilise
le type vide `struct{}`, que l'on comprendra pleinement au niveau 2. **Recommandation :
`map[T]bool` par défaut** — la lisibilité l'emporte, et l'économie de mémoire ne compte que
sur des ensembles de plusieurs millions d'entrées.

#### Programme complet

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

func main() {
	set := map[string]bool{}
	for _, w := range []string{"go", "rust", "go", "c"} {
		set[w] = true // ajouter deux fois ne change rien
	}
	fmt.Println(len(set), set["go"], set["java"])
	delete(set, "c")
	fmt.Println(slices.Sorted(maps.Keys(set)))

	// La variante sans valeur : il faut alors la « virgule ok ».
	ids := map[int]struct{}{}
	ids[7] = struct{}{}
	_, ok := ids[7]
	fmt.Println(ok, len(ids))

	// Intersection de deux ensembles
	other := map[string]bool{"go": true, "zig": true}
	for w := range set {
		if other[w] {
			fmt.Println("en commun :", w)
		}
	}
}
```

Sortie :

```
3 true false
[go rust]
true 1
en commun : go
```

## Exemple

Aucune fonction passée en paramètre ici : les types fonction arrivent à la leçon 11.

```go
package main

import (
	"fmt"
	"maps"
	"slices"
	"strings"
)

// WordCount compte les occurrences de chaque mot, en ignorant la casse.
func WordCount(text string) map[string]int {
	counts := make(map[string]int)
	for _, w := range strings.Fields(strings.ToLower(text)) {
		w = strings.Trim(w, ".,!?;:\"'")
		if w == "" {
			continue
		}
		counts[w]++ // lire une clé absente donne 0 : l'incrément fonctionne d'emblée
	}
	return counts
}

// MostFrequent retourne le mot le plus fréquent.
// En cas d'égalité, le plus petit dans l'ordre alphabétique gagne : la sortie
// est ainsi DÉTERMINISTE, ce que l'itération d'une map ne garantit jamais.
func MostFrequent(counts map[string]int) (string, int, bool) {
	best, bestN := "", 0
	found := false
	for _, w := range slices.Sorted(maps.Keys(counts)) { // ordre stable garanti
		if !found || counts[w] > bestN {
			best, bestN, found = w, counts[w], true
		}
	}
	return best, bestN, found
}

// Vocabulary retourne l'ensemble des mots distincts, sous forme d'ensemble.
func Vocabulary(counts map[string]int) map[string]bool {
	set := make(map[string]bool, len(counts))
	for w := range counts { // seule la clé nous intéresse
		set[w] = true
	}
	return set
}

func main() {
	text := "Le chat dort. Le chien dort aussi, et le chat rêve."
	counts := WordCount(text)

	// Sortie déterministe : on trie les clés (l'ordre d'une map est aléatoire)
	for _, w := range slices.Sorted(maps.Keys(counts)) {
		fmt.Printf("%-8s %d\n", w, counts[w])
	}

	if w, n, ok := MostFrequent(counts); ok {
		fmt.Printf("\nmot le plus fréquent : %q (%d fois)\n", w, n)
	}

	// L'idiome « virgule ok »
	if n, ok := counts["chat"]; ok {
		fmt.Printf("« chat » apparaît %d fois\n", n)
	}
	if _, ok := counts["souris"]; !ok {
		fmt.Println("« souris » est absent")
	}

	vocab := Vocabulary(counts)
	fmt.Printf("%d mots distincts ; « dort » connu : %v\n", len(vocab), vocab["dort"])
}
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `counts[w]++` | Fonctionne sur une clé absente : lecture → 0, incrément → 1. Idiome central du comptage. |
| `slices.Sorted(maps.Keys(counts))` | `maps.Keys` retourne un **itérateur** (Go 1.23+), `slices.Sorted` le consomme en slice trié. C'est l'idiome moderne pour parcourir une map dans un ordre stable. |
| Le parcours trié dans `MostFrequent` | Sans lui, deux mots de même fréquence donneraient un gagnant **différent à chaque exécution** : le test passerait en local et échouerait un jour en intégration continue. Point de qualité, pas de style. |
| `for w := range counts` | Avec une seule variable, `range` sur une map ne donne que **la clé**. |
| `make(map[string]bool, len(counts))` | Préallocation : évite les rehachages successifs. |
| `if _, ok := …; !ok` | Test d'absence pur : la valeur est ignorée avec `_`. |

## Erreurs fréquentes

1. **Écrire dans une map `nil`** → panique. Cause n°1 : un champ de struct non initialisé.
2. **Confondre « absent » et « zéro »** : `if m[k] == 0` n'est pas `if _, ok := m[k]; !ok`.
3. **Dépendre de l'ordre d'itération.** Le bug se manifestera en CI, pas en local.
4. **Écrire depuis plusieurs goroutines** → `fatal error: concurrent map writes`, non récupérable.
5. **`&m[k]`** ou `m[k].Field = v` → ne compile pas : les entrées d'une map ne sont pas adressables.
6. **Utiliser un slice comme clé** → erreur de compilation.
7. **Muter une map passée en paramètre** sans le documenter : une map est une **référence**, l'appelant voit les modifications.
8. **Croire que `delete` libère la mémoire** : la map conserve sa capacité. `clear(m)` non plus. Pour vraiment libérer, réaffecter une nouvelle map.

#### Programme complet

```go
package main

import (
	"fmt"
	"maps"
)

// reset vide la map de l'APPELANT : l'effet doit être documenté.
func reset(m map[string]int) { clear(m) }

// replace ne change que sa variable locale : sans effet pour l'appelant.
func replace(m map[string]int) { m = map[string]int{"neuf": 1} }

func main() {
	// 2. Absent n'est pas zéro
	stock := map[string]int{"vis": 0}
	fmt.Println(stock["vis"] == 0, stock["clou"] == 0) // même réponse…
	_, known := stock["clou"]
	fmt.Println(known) // … que seule la virgule ok départage

	// 7. Une map se partage
	m := map[string]int{"a": 1}
	backup := maps.Clone(m) // une vraie copie (superficielle)
	replace(m)
	fmt.Println(m)
	reset(m)
	fmt.Println(m, backup)

	// 1. Une map dans une map : l'intérieure doit être créée elle aussi.
	byYear := map[int]map[string]int{}
	if byYear[2026] == nil {
		byYear[2026] = map[string]int{} // sans cette ligne : panique
	}
	byYear[2026]["go"]++
	fmt.Println(byYear)
}
```

Sortie :

```
true true
false
map[a:1]
map[] map[a:1]
map[2026:map[go:1]]
```

## Bonnes pratiques Go

- Toujours initialiser une map avant d'écrire : `make` ou littéral.
- `make(map[K]V, n)` quand la taille est estimable : évite les rehachages.
- L'idiome `v, ok` dès que la zéro-valeur est ambiguë.
- Pour toute sortie utilisateur, **trier les clés** : le déterminisme est un critère de qualité, pas un luxe.
- Documenter si une fonction modifie la map reçue.
- `map[T]bool` pour un ensemble ; `struct{}{}` seulement si la mémoire est un enjeu mesuré.
- Une map en champ de struct partagée entre goroutines exige une protection **dès le premier jour** — la rajouter après coup est douloureux.

#### Programme complet

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

// CountLengths retourne une nouvelle map : nombre de mots par longueur. words n'est pas modifié.
func CountLengths(words []string) map[int]int {
	counts := make(map[int]int, len(words)) // toujours initialisée, taille estimée
	for _, w := range words {
		counts[len(w)]++
	}
	return counts
}

// Merge ajoute les entrées de src à dst. ATTENTION : dst est modifiée.
func Merge(dst, src map[int]int) {
	for k, v := range src {
		dst[k] += v
	}
}

func main() {
	total := CountLengths([]string{"go", "rust", "c", "java"})
	Merge(total, CountLengths([]string{"zig", "perl"}))

	for _, n := range slices.Sorted(maps.Keys(total)) { // sortie déterministe
		fmt.Printf("%d lettre(s) : %d mot(s)\n", n, total[n])
	}
	if _, ok := total[9]; !ok {
		fmt.Println("aucun mot de 9 lettres")
	}
}
```

Sortie :

```
1 lettre(s) : 1 mot(s)
2 lettre(s) : 1 mot(s)
3 lettre(s) : 1 mot(s)
4 lettre(s) : 3 mot(s)
aucun mot de 9 lettres
```

## Ce que je dois retenir

- Lire une clé absente donne la **zéro-valeur** ; `v, ok := m[k]` lève l'ambiguïté.
- **Écrire dans une map `nil` panique** — la lire, non.
- L'ordre d'itération est **volontairement aléatoire** : trier les clés pour être déterministe.
- Les clés doivent être **comparables** : pas de slice, pas de map, pas de fonction.
- Une map n'est **pas sûre en concurrence** ; l'erreur est fatale, pas récupérable.
- Les entrées ne sont **pas adressables**.
- Une map se comporte comme une référence : la passer permet à la fonction de la modifier.

🧵 **Fil rouge :** cette leçon ajoute une ligne au tableau *[Copié ou partagé ?](../../ressources/copie-ou-partage.md)* — c'est le moment de le relire.

➡️ [Exercices](exercices.md)
