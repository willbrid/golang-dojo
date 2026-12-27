# Leçon 5 — Boucles

## Objectifs

1. Connaître les **quatre formes** de `for` — le seul mot-clé de boucle de Go.
2. Utiliser `range` sur un entier (Go 1.22+) et savoir ce qu'il apportera sur les autres types.
3. Sortir proprement d'une boucle imbriquée avec un label.
4. Comprendre le changement de sémantique de la variable de boucle en Go 1.22.

## Explication

### Un seul mot-clé

Go n'a ni `while`, ni `do…while`, ni `foreach`, ni `loop`. **Tout passe par `for`**, sous
quatre formes.

**1. La forme classique, à trois clauses**

```go
for i := 0; i < 10; i++ {
	fmt.Println(i)
}
```

`init ; condition ; post`. `i` n'existe que dans la boucle. Les trois clauses sont
facultatives individuellement.

**2. La condition seule — le `while` des autres langages**

```go
x := 1
for x < 100 {
	x *= 2
}
```

Aucun mot-clé nouveau : on omet simplement l'initialisation et le post.

**3. La boucle infinie**

```go
for {
	line, err := read()
	if err != nil {
		break
	}
	process(line)
}
```

C'est la forme des boucles de service : serveurs, boucles d'événements, consommateurs de
messages. Elle **doit** contenir une sortie visible (`break`, `return`, ou un `select` avec
annulation au niveau 6). Une boucle infinie sans sortie identifiable est presque toujours un bug.

**4. `range`**

```go
for i := range 5 {      // 0 1 2 3 4        — Go 1.22+
	fmt.Println(i)
}

for range 3 {           // trois tours, sans variable
	fmt.Println("tic")
}
```

`range` sur un **entier** est arrivé en Go 1.22 et remplace le `for i := 0; i < n; i++`
quand seul le compteur importe. C'est la façon moderne d'écrire « répéter n fois ».

`range` s'applique aussi aux **slices et tableaux** (leçon 6), aux **maps** (leçon 7),
aux **chaînes** (leçon 8), aux **channels** (niveau 6) et aux **fonctions itératrices**
(niveau 3, Go 1.23+). Chacune de ces leçons introduira la forme correspondante avec ses
pièges propres — ils ne sont pas les mêmes selon le type parcouru.

Le même calcul, `1 + 2 + … + 5`, écrit avec chacune des formes, puis le `do…while` que Go n'a pas et
qu'on obtient avec une boucle infinie dont le test est **à la fin**.

#### Programme complet

```go
package main

import "fmt"

func main() {
	// 1. Trois clauses
	sum := 0
	for i := 1; i <= 5; i++ {
		sum += i
	}
	fmt.Println("trois clauses  :", sum)

	// 2. Condition seule (le « while »)
	sum, n := 0, 1
	for n <= 5 {
		sum += n
		n++
	}
	fmt.Println("condition seule:", sum)

	// 3. Infinie, avec une sortie visible
	sum, n = 0, 1
	for {
		if n > 5 {
			break
		}
		sum += n
		n++
	}
	fmt.Println("infinie        :", sum)

	// 4. range sur un entier : de 0 à 4
	sum = 0
	for i := range 5 {
		sum += i + 1
	}
	fmt.Println("range          :", sum)

	// Sans variable : répéter
	for range 3 {
		fmt.Print("tic ")
	}
	fmt.Println()

	// Deux compteurs, une clause post par affectation multiple (i++, j-- n'existe pas)
	for i, j := 0, 4; i < j; i, j = i+1, j-1 {
		fmt.Print("(", i, ",", j, ") ")
	}
	fmt.Println()

	// L'équivalent d'un do…while : au moins un tour
	tries := 0
	for {
		tries++
		if tries >= 1 { // la condition d'arrêt, après le travail
			break
		}
	}
	fmt.Println("essais :", tries)
}
```

Sortie :

```
trois clauses  : 15
condition seule: 15
infinie        : 15
range          : 15
tic tic tic 
(0,4) (1,3) 
essais : 1
```

### `break` et `continue`

```go
for i := range 10 {
	if i%2 == 0 {
		continue    // passe au tour suivant
	}
	if i > 7 {
		break       // sort de la boucle
	}
	fmt.Println(i)  // 1 3 5 7
}
```

`break` et `continue` nus n'agissent que sur la boucle **la plus interne**.

#### Programme complet

```go
package main

import "fmt"

func main() {
	for i := range 10 {
		if i%2 == 0 {
			continue // tour suivant
		}
		if i > 7 {
			break // fin de la boucle
		}
		fmt.Print(i, " ")
	}
	fmt.Println()

	// Dans une boucle à trois clauses, continue exécute quand même la clause post (i++).
	for i := 0; i < 4; i++ {
		if i == 1 {
			continue
		}
		fmt.Print(i, " ")
	}
	fmt.Println()

	// Seule la boucle la plus interne est concernée.
	for i := range 3 {
		for j := range 3 {
			if j == 1 {
				break // sort de la boucle sur j ; celle sur i continue
			}
			fmt.Print("i=", i, " j=", j, "  ")
		}
	}
	fmt.Println()

	// Piège : dans un switch, break sort du switch, pas de la boucle.
	turns := 0
	for i := range 5 {
		switch i {
		case 2:
			break // ne quitte que le switch
		}
		turns++
	}
	fmt.Println("tours effectués :", turns)
}
```

Sortie :

```
1 3 5 7 
0 2 3 
i=0 j=0  i=1 j=0  i=2 j=0  
tours effectués : 5
```

### Les labels

```go
outer:
for i := range 3 {
	for j := range 3 {
		if i*j > 2 {
			break outer      // sort des DEUX boucles
		}
		if j == 1 {
			continue outer   // passe au i suivant
		}
		fmt.Println(i, j)
	}
}
```

Un label se place immédiatement avant la boucle — `gofmt` le décale d'un cran **à gauche**
du `for` qu'il désigne. C'est le seul usage courant de quelque chose qui ressemble
à un saut, et il est parfaitement idiomatique quand l'alternative est un drapeau booléen
propagé à la main.

Cela dit, l'alternative la plus propre est souvent d'**extraire la boucle dans une fonction**
et d'utiliser `return` : le code devient nommé, testable, et le label disparaît.

Les labels servent aussi à sortir d'une boucle depuis un `select` (niveau 6), où `break`
seul ne quitterait que le `select`.

#### Programme complet

```go
package main

import "fmt"

// findPair est la version sans label : return quitte tout d'un coup, et la recherche a un nom.
func findPair(target int) (int, int, bool) {
	for i := 1; i <= 9; i++ {
		for j := i; j <= 9; j++ {
			if i*j == target {
				return i, j, true
			}
		}
	}
	return 0, 0, false
}

func main() {
	// break avec label : sort des deux boucles
search:
	for i := 1; i <= 9; i++ {
		for j := i; j <= 9; j++ {
			if i*j == 42 {
				fmt.Println("trouvé :", i, j)
				break search
			}
		}
	}

	// continue avec label : passe au i suivant
next:
	for i := 2; i <= 12; i++ {
		for d := 2; d < i; d++ {
			if i%d == 0 {
				continue next // i a un diviseur : inutile de continuer avec lui
			}
		}
		fmt.Print(i, " ")
	}
	fmt.Println("sont premiers")

	// Un label sur la boucle permet aussi de la quitter depuis un switch
loop:
	for i := range 10 {
		switch {
		case i == 3:
			break loop
		default:
			fmt.Print(i, " ")
		}
	}
	fmt.Println()

	fmt.Println(findPair(42))
	fmt.Println(findPair(43))
}
```

Sortie :

```
trouvé : 6 7
2 3 5 7 11 sont premiers
0 1 2 
6 7 true
0 0 false
```

### La variable de boucle : ce qui a changé en Go 1.22

Avant Go 1.22, `i` était **une seule variable réutilisée** à chaque tour de boucle. Depuis
Go 1.22, elle est **recréée à chaque itération**.

Tant qu'on ne fait que lire `i` dans le corps de la boucle, la différence est invisible.
Elle devient spectaculaire dès qu'une **fonction capture** cette variable pour l'utiliser
plus tard — le cas des closures et des goroutines. C'est le bug le plus célèbre de
l'histoire de Go, et il est traité en détail à la **leçon 11**, une fois les closures
introduites.

Deux choses à retenir dès maintenant :

- Le comportement est piloté par la ligne `go` de `go.mod` : un module déclarant `go 1.21`
  conserve l'ancienne sémantique, même compilé avec Go 1.27. C'est l'illustration la plus
  concrète de ce que signifie réellement cette ligne (leçon 1).
- Une immense quantité de code, de tutoriels et de réponses en ligne est antérieure à 1.22
  et applique encore la parade historique (`i := i` en début de boucle), aujourd'hui inutile.
  Savoir la reconnaître évite de la recopier par mimétisme.

Ce programme garde l'**adresse** de `i` à chaque tour (les pointeurs sont étudiés au niveau 2 ; il
suffit ici de savoir que `&i` désigne l'emplacement de `i` en mémoire). S'il y a une variable par
itération, on obtient trois emplacements ; s'il n'y en a qu'une, elle a gardé sa dernière valeur. La
directive `//go:build go1.21` placée en tête d'un fichier lui impose la sémantique de cette version :
elle permet de comparer les deux comportements **dans le même programme**.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple.com/loopvar

go 1.27
```

```go
// Fichier : main.go
package main

import "fmt"

func main() {
	fmt.Println("Go 1.22 et plus :", newLoop())
	fmt.Println("avant Go 1.22   :", oldLoop())
}

func newLoop() string {
	var a, b, c *int
	for i := 0; i < 3; i++ {
		switch i {
		case 0:
			a = &i
		case 1:
			b = &i
		case 2:
			c = &i
		}
	}
	return fmt.Sprint(*a, *b, *c, " même variable : ", a == b)
}
```

```go
// Fichier : old.go
//go:build go1.21

package main

import "fmt"

// Le même code, compilé avec la sémantique de Go 1.21 à cause de la ligne go:build.
func oldLoop() string {
	var a, b, c *int
	for i := 0; i < 3; i++ {
		switch i {
		case 0:
			a = &i
		case 1:
			b = &i
		case 2:
			c = &i
		}
	}
	return fmt.Sprint(*a, *b, *c, " même variable : ", a == b)
}
```

Sortie :

```
Go 1.22 et plus : 0 1 2 même variable : false
avant Go 1.22   : 3 3 3 même variable : true
```

### Boucles et performance : deux réflexes

**1. Ne pas recalculer un invariant coûteux.**
```go
for i := 0; i < len(s); i++ { }          // sans problème
for i := 0; i < expensive(x); i++ { }    // expensive est appelée à CHAQUE tour
```
La condition est réévaluée à chaque itération. Pour `len(s)`, cela ne coûte rien : `len`
n'est pas un vrai appel de fonction, il lit une longueur déjà stockée. Pour une fonction qui
calcule, sortir le résultat dans une variable avant la boucle.

**2. Une boucle vide n'est pas optimisée.**
Contrairement à la plupart des compilateurs C, le compilateur Go actuel ne supprime pas une
boucle sans effet (c'est un choix d'implémentation, pas une garantie du langage). Utile à savoir
pour les micro-mesures du niveau 11 — et pour comprendre pourquoi un benchmark naïf peut
mesurer n'importe quoi.

Les durées varient d'une machine à l'autre ; ce programme affiche donc des **nombres d'appels** et
des rapports, qui, eux, ne trompent pas.

#### Programme complet

```go
package main

import (
	"fmt"
	"time"
)

var calls int

// expensive compte ses appels ; elle représente un calcul coûteux.
func expensive() int {
	calls++
	return 1000
}

func spin(n int) time.Duration {
	start := time.Now()
	for range n { // boucle sans effet
	}
	return time.Since(start)
}

func main() {
	for i := 0; i < expensive(); i++ {
	}
	fmt.Println("dans la condition :", calls, "appels")

	calls = 0
	limit := expensive()
	for i := 0; i < limit; i++ {
	}
	fmt.Println("sortie de la boucle :", calls, "appel")

	// Une boucle vide n'est pas supprimée : son temps grandit avec n.
	small, large := spin(1_000_000), spin(1_000_000_000)
	fmt.Println("1000 fois plus de tours, au moins 50 fois plus long :", large > 50*small)
}
```

Sortie :

```
dans la condition : 1001 appels
sortie de la boucle : 1 appel
1000 fois plus de tours, au moins 50 fois plus long : true
```

## Exemple

Tout ce qui suit n'utilise que des entiers : aucune collection n'a encore été vue.

```go
package main

import "fmt"

// collatzSteps compte les étapes de la suite de Syracuse partant de n,
// et retourne aussi la valeur maximale atteinte.
// Forme « while » : la condition seule.
func collatzSteps(n int) (steps, peak int) {
	peak = n
	for n != 1 {
		if n%2 == 0 {
			n /= 2
		} else {
			n = 3*n + 1
		}
		peak = max(peak, n) // max est intégré depuis Go 1.21
		steps++
	}
	return steps, peak
}

// isPrime teste la primalité par divisions d'essai.
// Forme classique à trois clauses, avec une sortie anticipée.
func isPrime(n int) bool {
	if n < 2 {
		return false
	}
	for d := 2; d*d <= n; d++ { // s'arrêter à la racine : indispensable
		if n%d == 0 {
			return false
		}
	}
	return true
}

func main() {
	// Forme 4 : range sur un entier (Go 1.22+)
	for i := range 3 {
		fmt.Printf("essai %d\n", i+1)
	}

	// Forme 2 : condition seule
	steps, peak := collatzSteps(27)
	fmt.Printf("Syracuse(27) : %d étapes, maximum %d\n", steps, peak)

	// Forme 1 + label : première paire (i,j) dont le produit dépasse 30
search:
	for i := 1; i <= 9; i++ {
		for j := i; j <= 9; j++ {
			if i*j > 30 {
				fmt.Printf("première paire : %d × %d = %d\n", i, j, i*j)
				break search // sans le label, seule la boucle interne s'arrêterait
			}
		}
	}

	// continue avec label : n'afficher que les lignes entièrement paires
	fmt.Println("lignes paires de la table de multiplication :")
row:
	for i := 1; i <= 6; i++ {
		for j := 1; j <= 3; j++ {
			if (i*j)%2 != 0 {
				continue row // passe à la ligne suivante dès qu'un produit est impair
			}
		}
		fmt.Printf("  ligne %d\n", i)
	}

	// Forme 3 : boucle infinie avec sortie explicite
	n := 100
	for {
		n++
		if isPrime(n) {
			break
		}
	}
	fmt.Printf("premier nombre premier après 100 : %d\n", n)
}
```


## Explication du code

| Élément | Ce qui compte |
|---|---|
| `for n != 1` | La forme « while ». Aucun mot-clé spécifique : on omet init et post. |
| `(steps, peak int)` | Résultats nommés : la signature dit ce que la fonction retourne. Ils valent leur zéro-valeur dès l'entrée. |
| `for d := 2; d*d <= n; d++` | S'arrêter à la racine carrée. Écrire `d <= n` donnerait le bon résultat mais serait environ mille fois plus lent sur un grand `n`. |
| `break search` | Sort des **deux** boucles. Sans le label, seule la boucle interne s'arrêterait et la recherche continuerait. |
| `continue row` | Passe à l'itération suivante de la boucle **externe**. Sans label, `continue` ne sauterait qu'un `j`. |
| Les labels en retrait à gauche | `gofmt` les place un cran à gauche du `for` : c'est volontaire, ils doivent sauter aux yeux. |
| `for { … break }` | Boucle infinie dont la condition de sortie est **visible** dans le corps. |

## Erreurs fréquentes

1. **Chercher `while`** : il n'existe pas, `for cond {}` en tient lieu.
2. **`break` qui ne sort que de la boucle interne** alors qu'on voulait sortir des deux.
3. **Boucle infinie sans sortie identifiable** : `for {}` sans `break`, `return` ni `select`.
4. **Modifier le compteur dans le corps** d'une boucle à trois clauses : illisible, et source de boucles infinies.
5. **`i--` avec un compteur non signé** : `for i := n - 1; i >= 0; i--` ne se termine jamais si `n` est un `uint`, car `i >= 0` est toujours vrai : `0-1` donne un nombre énorme.
6. **Croire encore au piège de la variable de boucle** en Go ≥ 1.22 — ou l'ignorer sur du code ancien.
7. **Capturer une variable déclarée hors de la boucle** dans une closure : le correctif de 1.22 ne s'applique pas.
8. **Oublier d'incrémenter** dans une boucle à condition seule.

#### Programme complet

```go
package main

import "fmt"

func main() {
	// 5. Compteur non signé : on borne la démonstration, sinon elle ne finirait jamais.
	var n uint = 3
	turns := 0
	for i := n - 1; i >= 0; i-- { // i >= 0 est toujours vrai
		turns++
		if turns > 5 {
			fmt.Println("toujours pas fini, i =", i)
			break
		}
	}
	for i := int(n) - 1; i >= 0; i-- { // corrigé : un compteur signé
		fmt.Print(i, " ")
	}
	fmt.Println()

	// 4. Modifier le compteur dans le corps : des tours disparaissent.
	for i := 0; i < 6; i++ {
		fmt.Print(i, " ")
		if i == 1 {
			i += 2 // saute 2 et 3
		}
	}
	fmt.Println()

	// range calcule sa borne une seule fois, et modifier i n'influence pas le tour suivant.
	for i := range 4 {
		fmt.Print(i, " ")
		i += 10
	}
	fmt.Println()

	// 8. Le compteur oublié : ici la condition garantit la fin.
	x := 1
	for x < 100 {
		x *= 2 // sans cette ligne, boucle infinie
	}
	fmt.Println(x)
}
```

Sortie :

```
toujours pas fini, i = 18446744073709551613
2 1 0 
0 1 4 5 
0 1 2 3 
128
```

## Bonnes pratiques Go

- `for i := range n` (1.22+) quand seul le compteur compte.
- `for cond {}` plutôt qu'une forme à trois clauses partiellement vide.
- Toute boucle infinie doit avoir une sortie **visible** dès la lecture du corps.
- Préférer `return` depuis une fonction dédiée à un label quand c'est possible.
- Nommer les labels avec un sens (`search:`, `outer:`) et les garder rares.
- Extraire le corps d'une boucle de plus d'une vingtaine de lignes dans une fonction.
- Ne jamais dépendre du nombre d'itérations restantes après un `break`.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

// isPerfect : le corps de la boucle, extrait et nommé.
func isPerfect(n int) bool {
	sum := 0
	for d := 1; d < n; d++ {
		if n%d == 0 {
			sum += d
		}
	}
	return n > 1 && sum == n
}

// firstPerfectAfter cherche sans label, avec une borne explicite : la boucle finit toujours.
func firstPerfectAfter(start, limit int) (int, error) {
	for n := start + 1; n <= limit; n++ {
		if isPerfect(n) {
			return n, nil
		}
	}
	return 0, errors.New("aucun nombre parfait dans l'intervalle")
}

func main() {
	for i := range 3 { // seul le compteur compte
		fmt.Print("essai ", i+1, " ")
	}
	fmt.Println()

	fmt.Println(firstPerfectAfter(6, 1000))
	fmt.Println(firstPerfectAfter(28, 100))
}
```

Sortie :

```
essai 1 essai 2 essai 3 
28 <nil>
0 aucun nombre parfait dans l'intervalle
```

## Ce que je dois retenir

- **Un seul mot-clé de boucle** : `for`, sous quatre formes (trois clauses, condition seule,
  infinie, `range`).
- `for i := range n` sur un entier depuis **Go 1.22**.
- `break`/`continue` n'agissent que sur la boucle **la plus interne** ; les labels étendent
  leur portée.
- Depuis **Go 1.22**, la variable de boucle est **recréée à chaque itération** — mais pas
  les variables déclarées hors de la boucle.
- `range` sur chaînes, slices, maps et channels arrive dans les leçons suivantes, avec des
  pièges différents à chaque fois.

➡️ [Exercices](exercices.md)
