# Leçon 3 — Math, aléatoire, tri

> Trois sujets réunis par un même thème : **les nombres ne se comportent pas comme en
> mathématiques**. Un flottant n'est pas un réel, un générateur aléatoire n'est pas forcément
> imprévisible, et un tri dépend d'une comparaison qui doit être cohérente. Chaque partie de
> cette leçon correspond à une famille de bugs de production.

## Objectifs

1. Comprendre pourquoi `0.1 + 0.2 != 0.3`, et comparer des flottants correctement.
2. Connaître les valeurs spéciales (`Inf`, `NaN`, `-0`) et les fonctions d'arrondi.
3. Ne jamais représenter de l'argent avec un `float64`.
4. Tirer des nombres avec `math/rand/v2`, et savoir quand il faut `crypto/rand`.
5. Situer le paquet `sort` par rapport à `slices`.

## Explication

### Un `float64` est une fraction **binaire**

Un `float64` (IEEE 754) stocke un nombre sous la forme *mantisse × 2^exposant*, avec 53 bits
de mantisse. Tout nombre qui n'est pas une somme finie de puissances de 2 est **arrondi** :
`0.5` est exact, `0.1` ne l'est pas — en binaire, c'est `0.0001100110011…` à l'infini, comme
`1/3` en décimal.

```go
a, b := 0.1, 0.2
fmt.Println(a+b == 0.3, a+b)   // false 0.30000000000000004
```

Et pourtant :

```go
fmt.Println(0.1+0.2 == 0.3)    // true !
```

Rappel du niveau 1, leçon 2 : les **constantes** non typées sont calculées en précision
arbitraire par le compilateur. `0.1+0.2` est calculé **exactement**, puis arrondi une seule
fois. Avec des variables, chaque opérande est déjà arrondi, et l'addition arrondit encore.
Ce qui compile pareil ne calcule pas pareil.

`%.20f` montre ce qui est vraiment stocké. Avec des variables, chaque opérande est arrondi avant
l'addition ; avec des constantes, le calcul est exact et l'arrondi unique.

#### Programme complet

```go
package main

import "fmt"

func main() {
	a, b := 0.1, 0.2
	fmt.Println(a+b == 0.3, a+b)
	fmt.Println(0.1+0.2 == 0.3)

	fmt.Printf("0.5     = %.20f (exact)\n", 0.5)
	fmt.Printf("0.1     = %.20f\n", a)
	fmt.Printf("0.3     = %.20f\n", 0.3)
	fmt.Printf("0.1+0.2 = %.20f\n", a+b)

	// Les sommes de puissances de 2 sont exactes.
	x, y := 0.5, 0.25
	fmt.Println(x+y == 0.75)

	// L'ordre des additions change le résultat.
	c := 0.3
	fmt.Println((a+b)+c == a+(b+c), (a+b)+c, a+(b+c))

	// float32 : encore moins de bits.
	f := float32(a)
	fmt.Println(float64(f) == a, float64(f))
}
```

Sortie :

```
false 0.30000000000000004
true
0.5     = 0.50000000000000000000 (exact)
0.1     = 0.10000000000000000555
0.3     = 0.29999999999999998890
0.1+0.2 = 0.30000000000000004441
true
false 0.6000000000000001 0.6
false 0.10000000149011612
```

### Comparer des flottants

On ne compare jamais deux flottants **calculés** avec `==`. On compare leur écart à une
tolérance :

```go
func almostEqual(a, b, eps float64) bool {
	return math.Abs(a-b) <= eps*math.Max(math.Abs(a), math.Abs(b))
}
```

Tolérance **relative** (proportionnelle à la grandeur des nombres) : une tolérance absolue de
`1e-9` est énorme pour des valeurs autour de `1e-12` et dérisoire autour de `1e12`. Le choix
de `eps` dépend du calcul ; `1e-9` est un point de départ courant.

Autre limite : au-delà de 2⁵³ (≈ 9 × 10¹⁵), un `float64` ne représente plus tous les entiers.
`float64(1<<53) + 1 == float64(1<<53)`. Un identifiant `int64` qui transite par un `float64`
(par exemple via JSON en JavaScript, leçon 6) peut être **silencieusement modifié**.

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
)

func almostEqual(a, b, eps float64) bool {
	return math.Abs(a-b) <= eps*math.Max(math.Abs(a), math.Abs(b))
}

func absolute(a, b, tol float64) bool { return math.Abs(a-b) <= tol }

func main() {
	a, b := 0.1, 0.2
	fmt.Println(a+b == 0.3, almostEqual(a+b, 0.3, 1e-9))

	// Tolérance absolue : trop large pour les petits, trop stricte pour les grands.
	small, tiny := 1e-12, 5e-12
	fmt.Println("petits :", absolute(small, tiny, 1e-9), almostEqual(small, tiny, 1e-9))
	big := 1e12
	next := math.Nextafter(big, math.Inf(1)) // le float64 suivant
	fmt.Println("grands :", next-big, absolute(big, next, 1e-9), almostEqual(big, next, 1e-9))

	// Limite de la tolérance relative : rien n'est « proche » de zéro, sauf zéro.
	fmt.Println(almostEqual(1e-300, 0, 1e-9), almostEqual(0, 0, 1e-9))

	// Au-delà de 2^53, tous les entiers ne sont plus représentables.
	limit := float64(1 << 53)
	fmt.Println(limit+1 == limit)
	id := int64(9007199254740993)
	fmt.Println(id, int64(float64(id)))
}
```

Sortie :

```
false true
petits : true false
grands : 0.0001220703125 false true
false true
true
9007199254740993 9007199254740992
```

### Les valeurs spéciales

| Expression (avec des variables) | Résultat |
|---|---|
| `1 / 0.0` | `+Inf` |
| `-1 / 0.0` | `-Inf` |
| `0.0 / 0.0`, `math.Sqrt(-1)` | `NaN` |
| `math.Copysign(0, -1)` | `-0` (et `-0 == 0` est vrai) |

Une division **entière** par zéro panique ; une division **flottante** par zéro rend `±Inf`
sans erreur. Et NaN est contagieux : toute opération qui le touche rend NaN, et toute
comparaison avec lui est fausse (`NaN == NaN` est faux). On le teste avec `math.IsNaN(x)`,
`math.IsInf(x, 0)`.

Un `NaN` qui entre dans une moyenne ou un total **pollue tout** sans lever d'erreur : valider
les entrées flottantes à la frontière.

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
)

func main() {
	zero, one := 0.0, 1.0
	fmt.Println(one/zero, -one/zero, zero/zero, math.Sqrt(-1))
	// fmt.Println(1 / 0.0) // ERREUR : invalid operation: division by zero

	nan := math.NaN()
	fmt.Println(nan == nan, nan < 1, nan > 1, nan != nan)
	fmt.Println(math.IsNaN(nan+1), math.IsNaN(nan*0), math.IsInf(one/zero, 1), math.IsInf(-one/zero, 0))

	negZero := math.Copysign(0, -1)
	fmt.Println(negZero, negZero == 0, one/negZero)

	// Une seule valeur NaN contamine le total.
	total := 0.0
	for _, v := range []float64{1, nan, 3} {
		total += v
	}
	fmt.Println(total)

	largest := math.MaxFloat64
	fmt.Println(largest*2, math.Inf(1)-math.Inf(1))

	defer func() { fmt.Println("panique :", recover()) }()
	n, d := 1, 0
	fmt.Println(n / d) // entiers : panique
}
```

Sortie :

```
+Inf -Inf NaN NaN
false false false true
true true true true
-0 true -Inf
NaN
+Inf NaN
panique : runtime error: integer divide by zero
```

### Arrondir

| Fonction | `2.5` | `-2.5` | Règle |
|---|---|---|---|
| `math.Round` | 3 | -3 | au plus proche, les demis **loin de zéro** |
| `math.RoundToEven` | 2 | -2 | au plus proche, les demis vers le **pair** (« arrondi bancaire ») |
| `math.Floor` | 2 | -3 | vers −∞ |
| `math.Ceil` | 3 | -2 | vers +∞ |
| `math.Trunc` / `int(x)` | 2 | -2 | vers zéro |

Et `fmt` ? `%.2f` arrondit la **valeur binaire réelle** : `fmt.Printf("%.2f", 2.675)` affiche
`2.67`, parce que `2.675` est stocké comme `2.67499999…`. Ce n'est pas un bug de `fmt`.

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
)

func main() {
	fmt.Println("   x  Round Even Floor Ceil Trunc int  fmt sans décimale")
	for _, x := range []float64{2.5, -2.5, 3.5, 2.4, -2.6} {
		fmt.Printf("%5.1f %4v %4v %4v %4v %4v %4d %4.0f\n", x,
			math.Round(x), math.RoundToEven(x), math.Floor(x), math.Ceil(x), math.Trunc(x), int(x), x)
	}

	// fmt arrondit la valeur stockée, pas celle qu'on a écrite.
	fmt.Printf("%.2f %.20f\n", 2.675, 2.675)

	// Arrondir à deux décimales reste un float64 : à réserver à l'affichage.
	fmt.Println(math.Round(3.14159*100) / 100)

	// Une conversion hors des bornes de l'entier dépend de l'architecture : tester avant.
	big := 1e30
	fmt.Println(big > math.MaxInt64)
}
```

Sortie :

```
   x  Round Even Floor Ceil Trunc int  fmt sans décimale
  2.5    3    2    2    3    2    2    2
 -2.5   -3   -2   -3   -2   -2   -2   -2
  3.5    4    4    3    4    3    3    4
  2.4    2    2    2    3    2    2    2
 -2.6   -3   -3   -3   -2   -2   -2   -3
2.67 2.67499999999999982236
3.14
true
```

### L'argent ne se compte pas en `float64`

```go
sum := 0.0
for range 10 {
	sum += 0.1
}
fmt.Println(sum, sum == 1.0) // 0.9999999999999999 false
```

Dix centimes ajoutés dix fois ne font pas un euro. Sur des millions de transactions, l'écart
devient visible dans une comptabilité. Les règles :

- **Montants en entiers** de la plus petite unité : `int64` de centimes. `1234` = 12,34 €.
- Les arrondis (TVA, partage d'une addition) se font **explicitement**, à un endroit, avec une
  règle documentée (et le centime restant attribué à quelqu'un).
- Pour des calculs exacts sur des fractions : `math/big.Rat`. Pour de très grands entiers :
  `math/big.Int`. Lents, mais exacts.

#### Programme complet

```go
package main

import (
	"fmt"
	"math/big"
)

type Cents int64

func (c Cents) String() string {
	sign := ""
	if c < 0 {
		sign, c = "-", -c
	}
	return fmt.Sprintf("%s%d,%02d €", sign, c/100, c%100)
}

// Percent arrondit au centime le plus proche, demis vers le haut (c ≥ 0).
func (c Cents) Percent(p int64) Cents { return Cents((int64(c)*p + 50) / 100) }

func main() {
	sum := 0.0
	var cents Cents
	for range 10 {
		sum += 0.1
		cents += 10
	}
	fmt.Println(sum, sum == 1.0, cents, cents == 100)

	price := Cents(1999)
	fmt.Println(price, price.Percent(20), price+price.Percent(20), Cents(-5))

	// Fractions exactes.
	third := big.NewRat(1, 3)
	total := new(big.Rat).Add(third, new(big.Rat).Add(third, third))
	fmt.Println(third, total.IsInt(), third.FloatString(5))

	// Très grands entiers : 2^100.
	fmt.Println(new(big.Int).Exp(big.NewInt(2), big.NewInt(100), nil))
}
```

Sortie :

```
0.9999999999999999 false 1,00 € true
19,99 € 4,00 € 23,99 € -0,05 €
1/3 true 0.33333
1267650600228229401496703205376
```

### Débordement des entiers

Rappel du niveau 1 : un débordement entier est **silencieux** (`int8(127) + 1` sur des
variables vaut `-128`). Le paquet `math/bits` fournit des opérations qui rendent la retenue :

```go
sum, carry := bits.Add64(math.MaxUint64, 1, 0)   // 0, 1  → la retenue signale le débordement
hi, lo := bits.Mul64(x, y)                        // produit sur 128 bits
```

Pour les entiers signés, on teste avant d'opérer (c'est le défi `SafeAdd` du niveau 1).

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
	"math/bits"
)

// addOK additionne deux int64 et signale le débordement.
func addOK(a, b int64) (int64, bool) {
	if b > 0 && a > math.MaxInt64-b || b < 0 && a < math.MinInt64-b {
		return 0, false
	}
	return a + b, true
}

func main() {
	x := int8(127)
	x++
	fmt.Println(x) // silencieux
	u := uint(0)
	u--
	fmt.Println(u == math.MaxUint)
	// var y int8 = 128 // ERREUR : cannot use 128 (untyped int constant) as int8 value in variable declaration (overflows)

	sum, carry := bits.Add64(math.MaxUint64, 1, 0)
	fmt.Println(sum, carry)
	hi, lo := bits.Mul64(1<<63, 4) // 2^65 = 2 × 2^64 + 0
	fmt.Println(hi, lo)

	fmt.Println(addOK(math.MaxInt64, 1))
	fmt.Println(addOK(40, 2))
	fmt.Println(bits.OnesCount(255), bits.Len(255), bits.TrailingZeros(8))
}
```

Sortie :

```
-128
true
0 1
2 0
0 false
42 true
8 8 3
```

### `math/rand/v2` : l'aléatoire de tous les jours

Go 1.22 a introduit `math/rand/v2`, à utiliser dans tout code neuf. Différences avec l'ancien
`math/rand` :

- **Plus de `Seed` à appeler** : le générateur global est initialisé aléatoirement au démarrage.
  (Avec l'ancien paquet avant Go 1.20, oublier `rand.Seed` donnait **la même séquence** à chaque
  exécution — un bug célèbre.)
- Noms plus clairs : `rand.IntN(n)` dans `[0, n)`, `rand.Float64()` dans `[0, 1)`,
  `rand.Shuffle`, `rand.Perm`.
- Une fonction générique : `rand.N(10 * time.Second)` rend une `time.Duration` aléatoire
  dans `[0, 10s)` — pratique pour les délais avec gigue (*jitter*, niveau 10). Depuis Go 1.27,
  un générateur à soi a la même chose en méthode : `r.N(10 * time.Second)`.

Pour une séquence **reproductible** (tests, simulations), on crée son propre générateur avec
une graine fixe :

```go
r := rand.New(rand.NewPCG(1, 2))   // même graine → même séquence, à chaque exécution
r.IntN(100)
```

Seule la partie à graine fixe est reproductible ; pour le générateur global, le programme n'affiche que
des propriétés toujours vraies.

#### Programme complet

```go
package main

import (
	"fmt"
	"math/rand/v2"
	"slices"
	"time"
)

func main() {
	// Générateur global : initialisé au hasard, rien à appeler.
	n := rand.IntN(6) + 1
	f := rand.Float64()
	d := rand.N(10 * time.Second)
	fmt.Println(1 <= n && n <= 6, 0 <= f && f < 1, 0 <= d && d < 10*time.Second)

	p := rand.Perm(5)
	slices.Sort(p)
	fmt.Println(p) // une permutation de 0..4, remise dans l'ordre

	// Générateur à soi, graine fixe : même suite à chaque exécution.
	r1 := rand.New(rand.NewPCG(1, 2))
	r2 := rand.New(rand.NewPCG(1, 2))
	fmt.Println(r1.IntN(100), r1.IntN(100), r1.IntN(100))
	fmt.Println(r2.IntN(100), r2.IntN(100), r2.IntN(100))
	fmt.Println(r1.N(time.Minute) == r2.N(time.Minute)) // méthode générique, Go 1.27

	names := []string{"Ada", "Alan", "Grace", "Linus"}
	r1.Shuffle(len(names), func(i, j int) { names[i], names[j] = names[j], names[i] })
	fmt.Println(names)

	defer func() { fmt.Println("panique :", recover()) }()
	rand.IntN(0) // l'intervalle [0, 0) est vide
}
```

Sortie :

```
true true true
[0 1 2 3 4]
76 61 78
76 61 78
true
[Grace Alan Linus Ada]
panique : invalid argument to IntN
```

### `crypto/rand` : quand l'imprévisibilité compte

`math/rand/v2` est **rapide** et statistiquement bon, mais sa documentation prévient que ses
sorties « peuvent être facilement prévisibles », quelle que soit la graine. Pour tout ce qui touche à la sécurité — jetons de session, mots de
passe générés, clés, identifiants de réinitialisation, nonces — on utilise `crypto/rand` :

```go
token := rand.Text()   // crypto/rand, Go 1.24 : texte base32, au moins 128 bits d'aléa
```

La chaîne compte 26 caractères aujourd'hui, mais la documentation se réserve le droit de
l'allonger : ne pas figer cette longueur (une colonne `CHAR(26)`, par exemple).

Règle simple : **si une personne malveillante gagne quelque chose à deviner la valeur,
`crypto/rand`**. Les deux paquets s'appellent `rand` : importer l'un sous un alias
(`mrand "math/rand/v2"`) quand on a besoin des deux.

#### Programme complet

```go
package main

import (
	"crypto/rand"
	"encoding/hex"
	"fmt"
	"math/big"
	mrand "math/rand/v2" // alias : les deux paquets s'appellent rand
)

// pin rend un code à 6 chiffres imprévisible.
func pin() (string, error) {
	n, err := rand.Int(rand.Reader, big.NewInt(1_000_000))
	if err != nil {
		return "", err
	}
	return fmt.Sprintf("%06d", n), nil
}

func main() {
	a, b := rand.Text(), rand.Text()
	fmt.Println(len(a) >= 26, a != b)

	key := make([]byte, 16)
	rand.Read(key) // depuis Go 1.24, ne rend jamais d'erreur
	fmt.Println(len(hex.EncodeToString(key)))

	code, err := pin()
	fmt.Println(len(code), err)

	// Pourquoi pas math/rand : qui connaît la graine connaît toute la suite.
	victim := mrand.New(mrand.NewPCG(2026, 0))
	attacker := mrand.New(mrand.NewPCG(2026, 0))
	fmt.Println("jeton deviné :", victim.Uint64() == attacker.Uint64())
}
```

Sortie :

```
true true
32
6 <nil>
jeton deviné : true
```

### `sort` et `slices`

La leçon 4 du niveau 3 a présenté `slices.Sort` et `slices.SortFunc`. Le paquet `sort`
reste présent dans beaucoup de code existant, sous trois formes :

| Forme | Exemple | Statut |
|---|---|---|
| fonctions par type | `sort.Ints`, `sort.Strings` | remplacées par `slices.Sort` |
| `sort.Slice(s, less)` | comparateur sur **indices** | remplacé par `slices.SortFunc` |
| `sort.Interface` (`Len`, `Less`, `Swap`) | pour trier une structure qui **n'est pas** un slice | toujours utile, rare |
| `sort.Search(n, f)` | recherche dichotomique **sur un prédicat** | utile : trouve le premier `i` où `f(i)` est vrai |

`sort.Search` mérite d'être connu : il ne cherche pas une **valeur** mais la frontière d'un
prédicat monotone (« le premier jour où le stock passe sous 10 », « la plus petite taille de
lot qui tient en mémoire »).

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
	"sort"
)

// table : deux colonnes parallèles, donc pas UN slice. Terrain de sort.Interface.
type table struct {
	names []string
	ages  []int
}

func (t table) Len() int           { return len(t.names) }
func (t table) Less(i, j int) bool { return t.ages[i] < t.ages[j] }
func (t table) Swap(i, j int) {
	t.names[i], t.names[j] = t.names[j], t.names[i]
	t.ages[i], t.ages[j] = t.ages[j], t.ages[i]
}

func main() {
	a, b := []int{3, 1, 2}, []int{3, 1, 2}
	sort.Ints(a)
	slices.Sort(b)
	fmt.Println(a, b)

	words := []string{"trois", "un", "deux"}
	sort.Slice(words, func(i, j int) bool { return len(words[i]) < len(words[j]) })
	fmt.Println(words)

	t := table{[]string{"Ada", "Tom", "Zoé"}, []int{36, 9, 15}}
	sort.Sort(t)
	fmt.Println(t.names, t.ages)

	// La frontière d'un prédicat : plus petit côté d'un carré d'au moins 200 cases.
	side := sort.Search(1000, func(n int) bool { return n*n >= 200 })
	fmt.Println(side, side*side)

	// Prédicat jamais vrai : Search rend n.
	fmt.Println(sort.Search(10, func(int) bool { return false }))
}
```

Sortie :

```
[1 2 3] [1 2 3]
[un deux trois]
[Tom Zoé Ada] [9 15 36]
15 225
10
```

### Trier des flottants

`slices.Sort` sur des `float64` place les NaN **en tête** (ordre de `cmp.Compare`) :

```go
x := []float64{3, math.NaN(), 1, math.Inf(-1)}
slices.Sort(x)   // [NaN -Inf 1 3]
```

C'est cohérent et déterministe — mais si des NaN se trouvent dans les données, c'est en
général le signe d'un problème en amont.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"math"
	"slices"
)

func main() {
	x := []float64{3, math.NaN(), 1, math.Inf(-1), math.Inf(1)}
	slices.Sort(x)
	fmt.Println(x, slices.IsSorted(x))

	// NaN n'est égal à rien : Index ne le trouve pas, IndexFunc si.
	fmt.Println(slices.Index(x, math.NaN()), slices.IndexFunc(x, math.IsNaN))
	fmt.Println(slices.Max(x), slices.Min(x)) // NaN se propage

	// Écarter les NaN avant de calculer.
	clean := slices.DeleteFunc(slices.Clone(x), math.IsNaN)
	fmt.Println(clean, slices.Max(clean))

	// Décroissant, NaN à la fin.
	slices.SortFunc(x, func(a, b float64) int { return cmp.Compare(b, a) })
	fmt.Println(x)
}
```

Sortie :

```
[NaN -Inf 1 3 +Inf] true
-1 0
NaN NaN
[-Inf 1 3 +Inf] +Inf
[+Inf 3 1 -Inf NaN]
```

## Exemple

```go
package main

import (
	"errors"
	"fmt"
	"math"
	"math/rand/v2"
	"slices"
)

// Cents représente un montant en centimes : jamais de float64 pour de l'argent.
type Cents int64

func (c Cents) String() string {
	sign := ""
	if c < 0 {
		sign, c = "-", -c
	}
	return fmt.Sprintf("%s%d,%02d €", sign, c/100, c%100)
}

// Split partage un montant entre n personnes. Les centimes restants sont
// attribués aux premières parts : la somme des parts est EXACTEMENT le total.
func Split(total Cents, n int) ([]Cents, error) {
	if n <= 0 {
		return nil, fmt.Errorf("partage en %d parts", n)
	}
	base, rest := total/Cents(n), total%Cents(n)
	parts := make([]Cents, n)
	for i := range parts {
		parts[i] = base
		if Cents(i) < rest {
			parts[i]++
		}
	}
	return parts, nil
}

// Mean refuse les valeurs non finies plutôt que de rendre un NaN silencieux.
func Mean(xs []float64) (float64, error) {
	if len(xs) == 0 {
		return 0, errors.New("aucune valeur")
	}
	var sum float64
	for i, x := range xs {
		if math.IsNaN(x) || math.IsInf(x, 0) {
			return 0, fmt.Errorf("valeur %d non finie : %v", i, x)
		}
		sum += x
	}
	return sum / float64(len(xs)), nil
}

func almostEqual(a, b, eps float64) bool {
	return math.Abs(a-b) <= eps*math.Max(math.Abs(a), math.Abs(b))
}

func main() {
	parts, _ := Split(10000, 3) // 100 € entre 3
	var check Cents
	for _, p := range parts {
		check += p
	}
	fmt.Println(parts, "total :", check)

	x, y := 0.1, 0.2
	fmt.Println(x+y == 0.3, almostEqual(x+y, 0.3, 1e-9))

	zero := 0.0
	if _, err := Mean([]float64{1, 2, zero / zero}); err != nil {
		fmt.Println("erreur :", err)
	}

	// Générateur à graine fixe : sortie identique à chaque exécution.
	r := rand.New(rand.NewPCG(2026, 11))
	deck := []string{"A♠", "K♥", "Q♦", "J♣", "10♠"}
	r.Shuffle(len(deck), func(i, j int) { deck[i], deck[j] = deck[j], deck[i] })
	fmt.Println(deck, r.IntN(6)+1)

	temps := []float64{21.5, math.NaN(), 19, 23.25}
	slices.Sort(temps)
	fmt.Println(temps, math.Round(-2.5), math.RoundToEven(-2.5))
}
```

Sortie :

```
[33,34 € 33,33 € 33,33 €] total : 100,00 €
false true
erreur : valeur 2 non finie : NaN
[A♠ 10♠ J♣ Q♦ K♥] 5
[NaN 19 21.5 23.25] -3 -2
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `type Cents int64` | Le type porte l'unité : impossible de confondre avec un nombre d'euros. |
| `String()` et le signe | `c/100` et `c%100` sur un négatif donneraient `-1,-50` : on traite le signe d'abord (modulo signé, niveau 1, leçon 3). |
| `Split` et `rest` | La règle d'attribution du reste est **explicite**. Vérification : la somme des parts vaut exactement 100,00 €. |
| `Mean` refuse NaN/Inf | Une donnée invalide est signalée à la frontière au lieu de contaminer le résultat. |
| `zero / zero` | Avec une constante `0.0/0.0`, le compilateur refuse (`division by zero`) : il faut une variable pour fabriquer un NaN. |
| `rand.NewPCG(2026, 11)` | Graine fixe : la sortie de cet exemple est reproductible, on peut la recopier. Sans graine (`rand.Shuffle` global), elle changerait à chaque exécution. |
| `math.Round(-2.5)` → `-3` | Demis loin de zéro ; `RoundToEven` → `-2`. |

## Erreurs fréquentes

1. **`==` entre flottants calculés.**
2. **De l'argent en `float64`.**
3. **Une tolérance absolue** pour des nombres de grandeurs très différentes.
4. **Un `int64` qui passe par un `float64`** et perd ses derniers chiffres.
5. **Ne pas tester NaN** à l'entrée d'un calcul.
6. **`math/rand` pour un jeton de sécurité.**
7. **Oublier la graine fixe** dans un test qui dépend de l'aléatoire, et obtenir un test
   instable.
8. **`int(x)` en pensant arrondir** : c'est une troncature vers zéro.
9. **Partager un montant par division flottante** et perdre (ou créer) un centime.

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
)

func main() {
	// 1. Une boucle pilotée par une égalité de flottants raterait sa fin.
	x, steps := 0.0, 0
	for x < 1 {
		x += 0.1
		steps++
	}
	fmt.Println(steps, x) // 11 pas, pas 10

	// Piloter par un entier.
	for i := 0; i <= 10; i += 5 {
		fmt.Print(float64(i)/10, " ")
	}
	fmt.Println()

	// 4. Un identifiant abîmé par un aller-retour.
	id := int64(1<<53 + 1)
	fmt.Println(int64(float64(id)) == id)

	// 8. int(x) tronque.
	p, q := 2.99, -2.99
	fmt.Println(int(p), int(math.Round(p)), int(q))

	// 9. Partage par division flottante : un centime disparaît.
	total := 100.0
	share := math.Floor(total/3*100) / 100
	fmt.Printf("%.2f\n", share*3)
}
```

Sortie :

```
11 1.0999999999999999
0 0.5 1 
false
2 3 -2
99.99
```

## Bonnes pratiques Go

- Montants en entiers de la plus petite unité, dans un type dédié.
- Tolérance relative pour comparer des flottants ; valider les entrées (`IsNaN`, `IsInf`).
- `math/rand/v2` pour l'aléatoire courant, `crypto/rand` pour tout ce qui est secret.
- Générateur à graine fixe pour les tests et simulations reproductibles.
- `slices` pour trier ; `sort.Search` pour chercher la frontière d'un prédicat.
- `math/big` quand l'exactitude prime sur la vitesse.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"math"
	"math/rand/v2"
)

// bootstrap estime l'étendue de la moyenne en retirant des échantillons au hasard.
// Elle valide ses entrées et reçoit son générateur : testable et reproductible.
func bootstrap(r *rand.Rand, xs []float64, rounds int) (lo, hi float64, err error) {
	if len(xs) == 0 {
		return 0, 0, errors.New("aucune valeur")
	}
	for i, x := range xs {
		if math.IsNaN(x) || math.IsInf(x, 0) {
			return 0, 0, fmt.Errorf("valeur %d non finie : %v", i, x)
		}
	}
	lo, hi = math.Inf(1), math.Inf(-1) // bornes de départ idiomatiques
	for range rounds {
		sum := 0.0
		for range xs {
			sum += xs[r.IntN(len(xs))]
		}
		mean := sum / float64(len(xs))
		lo, hi = min(lo, mean), max(hi, mean)
	}
	return lo, hi, nil
}

func main() {
	xs := []float64{12, 15, 11, 14, 13}
	lo, hi, err := bootstrap(rand.New(rand.NewPCG(7, 7)), xs, 100)
	fmt.Printf("%.1f %.1f %v\n", lo, hi, err)
	lo2, hi2, _ := bootstrap(rand.New(rand.NewPCG(7, 7)), xs, 100)
	fmt.Println(lo == lo2, hi == hi2) // même graine, même résultat au bit près

	_, _, err = bootstrap(rand.New(rand.NewPCG(7, 7)), []float64{1, math.NaN()}, 1)
	fmt.Println(err)
}
```

Sortie :

```
11.6 14.4 <nil>
true true
valeur 1 non finie : NaN
```

## Ce que je dois retenir

- `0.1` n'est pas représentable exactement en binaire ; les constantes, elles, sont calculées exactement.
- Comparer les flottants avec une tolérance **relative**.
- Division flottante par zéro → `±Inf` ; `0/0` → `NaN` ; `NaN != NaN`.
- `Round` (demis loin de zéro), `RoundToEven`, `Floor`, `Ceil`, `Trunc` = `int(x)`.
- L'argent en **centimes entiers**.
- `math/rand/v2` : pas de `Seed`, `IntN`, `N`, `NewPCG` pour la reproductibilité.
- **`crypto/rand`** dès qu'il y a un enjeu de sécurité ; `rand.Text()` pour un jeton.

---

➡️ [Exercices](exercices.md)
