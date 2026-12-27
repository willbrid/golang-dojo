# Leçon 9 — Modules et `go.mod`

## Objectifs

1. Comprendre ce qu'est un module, et sa relation avec les packages et le dépôt.
2. Lire et écrire un `go.mod` et un `go.sum` en sachant ce que chaque ligne signifie.
3. Ajouter, mettre à jour et retirer une dépendance en maîtrisant le versionnement sémantique.
4. Comprendre la sélection de version minimale (MVS), spécificité de Go.

## Explication

### Module, package, dépôt

```
DÉPÔT git  ─ contient généralement ─→  1 MODULE  ─ contient ─→  N PACKAGES
                                       (go.mod)                 (répertoires)
```

Un **module** est l'unité de **versionnement et de distribution**. Il est défini par un
`go.mod` à la racine, et son nom est le **chemin d'import racine** de tous ses packages.

```
module github.com/willbrid/biblio

go 1.27
```

Un dépôt peut contenir plusieurs modules (un `go.mod` par sous-répertoire), mais c'est
inhabituel et compliqué à versionner : **un dépôt, un module** est la règle par défaut.

#### Programme complet

```go.mod
// Fichier : go.mod
module github.com/exemple/biblio

go 1.27
```

```go
// Fichier : main.go
package main

import (
	"fmt"
	"runtime/debug"

	"github.com/exemple/biblio/shelf" // chemin du module + répertoire
)

func main() {
	info, ok := debug.ReadBuildInfo()
	if !ok {
		fmt.Println("binaire construit sans module")
		return
	}
	fmt.Println("module :", info.Main.Path)
	fmt.Println("package principal :", info.Path)
	fmt.Println(shelf.Label("Go", 3))
}
```

```go
// Fichier : shelf/shelf.go
// Package shelf étiquette les rayons.
package shelf

import "fmt"

func Label(theme string, n int) string { return fmt.Sprintf("%s-%03d", theme, n) }
```

Sortie :

```
module : github.com/exemple/biblio
package principal : github.com/exemple/biblio
Go-003
```

### Anatomie de `go.mod`

```
module github.com/willbrid/biblio      // chemin d'import racine

go 1.27                                 // version du LANGAGE demandée

require (
	github.com/google/uuid v1.6.0       // dépendance directe
	golang.org/x/text v0.14.0           // indirect
)

require (
	github.com/kr/pretty v0.3.1 // indirect
)

replace github.com/x/y => ../y          // redirection LOCALE, à ne jamais committer
exclude github.com/z/w v1.2.3           // interdit une version précise
retract v1.0.1                          // je retire MA version publiée : elle est cassée
```

Points à connaître :

- **`go 1.27` a deux effets.** C'est la version du **langage** demandée : elle active les
  fonctionnalités correspondantes et fixe la sémantique — la variable de boucle de 1.22 en est
  l'exemple le plus concret (niveau 1, leçon 5). Et depuis Go 1.21, c'est aussi la version
  **minimale requise** : un toolchain plus ancien refuse le module — ou, avec le réglage par
  défaut `GOTOOLCHAIN=auto`, **télécharge automatiquement** une version suffisante. Un toolchain
  plus récent, lui, compile en respectant la sémantique 1.27.
- **`// indirect`** signale une dépendance qui n'est pas importée directement par le code du
  module : elle vient d'une dépendance de dépendance. `go mod tidy` gère ces marqueurs.
- **`replace`** est très utile en développement local (travailler sur deux modules en
  parallèle), et trompeur si on l'oublie avant de publier : il ne s'applique que dans le module
  **principal**. Vos utilisateurs l'ignorent et compilent donc avec une **autre** version que
  vous ; quant à `go install exemple.com/outil@v1.0.0`, il refuse un module qui contient un
  `replace`. Pour un usage local, préférer `go.work` (voir plus bas). `exclude` suit la même
  règle : module principal seulement.
- **`retract`** permet à un auteur de signaler qu'une de ses versions publiées ne doit plus
  être utilisée. Comme une version publiée est réputée immuable et reste en cache dans le proxy,
  c'est le moyen prévu pour « rappeler » une version.

Deux modules sur le disque : `greet` n'est publié nulle part, un `replace` indique donc où le trouver.
Rappel : à réserver au travail local.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple.com/app

go 1.27

require exemple.com/greet v0.1.0

replace exemple.com/greet => ./greet
```

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple.com/greet"
)

func main() { fmt.Println(greet.Hello("Ada")) }
```

```go.mod
// Fichier : greet/go.mod
module exemple.com/greet

go 1.27
```

```go
// Fichier : greet/greet.go
// Package greet salue.
package greet

func Hello(name string) string { return "bonjour " + name }
```

Sortie :

```
$ go run .
bonjour Ada
$ go list -m all
exemple.com/app
exemple.com/greet v0.1.0 => ./greet
$ go mod edit -json
{
	"Module": {
		"Path": "exemple.com/app"
	},
	"Go": "1.27",
	"Require": [
		{
			"Path": "exemple.com/greet",
			"Version": "v0.1.0"
		}
	],
	"Replace": [
		{
			"Old": {
				"Path": "exemple.com/greet"
			},
			"New": {
				"Path": "./greet"
			}
		}
	]
}
```

### `go.sum` : l'intégrité, pas les versions

`go.sum` contient les **empreintes cryptographiques** de chaque module utilisé. Ce n'est pas
un fichier de verrouillage de versions (c'est le rôle de `go.mod`) : c'est une garantie que le
contenu téléchargé est exactement celui qui a été vu la première fois.

**`go.sum` se committe toujours.** La commande `go` le confronte à chaque module qu'elle
charge. Un module dont l'empreinte
ne correspond plus provoque une erreur de sécurité explicite — c'est ce qui protège contre la
substitution de code en amont.

Deux services publics interviennent : le **proxy** (`proxy.golang.org`), qui garde les modules
en cache même si le dépôt d'origine disparaît (autant que possible, sans garantie absolue), et la **base de sommes de contrôle** (`sum.golang.org`), qui les
authentifie. Ils se configurent par `GOPROXY`, `GOSUMDB` et `GOPRIVATE` — cette dernière étant
indispensable pour les dépôts d'entreprise privés.

Ce programme utilise un vrai module public : il faut un accès au réseau la première fois.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple.com/ids

go 1.27

require github.com/google/uuid v1.6.0
```

```go
// Fichier : main.go
package main

import (
	"fmt"

	"github.com/google/uuid"
)

func main() {
	// Un identifiant calculé à partir d'un texte : toujours le même.
	fmt.Println(uuid.NewSHA1(uuid.NameSpaceURL, []byte("https://go.dev")))
}
```

Sortie :

```
$ go mod tidy
$ cat go.sum
github.com/google/uuid v1.6.0 h1:NIvaJDMOsjHA8n1jAhLSgzrAzy1Hgr+hNrb57e+94F0=
github.com/google/uuid v1.6.0/go.mod h1:TIyPZe4MgqvfeYDBFedMoGGpEw/LqOeaOT+nhxU+yHo=
$ go mod verify
all modules verified
$ go run .
76d71d1b-203b-51c3-b17d-c090cb0e4e32
```

### Le versionnement sémantique, et la règle du `/v2`

Go impose le **semver** : `vMAJEUR.MINEUR.CORRECTIF`.

| Changement | Incrément | Signification |
|---|---|---|
| correction de bug | `v1.2.3` → `v1.2.4` | rien ne casse |
| ajout compatible | `v1.2.3` → `v1.3.0` | rien ne casse |
| rupture de compatibilité | `v1.2.3` → `v2.0.0` | le code appelant peut casser |

La spécificité Go — et elle surprend tout le monde : **à partir de la version majeure 2, le
numéro majeur fait partie du chemin d'import.**

```go
import "github.com/user/lib"      // v0 ou v1
import "github.com/user/lib/v2"   // v2 et au-delà
```

Le `go.mod` du module doit alors déclarer `module github.com/user/lib/v2`.

La conséquence est puissante : **deux versions majeures peuvent coexister** dans le même
programme. Une migration progressive est possible, dépendance par dépendance — là où d'autres
écosystèmes imposent un basculement global. Le prix est une gymnastique de chemins qui
déroute au début.

Les versions `v0.x.y` sont explicitement **hors garantie** : tout peut casser à chaque
version mineure. Publier en `v0` est une façon de dire « API pas encore stable ».

Les deux versions majeures de `lib` vivent dans le même programme, parce que leurs chemins diffèrent.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple.com/app

go 1.27

require (
	exemple.com/lib v1.4.0
	exemple.com/lib/v2 v2.0.0
)

replace (
	exemple.com/lib => ./lib
	exemple.com/lib/v2 => ./lib/v2
)
```

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple.com/lib"
	libv2 "exemple.com/lib/v2"
)

func main() {
	fmt.Println(lib.Area(3, 4)) // ancienne API, encore utilisée ici
	fmt.Println(libv2.Area(libv2.Rect{W: 3, H: 4}))
}
```

```go.mod
// Fichier : lib/go.mod
module exemple.com/lib

go 1.27
```

```go
// Fichier : lib/lib.go
package lib

func Area(w, h int) int { return w * h }
```

```go.mod
// Fichier : lib/v2/go.mod
module exemple.com/lib/v2

go 1.27
```

```go
// Fichier : lib/v2/lib.go
package lib // le nom du package reste lib : /v2 n'est que dans le chemin

type Rect struct{ W, H int }

func Area(r Rect) int { return r.W * r.H } // signature différente : rupture, donc v2
```

Sortie :

```
$ go run .
12
12
$ go list -m all
exemple.com/app
exemple.com/lib v1.4.0 => ./lib
exemple.com/lib/v2 v2.0.0 => ./lib/v2
```

### MVS : la sélection de version minimale

C'est **la** particularité de Go face à npm, Cargo ou Maven.

Quand plusieurs dépendances exigent des versions différentes d'un même module, Go choisit la
**plus élevée des versions minimales demandées** — pas la dernière disponible.

```
mon module   → requiert  lib v1.2.0
dépendance A → requiert  lib v1.4.0
dépendance B → requiert  lib v1.3.0
                          ────────
Go choisit :             lib v1.4.0     (le maximum des minimums)
```

Conséquences pratiques :

- **Les builds sont reproductibles sans fichier de verrouillage.** Le même `go.mod` produit
  le même graphe de dépendances aujourd'hui et dans cinq ans. Il n'existe pas de
  `package-lock.json` en Go, et ce n'est pas un oubli.
- **Rien ne se met à jour tout seul.** Publier `lib v1.5.0` ne change rien pour personne tant
  que quelqu'un ne demande pas explicitement la mise à jour. C'est le contraire de la
  résolution « toujours le plus récent compatible » de npm.
- **Les mises à jour sont un acte délibéré**, et donc traçable dans un commit.

Le programme reproduit l'algorithme sur un graphe écrit à la main : suivre toutes les exigences à
partir du module principal, et garder pour chaque module la plus haute version **demandée**.

#### Programme complet

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

type version struct {
	path         string
	minor, patch int // majeur 1 partout, pour simplifier
}

func (v version) String() string { return fmt.Sprintf("%s v1.%d.%d", v.path, v.minor, v.patch) }

func (v version) newer(o version) bool {
	if v.minor != o.minor {
		return v.minor > o.minor
	}
	return v.patch > o.patch
}

func selectVersions(root version, requires map[version][]version) map[string]version {
	chosen := map[string]version{}
	seen := map[version]bool{}
	todo := []version{root}
	for len(todo) > 0 {
		v := todo[0]
		todo = todo[1:]
		if seen[v] {
			continue
		}
		seen[v] = true
		if cur, ok := chosen[v.path]; !ok || v.newer(cur) {
			chosen[v.path] = v
		}
		todo = append(todo, requires[v]...)
	}
	return chosen
}

func main() {
	app := version{"app", 0, 0}
	a, b := version{"a", 1, 0}, version{"b", 1, 0}
	requires := map[version][]version{
		app: {{"lib", 2, 0}, a, b},
		a:   {{"lib", 4, 0}},
		b:   {{"lib", 3, 0}},
		// lib v1.9.0 existe peut-être, mais personne ne la demande : elle n'est jamais choisie.
	}
	chosen := selectVersions(app, requires)
	for _, path := range slices.Sorted(maps.Keys(chosen)) {
		fmt.Println(chosen[path])
	}
}
```

Sortie :

```
a v1.1.0
app v1.0.0
b v1.1.0
lib v1.4.0
```

### Les commandes du quotidien

```bash
go mod init github.com/user/projet   # créer le module
go mod tidy                          # LA commande à connaître : ajoute ce qui manque,
                                     # retire ce qui ne sert plus, met à jour go.sum
go get exemple.com/pkg@v1.2.3        # version précise
go get exemple.com/pkg@latest        # dernière version
go get -u ./...                      # met à jour les dépendances (mineures et correctifs)
go get -u=patch ./...                # correctifs uniquement : plus prudent
go get exemple.com/pkg@none          # retirer une dépendance

go list -m all                       # graphe de modules effectif
go mod why exemple.com/pkg           # POURQUOI cette dépendance est-elle là ?
go mod graph                         # graphe complet, brut
go mod verify                        # vérifie l'intégrité du cache
go mod download                      # pré-télécharge (utile en CI et Docker)
```

`go mod tidy` est à lancer avant chaque commit, comme `gofmt` et `go vet`. Il synchronise
`go.mod` avec la réalité des imports.

Depuis **Go 1.27**, `go mod tidy` fusionne automatiquement les blocs `require` en double pour
les modules déclarant `go 1.27` ou plus — un détail cosmétique qui évite des conflits de
fusion inutiles.

Le `go.mod` de départ est volontairement faux : il exige un module qui ne sert plus.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple.com/app

go 1.27

require (
	exemple.com/clock v0.1.0
	exemple.com/unused v0.1.0
)

replace (
	exemple.com/clock => ./clock
	exemple.com/unused => ./unused
)
```

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple.com/clock"
)

func main() { fmt.Println(clock.Format(90)) }
```

```go.mod
// Fichier : clock/go.mod
module exemple.com/clock

go 1.27
```

```go
// Fichier : clock/clock.go
package clock

import "fmt"

func Format(minutes int) string { return fmt.Sprintf("%dh%02d", minutes/60, minutes%60) }
```

```go.mod
// Fichier : unused/go.mod
module exemple.com/unused

go 1.27
```

```go
// Fichier : unused/unused.go
package unused
```

Sortie :

```
$ cat go.mod
module exemple.com/app

go 1.27

require (
	exemple.com/clock v0.1.0
	exemple.com/unused v0.1.0
)

replace (
	exemple.com/clock => ./clock
	exemple.com/unused => ./unused
)
$ go mod tidy
$ cat go.mod
module exemple.com/app

go 1.27

require exemple.com/clock v0.1.0

replace (
	exemple.com/clock => ./clock
	exemple.com/unused => ./unused
)
$ go mod why exemple.com/clock
# exemple.com/clock
exemple.com/app
exemple.com/clock
$ go mod why exemple.com/unused
# exemple.com/unused
(main module does not need package exemple.com/unused)
```

### Installer un outil ≠ ajouter une dépendance

```bash
go install golang.org/x/tools/cmd/goimports@latest   # installe un BINAIRE dans $GOPATH/bin
```

`go install` avec `@version` n'ajoute **rien** au `go.mod` du projet courant. C'est la bonne
façon d'installer un outil.

Pour figer les versions d'outils **partagées par l'équipe**, Go 1.24 a introduit la directive
`tool` dans `go.mod` :

```
tool golang.org/x/tools/cmd/goimports
```
```bash
go tool goimports -w .
```

Cela remplace l'ancien bricolage du fichier `tools.go` avec des imports anonymes, qu'on croise
encore dans beaucoup de projets.

L'outil est ici un package du module lui-même, ce qui évite tout téléchargement. Pour un outil
externe, `go get -tool exemple.com/outil@v1.2.3` écrit la directive `tool` et le `require`.
(`go tool` seul liste aussi les outils livrés avec Go ; ils sont omis ci-dessous.)

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple.com/app

go 1.27

tool exemple.com/app/tools/wc-go
```

```go
// Fichier : main.go
package main

import "fmt"

func main() { fmt.Println("application") }
```

```go
// Fichier : tools/wc-go/main.go
// Commande wc-go : compte les lignes non vides d'un fichier.
package main

import (
	"fmt"
	"os"
	"strings"
)

func main() {
	if len(os.Args) != 2 {
		fmt.Fprintln(os.Stderr, "usage : wc-go <fichier>")
		os.Exit(1)
	}
	data, err := os.ReadFile(os.Args[1])
	if err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
	n := 0
	for l := range strings.Lines(string(data)) {
		if strings.TrimSpace(l) != "" {
			n++
		}
	}
	fmt.Println(os.Args[1], ":", n, "lignes")
}
```

Sortie :

```
$ go tool
wc-go (exemple.com/app/tools/wc-go)
$ go tool wc-go main.go
main.go : 3 lignes
$ go run .
application
```

### `go.work` : plusieurs modules en développement

Quand on travaille simultanément sur deux modules qui se référencent :

```bash
go work init ./api ./lib
```

`go.work` redirige localement sans toucher aux `go.mod`. **Ne pas le committer**
(il est dans notre `.gitignore`). C'est le remplaçant propre du `replace` local.

#### Programme complet

```go.mod
// Fichier : api/go.mod
module exemple.com/api

go 1.27
```

```go
// Fichier : api/main.go
package main

import (
	"fmt"

	"exemple.com/lib" // trouvé grâce à go.work, sans require ni replace
)

func main() { fmt.Println(lib.Version()) }
```

```go.mod
// Fichier : lib/go.mod
module exemple.com/lib

go 1.27
```

```go
// Fichier : lib/lib.go
package lib

func Version() string { return "la copie locale, en cours de modification" }
```

Sortie :

```
$ go work init ./api ./lib
$ cat go.work
go 1.27.5

use (
	./api
	./lib
)
$ go run ./api
la copie locale, en cours de modification
$ cat api/go.mod
module exemple.com/api

go 1.27
```

### Publier un module

1. Le code est sur un dépôt public accessible.
2. Le chemin du module correspond à l'URL du dépôt.
3. Créer une étiquette git : `git tag v1.0.0 && git push origin v1.0.0`.
4. C'est tout — il n'y a **pas de registre central** où publier. Le premier `go get` déclenche
   la mise en cache par le proxy.

Point crucial : **une version publiée doit être considérée comme définitive**. Supprimer
l'étiquette ne la fait pas disparaître du proxy, et la réécrire provoque chez les autres une
erreur de somme de contrôle. D'où l'existence de
`retract`, et d'où l'importance de ne pas publier `v1.0.0` à la légère.

On ne publie rien ici : le programme montre seulement que l'étiquette git **est** la version. Depuis
Go 1.24, `go build` l'inscrit dans le binaire.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple.com/hello

go 1.27
```

```
# Fichier : .gitignore
prog
```

```go
// Fichier : main.go
package main

import (
	"fmt"
	"runtime/debug"
	"strings"
)

func main() {
	info, ok := debug.ReadBuildInfo()
	if !ok {
		return
	}
	v := info.Main.Version
	if strings.Count(v, "-") >= 2 { // v0.0.0-<date>-<commit>
		v = "pseudo-version (aucune étiquette)"
	}
	fmt.Println(info.Main.Path, v)
}
```

Sortie :

```
$ git init -q . && git add . && git -c user.name=demo -c user.email=demo@exemple.com commit -qm initial
$ go build -o prog . && ./prog
exemple.com/hello pseudo-version (aucune étiquette)
$ git tag v0.1.0 && go build -o prog . && ./prog
exemple.com/hello v0.1.0
```

## Exemple

```bash
# Création
mkdir biblio && cd biblio
go mod init github.com/willbrid/biblio

# Ajout d'une dépendance
go get github.com/google/uuid@v1.6.0
```

```go
// main.go
package main

import (
	"fmt"

	"github.com/google/uuid"
)

func main() {
	fmt.Println("emprunt", uuid.NewString())
}
```

```bash
$ go mod tidy
$ cat go.mod
module github.com/willbrid/biblio

go 1.27

require github.com/google/uuid v1.6.0

$ cat go.sum
github.com/google/uuid v1.6.0 h1:NIvaJDMOsjHA8n1jAhLSgzrAzy1Hgr+hNrb57e+94F0=
github.com/google/uuid v1.6.0/go.mod h1:TIyPZe4MgqvfeYDBFedMoGGpEw/LqOeaOT+nhxU+yHo=

$ go mod why github.com/google/uuid
# github.com/google/uuid
github.com/willbrid/biblio
github.com/google/uuid

$ go list -m all
github.com/willbrid/biblio
github.com/google/uuid v1.6.0
```

Les deux lignes de `go.sum` sont normales : la première est l'empreinte du **contenu** du
module, la seconde celle de son **`go.mod`** — Go doit pouvoir lire le `go.mod` d'une
dépendance pour construire le graphe, sans télécharger tout le code.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `go mod init <chemin>` | Le chemin doit correspondre à l'URL du dépôt si le module sera publié un jour. Le changer après coup casse tous les imports. |
| `go get …@v1.6.0` | Version explicite. Sans `@`, c'est `@upgrade` — en pratique la dernière version, sauf si l'on en utilise déjà une plus récente —, ce qui rend le résultat dépendant du jour. |
| `require github.com/google/uuid v1.6.0` | Version **minimale** demandée, pas la version figée. MVS choisira au moins celle-ci. |
| Deux lignes dans `go.sum` | Contenu du module **et** de son `go.mod` : deux empreintes distinctes. |
| `go mod why` | Répond à la question « qui a amené cette dépendance ? » — la première commande à lancer devant un `go.mod` qui a grossi. |
| `go list -m all` | Le graphe **effectif** après MVS, à ne pas confondre avec le contenu de `go.mod`. |

## Erreurs fréquentes

1. **Ne pas committer `go.sum`** : la vérification d'intégrité est perdue.
2. **Committer un `replace` local** : les autres contributeurs n'ont pas ce répertoire, vos utilisateurs ignorent la directive, et `go install …@version` échoue.
3. **Committer `go.work`** : il court-circuite les `go.mod` pour tout le monde.
4. **Augmenter la ligne `go` sans raison** : depuis Go 1.21, c'est une version minimale imposée à tous ceux qui importent le module.
5. **Oublier `/v2`** dans le chemin d'import et dans `module` lors d'un passage en v2.
6. **Publier `v1.0.0` trop tôt** : la promesse de compatibilité devient contraignante, et la version est immuable.
7. **`go get -u ./...` sans relire le diff** : mises à jour mineures non maîtrisées d'un coup.
8. **`go install` cru équivalent à une dépendance** : ce n'est pas la même chose.
9. **Oublier `go mod tidy`** : `go.mod` diverge des imports réels.
10. **Configurer `GOPRIVATE` trop tard** : le proxy public tente d'atteindre un dépôt privé, et l'échec est incompréhensible.

Les erreurs 2 et 5 se voient à la lecture d'un `go.mod`. Ce programme cherche un `replace` vers un répertoire local, et une version majeure annoncée sans `/v2` à la fin du chemin. La lecture est volontairement simpliste (une directive par ligne) : elle ne remplace pas `go mod verify` ni `go mod tidy`.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

// check relit un go.mod avant de publier l'étiquette tag.
func check(gomod, tag string) []string {
	var problems []string
	for _, line := range strings.Split(gomod, "\n") {
		words := strings.Fields(line)
		if len(words) < 2 {
			continue
		}
		last := words[len(words)-1]
		switch words[0] {
		case "module":
			major, _, _ := strings.Cut(tag, ".") // "v2.0.0" → "v2"
			if major != "v0" && major != "v1" && !strings.HasSuffix(last, "/"+major) {
				problems = append(problems, "étiquette "+tag+", mais le chemin ne finit pas par /"+major)
			}
		case "replace":
			if strings.HasPrefix(last, "./") || strings.HasPrefix(last, "../") {
				problems = append(problems, "replace local à retirer : "+last)
			}
		}
	}
	return problems
}

func main() {
	bad := "module example.com/tools\n\ngo 1.27\n\nreplace example.com/lib => ../lib\n"
	for _, p := range check(bad, "v2.0.0") {
		fmt.Println("-", p)
	}
	good := "module example.com/tools/v2\n\ngo 1.27\n"
	fmt.Println("problèmes :", len(check(good, "v2.0.0")))
	fmt.Println("problèmes :", len(check("module example.com/tools\n", "v1.4.0")))
}
```

Sortie :

```
- étiquette v2.0.0, mais le chemin ne finit pas par /v2
- replace local à retirer : ../lib
problèmes : 0
problèmes : 0
```

## Bonnes pratiques Go

- `go mod tidy` avant chaque commit ; `go.mod` et `go.sum` versionnés.
- Chemin de module = URL du dépôt, décidé **dès le premier jour**.
- Versions explicites lors d'un `go get` ; relire le diff de `go.mod`.
- Rester en `v0.x` tant que l'API n'est pas stable.
- `go.work` pour le développement multi-modules, jamais `replace` committé.
- `GOPRIVATE` configuré pour les dépôts d'entreprise.
- Limiter les dépendances : chaque `require` est une surface de maintenance et de sécurité.
  La bibliothèque standard Go couvre énormément — c'est un trait de culture du langage.
- `go mod why` avant d'ajouter une dépendance qui semble déjà présente.

Un programme connaît le chemin de son propre module et la version de Go qui l'a compilé : c'est ce que rend `debug.ReadBuildInfo`. Le chemin décidé « dès le premier jour » se retrouve ainsi dans chaque binaire, avec la liste de ses dépendances (vide ici : la bibliothèque standard suffit).

#### Programme complet

```go
package main

import (
	"fmt"
	"runtime/debug"
	"strings"
)

func main() {
	info, ok := debug.ReadBuildInfo()
	if !ok {
		fmt.Println("compilé sans module")
		return
	}
	fmt.Println("module      :", info.Main.Path)
	fmt.Println("compilé par :", strings.HasPrefix(info.GoVersion, "go1."))
	fmt.Println("dépendances :", len(info.Deps))
	for _, d := range info.Deps {
		fmt.Println(" -", d.Path, d.Version)
	}
}
```

Sortie :

```
module      : exemple
compilé par : true
dépendances : 0
```

## Ce que je dois retenir

- Un **module** est l'unité de versionnement ; son nom est le chemin d'import racine.
- `go 1.27` fixe la version du **langage** et, depuis Go 1.21, la version **minimale** de Go requise.
- **`go.sum` garantit l'intégrité**, `go.mod` déclare les versions.
- Semver obligatoire, et **`/v2` dans le chemin** à partir de la version majeure 2.
- **MVS** choisit le maximum des minimums : builds reproductibles, aucune mise à jour implicite.
- `go mod tidy` est la commande du quotidien.
- Une version publiée est **immuable** ; seul `retract` permet de la désavouer.

➡️ [Exercices](exercices.md)
