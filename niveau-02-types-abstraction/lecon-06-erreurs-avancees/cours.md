# Leçon 6 — Erreurs avancées

> Prérequis : la leçon 10 du niveau 1 (`error` comme valeur) et la leçon 4 de ce niveau
> (interfaces). On sait maintenant qu'`error` **est** une interface — c'est ce qui rend tout
> ce chapitre possible.

## Objectifs

1. Envelopper une erreur avec `%w` et comprendre ce que cela construit réellement.
2. Utiliser `errors.Is` et `errors.As` à bon escient — et savoir lequel choisir.
3. Créer des **types d'erreur** porteurs de données.
4. Agréger plusieurs erreurs avec `errors.Join`.

## Explication

### L'enveloppement construit une chaîne

```go
if err != nil {
	return fmt.Errorf("lecture de %s : %w", path, err)
}
```

Le verbe `%w` (*wrap*) ne se contente pas d'insérer le texte : il construit une valeur qui
**conserve un lien** vers l'erreur d'origine. En interne, `fmt.Errorf` retourne alors un
`*fmt.wrapError` porteur d'une méthode :

```go
func (e *wrapError) Unwrap() error { return e.err }
```

Toute erreur possédant `Unwrap() error` participe à la chaîne. En pratique on obtient une
liste chaînée que `errors.Is` et `errors.As` remontent :

```
"chargement du profil : lecture de app.yaml : open app.yaml: no such file or directory"
        ↓ Unwrap                    ↓ Unwrap                    ↓
   *fmt.wrapError            *fmt.wrapError              *fs.PathError → syscall.Errno
```

`%v` à la place de `%w` produit **exactement le même texte** mais rompt la chaîne :
`errors.Is` renvoie alors `false`. C'est un bug invisible dans les logs et destructeur en
aval. **Règle : `%w` quand on relaie une erreur reçue, `%v` seulement quand on veut
délibérément masquer la cause** (par exemple à la frontière d'une API publique, pour ne pas
exposer un détail d'implémentation).

Un `fmt.Errorf` peut contenir **plusieurs** `%w` depuis Go 1.20 : la chaîne devient un arbre.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"os"
)

func read(path string) error {
	_, err := os.ReadFile(path)
	if err != nil {
		return fmt.Errorf("lecture de la configuration : %w", err)
	}
	return nil
}

func main() {
	err := fmt.Errorf("chargement du profil : %w", read("app.yaml"))
	fmt.Println(err)

	// Parcourir la chaîne, maillon par maillon
	for e := err; e != nil; e = errors.Unwrap(e) {
		fmt.Printf("  %-16T %v\n", e, e)
	}
	fmt.Println(errors.Is(err, os.ErrNotExist))

	// %v : même texte, chaîne coupée
	flat := fmt.Errorf("chargement du profil : %v", read("app.yaml"))
	fmt.Println(flat.Error() == err.Error(), errors.Unwrap(flat) == nil, errors.Is(flat, os.ErrNotExist))

	// Plusieurs %w (Go 1.20+) : un arbre
	errA, errB := errors.New("a"), errors.New("b")
	both := fmt.Errorf("deux causes : %w ; %w", errA, errB)
	fmt.Println(errors.Is(both, errA), errors.Is(both, errB))
}
```

Sortie :

```
chargement du profil : lecture de la configuration : open app.yaml: no such file or directory
  *fmt.wrapError   chargement du profil : lecture de la configuration : open app.yaml: no such file or directory
  *fmt.wrapError   lecture de la configuration : open app.yaml: no such file or directory
  *fs.PathError    open app.yaml: no such file or directory
  syscall.Errno    no such file or directory
true
true true false
true true
```

### `errors.Is` — « est-ce cette erreur-là ? »

```go
var ErrNotFound = errors.New("introuvable")   // sentinelle : préfixe Err

if errors.Is(err, ErrNotFound) { … }
if errors.Is(err, os.ErrNotExist) { … }
if errors.Is(err, context.DeadlineExceeded) { … }
```

`errors.Is` compare avec `==` à chaque maillon, en remontant toute la chaîne. Elle remplace `==`, qui
échouerait dès le premier enveloppement.

Un type peut personnaliser la comparaison en implémentant `Is(error) bool` — rare, utile pour
des erreurs paramétrées.

**Les sentinelles sont un contrat public.** Exporter `ErrNotFound`, c'est promettre de la
retourner dans les mêmes circonstances pour toujours. Elles conviennent quand l'appelant n'a
besoin que de distinguer un **cas**, sans donnée associée.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"io"
)

var ErrNotFound = errors.New("introuvable")

// StatusError personnalise la comparaison : deux erreurs de même code sont équivalentes.
type StatusError struct {
	Code int
	URL  string
}

func (e *StatusError) Error() string { return fmt.Sprintf("%s : statut %d", e.URL, e.Code) }

func (e *StatusError) Is(target error) bool {
	t, ok := target.(*StatusError)
	return ok && t.Code == e.Code
}

func main() {
	err := fmt.Errorf("utilisateur 7 : %w", ErrNotFound)
	fmt.Println(err == ErrNotFound, errors.Is(err, ErrNotFound))
	fmt.Println(errors.Is(err, io.EOF))

	// Même texte, autre sentinelle : non. C'est l'identité qui compte.
	fmt.Println(errors.Is(err, errors.New("introuvable")))

	got := fmt.Errorf("appel : %w", &StatusError{Code: 503, URL: "http://a.local"})
	fmt.Println(errors.Is(got, &StatusError{Code: 503}), errors.Is(got, &StatusError{Code: 404}))
}
```

Sortie :

```
false true
false
false
true false
```

### `errors.As` — « y a-t-il une erreur de ce type-là ? »

```go
var pathErr *fs.PathError
if errors.As(err, &pathErr) {
	fmt.Println("chemin fautif :", pathErr.Path)   // accès aux DONNÉES
}
```

`errors.As` cherche dans la chaîne la première erreur **assignable au type de la cible** et
la lui affecte. Le second argument est **toujours un pointeur** vers une variable du type
recherché — l'oublier provoque une panique explicite : `errors: target must be a non-nil
pointer`. (`go vet` le signale avant l'exécution.)

Depuis **Go 1.26**, `errors.AsType` fait la même chose sans variable à déclarer ni pointeur à
passer, et le type est vérifié à la compilation :

```go
if pathErr, ok := errors.AsType[*fs.PathError](err); ok {
	fmt.Println("chemin fautif :", pathErr.Path)
}
```

`errors.As` reste la forme qu'on rencontre dans la quasi-totalité du code existant.

**`Is` pour reconnaître un cas, `As` pour récupérer des données.** C'est tout l'arbitrage.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"io/fs"
	"os"
	"strconv"
)

func main() {
	_, err := os.Open("absent/data.txt")
	err = fmt.Errorf("import : %w", err)

	var pathErr *fs.PathError
	if errors.As(err, &pathErr) {
		fmt.Println(pathErr.Op, "|", pathErr.Path, "|", pathErr.Err)
	}

	// Go 1.26+ : sans variable préalable, sans pointeur
	if pe, ok := errors.AsType[*fs.PathError](err); ok {
		fmt.Println(pe.Path)
	}
	_, ok := errors.AsType[*strconv.NumError](err)
	fmt.Println(ok) // aucune erreur de ce type dans la chaîne

	// La cible peut être une INTERFACE : « une erreur qui sait dire si c'est un délai dépassé ».
	var t interface{ Timeout() bool }
	if errors.As(err, &t) {
		fmt.Println("délai dépassé :", t.Timeout())
	}

	_, err = strconv.Atoi("12a")
	var ne *strconv.NumError
	if errors.As(err, &ne) {
		fmt.Printf("%s(%q) : %v\n", ne.Func, ne.Num, ne.Err)
	}
}
```

Sortie :

```
open | absent/data.txt | no such file or directory
absent/data.txt
false
délai dépassé : false
Atoi("12a") : invalid syntax
```

### Les types d'erreur

```go
type ValidationError struct {
	Field string
	Value string
	Err   error
}

func (e *ValidationError) Error() string {
	return fmt.Sprintf("champ %q (valeur %q) : %v", e.Field, e.Value, e.Err)
}

func (e *ValidationError) Unwrap() error { return e.Err }
```

Trois points de conception, tous importants :

1. **Récepteur pointeur, toujours.** Si `Error()` était sur la valeur, `ValidationError` *et*
   `*ValidationError` satisferaient `error`, et `errors.As` deviendrait ambigu selon ce qui a
   été retourné. La convention la plus répandue pour une struct : **type d'erreur = récepteur
   pointeur**, et on retourne `&ValidationError{…}`. (La bibliothèque standard compte quelques
   exceptions, comme `syscall.Errno`, qui n'est qu'un entier.)
2. **`Unwrap()`** rend la cause visible à `errors.Is`/`errors.As`. À omettre s'il n'y a pas de
   cause sous-jacente.
3. **Attention au piège de l'interface nil** (leçon 4) :
   ```go
   var e *ValidationError   // nil
   return e                 // → error NON nil !
   ```
   Toujours `return nil` littéralement dans le chemin de succès.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"strconv"
)

type ValidationError struct {
	Field, Value string
	Err          error
}

func (e *ValidationError) Error() string {
	return fmt.Sprintf("champ %q (valeur %q) : %v", e.Field, e.Value, e.Err)
}
func (e *ValidationError) Unwrap() error { return e.Err }

var errTooSmall = errors.New("doit être positif")

func parseQty(s string) (int, error) { // error, et non *ValidationError
	n, err := strconv.Atoi(s)
	if err != nil {
		return 0, &ValidationError{"quantité", s, err}
	}
	if n <= 0 {
		return 0, &ValidationError{"quantité", s, errTooSmall}
	}
	return n, nil // le nil littéral
}

func main() {
	for _, s := range []string{"5", "x", "-1"} {
		n, err := parseQty(s)
		fmt.Println(n, err)
		if ve, ok := errors.AsType[*ValidationError](err); ok {
			fmt.Println("  à corriger :", ve.Field, // la donnée
				"| syntaxe :", errors.Is(err, strconv.ErrSyntax), // la cause, grâce à Unwrap
				"| trop petit :", errors.Is(err, errTooSmall))
		}
	}
}
```

Sortie :

```
5 <nil>
0 champ "quantité" (valeur "x") : strconv.Atoi: parsing "x": invalid syntax
  à corriger : quantité | syntaxe : true | trop petit : false
0 champ "quantité" (valeur "-1") : doit être positif
  à corriger : quantité | syntaxe : false | trop petit : true
```

### Sentinelle ou type ? Le vrai arbitrage

| | Sentinelle (`errors.New`) | Type d'erreur |
|---|---|---|
| Coût | une variable | un type + `Error()` + tests |
| Donnée transportée | aucune | autant qu'on veut |
| Contrat public | figé, très visible | figé aussi, mais extensible |
| Détection | `errors.Is` | `errors.As` |
| Quand | l'appelant veut juste **savoir** | l'appelant veut **agir** sur la donnée |

**Et une troisième option, souvent la meilleure : aucune des deux.** Si aucun appelant ne
distingue ce cas, un `fmt.Errorf` bien rédigé suffit. Créer une sentinelle « au cas où »,
c'est figer une API publique sans utilisateur.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

// L'appelant veut seulement SAVOIR → sentinelle.
var ErrClosed = errors.New("guichet fermé")

// L'appelant veut AGIR sur une donnée → type.
type QuotaError struct{ RetryAfter int } // secondes

func (e *QuotaError) Error() string {
	return fmt.Sprintf("quota atteint, réessayer dans %d s", e.RetryAfter)
}

func withdraw(amount int) error {
	switch {
	case amount == 1:
		return ErrClosed
	case amount == 2:
		return &QuotaError{RetryAfter: 30}
	case amount <= 0:
		// Personne ne distingue ce cas : un message suffit.
		return fmt.Errorf("montant invalide : %d", amount)
	}
	return nil
}

func main() {
	for _, amount := range []int{1, 2, -5, 50} {
		err := withdraw(amount)
		var q *QuotaError
		switch {
		case err == nil:
			fmt.Println("servi")
		case errors.Is(err, ErrClosed):
			fmt.Println("revenir demain")
		case errors.As(err, &q):
			fmt.Println("attendre", q.RetryAfter, "s")
		default:
			fmt.Println("refusé :", err)
		}
	}
}
```

Sortie :

```
revenir demain
attendre 30 s
refusé : montant invalide : -5
servi
```

### `errors.Join` — plusieurs erreurs à la fois

```go
var errs []error
for i, line := range lines {
	if err := validate(line); err != nil {
		errs = append(errs, fmt.Errorf("ligne %d : %w", i+1, err))
	}
}
return errors.Join(errs...)   // nil si errs est vide
```

Introduit en Go 1.20. Le résultat est une erreur unique dont le message concatène les
messages sur des lignes séparées, et **`errors.Is` traverse toutes les branches**. La
méthode sous-jacente est `Unwrap() []error` — noter le pluriel, différent de
`Unwrap() error`.

Quand choisir quoi :
- **`errors.Join`** à la frontière d'une API qui doit retourner un seul `error` ;
- **`[]error` explicite** à l'intérieur, quand on veut compter, trier, paginer ou n'afficher
  que les dix premières.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"strings"
)

var ErrEmpty = errors.New("ligne vide")

func validate(line string) error {
	if strings.TrimSpace(line) == "" {
		return ErrEmpty
	}
	if !strings.Contains(line, "=") {
		return fmt.Errorf("%q : signe = absent", line)
	}
	return nil
}

func check(lines []string) error {
	var errs []error
	for i, l := range lines {
		if err := validate(l); err != nil {
			errs = append(errs, fmt.Errorf("ligne %d : %w", i+1, err))
		}
	}
	return errors.Join(errs...)
}

func main() {
	fmt.Println(check([]string{"a=1"}) == nil)
	fmt.Println(errors.Join(nil, nil) == nil) // les nil sont écartés

	err := check([]string{"a=1", "", "b"})
	fmt.Println(err)
	fmt.Println("vide quelque part :", errors.Is(err, ErrEmpty))
	fmt.Println("Unwrap au singulier :", errors.Unwrap(err))
}
```

Sortie :

```
true
true
ligne 2 : ligne vide
ligne 3 : "b" : signe = absent
vide quelque part : true
Unwrap au singulier : <nil>
```

### Où enrichir, et de combien

La règle de l'enveloppement utile : **chaque niveau ajoute exactement l'information que le
niveau inférieur ne pouvait pas connaître.**

```go
// storage : connaît le chemin
return fmt.Errorf("lecture de %s : %w", path, err)
// service : connaît l'identifiant métier
return fmt.Errorf("chargement de l'utilisateur %d : %w", id, err)
// handler : connaît la requête — et ne réenveloppe PAS, il journalise et traduit en HTTP
```

Deux anti-patrons symétriques :
- **Ne rien ajouter** : `return err` sur dix niveaux produit `no such file or directory` sans
  dire lequel.
- **Tout répéter** : `fmt.Errorf("erreur lors du chargement : chargement de %d : %w", …)`.

Et un point souvent négligé : **on n'enveloppe pas *et* on ne journalise pas la même erreur.**
Soit on la retourne (en l'enrichissant), soit on la traite (en la journalisant). Faire les
deux produit la même erreur dix fois dans les logs, à dix niveaux différents. La journalisation
appartient au **point de décision**, généralement le plus haut niveau.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"os"
)

// storage : connaît le chemin (déjà dans l'erreur d'os) et le rôle du fichier
func readProfile(path string) ([]byte, error) {
	data, err := os.ReadFile(path)
	if err != nil {
		return nil, fmt.Errorf("fichier de profil : %w", err)
	}
	return data, nil
}

// service : connaît l'identifiant
func loadUser(id int) ([]byte, error) {
	data, err := readProfile(fmt.Sprintf("profils/%d.json", id))
	if err != nil {
		return nil, fmt.Errorf("utilisateur %d : %w", id, err)
	}
	return data, nil
}

// Point de décision : ici, et ici seulement, on journalise.
func handle(id int) string {
	_, err := loadUser(id)
	switch {
	case err == nil:
		return "200"
	case errors.Is(err, os.ErrNotExist):
		fmt.Println("[journal]", err)
		return "404 utilisateur inconnu"
	default:
		fmt.Println("[journal]", err)
		return "500"
	}
}

func main() { fmt.Println(handle(42)) }
```

Sortie :

```
[journal] utilisateur 42 : fichier de profil : open profils/42.json: no such file or directory
404 utilisateur inconnu
```

### Aperçu : les erreurs à la frontière d'une API

Un service HTTP ne doit pas exposer `pq: duplicate key value violates unique constraint`. La
technique consiste à **traduire** les erreurs internes en erreurs de domaine à la frontière :
`errors.Is(err, ErrDuplicate)` en interne, message générique et code 409 vers l'extérieur.
Sujet traité au niveau 7.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

// Erreurs du domaine : les seules que l'extérieur peut reconnaître
var ErrDuplicate = errors.New("élément déjà existant")

// Erreur interne d'une base de données fictive
type dbError struct{ code, detail string }

func (e *dbError) Error() string { return e.code + " : " + e.detail }

func insert(email string) error {
	return &dbError{"23505", "contrainte users_email_key, valeur " + email}
}

// save traduit à la frontière. %v garde le détail pour le journal, mais ne laisse pas passer le type interne.
func save(email string) error {
	err := insert(email)
	if de, ok := errors.AsType[*dbError](err); ok && de.code == "23505" {
		return fmt.Errorf("%w (%v)", ErrDuplicate, err)
	}
	return err
}

func respond(err error) (int, string) {
	switch {
	case err == nil:
		return 201, "créé"
	case errors.Is(err, ErrDuplicate):
		return 409, "adresse déjà utilisée"
	default:
		return 500, "erreur interne" // rien du détail
	}
}

func main() {
	err := save("a@x.fr")
	fmt.Println("journal :", err)
	fmt.Println(respond(err))
	_, leaked := errors.AsType[*dbError](err)
	fmt.Println("type interne visible :", leaked)
}
```

Sortie :

```
journal : élément déjà existant (23505 : contrainte users_email_key, valeur a@x.fr)
409 adresse déjà utilisée
type interne visible : false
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

// ErrEmptyInput est une sentinelle : l'appelant veut seulement reconnaître le cas.
var ErrEmptyInput = errors.New("entrée vide")

// FieldError est un type d'erreur : il transporte des données exploitables.
type FieldError struct {
	Line  int
	Field string
	Value string
	Err   error
}

func (e *FieldError) Error() string {
	return fmt.Sprintf("ligne %d, champ %q (valeur %q) : %v", e.Line, e.Field, e.Value, e.Err)
}
func (e *FieldError) Unwrap() error { return e.Err }

// parseAge convertit et valide. Elle enveloppe l'erreur de strconv.
func parseAge(line int, raw string) (int, error) {
	n, err := strconv.Atoi(strings.TrimSpace(raw))
	if err != nil {
		return 0, &FieldError{Line: line, Field: "age", Value: raw, Err: err}
	}
	if n < 0 || n > 150 {
		return 0, &FieldError{Line: line, Field: "age", Value: raw,
			Err: fmt.Errorf("hors des bornes [0,150]")}
	}
	return n, nil
}

// ParseAll collecte TOUTES les erreurs au lieu de s'arrêter à la première.
func ParseAll(input string) ([]int, error) {
	if strings.TrimSpace(input) == "" {
		return nil, ErrEmptyInput
	}
	var ages []int
	var errs []error
	for i, raw := range strings.Split(input, ",") {
		n, err := parseAge(i+1, raw)
		if err != nil {
			errs = append(errs, err)
			continue
		}
		ages = append(ages, n)
	}
	return ages, errors.Join(errs...) // nil si errs est vide
}

func main() {
	for _, in := range []string{"30,25", "", "30,abc,200"} {
		ages, err := ParseAll(in)

		switch {
		case errors.Is(err, ErrEmptyInput):
			fmt.Fprintf(os.Stderr, "%-14q ignoré : %v\n\n", in, err)

		case err != nil:
			fmt.Fprintf(os.Stderr, "%-14q partiellement invalide :\n%v\n", in, err)

			// errors.As traverse errors.Join ET la chaîne de chaque branche
			var fe *FieldError
			if errors.As(err, &fe) {
				fmt.Fprintf(os.Stderr, "→ première erreur exploitable : ligne %d, champ %s\n",
					fe.Line, fe.Field)
			}
			// Is remonte jusqu'à l'erreur de strconv
			fmt.Fprintf(os.Stderr, "→ erreur de syntaxe numérique ? %v\n\n",
				errors.Is(err, strconv.ErrSyntax))

		default:
			fmt.Printf("%-14q → %v\n\n", in, ages)
		}
	}
}
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `ErrEmptyInput` sentinelle | L'appelant veut juste distinguer ce cas : aucune donnée à transporter. |
| `*FieldError` type d'erreur | L'appelant veut la **ligne** et le **champ** pour agir : `errors.As` les lui donne sans analyser de texte. |
| Récepteur pointeur sur `Error()` | Convention la plus répandue pour les types d'erreur ; évite l'ambiguïté avec `errors.As`. |
| `Unwrap()` | Rend l'erreur de `strconv` visible à travers `FieldError`. |
| `errors.Join(errs...)` | Retourne `nil` si le slice est vide : aucun cas particulier à écrire. |
| `errors.Is(err, strconv.ErrSyntax)` | Traverse `Join` **puis** `FieldError.Unwrap` **puis** l'erreur de `strconv`. Trois niveaux, une ligne. |
| `switch { case errors.Is(…) }` | Discriminer les cas d'erreur par un `switch` sans expression reste plus lisible qu'une cascade de `if`. |

## Erreurs fréquentes

1. **`%v` au lieu de `%w`** quand on relaie : la chaîne est rompue, `errors.Is` ne marche plus.
2. **`err == ErrX`** au lieu d'`errors.Is`.
3. **`errors.As` avec autre chose qu'un pointeur** → panique explicite.
4. **`Error()` à récepteur valeur** sur un type d'erreur : rend `errors.As` ambigu.
5. **Retourner une variable de type pointeur concret nil** en `error` → interface non nil.
6. **Envelopper *et* journaliser** la même erreur à chaque niveau : logs illisibles.
7. **Créer une sentinelle par cas d'erreur** sans qu'aucun appelant ne la teste : API figée pour rien.
8. **Ajouter deux fois la même information** dans le message.
9. **Oublier `Unwrap()`** sur un type d'erreur qui a une cause : la chaîne s'arrête là.
10. **Exposer les erreurs internes** à l'extérieur d'une API publique.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"io"
)

// 4. Récepteur valeur : MyErr ET *MyErr sont des erreurs.
type MyErr struct{ Code int }

func (e MyErr) Error() string { return fmt.Sprintf("code %d", e.Code) }

// 9. Une cause, mais pas de Unwrap.
type opaque struct{ err error }

func (o *opaque) Error() string { return "opération : " + o.err.Error() }

func main() {
	var err error = &MyErr{Code: 1} // retournée par pointeur…
	var byValue MyErr
	var byPtr *MyErr
	fmt.Println(errors.As(err, &byValue), errors.As(err, &byPtr)) // … une seule cible fonctionne

	fmt.Println(errors.Is(&opaque{io.EOF}, io.EOF)) // la chaîne s'arrête à opaque

	// 3. Une cible qui n'est pas un pointeur : panique, que go vet annonce.
	defer func() { fmt.Println("panique :", recover()) }() // leçon 7
	target := any(byValue)                                 // le détour par any cache l'erreur à go vet
	errors.As(err, target)
}
```

Sortie :

```
false true
false
panique : errors: target must be a non-nil pointer
```

## Bonnes pratiques Go

- `%w` par défaut pour relayer ; `%v` seulement pour masquer volontairement.
- Une information nouvelle par niveau d'enveloppement, jamais deux fois la même.
- Sentinelles nommées `ErrXxx`, déclarées en `var` au niveau du package, documentées.
- Types d'erreur avec **récepteur pointeur** et `Unwrap()` quand il y a une cause.
- `errors.Is` pour reconnaître, `errors.As` pour extraire.
- `errors.Join` à la frontière, `[]error` à l'intérieur.
- Journaliser **une seule fois**, au point de décision.
- Ne créer une sentinelle ou un type que lorsqu'un appelant réel en a besoin.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"os"
	"strconv"
	"strings"
)

// ErrNoData est retournée quand l'entrée ne contient aucune mesure.
var ErrNoData = errors.New("aucune mesure")

// LineError situe une erreur dans l'entrée.
type LineError struct {
	Line int
	Err  error
}

func (e *LineError) Error() string { return fmt.Sprintf("ligne %d : %v", e.Line, e.Err) }
func (e *LineError) Unwrap() error { return e.Err }

// Sum additionne une mesure par ligne et signale toutes les lignes invalides.
func Sum(input string) (float64, error) {
	if strings.TrimSpace(input) == "" {
		return 0, ErrNoData
	}
	total := 0.0
	var errs []error // []error à l'intérieur…
	for i, l := range strings.Split(input, "\n") {
		v, err := strconv.ParseFloat(l, 64)
		if err != nil {
			errs = append(errs, &LineError{Line: i + 1, Err: err})
			continue
		}
		total += v
	}
	if len(errs) > 0 {
		return 0, errors.Join(errs...) // … Join à la frontière
	}
	return total, nil
}

func main() {
	if _, err := Sum(""); errors.Is(err, ErrNoData) {
		fmt.Println("rien à faire")
	}
	fmt.Println(Sum("1.5\n2"))
	if _, err := Sum("1\nx\n2,5"); err != nil { // point de décision : un seul affichage
		fmt.Fprintf(os.Stderr, "mesures refusées :\n%v\n", err)
		os.Exit(1)
	}
}
```

Sortie :

```
rien à faire
3.5 <nil>
mesures refusées :
ligne 2 : strconv.ParseFloat: parsing "x": invalid syntax
ligne 3 : strconv.ParseFloat: parsing "2,5": invalid syntax
```

## Ce que je dois retenir

- `%w` construit une **chaîne** d'erreurs ; `%v` la rompt en produisant le même texte.
- `errors.Is` compare avec `==` en remontant la chaîne ; `errors.As` (ou `errors.AsType`, Go 1.26+) extrait par type.
- Un type d'erreur se déclare avec un **récepteur pointeur** et un `Unwrap()` si besoin.
- `errors.Join` agrège et retourne `nil` sur une liste vide ; sa méthode est `Unwrap() []error`.
- Chaque niveau ajoute **une** information que le niveau inférieur ignorait.
- On enveloppe **ou** on journalise, jamais les deux.

➡️ [Exercices](exercices.md)
