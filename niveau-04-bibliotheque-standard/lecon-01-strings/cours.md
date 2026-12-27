# Leçon 1 — `strings` en profondeur

> Le niveau 1 (leçon 8) a posé les bases : UTF-8, `byte` contre `rune`, immutabilité,
> `strings.Builder`, `Cut`. Cette leçon parcourt le **reste** du paquet, organisé par
> familles, avec les cinq ou six pièges qui produisent des bugs réels — presque tous liés à
> des fonctions dont le nom promet autre chose que ce qu'elles font.

## Objectifs

1. Connaître les familles de fonctions de `strings` et savoir laquelle choisir.
2. Éviter les pièges de `Split`, `Trim`, `Title`, `ToUpper`.
3. Remplacer plusieurs motifs en un passage avec `strings.Replacer`.
4. Construire des chaînes sans coût quadratique.

## Explication

### Lire la documentation

Avant tout : le paquet a plus de 50 fonctions. On ne les apprend pas par cœur, on apprend à
les **trouver** :

```bash
go doc strings              # la liste
go doc strings.SplitN       # une fonction
go doc -ex strings.Cut      # Go 1.27 : cite aussi ses exemples…
go doc strings.ExampleCut   # … dont voici le code et la sortie
```

Presque toutes les fonctions existent en double dans `bytes`, pour les `[]byte`. Quand on
travaille sur des octets lus d'un fichier, utiliser `bytes` évite une conversion (donc une
copie) vers `string`.

`go doc` affiche la même documentation que le site officiel, hors ligne et pour la version de Go
installée. Le programme montre l'API jumelle de `bytes`, sans conversion.

#### Programme complet

```go
package main

import (
	"bytes"
	"fmt"
	"strings"
)

func main() {
	s := "archive.tar.gz"
	b := []byte(s)

	fmt.Println(strings.CutLast(s, "."))

	before, after, found := bytes.CutLast(b, []byte("."))
	fmt.Printf("%s %s %t\n", before, after, found)

	fmt.Println(strings.HasSuffix(s, ".gz"), bytes.HasSuffix(b, []byte(".gz")))
}
```

Sortie :

```
$ go run .
archive.tar gz true
archive.tar gz true
true true
$ go doc -ex strings.Cut
package strings // import "strings"

func Cut(s, sep string) (before, after string, found bool)
    Cut slices s around the first instance of sep, returning the text before and
    after sep. The found result reports whether sep appears in s. If sep does
    not appear in s, cut returns s, "", false.

    func ExampleCut()
$ go doc bytes.CutLast
package bytes // import "bytes"

func CutLast(s, sep []byte) (before, after []byte, found bool)
    CutLast slices s around the last instance of sep, returning the text
    before and after sep. The found result reports whether sep appears in s.
    If sep does not appear in s, CutLast returns s, nil, false.

    CutLast returns slices of the original slice s, not copies.
```

### Les familles

| Famille | Fonctions | Remarque |
|---|---|---|
| Test | `Contains`, `ContainsAny`, `ContainsRune`, `ContainsFunc`, `HasPrefix`, `HasSuffix`, `EqualFold` | |
| Position | `Index`, `LastIndex`, `IndexByte`, `IndexRune`, `IndexAny`, `IndexFunc` | rendent des indices d'**octets**, `-1` si absent |
| Découpe | `Split`, `SplitN`, `SplitAfter`, `Fields`, `FieldsFunc`, `Cut`, `CutPrefix`, `CutSuffix`, `CutLast` (1.27) | + versions itérateurs `SplitSeq`, `FieldsSeq`, `Lines` |
| Nettoyage | `TrimSpace`, `Trim`, `TrimLeft`, `TrimRight`, `TrimPrefix`, `TrimSuffix`, `TrimFunc` | piège : voir plus bas |
| Transformation | `ToUpper`, `ToLower`, `Map`, `Repeat`, `Replace`, `ReplaceAll`, `NewReplacer` | allouent une nouvelle chaîne |
| Assemblage | `Join`, `Builder` | il n'existe pas de `strings.Concat` : c'est `+` |
| Comptage | `Count` | `Count(s, "")` vaut nombre de runes + 1 |

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"unicode"
)

func main() {
	s := "go est simple, go est rapide"

	fmt.Println("test       :", strings.Contains(s, "simple"), strings.ContainsAny(s, "xyz"),
		strings.ContainsFunc(s, unicode.IsPunct), strings.HasPrefix(s, "go"), strings.EqualFold("GO", "go"))
	fmt.Println("position   :", strings.Index(s, "go"), strings.LastIndex(s, "go"),
		strings.IndexByte(s, ','), strings.IndexAny(s, "xyz"))

	fmt.Printf("découpe    : %q %q\n", strings.SplitN("a-b-c", "-", 2), strings.SplitAfter("a-b-c", "-"))
	rest, ok := strings.CutPrefix("v1.27", "v")
	fmt.Println("             ", rest, ok)

	fmt.Printf("nettoyage  : %q %q\n", strings.TrimSpace("  x \n"), strings.TrimSuffix("a.go", ".go"))
	fmt.Println("transforme :", strings.ToUpper("été"), strings.Repeat("=", 5), strings.Replace("aaa", "a", "b", 2))
	fmt.Println("assemble   :", strings.Join([]string{"a", "b"}, " + "))
	fmt.Println("compte     :", strings.Count(s, "est"), strings.Count("été", ""))
}
```

Sortie :

```
test       : true false true true true
position   : 0 15 13 -1
découpe    : ["a" "b-c"] ["a-" "b-" "c"]
              1.27 true
nettoyage  : "x" "a"
transforme : ÉTÉ ===== bba
assemble   : a + b
compte     : 2 4
```

### Piège 1 — `Split` et les chaînes vides

```go
strings.Split("a,,b,", ",")    // ["a" "" "b" ""]   — 4 éléments
strings.Split("", ",")         // [""]              — 1 élément, pas 0 !
strings.Fields(" a  b ")       // ["a" "b"]         — espaces multiples fusionnés
```

`Split` est **littéral** : chaque séparateur produit une coupure, même entre deux séparateurs
voisins ou en fin de chaîne. Et découper la chaîne vide rend un slice d'**un** élément vide.
Le bug classique : `len(strings.Split(line, ","))` pour compter des champs renvoie 1 sur une
ligne vide.

`Fields` découpe sur les **espaces** (au sens Unicode) et ignore les vides : c'est presque
toujours ce qu'on veut pour du texte saisi par un humain.

`SplitN(s, sep, n)` limite le nombre de morceaux : `SplitN("k=v=w", "=", 2)` →
`["k" "v=w"]`. Mais pour **deux** morceaux, `Cut` est plus clair et indique si le séparateur
était présent.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

// fields compte les colonnes sans se faire piéger par la ligne vide.
func fields(line string) int {
	if line == "" {
		return 0
	}
	return len(strings.Split(line, ","))
}

func main() {
	fmt.Printf("%q\n", strings.Split("a,,b,", ","))
	fmt.Printf("%q %d\n", strings.Split("", ","), len(strings.Split("", ",")))
	fmt.Println(fields(""), fields("a,b"))

	fmt.Printf("%q\n", strings.Split(" a  b ", " ")) // des vides partout
	fmt.Printf("%q\n", strings.Fields(" a \t b\n"))

	fmt.Printf("%q\n", strings.SplitN("k=v=w", "=", 2))
	k, v, ok := strings.Cut("k=v=w", "=")
	fmt.Println(k, v, ok)
	k, v, ok = strings.Cut("sans", "=")
	fmt.Printf("%q %q %t\n", k, v, ok) // SplitN aurait rendu un slice d'un élément
}
```

Sortie :

```
["a" "" "b" ""]
[""] 1
0 2
["" "a" "" "b" ""]
["a" "b"]
["k" "v=w"]
k v=w true
"sans" "" false
```

### Piège 2 — `Trim` prend un **ensemble** de caractères

```go
strings.TrimLeft("xxhixx", "x")       // "hixx"
strings.TrimPrefix("xxhi", "x")       // "xhi"
strings.Trim("abcHIcba", "abc")       // "HI"  ← pas « retirer le mot abc »
```

Le second argument de `Trim`, `TrimLeft` et `TrimRight` est un **ensemble de runes** à retirer
tant qu'on en trouve, pas un préfixe. `strings.TrimLeft(url, "https://")` retire aussi les
`h`, `t`, `p`, `s`, `:` et `/` du nom de domaine qui suit. Pour un **préfixe**, c'est
`TrimPrefix` — ou `CutPrefix` pour savoir s'il était là.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

func main() {
	// Un ENSEMBLE de caractères, dans n'importe quel ordre.
	fmt.Println(strings.TrimLeft("xxhixx", "x"), strings.Trim("abcHIcba", "abc"), strings.Trim("abcHIcba", "cab"))

	// Un préfixe, une seule fois.
	fmt.Println(strings.TrimPrefix("xxhi", "x"), strings.TrimPrefix("hi", "x"))

	for _, url := range []string{"https://go.dev", "https://pkg.go.dev", "https://shop.fr"} {
		fmt.Println(strings.TrimLeft(url, "https://"), "|", strings.TrimPrefix(url, "https://"))
	}

	// CutPrefix dit en plus si le préfixe était là.
	if host, ok := strings.CutPrefix("ftp://x", "https://"); !ok {
		fmt.Println("pas du https :", host)
	}

	// Un bon usage de Trim : retirer des caractères de bord.
	fmt.Println(strings.Trim("« bonjour ! »", "«» !"))
}
```

Sortie :

```
hixx HI HI
xhi hi
go.dev | go.dev
kg.go.dev | pkg.go.dev
op.fr | shop.fr
pas du https : ftp://x
bonjour
```

### Piège 3 — la casse n'est pas simple

```go
strings.ToUpper("straße")                  // "STRAßE"   (pas « STRASSE »)
strings.EqualFold("Straße", "STRASSE")     // false
```

`ToUpper` et `EqualFold` travaillent **rune par rune** : une rune ne devient jamais deux.
Pour la plupart des textes, c'est sans conséquence ; pour des comparaisons linguistiques
exactes, il faut `golang.org/x/text/cases`. Même paquet pour remplacer `strings.Title`,
**déprécié** : il met une majuscule au début de chaque « mot », un mot commençant après une
espace ou un signe de ponctuation ASCII, sans connaître les règles d'aucune langue.
`Title("o'neil")` donne `"O'Neil"` (juste), mais `Title("l'été")` donne `"L'Été"` (faux en
français) : la même règle ne peut pas satisfaire les deux langues.

Pour comparer sans tenir compte de la casse, toujours `EqualFold` plutôt que
`ToLower(a) == ToLower(b)` : il n'alloue rien et gère les équivalences simples d'Unicode.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

func main() {
	fmt.Println(strings.ToUpper("straße"), strings.EqualFold("Straße", "STRASSE"))

	// EqualFold connaît des équivalences que ToLower ignore : les deux sigmas grecs.
	a, b := "ΣΟΦΟΣ", "σοφος"
	fmt.Println(strings.ToLower(a) == strings.ToLower(b), strings.EqualFold(a, b))
	fmt.Println(strings.EqualFold("ς", "σ"), strings.ToLower("ς") == strings.ToLower("σ"))

	fmt.Println(strings.EqualFold("Content-Type", "content-type"))

	// Majuscule initiale d'un mot, sans Title : première rune, puis le reste.
	word := "élan"
	for i, r := range word {
		if i > 0 {
			fmt.Println(strings.ToUpper(word[:i]) + word[i:])
			break
		}
		_ = r
	}
}
```

Sortie :

```
STRAßE false
false true
true false
true
Élan
```

### Piège 4 — les indices sont des octets

```go
strings.Index("chaîne", "n")   // 5, pas 4 : « î » occupe deux octets
```

Un indice rendu par `Index` est valide pour **découper** la chaîne (`s[:i]`), jamais pour
compter des caractères. Pour une position en caractères : `utf8.RuneCountInString(s[:i])`.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"unicode/utf8"
)

func main() {
	s := "chaîne"
	i := strings.Index(s, "n")
	fmt.Println("octet", i, "caractère", utf8.RuneCountInString(s[:i]))

	// L'indice d'octet est bon pour découper…
	fmt.Println(s[:i], s[i:])
	// … mais inventer un indice peut couper une rune en deux.
	fmt.Printf("%q %t\n", s[:4], utf8.ValidString(s[:4]))

	// Tronquer à n caractères : passer par les runes.
	r := []rune(s)
	fmt.Println(string(r[:4]))
}
```

Sortie :

```
octet 5 caractère 4
chaî ne
"cha\xc3" false
chaî
```

### `strings.Replacer` : plusieurs remplacements en un passage

```go
r := strings.NewReplacer("&", "&amp;", "<", "&lt;", ">", "&gt;")
r.Replace("a<b && c>d")   // "a&lt;b &amp;&amp; c&gt;d"
```

Trois appels successifs à `ReplaceAll` seraient **faux** ici : remplacer `<` par `&lt;` puis
`&` par `&amp;` transformerait le `&` de `&lt;` en `&amp;lt;`. Le `Replacer` parcourt la
chaîne **une seule fois** et ne revient jamais sur un texte déjà remplacé. Autre conséquence :
`NewReplacer("a", "b", "b", "a").Replace("ab")` donne `"ba"` — un échange, impossible avec
deux `ReplaceAll`.

Un `Replacer` se construit **une fois** (variable de paquet ou champ) et se réutilise : sa
construction prépare une table, c'est le coût à amortir. Il est utilisable depuis plusieurs
goroutines (niveau 6).

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

// Construit une fois, réutilisé partout.
var escaper = strings.NewReplacer("&", "&amp;", "<", "&lt;", ">", "&gt;")

func main() {
	src := "a<b && c>d"
	fmt.Println(escaper.Replace(src))

	// Les mêmes remplacements enchaînés se marchent dessus.
	bad := strings.ReplaceAll(src, "<", "&lt;")
	bad = strings.ReplaceAll(bad, ">", "&gt;")
	bad = strings.ReplaceAll(bad, "&", "&amp;")
	fmt.Println(bad)

	// Un échange, impossible avec deux ReplaceAll.
	fmt.Println(strings.NewReplacer("a", "b", "b", "a").Replace("abba"))
	fmt.Println(strings.ReplaceAll(strings.ReplaceAll("abba", "a", "b"), "b", "a"))

	// WriteString écrit directement dans un io.Writer.
	var sb strings.Builder
	n, err := escaper.WriteString(&sb, "x<y")
	fmt.Println(sb.String(), n, err)
}
```

Sortie :

```
a&lt;b &amp;&amp; c&gt;d
a&amp;lt;b &amp;&amp; c&amp;gt;d
baab
aaaa
x&lt;y 6 <nil>
```

### `strings.Map` : transformer rune par rune

```go
noDigits := strings.Map(func(r rune) rune {
	if unicode.IsDigit(r) {
		return -1 // une valeur négative SUPPRIME la rune
	}
	return r
}, "a1b2") // "ab"
```

Avec le paquet `unicode` (`IsLetter`, `IsSpace`, `IsPunct`, `IsUpper`…), `Map`,
`FieldsFunc`, `TrimFunc` et `IndexFunc` couvrent l'essentiel du traitement de texte sans
expression régulière.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"unicode"
)

func main() {
	keep := func(ok func(rune) bool) func(rune) rune {
		return func(r rune) rune {
			if ok(r) {
				return r
			}
			return -1
		}
	}
	fmt.Println(strings.Map(keep(unicode.IsDigit), "+33 (0)6-12-34"))
	fmt.Println(strings.Map(keep(unicode.IsLetter), "l'été, 2026 !"))

	// Remplacer plutôt que supprimer.
	fmt.Println(strings.Map(func(r rune) rune {
		if unicode.IsSpace(r) {
			return '_'
		}
		return unicode.ToLower(r)
	}, "Mon Fichier Été"))

	// Les autres fonctions « Func » avec le paquet unicode.
	fmt.Printf("%q\n", strings.FieldsFunc("a1b22c", unicode.IsDigit))
	fmt.Println(strings.TrimFunc("¡¡hola!!", unicode.IsPunct), strings.IndexFunc("abC", unicode.IsUpper))
}
```

Sortie :

```
33061234
lété
mon_fichier_été
["a" "b" "c"]
hola 2
```

### Construire : le coût de `+=`

Une chaîne est immuable : `s += x` alloue une **nouvelle** chaîne et recopie tout `s`. Dans
une boucle de `n` tours, on recopie `1 + 2 + … + n` morceaux : coût **quadratique**.
Mesurable dès quelques milliers de tours (voir exercices).

| Situation | Outil |
|---|---|
| Un slice de chaînes à assembler avec un séparateur | `strings.Join` |
| Construction incrémentale, boucle | `strings.Builder` (+ `Grow` si on connaît la taille) |
| Formatage | `fmt.Fprintf(&sb, …)` — un `*Builder` est un `io.Writer` |
| Deux ou trois morceaux, une fois | `a + b + c` — parfaitement idiomatique |

Rappel de N2 L1 : un `Builder` ne se **copie** pas une fois utilisé — il panique s'il détecte
la copie. On le passe par pointeur.

`testing.AllocsPerRun` compte les allocations moyennes d'une fonction ; on l'emprunte au niveau 5
parce que le nombre d'allocations est stable, contrairement à un temps.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"testing"
)

const n = 1000

func concat() string {
	s := ""
	for range n {
		s += "x"
	}
	return s
}

func builder() string {
	var sb strings.Builder
	for range n {
		sb.WriteString("x")
	}
	return sb.String()
}

func grown() string {
	var sb strings.Builder
	sb.Grow(n)
	for range n {
		sb.WriteByte('x')
	}
	return sb.String()
}

var sink string // empêche le compilateur d'éliminer le travail

func main() {
	fmt.Println(concat() == builder(), builder() == grown())
	for _, f := range []struct {
		name string
		fn   func() string
	}{{"+=", concat}, {"Builder", builder}, {"Builder + Grow", grown}} {
		fmt.Printf("%-15s %4.0f allocations\n", f.name, testing.AllocsPerRun(10, func() { sink = f.fn() }))
	}

	fmt.Println(strings.Join([]string{"un", "deux", "trois"}, ", "))
	var sb strings.Builder
	for i := range 3 {
		fmt.Fprintf(&sb, "%02d;", i) // un *Builder est un io.Writer
	}
	fmt.Println(sb.String(), sb.Len())
}
```

Sortie :

```
true true
+=               999 allocations
Builder            9 allocations
Builder + Grow     1 allocations
un, deux, trois
00;01;02; 9
```

## Exemple

```go
package main

import (
	"fmt"
	"strings"
	"unicode"
)

// slugReplacer : construit une fois, réutilisé à chaque appel.
var slugReplacer = strings.NewReplacer(
	"à", "a", "â", "a", "ä", "a",
	"é", "e", "è", "e", "ê", "e", "ë", "e",
	"î", "i", "ï", "i", "ô", "o", "ö", "o",
	"ù", "u", "û", "u", "ü", "u", "ç", "c",
	"œ", "oe", "æ", "ae",
)

// Slug transforme un titre en identifiant d'URL : minuscules ASCII,
// mots séparés par un seul tiret.
func Slug(title string) string {
	s := slugReplacer.Replace(strings.ToLower(title))
	words := strings.FieldsFunc(s, func(r rune) bool {
		return !(r < unicode.MaxASCII && (unicode.IsLetter(r) || unicode.IsDigit(r)))
	})
	return strings.Join(words, "-")
}

// ParseHeader lit « Nom: valeur » ; le nom est insensible à la casse.
func ParseHeader(line string) (name, value string, err error) {
	name, value, ok := strings.Cut(line, ":")
	if !ok {
		return "", "", fmt.Errorf("en-tête %q : « : » manquant", line)
	}
	name = strings.TrimSpace(name)
	if name == "" || strings.ContainsFunc(name, unicode.IsSpace) {
		return "", "", fmt.Errorf("en-tête %q : nom invalide", line)
	}
	return name, strings.TrimSpace(value), nil
}

func main() {
	for _, t := range []string{
		"Les Œuvres complètes — tome 2",
		"  Go 1.27 : quoi de neuf ?  ",
		"Ça, c'est l'été!",
	} {
		fmt.Printf("%-34q → %s\n", t, Slug(t))
	}

	for _, h := range []string{"Content-Type: text/html", "X-Id:42", "sans deux-points", "Mauvais Nom: x"} {
		n, v, err := ParseHeader(h)
		if err != nil {
			fmt.Println("erreur :", err)
			continue
		}
		fmt.Printf("%s=%q json? %v\n", n, v, strings.EqualFold(n, "content-type") && strings.HasPrefix(v, "application/json"))
	}

	fmt.Printf("%q %q\n", strings.Split("", ","), strings.Fields(""))
	fmt.Println(strings.TrimLeft("https://shop.example", "https://"), "|", strings.TrimPrefix("https://shop.example", "https://"))
}
```

Sortie :

```
"Les Œuvres complètes — tome 2"    → les-oeuvres-completes-tome-2
"  Go 1.27 : quoi de neuf ?  "     → go-1-27-quoi-de-neuf
"Ça, c'est l'été!"                 → ca-c-est-l-ete
Content-Type="text/html" json? false
X-Id="42" json? false
erreur : en-tête "sans deux-points" : « : » manquant
erreur : en-tête "Mauvais Nom: x" : nom invalide
[""] []
op.example | shop.example
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `var slugReplacer = …` | Construit une fois au chargement du paquet ; chaque appel de `Slug` le réutilise. |
| `ToLower` **avant** le `Replacer` | Sinon il faudrait lister `É`, `À`… en double. L'ordre des transformations fait partie de l'algorithme. |
| `FieldsFunc` | Découpe sur tout ce qui n'est pas lettre ou chiffre ASCII et **ignore les vides** : pas de tirets doubles ni en bord, sans aucun nettoyage supplémentaire. |
| `r < unicode.MaxASCII` | Toute lettre non ASCII restante (un `ñ` non prévu) devient séparateur plutôt que de produire une URL non ASCII. Choix à documenter. |
| `ParseHeader` avec `Cut` | Coupe au **premier** `:` — une valeur peut contenir des `:` (`Host: a:8080`). |
| `EqualFold` | Les noms d'en-têtes HTTP sont insensibles à la casse. |
| Dernière ligne | Le piège de `TrimLeft` en action : `h`, `t`, `p`, `s`, `:`, `/` sont retirés **tant qu'il y en a** — y compris le `sh` de `shop`. |

## Erreurs fréquentes

1. `len(strings.Split(s, ","))` sur une chaîne vide → 1.
2. `TrimLeft`/`Trim` avec une chaîne qu'on croit être un préfixe.
3. `strings.Title` (déprécié) pour mettre en forme des noms.
4. `ToLower(a) == ToLower(b)` au lieu de `EqualFold`.
5. Utiliser un indice d'octet comme une position de caractère.
6. Enchaîner des `ReplaceAll` dont les remplacements interfèrent.
7. `s += …` dans une boucle.
8. Reconstruire un `Replacer` (ou `strings.NewReplacer(...)`) à chaque appel.
9. Convertir `[]byte` → `string` pour utiliser `strings`, alors que `bytes` a la même fonction.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"unicode/utf8"
)

func main() {
	// 1. Une ligne vide « contient » un champ.
	fmt.Println(len(strings.Split("", ",")), len(strings.Fields("")))

	// 2. Trim n'enlève pas un mot.
	fmt.Println(strings.TrimRight("rapport.pdf.fdp", ".pdf"), strings.TrimSuffix("rapport.pdf", ".pdf"))

	// 5. Indice d'octet pris pour une position.
	s := "à côté"
	i := strings.Index(s, "t")
	fmt.Println(i, utf8.RuneCountInString(s[:i]))

	// 6. Remplacements qui interfèrent.
	fmt.Println(strings.ReplaceAll(strings.ReplaceAll("1 2", "1", "2"), "2", "3"),
		"|", strings.NewReplacer("1", "2", "2", "3").Replace("1 2"))

	// Un Builder utilisé ne se copie pas.
	defer func() { fmt.Println("panique :", recover()) }()
	var a strings.Builder
	a.WriteString("x")
	b := a
	b.WriteString("y")
}
```

Sortie :

```
1 0
rapport rapport
6 4
3 3 | 2 3
panique : strings: illegal use of non-zero Builder copied by value
```

## Bonnes pratiques Go

- `go doc` avant toute recherche.
- `Cut` pour couper en deux, `Fields` pour du texte humain, `Split` pour un format strict.
- `TrimPrefix`/`CutPrefix` pour les préfixes, `TrimSpace` pour les espaces.
- `Builder` dans les boucles, `Join` pour les listes, `+` pour deux ou trois morceaux.
- Les `Replacer` et autres tables en variables de paquet, construits une fois.
- Pour tout ce qui est linguistique (casse, tri, accents) : `golang.org/x/text`.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"unicode"
)

// typo est construite une fois : guillemets et apostrophes typographiques.
var typo = strings.NewReplacer("“", `"`, "”", `"`, "’", "'")

// ParseTags lit « clé=valeur; clé=valeur » saisi par un humain.
func ParseTags(s string) (map[string]string, error) {
	tags := map[string]string{}
	for part := range strings.SplitSeq(typo.Replace(s), ";") {
		part = strings.TrimSpace(part)
		if part == "" {
			continue // « ; » final ou double : toléré
		}
		k, v, ok := strings.Cut(part, "=")
		if k = strings.TrimSpace(k); !ok || k == "" || strings.ContainsFunc(k, unicode.IsSpace) {
			return nil, fmt.Errorf("étiquette %q invalide", part)
		}
		tags[strings.ToLower(k)] = strings.Trim(strings.TrimSpace(v), `"`)
	}
	return tags, nil
}

func main() {
	fmt.Println(ParseTags("Ville = Lyon; pays=“France”;"))
	fmt.Println(ParseTags("ville"))
	fmt.Println(ParseTags(""))
}
```

Sortie :

```
map[pays:France ville:Lyon] <nil>
map[] étiquette "ville" invalide
map[] <nil>
```

## Ce que je dois retenir

- `Split("")` rend `[""]` ; `Fields` ignore les vides.
- `Trim*` prend un **ensemble** de caractères ; `TrimPrefix` un préfixe.
- Les indices de `strings` sont des indices d'**octets**.
- `Replacer` : plusieurs remplacements en **un** passage, sans interférence.
- `Map` avec `-1` supprime une rune.
- `+=` en boucle est quadratique.
- `bytes` duplique l'API pour les `[]byte`.

---

➡️ [Exercices](exercices.md)
