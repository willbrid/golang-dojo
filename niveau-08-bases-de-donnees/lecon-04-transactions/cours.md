# Leçon 4 — Transactions

> Un virement, c'est deux écritures : débiter un compte, créditer l'autre. Si le programme s'arrête
> entre les deux, de l'argent disparaît. Si deux virements lisent le même solde en même temps, l'un des
> deux débits est perdu. Les transactions règlent le premier problème **par construction** ; le second
> demande de comprendre l'**isolation**, et c'est là que se cachent les bugs les plus coûteux, parce
> qu'ils n'apparaissent qu'en charge. Cette leçon donne les deux, avec des mesures.

## Objectifs

1. Ouvrir, valider et annuler une transaction sans jamais en laisser une ouverte.
2. Écrire un `WithTx` qui garantit `Commit` ou `Rollback` sur tous les chemins.
3. Reconnaître la **mise à jour perdue** et la corriger (`FOR UPDATE`, `UPDATE` atomique, isolation).
4. Connaître les niveaux d'isolation de PostgreSQL et **réessayer** une transaction sérialisable.
5. Éviter les interblocages en verrouillant dans un ordre fixe.

## Explication

### Le cycle de vie

```go
tx, err := db.BeginTx(ctx, nil)   // réserve UNE connexion du pool, envoie BEGIN
if err != nil {
	return err
}
defer tx.Rollback()                // filet de sécurité sur tous les chemins

if _, err := tx.ExecContext(ctx, `UPDATE …`); err != nil {
	return err                     // → Rollback par le defer
}
return tx.Commit()                 // → COMMIT ; le Rollback différé devient sans effet
```

- Une transaction est attachée à **une** connexion, réservée de `BeginTx` jusqu'à `Commit` ou `Rollback`.
  Toutes les instructions passent par `tx`, **jamais** par `db` : `db.ExecContext` à l'intérieur
  utiliserait une **autre** connexion, hors transaction (et avec un pool d'une seule connexion,
  attendrait indéfiniment celle que la transaction retient).
- `defer tx.Rollback()` est **le** patron. Après un `Commit` réussi, `Rollback` ne fait rien et rend
  `sql.ErrTxDone` (`transaction has already been committed or rolled back`), qu'on ignore. Sur tous les
  autres chemins (erreur, `return` anticipé, **panique**), il annule.
- Si `ctx` est annulé pendant la transaction, `database/sql` l'annule lui-même ; le `Commit` suivant
  échoue (mesuré : `context canceled`, ou `ErrTxDone` si l'annulation a déjà eu lieu).
- Une transaction ne peut avoir qu'un seul résultat ouvert à la fois. Lancer une instruction alors qu'un
  `Rows` de la même transaction n'est pas entièrement lu donne `driver: bad connection` (mesuré) : on lit
  et ferme le résultat **avant** l'instruction suivante.

`tx.Commit()` peut échouer : contrainte vérifiée en fin de transaction, conflit de sérialisation,
connexion perdue. Son erreur se traite **toujours**.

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

var db *sql.DB // globale pour raccourcir l'exemple ; dans un service, elle est injectée (leçon 1)

func count(ctx context.Context) (n int) {
	if err := db.QueryRowContext(ctx, `SELECT count(*) FROM l4_life`).Scan(&n); err != nil {
		log.Fatal(err)
	}
	return n
}

// insertTwo écrit deux lignes, tout ou rien. how décide de la fin.
func insertTwo(ctx context.Context, how string) (err error) {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer func() {
		// Sans effet après un Commit réussi : Rollback rend alors sql.ErrTxDone.
		rbErr := tx.Rollback()
		fmt.Printf("  %-8s Rollback différé → %v\n", how, rbErr)
	}()
	if _, err := tx.ExecContext(ctx, `INSERT INTO l4_life VALUES ('a'), ('b')`); err != nil {
		return err
	}
	switch how {
	case "erreur":
		return errors.New("règle métier non respectée")
	case "panique":
		panic("bogue")
	}
	return tx.Commit()
}

func main() {
	ctx := context.Background()
	var err error
	if db, err = sql.Open("pgx", os.Getenv("DATABASE_URL")); err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l4_life; CREATE TABLE l4_life (s text)`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l4_life`)

	for _, how := range []string{"commit", "erreur", "panique"} {
		func() {
			defer func() {
				if r := recover(); r != nil {
					fmt.Println("  panique récupérée :", r)
				}
			}()
			fmt.Println("  résultat :", insertTwo(ctx, how))
		}()
		fmt.Println(how, "→ lignes en base :", count(ctx), "| connexions retenues :", db.Stats().InUse)
	}

	// Contexte annulé pendant la transaction : elle ne peut plus être validée.
	cctx, cancel := context.WithCancel(ctx)
	tx, err := db.BeginTx(cctx, nil)
	if err != nil {
		log.Fatal(err)
	}
	if _, err := tx.ExecContext(cctx, `INSERT INTO l4_life VALUES ('c')`); err != nil {
		log.Fatal(err)
	}
	cancel()
	fmt.Println("Commit après annulation échoue :", tx.Commit() != nil, "| lignes :", count(ctx))

	// Un Rows encore ouvert occupe la connexion de la transaction.
	tx, err = db.BeginTx(ctx, nil)
	if err != nil {
		log.Fatal(err)
	}
	defer tx.Rollback()
	rows, err := tx.QueryContext(ctx, `SELECT s FROM l4_life`)
	if err != nil {
		log.Fatal(err)
	}
	rows.Next()
	_, err = tx.ExecContext(ctx, `DELETE FROM l4_life`)
	fmt.Println("rows ouvert :", err)
	rows.Close()
	_, err = tx.ExecContext(ctx, `DELETE FROM l4_life`)
	fmt.Println("rows fermé  :", err)
}
```

Sortie :

```
  commit   Rollback différé → sql: transaction has already been committed or rolled back
  résultat : <nil>
commit → lignes en base : 2 | connexions retenues : 0
  erreur   Rollback différé → <nil>
  résultat : règle métier non respectée
erreur → lignes en base : 2 | connexions retenues : 0
  panique  Rollback différé → <nil>
  panique récupérée : bogue
panique → lignes en base : 2 | connexions retenues : 0
Commit après annulation échoue : true | lignes : 2
rows ouvert : driver: bad connection
rows fermé  : <nil>
```

### `WithTx` : le patron en une fonction

Plutôt que de répéter ces lignes dans chaque fonction, on les écrit une fois :

```go
func WithTx(ctx context.Context, db *sql.DB, opts *sql.TxOptions, fn func(*sql.Tx) error) error {
	tx, err := db.BeginTx(ctx, opts)
	if err != nil {
		return err
	}
	defer tx.Rollback()
	if err := fn(tx); err != nil {
		return err
	}
	return tx.Commit()
}
```

Le code métier ne voit plus que `fn` : il rend une erreur pour annuler, `nil` pour valider. Une panique
dans `fn` remonte, mais le `defer` annule d'abord la transaction (N2 L7).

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

func WithTx(ctx context.Context, db *sql.DB, opts *sql.TxOptions, fn func(*sql.Tx) error) error {
	tx, err := db.BeginTx(ctx, opts)
	if err != nil {
		return err
	}
	defer tx.Rollback()
	if err := fn(tx); err != nil {
		return err
	}
	return tx.Commit()
}

var ErrEmpty = errors.New("commande vide")

// CreateOrder écrit dans deux tables, sans une ligne de gestion de transaction.
func CreateOrder(ctx context.Context, db *sql.DB, customer string, skus []string) (id int64, err error) {
	err = WithTx(ctx, db, nil, func(tx *sql.Tx) error {
		if err := tx.QueryRowContext(ctx,
			`INSERT INTO l4_orders (customer) VALUES ($1) RETURNING id`, customer).Scan(&id); err != nil {
			return err
		}
		for _, sku := range skus {
			if _, err := tx.ExecContext(ctx, `INSERT INTO l4_lines (order_id, sku) VALUES ($1, $2)`, id, sku); err != nil {
				return fmt.Errorf("ligne %q : %w", sku, err)
			}
		}
		if len(skus) == 0 {
			return ErrEmpty // la commande déjà insérée sera annulée
		}
		return nil
	})
	if err != nil {
		return 0, err // l'id obtenu avant l'annulation ne désigne rien
	}
	return id, nil
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l4_lines, l4_orders;
		CREATE TABLE l4_orders (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, customer text NOT NULL);
		CREATE TABLE l4_lines (order_id bigint REFERENCES l4_orders(id), sku text CHECK (sku <> ''))`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l4_lines, l4_orders`)

	fmt.Println(CreateOrder(ctx, db, "Awa", []string{"A1", "B2"}))
	_, err = CreateOrder(ctx, db, "Léo", nil)
	fmt.Println(err, errors.Is(err, ErrEmpty))
	_, err = CreateOrder(ctx, db, "Mia", []string{"A1", ""}) // la seconde ligne viole le CHECK
	fmt.Println(err)

	var orders, lines int
	err = db.QueryRowContext(ctx,
		`SELECT (SELECT count(*) FROM l4_orders), (SELECT count(*) FROM l4_lines)`).Scan(&orders, &lines)
	fmt.Println("en base : commandes =", orders, "lignes =", lines, err)
	// Une séquence n'est jamais annulée : les identifiants 2 et 3 sont perdus, et c'est normal.
	fmt.Println(CreateOrder(ctx, db, "Awa", []string{"C3"}))
}
```

Sortie :

```
1 <nil>
commande vide true
ligne "" : ERROR: new row for relation "l4_lines" violates check constraint "l4_lines_sku_check" (SQLSTATE 23514)
en base : commandes = 1 lignes = 2 <nil>
4 <nil>
```

### Ce qu'on ne fait pas dans une transaction

Une transaction retient une connexion **et** des verrous. Pendant qu'elle est ouverte, d'autres
transactions attendent. Donc, à l'intérieur :

- **pas d'appel réseau** (HTTP vers un autre service, envoi d'e-mail) : s'il prend 30 s, les verrous
  sont tenus 30 s ;
- **pas d'attente d'un utilisateur** ;
- **pas de travail long** qui pourrait être fait avant.

Une transaction ouverte et inactive apparaît dans `pg_stat_activity` avec l'état
`idle in transaction` (mesuré). C'est un signal d'alarme en production. PostgreSQL peut les couper
automatiquement (`idle_in_transaction_session_timeout`).

Mesuré : le même « appel réseau » de 300 ms (simulé par `time.Sleep`), à l'intérieur puis à l'extérieur de la transaction. Pendant ce temps, un autre client veut modifier la même ligne.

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

func slowCall() { time.Sleep(300 * time.Millisecond) } // paiement, e-mail, autre service…

func update(ctx context.Context, db *sql.DB, insideCall bool, locked chan<- struct{}) error {
	if !insideCall {
		slowCall()
	}
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()
	if _, err := tx.ExecContext(ctx, `UPDATE l4_slow SET n = n + 1 WHERE id = 1`); err != nil {
		return err
	}
	if insideCall {
		close(locked) // le verrou de ligne est pris ; il le restera pendant tout l'appel
		slowCall()
	}
	return tx.Commit()
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL")+"&application_name=l4_slow")
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l4_slow;
		CREATE TABLE l4_slow (id int PRIMARY KEY, n int); INSERT INTO l4_slow VALUES (1, 0)`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l4_slow`)

	for _, inside := range []bool{true, false} {
		locked, done := make(chan struct{}), make(chan error, 1)
		go func() { done <- update(ctx, db, inside, locked) }()
		if inside {
			<-locked
			time.Sleep(50 * time.Millisecond)
			var state string
			err := db.QueryRowContext(ctx, `SELECT state FROM pg_stat_activity
				WHERE application_name = 'l4_slow' AND pid <> pg_backend_pid()`).Scan(&state)
			fmt.Println("vu par le serveur pendant l'appel :", state, err)
		}
		start := time.Now()
		if _, err := db.ExecContext(ctx, `UPDATE l4_slow SET n = n + 1 WHERE id = 1`); err != nil {
			log.Fatal(err)
		}
		waited := time.Since(start)
		if err := <-done; err != nil {
			log.Fatal(err)
		}
		fmt.Printf("appel dans la transaction = %-5t → l'autre client a attendu plus de 150 ms : %t\n",
			inside, waited > 150*time.Millisecond)
	}
}
```

Sortie :

```
vu par le serveur pendant l'appel : idle in transaction <nil>
appel dans la transaction = true  → l'autre client a attendu plus de 150 ms : true
appel dans la transaction = false → l'autre client a attendu plus de 150 ms : false
```

### La mise à jour perdue

Un retrait écrit naïvement : lire le solde, calculer, écrire.

```go
tx.QueryRowContext(ctx, `SELECT balance FROM accounts WHERE id = 1`).Scan(&b)
tx.ExecContext(ctx, `UPDATE accounts SET balance = $1 WHERE id = 1`, b-1)
```

Mesuré : 100 goroutines font chacune un retrait de 1 sur un solde de 1 000. Résultat attendu : 900.

| Variante | Solde final | Transactions en échec |
|---|---|---|
| Naïve (`READ COMMITTED`, défaut) | **993** | 0 |
| `SELECT … FOR UPDATE` | 900 | 0 |
| Isolation `SERIALIZABLE` | 989 | **89** (`40001 could not serialize access due to concurrent update`) |
| Isolation `REPEATABLE READ` | 989 | **89** (même erreur) |

**La transaction ne suffit pas.** Dans la version naïve, chaque transaction est atomique, et pourtant 93
retraits sur 100 ont disparu : deux transactions lisent le même solde (1 000), écrivent chacune 999, et
la seconde écrase la première. C'est le « vérifier puis agir » de N6 L6, entre processus.

Trois corrections, dans l'ordre de préférence :

1. **Laisser la base faire le calcul**, en une instruction atomique :
   `UPDATE accounts SET balance = balance - $1 WHERE id = $2 AND balance >= $1`, puis
   `RowsAffected() == 0` signifie « solde insuffisant ». Pas de lecture préalable, pas de course.
2. **Verrouiller la ligne lue** : `SELECT … FOR UPDATE`. La seconde transaction **attend** que la première
   se termine, puis lit la valeur à jour. Indispensable quand la décision demande plusieurs lectures
   (l'exemple ci-dessous).
3. **Monter l'isolation** à `SERIALIZABLE` (ou `REPEATABLE READ`) : PostgreSQL **détecte** le conflit
   et fait échouer l'une des transactions (code `40001`). Rien n'est perdu, mais la transaction refusée
   doit être **rejouée** par le programme. Sans boucle de réessai, 89 retraits sur 100 sont refusés.

L'exercice E1 fait la mesure avec 100 goroutines. Ce programme déroule le scénario pas à pas, avec deux transactions seulement : il donne toujours le même résultat.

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

func must[T any](v T, err error) T {
	if err != nil {
		log.Fatal(err)
	}
	return v
}

func balance(ctx context.Context, tx *sql.Tx) (b int) {
	if err := tx.QueryRowContext(ctx, `SELECT balance FROM l4_lost WHERE id = 1`).Scan(&b); err != nil {
		log.Fatal(err)
	}
	return b
}

// interleave : A et B lisent, A écrit et valide, puis B écrit à partir de ce qu'elle a lu.
func interleave(ctx context.Context, db *sql.DB, level sql.IsolationLevel) {
	must(db.ExecContext(ctx, `UPDATE l4_lost SET balance = 1000`))
	opts := &sql.TxOptions{Isolation: level}
	a, b := must(db.BeginTx(ctx, opts)), must(db.BeginTx(ctx, opts))
	defer a.Rollback()
	defer b.Rollback()

	readA, readB := balance(ctx, a), balance(ctx, b)
	must(a.ExecContext(ctx, `UPDATE l4_lost SET balance = $1 WHERE id = 1`, readA-100))
	if err := a.Commit(); err != nil {
		log.Fatal(err)
	}
	_, err := b.ExecContext(ctx, `UPDATE l4_lost SET balance = $1 WHERE id = 1`, readB-200)
	if err == nil {
		err = b.Commit()
	}
	var final int
	db.QueryRowContext(ctx, `SELECT balance FROM l4_lost WHERE id = 1`).Scan(&final)
	fmt.Printf("%-16s A et B ont lu %d et %d ; solde final %d ; erreur de B : %v\n", level, readA, readB, final, err)
}

func main() {
	ctx := context.Background()
	db := must(sql.Open("pgx", os.Getenv("DATABASE_URL")))
	defer db.Close()
	must(db.ExecContext(ctx, `DROP TABLE IF EXISTS l4_lost;
		CREATE TABLE l4_lost (id int PRIMARY KEY, balance int); INSERT INTO l4_lost VALUES (1, 1000)`))
	defer db.ExecContext(ctx, `DROP TABLE l4_lost`)

	// Attendu : 1000 - 100 - 200 = 700.
	interleave(ctx, db, sql.LevelReadCommitted)  // le retrait de A disparaît, sans erreur
	interleave(ctx, db, sql.LevelRepeatableRead) // B est refusée : rien n'est perdu, à rejouer

	// Correction préférée : la base calcule à partir de la valeur ACTUELLE.
	must(db.ExecContext(ctx, `UPDATE l4_lost SET balance = 1000`))
	for _, amount := range []int{100, 200, 5000} {
		res := must(db.ExecContext(ctx,
			`UPDATE l4_lost SET balance = balance - $1 WHERE id = 1 AND balance >= $1`, amount))
		fmt.Println("retrait atomique de", amount, "→ accepté :", must(res.RowsAffected()) == 1)
	}
	var final int
	db.QueryRowContext(ctx, `SELECT balance FROM l4_lost WHERE id = 1`).Scan(&final)
	fmt.Println("solde final :", final)
}
```

Sortie :

```
Read Committed   A et B ont lu 1000 et 1000 ; solde final 800 ; erreur de B : <nil>
Repeatable Read  A et B ont lu 1000 et 1000 ; solde final 900 ; erreur de B : ERROR: could not serialize access due to concurrent update (SQLSTATE 40001)
retrait atomique de 100 → accepté : true
retrait atomique de 200 → accepté : true
retrait atomique de 5000 → accepté : false
solde final : 700
```

### Les niveaux d'isolation de PostgreSQL

| Niveau | Ce que voit chaque instruction | Usage |
|---|---|---|
| `READ COMMITTED` (défaut) | ce qui était validé **au début de l'instruction** | le cas courant, avec `FOR UPDATE` ou des `UPDATE` atomiques |
| `REPEATABLE READ` | ce qui était validé **au début de la transaction** (à sa première instruction, pas au `BEGIN`) ; écrire une ligne modifiée entre-temps → `40001` | rapports cohérents (plusieurs lectures sur un même instantané) |
| `SERIALIZABLE` | comme si les transactions s'exécutaient **l'une après l'autre** ; tout conflit → `40001` | règles métier complexes qu'aucun verrou simple n'exprime |

En Go : `db.BeginTx(ctx, &sql.TxOptions{Isolation: sql.LevelSerializable})`. `ReadOnly: true` déclare
une transaction en lecture seule (PostgreSQL refuse alors toute écriture).

Un conflit que seul `SERIALIZABLE` détecte : la règle est « au moins un médecin de garde ». Chaque transaction vérifie la règle, puis modifie une ligne **différente** : il n'y a donc pas de conflit d'écriture. Ce cas s'appelle *write skew*.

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

func must[T any](v T, err error) T {
	if err != nil {
		log.Fatal(err)
	}
	return v
}

func onCall(ctx context.Context, q interface {
	QueryRowContext(context.Context, string, ...any) *sql.Row
}) (n int) {
	if err := q.QueryRowContext(ctx, `SELECT count(*) FROM l4_doctors WHERE on_call`).Scan(&n); err != nil {
		log.Fatal(err)
	}
	return n
}

func main() {
	ctx := context.Background()
	db := must(sql.Open("pgx", os.Getenv("DATABASE_URL")))
	defer db.Close()
	must(db.ExecContext(ctx, `DROP TABLE IF EXISTS l4_doctors; CREATE TABLE l4_doctors (name text PRIMARY KEY, on_call bool)`))
	defer db.ExecContext(ctx, `DROP TABLE l4_doctors`)

	const leave = `UPDATE l4_doctors SET on_call = false WHERE name = $1`
	for _, level := range []sql.IsolationLevel{sql.LevelReadCommitted, sql.LevelRepeatableRead, sql.LevelSerializable} {
		must(db.ExecContext(ctx, `TRUNCATE l4_doctors`))
		must(db.ExecContext(ctx, `INSERT INTO l4_doctors VALUES ('Awa', true), ('Léo', true)`))

		opts := &sql.TxOptions{Isolation: level}
		a, b := must(db.BeginTx(ctx, opts)), must(db.BeginTx(ctx, opts))
		// Chacun vérifie : « nous sommes deux, je peux partir ».
		seenA, seenB := onCall(ctx, a), onCall(ctx, b)
		must(a.ExecContext(ctx, leave, "Awa"))
		errA := a.Commit()
		_, errB := b.ExecContext(ctx, leave, "Léo")
		if errB == nil {
			errB = b.Commit()
		}
		b.Rollback()
		fmt.Printf("%-16s vus : %d et %d | A : %v | B : %v | encore de garde : %d\n",
			level, seenA, seenB, errA, errB, onCall(ctx, db))
	}

	// Lecture seule : le serveur refuse toute écriture.
	ro := must(db.BeginTx(ctx, &sql.TxOptions{ReadOnly: true}))
	defer ro.Rollback()
	_, err := ro.ExecContext(ctx, `DELETE FROM l4_doctors`)
	fmt.Println(err)
}
```

Sortie :

```
Read Committed   vus : 2 et 2 | A : <nil> | B : <nil> | encore de garde : 0
Repeatable Read  vus : 2 et 2 | A : <nil> | B : <nil> | encore de garde : 0
Serializable     vus : 2 et 2 | A : <nil> | B : ERROR: could not serialize access due to read/write dependencies among transactions (SQLSTATE 40001) | encore de garde : 1
ERROR: cannot execute DELETE in a read-only transaction (SQLSTATE 25006)
```

### Reconnaître et réessayer

Les erreurs PostgreSQL arrivent comme des `*pgconn.PgError` (paquet `github.com/jackc/pgx/v5/pgconn`),
qui portent un **code SQLSTATE** stable :

```go
var pgErr *pgconn.PgError
if errors.As(err, &pgErr) {
	switch pgErr.Code {
	case "40001": // serialization_failure : rejouer la transaction
	case "40P01": // deadlock_detected : rejouer la transaction
	case "23505": // unique_violation : conflit métier (doublon), → 409 (N7 L5)
	case "23503": // foreign_key_violation : référence inexistante
	}
}
```

Rejouer, c'est relancer **toute** la fonction `WithTx`, lectures comprises (les valeurs lues ont pu
changer), avec un nombre de tentatives borné et une petite attente aléatoire (*jitter*, niveau 10) :

```go
func retryable(err error) bool {
	var pgErr *pgconn.PgError
	return errors.As(err, &pgErr) && (pgErr.Code == "40001" || pgErr.Code == "40P01")
}

for attempt := 1; ; attempt++ {
	err = WithTx(ctx, db, &sql.TxOptions{Isolation: sql.LevelSerializable}, fn)
	if err == nil || !retryable(err) || attempt == 5 {
		return err
	}
	// attendre quelques millisecondes aléatoires, en respectant ctx
}
```

Conséquence : `fn` peut s'exécuter **plusieurs fois**. Elle ne doit avoir aucun effet hors de la base
(pas d'e-mail envoyé, pas de compteur en mémoire incrémenté) : ses seuls effets sont dans la
transaction, annulés à chaque échec.

`errors.AsType` (Go 1.26) évite de déclarer la variable `pgErr` à l'avance. Ce programme classe des erreurs réelles ; l'écriture complète de la boucle de réessai est l'exercice intermédiaire.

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

	"github.com/jackc/pgx/v5/pgconn"
	_ "github.com/jackc/pgx/v5/stdlib"
)

var (
	ErrDuplicate = errors.New("déjà enregistré")
	ErrReference = errors.New("référence inexistante")
	ErrRule      = errors.New("valeur refusée par une contrainte")
)

// translate transforme un code stable en erreur du domaine. On ne lit jamais le TEXTE du
// message : il dépend de la version et de la langue du serveur.
func translate(err error) error {
	pgErr, ok := errors.AsType[*pgconn.PgError](err)
	if !ok {
		return err
	}
	switch pgErr.Code {
	case "23505":
		return fmt.Errorf("%w (%s)", ErrDuplicate, pgErr.ConstraintName)
	case "23503":
		return fmt.Errorf("%w (%s)", ErrReference, pgErr.ConstraintName)
	case "23514":
		return fmt.Errorf("%w (%s)", ErrRule, pgErr.ConstraintName)
	}
	return err
}

func retryable(err error) bool {
	pgErr, ok := errors.AsType[*pgconn.PgError](err)
	return ok && (pgErr.Code == "40001" || pgErr.Code == "40P01")
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l4_seats, l4_rooms;
		CREATE TABLE l4_rooms (id int PRIMARY KEY);
		CREATE TABLE l4_seats (
			room int CONSTRAINT seats_room_exists REFERENCES l4_rooms(id),
			num  int CONSTRAINT seats_num_positive CHECK (num > 0),
			CONSTRAINT seats_unique UNIQUE (room, num));
		INSERT INTO l4_rooms VALUES (1); INSERT INTO l4_seats VALUES (1, 1)`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l4_seats, l4_rooms`)

	for _, q := range []string{
		`INSERT INTO l4_seats VALUES (1, 2)`,
		`INSERT INTO l4_seats VALUES (1, 1)`,
		`INSERT INTO l4_seats VALUES (7, 1)`,
		`INSERT INTO l4_seats VALUES (1, -3)`,
		// Un serveur qui signale un conflit de sérialisation, simulé avec son vrai code.
		`DO $$ BEGIN RAISE EXCEPTION 'conflit simulé' USING ERRCODE = '40001'; END $$`,
	} {
		_, err := db.ExecContext(ctx, q)
		fmt.Printf("%-36.36s → %v | à rejouer : %t\n", q, translate(err), retryable(err))
	}

	// Après une erreur, PostgreSQL refuse tout le reste de la transaction : rejouer seulement
	// l'instruction fautive est donc impossible.
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		log.Fatal(err)
	}
	defer tx.Rollback()
	tx.ExecContext(ctx, `INSERT INTO l4_seats VALUES (1, 1)`) // doublon : échoue
	_, err = tx.ExecContext(ctx, `INSERT INTO l4_seats VALUES (1, 3)`)
	fmt.Println("instruction suivante :", err)
}
```

Sortie :

```
INSERT INTO l4_seats VALUES (1, 2)   → <nil> | à rejouer : false
INSERT INTO l4_seats VALUES (1, 1)   → déjà enregistré (seats_unique) | à rejouer : false
INSERT INTO l4_seats VALUES (7, 1)   → référence inexistante (seats_room_exists) | à rejouer : false
INSERT INTO l4_seats VALUES (1, -3)  → valeur refusée par une contrainte (seats_num_positive) | à rejouer : false
DO $$ BEGIN RAISE EXCEPTION 'conflit → ERROR: conflit simulé (SQLSTATE 40001) | à rejouer : true
instruction suivante : ERROR: current transaction is aborted, commands ignored until end of transaction block (SQLSTATE 25P02)
```

### Les interblocages

Deux virements croisés, sans précaution : A verrouille le compte 1 puis attend le 2 ; B verrouille le 2
puis attend le 1. Aucun ne peut avancer. PostgreSQL le détecte (au bout de `deadlock_timeout`, 1 s par
défaut) et tue l'une des transactions. Mesuré, 20 virements croisés simultanés : **15** échecs
`40P01 deadlock detected`.

La correction : **verrouiller toujours dans le même ordre**. `SELECT … WHERE id = ANY($1) ORDER BY id
FOR UPDATE` prend les verrous par identifiant croissant, quel que soit le sens du virement. Les
interblocages restent possibles dans un système complexe : `40P01` fait partie des erreurs à réessayer.

Les canaux imposent l'entrelacement : chaque transaction tient sa première ligne avant de demander la seconde. L'interblocage est donc certain, et non plus probable.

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
	"sync"

	"github.com/jackc/pgx/v5/pgconn"
	_ "github.com/jackc/pgx/v5/stdlib"
)

const lockRow = `SELECT 1 FROM l4_dead WHERE id = $1 FOR UPDATE`

// inOrder verrouille first puis second ; entre les deux, elle attend que l'autre soit prête.
func inOrder(ctx context.Context, db *sql.DB, first, second int, ready *sync.WaitGroup) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()
	if _, err := tx.ExecContext(ctx, lockRow, first); err != nil {
		return err
	}
	ready.Done()
	ready.Wait()
	if _, err := tx.ExecContext(ctx, lockRow, second); err != nil {
		return err
	}
	return tx.Commit()
}

// sorted prend les deux verrous en une requête, toujours par identifiant croissant.
func sorted(ctx context.Context, db *sql.DB, a, b int) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()
	if _, err := tx.ExecContext(ctx,
		`SELECT 1 FROM l4_dead WHERE id = ANY($1) ORDER BY id FOR UPDATE`, []int{a, b}); err != nil {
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
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l4_dead;
		CREATE TABLE l4_dead (id int PRIMARY KEY); INSERT INTO l4_dead VALUES (1), (2)`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l4_dead`)

	var ready, wg sync.WaitGroup
	ready.Add(2)
	var errs [2]error
	wg.Go(func() { errs[0] = inOrder(ctx, db, 1, 2, &ready) })
	wg.Go(func() { errs[1] = inOrder(ctx, db, 2, 1, &ready) })
	wg.Wait()
	dead := 0
	for _, err := range errs {
		if pgErr, ok := errors.AsType[*pgconn.PgError](err); ok {
			dead++
			fmt.Println(pgErr.Code, pgErr.Message)
		}
	}
	// Le serveur en sacrifie une seule ; l'autre obtient ses verrous et réussit.
	fmt.Println("ordre opposé : victimes =", dead)

	var failed int
	var mu sync.Mutex
	for i := range 20 {
		wg.Go(func() {
			a, b := 1, 2
			if i%2 == 1 {
				a, b = b, a
			}
			if err := sorted(ctx, db, a, b); err != nil {
				mu.Lock()
				failed++
				mu.Unlock()
			}
		})
	}
	wg.Wait()
	fmt.Println("ordre fixe, 20 transactions : échecs =", failed)
}
```

Sortie :

```
40P01 deadlock detected
ordre opposé : victimes = 1
ordre fixe, 20 transactions : échecs = 0
```

## Exemple

Des virements tout-ou-rien, concurrents, entre trois comptes.

```go
package main

import (
	"context"
	"database/sql"
	"errors"
	"fmt"
	"log"
	"os"
	"sync"

	_ "github.com/jackc/pgx/v5/stdlib"
)

var (
	ErrInsufficient = errors.New("solde insuffisant")
	ErrNoAccount    = errors.New("compte introuvable")
)

// WithTx exécute fn dans une transaction : Commit si fn réussit, Rollback sinon — y compris
// si fn panique, puisque les defer s'exécutent pendant la remontée d'une panique.
func WithTx(ctx context.Context, db *sql.DB, opts *sql.TxOptions, fn func(*sql.Tx) error) error {
	tx, err := db.BeginTx(ctx, opts)
	if err != nil {
		return err
	}
	defer tx.Rollback() // sans effet après un Commit réussi (rend sql.ErrTxDone, ignoré)
	if err := fn(tx); err != nil {
		return err
	}
	return tx.Commit()
}

// Transfer déplace amount de from vers to, tout ou rien.
func Transfer(ctx context.Context, db *sql.DB, from, to int, amount int64) error {
	return WithTx(ctx, db, nil, func(tx *sql.Tx) error {
		// Verrouiller les DEUX lignes, toujours dans le même ordre (ORDER BY id) :
		// deux transferts croisés ne peuvent pas s'interbloquer.
		rows, err := tx.QueryContext(ctx,
			`SELECT id, balance FROM l4_accounts WHERE id = ANY($1) ORDER BY id FOR UPDATE`,
			[]int{from, to})
		if err != nil {
			return err
		}
		defer rows.Close()
		balances := map[int]int64{}
		for rows.Next() {
			var id int
			var b int64
			if err := rows.Scan(&id, &b); err != nil {
				return err
			}
			balances[id] = b
		}
		if err := rows.Err(); err != nil {
			return err
		}
		rows.Close() // libérer le résultat avant d'envoyer d'autres instructions sur la même connexion

		if _, ok := balances[to]; !ok {
			return fmt.Errorf("compte %d : %w", to, ErrNoAccount)
		}
		b, ok := balances[from]
		if !ok {
			return fmt.Errorf("compte %d : %w", from, ErrNoAccount)
		}
		if b < amount {
			return fmt.Errorf("compte %d (%d) : %w", from, b, ErrInsufficient)
		}
		if _, err := tx.ExecContext(ctx,
			`UPDATE l4_accounts SET balance = balance - $1 WHERE id = $2`, amount, from); err != nil {
			return err
		}
		_, err = tx.ExecContext(ctx,
			`UPDATE l4_accounts SET balance = balance + $1 WHERE id = $2`, amount, to)
		return err
	})
}

func balances(ctx context.Context, db *sql.DB) (string, int64) {
	rows, err := db.QueryContext(ctx, `SELECT id, balance FROM l4_accounts ORDER BY id`)
	if err != nil {
		log.Fatal(err)
	}
	defer rows.Close()
	var s string
	var total int64
	for rows.Next() {
		var id int
		var b int64
		rows.Scan(&id, &b)
		s += fmt.Sprintf("%d:%d ", id, b)
		total += b
	}
	return s, total
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	// Sans limite, 300 goroutines ouvriraient 300 connexions, et PostgreSQL (100 par défaut)
	// refuserait les suivantes : « too many clients already ». Le réglage du pool est la leçon 5.
	db.SetMaxOpenConns(20)
	if _, err := db.ExecContext(ctx, `
		DROP TABLE IF EXISTS l4_accounts;
		CREATE TABLE l4_accounts (id int PRIMARY KEY, balance bigint NOT NULL CHECK (balance >= 0));
		INSERT INTO l4_accounts VALUES (1, 1000), (2, 1000), (3, 1000)`); err != nil {
		log.Fatal(err)
	}

	// 1. Échec métier : rien n'est modifié.
	err = Transfer(ctx, db, 1, 2, 5000)
	fmt.Println("5000 de 1 vers 2 :", err)
	// 2. Échec au milieu : le débit déjà calculé n'est jamais appliqué.
	err = Transfer(ctx, db, 1, 99, 10)
	fmt.Println("10 de 1 vers 99  :", err)
	s, _ := balances(ctx, db)
	fmt.Println("soldes :", s)

	// 3. 300 transferts concurrents dans tous les sens.
	var wg sync.WaitGroup
	var mu sync.Mutex
	var failures []error
	for i := range 300 {
		wg.Go(func() {
			from, to := i%3+1, (i+1)%3+1
			if i%2 == 0 {
				from, to = to, from
			}
			if err := Transfer(ctx, db, from, to, int64(i%7+1)); err != nil {
				mu.Lock()
				failures = append(failures, err)
				mu.Unlock()
			}
		})
	}
	wg.Wait()
	s, total := balances(ctx, db)
	fmt.Println("après 300 transferts concurrents : échecs =", len(failures), "total =", total)
	fmt.Println("soldes :", s)
}
```

Sortie :

```
5000 de 1 vers 2 : compte 1 (1000) : solde insuffisant
10 de 1 vers 99  : compte 99 : compte introuvable
soldes : 1:1000 2:1000 3:1000 
après 300 transferts concurrents : échecs = 0 total = 3000
soldes : 1:1000 2:1006 3:994 
```

Les soldes finaux sont toujours les mêmes, d'une exécution à l'autre : chaque virement a un montant
fixe, et l'ordre dans lequel ils s'exécutent ne change pas la somme reçue par chaque compte.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `defer tx.Rollback()` dans `WithTx` | Annule sur **tous** les chemins, panique comprise ; sans effet après `Commit`. |
| `CHECK (balance >= 0)` | Dernière ligne de défense, dans la base : même un bug Go ne peut pas rendre un solde négatif. |
| `ORDER BY id FOR UPDATE` | Verrouille les deux lignes, **dans un ordre fixe** : pas d'interblocage entre virements croisés. |
| Vérification du solde **après** le verrou | La valeur lue ne peut plus changer avant le `Commit` : pas de mise à jour perdue. |
| `rows.Close()` explicite avant les `UPDATE` | Une transaction = une connexion = un seul résultat ouvert à la fois. |
| `return fmt.Errorf(… ErrInsufficient)` | Une erreur métier suffit à tout annuler : `WithTx` fait le `Rollback`. |
| Virement vers 99 | Le compte 1 a été lu et verrouillé, mais rien n'a été écrit : soldes intacts. |
| `SetMaxOpenConns(20)` | Sans limite, 300 goroutines = 300 connexions, et PostgreSQL refuse au-delà de 100 (leçon 5). |
| `total = 3000` | L'invariant du système, vérifié après la tempête. |

## Erreurs fréquentes

1. **Oublier `defer tx.Rollback()`** : une erreur au milieu laisse la transaction ouverte, la connexion
   retenue et les verrous tenus (`idle in transaction`).
2. **Utiliser `db` au lieu de `tx`** à l'intérieur de la transaction.
3. **Ignorer l'erreur de `Commit`.**
4. **Lire puis écrire sans verrou** en `READ COMMITTED` : la mise à jour perdue, invisible en test.
5. **Monter en `SERIALIZABLE` sans boucle de réessai.**
6. **Réessayer seulement le `Commit`**, ou seulement l'instruction qui a échoué, au lieu de toute la
   transaction.
7. **Des effets de bord dans une transaction rejouable** (e-mail, appel HTTP, compteur Go).
8. **Verrouiller dans un ordre qui dépend des données** (`from` puis `to`).
9. **Des transactions longues** : appel réseau, attente, traitement lourd à l'intérieur.
10. **Une transaction pour une seule instruction** : chaque instruction est déjà atomique.

Les erreurs 3 et 7 : une contrainte vérifiée seulement au `Commit`, et un effet de bord que l'annulation ne défait pas.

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
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l4_defer;
		CREATE TABLE l4_defer (id int PRIMARY KEY, parent int,
			FOREIGN KEY (parent) REFERENCES l4_defer(id) DEFERRABLE INITIALLY DEFERRED)`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l4_defer`)

	sent := 0 // un « e-mail envoyé » : la base ne sait pas l'annuler
	add := func(id, parent int) error {
		tx, err := db.BeginTx(ctx, nil)
		if err != nil {
			return err
		}
		defer tx.Rollback()
		_, err = tx.ExecContext(ctx, `INSERT INTO l4_defer VALUES ($1, $2)`, id, parent)
		fmt.Println("INSERT :", err)
		if err != nil {
			return err
		}
		sent++             // 7. effet hors de la base, AVANT de savoir si la transaction réussit
		return tx.Commit() // 3. c'est ici que la contrainte différée est vérifiée
	}

	fmt.Println("Commit :", add(1, 1))
	fmt.Println("Commit :", add(2, 99))
	var n int
	if err := db.QueryRowContext(ctx, `SELECT count(*) FROM l4_defer`).Scan(&n); err != nil {
		log.Fatal(err)
	}
	fmt.Println("lignes en base :", n, "| e-mails envoyés :", sent)
}
```

Sortie :

```
INSERT : <nil>
Commit : <nil>
INSERT : <nil>
Commit : ERROR: insert or update on table "l4_defer" violates foreign key constraint "l4_defer_parent_fkey" (SQLSTATE 23503)
lignes en base : 1 | e-mails envoyés : 2
```

## Bonnes pratiques Go

- `WithTx(ctx, db, opts, fn)` : un seul endroit qui ouvre, valide et annule.
- Les fonctions d'accès aux données prennent une petite interface (leçon 7) satisfaite par `*sql.DB` et
  `*sql.Tx`, pour être utilisables dans ou hors transaction.
- Préférer l'`UPDATE` atomique ; sinon `FOR UPDATE` ; `SERIALIZABLE` + réessai pour les règles complexes.
- Verrous dans un ordre fixe ; `40001` et `40P01` réessayés avec attente aléatoire et limite.
- Transactions courtes, sans entrée/sortie externe.
- Contraintes en base (`CHECK`, `UNIQUE`, clés étrangères) comme filet de sécurité.

Un stock : la fonction d'accès accepte `*sql.DB` ou `*sql.Tx`, l'`UPDATE` est atomique, une contrainte sert de filet, et la notification part **après** le `Commit`.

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
	"sync"

	_ "github.com/jackc/pgx/v5/stdlib"
)

var ErrOutOfStock = errors.New("stock insuffisant")

// execer est satisfaite par *sql.DB et *sql.Tx.
type execer interface {
	ExecContext(ctx context.Context, query string, args ...any) (sql.Result, error)
}

func take(ctx context.Context, q execer, sku string, qty int) error {
	res, err := q.ExecContext(ctx, `UPDATE l4_stock SET qty = qty - $2 WHERE sku = $1 AND qty >= $2`, sku, qty)
	if err != nil {
		return err
	}
	if n, err := res.RowsAffected(); err != nil || n == 1 {
		return err
	}
	return fmt.Errorf("%s : %w", sku, ErrOutOfStock)
}

func WithTx(ctx context.Context, db *sql.DB, fn func(*sql.Tx) error) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()
	if err := fn(tx); err != nil {
		return err
	}
	return tx.Commit()
}

// buyKit prend deux articles, tout ou rien, dans un ordre fixe (« clou » puis « vis »).
func buyKit(ctx context.Context, db *sql.DB, notify func()) error {
	err := WithTx(ctx, db, func(tx *sql.Tx) error {
		if err := take(ctx, tx, "clou", 1); err != nil {
			return err
		}
		return take(ctx, tx, "vis", 2) // en cas d'échec, le clou est rendu par le Rollback
	})
	if err != nil {
		return err
	}
	notify() // après le Commit : la vente est certaine
	return nil
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	db.SetMaxOpenConns(10)
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l4_stock;
		CREATE TABLE l4_stock (sku text PRIMARY KEY, qty int NOT NULL CHECK (qty >= 0));
		INSERT INTO l4_stock VALUES ('clou', 100), ('vis', 30)`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l4_stock`)

	var wg sync.WaitGroup
	var mu sync.Mutex
	sold, refused, notified := 0, 0, 0
	for range 40 { // 40 acheteurs, mais des vis pour 15 lots seulement
		wg.Go(func() {
			err := buyKit(ctx, db, func() { mu.Lock(); notified++; mu.Unlock() })
			mu.Lock()
			defer mu.Unlock()
			switch {
			case err == nil:
				sold++
			case errors.Is(err, ErrOutOfStock):
				refused++
			default:
				log.Print(err)
			}
		})
	}
	wg.Wait()
	var nails, screws int
	err = db.QueryRowContext(ctx, `SELECT max(qty) FILTER (WHERE sku = 'clou'), max(qty) FILTER (WHERE sku = 'vis')
		FROM l4_stock`).Scan(&nails, &screws)
	fmt.Println("vendus :", sold, "refusés :", refused, "notifications :", notified)
	fmt.Println("restent : clous =", nails, "vis =", screws, err) // les clous des ventes refusées sont revenus
}
```

Sortie :

```
vendus : 15 refusés : 25 notifications : 15
restent : clous = 85 vis = 0 <nil>
```

## Ce que je dois retenir

- Transaction = une connexion réservée ; tout passe par `tx` ; `defer tx.Rollback()` toujours.
- Atomicité ≠ isolation : une transaction n'empêche **pas** la mise à jour perdue en `READ COMMITTED`.
- Corrections : `UPDATE` atomique, `FOR UPDATE`, ou isolation plus forte **avec réessai**.
- Erreurs PostgreSQL : `*pgconn.PgError` et son code (`40001`, `40P01`, `23505`).
- Interblocages : verrouiller dans un ordre fixe, et réessayer `40P01`.

---

➡️ [Exercices](exercices.md)
