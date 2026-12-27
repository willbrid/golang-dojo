# Leçon 2 — Requêtes et scan

> Écrire une requête est facile ; **lire** son résultat correctement l'est moins. Une colonne `NULL`
> qui fait échouer un `Scan` en production, une erreur qui survient à la troisième ligne et qu'on ne
> voit pas, un `Rows` jamais fermé qui retient une connexion : ce sont les bugs de base de données les
> plus courants en Go. Cette leçon couvre la lecture d'une ligne, de plusieurs lignes, des `NULL`, et
> l'écriture de types personnalisés qui savent entrer et sortir de la base.

## Objectifs

1. Lire une ligne avec `QueryRowContext` et reconnaître `sql.ErrNoRows`.
2. Parcourir plusieurs lignes avec `QueryContext` **sans** oublier `Close` ni `Err`.
3. Lire les colonnes `NULL` avec `sql.Null[T]` ou un pointeur.
4. Connaître les correspondances de types PostgreSQL ↔ Go qui piègent (`numeric`, `timestamptz`,
   tableaux, `jsonb`).
5. Écrire un type qui implémente `sql.Scanner` et `driver.Valuer`.

## Explication

### Une ligne : `QueryRowContext` et `sql.ErrNoRows`

```go
var title string
err := db.QueryRowContext(ctx, `SELECT title FROM books WHERE id = $1`, id).Scan(&title)
```

`QueryRowContext` ne rend pas d'erreur : elle est **reportée** au `Scan`, qui est obligatoire (sans lui,
la connexion n'est pas rendue au pool). Si la requête ne produit aucune ligne, `Scan` rend la sentinelle
`sql.ErrNoRows` :

```
sql: no rows in result set
```

C'est le cas « introuvable » ; le *repository* la traduit en erreur du **domaine** (N7 L5), pour que les
couches supérieures ne dépendent pas de `database/sql` :

```go
if errors.Is(err, sql.ErrNoRows) {
	return Book{}, fmt.Errorf("livre %d : %w", id, ErrNotFound)
}
```

Si la requête produit **plusieurs** lignes, `QueryRow` lit la première et ignore les autres, sans
erreur. Une requête par identifiant ne devrait jamais en produire plusieurs ; si elle peut, c'est un
`Query`.

`Scan` prend **autant de destinations que de colonnes**, dans l'ordre du `SELECT` :

```
sql: expected 2 destination arguments in Scan, not 1
```

D'où la règle : jamais `SELECT *` dans du code (l'ajout d'une colonne à la table casse tous les `Scan`),
toujours la liste explicite des colonnes.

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

// ErrNotFound appartient au domaine : l'appelant n'a pas besoin de connaître database/sql.
var ErrNotFound = errors.New("livre introuvable")

func titleOf(ctx context.Context, db *sql.DB, id int64) (string, error) {
	var title string
	err := db.QueryRowContext(ctx, `SELECT title FROM l2_one WHERE id = $1`, id).Scan(&title)
	if errors.Is(err, sql.ErrNoRows) {
		return "", fmt.Errorf("livre %d : %w", id, ErrNotFound)
	}
	return title, err
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l2_one;
		CREATE TABLE l2_one (id bigint PRIMARY KEY, title text NOT NULL);
		INSERT INTO l2_one VALUES (1, 'Germinal'), (2, 'Nana')`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l2_one`)

	fmt.Println(titleOf(ctx, db, 1))
	_, err = titleOf(ctx, db, 99)
	fmt.Println(err, "→ ErrNotFound ?", errors.Is(err, ErrNotFound))

	// Sans enveloppe, l'erreur brute est la sentinelle de database/sql.
	var title string
	err = db.QueryRowContext(ctx, `SELECT title FROM l2_one WHERE id = 99`).Scan(&title)
	fmt.Println(err)

	// Une faute dans le SQL n'apparaît, elle aussi, qu'au Scan.
	row := db.QueryRowContext(ctx, `SELECT titre FROM l2_one`)
	fmt.Println("au Scan :", row.Scan(&title))

	// Plusieurs lignes : la première est rendue, les autres sont ignorées sans erreur.
	err = db.QueryRowContext(ctx, `SELECT title FROM l2_one ORDER BY id`).Scan(&title)
	fmt.Println("deux lignes possibles :", title, err)

	// Autant de destinations que de colonnes.
	err = db.QueryRowContext(ctx, `SELECT id, title FROM l2_one WHERE id = 1`).Scan(&title)
	fmt.Println(err)

	// Un agrégat rend toujours une ligne : jamais ErrNoRows, même sur zéro livre.
	var n int
	err = db.QueryRowContext(ctx, `SELECT count(*) FROM l2_one WHERE id > 1000`).Scan(&n)
	fmt.Println("count :", n, err)
}
```

Sortie :

```
Germinal <nil>
livre 99 : livre introuvable → ErrNotFound ? true
sql: no rows in result set
au Scan : ERROR: column "titre" does not exist (SQLSTATE 42703)
deux lignes possibles : Germinal <nil>
sql: expected 2 destination arguments in Scan, not 1
count : 0 <nil>
```

### Plusieurs lignes : le patron complet

```go
rows, err := db.QueryContext(ctx, `SELECT id, title FROM books ORDER BY id`)
if err != nil {
	return nil, err
}
defer rows.Close()

var books []Book
for rows.Next() {
	var b Book
	if err := rows.Scan(&b.ID, &b.Title); err != nil {
		return nil, err
	}
	books = append(books, b)
}
return books, rows.Err()
```

Chacune des quatre parties compte :

- **`defer rows.Close()`** : tant qu'un `Rows` est ouvert, il **tient une connexion** du pool. Le parcours
  complet ferme `rows` automatiquement, mais un `return` au milieu de la boucle (erreur de `Scan`,
  limite atteinte) le laisse ouvert. Le `defer` couvre tous les chemins. Un `Rows` oublié par requête
  HTTP, et le pool est vide au bout de quelques minutes (leçon 5).
- **`rows.Next()`** rend `false` à la fin des lignes… **ou** en cas d'erreur.
- **`rows.Scan`** dans la boucle, avec les mêmes règles que pour `QueryRow`.
- **`rows.Err()`** distingue les deux fins. Une erreur peut survenir **pendant** le parcours, après que
  des lignes ont déjà été reçues. Mesuré, avec une division par zéro à la troisième ligne :

  ```go
  rows, err := db.QueryContext(ctx, `SELECT 10 / (3 - n) FROM generate_series(1, 5) AS n`)
  // err == nil : la requête a démarré
  // la boucle reçoit 5 puis 10, puis Next rend false
  // rows.Err() : ERROR: division by zero (SQLSTATE 22012)
  ```

  Sans `rows.Err()`, la fonction rendrait **deux livres sur cinq** comme si c'était le résultat complet.
  La même chose arrive si la connexion tombe ou si le contexte est annulé au milieu.

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"os"
	"time"

	_ "github.com/jackc/pgx/v5/stdlib"
)

type Book struct {
	ID    int64
	Title string
}

func list(ctx context.Context, db *sql.DB, query string, args ...any) ([]Book, error) {
	rows, err := db.QueryContext(ctx, query, args...)
	if err != nil {
		return nil, err // la requête n'a pas démarré : rows est nil, rien à fermer
	}
	defer rows.Close()

	var books []Book
	for rows.Next() {
		var b Book
		if err := rows.Scan(&b.ID, &b.Title); err != nil {
			return nil, err // le defer ferme rows
		}
		books = append(books, b)
	}
	return books, rows.Err()
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	fmt.Println(list(ctx, db, `SELECT n, 'livre ' || n FROM generate_series(1, 3) AS n`))

	// Zéro ligne : une slice nil, et aucune erreur. ErrNoRows n'existe qu'avec QueryRow.
	books, err := list(ctx, db, `SELECT 1, 'x' WHERE false`)
	fmt.Println(books == nil, len(books), err)

	// Tant que rows est ouvert, une connexion est utilisée. Close la rend.
	rows, err := db.QueryContext(ctx, `SELECT generate_series(1, 100000)`)
	if err != nil {
		log.Fatal(err)
	}
	rows.Next()
	fmt.Println("rows ouvert : utilisées =", db.Stats().InUse)
	fmt.Println("Close :", rows.Close(), "| deux fois :", rows.Close()) // Close peut être répété
	fmt.Println("rows fermé  : utilisées =", db.Stats().InUse)

	// L'annulation au milieu du parcours : Next rend false, seul Err dit pourquoi.
	short, cancel := context.WithTimeout(ctx, 200*time.Millisecond)
	defer cancel()
	// (Lignes longues : le serveur les envoie au fur et à mesure au lieu de les garder en tampon.)
	rows, err = db.QueryContext(short, `SELECT n, repeat('x', 10000), pg_sleep(0.02) FROM generate_series(1, 100) AS n`)
	if err != nil {
		log.Fatal(err)
	}
	defer rows.Close()
	n := 0
	for rows.Next() {
		n++
	}
	fmt.Println("des lignes reçues ?", n > 0, "| parcours complet ?", n == 100, "| Err signale l'arrêt ?", rows.Err() != nil)
}
```

Sortie :

```
[{1 livre 1} {2 livre 2} {3 livre 3}] <nil>
true 0 <nil>
rows ouvert : utilisées = 1
Close : <nil> | deux fois : <nil>
rows fermé  : utilisées = 0
des lignes reçues ? true | parcours complet ? false | Err signale l'arrêt ? true
```

### Un seul endroit sait lire une ligne

`*sql.Row` et `*sql.Rows` ont tous deux une méthode `Scan(dest ...any) error`. Une petite interface
(côté consommateur, N2 L4) permet d'écrire **une** fonction de lecture, utilisée par la requête « par
identifiant » comme par la liste :

```go
type rowScanner interface{ Scan(dest ...any) error }

const bookColumns = `id, title, year, tags, created_at`

func scanBook(r rowScanner) (Book, error) {
	var b Book
	err := r.Scan(&b.ID, &b.Title, &b.Year, &b.Tags, &b.CreatedAt)
	return b, err
}
```

La liste des colonnes et l'ordre des destinations sont côte à côte : ajouter une colonne, c'est modifier
deux lignes voisines.

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"os"
	"time"

	_ "github.com/jackc/pgx/v5/stdlib"
)

type Loan struct {
	ID     int64
	Reader string
	Due    time.Time
}

// rowScanner est satisfaite par *sql.Row et par *sql.Rows. Le compilateur le vérifie ici.
type rowScanner interface{ Scan(dest ...any) error }

var (
	_ rowScanner = (*sql.Row)(nil)
	_ rowScanner = (*sql.Rows)(nil)
)

// Les colonnes et les destinations, côte à côte et dans le même ordre.
const loanColumns = `id, reader, due`

func scanLoan(r rowScanner) (Loan, error) {
	var l Loan
	err := r.Scan(&l.ID, &l.Reader, &l.Due)
	l.Due = l.Due.UTC() // une normalisation écrite une fois vaut pour toutes les requêtes
	return l, err
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l2_loans;
		CREATE TABLE l2_loans (due timestamptz NOT NULL, reader text NOT NULL, id bigint PRIMARY KEY);
		INSERT INTO l2_loans VALUES ('2026-03-01 10:00+01', 'Awa', 1), ('2026-03-08 10:00+01', 'Léo', 2)`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l2_loans`)

	// Une ligne.
	one, err := scanLoan(db.QueryRowContext(ctx, `SELECT `+loanColumns+` FROM l2_loans WHERE id = $1`, 2))
	fmt.Println(one.ID, one.Reader, one.Due.Format(time.RFC3339), err)

	// Plusieurs lignes, avec la même fonction.
	rows, err := db.QueryContext(ctx, `SELECT `+loanColumns+` FROM l2_loans ORDER BY due`)
	if err != nil {
		log.Fatal(err)
	}
	defer rows.Close()
	for rows.Next() {
		l, err := scanLoan(rows)
		if err != nil {
			log.Fatal(err)
		}
		fmt.Println("-", l.ID, l.Reader, l.Due.Format(time.RFC3339))
	}
	if err := rows.Err(); err != nil {
		log.Fatal(err)
	}

	// Avec SELECT *, l'ordre est celui de la TABLE (due, reader, id), pas celui de scanLoan.
	_, err = scanLoan(db.QueryRowContext(ctx, `SELECT * FROM l2_loans WHERE id = 1`))
	fmt.Println("SELECT * échoue :", err != nil)
}
```

Sortie :

```
2 Léo 2026-03-08T09:00:00Z <nil>
- 1 Awa 2026-03-01T09:00:00Z
- 2 Léo 2026-03-08T09:00:00Z
SELECT * échoue : true
```

### Les `NULL`

En SQL, `NULL` signifie « pas de valeur ». En Go, une `string` ou un `int` ont **toujours** une valeur.
Lire un `NULL` dans une `string` échoue :

```
sql: Scan error on column index 0, name "text": converting NULL to string is unsupported
```

Trois solutions, à choisir par colonne :

| Destination | `NULL` devient | Quand |
|---|---|---|
| `sql.Null[T]` (Go 1.22+) | `{V: zéro, Valid: false}` | le cas général : explicite, sans allocation |
| `*T` (pointeur) | `nil` | pratique si la struct est aussi encodée en JSON (`null`) |
| `sql.NullString`, `sql.NullInt64`… | idem `Null[T]` | code antérieur à Go 1.22 ; même idée, un type par type de base |
| `COALESCE(col, '')` dans le SQL | la valeur par défaut | quand l'absence et la valeur zéro ont **le même sens** métier |

`sql.Null[T]` fonctionne dans les deux sens : comme destination de `Scan`, et comme **paramètre** (un
`Null[T]` avec `Valid: false` est envoyé comme `NULL`).

La meilleure solution reste en amont : **`NOT NULL` sur toute colonne qui n'a pas de raison d'être
nulle**. Chaque colonne nullable est un `if` de plus dans le code, pour toujours.

Les quatre solutions du tableau, sur la même colonne, puis le sens inverse (écrire un `NULL`).

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"encoding/json"
	"fmt"
	"log"
	"os"

	_ "github.com/jackc/pgx/v5/stdlib"
)

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	for _, q := range []string{`SELECT 'Folio'`, `SELECT NULL::text`} {
		fmt.Println("==", q)
		row := func() *sql.Row { return db.QueryRowContext(ctx, q) }

		var s string
		fmt.Printf("string         : err=%v\n", row().Scan(&s))
		var n sql.Null[string]
		err := row().Scan(&n)
		fmt.Printf("sql.Null       : V=%q Valid=%t err=%v\n", n.V, n.Valid, err)
		var p *string
		err = row().Scan(&p) // on passe un **string : Scan peut y mettre nil
		js, _ := json.Marshal(map[string]*string{"editeur": p})
		fmt.Printf("*string        : nil=%t err=%v json=%s\n", p == nil, err, js)
		var old sql.NullString
		err = row().Scan(&old)
		fmt.Printf("sql.NullString : String=%q Valid=%t err=%v\n", old.String, old.Valid, err)
		err = db.QueryRowContext(ctx, `SELECT COALESCE((`+q+`), 'inconnu')`).Scan(&s)
		fmt.Printf("COALESCE       : %q err=%v\n", s, err)
	}

	// Dans l'autre sens : Valid=false et un pointeur nil sont envoyés comme NULL.
	fmt.Println("== en paramètre")
	isNull := func(v any) (null bool) {
		if err := db.QueryRowContext(ctx, `SELECT $1::int IS NULL`, v).Scan(&null); err != nil {
			log.Fatal(err)
		}
		return null
	}
	var nilInt *int
	fmt.Println("Null{0, false} :", isNull(sql.Null[int]{}))
	fmt.Println("Null{0, true}  :", isNull(sql.Null[int]{V: 0, Valid: true}))
	fmt.Println("(*int)(nil)    :", isNull(nilInt))
	fmt.Println("0              :", isNull(0)) // la valeur zéro n'est PAS NULL
}
```

Sortie :

```
== SELECT 'Folio'
string         : err=<nil>
sql.Null       : V="Folio" Valid=true err=<nil>
*string        : nil=false err=<nil> json={"editeur":"Folio"}
sql.NullString : String="Folio" Valid=true err=<nil>
COALESCE       : "Folio" err=<nil>
== SELECT NULL::text
string         : err=sql: Scan error on column index 0, name "text": converting NULL to string is unsupported
sql.Null       : V="" Valid=false err=<nil>
*string        : nil=true err=<nil> json={"editeur":null}
sql.NullString : String="" Valid=false err=<nil>
COALESCE       : "inconnu" err=<nil>
== en paramètre
Null{0, false} : true
Null{0, true}  : false
(*int)(nil)    : true
0              : false
```

### Correspondances de types qui piègent

Mesuré avec pgx et `database/sql` :

| PostgreSQL | Go | Attention |
|---|---|---|
| `text`, `varchar` | `string` | — |
| `integer`, `bigint` | `int`, `int64` | une valeur trop grande pour la destination : `value out of range` |
| `numeric` | `string`, ou un type décimal | dans un `float64` : `12345678901234567890.123456789` devient `1.2345678901234567e+19`. **Jamais** de `float64` pour de l'argent (N4 L3). |
| `timestamptz` | `time.Time` | rendu dans le fuseau **local de la machine** ; comparer et stocker en UTC (`.UTC()`). |
| `timestamp` (sans fuseau) | `time.Time` | rendu en UTC, mais l'instant réel est ambigu : préférer `timestamptz` partout. |
| `jsonb` | `[]byte`, `string`, ou un type `Scanner` | directement dans une `map` ou une struct : selon la version du pilote, voir ci-dessous. |
| `text[]` | `[]string`, selon la version du pilote | sinon `unsupported Scan … into type *[]string` ; voir ci-dessous. |

Les deux dernières lignes dépendent du pilote. Go 1.27 a ajouté à `database/sql/driver` l'interface
`RowsColumnScanner`, qui laisse un pilote écrire lui-même dans la destination. Mesuré avec Go 1.27 : pgx
v5.13.0 l'utilise, et `Scan(&tags)` remplit un `[]string` (comme une `map` ou une struct depuis du
`jsonb`) ; pgx v5.10.0 ne le fait pas et rend `unsupported Scan`. Avec un pilote ou un Go plus ancien,
pgx fournit pour les tableaux un adaptateur qui fait le pont :

```go
import "github.com/jackc/pgx/v5/pgtype"

m := pgtype.NewMap()
var tags []string
err := db.QueryRowContext(ctx, `SELECT tags FROM books WHERE id = $1`, id).Scan(m.SQLScanner(&tags))
```

Dans l'autre sens, un `[]string` passé en paramètre est accepté tel quel par pgx.

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"encoding/json"
	"fmt"
	"log"
	"os"
	"time"

	"github.com/jackc/pgx/v5/pgtype"
	_ "github.com/jackc/pgx/v5/stdlib"
)

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	read := func(expr string, dest any) error {
		return db.QueryRowContext(ctx, `SELECT `+expr).Scan(dest) // expr : écrite ici, jamais reçue
	}

	// Un entier trop grand pour la destination est refusé, jamais tronqué.
	var small int16
	fmt.Println("100000 dans un int16 :", read(`100000`, &small))

	// numeric : exact dans une string, arrondi dans un float64.
	const price = `12345678901234567890.123456789::numeric`
	var s string
	var f float64
	fmt.Println(read(price, &s), s)
	fmt.Println(read(price, &f), f)

	// timestamptz : le même instant, affiché dans le fuseau de la machine (ici TZ=Europe/Paris).
	var t time.Time
	fmt.Println(read(`timestamptz '2026-07-14 08:00:00+00'`, &t), t.Format(time.RFC3339), "=", t.UTC().Format(time.RFC3339))
	// timestamp sans fuseau : les mêmes chiffres, étiquetés UTC.
	fmt.Println(read(`timestamp '2026-07-14 08:00:00'`, &t), t.Format(time.RFC3339))

	// jsonb : les octets, puis json.Unmarshal. Fonctionne avec toutes les versions.
	var raw []byte
	var doc struct{ Pages int }
	fmt.Println(read(`'{"pages": 320}'::jsonb`, &raw), string(raw), json.Unmarshal(raw, &doc), doc.Pages)

	// text[] : directement (pgx récent et Go 1.27), ou avec l'adaptateur de pgx (toutes versions).
	var direct, adapted []string
	fmt.Println(read(`ARRAY['roman', 'classique']`, &direct), direct, len(direct))
	m := pgtype.NewMap()
	fmt.Println(read(`ARRAY['roman', 'classique']`, m.SQLScanner(&adapted)), adapted, len(adapted))
}
```

Sortie :

```
100000 dans un int16 : sql: Scan error on column index 0, name "?column?": converting driver.Value type int64 ("100000") to a int16: value out of range
<nil> 12345678901234567890.123456789
<nil> 1.2345678901234567e+19
<nil> 2026-07-14T10:00:00+02:00 = 2026-07-14T08:00:00Z
<nil> 2026-07-14T08:00:00Z
<nil> {"pages": 320} <nil> 320
<nil> [roman classique] 2
<nil> [roman classique] 2
```

### `Scanner` et `Valuer` : apprendre la base à un type

Deux interfaces d'une méthode, que `database/sql` consulte avant toute conversion :

```go
// database/sql : lire une colonne dans le type.
type Scanner interface {
	Scan(src any) error
}

// database/sql/driver : convertir le type en valeur envoyable.
type Valuer interface {
	Value() (driver.Value, error)
}
```

`src` est la valeur brute rendue par le pilote : `int64`, `float64`, `bool`, `[]byte`, `string`,
`time.Time` ou `nil` (pour `NULL`). `driver.Value` doit être l'un de ces types. `Scan` est une méthode
à **récepteur pointeur** (elle modifie la valeur) ; `Value` une méthode à **récepteur valeur** (pour
fonctionner avec une valeur comme avec un pointeur, N2 L3).

Usages typiques : un identifiant typé, une valeur validée (un `ISBN` qui refuse d'être lu s'il est
invalide), un montant en centimes, une liste stockée en `jsonb`, une énumération stockée en texte.

Ici, une énumération stockée en texte. Les règles sont dans le type : aucune requête ne peut ni lire ni écrire un statut inconnu.

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"database/sql/driver"
	"fmt"
	"log"
	"os"
	"slices"

	_ "github.com/jackc/pgx/v5/stdlib"
)

// Status est un entier en Go, un mot dans la base.
type Status int

const (
	Draft Status = iota
	Published
	Archived
)

var statusNames = []string{"brouillon", "publié", "archivé"}

func (s Status) String() string {
	if s < 0 || int(s) >= len(statusNames) {
		return fmt.Sprintf("Status(%d)", int(s))
	}
	return statusNames[s]
}

// Value : récepteur valeur, pour fonctionner avec un Status comme avec un *Status.
func (s Status) Value() (driver.Value, error) {
	if s < 0 || int(s) >= len(statusNames) {
		return nil, fmt.Errorf("statut inconnu : %d", int(s))
	}
	return statusNames[s], nil
}

// Scan : récepteur pointeur, puisqu'elle modifie la valeur.
func (s *Status) Scan(src any) error {
	var name string
	switch v := src.(type) {
	case string:
		name = v
	case []byte: // selon le pilote, un texte arrive en string ou en []byte
		name = string(v)
	default: // nil (NULL) compris
		return fmt.Errorf("statut : type %T inattendu", src)
	}
	i := slices.Index(statusNames, name)
	if i < 0 {
		return fmt.Errorf("statut inconnu : %q", name)
	}
	*s = Status(i)
	return nil
}

// Vérifiées à la compilation : une signature fausse serait ignorée en silence par database/sql.
var (
	_ sql.Scanner   = (*Status)(nil)
	_ driver.Valuer = Status(0)
)

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	// Aller-retour : Value à l'envoi, Scan à la lecture.
	var text string
	var back Status
	err = db.QueryRowContext(ctx, `SELECT $1::text, $1::text`, Published).Scan(&text, &back)
	fmt.Printf("%q %v %v\n", text, back, err)

	// Une valeur invalide est refusée avant l'envoi…
	err = db.QueryRowContext(ctx, `SELECT $1::text`, Status(9)).Scan(&text)
	fmt.Println("écriture :", err)
	// … et à la lecture.
	fmt.Println("lecture  :", db.QueryRowContext(ctx, `SELECT 'perdu'`).Scan(&back))
	fmt.Println("NULL     :", db.QueryRowContext(ctx, `SELECT NULL::text`).Scan(&back))

	// sql.Null[T] utilise le Scan de T : la colonne peut être NULL sans changer Status.
	var maybe sql.Null[Status]
	err = db.QueryRowContext(ctx, `SELECT NULL::text`).Scan(&maybe)
	fmt.Println("Null     :", maybe.Valid, err)
	err = db.QueryRowContext(ctx, `SELECT 'archivé'`).Scan(&maybe)
	fmt.Println("Null     :", maybe.Valid, maybe.V, err)
}
```

Sortie :

```
"publié" publié <nil>
écriture : failed to encode args[0]: unable to encode 9 into text format for text (OID 25): statut inconnu : 9
lecture  : sql: Scan error on column index 0, name "?column?": statut inconnu : "perdu"
NULL     : sql: Scan error on column index 0, name "text": statut : type <nil> inattendu
Null     : false <nil>
Null     : true archivé <nil>
```

## Exemple

```go
package main

import (
	"context"
	"database/sql"
	"database/sql/driver"
	"encoding/json"
	"errors"
	"fmt"
	"log"
	"os"
	"time"

	_ "github.com/jackc/pgx/v5/stdlib"
)

// Tags est stocké dans une colonne jsonb : Valuer pour écrire, Scanner pour lire.
type Tags []string

func (t Tags) Value() (driver.Value, error) {
	if t == nil {
		t = Tags{} // jamais de NULL : un tableau JSON vide
	}
	return json.Marshal(t)
}

func (t *Tags) Scan(src any) error {
	switch v := src.(type) {
	case []byte:
		return json.Unmarshal(v, t)
	case string:
		return json.Unmarshal([]byte(v), t)
	case nil:
		*t = nil
		return nil
	default:
		return fmt.Errorf("Tags : type %T non géré", src)
	}
}

type Book struct {
	ID        int64
	Title     string
	Year      sql.Null[int] // colonne NULL autorisée : année inconnue
	Tags      Tags
	CreatedAt time.Time
}

var ErrNotFound = errors.New("livre introuvable")

// rowScanner est satisfaite par *sql.Row ET *sql.Rows : un seul endroit sait lire un livre.
type rowScanner interface {
	Scan(dest ...any) error
}

const bookColumns = `id, title, year, tags, created_at`

func scanBook(r rowScanner) (Book, error) {
	var b Book
	err := r.Scan(&b.ID, &b.Title, &b.Year, &b.Tags, &b.CreatedAt)
	return b, err
}

func insertBook(ctx context.Context, db *sql.DB, b *Book) error {
	return db.QueryRowContext(ctx,
		`INSERT INTO l2_books (title, year, tags) VALUES ($1, $2, $3)
		 RETURNING id, created_at`,
		b.Title, b.Year, b.Tags,
	).Scan(&b.ID, &b.CreatedAt)
}

func getBook(ctx context.Context, db *sql.DB, id int64) (Book, error) {
	b, err := scanBook(db.QueryRowContext(ctx,
		`SELECT `+bookColumns+` FROM l2_books WHERE id = $1`, id))
	if errors.Is(err, sql.ErrNoRows) {
		return Book{}, fmt.Errorf("livre %d : %w", id, ErrNotFound)
	}
	return b, err
}

func listBooks(ctx context.Context, db *sql.DB, tag string) ([]Book, error) {
	rows, err := db.QueryContext(ctx,
		`SELECT `+bookColumns+` FROM l2_books WHERE tags ? $1 ORDER BY id`, tag)
	if err != nil {
		return nil, err
	}
	defer rows.Close() // rend la connexion au pool, même en cas de retour anticipé

	var books []Book
	for rows.Next() {
		b, err := scanBook(rows)
		if err != nil {
			return nil, err
		}
		books = append(books, b)
	}
	return books, rows.Err() // une erreur PENDANT le parcours n'apparaît qu'ici
}

func main() {
	if err := run(context.Background()); err != nil {
		log.Fatal(err)
	}
}

func run(ctx context.Context) error {
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		return err
	}
	defer db.Close()

	if _, err := db.ExecContext(ctx, `
		DROP TABLE IF EXISTS l2_books;
		CREATE TABLE l2_books (
			id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
			title      text NOT NULL,
			year       int,
			tags       jsonb NOT NULL DEFAULT '[]',
			created_at timestamptz NOT NULL DEFAULT now()
		)`); err != nil {
		return err
	}

	books := []Book{
		{Title: "L'Étranger", Year: sql.Null[int]{V: 1942, Valid: true}, Tags: Tags{"roman", "classique"}},
		{Title: "Manuscrit anonyme", Tags: Tags{"roman"}}, // Year.Valid == false → NULL
		{Title: "Recueil", Tags: nil},
	}
	for i := range books {
		if err := insertBook(ctx, db, &books[i]); err != nil {
			return fmt.Errorf("insert %q : %w", books[i].Title, err)
		}
	}
	fmt.Println("identifiants :", books[0].ID, books[1].ID, books[2].ID)

	list, err := listBooks(ctx, db, "roman")
	if err != nil {
		return err
	}
	for _, b := range list {
		year := "inconnue"
		if b.Year.Valid {
			year = fmt.Sprint(b.Year.V)
		}
		fmt.Printf("%d %-18s année=%-8s tags=%v date=%t\n", b.ID, b.Title, year, b.Tags, !b.CreatedAt.IsZero())
	}

	b, err := getBook(ctx, db, 3)
	fmt.Printf("livre 3 : %q tags=%v (nil=%t) err=%v\n", b.Title, b.Tags, b.Tags == nil, err)

	_, err = getBook(ctx, db, 99)
	fmt.Println("livre 99 :", err, "→ ErrNotFound ?", errors.Is(err, ErrNotFound))
	return nil
}
```

Sortie :

```
identifiants : 1 2 3
1 L'Étranger         année=1942     tags=[roman classique] date=true
2 Manuscrit anonyme  année=inconnue tags=[roman] date=true
livre 3 : "Recueil" tags=[] (nil=false) err=<nil>
livre 99 : livre 99 : livre introuvable → ErrNotFound ? true
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `Tags.Value` (récepteur valeur) | Un `Tags` nil devient `[]` : la colonne est `NOT NULL`, le type le garantit. |
| `Tags.Scan` (récepteur pointeur) | Gère `[]byte` (ce que pgx rend pour `jsonb`), `string` et `nil`, et refuse le reste avec un message clair. |
| `sql.Null[int]` | L'année inconnue est un `NULL` en base, `Valid: false` en Go — dans les deux sens. |
| `rowScanner` + `scanBook` | Une seule fonction de lecture pour `QueryRow` et `Query`. |
| `bookColumns` | La liste des colonnes, jamais `SELECT *`. |
| `RETURNING id, created_at` | Les valeurs calculées par la base (identité, `DEFAULT now()`) reviennent dans la même requête. |
| `errors.Is(err, sql.ErrNoRows)` → `ErrNotFound` | Le reste du programme ne voit pas `database/sql`. |
| `tags ? $1` | `?` est ici l'opérateur `jsonb` « contient la clé » ; aucun conflit avec les paramètres `$n`. |
| `defer rows.Close()` + `rows.Err()` | Les deux garde-fous du parcours. |
| « Recueil » relu avec `tags=[]` | Le nil d'origine a été stocké `[]` et relu comme slice **vide** non nil : un aller-retour en base ne préserve pas toujours la distinction nil/vide. |

## Erreurs fréquentes

1. **Oublier `rows.Close()`** sur un chemin de sortie : connexion retenue, pool épuisé.
2. **Oublier `rows.Err()`** : un résultat partiel pris pour un résultat complet.
3. **Ne pas appeler `Scan` après `QueryRow`** : la connexion n'est pas rendue.
4. **Comparer `err == sql.ErrNoRows`** après avoir enveloppé l'erreur : `errors.Is`.
5. **Laisser `sql.ErrNoRows` remonter** jusqu'au handler, qui doit alors importer `database/sql`.
6. **`SELECT *`** : l'ordre et le nombre des colonnes changent avec la table.
7. **Lire une colonne nullable dans une `string`** : marche en test (aucun `NULL`), casse en production.
8. **`numeric` dans un `float64`** pour un montant.
9. **Comparer des `time.Time` lus en base avec `==`** : fuseau et monotonie diffèrent (N4 L4) ;
   `t.Equal(u)`.
10. **`Scan` avec récepteur valeur** : la méthode modifie une copie, et le type ne satisfait pas
    `sql.Scanner`.

Trois de ces erreurs en action : `Scan` oublié (3), comparaison par `==` (4), dates comparées par `==` (9).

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

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	db.SetMaxOpenConns(1) // une seule connexion : la retenir bloque tout le reste

	// 3. QueryRow sans Scan : la connexion n'est pas rendue.
	forgotten := db.QueryRowContext(ctx, `SELECT 1`)
	short, cancel := context.WithTimeout(ctx, 200*time.Millisecond)
	defer cancel()
	fmt.Println("requête suivante :", db.PingContext(short))
	var n int
	fmt.Println("Scan tardif :", forgotten.Scan(&n), "| requête suivante :", db.PingContext(ctx))

	// 4. L'erreur enveloppée n'est plus égale à la sentinelle ; errors.Is la retrouve.
	err = db.QueryRowContext(ctx, `SELECT 1 WHERE false`).Scan(&n)
	wrapped := fmt.Errorf("lecture : %w", err)
	fmt.Println("== :", wrapped == sql.ErrNoRows, "| errors.Is :", errors.Is(wrapped, sql.ErrNoRows))

	// 9. Le même instant, mais pas la même structure time.Time.
	sent := time.Date(2026, 7, 14, 8, 0, 0, 0, time.UTC)
	var back time.Time
	if err := db.QueryRowContext(ctx, `SELECT $1::timestamptz`, sent).Scan(&back); err != nil {
		log.Fatal(err)
	}
	fmt.Println("== :", back == sent, "| Equal :", back.Equal(sent))
}
```

Sortie :

```
requête suivante : context deadline exceeded
Scan tardif : <nil> | requête suivante : <nil>
== : false | errors.Is : true
== : false | Equal : true
```

## Bonnes pratiques Go

- `QueryRow` + `Scan` immédiat ; `sql.ErrNoRows` traduit en erreur de domaine dans la couche d'accès.
- Le patron `Query` complet, toujours : `defer Close`, `Next`, `Scan`, `Err`.
- Liste de colonnes en constante, à côté de la fonction `scan…` qui la lit.
- `NOT NULL` par défaut dans le schéma ; `sql.Null[T]` pour les vraies absences.
- `timestamptz` en base, UTC dans le code.
- Types `Scanner`/`Valuer` pour les valeurs métier qui ont des règles.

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

var ErrNotFound = errors.New("auteur introuvable")

type Author struct {
	ID        int64
	Name      string
	Died      sql.Null[int] // une vraie absence : l'auteur est peut-être vivant
	CreatedAt time.Time
}

// NOT NULL partout, sauf là où l'absence a un sens.
const schema = `DROP TABLE IF EXISTS l2_authors;
	CREATE TABLE l2_authors (
		id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
		name       text NOT NULL,
		died       int,
		created_at timestamptz NOT NULL DEFAULT now())`

const authorColumns = `id, name, died, created_at`

func scanAuthor(r interface{ Scan(...any) error }) (Author, error) {
	var a Author
	err := r.Scan(&a.ID, &a.Name, &a.Died, &a.CreatedAt)
	a.CreatedAt = a.CreatedAt.UTC()
	return a, err
}

type Authors struct{ db *sql.DB }

func (s Authors) Get(ctx context.Context, id int64) (Author, error) {
	a, err := scanAuthor(s.db.QueryRowContext(ctx, `SELECT `+authorColumns+` FROM l2_authors WHERE id = $1`, id))
	if errors.Is(err, sql.ErrNoRows) {
		return Author{}, fmt.Errorf("auteur %d : %w", id, ErrNotFound)
	}
	return a, err
}

func (s Authors) List(ctx context.Context) ([]Author, error) {
	rows, err := s.db.QueryContext(ctx, `SELECT `+authorColumns+` FROM l2_authors ORDER BY name`)
	if err != nil {
		return nil, err
	}
	defer rows.Close()
	var out []Author
	for rows.Next() {
		a, err := scanAuthor(rows)
		if err != nil {
			return nil, err
		}
		out = append(out, a)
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
	if _, err := db.ExecContext(ctx, schema); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l2_authors`)
	if _, err := db.ExecContext(ctx, `INSERT INTO l2_authors (name, died) VALUES ($1, $2), ($3, $4)`,
		"Zola", 1902, "Ernaux", sql.Null[int]{}); err != nil {
		log.Fatal(err)
	}

	authors := Authors{db}
	list, err := authors.List(ctx)
	if err != nil {
		log.Fatal(err)
	}
	for _, a := range list {
		died := "—"
		if a.Died.Valid {
			died = fmt.Sprint(a.Died.V)
		}
		fmt.Printf("%d %-7s mort=%s fuseau=%s\n", a.ID, a.Name, died, a.CreatedAt.Location())
	}
	_, err = authors.Get(ctx, 42)
	fmt.Println(err, errors.Is(err, ErrNotFound))
}
```

Sortie :

```
2 Ernaux  mort=— fuseau=UTC
1 Zola    mort=1902 fuseau=UTC
auteur 42 : auteur introuvable true
```

## Ce que je dois retenir

- `QueryRow` reporte l'erreur au `Scan` ; « aucune ligne » = `sql.ErrNoRows`.
- `Query` : `defer rows.Close()`, boucle `Next`/`Scan`, puis **`rows.Err()`**.
- Un `NULL` ne rentre pas dans un type Go de base : `sql.Null[T]`, pointeur, ou `NOT NULL`.
- `Scanner` (récepteur pointeur) pour lire, `Valuer` (récepteur valeur) pour écrire.
- Pièges de types : `numeric`, `timestamptz` (fuseau local), tableaux, `jsonb`.

---

➡️ [Exercices](exercices.md)
