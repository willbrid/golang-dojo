# Leçon 4 — Conditions et branchements

## Objectifs

1. Écrire un `if` idiomatique, avec instruction d'initialisation.
2. Pratiquer le *early return*, la forme de code Go par excellence.
3. Maîtriser le `switch`, qui ne ressemble à celui d'aucun autre langage courant.

## Explication

### `if` : pas de parenthèses, accolades obligatoires

```go
if x > 10 {
	fmt.Println("grand")
} else if x > 5 {
	fmt.Println("moyen")
} else {
	fmt.Println("petit")
}
```

Pas de parenthèses autour de la condition ; accolades **obligatoires** même pour une seule
instruction — ce qui élimine d'emblée le bug du `if` sans accolades suivi de deux
instructions. La condition doit être un `bool` : `if x { … }` avec `x` entier ne compile
pas, et `if x = 5` non plus puisqu'une affectation n'est pas une expression.

L'accolade ouvrante doit rester sur la même ligne, conséquence de l'insertion automatique
des points-virgules (leçon 1).

#### Programme complet

```go
package main

import "fmt"

func size(x int) string {
	if x > 10 {
		return "grand"
	} else if x > 5 {
		return "moyen"
	} else {
		return "petit"
	}
}

func main() {
	fmt.Println(size(20), size(7), size(1))

	// La condition est un bool, et rien d'autre.
	n, name := 3, ""
	// if n { } // ERREUR : non-boolean condition in if statement
	// if n = 5 { } // ERREUR : cannot use assignment n = 5 as value
	if n != 0 {
		fmt.Println("n n'est pas nul")
	}
	if name == "" { // une chaîne vide n'est pas « fausse » : il faut le demander
		fmt.Println("nom vide")
	}

	// Une condition composée, puis la même avec un nom : la seconde se lit.
	age, member := 25, true
	if age >= 18 && member || age >= 65 {
		fmt.Println("tarif réduit")
	}
	adultMember := age >= 18 && member
	senior := age >= 65
	if adultMember || senior {
		fmt.Println("tarif réduit")
	}
}
```

Sortie :

```
grand moyen petit
n n'est pas nul
nom vide
tarif réduit
tarif réduit
```

### L'instruction d'initialisation : l'idiome le plus courant de Go

```go
if v, ok := m[key]; ok {
	fmt.Println(v)
}   // v et ok n'existent plus ici

if err := doSomething(); err != nil {
	return err
}

if n := len(s); n > 100 {
	return fmt.Errorf("trop long : %d", n)
}
```

La variable déclarée avant le `;` n'existe que dans le `if` et ses `else`. C'est l'idiome le
plus fréquent du langage : il **limite la portée** au strict nécessaire, ce qui évite le
masquage accidentel et signale au lecteur que la valeur n'est pas utile plus loin.

#### Programme complet

```go
package main

import (
	"fmt"
	"strconv"
)

func double(s string) (int, error) {
	// n et err n'existent que dans le if et son else.
	if n, err := strconv.Atoi(s); err != nil {
		return 0, fmt.Errorf("double : %w", err)
	} else {
		return 2 * n, nil
	}
}

func main() {
	fmt.Println(double("21"))
	fmt.Println(double("deux"))

	// La forme « virgule ok » sur une map (leçon 7)
	stock := map[string]int{"pomme": 0}
	if n, ok := stock["pomme"]; ok {
		fmt.Println("pomme connue, quantité", n)
	}
	if _, ok := stock["poire"]; !ok {
		fmt.Println("poire inconnue")
	}

	// La portée protège du masquage : ce n est distinct de celui du if.
	n := 100
	if n := len("Go"); n < n+1 {
		fmt.Println("dans le if :", n)
	}
	fmt.Println("dehors     :", n)

	if size := len("abc"); size > 2 {
		fmt.Println("taille", size)
	}
	// fmt.Println(size) // ERREUR : undefined: size
}
```

Sortie :

```
42 <nil>
0 double : strconv.Atoi: parsing "deux": invalid syntax
pomme connue, quantité 0
poire inconnue
dans le if : 2
dehors     : 100
taille 3
```

### *Early return* : la forme de code Go par excellence

```go
// À éviter : imbrication en escalier
func process(u *User) error {
	if u != nil {
		if u.Active {
			if err := save(u); err == nil {
				return nil
			} else {
				return err
			}
		} else {
			return errors.New("inactif")
		}
	}
	return errors.New("nil")
}

// Idiomatique : les cas d'erreur sortent tôt, le chemin normal reste à gauche
func process(u *User) error {
	if u == nil {
		return errors.New("utilisateur nil")
	}
	if !u.Active {
		return errors.New("utilisateur inactif")
	}
	return save(u)
}
```

La règle, énoncée par *Effective Go* et les *Go Code Review Comments* : **le chemin heureux
reste aligné à gauche**, les cas d'erreur sortent immédiatement. On lit la fonction en diagonale sans dérouler
mentalement une pile de `else`. Un `else` après un `return` est presque toujours du bruit —
c'est l'une des remarques les plus fréquentes en revue de code Go.

Les deux versions ci-dessous donnent exactement les mêmes réponses. Seule leur lecture change : dans
la seconde, chaque condition d'échec se vérifie, puis s'oublie.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

// nested : le cas normal est enfoui au milieu.
func nested(balance, amount int, blocked bool) (int, error) {
	if !blocked {
		if amount > 0 {
			if balance >= amount {
				return balance - amount, nil
			} else {
				return balance, errors.New("solde insuffisant")
			}
		} else {
			return balance, errors.New("montant invalide")
		}
	}
	return balance, errors.New("compte bloqué")
}

// withdraw : les refus sortent tôt, le cas normal reste à gauche et en dernier.
func withdraw(balance, amount int, blocked bool) (int, error) {
	if blocked {
		return balance, errors.New("compte bloqué")
	}
	if amount <= 0 {
		return balance, errors.New("montant invalide")
	}
	if balance < amount {
		return balance, errors.New("solde insuffisant")
	}
	return balance - amount, nil
}

func main() {
	fmt.Println(withdraw(100, 30, false))
	fmt.Println(withdraw(100, 300, false))
	fmt.Println(withdraw(100, -5, false))
	fmt.Println(withdraw(100, 30, true))

	// Même comportement sur un grand nombre de cas
	same := true
	for b := range 5 {
		for a := range 7 {
			r1, e1 := nested(b, a-1, a == 3)
			r2, e2 := withdraw(b, a-1, a == 3)
			if r1 != r2 || fmt.Sprint(e1) != fmt.Sprint(e2) {
				same = false
			}
		}
	}
	fmt.Println("versions équivalentes :", same)
}
```

Sortie :

```
70 <nil>
100 solde insuffisant
100 montant invalide
100 compte bloqué
versions équivalentes : true
```

### `switch` : sans `break`, et beaucoup plus puissant

```go
switch day {
case "samedi", "dimanche":     // plusieurs valeurs par cas
	fmt.Println("week-end")
case "lundi":
	fmt.Println("courage")
default:
	fmt.Println("semaine")
}
```

Différences majeures avec C, Java ou JavaScript :

- **Pas de `break` à écrire** : Go ne « tombe » pas d'un cas au suivant. L'oubli de `break`,
  bug classique en C, n'existe pas.
- Pour forcer le passage au cas suivant : `fallthrough` — rare, et il faut le justifier.
  Il passe au cas suivant **sans réévaluer sa condition**.
- Un cas peut lister **plusieurs valeurs**.
- Le `default` peut se placer n'importe où, mais la convention est de le mettre en dernier.

**Le switch sans expression** remplace avantageusement les cascades de `if / else if` :

```go
switch {
case score >= 90:
	grade = "A"
case score >= 80:
	grade = "B"
default:
	grade = "F"
}
```

Les cas sont évalués **dans l'ordre** : le premier vrai gagne. C'est pourquoi
`score >= 90` doit précéder `score >= 80`.

Il accepte aussi une instruction d'initialisation :

```go
switch hour := time.Now().Hour(); {
case hour < 12:
	return "bonjour"
default:
	return "bonsoir"
}
```

Enfin, `switch` s'utilise sur n'importe quel type **comparable**, y compris des types
personnalisés — et il existe une forme spéciale, le **switch de type**
(`switch v := x.(type)`), réservée aux interfaces et vue au niveau 2.

Un `break` peut tout de même servir dans un `switch` : pour quitter un cas **avant sa fin**, au milieu
d'un `if`. Il quitte alors le `switch`, pas la boucle qui l'entoure (leçon 5).

#### Programme complet

```go
package main

import "fmt"

func kind(day string) string {
	switch day {
	case "samedi", "dimanche": // plusieurs valeurs
		return "week-end"
	case "lundi":
		return "courage"
	default:
		return "semaine"
	}
}

// grade : switch sans expression, le premier cas vrai gagne.
func grade(score int) string {
	switch {
	case score >= 90:
		return "A"
	case score >= 80:
		return "B"
	default:
		return "F"
	}
}

// wrongGrade : les mêmes cas, dans le mauvais ordre. « A » est inatteignable.
func wrongGrade(score int) string {
	switch {
	case score >= 80:
		return "B"
	case score >= 90:
		return "A"
	default:
		return "F"
	}
}

func greet(hour int) string {
	switch h := hour % 24; { // instruction d'initialisation : le « ; » est obligatoire ici
	case h < 12:
		return "bonjour"
	default:
		return "bonsoir"
	}
}

// rights cumule les droits : l'usage légitime, et rare, de fallthrough.
func rights(level int) string {
	out := ""
	switch level {
	case 3:
		out += "supprimer "
		fallthrough // chaque niveau a aussi les droits du niveau inférieur
	case 2:
		out += "écrire "
		fallthrough
	case 1:
		out += "lire"
	}
	return out
}

func main() {
	fmt.Println(kind("dimanche"), kind("lundi"), kind("mardi"))
	fmt.Println(grade(95), grade(85), grade(10))
	fmt.Println(wrongGrade(95))
	fmt.Println(greet(9), greet(20), greet(25))
	fmt.Println(rights(3))
	fmt.Println(rights(1))

	switch n := 4; n {
	case 4:
		if n%2 == 0 {
			break // sort du switch : la ligne suivante n'est pas exécutée
		}
		fmt.Println("jamais affiché")
	}
	fmt.Println("fin")
}
```

Sortie :

```
week-end courage semaine
A B F
B
bonjour bonsoir bonjour
supprimer écrire lire
lire
fin
```

### `goto` : il existe, on ne s'en sert pas

Go possède `goto`, restreint à la fonction courante, avec interdiction de sauter par-dessus
une déclaration de variable ou à l'intérieur d'un autre bloc. En pratique, on ne le rencontre presque que dans du code généré et
dans quelques boucles très chaudes de la bibliothèque standard. Le connaître suffit ; les
labels sur les boucles (leçon 5) couvrent les besoins légitimes.

#### Programme complet

```go
package main

import "fmt"

func main() {
	// Une boucle écrite avec goto : elle fonctionne, et rien n'y signale une boucle.
	i := 0
again:
	fmt.Print(i, " ")
	i++
	if i < 3 {
		goto again
	}
	fmt.Println()

	// La même, comme on l'écrit vraiment.
	for i := range 3 {
		fmt.Print(i, " ")
	}
	fmt.Println()

	// Interdit : sauter par-dessus une déclaration.
	// goto end; x := 1; _ = x; end: // ERREUR : goto end jumps over declaration of x
}
```

Sortie :

```
0 1 2 
0 1 2
```

## Exemple

Aucune boucle ni collection ici : elles arrivent aux leçons suivantes.

```go
package main

import (
	"fmt"
	"os"
	"strconv"
)

// classify range une note dans une mention.
// Un switch sans expression remplace cinq if/else if.
func classify(score int) string {
	switch {
	case score < 0 || score > 100:
		return "invalide"
	case score >= 90:
		return "excellent"
	case score >= 75:
		return "bien"
	case score >= 50:
		return "passable"
	default:
		return "insuffisant"
	}
}

// grade valide puis convertit — early return systématique, aucun else.
func grade(raw string) (string, error) {
	if raw == "" {
		return "", fmt.Errorf("note vide")
	}
	n, err := strconv.Atoi(raw)
	if err != nil {
		return "", fmt.Errorf("note %q : %w", raw, err)
	}
	if n < 0 || n > 100 {
		return "", fmt.Errorf("note %d hors des bornes [0,100]", n)
	}
	return classify(n), nil
}

// season utilise un switch à plusieurs valeurs par cas.
func season(month int) string {
	switch month {
	case 12, 1, 2:
		return "hiver"
	case 3, 4, 5:
		return "printemps"
	case 6, 7, 8:
		return "été"
	case 9, 10, 11:
		return "automne"
	default:
		return "mois invalide"
	}
}

// triangle classe un triangle à partir de ses côtés.
// L'ordre des cas est porteur de sens : on rejette d'abord l'impossible.
func triangle(a, b, c int) string {
	switch {
	case a <= 0 || b <= 0 || c <= 0:
		return "côtés invalides"
	case a+b <= c || a+c <= b || b+c <= a:
		return "inégalité triangulaire non respectée"
	case a == b && b == c:
		return "équilatéral"
	case a == b || b == c || a == c:
		return "isocèle"
	default:
		return "scalène"
	}
}

func main() {
	if len(os.Args) < 2 { // sans ce test, os.Args[1] paniquerait
		fmt.Fprintln(os.Stderr, "usage : go run . <note>")
		os.Exit(2)
	}

	if g, err := grade(os.Args[1]); err != nil {
		fmt.Fprintf(os.Stderr, "refusé : %v\n", err)
		os.Exit(1)
	} else {
		// Ici un else est justifié : les deux branches font des choses différentes,
		// et g n'existe que dans la portée du if.
		fmt.Printf("mention : %s\n", g)
	}

	fmt.Println(season(7))
	fmt.Println(triangle(3, 4, 5))
	fmt.Println(triangle(2, 2, 9))

	// Instruction d'initialisation : m n'existe que dans le if.
	if m := 13; season(m) == "mois invalide" {
		fmt.Printf("%d n'est pas un mois\n", m)
	}
}
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `switch {` sans expression | Remplace une cascade de `if/else if`. Les cas sont testés **dans l'ordre** : intervertir deux lignes change le résultat. |
| Le cas de rejet en premier | Placer les cas invalides en tête est un réflexe : le reste de la fonction peut alors supposer une entrée valide. |
| `grade` en *early return* | Trois conditions d'échec, trois sorties, aucune imbrication. |
| `%w` | Enveloppe l'erreur de `strconv` pour ne pas perdre sa cause. Approfondi en leçon 10. |
| `case 12, 1, 2:` | Plusieurs valeurs par cas, sans `break` ni `fallthrough`. |
| Le `else` de `main` | Contre-exemple assumé : il est acceptable ici parce que `g` n'existe que dans la portée du `if`. Après un `return`, en revanche, il serait du bruit. |
| `if m := 13; …` | Instruction d'initialisation : `m` disparaît après le `if`. |

## Erreurs fréquentes

1. **Mettre des parenthèses** : `if (x > 10) {` compile mais `gofmt` les retire. Ce n'est pas du Go.
2. **Écrire `break` à la fin de chaque `case`** : inutile. Réflexe importé du C.
3. **`else` après un `return`** : bruit visuel, systématiquement signalé en revue.
4. **Ordre des cas d'un `switch` sans expression** : mettre `score >= 50` avant `score >= 90` fait que personne n'atteint jamais « excellent ».
5. **Oublier le `default`** dans un `switch` sur une énumération : les valeurs hors énumération passent silencieusement.
6. **Croire que `if x` fonctionne** avec un entier ou une chaîne : Go exige un `bool`.
7. **Condition trop longue** : `if a && b || c && !d` est illisible. Extraire dans une fonction nommée ou des variables intermédiaires.
8. **`fallthrough` par habitude** : il ne réévalue pas la condition du cas suivant, ce qui surprend.

#### Programme complet

```go
package main

import "fmt"

type Color int

const (
	Red Color = iota
	Green
)

// 5. Sans default ni retour explicite pour l'inattendu, l'appelant reçoit "" sans explication.
func silent(c Color) (name string) {
	switch c {
	case Red:
		name = "rouge"
	case Green:
		name = "vert"
	}
	return name
}

func explicit(c Color) string {
	switch c {
	case Red:
		return "rouge"
	case Green:
		return "vert"
	default:
		return fmt.Sprintf("couleur inconnue (%d)", int(c))
	}
}

// 7. La condition illisible, extraite dans une fonction qui la nomme.
func canPublish(author, reviewed, frozen bool) bool {
	return author && reviewed && !frozen
}

func main() {
	fmt.Printf("%q\n", silent(Color(7)))
	fmt.Printf("%q\n", explicit(Color(7)))

	// 8. fallthrough ne réévalue PAS la condition du cas suivant.
	n := 1
	switch {
	case n == 1:
		fmt.Println("n vaut 1")
		fallthrough
	case n > 100:
		fmt.Println("affiché alors que n > 100 est faux")
	}

	if canPublish(true, true, false) {
		fmt.Println("publication")
	}
}
```

Sortie :

```
""
"couleur inconnue (7)"
n vaut 1
affiché alors que n > 100 est faux
publication
```

## Bonnes pratiques Go

- *Early return* systématique ; garder le chemin normal aligné à gauche.
- `if v, ok := …; ok` pour limiter la portée des variables temporaires.
- `switch` sans expression dès qu'il y a trois branches ou plus.
- Toujours un `default` sur un `switch` qui produit une valeur — même s'il ne fait que
  signaler l'inattendu.
- Nommer les conditions complexes : `if isEligible(u) && hasQuota(u)` plutôt qu'une
  expression de trois lignes.
- Ne pas utiliser `goto`.

#### Programme complet

```go
package main

import (
	"fmt"
	"strconv"
)

func isWorkingAge(n int) bool { return n >= 16 && n < 65 }

// fare combine les règles de la leçon : retours anticipés, switch sans expression, default.
func fare(raw string) (string, error) {
	age, err := strconv.Atoi(raw)
	if err != nil {
		return "", fmt.Errorf("âge %q : %w", raw, err)
	}
	if age < 0 {
		return "", fmt.Errorf("âge négatif : %d", age)
	}
	switch {
	case age < 4:
		return "gratuit", nil
	case isWorkingAge(age):
		return "plein tarif", nil
	default:
		return "tarif réduit", nil
	}
}

func main() {
	for i := range 5 {
		// Une valeur différente à chaque tour, sans collection.
		raw := ""
		switch i {
		case 0:
			raw = "2"
		case 1:
			raw = "30"
		case 2:
			raw = "70"
		case 3:
			raw = "-1"
		default:
			raw = "abc"
		}
		if f, err := fare(raw); err != nil {
			fmt.Println("refusé :", err)
		} else {
			fmt.Println(raw, "->", f)
		}
	}
}
```

Sortie :

```
2 -> gratuit
30 -> plein tarif
70 -> tarif réduit
refusé : âge négatif : -1
refusé : âge "abc" : strconv.Atoi: parsing "abc": invalid syntax
```

## Ce que je dois retenir

- `if` sans parenthèses, accolades obligatoires, condition **strictement booléenne**.
- L'instruction d'initialisation (`if v, ok := …; ok`) limite la portée : idiome n°1 de Go.
- **Early return** : les erreurs sortent tôt, le cas normal reste à gauche, pas d'`else`.
- Dans un `switch`, le `break` est **implicite** : rien à écrire. Plusieurs valeurs par cas ;
  il fonctionne sans expression.
- Les cas d'un `switch` sans expression sont évalués **dans l'ordre**.

➡️ [Exercices](exercices.md)
