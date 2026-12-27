# Leçon 1 — L'environnement Go, la structure d'un programme, la chaîne d'outils

## Objectifs

1. Expliquer ce qu'est un **module**, un **package**, et pourquoi `package main` est spécial.
2. Créer un projet Go à partir de rien avec `go mod init`.
3. Utiliser `go run`, `go build`, `go fmt`, `go vet`, `go test` et savoir **à quoi sert chacun**.
4. Lire et écrire un programme Go minimal sans copier-coller.
5. Comprendre pourquoi Go compile vers un **binaire unique** et ce que ça change concrètement.

> **Les programmes complets de cette formation.** Chaque section se termine par un programme qui
> met en œuvre ses notions, suivi de sa **sortie réelle**. Le recopier, **prédire la sortie**, puis
> le lancer et comparer. Certains emploient des éléments étudiés plus tard (ici, `for` et `if`) :
> les lire pour ce qu'ils montrent, sans chercher à tout retenir. Quand un bloc commence par
> `// Fichier : nom`, il faut créer plusieurs fichiers, dans un même répertoire contenant un
> `go.mod`.

## Explication

### Ce qu'est Go, en une phrase honnête

Go est un langage **compilé**, **statiquement typé**, à **ramasse-miettes** (garbage
collector), conçu chez Google en 2007 pour un problème très concret : des programmes
serveurs écrits par de grandes équipes, qui compilent lentement et deviennent illisibles.
La réponse de Go a été le **minimalisme délibéré** : 25 mots-clés, pas d'héritage de
classes, pas d'exceptions, une seule façon de formater le code.

Traduction pour un débutant : **Go est petit**. On peut réellement connaître *tout* le
langage. C'est rare et précieux. En contrepartie, Go fait parfois écrire trois lignes là
où Python en écrit une — c'est un choix assumé, pas un oubli.

> **Notions générales, si elles ne sont pas acquises :**
>
> *Compilé* signifie qu'un programme (le compilateur) traduit le texte source en
> instructions machine **avant** l'exécution, dans un fichier exécutable. Python ou
> JavaScript sont *interprétés* : un programme lit le code et l'exécute au vol, il doit
> donc être installé sur la machine cible. Conséquence pratique énorme : un binaire Go
> compilé se copie sur un serveur nu et fonctionne — **aucun runtime Go à installer**. (Une
> nuance : si cgo est actif, un programme qui utilise le réseau peut dépendre de la
> bibliothèque C du système ; `CGO_ENABLED=0` l'évite, niveau 12.) C'est la raison n°1 pour laquelle Go domine dans les conteneurs et le
> DevOps : Docker, Kubernetes et Terraform sont écrits en Go.
>
> *Statiquement typé* signifie que le type de chaque variable est connu et vérifié à la
> compilation. Une faute de type devient une erreur de compilation, pas un plantage à 3h
> du matin en production.

Le programme suivant **prouve** quatre de ces affirmations au lieu de les énoncer : il compte les
mots-clés du langage avec le paquet officiel `go/token`, affiche la plateforme pour laquelle il a
été compilé, montre une erreur de type refusée à la compilation, et déclenche le ramasse-miettes.

#### Programme complet

```go
package main

import (
	"fmt"
	"go/token"
	"runtime"
)

func main() {
	// Petit : tous les mots-clés du langage, comptés par la bibliothèque officielle.
	n := 0
	for t := token.BREAK; t <= token.VAR; t++ {
		if t.IsKeyword() {
			fmt.Print(t, " ")
			n++
		}
	}
	fmt.Println("\nmots-clés :", n)

	// Compilé : le système et le processeur visés sont fixés dans le binaire.
	fmt.Println("plateforme :", runtime.GOOS, runtime.GOARCH) // ex. linux amd64

	// Statiquement typé : cette ligne est refusée AVANT toute exécution.
	// var age int = "douze"
	// ERREUR : cannot use "douze" (untyped string constant) as int value in variable declaration
	age := 12
	fmt.Printf("type de age : %T\n", age)

	// Ramasse-miettes : la mémoire devenue inutile est récupérée sans intervention.
	var before, after runtime.MemStats
	data := make([]byte, 50_000_000) // environ 50 Mo
	data[0] = 1
	runtime.ReadMemStats(&before)
	data = nil   // plus personne n'utilise ces octets
	runtime.GC() // demandé ici pour la démonstration ; en temps normal, Go s'en charge seul
	runtime.ReadMemStats(&after)
	fmt.Println("50 Mo libérés :", data == nil && before.HeapAlloc-after.HeapAlloc > 49_000_000)
}
```

Sortie :

```
break case chan const continue default defer else fallthrough for func go goto if import interface map package range return select struct switch type var 
mots-clés : 25
type de age : int
50 Mo libérés : true
```

### Les trois unités d'organisation : module, package, fichier

C'est **le** point que les débutants confondent le plus. Fixons-le tout de suite :

```
MODULE   = une unité de versionnement et de dépendances. Un dépôt git, en général.
           Défini par un fichier go.mod à la racine. Son nom est le chemin d'import racine.
           Exemple : github.com/willbrid/golang-dojo

  PACKAGE = un répertoire. Tous les fichiers .go d'un même répertoire appartiennent
            au même package (seule exception : les tests « package xxx_test »,
            niveau 5). C'est l'unité de compilation et de visibilité.
            Exemple : le package « calc » dans le répertoire calc/

    FICHIER = un simple découpage de confort. Aucune importance sémantique : couper un
              package en 1 ou 5 fichiers ne change strictement rien au programme.
```

Retenir la règle la plus contre-intuitive pour qui vient de Java, C# ou Python :
**en Go, le package est le répertoire, pas le fichier**. Deux fichiers du même répertoire
se voient mutuellement sans aucun import ; ils partagent le même espace de noms.

Un même module, deux packages, trois fichiers. `calc/add.go` et `calc/check.go` appartiennent au
même package : le premier appelle `checkSmall`, définie dans le second, **sans import**. `main.go`,
lui, est dans un autre package : il doit importer `calc`, et ne voit que ce qui est exporté.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple.com/unites

go 1.27
```

```go
// Fichier : calc/add.go
// Package calc regroupe des calculs simples.
package calc

// Add est exportée (majuscule) : visible depuis les autres packages.
func Add(a, b int) int {
	return checkSmall(a) + checkSmall(b) // définie dans check.go, même package : aucun import
}
```

```go
// Fichier : calc/check.go
package calc

// checkSmall n'est pas exportée (minuscule) : visible dans tout le package calc, et nulle part ailleurs.
func checkSmall(n int) int {
	if n > 1000 {
		return 1000
	}
	return n
}
```

```go
// Fichier : main.go
package main

import (
	"fmt"

	"exemple.com/unites/calc" // chemin du MODULE + répertoire du PACKAGE
)

func main() {
	fmt.Println(calc.Add(2, 3))
	fmt.Println(calc.Add(5000, 1)) // 5000 est ramené à 1000 par checkSmall
	// fmt.Println(calc.checkSmall(3)) // ERREUR : name checkSmall not exported by package calc
}
```

Sortie :

```
5
1001
```

### `package main` : ce qui rend un programme exécutable

Un package nommé `main` **et** contenant une fonction `func main()` produit un
**exécutable**. Tout autre nom de package produit une **bibliothèque**, qui ne peut pas
être lancée, seulement importée.

Le package d'une bibliothèque peut être compilé et importé, mais pas lancé. La seconde commande
ci-dessous le montre : Go refuse, avec un message explicite.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple.com/prog

go 1.27
```

```go
// Fichier : main.go
// Package main : avec une fonction main, il produit un exécutable.
package main

import (
	"fmt"

	"exemple.com/prog/greet"
)

func main() {
	fmt.Println(greet.Hello("Go"))
	// Quand main se termine, le programme se termine.
}
```

```go
// Fichier : greet/greet.go
// Package greet est une bibliothèque : importable, mais pas exécutable.
package greet

// Hello renvoie une salutation.
func Hello(name string) string { return "Bonjour, " + name + " !" }
```

Sortie :

```
$ go run .
Bonjour, Go !
$ go run ./greet
package exemple.com/prog/greet is not a main package
```

## Exemple

```bash
mkdir -p ~/build/golang-dojo/mes-solutions/niveau-01/lecon-01/hello
cd ~/build/golang-dojo/mes-solutions/niveau-01/lecon-01/hello
go mod init exemple.com/hello
```

`main.go` :

```go
// Package main est le point d'entrée d'un programme exécutable.
package main

import (
	"fmt"
	"os"
)

// greeting construit le message de salutation.
// Elle commence par une minuscule : elle n'est visible que dans ce package.
func greeting(name string) string {
	if name == "" {
		name = "monde"
	}
	return fmt.Sprintf("Bonjour, %s !", name)
}

// main est la fonction appelée automatiquement au démarrage du programme.
func main() {
	// os.Args contient les arguments de la ligne de commande.
	// os.Args[0] est le nom du programme lui-même, d'où le découpage à partir de 1.
	args := os.Args[1:]

	name := ""
	if len(args) > 0 {
		name = args[0]
	}

	fmt.Println(greeting(name))
}
```

```bash
go run .            # → Bonjour, monde !
go run . Willbrid   # → Bonjour, Willbrid !
```

## Explication du code

| Élément | Ce qui se passe et **pourquoi** |
|---|---|
| `package main` | Obligatoire en **première ligne de code** de tout fichier `.go`. Déclare à quel package appartient le fichier. `main` = produis un exécutable. |
| `import ( … )` | Bloc d'imports groupés. `"fmt"` = *format*, entrées/sorties formatées ; `"os"` = accès au système. **Go refuse de compiler si un package importé n'est pas utilisé.** Choix volontaire : les imports morts pourrissent les bases de code. |
| `func greeting(name string) string` | Le **nom vient avant le type** (`name string`, pas `string name`). C'est l'inverse du C/Java, et c'est délibéré : ça se lit de gauche à droite. Le `string` final est le type de retour. |
| `fmt.Sprintf` | Construit une chaîne formatée et la **retourne** (le `S` = *String*). `fmt.Printf` l'écrirait sur la sortie standard. `%s` est un verbe de formatage remplacé par la valeur. |
| `func main()` | Signature imposée : **aucun paramètre, aucune valeur de retour**. On ne reçoit pas `argv` en paramètre comme en C — on lit `os.Args`. Le programme s'arrête quand `main` retourne. |
| `args := os.Args[1:]` | `:=` est la **déclaration courte** : elle déclare la variable *et* déduit son type. Utilisable uniquement dans une fonction. `[1:]` est un **découpage** : « de l'indice 1 (le deuxième élément) jusqu'à la fin ». |
| `len(args)` | Fonction intégrée (*builtin*). Pas de méthode `.length` : `len()` est universelle. |
| minuscule vs majuscule | `greeting` → **non exporté**, invisible hors du package. `Println` → **exporté**. En Go, la casse de la première lettre *est* le modificateur de visibilité : il n'existe pas de mot-clé `public`/`private`. |

### La chaîne d'outils

```bash
go run .                  # compile dans un répertoire temporaire ET exécute. Pour itérer vite.
go build                  # compile et produit un binaire dans le répertoire courant.
go build -o bin/hello .   # …à l'emplacement choisi.
go fmt ./...              # reformate selon LE style Go officiel. Non négociable.
go vet ./...              # analyse statique : bugs probables que le compilateur laisse passer.
go test ./...             # exécute les tests (niveau 5).
go doc fmt.Sprintf        # documentation dans le terminal.
go mod tidy               # synchronise go.mod avec les imports réellement utilisés.
```

`./...` signifie « ce répertoire **et tous ses sous-répertoires** ». On le tape des milliers de fois.

**`go fmt`** applique `gofmt`, le formateur officiel, qui n'a **aucune option de style**.
Pas de débat tabulations/espaces (c'est tabulations), pas de débat sur les accolades.
C'est l'une des meilleures décisions de Go : la communauté entière écrit du code
visuellement identique. Configurer l'éditeur pour formater à chaque sauvegarde, et ne
plus jamais réfléchir à la mise en forme.

**`go vet`** est différent du compilateur : il détecte du code *qui compile mais qui est
probablement faux*. Exemple classique : `fmt.Printf("%d", "texte")` compile parfaitement
mais est absurde ; `go vet` le signale. Depuis **Go 1.27**, `go test` lance en plus la
vérification `stdversion` par défaut : elle détecte l'usage d'une API plus récente que la
version Go déclarée dans `go.mod`.

Le même petit programme, passé par les commandes principales. `gofmt -l` liste les fichiers mal
formatés (ici aucun, donc rien ne s'affiche) ; `go vet` trouve l'erreur que `go build` accepte.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple.com/outils

go 1.27
```

```go
// Fichier : main.go
package main

import "fmt"

func main() {
	count := 3
	fmt.Printf("juste : %d fichiers\n", count)
	fmt.Printf("faux  : %d fichiers\n", "trois") // compile, mais %d attend un entier
}
```

Une session complète :

```
$ gofmt -l .
$ go build -o bin/outils .
$ ./bin/outils
juste : 3 fichiers
faux  : %!d(string=trois) fichiers
$ go vet ./...
main.go:8:22: fmt.Printf format %d has arg "trois" of wrong type string
$ go doc fmt.Sprintf
package fmt // import "fmt"

func Sprintf(format string, a ...any) string
    Sprintf formats according to a format specifier and returns the resulting
    string.
```

### Le fichier `go.mod`

```
module exemple.com/hello

go 1.27
```

- La valeur que `go mod init` écrit sur la ligne `go` dépend du Go installé : il peut s'agir de
  la version complète (`go 1.27.5`), et Go 1.26 écrit même `go 1.25.0`, une version plus
  ancienne que la sienne. Pour fixer celle de cette formation : `go mod edit -go=1.27`.
- La ligne `module` définit le **chemin d'import racine**. Convention : l'URL du dépôt
  sans `https://`. Elle n'a pas besoin d'exister réellement tant que le module n'est pas
  publié, mais autant prendre l'habitude.
- La ligne `go 1.27` n'est **pas** « la version qui compile ». C'est la version du
  **langage** demandée : elle active les fonctionnalités de 1.27 et sert de contrat de
  compatibilité. Un Go 1.28 compilera ce module en respectant la sémantique 1.27.
  Depuis Go 1.21, c'est aussi la version **minimale** requise : une chaîne d'outils plus
  ancienne refuse de compiler le module (ou télécharge une version suffisante).

Un binaire Go garde la trace du module qui l'a produit. Ce programme relit son propre `go.mod`
compilé, et montre la différence entre la version du **langage** (`go 1.27` dans `go.mod`) et celle
du **compilateur** (celle qui est installée).

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple.com/hello

go 1.27
```

```go
// Fichier : main.go
package main

import (
	"fmt"
	"runtime/debug"
)

func main() {
	info, ok := debug.ReadBuildInfo()
	if !ok {
		fmt.Println("informations de compilation absentes")
		return
	}
	fmt.Println("module      :", info.Main.Path) // la ligne « module » de go.mod
	fmt.Println("package     :", info.Path)      // le package main compilé
	fmt.Println("compilateur :", info.GoVersion) // la version installée, pas la ligne « go »
	fmt.Println("dépendances :", len(info.Deps)) // aucune : seulement la bibliothèque standard

	// La ligne « go 1.27 » décide des fonctionnalités autorisées. Avec « go 1.21 », cette boucle
	// serait refusée : cannot range over 3 (untyped int constant): requires go1.22 or later
	for i := range 3 {
		fmt.Print(i, " ")
	}
	fmt.Println()
}
```

Sortie :

```
module      : exemple.com/hello
package     : exemple.com/hello
compilateur : go1.27.5
dépendances : 0
0 1 2
```

## Erreurs fréquentes

1. **Lancer `go build` ou `go run .` sans `go.mod`** → `go: go.mod file not found in current directory or any parent directory`. (`go run main.go`, avec un nom de fichier, fonctionne.) Réflexe : toujours `go mod init <chemin>` d'abord.
2. **Importer un package sans l'utiliser** → `"os" imported and not used`. Ce n'est pas un avertissement, c'est une **erreur bloquante**. Idem pour une variable locale déclarée et jamais lue.
3. **Croire que `go run .` laisse un binaire dans le répertoire.** Non : il compile hors du répertoire courant et exécute le résultat (conservé dans le cache de compilation depuis Go 1.24, pour accélérer les relances). C'est `go build` qui produit un fichier.
4. **Mettre l'accolade ouvrante à la ligne suivante :**
   ```go
   func main()
   {          // ← ERREUR DE COMPILATION, pas un choix de style
   ```
   Go insère automatiquement des points-virgules en fin de ligne. `func main()` seul sur sa
   ligne devient `func main();`. L'accolade **doit** rester sur la même ligne. C'est la
   conséquence directe d'une règle du langage, pas une lubie du formateur.
5. **Nommer un répertoire `hello` et le package `salut`.** Autorisé, mais déroutant : par convention le nom du package est celui du répertoire.
6. **Prendre `os.Args[0]` pour le premier argument.** C'est le chemin du programme.

Chaque ligne en commentaire reproduit une des erreurs ci-dessus : la décommenter pour lire le
message du compilateur.

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	// "strings" // ERREUR 2 : "strings" imported and not used
)

func main() { // erreur n° 4 si l'accolade passe à la ligne : unexpected semicolon or newline before {
	// unused := 5 // ERREUR 2 : declared and not used: unused

	// Erreur n° 6 : os.Args[0] est le programme, pas le premier argument.
	fmt.Println("arguments :", len(os.Args)-1)
	if len(os.Args) > 1 { // sans ce test, os.Args[1] paniquerait quand il n'y a pas d'argument
		fmt.Println("premier   :", os.Args[1])
	}
}
```

Sortie :

```
$ go run . rouge vert
arguments : 2
premier   : rouge
```

## Bonnes pratiques Go

- **Formater à la sauvegarde**, toujours. Du code non formaté est rejeté en revue.
- Lancer `go vet ./...` avant chaque commit. Coût : deux secondes.
- Noms **courts** et sans redondance : `name` et non `nameString`, `buf` et non
  `theBufferForReading`. Plus la portée d'une variable est courte, plus son nom peut
  l'être. `i` dans une boucle de trois lignes est parfait ; `i` en variable globale est une faute.
- Style Go : `camelCase` pour le non exporté, `PascalCase` pour l'exporté.
  **Jamais de `snake_case`** pour les identifiants Go.
- Un commentaire de documentation commence par le nom de l'élément documenté :
  `// greeting construit …`. C'est ce que `go doc` affiche.

Le programme applique ces règles, puis `go doc` montre à quoi servent les commentaires de
documentation (`-u` inclut les éléments non exportés).

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple.com/price

go 1.27
```

```go
// Fichier : main.go
// La commande price affiche un prix toutes taxes comprises.
package main

import "fmt"

// VATRate est le taux de TVA, en pourcentage. Exportée : PascalCase.
const VATRate = 20

// withTax renvoie le prix TTC en centimes. Non exportée : camelCase, jamais with_tax.
func withTax(cents int) int {
	return cents + cents*VATRate/100
}

func main() {
	for i := range 3 { // portée de trois lignes : un nom d'une lettre suffit
		cents := (i + 1) * 1000
		fmt.Println(cents, "->", withTax(cents))
	}
}
```

Sortie :

```
$ go run .
1000 -> 1200
2000 -> 2400
3000 -> 3600
$ go doc -u -all .
La commande price affiche un prix toutes taxes comprises.

CONSTANTS

const VATRate = 20
    VATRate est le taux de TVA, en pourcentage. Exportée : PascalCase.


FUNCTIONS

func main()
func withTax(cents int) int
    withTax renvoie le prix TTC en centimes. Non exportée : camelCase, jamais
    with_tax.
```

## Ce que je dois retenir

- **Module** (`go.mod`, dépendances) ⊃ **package** (un répertoire, visibilité) ⊃ **fichier** (confort de lecture).
- `package main` + `func main()` = exécutable. Tout le reste = bibliothèque.
- **La casse de la première lettre définit la visibilité.** Majuscule = exporté.
- Un import ou une variable locale inutilisé = **erreur de compilation**, pas un avertissement.
- `gofmt` n'a pas d'options : le style Go n'est pas un sujet de débat.
- Go compile vers un **binaire autonome** : pas de runtime à déployer.
- Séparer **le calcul** de **l'affichage** : c'est la base de la testabilité.

➡️ [Exercices](exercices.md)
