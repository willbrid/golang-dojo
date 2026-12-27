# Leçon 4 — Coût et alternatives

> Les trois leçons précédentes ont montré ce que la réflexion **permet**. Celle-ci mesure ce qu'elle
> **coûte**, puis présente les deux outils qui la remplacent dans la plupart des cas : les **génériques**,
> quand le code est le même pour plusieurs types, et la **génération de code**, quand il dépend de la
> structure d'un type connu à la compilation. La conclusion du niveau tient en une phrase : la réflexion
> est le bon outil pour les bibliothèques qui doivent accepter des types inconnus, et rarement ailleurs.

## Objectifs

1. Mesurer le coût réel de la réflexion, et savoir d'où il vient.
2. Réduire ce coût quand la réflexion est nécessaire (analyse du type mise en cache).
3. Remplacer la réflexion par des génériques quand c'est possible.
4. Écrire un générateur de code avec `go generate`, `go/parser` et `text/template`.
5. Choisir entre les trois, avec des critères explicites.

## Explication

### Ce que coûte la réflexion

Mesuré, somme du champ `Price` de 10 000 livres :

| Méthode | Temps | Rapport |
|---|---|---|
| boucle directe, dans une fonction | ≈ 13 µs | 1 |
| générique, fonction qui reçoit un **pointeur** (`func(b *Book) float64`) | ≈ 13 µs | 1 |
| générique, fonction qui reçoit une **copie** (`func(b Book) float64`) | ≈ 28 µs | ≈ 2 |
| réflexion, index du champ calculé une fois (`FieldByIndex`) | ≈ 105 à 135 µs | ≈ 8 à 10 |
| réflexion, `FieldByName("Price")` à chaque élément | ≈ 680 à 770 µs | ≈ 50 à 60 |

(La ligne « copie » dépend de la taille de la struct, ici 72 octets : c'est la copie à chaque tour qui
coûte, pas le générique.)

Et, pour produire les destinations d'un `Scan` (leçon N8 L2) d'une struct de 5 champs :

| Méthode | Temps | Allocations |
|---|---|---|
| code **généré** | 39 ns | 1 |
| réflexion avec plan mis en cache | 177 ns | 1 |
| réflexion, analyse des balises à chaque appel | 1 090 ns | 5 |

D'où vient le coût :

- **l'analyse du type** (parcourir les champs, lire et découper les balises, chercher un champ par son
  nom) : de loin le plus cher, et identique à chaque appel. Le **cache** par `reflect.Type` le supprime
  (×6 ici) ;
- **les `reflect.Value`** : chaque accès vérifie la sorte, les droits (`CanSet`, champ exporté), et
  passe par des indirections que le compilateur ne peut pas supprimer ;
- **les conversions vers `any`** (`Interface()`), qui allouent souvent ;
- **l'absence d'optimisation** : pas d'*inlining* ni de suppression des vérifications de bornes à
  travers un code réflexif.

Remarque de méthode : la même boucle « directe », écrite **entre les accolades** de `for b.Loop()`, prend
≈ 27 µs, deux fois plus que dans une fonction. La documentation de `testing.B.Loop` l'explique : les
variables affectées dans le corps de cette boucle sont gardées en vie, pour que le compilateur ne supprime
pas le code mesuré. Ici la somme est affectée 10 000 fois par tour, et la précaution coûte plus que
l'addition. Le corps d'une fonction **appelée** depuis la boucle n'est pas concerné. Un benchmark mesure le
code **tel qu'il est compilé** ; écrire le code mesuré comme il le serait en vrai, dans une fonction. Le
niveau 11 revient sur ces pièges.

Le programme mesure lui-même, avec `testing.Benchmark`, et n'affiche que des comparaisons larges : les durées exactes changent d'une machine à l'autre.

#### Programme complet

```go
package main

import (
	"flag"
	"fmt"
	"reflect"
	"testing"
)

type Book struct {
	ID            int64
	Title, Author string
	Price         float64
}

func direct(bs []Book) (s float64) {
	for i := range bs {
		s += bs[i].Price
	}
	return s
}

func byIndex(bs []Book) (s float64) {
	f, _ := reflect.TypeFor[Book]().FieldByName("Price") // une seule recherche
	v := reflect.ValueOf(bs)
	for i := range v.Len() {
		s += v.Index(i).FieldByIndex(f.Index).Float()
	}
	return s
}

func byName(bs []Book) (s float64) {
	v := reflect.ValueOf(bs)
	for i := range v.Len() {
		s += v.Index(i).FieldByName("Price").Float() // une recherche par élément
	}
	return s
}

var (
	sink    float64
	sinkAny any
)

func measure(f func([]Book) float64, bs []Book) float64 {
	r := testing.Benchmark(func(b *testing.B) {
		for b.Loop() {
			sink = f(bs)
		}
	})
	return float64(r.NsPerOp())
}

func main() {
	testing.Init() // enregistre les options de test, dont la durée des mesures
	if err := flag.Set("test.benchtime", "200ms"); err != nil {
		panic(err)
	}
	books := make([]Book, 10_000)
	for i := range books {
		books[i].Price = float64(i % 10)
	}
	fmt.Println("mêmes sommes :", direct(books) == byIndex(books) && direct(books) == byName(books))

	d, i, n := measure(direct, books), measure(byIndex, books), measure(byName, books)
	fmt.Println("par index, au moins 3 fois plus lent que direct :", i > 3*d)
	fmt.Println("par nom, au moins 3 fois plus lent que par index :", n > 3*i)

	// Interface() range la valeur dans un any : une copie allouée pour une struct.
	v := reflect.ValueOf(books).Index(0)
	fmt.Println("allocations, Float()             :", testing.AllocsPerRun(100, func() { sink = v.Field(3).Float() }))
	fmt.Println("allocations, Interface() (struct) :", testing.AllocsPerRun(100, func() { sinkAny = v.Interface() }))
}
```

Sortie :

```
mêmes sommes : true
par index, au moins 3 fois plus lent que direct : true
par nom, au moins 3 fois plus lent que par index : true
allocations, Float()             : 0
allocations, Interface() (struct) : 1
```

### Alternative 1 : les génériques

Avant Go 1.18, une fonction « pour tout type » s'écrivait avec `any` et `reflect`. Aujourd'hui, si le
**code** est le même pour tous les types, et que seule la **donnée** change, c'est un générique (niveau 3) :

```go
func SumBy[T any](xs []T, f func(T) float64) float64 {
	s := 0.0
	for _, x := range xs {
		s += f(x)
	}
	return s
}
```

Vérifié à la compilation, lisible, et sans le coût de la réflexion. Une réserve, visible dans le tableau :
`f(x)` reçoit une **copie** de l'élément. Pour de grosses structs, une variante qui passe l'adresse
(`f func(*T) float64`, appelée avec `f(&xs[i])`) retrouve le temps de la boucle directe.

Ce que les génériques **ne savent pas** faire : parcourir les champs d'un type, lire ses balises, se brancher sur sa structure. Dès
que le code dépend de la **forme** du type (`Book` a cinq champs, dont `CreatedAt` qui s'appelle
`created_at` en base), il faut soit de la réflexion à l'exécution, soit de la génération de code à la
compilation.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"reflect"
	"slices"
)

type Book struct {
	Title string
	Price float64
}

// AVANT : any et réflexion. Tout est accepté à la compilation.
func sumByField(xs any, field string) float64 {
	v, s := reflect.ValueOf(xs), 0.0
	for i := range v.Len() {
		s += v.Index(i).FieldByName(field).Float()
	}
	return s
}

// MAINTENANT : la fonction dit où est la donnée.
func SumBy[T any](xs []T, f func(T) float64) float64 {
	s := 0.0
	for _, x := range xs {
		s += f(x)
	}
	return s
}

// Variante sans copie des éléments, pour les grosses structs.
func SumByPtr[T any](xs []T, f func(*T) float64) float64 {
	s := 0.0
	for i := range xs {
		s += f(&xs[i])
	}
	return s
}

func MaxBy[T any, K cmp.Ordered](xs []T, key func(T) K) T {
	return slices.MaxFunc(xs, func(a, b T) int { return cmp.Compare(key(a), key(b)) })
}

func main() {
	books := []Book{{"Nana", 8.5}, {"Germinal", 12}, {"La Curée", 9.5}}
	fmt.Println(sumByField(books, "Price"), SumBy(books, func(b Book) float64 { return b.Price }),
		SumByPtr(books, func(b *Book) float64 { return b.Price }))
	fmt.Println(MaxBy(books, func(b Book) float64 { return b.Price }), MaxBy(books, func(b Book) string { return b.Title }))

	// Une faute de frappe : panique d'un côté, refus du compilateur de l'autre.
	func() {
		defer func() { fmt.Println("panique :", recover()) }()
		sumByField(books, "Prix")
	}()
	// SumBy(books, func(b Book) float64 { return b.Prix }) // ERREUR : b.Prix undefined (type Book has no field or method Prix)

	// La limite : dans une fonction générique, T n'a pas de champs. Il faut les demander à l'appelant (f), ou réfléchir.
	fmt.Println(SumBy([]string{"a", "bcd"}, func(s string) float64 { return float64(len(s)) }))
}
```

Sortie :

```
30 30 30
{Germinal 12} {Nana 8.5}
panique : reflect: call of reflect.Value.Float on zero Value
4
```

### Alternative 2 : générer le code

L'idée : faire le travail de la réflexion **une fois, avant la compilation**, et écrire le résultat sous
forme de code Go ordinaire, versionné avec le reste. Les outils :

- `go/parser` et `go/ast` lisent un fichier source et en donnent l'arbre syntaxique : types, champs,
  balises (sous forme de texte : `reflect.StructTag(raw).Lookup("db")` sert aussi à les lire ici) ;
- `text/template` (N4 L8) produit le code ;
- `go/format.Source` le met en forme comme `gofmt` — et rend une erreur si le code généré est
  syntaxiquement faux, ce qui attrape les bugs du générateur ;
- la directive `//go:generate go run ../cmd/dbgen …` dans le fichier source, et la commande
  `go generate ./...`, qui exécute toutes ces directives.

Conventions de l'outillage Go :

- le fichier généré commence par la ligne `// Code generated by … DO NOT EDIT.` (forme exacte reconnue
  par les outils : `go fix`, les éditeurs et les relectures de code savent qu'il ne faut pas le modifier
  à la main) ;
- il est **versionné** : `go build` n'exécute **pas** `go generate`, un utilisateur du paquet doit pouvoir
  compiler sans le générateur ;
- la CI vérifie qu'il est à jour : relancer `go generate` puis `git diff --exit-code` (niveau 12).

C'est la technique de `stringer` (méthodes `String()` pour les constantes), de `sqlc` (N8 L8), des
générateurs de code Protobuf et gRPC (N7 L12).

Un petit générateur complet, qui lit un source **en mémoire** et affiche ce qu'il produit : une méthode `Diff` qui nomme les champs modifiés. Un vrai générateur lirait le fichier et écrirait le résultat à côté, comme `dbgen` plus bas.

`ast.IsGenerated` applique la règle officielle : une ligne de la forme `^// Code generated .* DO NOT EDIT\.$`, avant la clause `package`. Un mot de travers, et le fichier passe pour écrit à la main.

#### Programme complet

```go
package main

import (
	"bytes"
	"fmt"
	"go/ast"
	"go/format"
	"go/parser"
	"go/token"
	"text/template"
)

const source = `package shop

type Book struct {
	Title, Author string
	Price         float64
	stock         int
}
`

var tmpl = template.Must(template.New("diff").Parse(`// Code generated by diffgen; DO NOT EDIT.

package {{.Package}}

// Diff rend le nom des champs exportés qui diffèrent.
func (x {{.Type}}) Diff(y {{.Type}}) []string {
var out []string
{{range .Fields}}if x.{{.}} != y.{{.}} { out = append(out, "{{.}}") }
{{end}}return out
}
`))

func generate(src, typeName string) ([]byte, error) {
	f, err := parser.ParseFile(token.NewFileSet(), "book.go", src, parser.SkipObjectResolution)
	if err != nil {
		return nil, err
	}
	var fields []string
	for n := range ast.Preorder(f) { // itérateur sur tous les nœuds (Go 1.23)
		ts, ok := n.(*ast.TypeSpec)
		if !ok || ts.Name.Name != typeName {
			continue
		}
		st, ok := ts.Type.(*ast.StructType)
		if !ok {
			return nil, fmt.Errorf("%s n'est pas une struct", typeName)
		}
		for _, fl := range st.Fields.List {
			for _, name := range fl.Names { // « Title, Author string » : un champ de l'AST, deux noms
				if name.IsExported() {
					fields = append(fields, name.Name)
				}
			}
		}
	}
	if len(fields) == 0 {
		return nil, fmt.Errorf("type %s introuvable, ou sans champ exporté", typeName)
	}
	var buf bytes.Buffer
	data := map[string]any{"Package": f.Name.Name, "Type": typeName, "Fields": fields}
	if err := tmpl.Execute(&buf, data); err != nil {
		return nil, err
	}
	return format.Source(buf.Bytes())
}

func isGenerated(src string) bool {
	f, err := parser.ParseFile(token.NewFileSet(), "x.go", src, parser.ParseComments)
	return err == nil && ast.IsGenerated(f)
}

func main() {
	code, err := generate(source, "Book")
	if err != nil {
		panic(err)
	}
	fmt.Print(string(code))
	fmt.Println("---")
	_, err = generate(source, "Author")
	fmt.Println(err)
	fmt.Println("reconnu comme généré :", isGenerated(string(code)), isGenerated("// Generated by diffgen, do not edit\n\npackage shop\n"))
}
```

Sortie :

```
// Code generated by diffgen; DO NOT EDIT.

package shop

// Diff rend le nom des champs exportés qui diffèrent.
func (x Book) Diff(y Book) []string {
	var out []string
	if x.Title != y.Title {
		out = append(out, "Title")
	}
	if x.Author != y.Author {
		out = append(out, "Author")
	}
	if x.Price != y.Price {
		out = append(out, "Price")
	}
	return out
}
---
type Author introuvable, ou sans champ exporté
reconnu comme généré : true false
```

### Choisir

| Situation | Outil |
|---|---|
| Même algorithme, types différents (conteneurs, `Map`/`Filter`, tri, cache) | **génériques** |
| Code qui dépend de la structure de **vos** types, connus à la compilation (accès aux bases, sérialisation à fort volume, *mocks*) | **génération de code** |
| Bibliothèque qui doit accepter des types **inconnus** d'elle (encodeurs, chargeurs de configuration, outils de test) | **réflexion**, avec cache de l'analyse |
| Quelques types connus, un comportement par type | une **interface**, ou un `switch` de types |
| Prototype, outil interne, volume faible | la réflexion est acceptable si elle simplifie vraiment |

Coûts cachés à mettre dans la balance : la réflexion déplace les erreurs de la compilation vers
l'exécution ; la génération ajoute une étape de construction et un outil à maintenir ; les génériques
peuvent rendre les signatures difficiles à lire s'ils sont empilés.

Un même besoin, « décrire une valeur », avec quatre outils. Chacun est le bon… pour une situation différente.

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
	"strings"
)

type Book struct {
	Title string
	Price float64
}
type Shelf struct{ Count int }

// 1. Interface : chaque type sait se décrire.
type Describer interface{ Describe() string }

func (b Book) Describe() string { return "livre " + b.Title }

// 2. switch de types : une liste courte et fermée.
func describeScalar(v any) string {
	switch v := v.(type) {
	case int:
		return fmt.Sprint("entier ", v)
	case string:
		return "texte " + v
	default:
		return fmt.Sprintf("non géré : %T", v)
	}
}

// 3. Générique : même algorithme pour tout T, la description d'un élément vient de l'appelant.
func DescribeAll[T any](xs []T, f func(T) string) string {
	var parts []string
	for _, x := range xs {
		parts = append(parts, f(x))
	}
	return strings.Join(parts, " + ")
}

// 4. Réflexion : un type jamais vu, dont on lit la forme.
func describeAny(v any) string {
	rv := reflect.ValueOf(v)
	if rv.Kind() != reflect.Struct {
		return fmt.Sprint(v)
	}
	var parts []string
	for f, fv := range rv.Fields() { // Go 1.26
		if f.IsExported() {
			parts = append(parts, fmt.Sprintf("%s=%v", f.Name, fv))
		}
	}
	return rv.Type().Name() + "{" + strings.Join(parts, ", ") + "}"
}

func main() {
	b := Book{"Nana", 8.5}
	var d Describer = b
	fmt.Println("interface :", d.Describe())
	// d = Shelf{} // ERREUR : Shelf does not implement Describer (missing method Describe)
	fmt.Println("switch    :", describeScalar(3), "|", describeScalar("x"), "|", describeScalar(b))
	fmt.Println("générique :", DescribeAll([]Book{b, {"Germinal", 12}}, Book.Describe))
	fmt.Println("réflexion :", describeAny(b), "|", describeAny(Shelf{4}))
	// 5. La génération écrirait le corps de Describe à la place du développeur : voir la section précédente.
}
```

Sortie :

```
interface : livre Nana
switch    : entier 3 | texte x | non géré : main.Book
générique : livre Nana + livre Germinal
réflexion : Book{Title=Nana, Price=8.5} | Shelf{Count=4}
```

## Exemple

Un générateur qui lit les balises `db` d'un fichier source et produit la liste des colonnes et les
destinations de `Scan` — le travail que GORM fait par réflexion à chaque requête (N8 L8). Puis un test qui
vérifie que le code généré et la version réflexive donnent le même résultat, et un benchmark.

```go
// Fichier : model/model.go
package model

//go:generate go run ../cmd/dbgen -file model.go -out model_db.go

import "time"

type Book struct {
	ID        int64     `db:"id"`
	Title     string    `db:"title"`
	Author    string    `db:"author"`
	Price     float64   `db:"price"`
	CreatedAt time.Time `db:"created_at"`
	cache     string    // pas de balise : ignoré
}
```

```go
// Fichier : cmd/dbgen/main.go
// dbgen lit un fichier Go et génère, pour chaque struct dont des champs ont une balise db,
// les fonctions Columns et ScanDest. Aucune réflexion à l'exécution : tout est décidé ici.
package main

import (
	"bytes"
	"flag"
	"go/ast"
	"go/format"
	"go/parser"
	"go/token"
	"log"
	"os"
	"reflect"
	"strconv"
	"strings"
	"text/template"
)

type field struct{ Name, Column string }
type model struct {
	Name   string
	Fields []field
}

var tmpl = template.Must(template.New("").Parse(`// Code generated by dbgen; DO NOT EDIT.

package {{.Package}}
{{range .Models}}
// Columns{{.Name}} est la liste des colonnes, dans l'ordre de ScanDest.
const Columns{{.Name}} = "{{range $i, $f := .Fields}}{{if $i}}, {{end}}{{$f.Column}}{{end}}"

// ScanDest rend les destinations de Scan, dans l'ordre de Columns{{.Name}}.
func (x *{{.Name}}) ScanDest() []any {
	return []any{ {{- range $i, $f := .Fields}}{{if $i}}, {{end}}&x.{{$f.Name}}{{end -}} }
}
{{end}}`))

func main() {
	file := flag.String("file", "", "fichier source")
	out := flag.String("out", "", "fichier généré")
	flag.Parse()

	fset := token.NewFileSet()
	f, err := parser.ParseFile(fset, *file, nil, 0)
	if err != nil {
		log.Fatal(err)
	}
	var models []model
	ast.Inspect(f, func(n ast.Node) bool {
		ts, ok := n.(*ast.TypeSpec)
		if !ok {
			return true
		}
		st, ok := ts.Type.(*ast.StructType)
		if !ok {
			return true
		}
		m := model{Name: ts.Name.Name}
		for _, fl := range st.Fields.List {
			if fl.Tag == nil || len(fl.Names) != 1 {
				continue
			}
			raw, _ := strconv.Unquote(fl.Tag.Value) // la balise telle qu'écrite dans le source
			col, ok := reflect.StructTag(raw).Lookup("db")
			if !ok || !fl.Names[0].IsExported() {
				continue
			}
			m.Fields = append(m.Fields, field{fl.Names[0].Name, strings.TrimSpace(col)})
		}
		if len(m.Fields) > 0 {
			models = append(models, m)
		}
		return false
	})
	var buf bytes.Buffer
	if err := tmpl.Execute(&buf, map[string]any{"Package": f.Name.Name, "Models": models}); err != nil {
		log.Fatal(err)
	}
	src, err := format.Source(buf.Bytes()) // même mise en forme que gofmt
	if err != nil {
		log.Fatalf("code généré invalide : %v\n%s", err, buf.Bytes())
	}
	if err := os.WriteFile(*out, src, 0o644); err != nil {
		log.Fatal(err)
	}
}
```

```go
// Fichier : model/model_db.go
// Code generated by dbgen; DO NOT EDIT.

package model

// ColumnsBook est la liste des colonnes, dans l'ordre de ScanDest.
const ColumnsBook = "id, title, author, price, created_at"

// ScanDest rend les destinations de Scan, dans l'ordre de ColumnsBook.
func (x *Book) ScanDest() []any {
	return []any{&x.ID, &x.Title, &x.Author, &x.Price, &x.CreatedAt}
}
```

```go
// Fichier : model/reflect.go
package model

import (
	"reflect"
	"strings"
	"sync"
)

// ScanDestReflect fait la même chose que ScanDest, par réflexion, à chaque appel.
func ScanDestReflect(ptr any) (string, []any) {
	v := reflect.ValueOf(ptr).Elem()
	t := v.Type()
	var cols []string
	var dest []any
	for i := range t.NumField() {
		col, ok := t.Field(i).Tag.Lookup("db")
		if !ok || !t.Field(i).IsExported() {
			continue
		}
		cols = append(cols, col)
		dest = append(dest, v.Field(i).Addr().Interface())
	}
	return strings.Join(cols, ", "), dest
}

// La même chose, avec l'analyse du type mise en cache (ce que font les bibliothèques sérieuses).
type plan struct {
	cols  string
	index []int
}

var plans sync.Map

func ScanDestCached(ptr any) (string, []any) {
	v := reflect.ValueOf(ptr).Elem()
	t := v.Type()
	p, ok := plans.Load(t)
	if !ok {
		var cols []string
		var idx []int
		for i := range t.NumField() {
			if col, ok := t.Field(i).Tag.Lookup("db"); ok && t.Field(i).IsExported() {
				cols, idx = append(cols, col), append(idx, i)
			}
		}
		p, _ = plans.LoadOrStore(t, plan{strings.Join(cols, ", "), idx})
	}
	pl := p.(plan)
	dest := make([]any, len(pl.index))
	for i, fi := range pl.index {
		dest[i] = v.Field(fi).Addr().Interface()
	}
	return pl.cols, dest
}
```

```go
// Fichier : model/model_test.go
package model

import (
	"reflect"
	"testing"
)

func TestGeneratedMatchesReflect(t *testing.T) {
	var b Book
	cols, dest := ScanDestReflect(&b)
	if cols != ColumnsBook {
		t.Fatalf("colonnes : %q contre %q", cols, ColumnsBook)
	}
	gen := b.ScanDest()
	if len(gen) != len(dest) {
		t.Fatalf("%d destinations contre %d", len(gen), len(dest))
	}
	for i := range gen {
		// Mêmes adresses : les deux pointent vers les mêmes champs de b.
		if reflect.ValueOf(gen[i]).Pointer() != reflect.ValueOf(dest[i]).Pointer() {
			t.Errorf("destination %d différente", i)
		}
	}
}

var sink []any

func BenchmarkScanDest(b *testing.B) {
	var book Book
	b.Run("genere", func(b *testing.B) {
		for b.Loop() {
			sink = book.ScanDest()
		}
	})
	b.Run("reflexion", func(b *testing.B) {
		for b.Loop() {
			_, sink = ScanDestReflect(&book)
		}
	})
	b.Run("reflexion-cache", func(b *testing.B) {
		for b.Loop() {
			_, sink = ScanDestCached(&book)
		}
	})
}
```
Utilisation :

```sh
cd model
go generate          # exécute : go run ../cmd/dbgen -file model.go -out model_db.go
go test ./...
go test -bench . -benchmem .
```

Sortie du benchmark (extrait) :

```
BenchmarkScanDest/genere-8              39.33 ns/op     80 B/op    1 allocs/op
BenchmarkScanDest/reflexion-8         1096    ns/op    432 B/op    5 allocs/op
BenchmarkScanDest/reflexion-cache-8    176.4  ns/op     80 B/op    1 allocs/op
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `//go:generate go run ../cmd/dbgen …` | La commande à exécuter, à côté du code qu'elle concerne ; lancée par `go generate`, jamais par `go build`. |
| `parser.ParseFile` + `ast.Inspect` | Le générateur lit le **source**, pas des valeurs : il voit les types sans les exécuter. |
| `strconv.Unquote(fl.Tag.Value)` puis `reflect.StructTag(raw).Lookup` | La balise est un littéral dans l'AST ; une fois décodée, on réutilise l'analyseur de balises standard. |
| `fl.Names[0].IsExported()` | Même règle qu'à l'exécution : `cache` n'a pas de balise, et un champ non exporté ne serait de toute façon pas accessible depuis un autre paquet. |
| `template` + `format.Source` | Code produit lisible et vérifié syntaxiquement ; une erreur du générateur est signalée avec le code fautif. |
| `// Code generated by dbgen; DO NOT EDIT.` | La convention reconnue par l'outillage. |
| `ColumnsBook` constante | Utilisable dans une requête : `"SELECT " + ColumnsBook + " FROM books"`, sans risque de décalage avec `ScanDest`. |
| `TestGeneratedMatchesReflect` | Compare les **adresses** des destinations : le code généré pointe vers les mêmes champs que la version réflexive. |
| `ScanDestCached` | La réflexion « bien faite » : analyse une fois par type (`sync.Map`), puis seulement l'accès aux champs. |
| Écarts mesurés | Généré ×28 plus rapide que la réflexion naïve, ×4,5 que la réflexion avec cache ; 1 allocation (la slice rendue) contre 5. |

## Erreurs fréquentes

1. **Utiliser `reflect` pour un algorithme générique** que les génériques exprimeraient.
2. **Réanalyser le type à chaque appel** dans du code réflexif fréquent.
3. **Ne pas versionner le code généré**, ou le modifier à la main.
4. **Oublier de régénérer** après une modification du type : le code généré décrit l'ancienne version.
   (Les tests comme `TestGeneratedMatchesReflect`, ou la vérification en CI, l'attrapent.)
5. **Un générateur qui produit du code mal formé** sans `format.Source` pour le signaler.
6. **Optimiser la réflexion sans mesure** : souvent le coût est ailleurs (réseau, base, analyse de texte,
   comme dans le décodeur CSV de la leçon 2).
7. **Écrire une boucle serrée directement dans le corps de `for b.Loop()`** : les variables affectées y sont
   gardées en vie, et la mesure ne représente pas le code réel. L'écrire dans une fonction.

Les erreurs 1 et 2, côte à côte avec leur correction.

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
	"slices"
	"sync"
	"testing"
)

// 1. FAUTE : de la réflexion pour un algorithme que les génériques expriment.
func containsReflect(xs, x any) bool {
	v := reflect.ValueOf(xs)
	for i := range v.Len() {
		if reflect.DeepEqual(v.Index(i).Interface(), x) {
			return true
		}
	}
	return false
}

type Book struct {
	ID    int64  `db:"id"`
	Title string `db:"title"`
}

// 2. FAUTE : le type est réanalysé à chaque appel.
func columns(t reflect.Type) []string {
	var out []string
	for f := range t.Fields() {
		if c, ok := f.Tag.Lookup("db"); ok {
			out = append(out, c)
		}
	}
	return out
}

var cache sync.Map // reflect.Type → []string

func columnsCached(t reflect.Type) []string {
	if c, ok := cache.Load(t); ok {
		return c.([]string)
	}
	c, _ := cache.LoadOrStore(t, columns(t))
	return c.([]string)
}

func main() {
	ids := []int64{1, 2, 3}
	fmt.Println("réflexion :", containsReflect(ids, 2), "(2 est un int, pas un int64 : faux, sans un mot)")
	fmt.Println("générique :", slices.Contains(ids, 2)) // 2 devient un int64 à la compilation
	// slices.Contains(ids, "2") // ERREUR : cannot use "2"

	t := reflect.TypeFor[Book]()
	fmt.Println(columns(t), slices.Equal(columns(t), columnsCached(t)))
	fmt.Println("sans cache, alloue à chaque appel :", testing.AllocsPerRun(100, func() { columns(t) }) > 0)
	fmt.Println("avec cache, allocations           :", testing.AllocsPerRun(100, func() { columnsCached(t) }))
}
```

Sortie :

```
réflexion : false (2 est un int, pas un int64 : faux, sans un mot)
générique : true
[id title] true
sans cache, alloue à chaque appel : true
avec cache, allocations           : 0
```

## Bonnes pratiques Go

- Dans l'ordre : types concrets, interfaces, génériques, génération, réflexion.
- Réflexion : analyse du type une fois, en cache ; accès par index, jamais par nom dans une boucle.
- Génération : `go:generate` à côté du code, en-tête `DO NOT EDIT`, fichier versionné, vérifié en CI.
- Un test qui compare la sortie générée à une référence (réflexive ou écrite à la main).
- Mesurer (N5 L6) avant et après ; ne garder que ce qui change la mesure de façon significative.

Quand la réflexion est nécessaire, la concentrer dans la **préparation** : le champ est cherché et vérifié une fois, et le reste du programme ne voit qu'une fonction typée.

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
)

type Book struct {
	Title string  `col:"title"`
	Price float64 `col:"price"`
}

// Getter cherche UNE FOIS le champ de T marqué col:"name" et vérifie son type.
func Getter[T, V any](name string) (func(*T) V, error) {
	t := reflect.TypeFor[T]()
	if t.Kind() != reflect.Struct {
		return nil, fmt.Errorf("%s n'est pas une struct", t)
	}
	for f := range t.Fields() {
		if f.Tag.Get("col") != name || !f.IsExported() {
			continue
		}
		if want := reflect.TypeFor[V](); f.Type != want {
			return nil, fmt.Errorf("colonne %q : %s, pas %s", name, f.Type, want)
		}
		i := f.Index[0]
		return func(x *T) V { // accès par index
			v, _ := reflect.TypeAssert[V](reflect.ValueOf(x).Elem().Field(i))
			return v
		}, nil
	}
	return nil, fmt.Errorf("%s n'a pas de colonne %q", t, name)
}

func main() {
	price, err := Getter[Book, float64]("price")
	if err != nil {
		panic(err)
	}
	books := []Book{{"Nana", 8.5}, {"Germinal", 12}}
	total := 0.0
	for i := range books {
		total += price(&books[i]) // aucune erreur possible ici
	}
	fmt.Println("total :", total)

	// Comparer à une référence écrite à la main : le test qui protège du décalage.
	for i := range books {
		fmt.Println(books[i].Title, price(&books[i]) == books[i].Price)
	}

	_, err = Getter[Book, float64]("prix")
	fmt.Println(err)
	_, err = Getter[Book, int]("price")
	fmt.Println(err)
}
```

Sortie :

```
total : 20.5
Nana true
Germinal true
main.Book n'a pas de colonne "prix"
colonne "price" : float64, pas int
```

## Ce que je dois retenir

- La réflexion coûte de ×8 à ×50 (et plus) par rapport au code direct ; l'essentiel du coût est
  l'analyse du type, que le cache supprime.
- Génériques : même code, types différents, sans le coût de la réflexion (attention seulement aux copies
  de grosses structs) — mais aucun accès à la structure du type.
- Génération : le travail de la réflexion fait une fois, avant la compilation ; code ordinaire, vérifié,
  rapide.
- `go generate` n'est pas lancé par `go build` : le code généré est versionné et vérifié en CI.
- La réflexion reste le bon outil pour les bibliothèques qui doivent accepter des types qu'elles ne
  connaissent pas.

---

➡️ [Exercices](exercices.md)
