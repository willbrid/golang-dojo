# Leçon 7 — Repository pattern

> Le SQL doit vivre quelque part. Dispersé dans les handlers, il rend chaque test dépendant d'une base
> et chaque changement de schéma dangereux. Enfermé derrière une abstraction trop générale
> (`Repository[T]` avec `FindAll`, `FindBy`, `Save`, `Delete` pour tout), il perd tout ce que
> PostgreSQL sait faire et ne simplifie rien. Cette leçon trouve le juste milieu : une petite interface
> définie par celui qui l'utilise, une implémentation qui assume son SQL, et des tests contre une
> **vraie** base, isolés et rapides.

## Objectifs

1. Placer l'interface du stockage du côté du **domaine**, avec les seules méthodes dont il a besoin.
2. Écrire une implémentation PostgreSQL qui traduit les erreurs et les types à la frontière.
3. Faire fonctionner le même *repository* dans et hors transaction (`DBTX`).
4. Écrire une **suite de contrat** exécutée contre toutes les implémentations.
5. Tester contre une vraie base, avec une isolation par test, sans laisser de déchets.

## Explication

### Le rôle d'un *repository*

Un *repository* est la frontière entre le domaine et le stockage. Il :

- expose des opérations **métier** (`Create`, `Get`, `ListByAuthor`), pas des tables ni du SQL ;
- contient **tout** le SQL qui concerne ces données, au même endroit ;
- **traduit** à la frontière : `sql.ErrNoRows` → `book.ErrNotFound`, erreur PostgreSQL `23505` →
  `book.ErrDuplicate`, `timestamptz` → `time.Time` en UTC.

Au-dessus de lui, plus personne n'importe `database/sql` ni `pgconn` : le service et les handlers
(N7 L5) travaillent avec les erreurs du domaine.

Un autre domaine que l'exemple : des adhérents. Après l'exécution, `go list` montre les imports du paquet du domaine : ni `database/sql`, ni pgx.

#### Programme complet

```go
// Fichier : member/member.go
// Package member est le domaine : aucun import lié au stockage.
package member

import (
	"errors"
	"time"
)

var (
	ErrNotFound   = errors.New("adhérent introuvable")
	ErrEmailTaken = errors.New("adresse déjà utilisée")
)

type Member struct {
	ID     int64
	Email  string
	Joined time.Time
}
```

```go
// Fichier : store/store.go
// Package store contient tout le SQL des adhérents, et traduit à la frontière.
package store

import (
	"context"
	"database/sql"
	"errors"
	"fmt"

	"github.com/jackc/pgx/v5/pgconn"

	"exemple/member"
)

const Schema = `DROP TABLE IF EXISTS l7_members; CREATE TABLE l7_members (
	id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
	email text NOT NULL UNIQUE, joined timestamptz NOT NULL DEFAULT now())`

type Members struct{ DB *sql.DB }

// Register et ByEmail portent des noms métier : pas « Insert », pas « SelectWhere ».
func (s Members) Register(ctx context.Context, email string) (member.Member, error) {
	m := member.Member{Email: email}
	err := s.DB.QueryRowContext(ctx,
		`INSERT INTO l7_members (email) VALUES ($1) RETURNING id, joined`, email).Scan(&m.ID, &m.Joined)
	return m, translate(err, email)
}

func (s Members) ByEmail(ctx context.Context, email string) (member.Member, error) {
	m := member.Member{Email: email}
	err := s.DB.QueryRowContext(ctx,
		`SELECT id, joined FROM l7_members WHERE email = $1`, email).Scan(&m.ID, &m.Joined)
	return m, translate(err, email)
}

// translate : la frontière. Rien de database/sql ni de pgconn ne la traverse sans être traduit.
func translate(err error, email string) error {
	if errors.Is(err, sql.ErrNoRows) {
		return fmt.Errorf("%s : %w", email, member.ErrNotFound)
	}
	if pgErr, ok := errors.AsType[*pgconn.PgError](err); ok && pgErr.Code == "23505" {
		return fmt.Errorf("%s : %w", email, member.ErrEmailTaken)
	}
	return err
}
```

```go
// Fichier : main.go
package main

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"log"
	"os"

	_ "github.com/jackc/pgx/v5/stdlib"

	"exemple/member"
	"exemple/store"
)

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	if _, err := db.ExecContext(ctx, store.Schema); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l7_members`)

	members := store.Members{DB: db}
	m, err := members.Register(ctx, "awa@example.com")
	fmt.Println(m.ID, m.Email, err)
	_, err = members.Register(ctx, "awa@example.com")
	fmt.Println(err, "| ErrEmailTaken :", errors.Is(err, member.ErrEmailTaken))
	_, err = members.ByEmail(ctx, "leo@example.com")
	fmt.Println(err, "| ErrNotFound :", errors.Is(err, member.ErrNotFound))
}
```

Sortie :

```
$ go run .
1 awa@example.com <nil>
awa@example.com : adresse déjà utilisée | ErrEmailTaken : true
leo@example.com : adhérent introuvable | ErrNotFound : true
$ go list -f '{{.ImportPath}} importe {{.Imports}}' ./member
exemple/member importe [errors time]
```

### L'interface est définie par celui qui l'utilise

C'est la règle des interfaces en Go (N2 L4, N5 L3) appliquée au stockage. Le paquet `book` déclare ce
dont **il** a besoin :

```go
type Repository interface {
	Create(ctx context.Context, b *Book) error
	Get(ctx context.Context, id int64) (Book, error)
	ListByAuthor(ctx context.Context, author string) ([]Book, error)
}
```

Trois méthodes, nommées d'après les cas d'usage. Le paquet `postgres` l'implémente **sans l'importer** :
il importe `book` pour les types et les erreurs, mais c'est le compilateur qui constate que `*postgres.Repo`
satisfait `book.Repository`. Le sens des dépendances va vers le domaine : `postgres → book`, jamais
l'inverse. Le niveau 10 généralise cette idée à toute l'architecture.

Sans base. Deux consommateurs, deux interfaces d'une méthode, un seul type concret qui satisfait les deux sans le savoir.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
)

// ---- Le stockage : un type concret, avec toutes ses méthodes. Il ne déclare aucune interface.

type Store struct{ stock map[string]int }

func (s *Store) Stock(_ context.Context, sku string) (int, error) {
	n, ok := s.stock[sku]
	if !ok {
		return 0, fmt.Errorf("article %s inconnu", sku)
	}
	return n, nil
}
func (s *Store) SetStock(_ context.Context, sku string, n int) error { s.stock[sku] = n; return nil }
func (s *Store) Delete(_ context.Context, sku string) error          { delete(s.stock, sku); return nil }

// ---- Consommateur 1 : la vitrine ne fait que lire.

type stockReader interface {
	Stock(ctx context.Context, sku string) (int, error)
}

func label(ctx context.Context, r stockReader, sku string) string {
	switch n, err := r.Stock(ctx, sku); {
	case err != nil:
		return "indisponible"
	case n == 0:
		return "épuisé"
	default:
		return fmt.Sprintf("%d en stock", n)
	}
}

// ---- Consommateur 2 : la réception ne fait qu'écrire.

type stockWriter interface {
	SetStock(ctx context.Context, sku string, n int) error
}

func receive(ctx context.Context, w stockWriter, sku string, n int) error {
	if n < 0 {
		return errors.New("quantité négative")
	}
	return w.SetStock(ctx, sku, n)
}

// ---- Un faux pour tester label : une seule méthode à écrire, puisque l'interface est petite.

type stockFunc func(sku string) (int, error)

func (f stockFunc) Stock(_ context.Context, sku string) (int, error) { return f(sku) }

func main() {
	ctx := context.Background()
	s := &Store{stock: map[string]int{"clou": 3}}
	fmt.Println(receive(ctx, s, "vis", 10), receive(ctx, s, "vis", -1))
	fmt.Println(label(ctx, s, "clou"), "|", label(ctx, s, "vis"), "|", label(ctx, s, "écrou"))

	down := stockFunc(func(string) (int, error) { return 0, errors.New("base arrêtée") })
	empty := stockFunc(func(string) (int, error) { return 0, nil })
	fmt.Println(label(ctx, down, "clou"), "|", label(ctx, empty, "clou"))
}
```

Sortie :

```
<nil> quantité négative
3 en stock | 10 en stock | indisponible
indisponible | épuisé
```

### Ne pas sur-abstraire

Signes qu'une abstraction coûte plus qu'elle ne rapporte :

| Symptôme | Problème |
|---|---|
| `Repository[T any]` avec `FindAll`, `FindBy(field, value)`, `Save`, `Delete` | Les requêtes réelles (jointures, pagination par curseur, `FOR UPDATE`, agrégats) ne rentrent pas ; on finit par charger trop de données et filtrer en Go. |
| Une interface de 25 méthodes | Aucun consommateur n'en utilise plus de trois ; chaque faux de test doit tout implémenter. |
| « Au cas où on changerait de base » | Ce changement n'arrive presque jamais, et l'abstraction aurait de toute façon fui (types, verrous, erreurs). |
| Une interface pour un seul usage, sans test qui la remplace | De l'indirection sans bénéfice : appeler la struct concrète directement. |
| Des *mocks* qui simulent le SQL (« quand `Query` reçoit telle chaîne, rendre telles lignes ») | Le test vérifie le texte de la requête, pas son effet ; il casse au moindre reformatage et ne trouve aucun vrai bug. |

Le *repository* **assume** PostgreSQL : il utilise `RETURNING`, `= ANY`, `FOR UPDATE`, `jsonb` quand il
en a besoin. L'abstraction protège le **domaine** du SQL, pas le SQL de PostgreSQL.

La question posée à la base : « le total des ventes par région, pour les régions au-dessus d'un seuil ». Avec le dépôt générique, la réponse se calcule en Go après avoir tout transféré.

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"os"
	"reflect"

	_ "github.com/jackc/pgx/v5/stdlib"
)

type Sale struct {
	ID     int64
	Region string
	Amount int64
}

// Repository[T] : « il marche pour tous les types »… en ne sachant faire que FindAll.
type Repository[T any] struct {
	db    *sql.DB
	table string
	read  int // lignes transférées, pour la mesure
}

func (r *Repository[T]) FindAll(ctx context.Context) ([]T, error) {
	rows, err := r.db.QueryContext(ctx, `SELECT * FROM `+r.table)
	if err != nil {
		return nil, err
	}
	defer rows.Close()
	var out []T
	for rows.Next() {
		var v T
		dest := make([]any, reflect.TypeFor[T]().NumField())
		for i := range dest { // réflexion : dépend de l'ordre des champs ET des colonnes
			dest[i] = reflect.ValueOf(&v).Elem().Field(i).Addr().Interface()
		}
		if err := rows.Scan(dest...); err != nil {
			return nil, err
		}
		out = append(out, v)
	}
	r.read += len(out)
	return out, rows.Err()
}

// SalesReport dit ce qu'il sert, et laisse la base faire ce qu'elle fait bien.
func SalesReport(ctx context.Context, db *sql.DB, minimum int64) (map[string]int64, error) {
	rows, err := db.QueryContext(ctx,
		`SELECT region, sum(amount)::bigint FROM l7_sales GROUP BY region HAVING sum(amount) >= $1`, minimum)
	if err != nil {
		return nil, err
	}
	defer rows.Close()
	out := map[string]int64{}
	for rows.Next() {
		var region string
		var total int64
		if err := rows.Scan(&region, &total); err != nil {
			return nil, err
		}
		out[region] = total
	}
	return out, rows.Err()
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l7_sales;
		CREATE TABLE l7_sales (id bigint, region text, amount bigint);
		INSERT INTO l7_sales SELECT g, 'region ' || g % 4, g % 4 * 10 FROM generate_series(1, 20000) g`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l7_sales`)

	generic := &Repository[Sale]{db: db, table: "l7_sales"}
	all, err := generic.FindAll(ctx)
	if err != nil {
		log.Fatal(err)
	}
	totals := map[string]int64{}
	for _, s := range all {
		totals[s.Region] += s.Amount
	}
	for region, total := range totals {
		if total < 100_000 {
			delete(totals, region)
		}
	}
	fmt.Println("générique  : lignes transférées =", generic.read, totals)

	report, err := SalesReport(ctx, db, 100_000)
	fmt.Println("spécifique : lignes transférées =", len(report), report, err)
}
```

Sortie :

```
générique  : lignes transférées = 20000 map[region 2:100000 region 3:150000]
spécifique : lignes transférées = 2 map[region 2:100000 region 3:150000] <nil>
```

### Dans et hors transaction : `DBTX`

Un cas d'usage écrit parfois dans plusieurs *repositories* d'un coup (créer une commande **et** décrémenter
un stock). Il faut alors que tous travaillent dans **la même** transaction (leçon 4). La technique la plus
simple : le *repository* ne dépend pas de `*sql.DB`, mais d'une petite interface que `*sql.DB` **et**
`*sql.Tx` satisfont tous les deux :

```go
type DBTX interface {
	ExecContext(ctx context.Context, query string, args ...any) (sql.Result, error)
	QueryContext(ctx context.Context, query string, args ...any) (*sql.Rows, error)
	QueryRowContext(ctx context.Context, query string, args ...any) *sql.Row
}

repo := postgres.New(db)                     // hors transaction
err := WithTx(ctx, db, nil, func(tx *sql.Tx) error {
	orders, stock := postgres.NewOrders(tx), postgres.NewStock(tx) // même transaction
	…
})
```

Si le **domaine** doit décider de l'atomicité (et pas seulement l'adaptateur), on ajoute à son interface
une méthode du type `WithinTx(ctx, func(Repository) error) error`, que l'implémentation PostgreSQL
réalise avec `WithTx` et l'implémentation mémoire avec un verrou.

Le cas du texte : créer une commande **et** décrémenter un stock. Aucun des deux *repositories* ne sait s'il est dans une transaction ; c'est l'appelant qui décide.

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"log"
	"os"

	_ "github.com/jackc/pgx/v5/stdlib"
)

type DBTX interface {
	ExecContext(ctx context.Context, query string, args ...any) (sql.Result, error)
	QueryContext(ctx context.Context, query string, args ...any) (*sql.Rows, error)
	QueryRowContext(ctx context.Context, query string, args ...any) *sql.Row
}

// Vérifié à la compilation : les trois types conviennent.
var (
	_ DBTX = (*sql.DB)(nil)
	_ DBTX = (*sql.Tx)(nil)
	_ DBTX = (*sql.Conn)(nil)
)

var ErrOutOfStock = errors.New("stock insuffisant")

type Orders struct{ q DBTX }

func (o Orders) Create(ctx context.Context, sku string, qty int) (id int64, err error) {
	err = o.q.QueryRowContext(ctx,
		`INSERT INTO l7_orders (sku, qty) VALUES ($1, $2) RETURNING id`, sku, qty).Scan(&id)
	return id, err
}

func (o Orders) Count(ctx context.Context) (n int, err error) {
	err = o.q.QueryRowContext(ctx, `SELECT count(*) FROM l7_orders`).Scan(&n)
	return n, err
}

type Stock struct{ q DBTX }

func (s Stock) Take(ctx context.Context, sku string, qty int) error {
	res, err := s.q.ExecContext(ctx, `UPDATE l7_stock SET qty = qty - $2 WHERE sku = $1 AND qty >= $2`, sku, qty)
	if err != nil {
		return err
	}
	if n, err := res.RowsAffected(); err != nil || n == 1 {
		return err
	}
	return ErrOutOfStock
}

// order enchaîne les deux écritures sur q, quel qu'il soit.
func order(ctx context.Context, q DBTX, sku string, qty int) error {
	if _, err := (Orders{q}).Create(ctx, sku, qty); err != nil {
		return err
	}
	return Stock{q}.Take(ctx, sku, qty)
}

func orderAtomic(ctx context.Context, db *sql.DB, sku string, qty int) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()
	if err := order(ctx, tx, sku, qty); err != nil {
		return err
	}
	return tx.Commit()
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l7_orders, l7_stock;
		CREATE TABLE l7_orders (id bigint GENERATED ALWAYS AS IDENTITY, sku text, qty int);
		CREATE TABLE l7_stock (sku text PRIMARY KEY, qty int);
		INSERT INTO l7_stock VALUES ('clou', 5)`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l7_orders, l7_stock`)

	report := func(label string, err error) {
		n, cerr := Orders{db}.Count(ctx) // le même type, hors transaction
		fmt.Printf("%-34s %-20v commandes en base : %d %v\n", label, err, n, cerr)
	}
	report("dans une transaction, stock ok", orderAtomic(ctx, db, "clou", 3))
	report("dans une transaction, trop", orderAtomic(ctx, db, "clou", 50))
	report("sans transaction, trop", order(ctx, db, "clou", 50)) // une commande sans stock !
}
```

Sortie :

```
dans une transaction, stock ok     <nil>                commandes en base : 1 <nil>
dans une transaction, trop         stock insuffisant    commandes en base : 1 <nil>
sans transaction, trop             stock insuffisant    commandes en base : 2 <nil>
```

### Une suite de contrat

Deux implémentations du même contrat (PostgreSQL pour la production, mémoire pour tester les couches
supérieures vite et sans base) doivent se comporter **de la même façon** : même erreur pour un
introuvable, même tri, même gestion des doublons. Sinon, les tests des couches supérieures, qui utilisent
la version mémoire, valident un comportement que la production n'a pas.

La réponse : une **suite de contrat**, écrite une fois contre l'interface, et exécutée par chaque
implémentation sur elle-même. Elle vit dans un paquet à part (`booktest`), importé uniquement par des
tests :

```go
func Run(t *testing.T, newRepo func(t *testing.T) book.Repository)
```

`newRepo` fournit une instance **vierge** pour chaque sous-test. Ajouter une implémentation (un cache,
une autre base) = une ligne de test qui appelle `booktest.Run`.

Sans base : un petit contrat, exécuté par deux implémentations très différentes (une `map`, un dossier de fichiers). La fabrique `newStore` donne une instance **vierge** à chaque sous-test.

#### Programme complet

```go
// Fichier : kv.go
package kv

import (
	"errors"
	"io/fs"
	"maps"
	"net/url"
	"os"
	"path/filepath"
	"slices"
)

var ErrNotFound = errors.New("clé introuvable")

type Store interface {
	Put(key, value string) error
	Get(key string) (string, error)
	Keys() ([]string, error) // triées
}

type Memory struct{ m map[string]string }

func NewMemory() *Memory { return &Memory{m: map[string]string{}} }

func (s *Memory) Put(k, v string) error { s.m[k] = v; return nil }
func (s *Memory) Get(k string) (string, error) {
	if v, ok := s.m[k]; ok {
		return v, nil
	}
	return "", ErrNotFound
}
func (s *Memory) Keys() ([]string, error) { return slices.Sorted(maps.Keys(s.m)), nil }

// Dir range chaque valeur dans un fichier.
type Dir struct{ path string }

// file encode la clé : une clé « a/b » ne doit pas désigner un sous-dossier.
func (s Dir) file(k string) string { return filepath.Join(s.path, "k-"+url.QueryEscape(k)) }

func (s Dir) Put(k, v string) error { return os.WriteFile(s.file(k), []byte(v), 0o600) }
func (s Dir) Get(k string) (string, error) {
	b, err := os.ReadFile(s.file(k))
	if errors.Is(err, fs.ErrNotExist) {
		return "", ErrNotFound // la traduction, ici aussi
	}
	return string(b), err
}
func (s Dir) Keys() ([]string, error) {
	files, err := os.ReadDir(s.path)
	if err != nil {
		return nil, err
	}
	keys := []string{}
	for _, f := range files {
		k, err := url.QueryUnescape(f.Name()[len("k-"):])
		if err != nil {
			return nil, err
		}
		keys = append(keys, k)
	}
	slices.Sort(keys) // l'ordre des noms encodés n'est pas celui des clés
	return keys, nil
}
```

```go
// Fichier : kv_test.go
package kv

import (
	"errors"
	"slices"
	"testing"
)

// runContract : écrit une fois, contre l'interface.
func runContract(t *testing.T, newStore func(t *testing.T) Store) {
	t.Run("clé absente", func(t *testing.T) {
		if _, err := newStore(t).Get("x"); !errors.Is(err, ErrNotFound) {
			t.Fatalf("err = %v, attendu ErrNotFound", err)
		}
	})
	t.Run("écrire, remplacer, lire", func(t *testing.T) {
		s := newStore(t)
		for _, v := range []string{"1", "2"} {
			if err := s.Put("a/b", v); err != nil {
				t.Fatal(err)
			}
		}
		if v, err := s.Get("a/b"); v != "2" || err != nil {
			t.Fatalf("Get = %q, %v", v, err)
		}
	})
	t.Run("clés triées", func(t *testing.T) {
		s := newStore(t)
		for _, k := range []string{"é", "a b", "Z", "a"} {
			if err := s.Put(k, ""); err != nil {
				t.Fatal(err)
			}
		}
		if keys, err := s.Keys(); err != nil || !slices.Equal(keys, []string{"Z", "a", "a b", "é"}) {
			t.Fatalf("Keys = %q, %v", keys, err)
		}
	})
}

// Une ligne par implémentation.
func TestMemory(t *testing.T) { runContract(t, func(*testing.T) Store { return NewMemory() }) }
func TestDir(t *testing.T)    { runContract(t, func(t *testing.T) Store { return Dir{t.TempDir()} }) }
```

Sortie :

```
$ go test -v .
=== RUN   TestMemory
=== RUN   TestMemory/clé_absente
=== RUN   TestMemory/écrire,_remplacer,_lire
=== RUN   TestMemory/clés_triées
--- PASS: TestMemory (0.00s)
    --- PASS: TestMemory/clé_absente (0.00s)
    --- PASS: TestMemory/écrire,_remplacer,_lire (0.00s)
    --- PASS: TestMemory/clés_triées (0.00s)
=== RUN   TestDir
=== RUN   TestDir/clé_absente
=== RUN   TestDir/écrire,_remplacer,_lire
=== RUN   TestDir/clés_triées
--- PASS: TestDir (0.00s)
    --- PASS: TestDir/clé_absente (0.00s)
    --- PASS: TestDir/écrire,_remplacer,_lire (0.00s)
    --- PASS: TestDir/clés_triées (0.00s)
PASS
ok  	exemple	(cached)
```

### Tester contre une vraie base

Les tests du *repository* lui-même **doivent** parler à PostgreSQL : c'est le SQL qu'on teste. Les
questions sont l'**isolation** (un test ne doit pas voir les données d'un autre, y compris en parallèle)
et le **coût**. Mesuré en local :

| Stratégie | Coût de mise en place | Isolation | Limite |
|---|---|---|---|
| Un **schéma** par test (`CREATE SCHEMA`, `search_path` dans le DSN) | ≈ 2 ms + création des tables | complète, tests parallèles | les objets globaux (rôles, extensions) sont partagés |
| Une **transaction** par test, annulée à la fin | quasi nul | complète | impossible de tester un `Commit`, la concurrence, ou du code qui ouvre ses propres transactions |
| Une **base** copiée d'un modèle (`CREATE DATABASE t TEMPLATE modele`) | ≈ 36 ms | totale | un peu plus lent ; le modèle ne doit avoir aucune connexion ouverte pendant la copie |
| Un **conteneur** démarré par le test (module `testcontainers-go`) | quelques secondes, une fois par paquet | totale, environnement reproductible | Docker requis sur la machine de test et en CI |

Ce cours utilise une base lancée **avant** les tests (le conteneur du README, ou un service de la CI) et
un schéma par test. Le test lit `DATABASE_URL` et se **saute** (`t.Skip`) si elle est absente :
`go test ./...` reste utilisable sans base, et la CI la fournit toujours. Le module `testcontainers-go`
automatise le démarrage du conteneur depuis le test lui-même (son sous-paquet `postgres` lance l'image
et rend le DSN du conteneur) : pratique quand on ne contrôle pas l'environnement de test, au prix d'une
dépendance et de quelques secondes par paquet. Il n'est pas utilisé ici ; la stratégie « base lancée à
l'extérieur + schéma par test » se transpose telle quelle.

La stratégie « un schéma par test », réduite à l'essentiel : deux tests **parallèles** utilisent une table du même nom sans se voir. La seconde exécution montre le comportement sans `DATABASE_URL`.

#### Programme complet

```go
package isolation

import (
	"context"
	"crypto/rand"
	"database/sql"
	"net/url"
	"os"
	"strings"
	"testing"
	"time"

	_ "github.com/jackc/pgx/v5/stdlib"
)

func newDB(t *testing.T) *sql.DB {
	t.Helper()
	dsn := os.Getenv("DATABASE_URL")
	if dsn == "" {
		t.Skip("DATABASE_URL non définie : test d'intégration ignoré")
	}
	u, err := url.Parse(dsn)
	if err != nil {
		t.Fatal(err)
	}
	// search_path est placé dans le DSN : TOUTES les connexions du pool l'auront (leçon 1).
	schema := "l7_" + strings.ToLower(rand.Text()[:12])
	q := u.Query()
	q.Set("search_path", schema)
	u.RawQuery = q.Encode()
	db, err := sql.Open("pgx", u.String())
	if err != nil {
		t.Fatal(err)
	}
	if _, err := db.ExecContext(t.Context(), `CREATE SCHEMA `+schema); err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() {
		defer db.Close()
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()
		if _, err := db.ExecContext(ctx, `DROP SCHEMA `+schema+` CASCADE`); err != nil {
			t.Errorf("nettoyage : %v", err)
		}
	})
	if _, err := db.ExecContext(t.Context(), `CREATE TABLE items (name text PRIMARY KEY)`); err != nil {
		t.Fatal(err)
	}
	return db
}

// use insère TOUJOURS la même clé : sans isolation, l'un des deux tests échouerait.
func use(t *testing.T) {
	t.Parallel()
	db := newDB(t)
	if _, err := db.ExecContext(t.Context(), `INSERT INTO items VALUES ('unique')`); err != nil {
		t.Fatal(err)
	}
	var n int
	if err := db.QueryRowContext(t.Context(), `SELECT count(*) FROM items`).Scan(&n); err != nil || n != 1 {
		t.Fatalf("n = %d, %v", n, err)
	}
}

func TestA(t *testing.T) { use(t) }
func TestB(t *testing.T) { use(t) }
```

Sortie :

```
$ go test -v .
=== RUN   TestA
=== PAUSE TestA
=== RUN   TestB
=== PAUSE TestB
=== CONT  TestA
=== CONT  TestB
--- PASS: TestB (0.10s)
--- PASS: TestA (0.11s)
PASS
ok  	exemple	0.136s
$ env -u DATABASE_URL go test -v .
=== RUN   TestA
=== PAUSE TestA
=== RUN   TestB
=== PAUSE TestB
=== CONT  TestA
    isolation_test.go:55: DATABASE_URL non définie : test d'intégration ignoré
--- SKIP: TestA (0.00s)
=== CONT  TestB
    isolation_test.go:55: DATABASE_URL non définie : test d'intégration ignoré
--- SKIP: TestB (0.00s)
PASS
ok  	exemple	0.005s
```

### Un piège de nettoyage

`t.Context()` (Go 1.24) est **annulé juste avant** l'exécution des fonctions enregistrées par
`t.Cleanup`. Un nettoyage écrit avec `t.Context()` échoue donc toujours, en silence si l'on ignore
l'erreur. En écrivant l'exemple de cette leçon, c'est exactement ce qui s'est produit : après une
exécution des tests, **dix schémas de test** restaient dans la base. Dans un `Cleanup`, utiliser
`context.Background()` (avec un délai si nécessaire) et **vérifier** l'erreur.

Le contexte seul, sans base. L'ordre d'exécution des `Cleanup` (le dernier enregistré d'abord) compte aussi : on ferme la base **après** avoir supprimé le schéma.

#### Programme complet

```go
package cleanup

import (
	"context"
	"testing"
	"time"
)

// drop imite une requête de nettoyage : comme database/sql, elle refuse un contexte terminé.
func drop(ctx context.Context) error {
	if err := ctx.Err(); err != nil {
		return err
	}
	return nil
}

func TestCleanupContext(t *testing.T) {
	t.Log("pendant le test          :", drop(t.Context()))
	defer func() { t.Log("dans un defer            :", drop(t.Context())) }() // pas encore annulé

	t.Cleanup(func() { t.Log("db.Close()               : enregistré en premier, exécuté en dernier") })
	t.Cleanup(func() {
		t.Log("Cleanup, t.Context()     :", drop(t.Context()))
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()
		t.Log("Cleanup, Background      :", drop(ctx))
		// WithoutCancel garde les valeurs du contexte (traces, identifiants) sans son annulation.
		t.Log("Cleanup, WithoutCancel   :", drop(context.WithoutCancel(t.Context())))
	})
}
```

Sortie :

```
$ go test -v .
=== RUN   TestCleanupContext
    cleanup_test.go:18: pendant le test          : <nil>
    cleanup_test.go:19: dans un defer            : <nil>
    cleanup_test.go:23: Cleanup, t.Context()     : context canceled
    cleanup_test.go:26: Cleanup, Background      : <nil>
    cleanup_test.go:28: Cleanup, WithoutCancel   : <nil>
    cleanup_test.go:21: db.Close()               : enregistré en premier, exécuté en dernier
--- PASS: TestCleanupContext (0.00s)
PASS
ok  	exemple	(cached)
```

## Exemple

Un module complet : le domaine et son interface, une implémentation mémoire, une implémentation
PostgreSQL, la suite de contrat, et les tests d'intégration avec un schéma par test.

```
exemple/
├── book/book.go                 domaine : Book, erreurs, Repository, Service
├── book/booktest/contract.go    la suite de contrat
├── memory/                      implémentation en mémoire + son test de contrat
└── postgres/                    implémentation PostgreSQL + tests d'intégration
```

```go
// Fichier : book/book.go
// Package book est le domaine : types, règles, et ce dont il a besoin du stockage.
package book

import (
	"context"
	"errors"
	"fmt"
	"strings"
	"time"
)

var (
	ErrNotFound  = errors.New("livre introuvable")
	ErrDuplicate = errors.New("ISBN déjà enregistré")
	ErrInvalid   = errors.New("livre invalide")
)

type Book struct {
	ID        int64
	Title     string
	Author    string
	ISBN      string
	CreatedAt time.Time
}

// Repository est défini ICI, par celui qui l'utilise : trois méthodes, celles dont le
// service a besoin, pas un CRUD générique.
type Repository interface {
	Create(ctx context.Context, b *Book) error // remplit ID et CreatedAt
	Get(ctx context.Context, id int64) (Book, error)
	ListByAuthor(ctx context.Context, author string) ([]Book, error)
}

type Service struct {
	repo Repository
}

func NewService(r Repository) *Service { return &Service{repo: r} }

func (s *Service) Add(ctx context.Context, title, author, isbn string) (Book, error) {
	b := Book{Title: strings.TrimSpace(title), Author: strings.TrimSpace(author), ISBN: isbn}
	if b.Title == "" || b.Author == "" || len(b.ISBN) != 13 {
		return Book{}, fmt.Errorf("%w : titre, auteur et ISBN-13 requis", ErrInvalid)
	}
	if err := s.repo.Create(ctx, &b); err != nil {
		return Book{}, fmt.Errorf("ajout de %q : %w", b.Title, err)
	}
	return b, nil
}
```

```go
// Fichier : book/booktest/contract.go
// Package booktest contient la suite de CONTRAT : ce que toute implémentation de
// book.Repository doit garantir. Chaque implémentation l'exécute contre elle-même.
package booktest

import (
	"errors"
	"testing"

	"exemple/book"
)

func Run(t *testing.T, newRepo func(t *testing.T) book.Repository) {
	t.Run("créer puis lire", func(t *testing.T) {
		r := newRepo(t)
		b := book.Book{Title: "L'Étranger", Author: "Camus", ISBN: "9782070360024"}
		if err := r.Create(t.Context(), &b); err != nil {
			t.Fatal(err)
		}
		if b.ID == 0 || b.CreatedAt.IsZero() {
			t.Fatalf("ID et CreatedAt doivent être remplis : %+v", b)
		}
		got, err := r.Get(t.Context(), b.ID)
		if err != nil || got.Title != b.Title || got.ISBN != b.ISBN || !got.CreatedAt.Equal(b.CreatedAt) {
			t.Fatalf("Get = %+v, %v ; attendu %+v", got, err, b)
		}
	})
	t.Run("introuvable", func(t *testing.T) {
		if _, err := newRepo(t).Get(t.Context(), 424242); !errors.Is(err, book.ErrNotFound) {
			t.Fatalf("err = %v, attendu ErrNotFound", err)
		}
	})
	t.Run("ISBN en double", func(t *testing.T) {
		r := newRepo(t)
		a := book.Book{Title: "A", Author: "X", ISBN: "9780306406157"}
		b := book.Book{Title: "B", Author: "Y", ISBN: "9780306406157"}
		if err := r.Create(t.Context(), &a); err != nil {
			t.Fatal(err)
		}
		if err := r.Create(t.Context(), &b); !errors.Is(err, book.ErrDuplicate) {
			t.Fatalf("err = %v, attendu ErrDuplicate", err)
		}
	})
	t.Run("liste par auteur, triée par date puis id", func(t *testing.T) {
		r := newRepo(t)
		for i, title := range []string{"La Peste", "L'Étranger", "Autre"} {
			author := "Camus"
			if title == "Autre" {
				author = "Sartre"
			}
			b := book.Book{Title: title, Author: author, ISBN: "978000000000" + string(rune('0'+i))}
			if err := r.Create(t.Context(), &b); err != nil {
				t.Fatal(err)
			}
		}
		got, err := r.ListByAuthor(t.Context(), "Camus")
		if err != nil || len(got) != 2 || got[0].Title != "La Peste" || got[1].Title != "L'Étranger" {
			t.Fatalf("ListByAuthor = %+v, %v", got, err)
		}
		if got, _ := r.ListByAuthor(t.Context(), "Personne"); len(got) != 0 {
			t.Fatalf("auteur inconnu : %+v", got)
		}
	})
}
```

```go
// Fichier : memory/memory.go
// Package memory : une implémentation en mémoire, pour les tests des couches supérieures.
package memory

import (
	"context"
	"fmt"
	"slices"
	"sync"
	"time"

	"exemple/book"
)

type Repo struct {
	mu    sync.Mutex
	books []book.Book
	now   func() time.Time
}

func New(now func() time.Time) *Repo { return &Repo{now: now} }

func (r *Repo) Create(_ context.Context, b *book.Book) error {
	r.mu.Lock()
	defer r.mu.Unlock()
	for _, x := range r.books {
		if x.ISBN == b.ISBN {
			return fmt.Errorf("isbn %s : %w", b.ISBN, book.ErrDuplicate)
		}
	}
	b.ID = int64(len(r.books) + 1)
	b.CreatedAt = r.now()
	r.books = append(r.books, *b)
	return nil
}

func (r *Repo) Get(_ context.Context, id int64) (book.Book, error) {
	r.mu.Lock()
	defer r.mu.Unlock()
	for _, b := range r.books {
		if b.ID == id {
			return b, nil
		}
	}
	return book.Book{}, fmt.Errorf("livre %d : %w", id, book.ErrNotFound)
}

func (r *Repo) ListByAuthor(_ context.Context, author string) ([]book.Book, error) {
	r.mu.Lock()
	defer r.mu.Unlock()
	var out []book.Book
	for _, b := range r.books {
		if b.Author == author {
			out = append(out, b)
		}
	}
	slices.SortStableFunc(out, func(a, b book.Book) int { return a.CreatedAt.Compare(b.CreatedAt) })
	return out, nil
}
```

```go
// Fichier : memory/memory_test.go
package memory

import (
	"testing"
	"time"

	"exemple/book"
	"exemple/book/booktest"
)

func TestContract(t *testing.T) {
	booktest.Run(t, func(t *testing.T) book.Repository {
		clock := time.Date(2026, 1, 1, 0, 0, 0, 0, time.UTC)
		return New(func() time.Time { clock = clock.Add(time.Second); return clock })
	})
}
```

```go
// Fichier : postgres/postgres.go
// Package postgres implémente book.Repository avec PostgreSQL.
package postgres

import (
	"context"
	"database/sql"
	"errors"
	"fmt"

	"github.com/jackc/pgx/v5/pgconn"

	"exemple/book"
)

const Schema = `
	CREATE TABLE IF NOT EXISTS books (
		id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
		title      text NOT NULL,
		author     text NOT NULL,
		isbn       text NOT NULL UNIQUE,
		created_at timestamptz NOT NULL DEFAULT clock_timestamp()
	);
	CREATE INDEX IF NOT EXISTS books_author ON books (author, created_at, id);`

// DBTX est satisfaite par *sql.DB et *sql.Tx : le même Repo fonctionne dans et hors transaction.
type DBTX interface {
	ExecContext(ctx context.Context, query string, args ...any) (sql.Result, error)
	QueryContext(ctx context.Context, query string, args ...any) (*sql.Rows, error)
	QueryRowContext(ctx context.Context, query string, args ...any) *sql.Row
}

type Repo struct{ db DBTX }

func New(db DBTX) *Repo { return &Repo{db: db} }

const columns = `id, title, author, isbn, created_at`

type scanner interface{ Scan(dest ...any) error }

func scanBook(s scanner) (book.Book, error) {
	var b book.Book
	err := s.Scan(&b.ID, &b.Title, &b.Author, &b.ISBN, &b.CreatedAt)
	b.CreatedAt = b.CreatedAt.UTC()
	return b, err
}

func (r *Repo) Create(ctx context.Context, b *book.Book) error {
	err := r.db.QueryRowContext(ctx,
		`INSERT INTO books (title, author, isbn) VALUES ($1, $2, $3) RETURNING id, created_at`,
		b.Title, b.Author, b.ISBN).Scan(&b.ID, &b.CreatedAt)
	var pgErr *pgconn.PgError
	if errors.As(err, &pgErr) && pgErr.Code == "23505" {
		return fmt.Errorf("isbn %s : %w", b.ISBN, book.ErrDuplicate)
	}
	if err != nil {
		return err
	}
	b.CreatedAt = b.CreatedAt.UTC()
	return nil
}

func (r *Repo) Get(ctx context.Context, id int64) (book.Book, error) {
	b, err := scanBook(r.db.QueryRowContext(ctx, `SELECT `+columns+` FROM books WHERE id = $1`, id))
	if errors.Is(err, sql.ErrNoRows) {
		return book.Book{}, fmt.Errorf("livre %d : %w", id, book.ErrNotFound)
	}
	return b, err
}

func (r *Repo) ListByAuthor(ctx context.Context, author string) ([]book.Book, error) {
	rows, err := r.db.QueryContext(ctx,
		`SELECT `+columns+` FROM books WHERE author = $1 ORDER BY created_at, id`, author)
	if err != nil {
		return nil, err
	}
	defer rows.Close()
	var out []book.Book
	for rows.Next() {
		b, err := scanBook(rows)
		if err != nil {
			return nil, err
		}
		out = append(out, b)
	}
	return out, rows.Err()
}
```

```go
// Fichier : postgres/postgres_test.go
package postgres

import (
	"context"
	"crypto/rand"
	"database/sql"
	"fmt"
	"os"
	"strings"
	"testing"

	_ "github.com/jackc/pgx/v5/stdlib"

	"exemple/book"
	"exemple/book/booktest"
)

// newTestDB crée un SCHÉMA propre au test, y applique le schéma de l'application, et le
// supprime à la fin. Les tests sont isolés et peuvent s'exécuter en parallèle.
func newTestDB(t *testing.T) *sql.DB {
	t.Helper()
	dsn := os.Getenv("DATABASE_URL")
	if dsn == "" {
		t.Skip("DATABASE_URL non définie : test d'intégration ignoré")
	}
	admin, err := sql.Open("pgx", dsn)
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { admin.Close() })
	// 12 caractères aléatoires, en minuscules (PostgreSQL replie les identifiants non cités).
	schema := "test_" + strings.ToLower(rand.Text()[:12])
	if _, err := admin.ExecContext(t.Context(), `CREATE SCHEMA `+schema); err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() {
		// PAS t.Context() : il est déjà annulé quand les fonctions de Cleanup s'exécutent.
		if _, err := admin.ExecContext(context.Background(), `DROP SCHEMA `+schema+` CASCADE`); err != nil {
			t.Errorf("nettoyage du schéma %s : %v", schema, err)
		}
	})
	db, err := sql.Open("pgx", fmt.Sprintf("%s&search_path=%s", dsn, schema))
	if err != nil {
		t.Fatal(err)
	}
	db.SetMaxOpenConns(4)
	t.Cleanup(func() { db.Close() })
	if _, err := db.ExecContext(t.Context(), Schema); err != nil {
		t.Fatal(err)
	}
	return db
}

func TestContract(t *testing.T) {
	t.Parallel()
	booktest.Run(t, func(t *testing.T) book.Repository { return New(newTestDB(t)) })
}

// Le même Repo dans une transaction : une écriture annulée ne laisse aucune trace.
func TestInsideTransaction(t *testing.T) {
	t.Parallel()
	db := newTestDB(t)
	tx, err := db.BeginTx(t.Context(), nil)
	if err != nil {
		t.Fatal(err)
	}
	b := book.Book{Title: "T", Author: "A", ISBN: "9780306406157"}
	if err := New(tx).Create(t.Context(), &b); err != nil {
		t.Fatal(err)
	}
	tx.Rollback()
	if _, err := New(db).Get(t.Context(), b.ID); err == nil {
		t.Fatal("le livre ne devrait pas exister après Rollback")
	}
}
```

`go test -race -v ./...` (avec `DATABASE_URL`) :

```
ok   exemple/memory      (4 sous-tests du contrat)
ok   exemple/postgres    (les mêmes 4 sous-tests, plus TestInsideTransaction)
```

Sans `DATABASE_URL`, les tests du paquet `postgres` sont signalés `SKIP` et les autres passent.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `book.Repository` dans le paquet du domaine | Défini par le consommateur ; trois méthodes, celles des cas d'usage. |
| `book` n'importe ni `database/sql` ni `pgconn` | Le domaine ne sait pas qu'il existe une base. |
| `booktest.Run(t, newRepo)` | Le contrat, écrit une fois, exécuté par chaque implémentation. |
| `newRepo(t)` à chaque sous-test | Une instance vierge par cas : aucun test ne dépend d'un autre. |
| `memory.Repo` avec horloge injectée | Des dates distinctes et prévisibles, donc un tri vérifiable (N5 L3). |
| `postgres.DBTX` | `*sql.DB` ou `*sql.Tx` : `TestInsideTransaction` utilise le même `Repo` dans une transaction annulée. |
| Traduction `23505` → `ErrDuplicate`, `ErrNoRows` → `ErrNotFound` | Les deux implémentations rendent les **mêmes** erreurs du domaine : le contrat le vérifie. |
| `.UTC()` à la lecture | Le contrat compare les dates avec `Equal`, et l'implémentation ne dépend pas du fuseau de la machine (leçon 2). |
| `DEFAULT clock_timestamp()` | `now()` vaut l'heure de **début de transaction** : plusieurs insertions dans une même transaction auraient la même date. `clock_timestamp()` est l'heure réelle. Le tri garde `id` en second critère de toute façon. |
| `UNIQUE` sur `isbn` | La règle « un ISBN une seule fois » est garantie par la base, même sous concurrence (leçon 4). |
| Index `(author, created_at, id)` | Sert exactement la requête `ListByAuthor` (leçon 8). |
| `newTestDB` : schéma aléatoire, `search_path`, `Cleanup` en `context.Background()` | Isolation, parallélisme (`t.Parallel`), et rien ne reste après les tests. |

## Erreurs fréquentes

1. **Le SQL dans les handlers.**
2. **L'interface dans le paquet de l'implémentation** (`postgres.BookRepository`), que le domaine doit
   alors importer.
3. **Un `Repository[T]` générique** qui force toutes les requêtes dans le même moule.
4. **Laisser fuir `sql.ErrNoRows`** ou les erreurs `pgconn` hors du *repository*.
5. **Tester le *repository* avec des *mocks* de `database/sql`** au lieu d'une vraie base.
6. **Une implémentation mémoire qui ne respecte pas le même contrat** (tri, doublons, erreurs) que la
   vraie : les tests des couches supérieures mentent.
7. **Des tests d'intégration qui partagent des données** : ordre d'exécution significatif, échecs
   aléatoires en parallèle.
8. **`t.Context()` dans `t.Cleanup`** : le nettoyage échoue toujours.
9. **Un *repository* qui ouvre lui-même ses transactions** : impossible de composer deux opérations
   atomiquement.

L'erreur 9 : deux méthodes qui ouvrent chacune **leur** transaction. Chacune est correcte ; les deux ensemble ne sont pas atomiques.

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"os"

	_ "github.com/jackc/pgx/v5/stdlib"
)

// Accounts ouvre lui-même ses transactions : l'appelant ne peut pas les réunir.
type Accounts struct{ db *sql.DB }

func (a Accounts) add(ctx context.Context, id, delta int) error {
	tx, err := a.db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()
	if _, err := tx.ExecContext(ctx, `UPDATE l7_accounts SET balance = balance + $2 WHERE id = $1`, id, delta); err != nil {
		return err
	}
	return tx.Commit() // validé ici, quoi qu'il arrive ensuite
}

func (a Accounts) total(ctx context.Context) (n int) {
	if err := a.db.QueryRowContext(ctx, `SELECT sum(balance) FROM l7_accounts`).Scan(&n); err != nil {
		log.Fatal(err)
	}
	return n
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l7_accounts;
		CREATE TABLE l7_accounts (id int PRIMARY KEY, balance int CHECK (balance BETWEEN 0 AND 100));
		INSERT INTO l7_accounts VALUES (1, 50), (2, 90)`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l7_accounts`)

	accounts := Accounts{db}
	fmt.Println("total avant :", accounts.total(ctx))
	fmt.Println("débit  :", accounts.add(ctx, 1, -20))
	fmt.Println("crédit :", accounts.add(ctx, 2, +20)) // dépasse le plafond du compte 2
	fmt.Println("total après :", accounts.total(ctx), "→ 20 ont disparu")
}
```

Sortie :

```
total avant : 140
débit  : <nil>
crédit : ERROR: new row for relation "l7_accounts" violates check constraint "l7_accounts_balance_check" (SQLSTATE 23514)
total après : 120 → 20 ont disparu
```

## Bonnes pratiques Go

- Interface côté domaine, petite, nommée d'après les usages ; implémentation qui assume son SQL.
- Traduction des erreurs et des types **à la frontière**, et nulle part ailleurs.
- `DBTX` pour que les *repositories* se composent dans une transaction décidée par l'appelant.
- Une suite de contrat par interface de stockage, exécutée par chaque implémentation.
- Tests d'intégration contre une vraie base, isolés (schéma, base modèle ou conteneur), parallèles,
  ignorés proprement sans `DATABASE_URL`.
- Nettoyage en `context.Background()`, erreur vérifiée.

La structure recommandée en un seul fichier : petite interface côté domaine, implémentation sur `DBTX`, traduction à la frontière, horloge du domaine en UTC.

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"log"
	"os"
	"time"

	_ "github.com/jackc/pgx/v5/stdlib"
)

// ---- Domaine

var ErrExpired = errors.New("session expirée ou inconnue")

type Session struct {
	Token   string
	User    string
	Expires time.Time
}

type SessionStore interface {
	Save(ctx context.Context, s Session) error
	Find(ctx context.Context, token string, now time.Time) (Session, error)
}

type Auth struct {
	Store SessionStore
	Now   func() time.Time
}

func (a Auth) Login(ctx context.Context, token, user string) error {
	return a.Store.Save(ctx, Session{Token: token, User: user, Expires: a.Now().Add(time.Hour)})
}

func (a Auth) User(ctx context.Context, token string) (string, error) {
	s, err := a.Store.Find(ctx, token, a.Now())
	return s.User, err
}

// ---- PostgreSQL

type DBTX interface {
	ExecContext(ctx context.Context, query string, args ...any) (sql.Result, error)
	QueryRowContext(ctx context.Context, query string, args ...any) *sql.Row
}

type pgSessions struct{ q DBTX }

// Save assume PostgreSQL : ON CONFLICT fait « insérer ou prolonger » en une instruction atomique.
func (p pgSessions) Save(ctx context.Context, s Session) error {
	_, err := p.q.ExecContext(ctx, `INSERT INTO l7_sessions (token, username, expires) VALUES ($1, $2, $3)
		ON CONFLICT (token) DO UPDATE SET expires = EXCLUDED.expires`, s.Token, s.User, s.Expires)
	return err
}

func (p pgSessions) Find(ctx context.Context, token string, now time.Time) (Session, error) {
	s := Session{Token: token}
	err := p.q.QueryRowContext(ctx, `SELECT username, expires FROM l7_sessions
		WHERE token = $1 AND expires > $2`, token, now).Scan(&s.User, &s.Expires)
	if errors.Is(err, sql.ErrNoRows) {
		return Session{}, ErrExpired
	}
	s.Expires = s.Expires.UTC()
	return s, err
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l7_sessions;
		CREATE TABLE l7_sessions (token text PRIMARY KEY, username text NOT NULL, expires timestamptz NOT NULL)`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l7_sessions`)

	now := time.Date(2026, 1, 1, 12, 0, 0, 0, time.UTC)
	auth := Auth{Store: pgSessions{db}, Now: func() time.Time { return now }}
	fmt.Println(auth.Login(ctx, "jeton-1", "awa"))
	fmt.Println(auth.User(ctx, "jeton-1"))
	now = now.Add(2 * time.Hour) // l'horloge injectée : pas d'attente dans la démonstration
	_, err = auth.User(ctx, "jeton-1")
	fmt.Println(err, errors.Is(err, ErrExpired))
}
```

Sortie :

```
<nil>
awa <nil>
session expirée ou inconnue true
```

## Ce que je dois retenir

- Le *repository* isole le **domaine** du SQL ; il n'isole pas le SQL de PostgreSQL.
- Interface définie par le consommateur, peu de méthodes, erreurs du domaine.
- `DBTX` : le même code dans et hors transaction.
- Suite de contrat : toutes les implémentations se comportent pareil, et on le prouve.
- Le SQL se teste contre une vraie base ; un schéma par test donne isolation et parallélisme.

---

➡️ [Exercices](exercices.md)
