# Leçon 3 — Méthodes

## Objectifs

1. Déclarer des méthodes et comprendre ce qu'est un **récepteur**.
2. Choisir entre **récepteur valeur** et **récepteur pointeur** — la décision la plus
   structurante de ce niveau.
3. Comprendre l'**ensemble de méthodes** d'un type, notion qui expliquera tout au chapitre
   des interfaces.
4. Implémenter `String()` et écrire des constructeurs idiomatiques.

## Explication

### Une méthode est une fonction avec un récepteur

```go
type User struct {
	Name, Email string
}

func (u User) FullName() string {          // récepteur VALEUR
	return u.Name + " <" + u.Email + ">"
}

func (u *User) SetName(name string) {      // récepteur POINTEUR
	u.Name = name
}
```

Le récepteur s'écrit entre `func` et le nom. Techniquement, `u.FullName()` est équivalent à
`User.FullName(u)` — c'est bien une fonction dont le premier paramètre a une place
particulière.

Deux règles à connaître d'emblée :

- **On ne peut définir des méthodes que sur un type déclaré dans le même package.**
  Impossible d'ajouter une méthode à `string`, à `int` ou à `time.Time`. Mais on peut
  déclarer `type MyString string` et lui en donner autant qu'on veut. Cette restriction
  évite les conflits du *monkey patching* d'autres langages : le comportement d'un type ne
  peut jamais être modifié à distance.
- **Presque tout type défini peut avoir des méthodes**, pas seulement une
  struct : `type Celsius float64`, `type IDs []int`, `type Handler func(int)`,
  `type Counters map[string]int`. Seules exceptions : un type défini à partir d'un pointeur
  ou d'une interface.

Le nom du récepteur est court par convention — une ou deux lettres, cohérentes sur tout le
type (`u` pour `User`, jamais `this` ni `self`).

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

type User struct{ Name, Email string }

func (u User) FullName() string     { return u.Name + " <" + u.Email + ">" }
func (u *User) SetName(name string) { u.Name = name }

// Des méthodes sur des types qui ne sont pas des structs
type Celsius float64

func (c Celsius) Fahrenheit() float64 { return float64(c)*9/5 + 32 }

type IDs []int

func (ids IDs) Max() int {
	best := 0
	for _, id := range ids {
		best = max(best, id)
	}
	return best
}

type Loud string

func (l Loud) Shout() string { return strings.ToUpper(string(l)) + " !" }

// func (s string) Shout() string { return s } // ERREUR : cannot define new methods on non-local type string

func main() {
	u := User{Name: "Alice", Email: "a@x.fr"}
	u.SetName("Alicia")
	fmt.Println(u.FullName())
	fmt.Println(User.FullName(u)) // la même méthode, vue comme une fonction

	fmt.Println(Celsius(100).Fahrenheit())
	fmt.Println(IDs{3, 9, 4}.Max())
	fmt.Println(Loud("go").Shout()) // conversion, puis appel

	// Une méthode liée à une valeur est elle-même une valeur de type fonction.
	name := u.FullName
	u.SetName("Bob")
	fmt.Println(name()) // u a été COPIÉ au moment de la liaison
}
```

Sortie :

```
Alicia <a@x.fr>
Alicia <a@x.fr>
212
9
GO !
Alicia <a@x.fr>
```

### Valeur ou pointeur ? La décision centrale

```go
func (u User) Rename(n string)  { u.Name = n }   // modifie une COPIE : sans effet
func (u *User) Rename(n string) { u.Name = n }   // modifie l'original
```

Le premier compile parfaitement et ne fait rien. C'est le **bug silencieux le plus fréquent**
de ce niveau : aucun avertissement, aucune erreur, juste un comportement absent.

**Récepteur pointeur si :**
1. la méthode **modifie** le récepteur ;
2. la struct est **volumineuse** et la copier coûterait (à mesurer, pas à supposer) ;
3. le type contient un `sync.Mutex` ou un autre élément qu'on ne doit pas copier ;
4. **la cohérence l'exige** — voir juste en dessous.

**Récepteur valeur si :**
1. le type est petit et immuable par nature (`time.Time`, `Point`, `Celsius`) ;
2. la méthode ne modifie rien.

**La règle de cohérence est la plus importante :** si **une seule** méthode d'un type a un
récepteur pointeur, **toutes** devraient en avoir un. Mélanger les deux crée des surprises
avec les interfaces et déroute le lecteur. En cas de doute : **récepteur pointeur partout**.
C'est le conseil du wiki officiel Go.

#### Programme complet

```go
package main

import "fmt"

type User struct{ Name string }

func (u User) RenameCopy(n string) { u.Name = n } // sans effet
func (u *User) Rename(n string)    { u.Name = n }

// Petit et immuable : récepteur valeur, et une nouvelle valeur comme résultat.
type Point struct{ X, Y int }

func (p Point) Moved(dx, dy int) Point { return Point{p.X + dx, p.Y + dy} }

// Modifiable : récepteur pointeur partout, même pour Total qui ne fait que lire.
type Cart struct{ prices []int }

func (c *Cart) Add(price int) { c.prices = append(c.prices, price) }
func (c *Cart) Total() int {
	sum := 0
	for _, p := range c.prices {
		sum += p
	}
	return sum
}

func main() {
	u := User{Name: "Alice"}
	u.RenameCopy("Bob")
	fmt.Println(u.Name)
	u.Rename("Bob")
	fmt.Println(u.Name)

	p := Point{1, 2}
	q := p.Moved(10, 0).Moved(0, 10) // les appels s'enchaînent
	fmt.Println(p, q)

	var c Cart // la zéro-valeur suffit
	c.Add(10)
	c.Add(5)
	fmt.Println(c.Total())
}
```

Sortie :

```
Alice
Bob
{1 2} {11 12}
15
```

### L'ensemble de méthodes (*method set*)

C'est la notion qui rend tout le reste compréhensible :

| Type | Ensemble de méthodes |
|---|---|
| `T` | les méthodes à récepteur **valeur** |
| `*T` | les méthodes à récepteur **valeur** *et* **pointeur** |

Autrement dit, `*T` sait tout faire, `T` non. C'est asymétrique, et c'est la raison
technique de la règle de cohérence. Les conséquences apparaîtront pleinement à la leçon 4
(interfaces) : un `T` ne satisfera pas une interface dont une méthode a un récepteur
pointeur, avec ce message déroutant :

```
User does not implement Namer (method SetName has pointer receiver)
```

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
)

type User struct{ name string }

func (u User) Name() string      { return u.name }
func (u *User) SetName(n string) { u.name = n }

// Namer est une interface (leçon 4) : elle exige SetName.
type Namer interface{ SetName(string) }

func main() {
	// La réflexion (niveau 9) permet de lire les deux ensembles.
	for m := range reflect.TypeFor[User]().Methods() {
		fmt.Println(" User :", m.Name)
	}
	for m := range reflect.TypeFor[*User]().Methods() {
		fmt.Println("*User :", m.Name)
	}

	u := User{}
	// var n Namer = u // ERREUR : cannot use u (variable of struct type User) as Namer value in variable declaration: User does not implement Namer (method SetName has pointer receiver)
	var n Namer = &u
	n.SetName("Alice")
	fmt.Println(u.Name())
}
```

Sortie :

```
 User : Name
*User : Name
*User : SetName
Alice
```

### L'appel automatique — et sa limite

Go convertit automatiquement entre valeur et pointeur lors d'un appel de méthode :

```go
u := User{}
u.SetName("x")              // Go réécrit (&u).SetName("x")

p := &User{}
fmt.Println(p.FullName())   // Go réécrit (*p).FullName()
```

Cela ne fonctionne que si la valeur est **adressable**. D'où l'échec classique :

```go
users := map[string]User{"a": {}}
users["a"].SetName("x")     // ERREUR : les entrées de map ne sont pas adressables
```

Il faut soit une `map[string]*User`, soit lire / modifier / réécrire. C'est le retour du
point vu au niveau 1, leçon 7, et une source réelle de frustration.

Note importante : **une méthode à récepteur pointeur appelée sur un pointeur `nil` ne
panique pas en soi.** Elle ne panique que si elle déréférence le récepteur. On peut donc
écrire délibérément des méthodes qui tolèrent `nil` :

```go
func (l *List) Len() int {
	if l == nil {
		return 0
	}
	return l.size
}
```

#### Programme complet

```go
package main

import "fmt"

type User struct{ Name string }

func (u User) Hello() string     { return "bonjour " + u.Name }
func (u *User) SetName(n string) { u.Name = n }

func makeUser() User { return User{Name: "temporaire"} }

type List struct{ size int }

func (l *List) Len() int { // tolère nil
	if l == nil {
		return 0
	}
	return l.size
}

func main() {
	u := User{}
	u.SetName("x")
	(&u).SetName(u.Name + "y") // la forme longue, équivalente
	p := &u
	fmt.Println(p.Hello(), (*p).Hello())

	users := map[string]User{"a": {}}
	// users["a"].SetName("x") // ERREUR : cannot call pointer method SetName on User
	// makeUser().SetName("x") // ERREUR : cannot call pointer method SetName on User
	fmt.Println(makeUser().Hello()) // récepteur valeur : aucune adresse nécessaire

	tmp := users["a"] // lire / modifier / réécrire
	tmp.SetName("lue puis réécrite")
	users["a"] = tmp
	fmt.Println(users["a"].Name)

	byPtr := map[string]*User{"a": {}} // &User est sous-entendu dans le littéral
	byPtr["a"].SetName("par pointeur")
	fmt.Println(byPtr["a"].Name)

	team := []User{{Name: "un"}} // un élément de slice est adressable
	team[0].SetName("UN")
	fmt.Println(team)

	var l *List
	fmt.Println(l.Len()) // nil, sans panique

	defer func() { fmt.Println("panique :", recover()) }() // leçon 7
	var nobody *User
	nobody.Hello() // récepteur valeur : il faut lire *nobody
}
```

Sortie :

```
bonjour xy bonjour xy
bonjour temporaire
lue puis réécrite
par pointeur
[{UN}]
0
panique : runtime error: invalid memory address or nil pointer dereference
```

### `String()` : l'interface `fmt.Stringer`

```go
func (u User) String() string {
	return fmt.Sprintf("User(%s)", u.Name)
}

fmt.Println(u)              // User(Alice) — appelée automatiquement
fmt.Printf("%v / %s\n", u, u)
```

`fmt` teste à l'exécution si la valeur satisfait `fmt.Stringer` (`String() string`) et
l'appelle. C'est un premier contact concret avec les interfaces : aucune déclaration n'est
nécessaire, la présence de la méthode suffit.

**Deux pièges :**

1. **Ne jamais utiliser `%v` ou `%s` sur le récepteur *dans* `String()`** — récursion
   infinie et `fatal error: stack overflow`. Utiliser les champs directement, ou convertir
   vers le type sous-jacent (`float64(c)`).
2. **Le type du récepteur détermine ce qui l'active.** Avec `func (u *User) String()`,
   `fmt.Println(u)` sur une **valeur** n'appellera pas la méthode : elle affichera la struct
   brute, sans erreur ni avertissement. Bug silencieux.

Le même mécanisme existe pour `Error() string` (interface `error`) et
`MarshalJSON() ([]byte, error)` (niveau 4).

#### Programme complet

```go
package main

import "fmt"

type Color int

const (
	Red Color = iota
	Green
)

func (c Color) String() string {
	switch c {
	case Red:
		return "rouge"
	case Green:
		return "vert"
	}
	return fmt.Sprintf("Color(%d)", int(c)) // int(c) : évite de rappeler String
}

type ByPtr struct{ N int }

func (b *ByPtr) String() string { return fmt.Sprintf("ByPtr n°%d", b.N) }

func main() {
	fmt.Println(Green, Color(9))
	fmt.Printf("%v | %s | %d\n", Green, Green, Green) // %d ignore String
	fmt.Println([]Color{Red, Green})                  // appliquée aussi aux éléments
	fmt.Println("couleur : " + Red.String())          // hors de fmt : appel explicite

	b := ByPtr{N: 7}
	fmt.Println(&b) // *ByPtr : String est appelée
	fmt.Println(b)  // ByPtr  : ignorée, sans avertissement
}
```

Sortie :

```
vert Color(9)
vert | vert | 1
[rouge vert]
couleur : rouge
ByPtr n°7
{7}
```

### Constructeurs

Go n'a pas de constructeurs. La convention est une fonction `NewXxx` :

```go
func NewUser(name, email string) (*User, error) {
	if name == "" {
		return nil, errors.New("nom vide")
	}
	return &User{Name: name, Email: email}, nil
}
```

Elle n'est nécessaire que si la construction demande une **validation**, une
**initialisation** (map, channel, slice préalloué) ou une ressource. **Si la zéro-valeur
suffit, ne pas écrire de constructeur.**

Conventions de nommage : `NewUser` dans un package `models`, mais **`New`** tout court si le
package ne construit qu'un type — d'où `list.New()` et `errors.New()`. Le nom du package fait partie du nom : `models.NewUser` est bien,
`models.NewModelsUser` est du bégaiement.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"strings"
)

// User : la construction exige une validation → constructeur.
type User struct{ name, email string }

func NewUser(name, email string) (*User, error) {
	if strings.TrimSpace(name) == "" {
		return nil, errors.New("nom vide")
	}
	if !strings.Contains(email, "@") {
		return nil, fmt.Errorf("adresse invalide : %q", email)
	}
	return &User{name: name, email: email}, nil
}

// Index : la construction exige une initialisation → constructeur, mais sans erreur possible.
type Index struct{ words map[string]int }

func NewIndex() *Index { return &Index{words: make(map[string]int)} }

func (ix *Index) Add(w string) { ix.words[w]++ }

// Stopwatch : la zéro-valeur suffit → pas de constructeur.
type Stopwatch struct{ laps []int }

func (s *Stopwatch) Lap(sec int) { s.laps = append(s.laps, sec) }

func main() {
	u, err := NewUser("Alice", "a@x.fr")
	fmt.Println(*u, err)
	_, err = NewUser("Bob", "bob")
	fmt.Println(err)

	ix := NewIndex()
	ix.Add("go")
	fmt.Println(ix.words)

	var sw Stopwatch
	sw.Lap(12)
	fmt.Println(sw.laps)
}
```

Sortie :

```
{Alice a@x.fr} <nil>
adresse invalide : "bob"
map[go:1]
[12]
```

### Accesseurs

Go n'utilise **pas** le préfixe `Get` :

```go
func (a *Account) Balance() int64      // ✔  a.Balance()
func (a *Account) GetBalance() int64   // ✘  non idiomatique
func (a *Account) SetBalance(v int64)  // ✔  le préfixe Set, lui, se conserve
```

Et surtout : **ne pas écrire d'accesseur qui ne fait qu'exposer un champ**. Si le champ n'a
aucun invariant à protéger, l'exporter directement. Un accesseur se justifie quand il valide,
calcule, ou protège un accès concurrent.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"slices"
)

type Playlist struct {
	Title  string // aucun invariant : exporté, sans accesseur
	volume int    // invariant : 0 à 100
	songs  []string
}

func (p *Playlist) Volume() int { return p.volume } // pas GetVolume

func (p *Playlist) SetVolume(v int) error { // valide : cet accesseur protège quelque chose
	if v < 0 || v > 100 {
		return errors.New("volume hors de [0,100]")
	}
	p.volume = v
	return nil
}

func (p *Playlist) Add(song string) { p.songs = append(p.songs, song) }

// Songs retourne une copie : l'appelant ne peut pas modifier la liste interne.
func (p *Playlist) Songs() []string { return slices.Clone(p.songs) }

func main() {
	p := &Playlist{Title: "Route"}
	p.Title = "Longue route"
	fmt.Println(p.SetVolume(150), p.Volume())
	fmt.Println(p.SetVolume(40), p.Volume())

	p.Add("Le Sud")
	p.Songs()[0] = "piraté"
	fmt.Println(p.Title, p.Songs())
}
```

Sortie :

```
volume hors de [0,100] 0
<nil> 40
Longue route [Le Sud]
```

## Exemple

```go
package main

import (
	"errors"
	"fmt"
	"strings"
)

// Account représente un compte bancaire. Le solde est en CENTIMES :
// jamais de flottant pour de l'argent (niveau 1, leçon 2).
type Account struct {
	ID      string
	Owner   string
	balance int64 // non exporté : l'invariant « jamais négatif » est protégé
}

var ErrInsufficientFunds = errors.New("fonds insuffisants")

// NewAccount valide et construit. Un constructeur est justifié : il y a une
// validation, et l'invariant doit être vrai dès la première ligne de vie de l'objet.
func NewAccount(id, owner string, initial int64) (*Account, error) {
	if strings.TrimSpace(id) == "" {
		return nil, errors.New("identifiant vide")
	}
	if initial < 0 {
		return nil, fmt.Errorf("solde initial négatif : %d", initial)
	}
	return &Account{ID: id, Owner: owner, balance: initial}, nil
}

// Balance ne modifie rien, mais garde un récepteur pointeur PAR COHÉRENCE
// avec Deposit et Withdraw. Mélanger les deux serait le vrai défaut.
func (a *Account) Balance() int64 { return a.balance }

func (a *Account) Deposit(amount int64) error {
	if amount <= 0 {
		return fmt.Errorf("montant invalide : %d", amount)
	}
	a.balance += amount
	return nil
}

func (a *Account) Withdraw(amount int64) error {
	if amount <= 0 {
		return fmt.Errorf("montant invalide : %d", amount)
	}
	if amount > a.balance {
		return fmt.Errorf("retrait de %d sur %d : %w", amount, a.balance, ErrInsufficientFunds)
	}
	a.balance -= amount
	return nil
}

// String satisfait fmt.Stringer. On n'utilise PAS %v sur a : ce serait une
// récursion infinie.
func (a *Account) String() string {
	return fmt.Sprintf("%s (%s) : %d,%02d €", a.ID, a.Owner, a.balance/100, a.balance%100)
}

// Celsius montre qu'un type non-struct peut avoir des méthodes,
// et que le récepteur valeur est ici le bon choix : le type est petit et immuable.
type Celsius float64

func (c Celsius) Fahrenheit() Celsius { return c*9/5 + 32 }
func (c Celsius) String() string      { return fmt.Sprintf("%.1f°C", float64(c)) }

func main() {
	acc, err := NewAccount("FR001", "Alice", 10_000)
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(acc) // String() appelée : acc est déjà un *Account

	if err := acc.Withdraw(15_000); err != nil {
		fmt.Println("refusé :", err)
		fmt.Println("cause connue ?", errors.Is(err, ErrInsufficientFunds))
	}

	_ = acc.Deposit(2_500)
	fmt.Println(acc)

	t := Celsius(21.5)
	fmt.Printf("%v = %.1f°F\n", t, float64(t.Fahrenheit()))
}
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `balance int64` non exporté | L'invariant « le solde ne peut pas devenir négatif » tient **parce que** personne hors du package ne peut écrire ce champ. L'encapsulation en Go passe par la casse, pas par des mots-clés. |
| `func (a *Account) Balance()` | Ne modifie rien, mais reste pointeur : **cohérence**. |
| `%w` sur `ErrInsufficientFunds` | L'appelant peut tester la cause avec `errors.Is` tout en lisant un message riche (leçon 6). |
| `String()` sur `*Account` | `fmt.Println(acc)` fonctionne car `acc` est un `*Account`. Sur une valeur `Account`, la méthode ne serait **pas** appelée. |
| `float64(c)` dans `Celsius.String()` | Convertir vers le type sous-jacent évite la récursion infinie. |
| `Celsius` avec récepteur valeur | Type petit et immuable : le pointeur n'apporterait rien et compliquerait l'usage. |
| `10_000` | Séparateur de milliers, autorisé dans les littéraux numériques. |

## Erreurs fréquentes

1. **Récepteur valeur alors qu'on veut modifier** : la méthode s'exécute sans effet, sans erreur.
2. **Mélanger récepteurs valeur et pointeur** sur un même type.
3. **`%v` sur le récepteur dans `String()`** → `stack overflow`.
4. **`String()` à récepteur pointeur** puis affichage d'une valeur : la méthode n'est pas appelée, silencieusement.
5. **Appeler une méthode à récepteur pointeur sur une entrée de map** → ne compile pas.
6. **Écrire un constructeur inutile** quand la zéro-valeur suffit.
7. **Préfixe `Get`** sur les accesseurs.
8. **Accesseurs mécaniques** sur tous les champs : si rien n'est protégé, autant exporter le champ.
9. **`this` ou `self` comme nom de récepteur** : non idiomatique.
10. **Méthode sur un type d'un autre package** : ne compile pas — il faut un type local.

#### Programme complet

```go
package main

import "fmt"

type Counter struct{ N int }

func (c Counter) Inc() { c.N++ } // 1. récepteur valeur : perdu

type Fixed struct{ N int }

func (c *Fixed) Inc() { c.N++ }

type Temp float64

// 3. fmt.Sprintf("%v°", t) rappellerait String sans fin ; la conversion coupe la boucle.
func (t Temp) String() string { return fmt.Sprintf("%.1f°", float64(t)) }

func main() {
	var c Counter
	var f Fixed
	for range 3 {
		c.Inc()
		f.Inc()
	}
	fmt.Println(c.N, f.N)

	// La variable de range est une copie : même un récepteur pointeur agit sur elle.
	counters := []Fixed{{}, {}}
	for _, x := range counters {
		x.Inc()
	}
	fmt.Println(counters)
	for i := range counters {
		counters[i].Inc()
	}
	fmt.Println(counters)

	fmt.Println(Temp(36.6))
}
```

Sortie :

```
0 3
[{0} {0}]
[{1} {1}]
36.6°
```

## Bonnes pratiques Go

- **Cohérence des récepteurs** ; en cas de doute, pointeur partout.
- Nom de récepteur court et identique dans toutes les méthodes du type.
- Constructeur `NewXxx` **seulement** si la construction exige quelque chose ; `New` tout
  court quand le package ne construit qu'un type.
- Champs non exportés dès qu'un invariant existe ; sinon, champs exportés sans accesseur.
- `String()` sur les types destinés à l'affichage ; jamais de `%v` sur soi-même dedans.
- Méthodes courtes : au-delà d'une trentaine de lignes, extraire.
- Documenter les méthodes exportées en commençant par leur nom.
- Une méthode qui ne dépend pas du récepteur devrait être une **fonction**, pas une méthode.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

// Gauge est une jauge bornée. Sa zéro-valeur a une capacité nulle : passer par NewGauge.
type Gauge struct {
	level, capacity int // invariant : 0 ≤ level ≤ capacity
}

var ErrOverflow = errors.New("capacité dépassée")

// NewGauge crée une jauge vide.
func NewGauge(capacity int) (*Gauge, error) {
	if capacity <= 0 {
		return nil, fmt.Errorf("capacité invalide : %d", capacity)
	}
	return &Gauge{capacity: capacity}, nil
}

// Fill ajoute n unités, ou n'ajoute rien si la capacité serait dépassée.
func (g *Gauge) Fill(n int) error {
	if n < 0 {
		return fmt.Errorf("quantité négative : %d", n)
	}
	if n > g.capacity-g.level {
		return fmt.Errorf("ajout de %d à %v : %w", n, g, ErrOverflow)
	}
	g.level += n
	return nil
}

// String décrit la jauge.
func (g *Gauge) String() string { return fmt.Sprintf("%d/%d", g.level, g.capacity) }

// percent ne dépend d'aucun état : une fonction, pas une méthode.
func percent(part, whole int) int { return part * 100 / whole }

func main() {
	g, err := NewGauge(50)
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(g.Fill(20), g, percent(20, 50), "%")
	err = g.Fill(40)
	fmt.Println(err, errors.Is(err, ErrOverflow))
	fmt.Println(g) // inchangée après un refus
}
```

Sortie :

```
<nil> 20/50 40 %
ajout de 40 à 20/50 : capacité dépassée true
20/50
```

## Ce que je dois retenir

- Une méthode est une fonction avec un **récepteur** ; on n'en définit que sur des types
  **du package courant**.
- Un type défini peut avoir des méthodes même s'il n'est pas une struct (`type Celsius float64`).
- **Ensemble de méthodes** : `T` n'a que les récepteurs valeur, `*T` a les deux.
- **Récepteur pointeur** pour muter, pour les gros types, pour les types non copiables, et
  par **cohérence**.
- La conversion valeur/pointeur est automatique **sauf** sur une valeur non adressable.
- `String()` est appelée par `fmt` ; le type du récepteur détermine quand.
- Pas de préfixe `Get`, pas d'accesseur qui ne protège rien.

🧵 **Fil rouge :** cette leçon ajoute une ligne au tableau *[Copié ou partagé ?](../../ressources/copie-ou-partage.md)* — c'est le moment de le relire.

➡️ [Exercices](exercices.md)
