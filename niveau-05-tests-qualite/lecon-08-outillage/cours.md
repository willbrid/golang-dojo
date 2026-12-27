# Leçon 8 — Outillage qualité

> Les tests vérifient ce que le code **fait**. Les analyseurs statiques lisent ce que le code
> **est**, sans l'exécuter, et trouvent des bugs que personne n'a pensé à tester : un `Printf`
> aux mauvais arguments, une erreur ignorée, une fonction dépréciée, une dépendance vulnérable.
> Cette leçon présente la chaîne d'outils qu'attend un projet open source Go — et un piège très
> concret qu'on rencontre au passage d'une version de Go à la suivante.

## Objectifs

1. Connaître `go vet`, `go fix`, `staticcheck`, `golangci-lint` et `govulncheck`, et ce que chacun apporte.
2. Moderniser du code automatiquement avec `go fix` (Go 1.26+).
3. Configurer un linter sans se noyer dans les avertissements.
4. Intégrer ces outils au flux de travail (avant commit, en CI).

## Explication

### La chaîne, du plus fondamental au plus large

| Outil | Livré avec Go ? | Ce qu'il trouve | Faux positifs |
|---|---|---|---|
| `gofmt` / `goimports` | oui / module `x/tools` | formatage, imports | aucun |
| `go vet` | oui | constructions **suspectes** : `Printf` mal formé, copie de verrou, code inatteignable, `struct` tags invalides… | rares |
| `go fix` | oui | code **daté** à moderniser, avec correction automatique | sans objet : le diff est à relire |
| `staticcheck` | non | bugs probables, API dépréciées, simplifications | très peu |
| `golangci-lint` | non | **agrégateur** de dizaines de linters (dont `staticcheck`, `errcheck`, `revive`…) | selon la configuration |
| `govulncheck` | non (module officiel `x/vuln`) | dépendances et appels **vulnérables** connus | très peu : il vérifie que le code vulnérable est **appelé** |

Un même fichier de quelques lignes, qui compile, vu par quatre outils. `gofmt -l` n'a rien à redire ; les trois
autres trouvent chacun autre chose.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

type T struct {
	N int `json:"n`
}

func main() {
	var v interface{} = T{1}
	fmt.Println(v, strings.Title("go"))
}
```

Sortie :

```
$ gofmt -l main.go
$ go vet .
main.go:9:2: struct field tag `json:"n` not compatible with reflect.StructTag.Get: bad syntax for struct tag value
$ go fix -diff .
--- …/main.go (old)
+++ …/main.go (new)
@@ -10,6 +10,6 @@
 }
 
 func main() {
-	var v interface{} = T{1}
+	var v any = T{1}
 	fmt.Println(v, strings.Title("go"))
 }
$ staticcheck .
main.go:14:17: strings.Title has been deprecated since Go 1.18 and an alternative has been available since Go 1.0: The rule Title uses for word boundaries does not handle Unicode punctuation properly. Use golang.org/x/text/cases instead.  (SA1019)
```

### `go vet`

`go vet ./...` lance une série d'analyseurs choisis pour signaler surtout des problèmes réels. Sa
documentation précise que ce sont des heuristiques : un rapport n'est pas toujours un vrai bug, et
l'absence de rapport ne prouve pas que le programme est correct.
`go test` en exécute automatiquement un sous-ensemble (dont `printf` et, depuis Go 1.27,
`stdversion`) : un test ne passe pas si `vet` trouve une faute grave.

```
$ go vet ./...
app.go:33:14: fmt.Printf format %d has arg cfg.Name of wrong type string
```

Règle de projet : **`go vet` doit être silencieux**. Pas d'exception, pas de « on verra ».

Cinq fautes qui compilent, une par analyseur. `go vet -printf ./...` n'en lancerait qu'un, et `go tool vet help`
en donne la liste.

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"sync"
)

type Counter struct {
	mu sync.Mutex // niveau 6
	N  int        `json:n` // structtag : guillemets manquants
}

func (c Counter) Get() int { return c.N } // copylocks : receveur par valeur, verrou copié

func stop(err error) {
	fmt.Printf("arrêt : %d\n", err.Error()) // printf : %d pour une chaîne
	return
	fmt.Println("jamais") // unreachable
}

func main() {
	fmt.Sprintf("perdu") // unusedresult
	_, err := os.Open("absent")
	stop(err)
	fmt.Println((&Counter{N: 1}).N)
}
```

Sortie :

```
$ go run .
arrêt : %!d(string=open absent: no such file or directory)
1
$ go vet .
main.go:14:9: Get passes lock by value: exemple.Counter contains sync.Mutex
main.go:17:23: fmt.Printf format %d has arg err.Error() of wrong type string
main.go:11:2: struct field tag `json:n` not compatible with reflect.StructTag.Get: bad syntax for struct tag value
main.go:19:2: unreachable code
main.go:23:2: result of fmt.Sprintf call not used
$ go vet -copylocks .
main.go:14:9: Get passes lock by value: exemple.Counter contains sync.Mutex
```

### `go fix` : moderniser automatiquement

Historiquement, `go fix` réécrivait du code pour suivre des changements d'API d'avant Go 1. Depuis
Go 1.26, il a été entièrement refondu autour des **modernisateurs** : des analyseurs qui repèrent
des constructions anciennes et proposent la forme moderne. La correction est conçue pour garder le
même comportement, à quelques exceptions près, documentées par l'outil : `omitzero`, par exemple,
change le JSON produit (`go tool fix help omitzero`). D'où l'habitude de relire le diff.

```bash
go fix -diff ./...     # montre les changements sans les appliquer
go fix ./...           # les applique
go tool fix help       # liste des analyseurs
```

Quelques modernisateurs (liste complète avec `go tool fix help`) :

| Analyseur | Avant | Après |
|---|---|---|
| `any` | `interface{}` | `any` |
| `rangeint` | `for i := 0; i < n; i++` | `for i := range n` |
| `slicescontains` | boucle de recherche | `slices.Contains` |
| `minmax` | `if a > b { m = a } else { m = b }` | `max(a, b)` |
| `stringscut` | `strings.Index` + découpage | `strings.Cut` |
| `stringsseq` | `range strings.Split(…)` | `range strings.SplitSeq(…)` |
| `forvar` | `tt := tt` dans une boucle | supprimé (N5 L2) |
| `waitgroupgo` | `wg.Add(1); go func(){ defer wg.Done() … }()` | `wg.Go(…)` (N6) |
| `omitzero` | `omitempty` sur un champ struct | `omitzero` (N4 L6) |
| `inline` | appel d'une fonction marquée `//go:fix inline` | son corps |

Ce dernier est une arme pour les **auteurs de bibliothèques** : une fonction dépréciée annotée
`//go:fix inline` sera remplacée automatiquement, chez tous les utilisateurs qui lancent `go fix`,
par son implémentation (qui appelle la nouvelle API). La migration d'une API devient un outil.

Les corrections respectent la ligne `go` du `go.mod` : `go fix` ne propose pas `slices.Contains`
à un module déclaré en `go 1.20`.

Le fichier d'origine, le diff proposé, puis l'exécution avant et après : la sortie est la même.

#### Programme complet

```go
package main

import (
	"fmt"
	"sort"
	"strings"
)

func contains(xs []string, v string) bool {
	for _, x := range xs {
		if x == v {
			return true
		}
	}
	return false
}

func main() {
	var any1 interface{} = "a=1"
	s := any1.(string)
	if i := strings.Index(s, "="); i >= 0 {
		fmt.Println(s[:i], s[i+1:])
	}
	for _, p := range strings.Split("x,y", ",") {
		fmt.Print(p, " ")
	}
	keys := []string{"b", "a"}
	sort.Slice(keys, func(i, j int) bool { return keys[i] < keys[j] })
	for i := 0; i < len(keys); i++ {
		fmt.Println(keys[i], contains(keys, "a"))
	}
	n := 7
	if n > 5 {
		n = 5
	}
	fmt.Println(n)
}
```

Sortie :

```
$ go run .
a 1
x y a true
b true
5
$ go fix -diff .
--- …/main.go (old)
+++ …/main.go (new)
@@ -2,36 +2,28 @@
 
 import (
 	"fmt"
-	"sort"
+	"slices"
 	"strings"
 )
 
 func contains(xs []string, v string) bool {
-	for _, x := range xs {
-		if x == v {
-			return true
-		}
-	}
-	return false
+	return slices.Contains(xs, v)
 }
 
 func main() {
-	var any1 interface{} = "a=1"
+	var any1 any = "a=1"
 	s := any1.(string)
-	if i := strings.Index(s, "="); i >= 0 {
-		fmt.Println(s[:i], s[i+1:])
+	if before, after, ok := strings.Cut(s, "="); ok {
+		fmt.Println(before, after)
 	}
-	for _, p := range strings.Split("x,y", ",") {
+	for p := range strings.SplitSeq("x,y", ",") {
 		fmt.Print(p, " ")
 	}
 	keys := []string{"b", "a"}
-	sort.Slice(keys, func(i, j int) bool { return keys[i] < keys[j] })
-	for i := 0; i < len(keys); i++ {
+	slices.Sort(keys)
+	for i := range keys {
 		fmt.Println(keys[i], contains(keys, "a"))
-	}
-	n := 7
-	if n > 5 {
-		n = 5
 	}
+	n := min(7, 5)
 	fmt.Println(n)
 }
$ go fix .
$ go fix -diff .
$ go run .
a 1
x y a true
b true
5
```

### `staticcheck`

L'analyseur indépendant le plus respecté de l'écosystème. Ses vérifications ont des identifiants :
`SA…` (bugs probables, par exemple `SA1019` : usage d'une API dépréciée comme `strings.Title`),
`S…` (simplifications), `ST…` (style), `QF…` (corrections rapides). Il s'installe avec :

```bash
go install honnef.co/go/tools/cmd/staticcheck@latest
```

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"os"
	"strings"
	"time"
)

var errNotFound = errors.New("introuvable")

func find(m map[string]int, k string) (int, error) {
	if v, ok := m[k]; ok {
		return v, nil
	}
	return 0, errNotFound
}

func unused() {} // U1000

func main() {
	m := map[string]int{"a": 1}
	n, err := find(m, "a")
	n, err = find(m, "b") // SA4006 : la première valeur de n n'a jamais servi
	if err != nil {
		fmt.Println(err)
	}
	fmt.Println(n)

	if strings.ToLower("Go") == strings.ToLower("GO") { // SA6005 : strings.EqualFold
		fmt.Println("égaux")
	}
	time.Sleep(5)                        // SA1004 : 5 nanosecondes ?
	fmt.Println(fmt.Sprintf("%s", "go")) // S1025, S1038
	_ = os.SEEK_SET                      // SA1019 : déprécié
}
```

Sortie :

```
$ go vet .
$ staticcheck .
main.go:20:6: func unused is unused (U1000)
main.go:24:2: this value of err is never used (SA4006)
main.go:24:2: this value of n is never used (SA4006)
main.go:31:5: should use strings.EqualFold instead (SA6005)
main.go:34:13: sleeping for 5 nanoseconds is probably a bug; be explicit if it isn't (SA1004)
main.go:35:2: should use fmt.Printf instead of fmt.Println(fmt.Sprintf(...)) (but don't forget the newline) (S1038)
main.go:35:14: the argument is already a string, there's no need to use fmt.Sprintf (S1025)
main.go:36:6: os.SEEK_SET has been deprecated since Go 1.7: Use io.SeekStart, io.SeekCurrent, and io.SeekEnd.  (SA1019)
```

### Le piège de la version

Un analyseur est **compilé avec une version de Go** et charge les informations de type produites
par la chaîne installée. Quand on passe à une nouvelle version de Go, un analyseur ancien peut
devenir **incapable de lire le code**. Sur la machine de rédaction, après la mise à jour vers Go
1.27, les deux outils installés précédemment échouaient :

```
$ staticcheck ./...
-: internal error in importing "internal/cpu" (cannot decode "internal/cpu", export data version 4
   is greater than maximum supported version 2); please report an issue (compile)

$ golangci-lint run ./...
Error: can't load config: the Go language version (go1.26) used to build golangci-lint
   is lower than the targeted Go version (1.27)
```

`go version -m $(which staticcheck)` montre avec quelle version de Go un binaire a été construit.
La correction : **réinstaller les outils** après chaque mise à jour de Go (et attendre, au besoin,
qu'ils publient une version compatible). En CI, on fixe la version de chaque outil pour éviter les
surprises — on y revient au niveau 12.

Le programme lit la version de Go inscrite dans son propre binaire : c'est l'information qu'affiche
`go version -m`, et celle qu'il faut regarder pour un analyseur qui refuse de démarrer.

#### Programme complet

```go
package main

import (
	"fmt"
	"go/version"
	"runtime/debug"
)

func main() {
	info, ok := debug.ReadBuildInfo()
	if !ok {
		fmt.Println("pas d'informations de construction")
		return
	}
	fmt.Println("construit avec :", info.GoVersion)
	fmt.Println("module         :", info.Main.Path)
	fmt.Println("1.27 ou plus   :", version.Compare(info.GoVersion, "go1.27") >= 0) // et non une comparaison de chaînes
}
```

Sortie :

```
$ go build -o prog .
$ ./prog
construit avec : go1.27.5
module         : exemple
1.27 ou plus   : true
$ go version -m prog | head -3
prog: go1.27.5
	path	exemple
	mod	exemple	(devel)	
$ go version
go version go1.27.5 linux/amd64
```

### `golangci-lint`

Un exécutable qui lance en parallèle des dizaines de linters, avec une configuration unique
(`.golangci.yml`) et un cache. C'est l'outil le plus répandu dans les projets open source. Le
danger est d'activer **tous** les linters : des centaines d'avertissements de style, contradictoires
entre eux, que l'équipe finit par ignorer — y compris les vrais.

Une configuration raisonnable de départ :

```yaml
# .golangci.yml
version: "2"
linters:
  default: standard        # govet, errcheck, staticcheck, unused, ineffassign
  enable:
    - revive               # style, successeur de golint
    - gosec                # problèmes de sécurité courants
    - errorlint            # comparaisons d'erreurs sans errors.Is / errors.As
    - bodyclose            # corps de réponse HTTP non fermés (niveau 7)
```

On **ajoute** un linter quand un type de bug est revenu deux fois, pas avant.

#### Programme complet

```
# Fichier : .golangci.yml
version: "2"
linters:
  default: standard
  enable:
    - errorlint
```

```go
// Fichier : main.go
package main

import (
	"errors"
	"fmt"
	"io/fs"
	"os"
)

func size(path string) (int64, error) {
	f, err := os.Open(path)
	if err != nil {
		return 0, fmt.Errorf("size : %v", err) // errorlint : %w
	}
	defer f.Close() // errcheck
	st, err := f.Stat()
	return st.Size(), err
}

func main() {
	os.Remove("absent.txt") // errcheck
	_, err := size("absent.txt")
	if err == fs.ErrNotExist { // errorlint : errors.Is
		fmt.Println("jamais affiché : l'erreur est enveloppée")
	}
	fmt.Println(errors.Is(err, fs.ErrNotExist)) // false : %v a perdu la cause
}
```

Sortie :

```
$ go vet .
$ golangci-lint run --color never .
main.go:15:15: Error return value of `f.Close` is not checked (errcheck)
	defer f.Close() // errcheck
	             ^
main.go:21:11: Error return value of `os.Remove` is not checked (errcheck)
	os.Remove("absent.txt") // errcheck
	         ^
main.go:13:37: non-wrapping format verb for fmt.Errorf. Use `%w` to format errors (errorlint)
		return 0, fmt.Errorf("size : %v", err) // errorlint : %w
		                                  ^
main.go:23:5: comparing with == will fail on wrapped errors. Use errors.Is to check for a specific error (errorlint)
	if err == fs.ErrNotExist { // errorlint : errors.Is
	   ^
4 issues:
* errcheck: 2
* errorlint: 2
```

### `govulncheck`

```bash
go install golang.org/x/vuln/cmd/govulncheck@latest
govulncheck ./...
```

Il compare les dépendances du module (et la bibliothèque standard de la version de Go utilisée) à
la base officielle des vulnérabilités Go, **puis** analyse le graphe d'appels : il ne signale une
vulnérabilité que si le code vulnérable est **effectivement appelé**. C'est ce qui le rend
utilisable au quotidien, là où un scanner de dépendances classique noie l'équipe sous des alertes
sans rapport. À lancer en CI, et avant chaque version. Le niveau 12 (leçon 8) y revient.

Le module dépend exprès d'une version ancienne de `golang.org/x/text`, qui contient des vulnérabilités connues. Seule
celle que le programme **atteint** est détaillée. Le réseau est nécessaire (module et base des vulnérabilités).

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require golang.org/x/text v0.3.5
```

```go
// Fichier : main.go
package main

import (
	"fmt"

	"golang.org/x/text/language"
)

func main() {
	tag, err := language.Parse("fr-CH")
	fmt.Println(tag, err)
}
```

Sortie :

```
$ go mod tidy 2> /dev/null
$ go run .
fr-CH <nil>
$ govulncheck .
/bin/sh: 1: govulncheck: not found
```

### Ignorer un avertissement

Tous les outils permettent de faire taire une alerte précise :

```go
//nolint:errcheck // l'erreur de Close en lecture n'apporte rien (N4 L7)
defer f.Close()
```

La règle : **toujours avec une justification**, et sur la ligne concernée, jamais sur tout un
fichier. Un `//nolint` sans raison est refusé en revue.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"os"
)

func head(path string, n int64) (string, error) {
	f, err := os.Open(path)
	if err != nil {
		return "", err
	}
	//nolint:errcheck // l'erreur de Close en lecture n'apporte rien
	defer f.Close()
	b, err := io.ReadAll(io.LimitReader(f, n))
	return string(b), err
}

func main() {
	s, err := head("go.mod", 14)
	fmt.Println(s, err)
	os.Remove("absent.txt") // pas de justification : l'avertissement reste
}
```

Sortie :

```
$ golangci-lint run --color never .
main.go:23:11: Error return value of `os.Remove` is not checked (errcheck)
	os.Remove("absent.txt") // pas de justification : l'avertissement reste
	         ^
1 issues:
* errcheck: 1
$ go run .
module exemple <nil>
```

### Où les lancer

| Moment | Outils |
|---|---|
| à chaque sauvegarde (éditeur, `gopls`) | `gofmt`, `go vet`, diagnostics `staticcheck` |
| avant chaque commit | `go vet ./...`, `go test -race ./...` |
| en CI, sur chaque *pull request* | tout : `gofmt -l`, `vet`, `golangci-lint`, `go test -race`, `govulncheck` |
| ponctuellement | `go fix -diff` (après une mise à jour de Go), fuzzing long |

Un petit programme qui enchaîne les contrôles d'avant commit et s'arrête au premier échec. Il remplace ici un
`Makefile`, pour rester en Go ; `os/exec` lance une commande externe.

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"os/exec"
)

func main() {
	checks := [][]string{
		{"gofmt", "-l", "."},
		{"go", "vet", "./..."},
		{"go", "test", "./..."},
	}
	for _, c := range checks {
		out, err := exec.Command(c[0], c[1:]...).CombinedOutput()
		if err != nil || c[0] == "gofmt" && len(out) > 0 { // gofmt -l liste, sans échouer
			fmt.Printf("ÉCHEC %v : %v\n%s", c, err, out)
			os.Exit(1)
		}
		fmt.Println("ok   ", c)
	}
}
```

Sortie :

```
$ go run .
ok    [gofmt -l .]
ok    [go vet ./...]
ok    [go test ./...]
```

## Exemple

Un fichier qui « marche » sur le cas nominal :

```go
package main

import (
	"fmt"
	"os"
	"sort"
	"strings"
)

type Config struct{ Name string }

func load(path string) (*Config, error) {
	f, err := os.Open(path)
	if err != nil {
		return nil, err
	}
	data := make([]byte, 100)
	f.Read(data)
	return &Config{Name: strings.Title(string(data))}, nil
}

func contains(xs []string, v string) bool {
	for _, x := range xs {
		if x == v {
			return true
		}
	}
	return false
}

func main() {
	cfg, err := load("app.conf")
	fmt.Printf("%d\n", cfg.Name)
	if err != nil {
		fmt.Println("erreur")
	}
	keys := []string{"b", "a"}
	sort.Strings(keys)
	for i := 0; i < len(keys); i++ {
		fmt.Println(keys[i], contains(keys, "a"))
	}
	var m interface{} = cfg
	_ = m
}
```

`go vet ./...` :

```
app.go:33:14: fmt.Printf format %d has arg cfg.Name of wrong type string
```

`go fix -diff ./...` (extrait) :

```diff
 func contains(xs []string, v string) bool {
-	for _, x := range xs {
-		if x == v {
-			return true
-		}
-	}
-	return false
+	return slices.Contains(xs, v)
 }
…
-	for i := 0; i < len(keys); i++ {
+	for i := range keys {
…
-	var m interface{} = cfg
+	var m any = cfg
```

## Explication du code

| Ligne | Trouvé par | Problème |
|---|---|---|
| `fmt.Printf("%d\n", cfg.Name)` | **`go vet`** | verbe `%d` pour une chaîne |
| `cfg.Name` **avant** `if err != nil` | **aucun outil de cette leçon** ; un test oui | si le fichier est absent, `cfg` est nil : panique. L'erreur doit être testée **avant** d'utiliser le résultat (N1 L10). |
| `f.Read(data)` | `errcheck` (dans `golangci-lint`) | résultat et erreur ignorés ; et un seul `Read` ne lit pas forcément tout (N4 L5) |
| `os.Open` sans `Close` | une revue humaine | fuite de descripteur |
| `strings.Title` | `staticcheck` (`SA1019`) | fonction dépréciée (N4 L1) |
| `make([]byte, 100)` puis `string(data)` | une revue humaine | les octets nuls restants finissent dans le nom |
| boucle de `contains` | **`go fix`** (`slicescontains`) | à remplacer par `slices.Contains` |
| `for i := 0; i < len(keys); i++` | **`go fix`** (`rangeint`) | forme moderne `for i := range keys` |
| `interface{}` | **`go fix`** (`any`) | |

Le tableau dit l'essentiel : les outils trouvent **une partie** des problèmes, chacun la sienne.
Le plus grave (la panique sur `cfg` nil) n'est trouvé que par un **test** du cas d'erreur. Les
outils ne remplacent ni les tests ni la revue ; ils les libèrent de ce qui peut être automatisé.

## Erreurs fréquentes

1. **Ne lancer que `go build`** : il compile, donc « ça marche ».
2. **Activer tous les linters** de `golangci-lint` et ignorer ensuite la masse d'avertissements.
3. **`//nolint` sans justification**, ou sur un fichier entier.
4. **Oublier de réinstaller les outils** après une mise à jour de Go.
5. **Appliquer `go fix` sans relire le diff** dans un gros projet (une correction peut changer un
   comportement, et un commit de 2 000 lignes mélangé à une fonctionnalité est irrelisible).
6. **Ne pas fixer les versions des outils en CI** : une nouvelle version d'un linter casse la CI
   un lundi matin.
7. **Prendre un outil vert pour une preuve de qualité.**

Tous les outils sont satisfaits, et la fonction est fausse : seul un test le montre.

#### Programme complet

```go
// Fichier : leap.go
// Package leap dit si une année est bissextile.
package leap

// IsLeap reports whether year is a leap year.
func IsLeap(year int) bool { return year%4 == 0 } // oublie les siècles
```

```go
// Fichier : leap_test.go
package leap

import "testing"

func TestIsLeap(t *testing.T) {
	for year, want := range map[int]bool{2024: true, 2025: false, 2000: true, 1900: false} {
		if got := IsLeap(year); got != want {
			t.Errorf("IsLeap(%d) = %v, attendu %v", year, got, want)
		}
	}
}
```

Sortie :

```
$ go vet .
$ staticcheck .
$ golangci-lint run --color never .
0 issues.
$ go test .
--- FAIL: TestIsLeap (0.00s)
    leap_test.go:8: IsLeap(1900) = true, attendu false
FAIL
FAIL	exemple	0.002s
FAIL
```

## Bonnes pratiques Go

- `go vet` silencieux, toujours.
- `go fix -diff` après chaque mise à jour de Go, appliqué dans un commit **dédié**.
- `golangci-lint` avec une configuration minimale, enrichie au besoin.
- `govulncheck` en CI et avant chaque version.
- Réinstaller (ou mettre à jour) les outils à chaque changement de version de Go ; versions fixées en CI.
- `//nolint:linter // raison`, sur la ligne, et rien d'autre.

La directive `//go:fix inline`, du côté de l'auteur du paquet : l'ancienne fonction reste, et `go fix` migre les
appels.

#### Programme complet

```go
// Fichier : mail/mail.go
// Package mail prépare des messages.
package mail

// Options règle l'envoi.
type Options struct{ Retries int }

// Compose met un message en forme.
func Compose(to string, o Options) string {
	if o.Retries > 0 {
		return to + " (avec reprise)"
	}
	return to
}

// Prepare met un message en forme, sans reprise.
//
// Deprecated: utiliser [Compose].
//
//go:fix inline
func Prepare(to string) string { return Compose(to, Options{}) }
```

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple/mail"
)

func main() {
	fmt.Println(mail.Prepare("ada@exemple.com"))
}
```

Sortie :

```
$ go vet ./...
$ staticcheck ./...
$ go fix -diff ./...
--- …/main.go (old)
+++ …/main.go (new)
@@ -7,5 +7,5 @@
 )
 
 func main() {
-	fmt.Println(mail.Prepare("ada@exemple.com"))
+	fmt.Println(mail.Compose("ada@exemple.com", mail.Options{}))
 }
$ go run .
ada@exemple.com
```

## Ce que je dois retenir

- `go vet` : constructions suspectes, presque toujours de vraies erreurs ; lancé en partie par `go test`.
- `go fix` (Go 1.26+) : modernisateurs à correction automatique ; `-diff` pour voir ; `//go:fix inline` pour migrer une API.
- `staticcheck` : bugs probables et API dépréciées ; `golangci-lint` : agrégateur configurable.
- `govulncheck` : vulnérabilités **réellement atteintes** par le code.
- Un analyseur compilé avec une version de Go plus ancienne peut ne plus fonctionner : réinstaller.
- Les outils complètent les tests et la revue ; ils ne les remplacent pas.

---

➡️ [Exercices](exercices.md)
