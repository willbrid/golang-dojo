# Leçon 6 — Migrations

> Le code d'un service évolue tous les jours ; son schéma de base aussi. Mais le code se remplace en
> redémarrant, alors que la base **garde ses données** et se modifie sous les pieds d'une application
> qui tourne. Une migration mal pensée bloque toutes les requêtes pendant des minutes, ou casse
> l'ancienne version du code encore en service pendant le déploiement. Cette leçon versionne le
> schéma, écrit un migrateur complet (pour comprendre ce que font les outils) et apprend à modifier une
> base **sans coupure**.

## Objectifs

1. Versionner le schéma dans des fichiers SQL numérotés, appliqués dans l'ordre et une seule fois.
2. Écrire un migrateur : table de suivi, transaction par migration, verrou contre les exécutions
   simultanées, détection des migrations modifiées.
3. Embarquer les migrations dans le binaire avec `embed`.
4. Savoir quelles opérations de schéma bloquent ou réécrivent une table, et les éviter.
5. Appliquer le patron *expand/contract* pour changer un schéma sans coupure.

## Explication

### Le principe

Chaque changement de schéma est un fichier, numéroté, **jamais modifié** une fois appliqué quelque part :

```
migrations/
├── 0001_books.sql
├── 0002_books_author.sql
└── 0003_reviews.sql
```

La base garde la liste des migrations appliquées dans une table (`schema_migrations`). Au démarrage (ou
dans une étape de déploiement), le migrateur applique, dans l'ordre, celles qui manquent. Conséquences :
toutes les bases (poste du développeur, CI, préproduction, production) passent par **les mêmes états**,
et l'on sait à tout moment dans quel état est une base.

Les fichiers sont embarqués dans le binaire (N4 L7) : le service et ses migrations voyagent ensemble.

```go
//go:embed migrations/*.sql
var migrationsFS embed.FS

sub, _ := fs.Sub(migrationsFS, "migrations")   // un fs.FS dont la racine est le dossier
ms, err := Load(sub)
```

En écrivant le migrateur contre l'interface `fs.FS` plutôt que contre `embed.FS`, on peut le tester avec
`testing/fstest.MapFS` : des fichiers en mémoire, construits par le test. C'est ce que fait l'exemple
pour rester en un seul fichier.

Sans base : le programme embarque de vrais fichiers et calcule ce qu'il resterait à appliquer.

#### Programme complet

```
# Fichier : migrations/0001_books.sql
CREATE TABLE books (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, title text NOT NULL);
```

```
# Fichier : migrations/0002_books_author.sql
ALTER TABLE books ADD COLUMN author text NOT NULL DEFAULT '';
```

```
# Fichier : migrations/0003_reviews.sql
CREATE TABLE reviews (book_id bigint NOT NULL REFERENCES books(id), rating int NOT NULL);
```

```go
// Fichier : main.go
package main

import (
	"embed"
	"fmt"
	"io/fs"
	"log"
	"strings"
	"testing/fstest"
)

//go:embed migrations/*.sql
var migrationsFS embed.FS

// pending rend les fichiers qui ne figurent pas dans applied. Elle accepte tout fs.FS.
func pending(fsys fs.FS, applied map[string]bool) ([]string, error) {
	files, err := fs.Glob(fsys, "*.sql") // déjà triés par nom
	if err != nil {
		return nil, err
	}
	var out []string
	for _, f := range files {
		if version, _, _ := strings.Cut(f, "_"); !applied[version] {
			out = append(out, f)
		}
	}
	return out, nil
}

func main() {
	sub, err := fs.Sub(migrationsFS, "migrations")
	if err != nil {
		log.Fatal(err)
	}
	// Trois bases, trois états possibles : la même liste de fichiers les amène au même point.
	fmt.Println(pending(sub, nil))                                                       // base vide
	fmt.Println(pending(sub, map[string]bool{"0001": true}))                             // en retard
	fmt.Println(pending(sub, map[string]bool{"0001": true, "0002": true, "0003": true})) // à jour

	// En test : des fichiers en mémoire, sans toucher au disque.
	fmt.Println(pending(fstest.MapFS{"0001_x.sql": {Data: []byte("SELECT 1")}}, nil))

	body, err := fs.ReadFile(sub, "0002_books_author.sql")
	fmt.Printf("%s%v\n", body, err)
}
```

Sortie :

```
[0001_books.sql 0002_books_author.sql 0003_reviews.sql] <nil>
[0002_books_author.sql 0003_reviews.sql] <nil>
[] <nil>
[0001_x.sql] <nil>
ALTER TABLE books ADD COLUMN author text NOT NULL DEFAULT '';
<nil>
```

### Ce qu'un migrateur doit garantir

1. **Ordre et unicité** : tri par numéro ; deux fichiers avec le même numéro sont une erreur (cas
   fréquent : deux branches fusionnées qui ont chacune créé leur `0007_…`).
2. **Tout ou rien par migration** : PostgreSQL sait exécuter le DDL (`CREATE`, `ALTER`) **dans une
   transaction**. Une migration qui échoue au milieu est annulée entièrement, et l'enregistrement dans
   `schema_migrations` fait partie de la même transaction. (Ce n'est pas vrai de toutes les bases : MySQL
   valide implicitement chaque instruction DDL.)
3. **Une seule exécution à la fois** : dix instances qui démarrent ensemble ne doivent pas appliquer la
   même migration dix fois. Un verrou consultatif (leçon 1) sur une connexion réservée règle la question
   : les autres attendent, puis constatent qu'il n'y a plus rien à faire. Sans verrou (mesuré), deux
   instances simultanées échouent sur une erreur obscure :
   `duplicate key value violates unique constraint "pg_type_typname_nsp_index"`.
4. **Intégrité** : une empreinte (SHA-256) de chaque fichier est enregistrée. Si un fichier déjà appliqué
   a été modifié, le migrateur refuse de continuer : les bases déjà migrées ne recevront jamais la
   modification, et les environnements divergeraient en silence. Une correction est une **nouvelle**
   migration.

Les garanties 2, 3 et 4, une par une.

#### Programme complet

```go
package main

import (
	"context"
	"crypto/sha256"
	"database/sql"
	"fmt"
	"log"
	"os"

	_ "github.com/jackc/pgx/v5/stdlib"
)

func check(err error) {
	if err != nil {
		log.Fatal(err)
	}
}

func tableExists(ctx context.Context, db *sql.DB, name string) (ok bool) {
	check(db.QueryRowContext(ctx, `SELECT to_regclass($1) IS NOT NULL`, name).Scan(&ok))
	return ok
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	check(err)
	defer db.Close()

	// 2. Tout ou rien : en PostgreSQL, CREATE TABLE s'annule comme un INSERT.
	tx, err := db.BeginTx(ctx, nil)
	check(err)
	_, err = tx.ExecContext(ctx, `CREATE TABLE l6_atomic (id int)`)
	check(err)
	_, err = tx.ExecContext(ctx, `ALTER TABLE l6_atomic ADD COLUMN id int`)
	fmt.Println("deuxième instruction :", err)
	check(tx.Rollback())
	fmt.Println("la table existe après Rollback :", tableExists(ctx, db, "l6_atomic"))

	// 3. Une seule exécution : le verrou appartient à une session, pas au programme.
	const lockID = 727_002
	a, err := db.Conn(ctx)
	check(err)
	defer a.Close()
	b, err := db.Conn(ctx)
	check(err)
	defer b.Close()
	try := func(c *sql.Conn) (ok bool) {
		check(c.QueryRowContext(ctx, `SELECT pg_try_advisory_lock($1)`, lockID).Scan(&ok))
		return ok
	}
	fmt.Println("instance A obtient le verrou :", try(a), "| instance B :", try(b))
	_, err = a.ExecContext(ctx, `SELECT pg_advisory_unlock($1)`, lockID)
	check(err)
	fmt.Println("A l'a rendu | instance B :", try(b))
	_, err = b.ExecContext(ctx, `SELECT pg_advisory_unlock($1)`, lockID)
	check(err)

	// 4. Intégrité : une seule lettre changée, une empreinte sans rapport.
	for _, body := range []string{"ALTER TABLE t ADD c text;", "ALTER TABLE t ADD d text;"} {
		sum := sha256.Sum256([]byte(body))
		fmt.Printf("%x  %s\n", sum[:8], body)
	}
}
```

Sortie :

```
deuxième instruction : ERROR: column "id" of relation "l6_atomic" already exists (SQLSTATE 42701)
la table existe après Rollback : false
instance A obtient le verrou : true | instance B : false
A l'a rendu | instance B : true
943cdfef66e62fda  ALTER TABLE t ADD c text;
eecd9d8b15418114  ALTER TABLE t ADD d text;
```

### Les outils

Ce que fait l'exemple est, en petit, ce que font les outils répandus de l'écosystème Go :
`golang-migrate`, `goose`, `tern` (de l'auteur de pgx), ou `atlas` (qui calcule aussi les migrations à
partir d'un schéma cible). Ils ajoutent : migrations écrites en Go, commandes en ligne (`up`, `down`,
`status`), gestion de plusieurs bases. Écrire le sien une fois permet de les juger ; en production, un
outil établi est généralement le bon choix.

Une possibilité que ces outils ajoutent : des migrations écrites **en Go**, quand le SQL ne suffit pas. L'idée tient en un type ; ici, on normalise des numéros de téléphone avec une fonction Go testable.

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"os"
	"strings"

	_ "github.com/jackc/pgx/v5/stdlib"
)

// Step est une étape de migration, en SQL ou en Go. Toutes reçoivent la transaction.
type Step struct {
	Name string
	Run  func(ctx context.Context, tx *sql.Tx) error
}

func SQL(name, query string) Step {
	return Step{name, func(ctx context.Context, tx *sql.Tx) error {
		_, err := tx.ExecContext(ctx, query)
		return err
	}}
}

func normalize(phone string) string {
	digits := strings.Map(func(r rune) rune {
		if r >= '0' && r <= '9' {
			return r
		}
		return -1
	}, phone)
	return "+33" + strings.TrimPrefix(strings.TrimPrefix(digits, "33"), "0")
}

func normalizePhones(ctx context.Context, tx *sql.Tx) error {
	rows, err := tx.QueryContext(ctx, `SELECT id, phone FROM l6_people`)
	if err != nil {
		return err
	}
	defer rows.Close()
	var ids []int64
	var phones []string
	for rows.Next() {
		var id int64
		var p string
		if err := rows.Scan(&id, &p); err != nil {
			return err
		}
		ids, phones = append(ids, id), append(phones, normalize(p))
	}
	if err := rows.Err(); err != nil {
		return err
	}
	// rows a été lu jusqu'au bout : la connexion de la transaction est de nouveau libre (leçon 4).
	_, err = tx.ExecContext(ctx, `UPDATE l6_people p SET phone = u.phone
		FROM unnest($1::bigint[], $2::text[]) AS u(id, phone) WHERE p.id = u.id`, ids, phones)
	return err
}

func apply(ctx context.Context, db *sql.DB, s Step) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()
	if err := s.Run(ctx, tx); err != nil {
		return fmt.Errorf("étape %s : %w", s.Name, err)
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
	defer db.ExecContext(ctx, `DROP TABLE IF EXISTS l6_people`)

	for _, s := range []Step{
		SQL("table", `DROP TABLE IF EXISTS l6_people; CREATE TABLE l6_people (id bigint PRIMARY KEY, phone text NOT NULL);
			INSERT INTO l6_people VALUES (1, '06 12 34 56 78'), (2, '+33 7.11.22.33.44')`),
		{"numéros", normalizePhones},
		SQL("contrainte", `ALTER TABLE l6_people ADD CHECK (phone ~ '^\+33[0-9]{9}$')`),
	} {
		if err := apply(ctx, db, s); err != nil {
			log.Fatal(err)
		}
		fmt.Println("appliquée :", s.Name)
	}
	var all string
	err = db.QueryRowContext(ctx, `SELECT string_agg(phone, ' ' ORDER BY id) FROM l6_people`).Scan(&all)
	fmt.Println(all, err)
}
```

Sortie :

```
appliquée : table
appliquée : numéros
appliquée : contrainte
+33612345678 +33711223344 <nil>
```

### Revenir en arrière ?

Beaucoup d'outils proposent des migrations `down` (l'inverse de chaque `up`). En pratique :

- une migration `down` est **rarement testée**, donc souvent fausse le jour où on en a besoin ;
- elle **détruit des données** (`DROP COLUMN` d'une colonne remplie depuis le déploiement) ;
- le code déployé **après** la migration a peut-être déjà écrit des données qui en dépendent.

La pratique courante en production est **en avant seulement** (*forward-only*) : on corrige par une
nouvelle migration, et on rend chaque migration **compatible avec la version précédente du code**, pour
pouvoir revenir au code précédent **sans** toucher au schéma. C'est l'objet de la suite.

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
	exec := func(label, q string) {
		if _, err := db.ExecContext(ctx, q); err != nil {
			log.Fatal(label, " : ", err)
		}
		fmt.Println(label)
	}
	notes := func() (n int) {
		if err := db.QueryRowContext(ctx, `SELECT count(note) FROM l6_down`).Scan(&n); err != nil {
			log.Fatal(err)
		}
		return n
	}
	defer db.ExecContext(ctx, `DROP TABLE IF EXISTS l6_down`)

	exec("version 1", `DROP TABLE IF EXISTS l6_down; CREATE TABLE l6_down (id int PRIMARY KEY);
		INSERT INTO l6_down VALUES (1), (2)`)
	exec("up      : la colonne note", `ALTER TABLE l6_down ADD COLUMN note text`)
	exec("service : les clients écrivent des notes", `UPDATE l6_down SET note = 'appeler demain'`)
	fmt.Println("  notes :", notes())
	exec("down    : retour arrière", `ALTER TABLE l6_down DROP COLUMN note`)
	exec("up      : on redéploie", `ALTER TABLE l6_down ADD COLUMN note text`)
	fmt.Println("  notes :", notes(), "→ le schéma est revenu, pas les données")

	// En avant seulement : l'ancien code ne nomme pas la colonne note. Il fonctionne donc
	// avec le nouveau schéma, et l'on revient à l'ancien CODE sans toucher à la base.
	exec("ancien code, nouveau schéma : INSERT accepté", `INSERT INTO l6_down (id) VALUES (3)`)
}
```

Sortie :

```
version 1
up      : la colonne note
service : les clients écrivent des notes
  notes : 2
down    : retour arrière
up      : on redéploie
  notes : 0 → le schéma est revenu, pas les données
ancien code, nouveau schéma : INSERT accepté
```

### Ce que coûte un changement de schéma

Toute modification de table prend un verrou. Certaines sont instantanées, d'autres **réécrivent** la
table entière pendant que tout est bloqué. Mesuré sur une table d'un million de lignes :

| Opération | Durée | Remarque |
|---|---|---|
| `ADD COLUMN a text NOT NULL DEFAULT 'x'` | 1,7 ms | défaut **constant** : métadonnées seulement (PostgreSQL 11+) |
| `ADD COLUMN b float8 NOT NULL DEFAULT random()` | 925 ms | défaut **volatile** : réécriture de toute la table |
| `ALTER COLUMN id TYPE bigint` | 857 ms | réécriture |
| `CREATE INDEX` | 1,8 s | bloque les **écritures** pendant toute la construction |
| `CREATE INDEX CONCURRENTLY` | 1,9 s | n'empêche pas les écritures ; **interdit dans une transaction** |

Sur une table de cent millions de lignes, multiplier par cent : les réécritures deviennent des minutes
d'indisponibilité.

Une durée dépend de la machine. Une réécriture, elle, se constate : PostgreSQL range alors la table dans un **nouveau fichier**, dont le numéro (`pg_relation_filenode`) change.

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
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l6_cost;
		CREATE TABLE l6_cost (id int, code varchar(10));
		INSERT INTO l6_cost SELECT g, g::text FROM generate_series(1, 1000) g`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l6_cost`)
	file := func() (n int64) {
		if err := db.QueryRowContext(ctx, `SELECT pg_relation_filenode('l6_cost')`).Scan(&n); err != nil {
			log.Fatal(err)
		}
		return n
	}

	for _, q := range []string{
		`ADD COLUMN a text`,
		`ADD COLUMN b text NOT NULL DEFAULT 'x'`,
		`ADD COLUMN c float8 NOT NULL DEFAULT random()`,
		`ALTER COLUMN code TYPE varchar(20)`, // élargir : les valeurs déjà rangées restent valables
		`ALTER COLUMN id TYPE bigint`,        // 4 octets → 8 octets : tout est à réécrire
		`DROP COLUMN a`,
	} {
		before := file()
		if _, err := db.ExecContext(ctx, `ALTER TABLE l6_cost `+q); err != nil {
			log.Fatal(err)
		}
		fmt.Printf("%-48s table réécrite : %t\n", q, file() != before)
	}

	// CONCURRENTLY ne peut pas être annulé d'un bloc : interdit dans une transaction.
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		log.Fatal(err)
	}
	defer tx.Rollback()
	_, err = tx.ExecContext(ctx, `CREATE INDEX CONCURRENTLY ON l6_cost (code)`)
	fmt.Println(err)
}
```

Sortie :

```
ADD COLUMN a text                                table réécrite : false
ADD COLUMN b text NOT NULL DEFAULT 'x'           table réécrite : false
ADD COLUMN c float8 NOT NULL DEFAULT random()    table réécrite : true
ALTER COLUMN code TYPE varchar(20)               table réécrite : false
ALTER COLUMN id TYPE bigint                      table réécrite : true
DROP COLUMN a                                    table réécrite : false
ERROR: CREATE INDEX CONCURRENTLY cannot run inside a transaction block (SQLSTATE 25001)
```

### La file d'attente des verrous

Le danger le plus sournois n'est pas la durée de l'`ALTER`, mais l'**attente** de son verrou. Un
`ALTER TABLE` demande un verrou exclusif ; s'il doit attendre (une longue transaction lit la table), il se
met dans la file… et **toutes les requêtes qui arrivent après lui** attendent derrière, même un simple
`SELECT`. Mesuré :

| `lock_timeout` de la migration | `SELECT` ordinaire de l'application | `ALTER TABLE` |
|---|---|---|
| aucun | **bloqué**, expire au bout de son délai de 2 s | réussit après 2,2 s, quand la longue transaction se termine |
| `500ms` | réussit après 0,3 s | abandonne : `canceling statement due to lock timeout (SQLSTATE 55P03)` |

Une migration qui « ne fait presque rien » a bloqué toute l'application. Règle : **toute migration
s'exécute avec un `lock_timeout` court** (`SET lock_timeout = '2s'`), et se réessaie plus tard en cas
d'échec. Un échec de migration est un incident mineur ; une application gelée est une panne.

La version **avec** `lock_timeout` : une longue lecture tient la table, la migration abandonne vite, l'application continue. L'exercice E4 reproduit la version sans délai, celle qui bloque tout.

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

	"github.com/jackc/pgx/v5/pgconn"
	_ "github.com/jackc/pgx/v5/stdlib"
)

func alter(ctx context.Context, db *sql.DB) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()
	// SET LOCAL : limité à cette transaction, la connexion rendue au pool est intacte (leçon 1).
	if _, err := tx.ExecContext(ctx, `SET LOCAL lock_timeout = '200ms'`); err != nil {
		return err
	}
	if _, err := tx.ExecContext(ctx, `ALTER TABLE l6_queue ADD COLUMN note text`); err != nil {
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
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l6_queue; CREATE TABLE l6_queue (id int)`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l6_queue`)

	// Une longue transaction de lecture : elle garde un verrou partagé jusqu'à sa fin.
	long, err := db.BeginTx(ctx, nil)
	if err != nil {
		log.Fatal(err)
	}
	defer long.Rollback()
	if _, err := long.ExecContext(ctx, `SELECT count(*) FROM l6_queue`); err != nil {
		log.Fatal(err)
	}

	done := make(chan error, 1)
	go func() { done <- alter(ctx, db) }()
	time.Sleep(50 * time.Millisecond) // l'ALTER est maintenant dans la file

	// Une requête ordinaire arrive derrière lui : elle attend au plus le lock_timeout.
	start := time.Now()
	if _, err := db.ExecContext(ctx, `SELECT count(*) FROM l6_queue`); err != nil {
		log.Fatal(err)
	}
	fmt.Println("SELECT servi en moins de 400 ms :", time.Since(start) < 400*time.Millisecond)

	err = <-done
	pgErr, ok := errors.AsType[*pgconn.PgError](err)
	fmt.Println("ALTER :", err, "| à réessayer plus tard :", ok && pgErr.Code == "55P03")

	long.Rollback() // la longue lecture se termine : le nouvel essai passe
	fmt.Println("second essai :", alter(ctx, db))
}
```

Sortie :

```
SELECT servi en moins de 400 ms : true
ALTER : ERROR: canceling statement due to lock timeout (SQLSTATE 55P03) | à réessayer plus tard : true
second essai : <nil>
```

### Sans coupure : *expand / contract*

Pendant un déploiement progressif, **l'ancienne et la nouvelle version du code tournent en même temps**
sur le même schéma. Chaque migration doit donc être compatible avec les deux. Renommer une colonne
`name` en `title` d'un seul coup casse l'ancienne version à l'instant de la migration. On procède en
étapes, chacune déployée séparément :

1. **Expand** (élargir) : ajouter la nouvelle colonne `title`, nullable. Le code n'y touche pas encore.
2. **Écrire les deux** : la nouvelle version du code écrit `name` **et** `title`, lit `name`.
3. **Rattraper** : recopier `name` dans `title` pour les lignes existantes, **par lots** (pas un seul
   `UPDATE` d'un million de lignes qui verrouille tout).
4. **Basculer la lecture** : le code lit `title`, écrit encore les deux. On peut maintenant ajouter
   `NOT NULL` à `title`.
5. **Contract** (resserrer) : le code n'utilise plus `name` ; une dernière migration supprime la colonne.

Cinq déploiements au lieu d'un : c'est le prix de zéro seconde de coupure. Le même patron s'applique à
un changement de type, à un découpage de table, à l'ajout d'une contrainte `NOT NULL` sur une colonne
existante.

Le défi applique le patron à un renommage. Ici, un autre cas courant : rendre obligatoire une colonne ajoutée à une table déjà remplie. À chaque étape, l'**ancien** code (qui ignore la colonne) est essayé.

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
	exec := func(q string, args ...any) error {
		_, err := db.ExecContext(ctx, q, args...)
		return err
	}
	step := func(name, q string) {
		if err := exec(q); err != nil {
			log.Fatal(name, " : ", err)
		}
		oldCode := exec(`INSERT INTO l6_users (name) VALUES ('via ancien code')`)
		fmt.Printf("%-44s ancien code accepté : %t\n", name, oldCode == nil)
	}
	defer exec(`DROP TABLE IF EXISTS l6_users`)

	step("départ", `DROP TABLE IF EXISTS l6_users;
		CREATE TABLE l6_users (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text NOT NULL);
		INSERT INTO l6_users (name) SELECT 'u' || g FROM generate_series(1, 2500) g`)
	step("1. élargir : colonne nullable", `ALTER TABLE l6_users ADD COLUMN locale text`)

	// 2. Le nouveau code est déployé : il remplit locale. 3. Rattrapage des anciennes lignes, par lots.
	for lot := 1; ; lot++ {
		res, err := db.ExecContext(ctx, `UPDATE l6_users SET locale = 'fr' WHERE id IN (
			SELECT id FROM l6_users WHERE locale IS NULL ORDER BY id LIMIT 1000)`)
		if err != nil {
			log.Fatal(err)
		}
		n, err := res.RowsAffected()
		if err != nil {
			log.Fatal(err)
		}
		if n == 0 {
			break
		}
		fmt.Printf("   lot %d : %d lignes\n", lot, n)
	}

	// 4. Resserrer, une fois l'ancien code retiré partout. La contrainte est posée sans parcourir la
	// table (NOT VALID), puis vérifiée sans bloquer les écritures (VALIDATE).
	step("4a. contrainte NOT VALID (trop tôt !)",
		`ALTER TABLE l6_users ADD CONSTRAINT locale_set CHECK (locale IS NOT NULL) NOT VALID`)
	if err := exec(`ALTER TABLE l6_users VALIDATE CONSTRAINT locale_set`); err != nil {
		log.Fatal(err)
	}
	// La contrainte validée prouve qu'il n'y a pas de NULL : SET NOT NULL n'a plus à parcourir la table.
	step("4b. NOT NULL", `ALTER TABLE l6_users ALTER COLUMN locale SET NOT NULL;
		ALTER TABLE l6_users DROP CONSTRAINT locale_set`)
	fmt.Println("nouveau code :", exec(`INSERT INTO l6_users (name, locale) VALUES ($1, $2)`, "Awa", "fr"))
}
```

Sortie :

```
départ                                       ancien code accepté : true
1. élargir : colonne nullable                ancien code accepté : true
   lot 1 : 1000 lignes
   lot 2 : 1000 lignes
   lot 3 : 502 lignes
4a. contrainte NOT VALID (trop tôt !)        ancien code accepté : false
4b. NOT NULL                                 ancien code accepté : false
nouveau code : <nil>
```

## Exemple

Un migrateur complet, testé sur trois scénarios : deux instances qui démarrent ensemble, une migration
modifiée après coup, une migration qui échoue au milieu.

```go
package main

import (
	"context"
	"crypto/sha256"
	"database/sql"
	"encoding/hex"
	"fmt"
	"io/fs"
	"log"
	"os"
	"path"
	"slices"
	"strconv"
	"strings"
	"sync"
	"testing/fstest"

	_ "github.com/jackc/pgx/v5/stdlib"
)

type Migration struct {
	Version int
	Name    string
	SQL     string
	Sum     string // empreinte du contenu : détecte une migration modifiée après coup
}

// Load lit les fichiers NNNN_nom.sql d'un fs.FS (un embed.FS en production).
func Load(fsys fs.FS) ([]Migration, error) {
	files, err := fs.Glob(fsys, "*.sql")
	if err != nil {
		return nil, err
	}
	var ms []Migration
	for _, f := range files {
		prefix, name, ok := strings.Cut(strings.TrimSuffix(path.Base(f), ".sql"), "_")
		v, err := strconv.Atoi(prefix)
		if !ok || err != nil || v <= 0 {
			return nil, fmt.Errorf("%s : nom attendu NNNN_description.sql", f)
		}
		body, err := fs.ReadFile(fsys, f)
		if err != nil {
			return nil, err
		}
		sum := sha256.Sum256(body)
		ms = append(ms, Migration{v, name, string(body), hex.EncodeToString(sum[:8])})
	}
	slices.SortFunc(ms, func(a, b Migration) int { return a.Version - b.Version })
	for i := 1; i < len(ms); i++ {
		if ms[i].Version == ms[i-1].Version {
			return nil, fmt.Errorf("version %d en double", ms[i].Version)
		}
	}
	return ms, nil
}

const lockID = 727_001 // identifiant arbitraire, propre à ce service

// Migrate applique les migrations manquantes, chacune dans sa transaction, sous un verrou
// consultatif : deux instances qui démarrent ensemble ne migrent pas en même temps.
func Migrate(ctx context.Context, db *sql.DB, ms []Migration) (applied int, err error) {
	conn, err := db.Conn(ctx) // le verrou de session exige UNE connexion
	if err != nil {
		return 0, err
	}
	defer conn.Close()
	if _, err := conn.ExecContext(ctx, `SELECT pg_advisory_lock($1)`, lockID); err != nil {
		return 0, err
	}
	defer conn.ExecContext(context.WithoutCancel(ctx), `SELECT pg_advisory_unlock($1)`, lockID)

	if _, err := conn.ExecContext(ctx, `CREATE TABLE IF NOT EXISTS schema_migrations (
		version    int PRIMARY KEY,
		name       text NOT NULL,
		checksum   text NOT NULL,
		applied_at timestamptz NOT NULL DEFAULT now())`); err != nil {
		return 0, err
	}
	done := map[int]string{}
	rows, err := conn.QueryContext(ctx, `SELECT version, checksum FROM schema_migrations`)
	if err != nil {
		return 0, err
	}
	for rows.Next() {
		var v int
		var sum string
		if err := rows.Scan(&v, &sum); err != nil {
			rows.Close()
			return 0, err
		}
		done[v] = sum
	}
	rows.Close()
	if err := rows.Err(); err != nil {
		return 0, err
	}

	for _, m := range ms {
		if sum, ok := done[m.Version]; ok {
			if sum != m.Sum {
				return applied, fmt.Errorf("migration %d (%s) modifiée après application", m.Version, m.Name)
			}
			continue
		}
		err := func() error {
			tx, err := conn.BeginTx(ctx, nil)
			if err != nil {
				return err
			}
			defer tx.Rollback()
			if _, err := tx.ExecContext(ctx, m.SQL); err != nil {
				return err
			}
			if _, err := tx.ExecContext(ctx,
				`INSERT INTO schema_migrations (version, name, checksum) VALUES ($1, $2, $3)`,
				m.Version, m.Name, m.Sum); err != nil {
				return err
			}
			return tx.Commit()
		}()
		if err != nil {
			return applied, fmt.Errorf("migration %d (%s) : %w", m.Version, m.Name, err)
		}
		applied++
	}
	return applied, nil
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	db.ExecContext(ctx, `DROP TABLE IF EXISTS schema_migrations, l6_reviews, l6_books`) // repartir de zéro

	// En production : //go:embed migrations/*.sql  puis  fs.Sub(migrationsFS, "migrations").
	fsys := fstest.MapFS{
		"0001_books.sql": {Data: []byte(`
			CREATE TABLE l6_books (
				id    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
				title text NOT NULL
			);`)},
		"0002_books_author.sql": {Data: []byte(`
			ALTER TABLE l6_books ADD COLUMN author text NOT NULL DEFAULT '';`)},
		"0003_reviews.sql": {Data: []byte(`
			CREATE TABLE l6_reviews (
				book_id bigint NOT NULL REFERENCES l6_books(id) ON DELETE CASCADE,
				rating  int NOT NULL CHECK (rating BETWEEN 1 AND 5)
			);`)},
	}
	ms, err := Load(fsys)
	if err != nil {
		log.Fatal(err)
	}

	// Deux instances démarrent en même temps.
	var wg sync.WaitGroup
	results := make([]int, 2)
	for i := range 2 {
		wg.Go(func() {
			n, err := Migrate(ctx, db, ms)
			if err != nil {
				log.Fatal(err)
			}
			results[i] = n
		})
	}
	wg.Wait()
	fmt.Println("appliquées par les deux instances :", results[0]+results[1])

	n, err := Migrate(ctx, db, ms)
	fmt.Println("troisième démarrage :", n, err)

	// Quelqu'un « corrige » une migration déjà appliquée.
	fsys["0002_books_author.sql"] = &fstest.MapFile{Data: []byte(
		`ALTER TABLE l6_books ADD COLUMN author text NOT NULL DEFAULT 'inconnu';`)}
	ms, _ = Load(fsys)
	_, err = Migrate(ctx, db, ms)
	fmt.Println("après modification :", err)

	// Une migration qui échoue est annulée entièrement.
	fsys["0002_books_author.sql"] = &fstest.MapFile{Data: []byte(`
			ALTER TABLE l6_books ADD COLUMN author text NOT NULL DEFAULT '';`)}
	fsys["0004_bad.sql"] = &fstest.MapFile{Data: []byte(`
		ALTER TABLE l6_books ADD COLUMN isbn text;
		ALTER TABLE l6_books ADD COLUMN isbn text;`)}
	ms, _ = Load(fsys)
	_, err = Migrate(ctx, db, ms)
	fmt.Println("migration 4 :", err)
	var cols int
	db.QueryRowContext(ctx, `SELECT count(*) FROM information_schema.columns
		WHERE table_name = 'l6_books' AND column_name = 'isbn'`).Scan(&cols)
	fmt.Println("colonne isbn créée :", cols == 1)
}
```

Sortie :

```
appliquées par les deux instances : 3
troisième démarrage : 0 <nil>
après modification : migration 2 (books_author) modifiée après application
migration 4 : migration 4 (bad) : ERROR: column "isbn" of relation "l6_books" already exists (SQLSTATE 42701)
colonne isbn créée : false
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `Load(fsys fs.FS)` | Fonctionne avec `embed.FS` en production et `fstest.MapFS` en test. |
| Nom `NNNN_description.sql` | Le numéro donne l'ordre ; le tri est **numérique** (`Atoi`), pas alphabétique. |
| Version en double → erreur | Deux branches qui ont créé la même version sont détectées avant toute exécution. |
| `db.Conn` + `pg_advisory_lock` | Le verrou de session vit sur **une** connexion ; toutes les étapes passent par elle. |
| `defer … pg_advisory_unlock` avec `WithoutCancel` | Le verrou est relâché même si `ctx` est annulé. |
| `CREATE TABLE IF NOT EXISTS schema_migrations` | Le migrateur crée sa propre table de suivi. |
| Une transaction par migration, avec l'`INSERT` de suivi | Migration et enregistrement réussissent ou échouent **ensemble**. |
| Empreinte comparée | « Modifiée après application » : on refuse au lieu de diverger. |
| `appliquées … : 3` | Les deux instances se partagent le travail **sans** l'appliquer deux fois (laquelle fait quoi dépend de l'ordonnancement). |
| Migration 4 en échec, colonne `isbn` absente | La première instruction a été annulée avec la seconde. |
| Pas de `lock_timeout` | Il **manque** ici, pour garder l'exemple court : ces tables viennent d'être créées et personne d'autre ne les utilise. Un vrai migrateur le fixe avant chaque migration (exercice intermédiaire). |

## Erreurs fréquentes

1. **Modifier une migration déjà appliquée** au lieu d'en écrire une nouvelle.
2. **Tri alphabétique** des fichiers sans numéros de largeur fixe (`10_…` avant `2_…`).
3. **Pas de verrou** : plusieurs instances migrent en même temps.
4. **Migrations hors transaction** quand la base le permet.
5. **Pas de `lock_timeout`** : la migration gèle l'application dans la file des verrous.
6. **Une migration incompatible avec le code encore déployé** (renommage, suppression, `NOT NULL` d'un coup).
7. **`CREATE INDEX` sans `CONCURRENTLY`** sur une grosse table en production (et oublier que
   `CONCURRENTLY` ne peut pas être dans une transaction). Avec le verrou de l'exemple, une instance qui
   attend dans `pg_advisory_lock` bloque aussi `CONCURRENTLY` : les deux s'interbloquent
   (`40P01`, mesuré). Il faut alors essayer `pg_try_advisory_lock` à intervalles réguliers.
8. **Un `UPDATE` massif** dans une migration : réécriture et verrous sur toute la table.
9. **Compter sur les migrations `down`** comme plan de retour arrière.
10. **Le schéma modifié à la main** en production : il diverge de ce que disent les migrations.

Les erreurs 1, 6 et 10 vues par le code en production : une migration « évidente » qui casse la version encore déployée.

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
	defer db.ExecContext(ctx, `DROP TABLE IF EXISTS l6_err`)

	// La requête du code déjà déployé.
	oldCode := func() error {
		var id int
		return db.QueryRowContext(ctx, `INSERT INTO l6_err (name) VALUES ('x') RETURNING id`).Scan(&id)
	}
	const start = `DROP TABLE IF EXISTS l6_err;
		CREATE TABLE l6_err (id int GENERATED ALWAYS AS IDENTITY, name text); INSERT INTO l6_err (name) VALUES ('a')`

	for _, m := range []string{
		`ALTER TABLE l6_err RENAME COLUMN name TO title`,
		`ALTER TABLE l6_err DROP COLUMN name`,
		`ALTER TABLE l6_err ADD COLUMN lang text NOT NULL`, // refusée : la table contient déjà une ligne
		`ALTER TABLE l6_err ADD COLUMN lang text NOT NULL DEFAULT 'fr'`,
		`ALTER TABLE l6_err ADD COLUMN lang text NOT NULL DEFAULT 'fr'; ALTER TABLE l6_err ALTER lang DROP DEFAULT`,
	} {
		if _, err := db.ExecContext(ctx, start); err != nil {
			log.Fatal(err)
		}
		fmt.Println("-", m)
		if _, err := db.ExecContext(ctx, m); err != nil {
			fmt.Println("    migration :", err)
			continue
		}
		fmt.Println("    ancien code :", oldCode())
	}
}
```

Sortie :

```
- ALTER TABLE l6_err RENAME COLUMN name TO title
    ancien code : ERROR: column "name" of relation "l6_err" does not exist (SQLSTATE 42703)
- ALTER TABLE l6_err DROP COLUMN name
    ancien code : ERROR: column "name" of relation "l6_err" does not exist (SQLSTATE 42703)
- ALTER TABLE l6_err ADD COLUMN lang text NOT NULL
    migration : ERROR: column "lang" of relation "l6_err" contains null values (SQLSTATE 23502)
- ALTER TABLE l6_err ADD COLUMN lang text NOT NULL DEFAULT 'fr'
    ancien code : <nil>
- ALTER TABLE l6_err ADD COLUMN lang text NOT NULL DEFAULT 'fr'; ALTER TABLE l6_err ALTER lang DROP DEFAULT
    ancien code : ERROR: null value in column "lang" of relation "l6_err" violates not-null constraint (SQLSTATE 23502)
```

## Bonnes pratiques Go

- Migrations SQL embarquées (`embed`), migrateur écrit contre `fs.FS`.
- Une transaction par migration ; verrou consultatif ; empreintes vérifiées.
- `SET lock_timeout` court dans chaque migration ; réessayer plus tard plutôt que geler l'application.
- *Expand/contract* pour tout changement incompatible ; chaque migration compatible avec la version N−1.
- Index par `CREATE INDEX CONCURRENTLY`, hors transaction ; gros rattrapages par lots, hors migration.
- En avant seulement ; la sauvegarde et la restauration sont le vrai plan de secours.
- Un test qui applique **toutes** les migrations sur une base vide, à chaque intégration continue.

La dernière règle, en test : toutes les migrations sur un schéma vide, puis les requêtes de la version précédente du code.

#### Programme complet

```
# Fichier : migrations/0001_books.sql
SET LOCAL lock_timeout = '2s';
CREATE TABLE books (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, title text NOT NULL);
```

```
# Fichier : migrations/0002_lang.sql
SET LOCAL lock_timeout = '2s';
ALTER TABLE books ADD COLUMN lang text NOT NULL DEFAULT 'fr';
```

```go
// Fichier : schema.go
package schema

import (
	"context"
	"database/sql"
	"embed"
	"fmt"
	"io/fs"
)

//go:embed migrations/*.sql
var files embed.FS

// ApplyAll exécute chaque fichier dans sa transaction. (Le suivi et le verrou : voir l'exemple.)
func ApplyAll(ctx context.Context, conn *sql.Conn) error {
	names, err := fs.Glob(files, "migrations/*.sql")
	if err != nil {
		return err
	}
	for _, name := range names {
		if err := applyOne(ctx, conn, name); err != nil {
			return fmt.Errorf("%s : %w", name, err)
		}
	}
	return nil
}

func applyOne(ctx context.Context, conn *sql.Conn, name string) error {
	body, err := files.ReadFile(name)
	if err != nil {
		return err
	}
	tx, err := conn.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()
	if _, err := tx.ExecContext(ctx, string(body)); err != nil {
		return err
	}
	return tx.Commit()
}
```

```go
// Fichier : schema_test.go
package schema

import (
	"context"
	"database/sql"
	"os"
	"testing"

	_ "github.com/jackc/pgx/v5/stdlib"
)

func TestAllMigrations(t *testing.T) {
	dsn := os.Getenv("DATABASE_URL")
	if dsn == "" {
		t.Skip("DATABASE_URL non définie")
	}
	db, err := sql.Open("pgx", dsn)
	if err != nil {
		t.Fatal(err)
	}
	defer db.Close()
	conn, err := db.Conn(t.Context()) // search_path est un état de session : une seule connexion
	if err != nil {
		t.Fatal(err)
	}
	defer conn.Close()
	// Un schéma vide, réservé au test. Le nettoyage utilise context.Background() : t.Context()
	// est déjà annulé pendant Cleanup (leçon 7).
	if _, err := conn.ExecContext(t.Context(), `CREATE SCHEMA l6_all; SET search_path = l6_all`); err != nil {
		t.Fatal(err)
	}
	defer conn.ExecContext(context.Background(), `DROP SCHEMA l6_all CASCADE; RESET search_path`)

	if err := ApplyAll(t.Context(), conn); err != nil {
		t.Fatal(err)
	}
	// La requête de la version précédente du code, qui ignore la colonne lang.
	var id int64
	if err := conn.QueryRowContext(t.Context(),
		`INSERT INTO books (title) VALUES ('Nana') RETURNING id`).Scan(&id); err != nil {
		t.Fatalf("incompatible avec la version déployée : %v", err)
	}
	var lang string
	if err := conn.QueryRowContext(t.Context(), `SELECT lang FROM books WHERE id = $1`, id).Scan(&lang); err != nil || lang != "fr" {
		t.Fatalf("lang = %q, %v", lang, err)
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestAllMigrations
--- PASS: TestAllMigrations (0.05s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- Schéma = fichiers numérotés, appliqués une fois, jamais modifiés ; table de suivi dans la base.
- Migrateur : ordre, transaction par migration, verrou consultatif, empreintes.
- Certaines opérations réécrivent la table ou bloquent les écritures ; mesurer, éviter, ou `CONCURRENTLY`.
- Un `ALTER` qui attend son verrou bloque tout ce qui arrive derrière lui : `lock_timeout`.
- Sans coupure = *expand/contract* : plusieurs déploiements, chacun compatible avec le précédent.

---

➡️ [Exercices](exercices.md)
