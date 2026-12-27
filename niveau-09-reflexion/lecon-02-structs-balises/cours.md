# Leçon 2 — Structs, champs et balises

> Les balises de struct (`json:"name,omitempty"`, `db:"created_at"`) sont la façon dont Go attache des
> métadonnées aux champs. Le compilateur les ignore ; seule la réflexion les lit. Cette leçon apprend à
> parcourir les champs d'une struct, à lire et interpréter des balises, et à **remplir** une struct à
> partir de données textuelles : exactement ce que font `encoding/json`, les *mappers* de bases de
> données et les chargeurs de configuration. On en écrit un, complet.

## Objectifs

1. Parcourir les champs d'une struct : nom, type, visibilité, balise, position.
2. Lire une balise avec `Tag.Get` et `Tag.Lookup`, et respecter sa syntaxe.
3. Remplir les champs d'une struct depuis des chaînes, sorte par sorte, avec des erreurs utiles.
4. Gérer les structs imbriquées et les champs embarqués (`VisibleFields`).
5. Connaître les pièges : balise mal formée silencieuse, champ non exporté, type particulier
   (`time.Duration`) caché derrière une sorte ordinaire.

## Explication

### Deux vues d'un champ

Une struct se décrit côté **type** et côté **valeur** :

```go
t := v.Type()           // reflect.Type de la struct
for i := range t.NumField() {
	sf := t.Field(i)    // reflect.StructField : Name, Type, Tag, Index, Anonymous, IsExported()
	fv := v.Field(i)    // reflect.Value : la valeur du champ dans CETTE struct
}
```

Le nom, le type et la balise sont des propriétés du **type** : identiques pour toutes les valeurs. La
valeur du champ appartient à la `Value`. Pour **modifier** un champ, il faut que la struct soit
modifiable (obtenue à travers un pointeur, leçon 1) **et** que le champ soit exporté :
`sf.IsExported()` le dit avant toute tentative.

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
)

type Book struct {
	Title string `json:"title"`
	Pages int
	notes string
}

func main() {
	a := Book{"Nana", 480, "x"}
	b := Book{"Germinal", 590, "y"}

	// Le côté TYPE : commun à toutes les valeurs. t.Fields() (Go 1.26) évite les indices.
	t := reflect.TypeFor[Book]()
	for sf := range t.Fields() {
		fmt.Printf("%-6s type=%-7s index=%v exporté=%-5t balise=%q\n", sf.Name, sf.Type, sf.Index, sf.IsExported(), sf.Tag)
	}

	// Le côté VALEUR : propre à chaque struct.
	for i := range t.NumField() {
		fmt.Println(t.Field(i).Name, ":", reflect.ValueOf(a).Field(i), "/", reflect.ValueOf(b).Field(i))
	}

	// Modifiable = struct obtenue par pointeur ET champ exporté.
	byValue, byPointer := reflect.ValueOf(a), reflect.ValueOf(&a).Elem()
	for i := range t.NumField() {
		fmt.Printf("%-6s CanSet : par valeur %-5t par pointeur %t\n", t.Field(i).Name, byValue.Field(i).CanSet(), byPointer.Field(i).CanSet())
	}
	byPointer.Field(1).SetInt(500)
	fmt.Printf("%+v\n", a)
}
```

Sortie :

```
Title  type=string  index=[0] exporté=true  balise="json:\"title\""
Pages  type=int     index=[1] exporté=true  balise=""
notes  type=string  index=[2] exporté=false balise=""
Title : Nana / Germinal
Pages : 480 / 590
notes : x / y
Title  CanSet : par valeur false par pointeur true
Pages  CanSet : par valeur false par pointeur true
notes  CanSet : par valeur false par pointeur false
{Title:Nana Pages:500 notes:x}
```

### La syntaxe des balises

Une balise est une **chaîne littérale** (souvent entre accents graves) qui suit une convention :
des paires `clé:"valeur"` séparées par des **espaces**, sans espace autour des deux-points.

```go
Addr string `env:"ADDR" default:":8080"`
```

- `sf.Tag.Get("env")` rend `"ADDR"`, ou `""` si la clé est absente.
- `sf.Tag.Lookup("default")` rend la valeur **et** un booléen : il distingue « absente » de « présente
  mais vide » (`default:""`), ce que `Get` ne peut pas faire.
- La **valeur** est libre ; chaque bibliothèque y définit ses options, par convention après une virgule :
  `json:"name,omitempty"`, `json:"-"` (ignorer le champ), ou ici `env:"URL,required"`. On la découpe avec
  `strings.Cut(tag, ",")`.

Une balise mal formée n'est **pas** une erreur de compilation. `Get` rend alors `""` en silence pour la
clé mal écrite **et pour toutes celles qui la suivent** : l'analyse s'arrête à la première faute. Mesuré :

```go
A int `env: "A"`               // espace après les deux-points
B int `env:"B",default:"1"`    // virgule au lieu d'un espace
// A : Tag.Get("env") → ""
// B : Tag.Get("env") → "B"   Tag.Get("default") → ""   (la première paire est valide)
```

`go vet` (analyseur `structtag`) les détecte :

```
struct field tag `env: "A"` not compatible with reflect.StructTag.Get: bad syntax for struct tag value
struct field tag `env:"B",default:"1"` not compatible with reflect.StructTag.Get: key:"value" pairs not separated by spaces
```

Une raison de plus pour que `go vet` tourne sur chaque modification (N5 L8).

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
	"slices"
	"strings"
)

type Product struct {
	SKU   string `db:"sku" json:"sku,omitempty" help:"référence \"courte\" du produit"`
	Label string `db:"label,unique,index" json:"-"`
	Note  string `json:""`
	Stock int
}

func main() {
	t := reflect.TypeFor[Product]()

	// Get ne distingue pas « absente » de « vide » ; Lookup, si.
	for sf := range t.Fields() {
		v, ok := sf.Tag.Lookup("json")
		fmt.Printf("%-5s Get=%-15q Lookup=%q, %t\n", sf.Name, sf.Tag.Get("json"), v, ok)
	}

	// La valeur suit la syntaxe d'une chaîne Go : les guillemets s'échappent.
	sku, _ := t.FieldByName("SKU")
	fmt.Println(sku.Tag.Get("help"))

	// Nom puis options : une convention de chaque bibliothèque, pas du langage.
	label, _ := t.FieldByName("Label")
	name, opts, _ := strings.Cut(label.Tag.Get("db"), ",")
	fmt.Println(name, strings.Split(opts, ","), "index ?", slices.Contains(strings.Split(opts, ","), "index"))

	// Une balise fait partie du TYPE : deux structs qui ne diffèrent que par elle sont deux types.
	type A struct {
		X int `json:"x"`
	}
	type B struct{ X int }
	fmt.Println(reflect.TypeFor[A]().AssignableTo(reflect.TypeFor[B]()), B(A{X: 3})) // la conversion les ignore
}
```

Sortie :

```
SKU   Get="sku,omitempty" Lookup="sku,omitempty", true
Label Get="-"             Lookup="-", true
Note  Get=""              Lookup="", true
Stock Get=""              Lookup="", false
référence "courte" du produit
label [unique index] index ? true
false {3}
```

### Remplir un champ

Le schéma d'un remplisseur : lire la donnée brute (une chaîne), choisir l'analyse selon la **sorte** du
champ, puis `Set…` :

| Sorte | Analyse | Écriture |
|---|---|---|
| `String` | — | `f.SetString(raw)` |
| entiers | `strconv.ParseInt(raw, 10, f.Type().Bits())` | `f.SetInt(n)` |
| `Bool` | `strconv.ParseBool` | `f.SetBool(b)` |
| `Float64`… | `strconv.ParseFloat(raw, f.Type().Bits())` | `f.SetFloat(x)` |
| `Slice` | découper, convertir chaque élément | `f.Set(…)` |

Deux détails qui distinguent un code correct d'un code qui « marche » :

- **La taille du champ** : `f.Type().Bits()` donne 8 pour un `int8`. Passé à `ParseInt`, il fait
  refuser `300` (`value out of range`). Sans cela, `SetInt(300)` sur un `int8` tronquerait **en
  silence** à 44.
- **Le type avant la sorte** : `time.Duration` est de sorte `int64`. Un remplisseur qui ne regarde que la
  sorte lirait `"5s"` avec `ParseInt` et échouerait, ou lirait `"5000000000"` pour 5 secondes. On teste
  donc les **types particuliers** d'abord (`f.Type() == reflect.TypeFor[time.Duration]()`), puis la sorte.
  `encoding/json` fait de même, de façon générale : si le type implémente `json.Unmarshaler` ou
  `encoding.TextUnmarshaler`, il lui délègue l'analyse (exercice intermédiaire).

Le même tableau, pour un type **choisi à l'exécution**. `Bits()` évite la troncature silencieuse, montrée à la dernière ligne.

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
	"strconv"
	"strings"
	"time"
)

// Parse convertit raw vers le type T, y compris pour un type nommé.
func Parse[T any](raw string) (T, error) {
	var out T
	f := reflect.ValueOf(&out).Elem()
	err := fill(f, raw, &out) // avant le return : l'ordre de lecture de out ne serait pas garanti
	return out, err
}

func fill[T any](f reflect.Value, raw string, out *T) error {
	if d, ok := any(out).(*time.Duration); ok { // le type précis d'abord
		var err error
		*d, err = time.ParseDuration(raw)
		return err
	}
	switch f.Kind() { // puis la sorte
	case reflect.String:
		f.SetString(raw)
	case reflect.Int, reflect.Int8, reflect.Int16, reflect.Int32, reflect.Int64:
		n, err := strconv.ParseInt(raw, 10, f.Type().Bits())
		if err != nil {
			return err
		}
		f.SetInt(n)
	case reflect.Bool:
		b, err := strconv.ParseBool(raw)
		if err != nil {
			return err
		}
		f.SetBool(b)
	case reflect.Slice:
		if f.Type().Elem().Kind() != reflect.String {
			return fmt.Errorf("type %s non géré", f.Type())
		}
		f.Set(reflect.ValueOf(strings.Fields(raw)).Convert(f.Type()))
	default:
		return fmt.Errorf("type %s non géré", f.Type())
	}
	return nil
}

type (
	Level int8
	Tags  []string
)

func show[T any](raw string) {
	v, err := Parse[T](raw)
	fmt.Printf("%-13s %-8q → %v, %v\n", reflect.TypeFor[T](), raw, v, err)
}

func main() {
	show[int]("42")
	show[Level]("7")
	show[Level]("300") // 300 ne tient pas dans un int8
	show[bool]("oui")
	show[Tags]("go sql")
	show[time.Duration]("1m30s")
	show[chan int]("x")

	// Ce que Bits() évite : SetInt ne vérifie rien.
	var l Level
	reflect.ValueOf(&l).Elem().SetInt(300)
	fmt.Println("SetInt(300) sur un int8 :", l)
}
```

Sortie :

```
int           "42"     → 42, <nil>
main.Level    "7"      → 7, <nil>
main.Level    "300"    → 0, strconv.ParseInt: parsing "300": value out of range
bool          "oui"    → false, strconv.ParseBool: parsing "oui": invalid syntax
main.Tags     "go sql" → [go sql], <nil>
time.Duration "1m30s"  → 1m30s, <nil>
chan int      "x"      → <nil>, type chan int non géré
SetInt(300) sur un int8 : 44
```

### Imbrication et champs embarqués

- Une struct **imbriquée** (champ `DB DBConfig`) se traite récursivement ; la balise du champ peut servir
  de préfixe (`DB_` + `URL` → `DB_URL`).
- Un champ **embarqué** (N2 L5) apparaît comme **un seul** champ, `Anonymous == true`, dans
  `t.Field(i)` : `NumField()` d'une struct `User{Base; Name}` vaut 2, et `ID` (promu depuis `Base`)
  n'apparaît pas directement. `reflect.VisibleFields(t)` rend tous les champs **visibles**, promus
  compris, avec leur chemin d'accès (`Index` : `[0 0]` pour `User.Base.ID`), utilisable avec
  `v.FieldByIndex`. `encoding/json` aplatit aussi les champs embarqués, avec son propre parcours et des
  règles en plus (la balise `json` peut renommer un champ, ce qui change les conflits de noms). Attention
  à un embarquement par **pointeur** : si ce pointeur est nil, `v.FieldByIndex` panique, alors que
  `v.FieldByIndexErr` rend une erreur.

L'exercice E1 lit les balises des champs promus. Ici, on s'intéresse aux chemins (`Index`), au **masquage**, et au pointeur embarqué nil.

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
)

type Base struct {
	ID   int
	Name string
}

type Audit struct{ By string }

type User struct {
	Base          // embarqué par valeur
	*Audit        // embarqué par pointeur
	Name   string // masque Base.Name
	Home   struct{ City string }
}

func main() {
	t := reflect.TypeFor[User]()
	fmt.Println("NumField :", t.NumField())
	for i := range t.NumField() {
		sf := t.Field(i)
		fmt.Printf("  %-5s embarqué=%t\n", sf.Name, sf.Anonymous)
	}

	fmt.Println("VisibleFields :")
	for _, sf := range reflect.VisibleFields(t) { // Home.City n'est pas promu : il n'y figure pas
		fmt.Printf("  %-5s index=%v\n", sf.Name, sf.Index)
	}

	u := User{Base: Base{ID: 7, Name: "caché"}, Name: "Awa"}
	v := reflect.ValueOf(&u).Elem()
	id, _ := t.FieldByName("ID") // suit la promotion, comme u.ID
	v.FieldByIndex(id.Index).SetInt(8)
	fmt.Println("ID :", u.ID, "| Name :", v.FieldByName("Name"), "| Base.Name :", v.FieldByIndex([]int{0, 1}))

	// Audit est nil : le chemin vers By traverse un pointeur nil.
	by, _ := t.FieldByName("By")
	_, err := v.FieldByIndexErr(by.Index)
	fmt.Println("By :", err)
	u.Audit = &Audit{"Léo"}
	f, err := v.FieldByIndexErr(by.Index)
	fmt.Println("By :", f, err)
}
```

Sortie :

```
NumField : 4
  Base  embarqué=true
  Audit embarqué=true
  Name  embarqué=false
  Home  embarqué=false
VisibleFields :
  Base  index=[0]
  ID    index=[0 0]
  Audit index=[1]
  By    index=[1 0]
  Name  index=[2]
  Home  index=[3]
ID : 8 | Name : Awa | Base.Name : caché
By : reflect: indirection through nil pointer to embedded struct field Audit
By : Léo <nil>
```

### Rendre toutes les erreurs

Un chargeur de configuration qui s'arrête à la première erreur oblige l'utilisateur à corriger,
relancer, corriger, relancer. Accumuler les erreurs et les rendre ensemble avec `errors.Join` (N2 L6)
donne la liste complète du premier coup — et `main` refuse de démarrer, avec un message clair (N7 L9).

Sans réflexion : seulement la technique d'accumulation. `errors.Join` ignore les nil, et `errors.Is` retrouve chaque cause dans le résultat.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"strconv"
)

var ErrMissing = errors.New("obligatoire")

type source map[string]string

func (s source) port(key string, dst *int) error {
	raw, ok := s[key]
	if !ok {
		return fmt.Errorf("%s : %w", key, ErrMissing)
	}
	n, err := strconv.Atoi(raw)
	if err != nil {
		return fmt.Errorf("%s=%q : %w", key, raw, err)
	}
	*dst = n
	return nil
}

func main() {
	src := source{"HTTP_PORT": "8080", "GRPC_PORT": "neuf mille"}
	var http, grpc, admin int

	// S'arrêter à la première erreur : l'utilisateur découvre ADMIN_PORT au lancement suivant.
	first := func() error {
		for _, f := range []struct {
			key string
			dst *int
		}{{"HTTP_PORT", &http}, {"GRPC_PORT", &grpc}, {"ADMIN_PORT", &admin}} {
			if err := src.port(f.key, f.dst); err != nil {
				return err
			}
		}
		return nil
	}
	fmt.Println("une par une :", first())

	all := errors.Join(src.port("HTTP_PORT", &http), src.port("GRPC_PORT", &grpc), src.port("ADMIN_PORT", &admin))
	fmt.Printf("ensemble :\n%v\n", all)
	fmt.Println("Is(ErrMissing) :", errors.Is(all, ErrMissing), "| Is(ErrSyntax) :", errors.Is(all, strconv.ErrSyntax))
	fmt.Println("tout va bien :", errors.Join(nil, nil) == nil)
}
```

Sortie :

```
une par une : GRPC_PORT="neuf mille" : strconv.Atoi: parsing "neuf mille": invalid syntax
ensemble :
GRPC_PORT="neuf mille" : strconv.Atoi: parsing "neuf mille": invalid syntax
ADMIN_PORT : obligatoire
Is(ErrMissing) : true | Is(ErrSyntax) : true
tout va bien : true
```

### Le coût

Parcourir les champs et analyser les balises à **chaque** appel est coûteux. Les bibliothèques sérieuses
analysent un type **une fois**, gardent le résultat dans un cache indexé par `reflect.Type` (souvent un
`sync.Map`, N6 L7), et ne refont que le travail propre à la valeur. Pour un chargeur de configuration
appelé une fois au démarrage, c'est inutile ; pour un encodeur appelé un million de fois, c'est
indispensable (leçon 4).

Un cache par type, réduit à l'essentiel. Le compteur montre que l'analyse n'a lieu qu'une fois par type, même avec 100 goroutines ; la leçon 4 mesure le gain.

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
	"strings"
	"sync"
	"sync/atomic"
)

var (
	analyses atomic.Int64
	cache    sync.Map // reflect.Type → func() []string
)

// columns rend les noms de la balise db. sync.OnceValue garantit UNE analyse par type.
func columns(t reflect.Type) []string {
	f, ok := cache.Load(t)
	if !ok {
		f, _ = cache.LoadOrStore(t, sync.OnceValue(func() []string {
			analyses.Add(1)
			var cols []string
			for sf := range t.Fields() {
				if c, ok := sf.Tag.Lookup("db"); ok {
					cols = append(cols, c)
				}
			}
			return cols
		}))
	}
	return f.(func() []string)()
}

type Book struct {
	ID    int    `db:"id"`
	Title string `db:"title"`
	cache string
}

type User struct {
	Email string `db:"email"`
}

func main() {
	var wg sync.WaitGroup
	for range 100 {
		wg.Go(func() {
			columns(reflect.TypeFor[Book]())
			columns(reflect.TypeFor[User]())
		})
	}
	wg.Wait()
	fmt.Println(strings.Join(columns(reflect.TypeFor[Book]()), ", "), "|", columns(reflect.TypeFor[User]()))
	fmt.Println("201 appels, analyses :", analyses.Load())
}
```

Sortie :

```
id, title | [email]
201 appels, analyses : 2
```

## Exemple

Un chargeur de configuration piloté par balises : valeurs par défaut, champs obligatoires, structs
imbriquées avec préfixe, durées, listes, et toutes les erreurs en une fois. La source des valeurs est une
fonction injectée : `os.LookupEnv` en production, une `map` dans les tests.

```go
package main

import (
	"errors"
	"fmt"
	"reflect"
	"strconv"
	"strings"
	"time"
)

type DBConfig struct {
	URL      string `env:"URL,required"`
	MaxConns int    `env:"MAX_CONNS" default:"10"`
}

type Config struct {
	Addr     string        `env:"ADDR" default:":8080"`
	Workers  int8          `env:"WORKERS" default:"4"`
	Debug    bool          `env:"DEBUG"`
	Timeout  time.Duration `env:"TIMEOUT" default:"5s"`
	Origins  []string      `env:"ORIGINS"` // valeurs séparées par des virgules
	DB       DBConfig      `env:"DB_"`     // struct imbriquée : le nom sert de préfixe
	internal int           // non exporté : ignoré
}

var durationType = reflect.TypeFor[time.Duration]()

// Load remplit la struct pointée par dst à partir de lookup (os.LookupEnv en production).
// Toutes les erreurs sont rendues ensemble.
func Load(dst any, lookup func(string) (string, bool)) error {
	v := reflect.ValueOf(dst)
	if v.Kind() != reflect.Pointer || v.IsNil() || v.Elem().Kind() != reflect.Struct {
		return fmt.Errorf("Load : pointeur vers une struct attendu, reçu %T", dst)
	}
	return load(v.Elem(), "", lookup)
}

func load(v reflect.Value, prefix string, lookup func(string) (string, bool)) error {
	t := v.Type()
	var errs []error
	for i := range t.NumField() {
		sf := t.Field(i) // reflect.StructField : nom, type, balise…
		if !sf.IsExported() {
			continue
		}
		tag, ok := sf.Tag.Lookup("env")
		if !ok {
			continue
		}
		name, opts, _ := strings.Cut(tag, ",")
		key := prefix + name
		field := v.Field(i)

		if field.Kind() == reflect.Struct && field.Type() != durationType {
			if err := load(field, key, lookup); err != nil {
				errs = append(errs, err)
			}
			continue
		}
		raw, found := lookup(key)
		if !found {
			def, hasDef := sf.Tag.Lookup("default")
			switch {
			case hasDef:
				raw = def
			case opts == "required":
				errs = append(errs, fmt.Errorf("%s : obligatoire", key))
				continue
			default:
				continue // valeur zéro conservée
			}
		}
		if err := set(field, raw); err != nil {
			errs = append(errs, fmt.Errorf("%s=%q : %w", key, raw, err))
		}
	}
	return errors.Join(errs...)
}

func set(f reflect.Value, raw string) error {
	if f.Type() == durationType { // un type précis AVANT sa sorte (int64)
		d, err := time.ParseDuration(raw)
		if err != nil {
			return err
		}
		f.SetInt(int64(d))
		return nil
	}
	switch f.Kind() {
	case reflect.String:
		f.SetString(raw)
	case reflect.Int, reflect.Int8, reflect.Int16, reflect.Int32, reflect.Int64:
		n, err := strconv.ParseInt(raw, 10, f.Type().Bits()) // borne selon la taille du champ
		if err != nil {
			return err
		}
		f.SetInt(n)
	case reflect.Bool:
		b, err := strconv.ParseBool(raw)
		if err != nil {
			return err
		}
		f.SetBool(b)
	case reflect.Slice:
		if f.Type().Elem().Kind() != reflect.String {
			return fmt.Errorf("type %s non géré", f.Type())
		}
		parts := strings.Split(raw, ",")
		f.Set(reflect.ValueOf(parts).Convert(f.Type()))
	default:
		return fmt.Errorf("type %s non géré", f.Type())
	}
	return nil
}

func env(m map[string]string) func(string) (string, bool) {
	return func(k string) (string, bool) { v, ok := m[k]; return v, ok }
}

func main() {
	var cfg Config
	err := Load(&cfg, env(map[string]string{
		"DEBUG":   "true",
		"ORIGINS": "https://a.example,https://b.example",
		"DB_URL":  "postgres://localhost/app",
	}))
	fmt.Printf("%+v\nerreur : %v\n\n", cfg, err)

	var bad Config
	err = Load(&bad, env(map[string]string{"WORKERS": "300", "TIMEOUT": "5 secondes"}))
	fmt.Println(err)

	fmt.Println(Load(cfg, env(nil)))

	// Lire une balise sans rien remplir.
	sf, _ := reflect.TypeFor[Config]().FieldByName("Addr")
	fmt.Printf("balise complète : %s | env=%q default=%q json=%q\n",
		sf.Tag, sf.Tag.Get("env"), sf.Tag.Get("default"), sf.Tag.Get("json"))
}
```

Sortie :

```
{Addr::8080 Workers:4 Debug:true Timeout:5s Origins:[https://a.example https://b.example] DB:{URL:postgres://localhost/app MaxConns:10} internal:0}
erreur : <nil>

WORKERS="300" : strconv.ParseInt: parsing "300": value out of range
TIMEOUT="5 secondes" : time: unknown unit " secondes" in duration "5 secondes"
DB_URL : obligatoire
Load : pointeur vers une struct attendu, reçu main.Config
balise complète : env:"ADDR" default:":8080" | env="ADDR" default=":8080" json=""
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `Load(dst any, lookup …)` | Vérifie d'abord « pointeur non nil vers une struct » : l'appel `Load(cfg, …)` sans `&` est refusé avec un message clair. |
| `lookup func(string) (string, bool)` | La signature de `os.LookupEnv` : injectable, donc testable sans toucher à l'environnement. |
| `sf.IsExported()` | `internal` est ignoré : il ne pourrait pas être modifié de toute façon. |
| `sf.Tag.Lookup("env")` | Un champ sans balise `env` n'est pas géré par le chargeur. |
| `strings.Cut(tag, ",")` | Nom et options (`required`). |
| `sf.Tag.Lookup("default")` | Distingue « pas de défaut » de « défaut vide ». |
| `field.Kind() == reflect.Struct && … != durationType` | Récursion avec préfixe pour les structs imbriquées. |
| `f.Type() == durationType` avant le `switch` | Le type particulier passe avant sa sorte (`int64`). |
| `ParseInt(raw, 10, f.Type().Bits())` | `WORKERS=300` est refusé pour un `int8`, au lieu d'être tronqué. |
| `reflect.ValueOf(parts).Convert(f.Type())` | Fonctionne aussi pour un type nommé `type Origins []string`. |
| `errors.Join(errs...)` | Les trois erreurs de `bad` sont rendues ensemble, chacune avec sa clé et sa valeur. |
| `FieldByName("Addr")` | Lire des métadonnées sans valeur : tout est sur le `reflect.Type`. |

## Erreurs fréquentes

1. **Une balise mal formée** (`env: "X"`, paires séparées par des virgules) : ignorée en silence ; `go vet`
   la signale.
2. **`Tag.Get` là où il faut `Tag.Lookup`** : impossible de distinguer absente et vide.
3. **Tenter de remplir un champ non exporté** : panique (`CanSet` faux).
4. **Brancher sur la sorte seule** : `time.Duration` lu comme un entier.
5. **Ignorer la taille du champ** : `SetInt` tronque un `int8` sans erreur.
6. **Oublier les champs embarqués**, ou les traiter comme des champs ordinaires.
7. **S'arrêter à la première erreur** d'une configuration.
8. **Réanalyser les balises à chaque appel** dans un code appelé très souvent.

Les erreurs 3, 4 et 6 côte à côte, avec la vérification qui les évite.

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
	"strconv"
	"time"
)

type Common struct{ Env string }

type Config struct {
	Common
	Timeout time.Duration
	secret  string
}

func attempt(label string, f func()) {
	defer func() {
		if r := recover(); r != nil {
			fmt.Println(label, "→ panique :", r)
		}
	}()
	f()
}

func main() {
	var c Config
	v := reflect.ValueOf(&c).Elem()

	// 3. Champ non exporté.
	secret := v.FieldByName("secret")
	attempt("secret", func() { secret.SetString("x") })
	fmt.Println("vérification : CanSet =", secret.CanSet())

	// 4. Brancher sur la sorte seule.
	timeout := v.FieldByName("Timeout")
	_, err := strconv.ParseInt("5s", 10, 64)
	fmt.Println("Timeout, sorte", timeout.Kind(), "→", err)
	timeout.SetInt(5) // « 5 » accepté comme entier… et compris comme 5 nanosecondes
	fmt.Println("Timeout = 5 →", c.Timeout, "| vérification : type =", timeout.Type())

	// 6. Un champ embarqué traité comme un champ ordinaire.
	for sf := range v.Type().Fields() {
		if !sf.IsExported() {
			continue
		}
		if sf.Anonymous {
			fmt.Println(sf.Name, ": embarqué, à parcourir →", sf.Type.NumField(), "champ")
			continue
		}
		fmt.Println(sf.Name, ": ordinaire")
	}
}
```

Sortie :

```
secret → panique : reflect: reflect.Value.SetString using value obtained using unexported field
vérification : CanSet = false
Timeout, sorte int64 → strconv.ParseInt: parsing "5s": invalid syntax
Timeout = 5 → 5ns | vérification : type = time.Duration
Common : embarqué, à parcourir → 1 champ
Timeout : ordinaire
```

## Bonnes pratiques Go

- Vérifier « pointeur non nil vers une struct » à l'entrée, et rendre une erreur sinon.
- `IsExported` avant toute modification ; `Lookup` pour les balises optionnelles.
- Types particuliers d'abord (`time.Duration`, `encoding.TextUnmarshaler`), sortes ensuite.
- Analyser avec la taille réelle du champ (`Bits()`).
- Accumuler les erreurs avec leur contexte (clé, valeur brute) et les joindre.
- Mettre en cache l'analyse d'un type quand le code est appelé fréquemment.
- `go vet` pour la syntaxe des balises.

Un autre usage des balises, avec les mêmes règles : comparer deux versions d'un enregistrement et rendre la liste des colonnes modifiées (pour un `UPDATE` ou un journal d'audit).

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
	"strings"
	"time"
)

type Change struct {
	Column   string
	Old, New any
}

// Diff compare champ par champ deux valeurs du même type. Les champs sans balise db sont ignorés.
func Diff[T any](before, after T) ([]Change, error) { // T garantit deux types identiques
	a, b := reflect.ValueOf(before), reflect.ValueOf(after)
	if a.Kind() != reflect.Struct {
		return nil, fmt.Errorf("Diff : struct attendue, reçu %T", before)
	}
	var out []Change
	for _, sf := range reflect.VisibleFields(a.Type()) {
		tag, ok := sf.Tag.Lookup("db")
		if !ok || !sf.IsExported() {
			continue
		}
		col, _, _ := strings.Cut(tag, ",")
		x, y := a.FieldByIndex(sf.Index), b.FieldByIndex(sf.Index)
		if !equal(x, y) {
			out = append(out, Change{col, x.Interface(), y.Interface()})
		}
	}
	return out, nil
}

func equal(x, y reflect.Value) bool {
	if t, ok := reflect.TypeAssert[time.Time](x); ok { // type particulier avant la sorte
		return t.Equal(y.Interface().(time.Time))
	}
	return reflect.DeepEqual(x.Interface(), y.Interface())
}

type Stamp struct {
	Updated time.Time `db:"updated_at"`
}

type Book struct {
	Stamp
	Title string   `db:"title"`
	Tags  []string `db:"tags,json"`
	Price int      `db:"price"`
	View  int      // calculé, pas en base
}

func main() {
	at := time.Date(2026, 1, 2, 12, 0, 0, 0, time.UTC)
	old := Book{Stamp{at}, "Nana", []string{"roman"}, 900, 1}
	upd := old
	upd.Tags = []string{"roman", "classique"}
	upd.Price = 850
	upd.View = 2
	upd.Updated = at.In(time.FixedZone("Paris", 3600)) // le même instant : pas une modification

	changes, err := Diff(old, upd)
	for _, c := range changes {
		fmt.Printf("%s : %v → %v\n", c.Column, c.Old, c.New)
	}
	fmt.Println(len(changes), err)
	_, err = Diff(1, 2)
	fmt.Println(err)
}
```

Sortie :

```
tags : [roman] → [roman classique]
price : 900 → 850
2 <nil>
Diff : struct attendue, reçu int
```

## Ce que je dois retenir

- `t.Field(i)` décrit le champ (nom, type, balise) ; `v.Field(i)` est sa valeur.
- Balise : `clé:"valeur"` séparées par des espaces ; `Get`, `Lookup` ; options après une virgule.
- Une balise invalide est ignorée sans erreur ; `go vet` la trouve.
- Remplir = analyser selon le type précis puis la sorte, avec la bonne taille, puis `Set…`.
- `VisibleFields` pour les champs promus par embarquement.

---

➡️ [Exercices](exercices.md)
