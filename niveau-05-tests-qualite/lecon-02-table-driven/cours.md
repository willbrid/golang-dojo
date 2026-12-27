# Leçon 2 — Table-driven tests

> Ouvrir n'importe quel fichier `_test.go` de la bibliothèque standard ou d'un projet Go
> réputé, c'est presque toujours tomber sur le même patron : un **tableau de cas** et **une
> boucle**. C'est le patron canonique du test en Go, et le premier qu'un relecteur attend
> dans une contribution.

## Objectifs

1. Écrire un test piloté par une table, avec sous-tests nommés.
2. Tester les cas d'erreur dans la même table, avec `errors.Is`.
3. Comparer des valeurs complexes correctement.
4. Paralléliser des sous-tests en connaissant les pièges.

## Explication

### Le patron

```go
func TestParsePort(t *testing.T) {
	tests := []struct {
		name    string
		in      string
		want    int
		wantErr bool
	}{
		{name: "minimum", in: "1", want: 1},
		{name: "http", in: "80", want: 80},
		{name: "maximum", in: "65535", want: 65535},
		{name: "zéro", in: "0", wantErr: true},
		{name: "trop grand", in: "65536", wantErr: true},
		{name: "vide", in: "", wantErr: true},
		{name: "espace", in: " 80", wantErr: true},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got, err := ParsePort(tt.in)
			if (err != nil) != tt.wantErr {
				t.Fatalf("ParsePort(%q) erreur = %v, erreur attendue : %v", tt.in, err, tt.wantErr)
			}
			if got != tt.want {
				t.Errorf("ParsePort(%q) = %d, attendu %d", tt.in, got, tt.want)
			}
		})
	}
}
```

Ce que le patron apporte :

- **Ajouter un cas = ajouter une ligne.** Le coût marginal d'un test tend vers zéro : on en
  écrit donc beaucoup plus, et surtout les cas limites.
- **La logique de vérification est écrite une fois** : impossible d'oublier de vérifier
  l'erreur dans le cinquième test.
- **Chaque cas est un sous-test** : il échoue seul, se relance seul
  (`go test -run 'TestParsePort/trop_grand'`), et son nom apparaît dans la sortie.
- **La table se lit comme une spécification** : un relecteur voit d'un coup d'œil quels cas
  sont couverts — et lesquels manquent.

#### Programme complet

```go
// Fichier : port.go
// Package port lit des numéros de port.
package port

import (
	"fmt"
	"strconv"
)

// ParsePort lit un numéro de port entre 1 et 65535.
func ParsePort(s string) (int, error) {
	n, err := strconv.Atoi(s)
	if err != nil {
		return 0, err
	}
	if n < 1 || n > 65535 {
		return 0, fmt.Errorf("port %d hors de [1, 65535]", n)
	}
	return n, nil
}
```

```go
// Fichier : port_test.go
package port

import "testing"

func TestParsePort(t *testing.T) {
	tests := []struct {
		name    string
		in      string
		want    int
		wantErr bool
	}{
		{name: "minimum", in: "1", want: 1},
		{name: "http", in: "80", want: 80},
		{name: "maximum", in: "65535", want: 65535},
		{name: "zéro", in: "0", wantErr: true},
		{name: "trop grand", in: "65536", wantErr: true},
		{name: "vide", in: "", wantErr: true},
		{name: "espace", in: " 80", wantErr: true},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got, err := ParsePort(tt.in)
			if (err != nil) != tt.wantErr {
				t.Fatalf("ParsePort(%q) erreur = %v, erreur attendue : %v", tt.in, err, tt.wantErr)
			}
			if got != tt.want {
				t.Errorf("ParsePort(%q) = %d, attendu %d", tt.in, got, tt.want)
			}
		})
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestParsePort
=== RUN   TestParsePort/minimum
=== RUN   TestParsePort/http
=== RUN   TestParsePort/maximum
=== RUN   TestParsePort/zéro
=== RUN   TestParsePort/trop_grand
=== RUN   TestParsePort/vide
=== RUN   TestParsePort/espace
--- PASS: TestParsePort (0.00s)
    --- PASS: TestParsePort/minimum (0.00s)
    --- PASS: TestParsePort/http (0.00s)
    --- PASS: TestParsePort/maximum (0.00s)
    --- PASS: TestParsePort/zéro (0.00s)
    --- PASS: TestParsePort/trop_grand (0.00s)
    --- PASS: TestParsePort/vide (0.00s)
    --- PASS: TestParsePort/espace (0.00s)
PASS
ok  	exemple	(cached)
```

### Les détails qui comptent

**Une struct anonyme**, déclarée dans le test : elle n'a pas d'existence hors de lui.

**Des champs nommés** dans les littéraux (`{name: "http", in: "80", want: 80}`) : les cas
d'erreur peuvent omettre `want`, et l'ajout d'un champ ne casse pas les lignes existantes.

**Un champ `name`** : sans lui, on utiliserait l'indice ou l'entrée comme nom, illisibles dès
que l'entrée est longue ou contient des caractères spéciaux.

**`tt` comme nom de variable** de boucle (pour *test table*) est la convention de la stdlib ; `tc`
(*test case*) se rencontre aussi.

**Une slice, pas une map.** Avec `map[string]struct{…}`, le nom sert de clé, c'est séduisant…
mais l'ordre d'itération est aléatoire (N1 L7) : les échecs n'apparaissent pas dans un ordre
stable. Certains projets le font **exprès**, pour révéler des dépendances entre cas. Choisir en
connaissance de cause ; la slice est le défaut.

La même table, en slice puis en map : l'ordre de la seconde change d'une exécution à l'autre (la sortie
ci-dessous n'est qu'un tirage). Le nom vide donne `#00`, un nom répété reçoit un suffixe.

#### Programme complet

```go
package abs

import "testing"

func abs(n int) int { return max(n, -n) }

func TestSlice(t *testing.T) {
	tests := []struct { // struct anonyme : n'existe que dans ce test
		name     string
		in, want int
	}{
		{name: "positif", in: 3, want: 3},
		{name: "négatif", in: -3, want: 3},
		{name: "zéro"},        // in et want omis : 0 et 0
		{in: 7, want: 7},      // name oublié
		{name: "zéro", in: 0}, // name répété
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			if got := abs(tt.in); got != tt.want {
				t.Errorf("abs(%d) = %d, attendu %d", tt.in, got, tt.want)
			}
		})
	}
}

func TestMap(t *testing.T) {
	tests := map[string]struct{ in, want int }{
		"positif": {3, 3},
		"négatif": {-3, 3},
		"zéro":    {0, 0},
	}
	for name, tt := range tests {
		t.Run(name, func(t *testing.T) {
			if got := abs(tt.in); got != tt.want {
				t.Errorf("abs(%d) = %d, attendu %d", tt.in, got, tt.want)
			}
		})
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestSlice
=== RUN   TestSlice/positif
=== RUN   TestSlice/négatif
=== RUN   TestSlice/zéro
=== RUN   TestSlice/#00
=== RUN   TestSlice/zéro#01
--- PASS: TestSlice (0.00s)
    --- PASS: TestSlice/positif (0.00s)
    --- PASS: TestSlice/négatif (0.00s)
    --- PASS: TestSlice/zéro (0.00s)
    --- PASS: TestSlice/#00 (0.00s)
    --- PASS: TestSlice/zéro#01 (0.00s)
=== RUN   TestMap
=== RUN   TestMap/positif
=== RUN   TestMap/négatif
=== RUN   TestMap/zéro
--- PASS: TestMap (0.00s)
    --- PASS: TestMap/positif (0.00s)
    --- PASS: TestMap/négatif (0.00s)
    --- PASS: TestMap/zéro (0.00s)
PASS
ok  	exemple	(cached)
```

### Tester les erreurs

`wantErr bool` vérifie qu'une erreur est **présente**. C'est souvent insuffisant : on veut savoir
**laquelle**. Le champ devient alors une erreur sentinelle, comparée avec `errors.Is` :

```go
tests := []struct {
	name    string
	in      string
	want    int
	wantErr error
}{
	{name: "http", in: "80", want: 80},
	{name: "hors bornes", in: "70000", wantErr: ErrOutOfRange},
	{name: "non numérique", in: "abc", wantErr: strconv.ErrSyntax},
}
…
got, err := ParsePort(tt.in)
if !errors.Is(err, tt.wantErr) {        // errors.Is(nil, nil) == true : le cas sans erreur marche aussi
	t.Fatalf("ParsePort(%q) erreur = %v, attendu %v", tt.in, err, tt.wantErr)
}
```

`errors.Is(nil, nil)` vaut `true` : une seule condition couvre les cas avec et sans erreur.

**Ne jamais comparer le texte** d'une erreur (`err.Error() == "…"`) : le moindre changement de
formulation casse le test, et le texte n'est pas un contrat.

Le dernier cas est faux exprès : `wantErr bool` l'aurait accepté (il y a bien une erreur), la sentinelle le
refuse.

#### Programme complet

```go
// Fichier : port.go
package port

import (
	"errors"
	"fmt"
	"strconv"
)

// ErrOutOfRange : le nombre n'est pas un port valide.
var ErrOutOfRange = errors.New("port hors bornes")

func ParsePort(s string) (int, error) {
	n, err := strconv.Atoi(s)
	if err != nil {
		return 0, fmt.Errorf("port : %w", err)
	}
	if n < 1 || n > 65535 {
		return 0, fmt.Errorf("port %d : %w", n, ErrOutOfRange)
	}
	return n, nil
}
```

```go
// Fichier : port_test.go
package port

import (
	"errors"
	"strconv"
	"testing"
)

func TestParsePort(t *testing.T) {
	tests := []struct {
		name    string
		in      string
		want    int
		wantErr error
	}{
		{name: "http", in: "80", want: 80}, // wantErr nil : errors.Is(nil, nil) vaut true
		{name: "hors bornes", in: "70000", wantErr: ErrOutOfRange},
		{name: "non numérique", in: "abc", wantErr: strconv.ErrSyntax},
		{name: "énorme", in: "99999999999999999999", wantErr: ErrOutOfRange}, // en fait strconv.ErrRange
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got, err := ParsePort(tt.in)
			if !errors.Is(err, tt.wantErr) {
				t.Fatalf("ParsePort(%q) erreur = %v, attendu %v", tt.in, err, tt.wantErr)
			}
			if got != tt.want {
				t.Errorf("ParsePort(%q) = %d, attendu %d", tt.in, got, tt.want)
			}
		})
	}
}
```

Sortie :

```
$ go test .
--- FAIL: TestParsePort (0.00s)
    --- FAIL: TestParsePort/énorme (0.00s)
        port_test.go:25: ParsePort("99999999999999999999") erreur = port : strconv.Atoi: parsing "99999999999999999999": value out of range, attendu port hors bornes
FAIL
FAIL	exemple	0.017s
FAIL
```

### Comparer des valeurs complexes

`==` ne compile pas sur des slices et des maps. Les options :

| Outil | Pour | Remarque |
|---|---|---|
| `slices.Equal`, `maps.Equal` | slices et maps d'éléments comparables | le bon choix par défaut |
| `reflect.DeepEqual` | tout | pièges : nil ≠ vide, NaN ≠ NaN, compare les champs non exportés (niveau 9) |
| `github.com/google/go-cmp/cmp` | tout, avec un **diff** lisible | `cmp.Diff(want, got)` ; dépendance externe, très répandue |

Pour une struct comparable, `==` suffit et donne le meilleur message avec `%+v`.

```go
if diff := cmp.Diff(tt.want, got); diff != "" {
	t.Errorf("Parse(%q) différence (-attendu +obtenu) :\n%s", tt.in, diff)
}
```

Le programme n'utilise que la bibliothèque standard ; `cmp.Diff` demanderait une dépendance externe.

#### Programme complet

```go
package compare

import (
	"maps"
	"math"
	"reflect"
	"slices"
	"strings"
	"testing"
)

type point struct{ X, Y int }

func TestCompare(t *testing.T) {
	// Struct comparable : == suffit.
	if got, want := (point{1, 2}), (point{1, 2}); got != want {
		t.Errorf("point = %+v, attendu %+v", got, want)
	}

	// Slices et maps d'éléments comparables.
	if got, want := strings.Fields(" a b "), []string{"a", "b"}; !slices.Equal(got, want) {
		t.Errorf("Fields = %q, attendu %q", got, want)
	}
	if got, want := map[string]int{"a": 1}, map[string]int{"a": 1}; !maps.Equal(got, want) {
		t.Errorf("map = %v, attendu %v", got, want)
	}

	// Éléments non comparables : une fonction de comparaison.
	a, b := [][]int{{1}, {2, 3}}, [][]int{{1}, {2, 3}}
	t.Log("EqualFunc :", slices.EqualFunc(a, b, slices.Equal[[]int]))
	t.Log("DeepEqual :", reflect.DeepEqual(a, b))

	// Les pièges de DeepEqual.
	t.Log("nil / vide :", reflect.DeepEqual([]int(nil), []int{}), slices.Equal([]int(nil), []int{}))
	t.Log("NaN        :", reflect.DeepEqual(math.NaN(), math.NaN()))
	t.Log("types      :", reflect.DeepEqual(int32(1), int64(1)))

	// _ = []int{1} == []int{1} // ERREUR : slice can only be compared to nil
}
```

Sortie :

```
$ go test -v .
=== RUN   TestCompare
    compare_test.go:30: EqualFunc : true
    compare_test.go:31: DeepEqual : true
    compare_test.go:34: nil / vide : false true
    compare_test.go:35: NaN        : false
    compare_test.go:36: types      : false
--- PASS: TestCompare (0.00s)
PASS
ok  	exemple	0.005s
```

### Paralléliser

```go
for _, tt := range tests {
	t.Run(tt.name, func(t *testing.T) {
		t.Parallel()        // ce sous-test s'exécute en parallèle des autres sous-tests parallèles
		…
	})
}
```

`t.Parallel()` met le sous-test en pause jusqu'à ce que la fonction du test parent se termine
(la boucle est alors finie), puis exécute tous les sous-tests parallèles ensemble (limite : `-parallel`, par défaut `GOMAXPROCS`).

**Le piège historique** : avant Go 1.22, la variable de boucle `tt` était **partagée** entre
tous les tours ; les sous-tests parallèles, lancés après la boucle, voyaient tous le **dernier**
cas. Il fallait écrire `tt := tt` au début du corps. Depuis Go 1.22, chaque tour a sa propre
variable (si le `go.mod` déclare `go 1.22` ou plus) : la copie est inutile, et `go fix`
(analyseur `forvar`, leçon 8) la supprime. On la rencontre encore dans beaucoup de code.

Ne paralléliser que des cas **indépendants** : pas d'état global modifié, pas de fichier
partagé, pas de `t.Setenv` (qui refuse d'ailleurs de fonctionner dans un test parallèle).

Le programme affiche l'ordre réel : les sous-tests parallèles s'arrêtent à `t.Parallel()` (`PAUSE`), la
fonction parente se termine, puis ils reprennent (`CONT`). L'ordre de reprise varie.

#### Programme complet

```go
package parallel

import (
	"strings"
	"testing"
	"time"
)

func TestUpper(t *testing.T) {
	tests := []struct{ name, in, want string }{
		{"un", "a", "A"},
		{"deux", "b", "B"},
		{"trois", "c", "C"},
	}
	start := time.Now()
	t.Cleanup(func() { // après TOUS les sous-tests ; un defer s'exécuterait avant eux
		t.Log("moins de 3 × 50 ms :", time.Since(start) < 150*time.Millisecond)
	})
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			t.Parallel()
			time.Sleep(50 * time.Millisecond) // un cas lent
			if got := strings.ToUpper(tt.in); got != tt.want {
				t.Errorf("ToUpper(%q) = %q, attendu %q", tt.in, got, tt.want)
			}
		})
	}
	t.Log("fin de la fonction parente")
}

func TestSetenvForbidden(t *testing.T) {
	t.Run("interdit", func(t *testing.T) {
		t.Parallel()
		defer func() { t.Log("panique :", recover()) }()
		t.Setenv("X", "1")
	})
}
```

Sortie :

```
$ go test -v -parallel 2 .
=== RUN   TestUpper
=== RUN   TestUpper/un
=== PAUSE TestUpper/un
=== RUN   TestUpper/deux
=== PAUSE TestUpper/deux
=== RUN   TestUpper/trois
=== PAUSE TestUpper/trois
=== NAME  TestUpper
    parallel_test.go:28: fin de la fonction parente
=== CONT  TestUpper/un
=== CONT  TestUpper/trois
=== CONT  TestUpper/deux
=== NAME  TestUpper
    parallel_test.go:17: moins de 3 × 50 ms : true
--- PASS: TestUpper (0.00s)
    --- PASS: TestUpper/trois (0.05s)
    --- PASS: TestUpper/un (0.05s)
    --- PASS: TestUpper/deux (0.05s)
=== RUN   TestSetenvForbidden
=== RUN   TestSetenvForbidden/interdit
=== PAUSE TestSetenvForbidden/interdit
=== CONT  TestSetenvForbidden/interdit
    parallel_test.go:34: panique : testing: test using t.Setenv, t.Chdir, or cryptotest.SetGlobalRandom can not use t.Parallel
--- PASS: TestSetenvForbidden (0.00s)
    --- PASS: TestSetenvForbidden/interdit (0.00s)
PASS
ok  	exemple	(cached)
```

### Quand ne pas utiliser de table

Quand chaque cas a une **logique de vérification différente**, une table oblige à ajouter des
champs `check func(…)` et des conditions : le test devient plus difficile à lire que des tests
séparés. Une table est faite pour « mêmes vérifications, données différentes ».

Ici, deux tests séparés : l'un vérifie un résultat, l'autre une panique. Les réunir demanderait un champ
`check func(…)` ; les cas du premier, eux, forment une vraie table.

#### Programme complet

```go
package ring

import "testing"

// at rend l'élément i de xs, compté en boucle.
func at(xs []string, i int) string {
	if len(xs) == 0 {
		panic("ring: liste vide")
	}
	return xs[((i%len(xs))+len(xs))%len(xs)]
}

func TestAt(t *testing.T) { // mêmes vérifications, données différentes : table
	xs := []string{"a", "b", "c"}
	for _, tt := range []struct {
		name string
		i    int
		want string
	}{
		{"premier", 0, "a"},
		{"boucle", 4, "b"},
		{"négatif", -1, "c"},
	} {
		t.Run(tt.name, func(t *testing.T) {
			if got := at(xs, tt.i); got != tt.want {
				t.Errorf("at(%d) = %q, attendu %q", tt.i, got, tt.want)
			}
		})
	}
}

func TestAtEmptyPanics(t *testing.T) { // autre vérification : test séparé
	defer func() {
		if recover() == nil {
			t.Error("at sur une liste vide : panique attendue")
		}
	}()
	at(nil, 0)
}
```

Sortie :

```
$ go test -v .
=== RUN   TestAt
=== RUN   TestAt/premier
=== RUN   TestAt/boucle
=== RUN   TestAt/négatif
--- PASS: TestAt (0.00s)
    --- PASS: TestAt/premier (0.00s)
    --- PASS: TestAt/boucle (0.00s)
    --- PASS: TestAt/négatif (0.00s)
=== RUN   TestAtEmptyPanics
--- PASS: TestAtEmptyPanics (0.00s)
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
// Fichier : duration/duration.go
// Package duration analyse des durées humaines : "1h30", "45min", "2j".
package duration

import (
	"errors"
	"fmt"
	"strconv"
	"strings"
	"time"
)

var (
	ErrEmpty    = errors.New("durée vide")
	ErrUnit     = errors.New("unité inconnue")
	ErrNegative = errors.New("durée négative")
)

var units = map[string]time.Duration{
	"s":   time.Second,
	"min": time.Minute,
	"h":   time.Hour,
	"j":   24 * time.Hour,
}

func isDigit(r rune) bool { return '0' <= r && r <= '9' }

// Parse lit une suite de composantes "<entier><unité>", par exemple "1h30min".
func Parse(s string) (time.Duration, error) {
	s = strings.TrimSpace(s)
	if s == "" {
		return 0, ErrEmpty
	}
	if strings.HasPrefix(s, "-") {
		return 0, fmt.Errorf("%q : %w", s, ErrNegative)
	}
	var total time.Duration
	for s != "" {
		// le nombre : les chiffres en tête
		i := strings.IndexFunc(s, func(r rune) bool { return !isDigit(r) })
		if i == 0 {
			return 0, fmt.Errorf("%q : nombre attendu : %w", s, strconv.ErrSyntax)
		}
		if i < 0 {
			return 0, fmt.Errorf("%q : unité manquante : %w", s, ErrUnit)
		}
		n, err := strconv.Atoi(s[:i])
		if err != nil {
			return 0, err
		}
		// l'unité : tout ce qui suit, jusqu'au prochain chiffre
		rest := s[i:]
		j := strings.IndexFunc(rest, isDigit)
		if j < 0 {
			j = len(rest)
		}
		d, ok := units[rest[:j]]
		if !ok {
			return 0, fmt.Errorf("%q : %w", rest[:j], ErrUnit)
		}
		total += time.Duration(n) * d
		s = rest[j:]
	}
	return total, nil
}
```

```go
// Fichier : duration/duration_test.go
package duration_test

import (
	"errors"
	"strconv"
	"testing"
	"time"

	"exemple/duration"
)

func TestParse(t *testing.T) {
	tests := []struct {
		name    string
		in      string
		want    time.Duration
		wantErr error
	}{
		{name: "heures", in: "2h", want: 2 * time.Hour},
		{name: "minutes", in: "45min", want: 45 * time.Minute},
		{name: "composée", in: "1h30min", want: 90 * time.Minute},
		{name: "jours", in: "2j", want: 48 * time.Hour},
		{name: "espaces autour", in: "  10s ", want: 10 * time.Second},
		{name: "vide", in: "", wantErr: duration.ErrEmpty},
		{name: "blanc", in: "   ", wantErr: duration.ErrEmpty},
		{name: "négative", in: "-1h", wantErr: duration.ErrNegative},
		{name: "unité inconnue", in: "3sem", wantErr: duration.ErrUnit},
		{name: "unité seule", in: "h", wantErr: strconv.ErrSyntax},
		{name: "nombre sans unité", in: "12", wantErr: duration.ErrUnit},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			t.Parallel()
			got, err := duration.Parse(tt.in)
			if !errors.Is(err, tt.wantErr) {
				t.Fatalf("Parse(%q) erreur = %v, attendu %v", tt.in, err, tt.wantErr)
			}
			if got != tt.want {
				t.Errorf("Parse(%q) = %v, attendu %v", tt.in, got, tt.want)
			}
		})
	}
}
```

Sortie de `go test ./...` :

```
ok  	exemple/duration	0.004s
```

Et avec `-v`, onze sous-tests nommés : `TestParse/heures`, `TestParse/unité_inconnue`…

> **Ce que la table a trouvé.** La première version de `Parse` écrite pour ce cours
> parcourait une liste d'unités avec `strings.CutPrefix`. Elle passait les cinq premiers cas…
> et échouait sur deux des cas limites :
>
> ```
> --- FAIL: TestParse/unité_inconnue
>     Parse("3sem") erreur = "em" : nombre attendu : invalid syntax, attendu unité inconnue
> --- FAIL: TestParse/nombre_sans_unité
>     Parse("12") erreur = "12" : nombre attendu : invalid syntax, attendu unité inconnue
> ```
>
> `"3sem"` était lu comme « 3 secondes » suivi de `"em"`. Le correctif — isoler l'unité
> **entière** avant de la chercher dans une map — est celui ci-dessus. Ces deux lignes de la
> table, qui ne coûtaient rien à écrire, ont trouvé deux bugs. C'est tout l'argument du patron.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| Sentinelles exportées | Les tests (et les appelants) testent la **nature** de l'erreur avec `errors.Is`. |
| `%w` partout | Le contexte (`"3sem" : …`) est ajouté sans casser `errors.Is`. |
| `strconv.ErrSyntax` réutilisé | Pas besoin d'inventer une sentinelle quand la stdlib en a une qui dit la même chose. |
| `wantErr error` | Plus précis que `bool` : on vérifie **quelle** erreur. |
| `errors.Is(err, tt.wantErr)` | Couvre aussi les cas sans erreur (`nil`, `nil`). |
| `t.Fatalf` sur l'erreur | Si l'erreur est fausse, comparer la valeur n'a pas de sens. |
| `t.Parallel()` sans `tt := tt` | Go 1.22+ et `go 1.27` dans `go.mod` : chaque tour a sa propre `tt`. |
| Cas « blanc », « unité seule », « nombre sans unité » | Les cas limites coûtent une ligne : on les écrit. Ce sont eux qui trouvent les bugs. |

## Erreurs fréquentes

1. **Des tests copiés-collés** au lieu d'une table.
2. **Pas de champ `name`**, ou des noms dupliqués (le second est renommé `#01`).
3. **`wantErr bool`** quand on pourrait vérifier quelle erreur.
4. **Comparer le texte de l'erreur.**
5. **`reflect.DeepEqual` sans connaître ses pièges** (nil contre vide).
6. **Cas parallèles qui partagent un état.**
7. **Des tables à logique conditionnelle** (`if tt.special { … }`) : écrire un test séparé.
8. **Une table qui ne contient que des cas qui réussissent.**

Les cas parallèles du premier test partagent `last` : le détecteur de courses (`-race`) le signale. La table du
second ne contient que des succès, et laisse passer une fonction qui accepte tout.

#### Programme complet

```go
package pitfalls

import (
	"strings"
	"testing"
)

var last string // 6. état partagé par des cas parallèles

func shout(s string) string { last = s; return strings.ToUpper(last) }

func TestShared(t *testing.T) {
	for _, in := range []string{"a", "b", "c", "d"} {
		t.Run(in, func(t *testing.T) {
			t.Parallel()
			shout(in)
		})
	}
}

func validName(string) error { return nil } // fausse : accepte tout

func TestOnlySuccess(t *testing.T) { // 8. aucun cas d'échec : la fonction fausse passe
	for _, in := range []string{"ada", "alan"} {
		if err := validName(in); err != nil {
			t.Errorf("validName(%q) = %v", in, err)
		}
	}
}
```

Sortie :

```
$ go test -race -run Shared . | grep -E 'DATA RACE|race detected|FAIL' | sort -u
        testing.go:1867: race detected during execution of test
    --- FAIL: TestShared/a (0.00s)
    --- FAIL: TestShared/b (0.00s)
    --- FAIL: TestShared/c (0.00s)
    --- FAIL: TestShared/d (0.00s)
--- FAIL: TestShared (0.00s)
FAIL
FAIL	exemple	0.021s
WARNING: DATA RACE
$ go test -v -run OnlySuccess .
=== RUN   TestOnlySuccess
--- PASS: TestOnlySuccess (0.00s)
PASS
ok  	exemple	(cached)
```

## Bonnes pratiques Go

- La table d'abord, puis la boucle ; champs nommés ; un `name` lisible et unique.
- Autant de cas d'**échec** que de cas de succès.
- `wantErr error` + `errors.Is`.
- `slices.Equal`/`maps.Equal`, ou `go-cmp` pour un diff lisible.
- `t.Parallel()` pour les cas indépendants ; jamais de `tt := tt` en Go 1.22+.
- Ajouter **un cas** à la table pour chaque bug corrigé.

#### Programme complet

```go
// Fichier : size.go
// Package size lit des tailles comme "4K" ou "2M".
package size

import (
	"errors"
	"fmt"
	"strconv"
)

var (
	ErrEmpty = errors.New("taille vide")
	ErrUnit  = errors.New("unité inconnue")
)

// Parse lit <entier><unité>, avec K ou M comme unité.
func Parse(s string) (int64, error) {
	if s == "" {
		return 0, ErrEmpty
	}
	var mult int64
	switch s[len(s)-1] {
	case 'K':
		mult = 1 << 10
	case 'M':
		mult = 1 << 20
	default:
		return 0, fmt.Errorf("%q : %w", s, ErrUnit)
	}
	n, err := strconv.ParseUint(s[:len(s)-1], 10, 32) // 32 bits : n*mult ne peut pas déborder
	if err != nil {
		return 0, fmt.Errorf("%q : %w", s, err)
	}
	return int64(n) * mult, nil
}
```

```go
// Fichier : size_test.go
package size_test

import (
	"errors"
	"strconv"
	"testing"

	"exemple"
)

func TestParseSize(t *testing.T) {
	tests := []struct {
		name    string
		in      string
		want    int64
		wantErr error
	}{
		{name: "kibi", in: "4K", want: 4096},
		{name: "mébi", in: "2M", want: 2 << 20},
		{name: "zéro", in: "0K", want: 0},
		{name: "vide", in: "", wantErr: size.ErrEmpty},
		{name: "sans unité", in: "12", wantErr: size.ErrUnit},
		{name: "unité seule", in: "K", wantErr: strconv.ErrSyntax},
		{name: "négatif", in: "-1K", wantErr: strconv.ErrSyntax},
		{name: "débordement (bug corrigé)", in: "9999999999M", wantErr: strconv.ErrRange},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			t.Parallel()
			got, err := size.Parse(tt.in)
			if !errors.Is(err, tt.wantErr) {
				t.Fatalf("Parse(%q) erreur = %v, attendu %v", tt.in, err, tt.wantErr)
			}
			if got != tt.want {
				t.Errorf("Parse(%q) = %d, attendu %d", tt.in, got, tt.want)
			}
		})
	}
}
```

Sortie :

```
$ go test .
ok  	exemple	0.005s
$ go test -v -run TestParseSize/débordement .
=== RUN   TestParseSize
=== RUN   TestParseSize/débordement_(bug_corrigé)
=== PAUSE TestParseSize/débordement_(bug_corrigé)
=== CONT  TestParseSize/débordement_(bug_corrigé)
--- PASS: TestParseSize (0.00s)
    --- PASS: TestParseSize/débordement_(bug_corrigé) (0.00s)
PASS
ok  	exemple	0.005s
```

## Ce que je dois retenir

- Table de structs anonymes + boucle + `t.Run(tt.name, …)`.
- Ajouter un cas = une ligne : on teste donc les cas limites.
- `wantErr error` avec `errors.Is` ; jamais le texte de l'erreur.
- Slice plutôt que map (ordre stable).
- `t.Parallel()` : cas indépendants seulement ; la variable de boucle est par tour depuis Go 1.22.
- Pas de table quand chaque cas se vérifie différemment.

---

➡️ [Exercices](exercices.md)
