# Leçon 2 — Variables, constantes et types primitifs

## Objectifs

1. Déclarer une variable des trois façons possibles et savoir laquelle choisir.
2. Expliquer la **zéro-valeur** et pourquoi Go n'a pas de variable « non initialisée ».
3. Choisir le bon type entier ou flottant, et comprendre pourquoi Go refuse les conversions implicites.
4. Utiliser `const` et `iota`, et comprendre les **constantes non typées**, spécificité méconnue de Go.

## Explication

### Trois façons de déclarer

```go
var x int = 42   // 1. explicite : type ET valeur
var y = 42       // 2. type déduit de la valeur
z := 42          // 3. déclaration courte — seulement DANS une fonction
var w int        // 4. sans valeur → zéro-valeur (ici 0)
```

Règle de choix, celle qu'appliquent les développeurs Go :

- **`:=` par défaut**, dans les fonctions. C'est la forme la plus courante et la plus lisible.
- **`var`** au niveau du package (obligatoire : `:=` y est interdit), ou quand on veut la
  zéro-valeur (`var buf bytes.Buffer`), ou quand le type déduit ne serait pas le bon
  (`var ratio float64 = 3` — sans quoi `3` donnerait un `int`).

Deux précisions utiles avant le programme. D'abord, `:=` **exige au moins une variable nouvelle** à
sa gauche : `a, b := 1, 2` puis `b, c := 3, 4` est accepté, `b` y est simplement réaffectée. Ensuite,
`var` accepte un bloc parenthésé, pratique au niveau du package.

#### Programme complet

```go
package main

import (
	"bytes"
	"fmt"
)

// Au niveau du package : var obligatoire, seul ou en bloc.
var (
	appName = "démo" // type déduit : string
	counter int      // zéro-valeur : 0
)

// total := 3 // ERREUR : syntax error: non-declaration statement outside function body

func main() {
	var x int = 42 // 1. type et valeur
	var y = 42     // 2. type déduit
	z := 42        // 3. forme courte
	var w int      // 4. zéro-valeur
	fmt.Println(x, y, z, w, appName, counter)

	// Quand le type déduit n'est pas le bon, var l'impose.
	auto := 3
	var ratio float64 = 3
	fmt.Printf("auto : %T, ratio : %T\n", auto, ratio)

	// Quand la zéro-valeur est ce qu'on veut, var le dit clairement.
	var buf bytes.Buffer
	buf.WriteString("prêt sans initialisation")
	fmt.Println(buf.String())

	// Plusieurs variables ; := réaffecte b, parce que c est nouvelle.
	a, b := 1, 2
	b, c := 3, 4
	fmt.Println(a, b, c)
	// a, b := 5, 6 // ERREUR : no new variables on left side of :=
}
```

Sortie :

```
42 42 42 0 démo 0
auto : int, ratio : float64
prêt sans initialisation
1 3 4
```

### La zéro-valeur : il n'y a pas de « non initialisé » en Go

Toute variable déclarée sans valeur reçoit la **zéro-valeur** de son type. Ce n'est pas
un détail : c'est un principe de conception qui élimine toute une classe de bugs.

| Type | Zéro-valeur |
|---|---|
| tous les entiers, flottants | `0` |
| `bool` | `false` |
| `string` | `""` (chaîne vide, **pas** `nil`) |
| pointeur, slice, map, channel, fonction, interface | `nil` |
| struct | une struct dont **chaque champ** vaut sa propre zéro-valeur |

Le corollaire idiomatique : **concevoir ses types pour que la zéro-valeur soit utile**.
`var b bytes.Buffer` est immédiatement utilisable ; `var mu sync.Mutex` est un mutex
déverrouillé prêt à l'emploi. Aucun constructeur n'est nécessaire. C'est un critère de
qualité d'API auquel on reviendra au niveau 2.

#### `nil` n'est pas ce que `fmt` affiche

Piège majeur : l'affichage d'une valeur nil ne ressemble pas à `nil`.

```go
var s []int
var m map[string]int
var p *int

fmt.Printf("%v %v %v\n", s, m, p)          // []  map[]  <nil>
fmt.Println(s == nil, m == nil, p == nil)   // true true true
```

Les trois valeurs **sont** nil. Mais `%v` sur une slice ou une map imprime leur
**contenu** : une slice nil n'a aucun élément (`[]`), une map nil aucune entrée
(`map[]`). Un pointeur n'a pas de contenu — la seule chose à en dire est qu'il ne
pointe nulle part (`<nil>`).

**Ne jamais conclure « ce n'est pas nil » parce qu'on voit `[]`. Pour tester nil, on
compare à nil.**

#### Une slice nil est utilisable ; une map nil ne l'est qu'en lecture

C'est l'asymétrie qui piège tout le monde.

| | slice nil | map nil |
|---|---|---|
| `len` | `0` ✅ | `0` ✅ |
| lire / parcourir (`range`) | ✅ | ✅ |
| **ajouter un élément** | `append` ✅ **fonctionne** | **panique** ❌ |

```go
var s []int
s = append(s, 1)            // OK : append alloue et RETOURNE une nouvelle slice

var m map[string]int
fmt.Println(m["absent"])    // OK : 0 — lire ne réclame aucun stockage
m["x"] = 1                  // panic: assignment to entry in nil map
```

La lecture d'une clé absente rend la zéro-valeur du type des valeurs, table allouée ou
non : rien à allouer, tout est cohérent. L'écriture, elle, réclame une table qui
n'existe pas. Go aurait pu l'allouer en silence ; il a choisi de paniquer, parce qu'une
map nil est presque toujours une map qu'on a **oublié** d'initialiser — mieux vaut
l'échec bruyant que l'écriture dans une structure que personne ne verra jamais.

`append` s'en sort parce qu'il **retourne** la nouvelle slice ; une map se modifie en
place, il n'y a pas de valeur de retour où glisser la table fraîchement créée. D'où le
`make` obligatoire.

Le bug classique, celui qu'on rencontre en vrai :

```go
type Config struct {
	Tags map[string]string   // nil tant que personne n'a appelé make()
}

var c Config
c.Tags["env"] = "prod"       // panic
```

Une struct dont la zéro-valeur contient une map n'est **pas** utilisable en écriture :
c'est le contre-exemple direct du principe « la zéro-valeur doit être utile ».

#### Pourquoi un tableau, lui, ne peut pas être nil

`var t [3]int` affiche `[0 0 0]`, jamais `nil`. La raison est structurelle :

- **Un tableau est une valeur**, et sa taille fait partie de son type — `[3]int` et
  `[4]int` sont deux types *différents*. Les trois entiers existent en mémoire dès la
  déclaration ; il n'y a aucun état « absent » à représenter.
- **Une slice est un descripteur de trois mots** : pointeur vers un tableau
  sous-jacent, longueur, capacité. Sa zéro-valeur, ce sont ces trois mots à zéro — donc
  un pointeur nil, `len` 0, `cap` 0.

Conséquence pratique, développée au niveau 2 : passer un `[3]int` à une fonction copie
les trois entiers ; passer une `[]int` copie trois mots, quelle que soit la taille des
données.

#### Programme complet

```go
package main

import (
	"bytes"
	"fmt"
	"sync"
)

type Point struct {
	X, Y  int
	Label string
}

type Config struct {
	Tags map[string]string
}

func main() {
	// Une zéro-valeur par famille de types
	var (
		i  int
		f  float64
		b  bool
		s  string
		pt Point
		t  [3]int
	)
	fmt.Printf("%v %v %v %q %+v %v\n", i, f, b, s, pt, t)

	// Utilisables sans initialisation
	var buf bytes.Buffer
	var mu sync.Mutex
	mu.Lock()
	buf.WriteString("ok")
	mu.Unlock()
	fmt.Println(buf.String())

	// nil n'est pas ce que fmt affiche
	var sl []int
	var m map[string]int
	var p *int
	fmt.Println(sl, m, p)
	fmt.Println(sl == nil, m == nil, p == nil)
	fmt.Println(sl == nil, []int{} == nil) // une slice vide, elle, n'est pas nil : même affichage []

	// Slice nil : tout fonctionne. Map nil : lecture seulement.
	fmt.Println(len(sl), len(m), m["absent"])
	sl = append(sl, 1)
	fmt.Println(sl)
	tryWrite(m)

	// Le bug classique, puis sa correction
	var c Config
	fmt.Println("Tags nil :", c.Tags == nil)
	c.Tags = make(map[string]string)
	c.Tags["env"] = "prod"
	fmt.Println(c.Tags)

	// Un tableau est une valeur : l'affecter le copie en entier.
	u := t
	u[0] = 9
	fmt.Println(t, u)
	// fmt.Println(t == nil) // ERREUR : invalid operation: t == nil (mismatched types [3]int and untyped nil)
}

// tryWrite écrit dans m et affiche la panique au lieu d'arrêter le programme.
// (defer et recover sont étudiés au niveau 2, leçon 7.)
func tryWrite(m map[string]int) {
	defer func() { fmt.Println("panique :", recover()) }()
	m["x"] = 1
}
```

Sortie :

```
0 0 false "" {X:0 Y:0 Label:} [0 0 0]
ok
[] map[] <nil>
true true true
true false
0 0 0
[1]
panique : assignment to entry in nil map
Tags nil : true
map[env:prod]
[0 0 0] [9 0 0]
```

### Les types primitifs

```go
// Entiers signés            Entiers non signés
int8  int16  int32  int64    uint8  uint16  uint32  uint64
int                          uint      uintptr
// Flottants        Complexes          Autres
float32 float64     complex64/128      bool  string  byte  rune
```

(`error` est lui aussi prédéclaré, mais ce n'est pas un type primitif : c'est une interface,
leçon 10.)

Points à retenir :

- **`int` fait 64 bits** sur toutes les plateformes modernes (amd64, arm64), mais la
  spécification dit seulement « au moins 32 bits ». **Utiliser `int` par défaut** pour
  tout ce qui compte des choses : indices, longueurs, quantités.
- `byte` est un **alias** de `uint8`, `rune` un alias de `int32`. Un alias n'est pas un
  type distinct : c'est exactement le même type sous un autre nom, choisi pour exprimer
  l'intention (`byte` = octet de données, `rune` = point de code Unicode).
- **`float64` par défaut** pour les flottants ; `float32` seulement si la mémoire ou un
  format externe l'impose.
- **Jamais de flottant pour de l'argent.** Avec des variables `float64`, `0.1 + 0.2` vaut
  `0.30000000000000004`, pas `0.3`. Utiliser des
  entiers de centimes, ou une bibliothèque décimale.
- `uint` ne sert *pas* à dire « ce nombre est positif ». Il sert aux masques de bits et
  aux protocoles binaires. Piège classique : avec `n` non signé,
  `for i := n - 1; i >= 0; i--` boucle éternellement. `i >= 0` est toujours vrai, car
  `0 - 1` donne un nombre énorme au lieu de −1.

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
	"strconv"
)

func main() {
	// Bornes : elles viennent du nombre de bits.
	fmt.Println("int8   :", math.MinInt8, math.MaxInt8)
	fmt.Println("uint8  :", 0, math.MaxUint8)
	fmt.Println("int64  :", math.MinInt64, math.MaxInt64)
	fmt.Println("int    :", strconv.IntSize, "bits sur cette machine")

	// Alias : byte EST uint8, rune EST int32. Aucune conversion nécessaire.
	var b byte = 'A'
	var u uint8 = b
	var r rune = 'é'
	fmt.Printf("%T %T %T : %d %d %d\n", b, u, r, b, u, r)

	// float32 perd de la précision bien plus tôt que float64.
	var small float32 = 16_777_216 // 2^24
	var big float64 = 16_777_216
	fmt.Println(small+1 == small, big+1 == big)

	// Jamais de flottant pour de l'argent.
	x, y := 0.1, 0.2
	fmt.Println("euros    :", x+y, x+y == 0.3)
	cents := 10 + 20
	fmt.Printf("centimes : %d,%02d €\n", cents/100, cents%100)

	// Non signé : sous 0, on repart du maximum.
	var n uint8 = 0
	n--
	fmt.Println("0 - 1    :", n)

	// Complexes : rares, mais prédéclarés.
	z := complex(3, 4)
	fmt.Println("complexe :", z, real(z), imag(z))
}
```

Sortie :

```
int8   : -128 127
uint8  : 0 255
int64  : -9223372036854775808 9223372036854775807
int    : 64 bits sur cette machine
uint8 uint8 int32 : 65 65 233
true false
euros    : 0.30000000000000004 false
centimes : 0,30 €
0 - 1    : 255
complexe : (3+4i) 3 4
```

### Pas de conversion implicite. Jamais.

```go
var i int = 3
var f float64 = i     // ERREUR : cannot use i (variable of type int) as float64
var f float64 = float64(i)  // correct : conversion explicite
```

Même `int` et `int64` sont des types **différents** qui ne se mélangent pas. C'est
verbeux, et c'est voulu : toute perte de précision ou tout dépassement devient visible
dans le code. Une conversion explicite est un endroit où l'auteur a réfléchi.

Attention : une conversion qui déborde **ne panique jamais**. Mais le moment où elle est
refusée dépend de ce qu'on convertit — et c'est la distinction la plus mal comprise du
langage :

```go
int8(300)             // ERREUR de compilation : constant 300 overflows int8
var n = 300
int8(n)               // compile, et vaut 44 — repli silencieux à l'exécution
```

Une **constante** est connue du compilateur : il vérifie qu'elle tient dans le type
d'arrivée, et refuse sinon. Une **variable** ne l'est pas : la conversion tronque les bits
de poids fort en silence. Même règle pour l'arithmétique :

```go
int8(127) + 1         // ERREUR : constant 128 of type int8 overflows int8
var a int8 = 127
a + 1                 // vaut -128, sans un mot
```

Et pour la troncature des flottants :

```go
int(3.99)             // ERREUR : cannot convert 3.99 (untyped float constant) to type int
var f = 3.99
int(f)                // vaut 3 — troncature vers zéro, pas d'arrondi
```

La conversion d'une constante doit être **exacte** : `3.99` n'a pas de représentation
entière, donc Go refuse plutôt que de deviner. Sur une variable, il tronque.

À retenir : **le compilateur vous protège sur les constantes, et uniquement sur elles.**
C'est l'un des rares endroits où Go laisse passer une erreur — dès que la valeur transite
par une variable, la vérification vous incombe.

#### Programme complet

```go
package main

import "fmt"

func main() {
	// Types différents : conversion obligatoire
	i := 3
	// var f float64 = i // ERREUR : cannot use i (variable of type int) as float64 value in variable declaration
	f := float64(i)
	var big int64 = 10
	// fmt.Println(big + i) // ERREUR : invalid operation: big + i (mismatched types int64 and int)
	fmt.Println(f, big+int64(i))

	// Constantes : le compilateur vérifie
	// fmt.Println(int8(300)) // ERREUR : constant 300 overflows int8
	// fmt.Println(int(3.99)) // ERREUR : cannot convert 3.99 (untyped float constant) to type int
	// fmt.Println(int8(127) + 1) // ERREUR : int8(127) + 1 (constant 128 of type int8) overflows int8
	fmt.Println(int(4.0)) // exact : accepté

	// Variables : tout passe, en silence
	n, x := 300, 3.99
	var a int8 = 127
	fmt.Println(int8(n)) // 300 = 256 + 44 : seuls les 8 bits de poids faible restent
	fmt.Println(int(x), int(-x))
	fmt.Println(a + 1)

	// La vérification, à écrire soi-même
	if n < -128 || n > 127 {
		fmt.Println(n, "ne tient pas dans un int8")
	}
}
```

Sortie :

```
3 13
4
44
3 -3
-128
300 ne tient pas dans un int8
```

### Constantes, et la subtilité des constantes non typées

```go
const Pi = 3.14159            // non typée
const MaxUsers int = 1000     // typée
const (
	Prefix  = "app_"
	Version = "1.0"
)
```

Une constante est évaluée **à la compilation**. Elle ne peut contenir que des valeurs
scalaires : nombres, chaînes, booléens. `const t = time.Now()` est impossible.

La subtilité qui étonne tout le monde : une **constante non typée** n'a pas encore de
type, seulement une « sorte » (entier, flottant, chaîne…). Elle prend le type de son
contexte d'utilisation :

```go
const n = 100        // non typée
var a int     = n    // n devient int
var b float64 = n    // n devient float64  ← impossible avec une variable !
var c int8    = n    // n devient int8
```

Mieux : les constantes non typées ont une **précision arbitraire** à la compilation.

```go
const Huge = 1 << 100        // parfaitement légal
const Small = Huge >> 98     // vaut 4, tient dans un int
fmt.Println(Small)           // OK
fmt.Println(Huge)            // ERREUR : constant overflows int
```

C'est la raison pour laquelle `math.MaxInt64` ou `time.Second` s'utilisent si naturellement.

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
	"time"
)

const Pi = 3.14159        // non typée
const MaxUsers int = 1000 // typée

const (
	Prefix  = "app_"
	Version = "1.0"
)

// const start = time.Now() // ERREUR : time.Now() (value of struct type time.Time) is not constant

func main() {
	fmt.Println(Pi, MaxUsers, Prefix+Version)

	// Non typée : elle prend le type du contexte
	const n = 100
	var a int = n
	var b float64 = n
	var c int8 = n
	fmt.Printf("%T %T %T\n", a, b, c)

	// Typée : elle ne s'adapte plus
	// var d float64 = MaxUsers // ERREUR : cannot use MaxUsers (constant 1000 of type int) as float64 value in variable declaration

	// Précision arbitraire à la compilation
	const Huge = 1 << 100
	const Small = Huge >> 98
	fmt.Println(Small)
	// fmt.Println(Huge) // ERREUR : cannot use Huge (untyped int constant 1267650600228229401496703205376) as int value in argument to fmt.Println (overflows)

	// Pourquoi la bibliothèque standard en profite
	fmt.Println(math.MaxInt64, 2*time.Second) // 2, non typée, devient un time.Duration
}
```

Sortie :

```
3.14159 1000 app_1.0
int float64 int8
4
9223372036854775807 2s
```

### `iota` : les énumérations du pauvre

Go n'a pas d'`enum`. `iota` est un compteur remis à 0 à chaque bloc `const` et incrémenté
à chaque ligne :

```go
type Weekday int

const (
	Sunday Weekday = iota // 0
	Monday                // 1  (l'expression précédente est répétée implicitement)
	Tuesday               // 2
)

// Avec une expression :
const (
	_  = iota             // on jette 0
	KB = 1 << (10 * iota) // 1 << 10 = 1024
	MB                    // 1 << 20
	GB                    // 1 << 30
)
```

Limite importante : `Weekday(42)` est parfaitement valide pour le compilateur. Un type
`iota` ne garantit **pas** que la valeur fait partie de l'énumération — il faudra valider
soi-même. On y reviendra au niveau 2.

Deux détails : `iota` compte les **lignes de spécification** du bloc (les lignes vides et les
commentaires ne comptent pas), et sa valeur est la même pour toutes les constantes d'une même ligne.

#### Programme complet

```go
package main

import "fmt"

type Weekday int

const (
	Sunday Weekday = iota
	Monday
	Tuesday
)

const (
	_  = iota             // 0, ignoré
	KB = 1 << (10 * iota) // iota vaut 1
	MB
	GB
)

// Nouveau bloc : iota repart de 0. Deux constantes par ligne partagent la même valeur d'iota.
const (
	A, B = iota, iota * 10 // 0, 0
	C, D                   // 1, 10
	E, F                   // 2, 20
)

func isValid(d Weekday) bool { return d >= Sunday && d <= Tuesday }

func main() {
	fmt.Println(Sunday, Monday, Tuesday)
	fmt.Println(KB, MB, GB)
	fmt.Println(A, B, C, D, E, F)

	// iota ne valide rien
	d := Weekday(42)
	fmt.Println(d, isValid(Monday), isValid(d))

	// Mais le type distinct protège des mélanges
	n := 1
	// d = n // ERREUR : cannot use n (variable of type int) as Weekday value in assignment
	d = Weekday(n)
	fmt.Println(d == Monday)
}
```

Sortie :

```
0 1 2
1024 1048576 1073741824
0 0 1 10 2 20
42 true false
true
```

## Exemple

```go
package main

import "fmt"

type Severity int

const (
	Debug Severity = iota
	Info
	Warning
	Error
)

// severityName rend Severity lisible.
// C'est une FONCTION et non une méthode : les méthodes arrivent au niveau 2.
// On verra alors qu'une méthode String() serait appelée automatiquement par fmt.
func severityName(s Severity) string {
	switch s {
	case Debug:
		return "DEBUG"
	case Info:
		return "INFO"
	case Warning:
		return "WARN"
	case Error:
		return "ERROR"
	default:
		return fmt.Sprintf("Severity(%d)", int(s))
	}
}

func main() {
	const maxRetries = 3                            // non typée : utilisable comme int, float64…
	var attempt int                                 // zéro-valeur : 0
	level := Warning                                // type déduit : Severity
	ratio := float64(attempt) / float64(maxRetries) // conversions explicites obligatoires

	fmt.Printf("niveau=%s tentative=%d/%d ratio=%.2f\n", severityName(level), attempt, maxRetries, ratio)
	fmt.Printf("%d %q %T\n", level, severityName(level), level)
}
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `type Severity int` | Crée un **type distinct** basé sur `int`. `Severity` et `int` ne sont pas interchangeables sans conversion : c'est ce qui rend l'énumération utile. |
| `Debug Severity = iota` | Le type et l'expression se répètent implicitement sur les lignes suivantes. |
| `default:` dans `severityName` | Traite les valeurs hors énumération. Sans lui, `Severity(42)` renverrait `""`, ce qui masquerait le bug. |
| `float64(attempt)` | Conversion explicite. Diviser deux `int` donnerait une **division entière** : `0/3 = 0`, pas `0.0`. Piège fréquent. |
| `%v` `%d` `%q` `%T` | Format par défaut · entier décimal · **littéral cité** · **type** de la valeur. `%T` est l'outil de débogage n°1 du débutant. Sur `%q`, voir l'encadré ci-dessous : il ne veut pas dire « entre guillemets » pour tout le monde. |
| `%d` sur `level` | Affiche `2` : sans méthode `String()`, `fmt` ne sait rien du sens de la valeur. C'est précisément ce que le niveau 2 corrigera. |

### `%q` et les *format errors* de `fmt`

`%q` n'a pas le même sens selon le type, et n'en a aucun sur certains :

| Opérande | `%q` donne | Lecture |
|---|---|---|
| `string` | `"texte"` | guillemets **doubles** |
| entier / rune | `'A'`, `'\x00'` | guillemets **simples** : « ce nombre vu comme un caractère » |
| slice, tableau, map, struct | le verbe s'applique **à chaque élément** | `[3]int` nul → `['\x00' '\x00' '\x00']` |
| `[]byte` | `"texte"` | **exception** : traité comme une chaîne, pas élément par élément |
| `float64`, `bool`, pointeur | `%!q(float64=0)` | aucune règle ne s'applique |

Cette dernière ligne est le format standard des **erreurs de formatage** :
`%!verbe(type=valeur)`. Le `%!` signale l'anomalie, puis vient le verbe fautif, puis le
type et la valeur reçus.

**`fmt` ne panique jamais sur un mauvais format** — il écrit le diagnostic *dans la
sortie*. C'est délibéré : un appel de journalisation ne doit pas faire tomber le
programme qu'il journalise. Mieux vaut une ligne de log étrange qu'un service à terre.

Le corollaire : puisque `fmt` ne vous arrêtera pas à l'exécution, il faut un outil qui
le fasse **avant**. C'est le rôle de `go vet`, qui signale `%q` sur un `float64` comme
il signale `%d` sur une `string`. Un programme peut compiler, s'exécuter, ne pas
paniquer — et être faux à chaque ligne. **`go vet` fait partie du cycle de
développement, pas des finitions.**

`go vet` refuserait les lignes fautives de ce programme : c'est justement son rôle. On passe donc ici
par une variable de format, que `vet` ne peut pas analyser, pour voir ce que `fmt` écrit.

#### Programme complet

```go
package main

import "fmt"

func main() {
	quoted := "%q" // dans une variable : go vet ne peut plus vérifier le format
	fmt.Printf(quoted+"\n", "texte")
	fmt.Printf(quoted+"\n", 65)
	fmt.Printf(quoted+"\n", [3]int{})
	fmt.Printf(quoted+"\n", []string{"a", "b c"})
	fmt.Printf(quoted+"\n", []byte("texte"))

	// Aucune règle : fmt écrit le diagnostic dans la sortie, sans paniquer.
	fmt.Printf(quoted+"\n", 1.5)
	fmt.Printf(quoted+"\n", true)
	number := "%d"
	fmt.Printf(number+"\n", "texte")

	// Mauvais nombre d'arguments
	fmt.Printf(number+" "+number+"\n", 1)
	fmt.Printf(number+"\n", 1, 2)
}
```

Sortie :

```
"texte"
'A'
['\x00' '\x00' '\x00']
["a" "b c"]
"texte"
%!q(float64=1.5)
%!q(bool=true)
%!d(string=texte)
1 %!d(MISSING)
1
%!(EXTRA int=2)
```

## Erreurs fréquentes

1. **`:=` hors d'une fonction** → `syntax error: non-declaration statement outside function body`. Au niveau du package, `var` est obligatoire.
2. **`:=` qui redéclare par accident** dans un bloc imbriqué :
   ```go
   err := doA()
   if cond {
       err := doB()   // ← NOUVELLE variable, l'externe n'est pas modifiée
       _ = err
   }
   ```
   C'est le *shadowing*. `go vet` seul ne le voit pas ; l'analyseur `shadow` de `golangci-lint` (sous `govet`, à activer), si.
3. **Division entière involontaire** : `1/2` vaut `0`. Convertir *avant* de diviser.
4. **Comparer des flottants avec `==`** : avec des variables, `a+b == 0.3` est faux pour `a = 0.1` et `b = 0.2`. Comparer à une tolérance près. (Écrit en constantes, `0.1+0.2 == 0.3` est vrai : le compilateur calcule exactement.)
5. **Dépassement silencieux** : pour une variable `n` valant 200, `int8(n)` vaut `-56`, sans aucune alerte.
6. **Croire que `var s string` vaut `nil`.** Une chaîne vaut `""`. Seuls pointeurs, slices, maps, channels, fonctions et interfaces valent `nil`.
7. **Utiliser `uint` pour « un nombre positif ».** Source de boucles infinies. `int` avec une validation est préférable.
8. **Écrire dans une map nil** → `panic: assignment to entry in nil map`. La lire est pourtant licite. Toute map doit passer par `make` (ou un littéral) avant la première écriture — y compris quand elle est un champ de struct.
9. **Croire qu'une slice n'est pas nil parce que `%v` affiche `[]`.** L'affichage montre le contenu, pas l'identité de la valeur. Tester avec `== nil`.

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
)

func load() (int, error) { return 1, nil }

func fail() error { return fmt.Errorf("échec") }

func main() {
	// 2. Le masquage : err du bloc n'est pas err de l'extérieur
	_, err := load()
	if true {
		err := fail() // := crée une NOUVELLE variable
		fmt.Println("dans le bloc :", err)
	}
	fmt.Println("après        :", err) // inchangée
	if true {
		err = fail() // = réaffecte celle de l'extérieur
	}
	fmt.Println("corrigé      :", err)

	// 3. Convertir avant de diviser
	done, total := 1, 2
	fmt.Println(done/total, float64(done)/float64(total))

	// 4. Comparer des flottants à une tolérance près
	a, b := 0.1, 0.2
	fmt.Println(a+b == 0.3, math.Abs(a+b-0.3) < 1e-9)

	// 5. Dépassement silencieux
	n := 200
	fmt.Println(int8(n))

	// 6. Une chaîne n'est jamais nil
	var s string
	fmt.Println(s == "")
	// fmt.Println(s == nil) // ERREUR : invalid operation: s == nil (mismatched types string and untyped nil)

	// 8. Écrire dans une map : make d'abord
	m := make(map[string]int)
	m["x"] = 1
	fmt.Println(m)

	// 9. L'affichage ne dit pas si une slice est nil
	var empty []int
	fmt.Println(empty, empty == nil)
}
```

Sortie :

```
dans le bloc : échec
après        : <nil>
corrigé      : échec
0 0.5
false true
-56
true
map[x:1]
[] true
```

## Bonnes pratiques Go

- **`int`, `float64`, `string`** par défaut. Ne choisir une taille précise que si un
  format externe, une contrainte mémoire mesurée ou un protocole l'impose.
- Concevoir les types pour que **la zéro-valeur soit utilisable**.
- Constantes **non typées** par défaut : elles sont plus souples. Ne typer que pour créer
  une énumération ou contraindre volontairement.
- Grouper les constantes liées dans un bloc `const` unique.
- Un type d'énumération mérite une représentation textuelle ; au niveau 2, ce sera une
  méthode `String()`, que l'outil `stringer` sait générer.
- `_` (le « trou noir ») pour ignorer explicitement une valeur : `_, err := f()`.

#### Programme complet

```go
package main

import (
	"fmt"
	"strconv"
)

// Un bloc const unique pour des valeurs liées ; un type pour l'énumération.
type Level int

const (
	Low Level = iota
	Medium
	High
)

// Non typées : utilisables avec n'importe quel type numérique.
const (
	maxRetries = 3
	threshold  = 0.5
)

// Counter est utilisable dès sa déclaration : sa zéro-valeur est « rien de compté ».
type Counter struct {
	hits, misses int
}

// levelName donne une représentation textuelle à l'énumération, valeurs inconnues comprises.
func levelName(l Level) string {
	switch l {
	case Low:
		return "bas"
	case Medium:
		return "moyen"
	case High:
		return "haut"
	default:
		return fmt.Sprintf("Level(%d)", int(l))
	}
}

func main() {
	var c Counter // aucun constructeur
	c.hits++
	fmt.Printf("%+v\n", c)

	fmt.Println(levelName(High), levelName(Level(9)))
	fmt.Println(maxRetries*2, maxRetries*threshold)

	// _ ignore explicitement la valeur : seule l'erreur nous intéresse.
	_, err := strconv.Atoi("12a")
	fmt.Println(err)
}
```

Sortie :

```
{hits:1 misses:0}
haut Level(9)
6 1.5
strconv.Atoi: parsing "12a": invalid syntax
```

## Ce que je dois retenir

- Trois formes de déclaration ; `:=` dans les fonctions, `var` au niveau du package.
- **La zéro-valeur existe toujours** : pas de variable non initialisée en Go.
- **`nil` ne s'affiche pas `nil`** pour une slice (`[]`) ni pour une map (`map[]`) : `%v`
  montre le contenu, pas l'identité. Tester avec `== nil`.
- Une **slice nil** s'utilise telle quelle (`len`, `range`, `append`) ; une **map nil**
  se lit mais **panique à l'écriture** — `make` avant d'écrire.
- **`go vet` avant de rendre**, toujours : `fmt` accepte des formats absurdes et écrit
  `%!verbe(type=valeur)` dans la sortie plutôt que de paniquer.
- **Aucune conversion implicite**, même entre `int` et `int64`.
- Une conversion qui déborde est **refusée à la compilation sur une constante**, mais
  **tronque en silence sur une variable** — c'est au développeur de vérifier.
- Les **constantes non typées** ont une précision arbitraire et s'adaptent au contexte.
- `iota` fabrique des énumérations, mais **ne valide rien**.
- Jamais de flottant pour de l'argent.

➡️ [Exercices](exercices.md)
