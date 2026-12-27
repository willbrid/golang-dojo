# Leçon 2 — Structs

## Objectifs

1. Modéliser des données avec des structs et connaître les quatre façons de les instancier.
2. Savoir quand une struct est **comparable**, et pourquoi cela conditionne son usage comme clé de map.
3. Comprendre ce que copier une struct copie réellement — et ce qu'elle ne copie pas.
4. Découvrir les structs anonymes, l'imbrication et les balises de champ.

## Explication

### Déclarer et instancier

```go
type User struct {
	ID      int
	Name    string
	Email   string
	private bool     // non exporté : invisible hors du package
}
```

Une struct est un **agrégat de champs nommés**, disposés de façon contiguë en mémoire. Ce
n'est pas une classe : pas d'héritage, pas de constructeur implicite, pas de méthodes dans
la déclaration (elles se déclarent à part, leçon 3).

Quatre façons de créer une valeur :

```go
u1 := User{}                              // zéro-valeur : tous les champs à zéro
u2 := User{ID: 1, Name: "Alice"}          // littéral NOMMÉ — la forme à utiliser
u3 := User{1, "Alice", "a@x.fr", false}   // positionnel — à éviter
u4 := &User{ID: 1}                        // pointeur vers une struct
var u5 User                               // zéro-valeur, comme u1
```

Le littéral **positionnel** est fragile : ajouter un champ au type casse tous les appels,
l'ordre est invisible à la lecture, et il oblige à renseigner **tous** les champs, y compris
les non exportés — donc il ne fonctionne même pas depuis un autre package. Il n'est
acceptable que pour de très petites structs stables (`image.Point{1, 2}`). Le littéral
**nommé** est la règle, et `go vet` peut signaler l'autre via l'analyse `composites`.

Les champs omis prennent leur zéro-valeur. On retrouve le principe de la leçon 2 du
niveau 1 : **concevoir ses structs pour que `var x T` soit directement utilisable**.
`var b strings.Builder`, `var mu sync.Mutex`, `var buf bytes.Buffer` fonctionnent sans
constructeur — c'est un critère de qualité d'API.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

type User struct {
	ID     int
	Name   string
	Email  string
	active bool // non exporté
}

type Pair struct{ X, Y int }

func main() {
	var u0 User                       // zéro-valeur
	u1 := User{}                      // la même
	u2 := User{ID: 1, Name: "Alice"}  // nommé : la forme à utiliser
	u3 := User{1, "Alice", "", false} // positionnel : tous les champs, dans l'ordre
	u4 := &User{ID: 1, Name: "Alice"} // pointeur

	fmt.Printf("%+v\n", u0)
	fmt.Println(u0 == u1, u2 == u3, u2 == *u4)
	fmt.Printf("%v\n%+v\n%#v\n", u2, u2, u2) // trois niveaux de détail

	// u5 := User{1, "Alice"} // ERREUR : too few values in struct literal of type User
	// u6 := User{ID: 1, "Alice"} // ERREUR : mixture of field:value and value elements in struct literal

	fmt.Println(Pair{1, 2}) // acceptable : petite, stable, sans ambiguïté

	// Des types de la bibliothèque standard utilisables sans constructeur
	var b strings.Builder
	b.WriteString("prêt à l'emploi")
	fmt.Println(b.String())
}
```

Sortie :

```
{ID:0 Name: Email: active:false}
true true true
{1 Alice  false}
{ID:1 Name:Alice Email: active:false}
main.User{ID:1, Name:"Alice", Email:"", active:false}
{1 2}
prêt à l'emploi
```

### Accès aux champs, et déréférencement automatique

```go
u.Name = "Bob"
p := &u
p.Name = "Carol"    // équivalent à (*p).Name — Go déréférence automatiquement
```

Go déréférence les pointeurs pour l'accès aux champs : on n'écrit jamais `(*p).Name`. Le
sucre syntaxique s'arrête là — sur un pointeur `nil`, l'accès panique.

#### Programme complet

```go
package main

import "fmt"

type Engine struct{ Power int }
type Car struct {
	Name   string
	Engine *Engine
}

func rename(c *Car, name string) { c.Name = name }

func main() {
	c := Car{Name: "A", Engine: &Engine{Power: 90}}
	c.Name = "B"

	p := &c
	p.Name = "C"            // (*p).Name
	(*p).Engine.Power = 110 // les parenthèses sont inutiles, mais équivalentes
	rename(&c, "D")
	fmt.Println(c.Name, c.Engine.Power, p.Name)

	// Un champ d'une struct rangée dans une map ne se modifie pas directement
	cars := map[string]Car{"x": c}
	// cars["x"].Name = "E" // ERREUR : cannot assign to struct field cars["x"].Name in map
	tmp := cars["x"]
	tmp.Name = "E"
	cars["x"] = tmp
	fmt.Println(cars["x"].Name)

	// Avec un pointeur nil, l'accès au champ panique.
	defer func() { fmt.Println("panique :", recover()) }() // leçon 7
	broken := Car{Name: "sans moteur"}
	fmt.Println(broken.Engine.Power)
}
```

Sortie :

```
D 110 D
E
panique : runtime error: invalid memory address or nil pointer dereference
```

### Copier une struct : une copie **superficielle**

```go
a := User{ID: 1, Name: "Alice"}
b := a          // COPIE de tous les champs
b.Name = "Bob"
fmt.Println(a.Name)   // "Alice" — a est intact
```

Une struct est une **valeur** : l'affecter, la passer à une fonction ou la retourner copie
tous ses champs. Mais la copie s'arrête au premier niveau :

```go
type Doc struct {
	Title string
	Tags  []string          // slice : descripteur copié, tableau PARTAGÉ
	Meta  map[string]string // map : référence partagée
}

d1 := Doc{Title: "a", Tags: []string{"x"}, Meta: map[string]string{"k": "v"}}
d2 := d1
d2.Title = "b"        // indépendant
d2.Tags[0] = "MODIFIÉ" // ← d1.Tags[0] change aussi !
d2.Meta["k"] = "autre" // ← d1.Meta change aussi !
```

C'est le piège d'aliasing du niveau 1 (leçons 6 et 7) remonté au niveau des structs.
**Toute struct contenant un slice, une map, un channel ou un pointeur n'a pas de copie
naturelle.** Si l'indépendance compte, il faut écrire une méthode `Clone()` explicite.

#### Programme complet

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

type Doc struct {
	Title string
	Size  [2]int // tableau : copié entièrement
	Tags  []string
	Meta  map[string]string
}

func rename(d Doc) { d.Title = "local" } // reçoit une copie

func clone(d Doc) Doc {
	d.Tags = slices.Clone(d.Tags)
	d.Meta = maps.Clone(d.Meta)
	return d
}

func main() {
	d1 := Doc{Title: "a", Size: [2]int{1, 1}, Tags: []string{"x"}, Meta: map[string]string{"k": "v"}}
	independent := clone(d1)

	d2 := d1
	d2.Title = "b"
	d2.Size[0] = 9
	d2.Tags[0] = "MODIFIÉ"
	d2.Meta["k"] = "autre"
	d2.Tags = append(d2.Tags, "y") // nouveau descripteur dans d2 seulement
	rename(d1)

	fmt.Printf("d1    : %v\n", d1)
	fmt.Printf("d2    : %v\n", d2)
	fmt.Printf("clone : %v\n", independent)
}
```

Sortie :

```
d1    : {a [1 1] [MODIFIÉ] map[k:autre]}
d2    : {b [9 1] [MODIFIÉ y] map[k:autre]}
clone : {a [1 1] [x] map[k:v]}
```

### Comparabilité

```go
type Point struct{ X, Y int }
a, b := Point{1, 2}, Point{1, 2}
fmt.Println(a == b)    // true — comparaison champ par champ

type Bad struct{ Tags []string }
c, d := Bad{}, Bad{}
fmt.Println(c == d)    // ERREUR de compilation : struct contenant un slice
```

Une struct est comparable si **tous** ses champs le sont. Slices, maps et fonctions ne le
sont pas et contaminent la struct entière. Conséquences directes :

- seule une struct comparable peut servir de **clé de map** (leçon 7 du niveau 1) ;
- seule une struct comparable peut être utilisée avec `==` dans un `switch`.

Pour comparer des structs contenant des slices : `reflect.DeepEqual` (lent, à réserver aux
tests) ou une méthode `Equal` écrite à la main — plus rapide, plus explicite, et elle permet
de décider ce que « égal » signifie pour le domaine.

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
	"slices"
)

type Point struct{ X, Y int }
type Bad struct{ Tags []string }

// Equal décide de ce que « égal » veut dire : ici, mêmes étiquettes dans le même ordre.
func Equal(a, b Bad) bool { return slices.Equal(a.Tags, b.Tags) }

func main() {
	a, b := Point{1, 2}, Point{1, 2}
	fmt.Println(a == b, &a == &b) // même contenu ; deux variables

	names := map[Point]string{{0, 0}: "origine"}
	fmt.Println(names[Point{}])

	switch a {
	case Point{}:
		fmt.Println("à l'origine")
	case Point{1, 2}:
		fmt.Println("en 1,2")
	}

	c, d := Bad{Tags: nil}, Bad{Tags: []string{}}
	// fmt.Println(c == d) // ERREUR : invalid operation: c == d (struct containing []string cannot be compared)
	// m := map[Bad]int{} // ERREUR : invalid map key type Bad
	fmt.Println(Equal(c, d), reflect.DeepEqual(c, d)) // nil et vide : deux réponses différentes
}
```

Sortie :

```
true false
origine
en 1,2
true false
```

### Structs imbriquées

```go
type Address struct {
	Street, City, Zip string
}

type Customer struct {
	Name    string
	Billing Address     // champ NOMMÉ de type struct
	Shipping Address
}

c := Customer{
	Name:    "Alice",
	Billing: Address{Street: "1 rue X", City: "Lyon"},
}
c.Billing.City = "Paris"
```

Une struct imbriquée est stockée **à l'intérieur** de la struct englobante, pas via un
pointeur : `Customer` occupe la place de tous ses champs. C'est différent d'un champ
`*Address`, qui ajouterait une indirection et permettrait `nil`.

Il existe une autre forme d'imbrication, le **champ anonyme** (`Address` sans nom de champ),
qui déclenche la *promotion* des champs et des méthodes : c'est l'**embedding**, sujet de la
leçon 5.

#### Programme complet

```go
package main

import "fmt"

type Address struct{ Street, City string }

type Customer struct {
	Name     string
	Billing  Address  // contenue
	Shipping *Address // référencée, peut être absente
}

func main() {
	home := Address{Street: "1 rue X", City: "Lyon"}
	c := Customer{Name: "Alice", Billing: home, Shipping: &home}

	home.City = "Paris"
	fmt.Println(c.Billing.City, c.Shipping.City) // la copie n'a pas bougé ; le pointeur suit

	c2 := c
	c2.Billing.City = "Nice"
	c2.Shipping.City = "Brest"
	fmt.Println(c.Billing.City, c.Shipping.City)

	// Zéro-valeur : une Address vide d'un côté, nil de l'autre
	var empty Customer
	fmt.Println(empty.Billing == Address{}, empty.Shipping == nil)

	// Une struct ne peut pas se contenir elle-même : sa taille serait infinie. Un pointeur, si.
	type Node struct {
		Value int
		Next  *Node
	}
	list := &Node{1, &Node{2, nil}}
	for n := list; n != nil; n = n.Next {
		fmt.Print(n.Value, " ")
	}
	fmt.Println()
}
```

Sortie :

```
Lyon Paris
Lyon Brest
true true
1 2
```

### Structs anonymes

```go
config := struct {
	Host string
	Port int
}{Host: "localhost", Port: 8080}
```

Utile pour une valeur ponctuelle qui ne mérite pas un type nommé. Deux usages réels :

- les **tables de tests** (niveau 5), où c'est la forme canonique ;
- la construction d'une réponse JSON ad hoc (niveau 4).

Partout ailleurs, un type nommé est préférable : il se documente, se réutilise et peut
porter des méthodes.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

func main() {
	config := struct {
		Host string
		Port int
	}{Host: "localhost", Port: 8080}
	fmt.Printf("%+v\n", config)

	// Une table de cas : la forme des tests du niveau 5
	cases := []struct {
		in, want string
	}{
		{"  go ", "go"},
		{"", ""},
		{"a b", "ab"}, // attente fausse, exprès
	}
	for _, c := range cases {
		if got := strings.TrimSpace(c.in); got != c.want {
			fmt.Printf("TrimSpace(%q) = %q, attendu %q\n", c.in, got, c.want)
		}
	}

	// Une struct anonyme s'affecte à un type nommé qui a exactement les mêmes champs.
	type Server struct {
		Host string
		Port int
	}
	var s Server = config
	fmt.Println(s.Port)
}
```

Sortie :

```
{Host:localhost Port:8080}
TrimSpace("a b") = "a b", attendu "ab"
8080
```

### Balises de champ (*struct tags*)

```go
type User struct {
	ID    int    `json:"id"`
	Name  string `json:"name"`
	Email string `json:"email,omitempty"`
	Token string `json:"-"`               // jamais sérialisé
}
```

Une balise est une **chaîne littérale** accolée au champ. Le compilateur ne l'interprète
pas : elle est simplement conservée dans les métadonnées du type, et lue à l'exécution par
réflexion (niveau 9) — par `encoding/json`, `encoding/xml`, les validateurs, les ORM, etc.

Deux conséquences pratiques :
- Une faute de frappe dans une balise (`jsom:"id"`) **compile parfaitement** et échoue
  silencieusement à l'exécution. `go vet` possède une analyse `structtag` qui détecte les
  balises **malformées** (`json:id`, sans guillemets) — mais pas un nom de clé erroné comme
  `jsom`, qui est syntaxiquement correct.
- Les balises s'écrivent par convention avec des **accents graves** (`` ` ``) : la syntaxe
  `json:"id"` contient déjà des guillemets, qu'il faudrait échapper dans `"…"`.

Les balises seront exploitées au niveau 4 (JSON) et expliquées en profondeur au niveau 9
(réflexion).

#### Programme complet

```go
package main

import (
	"encoding/json"
	"fmt"
	"reflect"
)

type User struct {
	ID     int    `json:"id"`
	Name   string `json:"name"`
	Email  string `json:"email,omitempty"`
	Token  string `json:"-"`
	Typo   string `jsom:"oups"` // clé inconnue de encoding/json : ignorée
	secret string // non exporté : jamais sérialisé, balise ou pas
}

func main() {
	u := User{ID: 1, Name: "Alice", Token: "xyz", Typo: "?", secret: "s"}
	data, err := json.Marshal(u) // niveau 4
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(string(data))

	// Ce que lit encoding/json, par réflexion (niveau 9)
	for f := range reflect.TypeFor[User]().Fields() {
		fmt.Printf("%-7s json=%q\n", f.Name, f.Tag.Get("json"))
	}
}
```

Sortie :

```
{"id":1,"name":"Alice","Typo":"?"}
ID      json="id"
Name    json="name"
Email   json="email,omitempty"
Token   json="-"
Typo    json=""
secret  json=""
```

### Disposition mémoire et alignement

```go
type Bad struct {
	a bool   // 1 octet + 7 de bourrage
	b int64  // 8
	c bool   // 1 octet + 7 de bourrage
}            // 24 octets

type Good struct {
	b int64  // 8
	a bool   // 1
	c bool   // 1 + 6 de bourrage
}            // 16 octets
```

Les champs sont alignés sur leur taille naturelle, ce qui insère du **bourrage** (*padding*).
Réordonner les champs du plus grand au plus petit peut réduire nettement la taille.

À relativiser : cela n'a d'importance que pour des structs allouées en très grand nombre
(millions d'instances). Sur une struct de configuration, c'est du bruit. **Ne pas optimiser
sans mesurer** — `unsafe.Sizeof` donne la taille, et l'outil `fieldalignment` de
`golang.org/x/tools` signale les cas coûteux. On y reviendra au niveau 11.

#### Programme complet

```go
package main

import (
	"fmt"
	"unsafe"
)

type Bad struct {
	a bool
	b int64
	c bool
}

type Good struct {
	b int64
	a bool
	c bool
}

func main() {
	var x Bad
	fmt.Println("Bad  :", unsafe.Sizeof(x), "octets ; débuts :",
		unsafe.Offsetof(x.a), unsafe.Offsetof(x.b), unsafe.Offsetof(x.c))
	var y Good
	fmt.Println("Good :", unsafe.Sizeof(y), "octets ; débuts :",
		unsafe.Offsetof(y.b), unsafe.Offsetof(y.a), unsafe.Offsetof(y.c))

	const n = 1_000_000
	fmt.Printf("pour %d valeurs : %d Mo contre %d Mo\n",
		n, n*unsafe.Sizeof(x)/1e6, n*unsafe.Sizeof(y)/1e6)
	fmt.Println(unsafe.Sizeof(struct{}{})) // une struct sans champ n'occupe rien
}
```

Sortie :

```
Bad  : 24 octets ; débuts : 0 8 16
Good : 16 octets ; débuts : 0 8 9
pour 1000000 valeurs : 24 Mo contre 16 Mo
0
```

## Exemple

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

// Address est imbriquée par valeur : elle fait partie de Customer.
type Address struct {
	Street string
	City   string
	Zip    string `json:"postal_code"`
}

// Customer contient un slice et une map : sa copie est SUPERFICIELLE.
type Customer struct {
	ID      int
	Name    string
	Billing Address
	Tags    []string
	Meta    map[string]string
}

// Clone effectue une copie PROFONDE. Sans elle, `c2 := c1` partagerait
// Tags et Meta, et l'indépendance apparente serait une illusion.
func (c Customer) Clone() Customer {
	out := c // copie superficielle : champs scalaires et Address
	out.Tags = slices.Clone(c.Tags)
	out.Meta = maps.Clone(c.Meta) // maps.Clone : Go 1.21+
	return out
}

func main() {
	c1 := Customer{
		ID:      1,
		Name:    "Alice",
		Billing: Address{Street: "1 rue de la Paix", City: "Paris", Zip: "75002"},
		Tags:    []string{"vip"},
		Meta:    map[string]string{"source": "web"},
	}

	// Copie superficielle : le piège
	c2 := c1
	c2.Name = "Bob"          // indépendant
	c2.Billing.City = "Lyon" // indépendant : Address est imbriquée PAR VALEUR
	c2.Tags[0] = "spam"      // PARTAGÉ !
	fmt.Printf("c1 : %s %s tags=%v\n", c1.Name, c1.Billing.City, c1.Tags)

	// Copie profonde
	c3 := c1.Clone()
	c3.Tags[0] = "premium"
	c3.Meta["source"] = "mobile"
	fmt.Printf("c1 : tags=%v meta=%v\n", c1.Tags, c1.Meta)
	fmt.Printf("c3 : tags=%v meta=%v\n", c3.Tags, c3.Meta)

	// Comparabilité
	a1 := Address{City: "Paris"}
	a2 := Address{City: "Paris"}
	fmt.Println("adresses égales :", a1 == a2)
	// fmt.Println(c1 == c3)  // ← ne compilerait pas : Customer contient un slice

	// Une struct comparable peut être une clé de map
	seen := map[Address]int{a1: 1}
	seen[a2]++
	fmt.Println("clé partagée :", seen[a1]) // 2 : a1 et a2 sont la MÊME clé

	// Struct anonyme
	stats := struct {
		Total, Active int
	}{Total: 10, Active: 7}
	fmt.Printf("%+v\n", stats)
}
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `Billing Address` | Imbriquée **par valeur** : modifier `c2.Billing.City` ne touche pas `c1`. Un `*Address` aurait donné l'inverse. |
| `c2.Tags[0] = "spam"` | Le slice est **partagé**. C'est le piège central de la leçon. |
| `out := c` puis `slices.Clone` | Idiome de copie profonde : partir de la copie superficielle, puis remplacer explicitement chaque champ de référence. Ajouter un champ au type sans mettre `Clone` à jour est le bug classique. |
| `maps.Clone` | Go 1.21+. Avant, il fallait une boucle. |
| `map[Address]int` | Fonctionne parce qu'`Address` n'a que des champs comparables. |
| `seen[a2]++` donne 2 | Deux structs de même contenu sont la **même clé** : l'égalité est structurelle, pas par identité. |
| `%+v` | Affiche les noms de champs. Le réflexe de diagnostic n°1 sur une struct. |

## Erreurs fréquentes

1. **Littéral positionnel** : casse dès qu'un champ est ajouté, et impossible depuis un autre package si un champ n'est pas exporté.
2. **Croire qu'affecter une struct la copie entièrement** : slices, maps et pointeurs restent partagés.
3. **Oublier de mettre `Clone()` à jour** après avoir ajouté un champ de référence.
4. **Comparer avec `==` une struct contenant un slice** → ne compile pas.
5. **Utiliser `reflect.DeepEqual` en production** pour comparer : c'est lent et il compare des choses inattendues (deux slices `nil` et vide y sont différents).
6. **Exporter tous les champs par réflexe** : plus aucun invariant n'est protégeable.
7. **Faute de frappe dans une balise** : compile, échoue silencieusement, et `go vet` ne voit que les erreurs de syntaxe.
8. **Struct de vingt champs** : elle cache presque toujours trois concepts distincts.
9. **Optimiser l'alignement des champs sans mesure** : illisible pour un gain nul dans 99 % des cas.

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
)

type Contact struct{ Name, Email string }

type Team struct {
	Name    string
	Members []Contact
	Leads   []string // ajouté plus tard…
}

func (t Team) Clone() Team { // …mais Clone n'a pas été mis à jour (erreur 3)
	t.Members = slices.Clone(t.Members)
	return t
}

func main() {
	// 1. Deux champs de même type : une inversion passe inaperçue
	fmt.Printf("%+v\n", Contact{"ada@x.fr", "Ada"})
	fmt.Printf("%+v\n", Contact{Email: "ada@x.fr", Name: "Ada"}) // l'ordre n'importe plus

	// 3. Le champ oublié reste partagé
	t1 := Team{Name: "A", Members: []Contact{{Name: "Ada"}}, Leads: []string{"Ada"}}
	t2 := t1.Clone()
	t2.Members[0].Name = "Bob"
	t2.Leads[0] = "Bob"
	fmt.Println(t1.Members[0].Name, t1.Leads[0])

	// range donne une COPIE de chaque struct
	for _, m := range t1.Members {
		m.Name = "perdu"
	}
	fmt.Println(t1.Members[0].Name)
	for i := range t1.Members {
		t1.Members[i].Name = "gardé"
	}
	fmt.Println(t1.Members[0].Name)
}
```

Sortie :

```
{Name:ada@x.fr Email:Ada}
{Name:Ada Email:ada@x.fr}
Ada Bob
Ada
gardé
```

## Bonnes pratiques Go

- Littéraux **nommés**, toujours.
- Concevoir pour que la **zéro-valeur soit utilisable**.
- Champs non exportés dès qu'un invariant doit être protégé.
- Une struct, un concept. Si le nom contient « Data », « Info » ou « Manager », interroger le découpage.
- Documenter les unités et les invariants dans les commentaires de champ
  (`// balance en centimes, jamais négatif`).
- Écrire `Clone()` quand la struct contient des références et que l'indépendance compte —
  et le dire dans la documentation quand ce n'est **pas** le cas.
- Grouper les champs liés dans une struct imbriquée plutôt que d'aplatir vingt champs.
- Lancer `go vet` : il attrape les balises malformées et les littéraux positionnels fragiles.

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
)

// Money est un montant en centimes.
type Money struct {
	Cents    int
	Currency string // code à trois lettres ; "" signifie EUR
}

// Period groupe deux champs qui vont ensemble.
type Period struct{ Start, End int } // années, End incluse

// Contract décrit un contrat. Sa zéro-valeur est un contrat vide, utilisable.
type Contract struct {
	Client string
	Period Period
	Price  Money
	Notes  []string
}

// Clone retourne une copie indépendante, notes comprises.
func (c Contract) Clone() Contract {
	c.Notes = slices.Clone(c.Notes)
	return c
}

func years(p Period) int { return p.End - p.Start + 1 }

func main() {
	var draft Contract
	draft.Notes = append(draft.Notes, "à compléter") // la zéro-valeur suffit

	signed := draft.Clone()
	signed.Client = "Alice"
	signed.Period = Period{Start: 2026, End: 2028}
	signed.Price = Money{Cents: 120_00}
	signed.Notes[0] = "signé"

	fmt.Printf("%+v\n%+v\n", draft, signed)
	fmt.Println(years(signed.Period), "ans")
}
```

Sortie :

```
{Client: Period:{Start:0 End:0} Price:{Cents:0 Currency:} Notes:[à compléter]}
{Client:Alice Period:{Start:2026 End:2028} Price:{Cents:12000 Currency:} Notes:[signé]}
3 ans
```

## Ce que je dois retenir

- Littéral **nommé** ; les champs omis prennent leur zéro-valeur.
- Une struct est une **valeur** : la copier copie ses champs — mais la copie est
  **superficielle**, elle s'arrête au premier slice, map ou pointeur.
- Une struct est **comparable** si tous ses champs le sont ; c'est la condition pour être
  clé de map.
- Les structs imbriquées par valeur sont **contenues**, pas référencées.
- Les **balises** sont des chaînes lues par réflexion à l'exécution, invisibles au compilateur.
- L'ordre des champs influe sur la taille en mémoire — sujet du niveau 11, pas d'aujourd'hui.

🧵 **Fil rouge :** cette leçon ajoute une ligne au tableau *[Copié ou partagé ?](../../ressources/copie-ou-partage.md)* — c'est le moment de le relire.

➡️ [Exercices](exercices.md)
