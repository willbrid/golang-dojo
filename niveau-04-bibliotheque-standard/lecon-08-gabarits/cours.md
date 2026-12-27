# Leçon 8 — Gabarits

> Générer un courriel, un fichier de configuration, un rapport ou une page HTML à partir de
> données : c'est le rôle des gabarits (*templates*). Go en fournit deux paquets à la syntaxe
> **identique** — `text/template` et `html/template` — dont la différence est une question de
> sécurité. Utiliser le mauvais pour du HTML, c'est ouvrir une faille XSS.

## Objectifs

1. Écrire et exécuter un gabarit : actions, pipelines, conditions, boucles, variables.
2. Organiser des gabarits réutilisables (`define`, `template`, `block`) et les embarquer.
3. Comprendre l'**échappement contextuel** de `html/template` et pourquoi il est indispensable.
4. Savoir où mettre la logique : dans le gabarit, ou dans le code Go.

## Explication

### Le principe

```go
t := template.Must(template.New("hello").Parse("Bonjour {{.Name}}, vous avez {{.Count}} messages.\n"))
err := t.Execute(os.Stdout, data)   // écrit dans n'importe quel io.Writer (leçon 5)
```

Le texte est recopié tel quel ; ce qui est entre `{{` et `}}` est une **action**, évaluée avec
les données. `.` (le point) désigne la donnée **courante** : au départ, la valeur passée à
`Execute`.

`template.Must` panique si le gabarit ne se compile pas — même raisonnement que
`regexp.MustCompile` (leçon 2) : légitime pour un gabarit écrit dans le code, analysé au
démarrage.

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"strings"
	"text/template"
)

type inbox struct {
	Name  string
	Count int
}

var hello = template.Must(template.New("hello").Parse("Bonjour {{.Name}}, vous avez {{.Count}} messages.\n"))

func main() {
	if err := hello.Execute(os.Stdout, inbox{"Ada", 3}); err != nil {
		fmt.Println(err)
	}

	// Le même gabarit, une autre donnée, une autre destination.
	var sb strings.Builder
	err := hello.Execute(&sb, map[string]any{"Name": "Alan", "Count": 0})
	fmt.Print(sb.String(), err, "\n")

	// La donnée peut être n'importe quelle valeur : « . » est alors cette valeur.
	template.Must(template.New("n").Parse("valeur : {{.}}\n")).Execute(os.Stdout, 42)

	// Une erreur de syntaxe est rendue par Parse.
	_, err = template.New("faux").Parse("Bonjour {{.Name")
	fmt.Println(err)
}
```

Sortie :

```
Bonjour Ada, vous avez 3 messages.
Bonjour Alan, vous avez 0 messages.
<nil>
valeur : 42
template: faux:1: unclosed action
```

### Les actions

| Action | Rôle |
|---|---|
| `{{.Name}}` | champ (exporté) d'une struct, clé d'une map, ou méthode sans argument |
| `{{.User.Email}}` | chaîne d'accès |
| `{{.Name \| printf "%-10s"}}` | **pipeline** : le résultat devient le dernier argument de la fonction suivante |
| `{{if .Admin}}…{{else if .Mod}}…{{else}}…{{end}}` | condition : faux = zéro-valeur, nil, vide |
| `{{range .Items}}…{{.}}…{{else}}aucun{{end}}` | boucle ; `.` devient l'élément ; `else` si vide |
| `{{range $i, $e := .Items}}` | avec indice et variable |
| `{{with .Address}}…{{.City}}…{{end}}` | change `.` si la valeur est non vide |
| `{{$total := len .Items}}` | variable locale |
| `{{/* commentaire */}}` | |
| `{{- …}}`, `{{… -}}` | supprime les espaces et sauts de ligne avant/après |

Les fonctions prédéfinies : `len`, `index`, `printf`, `print`, `and`, `or`, `not`, `eq`, `ne`,
`lt`, `le`, `gt`, `ge`, `slice`, `html`, `js`, `urlquery`, `call`.

```go
{{if and .Active (gt .Count 0)}}…{{end}}   // les arguments se parenthèsent
```

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"text/template"
)

type Address struct{ City string }

type Item struct {
	Name string
	Qty  int
}

func (i Item) Label() string { return fmt.Sprintf("%s ×%d", i.Name, i.Qty) }

type Order struct {
	Client  string
	Admin   bool
	Address *Address
	Items   []Item
	Notes   map[string]string
}

const src = `{{- /* un commentaire, absent de la sortie */ -}}
champ      : {{.Client}} / {{.Notes.urgent}}
pipeline   : [{{.Client | printf "%-6s"}}] {{len .Items | printf "%03d"}}
condition  : {{if .Admin}}admin{{else if gt (len .Items) 1}}client fidèle{{else}}client{{end}}
et / ou    : {{and .Client (not .Admin)}} {{or .Admin "défaut"}}
{{- with .Address}}
with       : {{.City}} pour {{$.Client}}
{{- else}}
with       : sans adresse
{{- end}}
{{- $total := 0}}
{{- range $i, $e := .Items}}
{{- if eq $e.Qty 0}}{{continue}}{{end}}
{{- $total = len $.Items}}
  {{$i}}. {{$e.Label}}
{{- else}}
  aucun article
{{- end}}
variable   : {{$total}}
indice     : {{(index .Items 0).Name}} {{slice .Client 0 2}}
range n    : {{range 3}}{{.}} {{end}}
`

func main() {
	t := template.Must(template.New("order").Parse(src))
	err := t.Execute(os.Stdout, Order{
		Client:  "Ada",
		Address: &Address{"Lyon"},
		Items:   []Item{{"stylo", 2}, {"rien", 0}, {"livre", 1}},
		Notes:   map[string]string{"urgent": "oui"},
	})
	fmt.Println(err)
}
```

Sortie :

```
champ      : Ada / oui
pipeline   : [Ada   ] 003
condition  : client fidèle
et / ou    : true défaut
with       : Lyon pour Ada
  0. stylo ×2
  2. livre ×1
variable   : 3
indice     : stylo Ad
range n    : 0 1 2 
<nil>
```

### Ajouter ses fonctions

```go
t := template.New("r").Funcs(template.FuncMap{
	"upper": strings.ToUpper,
	"money": func(c Cents) string { return c.String() },
})
// Funcs AVANT Parse : l'analyseur doit connaître les noms.
```

Une fonction du `FuncMap` peut rendre une valeur, ou une valeur et une `error` — une erreur
interrompt l'exécution.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"os"
	"strings"
	"text/template"
)

type Cents int64

func (c Cents) String() string { return fmt.Sprintf("%d,%02d €", int64(c)/100, int64(c)%100) }

var funcs = template.FuncMap{
	"upper": strings.ToUpper,
	"money": func(c Cents) string { return c.String() },
	"div": func(a, b int) (int, error) { // une erreur interrompt l'exécution
		if b == 0 {
			return 0, errors.New("division par zéro")
		}
		return a / b, nil
	},
}

func main() {
	const src = "{{.Name | upper}} : {{money .Price}}, moyenne {{div .Sum .N}}\n"
	t := template.Must(template.New("r").Funcs(funcs).Parse(src))

	type view struct {
		Name   string
		Price  Cents
		Sum, N int
	}
	fmt.Println(t.Execute(os.Stdout, view{"stylo", 1250, 30, 4}))
	fmt.Println(t.Execute(os.Stdout, view{"stylo", 1250, 30, 0}))

	// Funcs après Parse : trop tard.
	_, err := template.New("r").Parse(src)
	fmt.Println(err)
}
```

Sortie :

```
STYLO : 12,50 €, moyenne 7
<nil>
STYLO : 12,50 €, moyenne template: r:1:48: executing "r" at <div .Sum .N>: error calling div: division par zéro
template: r:1: function "upper" not defined
```

### Les erreurs : à l'analyse et à l'exécution

- Erreur de **syntaxe** : rendue par `Parse`.
- Erreur d'**exécution** : rendue par `Execute` — champ inexistant dans une struct
  (`can't evaluate field Nope in type …`), fonction qui échoue.

**Piège** : une clé **absente d'une map** n'est pas une erreur par défaut ; `text/template`
affiche `<no value>`, `html/template` une chaîne vide. L'option `Option("missingkey=error")` la transforme en erreur. Préférer des
**structs** comme données : une faute de frappe y devient une erreur.

**Autre piège** : `Execute` écrit **au fil de l'eau**. En cas d'erreur au milieu, la moitié de la
sortie a déjà été écrite dans le `Writer`. Pour une réponse HTTP ou un fichier, exécuter dans un
`bytes.Buffer`, et ne copier vers la destination qu'en cas de succès.

#### Programme complet

```go
package main

import (
	"bytes"
	"fmt"
	htmpl "html/template"
	"io"
	"os"
	"text/template"
)

// render n'écrit dans w que si tout le gabarit a réussi.
func render(w io.Writer, t *template.Template, data any) error {
	var buf bytes.Buffer
	if err := t.Execute(&buf, data); err != nil {
		return err
	}
	_, err := buf.WriteTo(w)
	return err
}

func main() {
	_, err := template.New("a").Parse("{{if .X}}pas de end")
	fmt.Println("analyse   :", err)

	t := template.Must(template.New("b").Parse("Bonjour {{.Nom}} !\n"))
	err = t.Execute(io.Discard, struct{ Name string }{"Ada"})
	fmt.Println("exécution :", err)

	// Clé absente d'une map : silence.
	m := map[string]string{"nom": "Ada"}
	t.Execute(os.Stdout, m)
	htmpl.Must(htmpl.New("h").Parse("Bonjour {{.Nom}} !\n")).Execute(os.Stdout, m)
	fmt.Println(t.Option("missingkey=error").Execute(io.Discard, m))

	// Sortie partielle : le début est déjà parti quand l'erreur survient.
	bad := template.Must(template.New("c").Parse("ligne 1\n{{index . 9}}\nligne 3\n"))
	fmt.Println("| direct :", bad.Execute(os.Stdout, []int{1}))
	fmt.Println("| tampon :", render(os.Stdout, bad, []int{1}))
}
```

Sortie :

```
analyse   : template: a:1: unexpected EOF
exécution : template: b:1:10: executing "b" at <.Nom>: can't evaluate field Nom in type struct { Name string }
Bonjour <no value> !
Bonjour  !
template: b:1:10: executing "b" at <.Nom>: map has no entry for key "Nom"
ligne 1
| direct : template: c:2:2: executing "c" at <index . 9>: error calling index: index out of range: 9
| tampon : template: c:2:2: executing "c" at <index . 9>: error calling index: index out of range: 9
```

### Composer : `define`, `template`, `block`

```
{{define "base"}}<html><body>{{template "content" .}}</body></html>{{end}}
{{define "content"}}<p>{{.Message}}</p>{{end}}
```

`{{template "nom" .}}` inclut un gabarit nommé en lui passant une donnée (ne pas oublier le `.`,
sinon le sous-gabarit reçoit `nil`). `{{block "nom" .}}défaut{{end}}` définit **et** inclut, avec
un contenu par défaut qu'un autre fichier peut redéfinir — le mécanisme des mises en page.

`template.ParseFS(fsys, "templates/*.html")` analyse tous les fichiers d'un `fs.FS` — typiquement
un `embed.FS` (leçon 7) : les gabarits voyagent dans le binaire.

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"embed"
	"fmt"
	"html/template"
	"os"
)

//go:embed templates/*.html
var files embed.FS

// Une analyse par page : chacune redéfinit « content » sur la même base.
func page(name string) *template.Template {
	return template.Must(template.ParseFS(files, "templates/base.html", "templates/"+name))
}

func main() {
	pages := map[string]*template.Template{"home": page("home.html"), "about": page("about.html")}
	data := struct{ Title, User string }{"Accueil", "Ada"}

	for _, name := range []string{"home", "about"} {
		if err := pages[name].ExecuteTemplate(os.Stdout, "base", data); err != nil {
			fmt.Println(err)
		}
	}
	fmt.Println(pages["about"].Lookup("title") != nil, pages["about"].Lookup("hello") != nil)
}
```

```
# Fichier : templates/base.html
{{define "base" -}}
<title>{{block "title" .}}Mon site{{end}}</title>
<main>{{block "content" .}}page vide{{end}}</main>
{{end}}
```

```
# Fichier : templates/home.html
{{define "title"}}{{.Title}}{{end}}
{{define "content"}}{{template "hello" .User}} et {{template "hello"}}{{end}}
{{define "hello"}}Bonjour {{if .}}{{.}}{{else}}(sans donnée){{end}}{{end}}
```

```
# Fichier : templates/about.html
{{define "content"}}À propos{{end}}
```

Sortie :

```
<title>Accueil</title>
<main>Bonjour Ada et Bonjour (sans donnée)</main>
<title>Mon site</title>
<main>À propos</main>
true false
```

### `text/template` contre `html/template`

Même gabarit, même donnée hostile `"><script>alert('x')</script>&` :

```html
<a href="/u?q={{.Q}}" onclick="f({{.Q}})" title="{{.Q}}">{{.Q}}</a>
```

Avec **`text/template`** (aucune protection) :

```html
<a href="/u?q="><script>alert('x')</script>&" onclick="f("><script>alert('x')</script>&)" …
```

Le script est injecté dans la page : c'est une faille **XSS** (*cross-site scripting*). Le
navigateur de chaque visiteur exécute le code de l'attaquant, avec sa session.

Avec **`html/template`** :

```html
<a href="/u?q=%22%3e%3cscript%3e…" onclick="f(&#34;\&#34;\u003e\u003cscript…&#34;)"
   title="&#34;&gt;&lt;script&gt;…">&#34;&gt;&lt;script&gt;…</a>
```

La même valeur est échappée **quatre fois différemment** : encodage d'URL dans le `href`, chaîne
JavaScript dans le `onclick`, entités HTML dans l'attribut et dans le texte. C'est
l'**échappement contextuel** : `html/template` analyse le HTML et sait, à chaque `{{…}}`, dans
quel langage il se trouve. Aucune fonction d'échappement unique ne pourrait faire ça.

Il neutralise aussi les URL dangereuses : `href="{{.U}}"` avec `javascript:alert(1)` devient
`href="#ZgotmplZ"` — une valeur sentinelle qui signale « contenu refusé ».

Règle sans exception : **tout HTML se génère avec `html/template`**. `text/template` est pour le
texte brut, les configurations, le code généré, les courriels en texte.

#### Programme complet

```go
package main

import (
	"fmt"
	htmpl "html/template"
	"os"
	ttmpl "text/template"
)

const src = `<a href="{{.URL}}" title="{{.Q}}">{{.Q}}</a>
<a href="/search?q={{.Q}}">lien</a>
<script>const q = {{.Q}};</script>
`

func main() {
	data := struct{ URL, Q string }{
		URL: "javascript:alert(1)",
		Q:   `"><script>alert('x')</script>`,
	}
	fmt.Println("== text/template : injection")
	if err := ttmpl.Must(ttmpl.New("t").Parse(src)).Execute(os.Stdout, data); err != nil {
		fmt.Println(err)
	}
	fmt.Println("== html/template : un échappement par contexte")
	if err := htmpl.Must(htmpl.New("h").Parse(src)).Execute(os.Stdout, data); err != nil {
		fmt.Println(err)
	}

	// Dans un <script>, une valeur Go devient une valeur JavaScript.
	js := htmpl.Must(htmpl.New("j").Parse("<script>f({{.}})</script>\n"))
	js.Execute(os.Stdout, map[string]any{"n": 1, "ok": true, "l": []int{1, 2}})
}
```

Sortie :

```
== text/template : injection
<a href="javascript:alert(1)" title=""><script>alert('x')</script>">"><script>alert('x')</script></a>
<a href="/search?q="><script>alert('x')</script>">lien</a>
<script>const q = "><script>alert('x')</script>;</script>
== html/template : un échappement par contexte
<a href="#ZgotmplZ" title="&#34;&gt;&lt;script&gt;alert(&#39;x&#39;)&lt;/script&gt;">&#34;&gt;&lt;script&gt;alert(&#39;x&#39;)&lt;/script&gt;</a>
<a href="/search?q=%22%3e%3cscript%3ealert%28%27x%27%29%3c%2fscript%3e">lien</a>
<script>const q = "\"\u003e\u003cscript\u003ealert('x')\u003c/script\u003e";</script>
<script>f({"l":[1,2],"n":1,"ok":true})</script>
```

### Contourner l'échappement : `template.HTML`

Pour insérer du HTML **de confiance** (produit par son propre code, par un convertisseur
Markdown qui assainit), on le convertit en `template.HTML`, `template.URL`, `template.JS`… :
`html/template` l'insère alors tel quel. Chaque conversion de ce type est une **affirmation de
sécurité** : jamais sur une donnée venue d'un utilisateur. En revue de code, chaque
`template.HTML(…)` mérite une question.

#### Programme complet

```go
package main

import (
	"fmt"
	"html/template"
	"os"
	"strings"
)

var t = template.Must(template.New("c").Parse("<p>{{.}}</p>\n"))

// bold construit du HTML de confiance : la donnée est échappée AVANT d'être entourée.
func bold(text string) template.HTML {
	return template.HTML("<b>" + template.HTMLEscapeString(text) + "</b>")
}

func main() {
	user := `<img src=x onerror=alert(1)>`

	t.Execute(os.Stdout, user)                // chaîne ordinaire : échappée
	t.Execute(os.Stdout, bold(user))          // balise à nous, contenu échappé
	t.Execute(os.Stdout, template.HTML(user)) // FAILLE : affirmation de sécurité fausse

	link := template.Must(template.New("l").Parse(`<a href="{{.}}">x</a>` + "\n"))
	link.Execute(os.Stdout, "javascript:void(0)")
	link.Execute(os.Stdout, template.URL("javascript:void(0)")) // protection levée
	link.Execute(os.Stdout, "https://exemple.com/a b")

	fmt.Println(strings.Contains(string(bold("a&b")), "&amp;"))
}
```

Sortie :

```
<p>&lt;img src=x onerror=alert(1)&gt;</p>
<p><b>&lt;img src=x onerror=alert(1)&gt;</b></p>
<p><img src=x onerror=alert(1)></p>
<a href="#ZgotmplZ">x</a>
<a href="javascript:void%280%29">x</a>
<a href="https://exemple.com/a%20b">x</a>
true
```

### Où mettre la logique

Le langage de gabarits est volontairement pauvre : pas d'arithmétique, pas d'affectation de
champ. C'est voulu. Un gabarit **présente** des données ; il ne les **calcule** pas. La bonne
pratique est de préparer dans le code Go une **struct de vue** qui contient exactement ce que le
gabarit affiche (totaux calculés, dates déjà formatées, listes déjà triées), et de garder le
gabarit trivial.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"os"
	"slices"
	"text/template"
	"time"
)

// Le modèle : données brutes.
type Sale struct {
	Product string
	Cents   int64
	At      time.Time
}

// La vue : exactement ce que le gabarit affiche.
type Row struct{ Product, Amount, Share string }

type View struct {
	Period string
	Rows   []Row
	Total  string
}

func euros(c int64) string { return fmt.Sprintf("%d,%02d €", c/100, c%100) }

// NewView fait les tris, les calculs et la mise en forme.
func NewView(sales []Sale) View {
	sales = slices.SortedFunc(slices.Values(sales), func(a, b Sale) int { return cmp.Compare(b.Cents, a.Cents) })
	var total int64
	for _, s := range sales {
		total += s.Cents
	}
	v := View{Total: euros(total)}
	for _, s := range sales {
		v.Rows = append(v.Rows, Row{s.Product, euros(s.Cents), fmt.Sprintf("%d %%", s.Cents*100/total)})
		v.Period = s.At.Format("01/2006")
	}
	return v
}

var report = template.Must(template.New("r").Parse(`Ventes {{.Period}}
{{range .Rows}}{{printf "%-8s %9s %5s" .Product .Amount .Share}}
{{else}}aucune vente
{{end}}Total {{.Total}}
`))

func main() {
	day := time.Date(2026, 11, 3, 0, 0, 0, 0, time.UTC)
	v := NewView([]Sale{{"souris", 1950, day}, {"clavier", 4990, day}})
	if err := report.Execute(os.Stdout, v); err != nil {
		fmt.Println(err)
	}
	if err := report.Execute(os.Stdout, NewView(nil)); err != nil {
		fmt.Println(err)
	}
}
```

Sortie :

```
Ventes 11/2026
clavier    49,90 €  71 %
souris     19,50 €  28 %
Total 69,40 €
Ventes 
aucune vente
Total 0,00 €
```

## Exemple

```go
package main

import (
	"bytes"
	"fmt"
	"html/template"
	"os"
	"strings"
)

const page = `{{define "page" -}}
<h1>{{.Title}}</h1>
{{template "list" .Items}}
<p>Total : {{.Total}}</p>
{{- end}}

{{define "list" -}}
<ul>
{{- range .}}
  <li><a href="/produit?id={{.ID}}">{{.Name | upper}}</a> — {{.Price}}{{if .Promo}} <b>promo</b>{{end}}</li>
{{- else}}
  <li>aucun produit</li>
{{- end}}
</ul>
{{- end}}`

type Item struct {
	ID    string
	Name  string
	Price string // déjà formaté par le code Go : le gabarit ne calcule pas
	Promo bool
}

// View contient EXACTEMENT ce que le gabarit affiche.
type View struct {
	Title string
	Items []Item
	Total string
}

var tmpl = template.Must(template.New("").Funcs(template.FuncMap{
	"upper": strings.ToUpper,
}).Parse(page))

// render exécute dans un buffer : rien n'est écrit en cas d'erreur à mi-chemin.
func render(name string, data any) ([]byte, error) {
	var buf bytes.Buffer
	if err := tmpl.ExecuteTemplate(&buf, name, data); err != nil {
		return nil, err
	}
	return buf.Bytes(), nil
}

func main() {
	v := View{
		Title: "Catalogue <été>",
		Items: []Item{
			{ID: "42", Name: "clavier", Price: "49,90 €", Promo: true},
			{ID: `1"><script>x()</script>`, Name: "<b>souris</b>", Price: "19,50 €"},
		},
		Total: "69,40 €",
	}
	out, err := render("page", v)
	if err != nil {
		fmt.Println(err)
		return
	}
	os.Stdout.Write(out)
	fmt.Println()

	empty, _ := render("list", []Item(nil))
	fmt.Println(string(empty))

	if _, err := render("page", struct{ Title string }{"x"}); err != nil {
		fmt.Println("erreur :", err)
	}
}
```

Sortie :

```
<h1>Catalogue &lt;été&gt;</h1>
<ul>
  <li><a href="/produit?id=42">CLAVIER</a> — 49,90 € <b>promo</b></li>
  <li><a href="/produit?id=1%22%3e%3cscript%3ex%28%29%3c%2fscript%3e">&lt;B&gt;SOURIS&lt;/B&gt;</a> — 19,50 €</li>
</ul>
<p>Total : 69,40 €</p>
<ul>
  <li>aucun produit</li>
</ul>
erreur : template: :3:18: executing "page" at <.Items>: can't evaluate field Items in type struct { Title string }
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `{{define …}}` × 2 | Deux gabarits nommés dans une seule source ; `ExecuteTemplate` choisit lequel exécuter. |
| `{{template "list" .Items}}` | Le sous-gabarit reçoit **seulement** la liste : `.` y désigne `[]Item`. |
| `{{-` et `-}}` | Contrôlent les sauts de ligne : sans eux, la sortie serait pleine de lignes vides. |
| `{{range .}}…{{else}}` | Le cas vide est traité **dans** le gabarit, pas par un `if len`. |
| `{{.Name \| upper}}` | Pipeline vers une fonction du `FuncMap`, déclaré **avant** `Parse`. |
| `Price string` | La vue reçoit des valeurs déjà formatées : aucune logique monétaire dans le gabarit. |
| L'`ID` hostile | Encodé pour une URL (`%22%3e…`) ; le nom contenant `<b>` est échappé en entités. Aucun code injecté. |
| `render` dans un `bytes.Buffer` | Le dernier appel échoue **après** avoir produit le `<h1>` : grâce au buffer, rien n'est envoyé. |
| `can't evaluate field Items` | Avec une struct, un champ absent est une **erreur**. Avec une `map[string]any` sans clé `Items`, `html/template` aurait rendu une page à moitié vide **sans erreur**. |

## Erreurs fréquentes

1. **`text/template` pour du HTML** : XSS.
2. **`template.HTML(saisieUtilisateur)`** : on a désactivé la protection à la main.
3. **`Funcs` après `Parse`** : `function "upper" not defined`.
4. **`{{template "x"}}` sans le `.`** : le sous-gabarit reçoit `nil`.
5. **Exécuter directement vers la réponse** : sortie à moitié écrite en cas d'erreur.
6. **Des maps comme données** : les fautes de frappe donnent `<no value>`, sans erreur.
7. **De la logique métier dans le gabarit** : calculs, tris, formats.
8. **Analyser le gabarit à chaque requête** : on l'analyse une fois, au démarrage.
9. **Champ non exporté** dans la struct de vue : inaccessible au gabarit.

#### Programme complet

```go
package main

import (
	"fmt"
	"html/template"
	"os"
	"strings"
)

type view struct {
	Title string
	owner string // 9. non exporté
}

func try(name, src string, data any) {
	t, err := template.New(name).Parse(src)
	if err != nil {
		fmt.Println("analyse   :", err)
		return
	}
	var sb strings.Builder
	if err := t.Execute(&sb, data); err != nil {
		fmt.Println("exécution :", err)
		return
	}
	fmt.Println(sb.String())
}

func main() {
	v := view{"Accueil", "Ada"}

	try("oubli-func", "{{.Title | upper}}", v)                           // 3
	try("sans-point", `{{define "x"}}[{{.}}]{{end}}{{template "x"}}`, v) // 4 : . vaut nil
	try("avec-point", `{{define "x"}}[{{.Title}}]{{end}}{{template "x" .}}`, v)
	try("prive", "{{.owner}}", v)                                      // 9
	try("faute", "{{.Titre}}|", map[string]string{"Title": "Accueil"}) // 6 : silencieux
	try("arithmetique", "{{1 + 2}}", nil)                              // 7 : pas de calcul

	// Un gabarit html/template exécuté ne peut plus être complété.
	t := template.Must(template.New("t").Parse("ok\n"))
	t.Execute(os.Stdout, nil)
	_, err := t.Parse("autre")
	fmt.Println(err)
}
```

Sortie :

```
analyse   : template: oubli-func:1: function "upper" not defined
[]
[Accueil]
exécution : template: prive:1:2: executing "prive" at <.owner>: owner is an unexported field of struct type main.view
|
analyse   : template: arithmetique:1: illegal number syntax: "+"
ok
html/template: cannot Parse after Execute
```

## Bonnes pratiques Go

- `html/template` pour tout ce qui finit dans un navigateur.
- Gabarits analysés **une fois** (variable de paquet, `Must`), embarqués avec `//go:embed` et `ParseFS`.
- Une **struct de vue** par page, préparée par le code Go.
- Exécuter dans un buffer, puis écrire.
- Chaque `template.HTML`/`URL`/`JS` justifié en commentaire.
- Pour du code Go généré : `text/template` puis `go/format.Source` pour un résultat `gofmt`.

Génération de code : `text/template` produit le texte, `go/format` le valide et le met en forme. La
première ligne suit la convention décrite par `go help generate`.

#### Programme complet

```go
package main

import (
	"bytes"
	"fmt"
	"go/format"
	"text/template"
)

var codeTmpl = template.Must(template.New("code").Parse(`// Code generated by demo; DO NOT EDIT.

package {{.Package}}

{{range .Fields}}
// {{.Name}} rend le champ {{.Field}}.
func (c *Config) {{.Name}}() {{.Type}} { return c.{{.Field}} }
{{end}}`))

type field struct{ Name, Field, Type string }

type view struct {
	Package string
	Fields  []field
}

func generate(v view) ([]byte, error) {
	var buf bytes.Buffer
	if err := codeTmpl.Execute(&buf, v); err != nil {
		return nil, err
	}
	out, err := format.Source(buf.Bytes())
	if err != nil {
		return nil, fmt.Errorf("code généré invalide : %w", err)
	}
	return out, nil
}

func main() {
	out, err := generate(view{"config", []field{{"Port", "port", "int"}, {"Host", "host", "string"}}})
	fmt.Print(string(out), err, "\n")

	_, err = generate(view{"config", []field{{"Bad Name", "x", "int"}}})
	fmt.Println(err)
}
```

Sortie :

```
// Code generated by demo; DO NOT EDIT.

package config

// Port rend le champ port.
func (c *Config) Port() int { return c.port }

// Host rend le champ host.
func (c *Config) Host() string { return c.host }
<nil>
code généré invalide : 7:22: expected '(', found Name
```

## Ce que je dois retenir

- `{{.}}`, champs, pipelines `|`, `if`/`range`/`with`/`else`, `{{-  -}}`.
- `FuncMap` avant `Parse` ; `define`/`template`/`block` pour composer.
- Clé de map absente → `<no value>` par défaut ; préférer des structs.
- `Execute` écrit au fil de l'eau : passer par un buffer.
- **`html/template` = échappement contextuel** (HTML, attribut, URL, JS) ; `text/template` = aucun.
- `template.HTML` désactive la protection : seulement pour du contenu de confiance.

---

➡️ [Exercices](exercices.md)
