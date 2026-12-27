# Leçon 8 — Strings, runes et bytes

## Objectifs

1. Expliquer ce qu'est **réellement** une `string` en Go : une suite d'octets immuable.
2. Distinguer `byte`, `rune` et « caractère », et savoir lequel utiliser.
3. Parcourir du texte UTF-8 sans le corrompre.
4. Construire des chaînes efficacement et savoir pourquoi la concaténation en boucle est un piège.

## Explication

### Une string est une suite d'octets, pas de caractères

C'est **la** source de confusion. En Go :

```go
s := "héllo"
fmt.Println(len(s))        // 6, pas 5 !
fmt.Println(s[1])          // 195, un octet — pas 'é'
```

`len()` sur une chaîne compte les **octets**. `é` s'encode en UTF-8 sur deux octets
(0xC3 0xA9). Indexer une chaîne donne un `byte` (`uint8`), pas un caractère.

Le code source Go est **toujours en UTF-8** — c'est dans la spécification. Une chaîne
littérale est donc de l'UTF-8 valide, sauf si l'on y écrit des octets à la main (`"\xff"`).
Une `string` quelconque, elle, peut contenir **n'importe quels octets** : rien n'impose
qu'une chaîne lue dans un fichier ou sur le réseau soit de l'UTF-8 valide (`utf8.ValidString`
le vérifie).

#### Programme complet

```go
package main

import (
	"fmt"
	"unicode/utf8"
)

func main() {
	s := "héllo"
	fmt.Println(len(s), s[1])
	fmt.Printf("%T % x\n", s[1], s) // un byte ; tous les octets en hexadécimal

	// Découper aux mauvais octets coupe une lettre en deux.
	fmt.Printf("%q %q\n", s[:2], s[:3])

	// N'importe quels octets sont permis ; UTF-8 est une convention, pas une garantie.
	raw := "\xff\xfe"
	fmt.Println(len(raw), utf8.ValidString(raw), utf8.ValidString(s))

	// Deux écritures de littéraux : interprétée ("…") et brute (`…`)
	fmt.Println("a\tb", len("a\tb"))
	fmt.Println(`a\tb`, len(`a\tb`)) // aucun échappement : 4 octets
}
```

Sortie :

```
6 195
uint8 68 c3 a9 6c 6c 6f
"h\xc3" "hé"
2 false true
a	b 3
a\tb 4
```

### Immuables

```go
s := "bonjour"
s[0] = 'B'    // ERREUR : cannot assign to s[0]
```

Une `string` ne peut pas être modifiée. Toute « modification » crée une nouvelle chaîne.
C'est ce qui permet de passer des chaînes par valeur sans copier les octets : en interne,
une `string` est un couple (pointeur vers les octets, longueur). La copier copie ces deux
mots machine, jamais le contenu. Conséquence : passer une chaîne de 10 Mo à une fonction
ne coûte rien.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"unsafe"
)

func shout(s string) string {
	s = strings.ToUpper(s) // ne change que la copie locale
	return s
}

func main() {
	s := "bonjour"
	// s[0] = 'B' // ERREUR : cannot assign to s[0] (neither addressable nor a map index expression)

	// « Modifier » = construire une nouvelle chaîne
	t := "B" + s[1:]
	fmt.Println(s, t)

	fmt.Println(shout(s), s)

	// Ou passer par un []byte (qui copie), pour de l'ASCII
	b := []byte(s)
	b[0] = 'B'
	fmt.Println(string(b), s)

	// La valeur elle-même est petite, quelle que soit la longueur du texte.
	long := strings.Repeat("x", 10_000_000)
	fmt.Println(unsafe.Sizeof(s), unsafe.Sizeof(long), len(long))
}
```

Sortie :

```
bonjour Bonjour
BONJOUR bonjour
Bonjour bonjour
16 16 10000000
```

### `byte` vs `rune`

| | `byte` | `rune` |
|---|---|---|
| Alias de | `uint8` | `int32` |
| Représente | un octet brut | un **point de code Unicode** |
| Littéral | `'A'` vaut 65 | `'é'` vaut 233, `'🙂'` vaut 128578 |
| Obtenu par | `s[i]` | `for … range s`, `[]rune(s)` |

```go
s := "héllo"
fmt.Println(len(s))                    // 6 octets
fmt.Println(utf8.RuneCountInString(s)) // 5 runes
fmt.Println(len([]rune(s)))            // 5 aussi, mais moins explicite
```

Attention : même une `rune` n'est pas toujours un « caractère perçu ». `é` peut s'écrire
en une rune (U+00E9) ou en deux (`e` + accent combinant U+0301). Et un emoji drapeau en
compte deux. Pour du texte affiché à un humain, il faut la notion de *grapheme cluster*
que la bibliothèque standard ne fournit pas. En pratique, ça n'arrive que pour du traitement
typographique sérieux — mais il faut savoir que le problème existe.

#### Programme complet

```go
package main

import (
	"fmt"
	"unicode/utf8"
)

func main() {
	fmt.Println('A', 'é', '🙂')                                           // des nombres
	fmt.Printf("%c %c %U\n", 65, 128578, 'é')                            // %c : le caractère ; %U : U+XXXX
	fmt.Printf("%T %T\n", "é"[0], 'é')                                   // uint8 et int32
	fmt.Println(utf8.RuneLen('A'), utf8.RuneLen('é'), utf8.RuneLen('🙂')) // octets nécessaires

	s := "héllo"
	fmt.Println(len(s), utf8.RuneCountInString(s), len([]rune(s)))

	// Un « caractère » perçu peut compter plusieurs runes.
	one, two := "é", "e\u0301"
	fmt.Println(one, two, one == two)
	fmt.Println(utf8.RuneCountInString(one), utf8.RuneCountInString(two))
	fmt.Println(utf8.RuneCountInString("🇫🇷"), len("🇫🇷")) // le drapeau : 2 runes, 8 octets

	// Arithmétique sur les runes : ce sont des entiers.
	fmt.Println(string('a'+2), '7'-'0')
}
```

Sortie :

```
65 233 128578
A 🙂 U+00E9
uint8 int32
1 2 4
6 5 5
é é false
1 2
2 8
c 7
```

### Parcourir une chaîne : deux boucles, deux résultats

```go
s := "héllo"

for i := 0; i < len(s); i++ {
	fmt.Printf("%d:%d ", i, s[i])   // octet par octet
}
// 0:104 1:195 2:169 3:108 4:108 5:111

for i, r := range s {
	fmt.Printf("%d:%c ", i, r)      // rune par rune, i = position en OCTETS
}
// 0:h 1:é 3:l 4:l 5:o
```

Le point crucial : dans `for i, r := range s`, **`i` est un décalage en octets, pas un
numéro de rune**. C'est pourquoi l'indice saute de 1 à 3. `range` sur une chaîne décode
l'UTF-8 automatiquement ; c'est presque toujours ce qu'on veut.

Un octet invalide en UTF-8 est remplacé par `utf8.RuneError` (`U+FFFD`, le fameux « � ») —
`range` ne panique jamais.

#### Programme complet

```go
package main

import (
	"fmt"
	"unicode/utf8"
)

func main() {
	s := "héllo"
	for i := 0; i < len(s); i++ {
		fmt.Printf("%d:%d ", i, s[i])
	}
	fmt.Println()
	for i, r := range s {
		fmt.Printf("%d:%c ", i, r)
	}
	fmt.Println()

	// Le numéro de rune, s'il est nécessaire, se compte à part.
	n := 0
	for i := range s {
		if n == 2 {
			fmt.Println("la 3e rune commence à l'octet", i)
		}
		n++
	}

	// Un octet invalide donne U+FFFD et avance d'un octet, sans panique.
	for i, r := range "a\xffb" {
		fmt.Print(i, ":", r == utf8.RuneError, " ")
	}
	fmt.Println()

	// Reculer d'une rune à partir de la fin
	r, size := utf8.DecodeLastRuneInString("café")
	fmt.Println(string(r), size)
}
```

Sortie :

```
0:104 1:195 2:169 3:108 4:108 5:111 
0:h 1:é 3:l 4:l 5:o 
la 3e rune commence à l'octet 3
0:false 1:true 2:false 
é 2
```

### Construire des chaînes : `+` est un piège en boucle

```go
// MAUVAIS : une allocation par tour, et O(n²) octets recopiés au total
s := ""
for _, w := range words {
	s += w    // chaque += alloue une NOUVELLE chaîne et recopie tout
}

// BON
var b strings.Builder
for _, w := range words {
	b.WriteString(w)
}
s := b.String()

// AUSSI BON, et plus lisible quand c'est possible
s := strings.Join(words, "")
```

`strings.Builder` accumule dans un buffer qui grandit par paliers, comme avec `append`, et
évite la copie finale. Sa zéro-valeur est utilisable (`var b strings.Builder`) — l'illustration directe
du principe vu en leçon 2. Pour 3 concaténations, `+` est parfaitement bien ; le problème
est la **boucle**.

Le programme compte les **allocations** de chaque méthode avec `testing.AllocsPerRun`, un outil du
niveau 5 : contrairement à une durée, ce nombre ne dépend pas de la machine.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"testing"
)

func concat(words []string) string {
	s := ""
	for _, w := range words {
		s += w
	}
	return s
}

func build(words []string) string {
	var b strings.Builder
	for _, w := range words {
		b.WriteString(w)
	}
	return b.String()
}

func buildGrow(words []string, size int) string {
	var b strings.Builder
	b.Grow(size) // taille connue : une seule allocation
	for _, w := range words {
		b.WriteString(w)
	}
	return b.String()
}

func main() {
	words := make([]string, 1000)
	for i := range words {
		words[i] = "bonjour"
	}
	same := concat(words) == build(words) && build(words) == strings.Join(words, "")
	fmt.Println("mêmes résultats :", same)

	fmt.Println("+=            :", testing.AllocsPerRun(10, func() { concat(words) }), "allocations")
	fmt.Println("Builder       :", testing.AllocsPerRun(10, func() { build(words) }), "allocations")
	fmt.Println("Builder + Grow:", testing.AllocsPerRun(10, func() { buildGrow(words, 7000) }), "allocation")
	fmt.Println("Join          :", testing.AllocsPerRun(10, func() { strings.Join(words, "") }), "allocation")

	// Le Builder accepte aussi des runes, des octets, et fmt.
	var b strings.Builder
	b.WriteRune('é')
	b.WriteByte('-')
	fmt.Fprintf(&b, "%03d", 7) // &b : l'adresse du Builder (niveau 2)
	fmt.Println(b.String(), b.Len())
}
```

Sortie :

```
mêmes résultats : true
+=            : 999 allocations
Builder       : 15 allocations
Builder + Grow: 1 allocation
Join          : 1 allocation
é-007 6
```

### Le paquet `strings`, l'essentiel

```go
strings.Contains(s, "abc")        strings.HasPrefix(s, "http")
strings.Index(s, "x")             strings.HasSuffix(s, ".go")
strings.Split(s, ",")             strings.Fields(s)     // découpe sur les espaces
strings.Join(parts, ", ")         strings.TrimSpace(s)
strings.ToUpper(s)                strings.Trim(s, ".,!")
strings.ReplaceAll(s, "a", "b")   strings.EqualFold(a, b) // comparaison insensible à la casse
strings.Cut(s, "=")               // (avant, après, trouvé) — préférer à Split pour 2 parties
strings.CutLast(s, "/")           // Go 1.27 : coupe sur la DERNIÈRE occurrence
```

`strings.Cut`, arrivé en Go 1.18, est l'idiome moderne pour découper en deux :

```go
key, value, found := strings.Cut("name=Alice", "=")
if !found {
	return fmt.Errorf("ligne malformée : %q", line)
}
```

Attention à `strings.ToUpper` : c'est de l'Unicode, pas de l'ASCII. Pour comparer sans
tenir compte de la casse, `strings.EqualFold` est plus correct que
`ToLower(a) == ToLower(b)` (et plus rapide, il n'alloue pas).

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

func main() {
	s := "  docs/guide/intro.go  "
	p := strings.TrimSpace(s)
	fmt.Println(strings.Contains(p, "guide"), strings.HasPrefix(p, "docs"), strings.HasSuffix(p, ".go"))
	fmt.Println(strings.Index(p, "/"), strings.LastIndex(p, "/"), strings.Index(p, "?"))

	// Split garde les morceaux vides ; Fields ignore les espaces répétées.
	fmt.Printf("%q\n", strings.Split("a,,b,", ","))
	fmt.Printf("%q\n", strings.Fields("  a   b\tc\n"))
	fmt.Println(strings.Join([]string{"a", "b"}, ", "))

	// Trim retire un ENSEMBLE de caractères ; TrimPrefix retire un préfixe.
	fmt.Println(strings.Trim("..abc..", "."), strings.TrimLeft("abacx", "ab"), strings.TrimPrefix("abacx", "ab"))

	fmt.Println(strings.ToUpper("élan"), strings.ReplaceAll("a-b-c", "-", "+"))
	fmt.Println(strings.EqualFold("ÉLAN", "élan"), strings.Repeat("=", 10), strings.Count("banane", "an"))

	// Cut : la première occurrence ; CutLast (Go 1.27) : la dernière.
	key, value, found := strings.Cut("name=Alice=Bob", "=")
	fmt.Println(key, value, found)
	_, _, found = strings.Cut("name", "=")
	fmt.Println(found)
	dir, file, _ := strings.CutLast(p, "/")
	fmt.Println(dir, file)
}
```

Sortie :

```
true true true
4 10 -1
["a" "" "b" ""]
["a" "b" "c"]
a, b
abc cx acx
ÉLAN a+b+c
true ========== 2
name Alice=Bob true
false
docs/guide intro.go
```

### Conversions

```go
b := []byte(s)     // copie les octets
r := []rune(s)     // décode l'UTF-8, alloue un slice de int32 (4 octets par rune !)
s2 := string(b)    // copie
s3 := string(r)    // ré-encode en UTF-8

string(65)         // "A" — conversion d'un entier en rune, souvent une ERREUR
strconv.Itoa(65)   // "65" — ce que l'on voulait presque toujours
```

En règle générale, ces conversions **allouent et copient** ; un `[]rune` occupe 4 octets par
rune. Le compilateur évite l'allocation dans quelques cas reconnus — `len([]rune(s))`,
`m[string(b)]` —, mais ce sont des optimisations, pas une garantie du langage. Pour compter
des runes, `utf8.RuneCountInString` dit ce qu'il fait et n'alloue jamais.

#### Programme complet

```go
package main

import (
	"fmt"
	"strconv"
)

func main() {
	s := "né"
	b := []byte(s)
	r := []rune(s)
	fmt.Println(b, r)
	fmt.Println(string(b), string(r))

	// Des copies : modifier b ne touche pas s.
	b[0] = 'N'
	fmt.Println(s, string(b))

	// Un entier vers une chaîne : préciser ce que l'on veut
	n := 65
	fmt.Println(string(rune(n))) // le caractère de code 65 ; string(n) déclencherait go vet
	fmt.Println(strconv.Itoa(n)) // les chiffres
	fmt.Println(fmt.Sprint(n))   // les chiffres aussi

	// Un point de code impossible donne « � »
	fmt.Println(string(rune(-1)) == "\uFFFD")
}
```

Sortie :

```
[110 195 169] [110 233]
né né
né Né
A
65
65
true
```

## Exemple

```go
package main

import (
	"fmt"
	"strings"
	"unicode"
	"unicode/utf8"
)

// normalize met en minuscules et retire la ponctuation de tête et de fin.
// Elle retourne une nouvelle chaîne : l'originale n'est pas modifiée.
// (strings.TrimFunc accepterait une fonction en paramètre — plus souple, mais
// les types fonction ne sont vus qu'à la leçon 11.)
func normalize(word string) string {
	return strings.ToLower(strings.Trim(word, " .,!?;:«»\"'()[]"))
}

// initials retourne les initiales en majuscule des mots d'une phrase.
func initials(phrase string) string {
	var b strings.Builder
	for _, w := range strings.Fields(phrase) {
		r, size := utf8.DecodeRuneInString(w)
		if size == 0 || !unicode.IsLetter(r) {
			continue // ignore les jetons qui ne commencent pas par une lettre
		}
		b.WriteRune(unicode.ToUpper(r))
	}
	return b.String()
}

func main() {
	s := "Élégant, vraiment !"
	fmt.Printf("%q → octets=%d runes=%d\n", s, len(s), utf8.RuneCountInString(s))
	fmt.Println(normalize("Bonjour,"))
	fmt.Println(initials(s))

	for i, r := range "héllo" {
		fmt.Printf("%d:%c(%d) ", i, r, r)
	}
	fmt.Println()
}
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `strings.Trim(s, cutset)` | Retire en tête et en fin **tout caractère appartenant à l'ensemble** — ce n'est pas un préfixe à retirer, piège classique. La variante `TrimFunc`, plus souple, prend une fonction : leçon 11. |
| `unicode.IsLetter` | Fonctionne sur tout l'Unicode, pas seulement `a-z`. `r >= 'a' && r <= 'z'` casserait sur `é`. |
| `utf8.DecodeRuneInString(w)` | Extrait la **première** rune et sa taille en octets. `w[0]` aurait donné un demi-caractère sur un mot accentué. |
| `size == 0 \|\| !unicode.IsLetter(r)` | Écarte la chaîne vide **et** les jetons de ponctuation isolés : `strings.Fields` considère `!` comme un mot. |
| `b.WriteRune` | Écrit une rune encodée en UTF-8 dans le Builder. |
| `%q` | Affiche la chaîne entre guillemets avec les échappements — indispensable pour déboguer les espaces invisibles. |

## Erreurs fréquentes

1. **`len(s)` pris pour un nombre de caractères.** C'est un nombre d'**octets**.
2. **`s[i]` pris pour un caractère.** C'est un `byte`. `fmt.Println(s[0])` affiche un nombre.
3. **Inverser une chaîne octet par octet** : ça corrompt tout texte non ASCII. Il faut passer par `[]rune`.
4. **Concaténer avec `+` dans une boucle** : quadratique. Utiliser `strings.Builder`.
5. **`string(42)`** → `"*"` et non `"42"`. `go vet` signale ce cas précis, écouter l'avertissement.
6. **Comparer avec `ToLower(a) == ToLower(b)`** : jusqu'à deux allocations et une sémantique Unicode discutable. `strings.EqualFold`.
7. **Découper avec `strings.Split` quand on attend deux parties** : `Split` ne dit pas si le séparateur était présent, et retourne un slice à gérer. `strings.Cut` est plus sûr.
8. **Croire qu'une rune est un caractère visible.** Vrai à 99 %, faux pour les accents combinants et les emoji composés.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"unicode/utf8"
)

func reverseBytes(s string) string {
	b := []byte(s)
	for i, j := 0, len(b)-1; i < j; i, j = i+1, j-1 {
		b[i], b[j] = b[j], b[i]
	}
	return string(b)
}

func reverseRunes(s string) string {
	r := []rune(s)
	for i, j := 0, len(r)-1; i < j; i, j = i+1, j-1 {
		r[i], r[j] = r[j], r[i]
	}
	return string(r)
}

// firstRunes garde les n premières runes, sans couper au milieu de l'une d'elles.
func firstRunes(s string, n int) string {
	for i := range s {
		if n == 0 {
			return s[:i]
		}
		n--
	}
	return s
}

func main() {
	// 3. Inverser
	fmt.Println(utf8.ValidString(reverseBytes("été")), reverseRunes("éta"))

	// 1 et 2. Tronquer
	s := "déjà vu"
	fmt.Println(utf8.ValidString(s[:2]), firstRunes(s, 2))

	// 7. Split ne dit pas si le séparateur était là
	fmt.Println(len(strings.Split("cle", "=")), len(strings.Split("cle=", "=")))
	fmt.Println(strings.Cut("cle", "="))

	// 6. Comparer sans tenir compte de la casse
	fmt.Println("Go" == "go", strings.EqualFold("Go", "go"))
}
```

Sortie :

```
false até
false dé
1 2
cle  false
false true
```

## Bonnes pratiques Go

- `for … range` pour parcourir du texte ; l'indexation par octets uniquement pour du binaire.
- `utf8.RuneCountInString(s)` plutôt que `len([]rune(s))` : même résultat, intention explicite, zéro allocation garantie.
- `strings.Builder` dès qu'il y a une boucle de construction ; `strings.Join` quand les morceaux existent déjà.
- `strings.Cut` / `strings.CutLast` (1.27) plutôt que `Index` + découpage manuel.
- `%q` pour déboguer une chaîne, `%v` pour l'afficher à l'utilisateur.
- Ne pas convertir en `[]byte` ou `[]rune` « pour voir » : en général, chaque conversion alloue.
- Pour des données binaires, utiliser `[]byte` de bout en bout ; `string` est pour du **texte**.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"unicode/utf8"
)

// ParseHeader lit « Nom: valeur ».
func ParseHeader(line string) (name, value string, err error) {
	name, value, found := strings.Cut(line, ":")
	if !found {
		return "", "", fmt.Errorf("en-tête sans « : » : %q", line) // %q montre les espaces
	}
	return strings.TrimSpace(name), strings.TrimSpace(value), nil
}

// Center centre s sur width colonnes, en comptant des runes et non des octets.
func Center(s string, width int) string {
	pad := max(0, width-utf8.RuneCountInString(s))
	return strings.Repeat(" ", pad/2) + s + strings.Repeat(" ", pad-pad/2)
}

func main() {
	fmt.Println(ParseHeader("Accept:  text/html "))
	fmt.Println(ParseHeader("Accept "))
	fmt.Printf("[%s]\n[%s]\n", Center("été", 7), Center("ete", 7))
}
```

Sortie :

```
Accept text/html <nil>
  en-tête sans « : » : "Accept "
[  été  ]
[  ete  ]
```

## Ce que je dois retenir

- Une `string` est une **suite d'octets immuable**, en principe du texte UTF-8. `len` compte les octets.
- `s[i]` donne un `byte` ; `for i, r := range s` donne des **runes**, avec `i` en octets.
- `byte` = `uint8` (donnée brute), `rune` = `int32` (point de code Unicode).
- La concaténation en boucle est **quadratique** : `strings.Builder`.
- Les conversions `[]byte(s)` et `[]rune(s)` **allouent et copient**, sauf optimisation du compilateur.
- `string(nombre)` n'est pas `strconv.Itoa(nombre)`.

🧵 **Fil rouge :** cette leçon ajoute une ligne au tableau *[Copié ou partagé ?](../../ressources/copie-ou-partage.md)* — c'est le moment de le relire.

➡️ [Exercices](exercices.md)
