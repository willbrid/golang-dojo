# Leçon 7 — `defer`, `panic` et `recover`

## Objectifs

1. Maîtriser `defer` : ordre d'exécution, moment d'évaluation des arguments, pièges en boucle.
2. Utiliser `defer` avec des **résultats nommés** pour enrichir une erreur ou fermer proprement.
3. Comprendre ce qu'est réellement une `panic` et pourquoi on ne s'en sert presque jamais.
4. Savoir où `recover` est légitime — et où il ne l'est pas.

## Explication

### `defer` : exécuter à la sortie de la fonction

```go
func read(path string) error {
	f, err := os.Open(path)
	if err != nil {
		return err
	}
	defer f.Close()      // exécuté quoi qu'il arrive à la sortie de read
	// … cent lignes, dix return possibles …
	return nil
}
```

`defer` planifie un appel pour la **sortie de la fonction englobante** — pas la fin du bloc,
pas la fin de la boucle. Il s'exécute :
- après un `return`, quel qu'il soit ;
- après une `panic`, pendant le déroulement de la pile ;
- **jamais** après `os.Exit`, qui termine le processus immédiatement.

L'intérêt est de placer la libération **juste après** l'acquisition : on ne peut plus oublier
un chemin de sortie.

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
)

func check(n int) string {
	defer fmt.Println("  sortie de check", n) // une seule ligne pour tous les return
	if n < 0 {
		return "négatif"
	}
	{
		defer fmt.Println("  planifié dans un bloc, exécuté à la fin de la FONCTION")
	}
	fmt.Println("  corps terminé")
	return "ok"
}

func crash() {
	defer func() { fmt.Println("  rattrapé :", recover()) }()
	defer fmt.Println("  exécuté malgré la panique")
	panic("bug")
}

func main() {
	fmt.Println(check(-1))
	fmt.Println(check(1))
	crash()

	defer fmt.Println("jamais affiché : os.Exit n'attend pas les defer")
	os.Exit(3)
}
```

Sortie :

```
  sortie de check -1
négatif
  corps terminé
  planifié dans un bloc, exécuté à la fin de la FONCTION
  sortie de check 1
ok
  exécuté malgré la panique
  rattrapé : bug
```

### Trois règles à connaître par cœur

**1. Ordre LIFO — dernier planifié, premier exécuté.**
```go
for i := range 3 {
	defer fmt.Print(i)
}
// affiche 210
```
C'est ce qu'on veut : les ressources se libèrent dans l'ordre inverse de leur acquisition.

**2. Les arguments sont évalués **immédiatement**, l'appel est différé.**
```go
x := 1
defer fmt.Println("valeur :", x)   // capture 1 MAINTENANT
x = 2
// affiche « valeur : 1 »
```
Pour capturer la valeur finale, il faut une closure :
```go
defer func() { fmt.Println("valeur :", x) }()   // affiche 2
```
La différence est subtile et compte réellement — c'est le piège n°1 de `defer`.

**3. Le récepteur d'une méthode est évalué immédiatement lui aussi.**
```go
defer mu.Unlock()   // mu évalué maintenant : correct
```

#### Programme complet

```go
package main

import "fmt"

type Door struct{ name string }

func (d Door) Close()     { fmt.Println("fermeture :", d.name) }
func (d *Door) ClosePtr() { fmt.Println("fermeture (pointeur) :", d.name) }

func trace(name string) string { fmt.Println("entrée :", name); return name }
func done(name string)         { fmt.Println("sortie :", name) }

func main() {
	// 1. LIFO
	for i := range 3 {
		defer fmt.Println("defer", i)
	}

	// 2. Arguments évalués tout de suite ; closure lue à la sortie
	x := 1
	defer fmt.Println("argument :", x)
	defer func() { fmt.Println("closure  :", x) }()
	x = 2

	// 3. Le récepteur aussi : copie de la valeur, ou copie du pointeur
	d := Door{"entrée"}
	defer d.Close()
	defer d.ClosePtr()
	d.name = "garage"

	// Conséquence utile : trace s'exécute maintenant, done à la sortie.
	defer done(trace("main"))
	fmt.Println("fin du corps")
}
```

Sortie :

```
entrée : main
fin du corps
sortie : main
fermeture (pointeur) : garage
fermeture : entrée
closure  : 2
argument : 1
defer 2
defer 1
defer 0
```

### `defer` en boucle : le piège

```go
// FUITE : les fichiers ne se ferment qu'à la sortie de la FONCTION
for _, path := range paths {
	f, err := os.Open(path)
	if err != nil { continue }
	defer f.Close()          // 10 000 fichiers ouverts simultanément
	process(f)
}
```

Sur dix mille fichiers, on épuise les descripteurs du processus. Deux corrections :

```go
// A : extraire le corps dans une fonction
for _, path := range paths {
	if err := processFile(path); err != nil { … }   // defer à l'intérieur
}

// B : fonction anonyme immédiate
for _, path := range paths {
	func() {
		f, err := os.Open(path)
		if err != nil { return }
		defer f.Close()
		process(f)
	}()
}
```

La version A est préférable : la fonction est nommée, testable, et la boucle reste lisible.

Pour compter les ressources ouvertes en même temps sans épuiser celles du système, le programme
utilise un faux fichier.

#### Programme complet

```go
package main

import "fmt"

var open, peak int

type file struct{}

func openFile() *file  { open++; peak = max(peak, open); return &file{} }
func (f *file) Close() { open-- }

func leaky(n int) {
	for range n {
		f := openFile()
		defer f.Close() // tous à la fin de leaky
	}
}

func one() {
	f := openFile()
	defer f.Close() // à la fin de one, donc à chaque tour
}

func extracted(n int) {
	for range n {
		one()
	}
}

func inline(n int) {
	for range n {
		func() {
			f := openFile()
			defer f.Close()
		}()
	}
}

func main() {
	for _, run := range []func(int){leaky, extracted, inline} {
		open, peak = 0, 0
		run(10_000)
		fmt.Println("ouverts en même temps au maximum :", peak, "| restants :", open)
	}
}
```

Sortie :

```
ouverts en même temps au maximum : 10000 | restants : 0
ouverts en même temps au maximum : 1 | restants : 0
ouverts en même temps au maximum : 1 | restants : 0
```

### `defer` + résultats nommés : deux usages majeurs

C'est le seul cas où nommer les résultats est **fonctionnellement** nécessaire, car le
`defer` s'exécute **après** l'affectation du résultat mais **avant** le retour effectif.

**Usage 1 — ne pas perdre l'erreur de `Close` en écriture :**
```go
func write(path string, data []byte) (err error) {
	f, err := os.Create(path)
	if err != nil {
		return fmt.Errorf("création de %s : %w", path, err)
	}
	defer func() {
		if cerr := f.Close(); cerr != nil && err == nil {
			err = fmt.Errorf("fermeture de %s : %w", path, cerr)
		}
	}()
	_, err = f.Write(data)
	return err
}
```

Sur un fichier ouvert en **écriture**, `Close` peut échouer — disque plein ou quota dépassé
signalés tardivement, notamment sur un système de fichiers réseau. Un `defer f.Close()` nu perdrait cette erreur, et le programme
signalerait un succès alors que le fichier est tronqué. C'est un critère « prêt pour la
production ». En **lecture seule**, `defer f.Close()` sans vérification est acceptable.

**Usage 2 — enrichir l'erreur uniformément :**
```go
func doWork(id int) (err error) {
	defer func() {
		if err != nil {
			err = fmt.Errorf("travail %d : %w", id, err)
		}
	}()
	// … dix return err possibles, tous enrichis automatiquement …
}
```

À utiliser avec parcimonie : ce qu'on gagne en concision, on le perd en traçabilité, car
l'enrichissement n'est plus visible au point de retour.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

// disk simule un fichier : l'écriture passe, la fermeture révèle le problème.
type disk struct{ full bool }

func (d disk) Write(p []byte) (int, error) { return len(p), nil }
func (d disk) Close() error {
	if d.full {
		return errors.New("quota dépassé")
	}
	return nil
}

func naive(d disk) error {
	defer d.Close() // erreur perdue
	_, err := d.Write([]byte("données"))
	return err
}

func unnamed(d disk) error {
	var err error // variable ordinaire : return en copie déjà la valeur
	defer func() { err = d.Close() }()
	_, err = d.Write([]byte("données"))
	return err
}

func safe(d disk) (err error) { // résultat NOMMÉ : le defer peut encore le changer
	defer func() {
		if cerr := d.Close(); cerr != nil && err == nil {
			err = fmt.Errorf("fermeture : %w", cerr)
		}
	}()
	_, err = d.Write([]byte("données"))
	return err
}

// Usage 2 : le même contexte ajouté à chaque sortie en erreur
func work(id int) (err error) {
	defer func() {
		if err != nil {
			err = fmt.Errorf("travail %d : %w", id, err)
		}
	}()
	switch id {
	case 1:
		return errors.New("source absente")
	case 2:
		return errors.New("format inconnu")
	}
	return nil
}

func main() {
	full := disk{full: true}
	fmt.Println(naive(full), unnamed(full), safe(full))
	fmt.Println(work(1), "|", work(2), "|", work(3))
}
```

Sortie :

```
<nil> <nil> fermeture : quota dépassé
travail 1 : source absente | travail 2 : format inconnu | <nil>
```

### `panic` : l'arrêt brutal

```go
panic("état impossible")
```

Une `panic` interrompt l'exécution normale, **déroule la pile** en exécutant tous les `defer`
rencontrés, puis termine le programme avec une trace et le code de sortie 2.

Le runtime en déclenche aussi tout seul : déréférencement de `nil`, indice hors bornes,
division entière par zéro, écriture dans une map `nil`, assertion de type ratée.

**`panic` est réservé à ce qui ne peut pas arriver** : un invariant violé, un bug de
programmation, une configuration impossible détectée au démarrage. Une erreur d'entrée/sortie,
une saisie invalide, un réseau coupé sont des situations **normales** du monde réel : elles se
retournent en `error`.

Les rares usages légitimes :
- `MustXxx` : `regexp.MustCompile`, `template.Must` — destinées aux variables de package,
  où une erreur signifie que le binaire est irrémédiablement cassé. Le préfixe `Must` est un
  contrat : **il prévient que ça peut paniquer**.
- L'initialisation au démarrage : une configuration invalide qui rend le service inutilisable.
- Un invariant interne violé qui indique un bug : `panic("unreachable")`.

**Jamais dans du code de bibliothèque, sur une entrée externe.**

#### Programme complet

```go
package main

import (
	"fmt"
	"regexp"
)

// MustXxx : une erreur ici signifie que le programme est mal écrit.
var digits = regexp.MustCompile(`^[0-9]+$`)

func try(name string, f func()) {
	defer func() { fmt.Printf("%-10s %v\n", name, recover()) }()
	f()
}

func level(n int) {
	defer fmt.Println("defer de level", n)
	if n == 0 {
		panic("état impossible")
	}
	level(n - 1)
}

func main() {
	fmt.Println(digits.MatchString("2026"))

	// Les paniques déclenchées par le runtime
	var m map[string]int
	var p *int
	s, zero, x := []int{1}, 0, any("texte")
	try("map nil", func() { m["a"] = 1 })
	try("pointeur", func() { fmt.Println(*p) })
	try("indice", func() { fmt.Println(s[zero+5]) })
	try("division", func() { fmt.Println(1 / zero) })
	try("assertion", func() { fmt.Println(x.(int)) })

	level(2) // la pile se déroule : defer 0, 1, 2, puis la trace et le code 2
}
```

Sortie :

```
true
map nil    assignment to entry in nil map
pointeur   runtime error: invalid memory address or nil pointer dereference
indice     runtime error: index out of range [5] with length 1
division   runtime error: integer divide by zero
assertion  interface conversion: interface {} is string, not int
defer de level 0
defer de level 1
defer de level 2
panic: état impossible

goroutine 1 [running]:
main.level(0x0)
	…/main.go:19 +0xa5
main.level(0x1)
	…/main.go:21 +0x7e
main.level(0x2)
	…/main.go:21 +0x7e
main.main()
	…/main.go:37 +0x1e5
```

### `recover` : rattraper, uniquement dans un `defer`

```go
func safe() (err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("panique rattrapée : %v", r)
		}
	}()
	risky()
	return nil
}
```

`recover` n'a d'effet **que s'il est appelé directement dans une fonction différée**. Ailleurs,
il retourne `nil` et ne fait rien.

Deux usages légitimes, et deux seulement :

1. **La frontière d'un serveur.** Un `panic` dans le traitement d'une requête ne doit pas tuer
   le processus entier. `net/http` fait cela nativement pour chaque requête. Un serveur gRPC ou
   un pool de workers doit le faire explicitement.
2. **La frontière d'une bibliothèque qui utilise `panic` en interne.** Certains analyseurs
   syntaxiques utilisent `panic` pour remonter d'une récursion profonde, et le convertissent en
   `error` à l'entrée publique. Technique valable, mais elle doit rester **invisible** de
   l'extérieur.

**Ce que `recover` ne doit jamais être : un `try/catch`.** Rattraper les paniques pour
« continuer quand même » masque des bugs et laisse le programme dans un état incohérent.

**Point capital, souvent ignoré :** `recover` ne rattrape que les paniques de **sa propre
goroutine**. Une panique dans une goroutine lancée sans protection tue **tout le processus**,
quel que soit le nombre de `recover` ailleurs. C'est la première cause d'arrêt inexpliqué en
production Go. On y reviendra au niveau 6.

Et les erreurs annoncées par `fatal error:` ne sont **pas** rattrapables :
`concurrent map writes`, `all goroutines are asleep - deadlock!`, `stack overflow`,
`out of memory`… Le runtime refuse volontairement de
laisser continuer.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"runtime"
)

func risky(n int) int { return 10 / n }

// Frontière : une panique devient une erreur.
func safe(n int) (result int, err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("panique rattrapée : %v", r)
		}
	}()
	return risky(n), nil
}

func helper() any { return recover() }

func tooFar() (err error) {
	defer func() { // la fonction différée
		if r := recover(); r != nil {
			err = errors.New("rattrapé au second essai")
		}
	}()
	defer func() {
		fmt.Println("via helper :", helper()) // recover n'est pas appelé DIRECTEMENT par la fonction différée
	}()
	panic("bug")
}

func main() {
	fmt.Println(safe(5))
	fmt.Println(safe(0))
	fmt.Println(tooFar())
	fmt.Println("sans panique :", recover()) // nil

	// Les paniques du runtime ont un type ; panic accepte sinon n'importe quelle valeur.
	defer func() {
		r := recover()
		_, isRuntime := r.(runtime.Error)
		fmt.Printf("%T, du runtime : %t\n", r, isRuntime)
	}()
	risky(0)
}
```

Sortie :

```
2 <nil>
0 panique rattrapée : runtime error: integer divide by zero
via helper : <nil>
rattrapé au second essai
sans panique : <nil>
runtime.errorString, du runtime : true
```

## Exemple

```go
package main

import (
	"errors"
	"fmt"
	"os"
	"strings"
)

// writeReport écrit un rapport et NE PERD PAS l'erreur de Close.
// Le résultat nommé err est indispensable ici.
func writeReport(path string, lines []string) (err error) {
	f, err := os.Create(path)
	if err != nil {
		return fmt.Errorf("création de %s : %w", path, err)
	}
	defer func() {
		// Ne masque jamais une erreur déjà présente.
		if cerr := f.Close(); cerr != nil && err == nil {
			err = fmt.Errorf("fermeture de %s : %w", path, cerr)
		}
	}()

	for i, line := range lines {
		if _, werr := fmt.Fprintf(f, "%d. %s\n", i+1, line); werr != nil {
			return fmt.Errorf("écriture ligne %d : %w", i+1, werr)
		}
	}
	return nil
}

// processAll montre la bonne façon d'utiliser defer dans une boucle :
// une fonction par itération.
func processAll(paths []string) error {
	var errs []error
	for _, p := range paths {
		if err := processOne(p); err != nil {
			errs = append(errs, err)
		}
	}
	return errors.Join(errs...)
}

func processOne(path string) error {
	f, err := os.Open(path)
	if err != nil {
		return fmt.Errorf("ouverture de %s : %w", path, err)
	}
	defer f.Close() // en LECTURE seule, ignorer l'erreur de Close est acceptable
	// … traitement …
	return nil
}

// mustUpper illustre la convention Must : elle panique, et son nom le dit.
func mustUpper(s string) string {
	if s == "" {
		panic("mustUpper: chaîne vide")
	}
	return strings.ToUpper(s)
}

// safeWorker est une FRONTIÈRE : elle rattrape la panique pour que le
// programme survive à un traitement défaillant. Usage légitime de recover.
func safeWorker(job string, fn func(string) string) (result string, err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("tâche %q : panique rattrapée : %v", job, r)
		}
	}()
	return fn(job), nil
}

func main() {
	// Ordre LIFO
	for i := range 3 {
		defer fmt.Printf("defer %d\n", i) // affiche 2, 1, 0 à la toute fin
	}

	// Évaluation immédiate des arguments
	x := 1
	defer fmt.Println("capturé immédiatement :", x)           // 1
	defer func() { fmt.Println("évalué à la sortie :", x) }() // 2
	x = 2

	if err := writeReport("/tmp/rapport.txt", []string{"alpha", "beta"}); err != nil {
		fmt.Fprintln(os.Stderr, err)
	} else {
		fmt.Println("rapport écrit")
	}

	// Frontière de sécurité
	for _, job := range []string{"ok", ""} {
		res, err := safeWorker(job, mustUpper)
		if err != nil {
			fmt.Fprintf(os.Stderr, "%v\n", err)
			continue
		}
		fmt.Println("résultat :", res)
	}
	fmt.Println("le programme continue")
}
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `(err error)` nommé dans `writeReport` | Sans le nom, le `defer` ne pourrait pas modifier la valeur retournée. |
| `cerr != nil && err == nil` | On ne remplace jamais une erreur existante par celle de `Close` : la première est plus informative. |
| `defer f.Close()` dans `processOne` | En lecture seule, l'erreur de `Close` n'apporte rien. Le contraste avec `writeReport` est volontaire. |
| Une fonction par itération | La parade correcte au `defer` en boucle. |
| `mustUpper` | Le préfixe `Must` **est** la documentation : cette fonction panique par contrat. |
| `safeWorker` | `recover` à une **frontière** de traitement, pour qu'un travail défaillant ne tue pas le processus. |
| `defer` de `main` | Affiche 2, 1, 0 — à la toute fin, après tout le reste. |

## Erreurs fréquentes

1. **`defer` dans une boucle** : les ressources s'accumulent jusqu'à la sortie de la fonction.
2. **Croire que les arguments sont évalués à la sortie** : ils le sont à la planification.
3. **`defer f.Close()` sur un fichier en écriture** : l'erreur est perdue, le fichier peut être tronqué.
4. **Oublier de nommer le résultat** quand le `defer` doit le modifier : le `defer` s'exécute mais la modification est ignorée.
5. **`recover` hors d'un `defer`** : retourne `nil`, ne fait rien.
6. **`recover` comme `try/catch`** : masque les bugs.
7. **Croire que `recover` protège les autres goroutines** : il ne protège que la sienne.
8. **`panic` sur une erreur d'entrée/sortie ou une saisie utilisateur.**
9. **`defer` après `os.Exit`** : jamais exécuté.
10. **`defer` avant de vérifier l'erreur d'ouverture** : la valeur est alors `nil`. `(*os.File).Close` le tolère (elle rend `os.ErrInvalid`), mais la plupart des types paniquent — le classique étant `defer resp.Body.Close()` avant d'avoir testé l'erreur d'une requête HTTP.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

type conn struct{ name string }

func (c *conn) Close() { fmt.Println("fermeture de", c.name) }

func dial(name string) (*conn, error) {
	if name == "" {
		return nil, errors.New("adresse vide")
	}
	return &conn{name}, nil
}

// 10. defer AVANT le test d'erreur : c vaut nil, et Close lit c.name.
func bad(name string) (err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("la vraie erreur est masquée par : %v", r)
		}
	}()
	c, err := dial(name)
	defer c.Close()
	return err
}

func good(name string) error {
	c, err := dial(name)
	if err != nil {
		return err
	}
	defer c.Close()
	return nil
}

func main() {
	fmt.Println(bad(""))
	fmt.Println(good(""))
	fmt.Println(good("db"))

	// 2. Mesurer une durée ou une valeur finale : la closure est nécessaire.
	total := 0
	defer fmt.Println("total (argument) :", total)
	defer func() { fmt.Println("total (closure)  :", total) }()
	for i := range 5 {
		total += i
	}
}
```

Sortie :

```
la vraie erreur est masquée par : runtime error: invalid memory address or nil pointer dereference
adresse vide
fermeture de db
<nil>
total (closure)  : 10
total (argument) : 0
```

## Bonnes pratiques Go

- `defer` **immédiatement après** l'acquisition réussie de la ressource — jamais avant le test d'erreur.
- Une fonction par itération plutôt qu'un `defer` en boucle.
- Traiter l'erreur de `Close` en **écriture**, via un résultat nommé.
- `panic` uniquement pour un bug de programmation ; jamais en bibliothèque sur une entrée externe.
- Préfixe `Must` obligatoire pour toute fonction qui panique par contrat.
- `recover` seulement aux **frontières** : requête, tâche, goroutine de worker.
- Protéger explicitement chaque goroutine lancée si une panique y est concevable.
- Ne pas abuser du `defer` d'enrichissement d'erreur : la traçabilité en souffre.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"os"
)

// WithTempFile crée un fichier temporaire, le passe à fn, puis le ferme et le supprime toujours.
func WithTempFile(fn func(*os.File) error) (err error) {
	f, err := os.CreateTemp("", "demo-*")
	if err != nil {
		return err
	}
	defer func() {
		// Join écarte les nil et garde tout le reste.
		err = errors.Join(err, f.Close(), os.Remove(f.Name()))
	}()
	return fn(f)
}

func main() {
	var name string
	err := WithTempFile(func(f *os.File) error {
		name = f.Name()
		_, err := f.WriteString("provisoire")
		return err
	})
	_, statErr := os.Stat(name)
	fmt.Println(err, "| supprimé :", errors.Is(statErr, os.ErrNotExist))

	err = WithTempFile(func(f *os.File) error {
		_ = f.Close() // l'erreur de la seconde fermeture sera signalée
		return errors.New("échec du traitement")
	})
	fmt.Println("traitement et fermeture :", errors.Is(err, os.ErrClosed))
}
```

Sortie :

```
<nil> | supprimé : true
traitement et fermeture : true
```

## Ce que je dois retenir

- `defer` s'exécute à la sortie de la **fonction**, en ordre **LIFO**, y compris pendant une panique — mais jamais après `os.Exit`.
- Les **arguments** d'un `defer` sont évalués **immédiatement** ; une closure diffère l'évaluation.
- `defer` dans une boucle accumule les ressources : extraire une fonction.
- Avec un **résultat nommé**, un `defer` peut modifier l'erreur retournée — indispensable pour `Close` en écriture.
- `panic` = bug de programmation, pas condition d'exécution.
- `recover` ne fonctionne que dans un `defer`, et **uniquement pour sa propre goroutine**.

➡️ [Exercices](exercices.md)
