# Leçon 1 — Le paquet `testing`

> Go a un outil de test **intégré** : pas de framework à choisir, pas de bibliothèque
> d'assertions, pas de fichier de configuration. Un fichier `_test.go`, une fonction
> `TestXxx(t *testing.T)`, et `go test`. Cette sobriété est voulue — et elle surprend ceux qui
> viennent d'écosystèmes où le test est une affaire de framework. Cette leçon pose les bases
> que tout le niveau utilise.

## Objectifs

1. Écrire un test, le lancer, lire sa sortie.
2. Choisir entre `t.Error` et `t.Fatal`, et écrire un bon message d'échec.
3. Utiliser `t.Run`, `t.Helper`, `t.Cleanup`, `t.TempDir`, `t.Setenv`, `t.Context`.
4. Connaître les options de `go test` utilisées au quotidien.

## Explication

### Les conventions

- Les tests vivent dans des fichiers **`xxx_test.go`**, à côté du code testé. Ils ne sont pas
  compilés dans le binaire final.
- Une fonction de test s'appelle **`TestXxx`** (majuscule après `Test`) et prend un unique
  paramètre `t *testing.T`.
- `go test` compile le paquet **avec** ses fichiers de test et exécute toutes les `TestXxx`.

```go
// slug.go
package slug
…

// slug_test.go
package slug

import "testing"

func TestSlugLowercases(t *testing.T) {
	got := Slug("Bonjour")
	want := "bonjour"
	if got != want {
		t.Errorf("Slug(%q) = %q, attendu %q", "Bonjour", got, want)
	}
}
```

Il n'y a pas de fonction `assertEqual` : on écrit un `if`, et on dit ce qui ne va pas. C'est
un choix assumé de l'équipe Go : le test est du **code ordinaire**, qu'on lit sans connaître un
DSL, et le message d'échec est écrit par quelqu'un qui sait ce qui compte.

Un programme de test n'a pas de fonction `main` : `go test` en fabrique une, qui appelle les `TestXxx`
trouvées. Une fonction `Testxxx` (minuscule après `Test`) n'est pas un test ; `go vet` la signale.

#### Programme complet

```go
// Fichier : slug.go
// Package slug met du texte sous une forme utilisable dans une adresse.
package slug

import "strings"

// Slug met s en minuscules et remplace les espaces par des tirets.
func Slug(s string) string {
	return strings.Join(strings.Fields(strings.ToLower(s)), "-")
}
```

```go
// Fichier : slug_test.go
package slug

import "testing"

func TestSlugLowercases(t *testing.T) {
	got := Slug("Bonjour")
	want := "bonjour"
	if got != want {
		t.Errorf("Slug(%q) = %q, attendu %q", "Bonjour", got, want)
	}
}

func TestSlugSpaces(t *testing.T) {
	if got, want := Slug(" le  Monde "), "le-monde"; got != want {
		t.Errorf("Slug(%q) = %q, attendu %q", " le  Monde ", got, want)
	}
}

// Pas un test : le nom ne commence pas par Test. Une fonction utilitaire ordinaire.
func helper() string { return "jamais appelée par go test" }

var _ = helper
```

Sortie :

```
$ go test -v .
=== RUN   TestSlugLowercases
--- PASS: TestSlugLowercases (0.00s)
=== RUN   TestSlugSpaces
--- PASS: TestSlugSpaces (0.00s)
PASS
ok  	exemple	(cached)
```

### Le message d'échec

Un bon message permet de comprendre l'échec **sans ouvrir le fichier de test**. La convention de
la bibliothèque standard :

```
Fonction(entrées) = obtenu, attendu valeur
```

```go
t.Errorf("Slug(%q) = %q, attendu %q", in, got, want)
// slug_test.go:12: Slug("Bonjour") = "Bonjour", attendu "bonjour"
```

Toujours **obtenu avant attendu**, toujours l'entrée, `%q` pour les chaînes (on voit les espaces
et les caractères invisibles — l'erreur récurrente « je n'ai pas vu l'espace final »).

Le même défaut (une espace finale oubliée), signalé par trois messages : un seul permet de comprendre.

#### Programme complet

```go
// Fichier : slug.go
package slug

import "strings"

// Slug est volontairement fausse : l'espace finale n'est pas retirée.
func Slug(s string) string { return strings.ToLower(s) }
```

```go
// Fichier : slug_test.go
package slug

import "testing"

func TestMessages(t *testing.T) {
	const in, want = "Bonjour ", "bonjour"
	got := Slug(in)
	if got != want {
		t.Error("mauvais résultat")                          // quoi ? pour quelle entrée ?
		t.Errorf("Slug(%v) = %v, attendu %v", in, got, want) // l'espace est invisible
		t.Errorf("Slug(%q) = %q, attendu %q", in, got, want) // tout est là
	}
}
```

Sortie :

```
$ go test .
--- FAIL: TestMessages (0.00s)
    slug_test.go:9: mauvais résultat
    slug_test.go:10: Slug(Bonjour ) = bonjour , attendu bonjour
    slug_test.go:11: Slug("Bonjour ") = "bonjour ", attendu "bonjour"
FAIL
FAIL	exemple	0.007s
FAIL
```

### `Error` ou `Fatal`

| Méthode | Effet |
|---|---|
| `t.Error`, `t.Errorf` | signale l'échec et **continue** le test |
| `t.Fatal`, `t.Fatalf` | signale l'échec et **arrête** ce test immédiatement |
| `t.Log`, `t.Logf` | message affiché seulement en cas d'échec ou avec `-v` |
| `t.Skip`, `t.Skipf` | ignore le test (avec une raison) |

Règle : `Fatal` quand la suite du test **n'a plus de sens** (le fichier n'a pas pu être ouvert,
la valeur est nil et on va la déréférencer) ; `Error` dans tous les autres cas, pour voir
**tous** les problèmes en une seule exécution.

```go
cfg, err := Load(path)
if err != nil {
	t.Fatalf("Load(%q) : %v", path, err)   // inutile de vérifier les champs de cfg
}
if cfg.Port != 8080 {
	t.Errorf("Port = %d, attendu 8080", cfg.Port)
}
if cfg.Debug {
	t.Error("Debug = true, attendu false")  // on veut aussi voir cette erreur-là
}
```

`Fatal` arrête le **test courant** (via `runtime.Goexit`), pas les autres. Et il ne doit être
appelé que depuis la goroutine du test (niveau 6).

#### Programme complet

```go
// Fichier : config.go
package config

import "errors"

type Config struct {
	Port  int
	Debug bool
}

// Load rend une configuration fausse, ou une erreur : de quoi observer les échecs.
func Load(path string) (*Config, error) {
	if path == "" {
		return nil, errors.New("chemin vide")
	}
	return &Config{Port: 80, Debug: true}, nil
}
```

```go
// Fichier : config_test.go
package config

import "testing"

func TestErrorContinues(t *testing.T) {
	cfg, err := Load("app.conf")
	if err != nil {
		t.Fatalf("Load : %v", err)
	}
	t.Logf("cfg = %+v", *cfg) // affiché : le test échoue (et -v est présent)
	if cfg.Port != 8080 {
		t.Errorf("Port = %d, attendu 8080", cfg.Port)
	}
	if cfg.Debug {
		t.Error("Debug = true, attendu false") // signalé aussi
	}
}

func TestFatalStops(t *testing.T) {
	cfg, err := Load("")
	if err != nil {
		t.Fatalf("Load(%q) : %v", "", err)
	}
	t.Log(cfg.Port) // jamais atteint : cfg vaut nil, cette ligne paniquerait
}

func TestSkipped(t *testing.T) {
	t.Skip("demande une base de données")
}

func TestStillRuns(t *testing.T) {
	t.Log("le Fatal d'un autre test n'empêche pas celui-ci")
}
```

Sortie :

```
$ go test -v .
=== RUN   TestErrorContinues
    config_test.go:10: cfg = {Port:80 Debug:true}
    config_test.go:12: Port = 80, attendu 8080
    config_test.go:15: Debug = true, attendu false
--- FAIL: TestErrorContinues (0.00s)
=== RUN   TestFatalStops
    config_test.go:22: Load("") : chemin vide
--- FAIL: TestFatalStops (0.00s)
=== RUN   TestSkipped
    config_test.go:28: demande une base de données
--- SKIP: TestSkipped (0.00s)
=== RUN   TestStillRuns
    config_test.go:32: le Fatal d'un autre test n'empêche pas celui-ci
--- PASS: TestStillRuns (0.00s)
FAIL
FAIL	exemple	0.003s
FAIL
```

### Les sous-tests : `t.Run`

```go
func TestSlug(t *testing.T) {
	t.Run("minuscules", func(t *testing.T) { … })
	t.Run("accents", func(t *testing.T) { … })
}
```

Chaque sous-test a un nom (`TestSlug/accents`), réussit ou échoue indépendamment, et peut être
lancé seul : `go test -run 'TestSlug/accents'`. Un `t.Fatal` dans un sous-test n'arrête que
lui. C'est la base du patron de la leçon 2.

#### Programme complet

```go
// Fichier : slug.go
package slug

import "strings"

func Slug(s string) string {
	return strings.NewReplacer("é", "e", "è", "e").Replace(strings.ToLower(s))
}
```

```go
// Fichier : slug_test.go
package slug

import "testing"

func TestSlug(t *testing.T) {
	t.Run("minuscules", func(t *testing.T) {
		if got := Slug("ABC"); got != "abc" {
			t.Errorf("Slug(%q) = %q, attendu %q", "ABC", got, "abc")
		}
	})
	t.Run("cédille", func(t *testing.T) {
		if got := Slug("ça"); got != "ca" {
			t.Fatalf("Slug(%q) = %q, attendu %q", "ça", got, "ca") // n'arrête que ce sous-test
		}
	})
	t.Run("accents", func(t *testing.T) {
		if got := Slug("Été"); got != "ete" {
			t.Errorf("Slug(%q) = %q, attendu %q", "Été", got, "ete")
		}
	})
}
```

Sortie :

```
$ go test -v .
=== RUN   TestSlug
=== RUN   TestSlug/minuscules
=== RUN   TestSlug/cédille
    slug_test.go:13: Slug("ça") = "ça", attendu "ca"
=== RUN   TestSlug/accents
--- FAIL: TestSlug (0.00s)
    --- PASS: TestSlug/minuscules (0.00s)
    --- FAIL: TestSlug/cédille (0.00s)
    --- PASS: TestSlug/accents (0.00s)
FAIL
FAIL	exemple	0.004s
FAIL
$ go test -v -run TestSlug/accents .
=== RUN   TestSlug
=== RUN   TestSlug/accents
--- PASS: TestSlug (0.00s)
    --- PASS: TestSlug/accents (0.00s)
PASS
ok  	exemple	(cached)
```

### `t.Helper`

Une fonction utilitaire qui appelle `t.Errorf` ferait pointer l'échec sur **sa** ligne, pas sur
celle du test qui l'appelle. `t.Helper()` corrige cela :

```go
func assertSlug(t *testing.T, in, want string) {
	t.Helper()                     // l'échec sera rapporté à la ligne de l'APPELANT
	if got := Slug(in); got != want {
		t.Errorf("Slug(%q) = %q, attendu %q", in, got, want)
	}
}
```

#### Programme complet

```go
package double

import "testing"

func double(n int) int { return n + n + 1 } // faux exprès

func checkWithout(t *testing.T, in, want int) {
	if got := double(in); got != want {
		t.Errorf("sans Helper : double(%d) = %d, attendu %d", in, got, want) // ligne 9
	}
}

func checkWith(t *testing.T, in, want int) {
	t.Helper()
	if got := double(in); got != want {
		t.Errorf("avec Helper : double(%d) = %d, attendu %d", in, got, want)
	}
}

func TestDouble(t *testing.T) {
	checkWithout(t, 1, 2)
	checkWithout(t, 2, 4)
	checkWith(t, 1, 2) // ligne 23
	checkWith(t, 2, 4) // ligne 24
}
```

Sortie :

```
$ go test .
--- FAIL: TestDouble (0.00s)
    double_test.go:9: sans Helper : double(1) = 3, attendu 2
    double_test.go:9: sans Helper : double(2) = 5, attendu 4
    double_test.go:23: avec Helper : double(1) = 3, attendu 2
    double_test.go:24: avec Helper : double(2) = 5, attendu 4
FAIL
FAIL	exemple	0.009s
FAIL
```

### Ressources : `t.TempDir`, `t.Cleanup`, `t.Setenv`, `t.Context`

```go
dir := t.TempDir()                       // répertoire unique, SUPPRIMÉ à la fin du test
t.Setenv("TODO_FILE", filepath.Join(dir, "t.json"))   // restauré à la fin du test
t.Cleanup(func() { srv.Close() })        // exécuté à la fin, comme un defer, en ordre LIFO
ctx := t.Context()                       // Go 1.24 : annulé juste avant les Cleanup (niveau 6)
```

`t.Cleanup` diffère d'un `defer` sur un point : il peut être enregistré **dans une fonction
utilitaire** et s'exécutera à la fin du **test**, pas à la fin de la fonction utilitaire. Une
fonction `newTestServer(t)` peut ainsi se charger de son propre nettoyage.

#### Programme complet

```go
package resources

import (
	"context"
	"os"
	"path/filepath"
	"testing"
)

// newFile prépare un fichier et se charge de son propre nettoyage.
func newFile(t *testing.T, name string) *os.File {
	t.Helper()
	f, err := os.Create(filepath.Join(t.TempDir(), name))
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() {
		t.Logf("fermeture de %s", name) // à la fin du TEST, pas de newFile
		f.Close()
	})
	return f
}

func TestResources(t *testing.T) {
	var dir string
	var ctx context.Context // niveau 6
	t.Run("pendant", func(t *testing.T) {
		dir = t.TempDir()
		ctx = t.Context()
		t.Setenv("APP_FILE", filepath.Join(dir, "t.json"))

		a, b := newFile(t, "a"), newFile(t, "b")
		if _, err := a.WriteString("encore ouvert"); err != nil {
			t.Error(err)
		}
		defer t.Log("defer du test, avant les Cleanup")
		t.Log(filepath.Base(b.Name()), filepath.Base(os.Getenv("APP_FILE")), "annulé :", ctx.Err())
	})

	_, err := os.Stat(dir)
	t.Log("répertoire supprimé :", os.IsNotExist(err))
	t.Logf("APP_FILE = %q", os.Getenv("APP_FILE"))
	t.Log("contexte :", ctx.Err())
}
```

Sortie :

```
$ go test -v .
=== RUN   TestResources
=== RUN   TestResources/pendant
    resources_test.go:37: b t.json annulé : <nil>
    resources_test.go:38: defer du test, avant les Cleanup
    resources_test.go:18: fermeture de b
    resources_test.go:18: fermeture de a
=== NAME  TestResources
    resources_test.go:41: répertoire supprimé : true
    resources_test.go:42: APP_FILE = ""
    resources_test.go:43: contexte : context canceled
--- PASS: TestResources (0.00s)
    --- PASS: TestResources/pendant (0.00s)
PASS
ok  	exemple	(cached)
```

### Tests de paquet et tests externes

Le fichier de test peut déclarer :

- `package slug` — même paquet : accès aux identifiants **non exportés** (tests « boîte blanche ») ;
- `package slug_test` — paquet **externe** (la seule exception à la règle « un répertoire = un
  paquet », vue au niveau 1) : on teste l'API **publique**, comme un utilisateur.

Préférer `package xxx_test` pour l'API publique : si un test externe est difficile à écrire,
l'API est difficile à utiliser. Les deux peuvent coexister dans le même répertoire.

#### Programme complet

```go
// Fichier : temp.go
// Package temp convertit des températures.
package temp

// Fahrenheit convertit des degrés Celsius.
func Fahrenheit(c float64) float64 { return scale(c) + 32 }

func scale(c float64) float64 { return c * 9 / 5 }
```

```go
// Fichier : temp_internal_test.go
package temp // même paquet : scale est accessible

import "testing"

func TestScale(t *testing.T) {
	if got := scale(100); got != 180 {
		t.Errorf("scale(100) = %v, attendu 180", got)
	}
}
```

```go
// Fichier : temp_test.go
package temp_test // paquet externe : il faut importer temp

import (
	"testing"

	"exemple"
)

func TestFahrenheit(t *testing.T) {
	if got := temp.Fahrenheit(100); got != 212 {
		t.Errorf("Fahrenheit(100) = %v, attendu 212", got)
	}
	// temp.scale(100) // ERREUR : name scale not exported by package temp
}
```

Sortie :

```
$ go test -v .
=== RUN   TestScale
--- PASS: TestScale (0.00s)
=== RUN   TestFahrenheit
--- PASS: TestFahrenheit (0.00s)
PASS
ok  	exemple	0.005s
```

### `go test` au quotidien

| Commande | Effet |
|---|---|
| `go test ./...` | tous les paquets du module |
| `go test -v` | affiche chaque test et les `t.Log` |
| `go test -run 'Slug/accents'` | filtre par expression régulière (sur `/`-séparés) |
| `go test -count=1` | désactive le **cache** des résultats |
| `go test -race` | active le détecteur de *data races* (niveau 6) |
| `go test -short` | `testing.Short()` rend `true` : sauter les tests lents |
| `go test -failfast` | s'arrête au premier test en échec |
| `go test -shuffle=on` | ordre aléatoire : révèle les tests qui dépendent les uns des autres |

**Le cache** : `go test ./...` ne relance pas un paquet dont ni le code ni les tests n'ont
changé, et affiche `(cached)`. L'outil suit aussi les fichiers du module ouverts par le test et
les variables d'environnement qu'il consulte : s'ils changent, le test est relancé. En revanche,
il ne voit pas ce qui se trouve hors du module (un service distant, une base de données) :
`-count=1` force l'exécution. Ce cache ne sert que si l'on nomme des paquets (`./...`, `.`) ;
`go test` sans argument exécute toujours les tests.

Avant les tests, `go test` lance un sous-ensemble de `go vet`. Depuis Go 1.27, il comprend
l'analyseur `stdversion`, qui signale l'usage d'une API plus récente que la version déclarée dans `go.mod`.

#### Programme complet

```go
package calc

import (
	"os"
	"testing"
)

func TestFast(t *testing.T) {}

func TestSlow(t *testing.T) {
	if testing.Short() {
		t.Skip("lent : sauté avec -short")
	}
}

// N'échoue que si la variable d'environnement BAD est définie.
func TestBad(t *testing.T) {
	if os.Getenv("BAD") != "" {
		t.Error("échec volontaire")
	}
}

func TestAfter(t *testing.T) {} // pas exécuté si TestBad échoue, avec -failfast
```

Sortie :

```
$ go test .
ok  	exemple	(cached)
$ go test .
ok  	exemple	(cached)
$ go test -count=1 .
ok  	exemple	0.005s
$ go test -count=1 -v -short -run 'Fast|Slow' .
=== RUN   TestFast
--- PASS: TestFast (0.00s)
=== RUN   TestSlow
    calc_test.go:12: lent : sauté avec -short
--- SKIP: TestSlow (0.00s)
PASS
ok  	exemple	0.005s
$ go test -run Nothing .
ok  	exemple	(cached) [no tests to run]
$ BAD=1 go test -failfast -v -run 'Bad|After' .
=== RUN   TestBad
    calc_test.go:19: échec volontaire
--- FAIL: TestBad (0.00s)
FAIL
FAIL	exemple	0.002s
FAIL
```

### Ce qu'on teste

- Le **comportement observable** (entrées → sorties, effets), pas l'implémentation : un test qui
  casse à chaque refactorisation sans changement de comportement est un fardeau.
- Les **cas limites** : vide, un seul élément, valeurs extrêmes, Unicode, erreurs.
- Chaque **bug corrigé** : d'abord un test qui le reproduit (et échoue), puis la correction.

La fonction ci-dessous a eu un bug : `Average(nil)` divisait par zéro et rendait `NaN`. Le dernier test le
reproduit ; il échouait avant la correction, et empêche le bug de revenir.

#### Programme complet

```go
// Fichier : average.go
package average

// Average rend la moyenne de xs, ou 0, false si xs est vide.
func Average(xs []float64) (float64, bool) {
	if len(xs) == 0 {
		return 0, false
	}
	var sum float64
	for _, x := range xs {
		sum += x
	}
	return sum / float64(len(xs)), true
}
```

```go
// Fichier : average_test.go
package average_test

import (
	"slices"
	"testing"

	"exemple"
)

func check(t *testing.T, in []float64, want float64, wantOK bool) {
	t.Helper()
	if got, ok := average.Average(in); got != want || ok != wantOK {
		t.Errorf("Average(%v) = %v, %v ; attendu %v, %v", in, got, ok, want, wantOK)
	}
}

func TestAverage(t *testing.T) {
	check(t, []float64{1, 2, 6}, 3, true)
	check(t, []float64{5}, 5, true)     // un seul élément
	check(t, []float64{-1, 1}, 0, true) // résultat nul, mais valide
}

// Un effet observable : l'argument ne doit pas être modifié.
func TestAverageKeepsInput(t *testing.T) {
	in := []float64{3, 1, 2}
	average.Average(in)
	if want := []float64{3, 1, 2}; !slices.Equal(in, want) {
		t.Errorf("argument modifié : %v, attendu %v", in, want)
	}
}

// Test de non-régression : Average(nil) rendait NaN.
func TestAverageEmpty(t *testing.T) {
	check(t, nil, 0, false)
	check(t, []float64{}, 0, false)
}
```

Sortie :

```
$ go test -v .
=== RUN   TestAverage
--- PASS: TestAverage (0.00s)
=== RUN   TestAverageKeepsInput
--- PASS: TestAverageKeepsInput (0.00s)
=== RUN   TestAverageEmpty
--- PASS: TestAverageEmpty (0.00s)
PASS
ok  	exemple	(cached)
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : wordcount/wordcount.go
// Package wordcount compte les mots d'un texte.
package wordcount

import (
	"bufio"
	"io"
	"os"
	"strings"
	"unicode"
)

// Count rend le nombre d'occurrences de chaque mot, en minuscules,
// ponctuation retirée aux bords.
func Count(r io.Reader) (map[string]int, error) {
	counts := map[string]int{}
	sc := bufio.NewScanner(r)
	sc.Split(bufio.ScanWords)
	for sc.Scan() {
		w := strings.ToLower(strings.TrimFunc(sc.Text(), unicode.IsPunct))
		if w != "" {
			counts[w]++
		}
	}
	return counts, sc.Err()
}

// CountFile applique Count au contenu d'un fichier.
func CountFile(path string) (map[string]int, error) {
	f, err := os.Open(path)
	if err != nil {
		return nil, err
	}
	defer f.Close()
	return Count(f)
}
```

```go
// Fichier : wordcount/wordcount_test.go
package wordcount_test

import (
	"errors"
	"io/fs"
	"os"
	"path/filepath"
	"strings"
	"testing"

	"exemple/wordcount"
)

// assertCount vérifie un mot ; t.Helper fait pointer l'échec sur l'appelant.
func assertCount(t *testing.T, got map[string]int, word string, want int) {
	t.Helper()
	if got[word] != want {
		t.Errorf("count[%q] = %d, attendu %d", word, got[word], want)
	}
}

func TestCount(t *testing.T) {
	t.Run("casse et ponctuation", func(t *testing.T) {
		got, err := wordcount.Count(strings.NewReader("Le chat, le CHAT ; le chien."))
		if err != nil {
			t.Fatalf("Count : erreur inattendue %v", err)
		}
		assertCount(t, got, "le", 3)
		assertCount(t, got, "chat", 2)
		assertCount(t, got, "chien", 1)
	})

	t.Run("texte vide", func(t *testing.T) {
		got, err := wordcount.Count(strings.NewReader(""))
		if err != nil {
			t.Fatalf("Count : %v", err)
		}
		if len(got) != 0 {
			t.Errorf("Count(\"\") = %v, attendu une map vide", got)
		}
	})

	t.Run("ponctuation seule", func(t *testing.T) {
		got, _ := wordcount.Count(strings.NewReader("... ! ?"))
		if len(got) != 0 {
			t.Errorf("Count(%q) = %v, attendu une map vide", "... ! ?", got)
		}
	})
}

func TestCountFile(t *testing.T) {
	dir := t.TempDir() // supprimé automatiquement à la fin du test
	path := filepath.Join(dir, "texte.txt")
	if err := os.WriteFile(path, []byte("été été hiver"), 0o644); err != nil {
		t.Fatal(err)
	}

	got, err := wordcount.CountFile(path)
	if err != nil {
		t.Fatalf("CountFile(%q) : %v", path, err)
	}
	assertCount(t, got, "été", 2)

	_, err = wordcount.CountFile(filepath.Join(dir, "absent.txt"))
	if !errors.Is(err, fs.ErrNotExist) {
		t.Errorf("CountFile(absent) : erreur = %v, attendu fs.ErrNotExist", err)
	}
}
```

Sortie de `go test -v ./...` :

```
=== RUN   TestCount
=== RUN   TestCount/casse_et_ponctuation
=== RUN   TestCount/texte_vide
=== RUN   TestCount/ponctuation_seule
--- PASS: TestCount (0.00s)
    --- PASS: TestCount/casse_et_ponctuation (0.00s)
    --- PASS: TestCount/texte_vide (0.00s)
    --- PASS: TestCount/ponctuation_seule (0.00s)
=== RUN   TestCountFile
--- PASS: TestCountFile (0.00s)
PASS
ok  	exemple/wordcount	0.003s
```

Et si l'on **casse** le code (retirer le `strings.ToLower`) :

```
--- FAIL: TestCount (0.00s)
    --- FAIL: TestCount/casse_et_ponctuation (0.00s)
        wordcount_test.go:28: count["le"] = 2, attendu 3
        wordcount_test.go:29: count["chat"] = 1, attendu 2
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `package wordcount_test` | Test **externe** : seule l'API publique est utilisée, via l'import `exemple/wordcount`. |
| `Count(r io.Reader)` | La fonction testable reçoit un `Reader` : le test passe une chaîne, pas un fichier. `CountFile` n'est qu'une fine couche. |
| `t.Fatalf` sur l'erreur | Si `Count` échoue, vérifier les comptes n'a pas de sens. |
| `assertCount` + `t.Helper()` | En cas d'échec, la ligne rapportée (`:28`, `:29`) est celle du test, pas celle de l'utilitaire. |
| `t.Error` dans `assertCount` | Les deux échecs sont rapportés dans la même exécution. |
| Noms de sous-tests | Les espaces deviennent `_` : `TestCount/casse_et_ponctuation`. |
| `t.TempDir()` | Aucun nettoyage à écrire, aucun fichier qui traîne si le test échoue. |
| `errors.Is(err, fs.ErrNotExist)` | On teste la **nature** de l'erreur, jamais son texte. |

## Erreurs fréquentes

1. **Un test qui ne peut pas échouer** : jamais vérifié en cassant le code.
2. **Message sans l'entrée ni l'obtenu** : `t.Error("mauvais résultat")`.
3. **`t.Fatal` partout** : on ne voit qu'un problème à la fois.
4. **Comparer des messages d'erreur** (`err.Error() == "…"`) au lieu de `errors.Is`/`As`.
5. **Des tests qui dépendent les uns des autres** (ordre, état global, fichier partagé).
6. **Des fichiers temporaires créés à la main** et jamais supprimés.
7. **Oublier `t.Helper()`** : les échecs pointent tous la même ligne de l'utilitaire.
8. **Tester l'implémentation** (appels internes, champs privés) plutôt que le comportement.
9. **Croire qu'un test est passé** alors qu'il était `(cached)`.

Le premier test réussit alors que `Abs` est fausse : il ne vérifie rien. Les suivants montrent les erreurs
4 et 5.

#### Programme complet

```go
package abs

import (
	"errors"
	"fmt"
	"io/fs"
	"os"
	"testing"
)

func Abs(n int) int { return n } // fausse pour les négatifs

func TestCannotFail(t *testing.T) { // 1. aucun cas négatif, aucun résultat comparé
	Abs(3)
	_ = Abs(-3)
}

func TestAbs(t *testing.T) {
	if got := Abs(-3); got != 3 {
		t.Errorf("Abs(-3) = %d, attendu 3", got)
	}
}

func open() error {
	_, err := os.Open("absent.txt")
	return fmt.Errorf("lecture : %w", err)
}

func TestErrorKind(t *testing.T) { // 4. le texte dépend du système et du contexte ajouté
	err := open()
	t.Log("texte  :", err.Error() == "open absent.txt: no such file or directory")
	t.Log("nature :", errors.Is(err, fs.ErrNotExist))
}

var state int // 5. état partagé entre deux tests

func TestWritesState(t *testing.T) { state = 42 }

func TestReadsState(t *testing.T) { // réussit après l'autre, échoue seul
	if state != 42 {
		t.Errorf("state = %d, attendu 42", state)
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestCannotFail
--- PASS: TestCannotFail (0.00s)
=== RUN   TestAbs
    abs_test.go:20: Abs(-3) = -3, attendu 3
--- FAIL: TestAbs (0.00s)
=== RUN   TestErrorKind
    abs_test.go:31: texte  : false
    abs_test.go:32: nature : true
--- PASS: TestErrorKind (0.00s)
=== RUN   TestWritesState
--- PASS: TestWritesState (0.00s)
=== RUN   TestReadsState
--- PASS: TestReadsState (0.00s)
FAIL
FAIL	exemple	0.004s
FAIL
$ go test -run TestReadsState .
--- FAIL: TestReadsState (0.00s)
    abs_test.go:41: state = 0, attendu 42
FAIL
FAIL	exemple	0.002s
FAIL
```

## Bonnes pratiques Go

- Un fichier `xxx_test.go` par fichier `xxx.go`, quand c'est naturel.
- `package xxx_test` par défaut ; `package xxx` quand on doit atteindre l'interne.
- Messages `F(entrée) = obtenu, attendu voulu`, avec `%q` pour les chaînes.
- `Error` par défaut, `Fatal` quand la suite n'a plus de sens.
- `t.TempDir`, `t.Setenv`, `t.Cleanup` plutôt que des nettoyages manuels.
- Lancer `go test -race -shuffle=on ./...` avant chaque commit.
- **Casser le code pour voir le test échouer**, au moins une fois.

#### Programme complet

```go
// Fichier : notes.go
// Package notes range une note dans un fichier.
package notes

import (
	"errors"
	"os"
	"strings"
)

// ErrEmpty est rendue pour une note vide.
var ErrEmpty = errors.New("note vide")

// Save écrit note dans path.
func Save(path, note string) error {
	if strings.TrimSpace(note) == "" {
		return ErrEmpty
	}
	return os.WriteFile(path, []byte(note+"\n"), 0o644)
}
```

```go
// Fichier : notes_test.go
package notes_test

import (
	"errors"
	"io/fs"
	"os"
	"path/filepath"
	"testing"

	"exemple"
)

func TestSave(t *testing.T) {
	path := filepath.Join(t.TempDir(), "n.txt")
	if err := notes.Save(path, "du pain"); err != nil {
		t.Fatalf("Save : %v", err) // la suite n'aurait pas de sens
	}
	b, err := os.ReadFile(path)
	if err != nil {
		t.Fatal(err)
	}
	if got, want := string(b), "du pain\n"; got != want {
		t.Errorf("contenu = %q, attendu %q", got, want)
	}
}

func TestSaveEmpty(t *testing.T) {
	path := filepath.Join(t.TempDir(), "n.txt")
	if err := notes.Save(path, "  "); !errors.Is(err, notes.ErrEmpty) {
		t.Errorf("Save(%q) : erreur = %v, attendu %v", "  ", err, notes.ErrEmpty)
	}
	if _, err := os.Stat(path); !errors.Is(err, fs.ErrNotExist) {
		t.Errorf("un fichier a été créé pour une note refusée (Stat : %v)", err)
	}
}
```

Sortie :

```
$ go test -race -shuffle=on .
ok  	exemple	0.005s
```

## Ce que je dois retenir

- `xxx_test.go`, `func TestXxx(t *testing.T)`, `go test ./...`.
- Pas d'assertions : un `if` et un message `obtenu, attendu`.
- `Error` continue, `Fatal` arrête le test courant.
- `t.Run` pour les sous-tests ; `-run 'Test/sous'` pour en lancer un.
- `t.Helper`, `t.TempDir`, `t.Cleanup`, `t.Setenv`, `t.Context`.
- `package xxx_test` teste l'API publique.
- `-count=1` contre le cache, `-race`, `-shuffle=on`.

---

➡️ [Exercices](exercices.md)
