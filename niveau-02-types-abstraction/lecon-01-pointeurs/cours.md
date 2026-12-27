# Leçon 1 — Pointeurs

## Objectifs

1. Expliquer ce qu'est un pointeur, sans mystère et sans peur.
2. Savoir **quand** un pointeur est justifié — et quand il ne l'est pas.
3. Comprendre pourquoi Go n'a pas d'arithmétique de pointeurs et pourquoi c'est une bonne nouvelle.
4. Éviter les paniques `nil pointer dereference`.

## Explication

### Rappel général : la mémoire

Toute variable occupe une zone mémoire, qui a une **adresse** — un numéro. Un **pointeur**
est une variable qui contient l'adresse d'une autre variable, au lieu de contenir
directement une valeur.

Analogie : la valeur est le contenu d'une maison, l'adresse est le papier où est écrit
« 12 rue des Lilas ». Copier le papier est instantané, quel que soit le contenu de la
maison ; et deux personnes ayant le même papier voient les mêmes meubles.

#### Programme complet

```go
package main

import "fmt"

func main() {
	a, b := 42, 42
	pa, pb := &a, &b

	// Même contenu, deux « maisons » différentes
	fmt.Println(a == b, pa == pb)

	// Deux papiers portant la même adresse : une seule maison
	same := pa
	fmt.Println(same == pa)
	*same = 7
	fmt.Println(a, b)

	// L'adresse elle-même change d'une exécution à l'autre : on ne s'y fie jamais.
	fmt.Println("adresse non nulle :", pa != nil)
}
```

Sortie :

```
true false
true
7 42
adresse non nulle : true
```

### Syntaxe : deux opérateurs

```go
x := 42
p := &x           // & : « adresse de » → p est de type *int
fmt.Println(p)    // 0xc000012345 (une adresse)
fmt.Println(*p)   // 42 — * : « déréférencer », suivre le pointeur
*p = 100          // écrit à travers le pointeur
fmt.Println(x)    // 100 — x a changé
```

| Symbole | Nom | Effet |
|---|---|---|
| `*T` (dans un type) | type pointeur | « pointeur vers un T » |
| `&x` | opérateur adresse | donne l'adresse de `x` |
| `*p` (sur une valeur) | déréférencement | donne la valeur pointée |

Le `*` a donc deux sens selon le contexte : dans une déclaration de type il **construit**
un type pointeur ; devant une variable il **suit** le pointeur. Source de confusion
initiale, qui se dissipe vite.

#### Programme complet

```go
package main

import "fmt"

func main() {
	x := 42
	p := &x // *int
	fmt.Printf("%T\n", p)
	fmt.Println(*p) // lire à travers le pointeur

	*p = 100 // écrire à travers le pointeur
	fmt.Println(x)

	*p++ // (*p)++ : augmente la valeur pointée, pas l'adresse
	fmt.Println(x)

	y := *p // une COPIE de la valeur
	y = 0
	fmt.Println(x, y)

	// Le pointeur est lui-même une variable : on peut le faire pointer ailleurs.
	z := 5
	p = &z
	*p = 6
	fmt.Println(x, z)

	// * suit et & prend l'adresse : les deux se défont.
	fmt.Println(*&x == x)

	// Un pointeur vers un type ne désigne que ce type.
	// var f *float64 = &x // ERREUR : cannot use &x (value of type *int) as *float64 value in variable declaration
}
```

Sortie :

```
*int
42
100
101
101 0
101 6
true
```

### Tout est passé par valeur — les pointeurs aussi

En Go, **tous** les arguments sont copiés. Passer un pointeur copie… le pointeur (8 octets),
pas ce qu'il désigne. C'est ce qui permet à la fonction de modifier l'original :

```go
func incrementValue(n int)  { n++ }        // modifie une copie : sans effet
func incrementPointer(p *int) { *p++ }     // modifie l'original

x := 5
incrementValue(x)    // x vaut toujours 5
incrementPointer(&x) // x vaut 6
```

Go n'a **pas** de passage par référence comme le C++ (`int&`). Il n'a que le passage par
valeur — mais on peut passer la valeur d'une adresse. C'est plus simple à raisonner : il
n'y a qu'une seule règle.

#### Programme complet

```go
package main

import "fmt"

func incrementValue(n int)    { n++ }
func incrementPointer(p *int) { *p++ }

// redirect ne change que sa copie de l'adresse : l'appelant ne voit rien.
func redirect(p *int) {
	other := 1000
	p = &other
	*p = 2000 // modifie other, pas la variable de l'appelant
}

func swap(a, b *string) { *a, *b = *b, *a }

func main() {
	x := 5
	incrementValue(x)
	fmt.Println(x)
	incrementPointer(&x)
	fmt.Println(x)
	redirect(&x)
	fmt.Println(x)

	first, second := "un", "deux"
	swap(&first, &second)
	fmt.Println(first, second)
}
```

Sortie :

```
5
6
6
deux un
```

### Ce qui contient déjà un pointeur

Slices, maps et channels contiennent un pointeur **en interne**. Les passer par valeur copie
leur descripteur, mais le contenu reste partagé :

```go
func modify(s []int) { s[0] = 99 }        // visible par l'appelant
func modify(m map[string]int) { m["k"]=1 } // visible par l'appelant
func grow(s []int) { s = append(s, 1) }    // PAS visible : réaffecte la copie locale
```

Conséquence pratique : **ne jamais écrire `*[]int` ni `*map[K]V`**, sauf le cas rare où
la fonction doit remplacer le slice entier de l'appelant. C'est une erreur de débutant
fréquente.

#### Programme complet

```go
package main

import "fmt"

func modifySlice(s []int)        { s[0] = 99 }
func modifyMap(m map[string]int) { m["k"] = 1 }
func grow(s []int)               { s = append(s, 1) }

// La forme idiomatique : retourner le nouveau slice, comme append.
func grown(s []int) []int { return append(s, 1) }

// Le cas rare où *[]int se justifie : remplacer le slice de l'appelant.
func growPtr(s *[]int) { *s = append(*s, 2) }

func main() {
	s := []int{1, 2, 3}
	m := map[string]int{}
	modifySlice(s)
	modifyMap(m)
	fmt.Println(s, m)

	grow(s)
	fmt.Println(s)
	s = grown(s)
	fmt.Println(s)
	growPtr(&s)
	fmt.Println(s)

	// Un tableau, lui, ne partage rien : il faut alors un pointeur (ou un slice).
	arr := [3]int{1, 2, 3}
	func(a [3]int) { a[0] = 99 }(arr)
	fmt.Println(arr)
	func(a *[3]int) { a[0] = 99 }(&arr) // a[0] : Go suit le pointeur tout seul
	fmt.Println(arr)
}
```

Sortie :

```
[99 2 3] map[k:1]
[99 2 3]
[99 2 3 1]
[99 2 3 1 2]
[1 2 3]
[99 2 3]
```

### `nil` et la panique

La zéro-valeur d'un pointeur est `nil`. Le déréférencer plante :

```go
var p *int
fmt.Println(*p)   // panic: runtime error: invalid memory address or nil pointer dereference
```

C'est la panique la plus courante en Go. Vérifier avant de déréférencer un pointeur qui peut
légitimement être `nil` :

```go
if p != nil {
	fmt.Println(*p)
}
```

Subtilité importante : appeler une **méthode** sur un pointeur `nil` ne panique pas
forcément — seul l'accès à un champ le fait. On y reviendra en leçon 3.

#### Programme complet

```go
package main

import "fmt"

// valueOr remplace un pointeur nil par une valeur de repli.
func valueOr(p *int, fallback int) int {
	if p == nil {
		return fallback
	}
	return *p
}

func main() {
	var p *int
	fmt.Println(p == nil, p)
	fmt.Println(valueOr(p, -1))

	n := 8
	fmt.Println(valueOr(&n, -1))

	// && s'arrête au premier false : *p n'est pas évalué.
	fmt.Println(p != nil && *p > 0)

	fmt.Println(*p) // panique : fin du programme, code de sortie 2
}
```

Sortie :

```
true <nil>
-1
8
false
panic: runtime error: invalid memory address or nil pointer dereference
[signal SIGSEGV: segmentation violation code=0x1 addr=0x0 pc=0x499f6d]

goroutine 1 [running]:
main.main()
	…/main.go:24 +0x12d
```

### `new` et les littéraux

```go
p := new(int)          // pointeur vers un int valant 0
*p = 42

u := &User{Name: "Alice"}   // littéral avec &, la forme idiomatique
v := new(User)              // équivalent mais plus rare pour les structs
```

`new(T)` alloue un `T` à zéro et retourne `*T`. Pour une struct, `&T{…}` est presque toujours
préféré : plus court et permet d'initialiser au passage.

Depuis **Go 1.26**, `new` accepte aussi une **expression**, qui donne la valeur initiale :

```go
p := new(42)           // *int pointant vers 42 ; avant 1.26 : v := 42 ; p := &v
```

`new(expression)` donne un pointeur vers une **nouvelle** variable, qui contient une copie de la
valeur : le programme montre que l'original n'est pas lié.

#### Programme complet

```go
package main

import "fmt"

type User struct {
	Name string
	Age  *int // facultatif
}

func main() {
	p := new(int)
	fmt.Println(*p) // zéro-valeur
	*p = 42
	fmt.Println(*p)

	u := &User{Name: "Alice"}
	v := new(User)
	fmt.Println(u.Name, v.Name == "", v.Age == nil)

	// Go 1.26+ : new avec une valeur
	q := new(42)
	name := "Bob"
	r := new(name)
	*r = "Bobby"
	fmt.Println(*q, *r, name) // name est intact : r pointe vers une copie
	fmt.Printf("%T %T\n", q, r)

	// Avant : une variable intermédiaire. Maintenant : une expression suffit.
	age := 30
	fmt.Println(*User{Age: &age}.Age, *User{Age: new(30)}.Age)
}
```

Sortie :

```
0
42
Alice true true
42 Bobby Bob
*int *string
30 30
```

### Pas d'arithmétique de pointeurs

```go
p := &arr[0]
p++          // ERREUR de compilation : impossible en Go
```

Contrairement au C, on ne peut pas se promener en mémoire avec un pointeur, et tout accès hors
bornes à un tableau panique. Conséquence : **pas de dépassement de tampon** dans du code Go
ordinaire. (Une exception à connaître : une *data race*, niveau 6, peut corrompre la mémoire.) Le
paquet `unsafe` permet de contourner cette règle ; il ne concerne que des cas très
particuliers (interopérabilité C, sérialisation extrême) et est hors sujet ici.

#### Programme complet

```go
package main

import "fmt"

func main() {
	arr := [3]int{10, 20, 30}
	p := &arr[0]
	// p++ // ERREUR : invalid operation: p++ (non-numeric type *int)
	// p = p + 1 // ERREUR : invalid operation: p + 1 (mismatched types *int and untyped int)
	*p++ // autorisé : c'est la VALEUR qui augmente
	fmt.Println(arr)

	// Pour avancer, on utilise un indice, et chaque accès est vérifié.
	for i := range arr {
		q := &arr[i]
		*q *= 2
	}
	fmt.Println(arr)

	defer func() { fmt.Println("panique :", recover()) }() // leçon 7
	i := 3
	fmt.Println(arr[i]) // jamais une lecture de la mémoire voisine
}
```

Sortie :

```
[11 20 30]
[22 40 60]
panique : runtime error: index out of range [3] with length 3
```

### Retourner un pointeur vers une variable locale : légal

```go
func NewUser(name string) *User {
	u := User{Name: name}
	return &u        // parfaitement sûr en Go
}
```

En C, ce serait un bug grave (la variable meurt avec la pile). En Go, le compilateur détecte
que `u` **s'échappe** de la fonction et l'alloue sur le tas automatiquement. C'est
l'*escape analysis*, qu'on inspectera au niveau 11 avec `go build -gcflags="-m"`. Le
développeur n'a pas à savoir où vit une variable — le compilateur décide, et il ne se trompe
jamais sur la sûreté.

#### Programme complet

```go
package main

import "fmt"

type User struct{ Name string }

func NewUser(name string) *User {
	u := User{Name: name}
	return &u // u survit : elle est allouée sur le tas
}

// Chaque appel crée une variable distincte.
func newCounter() *int {
	n := 0
	return &n
}

func main() {
	a, b := NewUser("Alice"), NewUser("Alice")
	fmt.Println(a.Name, b.Name, a == b) // deux utilisateurs, deux adresses

	c1, c2 := newCounter(), newCounter()
	*c1 += 5
	fmt.Println(*c1, *c2)
}
```

Sortie :

```
Alice Alice false
5 0
```

### Quand utiliser un pointeur ? La vraie question

C'est ici que se joue la qualité du code. Quatre raisons **légitimes** :

1. **La fonction doit modifier son argument.** C'est la seule raison sémantique.
2. **La struct est grosse** et la copier coûterait. « Grosse » commence vers quelques
   centaines d'octets — à mesurer, pas à supposer.
3. **La valeur doit pouvoir être absente**, et la zéro-valeur est une valeur légitime.
   `*int` distingue « pas de valeur » de « zéro » — typique en JSON ou en SQL.
4. **Le type contient un `sync.Mutex`** ou tout autre élément qui ne doit pas être copié.
   Copier un mutex verrouillé est un bug ; `go vet` le détecte.

Trois raisons **illégitimes**, fréquentes chez les débutants :

- « C'est plus rapide » — souvent faux : une petite struct sur la pile est plus rapide
  qu'une allocation sur le tas suivie d'indirections. **Mesurer.**
- « Comme ça je peux retourner nil » — cela transforme chaque accès en risque de panique.
  Une valeur plus une erreur, ou un `(T, bool)`, est presque toujours meilleur.
- « J'ai vu ça dans un exemple » — la stdlib utilise massivement des valeurs :
  `time.Time`, `strings.Builder` (par valeur, mais non copiable après usage), `net.IP`.

Le réflexe idiomatique : **commencer par une valeur, passer au pointeur si un besoin réel
apparaît**.

Le `sync.Mutex` de la raison 4 est un verrou du niveau 6 ; il suffit de savoir ici que `go vet`
signale sa copie.

#### Programme complet

```go
package main

import (
	"fmt"
	"unsafe"
)

type Account struct{ Balance int }

// 1. Modifier l'argument
func deposit(a *Account, amount int) { a.Balance += amount }

// 2. Grosse struct : la copie se compte en kilo-octets
type Frame struct{ Pixels [4096]byte }

func firstPixel(f *Frame) byte { return f.Pixels[0] }

// 3. Valeur facultative : nil = non mesuré, 0 = mesuré à zéro
type Reading struct{ Celsius *float64 }

func text(r Reading) string {
	if r.Celsius == nil {
		return "non mesuré"
	}
	return fmt.Sprintf("%.1f °C", *r.Celsius)
}

// À éviter : *Account pour pouvoir dire « absent ». Le (T, bool) est plus sûr.
func find(accounts map[string]Account, id string) (Account, bool) {
	a, ok := accounts[id]
	return a, ok
}

func main() {
	acc := Account{Balance: 10}
	deposit(&acc, 5)
	fmt.Println(acc.Balance)

	var f Frame
	fmt.Println(unsafe.Sizeof(f), unsafe.Sizeof(&f), firstPixel(&f)) // octets copiés : valeur, pointeur

	fmt.Println(text(Reading{}), text(Reading{Celsius: new(0.0)}))

	_, ok := find(map[string]Account{}, "x")
	fmt.Println(ok)
}
```

Sortie :

```
15
4096 8 0
non mesuré 0.0 °C
false
```

## Exemple

```go
package main

import "fmt"

type Config struct {
	Host    string
	Port    int
	Timeout *int // pointeur : distingue « non spécifié » de « 0 »
}

// setDefaults modifie la config en place : le pointeur est justifié par la sémantique.
func setDefaults(c *Config) {
	if c == nil {
		return // défense : une méthode publique ne doit pas paniquer sur nil
	}
	if c.Host == "" {
		c.Host = "localhost"
	}
	if c.Port == 0 {
		c.Port = 8080
	}
	if c.Timeout == nil {
		d := 30
		c.Timeout = &d // 30 par défaut, mais 0 explicite reste possible
	}
}

// describe ne modifie rien : elle prend une VALEUR. Config est petite, la copie est gratuite.
func describe(c Config) string {
	t := "non défini"
	if c.Timeout != nil {
		t = fmt.Sprintf("%ds", *c.Timeout)
	}
	return fmt.Sprintf("%s:%d (timeout %s)", c.Host, c.Port, t)
}

func main() {
	var c1 Config
	setDefaults(&c1)
	fmt.Println(describe(c1))

	zero := 0
	c2 := Config{Host: "api.local", Timeout: &zero} // timeout explicitement nul
	setDefaults(&c2)
	fmt.Println(describe(c2)) // timeout 0s, PAS 30s — c'est tout l'intérêt du pointeur

	// Deux variables, une seule donnée
	a := 10
	p := &a
	q := p
	*q = 20
	fmt.Println(a, *p, *q) // 20 20 20
}
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `Timeout *int` | Le seul cas où un pointeur sur un scalaire se justifie : distinguer « absent » de « zéro ». Très courant en JSON et en SQL. |
| `if c == nil { return }` | Une fonction publique qui prend un pointeur devrait gérer `nil` plutôt que paniquer. |
| `d := 30; c.Timeout = &d` | On ne peut pas écrire `&30` : une constante n'est pas adressable. Depuis Go 1.26, `c.Timeout = new(30)` fait la même chose en une ligne ; la forme en deux lignes reste partout dans le code existant. |
| `describe(c Config)` | Prend une **valeur** : elle ne modifie rien, et `Config` est petite. Choisir un pointeur ici serait du bruit. |
| `c2` avec `Timeout: &zero` | Démontre le besoin : sans pointeur, `setDefaults` écraserait le 0 explicite par 30. |
| `q := p; *q = 20` | Copier un pointeur copie l'adresse ; les deux désignent la même donnée. |

## Erreurs fréquentes

1. **Déréférencer un pointeur `nil`** → la panique n°1 en Go.
2. **`*[]T` ou `*map[K]V`** : redondant, slices et maps partagent déjà leur contenu.
3. **`&30`** ou `&someFunc()` : les constantes et les résultats d'appel ne sont pas adressables. (Seule exception : `&T{…}`.) Depuis Go 1.26 : `new(30)`, `new(someFunc())`.
4. **Pointeur « pour la performance » sans mesure** : souvent contre-productif.
5. **Prendre l'adresse d'une entrée de map** : `&m["k"]` ne compile pas (niveau 1, leçon 7).
6. **Copier une struct contenant un `sync.Mutex`** : `go vet` le signale, et c'est un vrai bug.
7. **Retourner `*T, error` avec le pointeur non nil ET l'erreur non nil** : contrat ambigu.
8. **Croire qu'il faut un pointeur pour modifier un slice** : `s[0] = 1` suffit.

#### Programme complet

```go
package main

import "fmt"

func compute() int { return 7 }

func main() {
	// 3. Les constantes et les résultats d'appel n'ont pas d'adresse
	// p := &30 // ERREUR : invalid operation: cannot take address of 30 (untyped int constant)
	// q := &compute() // ERREUR : invalid operation: cannot take address of compute() (value of type int)
	p, q := new(30), new(compute()) // Go 1.26+
	fmt.Println(*p, *q)

	// 5. Ni une entrée de map
	m := map[string]int{"k": 1}
	// r := &m["k"] // ERREUR : invalid operation: cannot take address of m["k"] (map index expression of type int)
	fmt.Println(m)

	// Un pointeur vers un élément de slice survit… mais vers l'ANCIEN tableau après un append
	s := []int{1, 2, 3} // capacité 3 : l'append suivant réalloue
	first := &s[0]
	s = append(s, 4)
	*first = 100
	fmt.Println(s[0], *first)
}
```

Sortie :

```
30 7
map[k:1]
1 100
```

## Bonnes pratiques Go

- **Valeur par défaut, pointeur quand c'est nécessaire.** L'inverse conduit à du code fragile.
- Documenter quand une fonction modifie son argument — ou l'exprimer dans son nom.
- Ne pas mélanger récepteurs valeur et pointeur sur un même type (leçon 3).
- Vérifier `nil` à la frontière publique d'un paquet, pas à chaque ligne interne.
- `&T{…}` plutôt que `new(T)` pour une struct ; `new(valeur)` (Go 1.26+) pour un scalaire optionnel.
- Ne pas exposer de pointeurs vers l'état interne d'une structure : l'appelant pourrait le
  corrompre. Retourner une copie (voir l'exercice du `Ring` en leçon 3).
- `unsafe` : jamais, sauf raison documentée et validée en revue.

#### Programme complet

```go
package main

import "fmt"

// Options d'un client. Retries est facultatif : nil signifie « valeur par défaut ».
type Options struct {
	Host    string
	Retries *int
}

// ApplyDefaults complète o. ATTENTION : elle modifie la struct désignée.
func ApplyDefaults(o *Options) {
	if o == nil { // contrôle à la frontière publique
		return
	}
	if o.Host == "" {
		o.Host = "localhost"
	}
	if o.Retries == nil {
		o.Retries = new(3)
	}
}

// WithDefaults préfère les valeurs : elle retourne une version complétée, sans toucher à l'original.
func WithDefaults(o Options) Options {
	ApplyDefaults(&o) // &o : l'adresse de la copie locale
	return o
}

func main() {
	raw := Options{}
	full := WithDefaults(raw)
	fmt.Println(raw.Host == "", raw.Retries == nil)
	fmt.Println(full.Host, *full.Retries)

	never := WithDefaults(Options{Retries: new(0)}) // 0 explicite : respecté
	fmt.Println(*never.Retries)
	ApplyDefaults(nil) // ne panique pas
}
```

Sortie :

```
true true
localhost 3
0
```

## Ce que je dois retenir

- Un pointeur contient une **adresse** ; `&` la prend, `*` la suit.
- **Tout est passé par valeur** en Go, y compris les pointeurs.
- Slices, maps et channels **partagent déjà** leur contenu : pas de pointeur dessus.
- Déréférencer `nil` panique ; c'est l'erreur d'exécution la plus fréquente.
- **Pas d'arithmétique de pointeurs** : impossible de déborder d'un tableau en silence.
- Retourner l'adresse d'une locale est **sûr** : le compilateur gère l'échappement.
- Quatre raisons d'utiliser un pointeur : muter, grosse struct, valeur optionnelle, non copiable.

🧵 **Fil rouge :** cette leçon ajoute une ligne au tableau *[Copié ou partagé ?](../../ressources/copie-ou-partage.md)* — c'est le moment de le relire.

➡️ [Exercices](exercices.md)
