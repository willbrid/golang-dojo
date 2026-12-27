# Leçon 2 — Expressions régulières

> Le paquet `regexp` de Go a une particularité qui surprend les développeurs venus de Perl,
> PHP, Python ou JavaScript : il **refuse** certaines syntaxes qu'ils utilisent tous les
> jours, comme les rétro-références. Ce n'est pas un manque, c'est une garantie : une
> expression régulière Go s'exécute toujours en **temps linéaire**. Cette leçon explique
> l'échange, puis l'API.

## Objectifs

1. Comprendre la garantie de RE2 et ce qu'elle interdit.
2. Compiler une fois, utiliser souvent ; savoir quand `MustCompile` est légitime.
3. Extraire avec des groupes, nommés ou non, et remplacer avec `$1`/`${nom}`.
4. Savoir quand **ne pas** utiliser d'expression régulière.

## Explication

### RE2 : le temps linéaire contre les rétro-références

La plupart des moteurs (PCRE en PHP, `re` en Python, celui de JavaScript) procèdent par
**retour arrière** (*backtracking*) : ils essaient une possibilité, et reviennent en arrière
en cas d'échec. Sur certaines expressions, le nombre de possibilités explose :

```
(a+)+$   sur   "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaa!"
```

Un moteur à retour arrière essaie toutes les façons de répartir les `a` entre les deux `+` :
2³⁰ tentatives. C'est une **attaque par déni de service** connue (ReDoS) : une seule requête
HTTP contenant une chaîne bien choisie bloque un cœur de processeur pendant des minutes.

Le paquet `regexp` accepte la syntaxe **RE2** et utilise un moteur à base d'automates, qui garantit un temps **proportionnel à la
taille de l'entrée**, quelle que soit l'expression. La même expression sur 50 000 `a` répond
instantanément en Go.

Le prix : tout ce qui exige un retour arrière est **refusé à la compilation** :

```go
regexp.Compile(`(\w)\1`)    // error parsing regexp: invalid escape sequence: `\1`
regexp.Compile(`a(?=b)`)    // error parsing regexp: invalid or unsupported Perl syntax: `(?=`
```

| Refusé | Pourquoi | Alternative en Go |
|---|---|---|
| Rétro-références `\1` | exige de mémoriser et revenir | code Go après extraction |
| Lookahead `(?=…)`, `(?!…)` | idem | deux expressions, ou du code |
| Lookbehind `(?<=…)` | idem | idem |

Pour un serveur qui applique des expressions à des données **non fiables**, cette garantie
vaut largement les fonctionnalités perdues.

Le programme chronomètre l'expression pathologique : multiplier la taille par 10 multiplie le temps
par environ 10, jamais par 2¹⁰. On n'affiche que des booléens, parce que les durées changent d'une
machine à l'autre.

#### Programme complet

```go
package main

import (
	"fmt"
	"regexp"
	"strings"
	"time"
)

// hasDouble remplace la rétro-référence (\w)\1.
func hasDouble(s string) bool {
	prev := rune(-1)
	for _, r := range s {
		if r == prev {
			return true
		}
		prev = r
	}
	return false
}

func main() {
	for _, expr := range []string{`(\w)\1`, `a(?=b)`, `(?<!x)a`, `(?i)go`} {
		_, err := regexp.Compile(expr)
		fmt.Printf("%-10s %v\n", expr, err)
	}

	re := regexp.MustCompile(`(a+)+$`)
	text := strings.Repeat("a", 50_000) + "!"
	start := time.Now()
	fmt.Println(re.MatchString(text), "en moins d'une seconde :", time.Since(start) < time.Second)

	fmt.Println(hasDouble("balle"), hasDouble("bal"))
	// Lookahead (\d+)(?= €) : capturer le contexte, ne garder que le groupe.
	fmt.Println(regexp.MustCompile(`(\d+) €`).FindStringSubmatch("total 42 €")[1])
}
```

Sortie :

```
(\w)\1     error parsing regexp: invalid escape sequence: `\1`
a(?=b)     error parsing regexp: invalid or unsupported Perl syntax: `(?=`
(?<!x)a    error parsing regexp: invalid named capture: `(?<!x)a`
(?i)go     <nil>
false en moins d'une seconde : true
true false
42
```

### Compiler une fois

```go
var dateRe = regexp.MustCompile(`(\d{4})-(\d{2})-(\d{2})`)
```

Compiler coûte cher (analyse, construction d'automate) ; utiliser est bon marché. On compile
donc **une fois**, dans une variable de paquet, et pas à chaque appel de fonction.

`MustCompile` **panique** si l'expression est invalide. C'est le cas d'école du niveau 2,
leçon 7 : une panique est légitime pour une **erreur de programmation** détectée au démarrage
— l'expression est une constante écrite par le développeur, et le programme ne démarrera pas
du tout si elle est fausse. Si l'expression vient d'un **utilisateur** ou d'un fichier de
configuration, on utilise `regexp.Compile` et on traite l'erreur.

Un `*regexp.Regexp` peut être utilisé par plusieurs goroutines simultanément (niveau 6).

#### Programme complet

```go
package main

import (
	"fmt"
	"regexp"
)

// Constante du programme : MustCompile, une fois.
var dateRe = regexp.MustCompile(`(\d{4})-(\d{2})-(\d{2})`)

// search reçoit un motif de l'extérieur : Compile, et l'erreur est traitée.
func search(pattern, text string) (string, error) {
	re, err := regexp.Compile(pattern)
	if err != nil {
		return "", fmt.Errorf("motif refusé : %w", err)
	}
	return re.FindString(text), nil
}

func main() {
	fmt.Println(dateRe.FindString("du 2026-11-01 au 2026-11-30"))
	fmt.Println(search(`\d+`, "abc 42"))
	fmt.Println(search(`(\d+`, "abc 42"))

	defer func() { fmt.Println("panique :", recover()) }()
	regexp.MustCompile(`[a-`)
}
```

Sortie :

```
2026-11-01
42 <nil>
 motif refusé : error parsing regexp: missing closing ): `(\d+`
panique : regexp: Compile(`[a-`): error parsing regexp: missing closing ]: `[a-`
```

### Les littéraux bruts

Toujours écrire les expressions entre **accents graves** :

```go
regexp.MustCompile(`\d+\.\d+`)    // lisible
regexp.MustCompile("\\d+\\.\\d+") // la même, en chaîne interprétée : à éviter
```

Dans une chaîne interprétée, `"\d"` ne compile même pas : `\d` n'est pas une séquence d'échappement
Go. Et `"\b"` compile, mais désigne le caractère « retour arrière », pas la limite de mot.

#### Programme complet

```go
package main

import (
	"fmt"
	"regexp"
)

func main() {
	raw := regexp.MustCompile(`\d+\.\d+`)
	escaped := regexp.MustCompile("\\d+\\.\\d+")
	fmt.Println(raw.String() == escaped.String(), raw.FindString("v 1.27"))

	// fmt.Println("\d+") // ERREUR : unknown escape

	fmt.Println(regexp.MustCompile(`\bgo\b`).MatchString("le go !"))
	fmt.Println(regexp.MustCompile("\bgo\b").MatchString("le go !")) // piège silencieux

	// Un accent grave dans le motif : concaténer, ou \x60.
	fmt.Println(regexp.MustCompile(`\x60[^\x60]+\x60`).FindString("lancer `go run`"))
}
```

Sortie :

```
true 1.27
true
false
`go run`
```

### L'API : un nom construit par morceaux

Les méthodes ont des noms longs mais **systématiques** :

```
Find(All)?(String)?(Submatch)?(Index)?
```

| Morceau | Signification |
|---|---|
| `All` | toutes les correspondances (avec un argument `n` : `-1` = sans limite) |
| `String` | travaille sur `string` ; sans lui, sur `[]byte` |
| `Submatch` | rend aussi les **groupes** de capture |
| `Index` | rend des **positions** au lieu du texte |

Donc `FindAllStringSubmatch(s, -1)` rend `[][]string` : pour chaque correspondance, le texte
complet suivi de chaque groupe.

```go
re := regexp.MustCompile(`(\d{4})-(\d{2})`)
re.FindStringSubmatch("le 2026-11 et 2027-01")
// [2026-11 2026 11]             ← [0] = tout, [1] = groupe 1, [2] = groupe 2
re.FindAllStringSubmatch("le 2026-11 et 2027-01", -1)
// [[2026-11 2026 11] [2027-01 2027 01]]
```

Et pour un simple test : `re.MatchString(s)`.

#### Programme complet

```go
package main

import (
	"fmt"
	"regexp"
)

func main() {
	re := regexp.MustCompile(`(\d{4})-(\d{2})`)
	s := "le 2026-11 et 2027-01"

	fmt.Println(re.MatchString(s))
	fmt.Println(re.FindString(s))
	fmt.Println(re.FindAllString(s, -1), re.FindAllString(s, 1))
	fmt.Println(re.FindStringSubmatch(s))
	fmt.Println(re.FindAllStringSubmatch(s, -1))
	fmt.Println(re.FindStringIndex(s), s[3:10])
	fmt.Println(re.FindStringSubmatchIndex(s)) // paires début/fin : tout, groupe 1, groupe 2

	// Sans « String » : des []byte.
	fmt.Printf("%s\n", re.Find([]byte(s)))

	// Aucune correspondance : "", nil. Tester avant d'indexer.
	fmt.Printf("%q %v\n", re.FindString("rien"), re.FindStringSubmatch("rien") == nil)

	fmt.Printf("%q\n", regexp.MustCompile(`\s*[,;]\s*`).Split("a , b;c", -1))
}
```

Sortie :

```
true
2026-11
[2026-11 2027-01] [2026-11]
[2026-11 2026 11]
[[2026-11 2026 11] [2027-01 2027 01]]
[3 10] 2026-11
[3 10 3 7 8 10]
2026-11
"" true
["a" "b" "c"]
```

### Attention : une correspondance **partielle** suffit

```go
regexp.MustCompile(`\d+`).MatchString("abc123def")   // true
```

`MatchString` cherche l'expression **n'importe où**. Pour valider un format complet, il faut
**ancrer** : `^\d+$`. Oublier les ancres est la première source de failles dans les
validations par expression régulière : `[a-z]+` « valide » `<script>alert(1)</script>a`.

#### Programme complet

```go
package main

import (
	"fmt"
	"regexp"
)

var (
	loose  = regexp.MustCompile(`[a-z]+`)
	strict = regexp.MustCompile(`^[a-z]+$`)
	// Piège des alternatives : ^ ne s'applique qu'à la première, $ qu'à la dernière.
	altBad  = regexp.MustCompile(`^oui|non$`)
	altGood = regexp.MustCompile(`^(?:oui|non)$`)
)

func main() {
	for _, s := range []string{"abc", "abc1", "<script>alert(1)</script>a", ""} {
		fmt.Printf("%-28q %-5t %t\n", s, loose.MatchString(s), strict.MatchString(s))
	}
	fmt.Println(altBad.MatchString("ouistiti"), altGood.MatchString("ouistiti"), altGood.MatchString("non"))
}
```

Sortie :

```
"abc"                        true  true
"abc1"                       true  false
"<script>alert(1)</script>a" true  false
""                           false false
true false true
```

### Groupes nommés

```go
re := regexp.MustCompile(`(?P<year>\d{4})-(?P<month>\d{2})`)
m := re.FindStringSubmatch(s)
year := m[re.SubexpIndex("year")]
```

Depuis Go 1.22, la syntaxe `(?<year>…)` est aussi acceptée. Les noms rendent le code
résistant à l'ajout d'un groupe au milieu de l'expression, qui décalerait tous les indices.

#### Programme complet

```go
package main

import (
	"fmt"
	"regexp"
)

var re = regexp.MustCompile(`(?P<year>\d{4})-(?<month>\d{2})`) // les deux syntaxes

// groups rend les groupes nommés sous forme de map.
func groups(re *regexp.Regexp, s string) map[string]string {
	m := re.FindStringSubmatch(s)
	if m == nil {
		return nil
	}
	out := map[string]string{}
	for i, name := range re.SubexpNames() {
		if name != "" { // l'indice 0 (tout) et les groupes anonymes n'ont pas de nom
			out[name] = m[i]
		}
	}
	return out
}

func main() {
	m := re.FindStringSubmatch("le 2026-11")
	fmt.Println(m[re.SubexpIndex("year")], m[re.SubexpIndex("month")], re.SubexpIndex("jour"))
	fmt.Println(groups(re, "le 2026-11"), groups(re, "rien") == nil)

	// (?:…) groupe sans capturer : aucun indice décalé.
	fmt.Println(regexp.MustCompile(`(?:M|Mme) (\p{L}+)`).FindStringSubmatch("Mme Curie"))
}
```

Sortie :

```
2026 11 -1
map[month:11 year:2026] true
[Mme Curie Curie]
```

### Remplacer

```go
re.ReplaceAllString("2026-11", "$month/$year")  // "11/2026"
```

Piège : dans le gabarit, `$1x` désigne le groupe **nommé** `1x` (qui n'existe pas → chaîne
vide), pas « groupe 1 suivi de x ». Il faut des accolades : `${1}x`.

```go
re.ReplaceAllString("2026-11", "$1x")    // ""      (groupe « 1x » inexistant)
re.ReplaceAllString("2026-11", "${1}x")  // "2026x"
```

Pour un remplacement calculé : `ReplaceAllStringFunc(s, func(match string) string { … })`.
Pour insérer du texte sans interpréter `$` : `ReplaceAllLiteralString`.

#### Programme complet

```go
package main

import (
	"fmt"
	"regexp"
	"strconv"
	"strings"
)

func main() {
	re := regexp.MustCompile(`(?P<year>\d{4})-(?P<month>\d{2})`)
	s := "2026-11"

	fmt.Println(re.ReplaceAllString(s, "$month/$year"))
	fmt.Println(re.ReplaceAllString(s, "$2/$1"))
	fmt.Printf("%q %q\n", re.ReplaceAllString(s, "$1x"), re.ReplaceAllString(s, "${1}x"))

	// Remplacement calculé.
	num := regexp.MustCompile(`\d+`)
	fmt.Println(num.ReplaceAllStringFunc("3 pommes, 10 poires", func(m string) string {
		n, err := strconv.Atoi(m)
		if err != nil {
			return m // trop grand pour un int : inchangé
		}
		return strconv.Itoa(n * 2)
	}))
	fmt.Println(regexp.MustCompile(`\bgo\b`).ReplaceAllStringFunc("le go et gopher", strings.ToUpper))

	// $ littéral : ReplaceAllLiteralString, ou $$.
	price := regexp.MustCompile(`PRIX`)
	fmt.Printf("%q %q %q\n", price.ReplaceAllString("PRIX", "$5"),
		price.ReplaceAllLiteralString("PRIX", "$5"), price.ReplaceAllString("PRIX", "$$5"))
}
```

Sortie :

```
11/2026
11/2026
"" "2026x"
6 pommes, 20 poires
le GO et gopher
"" "$5" "$5"
```

### `\w`, `\b` et l'Unicode

```go
regexp.MustCompile(`\w+`).FindAllString("été élève", -1)    // [t l ve]
regexp.MustCompile(`\p{L}+`).FindAllString("été élève", -1) // [été élève]
```

En RE2, `\w`, `\d`, `\b` et `\s` sont **ASCII seulement**. Pour du texte français, utiliser
les classes Unicode : `\p{L}` (lettre), `\p{Nd}` (chiffre décimal), `\p{Lu}` (majuscule).

#### Programme complet

```go
package main

import (
	"fmt"
	"regexp"
)

func find(expr, s string) {
	fmt.Printf("%-14s %q\n", expr, regexp.MustCompile(expr).FindAllString(s, -1))
}

func main() {
	s := "Été 2026, élève n° ٣"
	find(`\w+`, s)
	find(`\p{L}+`, s)
	find(`\p{Lu}`, s)
	find(`\d+`, s)
	find(`\p{Nd}+`, s) // le chiffre arabe ٣ compte aussi
	find(`[\p{L}\d]+`, s)

	// \b est ASCII : « é » n'est pas un caractère de mot, la limite tombe au milieu.
	find(`\bt\b`, "été")
	find(`(?i)été`, s) // la casse, elle, suit Unicode
}
```

Sortie :

```
\w+            ["t" "2026" "l" "ve" "n"]
\p{L}+         ["Été" "élève" "n"]
\p{Lu}         ["É"]
\d+            ["2026"]
\p{Nd}+        ["2026" "٣"]
[\p{L}\d]+     ["Été" "2026" "élève" "n"]
\bt\b          ["t"]
(?i)été        ["Été"]
```

### Gourmand ou paresseux

`a+` prend le plus possible (`"aaa"` dans `"baaab"`), `a+?` le moins possible (`"a"`). Classique
pour extraire entre deux délimiteurs : `".*?"` plutôt que `".*"`, qui irait jusqu'au
**dernier** guillemet de la ligne.

#### Programme complet

```go
package main

import (
	"fmt"
	"regexp"
)

func main() {
	s := `nom="Ada" ville="Lyon"`
	for _, expr := range []string{`".*"`, `".*?"`, `"[^"]*"`} {
		fmt.Printf("%-9s %q\n", expr, regexp.MustCompile(expr).FindAllString(s, -1))
	}
	fmt.Println(regexp.MustCompile(`a+`).FindString("baaab"), regexp.MustCompile(`a+?`).FindString("baaab"))

	// Paresseux ne veut pas dire « le plus court possible » : la recherche part du
	// premier caractère qui convient, et ne le lâche plus.
	fmt.Println(regexp.MustCompile(`a.*?c`).FindString("aabc"))
}
```

Sortie :

```
".*"      ["\"Ada\" ville=\"Lyon\""]
".*?"     ["\"Ada\"" "\"Lyon\""]
"[^"]*"   ["\"Ada\"" "\"Lyon\""]
aaa a
aabc
```

### Quand ne pas en utiliser

Une expression régulière est souvent la **mauvaise** réponse :

| Besoin | Mieux que regexp |
|---|---|
| préfixe, suffixe, contient | `strings.HasPrefix`, `HasSuffix`, `Contains` |
| découper sur un séparateur fixe | `strings.Cut`, `Split`, `Fields` |
| un nombre | `strconv.Atoi` — il valide **et** convertit |
| une date | `time.Parse` (leçon 4) |
| une URL, une adresse e-mail, une IP | `net/url`, `net/mail`, `net/netip` |
| JSON, HTML, XML | un vrai analyseur (`encoding/json`, `golang.org/x/net/html`) |

Côté performance, la réalité est nuancée, et se **mesure** : sur un motif purement littéral
(`needle`), le moteur repère le littéral et va aussi vite que `strings.Contains`. Mais dès que
le motif contient une classe, `(?i)` ou `\b`, on mesure facilement un facteur 50 sur un gros
texte, et un appel court (`^#` sur une ligne) coûte de l'ordre de 100 fois un
`strings.HasPrefix`. On les réserve aux motifs réellement variables.

#### Programme complet

```go
package main

import (
	"fmt"
	"net/mail"
	"net/netip"
	"net/url"
	"strconv"
	"strings"
	"time"
)

func main() {
	fmt.Println(strings.HasPrefix("# titre", "#"))

	_, err := strconv.Atoi("99999999999999999999") // une regexp \d+ l'accepterait
	fmt.Println(err)

	_, err = time.Parse("2006-01-02", "2026-02-30") // \d{4}-\d{2}-\d{2} aussi
	fmt.Println(err)

	_, err = netip.ParseAddr("300.1.1.1")
	fmt.Println(err)

	u, err := url.Parse("https://ada@exemple.com:8443/a?q=1")
	fmt.Println(u.Hostname(), u.Port(), u.Query().Get("q"), err)

	addr, err := mail.ParseAddress("Ada <ada@exemple.com>")
	fmt.Println(addr.Name, addr.Address, err)
}
```

Sortie :

```
true
strconv.Atoi: parsing "99999999999999999999": value out of range
parsing time "2026-02-30": day out of range
ParseAddr("300.1.1.1"): IPv4 field has value >255
exemple.com 8443 1 <nil>
Ada ada@exemple.com <nil>
```

## Exemple

```go
package main

import (
	"fmt"
	"regexp"
	"strings"
)

// Analyse de lignes de journal d'accès HTTP au format :
//
//	127.0.0.1 - [03/Oct/2026:08:12:01] "GET /users/42 HTTP/1.1" 200 512 12ms
var accessRe = regexp.MustCompile(
	`^(?P<ip>\S+) - \[(?P<time>[^\]]+)\] "(?P<method>[A-Z]+) (?P<path>\S+) [^"]*" (?P<status>\d{3}) (?P<size>\d+) (?P<dur>\d+)ms$`,
)

// Les identifiants numériques dans les chemins, pour regrouper /users/42 et /users/7.
var idRe = regexp.MustCompile(`/\d+(/|$)`)

type Access struct {
	IP, Method, Path, Status string
}

func parse(line string) (Access, error) {
	m := accessRe.FindStringSubmatch(line)
	if m == nil {
		return Access{}, fmt.Errorf("ligne non reconnue : %q", line)
	}
	get := func(name string) string { return m[accessRe.SubexpIndex(name)] }
	return Access{IP: get("ip"), Method: get("method"), Path: get("path"), Status: get("status")}, nil
}

func normalize(path string) string {
	return idRe.ReplaceAllString(path, "/{id}${1}")
}

func main() {
	logs := `127.0.0.1 - [03/Oct/2026:08:12:01] "GET /users/42 HTTP/1.1" 200 512 12ms
10.0.0.7 - [03/Oct/2026:08:12:02] "GET /users/7/orders/913 HTTP/1.1" 200 2048 31ms
10.0.0.7 - [03/Oct/2026:08:12:02] "DELETE /users/7 HTTP/1.1" 403 0 2ms
ligne corrompue
10.0.0.9 - [03/Oct/2026:08:12:03] "POST /login HTTP/1.1" 401 64 120ms`

	byRoute := map[string]int{}
	for line := range strings.Lines(logs) {
		a, err := parse(strings.TrimSuffix(line, "\n"))
		if err != nil {
			fmt.Println("ignorée :", err)
			continue
		}
		byRoute[a.Method+" "+normalize(a.Path)]++
		if a.Status[0] == '4' {
			fmt.Printf("refus %s pour %s %s\n", a.Status, a.IP, a.Path)
		}
	}
	fmt.Println(byRoute)

	// La garantie RE2 : refusé à la compilation plutôt que lent à l'exécution.
	if _, err := regexp.Compile(`(\w+) \1`); err != nil {
		fmt.Println("compile :", err)
	}
}
```

Sortie :

```
refus 403 pour 10.0.0.7 /users/7
ignorée : ligne non reconnue : "ligne corrompue"
refus 401 pour 10.0.0.9 /login
map[DELETE /users/{id}:1 GET /users/{id}:1 GET /users/{id}/orders/{id}:1 POST /login:1]
compile : error parsing regexp: invalid escape sequence: `\1`
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `var accessRe = regexp.MustCompile(…)` | Compilée une fois au chargement. Si elle est fausse, le programme ne démarre pas — c'est voulu. |
| `^…$` | Ancrée aux deux bouts : une ligne partiellement conforme est **rejetée**. |
| `(?P<ip>\S+)` | Groupes nommés ; `\S` = tout sauf espace. |
| `[^\]]+`, `[^"]*` | Classes niées plutôt que `.*?` : plus explicites et sans ambiguïté. |
| `m == nil` | Pas de correspondance ; tester **avant** d'indexer. |
| `get := func(name string) …` | Closure sur `m` : le code reste lisible malgré sept groupes. |
| `idRe` avec `(/\|$)` et `${1}` | Remplace `/42` qu'il soit suivi d'un `/` ou en fin de chaîne, en remettant le séparateur capturé. `${1}` avec accolades : la forme sûre, quel que soit le texte ajouté ensuite. Limite : le `/` final est **consommé**, donc deux identifiants qui se suivent (`/1/2`) ne sont pas tous remplacés (`/{id}/2`) ; il faudrait appliquer le remplacement deux fois. |
| `a.Status[0] == '4'` | Pas besoin d'une regexp pour tester le premier chiffre. |

## Erreurs fréquentes

1. **Compiler dans la fonction appelée en boucle.**
2. **Oublier `^` et `$`** dans une validation.
3. **`$1x` au lieu de `${1}x`** dans un gabarit de remplacement.
4. **`\w` sur du texte accentué.**
5. **`MustCompile` sur une expression fournie par l'utilisateur** : un caractère mal placé fait
   tomber le serveur.
6. **Chercher une rétro-référence** pendant une heure : RE2 ne les a pas, c'est documenté.
7. **Regexp pour ce que `strings` ou `strconv` font déjà.**
8. **Analyser du HTML ou du JSON** avec des expressions régulières.
9. **`.*` gourmand** entre deux délimiteurs.

#### Programme complet

```go
package main

import (
	"fmt"
	"regexp"
)

var idRe = regexp.MustCompile(`^[A-Z]{2}\d+$`)

func main() {
	// 2. Validation sans ancres.
	fmt.Println(regexp.MustCompile(`[A-Z]{2}\d+`).MatchString("x; DROP AB1 --"), idRe.MatchString("x; DROP AB1 --"))

	// 3. $1x au lieu de ${1}x.
	re := regexp.MustCompile(`(\d+)px`)
	fmt.Printf("%q %q\n", re.ReplaceAllString("12px", "$1em"), re.ReplaceAllString("12px", "${1}em"))

	// 4. \w sur du texte accentué.
	fmt.Printf("%q\n", regexp.MustCompile(`^\w+$`).FindString("élève"))

	// 5. Motif d'utilisateur : échapper s'il doit être littéral.
	user := "c++ (1.0)"
	fmt.Println(regexp.QuoteMeta(user))
	fmt.Println(regexp.MustCompile(regexp.QuoteMeta(user)).MatchString("j'aime c++ (1.0)"))

	// 9. .* gourmand.
	fmt.Println(regexp.MustCompile(`<.*>`).FindString("<b>x</b>"), regexp.MustCompile(`<[^>]*>`).FindString("<b>x</b>"))
}
```

Sortie :

```
true false
"" "12em"
""
c\+\+ \(1\.0\)
true
<b>x</b> <b>
```

## Bonnes pratiques Go

- Variables de paquet + `MustCompile` pour les expressions constantes.
- `Compile` + traitement d'erreur pour les expressions venues de l'extérieur.
- Littéraux bruts entre accents graves.
- Groupes nommés dès qu'il y en a plus de deux.
- `regexp.QuoteMeta(s)` pour insérer un texte littéral dans une expression.
- Toujours se demander si `strings` ne suffit pas.

#### Programme complet

```go
package main

import (
	"fmt"
	"regexp"
	"strings"
)

// (?x) n'existe pas en RE2 : on commente en assemblant des morceaux.
var logRe = regexp.MustCompile(
	`^(?P<level>INFO|WARN|ERROR) ` + // niveau
		`\[(?P<module>[^\]]+)\] ` + // module entre crochets
		`(?P<msg>.*)$`, // le reste
)

type entry struct{ level, module, msg string }

func parse(line string) (entry, error) {
	m := logRe.FindStringSubmatch(line)
	if m == nil {
		return entry{}, fmt.Errorf("ligne %q non reconnue", line)
	}
	g := func(name string) string { return m[logRe.SubexpIndex(name)] }
	return entry{g("level"), g("module"), g("msg")}, nil
}

// highlight insère un mot fourni par l'utilisateur dans une expression.
func highlight(text, word string) string {
	re, err := regexp.Compile(`(?i)` + regexp.QuoteMeta(word))
	if err != nil {
		return text
	}
	return re.ReplaceAllStringFunc(text, strings.ToUpper)
}

func main() {
	fmt.Println(parse("WARN [db] requête lente"))
	fmt.Println(parse("bonjour"))
	fmt.Println(highlight("Le go, c'est Go.", "go"))
	fmt.Println(highlight("a.b ab", "a.b")) // le point est littéral
}
```

Sortie :

```
{WARN db requête lente} <nil>
{  } ligne "bonjour" non reconnue
Le GO, c'est GO.
A.B ab
```

## Ce que je dois retenir

- RE2 : **temps linéaire garanti**, donc **pas** de rétro-références ni de lookaround.
- Compiler une fois ; `MustCompile` pour les constantes seulement.
- `Find(All)?(String)?(Submatch)?(Index)?`.
- `MatchString` cherche n'importe où : **ancrer** pour valider.
- `${1}` et `${nom}` dans les remplacements.
- `\w`, `\b`, `\d` sont ASCII ; `\p{L}` pour l'Unicode.

---

➡️ [Exercices](exercices.md)
