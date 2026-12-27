# Leçon 5 — `sync.WaitGroup`

> Les channels synchronisent en transmettant des valeurs. Parfois, on veut seulement savoir
> qu'un **groupe** de goroutines a fini. C'est le rôle de `sync.WaitGroup` — l'outil le plus
> simple du paquet `sync`, utilisé depuis la leçon 1 sous sa forme moderne `wg.Go`. Cette leçon
> le détaille, avec la forme classique `Add`/`Done` qu'on lit dans tout le code existant, et les
> quatre erreurs qui le font paniquer ou mentir.

## Objectifs

1. Attendre un groupe de goroutines avec `wg.Go` (Go 1.25) et avec `Add`/`Done`/`Wait`.
2. Collecter des résultats et des erreurs sans *data race*.
3. Éviter les pièges : `Add` au mauvais endroit, compteur négatif, copie, réutilisation.

## Explication

### Le principe : un compteur

Un `WaitGroup` est un compteur protégé :

| Méthode | Effet |
|---|---|
| `wg.Add(n)` | ajoute `n` au compteur |
| `wg.Done()` | retire 1 (équivaut à `Add(-1)`) |
| `wg.Wait()` | bloque jusqu'à ce que le compteur vaille 0 |
| `wg.Go(f)` (Go 1.25) | `Add(1)`, lance `f` dans une goroutine, et appelle `Done` quand `f` se termine |

Sa zéro-valeur est prête à l'emploi : `var wg sync.WaitGroup`, pas de constructeur.

Comme un channel, `Wait` apporte une garantie du modèle mémoire : tout ce que les goroutines ont
écrit **avant** leur `Done` est visible **après** le retour de `Wait`. C'est ce qui permet de lire
les résultats sans verrou, une fois `Wait` passé.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func main() {
	var wg sync.WaitGroup // zéro-valeur utilisable
	wg.Wait()             // compteur à 0 : rend immédiatement
	fmt.Println("Wait sur un groupe vide : ne bloque pas")

	sum := make([]int, 2)

	wg.Add(1) // +1
	go func() {
		defer wg.Done() // -1
		time.Sleep(10 * time.Millisecond)
		sum[0] = 40
	}()
	wg.Go(func() { sum[1] = 2 }) // +1, go, -1

	wg.Wait() // les écritures précédant chaque Done sont visibles ici
	fmt.Println(sum[0] + sum[1])

	// Plusieurs goroutines peuvent attendre le même groupe.
	var work, waiters sync.WaitGroup
	work.Add(1)
	for range 3 {
		waiters.Go(work.Wait)
	}
	work.Done()
	waiters.Wait()
	fmt.Println("les trois Wait ont rendu")
}
```

Sortie :

```
Wait sur un groupe vide : ne bloque pas
42
les trois Wait ont rendu
```

### `wg.Go` : la forme moderne

```go
var wg sync.WaitGroup
for _, item := range items {
	wg.Go(func() { process(item) })
}
wg.Wait()
```

`wg.Go` rend impossibles deux des erreurs classiques ci-dessous (`Add` mal placé, `Done` oublié).
C'est la forme à écrire dans tout code neuf. `go fix` (N5 L8, modernisateur `waitgroupgo`)
convertit automatiquement l'ancienne forme.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"sync"
)

func main() {
	items := []string{"clavier", "souris", "écran"}
	upper := make([]string, len(items))

	var wg sync.WaitGroup
	for i, item := range items {
		wg.Go(func() {
			if item == "" {
				return // retour anticipé : Done est appelé quand même
			}
			upper[i] = strings.ToUpper(item)
		})
	}
	wg.Wait()
	fmt.Println(upper)

	// wg.Go(strings.ToUpper) // ERREUR : cannot use strings.ToUpper (value of type func(s string) string) as func() value in argument to wg.Go
}
```

Sortie :

```
[CLAVIER SOURIS ÉCRAN]
```

### `Add`/`Done` : la forme classique

```go
var wg sync.WaitGroup
wg.Add(len(items))              // 1. AVANT de lancer
for _, item := range items {
	go func() {
		defer wg.Done()          // 2. defer : même en cas de retour anticipé
		process(item)
	}()
}
wg.Wait()
```

Deux règles :

1. **`Add` avant le `go`, dans la goroutine qui attendra.** Jamais dans la goroutine lancée.
2. **`defer wg.Done()` en première ligne** de la goroutine.

Le programme part de la forme classique ; `go fix` propose la conversion.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	squares := make([]int, 5)
	var wg sync.WaitGroup
	for i := range squares {
		wg.Add(1) // avant le go, dans la goroutine qui attendra
		go func() {
			defer wg.Done() // première ligne
			squares[i] = i * i
		}()
	}
	wg.Wait()
	fmt.Println(squares)
}
```

Sortie :

```
$ go run -race .
[0 1 4 9 16]
$ go fix -diff . | grep '^[-+]'
--- …/main.go (old)
+++ …/main.go (new)
-		wg.Add(1) // avant le go, dans la goroutine qui attendra
-		go func() {
-			defer wg.Done() // première ligne
+		wg.Go(func() {
-		}()
+		})
```

### Piège 1 : `Add` dans la goroutine

```go
for range 100 {
	go func() {
		wg.Add(1)          // ✗ trop tard
		defer wg.Done()
		…
	}()
}
wg.Wait()
```

`wg.Wait()` peut s'exécuter **avant** que les goroutines aient atteint leur `Add` : le compteur
vaut encore 0, `Wait` rend immédiatement, et `main` continue pendant que le travail n'a pas commencé.
Mesuré sur 100 goroutines, le programme affichait `fini` alors que seules 93, puis 58 avaient
compté. `go vet` signale ce cas (Go 1.25+) :

```
WaitGroup.Add called from inside new goroutine
```

Pour rendre le défaut visible à coup sûr, chaque goroutine tarde 5 ms avant son `Add`.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
	"time"
)

func main() {
	var wg sync.WaitGroup
	var done atomic.Int32 // entier sûr entre goroutines (leçon 7)
	for range 100 {
		go func() {
			time.Sleep(5 * time.Millisecond)
			wg.Add(1) // ✗ trop tard : Wait a déjà vu un compteur à 0
			defer wg.Done()
			done.Add(1)
		}()
	}
	wg.Wait()
	fmt.Println("faux  :", done.Load(), "tâches finies quand Wait rend")
	time.Sleep(50 * time.Millisecond)

	done.Store(0)
	var good sync.WaitGroup
	good.Add(100) // avant de lancer
	for range 100 {
		go func() {
			defer good.Done()
			time.Sleep(5 * time.Millisecond)
			done.Add(1)
		}()
	}
	good.Wait()
	fmt.Println("juste :", done.Load(), "tâches finies quand Wait rend")
}
```

Sortie :

```
$ go vet .
$ go run .
faux  : 0 tâches finies quand Wait rend
juste : 100 tâches finies quand Wait rend
```

### Piège 2 : compteur négatif

Un `Done` de trop (un `Done` dans deux chemins, ou `Add(1)` pour deux goroutines) fait paniquer :

```
panic: sync: negative WaitGroup counter
```

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"sync"
)

func check(id int) error {
	if id < 0 {
		return errors.New("identifiant négatif")
	}
	return nil
}

func twice(wg *sync.WaitGroup, id int) {
	defer wg.Done()
	if err := check(id); err != nil {
		fmt.Println("erreur :", err)
		wg.Done() // ✗ de trop : le defer s'en charge
		return
	}
}

func main() {
	defer func() { fmt.Println("panique :", recover()) }()
	var wg sync.WaitGroup
	wg.Add(1)
	twice(&wg, 1) // appel ordinaire, pour pouvoir récupérer la panique ici
	wg.Wait()
	fmt.Println("chemin normal : compteur revenu à 0")

	wg.Add(1)
	twice(&wg, -1)
}
```

Sortie :

```
chemin normal : compteur revenu à 0
erreur : identifiant négatif
panique : sync: negative WaitGroup counter
```

### Piège 3 : la copie

```go
func worker(wg sync.WaitGroup) { defer wg.Done() }   // ✗ reçoit une COPIE
```

Le `Done` décrémente la copie ; l'original n'atteint jamais 0, `Wait` bloque pour toujours. Un
`WaitGroup` (comme un `Mutex`, leçon 6) ne se copie **jamais** : on le passe par **pointeur**, ou
mieux, on ne le passe pas (la closure le capture). `go vet` le signale :

```
worker passes lock by value: sync.WaitGroup contains sync.noCopy
```

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"sync"
)

func byValue(wg sync.WaitGroup) { defer wg.Done() } // ✗ décrémente une copie

func byPointer(wg *sync.WaitGroup) { defer wg.Done() }

func main() {
	var wg sync.WaitGroup
	wg.Add(1)
	if len(os.Args) > 1 {
		go byPointer(&wg)
	} else {
		go byValue(wg)
	}
	wg.Wait() // avec la copie : attend pour toujours
	fmt.Println("terminé")
}
```

Sortie :

```
$ go vet .
main.go:9:17: byValue passes lock by value: sync.WaitGroup contains sync.noCopy
main.go:19:14: call of byValue copies lock value: sync.WaitGroup contains sync.noCopy
$ go build -o prog .
$ ./prog pointeur
terminé
$ ./prog 2>&1 | grep -E 'fatal|^goroutine'
fatal error: all goroutines are asleep - deadlock!
goroutine 1 [sync.WaitGroup.Wait]:
```

### Piège 4 : réutiliser avant la fin

Un `WaitGroup` peut être réutilisé **après** que `Wait` a rendu. Appeler `Add` pendant qu'un autre
`Wait` est en cours avec un compteur à zéro est une erreur de conception : la documentation
l'interdit, et le runtime panique quand il s'en aperçoit
(`sync: WaitGroup is reused before previous Wait has returned`). Un groupe = un `WaitGroup` = une attente.

Réutiliser le même groupe est permis si chaque vague est entièrement finie avant la suivante.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	xs := []int{1, 2, 3, 4}

	var wg sync.WaitGroup
	for wave := range 2 {
		for i := range xs {
			wg.Go(func() { xs[i] *= 10 })
		}
		wg.Wait() // la vague est finie : le groupe peut resservir
		fmt.Println("vague", wave, xs)
	}

	// Plus clair encore : un groupe par vague, déclaré dans la boucle.
	for wave := range 2 {
		var each sync.WaitGroup
		for i := range xs {
			each.Go(func() { xs[i] /= 10 })
		}
		each.Wait()
		fmt.Println("vague", wave, xs)
	}
}
```

Sortie :

```
vague 0 [10 20 30 40]
vague 1 [100 200 300 400]
vague 0 [10 20 30 40]
vague 1 [1 2 3 4]
```

### Collecter des résultats et des erreurs

`WaitGroup` ne transporte rien : il faut un endroit où les goroutines **déposent** leurs résultats.
Trois options, de la plus simple à la plus générale :

| Option | Quand |
|---|---|
| **une case de slice par goroutine** (`results[i] = …`) | nombre de tâches connu ; ordre des résultats = ordre des entrées |
| un **channel** bufferisé de capacité N, lu après `Wait` | idem, ordre d'arrivée |
| un **channel** lu **pendant** le travail, fermé par un coordinateur après `Wait` | flux de résultats, nombre inconnu (leçon 3, `merge`) |

Pour les erreurs : collecter, puis `errors.Join` (N2 L6). Pour s'**arrêter à la première erreur**
et annuler les autres, il faudra `context` et `errgroup` (leçons 8 et 9).

Les trois options sur les mêmes données, puis les erreurs réunies.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"slices"
	"strconv"
	"sync"
)

var inputs = []string{"3", "x", "10", "", "7"}

func main() {
	// 1. Une case par tâche : ordre des entrées conservé.
	values, errs := make([]int, len(inputs)), make([]error, len(inputs))
	var wg sync.WaitGroup
	for i, s := range inputs {
		wg.Go(func() { values[i], errs[i] = strconv.Atoi(s) })
	}
	wg.Wait()
	fmt.Println("cases  :", values)
	fmt.Println("erreurs réunies :")
	fmt.Println(errors.Join(errs...)) // les nil sont ignorées

	// 2. Un channel de capacité N, lu après Wait : ordre d'arrivée.
	ch := make(chan int, len(inputs))
	for _, s := range inputs {
		wg.Go(func() {
			if n, err := strconv.Atoi(s); err == nil {
				ch <- n
			}
		})
	}
	wg.Wait()
	close(ch)
	var got []int
	for n := range ch {
		got = append(got, n)
	}
	slices.Sort(got)
	fmt.Println("buffer :", got)

	// 3. Un channel lu pendant le travail, fermé par un coordinateur.
	stream := make(chan int)
	for _, s := range inputs {
		wg.Go(func() {
			if n, err := strconv.Atoi(s); err == nil {
				stream <- n
			}
		})
	}
	go func() { wg.Wait(); close(stream) }()
	sum := 0
	for n := range stream {
		sum += n
	}
	fmt.Println("flux   :", sum)
}
```

Sortie :

```
cases  : [3 0 10 0 7]
erreurs réunies :
strconv.Atoi: parsing "x": invalid syntax
strconv.Atoi: parsing "": invalid syntax
buffer : [3 7 10]
flux   : 20
```

## Exemple

```go
package main

import (
	"crypto/sha256"
	"errors"
	"fmt"
	"strings"
	"sync"
	"time"
)

type doc struct {
	name, body string
}

type result struct {
	name string
	sum  string
	err  error
}

// checksum simule un traitement qui peut échouer.
func checksum(d doc) (string, error) {
	time.Sleep(time.Duration(len(d.body)) * time.Millisecond) // durées différentes : ordre d'arrivée quelconque
	if strings.TrimSpace(d.body) == "" {
		return "", fmt.Errorf("%s : document vide", d.name)
	}
	return fmt.Sprintf("%x", sha256.Sum256([]byte(d.body)))[:12], nil
}

// processAll traite tous les documents en parallèle et rend les résultats
// DANS L'ORDRE DES ENTRÉES, plus toutes les erreurs réunies.
func processAll(docs []doc) ([]result, error) {
	results := make([]result, len(docs))
	var wg sync.WaitGroup
	for i, d := range docs {
		wg.Go(func() {
			sum, err := checksum(d)
			results[i] = result{name: d.name, sum: sum, err: err}
		})
	}
	wg.Wait() // après ce point, toutes les écritures dans results sont visibles

	var errs []error
	for _, r := range results {
		if r.err != nil {
			errs = append(errs, r.err)
		}
	}
	return results, errors.Join(errs...)
}

// processAllClassic : la même chose avec Add/Done, la forme d'avant Go 1.25.
func processAllClassic(docs []doc) []result {
	results := make([]result, len(docs))
	var wg sync.WaitGroup
	wg.Add(len(docs)) // AVANT de lancer les goroutines
	for i, d := range docs {
		go func() {
			defer wg.Done() // defer : Done est appelé même si checksum panique ou retourne tôt
			sum, err := checksum(d)
			results[i] = result{name: d.name, sum: sum, err: err}
		}()
	}
	wg.Wait()
	return results
}

func main() {
	docs := []doc{
		{"long.txt", strings.Repeat("go ", 30)},
		{"vide.txt", "   "},
		{"court.txt", "bonjour"},
		{"rien.txt", ""},
	}
	results, err := processAll(docs)
	for _, r := range results {
		if r.err == nil {
			fmt.Printf("%-10s %s\n", r.name, r.sum)
		}
	}
	fmt.Printf("erreurs :\n%v\n", err)

	same := processAllClassic(docs)
	fmt.Println("mêmes résultats :", same[0].sum == results[0].sum && same[2].sum == results[2].sum)
}
```

Sortie :

```
long.txt   410a2e575f1c
court.txt  2cb4b1431b84
erreurs :
vide.txt : document vide
rien.txt : document vide
mêmes résultats : true
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `results := make([]result, len(docs))` | Une case par tâche, allouée **avant** : aucune goroutine ne modifie le slice lui-même (pas d'`append` concurrent). |
| `results[i] = …` dans `wg.Go` | Chaque goroutine écrit **sa** case. `-race` silencieux. |
| Les `time.Sleep` de durées différentes | Les documents finissent dans un ordre quelconque ; les résultats sortent pourtant **dans l'ordre des entrées**, grâce à l'indice. |
| Lecture de `results` **après** `wg.Wait()` | Le modèle mémoire garantit que toutes les écritures sont visibles. |
| `errors.Join(errs...)` | Toutes les erreurs, pas seulement la première ; `nil` s'il n'y en a pas. |
| `processAllClassic` | `Add(len(docs))` **une fois**, avant la boucle ; `defer wg.Done()` en tête de goroutine. |
| `defer wg.Done()` | Si `checksum` paniquait, `Done` serait quand même appelé — mais la panique tuerait le programme de toute façon (leçon 12). |

## Erreurs fréquentes

1. **`wg.Add(1)` dans la goroutine lancée.**
2. **Oublier `Done`** dans un chemin de retour : `Wait` bloque pour toujours. `defer`.
3. **Un `Done` de trop** : `negative WaitGroup counter`.
4. **Passer un `WaitGroup` par valeur.**
5. **`append` sur un slice partagé** depuis plusieurs goroutines : race (et perte de valeurs).
6. **Lire les résultats avant `Wait`.**
7. **Croire que `WaitGroup` limite le nombre de goroutines** : il les compte, il ne les borne pas
   (leçon 9 : *worker pool*, sémaphore).

L'erreur 7 : un `WaitGroup` compte les goroutines, il ne les limite pas. Un channel de jetons, si.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

// peak lance n tâches et rend le nombre maximal de tâches simultanées ; limit = 0 : aucune limite.
func peak(n, limit int) int {
	var wg sync.WaitGroup
	var mu sync.Mutex // protège current et highest (leçon 6)
	current, highest := 0, 0
	tokens := make(chan struct{}, max(limit, 1))
	for range n {
		wg.Go(func() {
			if limit > 0 {
				tokens <- struct{}{}        // prendre un jeton
				defer func() { <-tokens }() // le rendre
			}
			mu.Lock()
			current++
			highest = max(highest, current)
			mu.Unlock()

			time.Sleep(20 * time.Millisecond)

			mu.Lock()
			current--
			mu.Unlock()
		})
	}
	wg.Wait()
	return highest
}

func main() {
	fmt.Println("sans limite :", peak(50, 0) > 10)
	fmt.Println("4 jetons    :", peak(50, 4))
}
```

Sortie :

```
sans limite : true
4 jetons    : 4
```

## Bonnes pratiques Go

- `wg.Go(f)` dans tout code neuf.
- Avec `Add`/`Done` : `Add` avant le `go`, `defer wg.Done()` en première ligne.
- Ne jamais copier un `WaitGroup` ; le capturer dans la closure plutôt que le passer.
- Pré-allouer un emplacement de résultat par tâche.
- `go vet` à chaque commit : il détecte deux des quatre pièges (`Add` dans la goroutine, copie).

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"sync"
)

// Map applique f à chaque élément, en parallèle ; résultats dans l'ordre, erreurs réunies.
// Le WaitGroup reste privé à la fonction : l'appelant ne voit qu'un appel synchrone.
func Map[T, R any](in []T, f func(T) (R, error)) ([]R, error) {
	out, errs := make([]R, len(in)), make([]error, len(in))
	var wg sync.WaitGroup
	for i, v := range in {
		wg.Go(func() {
			r, err := f(v)
			if err != nil {
				errs[i] = fmt.Errorf("élément %d : %w", i, err)
				return
			}
			out[i] = r
		})
	}
	wg.Wait()
	return out, errors.Join(errs...)
}

var errOdd = errors.New("impair")

func half(n int) (int, error) {
	if n%2 != 0 {
		return 0, errOdd
	}
	return n / 2, nil
}

func main() {
	fmt.Println(Map([]int{2, 4, 6}, half))
	out, err := Map([]int{2, 3, 5}, half)
	fmt.Println(out)
	fmt.Println(err)
	fmt.Println(errors.Is(err, errOdd))
}
```

Sortie :

```
[1 2 3] <nil>
[1 0 0]
élément 1 : impair
élément 2 : impair
true
```

## Ce que je dois retenir

- `WaitGroup` = compteur : `Add`, `Done`, `Wait`, et `Go` (1.25) qui fait les trois.
- Les écritures faites avant `Done` sont visibles après `Wait`.
- `Add` **avant** le `go` ; `Done` en `defer`.
- Ne jamais copier ; zéro-valeur utilisable.
- Pour les résultats : une case par goroutine ; pour les erreurs : `errors.Join`.

---

➡️ [Exercices](exercices.md)
