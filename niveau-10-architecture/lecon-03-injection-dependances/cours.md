# Leçon 3 — Injection de dépendances

> « Injection de dépendances » évoque, dans d'autres écosystèmes, des conteneurs, des annotations et de
> la magie au démarrage. En Go, c'est beaucoup plus simple : **chaque composant reçoit ce dont il a
> besoin par son constructeur**, et **un seul endroit**, `main`, construit le graphe. Pas de framework,
> pas de réflexion, et le compilateur vérifie tout. Cette leçon montre ce style, ses deux outils (le
> constructeur et les options fonctionnelles), et un `main` qui se teste.

## Objectifs

1. Passer toutes les dépendances par les constructeurs, sans état global ni `init` à effets de bord.
2. Faire de `main` la **racine de composition** : le seul endroit qui connaît le graphe entier.
3. Écrire un `run(ctx, args, getenv, stdout…) error` testable, et un `main` de trois lignes.
4. Utiliser les **options fonctionnelles** pour les réglages facultatifs.
5. Fermer les ressources dans le bon ordre.
6. Savoir ce qu'apporte un outil comme `wire`, et pourquoi on s'en passe le plus souvent.

## Explication

### Une dépendance = un paramètre de constructeur

```go
func NewService(s *Store, n *Notifier, now Clock) *Service
```

Le service ne crée **rien** : ni connexion, ni client, ni horloge. Il les reçoit. Conséquences :

- en test, on lui passe des faux (N5 L3) ou une horloge fixe ;
- ses dépendances sont **visibles** dans sa signature : un constructeur à neuf paramètres est un signal
  que le composant en fait trop ;
- aucun ordre d'initialisation caché : le compilateur refuse d'appeler `NewService` sans un `*Store`.

Ce qu'on évite par là :

- les **variables globales** (`var DB *sql.DB`) que n'importe quel paquet modifie et que les tests
  partagent ;
- les **`init()` à effets de bord** (ouvrir une connexion, lire l'environnement, lancer une goroutine) :
  ils s'exécutent dès que le paquet est importé, avant `main`, dans un ordre fixé par le graphe des imports
  et invisible dans le code, y compris pendant `go test` ;
- les **singletons** et « localisateurs de services » (`registry.Get("db")`) : la dépendance existe, mais
  elle est cachée.

Le même service, avec sa dépendance cachée puis visible.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"time"
)

// CACHÉ : une variable globale et l'horloge. NewGreeterHidden() ne dit rien de tout cela.
var motto = "bonne lecture"

type GreeterHidden struct{}

func NewGreeterHidden() *GreeterHidden { return &GreeterHidden{} }
func (g *GreeterHidden) Greet(name string) string {
	return fmt.Sprintf("%s, il est %d h : %s", name, time.Now().Hour(), motto)
}

// VISIBLE : la signature énumère tout ce dont le composant a besoin.
type Clock func() time.Time

type Greeter struct {
	now   Clock
	motto string
}

func NewGreeter(now Clock, motto string) *Greeter {
	if now == nil {
		panic("NewGreeter : horloge nil") // erreur de programmation : la signaler tout de suite
	}
	return &Greeter{now: now, motto: motto}
}

func (g *Greeter) Greet(name string) string {
	return fmt.Sprintf("%s, il est %d h : %s", name, g.now().Hour(), g.motto)
}

func main() {
	hidden := NewGreeterHidden()
	motto = "attention à la marche" // n'importe quel code peut faire cela, y compris un autre test
	fmt.Println("dépendance globale modifiée à distance :", strings.HasSuffix(hidden.Greet("ada"), "marche"))

	at9 := func() time.Time { return time.Date(2026, 3, 1, 9, 0, 0, 0, time.UTC) }
	a, b := NewGreeter(at9, "bonne lecture"), NewGreeter(at9, "à bientôt")
	fmt.Println(a.Greet("ada")) // deux instances, deux réglages, aucun partage
	fmt.Println(b.Greet("bob"))
	// NewGreeter("bonjour") // ERREUR : not enough arguments in call to NewGreeter
	_ = NewGreeter(time.Now, "en production")
}
```

Sortie :

```
dépendance globale modifiée à distance : true
ada, il est 9 h : bonne lecture
bob, il est 9 h : à bientôt
```

### La racine de composition

`main` (ici, `run`) est le **seul** endroit qui :

1. lit la configuration (environnement, arguments) ;
2. ouvre les ressources (base, clients) ;
3. construit chaque composant avec ses dépendances, des feuilles vers la racine ;
4. lance le programme (serveur HTTP, commande) ;
5. ferme tout, dans l'ordre **inverse** de l'ouverture (`defer`, N2 L7).

Le reste du code ne connaît que ses dépendances directes. Quand le graphe change (un cache devant le
stockage, un autre notificateur), seule la racine change.

Un graphe à trois étages. Chaque constructeur annonce ce qu'il fait, pour rendre visibles l'ordre de construction et l'ordre de fermeture.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

type DB struct{ name string }

func OpenDB(name string) (*DB, error) {
	if name == "" {
		return nil, errors.New("nom de base vide")
	}
	fmt.Println("  + base", name)
	return &DB{name}, nil
}
func (d *DB) Close() error { fmt.Println("  - base"); return nil }

type Mailer struct{ host string }

func DialMailer(host string) (*Mailer, error) {
	if host == "injoignable" {
		return nil, fmt.Errorf("courrier : %s", host)
	}
	fmt.Println("  + courrier", host)
	return &Mailer{host}, nil
}
func (m *Mailer) Close() error { fmt.Println("  - courrier"); return nil }

type Loans struct{ db *DB }

func NewLoans(db *DB) *Loans { return &Loans{db} } // pas d'erreur, rien à fermer : un simple assemblage

type App struct {
	loans *Loans
	mail  *Mailer
}

func NewApp(l *Loans, m *Mailer) *App { return &App{l, m} }
func (a *App) Run() error             { fmt.Println("  = au travail"); return nil }

type Config struct{ DB, Mail string }

// compose : des feuilles (sans dépendance) vers la racine. Le seul endroit qui connaît tout le monde.
func compose(c Config) error {
	db, err := OpenDB(c.DB)
	if err != nil {
		return err
	}
	defer db.Close()
	mail, err := DialMailer(c.Mail)
	if err != nil {
		return err // db est tout de même fermée
	}
	defer mail.Close()
	return NewApp(NewLoans(db), mail).Run()
}

func main() {
	for _, c := range []Config{{"biblio", "smtp.local"}, {"biblio", "injoignable"}, {}} {
		fmt.Printf("%+v\n", c)
		fmt.Println("  résultat :", compose(c))
	}
}
```

Sortie :

```
{DB:biblio Mail:smtp.local}
  + base biblio
  + courrier smtp.local
  = au travail
  - courrier
  - base
  résultat : <nil>
{DB:biblio Mail:injoignable}
  + base biblio
  - base
  résultat : courrier : injoignable
{DB: Mail:}
  résultat : nom de base vide
```

### `main` testable : la fonction `run`

```go
func main() {
	if err := run(context.Background(), os.Args[1:], os.Getenv, os.Stdout, time.Now); err != nil {
		fmt.Fprintln(os.Stderr, "erreur :", err)
		os.Exit(1)
	}
}
```

`run` reçoit **tout ce que `main` lirait dans le monde extérieur** : arguments, environnement (une
fonction, pas `os.Getenv` en dur), sorties, horloge, contexte (annulé par un signal, N7 L7). `main` ne fait
que brancher le vrai monde. Bénéfices :

- le démarrage complet (configuration invalide, ressource absente, assemblage) se teste comme une
  fonction ordinaire, sans lancer de processus ;
- `os.Exit` n'est appelé qu'à un endroit : les `defer` de `run` s'exécutent toujours (un `os.Exit` ou un
  `log.Fatal` au milieu de `run` les sauterait) ;
- une erreur de démarrage est une **valeur** qu'on peut vérifier, pas un message sur la sortie d'erreur.

`run` reçoit ici aussi l'entrée standard et rend des erreurs que `main` traduit en codes de sortie. `flag.NewFlagSet` avec `ContinueOnError` remplace les fonctions globales de `flag`, qui appellent `os.Exit` à la première option inconnue.

#### Programme complet

```go
package main

import (
	"bufio"
	"context"
	"errors"
	"flag"
	"fmt"
	"io"
	"os"
	"os/signal"
	"strings"
)

var errUsage = errors.New("utilisation incorrecte")

func run(ctx context.Context, args []string, getenv func(string) string, stdin io.Reader, stdout io.Writer) error {
	fs := flag.NewFlagSet("echo", flag.ContinueOnError)
	fs.SetOutput(io.Discard) // le message est dans l'erreur rendue
	shout := fs.Bool("shout", getenv("SHOUT") == "1", "en majuscules")
	if err := fs.Parse(args); err != nil {
		return fmt.Errorf("%w : %w", errUsage, err)
	}
	sc := bufio.NewScanner(stdin)
	for sc.Scan() {
		if err := ctx.Err(); err != nil {
			return err
		}
		line := sc.Text()
		if *shout {
			line = strings.ToUpper(line)
		}
		fmt.Fprintln(stdout, line)
	}
	return sc.Err()
}

func main() {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt)
	defer stop()
	if err := run(ctx, os.Args[1:], os.Getenv, os.Stdin, os.Stdout); err != nil {
		fmt.Fprintln(os.Stderr, "erreur :", err)
		os.Exit(1)
	}

	// Ce que ferait un test : aucun processus, aucune variable d'environnement réelle.
	noEnv := func(string) string { return "" }
	var out strings.Builder
	err := run(context.Background(), nil, noEnv, strings.NewReader("a\nb"), &out)
	fmt.Printf("%q %v\n", out.String(), err)
	err = run(context.Background(), []string{"-inconnue"}, noEnv, strings.NewReader(""), &out)
	fmt.Println(errors.Is(err, errUsage), err)
	canceled, cancel := context.WithCancel(context.Background())
	cancel()
	fmt.Println(run(canceled, nil, noEnv, strings.NewReader("a"), &out))
}
```

Sortie :

```
$ go run . -shout
BONJOUR
ADA
"a\nb\n" <nil>
true utilisation incorrecte : flag provided but not defined: -inconnue
context canceled
```

### Les options fonctionnelles

Pour un composant qui a des réglages **facultatifs** avec des valeurs par défaut sensées :

```go
type Option func(*Notifier)

func WithPrefix(p string) Option         { return func(n *Notifier) { n.prefix = p } }
func WithTimeout(d time.Duration) Option { return func(n *Notifier) { n.timeout = d } }

func NewNotifier(out io.Writer, opts ...Option) *Notifier

n := NewNotifier(os.Stdout)                                    // défauts
n := NewNotifier(os.Stdout, WithTimeout(500*time.Millisecond)) // un réglage
```

Les dépendances **obligatoires** restent des paramètres positionnels (`out`) ; les réglages facultatifs
sont des options. Ajouter une option ne casse aucun appelant. L'alternative, une struct de configuration
(`NewNotifier(out, NotifierConfig{Timeout: …})`), est tout aussi idiomatique et plus simple quand les
réglages viennent d'un fichier de configuration ; le piège de la struct est de distinguer « non
renseigné » de « zéro voulu » (un `Timeout` de 0 : défaut, ou pas de délai ?).

Les deux formes sur le même composant. Une option peut aussi **refuser** une valeur : il suffit que le type rende une `error`.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"time"
)

type Client struct {
	url     string
	timeout time.Duration
	retries int
	agent   string
}

// Forme 1 : options. Ici chacune peut échouer.
type Option func(*Client) error

func WithTimeout(d time.Duration) Option {
	return func(c *Client) error {
		if d <= 0 {
			return fmt.Errorf("WithTimeout(%v) : durée positive attendue", d)
		}
		c.timeout = d
		return nil
	}
}
func WithRetries(n int) Option {
	return func(c *Client) error {
		if n < 0 || n > 10 {
			return fmt.Errorf("WithRetries(%d) : 0 à 10", n)
		}
		c.retries = n
		return nil
	}
}
func WithUserAgent(s string) Option { return func(c *Client) error { c.agent = s; return nil } }

func New(url string, opts ...Option) (*Client, error) {
	c := &Client{url: url, timeout: 5 * time.Second, retries: 2, agent: "biblio/1"}
	var errs []error
	for _, o := range opts {
		errs = append(errs, o(c))
	}
	if err := errors.Join(errs...); err != nil {
		return nil, err
	}
	return c, nil
}

// Forme 2 : struct de configuration. Les défauts sont explicites, l'appelant modifie ce qu'il veut.
type Config struct {
	Timeout time.Duration
	Retries int
}

func DefaultConfig() Config { return Config{Timeout: 5 * time.Second, Retries: 2} }

func NewFromConfig(url string, cfg Config) *Client {
	return &Client{url: url, timeout: cfg.Timeout, retries: cfg.Retries, agent: "biblio/1"}
}

func main() {
	c, _ := New("https://api.example.org")
	fmt.Printf("défauts    : %+v\n", *c)
	c, _ = New("https://api.example.org", WithRetries(0), WithTimeout(time.Second))
	fmt.Printf("options    : %+v\n", *c) // 0 essai supplémentaire VOULU : aucune ambiguïté avec le défaut
	_, err := New("https://api.example.org", WithRetries(50), WithTimeout(-1))
	fmt.Println("refusées   :", err)

	// Des options rangées dans une slice : un jeu de réglages réutilisable.
	batch := []Option{WithTimeout(time.Minute), WithRetries(5)}
	c, _ = New("https://api.example.org", append(batch, WithUserAgent("nuit/1"))...)
	fmt.Printf("jeu nommé  : %+v\n", *c)

	cfg := DefaultConfig()
	cfg.Retries = 0
	fmt.Printf("par struct : %+v\n", *NewFromConfig("https://api.example.org", cfg))
}
```

Sortie :

```
défauts    : {url:https://api.example.org timeout:5000000000 retries:2 agent:biblio/1}
options    : {url:https://api.example.org timeout:1000000000 retries:0 agent:biblio/1}
refusées   : WithRetries(50) : 0 à 10
WithTimeout(-1ns) : durée positive attendue
jeu nommé  : {url:https://api.example.org timeout:60000000000 retries:5 agent:nuit/1}
par struct : {url:https://api.example.org timeout:5000000000 retries:0 agent:biblio/1}
```

### Et `wire` ?

`github.com/google/wire` (dépôt archivé, qui n'évolue plus) génère (leçon N9 L4) le code d'assemblage à partir de la liste des constructeurs :
on déclare les « fournisseurs », il écrit la fonction qui les appelle dans le bon ordre. Utile quand le
graphe compte des dizaines de composants et change souvent. Pour la plupart des services, la racine de
composition écrite à la main fait quelques dizaines de lignes lisibles, et c'est préférable : on voit
d'un coup d'œil qui dépend de quoi. Les conteneurs d'injection par réflexion, eux, déplacent les erreurs
d'assemblage de la compilation au démarrage, sans rien apporter que le compilateur ne fasse déjà.

Pourquoi se passer d'un conteneur par réflexion : en voici un, minuscule (N9 L3), face à l'assemblage écrit à la main. Le fournisseur oublié est découvert à l'exécution d'un côté, à la compilation de l'autre.

#### Programme complet

```go
package main

import (
	"fmt"
	"reflect"
)

type DB struct{}
type Mailer struct{}
type Service struct {
	db   *DB
	mail *Mailer
}

func NewDB() *DB                               { return &DB{} }
func NewMailer() *Mailer                       { return &Mailer{} }
func NewService(db *DB, mail *Mailer) *Service { return &Service{db, mail} }

// Container : on lui donne des constructeurs ; il devine l'ordre d'après les types.
type Container struct {
	providers map[reflect.Type]reflect.Value
	built     map[reflect.Type]reflect.Value
}

func NewContainer(ctors ...any) *Container {
	c := &Container{map[reflect.Type]reflect.Value{}, map[reflect.Type]reflect.Value{}}
	for _, f := range ctors {
		v := reflect.ValueOf(f)
		c.providers[v.Type().Out(0)] = v
	}
	return c
}

func (c *Container) get(t reflect.Type) (reflect.Value, error) {
	if v, ok := c.built[t]; ok {
		return v, nil
	}
	f, ok := c.providers[t]
	if !ok {
		return reflect.Value{}, fmt.Errorf("aucun fournisseur pour %s", t)
	}
	var args []reflect.Value
	for in := range f.Type().Ins() {
		a, err := c.get(in)
		if err != nil {
			return reflect.Value{}, fmt.Errorf("pour construire %s : %w", t, err)
		}
		args = append(args, a)
	}
	c.built[t] = f.Call(args)[0]
	return c.built[t], nil
}

func main() {
	want := reflect.TypeFor[*Service]()
	v, err := NewContainer(NewService, NewMailer, NewDB).get(want)
	fmt.Println("complet    :", v.Type(), err)
	_, err = NewContainer(NewService, NewDB).get(want) // compile très bien
	fmt.Println("incomplet  :", err)

	// À la main (c'est aussi ce que wire génère) : trois lignes, vérifiées.
	db := NewDB()
	mail := NewMailer()
	svc := NewService(db, mail)
	fmt.Printf("à la main  : %T\n", svc)
	// NewService(db) // ERREUR : not enough arguments in call to NewService
}
```

Sortie :

```
complet    : *main.Service <nil>
incomplet  : pour construire *main.Service : aucun fournisseur pour *main.Mailer
à la main  : *main.Service
```

### Quand ne pas le faire

- **Un script ou un petit outil** : lire `os.Getenv` dans `main` et passer les valeurs suffit ; une
  architecture de constructeurs pour 50 lignes est de la cérémonie.
- **Des options fonctionnelles pour un seul réglage** stable : un paramètre suffit.
- **Injecter ce qui ne varie jamais** et n'a aucun effet extérieur : une fonction pure (`strings.ToLower`,
  un calcul de pénalité) s'appelle directement. On injecte ce qui touche le monde extérieur (réseau,
  disque, horloge, aléa) ou ce qu'on veut remplacer en test.

Un calcul pur s'appelle directement ; seul l'aléa, qui varie, est injecté. Une fonction en paramètre suffit : ni struct, ni constructeur, ni interface.

#### Programme complet

```go
package main

import (
	"fmt"
	"math/rand/v2"
	"strings"
)

// slug est pure : même entrée, même sortie. L'injecter n'apporterait rien.
func slug(title string) string {
	return strings.ReplaceAll(strings.ToLower(strings.TrimSpace(title)), " ", "-")
}

// pick dépend du hasard : le hasard est un paramètre. intN(n) rend un entier de [0, n).
func pick(books []string, intN func(int) int) string {
	if len(books) == 0 {
		return ""
	}
	return slug(books[intN(len(books))])
}

func main() {
	books := []string{"Vol de nuit", "La Peste", "Nana"}
	fmt.Println(pick(books, func(int) int { return 1 })) // choix imposé, comme dans un test
	fmt.Println(pick(nil, rand.IntN) == "")

	seen := map[string]bool{}
	for range 200 {
		seen[pick(books, rand.IntN)] = true // en production : le générateur global
	}
	fmt.Println(len(seen), "titres différents tirés")
}
```

Sortie :

```
la-peste
true
3 titres différents tirés
```

## Exemple

Un programme complet : configuration lue depuis une fonction `getenv`, une ressource à fermer, un
composant à options, un service assemblé dans `run`. La fonction d'exemple de test (N5 L5) exécute trois
démarrages et sa sortie est vérifiée par `go test`.

```go
// Fichier : main.go
package main

import (
	"context"
	"errors"
	"fmt"
	"io"
	"os"
	"time"
)

// --- Les composants : chacun reçoit ses dépendances par son constructeur. ---

type Clock func() time.Time

// Notifier envoie des messages ; ses réglages passent par des options fonctionnelles.
type Notifier struct {
	out     io.Writer
	prefix  string
	timeout time.Duration
}

type Option func(*Notifier)

func WithPrefix(p string) Option         { return func(n *Notifier) { n.prefix = p } }
func WithTimeout(d time.Duration) Option { return func(n *Notifier) { n.timeout = d } }

func NewNotifier(out io.Writer, opts ...Option) *Notifier {
	n := &Notifier{out: out, prefix: "[notif]", timeout: 2 * time.Second} // valeurs par défaut sûres
	for _, o := range opts {
		o(n)
	}
	return n
}

func (n *Notifier) Notify(ctx context.Context, to, msg string) error {
	ctx, cancel := context.WithTimeout(ctx, n.timeout)
	defer cancel()
	if err := ctx.Err(); err != nil {
		return err
	}
	_, err := fmt.Fprintf(n.out, "%s %s : %s\n", n.prefix, to, msg)
	return err
}

// Store simule une ressource à fermer (une base, un fichier).
type Store struct {
	out   io.Writer
	loans map[string]int
}

func OpenStore(out io.Writer, dsn string) (*Store, error) {
	if dsn == "" {
		return nil, errors.New("DSN manquant")
	}
	fmt.Fprintln(out, "stockage ouvert :", dsn)
	return &Store{out: out, loans: map[string]int{}}, nil
}

func (s *Store) Close() error { fmt.Fprintln(s.out, "stockage fermé"); return nil }

// Service : le cas d'usage. Il ne crée RIEN lui-même.
type Service struct {
	store  *Store
	notify interface {
		Notify(ctx context.Context, to, msg string) error
	}
	now Clock
}

func NewService(s *Store, n *Notifier, now Clock) *Service {
	return &Service{store: s, notify: n, now: now}
}

func (s *Service) Borrow(ctx context.Context, member, book string) error {
	s.store.loans[member]++
	due := s.now().Add(21 * 24 * time.Hour).Format(time.DateOnly)
	return s.notify.Notify(ctx, member, fmt.Sprintf("« %s » à rendre le %s", book, due))
}

// --- La racine de composition : le SEUL endroit qui connaît tout le graphe. ---

type Config struct {
	DSN          string
	NotifyPrefix string
}

func loadConfig(getenv func(string) string) (Config, error) {
	c := Config{DSN: getenv("DATABASE_URL"), NotifyPrefix: getenv("NOTIFY_PREFIX")}
	if c.DSN == "" {
		return c, errors.New("DATABASE_URL obligatoire")
	}
	return c, nil
}

// run reçoit tout ce que main lit dans le monde extérieur : il est testable tel quel.
func run(ctx context.Context, args []string, getenv func(string) string, out io.Writer, now Clock) error {
	cfg, err := loadConfig(getenv)
	if err != nil {
		return err
	}
	store, err := OpenStore(out, cfg.DSN)
	if err != nil {
		return err
	}
	defer store.Close() // fermé en DERNIER : ouvert en premier

	var opts []Option
	if cfg.NotifyPrefix != "" {
		opts = append(opts, WithPrefix(cfg.NotifyPrefix))
	}
	svc := NewService(store, NewNotifier(out, opts...), now)

	if len(args) != 2 {
		return fmt.Errorf("usage : emprunt <adhérent> <livre>")
	}
	return svc.Borrow(ctx, args[0], args[1])
}

func main() {
	if err := run(context.Background(), os.Args[1:], os.Getenv, os.Stdout, time.Now); err != nil {
		fmt.Fprintln(os.Stderr, "erreur :", err)
		os.Exit(1)
	}
}
```

```go
// Fichier : main_test.go
package main

import (
	"context"
	"fmt"
	"os"
	"time"
)

// Example_run : trois démarrages avec des environnements différents. La sortie est
// VÉRIFIÉE par go test (N5 L5) : run est testable parce qu'il ne lit rien lui-même.
func Example_run() {
	fixed := func() time.Time { return time.Date(2026, 3, 1, 10, 0, 0, 0, time.UTC) }
	envs := []map[string]string{
		{"DATABASE_URL": "postgres://local/biblio"},
		{"DATABASE_URL": "postgres://local/biblio", "NOTIFY_PREFIX": "[courriel]"},
		{},
	}
	for i, env := range envs {
		fmt.Printf("--- démarrage %d\n", i+1)
		err := run(context.Background(), []string{"ada", "La Peste"},
			func(k string) string { return env[k] }, os.Stdout, fixed)
		fmt.Println("erreur :", err)
	}
	// Output:
	// --- démarrage 1
	// stockage ouvert : postgres://local/biblio
	// [notif] ada : « La Peste » à rendre le 2026-03-22
	// stockage fermé
	// erreur : <nil>
	// --- démarrage 2
	// stockage ouvert : postgres://local/biblio
	// [courriel] ada : « La Peste » à rendre le 2026-03-22
	// stockage fermé
	// erreur : <nil>
	// --- démarrage 3
	// erreur : DATABASE_URL obligatoire
}
```
`go test -v ./...` :

```
--- PASS: Example_run (0.00s)
PASS
```

Et en vrai :

```
$ DATABASE_URL=postgres://x go run . ada "Vol de nuit"
stockage ouvert : postgres://x
[notif] ada : « Vol de nuit » à rendre le 2026-11-24
stockage fermé
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `NewService(s, n, now)` | Les trois dépendances, visibles ; le service ne crée rien. |
| `Clock` (`func() time.Time`) | L'horloge est une dépendance comme les autres : `time.Now` en production, une date fixe en test. |
| `notify interface{ Notify(…) }` dans `Service` | Le service n'exige qu'une méthode : on peut lui passer un faux (leçon 4). |
| `NewNotifier(out, opts...)` | `out` obligatoire, préfixe et délai facultatifs avec défauts sûrs. |
| `loadConfig(getenv)` | La configuration validée **avant** d'ouvrir quoi que ce soit ; l'absence du DSN arrête tout avec un message clair. |
| `defer store.Close()` juste après l'ouverture | Fermé en dernier, y compris si une étape suivante échoue. |
| `run(ctx, args, getenv, out, now)` | Toutes les entrées du monde extérieur en paramètres. |
| `main` en trois lignes | Branche le vrai monde, et seul endroit qui appelle `os.Exit`. |
| `Example_run` | Trois démarrages complets, sortie vérifiée, sans processus ni variable d'environnement réelle. |

## Erreurs fréquentes

1. **Des variables globales** pour la base, la configuration, le journal.
2. **`init()` qui ouvre une connexion** ou lit l'environnement.
3. **Un composant qui crée ses propres dépendances** (`NewService()` qui fait `sql.Open`).
4. **`log.Fatal` / `os.Exit` ailleurs que dans `main`** : les `defer` sautent.
5. **Lire `os.Getenv` partout** au lieu d'une configuration lue et validée une fois.
6. **Un constructeur à douze paramètres** : le composant fait trop de choses.
7. **Un conteneur d'injection par réflexion** là où vingt lignes de `main` suffisent.
8. **Fermer dans le mauvais ordre** (le stockage avant le serveur qui l'utilise encore).

L'erreur 8, l'ordre de fermeture : un tampon doit être vidé **avant** que son fichier soit fermé. Avec `defer`, l'ordre est inverse de l'écriture ; et l'erreur de fermeture ne doit pas être perdue.

#### Programme complet

```go
package main

import (
	"bufio"
	"errors"
	"fmt"
	"os"
	"path/filepath"
)

// FAUTE : defer s'exécute du dernier au premier, donc Close d'abord, Flush ensuite. Et tout le monde se tait.
func saveBad(path, text string) error {
	f, err := os.Create(path)
	if err != nil {
		return err
	}
	w := bufio.NewWriter(f)
	defer w.Flush()
	defer f.Close()
	_, err = w.WriteString(text)
	return err
}

// CORRIGÉ : ressource ouverte la première, fermée la dernière ; les deux erreurs remontent.
func save(path, text string) (err error) {
	f, err := os.Create(path)
	if err != nil {
		return err
	}
	defer func() { err = errors.Join(err, f.Close()) }()
	w := bufio.NewWriter(f)
	defer func() { err = errors.Join(err, w.Flush()) }()
	_, err = w.WriteString(text)
	return err
}

func main() {
	dir, err := os.MkdirTemp("", "ordre")
	if err != nil {
		panic(err)
	}
	defer os.RemoveAll(dir)
	path := filepath.Join(dir, "prets.txt")
	for _, f := range []func(string, string) error{saveBad, save} {
		err := f(path, "ada emprunte Nana")
		b, _ := os.ReadFile(path)
		fmt.Printf("erreur=%v contenu=%q\n", err, b)
	}
}
```

Sortie :

```
erreur=<nil> contenu=""
erreur=<nil> contenu="ada emprunte Nana"
```

## Bonnes pratiques Go

- Dépendances obligatoires en paramètres de constructeur ; réglages facultatifs en options ou en struct.
- `main` minimal ; `run` reçoit le monde extérieur et rend une erreur.
- Configuration lue et validée une fois, au début de `run`.
- Ressources fermées par `defer`, dans l'ordre inverse de leur ouverture.
- Injecter ce qui touche le monde extérieur ; appeler directement le reste.
- `wire` seulement quand le graphe est grand et mouvant.

Une configuration lue et validée une seule fois, avec toutes les erreurs ensemble ; ensuite, plus personne n'appelle `os.Getenv`.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"strconv"
	"time"
)

type Config struct {
	DSN     string
	Workers int
	Timeout time.Duration
}

func LoadConfig(getenv func(string) string) (Config, error) {
	var errs []error
	c := Config{DSN: getenv("DSN"), Workers: 4, Timeout: 2 * time.Second}
	if c.DSN == "" {
		errs = append(errs, errors.New("DSN : obligatoire"))
	}
	if s := getenv("WORKERS"); s != "" {
		n, err := strconv.Atoi(s)
		if err != nil || n < 1 {
			errs = append(errs, fmt.Errorf("WORKERS=%q : entier positif attendu", s))
		}
		c.Workers = n
	}
	if s := getenv("TIMEOUT"); s != "" {
		d, err := time.ParseDuration(s)
		if err != nil || d <= 0 {
			errs = append(errs, fmt.Errorf("TIMEOUT=%q : durée positive attendue", s))
		}
		c.Timeout = d
	}
	if err := errors.Join(errs...); err != nil {
		return Config{}, err // jamais une configuration à moitié valide
	}
	return c, nil
}

// Les composants reçoivent des VALEURS, pas la configuration entière ni l'environnement.
type Pool struct{ size int }

func NewPool(size int) *Pool { return &Pool{size} }

func main() {
	for _, env := range []map[string]string{
		{"DSN": "postgres://local/biblio", "TIMEOUT": "500ms"},
		{"WORKERS": "beaucoup", "TIMEOUT": "10"},
	} {
		c, err := LoadConfig(func(k string) string { return env[k] })
		if err != nil {
			fmt.Printf("démarrage refusé :\n%v\n", err)
			continue
		}
		fmt.Printf("%+v pool=%d\n", c, NewPool(c.Workers).size)
	}
}
```

Sortie :

```
{DSN:postgres://local/biblio Workers:4 Timeout:500ms} pool=4
démarrage refusé :
DSN : obligatoire
WORKERS="beaucoup" : entier positif attendu
TIMEOUT="10" : durée positive attendue
```

## Ce que je dois retenir

- En Go, l'injection de dépendances = des constructeurs + une racine de composition dans `main`.
- Pas d'état global, pas d'`init` à effets de bord, pas de dépendance cachée.
- `run(ctx, args, getenv, stdout…) error` rend le démarrage testable.
- Options fonctionnelles : réglages facultatifs, défauts sûrs, appelants non cassés par les ajouts.
- Le compilateur vérifie l'assemblage ; un framework n'est presque jamais nécessaire.

---

➡️ [Exercices](exercices.md)
