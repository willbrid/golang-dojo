# Leçon 1 — `database/sql`

> Presque tous les services Go parlent à une base relationnelle, et presque tous les incidents de
> production qui touchent une base viennent d'un malentendu sur **ce qu'est** l'objet qu'on manipule. On
> croit tenir « une connexion » ; on tient un **pool** de connexions, partagé par toutes les
> goroutines, qui s'ouvre paresseusement et dont chaque connexion a son propre état. Cette leçon pose ce
> modèle, avec PostgreSQL et le pilote pgx.

## Objectifs

1. Comprendre le partage des rôles entre `database/sql` (l'API) et un **pilote** (le protocole).
2. Ouvrir un `*sql.DB`, savoir qu'il s'agit d'un **pool**, et vérifier la connexion avec `PingContext`.
3. Exécuter une instruction avec `ExecContext` et des **paramètres** `$1, $2…`.
4. Savoir que l'état de session (table temporaire, `SET`) appartient à **une** connexion.
5. Situer pgx natif (`pgxpool`) par rapport à `database/sql`.

## Explication

### Deux couches : l'API et le pilote

Le paquet standard `database/sql` définit une API **générique** : ouvrir, exécuter, lire des lignes,
gérer des transactions et un pool. Il ne sait parler à **aucune** base. Le protocole réseau de chaque
base est implémenté par un **pilote** (*driver*), un module externe qui s'enregistre auprès de
`database/sql` sous un nom :

```go
import _ "github.com/jackc/pgx/v5/stdlib" // son init() appelle sql.Register("pgx", …)

db, err := sql.Open("pgx", dsn)            // "pgx" : le nom enregistré
```

L'import « blanc » `_` (N2 L8) n'importe le paquet **que** pour son `init`. L'oublier donne, à
l'exécution :

```
sql: unknown driver "pgx" (forgotten import?)
```

Pour PostgreSQL, le pilote de référence est **pgx** (`github.com/jackc/pgx/v5`). Il s'utilise de deux
façons : à travers `database/sql` (sous-paquet `stdlib`, ce que fait ce niveau), ou directement par son
API **native** (voir plus bas).

On comprend mieux le partage des rôles en écrivant un pilote. Celui-ci n'a pas de base : il rend la requête reçue. Il suffit d'implémenter les interfaces de `database/sql/driver` et de s'enregistrer sous un nom. Tout le reste (pool, `Scan`, conversions) vient de `database/sql`.

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"database/sql/driver"
	"errors"
	"fmt"
	"io"
	"log"
)

// Le pilote : il sait ouvrir une connexion, rien d'autre.
type echoDriver struct{}

func (echoDriver) Open(dsn string) (driver.Conn, error) { return &echoConn{dsn: dsn}, nil }

// Une connexion. Ici, elle ne parle à aucun serveur.
type echoConn struct{ dsn string }

func (c *echoConn) Prepare(string) (driver.Stmt, error) { return nil, errors.New("non pris en charge") }
func (c *echoConn) Close() error                        { return nil }
func (c *echoConn) Begin() (driver.Tx, error)           { return nil, errors.New("non pris en charge") }

// QueryContext est facultative : database/sql regarde si la connexion la propose (driver.QueryerContext).
func (c *echoConn) QueryContext(_ context.Context, q string, args []driver.NamedValue) (driver.Rows, error) {
	return &echoRows{row: []driver.Value{c.dsn, q, int64(len(args))}}, nil
}

// Un résultat d'une seule ligne.
type echoRows struct{ row []driver.Value }

func (r *echoRows) Columns() []string { return []string{"dsn", "requete", "nb_args"} }
func (r *echoRows) Close() error      { return nil }
func (r *echoRows) Next(dest []driver.Value) error {
	if r.row == nil {
		return io.EOF
	}
	copy(dest, r.row)
	r.row = nil
	return nil
}

// Ce que fait l'init() de pgx/stdlib, sous le nom "pgx".
func init() { sql.Register("echo", echoDriver{}) }

func main() {
	fmt.Println("pilotes enregistrés :", sql.Drivers())

	db, err := sql.Open("echo", "adresse-quelconque")
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	var dsn, query string
	var n int // le pilote rend un int64 : c'est database/sql qui convertit
	err = db.QueryRowContext(context.Background(), "BONJOUR $1 $2", "a", 42).Scan(&dsn, &query, &n)
	fmt.Printf("%q %q %d %v\n", dsn, query, n, err)

	// Aucun import de pgx dans ce programme : le nom "pgx" est inconnu.
	_, err = sql.Open("pgx", "postgres://localhost/dojo")
	fmt.Println(err)
}
```

Sortie :

```
pilotes enregistrés : [echo]
"adresse-quelconque" "BONJOUR $1 $2" 2 <nil>
sql: unknown driver "pgx" (forgotten import?)
```

### Le DSN

La chaîne de connexion (*data source name*) de PostgreSQL est une URL :

```
postgres://utilisateur:motdepasse@hôte:5432/base?sslmode=disable
```

Le paramètre `sslmode` décide du chiffrement. Sans lui, pgx utilise `prefer` : il **tente** TLS, puis
se rabat sur une connexion en clair si le serveur refuse — on le voit dans les messages d'erreur, qui
montrent les deux tentatives. En production on exige `verify-full` (chiffrement **et** vérification du
certificat, N7 L11) ; en local, `disable`.

Le DSN contient un **secret** : il vient de l'environnement (`DATABASE_URL`), jamais du code source, et
ne s'écrit jamais dans un journal.

Pas besoin de base pour ce programme : `pgx.ParseConfig` lit un DSN sans se connecter. Il montre ce que chaque `sslmode` prépare réellement.

#### Programme complet

```go
package main

import (
	"fmt"
	"log"
	"net/url"

	"github.com/jackc/pgx/v5"
)

func main() {
	const base = "postgres://alice:s3cret@db.example.com:5432/boutique"

	cfg, err := pgx.ParseConfig(base + "?sslmode=disable&application_name=api")
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(cfg.User, cfg.Host, cfg.Port, cfg.Database, cfg.RuntimeParams)

	// TLSConfig : la première tentative. Fallbacks : les tentatives suivantes.
	for _, mode := range []string{"", "disable", "prefer", "require", "verify-full"} {
		dsn := base
		if mode != "" {
			dsn += "?sslmode=" + mode
		}
		c, err := pgx.ParseConfig(dsn)
		if err != nil {
			log.Fatal(err)
		}
		verified := c.TLSConfig != nil && !c.TLSConfig.InsecureSkipVerify
		plain := c.TLSConfig == nil
		for _, f := range c.Fallbacks {
			plain = plain || f.TLSConfig == nil
		}
		fmt.Printf("sslmode=%-13q tentatives=%d clair possible=%-5t certificat vérifié=%t\n",
			mode, 1+len(c.Fallbacks), plain, verified)
	}

	// Un caractère réservé dans le mot de passe doit être encodé : url.URL s'en charge.
	u := url.URL{
		Scheme: "postgres", User: url.UserPassword("alice", "p@ss/word"),
		Host: "db.example.com:5432", Path: "boutique", RawQuery: "sslmode=verify-full",
	}
	c, err := pgx.ParseConfig(u.String())
	fmt.Println("mot de passe relu intact :", err == nil && c.Password == "p@ss/word")
	fmt.Println("pour un journal :", u.Redacted())
}
```

Sortie :

```
alice db.example.com 5432 boutique map[application_name:api]
sslmode=""            tentatives=2 clair possible=true  certificat vérifié=false
sslmode="disable"     tentatives=1 clair possible=true  certificat vérifié=false
sslmode="prefer"      tentatives=2 clair possible=true  certificat vérifié=false
sslmode="require"     tentatives=1 clair possible=false certificat vérifié=false
sslmode="verify-full" tentatives=1 clair possible=false certificat vérifié=true
mot de passe relu intact : true
pour un journal : postgres://alice:xxxxx@db.example.com:5432/boutique?sslmode=verify-full
```

### `*sql.DB` est un pool, pas une connexion

`sql.Open` **ne se connecte pas**. Il valide le nom du pilote, prépare une structure, et rend un
`*sql.DB` **vide**. Les connexions sont ouvertes **à la demande** : à la première requête, puis chaque
fois que toutes les connexions existantes sont occupées.

Conséquences :

- `sql.Open` réussit avec un mot de passe faux. Pour vérifier la configuration **au démarrage**, il faut
  `db.PingContext(ctx)`, qui ouvre une vraie connexion.
- Un `*sql.DB` est **sûr en concurrence** (N6) : on en crée **un seul** pour tout le programme, et on le
  passe à qui en a besoin. Ouvrir un `*sql.DB` par requête HTTP, c'est créer un pool par requête :
  des milliers de connexions, et une base qui refuse les suivantes.
- `db.Close()` ferme **le pool** : on l'appelle une fois, à l'arrêt du programme.

`db.Stats()` montre l'état du pool (connexions ouvertes, utilisées, inactives, attentes). La leçon 5
y revient en détail.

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

func show(label string, db *sql.DB) {
	s := db.Stats()
	fmt.Printf("%-34s ouvertes=%d utilisées=%d inactives=%d\n", label, s.OpenConnections, s.InUse, s.Idle)
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	// Rien n'écoute sur ce port, et Open réussit quand même : il ne se connecte pas.
	nowhere, err := sql.Open("pgx", "postgres://dojo:dojo@127.0.0.1:1/dojo?sslmode=disable")
	fmt.Println("Open vers nulle part :", err)
	fmt.Println("Ping vers nulle part :", nowhere.PingContext(ctx) != nil)
	nowhere.Close()

	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	show("après Open", db)

	if err := db.PingContext(ctx); err != nil {
		log.Fatal(err)
	}
	show("après Ping", db)

	// Réserver deux connexions en même temps oblige le pool à en ouvrir une seconde.
	c1, err := db.Conn(ctx)
	if err != nil {
		log.Fatal(err)
	}
	c2, err := db.Conn(ctx)
	if err != nil {
		log.Fatal(err)
	}
	show("deux connexions réservées", db)

	// Close sur un *sql.Conn ne ferme pas la connexion : elle retourne au pool.
	c1.Close()
	c2.Close()
	show("rendues", db)

	// Close sur le *sql.DB ferme le pool, définitivement.
	db.Close()
	show("après db.Close", db)
	fmt.Println(db.PingContext(ctx))
}
```

Sortie :

```
Open vers nulle part : <nil>
Ping vers nulle part : true
après Open                         ouvertes=0 utilisées=0 inactives=0
après Ping                         ouvertes=1 utilisées=0 inactives=1
deux connexions réservées          ouvertes=2 utilisées=2 inactives=0
rendues                            ouvertes=2 utilisées=0 inactives=2
après db.Close                     ouvertes=0 utilisées=0 inactives=0
sql: database is closed
```

### Trois façons d'envoyer du SQL

| Méthode | Pour | Rend |
|---|---|---|
| `ExecContext(ctx, sql, args...)` | `INSERT`, `UPDATE`, `DELETE`, DDL — sans lignes en retour | `sql.Result` |
| `QueryRowContext(ctx, sql, args...)` | une ligne au plus attendue | `*sql.Row` (à `Scan`) |
| `QueryContext(ctx, sql, args...)` | zéro, une ou plusieurs lignes | `*sql.Rows` (à parcourir **et fermer**) |

Les versions **sans** `Context` (`Exec`, `Query`…) existent pour des raisons historiques : elles
utilisent `context.Background()` et ne peuvent pas être annulées. Ce niveau n'utilise que les versions
`Context` ; la leçon 2 détaille `QueryRow` et `Query`.

`sql.Result` donne `RowsAffected()` (lignes touchées par un `UPDATE` ou un `DELETE`, utile pour détecter
« rien à mettre à jour »). Son autre méthode, `LastInsertId()`, vient de MySQL et n'existe pas en
PostgreSQL :

```
LastInsertId is not supported by this driver
```

En PostgreSQL, on récupère l'identifiant généré avec `INSERT … RETURNING id` et `QueryRowContext`
(leçon 2).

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

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	// 1. ExecContext : pas de lignes en retour.
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l1_ways;
		CREATE TABLE l1_ways (id bigint GENERATED ALWAYS AS IDENTITY, title text NOT NULL)`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l1_ways`)
	res, err := db.ExecContext(ctx, `INSERT INTO l1_ways (title) VALUES ($1), ($2)`, "Germinal", "Nana")
	if err != nil {
		log.Fatal(err)
	}
	n, err := res.RowsAffected()
	fmt.Println("Exec : lignes touchées =", n, err)
	_, err = res.LastInsertId()
	fmt.Println("Exec :", err)

	// 2. QueryRowContext : une ligne. RETURNING rend l'identifiant généré.
	var id int64
	err = db.QueryRowContext(ctx, `INSERT INTO l1_ways (title) VALUES ($1) RETURNING id`, "La Curée").Scan(&id)
	fmt.Println("QueryRow : id =", id, err)

	// 3. QueryContext : plusieurs lignes, à parcourir puis à fermer (détaillé en leçon 2).
	rows, err := db.QueryContext(ctx, `SELECT id, title FROM l1_ways ORDER BY id`)
	if err != nil {
		log.Fatal(err)
	}
	defer rows.Close()
	for rows.Next() {
		var title string
		if err := rows.Scan(&id, &title); err != nil {
			log.Fatal(err)
		}
		fmt.Println("Query :", id, title)
	}
	if err := rows.Err(); err != nil {
		log.Fatal(err)
	}

	// Un UPDATE qui ne trouve rien n'est PAS une erreur : seul RowsAffected le dit.
	res, err = db.ExecContext(ctx, `UPDATE l1_ways SET title = 'x' WHERE id = 999`)
	if err != nil {
		log.Fatal(err)
	}
	n, _ = res.RowsAffected()
	fmt.Println("UPDATE sans cible : lignes touchées =", n)
}
```

Sortie :

```
Exec : lignes touchées = 2 <nil>
Exec : LastInsertId is not supported by this driver
QueryRow : id = 3 <nil>
Query : 1 Germinal
Query : 2 Nana
Query : 3 La Curée
UPDATE sans cible : lignes touchées = 0
```

### Les paramètres : `$1`, `$2`…

Une valeur venant de l'extérieur n'est **jamais** concaténée dans le SQL. Elle passe en **paramètre** :

```go
db.ExecContext(ctx, `INSERT INTO books (title, author) VALUES ($1, $2)`, title, author)
```

Le SQL et les valeurs voyagent **séparément** jusqu'au serveur : une valeur ne peut pas devenir du SQL,
quelles que soient les apostrophes qu'elle contient (leçon 3). La syntaxe des marqueurs dépend de la
base : `$1` pour PostgreSQL, `?` pour MySQL et SQLite. Un `?` envoyé à PostgreSQL donne :

```
ERROR: syntax error at or near ")" (SQLSTATE 42601)
```

Un `ExecContext` **sans** paramètre peut contenir plusieurs instructions séparées par `;` (pratique
pour un schéma). **Avec** paramètres, c'est refusé :

```
ERROR: cannot insert multiple commands into a prepared statement (SQLSTATE 42601)
```

Le compilateur ne lit pas le SQL : toutes ces erreurs arrivent à l'exécution. D'où l'intérêt d'exécuter chaque requête au moins une fois dans un test (leçon 7).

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

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	// Sans paramètre, plusieurs instructions dans un même appel sont acceptées.
	_, err = db.ExecContext(ctx, `DROP TABLE IF EXISTS l1_params; CREATE TABLE l1_params (title text, author text)`)
	fmt.Println("deux instructions, sans paramètre :", err)
	defer db.ExecContext(ctx, `DROP TABLE l1_params`)

	// Les apostrophes et le SQL contenus dans une valeur restent du texte.
	const insert = `INSERT INTO l1_params (title, author) VALUES ($1, $2)`
	title := "L'Étranger'); DROP TABLE l1_params; --"
	if _, err := db.ExecContext(ctx, insert, title, "Camus"); err != nil {
		log.Fatal(err)
	}
	var got string
	err = db.QueryRowContext(ctx, `SELECT title FROM l1_params WHERE author = $1`, "Camus").Scan(&got)
	fmt.Println("relu à l'identique :", got == title, err)

	// Un même marqueur peut servir plusieurs fois : une seule valeur est envoyée.
	var n int
	err = db.QueryRowContext(ctx, `SELECT count(*) FROM l1_params WHERE title = $1 OR author = $1`, "Camus").Scan(&n)
	fmt.Println("$1 utilisé deux fois :", n, err)

	_, err = db.ExecContext(ctx, `INSERT INTO l1_params (title, author) VALUES (?, ?)`, "a", "b")
	fmt.Println("marqueur ? :", err)
	_, err = db.ExecContext(ctx, `DELETE FROM l1_params WHERE title = $1; DELETE FROM l1_params`, "a")
	fmt.Println("deux instructions, avec paramètre :", err)
	_, err = db.ExecContext(ctx, insert, "une seule valeur")
	fmt.Println("valeur manquante :", err)
}
```

Sortie :

```
deux instructions, sans paramètre : <nil>
relu à l'identique : true <nil>
$1 utilisé deux fois : 1 <nil>
marqueur ? : ERROR: syntax error at or near "," (SQLSTATE 42601)
deux instructions, avec paramètre : ERROR: cannot insert multiple commands into a prepared statement (SQLSTATE 42601)
valeur manquante : mismatched param and argument count
```

### L'état de session appartient à une connexion

Une table temporaire, un `SET search_path`, un `SET statement_timeout`, un verrou consultatif : tout cela
vit dans **une** connexion PostgreSQL. Or deux appels successifs à `db.ExecContext` peuvent passer par
**deux connexions différentes** du pool. Mesuré :

```go
db.ExecContext(ctx, "CREATE TEMP TABLE brouillon(n int)")      // connexion n°1
rows, _ := db.QueryContext(ctx, "SELECT 1")                     // occupe la n°1
_, err := db.ExecContext(ctx, "INSERT INTO brouillon VALUES (1)") // ouvre la n°2
// ERROR: relation "brouillon" does not exist (SQLSTATE 42P01)
```

Ce code « marche » tant qu'une seule goroutine utilise la base, et casse en charge. Quand une suite
d'instructions doit partager une session, on **réserve** une connexion avec `db.Conn(ctx)` (et on la
rend avec `conn.Close()`), ou on utilise une **transaction** (leçon 4), qui est elle aussi attachée à
une connexion.

Même principe avec un réglage au lieu d'une table temporaire. `SET` dure autant que la **session** ; `SET LOCAL` s'arrête avec la **transaction** (leçon 4), ce qui évite de rendre au pool une connexion au réglage modifié.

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

// queryer : *sql.Conn et *sql.Tx ont tous deux cette méthode.
type queryer interface {
	QueryRowContext(ctx context.Context, query string, args ...any) *sql.Row
}

func timeout(ctx context.Context, q queryer) string {
	var v string
	if err := q.QueryRowContext(ctx, `SHOW statement_timeout`).Scan(&v); err != nil {
		log.Fatal(err)
	}
	return v
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	a, err := db.Conn(ctx)
	if err != nil {
		log.Fatal(err)
	}
	defer a.Close()
	b, err := db.Conn(ctx)
	if err != nil {
		log.Fatal(err)
	}
	defer b.Close()

	// Deux connexions, donc deux processus serveur.
	var pidA, pidB int
	a.QueryRowContext(ctx, `SELECT pg_backend_pid()`).Scan(&pidA)
	b.QueryRowContext(ctx, `SELECT pg_backend_pid()`).Scan(&pidB)
	fmt.Println("même processus serveur ?", pidA == pidB)

	if _, err := a.ExecContext(ctx, `SET statement_timeout = '5s'`); err != nil {
		log.Fatal(err)
	}
	fmt.Println("a :", timeout(ctx, a), "| b :", timeout(ctx, b))
	a.ExecContext(ctx, `RESET statement_timeout`) // avant de rendre la connexion au pool

	// SET LOCAL : limité à la transaction, rien à remettre en place.
	tx, err := b.BeginTx(ctx, nil)
	if err != nil {
		log.Fatal(err)
	}
	defer tx.Rollback()
	if _, err := tx.ExecContext(ctx, `SET LOCAL statement_timeout = '1s'`); err != nil {
		log.Fatal(err)
	}
	fmt.Println("dans la transaction :", timeout(ctx, tx))
	if err := tx.Commit(); err != nil {
		log.Fatal(err)
	}
	fmt.Println("après Commit :", timeout(ctx, b))
}
```

Sortie :

```
même processus serveur ? false
a : 5s | b : 0
dans la transaction : 1s
après Commit : 0
```

### pgx natif

pgx a aussi sa propre API, sans `database/sql` :

```go
import "github.com/jackc/pgx/v5/pgxpool"

pool, err := pgxpool.New(ctx, os.Getenv("DATABASE_URL"))
defer pool.Close()
err = pool.QueryRow(ctx, "SELECT title FROM books WHERE author = $1", "Camus").Scan(&title)
```

| | `database/sql` + `pgx/stdlib` | `pgxpool` (natif) |
|---|---|---|
| Portabilité | même API pour toutes les bases | PostgreSQL uniquement |
| Écosystème | accepté partout (outils de migration, générateurs, bibliothèques) | moins d'outils, mais les principaux le gèrent |
| Fonctions PostgreSQL | les bases : requêtes, transactions | en plus : `COPY`, *batch*, `LISTEN/NOTIFY`, types riches (tableaux, intervalles) |
| Performance | très bonne | un peu meilleure (moins de conversions) |

Les deux sont des choix professionnels. Pour un service **uniquement** PostgreSQL, `pgxpool` est un
excellent défaut. Ce niveau utilise `database/sql` parce que tout ce qu'on y apprend vaut pour **toutes**
les bases, et que le modèle (pool, lignes, transactions) est le même ; la leçon 8 montre ce que pgx natif
apporte en plus. Une fois choisi, on s'y tient dans tout le projet.

Le même modèle (pool, lignes, contexte), avec en plus ce que `database/sql` ne sait pas exprimer : un lot de requêtes en un aller-retour, et les notifications.

#### Programme complet

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"
	"time"

	"github.com/jackc/pgx/v5"
	"github.com/jackc/pgx/v5/pgxpool"
)

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	pool, err := pgxpool.New(ctx, os.Getenv("DATABASE_URL")) // pas d'import blanc : pas de nom de pilote
	if err != nil {
		log.Fatal(err)
	}
	defer pool.Close()

	// Mêmes gestes : QueryRow puis Scan. Les tableaux et les durées sont lus directement.
	var tags []string
	var d time.Duration
	err = pool.QueryRow(ctx, `SELECT ARRAY['go', 'sql'], interval '90 seconds'`).Scan(&tags, &d)
	fmt.Println(tags, d, err)

	// Un lot : trois requêtes, un seul aller-retour réseau.
	batch := &pgx.Batch{}
	for i := range 3 {
		batch.Queue(`SELECT $1::int * 10`, i+1)
	}
	res := pool.SendBatch(ctx, batch)
	for range 3 {
		var n int
		if err := res.QueryRow().Scan(&n); err != nil {
			log.Fatal(err)
		}
		fmt.Print(n, " ")
	}
	fmt.Println(res.Close())

	// LISTEN est un état de session : il faut réserver UNE connexion.
	conn, err := pool.Acquire(ctx)
	if err != nil {
		log.Fatal(err)
	}
	defer conn.Release()
	if _, err := conn.Exec(ctx, `LISTEN l1_canal`); err != nil {
		log.Fatal(err)
	}
	if _, err := pool.Exec(ctx, `SELECT pg_notify('l1_canal', $1)`, "livre 42 modifié"); err != nil {
		log.Fatal(err)
	}
	n, err := conn.Conn().WaitForNotification(ctx)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("notification sur %s : %s\n", n.Channel, n.Payload)
	conn.Exec(ctx, `UNLISTEN l1_canal`)
}
```

Sortie :

```
[go sql] 1m30s <nil>
10 20 30 <nil>
notification sur l1_canal : livre 42 modifié
```

## Exemple

Lancer PostgreSQL et définir `DATABASE_URL` comme indiqué dans le [README du niveau](../README.md).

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

	_ "github.com/jackc/pgx/v5/stdlib" // enregistre le pilote "pgx" auprès de database/sql
)

func main() {
	if err := run(context.Background()); err != nil {
		log.Fatal(err)
	}
}

func run(ctx context.Context) error {
	dsn := os.Getenv("DATABASE_URL")
	if dsn == "" {
		return errors.New("DATABASE_URL non définie")
	}

	// 1. Open ne se connecte PAS : il prépare un pool vide.
	db, err := sql.Open("pgx", dsn)
	if err != nil {
		return fmt.Errorf("open : %w", err)
	}
	defer db.Close() // ferme le pool à la fin du programme, pas après chaque requête

	// 2. Ping ouvre une vraie connexion : c'est ici qu'on découvre un mauvais mot de passe.
	pctx, cancel := context.WithTimeout(ctx, 3*time.Second)
	defer cancel()
	if err := db.PingContext(pctx); err != nil {
		return fmt.Errorf("ping : %w", err)
	}

	// 3. Exec : une instruction qui ne rend pas de lignes.
	const schema = `
		DROP TABLE IF EXISTS l1_books;
		CREATE TABLE l1_books (
			id     bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
			title  text NOT NULL,
			author text NOT NULL
		)`
	if _, err := db.ExecContext(ctx, schema); err != nil {
		return fmt.Errorf("schéma : %w", err)
	}

	// 4. Paramètres $1, $2 : jamais de concaténation de chaînes.
	res, err := db.ExecContext(ctx,
		`INSERT INTO l1_books (title, author) VALUES ($1, $2), ($3, $4)`,
		"L'Étranger", "Camus", "Le Petit Prince", "Saint-Exupéry")
	if err != nil {
		return fmt.Errorf("insert : %w", err)
	}
	n, _ := res.RowsAffected()
	fmt.Println("lignes insérées :", n)

	// 5. QueryRow + Scan : une ligne, une ou plusieurs colonnes (détaillé en leçon 2).
	var count int
	if err := db.QueryRowContext(ctx, `SELECT count(*) FROM l1_books`).Scan(&count); err != nil {
		return fmt.Errorf("count : %w", err)
	}
	fmt.Println("livres :", count)

	s := db.Stats()
	fmt.Printf("pool : ouvertes=%d utilisées=%d inactives=%d\n", s.OpenConnections, s.InUse, s.Idle)
	return nil
}
```

Sortie :

```
lignes insérées : 2
livres : 2
pool : ouvertes=1 utilisées=0 inactives=1
```

Avec un mot de passe faux, `Open` réussit et c'est `Ping` qui échoue :

```
2026/11/03 06:20:31 ping : failed to connect to `user=dojo database=dojo`: 127.0.0.1:5432 (127.0.0.1): failed SASL auth: FATAL: password authentication failed for user "dojo" (SQLSTATE 28P01)
exit status 1
```

Sans `sslmode`, le même message liste **deux** tentatives (TLS refusé, puis en clair).

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `_ "github.com/jackc/pgx/v5/stdlib"` | Enregistre le pilote ; le nom `"pgx"` est celui qu'attend `sql.Open`. |
| `run(ctx) error` + `log.Fatal` dans `main` | Les `defer` de `run` s'exécutent avant la sortie (N2 L7) ; `log.Fatal` dans `run` les sauterait. |
| `sql.Open` | Ne fait **aucun** accès réseau. |
| `defer db.Close()` | Une seule fois : le pool vit aussi longtemps que le programme. |
| `PingContext` avec délai | Échec rapide et explicite au démarrage si la base est inaccessible ou mal configurée. |
| Schéma sans paramètres | Plusieurs instructions dans un même `Exec` : permis parce qu'il n'y a pas de paramètre. |
| `GENERATED ALWAYS AS IDENTITY` | La façon standard (SQL) de générer un identifiant ; `bigserial` est l'ancienne forme. |
| `$1…$4` | Les valeurs voyagent à part du SQL. |
| `RowsAffected` | Le nombre de lignes touchées, fourni par le serveur. |
| `Stats()` | Une seule connexion ouverte : chaque instruction l'a rendue au pool avant la suivante. |

## Erreurs fréquentes

1. **Oublier l'import du pilote** : `unknown driver "pgx" (forgotten import?)`.
2. **Croire que `Open` a vérifié la connexion** : le service démarre « bien » et échoue à la première
   requête. Toujours `PingContext` au démarrage.
3. **Un `sql.Open` par requête ou par fonction**, ou `defer db.Close()` dans un handler : un pool créé
   puis détruit à chaque fois.
4. **Concaténer des valeurs dans le SQL** (`"… WHERE name = '" + name + "'"`) : injection SQL (leçon 3).
5. **`?` au lieu de `$1`** avec PostgreSQL.
6. **`LastInsertId`** avec PostgreSQL : utiliser `RETURNING`.
7. **Compter sur l'état de session** (table temporaire, `SET`) à travers plusieurs appels au pool.
8. **Les méthodes sans `Context`** : impossible d'annuler une requête lente quand le client HTTP est
   parti (N7 L7).
9. **Écrire le DSN dans le code** ou dans un journal : il contient un mot de passe.

Deux de ces erreurs, mesurées : ouvrir un pool par appel (3), et une requête que rien ne peut arrêter (8).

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

// 3. FAUTE : un pool par appel, jamais fermé. Chaque pool garde sa connexion.
func countBad(ctx context.Context) (n int) {
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL")+"&application_name=l1_fuite")
	if err != nil {
		log.Fatal(err)
	}
	if err := db.QueryRowContext(ctx, `SELECT 1`).Scan(&n); err != nil {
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

	for range 10 {
		countBad(ctx)
	}
	var n int
	err = db.QueryRowContext(ctx,
		`SELECT count(*) FROM pg_stat_activity WHERE application_name = 'l1_fuite'`).Scan(&n)
	fmt.Println("un pool par appel, 10 appels :", n, "connexions côté serveur", err)

	for range 10 {
		if err := db.QueryRowContext(ctx, `SELECT 1`).Scan(&n); err != nil {
			log.Fatal(err)
		}
	}
	fmt.Println("un pool partagé, 11 requêtes :", db.Stats().OpenConnections, "connexion")

	// 8. Avec un contexte, la requête lente s'arrête quand l'appelant n'attend plus.
	short, cancel := context.WithTimeout(ctx, 100*time.Millisecond)
	defer cancel()
	start := time.Now()
	_, err = db.ExecContext(short, `SELECT pg_sleep(1)`)
	fmt.Println("avec contexte : délai dépassé =", errors.Is(err, context.DeadlineExceeded),
		"| arrêtée avant 500 ms =", time.Since(start) < 500*time.Millisecond)
	start = time.Now()
	_, err = db.Exec(`SELECT pg_sleep(1)`) // Exec sans Context : rien ne peut l'interrompre
	fmt.Println("sans contexte :", err, "| a duré 1 s =", time.Since(start) >= time.Second)
}
```

Sortie :

```
un pool par appel, 10 appels : 10 connexions côté serveur <nil>
un pool partagé, 11 requêtes : 1 connexion
avec contexte : délai dépassé = true | arrêtée avant 500 ms = true
sans contexte : <nil> | a duré 1 s = true
```

## Bonnes pratiques Go

- Un `*sql.DB` par base et par programme, créé dans `main`, passé par injection (N5 L3).
- `PingContext` avec délai au démarrage ; échec = le programme ne démarre pas.
- DSN depuis l'environnement ; `sslmode=verify-full` en production.
- Uniquement les méthodes `…Context`.
- Paramètres `$n` pour **toute** valeur.
- `db.Conn(ctx)` ou une transaction quand plusieurs instructions doivent partager une session.
- Choisir `database/sql` ou `pgxpool` une fois pour tout le projet.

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

// Books reçoit le pool par injection : il ne lit ni l'environnement ni une variable globale.
type Books struct{ db *sql.DB }

func (b Books) Add(ctx context.Context, title string) (id int64, err error) {
	err = b.db.QueryRowContext(ctx, `INSERT INTO l1_good (title) VALUES ($1) RETURNING id`, title).Scan(&id)
	if err != nil {
		return 0, fmt.Errorf("ajout de %q : %w", title, err)
	}
	return id, nil
}

func (b Books) Count(ctx context.Context) (n int, err error) {
	err = b.db.QueryRowContext(ctx, `SELECT count(*) FROM l1_good`).Scan(&n)
	return n, err
}

func run(ctx context.Context) error {
	dsn := os.Getenv("DATABASE_URL")
	if dsn == "" {
		return errors.New("DATABASE_URL non définie") // on ne cite jamais le DSN lui-même
	}
	db, err := sql.Open("pgx", dsn)
	if err != nil {
		return fmt.Errorf("open : %w", err)
	}
	defer db.Close() // une fois, à l'arrêt

	pctx, cancel := context.WithTimeout(ctx, 3*time.Second)
	defer cancel()
	if err := db.PingContext(pctx); err != nil {
		return fmt.Errorf("base inaccessible : %w", err)
	}

	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l1_good;
		CREATE TABLE l1_good (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, title text NOT NULL)`); err != nil {
		return fmt.Errorf("schéma : %w", err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l1_good`)

	books := Books{db: db}
	for _, t := range []string{"L'Assommoir", "Au bonheur des dames"} {
		id, err := books.Add(ctx, t)
		if err != nil {
			return err
		}
		fmt.Println("ajouté", id, t)
	}
	n, err := books.Count(ctx)
	fmt.Println("livres :", n)
	return err
}

func main() {
	if err := run(context.Background()); err != nil {
		log.Fatal(err) // les defer de run ont déjà été exécutés
	}
}
```

Sortie :

```
ajouté 1 L'Assommoir
ajouté 2 Au bonheur des dames
livres : 2
```

## Ce que je dois retenir

- `database/sql` = l'API ; le pilote (pgx) = le protocole, enregistré par un import blanc.
- `*sql.DB` est un **pool** paresseux et partagé ; `Open` ne se connecte pas, `Ping` si.
- `Exec` (sans lignes), `QueryRow` (une ligne), `Query` (plusieurs) — toujours en version `Context`.
- PostgreSQL : paramètres `$1`, identifiant par `RETURNING`.
- L'état de session vit dans **une** connexion ; deux appels au pool peuvent en utiliser deux.

---

➡️ [Exercices](exercices.md)
