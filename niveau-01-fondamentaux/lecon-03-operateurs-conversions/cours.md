# Leçon 3 — Opérateurs, conversions et formatage

## Objectifs

1. Connaître tous les opérateurs Go et leurs pièges (division entière, modulo négatif, débordement).
2. Manier les opérateurs binaires, utiles bien au-delà de la « programmation système ».
3. Convertir entre types **numériques** (conversion) et entre **texte et nombres** (`strconv`).
4. Maîtriser les verbes de `fmt` — l'outil de diagnostic quotidien.

> **Comment lire cette leçon.** Chaque section se termine par un **programme complet** qui
> met en œuvre toutes ses notions, suivi de sa sortie réelle. Le copier dans un `main.go`,
> **prédire la sortie**, puis lancer `go run main.go` et comparer.
>
> Ces programmes emploient `if` et `for` sous leur forme la plus simple ; ils sont étudiés
> en détail aux leçons 4 et 5. Les lignes marquées `ERREUR` sont en commentaire parce
> qu'elles ne compilent pas : les décommenter une par une pour lire le message soi-même.

## Explication

### Opérateurs arithmétiques

```go
a + b    a - b    a * b    a / b    a % b
-a       +a                         // signe (opérateurs unaires)
a++      a--                        // instructions, PAS des expressions
```

`+ - * /` acceptent tous les nombres, `%` (le reste de la division) **uniquement des
entiers** ; pour des flottants, utiliser `math.Mod`. Les deux opérandes doivent être du
**même type**, et le résultat est de ce type-là. Toute la section découle de cette règle :
deux `int` donnent un `int`, y compris pour une division.

Quatre points à connaître :

**1. `++` et `--` sont des instructions, pas des expressions.**

Une *expression* produit une valeur, qu'on peut affecter ou passer à une fonction. Une
*instruction* fait quelque chose, sans produire de valeur. En Go, `i++` appartient à la
seconde catégorie :

```go
i++            // OK : seul sur sa ligne
x := i++       // ERREUR : unexpected ++ at end of statement
arr[i++] = 1   // ERREUR
```
Pas de `++i` non plus. Go supprime volontairement une source classique de code illisible :
la question « x reçoit-il la valeur d'avant ou d'après ? » ne se pose jamais.

**2. La division entre entiers est une division entière.**
```go
7 / 2            // 3, pas 3.5
7.0 / 2.0        // 3.5
float64(7) / 2   // 3.5
```
La partie décimale est **jetée**, pas arrondie : on tronque *vers zéro*. `7 / 2` donne `3`
et `-9 / 4` donne `-2` (et non `-3`).

C'est **le** piège numéro un du calcul de moyennes et de pourcentages. Convertir *avant*
de diviser, jamais après. Avec `a = 7` et `b = 9` :

```
float64(a / b)          → float64(0)   → 0        la division a déjà tout perdu
float64(a) / float64(b) → 7.0 / 9.0    → 0.777…   correct
```

**3. `%` prend le signe du dividende** (le nombre de gauche).
```go
 7 % 3   //  1
-7 % 3   // -1     (Python donnerait 2)
 7 % -3  //  1
```
Ce n'est pas arbitraire : Go garantit que `(a/b)*b + a%b == a`. Comme `-7 / 3` vaut `-2`
(troncature vers zéro), le reste est forcément `-7 - (-2 × 3) = -1`.

Conséquence pratique : `x % n` peut être négatif. Pour un modulo « mathématique » toujours
positif (avec `n > 0`) : `((x % n) + n) % n`. Usage typique : reculer d'une case dans une
liste circulaire, ou revenir de dimanche à samedi.

**4. Le débordement est silencieux.** Un `int8` ne dispose que de 8 bits, donc de 256
valeurs, de `-128` à `127`. Au-delà du maximum, on repart du minimum, comme un compteur
kilométrique qui repasse à zéro :

```
 127  =  0111 1111
  +1  =  1000 0000   le bit de gauche compte pour -128 dans un entier signé
      =  -128
```

`var x int8 = 127; x++` donne donc `-128`, sans erreur. Un non signé, lui, revient à `0`.
Rappel de la leçon 2 : seules les **constantes** sont vérifiées à la compilation.

#### Division par zéro : trois comportements

| Écriture | Résultat |
|---|---|
| `1 / 0`, ou `n / 0` avec `n` entier (le `0` est écrit dans le code) | **erreur de compilation** : `invalid operation: division by zero` |
| `n / d` entre entiers, `d` variable valant 0 | **panique** : `runtime error: integer divide by zero` |
| `x / y` entre flottants, `y` variable valant 0 | `+Inf`, `-Inf` ou `NaN`, **sans panique** (norme IEEE 754) |

`Inf` signifie « infini », `NaN` *Not a Number* : le résultat de `0.0/0.0`. Ces valeurs se
propagent dans tous les calculs suivants : l'erreur apparaît loin de sa cause. Dans les
deux cas, **tester le diviseur avant de diviser**.

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
)

func main() {
	// Les cinq opérateurs, sur des entiers
	a, b := 17, 5
	fmt.Println("17 et 5   :", a+b, a-b, a*b, a/b, a%b)
	fmt.Println("signe     :", -a, +a)

	// ++ et -- : des instructions
	i := 10
	i++
	i++
	i--
	fmt.Println("i         :", i)
	// x := i++ // ERREUR : unexpected ++ at end of statement

	// Division entière : troncature vers zéro
	fmt.Println("9/4 -9/4  :", 9/4, -9/4)
	reussis, total := 7, 9
	fmt.Println("faux      :", float64(reussis/total))
	fmt.Println("juste     :", float64(reussis)/float64(total))

	// Le reste prend le signe du dividende
	fmt.Println("restes    :", 17%5, -17%5, 17%-5)
	c, d := -17, 5
	fmt.Println("identité  :", (c/d)*d+c%d == c)
	fmt.Println("modulo >0 :", ((c%d)+d)%d)
	fmt.Println("flottants :", math.Mod(7.5, 2)) // 7.5 % 2.0 ne compile pas

	// Débordement silencieux
	var s int8 = 127
	var u uint8 = 255
	s++
	u++
	fmt.Println("déborde   :", s, u)

	// Division par zéro
	zero, zeroF := 0, 0.0
	fmt.Println("flottants :", 1/zeroF, -1/zeroF, zeroF/zeroF)
	if zero == 0 {
		fmt.Println("entiers   : division évitée")
	} else {
		fmt.Println(a / zero) // sans le test : panic: integer divide by zero
	}
	// fmt.Println(1 / 0) // ERREUR : invalid operation: division by zero
}
```

Sortie :

```
17 et 5   : 22 12 85 3 2
signe     : -17 17
i         : 11
9/4 -9/4  : 2 -2
faux      : 0
juste     : 0.7777777777777778
restes    : 2 -2 2
identité  : true
modulo >0 : 3
flottants : 1.5
déborde   : -128 0
flottants : +Inf -Inf NaN
entiers   : division évitée
```

### Opérateurs de comparaison et logiques

```go
==   !=   <   <=   >   >=       // comparent deux valeurs, produisent un bool
&&   ||   !                     // combinent des bool
```

#### Comparer

- Les opérandes doivent être de **types identiques** : `intVal == int64Val` ne compile pas
  (`mismatched types int and int64`). Convertir l'un des deux, de préférence vers le type
  le plus large : `int64(intVal) == int64Val`. Une constante non typée, elle, s'adapte :
  `int64Val == 7` est correct.
- **Pas de comparaison enchaînée.** `a < b < c` ne compile pas : `a < b` donne un `bool`,
  qu'on ne peut pas comparer à `c`. Écrire `a < b && b < c`.
- **Les chaînes se comparent octet par octet**, comme dans un dictionnaire qui rangerait
  toutes les majuscules avant les minuscules. D'où deux surprises : `"Zoe" < "alice"` est
  vrai, et `"10" < "9"` aussi, puisque `'1'` vient avant `'9'`. Pour comparer des nombres,
  les convertir d'abord en nombres.
- **Les flottants se comparent mal avec `==`.** `0.1` n'a pas d'écriture exacte en binaire :
  avec des variables, `0.1 + 0.2` vaut `0.30000000000000004`. On compare à une tolérance
  près : `math.Abs(x-y) < 1e-9`. Et `NaN` n'est égal à rien, **pas même à lui-même** :
  tester avec `math.IsNaN`.

  Subtilité : écrit directement avec des constantes, `0.1+0.2 == 0.3` vaut `true`. Le
  compilateur calcule les constantes en précision exacte (leçon 2) ; le problème
  n'apparaît qu'avec des variables, c'est-à-dire dans les vrais programmes.

Quels types acceptent `==` ?

| Type | `==` |
|---|---|
| nombres, `string`, `bool`, pointeurs, channels | oui |
| tableaux, structs | oui, si **tous** leurs éléments ou champs le sont |
| interfaces | oui, mais panique à l'exécution si la valeur contenue n'est pas comparable |
| slices, maps, fonctions | **non**, sauf contre `nil` |

`<`, `<=`, `>` et `>=` sont plus restrictifs : nombres (non complexes) et chaînes seulement.

#### Combiner

| `a` | `b` | `a && b` (ET) | `a \|\| b` (OU) |
|---|---|---|---|
| `false` | `false` | `false` | `false` |
| `false` | `true` | `false` | `true` |
| `true` | `false` | `false` | `true` |
| `true` | `true` | `true` | `true` |

- `&&` et `||` sont à **court-circuit** : le second opérande n'est évalué que s'il peut
  encore changer le résultat. `false && …` vaut déjà `false`, `true || …` vaut déjà `true`.
  C'est l'idiome de garde standard : dans `d != 0 && n/d > 2`, la division n'a jamais lieu
  si `d` vaut 0. On écrira de même `p != nil && p.Name != ""` avec les pointeurs (niveau 2).
  **L'ordre compte** : la garde se place à gauche.
- Il n'existe **pas** de conversion implicite vers `bool` : `if x` avec `x` entier ne
  compile pas, il faut écrire `if x != 0`. Et `if x = 5` non plus, puisqu'une affectation
  n'est pas une valeur : adieu cette erreur classique du C.
- Pour nier une condition composée, inverser aussi l'opérateur : `!(a && b)` équivaut à
  `!a || !b`, et `!(a || b)` à `!a && !b`.

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
)

// check annonce qu'elle est appelée : on voit ainsi si l'opérande est évalué.
func check(name string, result bool) bool {
	fmt.Print("[", name, " évalué] ")
	return result
}

func main() {
	// Les six comparaisons
	a, b := 3, 8
	fmt.Println("3 et 8     :", a == b, a != b, a < b, a <= b, a > b, a >= b)

	// Types identiques obligatoires
	var small int = 7
	var large int64 = 7
	// fmt.Println(small == large) // ERREUR : mismatched types int and int64
	fmt.Println("convertis  :", int64(small) == large, large == 7)

	// Pas d'enchaînement
	// fmt.Println(1 < a < 5) // ERREUR
	fmt.Println("intervalle :", 1 < a && a < 5)

	// Chaînes : octet par octet
	fmt.Println("chaînes    :", "abc" < "abd", "Zoe" < "alice", "10" < "9")

	// Flottants : tolérance, et NaN
	x, y := 0.1, 0.2
	fmt.Println("0.1+0.2    :", x+y, x+y == 0.3, math.Abs(x+y-0.3) < 1e-9)
	fmt.Println("constantes :", 0.1+0.2 == 0.3)
	nan := math.NaN()
	fmt.Println("NaN        :", nan == nan, math.IsNaN(nan))

	// Tableaux comparables ; slice seulement contre nil
	t1, t2 := [3]int{1, 2, 3}, [3]int{1, 2, 3}
	var s []int
	fmt.Println("tableaux   :", t1 == t2, "| slice nil :", s == nil)

	// Court-circuit : le second opérande n'est pas toujours évalué
	fmt.Println("false && … :", check("A", false) && check("B", true))
	fmt.Println("true && …  :", check("A", true) && check("B", true))
	fmt.Println("true || …  :", check("A", true) || check("B", false))

	// La garde : aucune division par zéro ici
	n, d := 10, 0
	fmt.Println("garde      :", d != 0 && n/d > 2)

	// Négation d'une condition composée
	p, q := true, false
	fmt.Println("négation   :", !(p && q) == (!p || !q), !(p || q) == (!p && !q))

	// Pas d'entier utilisé comme booléen
	// if n { }     // ERREUR : non-boolean condition in if statement
	// if n = 5 { } // ERREUR : cannot use assignment n = 5 as value
	if n != 0 {
		fmt.Println("n est non nul")
	}
}
```

Sortie :

```
3 et 8     : false true true true false false
convertis  : true true
intervalle : true
chaînes    : true true true
0.1+0.2    : 0.30000000000000004 false true
constantes : true
NaN        : false true
tableaux   : true | slice nil : true
[A évalué] false && … : false
[A évalué] [B évalué] true && …  : true
[A évalué] true || …  : true
garde      : false
négation   : true true
n est non nul
```

### Opérateurs binaires

Un entier est une suite de bits. Ces opérateurs ne calculent pas sur le *nombre*, mais sur
**chaque bit séparément**, colonne par colonne :

```go
a & b     // ET     : bits présents dans les deux
a | b     // OU     : bits présents dans l'un ou l'autre
a ^ b     // XOR    : bits présents dans un seul
a &^ b    // AND NOT (« bit clear ») : bits de a absents de b — propre à Go
a << n    // décalage à gauche  : multiplie par 2^n
a >> n    // décalage à droite  : divise par 2^n
^a        // NOT unaire : inverse tous les bits (Go n'utilise pas ~)
```

Posés comme une addition, avec `a = 12` et `b = 10` :

```
      a      1100        a      1100        a      1100        a      1100
    & b      1010      | b      1010      ^ b      1010     &^ b      1010
             ----               ----               ----               ----
             1000 = 8           1110 = 14          0110 = 6           0100 = 4
```

`&^` n'existe pas en C ni en Java : `a &^ b` équivaut à `a & (^b)`. À lire « a, **privé des
bits de b** ».

#### L'usage courant : les drapeaux

Ce n'est pas réservé aux systèmes embarqués. Un entier de 8 bits peut porter 8 réponses
oui/non, une par bit. Chaque option est une puissance de 2, donc **un seul bit à 1** :

```go
type Permission uint8

const (
	Read    Permission = 1 << iota // 0b001
	Write                          // 0b010
	Execute                        // 0b100
)
```

| Intention | Écriture | Pourquoi ça marche |
|---|---|---|
| combiner | `p := Read \| Write` | OU réunit les bits |
| ajouter | `p \|= Execute` | sans effet si le bit y est déjà |
| retirer | `p &^= Write` | sans effet si le bit n'y est pas |
| inverser | `p ^= Execute` | XOR change le bit visé, garde les autres |
| tester un bit | `p&Read != 0` | ET isole le bit ; non nul = présent |

On retrouve ce motif dans `os.OpenFile(path, os.O_WRONLY|os.O_CREATE|os.O_TRUNC, 0644)`,
que l'on utilisera au niveau 4.

Pour retirer, `p - Write` semble fonctionner, mais détruit la valeur si le bit était absent.
`&^` est sûr dans tous les cas.

#### Les décalages

Décaler à gauche ajoute des zéros à droite, comme ajouter un zéro à un nombre décimal le
multiplie par 10 ; ici, on multiplie par 2. Les bits qui sortent du type sont **perdus** :
c'est un débordement comme un autre.

À droite, tout dépend du signe du type :

- **non signé** : des zéros entrent par la gauche ;
- **signé** : le bit de signe est recopié, donc un négatif reste négatif (`-8 >> 1 == -4`).

Deux précisions :

- `>>` arrondit vers **moins l'infini**, `/` vers **zéro**. Ils diffèrent sur les négatifs
  impairs : `-5 >> 1` vaut `-3`, `-5 / 2` vaut `-2`. Pour diviser, écrire `/`.
- Décaler une variable d'autant ou de plus que la largeur de son type donne `0` (ou `-1`
  pour un négatif), sans erreur. Décaler d'un nombre **négatif** panique (`negative shift
  amount`), ou est refusé à la compilation si c'est une constante.

#### Programme complet

```go
package main

import "fmt"

type Permission uint8

const (
	Read    Permission = 1 << iota // 0b001
	Write                          // 0b010
	Execute                        // 0b100
)

func main() {
	// Les opérateurs, bit à bit. %04b : binaire sur 4 chiffres
	var a, b uint8 = 0b1100, 0b1010
	fmt.Printf("a      = %04b (%d)\n", a, a)
	fmt.Printf("b      = %04b (%d)\n", b, b)
	fmt.Printf("a & b  = %04b (%d)\n", a&b, a&b)
	fmt.Printf("a | b  = %04b (%d)\n", a|b, a|b)
	fmt.Printf("a ^ b  = %04b (%d)\n", a^b, a^b)
	fmt.Printf("a &^ b = %04b (%d)\n", a&^b, a&^b)
	fmt.Println("a &^ b == a & (^b) :", a&^b == a&(^b))
	fmt.Printf("^a     = %08b (%d)\n", ^a, ^a) // les 8 bits sont inversés

	// Les drapeaux
	p := Read | Write
	fmt.Printf("combiner : %03b\n", p)
	p |= Execute
	fmt.Printf("ajouter  : %03b\n", p)
	p &^= Write
	fmt.Printf("retirer  : %03b\n", p)
	p &^= Write // déjà absent : aucun effet
	fmt.Printf("encore   : %03b\n", p)
	p ^= Execute
	fmt.Printf("inverser : %03b\n", p)
	fmt.Println("lecture ?", p&Read != 0, "| écriture ?", p&Write != 0)

	// Décalages
	n := 3
	fmt.Println("3 << 4   =", n<<4, "| 48 >> 4 =", 48>>4)
	var u uint8 = 0b1100_0001
	fmt.Printf("bits perdus : %08b << 1 = %08b\n", u, u<<1)

	// À droite : signé contre non signé, mêmes 8 bits au départ
	var signed int8 = -8
	unsigned := uint8(signed) // 1111 1000, soit 248
	fmt.Println("signé    :", signed>>1, "| non signé :", unsigned>>1)

	// >> et / diffèrent sur les négatifs impairs
	m := -5
	fmt.Println("-5 >> 1  =", m>>1, "| -5 / 2 =", m/2)

	// Décaler au-delà de la largeur
	width := 8
	fmt.Println("trop loin :", u<<width, u>>width, signed>>width)
	// fmt.Println(1 << -1) // ERREUR : negative shift count
}
```

Sortie :

```
a      = 1100 (12)
b      = 1010 (10)
a & b  = 1000 (8)
a | b  = 1110 (14)
a ^ b  = 0110 (6)
a &^ b = 0100 (4)
a &^ b == a & (^b) : true
^a     = 11110011 (243)
combiner : 011
ajouter  : 111
retirer  : 101
encore   : 101
inverser : 001
lecture ? true | écriture ? false
3 << 4   = 48 | 48 >> 4 = 3
bits perdus : 11000001 << 1 = 10000010
signé    : -4 | non signé : 124
-5 >> 1  = -3 | -5 / 2 = -2
trop loin : 0 0 -1
```

### Opérateurs d'affectation

```go
x = 5     x := 5                         // affecter / déclarer et affecter
x += 1    x -= 1    x *= 2    x /= 2    x %= 3
x &= m    x |= m    x ^= m    x &^= m   x <<= 1   x >>= 1
```

`x op= y` est l'abrégé de `x = x op (y)`. Quatre conséquences :

- **Le membre de droite est calculé en entier d'abord.** `x *= 2 + 3` multiplie par 5 ; ce
  n'est pas `x*2 + 3`.
- **Les règles de types ne changent pas.** Avec `x` entier, `x *= 1.5` ne compile pas
  (`1.5 (untyped float constant) truncated to int`), et `x /= 2` reste une division entière.
- **Comme `++`, ce sont des instructions** : `y := (x += 1)` ne compile pas.
- **Il n'existe ni `&&=` ni `||=`.** Écrire `ok = ok && test`.

`=` et `:=` ne sont pas interchangeables : `:=` **crée** une variable, `=` modifie une
variable existante. Les confondre dans un bloc imbriqué produit le *shadowing* de la leçon 2.

L'**affectation multiple** évalue toute la partie droite avant d'écrire quoi que ce soit.
D'où l'échange de deux variables, sans variable temporaire :

```go
a, b = b, a
```

Rappel : `+` et `+=` sur des `string` concatènent — mais jamais dans une boucle (leçon 8) :
chaque `+=` fabrique une nouvelle chaîne et recopie tout le contenu.

#### Programme complet

```go
package main

import "fmt"

func main() {
	// Arithmétique : la même variable, transformée pas à pas
	x := 10
	x += 5
	fmt.Println("x += 5 :", x)
	x -= 3
	fmt.Println("x -= 3 :", x)
	x *= 4
	fmt.Println("x *= 4 :", x)
	x /= 5
	fmt.Println("x /= 5 :", x) // 48/5 : division entière
	x %= 5
	fmt.Println("x %= 5 :", x)

	// Binaire
	var m uint8 = 0b0110
	m |= 0b0001
	fmt.Printf("|=  : %04b\n", m)
	m &= 0b0011
	fmt.Printf("&=  : %04b\n", m)
	m ^= 0b0110
	fmt.Printf("^=  : %04b\n", m)
	m &^= 0b0100
	fmt.Printf("&^= : %04b\n", m)
	m <<= 3
	fmt.Printf("<<= : %04b\n", m)
	m >>= 2
	fmt.Printf(">>= : %04b\n", m)

	// La droite est évaluée en entier d'abord
	y, z := 10, 10
	y *= 2 + 3
	z = z*2 + 3
	fmt.Println("y *= 2 + 3 :", y, "| z*2 + 3 :", z)
	// y *= 1.5 // ERREUR : 1.5 (untyped float constant) truncated to int

	// Affectation multiple : échange sans variable temporaire
	a, b := "gauche", "droite"
	a, b = b, a
	fmt.Println("échange :", a, b)

	// Pas de &&= : on écrit la forme longue
	ok := true
	ok = ok && x > 0
	fmt.Println("ok :", ok)

	// Concaténation
	s := "Go"
	s += " " + "1.27"
	fmt.Println("s :", s)
}
```

Sortie :

```
x += 5 : 15
x -= 3 : 12
x *= 4 : 48
x /= 5 : 9
x %= 5 : 4
|=  : 0111
&=  : 0011
^=  : 0101
&^= : 0001
<<= : 1000
>>= : 0010
y *= 2 + 3 : 50 | z*2 + 3 : 23
échange : droite gauche
ok : true
s : Go 1.27
```

### Précédence

La précédence décide **quels opérandes vont avec quel opérateur** en l'absence de
parenthèses : `2 + 3*4` se lit `2 + (3*4)`. Go n'a que **cinq** niveaux pour les opérateurs
binaires, contre une quinzaine au total en C. Du plus fort au plus faible :

```
5 :  *  /  %  <<  >>  &  &^
4 :  +  -  |  ^
3 :  ==  !=  <  <=  >  >=
2 :  &&
1 :  ||
```

Un moyen de la retenir : **on calcule** (5 puis 4), **on compare** (3), **on combine** (2
puis 1). C'est pourquoi `a+1 > b && c != 0` n'a besoin d'aucune parenthèse.

Deux règles complètent la table :

- **Les opérateurs unaires** (`-x`, `!x`, `^x`) passent avant tous les autres : `-a + b`
  se lit `(-a) + b`, et `^a & b` se lit `(^a) & b`.
- **À niveau égal, on lit de gauche à droite.** `100 / 10 * 2` vaut `(100/10)*2 = 20`, et
  non `100/20 = 5`.

À noter : `&` a la même précédence que `*`, et `|` que `+`. **C'est une correction délibérée
d'un défaut du C**, où `&` lie moins fort que `==` :

```go
// En C : a & b == 0  se lit  a & (b == 0)  → bug classique, gcc -Wparentheses le signale
// En Go : a & b == 0  se lit  (a & b) == 0 → ce que tout le monde attend
if a&b == 0 { … }   // correct, et c'est ainsi que gofmt l'écrit
```

Les décalages ont été remontés aussi : `1<<3 + 1` vaut `9` en Go, mais `16` en C, où il se
lit `1 << (3+1)`. Attention donc en portant du code C : l'expression compile, et change de
valeur.

Observer l'espacement produit par `gofmt` : il resserre les espaces autour de l'opérateur le
plus prioritaire (`a&b == 0`, `x*2 + y`, `i < n-1`). C'est un **indice visuel de précédence**,
gratuit et fiable — prendre l'habitude de le lire dispense de mémoriser la table.

Parenthéser reste utile dès que l'expression se complique (`(a&mask)|(b<<2) != 0`), et en
particulier quand on mélange `&&` et `||`. Mais pour du binaire face à une comparaison, Go
fait ce qu'on attend.

#### Programme complet

```go
package main

import "fmt"

func main() {
	// Niveau 5 avant niveau 4
	fmt.Println("2 + 3*4      =", 2+3*4, "| (2+3)*4   =", (2+3)*4)

	// Même niveau : de gauche à droite
	fmt.Println("100 / 10 * 2 =", 100/10*2, "| 100/(10*2) =", 100/(10*2))
	fmt.Println("10 - 4 - 3   =", 10-4-3, "| 10-(4-3)  =", 10-(4-3))

	// & (niveau 5) avant == (niveau 3)
	a, b := 0b0110, 0b1001
	fmt.Println("a&b == 0     :", a&b == 0)
	// fmt.Println(a & (b == 0)) // la lecture du C. ERREUR : mismatched types

	// & (niveau 5) avant | (niveau 4)
	fmt.Println("4 | 6&3      =", 4|6&3, "| (4|6)&3   =", (4|6)&3)

	// << (niveau 5) avant + (niveau 4) : 16 en C
	fmt.Println("1<<3 + 1     =", 1<<3+1, "| 1<<(3+1)  =", 1<<(3+1))

	// Calculer, comparer, combiner : aucune parenthèse nécessaire
	n, limit := 4, 10
	fmt.Println("n*2+1 < limit && n != 0 :", n*2+1 < limit && n != 0)

	// && (niveau 2) avant || (niveau 1)
	admin, owner, active := true, false, false
	fmt.Println("sans parenthèses :", admin || owner && active)
	fmt.Println("avec parenthèses :", (admin || owner) && active)

	// Les opérateurs unaires avant tout le reste
	c, d := 1, 3
	fmt.Println("^c & d           =", ^c&d, "| ^(c&d) =", ^(c & d))
	fmt.Println("-c + d           =", -c+d, "| -(c+d) =", -(c + d))
}
```

Sortie :

```
2 + 3*4      = 14 | (2+3)*4   = 20
100 / 10 * 2 = 20 | 100/(10*2) = 5
10 - 4 - 3   = 3 | 10-(4-3)  = 9
a&b == 0     : true
4 | 6&3      = 6 | (4|6)&3   = 2
1<<3 + 1     = 9 | 1<<(3+1)  = 16
n*2+1 < limit && n != 0 : true
sans parenthèses : true
avec parenthèses : false
^c & d           = 2 | ^(c&d) = -2
-c + d           = 2 | -(c+d) = -4
```

Les deux lignes « parenthèses » méritent un arrêt : un compte administrateur **inactif**
est accepté par la première écriture et refusé par la seconde. C'est le genre de bug qu'une
paire de parenthèses évite.

### Conversions numériques

Rappel de la leçon 2 : **aucune conversion implicite**, jamais, même entre `int` et `int64`.
On écrit `T(x)`, où `T` est le type d'arrivée. La variable d'origine n'est pas modifiée :
la conversion produit une nouvelle valeur.

```go
var i int = 300
var b byte = byte(i)       // 44 — tronqué SILENCIEUSEMENT
var f float64 = float64(i) // 300
x := 3.99
var j int = int(x)         // 3 — troncature vers zéro, pas d'arrondi
```

Toutes les conversions ne se valent pas :

| Conversion | Exemple | Risque |
|---|---|---|
| élargissante | `int8` → `int64` | aucun |
| rétrécissante | `int` → `byte` | bits de poids fort perdus |
| signé ↔ non signé | `int8` → `uint8` | mêmes bits, **lus autrement** |
| entier → flottant | `int64` → `float64` | arrondi au-delà de 2⁵³ |
| flottant → entier | `float64` → `int` | partie décimale perdue |
| `float64` → `float32` | — | précision réduite (~7 chiffres au lieu de ~15) |

**Pourquoi `byte(300)` donne-t-il 44 ?** Un `byte` n'a que 8 bits. La conversion garde les
8 bits de droite et jette le reste :

```
300 = 1 0010 1100      9 bits
        0010 1100      les 8 bits conservés = 44   (300 - 256)
```

**Pourquoi `uint8` d'un `int8` valant -1 donne-t-il 255 ?** Rien n'est perdu : les 8 bits
`1111 1111` restent identiques. Lus comme signés, ils valent `-1` ; comme non signés, `255`.

**Flottant → entier : un mécanisme différent.** Ce ne sont plus des bits qu'on jette, mais
la partie décimale : `3.99` donne `3`, `-2.9` donne `-2`. Pour arrondir, choisir la fonction
**puis** convertir, car ces fonctions retournent un `float64` :

| | `2.5` | `-2.5` | Règle |
|---|---|---|---|
| `int(x)`, `math.Trunc` | `2` | `-2` | vers zéro |
| `math.Round` | `3` | `-3` | au plus proche ; la moitié s'éloigne de zéro |
| `math.Floor` | `2` | `-3` | vers le bas |
| `math.Ceil` | `3` | `-2` | vers le haut |

Si le flottant ne tient pas dans l'entier (`1e30`, `NaN`, `+Inf`), la conversion réussit mais
la spécification **ne garantit pas la valeur obtenue** : elle peut changer d'un processeur à
l'autre. Il faut vérifier les bornes avant.

Une conversion de variable qui déborde ne panique pas. C'est l'un des rares endroits où Go
laisse passer une erreur silencieuse, et c'est un choix de performance assumé. À valider
soi-même quand la source n'est pas maîtrisée :

```go
if i < 0 || i > math.MaxUint8 {
	return fmt.Errorf("valeur %d hors des bornes d'un byte", i)
}
```

Le test se fait **avant** la conversion : une fois dans un `byte`, plus rien ne distingue
le 44 légitime de celui issu de 300.

Sur une **constante**, au contraire, tout est vérifié : `byte(300)` et `int(3.99)` écrits
tels quels ne compilent pas.

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
)

type Celsius float64

// toByte refuse les valeurs hors bornes au lieu de tronquer.
func toByte(n int) (byte, error) {
	if n < 0 || n > math.MaxUint8 {
		return 0, fmt.Errorf("valeur %d hors des bornes d'un byte", n)
	}
	return byte(n), nil
}

func main() {
	// Élargissante : sans risque
	var small int8 = 100
	fmt.Println("int8 → int64     :", int64(small))

	// Rétrécissante : seuls les 8 bits de droite survivent
	n := 300
	fmt.Printf("300 → byte       : %b → %08b = %d\n", n, byte(n), byte(n))
	fmt.Println("n inchangé       :", n)

	// Signé → non signé : mêmes bits, autre lecture
	var neg int8 = -1
	fmt.Println("int8(-1) → uint8 :", uint8(neg))

	// Entier → flottant : exact jusqu'à 2^53
	big := int64(1)<<53 + 1
	fmt.Println("2^53+1           :", big)
	fmt.Println("aller-retour     :", int64(float64(big)))

	// float64 → float32 : perte de précision
	third := 1.0 / 3
	fmt.Println("1/3 en 64 et 32  :", third, float32(third))

	// Flottant → entier : troncature, ou arrondi choisi
	x, y := 2.5, -2.5
	fmt.Println("int              :", int(x), int(y))
	fmt.Println("Trunc            :", math.Trunc(x), math.Trunc(y))
	fmt.Println("Round            :", int(math.Round(x)), int(math.Round(y)))
	fmt.Println("Floor            :", int(math.Floor(x)), int(math.Floor(y)))
	fmt.Println("Ceil             :", int(math.Ceil(x)), int(math.Ceil(y)))

	// Un type défini se convertit aussi explicitement
	temp := 21.5
	c := Celsius(temp)
	fmt.Printf("type défini      : %v (%T)\n", c, c)

	// Les constantes sont vérifiées à la compilation
	// fmt.Println(byte(300)) // ERREUR : constant 300 overflows byte
	// fmt.Println(int(3.99)) // ERREUR : cannot convert 3.99 … to type int

	// Conversion validée
	for _, v := range [3]int{44, 300, -1} {
		b, err := toByte(v)
		if err != nil {
			fmt.Println("refusé           :", err)
			continue
		}
		fmt.Println("accepté          :", b)
	}
}
```

Sortie :

```
int8 → int64     : 100
300 → byte       : 100101100 → 00101100 = 44
n inchangé       : 300
int8(-1) → uint8 : 255
2^53+1           : 9007199254740993
aller-retour     : 9007199254740992
1/3 en 64 et 32  : 0.3333333333333333 0.33333334
int              : 2 -2
Trunc            : 2 -2
Round            : 3 -3
Floor            : 2 -3
Ceil             : 3 -2
type défini      : 21.5 (main.Celsius)
accepté          : 44
refusé           : valeur 300 hors des bornes d'un byte
refusé           : valeur -1 hors des bornes d'un byte
```

### Texte ↔ nombres : `strconv`

**`strconv` n'est pas une conversion de type.** La chaîne `"42"` contient deux caractères,
`'4'` et `'2'` ; le nombre 42 est un entier en binaire. Rien de commun en mémoire : passer
de l'un à l'autre est une **analyse** (texte → nombre) ou un **formatage** (nombre → texte).
`int("42")` ne compile donc pas.

L'analyse **peut échouer**, d'où le second résultat `err`. Le formatage, lui, réussit
toujours et ne retourne qu'une chaîne.

```go
// Analyser : Parse… et Atoi retournent (valeur, erreur)
n, err := strconv.Atoi("42")               // string → int
h, err := strconv.ParseInt("ff", 16, 64)   // base 16, doit tenir sur 64 bits
u, err := strconv.ParseUint("42", 10, 8)   // non signé, doit tenir sur 8 bits
f, err := strconv.ParseFloat("3.14", 64)
b, err := strconv.ParseBool("true")        // accepte 1, t, T, TRUE, true, True et l'équivalent pour faux

// Formater : une chaîne, jamais d'erreur
strconv.Itoa(42)                           // int → string : "42"
strconv.FormatInt(255, 16)                 // "ff"
strconv.FormatFloat(3.14159, 'f', 2, 64)   // "3.14"
strconv.FormatBool(true)                   // "true"
strconv.Quote("bon\tjour")                 // "\"bon\\tjour\""
```

`Atoi` et `Itoa` viennent du C : *ASCII to integer* et *integer to ASCII*. Ce sont les
raccourcis du cas courant, `int` en base 10.

**Lire la signature `ParseInt(s, base, bitSize)` :**

- `base` : de 2 à 36. La valeur **0** demande de la déduire du préfixe : `0x` (hexa), `0b`
  (binaire), `0o` ou `0` (octal), sinon décimal. En base 0, `010` vaut donc 8.
- `bitSize` : la taille dans laquelle la valeur doit **tenir**. Le résultat est toujours un
  `int64`, mais `ParseInt("300", 10, 8)` retourne une erreur. Après un `bitSize` de 8,
  écrire `int8(n)` est sûr : c'est la bonne façon d'éviter la troncature silencieuse.

**`FormatFloat(f, format, précision, bitSize)`** : `'f'` pour l'écriture décimale, `'e'`
pour la scientifique, `'g'` pour la plus compacte. Une précision de `-1` signifie « le
minimum de chiffres qui redonne exactement ce nombre ».

**Deux familles d'erreurs**, visibles dans le message :

| Message | Cause |
|---|---|
| `invalid syntax` | le texte n'est pas un nombre |
| `value out of range` | c'est un nombre, mais il ne tient pas dans `bitSize` bits |

Ne jamais utiliser la valeur quand `err != nil` : elle vaut `0` pour une erreur de syntaxe,
la borne la plus proche pour un dépassement. Aucune des deux n'est ce qu'a saisi
l'utilisateur.

Le piège capital, déjà signalé en leçon 2 :

```go
string(65)          // "A"  — interprète 65 comme un POINT DE CODE
strconv.Itoa(65)    // "65" — ce qu'on voulait presque toujours
```
`go vet` signale ce cas précis. Écouter l'avertissement. Si l'on veut vraiment le caractère,
l'écrire clairement : `string(rune(65))`.

`fmt.Sprintf("%d", n)` donne le même texte que `strconv.Itoa(n)`. Préférer `strconv` pour
une conversion seule (plus direct, plus rapide), `Sprintf` pour composer une phrase.

#### Programme complet

```go
package main

import (
	"fmt"
	"strconv"
)

func main() {
	// Texte → nombre : toujours vérifier err
	n, err := strconv.Atoi("42")
	fmt.Println("Atoi         :", n+1, err)

	h, err := strconv.ParseInt("ff", 16, 64)
	fmt.Println("base 16      :", h, err)

	u, err := strconv.ParseUint("200", 10, 8)
	fmt.Println("ParseUint    :", uint8(u), err) // sûr : bitSize vaut 8

	f, err := strconv.ParseFloat("3.14", 64)
	fmt.Println("ParseFloat   :", f*2, err)

	b, err := strconv.ParseBool("T")
	fmt.Println("ParseBool    :", b, err)

	// Base 0 : la base vient du préfixe
	for _, s := range [4]string{"255", "0xff", "0b11111111", "0o377"} {
		v, err := strconv.ParseInt(s, 0, 64)
		fmt.Printf("base 0       : %-12s → %d %v\n", s, v, err)
	}

	// Les deux familles d'erreurs, et la valeur à ne pas utiliser
	bad, err := strconv.Atoi("douze")
	fmt.Println("syntaxe      :", bad, "|", err)
	over, err := strconv.ParseInt("300", 10, 8)
	fmt.Println("dépassement  :", over, "|", err)

	// Nombre → texte : jamais d'erreur
	fmt.Println("Itoa         :", strconv.Itoa(42)+"!")
	fmt.Println("FormatInt    :", strconv.FormatInt(255, 16), strconv.FormatInt(255, 2))
	fmt.Println("FormatFloat  :", strconv.FormatFloat(3.14159, 'f', 2, 64),
		strconv.FormatFloat(3.14159, 'e', 2, 64),
		strconv.FormatFloat(3.14159, 'f', -1, 64))
	fmt.Println("FormatBool   :", strconv.FormatBool(true))
	fmt.Println("Quote        :", strconv.Quote("bon\tjour"))

	// Le piège : point de code contre chiffres
	code := 65
	fmt.Println("caractère    :", string(rune(code)))
	fmt.Println("chiffres     :", strconv.Itoa(code), fmt.Sprintf("%d", code))
}
```

Sortie :

```
Atoi         : 43 <nil>
base 16      : 255 <nil>
ParseUint    : 200 <nil>
ParseFloat   : 6.28 <nil>
ParseBool    : true <nil>
base 0       : 255          → 255 <nil>
base 0       : 0xff         → 255 <nil>
base 0       : 0b11111111   → 255 <nil>
base 0       : 0o377        → 255 <nil>
syntaxe      : 0 | strconv.Atoi: parsing "douze": invalid syntax
dépassement  : 127 | strconv.ParseInt: parsing "300": value out of range
Itoa         : 42!
FormatInt    : ff 11111111
FormatFloat  : 3.14 3.14e+00 3.14159
FormatBool   : true
Quote        : "bon\tjour"
caractère    : A
chiffres     : 65 65
```

### `fmt` : les verbes à connaître

Un **verbe** est un emplacement dans la chaîne de format, introduit par `%` : le premier
reçoit le premier argument, le deuxième le suivant, et ainsi de suite. Il décide de la
**présentation**, pas de la valeur : 42 s'affiche `42`, `2a` ou `101010`, mais reste 42.

| Verbe | Effet | Exemple |
|---|---|---|
| `%v` | valeur, format par défaut | `{1 Alice}` |
| `%+v` | idem, **avec les noms de champs** | `{ID:1 Name:Alice}` |
| `%#v` | syntaxe Go complète | `main.User{ID:1, Name:"Alice"}` |
| `%T` | **type** de la valeur | `main.User` |
| `%d` | entier décimal | `42` |
| `%b` `%o` `%x` `%X` | binaire, octal, hexa | `101010` `52` `2a` `2A` |
| `%f` `%.2f` | flottant : 6 décimales par défaut, ou 2 | `3.141590` `3.14` |
| `%e` `%g` | notation scientifique / la plus courte | `3.141590e+00` `3.14159` |
| `%s` | chaîne | `bonjour` |
| `%q` | chaîne **entre guillemets, échappée** | `"bon\tjour"` |
| `%c` | caractère d'un point de code | `A` |
| `%U` | notation Unicode | `U+0041` |
| `%p` | adresse d'un pointeur | `0xc000012345` |
| `%%` | un pourcent littéral | `%` |
| `%t` | booléen | `true` |
| `%w` | enveloppe une erreur (`fmt.Errorf` seulement, leçon 10) | — |

**Que choisir ?** `%v` convient à tout quand la présentation importe peu. Pour un message
destiné à être lu, un verbe précis (`%d`, `%s`, `%.2f`) exprime l'intention, et permet à
`go vet` de signaler une erreur de type.

#### Largeur, précision et drapeaux

Entre `%` et la lettre, on peut préciser l'alignement :
`%[drapeaux][largeur][.précision]verbe`.

| Écriture | Effet | Résultat pour `42`, `"Go"` ou `3.14159` |
|---|---|---|
| `%8d` | 8 colonnes, aligné à droite | `······42` |
| `%-8s` | 8 colonnes, aligné à gauche | `Go······` |
| `%08.2f` | 8 colonnes, 2 décimales, complété de zéros | `00003.14` |
| `%+d` | signe toujours affiché | `+42` |
| `%#x` | « forme alternative » : avec préfixe | `0x2a` |
| `%*d` | largeur passée en argument, **avant** la valeur | selon l'argument |
| `%[1]d` | désigne l'argument par son numéro | réutilise le premier |

(`·` représente une espace.) La largeur est un **minimum** : un contenu plus long n'est
jamais coupé.

#### Les familles de fonctions

Le préfixe indique **où va le texte**, le suffixe **comment il est composé** :

| | sans format | avec retour à la ligne | avec verbes |
|---|---|---|---|
| sortie standard | `Print` | `Println` | `Printf` |
| **retourne** une chaîne | `Sprint` | `Sprintln` | `Sprintf` |
| destination au choix | `Fprint` | `Fprintln` | `Fprintf` |

```go
fmt.Printf("x = %d\n", x)              // écrit sur la sortie standard
s := fmt.Sprintf("x = %d", x)          // RETOURNE la chaîne, n'affiche rien
fmt.Fprintf(os.Stderr, "x = %d\n", x)  // écrit vers une destination au choix
```

`Printf` n'ajoute **pas** de retour à la ligne : le `\n` est à écrire soi-même. À l'inverse,
`Println` ignore les verbes et affiche `%d` tel quel.

`Fprintf` est la plus importante des trois pour du code de production : elle permet
d'écrire vers `os.Stderr`, un fichier, une réponse HTTP ou un buffer de test.

Pourquoi `os.Stderr` pour les erreurs ? La sortie standard transporte le **résultat**, la
sortie d'erreur les **messages**. Avec `go run . > resultat.txt`, le fichier ne contient que
le résultat, et les erreurs restent visibles dans le terminal.

#### Quand le format est faux

`fmt` ne panique pas : il écrit le problème **dans la sortie**, et `go vet` le signale avant
l'exécution (leçon 2).

| Code | Sortie |
|---|---|
| `Printf("%d", "Go")` | `%!d(string=Go)` — mauvais type |
| `Printf("%d")` | `%!d(MISSING)` — argument manquant |
| `Printf("%d", 1, 2)` | `1%!(EXTRA int=2)` — argument en trop |

**`%+v` et `%T` sont les deux outils de débogage les plus rentables du langage.** Devant un
comportement incompréhensible, afficher le type et la structure complète résout la moitié
des cas. `%+v` et `%#v` ne montrent leur pleine utilité que sur les structs (niveau 2), mais
`%T` est utile dès aujourd'hui.

#### Programme complet

Deux anticipations, le temps de couvrir toute la table : une petite struct `User` (un type
qui regroupe plusieurs champs, niveau 2) et `&n`, l'adresse de la variable `n` (niveau 2).

```go
package main

import (
	"fmt"
	"os"
	"strconv"
)

type User struct {
	ID   int
	Name string
}

func main() {
	// Diagnostic
	u := User{ID: 1, Name: "Alice"}
	fmt.Printf("%%v  : %v\n", u)
	fmt.Printf("%%+v : %+v\n", u)
	fmt.Printf("%%#v : %#v\n", u)
	fmt.Printf("%%T  : %T, %T, %T\n", u, 42, 'A')

	// Entiers : %[1]d réutilise le premier argument
	n := 42
	fmt.Printf("entier    : %[1]d %[1]b %[1]o %[1]x %[1]X %#[1]x %+[1]d\n", n)

	// Caractères
	fmt.Printf("caractère : %c %U %q\n", 'é', 'é', 'é')

	// Flottants
	pi := 3.14159
	fmt.Printf("flottant  : %f %.2f %e %g\n", pi, pi, pi, pi)

	// Chaînes et booléens : %q rend visible la tabulation
	s := "bon\tjour"
	fmt.Printf("chaîne    : %s | %q | %x\n", s, s, "Go")
	fmt.Printf("booléen   : %t\n", n > 10)

	// Largeur : les barres montrent les espaces ajoutés
	fmt.Printf("largeur   : |%8d|%-8s|%08.2f|%*d|\n", n, "Go", pi, 5, n)
	fmt.Printf("minimum   : |%3s|\n", "trop long")

	// Adresse d'une variable : différente à chaque exécution
	fmt.Printf("adresse   : %p\n", &n)

	// Sprintf RETOURNE la chaîne
	label := fmt.Sprintf("article-%03d", 7)
	fmt.Println("Sprintf   :", label, len(label))

	// Println ajoute espaces et retour à la ligne, Print non
	fmt.Print("Print     : ", "a", "b", "\n")
	fmt.Println("Println   :", "a", "b")

	// Errorf + %w : ajouter du contexte à une erreur (leçon 10)
	_, err := strconv.Atoi("abc")
	err = fmt.Errorf("lecture de l'âge : %w", err)

	// Fprintf : vers la sortie d'erreur
	fmt.Fprintf(os.Stderr, "erreur    : %v\n", err)
}
```

Sortie :

```
%v  : {1 Alice}
%+v : {ID:1 Name:Alice}
%#v : main.User{ID:1, Name:"Alice"}
%T  : main.User, int, int32
entier    : 42 101010 52 2a 2A 0x2a +42
caractère : é U+00E9 'é'
flottant  : 3.141590 3.14 3.141590e+00 3.14159
chaîne    : bon	jour | "bon\tjour" | 476f
booléen   : true
largeur   : |      42|Go      |00003.14|   42|
minimum   : |trop long|
adresse   : 0xf3b0bc9c030
Sprintf   : article-007 11
Print     : ab
Println   : a b
erreur    : lecture de l'âge : strconv.Atoi: parsing "abc": invalid syntax
```

L'adresse affichée par `%p` sera différente chez vous. Pour voir la séparation des deux
sorties, relancer avec `go run main.go > /dev/null` : seule la ligne `erreur` subsiste.

## Exemple

Ce programme **réunit** les notions de la leçon. Aucune collection ici : les slices et les
maps arrivent aux leçons 6 et 7, les méthodes au niveau 2.

```go
package main

import (
	"fmt"
	"math"
	"os"
	"strconv"
)

type Flags uint8

const (
	Verbose Flags = 1 << iota // 0b001
	DryRun                    // 0b010
	Force                     // 0b100
)

// flagNames décrit les drapeaux actifs. Fonction, pas méthode : les méthodes
// sont au programme du niveau 2.
func flagNames(f Flags) string {
	out := ""
	if f&Verbose != 0 { // pas de parenthèses : & lie plus fort que !=
		out += "verbose"
	}
	if f&DryRun != 0 {
		if out != "" {
			out += ","
		}
		out += "dry-run"
	}
	if f&Force != 0 {
		if out != "" {
			out += ","
		}
		out += "force"
	}
	if out == "" {
		return "aucun"
	}
	return out
}

// safeByte convertit un int en byte en refusant les valeurs hors bornes,
// au lieu de tronquer silencieusement.
func safeByte(n int) (byte, error) {
	if n < 0 || n > math.MaxUint8 {
		return 0, fmt.Errorf("%d hors des bornes [0,255]", n)
	}
	return byte(n), nil
}

func main() {
	f := Verbose | Force
	fmt.Printf("drapeaux : %s (%03b, valeur %d)\n", flagNames(f), uint8(f), f)
	f &^= Force // retirer Force
	fmt.Printf("après retrait : %s (%03b)\n", flagNames(f), uint8(f))

	// Division entière : le piège classique
	reussis, total := 7, 9
	fmt.Printf("faux  : %.2f%%\n", float64(reussis/total)*100) // 0.00%
	fmt.Printf("juste : %.2f%%\n", float64(reussis)/float64(total)*100)

	// Modulo négatif
	x := -7
	fmt.Printf("%d %% 3 = %d, modulo positif = %d\n", x, x%3, ((x%3)+3)%3)

	// Texte → nombre : base 0, la base est déduite du préfixe
	for _, s := range [3]string{"42", "0x1f", "abc"} { // un TABLEAU, vu en leçon 2
		n, err := strconv.ParseInt(s, 0, 64)
		if err != nil {
			fmt.Fprintf(os.Stderr, "%q : %v\n", s, err)
			continue
		}
		fmt.Printf("%-6q → %d (hexa %#x, binaire %b)\n", s, n, n, n)
	}

	// Conversion sûre
	if b, err := safeByte(300); err != nil {
		fmt.Fprintln(os.Stderr, "conversion refusée :", err)
	} else {
		fmt.Println(b)
	}

	// Les verbes de diagnostic sur une valeur simple
	v := 3.14159
	fmt.Printf("%v | %.2f | %e | %T\n", v, v, v, v)
}
```

Sortie :

```
drapeaux : verbose,force (101, valeur 5)
après retrait : verbose (001)
faux  : 0.00%
juste : 77.78%
-7 % 3 = -1, modulo positif = 2
"42"   → 42 (hexa 0x2a, binaire 101010)
"0x1f" → 31 (hexa 0x1f, binaire 11111)
"abc" : strconv.ParseInt: parsing "abc": invalid syntax
conversion refusée : 300 hors des bornes [0,255]
3.14159 | 3.14 | 3.141590e+00 | float64
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `f&Verbose != 0` | `&` a la précédence de `*`, donc plus forte que `!=` : l'expression est correcte sans parenthèses. Les mettre reste préférable dès que l'expression se complique. |
| `f &^= Force` | Retire un drapeau. `f &= ^Force` marcherait aussi ; `&^` est la forme idiomatique Go. |
| `float64(reussis/total)` | La division entière a **déjà eu lieu** : convertir après ne récupère rien. Erreur extrêmement fréquente. |
| `%.2f%%` | `%.2f` affiche le nombre, `%%` le signe pourcent. Un `%` isolé serait pris pour le début d'un verbe. |
| `((x%3)+3)%3` | Rend le modulo toujours positif. Nécessaire pour indexer un tableau circulaire. |
| `strconv.ParseInt(s, 0, 64)` | Base **0** : la base est déduite du préfixe (`0x`, `0b`, `0o`, sinon décimal). Très pratique pour de la configuration. |
| `%-6q` | Les modificateurs se combinent avec tous les verbes : ici, une chaîne entre guillemets, alignée à gauche sur 6 colonnes. |
| `%#x` | Affiche avec le préfixe `0x`. Le drapeau `#` demande la « forme alternative ». |
| `for _, s := range [3]string{…}` | Un **tableau** de taille fixe, connu depuis la leçon 2. Le slice équivalent arrive à la leçon 6. |
| `continue` | Passe à la valeur suivante : `"abc"` est signalé sans interrompre le programme (leçon 5). |
| `if b, err := …; err != nil` | Déclare `b` et `err`, puis teste. Les deux n'existent que dans ce `if`/`else` (leçon 4). |
| `%v` / `%.2f` / `%e` | Trois représentations du même flottant. `%+v` et `%#v` prendront tout leur sens sur les structs, au niveau 2. |

## Erreurs fréquentes

1. **Division entière involontaire** : `a/b*100` sur des entiers. Convertir **avant**.
2. **`float64(a/b)`** au lieu de `float64(a)/float64(b)`.
3. **Croire que `%` est toujours positif** : `-7%3` vaut `-1`.
4. **`x := i++`** : `++` n'est pas une expression en Go.
5. **Appliquer par réflexe la précédence du C** : en Go, `&` lie **plus** fort que `==`, pas moins.
6. **`string(n)`** au lieu de `strconv.Itoa(n)`.
7. **Ignorer l'erreur de `strconv`** : `n, _ := strconv.Atoi(s)` transforme une saisie invalide en `0` silencieux.
8. **Conversion qui tronque** sans validation : `byte(n)` sur une valeur venue de l'extérieur.
9. **`%v` sur une erreur qu'on relaie** au lieu de `%w` : le message est identique, mais l'erreur d'origine n'est plus accessible à l'appelant (leçon 10).
10. **Comparer des flottants avec `==`**.

#### Programme complet

Chaque erreur (✗) à côté de sa correction (✓). Le compilateur n'attrape que la n° 4 ; toutes
les autres **compilent** et donnent un résultat faux sans prévenir.

```go
package main

import (
	"errors"
	"fmt"
	"math"
	"strconv"
)

func main() {
	a, b := 3, 4

	// 1 et 2 : division entière
	fmt.Println(" 1 ✗", a/b*100, "  ✓", float64(a)/float64(b)*100)
	fmt.Println(" 2 ✗", float64(a/b), "  ✓", float64(a)/float64(b))

	// 3 : reste négatif. Quel jour, 3 jours avant lundi (0) ?
	day := 0 - 3
	fmt.Println(" 3 ✗", day%7, "  ✓", ((day%7)+7)%7)

	// 4 : ++ n'est pas une expression
	i := 5
	// x := i++ // ✗ ERREUR : unexpected ++ at end of statement
	i++
	x := i
	fmt.Println(" 4 ✓", x)

	// 5 : précédence. Ces parenthèses, indispensables en C, sont inutiles en Go
	fmt.Println(" 5 ✓", a&b == 0, (a&b) == 0)

	// 6 : point de code au lieu de chiffres. string(n) donnerait le même « H »,
	// mais go vet le signale ; rune(n) rend l'intention explicite
	n := 72
	fmt.Println(" 6 ✗", string(rune(n)), "  ✓", strconv.Itoa(n))

	// 7 : erreur ignorée
	age, _ := strconv.Atoi("3O") // la lettre O, pas un zéro
	fmt.Println(" 7 ✗", age)
	if _, err := strconv.Atoi("3O"); err != nil {
		fmt.Println(" 7 ✓", err)
	}

	// 8 : troncature silencieuse
	size := 1000
	fmt.Println(" 8 ✗", byte(size))
	if size < 0 || size > math.MaxUint8 {
		fmt.Println(" 8 ✓ refusé :", size)
	}

	// 9 : errors.Unwrap retrouve l'erreur enveloppée, si elle l'a été
	cause := errors.New("disque plein")
	lost := fmt.Errorf("sauvegarde : %v", cause)
	kept := fmt.Errorf("sauvegarde : %w", cause)
	fmt.Println(" 9 ✗", lost, "→", errors.Unwrap(lost))
	fmt.Println(" 9 ✓", kept, "→", errors.Unwrap(kept))

	// 10 : égalité de flottants
	p, q := 1.1, 2.2
	fmt.Println("10 ✗", p+q == 3.3, "  ✓", math.Abs(p+q-3.3) < 1e-9)
}
```

Sortie :

```
 1 ✗ 0   ✓ 75
 2 ✗ 0   ✓ 0.75
 3 ✗ -3   ✓ 4
 4 ✓ 6
 5 ✓ true true
 6 ✗ H   ✓ 72
 7 ✗ 0
 7 ✓ strconv.Atoi: parsing "3O": invalid syntax
 8 ✗ 232
 8 ✓ refusé : 1000
 9 ✗ sauvegarde : disque plein → <nil>
 9 ✓ sauvegarde : disque plein → disque plein
10 ✗ false   ✓ true
```

## Bonnes pratiques Go

- Convertir vers le type le plus large **avant** de calculer, pas après.
- Valider explicitement toute conversion rétrécissante sur une donnée non maîtrisée.
- Lire l'espacement de `gofmt` comme un indicateur de précédence ; parenthéser les expressions binaires complexes.
- Toujours traiter l'erreur de `strconv` : c'est une frontière avec le monde extérieur.
- `%q` plutôt que `%s` pour déboguer une chaîne : les espaces et tabulations deviennent visibles.
- `%+v` et `%T` en premier réflexe de diagnostic.
- `fmt.Fprintf(os.Stderr, …)` pour les messages d'erreur, jamais `fmt.Printf`.
- Les drapeaux binaires méritent un type nommé et une méthode `String()` (niveau 2 ; une fonction en attendant).

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"strconv"
)

// Un type nommé : une variable int ne peut pas être passée à la place par mégarde.
type Mode uint8

const (
	Compress Mode = 1 << iota
	Encrypt
)

// modeName décrit le mode ; ce sera une méthode String() au niveau 2.
func modeName(m Mode) string {
	switch m {
	case Compress:
		return "compression"
	case Encrypt:
		return "chiffrement"
	case Compress | Encrypt:
		return "compression+chiffrement"
	default:
		return fmt.Sprintf("Mode(%03b)", uint8(m))
	}
}

// parsePort traite l'erreur de strconv et laisse bitSize valider la borne haute.
func parsePort(s string) (uint16, error) {
	n, err := strconv.ParseUint(s, 10, 16)
	if err != nil {
		return 0, fmt.Errorf("port invalide : %w", err)
	}
	return uint16(n), nil // sûr : ParseUint a vérifié les 16 bits
}

func main() {
	// Élargir AVANT de calculer
	var width, height int32 = 50_000, 50_000
	fmt.Println("trop tard :", int64(width*height))
	fmt.Println("à temps   :", int64(width)*int64(height))

	// Parenthèses quand && et || se mélangent
	mode := Compress | Encrypt
	urgent, small := false, true
	fmt.Println("envoyer   :", (urgent || small) && mode&Encrypt != 0)
	fmt.Println("mode      :", modeName(mode), "|", modeName(4))

	// Diagnostic : %s cache la tabulation finale, %q la montre
	name := "alice\t"
	fmt.Printf("%%s        : %s|\n", name)
	fmt.Printf("%%q        : %q\n", name)
	fmt.Printf("%%+v et %%T : %+v %T\n", mode, mode)

	// Erreurs traitées, et envoyées sur os.Stderr
	for _, s := range [3]string{"8080", "70000", "http"} {
		port, err := parsePort(s)
		if err != nil {
			fmt.Fprintln(os.Stderr, "erreur    :", err)
			continue
		}
		fmt.Println("port      :", port)
	}
}
```

Sortie :

```
trop tard : -1794967296
à temps   : 2500000000
envoyer   : true
mode      : compression+chiffrement | Mode(100)
%s        : alice	|
%q        : "alice\t"
%+v et %T : 3 main.Mode
port      : 8080
erreur    : port invalide : strconv.ParseUint: parsing "70000": value out of range
erreur    : port invalide : strconv.ParseUint: parsing "http": invalid syntax
```

## Ce que je dois retenir

- `/` entre entiers est une **division entière** ; `%` prend le signe du **dividende**.
- Division par zéro : refusée à la compilation si le `0` est écrit dans le code (`n / 0`), **panique** entre entiers, `±Inf` ou `NaN` entre flottants.
- `++` et `--` sont des **instructions**, jamais des expressions.
- `&&` et `||` s'arrêtent **dès que le résultat est connu** : la garde se place à gauche.
- `&^` (*bit clear*) est spécifique à Go et sert à retirer des drapeaux.
- `&` a la précédence de `*`, `|` celle de `+` — **l'inverse du C**, dont Go corrige ici un piège célèbre.
- Une conversion numérique qui déborde **tronque en silence** (sur une variable) : valider **avant**.
- `strconv` ≠ conversion de type : c'est une analyse qui peut **échouer**.
- `%v`, `%+v`, `%#v`, `%T`, `%q` : les cinq verbes du quotidien.

➡️ [Exercices](exercices.md)
