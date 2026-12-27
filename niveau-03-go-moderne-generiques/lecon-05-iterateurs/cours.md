# Leçon 5 — Itérateurs et `range` sur fonction

> Depuis Go 1.23, `for … range` accepte une **fonction**. Ce petit ajout de syntaxe a donné
> au langage un protocole d'itération standard : les paquets `slices`, `maps`, `strings`,
> `bytes` en exposent désormais. La mécanique repose entièrement sur deux notions déjà vues :
> les **closures** (niveau 1, leçon 11) et les **génériques** (leçons 1 et 2).

## Objectifs

1. Comprendre ce qu'est un itérateur Go : une fonction qui appelle `yield`.
2. Écrire des `iter.Seq` et `iter.Seq2`, et respecter le contrat de `yield`.
3. Consommer les itérateurs de la bibliothèque standard (`maps.Keys`, `slices.Collect`,
   `strings.SplitSeq`…).
4. Savoir traiter les **erreurs** pendant une itération.

## Explication

### Le problème

Comment exposer « tous les éléments » d'une structure sans exposer la structure ?

| Approche avant 1.23 | Défaut |
|---|---|
| Rendre un slice `Items() []T` | copie tout en mémoire, même si l'appelant s'arrête au 1er |
| Un type itérateur `it.Next()`, `it.Value()` | chaque paquet invente le sien (`bufio.Scanner`, `sql.Rows`…) |
| Une fonction de rappel `Each(func(T))` | impossible de faire `break` |

Les trois approches d'avant 1.23 sur la même structure. Le compteur `visited` montre ce qui est
réellement parcouru quand l'appelant ne veut que le premier élément.

#### Programme complet

```go
package main

import "fmt"

type Shelf struct{ books []string }

// 1. Tout copier.
func (s *Shelf) Items() []string { return append([]string(nil), s.books...) }

// 2. Un type itérateur maison.
type ShelfIter struct {
	s *Shelf
	i int
}

func (s *Shelf) Iter() *ShelfIter   { return &ShelfIter{s: s, i: -1} }
func (it *ShelfIter) Next() bool    { it.i++; return it.i < len(it.s.books) }
func (it *ShelfIter) Value() string { return it.s.books[it.i] }

// 3. Une fonction de rappel : pas de moyen de dire « stop ».
func (s *Shelf) Each(f func(string)) {
	for _, b := range s.books {
		f(b)
	}
}

func main() {
	s := &Shelf{books: []string{"Go", "C", "Rust"}}

	fmt.Println(s.Items()[0]) // trois éléments copiés pour un seul utile

	it := s.Iter()
	for it.Next() {
		fmt.Println(it.Value())
		break // possible, mais Next/Value sont propres à ce paquet
	}

	visited := 0
	s.Each(func(b string) {
		visited++
		if visited == 1 {
			fmt.Println(b)
		}
		// break // ERREUR : break is not in a loop, switch, or select
	})
	fmt.Println("visités :", visited)
}
```

Sortie :

```
Go
Go
Go
visités : 3
```

### Un itérateur est une fonction

Le paquet `iter` définit deux types :

```go
type Seq[V any]     func(yield func(V) bool)
type Seq2[K, V any] func(yield func(K, V) bool)
```

Un `Seq[V]` est une fonction qui reçoit une autre fonction, `yield`, et l'appelle **une fois
par élément**. `yield` rend `false` quand le consommateur ne veut plus d'éléments.

```go
// Countdown produit n, n-1, …, 1.
func Countdown(n int) iter.Seq[int] {
	return func(yield func(int) bool) {
		for i := n; i > 0; i-- {
			if !yield(i) {
				return // le consommateur a fait break : on s'arrête
			}
		}
	}
}
```

Et on le consomme avec `range`, comme un slice :

```go
for i := range Countdown(5) {
	if i == 3 {
		break
	}
	fmt.Println(i) // 5, puis 4
}
```

#### Programme complet

```go
package main

import (
	"fmt"
	"iter"
)

// Countdown produit n, n-1, …, 1.
func Countdown(n int) iter.Seq[int] {
	return func(yield func(int) bool) {
		for i := n; i > 0; i-- {
			if !yield(i) {
				return
			}
		}
	}
}

// Fibonacci est infini : c'est le consommateur qui décide de l'arrêt.
func Fibonacci() iter.Seq[int] {
	return func(yield func(int) bool) {
		for a, b := 0, 1; yield(a); a, b = b, a+b {
		}
	}
}

func main() {
	for i := range Countdown(5) {
		if i == 3 {
			break
		}
		fmt.Println(i)
	}

	for n := range Fibonacci() {
		if n > 30 {
			break
		}
		fmt.Print(n, " ")
	}
	fmt.Println()

	// Un itérateur est une valeur : on le range, on le parcourt deux fois.
	seq := Countdown(3)
	for range 2 {
		for i := range seq {
			fmt.Print(i, " ")
		}
	}
	fmt.Println()

	// iter.Seq n'est qu'un nom : une fonction de la bonne forme convient à range.
	abc := func(yield func(string) bool) { _ = yield("a") && yield("b") && yield("c") }
	for s := range abc {
		fmt.Print(s, " ")
	}
	fmt.Println()
}
```

Sortie :

```
5
4
0 1 1 2 3 5 8 13 21 
3 2 1 3 2 1 
a b c
```

### Ce que fait le compilateur

Le compilateur réécrit la boucle : **le corps de la boucle devient la fonction `yield`**.

```go
// for i := range Countdown(5) { corps }
// devient, en substance :
Countdown(5)(func(i int) bool {
	corps
	return true // continue ; un break dans le corps devient « return false »
})
```

C'est pourquoi on dit que ces itérateurs sont des itérateurs « push » : c'est l'itérateur qui
**pousse** les valeurs dans le corps de la boucle, et non la boucle qui les tire. Un `return`
dans le corps quitte bien la fonction englobante, un `defer` s'exécute à la bonne place : le
compilateur gère tout cela.

#### Programme complet

```go
package main

import (
	"fmt"
	"iter"
)

func Countdown(n int) iter.Seq[int] {
	return func(yield func(int) bool) {
		defer fmt.Println("  itérateur terminé")
		for i := n; i > 0; i-- {
			fmt.Println("  on pousse", i)
			if !yield(i) {
				return
			}
		}
	}
}

// find : le return dans le corps quitte bien find, après l'itérateur.
func find(target int) string {
	for i := range Countdown(5) {
		if i == target {
			return "trouvé"
		}
	}
	return "absent"
}

func main() {
	fmt.Println("avec range :")
	for i := range Countdown(3) {
		if i == 3 {
			continue
		}
		fmt.Println("corps", i)
		break
	}

	fmt.Println("à la main :")
	Countdown(3)(func(i int) bool {
		if i == 3 {
			return true // continue
		}
		fmt.Println("corps", i)
		return false // break
	})

	fmt.Println(find(4))
}
```

Sortie :

```
avec range :
  on pousse 3
  on pousse 2
corps 2
  itérateur terminé
à la main :
  on pousse 3
  on pousse 2
corps 2
  itérateur terminé
  on pousse 5
  on pousse 4
  itérateur terminé
trouvé
```

### Le contrat de `yield`

**Quand `yield` rend `false`, l'itérateur doit s'arrêter et ne plus jamais l'appeler.**
C'est la seule règle, et elle est vérifiée à l'exécution :

```go
func Bad() iter.Seq[int] {
	return func(yield func(int) bool) {
		yield(1)   // résultat ignoré !
		yield(2)
	}
}

for range Bad() { break }
// panic: runtime error: range function continued iteration after function for loop body returned false
```

Réflexe à acquérir : **tout appel à `yield` est dans un `if !yield(…) { return }`**.

#### Programme complet

```go
package main

import (
	"fmt"
	"iter"
)

func Good() iter.Seq[int] {
	return func(yield func(int) bool) {
		if !yield(1) {
			return
		}
		if !yield(2) {
			return
		}
	}
}

func Bad() iter.Seq[int] {
	return func(yield func(int) bool) {
		yield(1) // résultat ignoré
		yield(2)
	}
}

func main() {
	for i := range Good() {
		fmt.Println("good", i)
		break
	}
	for i := range Bad() { // parcours complet : le défaut ne se voit pas
		fmt.Println("bad", i)
	}
	for i := range Bad() {
		fmt.Println("bad", i)
		break
	}
}
```

Sortie :

```
good 1
bad 1
bad 2
bad 1
panic: runtime error: range function continued iteration after function for loop body returned false
```

### `Seq2` : des paires

`Seq2` produit des couples, consommés avec deux variables, comme `range` sur une map ou un
slice :

```go
for i, v := range slices.All(s) { … }       // (indice, valeur)
for k, v := range maps.All(m) { … }         // (clé, valeur)
```

Un `Seq` n'accepte **qu'une** variable :
`for i, w := range strings.SplitSeq(s, ",")` ne compile pas
(`permits only one iteration variable`).

#### Programme complet

```go
package main

import (
	"fmt"
	"iter"
	"maps"
	"slices"
	"strings"
)

// Pairs produit (indice, mot) : deux valeurs par appel à yield.
func Pairs(words ...string) iter.Seq2[int, string] {
	return func(yield func(int, string) bool) {
		for i, w := range words {
			if !yield(i+1, w) {
				return
			}
		}
	}
}

func main() {
	for n, w := range Pairs("go", "c") {
		fmt.Println(n, w)
	}
	for n := range Pairs("go", "c") { // une seule variable : la première valeur
		fmt.Print(n, " ")
	}
	fmt.Println()

	for i, v := range slices.All([]string{"x", "y"}) {
		fmt.Print(i, "=", v, " ")
	}
	fmt.Println()

	sum := 0
	for _, v := range maps.All(map[string]int{"a": 1, "b": 2}) {
		sum += v
	}
	fmt.Println(sum)

	// for i, w := range strings.SplitSeq("a,b", ",") { fmt.Println(i, w) } // ERREUR : permits only one iteration variable
	for w := range strings.SplitSeq("a,b", ",") {
		fmt.Print(w, " ")
	}
	fmt.Println()
}
```

Sortie :

```
1 go
2 c
1 2 
0=x 1=y 
3
a b
```

### Les itérateurs de la bibliothèque standard

| Fonction | Rend | Remplace |
|---|---|---|
| `slices.All(s)`, `slices.Backward(s)` | `Seq2[int, E]` | `range s`, boucle à l'envers |
| `slices.Values(s)` | `Seq[E]` | |
| `slices.Chunk(s, n)` | `Seq[S]` — sous-slices de `n` | découpage à la main |
| `maps.Keys(m)`, `maps.Values(m)` | `Seq[K]`, `Seq[V]` | boucle qui remplit un slice |
| `maps.All(m)` | `Seq2[K, V]` | |
| `strings.SplitSeq`, `strings.FieldsSeq`, `strings.Lines` | `Seq[string]` | `Split`, `Fields` qui allouent un slice |
| `bytes.SplitSeq`, … | idem pour `[]byte` | |

Et dans l'autre sens, pour **matérialiser** un itérateur :

| Fonction | Effet |
|---|---|
| `slices.Collect(seq)` | `Seq[E]` → `[]E` |
| `slices.Sorted(seq)` | `Seq[E]` → `[]E` trié (`cmp.Ordered`) |
| `slices.SortedFunc(seq, cmp)` | idem avec comparateur |
| `maps.Collect(seq2)` | `Seq2[K, V]` → `map[K]V` |
| `slices.AppendSeq(s, seq)`, `maps.Insert(m, seq2)` | ajout à l'existant |

L'idiome le plus utile de toute la leçon, qui remplace la boucle « extraire les clés puis
trier » écrite des centaines de fois :

```go
keys := slices.Sorted(maps.Keys(m))
```

`strings.SplitSeq` mérite aussi d'être connu : sur un texte de 100 Mo, `strings.Split` alloue
un slice de toutes les lignes ; `SplitSeq` n'en alloue aucun, et on peut s'arrêter à la
première ligne intéressante.

Les versions « Seq » de `strings` et `bytes` datent de Go 1.24 ; celles de `slices` et `maps`, de
Go 1.23.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"maps"
	"slices"
	"strings"
)

func main() {
	s := []string{"go", "c", "rust", "zig", "ada"}

	for i, v := range slices.Backward(s) {
		fmt.Print(i, v, " ")
	}
	fmt.Println()
	for part := range slices.Chunk(s, 2) {
		fmt.Print(part, " ")
	}
	fmt.Println()

	m := map[string]int{"b": 2, "a": 1, "c": 3}
	fmt.Println(slices.Sorted(maps.Keys(m)))
	fmt.Println(slices.SortedFunc(maps.Values(m), func(a, b int) int { return cmp.Compare(b, a) }))

	// Matérialiser et compléter.
	vals := slices.Collect(slices.Values(s[:2]))
	vals = slices.AppendSeq(vals, strings.FieldsSeq("  ml   lisp "))
	fmt.Printf("%q\n", vals)
	idx := maps.Collect(slices.All(s[:2]))
	maps.Insert(idx, maps.All(map[int]string{9: "neuf"}))
	fmt.Println(idx)

	// Textes : Lines garde le \n, SplitSeq non.
	text := "un\ndeux\n"
	for l := range strings.Lines(text) {
		fmt.Printf("%q ", l)
	}
	for l := range strings.SplitSeq(text, "\n") {
		fmt.Printf("%q ", l)
	}
	fmt.Println()
}
```

Sortie :

```
4ada 3zig 2rust 1c 0go 
[go c] [rust zig] [ada] 
[a b c]
[3 2 1]
["go" "c" "ml" "lisp"]
map[0:go 1:c 9:neuf]
"un\n" "deux\n" "un" "deux" ""
```

### Composer des itérateurs

Comme un itérateur est une fonction, on peut en écrire qui en **transforment** d'autres :

```go
func Filter[V any](seq iter.Seq[V], keep func(V) bool) iter.Seq[V] {
	return func(yield func(V) bool) {
		for v := range seq {
			if keep(v) && !yield(v) {
				return
			}
		}
	}
}
```

Aucune valeur intermédiaire n'est stockée : chaque élément traverse toute la chaîne avant que
le suivant ne soit produit. C'est la réponse au problème des allocations soulevé à la leçon 3.

La bibliothèque standard ne fournit **pas** de `Map`/`Filter` sur les itérateurs (Go 1.27) :
une boucle `for` avec un `if` est souvent plus claire. Ne pas reconstruire un langage
fonctionnel au-dessus de Go.

La trace montre l'ordre réel : un élément traverse **toute** la chaîne avant que le suivant ne soit
produit, et rien n'est produit après l'arrêt.

#### Programme complet

```go
package main

import (
	"fmt"
	"iter"
	"slices"
)

func Numbers() iter.Seq[int] { // infini
	return func(yield func(int) bool) {
		for n := 1; ; n++ {
			fmt.Print("[", n, "]")
			if !yield(n) {
				return
			}
		}
	}
}

func Filter[V any](seq iter.Seq[V], keep func(V) bool) iter.Seq[V] {
	return func(yield func(V) bool) {
		for v := range seq {
			if keep(v) && !yield(v) {
				return
			}
		}
	}
}

func Map[V, W any](seq iter.Seq[V], f func(V) W) iter.Seq[W] {
	return func(yield func(W) bool) {
		for v := range seq {
			if !yield(f(v)) {
				return
			}
		}
	}
}

func Take[V any](seq iter.Seq[V], n int) iter.Seq[V] {
	return func(yield func(V) bool) {
		if n <= 0 {
			return
		}
		left := n // copie locale : l'itérateur reste réutilisable
		for v := range seq {
			if left--; !yield(v) || left == 0 {
				return
			}
		}
	}
}

func main() {
	even := Filter(Numbers(), func(n int) bool { return n%2 == 0 })
	squares := Map(even, func(n int) string { return fmt.Sprint(n * n) })
	for s := range Take(squares, 3) {
		fmt.Print(" ", s, "\n")
	}

	// La même chose en boucle : souvent plus claire.
	var out []int
	for n := 2; len(out) < 3; n += 2 {
		out = append(out, n*n)
	}
	fmt.Println(slices.Equal(out, []int{4, 16, 36}))
}
```

Sortie :

```
[1][2] 4
[3][4] 16
[5][6] 36
true
```

### Les erreurs pendant l'itération

`yield` ne rend qu'un booléen : comment signaler qu'une lecture a échoué au milieu ? Deux
conceptions coexistent.

**1. `Seq2[V, error]`** — l'erreur voyage avec chaque élément :

```go
for line, err := range Lines(r) {
	if err != nil {
		return err
	}
	…
}
```

Simple, impossible à ignorer… mais le consommateur doit tester `err` à **chaque** tour.

**2. Un objet avec une méthode `Err()`** — le style de `bufio.Scanner` :

```go
sc := NewWordScanner(r)
for w := range sc.Words() { … }
if err := sc.Err(); err != nil { … }
```

Plus léger dans la boucle, mais **oublier** le `Err()` final rend l'erreur silencieuse.

Aucune n'est « la » bonne : choisir en sachant ce qu'on échange. Une API publique qui rend
un itérateur pouvant échouer **doit** documenter comment l'erreur est remontée.

`brokenReader` simule un flux qui échoue après quelques octets.

#### Programme complet

```go
package main

import (
	"bufio"
	"errors"
	"fmt"
	"io"
	"iter"
	"strings"
)

// 1. L'erreur voyage avec chaque élément.
func Lines(r io.Reader) iter.Seq2[string, error] {
	return func(yield func(string, error) bool) {
		sc := bufio.NewScanner(r)
		for sc.Scan() {
			if !yield(sc.Text(), nil) {
				return
			}
		}
		if err := sc.Err(); err != nil {
			yield("", err) // dernier appel : rien ne suit
		}
	}
}

// 2. L'erreur attend dans l'objet.
type LineScanner struct{ sc *bufio.Scanner }

func NewLineScanner(r io.Reader) *LineScanner { return &LineScanner{bufio.NewScanner(r)} }

func (l *LineScanner) All() iter.Seq[string] {
	return func(yield func(string) bool) {
		for l.sc.Scan() {
			if !yield(l.sc.Text()) {
				return
			}
		}
	}
}
func (l *LineScanner) Err() error { return l.sc.Err() }

type brokenReader struct{ r io.Reader }

func (b *brokenReader) Read(p []byte) (int, error) {
	n, err := b.r.Read(p)
	if err == io.EOF {
		err = errors.New("connexion coupée")
	}
	return n, err
}

func source() io.Reader { return &brokenReader{strings.NewReader("un\ndeux\n")} }

func main() {
	for line, err := range Lines(source()) {
		if err != nil {
			fmt.Println("erreur :", err)
			break
		}
		fmt.Println(line)
	}

	ls := NewLineScanner(source())
	for line := range ls.All() {
		fmt.Println(line)
	}
	if err := ls.Err(); err != nil { // l'oublier rendrait la coupure invisible
		fmt.Println("erreur :", err)
	}
}
```

Sortie :

```
un
deux
erreur : connexion coupée
un
deux
erreur : connexion coupée
```

### Itérateurs « pull »

Parfois, il faut tirer les valeurs une par une — par exemple pour avancer **deux** itérateurs
en parallèle et les fusionner. `iter.Pull` convertit un itérateur push en une paire de
fonctions :

```go
next, stop := iter.Pull(seq)
defer stop()            // à appeler dès qu'on n'ira pas jusqu'au bout : termine l'itérateur
v, ok := next()
```

C'est un outil rare et plus coûteux (il s'appuie sur une coroutine du runtime). Le
mentionner ici suffit ; on n'en aura besoin que ponctuellement.

#### Programme complet

```go
package main

import (
	"fmt"
	"iter"
	"slices"
)

func Letters() iter.Seq[string] {
	return func(yield func(string) bool) {
		defer fmt.Println("Letters libéré")
		for _, l := range []string{"a", "b", "c"} {
			if !yield(l) {
				return
			}
		}
	}
}

// Zip avance deux itérateurs au même pas : impossible avec deux range.
func Zip[A, B any](a iter.Seq[A], b iter.Seq[B]) iter.Seq2[A, B] {
	return func(yield func(A, B) bool) {
		next, stop := iter.Pull(b)
		defer stop()
		for va := range a {
			vb, ok := next()
			if !ok || !yield(va, vb) {
				return
			}
		}
	}
}

func main() {
	next, stop := iter.Pull(slices.Values([]int{10, 20}))
	fmt.Println(next())
	fmt.Println(next())
	fmt.Println(next()) // fini : zéro-valeur et false
	stop()              // sans danger, même après la fin

	for n, l := range Zip(slices.Values([]int{1, 2}), Letters()) {
		fmt.Println(n, l)
	}
}
```

Sortie :

```
10 true
20 true
0 false
1 a
2 b
Letters libéré
```

### Itérateurs à usage unique

La plupart des itérateurs peuvent être parcourus plusieurs fois (`slices.Values(s)` repart du
début). Mais un itérateur qui lit un `io.Reader` ne le peut pas : le flux est consommé. Un
itérateur à usage unique doit le **documenter**.

#### Programme complet

```go
package main

import (
	"bufio"
	"fmt"
	"io"
	"iter"
	"slices"
	"strings"
)

// Words produit les mots de r. Usage unique : le flux est consommé.
func Words(r io.Reader) iter.Seq[string] {
	sc := bufio.NewScanner(r)
	sc.Split(bufio.ScanWords)
	return func(yield func(string) bool) {
		for sc.Scan() {
			if !yield(sc.Text()) {
				return
			}
		}
	}
}

func count[V any](seq iter.Seq[V]) int {
	n := 0
	for range seq {
		n++
	}
	return n
}

func main() {
	again := slices.Values([]string{"a", "b"})
	fmt.Println(count(again), count(again)) // réutilisable

	once := Words(strings.NewReader("un deux trois"))
	fmt.Println(count(once), count(once)) // second parcours vide, sans erreur

	// Après un break, un usage unique REPREND où il s'était arrêté.
	w := Words(strings.NewReader("un deux trois"))
	for s := range w {
		fmt.Println("premier :", s)
		break
	}
	fmt.Println("reste :", slices.Collect(w))

	// Besoin de deux parcours ? Matérialiser.
	all := slices.Collect(Words(strings.NewReader("un deux trois")))
	fmt.Println(len(all), len(all))
}
```

Sortie :

```
2 2
3 0
premier : un
reste : [deux trois]
3 3
```

## Exemple

```go
package main

import (
	"bufio"
	"fmt"
	"io"
	"iter"
	"maps"
	"slices"
	"strings"
	"unicode"
)

// WordScanner itère sur les mots d'un flux. Usage unique : le flux est consommé.
// Après la boucle, Err() indique si la lecture a échoué.
type WordScanner struct {
	sc *bufio.Scanner
}

func NewWordScanner(r io.Reader) *WordScanner {
	sc := bufio.NewScanner(r)
	sc.Split(bufio.ScanWords)
	return &WordScanner{sc: sc}
}

// Words rend un itérateur sur les mots normalisés (minuscules, sans ponctuation en bord).
func (w *WordScanner) Words() iter.Seq[string] {
	return func(yield func(string) bool) {
		for w.sc.Scan() {
			word := strings.ToLower(strings.TrimFunc(w.sc.Text(), unicode.IsPunct))
			if word == "" {
				continue
			}
			if !yield(word) {
				return
			}
		}
	}
}

func (w *WordScanner) Err() error { return w.sc.Err() }

// Filter : un adaptateur générique d'itérateur.
func Filter[V any](seq iter.Seq[V], keep func(V) bool) iter.Seq[V] {
	return func(yield func(V) bool) {
		for v := range seq {
			if keep(v) && !yield(v) {
				return
			}
		}
	}
}

// Take arrête un itérateur après n éléments.
func Take[V any](seq iter.Seq[V], n int) iter.Seq[V] {
	return func(yield func(V) bool) {
		if n <= 0 {
			return
		}
		i := 0
		for v := range seq {
			if !yield(v) {
				return
			}
			i++
			if i == n {
				return
			}
		}
	}
}

const text = `Le chat dort. Le chien aboie, le chat s'éveille !
Un chat, deux chats ; le chien dort.`

func main() {
	ws := NewWordScanner(strings.NewReader(text))
	freq := map[string]int{}
	for w := range Filter(ws.Words(), func(s string) bool { return len(s) > 2 }) {
		freq[w]++
	}
	if err := ws.Err(); err != nil {
		fmt.Println("lecture :", err)
		return
	}

	// L'idiome : clés triées en une ligne.
	for _, k := range slices.Sorted(maps.Keys(freq)) {
		fmt.Printf("%-9s %d\n", k, freq[k])
	}

	// Les trois premiers mots seulement : l'itérateur s'arrête, rien n'est lu au-delà.
	first := slices.Collect(Take(NewWordScanner(strings.NewReader(text)).Words(), 3))
	fmt.Printf("%q\n", first)

	// Un Seq2 de la stdlib, à l'envers.
	for i, w := range slices.Backward(first) {
		fmt.Print(i, ":", w, " ")
	}
	fmt.Println()

	// SplitSeq : pas de slice intermédiaire.
	for line := range strings.SplitSeq(text, "\n") {
		fmt.Println(len(line), "octets")
	}
}
```

Sortie :

```
aboie     1
chat      3
chats     1
chien     2
deux      1
dort      2
s'éveille 1
["le" "chat" "dort"]
2:dort 1:chat 0:le 
50 octets
36 octets
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `Words() iter.Seq[string]` | La méthode rend une **fonction**. Rien n'est lu tant qu'on n'a pas commencé le `range`. |
| `if !yield(word) { return }` | Le contrat : arrêt immédiat quand le consommateur ne veut plus rien. |
| `Err()` après la boucle | Le style `bufio.Scanner`. Supprimer cette vérification ne provoquerait **aucune** erreur de compilation — c'est le défaut de ce style. |
| `Filter`, `Take` | Ils prennent un `Seq` et en rendent un : composition sans slice intermédiaire. |
| `Take` : `i == n` **après** `yield` | Si le test était avant, on lirait un élément de trop dans le flux. |
| `slices.Sorted(maps.Keys(freq))` | Sortie déterministe malgré l'ordre aléatoire des maps. |
| `s'éveille` | `TrimFunc` ne retire la ponctuation qu'**aux bords** : l'apostrophe interne reste. C'est la difficulté D2 du projet 1. |
| `50 octets` | `len` compte des octets ; `é` en vaut deux (niveau 1, leçon 8). |

## Erreurs fréquentes

1. **Ignorer le résultat de `yield`** → panique à l'exécution dès qu'un consommateur fait `break`.
2. **Deux variables sur un `Seq`** : refusé par le compilateur.
3. **Oublier `Err()`** dans le style scanner : l'erreur disparaît.
4. **Parcourir deux fois un itérateur à usage unique** : le second parcours est vide, sans erreur.
5. **Oublier `stop()`** après `iter.Pull` : fuite de ressources.
6. **Reconstruire `Map`/`Filter`/`Reduce`** pour tout : une boucle est souvent plus claire.
7. **Rendre un itérateur là où un slice suffit** : si la collection est petite et déjà en
   mémoire, `[]T` est plus simple et se parcourt autant de fois qu'on veut.

#### Programme complet

```go
package main

import (
	"fmt"
	"iter"
	"maps"
	"slices"
)

// 1. yield sans test : invisible jusqu'au premier break.
func Unsafe(xs []int) iter.Seq[int] {
	return func(yield func(int) bool) {
		for _, x := range xs {
			yield(x)
		}
	}
}

type Team struct{ members []string }

// 7. Petite collection déjà en mémoire : un slice suffit.
func (t Team) Members() []string { return slices.Clone(t.members) }

func firstOf(seq iter.Seq[int]) {
	defer func() {
		if r := recover(); r != nil {
			fmt.Println("panique :", r)
		}
	}()
	for x := range seq {
		fmt.Println("premier :", x)
		break
	}
}

func main() {
	firstOf(slices.Values([]int{1, 2}))
	firstOf(Unsafe([]int{1, 2}))

	// L'ordre d'une map reste aléatoire à travers un itérateur : trier.
	m := map[string]int{"b": 1, "a": 2}
	// keys := maps.Keys(m)[0] // ERREUR : cannot index maps.Keys(m)
	fmt.Println(slices.Sorted(maps.Keys(m)))

	fmt.Println(len(Team{[]string{"Ada", "Alan"}}.Members()))
}
```

Sortie :

```
premier : 1
premier : 1
panique : runtime error: range function continued iteration after function for loop body returned false
[a b]
2
```

## Bonnes pratiques Go

- Rendre un `iter.Seq` quand la collection est **grande**, **calculée à la volée**, ou quand le
  consommateur risque de s'arrêter tôt.
- Nommer les méthodes qui rendent un itérateur par ce qu'elles produisent : `All`, `Keys`,
  `Values`, `Lines`, `Words`, `Backward`.
- `slices.Collect` / `slices.Sorted` pour revenir à un slice quand on en a besoin.
- Documenter : usage unique ou non, et comment remontent les erreurs.
- Un `if !yield(v) { return }` à chaque appel, sans exception.

#### Programme complet

```go
package main

import (
	"fmt"
	"iter"
	"slices"
)

// Tree est un arbre binaire de recherche ; la zéro-valeur est vide.
type Tree struct{ root *node }

type node struct {
	v           int
	left, right *node
}

func (t *Tree) Insert(v int) {
	p := &t.root
	for *p != nil {
		if v < (*p).v {
			p = &(*p).left
		} else {
			p = &(*p).right
		}
	}
	*p = &node{v: v}
}

// All produit les valeurs en ordre croissant. Réutilisable ; ne peut pas échouer.
// Le parcours est calculé à la volée : aucun slice n'est construit.
func (t *Tree) All() iter.Seq[int] {
	return func(yield func(int) bool) { t.root.push(yield) }
}

// push rend false dès que le consommateur s'arrête : le signal remonte la récursion.
func (n *node) push(yield func(int) bool) bool {
	if n == nil {
		return true
	}
	return n.left.push(yield) && yield(n.v) && n.right.push(yield)
}

func main() {
	var t Tree
	for _, v := range []int{5, 2, 8, 1, 9} {
		t.Insert(v)
	}
	fmt.Println(slices.Collect(t.All()))
	for v := range t.All() {
		if v > 4 {
			fmt.Println("premier au-dessus de 4 :", v)
			break
		}
	}
}
```

Sortie :

```
[1 2 5 8 9]
premier au-dessus de 4 : 5
```

## Ce que je dois retenir

- `iter.Seq[V]` = `func(yield func(V) bool)` ; `iter.Seq2[K, V]` = `func(yield func(K, V) bool)`.
- `range` sur fonction : le **corps** de la boucle devient `yield`.
- Quand `yield` rend `false`, on s'arrête — sinon panique.
- `slices.Sorted(maps.Keys(m))` : clés triées en une ligne.
- `strings.SplitSeq`, `Lines`, `FieldsSeq` : itérer sans allouer de slice.
- Erreurs : `Seq2[V, error]` ou méthode `Err()` — choisir et documenter.

---

➡️ [Exercices](exercices.md)
