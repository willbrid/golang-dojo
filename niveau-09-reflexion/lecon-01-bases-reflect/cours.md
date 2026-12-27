# Leçon 1 — Bases de `reflect`

> `json.Marshal` reçoit un `any` et produit le bon JSON pour une struct qu'il n'a jamais vue.
> `fmt.Println` affiche n'importe quoi. GORM associe des colonnes à des champs dont il ne connaît pas
> les noms. Tous utilisent le paquet `reflect`, qui permet à un programme d'**examiner ses propres
> valeurs à l'exécution** : leur type, leurs champs, leurs éléments. C'est puissant, lent et fragile.
> Cette leçon pose le modèle, assez précisément pour lire le code de ces bibliothèques et éviter les
> paniques classiques.

## Objectifs

1. Obtenir un `reflect.Type` et un `reflect.Value` à partir d'une valeur `any`.
2. Distinguer **type** (`main.Celsius`) et **sorte** (`Kind` : `float64`).
3. Parcourir une valeur de structure inconnue (slices, maps, pointeurs, structs).
4. Appliquer les trois lois de la réflexion, en particulier : modifier exige une valeur **modifiable**.
5. Reconnaître une `Value` invalide (interface `nil`).

## Explication

### D'où part la réflexion

Une valeur de type interface (`any`) contient deux choses : un **type dynamique** et une **valeur
dynamique** (N2 L4). Le paquet `reflect` donne accès aux deux :

```go
t := reflect.TypeOf(x)   // reflect.Type  : la description du type
v := reflect.ValueOf(x)  // reflect.Value : la valeur, avec son type (v.Type() == t)
```

Les deux fonctions prennent un `any` : `x` est d'abord placé dans une interface, puis examiné. C'est
pourquoi la réflexion commence toujours par une interface.

Le type **statique** de la variable disparaît à l'appel : seuls le type et la valeur **dynamiques** arrivent dans `reflect`. Pour obtenir la description d'un type sans en avoir de valeur, `reflect.TypeFor[T]()` (Go 1.22) est plus direct.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"os"
	"reflect"
	"strings"
)

func main() {
	x := 3.5
	t, v := reflect.TypeOf(x), reflect.ValueOf(x)
	fmt.Println(t, v, v.Type() == t)

	// La variable r est de type io.Reader ; reflect ne voit que ce qu'elle CONTIENT.
	var r io.Reader = strings.NewReader("go")
	fmt.Println("dans r :", reflect.TypeOf(r))
	r = os.Stdin
	fmt.Println("dans r :", reflect.TypeOf(r))

	// Un reflect.Type se compare avec == : une seule description existe par type.
	fmt.Println(reflect.TypeOf(1) == reflect.TypeOf(2), reflect.TypeOf(1) == reflect.TypeOf(int64(1)))

	// TypeFor : sans valeur. C'est aussi le moyen simple d'obtenir un type d'INTERFACE.
	readerType := reflect.TypeFor[io.Reader]()
	fmt.Println(readerType, readerType.Kind())
	fmt.Println("*strings.Reader est un io.Reader :", reflect.TypeFor[*strings.Reader]().Implements(readerType))
}
```

Sortie :

```
float64 3.5 true
dans r : *strings.Reader
dans r : *os.File
true false
io.Reader interface
*strings.Reader est un io.Reader : true
```

### Type et `Kind`

Le **type** est le type exact, nommé ou non : `int`, `main.Celsius`, `[]string`, `*main.Book`. La
**sorte** (`Kind`) est la catégorie de base parmi une liste fermée : `Int`, `Float64`, `String`, `Slice`,
`Map`, `Pointer`, `Struct`, `Func`, `Interface`, `Chan`, `Array`, `Bool`…

```go
type Celsius float64
reflect.TypeOf(Celsius(21.5))         // main.Celsius
reflect.TypeOf(Celsius(21.5)).Kind()  // float64
```

Le code réflexif se branche presque toujours sur le `Kind` : il traite **tous** les types de sorte
`float64` de la même façon (`v.Float()`), qu'ils s'appellent `float64`, `Celsius` ou `Prix`. C'est ainsi
que `encoding/json` encode un `Celsius` comme un nombre sans rien savoir de ce type.

Remarque : la sorte `reflect.Pointer` (son ancien nom, `reflect.Ptr`, existe encore) s'affiche `ptr`.

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
)

type (
	Celsius float64
	Price   float64
	Names   []string
	Handler func(string) error
)

// Sum additionne tout ce qui est de SORTE flottante ou entière, quel que soit le nom du type.
func Sum(values ...any) (float64, error) {
	total := 0.0
	for _, x := range values {
		switch v := reflect.ValueOf(x); v.Kind() {
		case reflect.Float32, reflect.Float64:
			total += v.Float()
		case reflect.Int, reflect.Int8, reflect.Int16, reflect.Int32, reflect.Int64:
			total += float64(v.Int())
		default:
			return 0, fmt.Errorf("sorte %s non gérée (type %T)", v.Kind(), x)
		}
	}
	return total, nil
}

func main() {
	for _, x := range []any{Celsius(21.5), Price(9.9), Names{"a"}, Handler(nil), map[string]Celsius{}} {
		t := reflect.TypeOf(x)
		fmt.Printf("type=%-24s nom=%-9q paquet=%-6q sorte=%s\n", t, t.Name(), t.PkgPath(), t.Kind())
	}

	fmt.Println(Sum(1, int8(2), 0.5, Celsius(10), Price(1)))
	fmt.Println(Sum(1, "deux"))

	// Un switch de types, lui, compare les types EXACTS : Celsius n'est pas float64.
	var x any = Celsius(1)
	_, isFloat := x.(float64)
	fmt.Println("x.(float64) :", isFloat, "| sorte Float64 :", reflect.TypeOf(x).Kind() == reflect.Float64)

	// Même sorte ne veut pas dire « assignable » : une conversion est nécessaire.
	c, p := reflect.TypeFor[Celsius](), reflect.TypeFor[Price]()
	fmt.Println("assignable :", c.AssignableTo(p), "| convertible :", c.ConvertibleTo(p))
	fmt.Println(reflect.ValueOf(Celsius(3)).Convert(p).Interface().(Price))
}
```

Sortie :

```
type=main.Celsius             nom="Celsius" paquet="main" sorte=float64
type=main.Price               nom="Price"   paquet="main" sorte=float64
type=main.Names               nom="Names"   paquet="main" sorte=slice
type=main.Handler             nom="Handler" paquet="main" sorte=func
type=map[string]main.Celsius  nom=""        paquet=""     sorte=map
14.5 <nil>
0 sorte string non gérée (type string)
x.(float64) : false | sorte Float64 : true
assignable : false | convertible : true
3
```

### Lire une `Value`

Chaque sorte a ses méthodes. Les appeler sur la mauvaise sorte **panique** :

| Sorte | Lire | Parcourir |
|---|---|---|
| entiers | `v.Int()` (rend un `int64`) ; `v.Uint()` pour les non signés | — |
| flottants | `v.Float()` | — |
| `String` | `v.String()` | — |
| `Bool` | `v.Bool()` | — |
| `Slice`, `Array` | `v.Len()` | `v.Index(i)` |
| `Map` | `v.Len()` | `v.MapRange()` (itérateur), `v.MapIndex(k)` |
| `Pointer`, `Interface` | `v.IsNil()` | `v.Elem()` (la valeur pointée ou contenue) |
| `Struct` | `v.NumField()` | `v.Field(i)`, et `v.Type().Field(i)` pour le nom et la balise |
| `Func` | `v.IsNil()` | `v.Call(args)` (leçon 3) |

`v.String()` est une exception : sur une valeur qui n'est pas une chaîne, il ne panique pas mais rend
`"<int Value>"`, ce qui surprend.

Depuis Go 1.26, `v.Fields()` parcourt une struct avec `range`, et rend ensemble la description du champ et sa valeur.

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
)

type Point struct {
	X, Y int
	Name string
}

func main() {
	// Scalaires : toujours le plus grand type de la famille.
	fmt.Printf("%T %T %T\n", reflect.ValueOf(int8(3)).Int(), reflect.ValueOf(uint16(3)).Uint(), reflect.ValueOf(float32(3)).Float())
	fmt.Println(reflect.ValueOf(true).Bool(), reflect.ValueOf("go").String())

	// Slice et tableau : Len et Index.
	s := reflect.ValueOf([]string{"a", "b"})
	for i := range s.Len() {
		fmt.Print(i, "=", s.Index(i), " ")
	}
	fmt.Println()

	// Map : MapIndex rend une Value invalide si la clé est absente. (Ordre de MapRange : aléatoire.)
	m := reflect.ValueOf(map[string]int{"go": 1})
	fmt.Println(m.MapIndex(reflect.ValueOf("go")), m.MapIndex(reflect.ValueOf("c")).IsValid())
	for it := m.MapRange(); it.Next(); {
		fmt.Println(it.Key(), "→", it.Value())
	}

	// Pointeur : IsNil puis Elem.
	p := reflect.ValueOf(&Point{1, 2, "A"})
	fmt.Println(p.Kind(), p.IsNil(), p.Elem().Kind())

	// Struct : les deux écritures donnent la même chose.
	st := p.Elem()
	for i := range st.NumField() {
		fmt.Print(st.Type().Field(i).Name, "=", st.Field(i), " ")
	}
	fmt.Println()
	for sf, f := range st.Fields() { // Go 1.26
		fmt.Print(sf.Name, "=", f, " ")
	}
	fmt.Println()

	// String n'échoue pas sur une autre sorte : elle décrit la valeur au lieu de la convertir.
	fmt.Println(reflect.ValueOf(42).String(), "| CanInt :", reflect.ValueOf(42).CanInt())
}
```

Sortie :

```
int64 uint64 float64
true go
0=a 1=b 
1 false
go → 1
ptr false struct
X=1 Y=2 Name=A 
X=1 Y=2 Name=A 
<int Value> | CanInt : true
```

### La `Value` invalide

`reflect.ValueOf(nil)` rend une `Value` **zéro** : pas de type, pas de valeur. `v.IsValid()` vaut `false`,
et presque toute méthode (dont `v.Type()`) panique. Un code réflexif robuste teste `IsValid` avant tout.
Attention : un **pointeur nil typé** (`(*Book)(nil)`) n'est pas dans ce cas ; il a un type (`*main.Book`)
et `v.IsNil()` vaut `true` (c'est la distinction interface nil / interface contenant un pointeur nil de
N2 L4).

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
)

type Book struct{ Title string }

// typeName ne panique jamais : elle écarte d'abord la Value invalide.
func typeName(x any) string {
	v := reflect.ValueOf(x)
	if !v.IsValid() {
		return "aucun type (interface nil)"
	}
	return v.Type().String()
}

// isNil : IsNil n'existe que pour certaines sortes ; sur un int, elle paniquerait.
func isNil(x any) bool {
	v := reflect.ValueOf(x)
	switch v.Kind() {
	case reflect.Invalid:
		return true
	case reflect.Pointer, reflect.Slice, reflect.Map, reflect.Func, reflect.Chan, reflect.UnsafePointer:
		return v.IsNil()
	}
	return false
}

func main() {
	var b *Book
	var s []int
	for _, x := range []any{nil, b, s, 0, Book{}} {
		fmt.Printf("%-28s == nil : %-5t isNil : %t\n", typeName(x), x == nil, isNil(x))
	}

	// Quatre façons d'obtenir une Value invalide, et une façon de la reconnaître.
	fmt.Println(
		reflect.ValueOf(nil).IsValid(),
		reflect.ValueOf(b).Elem().IsValid(), // Elem d'un pointeur nil
		reflect.ValueOf(Book{}).FieldByName("Absent").IsValid(),
		reflect.ValueOf(map[int]int{}).MapIndex(reflect.ValueOf(1)).IsValid(),
	)
	fmt.Println(reflect.Value{}.Kind(), reflect.Value{}) // l'afficher est permis
}
```

Sortie :

```
aucun type (interface nil)   == nil : true  isNil : true
*main.Book                   == nil : false isNil : true
[]int                        == nil : false isNil : true
int                          == nil : false isNil : false
main.Book                    == nil : false isNil : false
false false false false
invalid <invalid reflect.Value>
```

### Les trois lois

L'article officiel *The Laws of Reflection* du blog de Go les énonce ainsi :

1. **De l'interface vers l'objet de réflexion** : `reflect.ValueOf(x)` et `reflect.TypeOf(x)`.
2. **De l'objet de réflexion vers l'interface** : `v.Interface()` rend un `any`, qu'on récupère par
   assertion (`v.Interface().(int)`). C'est l'inverse exact de la première loi.
3. **Pour modifier un objet de réflexion, la valeur doit être modifiable** (*settable*).

La troisième loi est celle qui surprend. `reflect.ValueOf(x)` reçoit une **copie** de `x` (placée dans
l'interface) ; modifier cette copie n'aurait aucun effet visible, donc `reflect` l'interdit :

```
reflect: reflect.Value.SetInt using unaddressable value
```

Pour modifier `x`, on passe **son adresse**, puis on prend l'élément pointé :

```go
p := reflect.ValueOf(&x).Elem()   // l'élément pointé : x lui-même
p.CanSet()                        // true
p.SetInt(2)                       // x vaut maintenant 2
```

C'est la raison pour laquelle `json.Unmarshal(data, &v)` exige un **pointeur** : sans lui, il ne pourrait
remplir que sa propre copie. Il le vérifie d'ailleurs et rend une erreur claire
(`json: Unmarshal(non-pointer main.T)`).

Les champs **non exportés** d'une struct se lisent par réflexion (en partie) mais ne se modifient
**jamais** : `CanSet()` vaut `false`, même à travers un pointeur. L'encapsulation des paquets (N2 L8)
tient aussi contre la réflexion.

Pour la deuxième loi, `reflect.TypeAssert[T]` (Go 1.25) évite de passer par un `any` intermédiaire.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"fmt"
	"reflect"
)

type Account struct {
	Owner   string
	balance int
}

func main() {
	acc := Account{"Awa", 10}

	// 1. Interface → réflexion.
	v := reflect.ValueOf(acc)

	// 2. Réflexion → interface, puis assertion.
	back := v.Interface().(Account)
	same, ok := reflect.TypeAssert[Account](v)
	_, wrong := reflect.TypeAssert[string](v)
	fmt.Println(back == acc, same == acc, ok, wrong)

	// 3. Modifier exige une valeur modifiable.
	owner := v.FieldByName("Owner")
	fmt.Println("depuis une copie    : CanAddr", owner.CanAddr(), "CanSet", owner.CanSet())
	e := reflect.ValueOf(&acc).Elem()
	fmt.Println("depuis un pointeur  : CanAddr", e.FieldByName("Owner").CanAddr(), "CanSet", e.FieldByName("Owner").CanSet())
	hidden := e.FieldByName("balance")
	fmt.Println("champ non exporté   : CanAddr", hidden.CanAddr(), "CanSet", hidden.CanSet(), "| lisible :", hidden.Int())
	e.FieldByName("Owner").SetString("Léo")
	fmt.Println(acc)

	// Les éléments d'une slice sont modifiables même sans pointeur : la copie partage le tableau.
	s := []int{1, 2}
	reflect.ValueOf(s).Index(0).SetInt(99)
	fmt.Println(s, "| la slice elle-même :", reflect.ValueOf(s).CanSet())
	// Ceux d'une map, jamais : on remplace l'entrée avec SetMapIndex.
	m := map[string]int{"a": 1}
	mv := reflect.ValueOf(m)
	fmt.Println("valeur d'une map :", mv.MapIndex(reflect.ValueOf("a")).CanSet())
	mv.SetMapIndex(reflect.ValueOf("a"), reflect.ValueOf(5))
	fmt.Println(m)

	// La même loi, vue à travers encoding/json.
	fmt.Println(json.Unmarshal([]byte(`{"Owner":"Mia"}`), any(acc)))
	fmt.Println(json.Unmarshal([]byte(`{"Owner":"Mia"}`), &acc), acc.Owner)
}
```

Sortie :

```
true true true false
depuis une copie    : CanAddr false CanSet false
depuis un pointeur  : CanAddr true CanSet true
champ non exporté   : CanAddr true CanSet false | lisible : 10
{Léo 10}
[99 2] | la slice elle-même : false
valeur d'une map : false
map[a:5]
json: Unmarshal(non-pointer main.Account)
<nil> Mia
```

### Quand utiliser `reflect`

Presque jamais dans le code d'application. Ses usages légitimes sont des **bibliothèques génériques** au
sens large : encodeurs (JSON, YAML, CSV), *mapping* de bases de données, chargeurs de configuration,
outils de test (comparaison profonde), injection de dépendances. Avant les génériques (Go 1.18), c'était
aussi le seul moyen d'écrire une fonction pour « n'importe quel type » ; ce n'est plus le cas
(leçon 4).

Coûts à garder en tête dès maintenant : le code réflexif n'est **vérifié qu'à l'exécution** (une
mauvaise sorte = une panique), il est **plus lent** (leçon 4) et plus difficile à lire.

Le même besoin (« afficher la taille ») avec les quatre outils, du plus recommandé au moins recommandé.

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
)

// 1. Une interface : chaque type sait répondre. Vérifiée à la compilation.
type Sizer interface{ Size() int }

type Folder struct{ files []string }

func (f Folder) Size() int { return len(f.files) }

func bySizer(s Sizer) int { return s.Size() }

// 2. Un switch de types : une liste fermée, lisible.
func bySwitch(x any) (int, bool) {
	switch x := x.(type) {
	case string:
		return len(x), true
	case []int:
		return len(x), true
	}
	return 0, false
}

// 3. Un générique : le même code pour toutes les slices, vérifié à la compilation.
func byGeneric[S ~[]E, E any](s S) int { return len(s) }

// 4. La réflexion : tout type qui a une longueur, même inconnu. L'erreur n'apparaît qu'à l'exécution.
func byReflect(x any) (int, bool) {
	switch v := reflect.ValueOf(x); v.Kind() {
	case reflect.String, reflect.Slice, reflect.Array, reflect.Map, reflect.Chan:
		return v.Len(), true
	}
	return 0, false
}

func main() {
	fmt.Println("interface :", bySizer(Folder{files: []string{"a", "b"}}))
	fmt.Print("switch    : ")
	fmt.Print(bySwitch("go"))
	fmt.Print(" | ")
	fmt.Println(bySwitch([]string{"a"})) // []string n'est pas dans la liste
	fmt.Println("générique :", byGeneric([]string{"a", "b", "c"}))
	// byGeneric(42) // ERREUR : in call to byGeneric, cannot infer E
	fmt.Print("réflexion : ")
	fmt.Print(byReflect(map[string]int{"a": 1}))
	fmt.Print(" | ")
	fmt.Println(byReflect(42)) // compile, et échoue à l'exécution
}
```

Sortie :

```
interface : 2
switch    : 2 true | 0 false
générique : 3
réflexion : 1 true | 0 false
```

## Exemple

Une fonction qui décrit la structure de n'importe quelle valeur, puis les trois lois en action.

```go
package main

import (
	"fmt"
	"reflect"
	"strings"
)

type Celsius float64

type Book struct {
	Title string
	Tags  []string
}

// Describe parcourt une valeur quelconque et décrit sa structure, sans rien savoir d'elle.
func Describe(v any) string {
	var b strings.Builder
	describe(&b, reflect.ValueOf(v), 0)
	return b.String()
}

func describe(b *strings.Builder, v reflect.Value, depth int) {
	pad := strings.Repeat("  ", depth)
	if !v.IsValid() { // reflect.ValueOf(nil) : aucune valeur, aucun type
		fmt.Fprintf(b, "%s<invalide : interface nil>\n", pad)
		return
	}
	t := v.Type()
	fmt.Fprintf(b, "%stype=%-14s kind=%-7s", pad, t, t.Kind())
	switch v.Kind() {
	case reflect.Int, reflect.Int64:
		fmt.Fprintf(b, " valeur=%d\n", v.Int())
	case reflect.Float64:
		fmt.Fprintf(b, " valeur=%g\n", v.Float())
	case reflect.String:
		fmt.Fprintf(b, " valeur=%q\n", v.String())
	case reflect.Slice:
		fmt.Fprintf(b, " len=%d\n", v.Len())
		for i := range v.Len() {
			describe(b, v.Index(i), depth+1)
		}
	case reflect.Map:
		fmt.Fprintf(b, " len=%d\n", v.Len())
		iter := v.MapRange()
		for iter.Next() {
			fmt.Fprintf(b, "%s  clé %v :\n", pad, iter.Key())
			describe(b, iter.Value(), depth+2)
		}
	case reflect.Pointer:
		if v.IsNil() {
			fmt.Fprintf(b, " nil\n")
			return
		}
		fmt.Fprintf(b, " → élément :\n")
		describe(b, v.Elem(), depth+1)
	case reflect.Struct:
		fmt.Fprintf(b, " %d champ(s)\n", v.NumField())
		for i := range v.NumField() {
			fmt.Fprintf(b, "%s  .%s :\n", pad, t.Field(i).Name)
			describe(b, v.Field(i), depth+2)
		}
	default:
		fmt.Fprintf(b, " (non détaillé)\n")
	}
}

func main() {
	var nilBook *Book
	for _, v := range []any{
		42,
		Celsius(21.5),
		[]string{"a", "b"},
		map[string]int{"go": 1},
		&Book{Title: "La Peste", Tags: []string{"roman"}},
		nilBook,
		nil,
		func() {},
	} {
		fmt.Print(Describe(v))
	}

	// Troisième loi : pour modifier, il faut une valeur MODIFIABLE (obtenue à travers un pointeur).
	x := 1
	v := reflect.ValueOf(x) // une COPIE de x dans l'interface : la modifier n'aurait aucun sens
	fmt.Println("ValueOf(x).CanSet() :", v.CanSet())
	func() {
		defer func() { fmt.Println("panique :", recover()) }()
		v.SetInt(2)
	}()
	p := reflect.ValueOf(&x).Elem() // l'élément pointé : c'est x lui-même
	fmt.Println("ValueOf(&x).Elem().CanSet() :", p.CanSet())
	p.SetInt(2)
	fmt.Println("x =", x)

	// Deuxième loi : du reflet vers l'interface.
	back := p.Interface().(int)
	fmt.Println("Interface().(int) :", back)
}
```

Sortie :

```
type=int            kind=int     valeur=42
type=main.Celsius   kind=float64 valeur=21.5
type=[]string       kind=slice   len=2
  type=string         kind=string  valeur="a"
  type=string         kind=string  valeur="b"
type=map[string]int kind=map     len=1
  clé go :
    type=int            kind=int     valeur=1
type=*main.Book     kind=ptr     → élément :
  type=main.Book      kind=struct  2 champ(s)
    .Title :
      type=string         kind=string  valeur="La Peste"
    .Tags :
      type=[]string       kind=slice   len=1
        type=string         kind=string  valeur="roman"
type=*main.Book     kind=ptr     nil
<invalide : interface nil>
type=func()         kind=func    (non détaillé)
ValueOf(x).CanSet() : false
panique : reflect: reflect.Value.SetInt using unaddressable value
ValueOf(&x).Elem().CanSet() : true
x = 2
Interface().(int) : 2
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `reflect.ValueOf(v)` dans `Describe` | Première loi : de l'interface vers la réflexion. |
| `v.IsValid()` en premier | `Describe(nil)` donnerait sinon une panique sur `v.Type()`. |
| `switch v.Kind()` | Le branchement se fait sur la **sorte** : `Celsius` est traité comme tout `float64`. |
| `type=main.Celsius kind=float64` | Le type nommé et sa sorte sous-jacente. |
| `v.Index(i)`, `v.MapRange()`, `v.Elem()`, `v.Field(i)` | Les parcours propres à chaque sorte. |
| `t.Field(i).Name` | Le **nom** d'un champ est une information de **type** ; sa valeur, une information de `Value`. |
| `*main.Book` nil | Un pointeur nil a un type ; `IsNil()` le détecte avant `Elem()`. |
| `func()` « non détaillé » | La réflexion voit une fonction, mais ne peut rien en dire d'utile sans l'appeler. |
| `ValueOf(x).SetInt` → panique | Troisième loi : une copie n'est pas modifiable. |
| `ValueOf(&x).Elem()` | Modifiable : c'est `x` lui-même. |
| `p.Interface().(int)` | Deuxième loi : retour vers une interface, puis assertion. |

## Erreurs fréquentes

1. **Appeler la méthode d'une autre sorte** (`v.Int()` sur une chaîne) : panique.
2. **Oublier `IsValid`** devant une valeur qui peut être `nil`.
3. **Confondre type et sorte** : comparer `t.Kind() == reflect.TypeOf(Celsius(0))`, ou `t == reflect.Float64`.
4. **Modifier à travers `ValueOf(x)`** au lieu de `ValueOf(&x).Elem()`.
5. **`Elem()` sur un pointeur nil** : `Value` invalide, puis panique plus loin.
6. **Utiliser `reflect` là où un `switch` de types suffit** (N2 L4) : `switch x := v.(type)` est vérifié
   par le compilateur et bien plus lisible pour un nombre fermé de types.
7. **Croire que `v.String()` convertit** n'importe quelle valeur en texte.

Les erreurs 3, 5 et 7, qui ne paniquent pas toujours : elles donnent un résultat faux.

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
	"strconv"
)

type Celsius float64

// toText : FAUX, String ne convertit que les chaînes.
func toText(x any) string { return reflect.ValueOf(x).String() }

// toTextOK branche sur la sorte.
func toTextOK(x any) string {
	switch v := reflect.ValueOf(x); v.Kind() {
	case reflect.String:
		return v.String()
	case reflect.Int, reflect.Int64:
		return strconv.FormatInt(v.Int(), 10)
	default:
		return fmt.Sprint(x) // fmt sait déjà traiter tout le reste
	}
}

func main() {
	// 3. Type et sorte : comparer le TYPE à float64 exclut Celsius.
	t := reflect.TypeOf(Celsius(1))
	fmt.Println(t == reflect.TypeFor[float64](), t.Kind() == reflect.Float64)
	// fmt.Println(t == reflect.Float64) // ERREUR : invalid operation: t == reflect.Float64

	// 5. Elem d'un pointeur nil : invalide, sans panique immédiate.
	var p *Celsius
	e := reflect.ValueOf(p).Elem()
	fmt.Println(e.IsValid(), e.Kind())
	func() {
		defer func() { fmt.Println("plus loin :", recover()) }()
		_ = e.Type()
	}()

	// 7. String sur une autre sorte.
	fmt.Println(toText(42), toText("42"), "|", toTextOK(42), toTextOK("42"), toTextOK(Celsius(1.5)))
}
```

Sortie :

```
false true
false invalid
plus loin : reflect: call of reflect.Value.Type on zero Value
<int Value> 42 | 42 42 1.5
```

## Bonnes pratiques Go

- Préférer, dans l'ordre : types concrets, interfaces, `switch` de types, génériques ; `reflect` en dernier.
- Brancher sur `Kind`, traiter explicitement les sortes non gérées (erreur, pas panique).
- Tester `IsValid`, `IsNil` et `CanSet` avant d'agir.
- Exiger un pointeur dès qu'une fonction réflexive doit **remplir** une valeur, et le vérifier.
- Encapsuler le code réflexif dans une petite fonction bien testée, jamais le disséminer.

Une petite fonction réflexive complète : elle vérifie tout avant d'agir, rend des erreurs au lieu de paniquer, et son appelant ne voit pas `reflect`.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"reflect"
	"strings"
)

// TrimStrings enlève les espaces autour de chaque champ string exporté de la struct pointée.
func TrimStrings(ptr any) (changed int, err error) {
	v := reflect.ValueOf(ptr)
	if v.Kind() != reflect.Pointer || v.IsNil() {
		return 0, fmt.Errorf("TrimStrings : pointeur non nil attendu, reçu %T", ptr)
	}
	if v = v.Elem(); v.Kind() != reflect.Struct {
		return 0, fmt.Errorf("TrimStrings : struct attendue, reçu %s", v.Kind())
	}
	for _, f := range v.Fields() {
		switch {
		case !f.CanSet(): // champ non exporté : laissé tel quel, sans panique
		case f.Kind() == reflect.String:
			if s := strings.TrimSpace(f.String()); s != f.String() {
				f.SetString(s)
				changed++
			}
		case f.Kind() == reflect.Struct:
			n, subErr := TrimStrings(f.Addr().Interface())
			changed += n
			err = errors.Join(err, subErr)
		}
	}
	return changed, err
}

type Address struct{ City string }

type Form struct {
	Name    string
	Address Address
	Age     int
	raw     string
}

func main() {
	f := Form{Name: "  Awa ", Address: Address{" Dakar"}, Age: 30, raw: " brut "}
	fmt.Println(TrimStrings(&f))
	fmt.Printf("%+v\n", f)

	var none *Form
	for _, bad := range []any{f, none, nil, new(int)} {
		_, err := TrimStrings(bad)
		fmt.Println(err)
	}
}
```

Sortie :

```
2 <nil>
{Name:Awa Address:{City:Dakar} Age:30 raw: brut }
TrimStrings : pointeur non nil attendu, reçu main.Form
TrimStrings : pointeur non nil attendu, reçu *main.Form
TrimStrings : pointeur non nil attendu, reçu <nil>
TrimStrings : struct attendue, reçu int
```

## Ce que je dois retenir

- `TypeOf` et `ValueOf` partent d'une interface ; `Interface()` y revient.
- **Type** = le type exact ; **Kind** = la catégorie ; on branche sur le `Kind`.
- Chaque sorte a ses méthodes ; la mauvaise sorte panique.
- Modifier exige une valeur modifiable : passer un pointeur, puis `Elem()`.
- `ValueOf(nil)` est invalide ; un pointeur nil typé ne l'est pas.

---

➡️ [Exercices](exercices.md)
