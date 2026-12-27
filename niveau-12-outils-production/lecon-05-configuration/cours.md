# Leçon 5 — Configuration

> Le même binaire, la même image (leçons 2 et 3), tourne sur le poste du développeur, en recette et en
> production. Ce qui change d'un endroit à l'autre est la **configuration** : adresses, base de données,
> niveaux de journalisation, secrets. Cette leçon montre comment un service Go la lit, une seule fois et à un
> seul endroit, avec une précédence claire. Il la **valide entièrement** avant de démarrer, et il ne laisse
> jamais un secret dans un journal ou une erreur.

## Objectifs

- Distinguer ce qui relève de la configuration et ce qui relève du code.
- Lire la configuration dans les variables d'environnement et les options, avec une précédence explicite.
- La charger dans une struct typée, passée au reste du programme, sans `os.Getenv` dispersés.
- La valider au démarrage et rapporter **toutes** les erreurs d'un coup.
- Lire les secrets dans des fichiers, et ne jamais les afficher.
- Rendre le chargement testable sans toucher à l'environnement du processus.

## Explication

### Qu'est-ce qui est de la configuration ?

Est de la configuration ce qui **change d'un déploiement à l'autre** sans changer le code : adresses d'écoute,
URL de la base, identifiants, niveau de journalisation, nombre de workers, délais. Ne l'est **pas** ce qui
définit le comportement du programme : les règles métier, les routes, le schéma de la base. Les rendre
configurables multiplie les combinaisons à tester sans rien apporter.

Le principe le plus répandu pour les services : la configuration vient de l'**environnement** (variables
d'environnement, fichiers montés par l'orchestrateur), pas de fichiers intégrés à l'image. Une image se
construit une fois (leçon 3) et se déploie partout. Docker, Compose, Kubernetes et les plateformes
d'hébergement savent tous fournir des variables d'environnement.

Le même exécutable, deux déploiements. L'adresse et le niveau de détail changent de l'extérieur ; la règle métier (trois prêts au plus) est une constante du code, testée une fois.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"os"
)

const maxLoans = 3 // une règle métier : la changer est une décision, une revue et une version

func main() {
	addr := cmp.Or(os.Getenv("ADDR"), "127.0.0.1:8080") // dépend du déploiement
	detail := cmp.Or(os.Getenv("DETAIL"), "1") == "1"
	fmt.Println("écoute sur", addr, "; détail :", detail, "; prêts au plus :", maxLoans)
}
```

Sortie :

```
$ go build -o svc .
$ ./svc
écoute sur 127.0.0.1:8080 ; détail : true ; prêts au plus : 3
$ ADDR=:80 DETAIL=0 ./svc
écoute sur :80 ; détail : false ; prêts au plus : 3
```

### Les sources et leur précédence

De la plus faible à la plus forte :

1. **les valeurs par défaut**, dans le code : un service doit démarrer en local avec le minimum de réglages ;
2. **les variables d'environnement** : la configuration du déploiement ;
3. **les options de la ligne de commande** : une exception ponctuelle (`-log-level debug` pour un diagnostic).

Chaque niveau remplace le précédent, et **seulement** pour les valeurs qu'il fournit. On peut ajouter un
fichier de configuration (YAML, TOML…) entre 1 et 2 si la configuration devient grande et structurée. Pour
la plupart des services, ce n'est pas nécessaire. Ce qui compte est que la précédence soit **écrite** et
**testée**.

Les variables d'environnement sont des chaînes. La conversion vers le bon type (durée, entier, niveau de
journal, URL) se fait au chargement, avec les fonctions de la bibliothèque standard :
`time.ParseDuration`, `strconv.Atoi`, `slog.Level.UnmarshalText`, `url.Parse`. Les options utilisent le paquet
`flag` déjà vu, avec un `FlagSet` (un jeu d'options indépendant, qu'on peut créer dans un test). `fs.TextVar` accepte toute valeur qui sait se lire depuis du texte,
comme `slog.Level`.

La précédence complète pour trois réglages, avec en plus l'**origine** de chaque valeur. `fs.Visit` ne parcourt que les options réellement données (`VisitAll` les parcourt toutes) : c'est la façon de savoir qu'une option vient de la ligne de commande.

#### Programme complet

```go
package main

import (
	"flag"
	"fmt"
	"log/slog"
	"os"
	"strconv"
	"time"
)

func main() {
	workers, timeout, level := 4, 5*time.Second, slog.LevelInfo // 1. les défauts
	origin := map[string]string{}

	// 2. L'environnement : des chaînes, à convertir.
	fromEnv := func(name, opt string, set func(string) error) {
		v := os.Getenv(name)
		if v == "" {
			return
		}
		if err := set(v); err != nil {
			fmt.Printf("%s : %v\n", name, err)
			os.Exit(2)
		}
		origin[opt] = "environnement"
	}
	fromEnv("WORKERS", "workers", func(s string) (err error) { workers, err = strconv.Atoi(s); return })
	fromEnv("TIMEOUT", "timeout", func(s string) (err error) { timeout, err = time.ParseDuration(s); return })
	fromEnv("LOG_LEVEL", "log-level", func(s string) error { return level.UnmarshalText([]byte(s)) })

	// 3. Les options : leur valeur par défaut est celle déjà chargée.
	fs := flag.NewFlagSet("svc", flag.ExitOnError)
	fs.IntVar(&workers, "workers", workers, "nombre de workers")
	fs.DurationVar(&timeout, "timeout", timeout, "délai")
	fs.TextVar(&level, "log-level", level, "niveau de journal")
	fs.Parse(os.Args[1:])
	fs.Visit(func(f *flag.Flag) { origin[f.Name] = "option" })

	fs.VisitAll(func(f *flag.Flag) {
		o := origin[f.Name]
		if o == "" {
			o = "défaut"
		}
		fmt.Printf("%-10s %-6v (%s)\n", f.Name, f.Value, o)
	})
}
```

Sortie :

```
$ go build -o svc .
$ ./svc
log-level  INFO   (défaut)
timeout    5s     (défaut)
workers    4      (défaut)
$ WORKERS=16 LOG_LEVEL=warn ./svc -workers 2
log-level  WARN   (environnement)
timeout    5s     (défaut)
workers    2      (option)
$ TIMEOUT=30 ./svc
TIMEOUT : time: missing unit in duration "30"
```

### Une struct, chargée une fois

```go
cfg, err := config.Load(os.Args[1:], config.OS, os.Stderr)
…
run(ctx, cfg)
```

- **Une seule fonction lit l'environnement** : `Load`. Le reste du programme reçoit une `Config` typée, par
  paramètre (N10 L3). Un `os.Getenv("TIMEOUT")` au fond d'un paquet est une dépendance cachée. Personne ne le
  trouve en lisant `main`, et il se lit à chaque appel, peut-être après que l'environnement a changé dans un
  test.
- **L'environnement est injecté.** `Load` reçoit un `Env` (deux fonctions, `Getenv` et `ReadFile`). En
  production, c'est `config.OS`. Dans un test, une map. Pas besoin de `t.Setenv`, qui interdit
  `t.Parallel` (N5).
- **La configuration effective est journalisée au démarrage** (sans secrets). C'est la première chose qu'on
  regarde quand un service se comporte bizarrement : « avec quelle configuration tourne-t-il ? ».

Une dépendance cachée contre une dépendance déclarée. La fonction qui lit l'environnement change de comportement au milieu du programme ; celle qui reçoit la configuration n'a qu'une valeur, visible dans sa signature.

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"strconv"
)

type Config struct{ PageSize int }

// Load est le seul endroit qui lit l'environnement ; getenv est injectée.
func Load(getenv func(string) string) (Config, error) {
	c := Config{PageSize: 20}
	if v := getenv("PAGE_SIZE"); v != "" {
		n, err := strconv.Atoi(v)
		if err != nil {
			return Config{}, fmt.Errorf("PAGE_SIZE : %w", err)
		}
		c.PageSize = n
	}
	return c, nil
}

func pagesCachee(items int) int { // rien, dans la signature, ne dit qu'elle dépend de PAGE_SIZE
	size, _ := strconv.Atoi(os.Getenv("PAGE_SIZE"))
	if size == 0 {
		size = 20
	}
	return (items + size - 1) / size
}

func pages(c Config, items int) int { return (items + c.PageSize - 1) / c.PageSize }

func main() {
	// Dans un test : une map, sans toucher à l'environnement du processus.
	env := map[string]string{"PAGE_SIZE": "50"}
	c, err := Load(func(k string) string { return env[k] })
	fmt.Println("chargée :", c, err, "→", pages(c, 100), "pages")

	fmt.Println("cachée, avant :", pagesCachee(100))
	os.Setenv("PAGE_SIZE", "10") // un autre test, une bibliothèque…
	fmt.Println("cachée, après :", pagesCachee(100))
	fmt.Println("déclarée      :", pages(c, 100))
}
```

Sortie :

```
chargée : {50} <nil> → 2 pages
cachée, avant : 5
cachée, après : 10
déclarée      : 2
```

### Valider au démarrage

Un service mal configuré doit **refuser de démarrer**, immédiatement et clairement. Il ne doit pas démarrer
puis échouer à la première requête qui utilise la valeur fautive, peut-être des heures plus tard. On
vérifie donc dans `Load` :

- **les valeurs obligatoires** (`DATABASE_URL`) ;
- **les formats** (durée, entier, URL et son schéma) ;
- **les plages** (`WORKERS` dans [1, 256], un délai d'arrêt raisonnable) ;
- **la cohérence entre valeurs** (l'adresse d'administration différente de l'adresse publique).

Toutes les erreurs sont **rassemblées** (`errors.Join`, N2 L6) et rapportées ensemble. Corriger une erreur,
relancer, découvrir la suivante, et ainsi de suite, est une perte de temps pendant un déploiement. Le
programme sort avec un code **distinct** (2), qu'un script ou un orchestrateur distingue d'un plantage.

Les quatre sortes de contrôles, toutes les erreurs ensemble, et le code de sortie 2. `errors.Join` garde chaque erreur accessible à `errors.Is`.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"net/url"
	"os"
	"time"
)

var ErrMissing = errors.New("obligatoire")

type Config struct {
	DatabaseURL     string
	Workers         int
	Request, Grace  time.Duration
	Addr, AdminAddr string
}

func (c Config) Validate() error {
	var errs []error
	bad := func(name string, err error) { errs = append(errs, fmt.Errorf("%s : %w", name, err)) }
	if c.DatabaseURL == "" { // présence
		bad("DATABASE_URL", ErrMissing)
	} else if u, err := url.Parse(c.DatabaseURL); err != nil || u.Scheme != "postgres" { // format
		bad("DATABASE_URL", errors.New("adresse postgres:// attendue"))
	}
	if c.Workers < 1 || c.Workers > 256 { // plage
		bad("WORKERS", fmt.Errorf("%d hors de [1, 256]", c.Workers))
	}
	if c.Grace <= c.Request { // cohérence entre deux valeurs, chacune correcte seule
		bad("SHUTDOWN_GRACE", fmt.Errorf("%v doit dépasser la plus longue requête (%v)", c.Grace, c.Request))
	}
	if c.Addr == c.AdminAddr {
		bad("ADMIN_ADDR", errors.New("doit différer de ADDR"))
	}
	return errors.Join(errs...)
}

func main() {
	good := Config{"postgres://db/app", 4, 5 * time.Second, 10 * time.Second, ":8080", ":6060"}
	fmt.Println("correcte :", good.Validate())
	err := Config{Workers: 0, Request: 30 * time.Second, Grace: 10 * time.Second, Addr: ":8080", AdminAddr: ":8080"}.Validate()
	fmt.Println("une valeur manque ?", errors.Is(err, ErrMissing))
	fmt.Println(err)
	os.Exit(2) // « mal configuré », distinct de 1
}
```

Sortie :

```
$ go run .
correcte : <nil>
une valeur manque ? true
DATABASE_URL : obligatoire
WORKERS : 0 hors de [1, 256]
SHUTDOWN_GRACE : 10s doit dépasser la plus longue requête (30s)
ADMIN_ADDR : doit différer de ADDR
```

### Les secrets

Un secret (mot de passe, jeton, clé) n'est pas une configuration comme les autres.

- **Pas dans une option.** La ligne de commande est visible par tous les utilisateurs de la machine (`ps`,
  `/proc/<pid>/cmdline`).
- **Une variable d'environnement est tolérable, mais exposée.** Elle est héritée par les processus enfants,
  visible dans `docker inspect` et dans `/proc/<pid>/environ` (pour le même utilisateur ou `root`), et
  parfois recopiée dans un rapport de plantage.
- **Un fichier monté est préférable** : un secret Docker ou Compose dans `/run/secrets/…` (leçon 3), un secret
  Kubernetes monté en volume. La convention `NOM_FILE` (déjà utilisée par l'image `postgres` :
  `POSTGRES_PASSWORD_FILE`) indique le chemin du fichier qui contient la valeur. Le service accepte l'une ou
  l'autre forme, et refuse les deux à la fois : laquelle gagnerait ?
- **Jamais dans un journal.** `url.URL.Redacted()` remplace le mot de passe par `xxxxx`. Attention aussi aux
  **erreurs** : `url.Parse` recopie l'URL entière, mot de passe compris, dans son message d'erreur (mesuré
  dans l'exemple). D'où une erreur réécrite (`adresse invalide`) plutôt qu'un `%w`.

La leçon 6 ajoutera le masquage automatique dans `slog`, et la leçon 8 la gestion des secrets.

Ce que d'autres peuvent lire d'un processus (Linux) : sa ligne de commande et son environnement, dans `/proc`. Le fichier, lui, n'y laisse que son chemin. Puis les deux façons dont un secret sort par un message.

#### Programme complet

```go
package main

import (
	"bytes"
	"fmt"
	"net/url"
	"os"
	"strings"
)

func main() {
	cmdline, _ := os.ReadFile("/proc/self/cmdline") // lisible par tout utilisateur de la machine
	environ, _ := os.ReadFile("/proc/self/environ") // par le même utilisateur, et par root
	fmt.Println("option visible par ps          :", bytes.Contains(cmdline, []byte("s3cr3t-option")))
	fmt.Println("variable visible dans environ  :", bytes.Contains(environ, []byte("s3cr3t-env")))

	b, err := os.ReadFile(os.Getenv("API_TOKEN_FILE"))
	if err != nil {
		fmt.Println(err)
		return
	}
	token := strings.TrimSpace(string(b)) // le saut de ligne final n'en fait pas partie
	fmt.Println("fichier lu, longueur", len(token), "; visible :", bytes.Contains(append(cmdline, environ...), []byte(token)))

	u, _ := url.Parse("postgres://app:s3cr3t@db/app")
	fmt.Println("String   :", u)
	fmt.Println("Redacted :", u.Redacted())
	_, err = url.Parse("postgres://app:s3cr%t@db/app")
	fmt.Println("erreur   :", err) // le mot de passe est dans le message
}
```

Sortie :

```
$ go build -o svc .
$ printf 's3cr3t-fichier\n' > jeton.txt && API_TOKEN=s3cr3t-env API_TOKEN_FILE=jeton.txt ./svc -token=s3cr3t-option
option visible par ps          : true
variable visible dans environ  : true
fichier lu, longueur 14 ; visible : false
String   : postgres://app:s3cr3t@db/app
Redacted : postgres://app:xxxxx@db/app
erreur   : parse "postgres://app:s3cr%t@db/app": invalid URL escape "%t"
```

### Les drapeaux de fonctionnalités

Une fonctionnalité fusionnée mais pas encore ouverte à tous (leçon 1, développement sur le tronc) se
protège par un **drapeau**. Ici, c'est une simple liste : `FEATURES=export,beta`. Le code teste
`cfg.Features["export"]`. Un drapeau se **retire** du code une fois la fonctionnalité ouverte à tous, sinon
les combinaisons s'accumulent. Les drapeaux par utilisateur ou par pourcentage relèvent d'un service dédié,
hors du périmètre de cette leçon.

Des drapeaux déclarés : un nom inconnu est signalé au lieu d'être ignoré, et chaque drapeau porte la date à laquelle il devrait avoir disparu du code.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"time"
)

// flags : les drapeaux existants, et la date prévue de leur retrait.
var flags = map[string]time.Time{
	"export": time.Date(2026, 6, 1, 0, 0, 0, 0, time.UTC),
	"beta":   time.Date(2027, 1, 1, 0, 0, 0, 0, time.UTC),
}

func parse(list string) (on map[string]bool, unknown []string) {
	on = map[string]bool{}
	for f := range strings.SplitSeq(list, ",") {
		f = strings.TrimSpace(f)
		if _, ok := flags[f]; ok {
			on[f] = true
		} else if f != "" {
			unknown = append(unknown, f)
		}
	}
	return on, unknown
}

func main() {
	on, unknown := parse("export, betta")
	fmt.Println("activés :", on, " inconnus :", unknown)
	if on["export"] {
		fmt.Println("nouvel export")
	} else {
		fmt.Println("ancien export")
	}
	fmt.Println("beta :", on["beta"]) // une clé absente vaut false : désactivé par défaut

	today := time.Date(2026, 9, 1, 0, 0, 0, 0, time.UTC)
	for _, name := range []string{"beta", "export"} {
		if today.After(flags[name]) {
			fmt.Println("à retirer du code :", name)
		}
	}
}
```

Sortie :

```
activés : map[export:true]  inconnus : [betta]
nouvel export
beta : false
à retirer du code : export
```

### Changer la configuration à chaud ?

Le plus simple, et le plus sûr, est de **redémarrer** le service : l'orchestrateur le fait sans interruption
(leçon 9), et la validation au démarrage s'applique. Si un réglage doit vraiment changer sans redémarrage, par
exemple un niveau de journal pendant un incident, on publie une nouvelle `Config` complète et validée par
un `atomic.Pointer[Config]` (N6 L7). Les lecteurs ne voient jamais une configuration à moitié modifiée.

Une configuration publiée d'un bloc. Les lecteurs vérifient un invariant (`Max` vaut toujours le double de `Min`) pendant qu'on la remplace 1 000 fois. Le programme est construit avec le détecteur de courses.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"sync"
	"sync/atomic"
)

type Config struct{ Min, Max int } // Max == 2*Min, toujours

func (c Config) Validate() error {
	if c.Min < 1 || c.Max != 2*c.Min {
		return errors.New("configuration incohérente")
	}
	return nil
}

type Store struct{ cur atomic.Pointer[Config] }

// Update valide AVANT de publier : une configuration fausse ne remplace jamais une bonne.
func (s *Store) Update(c Config) error {
	if err := c.Validate(); err != nil {
		return err
	}
	s.cur.Store(&c) // c est une copie : plus personne ne la modifie
	return nil
}

func main() {
	var s Store
	s.Update(Config{1, 2})
	var torn atomic.Int64
	var wg sync.WaitGroup
	for range 4 {
		wg.Go(func() {
			for range 10_000 {
				if c := s.cur.Load(); c.Max != 2*c.Min { // UN Load, puis la même copie
					torn.Add(1)
				}
			}
		})
	}
	for i := 1; i <= 1000; i++ {
		s.Update(Config{i, 2 * i})
	}
	wg.Wait()
	fmt.Println("lectures incohérentes :", torn.Load())
	fmt.Println("refusée :", s.Update(Config{5, 7}), "; en place :", *s.cur.Load())
}
```

Sortie :

```
lectures incohérentes : 0
refusée : configuration incohérente ; en place : {1000 2000}
```

## Exemple

```go.mod
// Fichier : go.mod
module example.com/svc

go 1.27
```

```go
// Fichier : internal/config/config.go
// Package config lit, valide et décrit la configuration du service.
//
// Précédence, de la plus faible à la plus forte : valeurs par défaut < variables
// d'environnement < options de la ligne de commande.
package config

import (
	"errors"
	"flag"
	"fmt"
	"io"
	"log/slog"
	"net/url"
	"os"
	"strconv"
	"strings"
	"time"
)

type Config struct {
	Addr          string        // adresse d'écoute publique
	AdminAddr     string        // adresse d'administration (métriques, profils)
	DatabaseURL   *url.URL      // contient le mot de passe : jamais affichée en clair
	ShutdownGrace time.Duration // délai d'arrêt propre (leçon 3)
	LogLevel      slog.Level
	Workers       int
	Features      map[string]bool // drapeaux de fonctionnalités : FEATURES=export,beta
}

// Env donne accès aux variables d'environnement et aux fichiers : injectable dans les tests.
type Env struct {
	Getenv   func(string) string
	ReadFile func(string) ([]byte, error)
}

// OS est l'environnement réel du processus.
var OS = Env{Getenv: os.Getenv, ReadFile: os.ReadFile}

func defaults() Config {
	return Config{
		Addr:          ":8080",
		AdminAddr:     "127.0.0.1:6060",
		ShutdownGrace: 10 * time.Second,
		LogLevel:      slog.LevelInfo,
		Workers:       4,
		Features:      map[string]bool{},
	}
}

// Load construit la configuration et la valide. Toutes les erreurs sont rapportées ensemble.
func Load(args []string, env Env, out io.Writer) (Config, error) {
	c := defaults()
	var errs []error
	bad := func(name string, err error) { errs = append(errs, fmt.Errorf("%s : %w", name, err)) }

	// 1. Variables d'environnement.
	if v := env.Getenv("ADDR"); v != "" {
		c.Addr = v
	}
	if v := env.Getenv("ADMIN_ADDR"); v != "" {
		c.AdminAddr = v
	}
	if v := env.Getenv("SHUTDOWN_GRACE"); v != "" {
		if d, err := time.ParseDuration(v); err != nil {
			bad("SHUTDOWN_GRACE", err)
		} else {
			c.ShutdownGrace = d
		}
	}
	if v := env.Getenv("LOG_LEVEL"); v != "" {
		if err := c.LogLevel.UnmarshalText([]byte(v)); err != nil {
			bad("LOG_LEVEL", err)
		}
	}
	if v := env.Getenv("WORKERS"); v != "" {
		if n, err := strconv.Atoi(v); err != nil {
			bad("WORKERS", err)
		} else {
			c.Workers = n
		}
	}
	for f := range strings.SplitSeq(env.Getenv("FEATURES"), ",") {
		if f = strings.TrimSpace(f); f != "" {
			c.Features[f] = true
		}
	}
	// Un secret se lit de préférence dans un fichier (DATABASE_URL_FILE) : il n'apparaît
	// ni dans l'environnement du processus, ni dans `docker inspect`.
	dsn := env.Getenv("DATABASE_URL")
	if p := env.Getenv("DATABASE_URL_FILE"); p != "" {
		if dsn != "" {
			bad("DATABASE_URL_FILE", errors.New("DATABASE_URL est aussi définie : en choisir une"))
		}
		b, err := env.ReadFile(p)
		if err != nil {
			bad("DATABASE_URL_FILE", err)
		}
		dsn = strings.TrimSpace(string(b))
	}

	// 2. Options de la ligne de commande : elles l'emportent.
	fs := flag.NewFlagSet("svc", flag.ContinueOnError)
	fs.SetOutput(out)
	fs.StringVar(&c.Addr, "addr", c.Addr, "adresse d'écoute (ADDR)")
	fs.StringVar(&c.AdminAddr, "admin-addr", c.AdminAddr, "adresse d'administration (ADMIN_ADDR)")
	fs.DurationVar(&c.ShutdownGrace, "shutdown-grace", c.ShutdownGrace, "délai d'arrêt propre (SHUTDOWN_GRACE)")
	fs.TextVar(&c.LogLevel, "log-level", c.LogLevel, "DEBUG, INFO, WARN ou ERROR (LOG_LEVEL)")
	fs.IntVar(&c.Workers, "workers", c.Workers, "nombre de workers (WORKERS)")
	if err := fs.Parse(args); err != nil {
		return Config{}, err // -h compris : flag.ErrHelp
	}
	if fs.NArg() > 0 {
		bad("arguments", fmt.Errorf("inattendus : %q", fs.Args()))
	}

	// 3. Validation.
	if dsn == "" {
		bad("DATABASE_URL", errors.New("obligatoire (ou DATABASE_URL_FILE)"))
	} else if u, err := url.Parse(dsn); err != nil {
		bad("DATABASE_URL", errors.New("adresse invalide")) // pas %w : l'erreur de url.Parse recopie le mot de passe
	} else if u.Scheme != "postgres" && u.Scheme != "postgresql" {
		bad("DATABASE_URL", fmt.Errorf("schéma %q, attendu postgres", u.Scheme))
	} else {
		c.DatabaseURL = u
	}
	if c.Workers < 1 || c.Workers > 256 {
		bad("WORKERS", fmt.Errorf("%d hors de [1, 256]", c.Workers))
	}
	if c.ShutdownGrace <= 0 || c.ShutdownGrace > time.Minute {
		bad("SHUTDOWN_GRACE", fmt.Errorf("%v hors de ]0, 1m]", c.ShutdownGrace))
	}
	if c.Addr == c.AdminAddr {
		bad("ADMIN_ADDR", errors.New("doit différer de ADDR"))
	}
	if len(errs) > 0 {
		return Config{}, fmt.Errorf("configuration invalide :\n%w", errors.Join(errs...))
	}
	return c, nil
}

// String décrit la configuration effective, sans secret : c'est ce qu'on journalise au démarrage.
func (c Config) String() string {
	db := "(aucune)"
	if c.DatabaseURL != nil {
		db = c.DatabaseURL.Redacted() // postgres://user:xxxxx@hôte/base
	}
	return fmt.Sprintf("addr=%s admin=%s db=%s grace=%v log=%v workers=%d features=%v",
		c.Addr, c.AdminAddr, db, c.ShutdownGrace, c.LogLevel, c.Workers, c.Features)
}
```

```go
// Fichier : internal/config/config_test.go
package config

import (
	"errors"
	"flag"
	"io"
	"io/fs"
	"strings"
	"testing"
	"time"
)

// fakeEnv construit un environnement à partir d'une map, et des fichiers à partir d'une autre.
func fakeEnv(vars, files map[string]string) Env {
	return Env{
		Getenv: func(k string) string { return vars[k] },
		ReadFile: func(p string) ([]byte, error) {
			if s, ok := files[p]; ok {
				return []byte(s), nil
			}
			return nil, fs.ErrNotExist
		},
	}
}

const dsn = "postgres://app:s3cr3t@db:5432/app"

func TestPrecedence(t *testing.T) {
	for _, tc := range []struct {
		name    string
		vars    map[string]string
		args    []string
		workers int
	}{
		{"défaut", map[string]string{"DATABASE_URL": dsn}, nil, 4},
		{"environnement", map[string]string{"DATABASE_URL": dsn, "WORKERS": "16"}, nil, 16},
		{"option > environnement", map[string]string{"DATABASE_URL": dsn, "WORKERS": "16"}, []string{"-workers", "2"}, 2},
	} {
		t.Run(tc.name, func(t *testing.T) {
			c, err := Load(tc.args, fakeEnv(tc.vars, nil), io.Discard)
			if err != nil {
				t.Fatal(err)
			}
			if c.Workers != tc.workers {
				t.Fatalf("Workers = %d, attendu %d", c.Workers, tc.workers)
			}
		})
	}
}

func TestSecretFile(t *testing.T) {
	env := fakeEnv(map[string]string{"DATABASE_URL_FILE": "/run/secrets/dsn"},
		map[string]string{"/run/secrets/dsn": dsn + "\n"})
	c, err := Load(nil, env, io.Discard)
	if err != nil {
		t.Fatal(err)
	}
	if c.DatabaseURL.String() != dsn {
		t.Fatalf("DatabaseURL = %s", c.DatabaseURL)
	}
}

func TestValidationReportsEverything(t *testing.T) {
	env := fakeEnv(map[string]string{"WORKERS": "0", "SHUTDOWN_GRACE": "abc", "LOG_LEVEL": "bavard"}, nil)
	_, err := Load(nil, env, io.Discard)
	if err == nil {
		t.Fatal("configuration invalide acceptée")
	}
	for _, want := range []string{"DATABASE_URL", "WORKERS", "SHUTDOWN_GRACE", "LOG_LEVEL"} {
		if !strings.Contains(err.Error(), want) {
			t.Errorf("erreur sans %s :\n%v", want, err)
		}
	}
}

func TestNoSecretLeak(t *testing.T) {
	// Ni l'affichage de la configuration, ni une erreur de validation ne doivent contenir le mot de passe.
	c, err := Load(nil, fakeEnv(map[string]string{"DATABASE_URL": dsn}, nil), io.Discard)
	if err != nil {
		t.Fatal(err)
	}
	if strings.Contains(c.String(), "s3cr3t") {
		t.Errorf("String() contient le secret : %s", c)
	}
	_, err = Load(nil, fakeEnv(map[string]string{"DATABASE_URL": "postgres://app:s3cr%t@db/app"}, nil), io.Discard)
	if err == nil || strings.Contains(err.Error(), "s3cr") {
		t.Errorf("erreur qui contient le secret : %v", err)
	}
}

func TestHelp(t *testing.T) {
	var out strings.Builder
	_, err := Load([]string{"-h"}, fakeEnv(nil, nil), &out)
	if !errors.Is(err, flag.ErrHelp) || !strings.Contains(out.String(), "-workers") {
		t.Fatalf("err = %v, aide = %q", err, out.String())
	}
}

func TestDefaults(t *testing.T) {
	c, err := Load(nil, fakeEnv(map[string]string{"DATABASE_URL": dsn}, nil), io.Discard)
	if err != nil {
		t.Fatal(err)
	}
	if c.ShutdownGrace != 10*time.Second || c.Addr != ":8080" {
		t.Fatalf("%v", c)
	}
}
```

```go
// Fichier : cmd/svc/main.go
// Commande svc : charge sa configuration, l'affiche, et s'arrête au moindre problème.
package main

import (
	"errors"
	"flag"
	"fmt"
	"os"

	"example.com/svc/internal/config"
)

func main() {
	cfg, err := config.Load(os.Args[1:], config.OS, os.Stderr)
	if errors.Is(err, flag.ErrHelp) {
		os.Exit(0)
	}
	if err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(2) // code distinct : « mal configuré », pas « planté »
	}
	fmt.Println("configuration :", cfg)
	// … run(ctx, cfg) : le reste du service ne lit plus jamais l'environnement.
}
```

```
$ go test -v ./internal/config/
--- PASS: TestPrecedence (0.00s)
--- PASS: TestSecretFile (0.00s)
--- PASS: TestValidationReportsEverything (0.00s)
--- PASS: TestNoSecretLeak (0.00s)
--- PASS: TestHelp (0.00s)
--- PASS: TestDefaults (0.00s)
ok  	example.com/svc/internal/config	0.002s
```

Le programme, dans différentes situations :

```
$ ./svc
configuration invalide :
DATABASE_URL : obligatoire (ou DATABASE_URL_FILE)
$ echo $?
2
$ DATABASE_URL='postgres://app:s3cr3t@db:5432/app' FEATURES=export,beta LOG_LEVEL=debug ./svc -workers 8
configuration : addr=:8080 admin=127.0.0.1:6060 db=postgres://app:xxxxx@db:5432/app grace=10s log=DEBUG workers=8 features=map[beta:true export:true]
$ DATABASE_URL='postgres://a:b@db/x' WORKERS=16 ./svc -workers 2
configuration : addr=:8080 admin=127.0.0.1:6060 db=postgres://a:xxxxx@db/x grace=10s log=INFO workers=2 features=map[]
$ DATABASE_URL='mysql://x' WORKERS=abc SHUTDOWN_GRACE=2h LOG_LEVEL=verbeux ADDR=127.0.0.1:6060 ./svc extra
configuration invalide :
LOG_LEVEL : slog: level string "verbeux": unknown name
WORKERS : strconv.Atoi: parsing "abc": invalid syntax
arguments : inattendus : ["extra"]
DATABASE_URL : schéma "mysql", attendu postgres
SHUTDOWN_GRACE : 2h0m0s hors de ]0, 1m]
ADMIN_ADDR : doit différer de ADDR
$ DATABASE_URL_FILE=/run/secrets/dsn ./svc
configuration : addr=:8080 admin=127.0.0.1:6060 db=postgres://app:xxxxx@db/app grace=10s log=INFO workers=4 features=map[]
$ ./svc -h
Usage of svc:
  -addr string
    	adresse d'écoute (ADDR) (default ":8080")
  -admin-addr string
    	adresse d'administration (ADMIN_ADDR) (default "127.0.0.1:6060")
  -log-level value
    	DEBUG, INFO, WARN ou ERROR (LOG_LEVEL) (default INFO)
  -shutdown-grace duration
    	délai d'arrêt propre (SHUTDOWN_GRACE) (default 10s)
  -workers int
    	nombre de workers (WORKERS) (default 4)
```

(Pour l'avant-dernier exemple, le fichier contient `postgres://app:depuis-fichier@db/app`.)

Et l'erreur de `url.Parse` que `Load` ne recopie pas :

```go
_, err := url.Parse("postgres://app:s3cr%t@db/app")
fmt.Println(err)
```

```
parse "postgres://app:s3cr%t@db/app": invalid URL escape "%t"
```

Le mot de passe (`s3cr%t`) figure en clair dans le message. Journalisé tel quel, il serait copié dans le
système de journaux, consultable par bien plus de monde que ceux qui ont accès au secret.

## Explication du code

| Élément | Rôle |
|---|---|
| `defaults()` | Les valeurs par défaut, en un seul endroit, lisibles. |
| `Env{Getenv, ReadFile}` | Les deux accès au monde extérieur, injectés. `config.OS` utilise `os.Getenv` et `os.ReadFile`. |
| `bad(nom, err)` | Accumule les erreurs au lieu de s'arrêter à la première. |
| `if d, err := …; err != nil { bad } else { c.X = d }` | La valeur n'est remplacée que si elle est valide. Sinon, une valeur à zéro provoquerait une seconde erreur (« 0 hors de [1, 256] ») qui masquerait la vraie. |
| `fs.StringVar(&c.Addr, "addr", c.Addr, …)` | La valeur par défaut de l'option est la valeur **déjà chargée** (défaut ou environnement) : l'option ne la remplace que si elle est donnée. C'est ce qui réalise la précédence. |
| `flag.ContinueOnError` + `fs.SetOutput(out)` | `Load` renvoie une erreur (dont `flag.ErrHelp` pour `-h`) au lieu d'appeler `os.Exit`, et écrit l'aide où on lui dit : testable. |
| `DATABASE_URL_FILE` | Le secret lu dans un fichier ; `TrimSpace` retire le saut de ligne final que la plupart des éditeurs ajoutent. |
| `errors.New("adresse invalide")` sans `%w` | Ne pas propager un message d'erreur qui contient le secret. |
| `errors.Join(errs...)` | Une seule erreur qui contient toutes les autres, une par ligne. |
| `os.Exit(2)` | « Configuration invalide », distinct d'un plantage. |
| `Config.String()` et `Redacted()` | La description journalisée, sans le mot de passe. |

## Erreurs fréquentes

1. **Des `os.Getenv` dans tout le code**, lus au moment de l'usage, sans valeur par défaut ni validation.
2. **Une valeur invalide ignorée en silence** (`strconv.Atoi` en erreur, on garde 0) : le service tourne avec
   0 worker.
3. **S'arrêter à la première erreur de configuration** : cinq déploiements pour corriger cinq variables.
4. **Démarrer quand même** avec une configuration incomplète, et échouer à la première requête.
5. **Un secret en option de ligne de commande**, ou affiché au démarrage avec le reste de la configuration.
6. **Propager une erreur qui contient le secret** (`url.Parse`, une erreur de connexion qui recopie la chaîne
   de connexion).
7. **Une configuration différente selon l'environnement dans l'image** (`config-prod.yaml` copié au build) :
   une image par environnement, et ce qu'on teste n'est plus ce qu'on déploie.
8. **`t.Setenv` partout dans les tests**, faute d'injection : des tests qui ne peuvent pas être parallèles.

L'erreur 2 sous ses formes courantes : une conversion ratée laisse une valeur nulle plausible, et `os.Getenv` confond « absente » et « vide » (`os.LookupEnv` les distingue).

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"strconv"
	"time"
)

func main() {
	n, _ := strconv.Atoi(os.Getenv("WORKERS")) // l'erreur est jetée
	d, _ := time.ParseDuration(os.Getenv("TIMEOUT"))
	b, _ := strconv.ParseBool(os.Getenv("DEBUG"))
	fmt.Println("en silence :", n, "worker, délai", d, ", débogage", b)

	_, err := strconv.Atoi(os.Getenv("WORKERS"))
	fmt.Println(err)
	_, err = time.ParseDuration(os.Getenv("TIMEOUT"))
	fmt.Println(err)
	_, err = strconv.ParseBool(os.Getenv("DEBUG")) // accepte 1, t, true, 0, f, false…
	fmt.Println(err)

	for _, name := range []string{"PROXY", "JAMAIS_DEFINIE"} {
		v, ok := os.LookupEnv(name)
		fmt.Printf("%-15s Getenv %q, LookupEnv %q définie=%v\n", name, os.Getenv(name), v, ok)
	}
}
```

Sortie :

```
en silence : 0 worker, délai 0s , débogage false
strconv.Atoi: parsing "8x": invalid syntax
time: missing unit in duration "30"
strconv.ParseBool: parsing "oui": invalid syntax
PROXY           Getenv "", LookupEnv "" définie=true
JAMAIS_DEFINIE  Getenv "", LookupEnv "" définie=false
```

## Bonnes pratiques Go

- Un paquet `config` : `Load(args, env, out) (Config, error)`, appelé une fois par `main`.
- Précédence écrite et testée : défauts < environnement < options.
- Validation complète au démarrage, toutes les erreurs ensemble, code de sortie distinct.
- Secrets par fichier (`*_FILE`), jamais en option, jamais journalisés, jamais recopiés dans une erreur.
- La configuration effective journalisée au démarrage, secrets masqués.
- Une seule image pour tous les environnements ; seule la configuration change.

Le tout en un seul fichier : `Load` injectable, précédence, erreurs rassemblées, secret par fichier, affichage sans secret, code de sortie 2.

#### Programme complet

```go
package main

import (
	"errors"
	"flag"
	"fmt"
	"io"
	"os"
	"strconv"
	"strings"
	"time"
)

type Config struct {
	Workers int
	Grace   time.Duration
	Token   string
}

// String ne montre jamais le jeton. Attention à %#v, qui n'appelle pas String (exercice E4).
func (c Config) String() string {
	return fmt.Sprintf("workers=%d grace=%v token=[%d caractères]", c.Workers, c.Grace, len(c.Token))
}

type Env struct {
	Getenv   func(string) string
	ReadFile func(string) ([]byte, error)
}

func Load(args []string, env Env, out io.Writer) (Config, error) {
	c := Config{Workers: 4, Grace: 10 * time.Second}
	var errs []error
	if v := env.Getenv("SVC_WORKERS"); v != "" {
		n, err := strconv.Atoi(v)
		if err != nil {
			errs = append(errs, fmt.Errorf("SVC_WORKERS : %w", err))
		} else {
			c.Workers = n
		}
	}
	if p := env.Getenv("SVC_TOKEN_FILE"); p == "" {
		errs = append(errs, errors.New("SVC_TOKEN_FILE : obligatoire"))
	} else if b, err := env.ReadFile(p); err != nil {
		errs = append(errs, fmt.Errorf("SVC_TOKEN_FILE : %w", err))
	} else {
		c.Token = strings.TrimSpace(string(b))
	}
	fs := flag.NewFlagSet("svc", flag.ContinueOnError)
	fs.SetOutput(out)
	fs.IntVar(&c.Workers, "workers", c.Workers, "nombre de workers (SVC_WORKERS)")
	fs.DurationVar(&c.Grace, "grace", c.Grace, "délai d'arrêt")
	if err := fs.Parse(args); err != nil {
		return Config{}, err
	}
	if c.Workers < 1 {
		errs = append(errs, fmt.Errorf("workers : %d, au moins 1", c.Workers))
	}
	if c.Grace <= 0 {
		errs = append(errs, fmt.Errorf("grace : %v, durée positive attendue", c.Grace))
	}
	return c, errors.Join(errs...)
}

func main() {
	cfg, err := Load(os.Args[1:], Env{os.Getenv, os.ReadFile}, os.Stderr)
	if errors.Is(err, flag.ErrHelp) {
		return
	}
	if err != nil {
		fmt.Println(err)
		os.Exit(2)
	}
	fmt.Println("configuration :", cfg)
}
```

Sortie :

```
$ go build -o svc . && printf 'j3ton\n' > jeton.txt
$ SVC_TOKEN_FILE=jeton.txt SVC_WORKERS=16 ./svc -workers 2
configuration : workers=2 grace=10s token=[5 caractères]
$ SVC_WORKERS=beaucoup ./svc -grace 0s; echo "code $?"
SVC_WORKERS : strconv.Atoi: parsing "beaucoup": invalid syntax
SVC_TOKEN_FILE : obligatoire
grace : 0s, durée positive attendue
code 2
```

## Ce que je dois retenir

- La configuration est ce qui change d'un déploiement à l'autre ; elle vient de l'environnement.
- Elle est lue une fois, dans une struct typée, et passée au reste du programme.
- Un service mal configuré refuse de démarrer, et dit **tout** ce qui ne va pas.
- Les secrets viennent de fichiers montés et ne sortent jamais : ni journal, ni erreur, ni ligne de
  commande.
- Injecter l'environnement rend le chargement testable sans `t.Setenv`.

---

➡️ [Exercices](exercices.md)
