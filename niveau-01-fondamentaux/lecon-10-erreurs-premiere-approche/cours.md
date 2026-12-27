# Leçon 10 — Les erreurs, première approche

## Objectifs

1. Comprendre que `error` est une **valeur ordinaire**, pas un mécanisme spécial.
2. Créer, retourner et traiter une erreur correctement.
3. Rédiger des messages d'erreur conformes aux conventions Go.
4. Savoir quand ignorer une erreur — et comment le dire explicitement.

*(L'enveloppement avec `%w`, `errors.Is`, `errors.As` et les erreurs typées seront
approfondis au niveau 2. Cette leçon pose les fondations.)*

## Explication

### `error` est une interface, donc une valeur

```go
type error interface {
	Error() string
}
```

C'est **toute** la définition, dans le paquet `builtin`. Une erreur en Go n'est pas un
mécanisme de contrôle de flux : c'est une valeur qu'on retourne, qu'on compare, qu'on
stocke dans un slice, qu'on passe en paramètre.

La zéro-valeur d'une interface est `nil` : **`nil` signifie « pas d'erreur »**. D'où
l'omniprésence de `if err != nil`.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"strconv"
)

func main() {
	var err error // zéro-valeur
	fmt.Println(err == nil, err)

	err = errors.New("disque plein")
	fmt.Println(err == nil, err)
	fmt.Println(err.Error() == "disque plein") // l'unique méthode : le texte
	fmt.Printf("%T\n", err)                    // le type concret caché derrière l'interface

	// Une valeur ordinaire : on peut l'accumuler et continuer.
	var problems []error
	for _, s := range []string{"1", "deux", "3", "quatre"} {
		if _, err := strconv.Atoi(s); err != nil {
			problems = append(problems, err)
		}
	}
	fmt.Println(len(problems), "problèmes")
	for _, p := range problems {
		fmt.Println(" -", p)
	}
}
```

Sortie :

```
true <nil>
false disque plein
true
*errors.errorString
2 problèmes
 - strconv.Atoi: parsing "deux": invalid syntax
 - strconv.Atoi: parsing "quatre": invalid syntax
```

### Créer une erreur

```go
errors.New("fichier introuvable")                       // message fixe
fmt.Errorf("fichier %q introuvable", name)              // message formaté
fmt.Errorf("lecture de %s : %w", name, err)             // enveloppe une erreur existante
```

`errors.New` pour un message constant, `fmt.Errorf` dès qu'il faut du contexte. Le verbe
`%w` (*wrap*) conserve l'erreur d'origine pour permettre `errors.Is`/`errors.As` plus tard ;
`%v` la transforme en simple texte et perd cette information. **Utiliser `%w` par défaut**
quand on relaie une erreur reçue.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

var errFull = errors.New("disque plein")

func main() {
	name := "notes de 2026.txt"
	fmt.Println(errors.New("fichier introuvable"))
	fmt.Println(fmt.Errorf("fichier %q introuvable", name))

	// %w et %v : même texte, mais seul %w garde l'erreur d'origine.
	wrapped := fmt.Errorf("écriture de %q : %w", name, errFull)
	flat := fmt.Errorf("écriture de %q : %v", name, errFull)
	fmt.Println(wrapped)
	fmt.Println("même texte :", wrapped.Error() == flat.Error())
	fmt.Println(errors.Is(wrapped, errFull), errors.Is(flat, errFull))

	// Deux erreurs de même texte sont distinctes : errors.New crée une valeur nouvelle.
	fmt.Println(errors.New("x") == errors.New("x"))
}
```

Sortie :

```
fichier introuvable
fichier "notes de 2026.txt" introuvable
écriture de "notes de 2026.txt" : disque plein
même texte : true
true false
false
```

### Le contrat de retour

```go
func ReadConfig(path string) (*Config, error) {
	data, err := os.ReadFile(path)
	if err != nil {
		return nil, fmt.Errorf("lecture de %s : %w", path, err)
	}
	cfg, err := parse(data)
	if err != nil {
		return nil, fmt.Errorf("analyse de %s : %w", path, err)
	}
	return cfg, nil
}
```

Deux règles que tout le monde en Go respecte :

1. **`error` est le dernier résultat.**
2. **Si `err != nil`, les autres résultats ne doivent pas être utilisés.** Retourner la
   zéro-valeur (`nil`, `0`, `""`) pour les accompagner. Certaines fonctions de la stdlib
   dérogent avec un contrat explicite — `io.Reader.Read` peut retourner `n > 0` **et** une
   erreur — mais c'est documenté, et c'est l'exception.

Côté appelant :

```go
cfg, err := ReadConfig("app.yaml")
if err != nil {
	return err                          // relayer, éventuellement en ajoutant du contexte
}
// à partir d'ici, cfg est valide
```

Le traitement de l'erreur se fait **immédiatement** après l'appel. Pas de bloc de nettoyage
groupé à la fin, pas d'erreur mise de côté « pour plus tard ».

Le `*Config` de l'extrait est un pointeur vers une struct, deux notions du niveau 2. Le programme
suit le même contrat avec un simple `int` : il lit un numéro de port dans un fichier.

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"strconv"
	"strings"
)

// ReadPort lit un numéro de port dans le fichier path.
func ReadPort(path string) (int, error) {
	data, err := os.ReadFile(path)
	if err != nil {
		return 0, fmt.Errorf("lecture du port : %w", err) // err contient déjà le chemin
	}
	port, err := strconv.Atoi(strings.TrimSpace(string(data)))
	if err != nil {
		return 0, fmt.Errorf("analyse de %s : %w", path, err)
	}
	return port, nil
}

func main() {
	// Préparation : deux fichiers dans le dossier courant
	for name, content := range map[string]string{"ok.txt": "8080\n", "bad.txt": "80a\n"} {
		if err := os.WriteFile(name, []byte(content), 0o644); err != nil {
			fmt.Fprintln(os.Stderr, err)
			os.Exit(1)
		}
	}

	for _, path := range []string{"ok.txt", "bad.txt", "absent.txt"} {
		port, err := ReadPort(path)
		if err != nil {
			fmt.Println("refusé :", err)
			continue // port n'est pas utilisé
		}
		fmt.Println("port   :", port)
	}

	_ = os.Remove("ok.txt") // nettoyage : un échec serait sans conséquence
	_ = os.Remove("bad.txt")
}
```

Sortie :

```
port   : 8080
refusé : analyse de bad.txt : strconv.Atoi: parsing "80a": invalid syntax
refusé : lecture du port : open absent.txt: no such file or directory
```

### Conventions de rédaction des messages

Les *Go Code Review Comments* officiels sont explicites :

```go
// BON
errors.New("connexion refusée")
fmt.Errorf("ouverture de %q : %w", path, err)

// MAUVAIS
errors.New("Connexion refusée.")   // majuscule + point final
errors.New("erreur : échec")       // le mot « erreur » est redondant
fmt.Errorf("failed to open file")  // pas de contexte : quel fichier ?
```

Règles (la première vient des *Code Review Comments* ; les suivantes sont des usages
répandus) :
- **Pas de majuscule initiale, pas de ponctuation finale.** Parce que les messages
  s'emboîtent : `lecture de config : ouverture de app.yaml : no such file or directory`.
  Une majuscule au milieu de cette chaîne serait absurde.
- **Ne jamais écrire « erreur » ou « échec »** dans le message : le fait que ce soit une
  erreur est déjà porté par le type.
- **Ajouter du contexte que l'appelant n'a pas** : le nom du fichier, l'identifiant, l'URL.
  `%q` pour les chaînes, il montre les espaces invisibles.
- Un message d'erreur bien construit décrit une **chaîne d'opérations**, du plus général au
  plus précis, chaque niveau ajoutant ce qu'il sait.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

func connect(good bool) error {
	if good {
		return errors.New("connexion refusée")
	}
	return errors.New("Erreur : Connexion refusée.")
}

func load(host string, good bool) error {
	if err := connect(good); err != nil {
		if good {
			return fmt.Errorf("joindre %q : %w", host, err)
		}
		return fmt.Errorf("Erreur de chargement : %w", err)
	}
	return nil
}

func main() {
	for _, good := range []bool{false, true} {
		if err := load("db.local ", good); err != nil { // l'espace finale est l'anomalie à trouver
			fmt.Println(fmt.Errorf("démarrage : %w", err))
		}
	}
}
```

Sortie :

```
démarrage : Erreur de chargement : Erreur : Connexion refusée.
démarrage : joindre "db.local " : connexion refusée
```

### Comparer des erreurs : `errors.Is` plutôt que `==`

Certaines erreurs sont des **sentinelles**, des valeurs exportées comparables :

```go
var ErrNotFound = errors.New("introuvable")   // convention : préfixe Err

if errors.Is(err, os.ErrNotExist) {
	// le fichier n'existe pas
}
```

`errors.Is` déballe la chaîne des `%w`, alors que `err == ErrNotFound` échoue dès que
l'erreur a été enveloppée une fois. **Toujours `errors.Is`** — c'est le sujet du niveau 2,
mais autant prendre le bon réflexe tout de suite.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"os"
)

// ErrNotFound est retournée quand la clé n'existe pas.
var ErrNotFound = errors.New("introuvable")

func get(m map[string]string, key string) (string, error) {
	v, ok := m[key]
	if !ok {
		return "", fmt.Errorf("clé %q : %w", key, ErrNotFound)
	}
	return v, nil
}

func main() {
	_, err := get(map[string]string{"a": "1"}, "b")
	fmt.Println(err)
	fmt.Println(err == ErrNotFound, errors.Is(err, ErrNotFound))

	// Même les erreurs de la bibliothèque standard sont enveloppées.
	_, err = os.Open("absent.txt")
	fmt.Println(err == os.ErrNotExist, errors.Is(err, os.ErrNotExist))

	fmt.Println(errors.Is(nil, ErrNotFound)) // pas d'erreur : jamais vrai
}
```

Sortie :

```
clé "b" : introuvable
false true
false true
false
```

### Ignorer une erreur : explicitement, ou pas du tout

```go
_ = os.Remove(tmpFile)      // délibéré : l'échec du nettoyage n'a pas d'importance ici
os.Remove(tmpFile)          // paresseux : le lecteur ne sait pas si c'est voulu
```

Les linters (`errcheck`, inclus dans `golangci-lint`) signalent les erreurs non traitées.
Le `_ =` explicite dit « j'ai vu, j'assume », et mérite souvent un commentaire d'une ligne.

Une erreur particulièrement traître :

```go
f, _ := os.Create(path)
defer f.Close()             // l'erreur de Close est perdue
```

Sur un fichier en écriture, `Close` peut échouer (disque plein, quota) et l'écriture est
alors **incomplète sans que personne ne le sache**. Traiter l'erreur de `Close` en écriture
est un critère « prêt pour la production ». La technique propre passe par `defer` et un
résultat nommé — niveau 2.

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
)

// save écrit text dans path et signale aussi un échec de Close.
func save(path, text string) error {
	f, err := os.Create(path)
	if err != nil {
		return err // contient déjà l'opération et le chemin
	}
	if _, err := f.WriteString(text); err != nil {
		_ = f.Close() // on a déjà une erreur plus utile à remonter
		return err
	}
	return f.Close() // en écriture, l'erreur de Close compte
}

func main() {
	fmt.Println("save :", save("note.txt", "bonjour\n"))
	fmt.Println("save :", save("dossier/absent/note.txt", "bonjour\n"))

	// Fermer deux fois : Close retourne bien une erreur, que « f.Close() » seul cacherait.
	f, err := os.Open("note.txt")
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println("1er Close :", f.Close())
	fmt.Println("2e Close  :", f.Close())

	_ = os.Remove("note.txt") // délibéré : fichier d'essai
}
```

Sortie :

```
save : <nil>
save : open dossier/absent/note.txt: no such file or directory
1er Close : <nil>
2e Close  : close note.txt: file already closed
```

### `panic` n'est pas une erreur

```go
panic("quelque chose de terrible")
```

`panic` interrompt le programme. Il est réservé à ce qui **ne peut pas arriver** : un
invariant violé, un bug de programmation. Une erreur d'entrée/sortie, une entrée utilisateur
invalide, un réseau coupé ne sont **jamais** des cas de `panic` — ce sont des situations
normales du monde réel, à retourner comme `error`.

Règle de niveau 1 : **aucun `panic` dans le code écrit**. On verra les rares exceptions au niveau 2.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"strconv"
)

// parseAge reçoit une entrée d'utilisateur : une valeur invalide est normale, donc une erreur.
func parseAge(s string) (int, error) {
	n, err := strconv.Atoi(s)
	if err != nil {
		return 0, err
	}
	if n < 0 {
		return 0, errors.New("âge négatif")
	}
	return n, nil
}

func main() {
	if _, err := parseAge("-3"); err != nil {
		fmt.Println("refusé, et le programme continue :", err)
	}

	// Le runtime, lui, panique sur un bug : ici, un indice hors limites.
	days := []string{"lundi", "mardi"}
	i := 7
	fmt.Println(days[i])
	fmt.Println("jamais affiché")
}
```

Sortie :

```
refusé, et le programme continue : âge négatif
panic: runtime error: index out of range [7] with length 2

goroutine 1 [running]:
main.main()
	…/main.go:29 +0x7d
```

### Le compromis, honnêtement

Le style Go est verbeux : on écrit beaucoup de `if err != nil`. Les critiques sont légitimes,
et plusieurs propositions d'amélioration ont été rejetées par l'équipe Go. Ce qu'on gagne en
échange :

- Aucun chemin d'exécution invisible : pas de saut sur cinq niveaux de pile.
- La gestion d'erreur est **du code ordinaire**, testable et lisible.
- Une signature dit toujours si une fonction peut échouer.

Ce n'est pas « mieux » dans l'absolu : c'est un compromis différent de celui des exceptions.
Savoir l'expliquer, c'est comprendre Go.

#### Programme complet

```go
package main

import (
	"fmt"
	"strconv"
	"strings"
)

// parseRect lit « largeur x hauteur ». Chaque étape qui peut échouer se voit dans le code.
func parseRect(s string) (w, h int, err error) {
	left, right, found := strings.Cut(s, "x")
	if !found {
		return 0, 0, fmt.Errorf("séparateur x absent de %q", s)
	}
	w, err = strconv.Atoi(strings.TrimSpace(left))
	if err != nil {
		return 0, 0, fmt.Errorf("largeur : %w", err)
	}
	h, err = strconv.Atoi(strings.TrimSpace(right))
	if err != nil {
		return 0, 0, fmt.Errorf("hauteur : %w", err)
	}
	return w, h, nil
}

func main() {
	// Chaque chemin d'échec se vérifie comme n'importe quel résultat.
	for _, s := range []string{"3 x 4", "34", "a x 4", "3 x"} {
		w, h, err := parseRect(s)
		fmt.Printf("%-8q %d %d %v\n", s, w, h, err)
	}
}
```

Sortie :

```
"3 x 4"  3 4 <nil>
"34"     0 0 séparateur x absent de "34"
"a x 4"  0 0 largeur : strconv.Atoi: parsing "a": invalid syntax
"3 x"    0 0 hauteur : strconv.Atoi: parsing "": invalid syntax
```

## Exemple

```go
package main

import (
	"errors"
	"fmt"
	"os"
	"strconv"
	"strings"
)

// ErrEmptyInput signale une entrée vide. Sentinelle exportée : les appelants
// peuvent la reconnaître avec errors.Is.
var ErrEmptyInput = errors.New("entrée vide")

// ParseAges convertit une liste « 30,25,40 » en []int.
// En cas de valeur invalide, elle retourne une erreur décrivant la position fautive.
func ParseAges(input string) ([]int, error) {
	if strings.TrimSpace(input) == "" {
		return nil, ErrEmptyInput
	}

	parts := strings.Split(input, ",")
	ages := make([]int, 0, len(parts))

	for i, p := range parts {
		n, err := strconv.Atoi(strings.TrimSpace(p))
		if err != nil {
			// %w conserve l'erreur de strconv ; le contexte dit OÙ ça a échoué.
			return nil, fmt.Errorf("champ %d (%q) : %w", i+1, p, err)
		}
		if n < 0 || n > 150 {
			return nil, fmt.Errorf("champ %d : âge %d hors bornes [0,150]", i+1, n)
		}
		ages = append(ages, n)
	}
	return ages, nil
}

func main() {
	inputs := []string{"30, 25, 40", "", "30,abc,40", "30,200"}

	for _, in := range inputs {
		ages, err := ParseAges(in)
		switch {
		case errors.Is(err, ErrEmptyInput):
			fmt.Fprintf(os.Stderr, "%-14q ignoré : %v\n", in, err)
		case err != nil:
			fmt.Fprintf(os.Stderr, "%-14q refusé : %v\n", in, err)
		default:
			fmt.Printf("%-14q → %v\n", in, ages)
		}
	}
}
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `var ErrEmptyInput = errors.New(…)` | Sentinelle : préfixe `Err`, déclarée au niveau du package, exportée pour que les appelants la testent. |
| `return nil, ErrEmptyInput` | Le premier résultat est la zéro-valeur : rien d'exploitable quand l'erreur est non nulle. |
| `fmt.Errorf("champ %d (%q) : %w", …)` | Contexte que l'appelant n'a pas (la position, la valeur brute) **plus** l'erreur d'origine. Message final : `champ 2 ("abc") : strconv.Atoi: parsing "abc": invalid syntax`. |
| Hors bornes sans `%w` | Ici il n'y a aucune erreur sous-jacente à envelopper : `fmt.Errorf` sans `%w` est correct. |
| `errors.Is(err, ErrEmptyInput)` | Fonctionne même si l'erreur avait été enveloppée plus haut. `err == ErrEmptyInput` casserait. |
| `switch { case … }` | Un switch sans expression pour discriminer les cas d'erreur — plus lisible qu'une cascade de `if`. |
| `fmt.Fprintf(os.Stderr, …)` | Les erreurs vont sur la sortie d'erreur, les résultats sur la sortie standard. Exigence « production ». |

## Erreurs fréquentes

1. **Ignorer une erreur sans le dire** : `f()` au lieu de `_ = f()` ou d'un vrai traitement.
2. **Message avec majuscule et point final** : casse la lisibilité des messages emboîtés.
3. **Écrire « erreur : » dans le message** : redondant.
4. **`%v` au lieu de `%w`** quand on relaie : la chaîne d'erreurs est rompue, `errors.Is` ne fonctionne plus.
5. **Utiliser les autres résultats alors que `err != nil`.**
6. **Comparer avec `==` au lieu d'`errors.Is`.**
7. **`panic` sur une erreur d'entrée/sortie ou d'utilisateur.**
8. **Ne pas ajouter de contexte** : relayer `err` tel quel sur dix niveaux produit `no such file or directory` sans dire quel fichier.
9. **Envelopper deux fois la même information** : `fmt.Errorf("erreur de lecture : lecture de %s : %w", …)`. Chaque niveau ajoute **une** information nouvelle.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"os"
	"strconv"
)

func relay(path string) error { // 8. sans contexte
	_, err := strconv.Atoi("abc")
	return err
}

func relayWithContext(path string) error {
	_, err := strconv.Atoi("abc")
	if err != nil {
		return fmt.Errorf("%s, ligne 1 : %w", path, err)
	}
	return nil
}

func main() {
	// 5. Un résultat inutilisable qui a l'air valable
	n, err := strconv.Atoi("99999999999999999999")
	fmt.Println(n) // un nombre plausible… mais faux
	fmt.Println(err)

	// 8. Avec ou sans contexte
	fmt.Println(relay("ages.txt"))
	fmt.Println(relayWithContext("ages.txt"))

	// 4 et 6. %v et == rompent la reconnaissance
	_, err = os.ReadFile("absent.txt")
	fmt.Println(errors.Is(fmt.Errorf("lecture : %v", err), os.ErrNotExist))
	fmt.Println(errors.Is(fmt.Errorf("lecture : %w", err), os.ErrNotExist))
}
```

Sortie :

```
9223372036854775807
strconv.Atoi: parsing "99999999999999999999": value out of range
strconv.Atoi: parsing "abc": invalid syntax
ages.txt, ligne 1 : strconv.Atoi: parsing "abc": invalid syntax
false
true
```

## Bonnes pratiques Go

- Traiter l'erreur **immédiatement** après l'appel ; ne jamais la reporter.
- Ajouter du contexte à chaque niveau, **une seule information** par niveau.
- `errors.New` pour un message fixe, `fmt.Errorf` avec `%w` pour relayer.
- Sentinelles nommées `ErrXxx`, déclarées en `var` au niveau du package.
- Messages en minuscule, sans ponctuation finale, sans le mot « erreur ».
- `_ =` explicite pour une erreur volontairement ignorée, avec un commentaire si ce n'est pas évident.
- Erreurs sur `os.Stderr`, résultats sur `os.Stdout`, code de sortie non nul en cas d'échec.
- Pas de `panic` dans du code de bibliothèque. Jamais.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"os"
	"strconv"
)

// ErrOutOfRange est retournée quand une note sort de [0,20].
var ErrOutOfRange = errors.New("hors de [0,20]")

// ParseGrade convertit s en note.
func ParseGrade(s string) (int, error) {
	n, err := strconv.Atoi(s)
	if err != nil {
		return 0, fmt.Errorf("note : %w", err)
	}
	if n < 0 || n > 20 {
		return 0, fmt.Errorf("note %d : %w", n, ErrOutOfRange)
	}
	return n, nil
}

// run regroupe la logique ; main ne fait que décider du code de sortie.
func run(args []string) error {
	for _, a := range args {
		n, err := ParseGrade(a)
		if errors.Is(err, ErrOutOfRange) {
			fmt.Println("ignorée :", err) // cas prévu : on continue
			continue
		}
		if err != nil {
			return err // cas imprévu : on remonte
		}
		fmt.Println("note :", n)
	}
	return nil
}

func main() {
	if err := run([]string{"12", "42", "x", "15"}); err != nil {
		fmt.Fprintln(os.Stderr, "grades :", err)
		os.Exit(1)
	}
}
```

Sortie :

```
note : 12
ignorée : note 42 : hors de [0,20]
grades : note : strconv.Atoi: parsing "x": invalid syntax
```

## Ce que je dois retenir

- `error` est une **interface à une méthode** ; `nil` signifie « pas d'erreur ».
- `error` est **toujours le dernier résultat** ; si elle est non nulle, ignorer les autres.
- `%w` enveloppe et préserve la chaîne, `%v` l'aplatit.
- Messages : **minuscule, sans point final, avec du contexte utile**.
- `errors.Is` plutôt que `==`.
- Ignorer une erreur se fait **explicitement** avec `_ =`.
- `panic` est réservé aux bugs de programmation, pas aux conditions d'exécution.

➡️ [Exercices](exercices.md)
