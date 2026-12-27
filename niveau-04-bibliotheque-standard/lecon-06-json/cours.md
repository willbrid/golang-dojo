# Leçon 6 — JSON

> JSON est le format d'échange de presque toutes les API que l'on écrira au niveau 7. Go
> fournit deux paquets : `encoding/json`, présent depuis Go 1.0 et utilisé par l'immense
> majorité du code existant, et **`encoding/json/v2`** (avec `encoding/json/jsontext`),
> disponible sans option expérimentale en Go 1.27. Cette leçon apprend le premier, parce
> qu'on le lira partout, et montre précisément ce que le second corrige.

## Objectifs

1. Encoder et décoder des structs avec les balises `json:"…"`.
2. Connaître les pièges de `encoding/json` : `null` contre `[]`, insensibilité à la casse,
   champs inconnus, nombres dans `any`.
3. Décoder un flux avec `json.Decoder` sans tout charger.
4. Personnaliser la représentation d'un type (`MarshalJSON`/`UnmarshalJSON`).
5. Savoir ce que change `encoding/json/v2`.

## Explication

### Encoder et décoder

```go
type User struct {
	ID    int64    `json:"id"`
	Name  string   `json:"name"`
	Email string   `json:"email,omitempty"`
	Tags  []string `json:"tags"`
	hash  string   // non exporté : ignoré par json
}

b, err := json.Marshal(u)            // Go → []byte
err = json.Unmarshal(b, &u)          // []byte → Go : il faut un POINTEUR
```

Les règles de correspondance :

- **Seuls les champs exportés** sont encodés : `json` passe par la réflexion (niveau 9), qui
  n'a pas le droit de lire ni de modifier la valeur des autres. Un champ en minuscule est **silencieusement** ignoré.
- La **balise** (niveau 2, leçon 2) donne le nom JSON. Sans balise, le nom du champ Go est
  utilisé tel quel (`Name` → `"Name"`).
- `json:"-"` exclut le champ ; `json:",omitempty"` l'omet s'il est « vide » (zéro, `""`, nil,
  slice ou map de longueur 0) ; `json:",omitzero"` (Go 1.24) l'omet s'il vaut sa
  **zéro-valeur** — la seule option qui marche pour un `time.Time` ou une struct ;
  `json:",string"` encode un nombre **sous forme de chaîne**.

`json.Unmarshal(b, u)` sans `&` rend une erreur explicite : `json: Unmarshal(non-pointer main.User)`.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"fmt"
	"time"
)

type User struct {
	ID      int64     `json:"id,string"`
	Name    string    `json:"name"`
	Email   string    `json:"email,omitempty"`
	Tags    []string  `json:"tags"`
	Created time.Time `json:"created,omitzero"`
	Token   string    `json:"-"`
	Level   int       // sans balise : "Level"
	hash    string
}

func main() {
	u := User{ID: 7, Name: "Ada", Tags: []string{"admin"}, Token: "secret", hash: "h"}
	b, err := json.Marshal(u)
	fmt.Println(string(b), err)

	var back User
	err = json.Unmarshal(b, &back)
	fmt.Printf("%+v %v\n", back, err) // Token et hash n'ont pas voyagé

	var target any = back                                 // une copie, pas un pointeur
	fmt.Println(json.Unmarshal(b, target))                // go vet voit la forme directe, pas celle-ci
	fmt.Println(json.Unmarshal([]byte(`{"id":7`), &back)) // JSON coupé

	pretty, _ := json.MarshalIndent(map[string]int{"b": 2, "a": 1}, "", "  ")
	fmt.Println(string(pretty)) // clés de map triées
}
```

Sortie :

```
{"id":"7","name":"Ada","tags":["admin"],"Level":0} <nil>
{ID:7 Name:Ada Email: Tags:[admin] Created:0001-01-01 00:00:00 +0000 UTC Token: Level:0 hash:} <nil>
json: Unmarshal(non-pointer main.User)
unexpected end of JSON input
{
  "a": 1,
  "b": 2
}
```

### Correspondance des types

| JSON | Go (dans une struct) | Go (dans un `any`) |
|---|---|---|
| `true`/`false` | `bool` | `bool` |
| nombre | `int`, `float64`… | **`float64`** |
| chaîne | `string`, `[]byte` (base64) | `string` |
| tableau | slice, tableau | `[]any` |
| objet | struct, `map[string]T` | `map[string]any` |
| `null` | nil pour pointeurs, slices, maps, interfaces ; **aucun effet** sur les autres types | `nil` |

« Aucun effet » veut dire que `{"id": null}` laisse dans le champ `ID` la valeur qu'il avait
avant le décodage : zéro si la struct est neuve, l'ancienne valeur si on la réutilise. (En v2,
présenté plus bas, `null` remet toujours le champ à zéro.)

La colonne de droite contient un piège important : décodé dans un `any`, **tout nombre devient
un `float64`**. Un identifiant `12345678901234567890` devient `1.2345678901234567e+19` — les
derniers chiffres sont perdus (leçon 3 : 53 bits de mantisse). Solutions : décoder dans une
struct typée (toujours préférable), ou `decoder.UseNumber()` qui garde le nombre en texte
(`json.Number`).

Le même problème existe **de l'autre côté** : un client JavaScript lit tous les nombres en
`float64`. D'où l'option `,string` pour les grands identifiants `int64` : `"id":"1152921504606846976"`.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"fmt"
	"strings"
)

type Doc struct {
	ID    int64          `json:"id"`
	Ratio float64        `json:"ratio"`
	Data  []byte         `json:"data"`
	Meta  map[string]int `json:"meta"`
	Note  *string        `json:"note"`
}

func main() {
	d := Doc{ID: 5}
	err := json.Unmarshal([]byte(`{"id":null,"ratio":0.5,"data":"R28=","meta":{"a":1},"note":null}`), &d)
	fmt.Println(d.ID, d.Ratio, string(d.Data), d.Meta, d.Note, err) // id : null est sans effet

	// Dans un any : cinq types possibles, plus nil.
	var v any
	json.Unmarshal([]byte(`{"n":1,"s":"x","l":[true,null],"o":{}}`), &v)
	m := v.(map[string]any)
	fmt.Printf("%T %T %T %T %T\n", m["n"], m["s"], m["l"], m["o"], m["l"].([]any)[0])

	// Grands nombres : précision perdue, sauf avec UseNumber ou une struct.
	const big = `{"id":9007199254740993}`
	json.Unmarshal([]byte(big), &v)
	fmt.Printf("%.0f\n", v.(map[string]any)["id"])

	dec := json.NewDecoder(strings.NewReader(big))
	dec.UseNumber()
	dec.Decode(&v)
	n, err := v.(map[string]any)["id"].(json.Number).Int64()
	fmt.Println(n, err)

	json.Unmarshal([]byte(big), &d)
	fmt.Println(d.ID)

	fmt.Println(json.Unmarshal([]byte(`{"id":1.5}`), &d)) // pas de troncature silencieuse
}
```

Sortie :

```
5 0.5 Go map[a:1] <nil> <nil>
float64 string []interface {} map[string]interface {} bool
9007199254740992
9007199254740993 <nil>
9007199254740993
json: cannot unmarshal number 1.5 into Go struct field Doc.id of type int64
```

### Les pièges de `encoding/json` (v1)

Mesurés en Go 1.27 :

1. **Un slice nil s'encode `null`**, un slice vide `[]`. Pour un client qui fait
   `data.tags.length`, `null` est un plantage. Initialiser (`Tags: []string{}`) ou passer en v2.
2. **Le décodage est insensible à la casse** : `{"NAME": "x"}` remplit le champ `name`. Un
   attaquant peut ainsi contourner un filtre qui vérifiait la clé exacte en amont.
3. **Les champs inconnus sont ignorés** silencieusement : une faute de frappe côté client
   (`"emial"`) ne produit aucune erreur. `decoder.DisallowUnknownFields()` les refuse.
4. **Les clés dupliquées** sont acceptées, la dernière gagne.
5. **`<`, `>` et `&` sont échappés** en `\u003c`, `\u003e` et `\u0026` par défaut (prévu pour l'inclusion dans du
   HTML) : surprenant dans un journal ou un fichier.
6. Un `time.Duration` s'encode en **nanosecondes** (`3000000000` pour 3 s) — rarement ce qu'on
   veut dans une API.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"fmt"
	"os"
	"strings"
	"time"
)

type item struct {
	Name string   `json:"name"`
	Tags []string `json:"tags"`
}

func main() {
	show := func(v any) { b, err := json.Marshal(v); fmt.Println(string(b), err) }

	show(item{})                 // 1. nil → null
	show(item{Tags: []string{}}) //    vide → []

	var it item
	fmt.Println(json.Unmarshal([]byte(`{"NAME":"casse ignorée"}`), &it), it.Name) // 2
	fmt.Println(json.Unmarshal([]byte(`{"nmae":"x"}`), &it), it.Name)             // 3. ignoré

	dec := json.NewDecoder(strings.NewReader(`{"nmae":"x"}`))
	dec.DisallowUnknownFields()
	fmt.Println(dec.Decode(&it))

	fmt.Println(json.Unmarshal([]byte(`{"name":"a","name":"b"}`), &it), it.Name) // 4

	show("<a> & b") // 5. échappé pour le HTML
	enc := json.NewEncoder(os.Stdout)
	enc.SetEscapeHTML(false)
	enc.Encode("<a> & b")

	show(3 * time.Second) // 6. nanosecondes
}
```

Sortie :

```
{"name":"","tags":null} <nil>
{"name":"","tags":[]} <nil>
<nil> casse ignorée
<nil> casse ignorée
json: unknown field "nmae"
<nil> b
"\u003ca\u003e \u0026 b" <nil>
"<a> & b"
3000000000 <nil>
```

### Décoder un flux : `json.Decoder`

`json.Unmarshal` prend un `[]byte` entier. Pour un `io.Reader` (corps HTTP, fichier), on utilise
un `Decoder` :

```go
dec := json.NewDecoder(io.LimitReader(r, 1<<20))  // borné, leçon 5
dec.DisallowUnknownFields()
if err := dec.Decode(&req); err != nil { … }
```

Un `Decoder` lit aussi une **suite** de valeurs JSON (format *JSON Lines* : une valeur par
ligne) en appelant `Decode` en boucle jusqu'à `io.EOF`. Symétriquement, `json.NewEncoder(w)`
écrit directement dans un `io.Writer` (avec un `\n` après chaque valeur).

#### Programme complet

```go
package main

import (
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"os"
	"strings"
)

type event struct {
	Kind string `json:"kind"`
	N    int    `json:"n"`
}

// each appelle f sur chaque valeur du flux, une à la fois en mémoire.
func each(r io.Reader, f func(event)) error {
	dec := json.NewDecoder(r)
	for i := 1; ; i++ {
		var e event // neuve à chaque tour : un champ absent ne garde pas l'ancienne valeur
		if err := dec.Decode(&e); errors.Is(err, io.EOF) {
			return nil
		} else if err != nil {
			return fmt.Errorf("valeur %d : %w", i, err)
		}
		f(e)
	}
}

func main() {
	lines := `{"kind":"a","n":1}
{"kind":"b"}
{"kind":"c","n":3}`
	fmt.Println(each(strings.NewReader(lines), func(e event) { fmt.Println(e.Kind, e.N) }))
	fmt.Println(each(strings.NewReader(`{"kind":"a"} {"kind":2}`), func(event) {}))

	// Encoder écrit dans un Writer, une valeur par ligne.
	enc := json.NewEncoder(os.Stdout)
	for i := range 2 {
		if err := enc.Encode(event{"out", i}); err != nil {
			fmt.Println(err)
		}
	}

	// Une limite coupe le flux : l'erreur le dit.
	var e event
	err := json.NewDecoder(io.LimitReader(strings.NewReader(lines), 10)).Decode(&e)
	fmt.Println(err, errors.Is(err, io.ErrUnexpectedEOF))
}
```

Sortie :

```
a 1
b 0
c 3
<nil>
valeur 2 : json: cannot unmarshal number into Go struct field event.kind of type string
{"kind":"out","n":0}
{"kind":"out","n":1}
unexpected EOF true
```

### Personnaliser : `MarshalJSON` et `UnmarshalJSON`

Un type qui implémente `json.Marshaler` (`MarshalJSON() ([]byte, error)`) ou
`json.Unmarshaler` (`UnmarshalJSON([]byte) error`) contrôle sa représentation. Le paquet le
détecte par **assertion d'interface**, comme `fmt` avec `Stringer`.

```go
// Duration s'échange sous forme lisible : "1h30m".
type Duration time.Duration

func (d Duration) MarshalJSON() ([]byte, error) {
	return json.Marshal(time.Duration(d).String())
}

func (d *Duration) UnmarshalJSON(b []byte) error {
	var s string
	if err := json.Unmarshal(b, &s); err != nil {
		return err
	}
	v, err := time.ParseDuration(s)
	if err != nil {
		return err
	}
	*d = Duration(v)
	return nil
}
```

Deux règles :

- `MarshalJSON` sur **valeur**, `UnmarshalJSON` sur **pointeur** (il doit modifier la cible).
  C'est l'une des rares exceptions admises à la règle « un seul type de récepteur »
  (niveau 2, leçon 3), et la stdlib la pratique (`time.Time`).
- **Réutiliser** `json.Marshal`/`Unmarshal` à l'intérieur pour produire et lire du JSON valide :
  jamais de concaténation de chaînes.

Pour du texte, `encoding.TextMarshaler` (`MarshalText`) suffit souvent : `json` l'utilise
aussi, et le type devient utilisable comme **clé de map** JSON.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"fmt"
	"time"
)

// Duration s'échange sous forme lisible : MarshalJSON / UnmarshalJSON.
type Duration time.Duration

func (d Duration) MarshalJSON() ([]byte, error) { return json.Marshal(time.Duration(d).String()) }

func (d *Duration) UnmarshalJSON(b []byte) error {
	var s string
	if err := json.Unmarshal(b, &s); err != nil {
		return err
	}
	v, err := time.ParseDuration(s)
	if err != nil {
		return err
	}
	*d = Duration(v)
	return nil
}

// Color : du texte simple, MarshalText suffit et sert aussi de clé de map.
type Color struct{ R, G, B uint8 }

func (c Color) MarshalText() ([]byte, error) {
	return fmt.Appendf(nil, "#%02x%02x%02x", c.R, c.G, c.B), nil
}

func (c *Color) UnmarshalText(b []byte) error {
	if n, err := fmt.Sscanf(string(b), "#%02x%02x%02x", &c.R, &c.G, &c.B); err != nil || n != 3 {
		return fmt.Errorf("couleur %q invalide", b)
	}
	return nil
}

type Theme struct {
	Fade  Duration      `json:"fade"`
	Text  Color         `json:"text"`
	Usage map[Color]int `json:"usage"`
}

func main() {
	th := Theme{Duration(90 * time.Second), Color{255, 0, 16}, map[Color]int{{0, 0, 0}: 3}}
	b, err := json.Marshal(th)
	fmt.Println(string(b), err)

	var back Theme
	fmt.Println(json.Unmarshal(b, &back), time.Duration(back.Fade), back.Text, back.Usage)
	fmt.Println(json.Unmarshal([]byte(`{"text":"rouge"}`), &back))
	fmt.Println(json.Unmarshal([]byte(`{"fade":"2 jours"}`), &back))
}
```

Sortie :

```
{"fade":"1m30s","text":"#ff0010","usage":{"#000000":3}} <nil>
<nil> 1m30s {255 0 16} map[{0 0 0}:3]
couleur "rouge" invalide
time: unknown unit " jours" in duration "2 jours"
```

### `encoding/json/v2` : ce qui change

Le paquet v2 corrige les défauts de v1 **par défaut**. Comparaison mesurée en Go 1.27 :

| Situation | `encoding/json` | `encoding/json/v2` |
|---|---|---|
| slice/map nil | `null` | `[]` / `{}` |
| `{"NAME": …}` pour un champ `name` | accepté | **ignoré** (sensible à la casse) |
| clé dupliquée | dernière gagne | **erreur** `duplicate object member name` |
| `<`, `>`, `&` | échappés (`\u003c`…) | laissés tels quels |
| `null` vers un champ non pointeur | sans effet | remet le champ à zéro |
| ordre des clés d'une map | trié | **non trié** (option `Deterministic(true)`) |
| `time.Duration` | nanosecondes | **erreur** : pas de représentation par défaut |
| champs inconnus | ignorés | ignorés (option `RejectUnknownMembers(true)`) |
| API flux | `Decoder`/`Encoder` | `UnmarshalRead(r, &v)`, `MarshalWrite(w, v)` |
| options | méthodes du `Decoder` | arguments variadiques `opts ...Options` |
| erreurs | `cannot unmarshal string into Go struct field User.age` | ajoute le chemin JSON : `within "/age"` |

```go
import jsonv2 "encoding/json/v2"

err := jsonv2.UnmarshalRead(r, &req, jsonv2.RejectUnknownMembers(true))
```

Faut-il migrer ? Pour du code **neuf** dont on contrôle les deux bouts : v2 est plus sûr.
Pour une API **existante**, chaque ligne du tableau est un changement visible par les
clients (`null` devient `[]`, une clé en majuscules cesse de marcher) : migrer est une décision
de compatibilité, à prendre en connaissance de cause (niveau 13, leçon 6). Dans ce cours, les
exemples utilisent v1 parce que c'est ce qu'on rencontre partout.

`encoding/json` est désormais bâti sur l'implémentation de v2, avec des options qui conservent son
comportement historique : `json.DefaultOptionsV1()` les donne toutes d'un coup.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"encoding/json/jsontext"
	jsonv2 "encoding/json/v2"
	"fmt"
	"os"
	"strings"
	"time"
)

type item struct {
	Name string         `json:"name"`
	Tags []string       `json:"tags"`
	Meta map[string]int `json:"meta"`
	Age  int            `json:"age"`
}

func main() {
	v := item{Name: "<b>"}
	b1, _ := json.Marshal(v)
	b2, _ := jsonv2.Marshal(v)
	b3, _ := jsonv2.Marshal(v, json.DefaultOptionsV1())
	fmt.Printf("v1 : %s\nv2 : %s\nv2 en mode v1 identique : %t\n", b1, b2, string(b1) == string(b3))

	for _, in := range []string{`{"NAME":"x","age":null}`, `{"name":"a","name":"b"}`, `{"age":"douze"}`} {
		a, b := item{Age: 9}, item{Age: 9}
		err1, err2 := json.Unmarshal([]byte(in), &a), jsonv2.Unmarshal([]byte(in), &b)
		fmt.Printf("%s\n  v1 : %q %d %v\n  v2 : %q %d %v\n", in, a.Name, a.Age, err1, b.Name, b.Age, err2)
	}

	_, err := jsonv2.Marshal(time.Second)
	fmt.Println(err)

	// Flux et options.
	var it item
	err = jsonv2.UnmarshalRead(strings.NewReader(`{"nmae":"x"}`), &it, jsonv2.RejectUnknownMembers(true))
	fmt.Println(err)
	err = jsonv2.MarshalWrite(os.Stdout, map[string]int{"b": 2, "a": 1},
		jsonv2.Deterministic(true), jsontext.WithIndent("  "))
	fmt.Println("\n", err)
}
```

Sortie :

```
v1 : {"name":"\u003cb\u003e","tags":null,"meta":null,"age":0}
v2 : {"name":"<b>","tags":[],"meta":{},"age":0}
v2 en mode v1 identique : true
{"NAME":"x","age":null}
  v1 : "x" 9 <nil>
  v2 : "" 0 <nil>
{"name":"a","name":"b"}
  v1 : "b" 9 <nil>
  v2 : "a" 9 jsontext: duplicate object member name "name"
{"age":"douze"}
  v1 : "" 9 json: cannot unmarshal string into Go struct field item.age of type int
  v2 : "" 9 json: cannot unmarshal JSON string into Go int within "/age"
json: cannot marshal from Go time.Duration: no default representation
json: cannot unmarshal JSON string into Go main.item: unknown object member name "nmae"
{
  "a": 1,
  "b": 2
}
 <nil>
```

## Exemple

```go
package main

import (
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"strings"
	"time"
)

// Duration s'échange en texte lisible ("1h30m") au lieu de nanosecondes.
type Duration time.Duration

func (d Duration) MarshalJSON() ([]byte, error) {
	return json.Marshal(time.Duration(d).String())
}

func (d *Duration) UnmarshalJSON(b []byte) error {
	var s string
	if err := json.Unmarshal(b, &s); err != nil {
		return fmt.Errorf("durée : chaîne attendue : %w", err)
	}
	v, err := time.ParseDuration(s)
	if err != nil {
		return err
	}
	*d = Duration(v)
	return nil
}

type Job struct {
	ID       int64     `json:"id,string"`
	Name     string    `json:"name"`
	Timeout  Duration  `json:"timeout"`
	Tags     []string  `json:"tags"`
	Disabled bool      `json:"disabled,omitempty"`
	LastRun  time.Time `json:"last_run,omitzero"`
}

// decodeJobs lit une suite de Job au format JSON Lines, en refusant les champs inconnus.
func decodeJobs(r io.Reader) ([]Job, error) {
	dec := json.NewDecoder(r)
	dec.DisallowUnknownFields()
	var jobs []Job
	for i := 1; ; i++ {
		var j Job
		err := dec.Decode(&j)
		if errors.Is(err, io.EOF) {
			return jobs, nil
		}
		if err != nil {
			return jobs, fmt.Errorf("job %d : %w", i, err)
		}
		if j.Tags == nil {
			j.Tags = []string{} // un client recevra [] et non null
		}
		jobs = append(jobs, j)
	}
}

const input = `{"id":"9007199254740993","name":"backup","timeout":"1h30m","tags":["nuit"]}
{"id":"2","name":"report","timeout":"45s"}
{"id":"3","name":"purge","timeout":"10m","timout":"5m"}`

func main() {
	jobs, err := decodeJobs(strings.NewReader(input))
	fmt.Println("erreur :", err)

	out, _ := json.MarshalIndent(jobs, "", "  ")
	fmt.Println(string(out))

	var generic map[string]any
	json.Unmarshal([]byte(`{"id": 9007199254740993}`), &generic)
	fmt.Printf("dans un any : %T %.0f\n", generic["id"], generic["id"])
}
```

Sortie :

```
erreur : job 3 : json: unknown field "timout"
[
  {
    "id": "9007199254740993",
    "name": "backup",
    "timeout": "1h30m0s",
    "tags": [
      "nuit"
    ]
  },
  {
    "id": "2",
    "name": "report",
    "timeout": "45s",
    "tags": []
  }
]
dans un any : float64 9007199254740992
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `type Duration time.Duration` | Un type défini pour **porter** la représentation JSON ; l'arithmétique reste disponible par conversion. |
| `MarshalJSON` valeur / `UnmarshalJSON` pointeur | Le second doit modifier la cible. |
| `json.Marshal(…String())` | Produit une chaîne JSON correctement échappée ; jamais `"\"" + s + "\""`. |
| `,string` sur `ID` | `9007199254740993` dépasse 2⁵³ : transporté en texte, il arrive intact. |
| `omitzero` sur `LastRun` | Avec `omitempty`, un `time.Time` zéro serait encodé `"0001-01-01T00:00:00Z"`. |
| `Decode` en boucle jusqu'à `io.EOF` | JSON Lines : une valeur après l'autre, mémoire constante. |
| `errors.Is(err, io.EOF)` | La fin normale du flux, distinguée des vraies erreurs. |
| `"timout"` | La faute de frappe est **détectée** grâce à `DisallowUnknownFields`. Sans lui, le job 3 aurait été accepté avec un `timeout` nul. |
| `jobs` partiel + erreur | On rend ce qui a été décodé avec l'erreur : l'appelant choisit. |
| `9007199254740992` | Le même nombre, décodé dans un `any`, a perdu une unité. |

## Erreurs fréquentes

1. **Champ non exporté** → silencieusement absent du JSON.
2. **`Unmarshal` sans `&`**.
3. **Nombres dans `map[string]any`** → `float64`, précision perdue.
4. **`null` au lieu de `[]`** pour un slice nil.
5. **Ne pas refuser les champs inconnus** dans une API : les fautes de frappe des clients passent.
6. **`io.ReadAll` puis `Unmarshal`** sur un corps non borné.
7. **`omitempty` sur un `time.Time` ou une struct** : sans effet ; il faut `omitzero`.
8. **`UnmarshalJSON` avec récepteur valeur** : la modification est perdue.
9. **Construire du JSON par concaténation** : injection et échappement cassés.
10. **Migrer vers v2 une API publique** sans mesurer les différences visibles.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"fmt"
	"time"
)

type account struct {
	name string // 1. invisible pour json
	Note string `json:"note"`
}

type report struct {
	Day time.Time `json:"day,omitempty"` // 7. sans effet sur une struct
	End time.Time `json:"end,omitzero"`
}

// 8. Récepteur valeur : la modification est perdue.
type tag string

func (t tag) UnmarshalJSON(b []byte) error { t = tag(b); _ = t; return nil }

func main() {
	b, _ := json.Marshal(account{name: "Ada", Note: "ok"})
	fmt.Println(string(b))

	b, _ = json.Marshal(report{})
	fmt.Println(string(b))

	t := tag("avant")
	fmt.Println(json.Unmarshal([]byte(`"après"`), &t), t)

	// 9. Concaténer du JSON : une donnée hostile ajoute un champ.
	name := `x","admin":true,"z":"`
	bad := `{"name":"` + name + `"}`
	good, _ := json.Marshal(map[string]string{"name": name})
	fmt.Println(bad)
	fmt.Println(string(good))

	// Réutiliser une variable garde les anciennes valeurs.
	var a account
	json.Unmarshal([]byte(`{"note":"un"}`), &a)
	json.Unmarshal([]byte(`{}`), &a)
	fmt.Println(a.Note)
}
```

Sortie :

```
{"note":"ok"}
{"day":"0001-01-01T00:00:00Z"}
<nil> avant
{"name":"x","admin":true,"z":""}
{"name":"x\",\"admin\":true,\"z\":\""}
un
```

## Bonnes pratiques Go

- Décoder dans des **structs typées**, pas dans `map[string]any`.
- Balises en `snake_case` ou `camelCase` selon la convention de l'API — **une** convention.
- `json.NewDecoder` + `io.LimitReader` + `DisallowUnknownFields` pour les entrées externes.
- `,string` pour les identifiants `int64` destinés à du JavaScript.
- Slices initialisés quand le contrat de l'API promet un tableau.
- Les types métier portent leur propre représentation (`MarshalJSON`/`MarshalText`).
- `encoding/json/v2` pour du code neuf aux deux bouts maîtrisés.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"strings"
)

type createUser struct {
	Name  string   `json:"name"`
	Roles []string `json:"roles"`
}

// decode lit UNE valeur, bornée et stricte. T est connu de l'appelant : pas de map[string]any.
func decode[T any](r io.Reader, max int64) (T, error) {
	var v T
	dec := json.NewDecoder(io.LimitReader(r, max))
	dec.DisallowUnknownFields()
	if err := dec.Decode(&v); err != nil {
		return v, fmt.Errorf("corps invalide : %w", err)
	}
	if _, err := dec.Token(); !errors.Is(err, io.EOF) {
		return v, errors.New("corps invalide : données en trop")
	}
	return v, nil
}

func main() {
	for _, body := range []string{
		`{"name":"Ada","roles":["admin"]}`,
		`{"name":"Ada","rôles":[]}`,
		`{"name":"Ada"} {"name":"Alan"}`,
		`{"name":["Ada"]}`,
	} {
		u, err := decode[createUser](strings.NewReader(body), 1<<10)
		if err != nil {
			fmt.Println(err)
			continue
		}
		fmt.Println(u.Name, u.Roles)
	}

	// Le contrat promet un tableau : on initialise.
	b, _ := json.Marshal(createUser{Name: "Alan", Roles: []string{}})
	fmt.Println(string(b))
}
```

Sortie :

```
Ada [admin]
corps invalide : json: unknown field "rôles"
corps invalide : données en trop
corps invalide : json: cannot unmarshal array into Go struct field createUser.name of type string
{"name":"Alan","roles":[]}
```

## Ce que je dois retenir

- Seuls les champs **exportés** ; la balise donne le nom ; `omitempty`, `omitzero`, `string`, `-`.
- Dans un `any`, tout nombre est un `float64`.
- v1 : slice nil → `null`, décodage insensible à la casse, champs inconnus ignorés.
- `json.Decoder` pour les flux, `Decode` en boucle jusqu'à `io.EOF`.
- `MarshalJSON` valeur, `UnmarshalJSON` pointeur.
- `encoding/json/v2` (1.27) : défauts plus sûrs, mais changements visibles.

---

➡️ [Exercices](exercices.md)
