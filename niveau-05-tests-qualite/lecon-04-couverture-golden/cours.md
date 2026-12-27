# Leçon 4 — Couverture et golden files

> Deux outils pour deux questions différentes. La **couverture** répond à « quelles lignes mes
> tests n'exécutent-ils jamais ? » — pas à « mes tests sont-ils bons ? ». Les **golden files**
> répondent à « comment tester une sortie de 200 lignes sans l'écrire dans le code du test ? ».

## Objectifs

1. Mesurer la couverture, la lire ligne par ligne, et savoir ce qu'elle **ne** dit **pas**.
2. Écrire des tests à fichiers de référence (*golden files*) avec un drapeau `-update`.
3. Organiser les données de test dans `testdata/`.

## Explication

### Mesurer la couverture

```bash
go test -cover ./...                          # pourcentage par paquet
go test -coverprofile=cover.out ./...         # profil détaillé
go tool cover -func=cover.out                 # pourcentage par fonction
go tool cover -html=cover.out                 # ouvre le code coloré dans le navigateur
```

La vue HTML colore chaque ligne : **vert** exécutée par au moins un test, **rouge** jamais
exécutée, gris non comptée (déclarations). C'est là que l'outil est utile : le rouge montre les
**branches oubliées** — presque toujours des chemins d'erreur.

`-covermode=count` compte combien de fois chaque ligne est exécutée (utile pour repérer le code
« chaud ») ; `-covermode=atomic` est requis avec `-race`. `-coverpkg=./...` mesure la couverture
de **tous** les paquets par les tests de chacun (sinon un paquet n'est couvert que par ses
propres tests).

#### Programme complet

```go
// Fichier : grade.go
package grade

import "errors"

var ErrRange = errors.New("note hors de [0, 20]")

// Mention rend la mention d'une note sur 20.
func Mention(n int) (string, error) {
	if n < 0 || n > 20 {
		return "", ErrRange
	}
	if n >= 16 {
		return "très bien", nil
	}
	return "passable", nil
}

func Pass(n int) bool { return n >= 10 }
```

```go
// Fichier : grade_test.go
package grade

import "testing"

func TestMention(t *testing.T) {
	got, err := Mention(18)
	if err != nil || got != "très bien" {
		t.Errorf("Mention(18) = %q, %v ; attendu %q, nil", got, err, "très bien")
	}
}
```

Sortie :

```
$ go test -cover .
ok  	exemple	(cached)	coverage: 50.0% of statements
$ go test -coverprofile=cover.out .
ok  	exemple	(cached)	coverage: 50.0% of statements
$ go tool cover -func=cover.out
exemple/grade.go:8:	Mention		60.0%
exemple/grade.go:18:	Pass		0.0%
total:			(statements)	50.0%
$ cat cover.out
mode: set
exemple/grade.go:9.2,9.21 1 1
exemple/grade.go:10.3,11.1 1 0
exemple/grade.go:12.2,12.13 1 1
exemple/grade.go:13.3,14.1 1 1
exemple/grade.go:15.2,15.24 1 0
exemple/grade.go:18.25,18.41 1 0
```

### Ce que la couverture ne dit pas

```go
func Div(a, b int) int { return a / b }

func TestDiv(t *testing.T) {
	Div(6, 3)          // 100 % de couverture, et rien n'est vérifié
}
```

- **100 % ≠ correct** : une ligne exécutée n'est pas une ligne **vérifiée**. Le test ci-dessus
  n'a aucune assertion ; il ne trouve pas non plus la panique sur `Div(1, 0)`.
- La couverture est mesurée par **ligne** (par bloc, précisément), pas par **condition** :
  `if a && b` est « couvert » dès qu'une branche est prise, même si `b` n'est jamais évalué.
- Elle ne dit rien des **cas manquants** : un code qui ne gère pas les entrées vides est
  « couvert à 100 % » par des tests qui ne lui en donnent jamais.

Donc : la couverture est un outil pour **trouver ce qui n'est pas testé**, pas un objectif.
Viser 100 % produit des tests sans valeur écrits pour faire monter un chiffre. Une couverture
de 70–85 % sur le code métier, avec **tous** les chemins d'erreur importants verts, est un
meilleur signal qu'un 100 % obtenu à coups de tests sans assertions.

Une bonne pratique en revue : ouvrir la vue HTML sur le code **modifié** par la contribution, et
se demander pour chaque ligne rouge « est-ce un oubli, ou est-ce acceptable ? ».

#### Programme complet

```go
// Fichier : blind.go
package blind

// Div : 100 % couverte, jamais vérifiée, panique sur b == 0.
func Div(a, b int) int { return a / b }

// CanEdit : le bug (|| au lieu de &&) est dans une condition.
func CanEdit(logged, owner bool) bool {
	if logged || owner {
		return true
	}
	return false
}
```

```go
// Fichier : blind_test.go
package blind

import "testing"

func TestDiv(t *testing.T) {
	Div(6, 3) // aucune vérification
}

func TestCanEdit(t *testing.T) {
	if !CanEdit(true, true) {
		t.Error("propriétaire connecté : refusé")
	}
	if CanEdit(false, false) {
		t.Error("inconnu : accepté")
	}
	// Le cas manquant : CanEdit(true, false) rend true, et la couverture n'en dit rien.
}
```

Sortie :

```
$ go test -v -cover .
=== RUN   TestDiv
--- PASS: TestDiv (0.00s)
=== RUN   TestCanEdit
--- PASS: TestCanEdit (0.00s)
PASS
coverage: 100.0% of statements
ok  	exemple	(cached)	coverage: 100.0% of statements
```

### `testdata/`

Un répertoire nommé `testdata` est **ignoré** par l'outil `go` (il n'est jamais compilé, même
s'il contient des `.go`). C'est l'endroit conventionnel pour les fichiers d'entrée et de
référence des tests. `go test` s'exécute avec le **répertoire du paquet** comme répertoire
courant : `os.ReadFile("testdata/input.txt")` fonctionne directement.

#### Programme complet

```go
// Fichier : count.go
package count

import "strings"

func Lines(s string) int { return strings.Count(s, "\n") }
```

```go
// Fichier : count_test.go
package count

import (
	"os"
	"path/filepath"
	"testing"
)

func TestLines(t *testing.T) {
	wd, err := os.Getwd()
	if err != nil {
		t.Fatal(err)
	}
	_, err = os.Stat(filepath.Join(wd, "count.go"))
	t.Log("répertoire courant = celui du paquet :", err == nil)

	b, err := os.ReadFile("testdata/trois.txt") // chemin relatif au paquet
	if err != nil {
		t.Fatal(err)
	}
	if got := Lines(string(b)); got != 3 {
		t.Errorf("Lines(trois.txt) = %d, attendu 3", got)
	}
}
```

```
# Fichier : testdata/trois.txt
un
deux
trois
```

```go
// Fichier : testdata/broken/broken.go
package broken // jamais compilé : go list ne voit pas ce répertoire

var X int = "pas un entier"
```

Sortie :

```
$ go list ./...
exemple
$ go test -v .
=== RUN   TestLines
    count_test.go:15: répertoire courant = celui du paquet : true
--- PASS: TestLines (0.00s)
PASS
ok  	exemple	0.005s
```

### Les golden files

Pour une fonction qui produit une sortie volumineuse (rapport, rendu de gabarit, code généré,
réponse JSON formatée), écrire la sortie attendue **dans** le test est pénible et illisible. On
la met dans un fichier de référence :

```
testdata/
├── report-vide.input.json
├── report-vide.golden
├── report-trois-taches.input.json
└── report-trois-taches.golden
```

Le test lit l'entrée, produit la sortie, et la compare au fichier `.golden`. Quand la sortie
change **volontairement**, on régénère les fichiers avec un drapeau :

```go
var update = flag.Bool("update", false, "réécrire les fichiers golden")

func TestReport(t *testing.T) {
	got := Report(input)
	golden := filepath.Join("testdata", t.Name()+".golden")
	if *update {
		os.WriteFile(golden, got, 0o644)
	}
	want, err := os.ReadFile(golden)
	…
	if !bytes.Equal(got, want) { t.Errorf(…) }
}
```

```bash
go test ./report -update     # régénère
git diff testdata/           # ← l'étape essentielle : RELIRE le changement
```

Le drapeau `-update` est une variable de paquet du **test** (déclarée dans le `_test.go`) :
`go test` transmet au binaire de test les drapeaux qu'il ne connaît pas. Les paquets s'écrivent **avant** ce
drapeau : dans `go test -update ./report`, `./report` serait transmis au binaire de test, et `go test`
chercherait un paquet dans le répertoire courant.

L'intérêt majeur : le **diff git** devient la revue du changement de sortie. Une modification
qui altère 40 lignes d'un rapport apparaît comme telle dans la *pull request*.

Le risque majeur : lancer `-update` par réflexe dès qu'un test échoue, et **valider un bug**
sans l'avoir vu. Le diff doit toujours être relu.

La séance complète : pas de référence, création, succès, puis un changement de sortie qui fait échouer le
test tant que la référence n'est pas régénérée.

#### Programme complet

```go
// Fichier : table.go
// Package table met des paires en colonnes.
package table

import (
	"fmt"
	"strings"
)

type Row struct {
	Name string
	Qty  int
}

// Render rend une ligne par Row, nom sur width colonnes.
func Render(rows []Row, width int) string {
	var b strings.Builder
	for _, r := range rows {
		fmt.Fprintf(&b, "%-*s|%3d\n", width, r.Name, r.Qty)
	}
	return b.String()
}
```

```go
// Fichier : table_test.go
package table

import (
	"flag"
	"os"
	"path/filepath"
	"strconv"
	"testing"
)

var update = flag.Bool("update", false, "réécrire les fichiers golden")

func TestTable(t *testing.T) {
	width := 8
	if s := os.Getenv("COL"); s != "" { // sert ici à simuler un changement du code
		width, _ = strconv.Atoi(s)
	}
	got := Render([]Row{{"stylo", 12}, {"gomme", 3}}, width)

	golden := filepath.Join("testdata", t.Name()+".golden")
	if *update {
		if err := os.MkdirAll("testdata", 0o755); err != nil {
			t.Fatal(err)
		}
		if err := os.WriteFile(golden, []byte(got), 0o644); err != nil {
			t.Fatal(err)
		}
	}
	want, err := os.ReadFile(golden)
	if err != nil {
		t.Fatalf("%v (lancer avec -update pour le créer)", err)
	}
	if got != string(want) {
		t.Errorf("--- obtenu ---\n%s--- attendu ---\n%s", got, want)
	}
}
```

Sortie :

```
$ go test .
--- FAIL: TestTable (0.00s)
    table_test.go:31: open testdata/TestTable.golden: no such file or directory (lancer avec -update pour le créer)
FAIL
FAIL	exemple	0.008s
FAIL
$ go test . -update
ok  	exemple	0.005s
$ cat testdata/TestTable.golden
stylo   | 12
gomme   |  3
$ go test .
ok  	exemple	0.005s
$ COL=12 go test .
--- FAIL: TestTable (0.00s)
    table_test.go:34: --- obtenu ---
        stylo       | 12
        gomme       |  3
        --- attendu ---
        stylo   | 12
        gomme   |  3
FAIL
FAIL	exemple	0.003s
FAIL
```

### Rendre la sortie déterministe

Un golden file ne fonctionne que si la sortie est **identique** à chaque exécution. Les ennemis :

- l'heure courante → horloge injectée (leçon 3) ;
- l'ordre des maps → trier (N3 L4) ;
- les chemins absolus de la machine (`/home/alice/…`) → chemins relatifs ;
- les identifiants aléatoires → générateur à graine fixe (N4 L3) ;
- les fins de ligne Windows → `.gitattributes` avec `*.golden -text`.

Trois sources d'instabilité neutralisées : l'ordre d'une map, l'aléatoire, un chemin absolu. (L'heure se traite
comme à la leçon 3.)

#### Programme complet

```go
package stable

import (
	"fmt"
	"maps"
	"math/rand/v2"
	"path/filepath"
	"slices"
	"strings"
	"testing"
)

// Summary dépend de ses seuls arguments : root et rng sont fournis.
func Summary(root, file string, stock map[string]int, rng *rand.Rand) (string, error) {
	rel, err := filepath.Rel(root, file) // jamais le chemin absolu de la machine
	if err != nil {
		return "", err
	}
	var b strings.Builder
	fmt.Fprintf(&b, "source : %s\n", filepath.ToSlash(rel))
	for _, k := range slices.Sorted(maps.Keys(stock)) { // ordre imposé
		fmt.Fprintf(&b, "%s=%d\n", k, stock[k])
	}
	fmt.Fprintf(&b, "tirage : %d\n", rng.IntN(1000))
	return b.String(), nil
}

func TestSummary(t *testing.T) {
	root := t.TempDir() // différent à chaque exécution
	got, err := Summary(root, filepath.Join(root, "data", "stock.csv"),
		map[string]int{"vis": 40, "clou": 12, "écrou": 7}, rand.New(rand.NewPCG(1, 2)))
	if err != nil {
		t.Fatal(err)
	}
	const want = "source : data/stock.csv\nclou=12\nvis=40\nécrou=7\ntirage : 769\n"
	if got != want {
		t.Errorf("Summary =\n%s\nattendu\n%s", got, want)
	}
}
```

Sortie :

```
$ go test -v -count=3 .
=== RUN   TestSummary
--- PASS: TestSummary (0.00s)
=== RUN   TestSummary
--- PASS: TestSummary (0.00s)
=== RUN   TestSummary
--- PASS: TestSummary (0.00s)
PASS
ok  	exemple	0.005s
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : report/report.go
// Package report produit un rapport texte des tâches.
package report

import (
	"cmp"
	"fmt"
	"slices"
	"strings"
	"time"
)

type Task struct {
	Title string
	Done  bool
	Due   time.Time
}

// Render produit le rapport. now est injecté : la sortie est déterministe.
func Render(tasks []Task, now time.Time) string {
	if len(tasks) == 0 {
		return "Aucune tâche.\n"
	}
	sorted := slices.Clone(tasks)
	slices.SortFunc(sorted, func(a, b Task) int {
		return cmp.Or(cmp.Compare(a.Due.Unix(), b.Due.Unix()), cmp.Compare(a.Title, b.Title))
	})

	var b strings.Builder
	late := 0
	for _, t := range sorted {
		mark := " "
		switch {
		case t.Done:
			mark = "x"
		case t.Due.Before(now):
			mark = "!"
			late++
		}
		fmt.Fprintf(&b, "[%s] %-20s %s\n", mark, t.Title, t.Due.Format("02/01"))
	}
	fmt.Fprintf(&b, "--\n%d tâche(s), %d en retard\n", len(tasks), late)
	return b.String()
}
```

```go
// Fichier : report/report_test.go
package report

import (
	"flag"
	"os"
	"path/filepath"
	"testing"
	"time"
)

var update = flag.Bool("update", false, "réécrire les fichiers golden de testdata/")

var now = time.Date(2026, 11, 10, 9, 0, 0, 0, time.UTC)

func day(d int) time.Time { return time.Date(2026, 11, d, 0, 0, 0, 0, time.UTC) }

func TestRender(t *testing.T) {
	tests := []struct {
		name  string
		tasks []Task
	}{
		{"vide", nil},
		{"melange", []Task{
			{Title: "Rapport", Due: day(12)},
			{Title: "Facture", Due: day(3)},
			{Title: "Courses", Due: day(9), Done: true},
			{Title: "Appel", Due: day(12)},
		}},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got := Render(tt.tasks, now)
			golden := filepath.Join("testdata", tt.name+".golden")
			if *update {
				if err := os.MkdirAll("testdata", 0o755); err != nil {
					t.Fatal(err)
				}
				if err := os.WriteFile(golden, []byte(got), 0o644); err != nil {
					t.Fatal(err)
				}
			}
			want, err := os.ReadFile(golden)
			if err != nil {
				t.Fatalf("lecture de %s : %v (lancer avec -update pour le créer)", golden, err)
			}
			if got != string(want) {
				t.Errorf("Render ne correspond pas à %s\n--- obtenu ---\n%s--- attendu ---\n%s", golden, got, want)
			}
		})
	}
}
```

Après `go test ./report -update`, le fichier `testdata/melange.golden` contient :

```
[!] Facture              03/11
[x] Courses              09/11
[ ] Appel                12/11
[ ] Rapport              12/11
--
4 tâche(s), 1 en retard
```

Et la couverture :

```
$ go test -cover ./report
ok  	exemple/report	0.003s	coverage: 100.0% of statements
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `now` en paramètre | Sans lui, le marqueur `!` dépendrait du jour où l'on lance le test : golden file impossible. |
| `slices.Clone` puis tri | Ordre déterministe, **et** le slice de l'appelant n'est pas réordonné. |
| Tri sur `Due` **puis** `Title` | `Appel` et `Rapport` ont la même échéance : sans le second critère, leur ordre ne serait pas garanti. |
| `var update = flag.Bool(…)` | Déclaré dans le fichier de test ; `go test … -update` le transmet. |
| `MkdirAll("testdata")` | Au tout premier `-update`, le répertoire n'existe pas encore : sans cette ligne, la première version de ce test échouait sur `no such file or directory`. |
| Message « lancer avec -update pour le créer » | Sans fichier de référence, le test échoue en disant **quoi faire**. |
| `got` et `want` dans le message | Pour une sortie longue, un vrai diff (`go-cmp`) est plus lisible ; ici, les deux blocs suffisent. |
| 100 % de couverture | Toutes les branches du `switch` sont prises **par les données du cas « melange »**, choisies pour ça : une tâche finie, une en retard, deux à venir. |

## Erreurs fréquentes

1. **Viser 100 %** et écrire des tests sans assertions pour l'atteindre.
2. **Croire qu'une ligne verte est une ligne vérifiée.**
3. **`-update` par réflexe**, sans relire `git diff`.
4. **Sortie non déterministe** (heure, ordre de map) dans un golden file : test instable.
5. **Golden files immenses** que personne ne relit : les découper en cas ciblés.
6. **Chemins de la machine** dans les sorties de référence.
7. **Ne pas regarder la vue HTML** : le pourcentage seul ne dit pas **où** sont les trous.

Un même paquet, deux suites de tests : la première atteint 100 % sans rien vérifier, la seconde couvre moins et
trouve le bug.

#### Programme complet

```go
// Fichier : price.go
package price

import "errors"

// Discount applique pct % de remise. Bug : le signe est inversé.
func Discount(cents, pct int) (int, error) {
	if pct < 0 || pct > 100 {
		return 0, errors.New("pourcentage invalide")
	}
	return cents + cents*pct/100, nil
}
```

```go
// Fichier : price_test.go
package price

import "testing"

func TestHollow(t *testing.T) { // 1 et 2. toutes les lignes vertes, rien de vérifié
	Discount(1000, 10)
	Discount(1000, 200)
}

func TestReal(t *testing.T) {
	if got, err := Discount(1000, 10); err != nil || got != 900 {
		t.Errorf("Discount(1000, 10) = %d, %v ; attendu 900, nil", got, err)
	}
}
```

Sortie :

```
$ go test -cover -run Hollow .
ok  	exemple	(cached)	coverage: 100.0% of statements
$ go test -cover -run Real .
--- FAIL: TestReal (0.00s)
    price_test.go:12: Discount(1000, 10) = 1100, <nil> ; attendu 900, nil
FAIL
coverage: 66.7% of statements
FAIL	exemple	0.003s
FAIL
```

## Bonnes pratiques Go

- `go test -coverprofile` + `go tool cover -html` sur le code qu'on vient d'écrire.
- Chaque ligne rouge : un oubli à tester, ou un choix à assumer.
- `testdata/` pour toutes les données de test.
- Golden files pour les sorties volumineuses, avec un drapeau `-update` et une relecture du diff.
- Sorties déterministes : horloge injectée, tris explicites, graines fixes.
- Un cas de test par comportement, pas un golden file géant.

Des golden files petits et nommés par cas, un utilitaire partagé, et une différence ligne à ligne en cas d'échec.

#### Programme complet

```go
// Fichier : invoice.go
// Package invoice met une facture en texte.
package invoice

import (
	"fmt"
	"strings"
)

type Line struct {
	Label string
	Cents int64
}

func Text(lines []Line) string {
	if len(lines) == 0 {
		return "(aucune ligne)\n"
	}
	var b strings.Builder
	var total int64
	for _, l := range lines {
		total += l.Cents
		fmt.Fprintf(&b, "%-8s %7.2f\n", l.Label, float64(l.Cents)/100)
	}
	fmt.Fprintf(&b, "%-8s %7.2f\n", "TOTAL", float64(total)/100)
	return b.String()
}
```

```go
// Fichier : invoice_test.go
package invoice

import (
	"flag"
	"os"
	"path/filepath"
	"strings"
	"testing"
)

var update = flag.Bool("update", false, "réécrire les fichiers golden de testdata/")

func compareGolden(t *testing.T, name, got string) {
	t.Helper()
	path := filepath.Join("testdata", name+".golden")
	if *update {
		if err := os.MkdirAll(filepath.Dir(path), 0o755); err != nil {
			t.Fatal(err)
		}
		if err := os.WriteFile(path, []byte(got), 0o644); err != nil {
			t.Fatal(err)
		}
	}
	b, err := os.ReadFile(path)
	if err != nil {
		t.Fatalf("%v (lancer avec -update pour le créer)", err)
	}
	g, w := strings.Split(got, "\n"), strings.Split(string(b), "\n")
	for i := range max(len(g), len(w)) {
		var gl, wl string
		if i < len(g) {
			gl = g[i]
		}
		if i < len(w) {
			wl = w[i]
		}
		if gl != wl {
			t.Errorf("%s:%d : obtenu %q, attendu %q", path, i+1, gl, wl)
		}
	}
}

func TestText(t *testing.T) {
	for name, lines := range map[string][]Line{
		"vide":   nil,
		"panier": {{"stylo", 250}, {"cahier", 1999}},
	} {
		t.Run(name, func(t *testing.T) { compareGolden(t, name, Text(lines)) })
	}
}
```

Sortie :

```
$ go test . -update
ok  	exemple	0.005s
$ go test -v -cover .
=== RUN   TestText
=== RUN   TestText/vide
=== RUN   TestText/panier
--- PASS: TestText (0.00s)
    --- PASS: TestText/vide (0.00s)
    --- PASS: TestText/panier (0.00s)
PASS
coverage: 100.0% of statements
ok  	exemple	0.005s	coverage: 100.0% of statements
$ head -v testdata/panier.golden testdata/vide.golden
==> testdata/panier.golden <==
stylo       2.50
cahier     19.99
TOTAL      22.49

==> testdata/vide.golden <==
(aucune ligne)
```

## Ce que je dois retenir

- `-cover`, `-coverprofile`, `go tool cover -html`, `-coverpkg`.
- La couverture montre ce qui n'est **pas** exécuté ; elle ne prouve rien sur ce qui l'est.
- `testdata/` est ignoré par l'outil `go` ; les tests s'exécutent dans le répertoire du paquet.
- Golden file : comparer à un fichier ; `-update` pour régénérer ; **relire le diff**.
- Un golden file exige une sortie **déterministe**.

---

➡️ [Exercices](exercices.md)
