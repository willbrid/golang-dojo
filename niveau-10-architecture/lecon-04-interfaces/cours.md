# Leçon 4 — Interfaces bien conçues

> Les interfaces sont l'outil d'architecture principal de Go : elles découplent un consommateur de ses
> dépendances. Mal utilisées, elles produisent l'inverse — une interface par struct, déclarée « au cas
> où », de quinze méthodes, que chaque test doit simuler en entier. La règle Go tient en une phrase,
> répétée depuis N2 L4 : **l'interface appartient à celui qui l'utilise, et elle est petite**. Cette leçon
> en tire toutes les conséquences pour l'architecture.

## Objectifs

1. Déclarer les interfaces du côté du **consommateur**, avec les seules méthodes qu'il appelle.
2. Appliquer « accepter des interfaces, rendre des structs ».
3. Découvrir les interfaces quand le besoin apparaît, au lieu de les prévoir.
4. Écrire des faux minimaux, dont l'adaptateur fonction (`HandlerFunc`).
5. Reconnaître la pollution par les interfaces et le piège du faux partiel par embarquement.

## Explication

### Côté consommateur, et petite

Dans d'autres langages, une classe **déclare** les interfaces qu'elle implémente : l'interface est
écrite par le fournisseur, souvent avec toutes ses méthodes. En Go, l'implémentation est **implicite** :
un type satisfait toute interface dont il a les méthodes, sans le savoir. Conséquence : c'est le
**consommateur** qui déclare ce dont **il** a besoin.

```go
// à côté de RemindOverdue, et non à côté de Store :
type overdueLister interface {
	Overdue(ctx context.Context, now time.Time) ([]Loan, error)
}
```

Bénéfices :

- l'interface dit **exactement** ce que la fonction utilise : sa signature documente sa dépendance ;
- un faux de test implémente **une** méthode, pas quinze ;
- le fournisseur (`Store`) peut gagner des méthodes sans casser personne ;
- le consommateur n'importe pas le paquet du fournisseur pour l'interface : pas de dépendance vers la
  technologie (leçon 1).

La bibliothèque standard en est l'illustration : `io.Reader` (une méthode), `io.Writer` (une),
`fmt.Stringer` (une), `sort.Interface` (trois), `http.Handler` (une). Les interfaces plus grandes s'y
**composent** à partir des petites (`io.ReadWriteCloser`).

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"io"
	"strings"
)

// Le fournisseur : une struct, trois méthodes, aucune interface. Il ignore qui l'utilise.
type Catalog struct{ titles map[string]string }

func (c *Catalog) Title(isbn string) (string, bool) { t, ok := c.titles[isbn]; return t, ok }
func (c *Catalog) Add(isbn, title string)           { c.titles[isbn] = title }
func (c *Catalog) Len() int                         { return len(c.titles) }

// Un premier consommateur : il lit un titre, rien d'autre. Sa signature le garantit.
type titler interface {
	Title(isbn string) (string, bool)
}

func Label(t titler, isbn string) string {
	if title, ok := t.Title(isbn); ok {
		return isbn + " « " + title + " »"
	}
	return isbn + " (inconnu)"
}

// Un second : il n'écrit que. Il pourrait remplir n'importe quoi.
type adder interface{ Add(isbn, title string) }

func Import(a adder, r io.Reader) error {
	b, err := io.ReadAll(r) // io.Reader : la petite interface la plus utilisée de la bibliothèque standard
	if err != nil {
		return err
	}
	for line := range strings.Lines(string(b)) {
		isbn, title, ok := strings.Cut(strings.TrimSpace(line), ";")
		if !ok {
			return errors.New("ligne invalide : " + line)
		}
		a.Add(isbn, title)
	}
	return nil
}

// Composer quand une fonction a réellement besoin des deux.
type titleAdder interface {
	titler
	adder
}

func AddIfMissing(c titleAdder, isbn, title string) bool {
	if _, ok := c.Title(isbn); ok {
		return false
	}
	c.Add(isbn, title)
	return true
}

func main() {
	c := &Catalog{titles: map[string]string{}}
	fmt.Println(Import(c, strings.NewReader("1;Nana\n2;Germinal\n")))
	fmt.Println(Label(c, "1"), "|", Label(c, "9"))
	fmt.Println(AddIfMissing(c, "1", "Autre"), AddIfMissing(c, "3", "La Curée"), c.Len())
	// var t titler = c; t.Add("4", "x") // ERREUR : t.Add undefined (type titler has no field or method Add)
}
```

Sortie :

```
<nil>
1 « Nana » | 9 (inconnu)
false true 3
```

### Accepter des interfaces, rendre des structs

- **En paramètre**, une interface : la fonction accepte toute implémentation (le vrai stockage, un faux,
  un cache devant le stockage).
- **En retour**, une struct concrète : `NewStore` rend `*Store`. L'appelant dispose de **toutes** les
  méthodes, et décide lui-même de la petite interface par laquelle il la passera ailleurs. Rendre une
  interface (`func NewStore() StoreInterface`) cache des méthodes, empêche d'en ajouter sans casser les
  implémentations tierces, et force un `StoreInterface` côté fournisseur.

Exceptions légitimes au retour d'interface : `error` ; une fabrique qui choisit **réellement** entre
plusieurs implémentations (`net.Dial` rend un `net.Conn` : TCP, UDP ou socket Unix selon son premier
argument) ; masquer volontairement une implémentation interchangeable (`crypto/sha256.New` rend un
`hash.Hash`).

#### Programme complet

```go
package main

import (
	"bytes"
	"fmt"
	"hash"
	"hash/fnv"
	"io"
	"strings"
)

// Rend une struct : l'appelant voit Total ET Write.
type CountingWriter struct {
	w     io.Writer // accepte une interface : fichier, tampon, connexion…
	total int
}

func NewCountingWriter(w io.Writer) *CountingWriter { return &CountingWriter{w: w} }

func (c *CountingWriter) Write(p []byte) (int, error) {
	n, err := c.w.Write(p)
	c.total += n
	return n, err
}
func (c *CountingWriter) Total() int { return c.total }

// Rend une interface sans raison : Total existe toujours, mais n'est plus accessible.
func NewHidden(w io.Writer) io.Writer { return NewCountingWriter(w) }

// Fabrique légitime : le type rendu dépend vraiment de l'argument.
func newHash(bits int) (hash.Hash, error) {
	switch bits {
	case 32:
		return fnv.New32a(), nil
	case 64:
		return fnv.New64a(), nil
	default:
		return nil, fmt.Errorf("%d bits : non géré", bits)
	}
}

func main() {
	var buf bytes.Buffer
	cw := NewCountingWriter(&buf)
	io.Copy(cw, strings.NewReader("La Peste")) // io.Copy ne demande qu'un io.Writer
	fmt.Fprintf(cw, " (%d)", 1947)
	fmt.Println(cw.Total(), buf.String())

	h := NewHidden(&buf)
	fmt.Fprint(h, "!")
	// h.Total() // ERREUR : h.Total undefined (type io.Writer has no field or method Total)
	fmt.Println(h.(*CountingWriter).Total(), "(au prix d'une assertion de type)")

	for _, bits := range []int{32, 64, 7} {
		d, err := newHash(bits)
		if err != nil {
			fmt.Println(err)
			continue
		}
		fmt.Printf("%T, %d octets\n", d, d.Size())
	}
}
```

Sortie :

```
15 La Peste (1947)
1 (au prix d'une assertion de type)
*fnv.sum32a, 4 octets
*fnv.sum64a, 8 octets
7 bits : non géré
```

### Découvrir, ne pas prévoir

On n'écrit pas d'interface pour un type qui n'a qu'une implémentation **et** aucun besoin de
substitution. On l'extrait au moment où le besoin apparaît : un test qui veut un faux, une deuxième
implémentation, un découplage entre paquets. En Go, extraire une interface après coup est trivial (le type
existant la satisfait déjà, implicitement) : il n'y a aucune raison de la prévoir.

Signes de **pollution par les interfaces** :

- une interface par struct, avec les mêmes méthodes, souvent nommée `IStore` ou `StoreInterface` ;
- des interfaces déclarées dans le paquet du fournisseur « pour que les autres puissent mocker » ;
- des interfaces de dix méthodes dont chaque consommateur n'utilise que deux ;
- des faux de test générés de 300 lignes pour simuler ces interfaces.

Un type écrit sans interface. Le jour où un second besoin apparaît, on ajoute l'interface **à côté du consommateur** : ni le type existant ni ses utilisateurs ne changent.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

// JOUR 1 : une struct, utilisée directement. Aucune interface.
type EmailSender struct{ from string }

func (e EmailSender) Send(to, msg string) error {
	fmt.Printf("  courriel de %s à %s : %s\n", e.from, to, msg)
	return nil
}

// JOUR 90 : il faut aussi des SMS. L'interface naît ici, avec ce que les deux ont VRAIMENT en commun.
type SMSSender struct{ credit int }

func (s *SMSSender) Send(to, msg string) error {
	if s.credit == 0 {
		return errors.New("crédit SMS épuisé")
	}
	s.credit--
	fmt.Printf("  SMS à %s : %s\n", to, msg)
	return nil
}

type sender interface{ Send(to, msg string) error }

// notifyAll essaie chaque moyen dans l'ordre, jusqu'au premier qui marche.
func notifyAll(to, msg string, senders ...sender) error {
	var errs []error
	for _, s := range senders {
		err := s.Send(to, msg)
		if err == nil {
			return nil
		}
		errs = append(errs, err)
	}
	return errors.Join(errs...)
}

func main() {
	mail := EmailSender{"biblio@example.org"} // inchangé depuis le jour 1
	sms := &SMSSender{credit: 1}
	for range 2 {
		fmt.Println(notifyAll("ada", "retard", sms, mail))
	}
	fmt.Println(notifyAll("bob", "retard", sms))
}
```

Sortie :

```
  SMS à ada : retard
<nil>
  courriel de biblio@example.org à ada : retard
<nil>
crédit SMS épuisé
```

### Des faux minimaux

Pour une interface d'une méthode, l'**adaptateur fonction** donne un faux en une ligne, comme
`http.HandlerFunc` pour `http.Handler` :

```go
type overdueFunc func(context.Context, time.Time) ([]Loan, error)

func (f overdueFunc) Overdue(ctx context.Context, now time.Time) ([]Loan, error) { return f(ctx, now) }
```

Pour plusieurs méthodes, une petite struct avec des champs (N5 L3).

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"net/http"
	"net/http/httptest"
	"time"
)

type rateSource interface {
	Rate(day time.Time) (float64, error)
}

func Penalty(src rateSource, due, now time.Time) (float64, error) {
	if !now.After(due) {
		return 0, nil
	}
	r, err := src.Rate(now)
	if err != nil {
		return 0, fmt.Errorf("tarif : %w", err)
	}
	return r * float64(int(now.Sub(due).Hours()/24)+1), nil
}

// 1. L'adaptateur fonction : une méthode, donc un type fonction.
type rateFunc func(time.Time) (float64, error)

func (f rateFunc) Rate(d time.Time) (float64, error) { return f(d) }

// 2. Plusieurs méthodes : une struct à champs fonctions, dont les absents ont un défaut SÛR.
type mailbox interface {
	Send(to, msg string) error
	Unread(to string) int
}
type fakeMailbox struct {
	SendFunc func(to, msg string) error
	sent     []string
}

func (f *fakeMailbox) Send(to, msg string) error {
	f.sent = append(f.sent, to)
	if f.SendFunc != nil {
		return f.SendFunc(to, msg)
	}
	return nil
}
func (f *fakeMailbox) Unread(string) int { return len(f.sent) }

func main() {
	due := time.Date(2026, 3, 1, 0, 0, 0, 0, time.UTC)
	fixed := rateFunc(func(time.Time) (float64, error) { return 0.25, nil })
	fmt.Println(Penalty(fixed, due, due.Add(50*time.Hour)))
	down := rateFunc(func(time.Time) (float64, error) { return 0, errors.New("service indisponible") })
	fmt.Println(Penalty(down, due, due.Add(time.Hour)))
	fmt.Println(Penalty(nil, due, due)) // à l'heure : la source n'est même pas consultée

	fb := &fakeMailbox{}
	var mb mailbox = fb
	fmt.Println(mb.Send("ada", "x"), mb.Unread("ada"), fb.sent)

	// Le même patron, dans net/http.
	var h http.Handler = http.HandlerFunc(func(w http.ResponseWriter, _ *http.Request) { w.WriteHeader(http.StatusTeapot) })
	rec := httptest.NewRecorder()
	h.ServeHTTP(rec, httptest.NewRequest("GET", "/", nil))
	fmt.Println(rec.Code)
}
```

Sortie :

```
0.75 <nil>
0 tarif : service indisponible
0 <nil>
<nil> 1 [ada]
418
```

### Le piège du faux partiel

Avec une grosse interface, il est tentant d'**embarquer** l'interface dans le faux et de ne redéfinir que
la méthode utile :

```go
type partialFake struct{ FatStore } // l'interface embarquée vaut nil
```

Ça compile, et ça passe… jusqu'au jour où le code testé appelle une autre méthode : déréférencement de
pointeur nil, **panique** en plein test, loin de la cause (mesuré dans l'exemple). C'est le symptôme d'une
interface trop grosse : la vraie correction est de la réduire, pas de la simuler partiellement.

Quand la grosse interface vient d'un paquet qu'on ne peut pas modifier, on définit la petite chez soi : la grosse valeur la satisfait déjà.

#### Programme complet

```go
package main

import "fmt"

// Imposée par un paquet extérieur.
type BigAPI interface {
	User(id int) (string, error)
	Delete(id int) error
	Search(q string) ([]int, error)
}

type partial struct{ BigAPI } // nil

func (partial) User(int) (string, error) { return "ada", nil }

// AVANT : la signature ment, Greeting dit avoir besoin de tout.
func GreetingBig(api BigAPI, id int) (string, error) {
	name, err := api.User(id)
	if err != nil {
		return "", err
	}
	ids, err := api.Search(name) // ajouté un an plus tard : tous les faux partiels explosent
	return fmt.Sprintf("bonjour %s (%d homonyme)", name, len(ids)), err
}

// APRÈS : ce dont on a besoin, et le compilateur le fait respecter dans les faux.
type directory interface {
	User(id int) (string, error)
	Search(q string) ([]int, error)
}

func Greeting(d directory, id int) (string, error) {
	name, err := d.User(id)
	if err != nil {
		return "", err
	}
	ids, err := d.Search(name)
	return fmt.Sprintf("bonjour %s (%d homonyme)", name, len(ids)), err
}

type onlyUser struct{}

func (onlyUser) User(int) (string, error) { return "ada", nil }

type fake struct{ onlyUser }

func (fake) Search(string) ([]int, error) { return []int{4}, nil }

func main() {
	func() {
		defer func() { fmt.Println("à l'exécution :", recover()) }()
		GreetingBig(partial{}, 1)
	}()
	// Greeting(onlyUser{}, 1) // ERREUR : onlyUser does not implement directory (missing method Search)
	fmt.Println(Greeting(fake{}, 1))

	var api BigAPI        // la vraie implémentation, d'où qu'elle vienne…
	var _ directory = api // …satisfait la petite interface sans adaptation : BigAPI a toutes ses méthodes
}
```

Sortie :

```
à l'exécution : runtime error: invalid memory address or nil pointer dereference
bonjour ada (1 homonyme) <nil>
```

### Vérifier à la compilation

```go
var _ overdueLister = (*Store)(nil)
```

Cette ligne ne fait rien à l'exécution, mais échoue à la **compilation** si `*Store` cesse de satisfaire
l'interface (méthode renommée, signature changée). Utile quand la conformité n'est vérifiée nulle part
ailleurs (un type utilisé seulement par réflexion, ou par un autre module).

Le cas où cette ligne est précieuse : les méthodes **facultatives**, cherchées par assertion de type. Si la signature est fausse, rien n'échoue ; le comportement attendu n'a simplement pas lieu.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"fmt"
)

type Price int // centimes

// MarshalJSON a la bonne signature : encoding/json la trouve.
func (p Price) MarshalJSON() ([]byte, error) { return fmt.Appendf(nil, `"%d.%02d"`, p/100, p%100), nil }

type Weight int

// Presque la bonne méthode : MarshalJson n'est pas MarshalJSON. Aucune erreur, aucun effet.
func (w Weight) MarshalJson() ([]byte, error) { return fmt.Appendf(nil, `"%d g"`, w), nil }

var _ json.Marshaler = Price(0)

// var _ json.Marshaler = Weight(0) // ERREUR : (missing method MarshalJSON)

// Avec un récepteur pointeur, c'est le pointeur qu'il faut vérifier.
type Counter struct{ n int }

func (c *Counter) String() string { return fmt.Sprint("n=", c.n) }

var _ fmt.Stringer = (*Counter)(nil) // un nil typé : rien n'est alloué

func main() {
	b, err := json.Marshal(map[string]any{"price": Price(850), "weight": Weight(300)})
	fmt.Println(string(b), err)
	fmt.Println(&Counter{3}, Counter{3}) // Counter{3} n'a pas String : format par défaut
}
```

Sortie :

```
{"price":"8.50","weight":300} <nil>
n=3 {3}
```

### Quand ne pas le faire

- **Pas d'interface du tout** quand il n'y a qu'une implémentation, aucun test qui veuille la remplacer
  et aucune frontière de paquet à découpler : appeler la struct.
- **Pas une interface par consommateur** si dix fonctions d'un même paquet ont besoin des mêmes trois
  méthodes : une interface partagée **dans ce paquet** suffit.
- **Pas d'interface pour une fonction pure** ou un calcul : on ne le remplace jamais en test.

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
	"strings"
)

// Un calcul : une fonction. « type ScoreCalculator interface{ Score(…) } » n'aurait qu'une implémentation.
func Score(title, query string) int {
	return strings.Count(strings.ToLower(title), strings.ToLower(query))
}

// Une struct sans substitut possible ni souhaité : on l'utilise telle quelle, même dans les tests.
type Index struct{ titles []string }

func (x *Index) Add(t string) { x.titles = append(x.titles, t) }

func (x *Index) Search(q string) []string {
	var out []string
	for _, t := range x.titles {
		if Score(t, q) > 0 {
			out = append(out, t)
		}
	}
	slices.SortStableFunc(out, func(a, b string) int { return Score(b, q) - Score(a, q) })
	return out
}

type Library struct{ index *Index } // pas de « Indexer » : la vraie Index est rapide et sans effet extérieur

func (l *Library) Find(q string) string { return strings.Join(l.index.Search(q), ", ") }

func main() {
	x := &Index{}
	for _, t := range []string{"Vol de nuit", "Nana", "Nuit et nuit"} {
		x.Add(t)
	}
	fmt.Println((&Library{x}).Find("nuit"))
}
```

Sortie :

```
Nuit et nuit, Vol de nuit
```

## Exemple

Un stockage concret, deux consommateurs qui déclarent chacun leur petite interface, un faux en une ligne,
et le contre-exemple du faux partiel.

```go
package main

import (
	"context"
	"fmt"
	"slices"
	"strings"
	"time"
)

type Loan struct {
	Member, Book string
	Due          time.Time
}

// --- Le fournisseur : une struct CONCRÈTE, avec toutes ses méthodes. Pas d'interface ici. ---

type Store struct{ loans []Loan }

func NewStore(loans ...Loan) *Store { return &Store{loans: loans} } // rend une struct

func (s *Store) Overdue(_ context.Context, now time.Time) ([]Loan, error) {
	var out []Loan
	for _, l := range s.loans {
		if now.After(l.Due) {
			out = append(out, l)
		}
	}
	return out, nil
}

func (s *Store) CountByMember(_ context.Context) (map[string]int, error) {
	m := map[string]int{}
	for _, l := range s.loans {
		m[l.Member]++
	}
	return m, nil
}

func (s *Store) Add(_ context.Context, l Loan) error { s.loans = append(s.loans, l); return nil }

// … imaginer ici une dizaine d'autres méthodes (Remove, Renew, History, Search…).

// --- Les consommateurs : chacun déclare la PETITE interface dont il a besoin. ---

// overdueLister : une méthode. Déclarée à côté de son unique utilisateur, non exportée.
type overdueLister interface {
	Overdue(ctx context.Context, now time.Time) ([]Loan, error)
}

// RemindOverdue n'a besoin que de lister les retards, et d'envoyer un message.
func RemindOverdue(ctx context.Context, src overdueLister, now time.Time, send func(to, msg string)) error {
	loans, err := src.Overdue(ctx, now)
	if err != nil {
		return err
	}
	for _, l := range loans {
		days := int(now.Sub(l.Due).Hours() / 24)
		send(l.Member, fmt.Sprintf("« %s » a %d jour(s) de retard", l.Book, days))
	}
	return nil
}

type loanCounter interface {
	CountByMember(ctx context.Context) (map[string]int, error)
}

func Report(ctx context.Context, src loanCounter) (string, error) {
	counts, err := src.CountByMember(ctx)
	if err != nil {
		return "", err
	}
	members := make([]string, 0, len(counts))
	for m := range counts {
		members = append(members, m)
	}
	slices.Sort(members)
	parts := make([]string, len(members))
	for i, m := range members {
		parts[i] = fmt.Sprintf("%s=%d", m, counts[m])
	}
	return strings.Join(parts, " "), nil
}

// Vérification à la compilation : *Store satisfait bien les deux interfaces.
var (
	_ overdueLister = (*Store)(nil)
	_ loanCounter   = (*Store)(nil)
)

// Un faux en une ligne : un type fonction qui satisfait l'interface (comme http.HandlerFunc).
type overdueFunc func(context.Context, time.Time) ([]Loan, error)

func (f overdueFunc) Overdue(ctx context.Context, now time.Time) ([]Loan, error) { return f(ctx, now) }

// --- Le contre-exemple : une grosse interface, et le faux « partiel » par embarquement. ---

type FatStore interface {
	Overdue(ctx context.Context, now time.Time) ([]Loan, error)
	CountByMember(ctx context.Context) (map[string]int, error)
	Add(ctx context.Context, l Loan) error
	// … et dix autres
}

type partialFake struct {
	FatStore // embarqué, NIL : seules les méthodes redéfinies existent vraiment
}

func (partialFake) Overdue(context.Context, time.Time) ([]Loan, error) { return nil, nil }

func main() {
	ctx := context.Background()
	day := func(d int) time.Time { return time.Date(2026, 3, d, 12, 0, 0, 0, time.UTC) }
	store := NewStore(
		Loan{"ada", "La Peste", day(1)},
		Loan{"bob", "Vol de nuit", day(10)},
		Loan{"ada", "L'Étranger", day(20)},
	)
	now := day(12)
	send := func(to, msg string) { fmt.Printf("  à %s : %s\n", to, msg) }

	fmt.Println("rappels (vrai stockage) :")
	RemindOverdue(ctx, store, now, send)

	fmt.Println("rappels (faux en une ligne) :")
	fake := overdueFunc(func(context.Context, time.Time) ([]Loan, error) {
		return []Loan{{"zoé", "Test", day(11)}}, nil
	})
	RemindOverdue(ctx, fake, now, send)

	r, _ := Report(ctx, store)
	fmt.Println("rapport :", r)

	// Le faux partiel compile, et passe tant qu'on n'appelle que ce qu'il redéfinit…
	var fat FatStore = partialFake{}
	_, err := fat.Overdue(ctx, now)
	fmt.Println("faux partiel, Overdue :", err)
	func() {
		defer func() { fmt.Println("faux partiel, CountByMember : panique :", recover()) }()
		fat.CountByMember(ctx)
	}()
}
```

Sortie :

```
rappels (vrai stockage) :
  à ada : « La Peste » a 11 jour(s) de retard
  à bob : « Vol de nuit » a 2 jour(s) de retard
rappels (faux en une ligne) :
  à zoé : « Test » a 1 jour(s) de retard
rapport : ada=2 bob=1
faux partiel, Overdue : <nil>
faux partiel, CountByMember : panique : runtime error: invalid memory address or nil pointer dereference
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `NewStore` rend `*Store` | Le fournisseur ne déclare aucune interface ; il rend une struct. |
| `overdueLister`, `loanCounter` | Une méthode chacune, déclarées à côté de leur utilisateur, non exportées. |
| `RemindOverdue(ctx, src overdueLister, …)` | Accepte le vrai stockage **et** le faux, sans le savoir. |
| `send func(to, msg string)` | Une dépendance d'une seule opération : une fonction suffit, même pas besoin d'interface. |
| `var _ overdueLister = (*Store)(nil)` | Vérification de conformité à la compilation. |
| `overdueFunc` | L'adaptateur fonction : un faux en une ligne. |
| `FatStore` + `partialFake` | La grosse interface et son faux partiel : `Overdue` marche, `CountByMember` panique. |

## Erreurs fréquentes

1. **Déclarer l'interface chez le fournisseur**, avec toutes ses méthodes.
2. **Une interface par struct**, nommée `IStore` ou `StoreInterface`.
3. **Rendre une interface** depuis un constructeur sans raison.
4. **Prévoir des interfaces** pour des types sans seconde implémentation ni besoin de test.
5. **Des faux partiels par embarquement** : paniques en test loin de la cause.
6. **Des interfaces de dix méthodes** dont chaque consommateur utilise deux.
7. **Oublier qu'une fonction suffit** pour une dépendance d'une seule opération.

Deux conséquences d'une interface rendue par un constructeur (erreur 3) : la valeur nil qui n'est pas nil (N2 L4), et la méthode facultative qui disparaît.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

type Store interface{ Get(k string) string }

type fileStore struct{ path string }

func (f *fileStore) Get(k string) string { return f.path + "/" + k }
func (f *fileStore) Flush() error        { return nil }

// FAUTE : variable concrète nil, rendue comme interface. L'appelant qui teste « s != nil » se trompe.
func openBad(path string) Store {
	var s *fileStore
	if path != "" {
		s = &fileStore{path}
	}
	return s
}

// CORRIGÉ : la struct, et une erreur pour dire l'échec.
func open(path string) (*fileStore, error) {
	if path == "" {
		return nil, errors.New("chemin vide")
	}
	return &fileStore{path}, nil
}

func main() {
	s := openBad("")
	fmt.Println("s == nil :", s == nil)
	func() {
		defer func() { fmt.Println("s.Get :", recover() != nil, "(panique)") }()
		s.Get("a")
	}()

	fs, err := open("")
	fmt.Println(fs == nil, err)
	fs, _ = open("/data")
	fmt.Println(fs.Get("a"), fs.Flush()) // Flush est accessible ; il ne l'est pas sur un Store
	// openBad("/data").Flush() // ERREUR : openBad("/data").Flush undefined (type Store has no field or method Flush)
}
```

Sortie :

```
s == nil : false
s.Get : true (panique)
true chemin vide
/data/a <nil>
```

## Bonnes pratiques Go

- L'interface est déclarée par le consommateur, avec les méthodes qu'il appelle.
- Une à trois méthodes ; composer les interfaces plus grandes à partir des petites.
- Paramètres : interfaces ; retours : structs (sauf `error` et vraies fabriques).
- Extraire une interface au moment où un besoin réel apparaît.
- Adaptateur fonction pour les interfaces d'une méthode ; petites structs sinon.
- `var _ I = (*T)(nil)` quand la conformité n'est vérifiée nulle part ailleurs.

Tout ensemble : une dépendance d'une opération (une fonction), une petite interface côté consommateur, une composition, une struct rendue.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"strings"
)

type getter interface {
	Get(key string) (string, error)
}
type setter interface{ Set(key, value string) error }
type getSetter interface {
	getter
	setter
}

// Memory est concrète, et ne sait rien des interfaces ci-dessus.
type Memory struct{ m map[string]string }

var ErrMissing = errors.New("clé absente")

func NewMemory() *Memory { return &Memory{m: map[string]string{}} }

func (s *Memory) Get(k string) (string, error) {
	v, ok := s.m[k]
	if !ok {
		return "", fmt.Errorf("%q : %w", k, ErrMissing)
	}
	return v, nil
}
func (s *Memory) Set(k, v string) error { s.m[k] = v; return nil }

// Show ne lit que : getter. Sans import d'un stockage, sans droit d'écrire.
func Show(g getter, keys ...string) string {
	var parts []string
	for _, k := range keys {
		v, err := g.Get(k)
		if errors.Is(err, ErrMissing) {
			v = "?"
		} else if err != nil {
			v = "erreur"
		}
		parts = append(parts, k+"="+v)
	}
	return strings.Join(parts, " ")
}

// Rewrite a besoin des deux opérations, et d'une transformation : une simple fonction.
func Rewrite(s getSetter, key string, f func(string) string) error {
	v, err := s.Get(key)
	if err != nil {
		return err
	}
	return s.Set(key, f(v))
}

func main() {
	m := NewMemory()
	fmt.Println(m.Set("livre", "nana"), Rewrite(m, "livre", strings.ToUpper), Rewrite(m, "auteur", strings.ToUpper))
	fmt.Println(Show(m, "livre", "auteur"))
}
```

Sortie :

```
<nil> <nil> "auteur" : clé absente
livre=NANA auteur=?
```

## Ce que je dois retenir

- L'implémentation est implicite : c'est le consommateur qui déclare l'interface.
- Petite = facile à implémenter, à simuler, à comprendre.
- Accepter des interfaces, rendre des structs.
- Découvrir les interfaces, ne pas les prévoir.
- Le faux partiel par embarquement est le symptôme d'une interface trop grosse.

---

➡️ [Exercices](exercices.md)
