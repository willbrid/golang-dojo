# Leçon 5 — Pool de connexions

> Un service en panne de base de données ne plante pas : il **ralentit**, puis cesse de répondre, sans
> une seule erreur dans les journaux de la base. Les requêtes attendent une connexion libre qui ne
> vient pas, parce que le pool est trop petit, ou parce qu'un `Rows` oublié en retient une à chaque
> appel. À l'inverse, un pool trop grand fait tomber la base elle-même. Cette leçon apprend à régler le
> pool, à lire ses statistiques et à trouver une fuite.

## Objectifs

1. Connaître les quatre réglages du pool de `database/sql` et leurs valeurs par défaut.
2. Dimensionner le pool en fonction de la base, du nombre d'instances et de la charge.
3. Reconnaître une **saturation** et une **fuite** dans `db.Stats()` et `pg_stat_activity`.
4. Comprendre pourquoi l'annulation du contexte libère une connexion retenue.
5. Écrire un test qui échoue quand une fonction fuit une connexion.

## Explication

### Le cycle d'une connexion

Quand une requête a besoin d'une connexion, le pool :

1. prend une connexion **inactive** s'il y en a une ;
2. sinon, en **ouvre** une nouvelle, si le plafond `MaxOpenConns` n'est pas atteint ;
3. sinon, **attend** qu'une connexion soit rendue, ou que le contexte de la requête se termine.

Quand la requête rend la connexion (fin du `Scan`, `rows.Close()`, `Commit`…), le pool la garde
inactive, ou la **ferme** s'il en a déjà assez en réserve (`MaxIdleConns`) ou si elle est trop vieille.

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

func show(step string, db *sql.DB) {
	s := db.Stats()
	fmt.Printf("%-42s ouvertes=%d utilisées=%d inactives=%d attentes=%d\n",
		step, s.OpenConnections, s.InUse, s.Idle, s.WaitCount)
}

func must[T any](v T, err error) T {
	if err != nil {
		log.Fatal(err)
	}
	return v
}

func main() {
	ctx := context.Background()
	db := must(sql.Open("pgx", os.Getenv("DATABASE_URL")))
	defer db.Close()
	db.SetMaxOpenConns(2)
	db.SetMaxIdleConns(1)

	c1 := must(db.Conn(ctx))
	show("1. aucune inactive → ouverture", db)
	c2 := must(db.Conn(ctx))
	show("2. plafond pas atteint → ouverture", db)

	// 3. Plafond atteint : attente, jusqu'à la fin du contexte…
	short, cancel := context.WithTimeout(ctx, 50*time.Millisecond)
	defer cancel()
	_, err := db.Conn(short)
	show(fmt.Sprintf("3. attente, puis %v", err), db)

	// … ou jusqu'à ce qu'une connexion soit rendue.
	time.AfterFunc(50*time.Millisecond, func() { c1.Close() })
	c3 := must(db.Conn(ctx))
	show("3. attente, puis connexion rendue", db)

	c2.Close()
	show("4. rendue → gardée (réserve vide)", db)
	c3.Close()
	show("5. rendue → fermée (réserve pleine : 1)", db)
	fmt.Println("fermées faute de place :", db.Stats().MaxIdleClosed)

	must(db.ExecContext(ctx, `SELECT 1`))
	show("6. l'inactive est réutilisée", db)
}
```

Sortie :

```
1. aucune inactive → ouverture             ouvertes=1 utilisées=1 inactives=0 attentes=0
2. plafond pas atteint → ouverture         ouvertes=2 utilisées=2 inactives=0 attentes=0
3. attente, puis context deadline exceeded ouvertes=2 utilisées=2 inactives=0 attentes=1
3. attente, puis connexion rendue          ouvertes=2 utilisées=2 inactives=0 attentes=2
4. rendue → gardée (réserve vide)          ouvertes=2 utilisées=1 inactives=1 attentes=2
5. rendue → fermée (réserve pleine : 1)    ouvertes=1 utilisées=0 inactives=1 attentes=2
fermées faute de place : 1
6. l'inactive est réutilisée               ouvertes=1 utilisées=0 inactives=1 attentes=2
```

### Les quatre réglages

| Réglage | Défaut | Rôle |
|---|---|---|
| `SetMaxOpenConns(n)` | **illimité** | Plafond de connexions ouvertes (utilisées + inactives). |
| `SetMaxIdleConns(n)` | **2** | Connexions inactives gardées en réserve ; les autres sont fermées dès qu'elles sont rendues. |
| `SetConnMaxLifetime(d)` | illimité | Âge maximal d'une connexion ; au-delà, elle n'est plus réutilisée, et elle est fermée au plus tard avant sa prochaine réutilisation. |
| `SetConnMaxIdleTime(d)` | illimité | Durée maximale d'inactivité avant fermeture. |

Les deux valeurs par défaut sont mauvaises pour un service :

- **Illimité** : sous une pointe de 300 requêtes simultanées, le pool ouvre 300 connexions. PostgreSQL en
  accepte 100 par défaut (`max_connections`, dont 3 réservées aux superutilisateurs) et refuse les
  suivantes avec `FATAL: sorry, too many clients already (SQLSTATE 53300)` — vu à la leçon 4, où
  173 virements sur 300 avaient échoué ainsi.
- **2 inactives** : après chaque pointe, toutes les connexions sauf deux sont fermées, puis rouvertes à la
  pointe suivante. Mesuré, 50 rafales de 20 requêtes `SELECT 1` avec 20 connexions au plus :

  | `MaxIdleConns` | Durée | Connexions fermées puis rouvertes |
  |---|---|---|
  | 2 (défaut) | 1,23 s | ≈ 870 |
  | 20 | 45 ms | 0 |

  Ouvrir une connexion PostgreSQL coûte une poignée de main TCP, éventuellement TLS, et une
  authentification (≈ 4,5 ms mesurés en local, bien plus à travers un réseau). Règle simple :
  **`MaxIdleConns` = `MaxOpenConns`**, et laisser `ConnMaxIdleTime` fermer les connexions vraiment inutiles.

`ConnMaxLifetime` (de l'ordre de 30 minutes à une heure) renouvelle les connexions : cela répartit la
charge après l'ajout d'un réplica, suit un changement d'adresse DNS ou une bascule de base, et libère la
mémoire que chaque processus serveur PostgreSQL accumule.

Ce programme isole chaque réglage. Les durées sont minuscules pour rendre l'effet visible : ce ne sont pas des valeurs à copier.

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"os"
	"sync"
	"time"

	_ "github.com/jackc/pgx/v5/stdlib"
)

func open(ctx context.Context, set func(*sql.DB)) *sql.DB {
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	set(db)
	if err := db.PingContext(ctx); err != nil {
		log.Fatal(err)
	}
	return db
}

// burst lance n requêtes simultanées.
func burst(ctx context.Context, db *sql.DB, n int) {
	var wg sync.WaitGroup
	for range n {
		wg.Go(func() {
			if _, err := db.ExecContext(ctx, `SELECT pg_sleep(0.05)`); err != nil {
				log.Fatal(err)
			}
		})
	}
	wg.Wait()
}

func pid(ctx context.Context, db *sql.DB) (n int) {
	if err := db.QueryRowContext(ctx, `SELECT pg_backend_pid()`).Scan(&n); err != nil {
		log.Fatal(err)
	}
	return n
}

func main() {
	ctx := context.Background()

	db := open(ctx, func(*sql.DB) {})
	burst(ctx, db, 8)
	s := db.Stats()
	fmt.Printf("défauts        : plafond=%d (0 = illimité) gardées=%d fermées=%d\n",
		s.MaxOpenConnections, s.Idle, s.MaxIdleClosed)
	db.Close()

	db = open(ctx, func(db *sql.DB) { db.SetMaxOpenConns(4) })
	burst(ctx, db, 8)
	s = db.Stats()
	fmt.Printf("MaxOpenConns 4 : gardées=%d fermées=%d ont attendu=%d\n", s.Idle, s.MaxIdleClosed, s.WaitCount)
	db.Close()

	db = open(ctx, func(db *sql.DB) { db.SetMaxOpenConns(4); db.SetMaxIdleConns(4) })
	burst(ctx, db, 8)
	s = db.Stats()
	fmt.Printf("MaxIdleConns 4 : gardées=%d fermées=%d\n", s.Idle, s.MaxIdleClosed)
	db.Close()

	// Lifetime : l'âge. La connexion trop vieille est remplacée, même si elle sert souvent.
	db = open(ctx, func(db *sql.DB) { db.SetConnMaxLifetime(100 * time.Millisecond) })
	before := pid(ctx, db)
	same := pid(ctx, db) == before
	time.Sleep(150 * time.Millisecond)
	fmt.Printf("MaxLifetime    : tout de suite, même connexion=%t ; après 150 ms, même connexion=%t\n",
		same, pid(ctx, db) == before)
	db.Close()

	// IdleTime : l'inactivité. Un nettoyeur interne passe au plus une fois par seconde.
	db = open(ctx, func(db *sql.DB) { db.SetConnMaxIdleTime(100 * time.Millisecond) })
	fmt.Print("MaxIdleTime    : ouvertes=", db.Stats().OpenConnections)
	time.Sleep(1500 * time.Millisecond)
	s = db.Stats()
	fmt.Println(" ; après 1,5 s sans requête : ouvertes =", s.OpenConnections, "fermées par le délai =", s.MaxIdleTimeClosed)
	db.Close()
}
```

Sortie :

```
défauts        : plafond=0 (0 = illimité) gardées=2 fermées=6
MaxOpenConns 4 : gardées=2 fermées=2 ont attendu=4
MaxIdleConns 4 : gardées=4 fermées=0
MaxLifetime    : tout de suite, même connexion=true ; après 150 ms, même connexion=false
MaxIdleTime    : ouvertes=1 ; après 1,5 s sans requête : ouvertes = 0 fermées par le délai = 1
```

### Dimensionner

Trois contraintes :

1. **La base** : `instances × MaxOpenConns ≤ max_connections − marge` (connexions d'administration,
   migrations, outils). Dix instances d'un service à 20 connexions = 200 : trop pour une base à 100.
2. **Le besoin** : le nombre moyen de connexions occupées vaut à peu près
   *débit × durée moyenne d'une requête*. 500 requêtes SQL/s de 4 ms occupent en moyenne 2 connexions ;
   on prévoit de la marge pour les pointes et la variance (le niveau 11 donne le nom de cette relation,
   la loi de Little).
3. **Le serveur de base** : au-delà de quelques connexions **actives** par cœur, PostgreSQL passe son
   temps à commuter entre requêtes. Plus de connexions ne fait pas plus de travail ; cela fait plus
   d'attente, **dans** la base au lieu de **dans** le pool.

Un pool plus petit que la demande n'est pas un défaut : c'est de la **backpressure** (N6 L11). Les
requêtes attendent dans le pool, chacune avec son délai (`context`), au lieu de surcharger la base.

Point de départ raisonnable pour un service web : `MaxOpenConns` entre 10 et 25 par instance, ajusté
en lisant les statistiques. Avec pgx natif (`pgxpool`), les réglages s'appellent `MaxConns` (défaut :
le plus grand de 4 et du nombre de processeurs), `MinConns`, `MaxConnLifetime` (1 h) et
`MaxConnIdleTime` (30 min), et se passent dans le DSN (`pool_max_conns=20`) ou par `pgxpool.Config`.

Les trois contraintes, en calcul, avec les nombres du texte. `SHOW` lit les limites réelles du serveur.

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

// busy : nombre moyen de connexions occupées = débit × durée moyenne d'une requête.
func busy(queriesPerSecond, avgMillis float64) float64 { return queriesPerSecond * avgMillis / 1000 }

// maxPerInstance : la part de chaque instance, une fois la marge retirée.
func maxPerInstance(maxConnections, margin, instances int) int {
	return (maxConnections - margin) / instances
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	var maxConns, reserved int
	err = db.QueryRowContext(ctx, `SELECT current_setting('max_connections')::int,
		current_setting('superuser_reserved_connections')::int`).Scan(&maxConns, &reserved)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println("serveur : max_connections =", maxConns, "dont réservées =", reserved)

	fmt.Println("500 requêtes/s de 4 ms   → occupées en moyenne :", busy(500, 4))
	fmt.Println("500 requêtes/s de 100 ms → occupées en moyenne :", busy(500, 100)) // une requête lente change tout

	const margin = 10 // administration, migrations, outils (réservées comprises)
	for _, instances := range []int{2, 4, 10, 20} {
		n := maxPerInstance(maxConns, margin, instances)
		fmt.Printf("%2d instances → MaxOpenConns ≤ %2d (20 chacune ferait %d : %s)\n", instances, n, 20*instances,
			map[bool]string{true: "possible", false: "trop"}[20*instances <= maxConns-margin])
	}
}
```

Sortie :

```
serveur : max_connections = 100 dont réservées = 3
500 requêtes/s de 4 ms   → occupées en moyenne : 2
500 requêtes/s de 100 ms → occupées en moyenne : 50
 2 instances → MaxOpenConns ≤ 45 (20 chacune ferait 40 : possible)
 4 instances → MaxOpenConns ≤ 22 (20 chacune ferait 80 : possible)
10 instances → MaxOpenConns ≤  9 (20 chacune ferait 200 : trop)
20 instances → MaxOpenConns ≤  4 (20 chacune ferait 400 : trop)
```

### Lire `db.Stats()`

| Champ | Lecture |
|---|---|
| `OpenConnections`, `InUse`, `Idle` | l'état instantané |
| `WaitCount`, `WaitDuration` | combien de requêtes ont **attendu** une connexion, et combien de temps au total : la saturation |
| `MaxIdleClosed` | fermées faute de place en réserve : `MaxIdleConns` trop petit |
| `MaxIdleTimeClosed`, `MaxLifetimeClosed` | fermées par les délais : normal |

Les compteurs sont **cumulatifs** : on les exporte comme métriques (niveau 12) et on regarde leur
**variation**. Diagnostic :

- `WaitDuration` qui grimpe, `InUse = MaxOpenConns`, et une base **calme** (`pg_stat_activity` : peu de
  connexions `active`) → les connexions sont **retenues sans travailler** : une fuite ;
- `WaitDuration` qui grimpe, base **saturée** (requêtes lentes, CPU élevé) → le problème est dans la
  base (index manquant, leçon 8), pas dans le pool. L'agrandir aggraverait les choses ;
- `InUse` qui augmente et ne redescend jamais, même la nuit → une fuite.

Les compteurs sont cumulatifs. On prend donc deux relevés, et on compare. Deux situations donnent le même symptôme (`InUse` au plafond, attentes) ; `pg_stat_activity` les distingue.

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"os"
	"sync"
	"time"

	_ "github.com/jackc/pgx/v5/stdlib"
)

// observe relève les compteurs avant et après load, et l'état vu par le serveur pendant.
func observe(ctx context.Context, admin *sql.DB, name string, load func(db *sql.DB)) {
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL")+"&application_name=l5_"+name)
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	db.SetMaxOpenConns(3)
	db.SetMaxIdleConns(3)

	before := db.Stats()
	done := make(chan struct{})
	go func() { defer close(done); load(db) }()
	time.Sleep(200 * time.Millisecond)

	during := db.Stats()
	var active, idle int
	err = admin.QueryRowContext(ctx, `SELECT count(*) FILTER (WHERE state = 'active'),
			count(*) FILTER (WHERE state <> 'active')
		FROM pg_stat_activity WHERE application_name = $1`, "l5_"+name).Scan(&active, &idle)
	if err != nil {
		log.Fatal(err)
	}
	<-done
	after := db.Stats()
	fmt.Printf("%-8s InUse=%d/%d | serveur : %d actives, %d sans travail | nouvelles attentes=%d, attente > 100 ms : %t\n",
		name, during.InUse, during.MaxOpenConnections, active, idle,
		after.WaitCount-before.WaitCount, after.WaitDuration-before.WaitDuration > 100*time.Millisecond)
}

func main() {
	ctx := context.Background()
	admin, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer admin.Close()

	// La base travaille : des requêtes lentes occupent le pool.
	observe(ctx, admin, "saturee", func(db *sql.DB) {
		var wg sync.WaitGroup
		for range 6 {
			wg.Go(func() { db.ExecContext(ctx, `SELECT pg_sleep(0.4)`) })
		}
		wg.Wait()
	})

	// La base ne fait rien : le programme garde des connexions sans s'en servir.
	observe(ctx, admin, "retenue", func(db *sql.DB) {
		var wg sync.WaitGroup
		for range 6 {
			wg.Go(func() {
				conn, err := db.Conn(ctx)
				if err != nil {
					log.Fatal(err)
				}
				defer conn.Close()
				conn.ExecContext(ctx, `SELECT 1`)
				time.Sleep(400 * time.Millisecond) // un calcul, un appel HTTP…
			})
		}
		wg.Wait()
	})
}
```

Sortie :

```
saturee  InUse=3/3 | serveur : 3 actives, 0 sans travail | nouvelles attentes=3, attente > 100 ms : true
retenue  InUse=3/3 | serveur : 0 actives, 3 sans travail | nouvelles attentes=3, attente > 100 ms : true
```

### Ce qui retient une connexion

- un `*sql.Rows` non fermé (lu partiellement, `return` anticipé) ;
- un `*sql.Row` dont on n'a pas appelé `Scan` ;
- une transaction sans `Commit` ni `Rollback` ;
- un `*sql.Conn` non fermé (leçon 1).

**L'annulation du contexte libère la connexion** : `database/sql` surveille le contexte d'une requête et
ferme les `Rows` (ou annule la transaction) quand il se termine. C'est un filet de sécurité important :
dans un handler HTTP, le contexte de la requête se termine quand le handler rend la main (N7 L7), donc un
`Rows` oublié n'est retenu « que » le temps de la requête. Mais dans une **tâche de fond** qui utilise
`context.Background()`, rien ne vient le libérer : la connexion est perdue pour toujours. Ce filet ne
remplace pas `defer rows.Close()` : pendant que la requête HTTP dure, la connexion est retenue, et
sous charge, cela suffit à saturer le pool.

Écrire les quatre fuites est l'exercice E2. Voici l'autre moitié : les quatre formes **correctes**, et le moment exact où chacune rend sa connexion.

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

func check(err error) {
	if err != nil {
		log.Fatal(err)
	}
}

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	check(err)
	defer db.Close()
	inUse := func() int { return db.Stats().InUse }

	rows, err := db.QueryContext(ctx, `SELECT generate_series(1, 3)`)
	check(err)
	during := inUse()
	for rows.Next() {
	}
	check(rows.Err())
	fmt.Println("Rows   : pendant", during, "| lu jusqu'au bout, avant Close", inUse()) // fermé par le dernier Next
	check(rows.Close())

	var n int
	row := db.QueryRowContext(ctx, `SELECT 1`)
	during = inUse()
	check(row.Scan(&n))
	fmt.Println("Row    : pendant", during, "| après Scan", inUse())

	tx, err := db.BeginTx(ctx, nil)
	check(err)
	_, err = tx.ExecContext(ctx, `SELECT 1`)
	check(err)
	during = inUse() // entre deux instructions, la connexion reste retenue
	check(tx.Commit())
	fmt.Println("Tx     : pendant", during, "| après Commit", inUse())

	conn, err := db.Conn(ctx)
	check(err)
	during = inUse()
	check(conn.Close())
	fmt.Println("Conn   : pendant", during, "| après Close", inUse())

	// Le filet : la fin du contexte ferme un Rows oublié. La fermeture est asynchrone.
	req, cancel := context.WithCancel(ctx)
	forgotten, err := db.QueryContext(req, `SELECT generate_series(1, 100000)`)
	check(err)
	forgotten.Next()
	during = inUse()
	cancel()
	time.Sleep(50 * time.Millisecond)
	fmt.Println("oubli  : pendant", during, "| après annulation du contexte", inUse(), "| Err :", forgotten.Err())
}
```

Sortie :

```
Rows   : pendant 1 | lu jusqu'au bout, avant Close 0
Row    : pendant 1 | après Scan 0
Tx     : pendant 1 | après Commit 0
Conn   : pendant 1 | après Close 0
oubli  : pendant 1 | après annulation du contexte 0 | Err : context canceled
```

## Exemple

La même fonction boguée, appelée avec un contexte éternel puis avec un contexte annulable, et la
version correcte.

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

// firstTitleLeaky a un bug : sur le chemin « trouvé », rows n'est jamais fermé.
func firstTitleLeaky(ctx context.Context, db *sql.DB) (string, error) {
	rows, err := db.QueryContext(ctx, `SELECT title FROM l5_books ORDER BY id`)
	if err != nil {
		return "", err
	}
	if rows.Next() {
		var t string
		err := rows.Scan(&t)
		return t, err // ← retour anticipé : rows reste ouvert, et sa connexion avec
	}
	rows.Close()
	return "", rows.Err()
}

func firstTitle(ctx context.Context, db *sql.DB) (string, error) {
	rows, err := db.QueryContext(ctx, `SELECT title FROM l5_books ORDER BY id`)
	if err != nil {
		return "", err
	}
	defer rows.Close() // tous les chemins
	if rows.Next() {
		var t string
		err := rows.Scan(&t)
		return t, err
	}
	return "", rows.Err()
}

func newPool() *sql.DB {
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	db.SetMaxOpenConns(5)                   // plafond : jamais plus de 5 connexions
	db.SetMaxIdleConns(5)                   // garder les 5 ouvertes entre deux pics
	db.SetConnMaxLifetime(30 * time.Minute) // renouveler régulièrement
	db.SetConnMaxIdleTime(5 * time.Minute)  // fermer celles qui ne servent plus
	return db
}

func report(label string, db *sql.DB) {
	s := db.Stats()
	fmt.Printf("%-40s ouvertes=%d utilisées=%d attentes=%d\n", label, s.OpenConnections, s.InUse, s.WaitCount)
}

// waitIdle attend (au plus 1 s) que plus aucune connexion ne soit utilisée.
func waitIdle(db *sql.DB) {
	for deadline := time.Now().Add(time.Second); db.Stats().InUse > 0 && time.Now().Before(deadline); {
		time.Sleep(10 * time.Millisecond)
	}
}

func main() {
	bg := context.Background()
	setup := newPool()
	if _, err := setup.ExecContext(bg, `
		DROP TABLE IF EXISTS l5_books;
		CREATE TABLE l5_books (id int PRIMARY KEY, title text NOT NULL);
		INSERT INTO l5_books VALUES (1, 'L''Étranger'), (2, 'La Peste')`); err != nil {
		log.Fatal(err)
	}
	setup.Close()

	// 1. Une tâche de fond, avec un contexte qui ne se termine jamais.
	leaky := newPool()
	for range 5 {
		firstTitleLeaky(bg, leaky)
	}
	report("fuite : après 5 appels", leaky)
	ctx, cancel := context.WithTimeout(bg, 200*time.Millisecond)
	_, err := firstTitle(ctx, leaky) // même la version correcte ne trouve plus de connexion
	cancel()
	fmt.Println("fuite : 6e appel →", err)
	report("fuite : après le 6e appel", leaky)

	// 2. Même bug, mais avec un contexte annulable (celui d'une requête HTTP, par exemple).
	pool := newPool()
	defer pool.Close()
	reqCtx, endRequest := context.WithCancel(bg)
	for range 5 {
		firstTitleLeaky(reqCtx, pool)
	}
	report("contexte annulable : après 5 appels", pool)
	endRequest() // database/sql ferme les Rows dont le contexte est terminé
	waitIdle(pool)
	report("contexte annulable : après annulation", pool)

	// 3. La version correcte, 20 appels.
	for range 20 {
		firstTitle(bg, pool)
	}
	report("correct : après 20 appels", pool)
}
```

Sortie :

```
fuite : après 5 appels                   ouvertes=5 utilisées=5 attentes=0
fuite : 6e appel → context deadline exceeded
fuite : après le 6e appel                ouvertes=5 utilisées=5 attentes=1
contexte annulable : après 5 appels      ouvertes=5 utilisées=5 attentes=0
contexte annulable : après annulation    ouvertes=5 utilisées=0 attentes=0
correct : après 20 appels                ouvertes=5 utilisées=0 attentes=0
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `firstTitleLeaky` | Le `return` à l'intérieur du `if rows.Next()` saute le `rows.Close()` placé plus bas. |
| `newPool` | Les quatre réglages explicites : plafond, réserve égale au plafond, renouvellement, inactivité. |
| `utilisées=5` après 5 appels | Chaque appel a laissé sa connexion retenue par un `Rows` ouvert. |
| 6ᵉ appel → `context deadline exceeded` | Même la version **correcte** échoue : elle attend une connexion qui ne viendra pas. Le symptôme apparaît **ailleurs** que le bug. |
| `attentes=1` | `WaitCount` : la saturation devient visible dans les statistiques. |
| `endRequest()` puis `utilisées=0` | À l'annulation du contexte, `database/sql` ferme les `Rows` concernés (de façon asynchrone, d'où `waitIdle`). |
| `firstTitle` + `defer rows.Close()` | 20 appels, aucune connexion retenue. |
| `leaky` jamais fermé | Fermer le pool ne répare rien : `db.Close()` rend la main tout de suite (mesuré, même avec un `Rows` ouvert) et empêche les nouvelles requêtes ; les connexions retenues ne sont fermées que lorsqu'on les rend, c'est-à-dire jamais ici. |

## Erreurs fréquentes

1. **Garder les valeurs par défaut** : pool illimité (base saturée en pointe) et 2 connexions en réserve
   (réouvertures permanentes).
2. **`MaxIdleConns` > `MaxOpenConns`** : sans effet (`database/sql` le ramène au plafond), mais signe d'un
   réglage non compris.
3. **Agrandir le pool pour corriger une fuite** : la fuite épuise le nouveau pool, un peu plus tard.
4. **Agrandir le pool quand la base est saturée** : plus de concurrence dans une base déjà débordée.
5. **Oublier le nombre d'instances** dans le calcul.
6. **Des requêtes sans délai** : en cas de saturation, elles attendent une connexion indéfiniment, et les
   goroutines s'accumulent.
7. **`context.Background()` dans le code de requête** : le filet de l'annulation disparaît.
8. **Ne pas exporter `db.Stats()`** : la saturation n'est visible qu'au moment de la panne.

Les erreurs 6 et 3 ensemble : pool épuisé par une fuite. Sans délai, l'appelant attendrait pour toujours ; agrandir le pool ne fait que retarder l'échec.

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

// job oublie une connexion une fois sur dix, par exemple sur un chemin d'erreur rare.
func job(db *sql.DB, i int) error {
	ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond) // 6. toujours un délai
	defer cancel()
	conn, err := db.Conn(ctx)
	if err != nil {
		return err
	}
	if i%10 == 9 {
		return nil // conn.Close() oublié ; un « defer conn.Close() » couvrirait ce chemin
	}
	defer conn.Close()
	return conn.PingContext(ctx)
}

func main() {
	for _, size := range []int{3, 6, 12} {
		db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
		if err != nil {
			log.Fatal(err)
		}
		db.SetMaxOpenConns(size)
		for i := 0; ; i++ {
			if err := job(db, i); err != nil {
				fmt.Printf("pool de %2d : bloqué au bout de %3d tâches (%v)\n", size, i, err)
				break
			}
		}
		db.Close()
	}
}
```

Sortie :

```
pool de  3 : bloqué au bout de  30 tâches (context deadline exceeded)
pool de  6 : bloqué au bout de  60 tâches (context deadline exceeded)
pool de 12 : bloqué au bout de 120 tâches (context deadline exceeded)
```

## Bonnes pratiques Go

- Régler les quatre valeurs explicitement, depuis la configuration (niveau 12).
- `MaxIdleConns = MaxOpenConns` ; `ConnMaxLifetime` ≈ 30 min – 1 h ; `ConnMaxIdleTime` ≈ quelques minutes.
- `instances × MaxOpenConns` nettement sous `max_connections`.
- Chaque requête porte le contexte de son appelant, avec un délai.
- Exporter `db.Stats()` en métriques ; alerter sur `WaitDuration`.
- Dans les tests, vérifier `db.Stats().InUse == 0` à la fin (exercice intermédiaire).

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"errors"
	"expvar"
	"fmt"
	"log"
	"os"
	"time"

	_ "github.com/jackc/pgx/v5/stdlib"
)

// PoolConfig vient de la configuration du service, pas de constantes dispersées.
type PoolConfig struct {
	Instances       int // nombre d'instances déployées
	MaxOpen         int
	ConnMaxLifetime time.Duration
	ConnMaxIdleTime time.Duration
}

// openPool applique les quatre réglages, et refuse une configuration qui dépasse le serveur.
func openPool(ctx context.Context, dsn string, c PoolConfig) (*sql.DB, error) {
	db, err := sql.Open("pgx", dsn)
	if err != nil {
		return nil, err
	}
	db.SetMaxOpenConns(c.MaxOpen)
	db.SetMaxIdleConns(c.MaxOpen) // réserve = plafond
	db.SetConnMaxLifetime(c.ConnMaxLifetime)
	db.SetConnMaxIdleTime(c.ConnMaxIdleTime)

	ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
	defer cancel()
	var limit int
	err = db.QueryRowContext(ctx, `SELECT current_setting('max_connections')::int`).Scan(&limit)
	if err == nil && c.Instances*c.MaxOpen > limit*8/10 {
		err = fmt.Errorf("%d instances × %d connexions : plus de 80 %% de max_connections (%d)", c.Instances, c.MaxOpen, limit)
	}
	if err != nil {
		return nil, errors.Join(err, db.Close())
	}
	return db, nil
}

func main() {
	ctx := context.Background()
	dsn := os.Getenv("DATABASE_URL")
	cfg := PoolConfig{Instances: 10, MaxOpen: 20, ConnMaxLifetime: 30 * time.Minute, ConnMaxIdleTime: 5 * time.Minute}
	_, err := openPool(ctx, dsn, cfg)
	fmt.Println("refusée :", err)

	cfg.MaxOpen = 8
	db, err := openPool(ctx, dsn, cfg)
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	// Exporter les statistiques : expvar les relit à chaque consultation (/debug/vars en HTTP).
	expvar.Publish("db", expvar.Func(func() any {
		s := db.Stats()
		return map[string]any{"open": s.OpenConnections, "in_use": s.InUse, "wait_count": s.WaitCount,
			"wait_ms": s.WaitDuration.Milliseconds()}
	}))
	fmt.Println("métriques :", expvar.Get("db"))
	fmt.Println("aucune connexion retenue :", db.Stats().InUse == 0)
}
```

Sortie :

```
refusée : 10 instances × 20 connexions : plus de 80 % de max_connections (100)
métriques : {"in_use":0,"open":1,"wait_count":0,"wait_ms":0}
aucune connexion retenue : true
```

## Ce que je dois retenir

- `*sql.DB` réutilise, ouvre, ou **fait attendre** ; les défauts (illimité, 2 en réserve) ne conviennent
  pas à un service.
- Dimensionner avec la base, les instances et *débit × durée* ; un pool borné est de la backpressure.
- `WaitCount`/`WaitDuration` = saturation ; `InUse` qui ne redescend pas = fuite.
- `Rows` non fermé, `Row` non scanné, transaction non terminée, `Conn` non fermé retiennent une connexion.
- L'annulation du contexte libère la connexion ; `context.Background()` supprime ce filet.

---

➡️ [Exercices](exercices.md)
