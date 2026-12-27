# Leçon 5 — Composition et embedding

## Objectifs

1. Utiliser l'**embedding** de structs et comprendre la **promotion** des champs et méthodes.
2. Savoir précisément en quoi ce n'est **pas** de l'héritage, et ce que cela change.
3. Composer des interfaces à partir d'interfaces plus petites.
4. Reconnaître les patrons qui en découlent : décorateur, interface partiellement implémentée.

## Explication

### Le champ anonyme

```go
type Animal struct{ Name string }

func (a Animal) Speak() string { return a.Name + " fait un bruit" }

type Dog struct {
	Animal        // champ ANONYME : embedding
	Breed  string
}
```

Un champ déclaré **sans nom** est *embarqué*. Son type devient implicitement le nom du champ :

```go
d := Dog{Animal: Animal{Name: "Rex"}, Breed: "berger"}

fmt.Println(d.Name)        // "Rex"        — champ PROMU
fmt.Println(d.Animal.Name) // "Rex"        — accès explicite, toujours possible
fmt.Println(d.Speak())     // méthode PROMUE
```

La **promotion** rend les champs et méthodes du type embarqué accessibles directement sur le
type extérieur. Le compilateur réécrit `d.Name` en `d.Animal.Name`.

On peut embarquer :
- une struct : `Animal` ;
- un pointeur vers une struct : `*Animal` — utile quand le composant est optionnel ou partagé ;
- un type non-struct : `type Celsius float64` ;
- une **interface** (voir plus bas).

Depuis **Go 1.27**, le littéral peut nommer directement un champ promu : `Dog{Name: "Rex"}`. Avant,
il fallait passer par le champ embarqué, `Dog{Animal: Animal{Name: "Rex"}}`, forme qu'on rencontre
encore partout. Une condition : le chemin jusqu'au champ promu ne doit pas traverser de pointeur
embarqué.

#### Programme complet

```go
package main

import "fmt"

type Animal struct{ Name string }

func (a Animal) Speak() string    { return a.Name + " fait un bruit" }
func (a *Animal) Rename(n string) { a.Name = n }

type Celsius float64

func (c Celsius) Hot() bool { return c > 30 }

type Dog struct {
	Animal // struct embarquée
	Breed  string
}

type Sensor struct {
	Celsius // type non-struct embarqué
	Room    string
}

type Collar struct {
	*Animal // pointeur embarqué : l'animal est partagé
	Serial  int
}

func main() {
	d := Dog{Animal: Animal{Name: "Rex"}, Breed: "berger"}
	short := Dog{Name: "Rex", Breed: "berger"} // Go 1.27+ : un champ promu est accepté comme clé
	fmt.Println(short == d)
	fmt.Println(d.Name, d.Animal.Name, d.Speak())

	d.Rename("Max") // promue : agit sur d.Animal
	fmt.Println(d.Name, d.Animal.Name)

	s := Sensor{Celsius: 35, Room: "serveurs"}
	fmt.Println(s.Hot(), s.Celsius)

	c := Collar{Animal: &d.Animal, Serial: 7}
	c.Rename("Rex II")
	fmt.Println(d.Name)

	fmt.Printf("%+v\n", d) // le champ s'appelle bien Animal
}
```

Sortie :

```
true
Rex Rex Rex fait un bruit
Max Max
true 35
Rex II
{Animal:{Name:Rex II} Breed:berger}
```

### Ce n'est pas de l'héritage

Trois différences décisives.

**1. Pas de sous-typage.**
```go
var a Animal = d    // ERREUR : cannot use d (Dog) as Animal value
```
Un `Dog` n'**est pas** un `Animal`. Il en *contient* un. Pour les rendre interchangeables, il
faut une **interface** que les deux satisfont (leçon 4).

**2. Pas de dispatch virtuel.**
```go
func (d Dog) Speak() string { return d.Name + " aboie" }

d.Speak()         // "Rex aboie"        — la méthode extérieure MASQUE la promue
d.Animal.Speak()  // "Rex fait un bruit" — toujours accessible par son nom
```
Mais surtout :
```go
func (a Animal) Describe() string { return "je dis : " + a.Speak() }

d.Describe()      // "je dis : Rex fait un bruit"  ← PAS "Rex aboie"
```
Le code d'`Animal` appelle **toujours** la méthode d'`Animal`. Il ne connaît pas `Dog` et ne
peut pas l'appeler. C'est l'inverse exact de l'héritage, où `Describe` appellerait la version
redéfinie.

Cette différence élimine toute une classe de bugs — notamment le classique « le constructeur
de la classe mère appelle une méthode redéfinie qui utilise un champ pas encore initialisé ».
Elle a un prix : le patron *template method* n'existe pas tel quel en Go. On l'obtient en
passant explicitement une fonction ou une interface.

**3. La promotion est résolue à la compilation, par profondeur.**
Le champ ou la méthode de **moindre profondeur** gagne. À profondeur égale entre deux types
embarqués, il y a **ambiguïté** :

```go
type A struct{ Name string }
type B struct{ Name string }
type C struct{ A; B }

c := C{}
c.Name = "x"     // ERREUR : ambiguous selector c.Name
c.A.Name = "x"   // OK — il faut désambiguïser
```

Le compilateur ne choisit pas à notre place. C'est une bonne nouvelle : l'ambiguïté est
détectée, pas silencieusement arbitrée.

#### Programme complet

```go
package main

import "fmt"

type Animal struct{ Name string }

func (a Animal) Speak() string    { return a.Name + " fait un bruit" }
func (a Animal) Describe() string { return "je dis : " + a.Speak() }

type Dog struct{ Animal }

func (d Dog) Speak() string { return d.Name + " aboie" }

// 1. Pour traiter Dog et Animal de la même façon : une interface.
type Speaker interface{ Speak() string }

// 2. Le comportement variable se passe explicitement.
func describe(s Speaker) string { return "je dis : " + s.Speak() }

// 3. Profondeur égale : ambiguïté
type A struct{ ID, Name string }
type B struct{ Name string }
type C struct {
	A
	B
}

func main() {
	d := Dog{Animal{Name: "Rex"}}
	// var a Animal = d // ERREUR : cannot use d (variable of struct type Dog) as Animal value in variable declaration
	fmt.Println(d.Speak())
	fmt.Println(d.Animal.Speak())
	fmt.Println(d.Describe()) // Animal appelle toujours la méthode d'Animal
	fmt.Println(describe(d))  // l'interface, elle, choisit selon le type réel

	for _, s := range []Speaker{d, d.Animal} {
		fmt.Printf("%T : %s\n", s, s.Speak())
	}

	var c C
	// c.Name = "x" // ERREUR : ambiguous selector c.Name
	c.A.Name, c.B.Name = "a", "b"
	c.ID = "1" // un seul ID : aucune ambiguïté
	fmt.Println(c)
}
```

Sortie :

```
Rex aboie
Rex fait un bruit
je dis : Rex fait un bruit
je dis : Rex aboie
main.Dog : Rex aboie
main.Animal : Rex fait un bruit
{{1 a} {b}}
```

### Embedding d'interfaces

Une interface peut en embarquer d'autres :

```go
type Reader interface { Read(p []byte) (n int, err error) }
type Writer interface { Write(p []byte) (n int, err error) }

type ReadWriter interface {
	Reader
	Writer
}
```

C'est exactement ainsi que sont construits `io.ReadWriter`, `io.ReadCloser`,
`io.ReadWriteCloser`. La bibliothèque standard définit une poignée d'interfaces à une méthode
et les **combine** au besoin, plutôt que d'en écrire de grosses. C'est la philosophie
générale de Go appliquée aux contrats.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"os"
	"strings"
)

type Opener interface{ Open() string }
type Closer interface{ Close() string }

type OpenCloser interface {
	Opener
	Closer
	Name() string // une interface composée peut ajouter ses propres méthodes
}

type Door struct{}

func (Door) Open() string  { return "ouverte" }
func (Door) Close() string { return "fermée" }
func (Door) Name() string  { return "porte" }

func cycle(oc OpenCloser) string { return oc.Name() + " " + oc.Open() + " puis " + closeIt(oc) }
func closeIt(c Closer) string    { return c.Close() } // une OpenCloser est aussi un Closer

// Les interfaces composées du paquet io
var (
	_ io.ReadWriteCloser = (*os.File)(nil)
	_ io.ReadSeeker      = (*strings.Reader)(nil)
)

func main() {
	fmt.Println(cycle(Door{}))

	// De plusieurs petites à une grande : io.NopCloser ajoute un Close à un Reader.
	var rc io.ReadCloser = io.NopCloser(strings.NewReader("contenu"))
	data, err := io.ReadAll(rc)
	fmt.Println(string(data), err, rc.Close())
}
```

Sortie :

```
porte ouverte puis fermée
contenu <nil> <nil>
```

### Embarquer une interface dans une struct

Technique moins connue, et très utile :

```go
type LoggingStore struct {
	Store            // INTERFACE embarquée
	logger *log.Logger
}

func (l LoggingStore) Get(id string) ([]byte, error) {
	l.logger.Printf("get %s", id)
	return l.Store.Get(id)   // délégation explicite
}
```

`LoggingStore` satisfait `Store` **entièrement** : `Get` est redéfinie, toutes les autres
méthodes sont promues depuis le champ embarqué. On décore une méthode sans avoir à écrire de
délégation pour les vingt autres.

Deux usages :
- le **décorateur** (journalisation, mesure, cache, réessai) ;
- les **faux de test partiels** : on embarque l'interface sans la remplir, et on n'implémente
  que la méthode utilisée par le test. Les autres existent mais paniquent si on les appelle —
  ce qui est souvent exactement ce qu'on veut, puisque le test ne devrait pas les appeler.

Le piège : si le champ embarqué est `nil` et qu'une méthode **non redéfinie** est appelée,
c'est une panique `nil pointer dereference` — sans indication claire de la cause.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

type Store interface {
	Get(id string) (string, error)
	Put(id, value string) error
	Len() int
}

type Memory map[string]string

func (m Memory) Get(id string) (string, error) {
	if v, ok := m[id]; ok {
		return v, nil
	}
	return "", errors.New("introuvable")
}
func (m Memory) Put(id, value string) error { m[id] = value; return nil }
func (m Memory) Len() int                   { return len(m) }

// CountingStore ne redéfinit que Get ; Put et Len sont promues.
type CountingStore struct {
	Store
	gets int
}

func (c *CountingStore) Get(id string) (string, error) {
	c.gets++
	return c.Store.Get(id) // c.Get(id) se rappellerait sans fin
}

// stubStore : un faux partiel, dont l'interface reste nil exprès.
type stubStore struct{ Store }

func (stubStore) Get(string) (string, error) { return "faux", nil }

func main() {
	c := &CountingStore{Store: Memory{}}
	var s Store = c // les trois méthodes sont là
	_ = s.Put("a", "1")
	_, _ = s.Get("a")
	_, err := s.Get("b")
	fmt.Println(s.Len(), c.gets, err)

	stub := stubStore{}
	fmt.Println(stub.Get("x"))
	defer func() { fmt.Println("panique :", recover()) }() // leçon 7
	stub.Len()                                             // non prévue par le test : on le sait tout de suite
}
```

Sortie :

```
1 2 introuvable
faux <nil>
panique : runtime error: invalid memory address or nil pointer dereference
```

### Composition « à plat » : le choix par défaut

L'embedding n'est pas obligatoire. Un champ **nommé** est souvent plus clair :

```go
type Server struct {
	logger *slog.Logger    // champ nommé : dépendance explicite
	store  Store
	cfg    Config
}
```

Ici, `s.logger.Info(...)` dit d'où vient le comportement. Avec `*slog.Logger` embarqué,
`s.Info(...)` fonctionnerait — mais `Server` exposerait alors publiquement **toute** l'API du
logger, y compris des méthodes qui n'ont rien à faire dans son contrat.

**Règle pratique :** embarquer quand le type extérieur doit réellement **être** utilisable
comme le type intérieur (décorateur, extension d'un contrat). Utiliser un champ nommé dans
tous les autres cas — c'est-à-dire la plupart du temps.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

type Logger struct{ lines []string }

func (l *Logger) Info(msg string) { l.lines = append(l.lines, msg) }
func (l *Logger) Reset()          { l.lines = nil }

// Embarqué : Info ET Reset font désormais partie de l'API de ServerA.
type ServerA struct{ *Logger }

// Nommé : le logger reste un détail interne.
type ServerB struct {
	log  *Logger
	name string
}

func (s *ServerB) Start() { s.log.Info(s.name + " démarre") }

func main() {
	logger := &Logger{}
	a := ServerA{Logger: logger}
	a.Info("vient d'où ?")
	a.Reset() // n'importe qui peut effacer le journal du serveur

	b := &ServerB{log: logger, name: "api"}
	b.Start()
	// b.Reset() // ERREUR : b.Reset undefined (type *ServerB has no field or method Reset)
	fmt.Println(strings.Join(logger.lines, "\n"))
}
```

Sortie :

```
api démarre
```

### Un mot sur `sync.Mutex` embarqué

```go
type Counter struct {
	sync.Mutex        // embarqué : c.Lock() fonctionne
	n int
}
```

Idiome répandu, mais discutable : il **exporte** `Lock()` et `Unlock()` dans l'API publique
de `Counter`. N'importe qui peut alors verrouiller le mutex depuis l'extérieur et provoquer
un interblocage. La forme prudente est un champ nommé non exporté :

```go
type Counter struct {
	mu sync.Mutex
	n  int
}
```

On y reviendra au niveau 6. C'est un bon exemple de la question à se poser à chaque
embedding : **suis-je en train d'élargir mon API publique sans le vouloir ?**

`Lock` et `Unlock` (niveau 6) réservent l'accès à une seule goroutine à la fois. Le programme
n'en crée aucune : il montre seulement ce qui devient visible.

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
	"sync"
)

type Exposed struct {
	sync.Mutex
	n int
}

func (c *Exposed) Inc() { c.Lock(); c.n++; c.Unlock() }

type Safe struct {
	mu sync.Mutex
	n  int
}

func (c *Safe) Inc() { c.mu.Lock(); c.n++; c.mu.Unlock() }

func methods(t reflect.Type) (names []string) {
	for m := range t.Methods() {
		names = append(names, m.Name)
	}
	return names
}

func main() {
	var e Exposed
	var s Safe
	e.Inc()
	s.Inc()
	fmt.Println(e.n, s.n)

	fmt.Println("API d'Exposed :", methods(reflect.TypeFor[*Exposed]()))
	fmt.Println("API de Safe   :", methods(reflect.TypeFor[*Safe]()))

	e.Lock()                                      // un appelant quelconque prend le verrou…
	fmt.Println("Inc bloquerait :", !e.TryLock()) // … et tout appel à Inc attendrait
	e.Unlock()
}
```

Sortie :

```
1 1
API d'Exposed : [Inc Lock TryLock Unlock]
API de Safe   : [Inc]
Inc bloquerait : true
```

## Exemple

```go
package main

import (
	"errors"
	"fmt"
	"strings"
)

// --- Composition d'interfaces ---

type Reader interface{ Read() (string, error) }
type Closer interface{ Close() error }

type ReadCloser interface { // composée, pas écrite d'un bloc
	Reader
	Closer
}

// --- Implémentation concrète ---

type StringSource struct {
	data   []string
	pos    int
	closed bool
}

func (s *StringSource) Read() (string, error) {
	if s.closed {
		return "", errors.New("source fermée")
	}
	if s.pos >= len(s.data) {
		return "", errors.New("fin de source")
	}
	s.pos++
	return s.data[s.pos-1], nil
}

func (s *StringSource) Close() error { s.closed = true; return nil }

// --- Décorateur par embedding d'interface ---

// UpperReader décore un ReadCloser : il redéfinit Read et laisse Close être
// PROMU depuis l'interface embarquée. Aucune délégation à écrire pour Close.
type UpperReader struct {
	ReadCloser
}

func (u UpperReader) Read() (string, error) {
	s, err := u.ReadCloser.Read() // délégation explicite au décoré
	if err != nil {
		return "", err
	}
	return strings.ToUpper(s), nil
}

// --- Embedding de struct ---

type Base struct{ Name string }

func (b Base) Describe() string { return "je m'appelle " + b.Greet() }
func (b Base) Greet() string    { return "Base:" + b.Name }

type Derived struct {
	Base
	Extra string
}

func (d Derived) Greet() string { return "Derived:" + d.Name + "/" + d.Extra }

func main() {
	src := &StringSource{data: []string{"alpha", "beta"}}

	var rc ReadCloser = UpperReader{ReadCloser: src}
	for {
		s, err := rc.Read()
		if err != nil {
			fmt.Println("arrêt :", err)
			break
		}
		fmt.Println(s) // ALPHA, BETA
	}
	_ = rc.Close() // méthode PROMUE depuis l'interface embarquée

	d := Derived{Base: Base{Name: "Rex"}, Extra: "chien"}
	fmt.Println(d.Greet())      // Derived:Rex/chien — la méthode extérieure masque
	fmt.Println(d.Base.Greet()) // Base:Rex          — l'originale reste accessible
	fmt.Println(d.Describe())   // « je m'appelle Base:Rex » ← PAS Derived !
	fmt.Println(d.Name)         // Rex — champ promu

	// var b Base = d            // ← ne compilerait pas : pas de sous-typage
}
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `ReadCloser` composée | Deux interfaces à une méthode, combinées. C'est le modèle de `io.ReadCloser`. |
| `UpperReader{ReadCloser}` | Interface embarquée : `Close()` est promue, on n'écrit que `Read()`. Sur une interface à dix méthodes, l'économie est décisive. |
| `u.ReadCloser.Read()` | Délégation **explicite** au décoré. Écrire `u.Read()` provoquerait une récursion infinie. |
| `d.Describe()` → `Base:Rex` | **Le point capital.** `Describe` appartient à `Base` et appelle `Base.Greet`, pas `Derived.Greet`. Aucun dispatch virtuel. |
| `d.Base.Greet()` | La méthode masquée reste accessible par le nom du champ embarqué. |
| `var b Base = d` commenté | Il n'y a pas de sous-typage : `Dog` n'est pas un `Animal`. |

## Erreurs fréquentes

1. **Prendre l'embedding pour de l'héritage** et attendre du polymorphisme : le code du type embarqué n'appellera jamais la méthode redéfinie.
2. **Oublier la délégation explicite** dans un décorateur → récursion infinie.
3. **Champ embarqué `nil`** (interface ou pointeur) : panique sur toute méthode non redéfinie.
4. **Ambiguïté de promotion** entre deux types embarqués : erreur de compilation, il faut désambiguïser.
5. **Embarquer pour économiser trois caractères** : `s.logger.Info()` est plus clair que `s.Info()`.
6. **Élargir son API publique sans le vouloir** : embarquer un type exporte toutes ses méthodes exportées.
7. **Embarquer `sync.Mutex` publiquement** : `Lock()` devient appelable de l'extérieur.
8. **Embedding en cascade sur trois niveaux** : la promotion devient impossible à suivre.
9. **Croire que la promotion copie** : `d.Name` *est* `d.Animal.Name`, pas une copie.

#### Programme complet

```go
package main

import "fmt"

type Base struct{ ID int }

func (b *Base) SetID(id int)  { b.ID = id }
func (b Base) String() string { return fmt.Sprintf("Base#%d", b.ID) }

type User struct {
	Base
	Name string
}

type Node struct{ *Base }

func main() {
	u := User{Name: "Ada"}
	u.SetID(3) // 9. pas de copie : u.ID EST u.Base.ID
	fmt.Println(u.ID == u.Base.ID, u.ID)

	// 6. String est promue : User s'affiche… comme une Base, et le nom disparaît.
	fmt.Println(u)

	// 3. Pointeur embarqué nil
	defer func() { fmt.Println("panique :", recover()) }() // leçon 7
	var n Node
	fmt.Println(n.ID)
}
```

Sortie :

```
true 3
Base#3
panique : runtime error: invalid memory address or nil pointer dereference
```

## Bonnes pratiques Go

- **Champ nommé par défaut**, embedding seulement quand le type extérieur doit se comporter
  comme le type intérieur.
- Composer de **petites interfaces** plutôt qu'en écrire de grosses.
- Dans un décorateur, toujours déléguer via le nom du champ embarqué.
- Documenter ce qu'un embedding ajoute à l'API publique du type.
- Ne pas dépasser un niveau d'embedding, sauf raison forte.
- Pour un comportement configurable, préférer une **fonction** ou une **interface** en champ
  plutôt qu'une hiérarchie de types embarqués.
- `sync.Mutex` en champ **non exporté et nommé**.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"os"
	"strings"
)

// CountingWriter compte les octets écrits. Champ nommé : seul Write est exposé.
type CountingWriter struct {
	w io.Writer
	n int
}

func (c *CountingWriter) Write(p []byte) (int, error) {
	n, err := c.w.Write(p)
	c.n += n
	return n, err
}

// Report reçoit son comportement variable en champ, sans hiérarchie de types.
type Report struct {
	Title  string
	Format func(string) string // nil : aucune mise en forme
}

func (r Report) Render(w io.Writer) error {
	title := r.Title
	if r.Format != nil {
		title = r.Format(title)
	}
	_, err := fmt.Fprintln(w, title)
	return err
}

func main() {
	cw := &CountingWriter{w: os.Stdout}
	for _, r := range []Report{{Title: "ventes"}, {Title: "stocks", Format: strings.ToUpper}} {
		if err := r.Render(cw); err != nil {
			fmt.Println(err)
			return
		}
	}
	fmt.Println(cw.n, "octets")
}
```

Sortie :

```
ventes
STOCKS
14 octets
```

## Ce que je dois retenir

- Un champ **anonyme** est embarqué ; ses champs et méthodes sont **promus**.
- Ce n'est **pas de l'héritage** : ni sous-typage, ni dispatch virtuel.
- Le code du type embarqué appelle **toujours** ses propres méthodes.
- La promotion se résout par **profondeur** ; l'ambiguïté est une erreur de compilation.
- Les interfaces se **composent** ; c'est ainsi qu'est bâti `io`.
- Embarquer une **interface** dans une struct donne le décorateur et le faux partiel.
- Embarquer **élargit l'API publique** : le faire délibérément, jamais par confort.

➡️ [Exercices](exercices.md)
