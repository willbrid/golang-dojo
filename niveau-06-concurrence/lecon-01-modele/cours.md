# Leçon 1 — Le modèle de concurrence

> Lancer une tâche en parallèle en Go tient en un mot : `go`. Cette facilité est un piège :
> elle donne l'impression que la concurrence est simple, alors que **raisonner** sur un
> programme concurrent est l'une des choses les plus difficiles du métier. Cette leçon pose le
> modèle — ce qu'est une goroutine, comment le runtime les exécute, et ce que « en même temps »
> veut dire — avant toute communication entre goroutines.

## Objectifs

1. Lancer des goroutines et comprendre leur cycle de vie.
2. Comprendre l'ordonnanceur M:N et le rôle de `GOMAXPROCS`.
3. Distinguer **concurrence** et **parallélisme**, et le mesurer.
4. Connaître les deux premiers pièges : `main` qui n'attend pas, et la closure qui capture.

## Explication

### Une goroutine

```go
go f(x)               // lance f(x) dans une nouvelle goroutine, et continue immédiatement
go func() { … }()     // idem avec une closure
```

Une **goroutine** est une fonction qui s'exécute indépendamment du reste du programme. Le mot
`go` ne bloque pas : l'appelant continue sans attendre, et sans recevoir de résultat (il n'y en a
pas : `x := go f()` n'existe pas). Communiquer un résultat demande un mécanisme — channels (leçons
2 à 4) ou mémoire partagée protégée (leçons 5 à 7).

Les arguments sont **évalués au moment du `go`**, dans la goroutine appelante, comme pour `defer`
(N2 L7) ; le corps s'exécute plus tard.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
)

func greet(name string) { fmt.Println("bonjour", name) }

func arg(s string) string { fmt.Println("argument évalué :", s); return s }

func main() {
	var wg sync.WaitGroup // attend les goroutines : expliqué plus bas

	// Une fonction ordinaire. L'argument est évalué ICI, avant de continuer.
	wg.Add(1)
	go func(name string) { defer wg.Done(); greet(name) }(arg("Ada"))
	fmt.Println("main continue sans attendre")
	wg.Wait()

	// Pas de résultat direct : la goroutine écrit dans une variable, lue après Wait.
	var length int
	wg.Go(func() { length = len("concurrence") })
	wg.Wait()
	fmt.Println("résultat :", length)

	// x := go len("a") // ERREUR : syntax error: unexpected keyword go, expected expression
}
```

Sortie :

```
argument évalué : Ada
main continue sans attendre
bonjour Ada
résultat : 11
```

### Ce qu'une goroutine coûte

Une goroutine n'est **pas** un thread du système. Elle démarre avec une pile de quelques
kilo-octets (2 Kio au minimum aujourd'hui), qui **grandit et rétrécit** à la demande. Créer une goroutine
coûte de l'ordre de la microseconde. On peut en avoir des **centaines de milliers** dans un même
processus — un serveur Go lance typiquement une goroutine par connexion.

Un thread du système, lui, réserve une pile de l'ordre du mégaoctet et son changement de contexte
passe par le noyau. C'est cette différence qui rend le style « une goroutine par tâche » viable.

Les durées dépendent de la machine ; l'ordre de grandeur, moins.

#### Programme complet

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"time"
)

func main() {
	const n = 100_000
	var wg sync.WaitGroup

	start := time.Now()
	for range n {
		wg.Go(func() { time.Sleep(300 * time.Millisecond) })
	}
	created := time.Since(start)
	fmt.Println("goroutines vivantes :", runtime.NumGoroutine() > n/2)
	wg.Wait()
	total := time.Since(start)

	fmt.Printf("création : %d ns par goroutine\n", created.Nanoseconds()/n)
	// 100 000 attentes de 300 ms l'une après l'autre dureraient plus de 8 heures.
	fmt.Println("tout est fini en moins de 2 s :", total < 2*time.Second)
	fmt.Println("restantes :", runtime.NumGoroutine()) // main
}
```

Sortie :

```
goroutines vivantes : true
création : 2495 ns par goroutine
tout est fini en moins de 2 s : true
restantes : 1
```

### L'ordonnanceur M:N

Le runtime de Go exécute **M** goroutines sur **N** threads du système. Trois notions :

| Lettre | Nom | Rôle |
|---|---|---|
| **G** | goroutine | le travail à faire |
| **M** | *machine* : un thread du système | ce qui exécute réellement du code |
| **P** | *processor* : un contexte d'exécution | le « droit » d'exécuter du Go ; il y en a `GOMAXPROCS` |

Chaque P a une file de goroutines prêtes. Un M doit tenir un P pour exécuter une goroutine. Quand
une goroutine **bloque** (lecture réseau, channel, verrou, `time.Sleep`), l'ordonnanceur la met de
côté et en exécute une autre sur le même P — sans immobiliser le thread. Quand un P n'a plus rien, il
**vole** du travail dans la file d'un autre (*work stealing*). Depuis Go 1.14, une goroutine qui
calcule longtemps sans jamais bloquer est **préemptée** (interrompue de force) pour ne pas
monopoliser son P.

Le développeur ne voit rien de tout cela : il écrit du code **bloquant**, simple à lire
(`n, err := conn.Read(buf)`), et le runtime en fait un programme non bloquant. C'est l'un des
choix de conception les plus importants de Go.

Avec un seul P, une boucle infinie de calcul n'empêche pas `main` de reprendre la main : elle est préemptée. Et
des goroutines qui dorment n'occupent pas de thread.

#### Programme complet

```go
package main

import (
	"fmt"
	"runtime"
	"runtime/pprof"
	"sync"
	"time"
)

func main() {
	fmt.Println("P :", runtime.GOMAXPROCS(0))

	go func() { // calcul sans fin, aucun appel bloquant
		for x := 0; ; x++ {
			_ = x
		}
	}()
	time.Sleep(20 * time.Millisecond)
	fmt.Println("main s'exécute malgré la boucle infinie")

	var wg sync.WaitGroup
	for range 1000 {
		wg.Go(func() { time.Sleep(50 * time.Millisecond) })
	}
	time.Sleep(20 * time.Millisecond)
	threads := pprof.Lookup("threadcreate").Count() // threads (M) créés depuis le début
	fmt.Println("goroutines :", runtime.NumGoroutine(), "— moins de 20 threads :", threads < 20)
	wg.Wait()
}
```

Sortie :

```
P : 1
main s'exécute malgré la boucle infinie
goroutines : 1002 — moins de 20 threads : true
```

### `GOMAXPROCS`

`GOMAXPROCS` est le nombre de P, donc le nombre de goroutines qui exécutent du code Go **au même
instant**, au maximum. Par défaut, c'est le nombre de cœurs logiques — et, depuis Go 1.25, sous
Linux, la **limite de CPU du conteneur** si elle est plus basse (sans descendre sous 2 sur une
machine qui a au moins 2 cœurs ; un conteneur limité à 2 CPU sur une machine de 64 cœurs
obtient `GOMAXPROCS=2`, ce qui évite des pauses dues au bridage). On le lit avec
`runtime.GOMAXPROCS(0)` et on le change avec la variable d'environnement `GOMAXPROCS`. Le
modifier dans le code est presque toujours une erreur.

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"runtime"
)

func main() {
	fmt.Println("cœurs logiques :", runtime.NumCPU())
	fmt.Println("GOMAXPROCS     :", runtime.GOMAXPROCS(0)) // 0 : lire sans modifier
	fmt.Printf("variable       : %q\n", os.Getenv("GOMAXPROCS"))
}
```

Sortie :

```
$ go build -o prog .
$ ./prog
cœurs logiques : 8
GOMAXPROCS     : 8
variable       : ""
$ GOMAXPROCS=2 ./prog
cœurs logiques : 8
GOMAXPROCS     : 2
variable       : "2"
```

### Concurrence ≠ parallélisme

- **Concurrence** : structurer un programme en tâches **indépendantes**, qui *peuvent* progresser
  chacune de leur côté. C'est une question de **conception**.
- **Parallélisme** : exécuter plusieurs choses **au même instant** sur plusieurs cœurs. C'est une
  question d'**exécution**.

Un programme concurrent avec `GOMAXPROCS=1` n'a aucun parallélisme, mais reste concurrent : un
serveur qui attend surtout le réseau gère parfaitement 10 000 connexions sur un seul cœur. À
l'inverse, un calcul pur ne gagne du temps que s'il y a du **parallélisme** — l'exemple de cette
leçon le mesure.

Huit tâches, avec un puis plusieurs P. Des attentes se superposent même sur un seul P (concurrence) ; du calcul
ne va plus vite qu'avec plusieurs P (parallélisme).

#### Programme complet

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"time"
)

func wait() { time.Sleep(50 * time.Millisecond) }

func compute() {
	n := 0
	for i := range 100_000_000 {
		n += i % 7
	}
	_ = n
}

// eight lance f huit fois en même temps et compare à huit fois de suite.
func eight(f func()) float64 {
	start := time.Now()
	for range 8 {
		f()
	}
	seq := time.Since(start)

	start = time.Now()
	var wg sync.WaitGroup
	for range 8 {
		wg.Go(f)
	}
	wg.Wait()
	return float64(seq) / float64(time.Since(start))
}

func main() {
	fmt.Printf("P = %d : attentes ×%.1f, calcul ×%.1f\n", runtime.GOMAXPROCS(0), eight(wait), eight(compute))
}
```

Sortie :

```
$ go build -o prog .
$ GOMAXPROCS=1 ./prog
P = 1 : attentes ×8.0, calcul ×1.1
$ GOMAXPROCS=4 ./prog
P = 4 : attentes ×7.9, calcul ×3.4
```

### Piège 1 : `main` n'attend personne

```go
func main() {
	go fmt.Println("bonjour")
}   // le programme se termine ici — la goroutine n'a probablement rien affiché
```

Quand `main` se termine, le programme s'arrête, **toutes** les goroutines avec, sans prévenir et
sans exécuter leurs `defer`. Il faut donc **attendre** explicitement. `time.Sleep` n'est pas une
attente : c'est un pari sur la durée.

L'outil le plus simple pour attendre un groupe de goroutines est `sync.WaitGroup`, détaillé à la
leçon 5. On l'utilise dès maintenant sous sa forme la plus simple (Go 1.25) :

```go
var wg sync.WaitGroup
wg.Go(func() { fmt.Println("bonjour") })   // lance la fonction dans une goroutine et la compte
wg.Wait()                                    // attend que toutes celles lancées par wg.Go soient finies
```

La goroutine a un `defer` : il n'est exécuté que si on l'attend.

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"sync"
	"time"
)

func main() {
	var wg sync.WaitGroup
	wg.Go(func() {
		defer fmt.Println("defer de la goroutine")
		time.Sleep(20 * time.Millisecond)
		fmt.Println("travail terminé")
	})
	if len(os.Args) > 1 {
		wg.Wait()
	}
	fmt.Println("fin de main") // le programme s'arrête ici, avec toutes ses goroutines
}
```

Sortie :

```
$ go build -o prog .
$ ./prog
fin de main
$ ./prog attendre
travail terminé
defer de la goroutine
fin de main
```

### Piège 2 : ce que la closure capture

```go
for i := range 3 {
	wg.Go(func() { fmt.Println(i) })
}
```

Depuis Go 1.22, chaque tour de boucle a **sa propre** variable `i` (N5 L2) : on obtient bien 0,
1 et 2 — **dans un ordre quelconque**. Mais une closure capture toujours des **variables**, pas
des valeurs : si plusieurs goroutines capturent la **même** variable et que l'une d'elles l'écrit,
c'est une *data race* (leçon 10).

```go
total := 0
for i := range 3 {
	wg.Go(func() { total += i })   // ✗ trois goroutines écrivent la MÊME variable : data race
}
```

Le résultat est imprévisible, et `go run -race` le signale. La solution de l'exemple ci-dessous :
donner à chaque goroutine **sa propre case** pour écrire, et ne lire qu'après le `Wait`.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var wg sync.WaitGroup

	// Chaque tour a sa variable i, et chaque goroutine écrit SA case.
	seen := make([]int, 3)
	for i := range 3 {
		wg.Go(func() { seen[i] = i * 10 })
	}
	wg.Wait()
	fmt.Println(seen)

	// Une même variable capturée par toutes : data race. Le résultat est imprévisible.
	total := 0
	for range 1000 {
		wg.Go(func() { total++ }) // lire, ajouter, écrire : des additions se perdent
	}
	wg.Wait()
	fmt.Println("au plus 1000 :", total <= 1000)
}
```

Sortie :

```
$ go run .
[0 10 20]
au plus 1000 : true
$ go run -race . 2>&1 | grep -E 'RACE|Found'
WARNING: DATA RACE
WARNING: DATA RACE
Found 2 data race(s)
```

### L'ordre n'existe pas

Entre deux goroutines, il n'y a **aucun ordre** garanti sans synchronisation explicite. Un
programme qui affiche « toujours » le même ordre sur votre machine peut en afficher un autre en
production, sous charge, ou avec une autre version de Go. Tout raisonnement du type « celle-ci
démarre avant, donc… » est faux.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
)

// arrivals lance n goroutines et note leur ordre de passage.
func arrivals(n int) string {
	var wg sync.WaitGroup
	var mu sync.Mutex // protège order (leçon 6)
	order := ""
	for i := range n {
		wg.Go(func() {
			mu.Lock()
			defer mu.Unlock()
			order += fmt.Sprint(i)
		})
	}
	wg.Wait()
	return order
}

func main() {
	count := map[string]int{}
	for range 1000 {
		count[arrivals(4)]++
	}
	fmt.Println("ordres différents observés :", len(count) > 1)
	fmt.Println("« 0123 » majoritaire       :", count["0123"] > 500)
}
```

Sortie :

```
ordres différents observés : true
« 0123 » majoritaire       : false
```

## Exemple

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
	"time"
)

// countPrimes compte les nombres premiers de [lo, hi) — volontairement naïf : du calcul pur.
func countPrimes(lo, hi int) int {
	n := 0
	for x := max(lo, 2); x < hi; x++ {
		prime := true
		for d := 2; d*d <= x; d++ {
			if x%d == 0 {
				prime = false
				break
			}
		}
		if prime {
			n++
		}
	}
	return n
}

// parallel découpe [0, limit) en parts tranches, une goroutine par tranche.
func parallel(limit, parts int) int {
	counts := make([]int, parts) // une case par goroutine : aucune donnée partagée en écriture
	var wg sync.WaitGroup
	step := limit / parts
	for i := range parts {
		lo, hi := i*step, (i+1)*step
		if i == parts-1 {
			hi = limit
		}
		wg.Go(func() { counts[i] = countPrimes(lo, hi) })
	}
	wg.Wait()
	total := 0
	for _, c := range counts {
		total += c
	}
	return total
}

func main() {
	const limit = 3_000_000
	fmt.Println("GOMAXPROCS :", runtime.GOMAXPROCS(0), "— cœurs logiques :", runtime.NumCPU())

	start := time.Now()
	seq := countPrimes(0, limit)
	tSeq := time.Since(start)
	fmt.Printf("séquentiel        : %d premiers en %v\n", seq, tSeq.Round(time.Millisecond))

	for _, parts := range []int{2, 4, 8, 64} {
		start = time.Now()
		got := parallel(limit, parts)
		d := time.Since(start)
		fmt.Printf("%2d goroutines     : %d premiers en %v (×%.1f)\n", parts, got, d.Round(time.Millisecond), float64(tSeq)/float64(d))
	}
}
```

Sortie sur la machine de rédaction (Intel i5-8265U : 4 cœurs physiques, 8 logiques) :

```
GOMAXPROCS : 8 — cœurs logiques : 8
séquentiel        : 216816 premiers en 2.949s
 2 goroutines     : 216816 premiers en 1.686s (×1.7)
 4 goroutines     : 216816 premiers en 944ms (×3.1)
 8 goroutines     : 216816 premiers en 610ms (×4.8)
64 goroutines     : 216816 premiers en 539ms (×5.5)
```

Et avec `GOMAXPROCS=1 go run .` :

```
GOMAXPROCS : 1 — cœurs logiques : 8
séquentiel        : 216816 premiers en 2.74s
 2 goroutines     : 216816 premiers en 2.7s (×1.0)
 4 goroutines     : 216816 premiers en 2.961s (×0.9)
 8 goroutines     : 216816 premiers en 2.755s (×1.0)
64 goroutines     : 216816 premiers en 2.729s (×1.0)
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `counts := make([]int, parts)` | Chaque goroutine écrit **sa** case `counts[i]` : pas de variable partagée en écriture, pas de race. `go run -race .` est silencieux. |
| `lo, hi` calculés **avant** `wg.Go` | Chaque closure capture ses propres `lo`, `hi`, `i` (variables du tour de boucle). |
| `wg.Wait()` avant de lire `counts` | Lire `counts` avant la fin des goroutines serait une race. |
| ×1,7 avec 2, ×3,1 avec 4 | Presque linéaire tant qu'il y a des cœurs **physiques** libres. |
| ×4,8 avec 8 | Seulement 4 cœurs physiques : l'*hyperthreading* n'apporte pas un vrai cœur de plus. |
| ×5,5 avec 64 | Mieux qu'avec 8 : les tranches hautes contiennent des nombres plus grands, donc plus longs à tester. Avec 8 tranches, la dernière finit loin après les autres (**déséquilibre de charge**) ; avec 64 petites tranches, l'ordonnanceur répartit mieux. |
| `GOMAXPROCS=1` : ×1,0 partout | Le programme est toujours **concurrent** (64 goroutines), mais il n'y a plus de **parallélisme** : le calcul ne va pas plus vite. |

## Erreurs fréquentes

1. **Laisser `main` se terminer** sans attendre ses goroutines.
2. **`time.Sleep` pour « attendre »** une goroutine.
3. **Écrire une variable partagée** depuis plusieurs goroutines sans synchronisation.
4. **Supposer un ordre d'exécution** entre goroutines.
5. **Lancer une goroutine sans savoir comment elle se termine** — la fuite de goroutine (leçon 10).
6. **Paralléliser du travail minuscule** : le coût de coordination dépasse le gain.
7. **Croire que plus de goroutines = plus rapide** pour du calcul pur : au-delà du nombre de
   cœurs, on ne gagne qu'en équilibrage de charge.
8. **Modifier `GOMAXPROCS` dans le code** pour « optimiser ».

L'erreur 6 en chiffres : une goroutine par addition, contre une simple boucle.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func main() {
	const n = 200_000
	xs := make([]int, n)

	start := time.Now()
	for i := range xs {
		xs[i]++
	}
	loop := time.Since(start)

	start = time.Now()
	var wg sync.WaitGroup
	for i := range xs {
		wg.Go(func() { xs[i]++ }) // correct, mais le travail est minuscule
	}
	wg.Wait()
	many := time.Since(start)

	fmt.Println("tout vaut 2 :", xs[0] == 2 && xs[n-1] == 2)
	fmt.Printf("une goroutine par élément : %d fois plus lent\n", many/loop)
}
```

Sortie :

```
tout vaut 2 : true
une goroutine par élément : 114 fois plus lent
```

## Bonnes pratiques Go

- Chaque `go` doit avoir une réponse claire à : **quand et comment cette goroutine se termine-t-elle ?**
- Préférer des fonctions **synchrones** ; laisser l'appelant décider de les lancer en goroutine
  (*Code Review Comments*, « Synchronous Functions »).
- Donner à chaque goroutine ses propres données, ou synchroniser explicitement l'accès partagé.
- Lancer **tout** programme concurrent avec `-race` pendant le développement.
- Mesurer le gain d'une parallélisation avant de la garder.

La fonction utile est synchrone, donc simple à tester ; c'est l'appelant qui décide de la lancer en parallèle, et
qui attend la fin.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"sync"
)

// CountWords est synchrone : elle rend son résultat, sans goroutine cachée.
func CountWords(text string) int { return len(strings.Fields(text)) }

func main() {
	texts := []string{"un deux", "trois", "quatre cinq six"}

	counts := make([]int, len(texts)) // une case par goroutine
	var wg sync.WaitGroup
	for i, text := range texts {
		wg.Go(func() { counts[i] = CountWords(text) }) // se termine quand CountWords rend
	}
	wg.Wait() // aucune goroutine ne survit à cette ligne

	for i, n := range counts {
		fmt.Println(texts[i], "→", n)
	}
}
```

Sortie :

```
un deux → 2
trois → 1
quatre cinq six → 3
```

## Ce que je dois retenir

- `go f()` lance `f` dans une goroutine, sans attendre et sans résultat.
- Une goroutine coûte quelques kilo-octets : on peut en lancer des centaines de milliers.
- Ordonnanceur M:N : goroutines (G) sur threads (M) via `GOMAXPROCS` contextes (P).
- Concurrence = structure ; parallélisme = exécution simultanée.
- `main` qui se termine tue toutes les goroutines.
- Aucun ordre entre goroutines sans synchronisation.
- Une variable écrite par plusieurs goroutines sans protection = *data race*.

---

➡️ [Exercices](exercices.md)
