# Leçon 3 — Requêtes préparées

> L'injection SQL a plus de vingt-cinq ans et figure toujours parmi les failles les plus exploitées du
> Web. Elle ne demande aucune compétence : une apostrophe dans un champ de formulaire. Elle ne vient
> jamais du pilote ni de la base, mais toujours d'un **texte SQL construit avec des valeurs**. Cette
> leçon la montre en vrai, explique pourquoi les paramètres l'empêchent **par construction**, puis
> traite les cas où les paramètres ne suffisent pas : noms de colonnes, tri, listes, motifs `LIKE`.

## Objectifs

1. Voir une injection SQL réussir, et comprendre pourquoi.
2. Comprendre ce qu'un paramètre change dans le protocole : le SQL et les valeurs voyagent séparément.
3. Savoir ce qui **ne peut pas** être un paramètre, et le traiter par liste blanche.
4. Construire une requête dynamique (filtres optionnels) sans jamais concaténer une valeur.
5. Savoir quand préparer explicitement une requête (`PrepareContext`), et quand c'est inutile.

## Explication

### L'injection, en vrai

Une fonction de recherche « naïve » :

```go
q := "SELECT name FROM l3_users WHERE name = '" + input + "'"
rows, err := db.QueryContext(ctx, q)
```

Ce que l'attaquant saisit, et ce qui se passe (mesuré, PostgreSQL 17, pgx 5) :

| Saisie | SQL obtenu (extrait) | Effet |
|---|---|---|
| `x' OR '1'='1` | `WHERE name = 'x' OR '1'='1'` | **toutes** les lignes rendues : le filtre est contourné |
| `x' UNION SELECT secret FROM l3_users --` | `… UNION SELECT secret …` | les **secrets** de la table rendus comme des noms : exfiltration |
| `x'; DELETE FROM l3_users; --` (via `QueryContext`) | deux instructions | refusé : `cannot insert multiple commands into a prepared statement` |
| la même chose via `ExecContext` | deux instructions | **exécuté** : la table est vidée |

Le troisième cas n'est pas une protection : il s'agit d'un détail d'implémentation de pgx (une requête
`Query` est préparée, ce qui interdit plusieurs instructions ; un `Exec` sans paramètre passe par le
protocole simple, qui les accepte). Les deux premières attaques fonctionnent dans tous les cas. Un
`UPDATE` ou un `DELETE` construit par concaténation peut, lui, tout effacer.

Échapper soi-même les apostrophes (`strings.ReplaceAll(input, "'", "''")`) n'est pas une solution :
c'est réimplémenter l'analyseur SQL du serveur, avec ses jeux de caractères, ses chaînes `E'...'` et
ses cas limites. Les tentatives de ce genre ont une longue histoire de contournements.

L'exercice E1 rejoue ces attaques contre la base. Ici, on regarde seulement le **texte** que la concaténation produit : c'est lui que le serveur analyse, et rien n'y distingue plus la saisie du code.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

func naive(input string) string {
	return "SELECT name FROM users WHERE name = '" + input + "'"
}

// tokens est un découpage très simplifié : il sépare ce qui est entre apostrophes du reste.
func tokens(q string) (code, text []string) {
	for i, part := range strings.Split(q, "'") {
		if part = strings.TrimSpace(part); part == "" {
			continue
		}
		if i%2 == 0 {
			code = append(code, part)
		} else {
			text = append(text, part)
		}
	}
	return code, text
}

func main() {
	for _, input := range []string{
		"alice",
		"O'Brien", // aucune malveillance : la requête est simplement cassée
		"x' OR '1'='1",
		"x' UNION SELECT secret FROM users --",
	} {
		q := naive(input)
		code, text := tokens(q)
		fmt.Println("saisie :", input)
		fmt.Println("  SQL       :", q)
		fmt.Printf("  lu comme code  : %q\n  lu comme texte : %q\n", code, text)
	}

	// Avec un paramètre, le texte SQL est une constante : la saisie n'y figure jamais.
	const q = `SELECT name FROM users WHERE name = $1`
	fmt.Println("paramètre :", q, "+ valeur séparée")
}
```

Sortie :

```
saisie : alice
  SQL       : SELECT name FROM users WHERE name = 'alice'
  lu comme code  : ["SELECT name FROM users WHERE name ="]
  lu comme texte : ["alice"]
saisie : O'Brien
  SQL       : SELECT name FROM users WHERE name = 'O'Brien'
  lu comme code  : ["SELECT name FROM users WHERE name =" "Brien"]
  lu comme texte : ["O"]
saisie : x' OR '1'='1
  SQL       : SELECT name FROM users WHERE name = 'x' OR '1'='1'
  lu comme code  : ["SELECT name FROM users WHERE name =" "OR" "="]
  lu comme texte : ["x" "1" "1"]
saisie : x' UNION SELECT secret FROM users --
  SQL       : SELECT name FROM users WHERE name = 'x' UNION SELECT secret FROM users --'
  lu comme code  : ["SELECT name FROM users WHERE name =" "UNION SELECT secret FROM users --"]
  lu comme texte : ["x"]
paramètre : SELECT name FROM users WHERE name = $1 + valeur séparée
```

### Pourquoi un paramètre protège par construction

```go
rows, err := db.QueryContext(ctx, `SELECT name FROM l3_users WHERE name = $1`, input)
```

Avec un paramètre, le protocole PostgreSQL envoie **deux messages distincts** :

1. *Parse* : le texte SQL avec ses marqueurs `$1`, analysé et compilé en plan **avant** toute valeur ;
2. *Bind* : les valeurs, sous forme de données typées.

La valeur arrive quand l'analyse est **terminée** : elle ne peut plus changer la structure de la requête.
`x' OR '1'='1` est cherché littéralement comme un nom (mesuré : 0 ligne). Ce n'est pas un
échappement mieux fait : il n'y a **rien à échapper**, parce que la valeur ne passe jamais par
l'analyseur.

Règle, sans exception : **toute valeur venant de l'extérieur du code est un paramètre.** Y compris les
valeurs « sûres » (un identifiant numérique déjà validé), pour que la règle reste vérifiable d'un coup
d'œil en revue de code.

On peut observer les deux étapes. `PREPARE` et `EXECUTE` sont les équivalents, en SQL, des messages *Parse* et *Bind*.

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"os"

	"github.com/jackc/pgx/v5"
	"github.com/jackc/pgx/v5/stdlib"
)

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l3_people;
		CREATE TABLE l3_people (name text, age int);
		INSERT INTO l3_people VALUES ('alice', 30), ('bob', 41), ('O''Brien', 52)`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l3_people`)

	conn, err := db.Conn(ctx)
	if err != nil {
		log.Fatal(err)
	}
	defer conn.Close()

	// Raw donne accès à la connexion pgx sous-jacente.
	const q = `SELECT count(*) FROM l3_people WHERE name = $1 AND age > $2`
	err = conn.Raw(func(c any) error {
		pc := c.(*stdlib.Conn).Conn()
		// 1. Parse : le serveur analyse le texte et connaît déjà le type de chaque paramètre,
		// alors qu'aucune valeur n'a été envoyée.
		sd, err := pc.Prepare(ctx, "l3_demo", q)
		if err != nil {
			return err
		}
		for i, oid := range sd.ParamOIDs {
			t, _ := pc.TypeMap().TypeForOID(oid)
			fmt.Printf("$%d est de type %s\n", i+1, t.Name)
		}
		// 2. Bind + Execute : les valeurs, dans une requête dont la structure est figée.
		for _, name := range []string{"alice", "O'Brien", "x' OR '1'='1"} {
			var n int
			if err := pc.QueryRow(ctx, "l3_demo", name, 18).Scan(&n); err != nil {
				return err
			}
			fmt.Printf("%-14q → %d\n", name, n)
		}
		// Une valeur qui n'est pas du bon type est refusée, elle n'est jamais interprétée.
		var n int
		err = pc.QueryRow(ctx, "l3_demo", "alice", "18 OR true").Scan(&n)
		fmt.Println("âge invalide refusé :", err != nil && err != pgx.ErrNoRows)
		return pc.Deallocate(ctx, "l3_demo")
	})
	if err != nil {
		log.Fatal(err)
	}
}
```

Sortie :

```
$1 est de type text
$2 est de type int4
"alice"        → 1
"O'Brien"      → 1
"x' OR '1'='1" → 0
âge invalide refusé : true
```

### Ce qui ne peut pas être un paramètre

Un paramètre remplace une **valeur**, jamais un morceau de syntaxe. Ne peuvent pas être paramétrés :

- les **identifiants** : nom de table, de colonne (`ORDER BY $1` trie par une constante, pas par la
  colonne nommée) ;
- les **mots-clés** : `ASC`/`DESC`, opérateurs ;
- la **structure** : le nombre de conditions d'un `WHERE`.

Pour ceux-là, la seule méthode sûre est la **liste blanche** : l'entrée de l'utilisateur sert de **clé**
dans une table écrite par le programmeur, et c'est la **valeur** de cette table qui entre dans le SQL.
Une clé inconnue est une erreur. Le texte de l'utilisateur ne touche jamais le SQL.

Pour un identifiant réellement dynamique (un outil d'administration qui manipule des tables dont le nom
est une donnée), pgx fournit `pgx.Identifier{"public", name}.Sanitize()`, qui met le nom entre guillemets
doubles et double les guillemets internes (`"bo""oks; DROP"`). C'est l'exception, pas la règle.

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"os"

	"github.com/jackc/pgx/v5"
	_ "github.com/jackc/pgx/v5/stdlib"
)

// Listes blanches : la clé vient du client, la valeur est écrite par nous.
var (
	groupBy = map[string]string{"pays": "country", "ville": "city"}
	order   = map[string]string{"": "ASC", "asc": "ASC", "desc": "DESC"}
)

func countBy(ctx context.Context, db *sql.DB, key, dir string) ([]string, error) {
	col, ok := groupBy[key]
	if !ok {
		return nil, fmt.Errorf("regroupement %q non autorisé", key)
	}
	d, ok := order[dir]
	if !ok {
		return nil, fmt.Errorf("sens %q non autorisé", dir)
	}
	rows, err := db.QueryContext(ctx, `SELECT `+col+`, count(*) FROM l3_shops GROUP BY `+col+` ORDER BY `+col+` `+d)
	if err != nil {
		return nil, err
	}
	defer rows.Close()
	var out []string
	for rows.Next() {
		var name string
		var n int
		if err := rows.Scan(&name, &n); err != nil {
			return nil, err
		}
		out = append(out, fmt.Sprintf("%s=%d", name, n))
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
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l3_shops;
		CREATE TABLE l3_shops (city text, country text);
		INSERT INTO l3_shops VALUES ('Lyon', 'FR'), ('Paris', 'FR'), ('Paris', 'FR'), ('Gand', 'BE')`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l3_shops`)

	// Un nom de table n'est pas une valeur : le serveur refuse à l'analyse.
	_, err = db.ExecContext(ctx, `DELETE FROM $1`, "l3_shops")
	fmt.Println("table en paramètre :", err)

	fmt.Println(countBy(ctx, db, "pays", ""))
	fmt.Println(countBy(ctx, db, "ville", "desc"))
	fmt.Println(countBy(ctx, db, "country; DROP TABLE l3_shops", ""))

	// L'exception : un identifiant réellement dynamique, cité par pgx.
	for _, name := range []string{"l3_shops", `bo"oks; DROP TABLE x`} {
		fmt.Println(pgx.Identifier{"public", name}.Sanitize())
	}
	var n int
	table := pgx.Identifier{"public", "l3_shops"}.Sanitize()
	err = db.QueryRowContext(ctx, `SELECT count(*) FROM `+table).Scan(&n)
	fmt.Println("lignes :", n, err)
}
```

Sortie :

```
table en paramètre : ERROR: syntax error at or near "$1" (SQLSTATE 42601)
[BE=1 FR=3] <nil>
[Paris=2 Lyon=1 Gand=1] <nil>
[] regroupement "country; DROP TABLE l3_shops" non autorisé
"public"."l3_shops"
"public"."bo""oks; DROP TABLE x"
lignes : 4 <nil>
```

### Listes et motifs

- **Une liste de valeurs** (`IN`) : en PostgreSQL, un **seul** paramètre de type tableau,
  `WHERE author = ANY($1)` avec un `[]string`. Pas de `IN ($1, $2, …)` construit à la main, et pas de
  `strings.Join` de valeurs.
- **`LIKE` / `ILIKE`** : la valeur est bien un paramètre, mais `%` et `_` y restent des **jokers**. Une
  recherche de « 100% » sans précaution trouve aussi « 1000 recettes ». Il faut échapper `\`, `%` et `_`
  dans la valeur (la barre oblique inverse est le caractère d'échappement par défaut de `LIKE` en
  PostgreSQL). Ce n'est pas une faille d'injection (la requête ne change pas de structure), mais un bug
  fonctionnel, et une requête `LIKE '%_%_%_%…'` peut coûter cher au serveur.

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

// Un seul passage sur la chaîne : la barre oblique ajoutée n'est pas échappée une seconde fois.
var likeEscaper = strings.NewReplacer(`\`, `\\`, `%`, `\%`, `_`, `\_`)

func main() {
	ctx := context.Background()
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	if _, err := db.ExecContext(ctx, `DROP TABLE IF EXISTS l3_files;
		CREATE TABLE l3_files (name text);
		INSERT INTO l3_files VALUES ('go_mod.txt'), ('gomod.txt'), ('go-mod.txt'), ('c:\tmp')`); err != nil {
		log.Fatal(err)
	}
	defer db.ExecContext(ctx, `DROP TABLE l3_files`)

	// find rend les noms en une chaîne ; cond est écrite par nous, arg vient de l'extérieur.
	find := func(cond string, arg any) string {
		var s string
		err := db.QueryRowContext(ctx,
			`SELECT coalesce(string_agg(name, ' ' ORDER BY name COLLATE "C"), '(rien)') FROM l3_files WHERE `+cond, arg).Scan(&s)
		if err != nil {
			return err.Error()
		}
		return s
	}

	// Une liste : UN paramètre de type tableau, quelle que soit sa longueur.
	fmt.Println("deux noms   :", find(`name = ANY($1)`, []string{"gomod.txt", "absent"}))
	fmt.Println("liste vide  :", find(`name = ANY($1)`, []string{})) // IN () serait une erreur de syntaxe
	fmt.Println("exclusion   :", find(`name <> ALL($1)`, []string{"gomod.txt", "go_mod.txt"}))

	// Un motif : « _ » est un joker tant qu'il n'est pas échappé.
	const input = "go_mod"
	fmt.Println("sans échapper :", find(`name LIKE $1`, input+"%"))
	fmt.Println("échappé       :", find(`name LIKE $1`, likeEscaper.Replace(input)+"%"))
	fmt.Println("barre oblique :", find(`name LIKE $1`, "%"+likeEscaper.Replace(`:\t`)+"%"))

	// Pour un simple « contient » ou « commence par », des fonctions sans joker existent.
	fmt.Println("starts_with   :", find(`starts_with(name, $1)`, input))
	fmt.Println("strpos        :", find(`strpos(name, $1) > 0`, input))
}
```

Sortie :

```
deux noms   : gomod.txt
liste vide  : (rien)
exclusion   : c:\tmp go-mod.txt
sans échapper : go-mod.txt go_mod.txt
échappé       : go_mod.txt
barre oblique : c:\tmp
starts_with   : go_mod.txt
strpos        : go_mod.txt
```

### Préparer explicitement : `PrepareContext`

```go
stmt, err := db.PrepareContext(ctx, `SELECT name FROM l3_users WHERE name = $1`)
defer stmt.Close()
err = stmt.QueryRowContext(ctx, "alice").Scan(&name)
```

Un `*sql.Stmt` est analysé une fois et exécuté plusieurs fois. Il est sûr en concurrence, et
`database/sql` le prépare de nouveau, de façon transparente, sur chaque connexion du pool où il est
utilisé.

Mais **pgx garde déjà un cache** d'instructions préparées par connexion : une requête paramétrée
exécutée deux fois sur la même connexion n'est analysée qu'une fois. Mesuré (`b.Loop`, une connexion,
requête par clé ; chiffres bruités par le réseau local) :

| Façon d'exécuter | Temps par requête |
|---|---|
| `db.QueryRowContext` (cache de pgx, défaut) | ≈ 0,11 – 0,20 ms |
| `stmt.QueryRowContext` (préparée une fois) | ≈ 0,10 – 0,18 ms |
| `PrepareContext` + exécution + `Close` **à chaque appel** | ≈ 0,33 – 0,60 ms |

Avec pgx, la préparation explicite n'apporte presque rien ; la préparer **à chaque appel** coûte deux
allers-retours de plus (la préparation, puis la fermeture). Règle : ne pas préparer « pour la performance » sans mesure ; utiliser
`PrepareContext` pour une requête exécutée en boucle serrée (un import de masse, par exemple), à
l'intérieur d'une transaction (`tx.StmtContext`, leçon 4), ou avec un pilote qui n'a pas de cache.

Une contrainte d'infrastructure : derrière un *pooler* comme PgBouncer en mode « transaction », deux
requêtes successives peuvent arriver sur deux connexions serveur différentes, et les instructions
préparées côté serveur posent problème. pgx propose alors d'autres modes, à choisir dans le DSN :

- `default_query_exec_mode=exec` : les valeurs restent de vrais paramètres, envoyés à part, sans
  instruction préparée nommée. C'est le mode que la documentation de pgx recommande dès qu'il suffit ;
- `default_query_exec_mode=simple_protocol` : ce mode **n'envoie pas** de paramètres. C'est pgx qui
  insère les valeurs dans le texte SQL, après les avoir citées et échappées. La protection dépend alors
  de cet échappement, et non plus du protocole : pgx y a corrigé des failles d'injection dans ses versions
  5.14.0 et 5.14.1. À réserver aux intermédiaires qui n'acceptent rien d'autre, avec un pgx à jour.

`pg_prepared_statements` liste les instructions préparées de la **session** qui l'interroge. On y voit le cache de pgx, le `Stmt` explicite, et l'effet du mode `exec`.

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

func open(options string) *sql.DB {
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL")+options)
	if err != nil {
		log.Fatal(err)
	}
	db.SetMaxOpenConns(1) // une seule session, pour pouvoir l'observer
	return db
}

// prepared compte les instructions préparées qui concernent notre requête.
func prepared(ctx context.Context, db *sql.DB) (n int) {
	err := db.QueryRowContext(ctx,
		`SELECT count(*) FROM pg_prepared_statements WHERE statement LIKE 'SELECT $1::int + %'`).Scan(&n)
	if err != nil {
		log.Fatal(err)
	}
	return n
}

func main() {
	ctx := context.Background()
	var v int

	db := open("")
	defer db.Close()
	for i := range 3 {
		if err := db.QueryRowContext(ctx, `SELECT $1::int + 1`, i).Scan(&v); err != nil {
			log.Fatal(err)
		}
	}
	fmt.Println("3 appels, sans rien préparer   :", prepared(ctx, db), "instruction en cache")

	stmt, err := db.PrepareContext(ctx, `SELECT $1::int + 2`)
	if err != nil {
		log.Fatal(err)
	}
	for i := range 3 {
		if err := stmt.QueryRowContext(ctx, i).Scan(&v); err != nil {
			log.Fatal(err)
		}
	}
	fmt.Println("avec un Stmt explicite en plus :", prepared(ctx, db))
	if err := stmt.Close(); err != nil {
		log.Fatal(err)
	}
	fmt.Println("après stmt.Close               :", prepared(ctx, db))

	// Préparer vérifie aussi le SQL, avant toute exécution.
	_, err = db.PrepareContext(ctx, `SELEC 1`)
	fmt.Println(err)

	// Mode « exec » : de vrais paramètres, mais aucune instruction préparée nommée.
	ex := open("&default_query_exec_mode=exec")
	defer ex.Close()
	if err := ex.QueryRowContext(ctx, `SELECT $1::int + 1`, 41).Scan(&v); err != nil {
		log.Fatal(err)
	}
	fmt.Println("mode exec : résultat", v, "| instructions préparées :", prepared(ctx, ex))
}
```

Sortie :

```
3 appels, sans rien préparer   : 1 instruction en cache
avec un Stmt explicite en plus : 2
après stmt.Close               : 1
ERROR: syntax error at or near "SELEC" (SQLSTATE 42601)
mode exec : résultat 42 | instructions préparées : 0
```

## Exemple

Une recherche avec filtres optionnels, tri choisi par le client et limite : la forme la plus courante de
requête dynamique dans une API (N7 L4).

```go
package main

import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"os"
	"strconv"
	"strings"

	_ "github.com/jackc/pgx/v5/stdlib"
)

// Filter vient de la requête HTTP : TOUT y est hostile.
type Filter struct {
	TitleContains string
	Authors       []string
	SortBy        string // "title" ou "year"
	Desc          bool
	Limit         int
}

// sortColumns : la liste blanche. Une clé inconnue est refusée, jamais insérée dans le SQL.
var sortColumns = map[string]string{
	"title": "title",
	"year":  "year",
}

// escapeLike neutralise les jokers de LIKE : "100%" doit chercher le texte « 100% ».
func escapeLike(s string) string {
	return strings.NewReplacer(`\`, `\\`, `%`, `\%`, `_`, `\_`).Replace(s)
}

// buildSearch construit le SQL avec des paramètres numérotés : les valeurs ne touchent jamais le texte.
func buildSearch(f Filter) (string, []any, error) {
	var (
		where []string
		args  []any
	)
	arg := func(v any) string { // ajoute une valeur, rend son marqueur $n
		args = append(args, v)
		return "$" + strconv.Itoa(len(args))
	}
	if f.TitleContains != "" {
		where = append(where, "title ILIKE "+arg("%"+escapeLike(f.TitleContains)+"%"))
	}
	if len(f.Authors) > 0 {
		where = append(where, "author = ANY("+arg(f.Authors)+")") // une liste = UN paramètre
	}
	col, ok := sortColumns[f.SortBy]
	if !ok {
		return "", nil, fmt.Errorf("tri %q non autorisé", f.SortBy)
	}
	dir := "ASC"
	if f.Desc {
		dir = "DESC"
	}
	if f.Limit < 1 || f.Limit > 100 {
		f.Limit = 20
	}
	q := "SELECT title, author FROM l3_books"
	if len(where) > 0 {
		q += " WHERE " + strings.Join(where, " AND ")
	}
	q += " ORDER BY " + col + " " + dir + ", id LIMIT " + arg(f.Limit)
	return q, args, nil
}

func search(ctx context.Context, db *sql.DB, f Filter) ([]string, error) {
	q, args, err := buildSearch(f)
	if err != nil {
		return nil, err
	}
	fmt.Printf("  SQL  : %s\n  args : %v\n", q, args)
	rows, err := db.QueryContext(ctx, q, args...)
	if err != nil {
		return nil, err
	}
	defer rows.Close()
	var out []string
	for rows.Next() {
		var title, author string
		if err := rows.Scan(&title, &author); err != nil {
			return nil, err
		}
		out = append(out, title+" ("+author+")")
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
	if _, err := db.ExecContext(ctx, `
		DROP TABLE IF EXISTS l3_books;
		CREATE TABLE l3_books (id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
			title text NOT NULL, author text NOT NULL, year int NOT NULL);
		INSERT INTO l3_books (title, author, year) VALUES
			('L''Étranger', 'Camus', 1942), ('La Peste', 'Camus', 1947),
			('Le Petit Prince', 'Saint-Exupéry', 1943), ('Vol de nuit', 'Saint-Exupéry', 1931),
			('100% Go', 'Anonyme', 2026), ('1000 recettes', 'Anonyme', 2001)`); err != nil {
		log.Fatal(err)
	}

	for _, f := range []Filter{
		{Authors: []string{"Camus", "Saint-Exupéry"}, SortBy: "year", Desc: true, Limit: 3},
		{TitleContains: "100%", SortBy: "title"},
		{TitleContains: "x' OR '1'='1", SortBy: "title"},
		{SortBy: "year; DROP TABLE l3_books"},
	} {
		fmt.Printf("filtre %+v\n", f)
		res, err := search(ctx, db, f)
		if err != nil {
			fmt.Println("  refusé :", err)
			continue
		}
		fmt.Printf("  → %d résultat(s) %q\n", len(res), res)
	}
}
```

Sortie :

```
filtre {TitleContains: Authors:[Camus Saint-Exupéry] SortBy:year Desc:true Limit:3}
  SQL  : SELECT title, author FROM l3_books WHERE author = ANY($1) ORDER BY year DESC, id LIMIT $2
  args : [[Camus Saint-Exupéry] 3]
  → 3 résultat(s) ["La Peste (Camus)" "Le Petit Prince (Saint-Exupéry)" "L'Étranger (Camus)"]
filtre {TitleContains:100% Authors:[] SortBy:title Desc:false Limit:0}
  SQL  : SELECT title, author FROM l3_books WHERE title ILIKE $1 ORDER BY title ASC, id LIMIT $2
  args : [%100\%% 20]
  → 1 résultat(s) ["100% Go (Anonyme)"]
filtre {TitleContains:x' OR '1'='1 Authors:[] SortBy:title Desc:false Limit:0}
  SQL  : SELECT title, author FROM l3_books WHERE title ILIKE $1 ORDER BY title ASC, id LIMIT $2
  args : [%x' OR '1'='1% 20]
  → 0 résultat(s) []
filtre {TitleContains: Authors:[] SortBy:year; DROP TABLE l3_books Desc:false Limit:0}
  refusé : tri "year; DROP TABLE l3_books" non autorisé
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `arg(v)` | Ajoute la valeur à `args` et rend **son** marqueur `$n` : la numérotation ne peut pas se décaler. |
| `where` construit avec des marqueurs seulement | Le texte SQL ne contient **que** des chaînes écrites par le programmeur. |
| `sortColumns[f.SortBy]` | Liste blanche : `"year; DROP TABLE l3_books"` n'est pas une clé, donc refusé. |
| `ASC`/`DESC` choisis par un booléen | Le client ne fournit jamais le mot-clé lui-même. |
| `ORDER BY …, id` | Un tri **total** : sans départage, deux livres de même année sortent dans un ordre arbitraire (pagination instable). |
| `author = ANY($1)` avec un `[]string` | Une liste de taille quelconque, **un seul** paramètre. |
| `escapeLike` | « 100% » ne trouve que « 100% Go », pas « 1000 recettes ». |
| `LIMIT $n` borné | Une valeur, donc un paramètre ; bornée pour qu'aucun client ne demande un million de lignes. |
| L'injection dans `TitleContains` | Cherchée littéralement : 0 résultat. |

## Erreurs fréquentes

1. **Concaténer une valeur** dans le SQL, « parce qu'elle est déjà validée ».
2. **`fmt.Sprintf("… WHERE id = %d", id)`** : même faute, avec une apparence de sécurité.
3. **Échapper les apostrophes à la main.**
4. **`ORDER BY $1`** en croyant trier par la colonne nommée.
5. **Insérer le nom de colonne fourni par le client** après un simple `strings.Contains` ou une regexp.
6. **`IN (` + `strings.Join(ids, ",")` + `)`**.
7. **Oublier d'échapper `%` et `_`** dans un motif `LIKE`.
8. **`PrepareContext` à chaque appel** : deux allers-retours de plus, sans aucun gain.
9. **Un `*sql.Stmt` jamais fermé** : il reste préparé sur chaque connexion qui l'a utilisé.
10. **Journaliser la requête avec ses valeurs** : mots de passe et données personnelles dans les
    journaux.

Deux erreurs qui ne laissent aucune trace dans la réponse : « échapper » avec une expression régulière (5), et journaliser les valeurs (10).

#### Programme complet

```go
package main

import (
	"fmt"
	"log/slog"
	"os"
	"regexp"
	"strings"
)

func main() {
	// 5. Ne garder que les « bons » caractères ne dit pas que la colonne est PERMISE.
	clean := regexp.MustCompile(`[^a-z_]`)
	allowed := map[string]string{"nom": "name", "date": "created_at"}
	for _, input := range []string{"nom", "password_hash", "date; DROP TABLE users"} {
		col, ok := allowed[input]
		fmt.Printf("%-24q regexp → %-20q liste blanche → %q %t\n", input, clean.ReplaceAllString(input, ""), col, ok)
	}

	// 6. Une liste jointe à la main : un seul élément hostile suffit.
	ids := []string{"1", "2) OR (1=1"}
	fmt.Println("DELETE FROM t WHERE id IN (" + strings.Join(ids, ",") + ")")

	// 10. Journaliser la requête et le NOMBRE d'arguments, pas leur contenu.
	logger := slog.New(slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{
		ReplaceAttr: func(_ []string, a slog.Attr) slog.Attr {
			if a.Key == slog.TimeKey {
				return slog.Attr{} // retiré pour que la sortie soit stable
			}
			return a
		},
	}))
	args := []any{"alice@example.com", "mot-de-passe"}
	logger.Info("requête", "sql", "SELECT id FROM users WHERE email = $1 AND password = $2", "nargs", len(args))
}
```

Sortie :

```
"nom"                    regexp → "nom"                liste blanche → "name" true
"password_hash"          regexp → "password_hash"      liste blanche → "" false
"date; DROP TABLE users" regexp → "dateusers"          liste blanche → "" false
DELETE FROM t WHERE id IN (1,2) OR (1=1)
level=INFO msg=requête sql="SELECT id FROM users WHERE email = $1 AND password = $2" nargs=2
```

## Bonnes pratiques Go

- Toute valeur = paramètre `$n`, sans exception ni « cas sûr ».
- Identifiants, mots-clés, directions : liste blanche (`map` de clé client → fragment SQL écrit en dur).
- Requêtes dynamiques : un petit constructeur qui numérote les paramètres lui-même.
- Listes : `= ANY($n)` avec une slice. Motifs : échapper `\`, `%`, `_`.
- Pas de `PrepareContext` sans mesure avec pgx ; `Close` systématique quand on en fait un.
- Un test de sécurité par point d'entrée dynamique : une valeur hostile, et la vérification qu'elle est
  traitée comme une donnée.

Le test demandé par la dernière règle : des valeurs hostiles, et la vérification qu'elles restent des données.

#### Programme complet

```go
// Fichier : products.go
package products

import (
	"context"
	"database/sql"
	"fmt"
)

const Schema = `CREATE TABLE l3_products (id int PRIMARY KEY, label text NOT NULL, price int NOT NULL)`

var sortable = map[string]string{"nom": "label", "prix": "price"}

// Find : valeurs en paramètres, tri par liste blanche, limite bornée.
func Find(ctx context.Context, tx *sql.Tx, labels []string, sort string, limit int) ([]string, error) {
	col, ok := sortable[sort]
	if !ok {
		return nil, fmt.Errorf("tri %q non autorisé", sort)
	}
	limit = min(max(limit, 1), 100)
	rows, err := tx.QueryContext(ctx,
		`SELECT label FROM l3_products WHERE label = ANY($1) ORDER BY `+col+`, id LIMIT $2`, labels, limit)
	if err != nil {
		return nil, err
	}
	defer rows.Close()
	var out []string
	for rows.Next() {
		var s string
		if err := rows.Scan(&s); err != nil {
			return nil, err
		}
		out = append(out, s)
	}
	return out, rows.Err()
}
```

```go
// Fichier : products_test.go
package products

import (
	"database/sql"
	"os"
	"slices"
	"testing"

	_ "github.com/jackc/pgx/v5/stdlib"
)

func TestFindHostileValues(t *testing.T) {
	dsn := os.Getenv("DATABASE_URL")
	if dsn == "" {
		t.Skip("DATABASE_URL non définie")
	}
	db, err := sql.Open("pgx", dsn)
	if err != nil {
		t.Fatal(err)
	}
	defer db.Close()
	// Tout se passe dans une transaction annulée à la fin : la base n'est pas modifiée (leçon 4).
	tx, err := db.BeginTx(t.Context(), nil)
	if err != nil {
		t.Fatal(err)
	}
	defer tx.Rollback()
	if _, err := tx.ExecContext(t.Context(), Schema); err != nil {
		t.Fatal(err)
	}
	const odd = `vis d'assemblage "M4"; --`
	if _, err := tx.ExecContext(t.Context(), `INSERT INTO l3_products VALUES (1, 'clou', 5), (2, $1, 3)`, odd); err != nil {
		t.Fatal(err)
	}

	tests := []struct {
		name   string
		labels []string
		want   []string
	}{
		{"valeur normale", []string{"clou"}, []string{"clou"}},
		{"apostrophe et guillemets retrouvés", []string{odd}, []string{odd}},
		{"condition toujours vraie", []string{"x' OR '1'='1"}, nil},
		{"instruction empilée", []string{"x'; DELETE FROM l3_products; --"}, nil},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			got, err := Find(t.Context(), tx, tt.labels, "prix", 10)
			if err != nil || !slices.Equal(got, tt.want) {
				t.Fatalf("got %q, %v ; attendu %q", got, err, tt.want)
			}
		})
	}
	if _, err := Find(t.Context(), tx, nil, "price; DROP TABLE l3_products", 10); err == nil {
		t.Fatal("un tri inconnu doit être refusé")
	}
	var n int
	if err := tx.QueryRowContext(t.Context(), `SELECT count(*) FROM l3_products`).Scan(&n); err != nil || n != 2 {
		t.Fatalf("la table doit être intacte : %d, %v", n, err)
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestFindHostileValues
=== RUN   TestFindHostileValues/valeur_normale
=== RUN   TestFindHostileValues/apostrophe_et_guillemets_retrouvés
=== RUN   TestFindHostileValues/condition_toujours_vraie
=== RUN   TestFindHostileValues/instruction_empilée
--- PASS: TestFindHostileValues (0.02s)
    --- PASS: TestFindHostileValues/valeur_normale (0.00s)
    --- PASS: TestFindHostileValues/apostrophe_et_guillemets_retrouvés (0.00s)
    --- PASS: TestFindHostileValues/condition_toujours_vraie (0.00s)
    --- PASS: TestFindHostileValues/instruction_empilée (0.00s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- L'injection vient **toujours** d'un SQL construit avec des valeurs ; les paramètres l'empêchent par
  construction (*Parse* puis *Bind*).
- Un paramètre remplace une **valeur**, jamais un identifiant ni un mot-clé : pour ceux-là, une liste
  blanche.
- `= ANY($1)` pour les listes ; échapper les jokers de `LIKE`.
- pgx cache déjà les instructions préparées ; `PrepareContext` explicite se justifie par une mesure.

---

➡️ [Exercices](exercices.md)
