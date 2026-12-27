# Leçon 4 — Interfaces

> La leçon la plus « culturelle » de la formation : c'est ici que le style Go se distingue
> vraiment de Java, C# ou Python. Elle s'appuie directement sur l'**ensemble de méthodes**
> vu à la leçon 3 — si cette notion est floue, y revenir d'abord.

## Objectifs

1. Comprendre la **satisfaction implicite** et pourquoi elle change la conception.
2. Concevoir de **petites** interfaces, définies côté consommateur.
3. Maîtriser l'assertion de type et le `switch` de type.
4. Comprendre le piège de l'**interface nil contenant un pointeur nil**.

## Explication

### Une interface est un ensemble de méthodes

```go
type Shape interface {
	Area() float64
	Perimeter() float64
}

type Circle struct{ R float64 }

func (c Circle) Area() float64      { return math.Pi * c.R * c.R }
func (c Circle) Perimeter() float64 { return 2 * math.Pi * c.R }
```

`Circle` satisfait `Shape`. **Nulle part il n'est écrit qu'elle l'implémente.** Il n'y a pas
d'`implements`, pas d'annotation, pas d'héritage. Il suffit que les méthodes existent.

Cette **satisfaction implicite** (*structural typing*) a une conséquence de conception
majeure : on peut créer une interface **après coup** pour un type qu'on ne contrôle pas.
Écrire une interface qui décrit ce dont *on* a besoin, et les types existants la satisfont
sans être modifiés. Impossible en Java sans adaptateur.

Pour vérifier à la compilation qu'un type satisfait bien une interface, l'idiome est :

```go
var _ Shape = Circle{}         // erreur de compilation si Circle ne satisfait pas Shape
var _ Shape = (*Circle)(nil)   // idem pour *Circle — à utiliser si les récepteurs sont des pointeurs
```

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
	"strings"
	"time"
)

type Shape interface {
	Area() float64
	Perimeter() float64
}

type Circle struct{ R float64 }

func (c Circle) Area() float64      { return math.Pi * c.R * c.R }
func (c Circle) Perimeter() float64 { return 2 * math.Pi * c.R }

type Square struct{ Side float64 }

func (s Square) Area() float64      { return s.Side * s.Side }
func (s Square) Perimeter() float64 { return 4 * s.Side }

type Line struct{ L float64 }

func (l Line) Area() float64 { return 0 } // Perimeter manque

var (
	_ Shape = Circle{} // contrôle à la compilation
	_ Shape = Square{}
	// _ Shape = Line{} // ERREUR : cannot use Line{} (value of struct type Line) as Shape value in variable declaration: Line does not implement Shape (missing method Perimeter)
)

func describe(s Shape) string {
	return fmt.Sprintf("aire %.2f, périmètre %.2f", s.Area(), s.Perimeter())
}

// stringer est écrite APRÈS COUP : time.Duration et *strings.Builder la satisfont déjà.
type stringer interface{ String() string }

func main() {
	for _, s := range []Shape{Circle{R: 1}, Square{Side: 2}} {
		fmt.Println(describe(s))
	}

	var b strings.Builder
	b.WriteString("texte")
	for _, s := range []stringer{90 * time.Second, &b} {
		fmt.Println(s.String())
	}
}
```

Sortie :

```
aire 3.14, périmètre 6.28
aire 4.00, périmètre 8.00
1m30s
texte
```

### Ce qu'une interface contient réellement

Une valeur d'interface est un **couple (type dynamique, valeur)** :

```go
var s Shape        // (nil, nil) → s == nil
s = Circle{R: 2}   // (Circle, {2})
```

Ce détail explique le piège le plus célèbre de Go, plus bas.

#### Programme complet

```go
package main

import "fmt"

type Shape interface{ Area() float64 }

type Square struct{ Side float64 }

func (s Square) Area() float64 { return s.Side * s.Side }

type Rect struct{ W, H float64 }

func (r *Rect) Area() float64 { return r.W * r.H }

func show(s Shape) { fmt.Printf("(%T, %v) nil=%t\n", s, s, s == nil) }

func main() {
	var s Shape
	show(s)

	sq := Square{Side: 2}
	s = sq
	sq.Side = 100 // l'interface contient une COPIE
	show(s)
	fmt.Println(s.Area())

	r := &Rect{1, 2}
	s = r
	r.W = 50 // l'interface contient une copie du POINTEUR : la struct est partagée
	fmt.Println(s.Area())

	// Deux interfaces sont égales si le type ET la valeur le sont.
	var a, b any = 1, 1
	var c any = 1.0
	fmt.Println(a == b, a == c)

	// Appeler une méthode sur une interface nil panique : aucun type, donc aucune méthode.
	defer func() { fmt.Println("panique :", recover()) }() // leçon 7
	s = nil
	s.Area()
}
```

Sortie :

```
(<nil>, <nil>) nil=true
(main.Square, {2}) nil=false
4
100
true false
panique : runtime error: invalid memory address or nil pointer dereference
```

### Petites interfaces : la culture Go

La bibliothèque standard donne le ton :

```go
type Reader interface { Read(p []byte) (n int, err error) }
type Writer interface { Write(p []byte) (n int, err error) }
type Stringer interface { String() string }
type error interface { Error() string }
```

**Une méthode.** Un proverbe Go, de Rob Pike : *« The bigger the interface, the weaker the
abstraction »* — plus une interface est grosse, plus l'abstraction est faible.

`io.Reader` est probablement l'abstraction la plus rentable jamais écrite : un fichier, une
connexion réseau, un buffer mémoire, un décompresseur, une chaîne (via `strings.NewReader`) —
tous des `io.Reader`, et toute fonction qui en accepte un fonctionne avec les cinq. C'est ce
que visera le projet 1 en acceptant un `io.Reader` plutôt qu'un nom de fichier.

#### Programme complet

```go
package main

import (
	"bytes"
	"fmt"
	"io"
	"os"
	"strings"
)

// CountVowels n'exige que la capacité de lire.
func CountVowels(r io.Reader) (int, error) {
	data, err := io.ReadAll(r)
	if err != nil {
		return 0, err
	}
	n := 0
	for _, b := range data {
		if strings.IndexByte("aeiouy", b) >= 0 {
			n++
		}
	}
	return n, nil
}

// upperWriter : une seule méthode suffit pour devenir un io.Writer.
type upperWriter struct{ next io.Writer }

func (u upperWriter) Write(p []byte) (int, error) {
	if _, err := u.next.Write(bytes.ToUpper(p)); err != nil {
		return 0, err
	}
	return len(p), nil // contrat de Writer : le nombre d'octets de p traités
}

func main() {
	fmt.Println(CountVowels(strings.NewReader("bonjour")))
	fmt.Println(CountVowels(bytes.NewBufferString("salut")))

	if err := os.WriteFile("t.txt", []byte("fichier"), 0o644); err != nil {
		fmt.Println(err)
		return
	}
	defer os.Remove("t.txt") // leçon 7
	f, err := os.Open("t.txt")
	if err != nil {
		fmt.Println(err)
		return
	}
	defer f.Close()
	fmt.Println(CountVowels(f))

	// Notre type fonctionne avec toute la bibliothèque standard.
	fmt.Fprintf(upperWriter{os.Stdout}, "%s, %d\n", "une seule méthode", 1)
}
```

Sortie :

```
3 <nil>
2 <nil>
3 <nil>
UNE SEULE MÉTHODE, 1
```

### Définir l'interface **côté consommateur**

Règle fondamentale, et contre-intuitive pour qui vient de Java :

```go
// MAUVAIS : le paquet qui fournit l'implémentation définit l'interface
package storage
type Store interface { Get(id string) (*User, error); Put(u *User) error; Delete(...) ... }
type PostgresStore struct{}

// BON : le paquet qui CONSOMME définit ce dont il a besoin
package service
type userGetter interface {          // non exportée, minuscule, une méthode
	Get(id string) (*User, error)
}
func NewService(g userGetter) *Service { … }
```

Pourquoi c'est mieux :

- L'interface décrit **le besoin réel**, pas la totalité de l'implémentation.
- Le consommateur peut la remplacer par un faux en test, trivialement.
- Le fournisseur ne dépend de rien ; il expose une struct concrète.
- Ajouter une méthode au fournisseur ne casse aucun consommateur.

Corollaire idiomatique : **« Accept interfaces, return structs »** — accepter des
interfaces en paramètre, retourner des types concrets. Retourner une interface prive
l'appelant des méthodes supplémentaires et rend le code plus difficile à faire évoluer.

Et surtout : **ne pas créer d'interface tant qu'il n'y a qu'une seule implémentation et
aucun besoin de test**. L'interface prématurée est la sur-ingénierie la plus fréquente en Go.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

// --- Fournisseur (dans un vrai projet : package storage). Un type concret, aucune interface.

type MemoryStore struct{ names map[string]string }

func NewMemoryStore() *MemoryStore { return &MemoryStore{names: map[string]string{}} }

func (m *MemoryStore) Get(id string) (string, error) {
	n, ok := m.names[id]
	if !ok {
		return "", fmt.Errorf("identifiant %q inconnu", id)
	}
	return n, nil
}
func (m *MemoryStore) Put(id, name string) { m.names[id] = name }
func (m *MemoryStore) Len() int            { return len(m.names) }

// --- Consommateur (package service). Il déclare le strict nécessaire : une méthode.

type nameGetter interface {
	Get(id string) (string, error)
}

type Greeter struct{ names nameGetter }

func NewGreeter(g nameGetter) *Greeter { return &Greeter{names: g} } // accepte une interface, retourne une struct

func (g *Greeter) Greet(id string) string {
	name, err := g.names.Get(id)
	if err != nil {
		return "bonjour, inconnu"
	}
	return "bonjour, " + name
}

// --- Un faux, pour vérifier Greeter sans stockage : trois lignes.

type brokenGetter struct{}

func (brokenGetter) Get(string) (string, error) { return "", errors.New("panne") }

func main() {
	store := NewMemoryStore()
	store.Put("1", "Alice")
	fmt.Println(store.Len()) // le type concret garde toutes ses méthodes

	fmt.Println(NewGreeter(store).Greet("1"))
	fmt.Println(NewGreeter(brokenGetter{}).Greet("1"))
}
```

Sortie :

```
1
bonjour, Alice
bonjour, inconnu
```

### `any` et l'assertion de type

`any` est un alias de `interface{}` (depuis Go 1.18) : l'interface vide, que **tout** type
satisfait.

```go
var x any = "bonjour"

s := x.(string)          // assertion : panique si x n'est pas un string
s, ok := x.(string)      // forme sûre : ok vaut false au lieu de paniquer
```

Toujours préférer la forme à deux résultats, sauf quand un échec serait un vrai bug.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"os"
	"strings"
)

func main() {
	var x any = "bonjour"
	s := x.(string)
	fmt.Println(strings.ToUpper(s))
	// fmt.Println(x + " toi") // ERREUR : invalid operation: x + " toi" (mismatched types any and string)

	n, ok := x.(int)
	fmt.Println(n, ok) // zéro-valeur et false

	// L'assertion vise le type exact, pas un type voisin.
	x = 3
	_, isInt64 := x.(int64)
	fmt.Println(isInt64)

	// Vers une INTERFACE : la valeur a-t-elle aussi cette capacité ?
	var w io.Writer = os.Stdout
	_, canClose := w.(io.Closer)
	fmt.Println(canClose)
	w = new(strings.Builder)
	_, canClose = w.(io.Closer)
	fmt.Println(canClose)

	defer func() { fmt.Println("panique :", recover()) }() // leçon 7
	fmt.Println(x.(string))
}
```

Sortie :

```
BONJOUR
0 false
false
true
false
panique : interface conversion: interface {} is int, not string
```

### Le `switch` de type

```go
func describe(v any) string {
	switch val := v.(type) {
	case nil:
		return "nil"
	case int:
		return fmt.Sprintf("entier %d", val)      // val est un int ici
	case string:
		return fmt.Sprintf("chaîne %q", val)      // val est un string ici
	case []int:
		return fmt.Sprintf("slice de %d entiers", len(val))
	case error:
		return "erreur : " + val.Error()          // les interfaces sont acceptées
	default:
		return fmt.Sprintf("type inconnu %T", val)
	}
}
```

`val` prend le type du cas correspondant — c'est la seule construction du langage où une
variable change de type selon la branche. Attention : dans un `case` à plusieurs types,
`val` garde le type de l'interface d'origine.

**Un `switch` de type sur un type qu'on contrôle est presque toujours un signe qu'il fallait
une méthode.** Il est légitime pour du décodage (JSON, `any`), pour les erreurs, pour du
code générique — pas pour simuler du polymorphisme.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

func describe(v any) string {
	switch val := v.(type) {
	case nil:
		return "nil"
	case int:
		return fmt.Sprintf("entier, double = %d", val*2) // val est un int
	case string:
		return fmt.Sprintf("chaîne de %d octets", len(val)) // val est un string
	case int8, int16:
		return fmt.Sprintf("petit entier %v (val reste un any)", val) // val*2 ne compilerait pas
	case []int:
		return fmt.Sprintf("%d entiers", len(val))
	case error:
		return "erreur : " + val.Error()
	case fmt.Stringer:
		return "sait se décrire : " + val.String()
	default:
		return fmt.Sprintf("type inconnu %T", val)
	}
}

type Level int

func (l Level) String() string { return fmt.Sprintf("niveau %d", int(l)) }

func main() {
	values := []any{nil, 21, "été", int8(3), []int{1, 2}, errors.New("panne"), Level(4), 2.5}
	for _, v := range values {
		fmt.Println(describe(v))
	}
}
```

Sortie :

```
nil
entier, double = 42
chaîne de 5 octets
petit entier 3 (val reste un any)
2 entiers
erreur : panne
sait se décrire : niveau 4
type inconnu float64
```

### Le piège : interface nil ≠ pointeur nil

```go
type MyErr struct{}
func (e *MyErr) Error() string { return "boom" }

func mayFail() error {
	var e *MyErr = nil    // pointeur nil
	return e              // ← converti en interface : (type=*MyErr, valeur=nil)
}

if err := mayFail(); err != nil {
	fmt.Println("erreur détectée !")   // ← S'AFFICHE ! Pourtant e était nil…
}
```

Pourquoi : l'interface contient le couple (`*MyErr`, `nil`). Le **type** n'est pas nil, donc
l'interface n'est pas nil. Une interface ne vaut `nil` que si son type **et** sa valeur le sont.

La parade est simple et absolue : **ne jamais déclarer une variable de type pointeur concret
pour la retourner en `error`**. Retourner `nil` littéralement :

```go
func mayFail() error {
	if ok {
		return nil        // ← le vrai nil
	}
	return &MyErr{}
}
```

Ce bug a mordu absolument tout le monde, y compris dans du code de production largement
diffusé. Le connaître est un marqueur de niveau.

#### Programme complet

```go
package main

import "fmt"

type MyErr struct{ Code int }

func (e *MyErr) Error() string { return fmt.Sprintf("code %d", e.Code) }

func check(code int) *MyErr { // le type de retour concret prépare le piège
	if code == 0 {
		return nil
	}
	return &MyErr{Code: code}
}

func broken(code int) error {
	return check(code) // *MyErr nil converti en error : jamais nil
}

func fixed(code int) error {
	if e := check(code); e != nil { // on compare le POINTEUR, avant la conversion
		return e
	}
	return nil // le vrai nil
}

func main() {
	fmt.Println(check(0) == nil, broken(0) == nil, fixed(0) == nil)
	fmt.Printf("%T\n", broken(0)) // le type est là : d'où le « non nil »
	fmt.Println(broken(7), fixed(7))
}
```

Sortie :

```
true false true
*main.MyErr
code 7 code 7
```

### Ce qui vient ensuite : la composition

Une interface peut en **embarquer** d'autres, et une struct peut embarquer un type pour en
promouvoir les méthodes. Ces deux mécanismes forment la réponse de Go à l'héritage, et font
l'objet de la [leçon 5](../lecon-05-composition/cours.md).

Ce qu'il faut retenir dès maintenant : Go n'a **ni classes, ni héritage, ni polymorphisme
d'implémentation**. Il a les interfaces pour le polymorphisme — sans aucun lien de parenté
entre les types — l'embedding pour réutiliser du code, et les fonctions de première classe
pour le comportement paramétrable (niveau 1, leçon 11). Ces trois outils couvrent l'essentiel
de ce que fait l'héritage, sans hiérarchies fragiles.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

type Speaker interface{ Speak() string }

// Polymorphisme : deux types sans aucun lien de parenté
type Dog struct{}
type Robot struct{ ID int }

func (Dog) Speak() string     { return "ouaf" }
func (r Robot) Speak() string { return fmt.Sprintf("unité %d", r.ID) }

// Réutilisation : Puppy embarque Dog et récupère Speak (leçon 5)
type Puppy struct {
	Dog
	Name string
}

// Comportement paramétrable : une fonction suffit, sans créer de type
func say(s Speaker, style func(string) string) string { return style(s.Speak()) }

func main() {
	for _, s := range []Speaker{Dog{}, Robot{ID: 7}, Puppy{Name: "Rex"}} {
		fmt.Println(say(s, strings.ToUpper))
	}
}
```

Sortie :

```
OUAF
UNITÉ 7
OUAF
```

## Exemple

```go
package main

import (
	"errors"
	"fmt"
	"os"
	"sort"
	"strings"
)

// Notifier décrit ce dont le service a besoin : UNE méthode.
// Définie côté consommateur, non exportée si elle reste interne.
type Notifier interface {
	Notify(user, message string) error
}

// EmailNotifier et LogNotifier ne déclarent nulle part qu'elles implémentent Notifier.
type EmailNotifier struct{ From string }

func (e EmailNotifier) Notify(user, msg string) error {
	if !strings.Contains(user, "@") {
		return fmt.Errorf("adresse invalide : %q", user)
	}
	fmt.Printf("[mail de %s à %s] %s\n", e.From, user, msg)
	return nil
}

type LogNotifier struct{ Out *os.File }

func (l LogNotifier) Notify(user, msg string) error {
	_, err := fmt.Fprintf(l.Out, "[log] %s : %s\n", user, msg)
	return err
}

// Vérification à la compilation : l'idiome standard.
var (
	_ Notifier = EmailNotifier{}
	_ Notifier = LogNotifier{}
)

// Broadcast accepte une INTERFACE (petite) et retourne une erreur agrégée.
func Broadcast(n Notifier, users []string, msg string) error {
	var errs []error
	for _, u := range users {
		if err := n.Notify(u, msg); err != nil {
			errs = append(errs, fmt.Errorf("%s : %w", u, err))
		}
	}
	return errors.Join(errs...) // nil si errs est vide
}

// sortByLen montre une autre forme de polymorphisme : la fonction en paramètre.
func sortByLen(items []string) {
	sort.Slice(items, func(i, j int) bool { return len(items[i]) < len(items[j]) })
}

func main() {
	users := []string{"alice@x.fr", "bob-sans-arobase", "carol@y.fr"}

	notifiers := []Notifier{
		EmailNotifier{From: "no-reply@app.fr"},
		LogNotifier{Out: os.Stdout},
	}

	for _, n := range notifiers {
		fmt.Printf("--- %T ---\n", n)
		if err := Broadcast(n, users, "maintenance à 22h"); err != nil {
			fmt.Fprintf(os.Stderr, "échecs :\n%v\n", err)
		}
	}

	// Le piège de l'interface nil, démontré :
	var ln *LogNotifier
	var iface Notifier = ln
	fmt.Println("\nln == nil :", ln == nil)     // true
	fmt.Println("iface == nil :", iface == nil) // FALSE — le type n'est pas nil
	fmt.Printf("iface = (%T, %v)\n", iface, iface)
}
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `type Notifier interface { Notify(…) error }` | Une seule méthode. Ajouter `Close()` ou `Configure()` la rendrait moins réutilisable. |
| Aucun `implements` | La satisfaction est implicite. Les deux types ne connaissent même pas l'existence de `Notifier`. |
| `var _ Notifier = EmailNotifier{}` | Vérification à la compilation, à coût nul à l'exécution. Idiome standard. |
| `Broadcast(n Notifier, …)` | Accepte une interface, ce qui la rend testable avec un faux en trois lignes. |
| `errors.Join(errs...)` | Go 1.20+ : agrège des erreurs, retourne `nil` si le slice est vide. Réponse à une question posée au niveau 1, leçon 10. |
| `%T` | Affiche le **type dynamique** — l'outil de diagnostic n°1 avec les interfaces. |
| La démonstration finale | `ln == nil` est vrai, `iface == nil` est faux. À exécuter soi-même pour que ça marque. |

## Erreurs fréquentes

1. **Créer une interface pour une seule implémentation, sans besoin de test.** Sur-ingénierie.
2. **Interfaces trop grosses** : cinq méthodes, personne ne peut en faire un faux simple.
3. **Définir l'interface côté fournisseur** au lieu du consommateur.
4. **Retourner une interface** au lieu d'un type concret (`return interfaces, accept structs` est l'inverse de la règle).
5. **Le piège nil** : retourner un pointeur concret nil comme `error`.
6. **Assertion sans le `, ok`** là où l'échec est possible → panique.
7. **`switch` de type sur des types qu'on contrôle** : il fallait une méthode.
8. **`any` partout** : on perd tout le bénéfice du typage statique. Depuis Go 1.18, les
   génériques (niveau 3) remplacent la plupart des usages d'`any`.
9. **Mélanger récepteurs valeur et pointeur** : seul `*T` satisfait alors l'interface, et le
   message d'erreur (« method has pointer receiver ») déroute. C'est la raison profonde de
   la règle de cohérence de la leçon 3.

#### Programme complet

```go
package main

import "fmt"

// 7. Un switch sur ses propres types : à modifier à chaque nouveau type.
type Cat struct{}
type Cow struct{}

func soundSwitch(a any) string {
	switch a.(type) {
	case Cat:
		return "miaou"
	case Cow:
		return "meuh"
	}
	return "?" // un oubli ne se voit qu'à l'exécution
}

// Avec une méthode, un oubli ne compile pas.
type Animal interface{ Sound() string }

func (Cat) Sound() string { return "miaou" }
func (Cow) Sound() string { return "meuh" }

// 9. Récepteur pointeur : seul *Duck satisfait Animal.
type Duck struct{ quacks int }

func (d *Duck) Sound() string { d.quacks++; return fmt.Sprint("coin ×", d.quacks) }

func main() {
	fmt.Println(soundSwitch(Cat{}), soundSwitch(&Cow{})) // *Cow n'est pas Cow

	// animals := []Animal{Duck{}} // ERREUR : Duck does not implement Animal (method Sound has pointer receiver)
	animals := []Animal{Cat{}, &Cow{}, &Duck{}} // *Cow a aussi les méthodes de Cow
	for _, a := range animals {
		fmt.Println(a.Sound())
	}
	fmt.Println(animals[2].Sound()) // même canard : l'état est partagé
}
```

Sortie :

```
miaou ?
miaou
meuh
coin ×1
coin ×2
```

## Bonnes pratiques Go

- **Petites interfaces**, une à trois méthodes.
- Les définir **là où on les consomme**, non exportées quand elles restent internes.
- *Accept interfaces, return structs.*
- Ne pas abstraire avant d'avoir **deux** implémentations réelles ou un besoin de test avéré.
- Nommer les interfaces à une méthode par l'agent : `Reader`, `Writer`, `Notifier`, `Formatter`.
- `var _ Iface = (*T)(nil)` pour verrouiller le contrat à la compilation.
- Ne jamais retourner un pointeur concret dans une variable de type `error`.
- Réutiliser les interfaces de la stdlib (`io.Reader`, `io.Writer`, `fmt.Stringer`, `error`)
  plutôt que d'en inventer d'équivalentes.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"os"
	"strings"
)

// Formatter met en forme une ligne. Une méthode, un nom d'agent.
type Formatter interface {
	Format(line string) string
}

// Report écrit dans n'importe quel io.Writer, avec n'importe quel Formatter.
type Report struct {
	out io.Writer
	f   Formatter
}

// NewReport accepte des interfaces et retourne un type concret.
func NewReport(out io.Writer, f Formatter) *Report { return &Report{out: out, f: f} }

func (r *Report) Print(lines ...string) error {
	for _, l := range lines {
		if _, err := fmt.Fprintln(r.out, r.f.Format(l)); err != nil {
			return fmt.Errorf("écriture du rapport : %w", err)
		}
	}
	return nil
}

type Bullet struct{ Mark string }

func (b Bullet) Format(l string) string { return b.Mark + " " + l }

type Padded struct{ Width int }

func (p *Padded) Format(l string) string { return fmt.Sprintf("|%-*s|", p.Width, l) }

var (
	_ Formatter = Bullet{}
	_ Formatter = (*Padded)(nil) // récepteur pointeur : on vérifie *Padded
)

func main() {
	if err := NewReport(os.Stdout, Bullet{"-"}).Print("un", "deux"); err != nil {
		fmt.Println(err)
	}
	var mem strings.Builder // la même Report, vérifiable en mémoire
	_ = NewReport(&mem, &Padded{Width: 6}).Print("un")
	fmt.Printf("%q\n", mem.String())
}
```

Sortie :

```
- un
- deux
"|un    |\n"
```

## Ce que je dois retenir

- La satisfaction d'interface est **implicite** : aucune déclaration nécessaire.
- Une interface est un couple **(type dynamique, valeur)** — d'où le piège du nil.
- **Une interface n'est `nil` que si type ET valeur sont nil.**
- *The bigger the interface, the weaker the abstraction.*
- Définir les interfaces **côté consommateur** ; accepter des interfaces, retourner des structs.
- `v, ok := x.(T)` plutôt que `x.(T)`.
- Le polymorphisme passe **uniquement** par les interfaces ; la réutilisation de code passe par la composition (leçon 5).
- Ne pas abstraire prématurément.

---

🧵 **Fil rouge :** cette leçon ajoute une ligne au tableau *[Copié ou partagé ?](../../ressources/copie-ou-partage.md)* — c'est le moment de le relire.

➡️ [Exercices](exercices.md)
