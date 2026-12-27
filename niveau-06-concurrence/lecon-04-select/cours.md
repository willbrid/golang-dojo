# Leçon 4 — `select`

> Avec un seul channel, une goroutine ne peut faire qu'une chose : attendre **ce** channel. Un
> serveur réel attend plusieurs choses à la fois : une requête, un délai, un ordre d'arrêt, une
> tâche périodique. `select` est l'instruction qui attend **le premier** de plusieurs événements.
> C'est elle qui transforme les channels en outil de conception.

## Objectifs

1. Attendre plusieurs opérations de channel avec `select`.
2. Poser un délai (`time.After`) et faire une opération non bloquante (`default`).
3. Désactiver un cas avec un channel nil.
4. Écrire une **boucle de service** : `for` + `select` + un signal d'arrêt.

## Explication

### La forme

```go
select {
case v := <-a:
	// a a fourni une valeur
case b <- x:
	// l'envoi sur b a réussi
case v, ok := <-c:
	// réception avec détection de fermeture
}
```

`select` évalue toutes les opérations de ses `case`, puis :

- si **une seule** est prête, il l'exécute ;
- si **plusieurs** sont prêtes, il en choisit une **au hasard** (uniformément) — pas la première
  écrite. Ce hasard est voulu : il empêche qu'un channel très actif affame les autres ;
- si **aucune** n'est prête, il **bloque** jusqu'à ce que l'une le devienne — sauf s'il y a un `default`.

`select {}` sans aucun cas bloque pour toujours.

#### Programme complet

```go
package main

import "fmt"

func main() {
	a, b, c := make(chan int, 1), make(chan string, 1), make(chan bool)

	// Un seul cas prêt : la réception sur a.
	a <- 1
	select {
	case v := <-a:
		fmt.Println("a :", v)
	case ok := <-c:
		fmt.Println("c :", ok)
	}

	// Un envoi peut être un cas, au même titre qu'une réception.
	select {
	case b <- "déposé":
		fmt.Println("envoi réussi, b contient", len(b))
	case <-c:
	}

	// Réception avec détection de fermeture.
	close(c)
	select {
	case v, ok := <-c:
		fmt.Println("c :", v, ok)
	}

	// Plusieurs cas prêts : choix au hasard, chacun finit par être servi.
	x, y := make(chan int, 1000), make(chan int, 1000)
	for i := range 1000 {
		x <- i
		y <- i
	}
	nx, ny := 0, 0
	for range 1000 {
		select {
		case <-x:
			nx++
		case <-y:
			ny++
		}
	}
	fmt.Println("chacun servi plus de 300 fois sur 1000 :", nx > 300 && ny > 300)
}
```

Sortie :

```
a : 1
envoi réussi, b contient 1
c : false false
chacun servi plus de 300 fois sur 1000 : true
```

### Un délai

```go
select {
case v := <-res:
	return v, nil
case <-time.After(2 * time.Second):
	return "", ErrTimeout
}
```

`time.After(d)` rend un channel qui recevra une valeur après `d`. Le premier arrivé gagne. Depuis
Go 1.23, la minuterie créée par `time.After` est récupérée par le ramasse-miettes dès qu'elle n'est
plus référencée, même si elle n'a pas expiré : l'ancien conseil « ne pas utiliser `time.After` dans
une boucle » ne vaut plus pour la mémoire. Dans une boucle **serrée**, un `time.NewTimer` réutilisé
reste plus économe.

Attention : abandonner l'attente ne **stoppe pas** le travail. La goroutine qui calcule continue,
et si elle envoie sur un channel non bufferisé que plus personne ne lit, elle fuit (leçon 3) — d'où
le channel de capacité 1 dans l'exemple. Pour vraiment **annuler** le travail, il faut `context`
(leçon 8).

Le délai fait cesser l'**attente** ; le compteur montre que le travail, lui, va jusqu'au bout. (`atomic.Int32` est un
entier sûr pour plusieurs goroutines : leçon 7.)

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"sync/atomic"
	"time"
)

var (
	errTimeout = errors.New("délai dépassé")
	finished   atomic.Int32 // travaux menés à leur terme
)

func work(d time.Duration) <-chan string {
	res := make(chan string, 1) // capacité 1 : l'envoi aboutit même si personne n'attend plus
	go func() {
		time.Sleep(d)
		finished.Add(1)
		res <- "résultat"
	}()
	return res
}

func wait(res <-chan string, limit time.Duration) (string, error) {
	select {
	case v := <-res:
		return v, nil
	case <-time.After(limit):
		return "", errTimeout
	}
}

func main() {
	fmt.Println(wait(work(5*time.Millisecond), time.Second))
	fmt.Println(wait(work(100*time.Millisecond), 20*time.Millisecond))
	fmt.Println("terminés au moment du délai :", finished.Load())
	time.Sleep(200 * time.Millisecond)
	fmt.Println("terminés plus tard          :", finished.Load())
}
```

Sortie :

```
résultat <nil>
 délai dépassé
terminés au moment du délai : 1
terminés plus tard          : 2
```

### Une opération non bloquante : `default`

```go
select {
case events <- e:
	// envoyé
default:
	// buffer plein : on n'attend pas, on abandonne l'événement (ou on compte une perte)
}
```

Le cas `default` s'exécute si aucun autre n'est prêt **immédiatement**. C'est la seule façon
correcte de « tenter » un envoi ou une réception — bien mieux que `if len(ch) < cap(ch)`, qui est
périmé aussitôt lu (leçon 3). Usage typique : des métriques ou des journaux qu'on préfère perdre
plutôt que de ralentir le chemin principal.

Piège : un `for { select { … default: } }` sans rien de bloquant tourne à **100 % du CPU** (attente
active). Si la boucle doit attendre, pas de `default`.

#### Programme complet

```go
package main

import "fmt"

// metrics garde les événements dans un buffer, et compte ceux qu'elle a dû abandonner.
type metrics struct {
	events  chan string
	dropped int // une seule goroutine appelle record dans ce programme
}

func (m *metrics) record(e string) {
	select {
	case m.events <- e:
	default:
		m.dropped++ // jamais d'attente sur le chemin principal
	}
}

// next tente une réception.
func (m *metrics) next() (string, bool) {
	select {
	case e := <-m.events:
		return e, true
	default:
		return "", false
	}
}

func main() {
	m := &metrics{events: make(chan string, 2)}
	for _, e := range []string{"début", "clic", "clic", "fin"} {
		m.record(e)
	}
	fmt.Println("perdus :", m.dropped)
	for e, ok := m.next(); ok; e, ok = m.next() {
		fmt.Println("lu :", e)
	}
	_, ok := m.next()
	fmt.Println("reste-t-il quelque chose ?", ok)
}
```

Sortie :

```
perdus : 2
lu : début
lu : clic
reste-t-il quelque chose ? false
```

### Désactiver un cas : le channel nil

Une opération sur un channel nil bloque pour toujours (leçon 2) ; dans un `select`, son cas n'est
donc **jamais choisi**. On s'en sert pour désactiver dynamiquement un cas : quand un channel est
fermé, on met la variable à `nil`, et `select` ne le regarde plus.

```go
for a != nil || b != nil {
	select {
	case v, ok := <-a:
		if !ok { a = nil; continue }
		…
	case v, ok := <-b:
		if !ok { b = nil; continue }
		…
	}
}
```

Sans ce `a = nil`, un channel fermé serait **toujours prêt** (il rend immédiatement la zéro-valeur),
et la boucle tournerait à vide en le choisissant sans cesse.

Ici, le channel nil sert à l'envoi : tant qu'il n'y a rien à envoyer, `dst` vaut nil et son cas est ignoré.

#### Programme complet

```go
package main

import "fmt"

// relay transmet in vers out sans jamais bloquer l'émetteur : les valeurs en trop attendent dans pending.
func relay(in <-chan int, out chan<- int) {
	defer close(out)
	var pending []int
	for in != nil || len(pending) > 0 {
		var dst chan<- int // nil : cas d'envoi désactivé
		var next int
		if len(pending) > 0 {
			dst, next = out, pending[0]
		}
		select {
		case v, ok := <-in:
			if !ok {
				in = nil // fermé : ne plus le regarder
				continue
			}
			pending = append(pending, v)
		case dst <- next:
			pending = pending[1:]
		}
	}
}

func main() {
	in, out := make(chan int), make(chan int)
	go relay(in, out)

	for i := range 5 { // cinq envois alors que personne ne lit encore out
		in <- i
	}
	close(in)
	for v := range out {
		fmt.Print(v, " ")
	}
	fmt.Println()
}
```

Sortie :

```
0 1 2 3 4
```

### La boucle de service

La structure la plus répandue d'une goroutine de longue durée :

```go
for {
	select {
	case req := <-requests:
		handle(req)
	case <-ticker.C:
		periodic()
	case <-quit:
		cleanup()
		return
	}
}
```

Une goroutine, **un** état qu'elle seule possède, et des événements qui arrivent par channels.
`quit` est en général un `chan struct{}` **fermé** pour donner l'ordre d'arrêt : une fermeture est
reçue par **tous** les récepteurs, alors qu'un envoi n'en réveille qu'un. La leçon 8 remplacera ce
`quit` par `ctx.Done()`, qui fonctionne exactement ainsi.

`time.NewTicker(d)` envoie une valeur toutes les `d` sur `ticker.C` ; si le récepteur est trop lent,
des tops sont abandonnés. On l'arrête (`defer ticker.Stop()`) quand on n'en a plus besoin. Avant
Go 1.23, un ticker oublié n'était jamais récupéré ; depuis, le ramasse-miettes le récupère dès qu'il
n'est plus référencé, et `Stop` n'est plus nécessaire pour la mémoire. L'écrire reste une bonne
habitude : l'arrêt est immédiat et visible.

Trois goroutines de service écoutent le même `quit` : une seule fermeture les arrête toutes.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func service(requests <-chan int, quit <-chan struct{}) (handled, ticks int) {
	ticker := time.NewTicker(10 * time.Millisecond)
	defer ticker.Stop()
	for {
		select {
		case <-requests:
			handled++ // état possédé par cette seule goroutine : pas de verrou
		case <-ticker.C:
			ticks++
		case <-quit:
			return handled, ticks
		}
	}
}

func main() {
	requests, quit := make(chan int), make(chan struct{})
	var wg sync.WaitGroup
	handled, ticks := make([]int, 3), make([]int, 3)
	for i := range 3 {
		wg.Go(func() { handled[i], ticks[i] = service(requests, quit) })
	}

	for i := range 30 {
		requests <- i
	}
	time.Sleep(55 * time.Millisecond)
	close(quit) // reçu par les trois
	wg.Wait()   // attendre leur fin réelle

	fmt.Println("requêtes traitées :", handled[0]+handled[1]+handled[2])
	fmt.Println("chacun a eu des tops :", ticks[0] > 0 && ticks[1] > 0 && ticks[2] > 0)
}
```

Sortie :

```
requêtes traitées : 30
chacun a eu des tops : true
```

## Exemple

```go
package main

import (
	"errors"
	"fmt"
	"time"
)

var ErrTimeout = errors.New("délai dépassé")

// fetch simule un appel lent. Le résultat part sur un channel de capacité 1 :
// si l'appelant abandonne, la goroutine peut quand même terminer (leçon 3).
func fetch(d time.Duration, v string) <-chan string {
	ch := make(chan string, 1)
	go func() {
		time.Sleep(d)
		ch <- v
	}()
	return ch
}

// withTimeout attend un résultat, ou abandonne après limit.
func withTimeout(res <-chan string, limit time.Duration) (string, error) {
	select {
	case v := <-res:
		return v, nil
	case <-time.After(limit):
		return "", ErrTimeout
	}
}

// tryPublish n'attend jamais : si le buffer est plein, l'événement est abandonné.
func tryPublish(events chan<- string, e string) bool {
	select {
	case events <- e:
		return true
	default:
		return false
	}
}

// mergeTwo lit a et b jusqu'à ce que les DEUX soient fermés.
// Un channel fermé est remplacé par nil : son cas ne sera plus jamais choisi.
func mergeTwo(a, b <-chan int) []int {
	var out []int
	for a != nil || b != nil {
		select {
		case v, ok := <-a:
			if !ok {
				a = nil
				continue
			}
			out = append(out, v)
		case v, ok := <-b:
			if !ok {
				b = nil
				continue
			}
			out = append(out, v)
		}
	}
	return out
}

func main() {
	// 1. Délai.
	for _, d := range []time.Duration{10 * time.Millisecond, 300 * time.Millisecond} {
		v, err := withTimeout(fetch(d, fmt.Sprint("réponse en ", d)), 100*time.Millisecond)
		fmt.Printf("%q %v\n", v, err)
	}

	// 2. Envoi non bloquant.
	events := make(chan string, 2)
	for i := range 4 {
		fmt.Printf("événement %d publié : %v\n", i, tryPublish(events, fmt.Sprint("e", i)))
	}

	// 3. Fusion jusqu'à fermeture des deux sources.
	a, b := make(chan int), make(chan int)
	go func() { defer close(a); a <- 1; a <- 2 }()
	go func() { defer close(b); b <- 10 }()
	got := mergeTwo(a, b)
	fmt.Println(len(got), "valeurs reçues")

	// 4. Boucle de service : un ticker, un channel de travail, un signal d'arrêt.
	work := make(chan string)
	quit := make(chan struct{})
	done := make(chan struct{})
	go func() {
		defer close(done)
		tick := time.NewTicker(40 * time.Millisecond)
		defer tick.Stop()
		processed := 0
		for {
			select {
			case w := <-work:
				processed++
				_ = w
			case <-tick.C:
				// tâche périodique (ici : rien ; en vrai, un vidage de cache, une métrique…)
			case <-quit:
				fmt.Println("arrêt après", processed, "tâches")
				return
			}
		}
	}()
	for i := range 3 {
		work <- fmt.Sprint("tâche ", i)
	}
	close(quit)
	<-done
}
```

Sortie :

```
"réponse en 10ms" <nil>
"" délai dépassé
événement 0 publié : true
événement 1 publié : true
événement 2 publié : false
événement 3 publié : false
3 valeurs reçues
arrêt après 3 tâches
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `fetch` rend un channel de capacité 1 | Quand `withTimeout` abandonne, la goroutine de `fetch` peut quand même déposer son résultat et se terminer : pas de fuite. |
| `withTimeout` | Le patron du délai en cinq lignes. Le travail lent **continue** en arrière-plan : on a cessé d'attendre, pas annulé. |
| `tryPublish` avec `default` | Les deux premiers envois remplissent le buffer, les suivants sont abandonnés sans bloquer. |
| `mergeTwo` et `a = nil` | Un channel fermé désactivé ; la boucle se termine quand les deux le sont. On n'affiche que le **nombre** de valeurs : leur **ordre** dépend du hasard de `select`. |
| La boucle de service | Trois sources d'événements, une seule goroutine : `processed` n'a pas besoin de verrou. |
| `defer tick.Stop()` | Le ticker est arrêté quand la boucle se termine. |
| `close(quit)` puis `<-done` | L'ordre d'arrêt, puis l'attente que la goroutine ait **vraiment** fini (son affichage compris) avant que `main` se termine. |
| `arrêt après 3 tâches` | Chaque envoi sur `work` (non bufferisé) est un rendez-vous : les trois tâches sont reçues **avant** que `close(quit)` ne s'exécute. |

## Erreurs fréquentes

1. **Croire que `select` choisit le premier cas** quand plusieurs sont prêts.
2. **Un `default` dans une boucle d'attente** : 100 % de CPU.
3. **Un channel fermé non désactivé** dans un `select` en boucle : il est choisi sans cesse.
4. **Croire que le délai annule le travail.**
5. **Un résultat sur un channel non bufferisé** derrière un délai : fuite de la goroutine.
6. **Laisser tourner un ticker** encore référencé dont on n'a plus besoin.
7. **Arrêter une boucle par un envoi** sur `quit` quand plusieurs goroutines l'écoutent : une seule
   est réveillée. Fermer.
8. **Ne pas attendre la fin** de la goroutine après lui avoir demandé de s'arrêter.

Les erreurs 1, 4 et 7. Pour la dernière, un envoi ne réveille qu'un des trois auditeurs.

#### Programme complet

```go
package main

import (
	"fmt"
	"runtime"
	"time"
)

func listeners(n int) chan struct{} {
	quit := make(chan struct{})
	for range n {
		go func() { <-quit }()
	}
	return quit
}

func main() {
	// 1. L'ordre des cas ne donne aucune priorité. Pour prioriser : deux select.
	urgent, normal := make(chan string, 1), make(chan string, 1)
	urgent <- "urgent"
	normal <- "normal"
	select {
	case m := <-urgent: // d'abord, une tentative sur le channel prioritaire
		fmt.Println(m)
	default:
		select { // puis l'attente des deux
		case m := <-urgent:
			fmt.Println(m)
		case m := <-normal:
			fmt.Println(m)
		}
	}

	// 7. Envoyer ou fermer.
	before := runtime.NumGoroutine()
	quit := listeners(3)
	quit <- struct{}{}
	time.Sleep(20 * time.Millisecond)
	fmt.Println("après un envoi     :", runtime.NumGoroutine()-before, "encore en attente")
	close(quit)
	time.Sleep(20 * time.Millisecond)
	fmt.Println("après la fermeture :", runtime.NumGoroutine()-before)
}
```

Sortie :

```
urgent
après un envoi     : 2 encore en attente
après la fermeture : 0
```

## Bonnes pratiques Go

- `for` + `select` + cas d'arrêt : la structure de toute goroutine de longue durée.
- Arrêter par **fermeture** d'un channel (puis `ctx.Done()`, leçon 8).
- `default` seulement pour une tentative ponctuelle, jamais pour attendre.
- Mettre à `nil` un channel fermé qu'on continue de surveiller.
- Chaque délai doit dire ce qu'il advient du travail abandonné.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"sync"
	"time"
)

// Batcher regroupe des messages : un lot part quand il est plein, ou à intervalle régulier.
type Batcher struct {
	in   chan string
	quit chan struct{}
	done chan struct{}
	once sync.Once // Stop peut être appelée deux fois sans paniquer (leçon 7)
}

func NewBatcher(size int, every time.Duration, flush func([]string)) *Batcher {
	b := &Batcher{in: make(chan string), quit: make(chan struct{}), done: make(chan struct{})}
	go b.loop(size, every, flush)
	return b
}

func (b *Batcher) loop(size int, every time.Duration, flush func([]string)) {
	defer close(b.done)
	tick := time.NewTicker(every)
	defer tick.Stop()
	var batch []string
	send := func() {
		if len(batch) > 0 {
			flush(batch)
			batch = nil
		}
	}
	for {
		select {
		case m := <-b.in:
			if batch = append(batch, m); len(batch) == size {
				send()
			}
		case <-tick.C:
			send()
		case <-b.quit:
			send() // ne rien perdre à l'arrêt
			return
		}
	}
}

func (b *Batcher) Add(m string) { b.in <- m }

// Stop demande l'arrêt et attend que le dernier lot soit parti.
func (b *Batcher) Stop() {
	b.once.Do(func() { close(b.quit) })
	<-b.done
}

func main() {
	b := NewBatcher(3, time.Hour, func(ms []string) { fmt.Println("lot :", strings.Join(ms, " ")) })
	for _, m := range strings.Fields("a b c d e f g") {
		b.Add(m)
	}
	b.Stop()
	b.Stop()
	fmt.Println("arrêté")
}
```

Sortie :

```
lot : a b c
lot : d e f
lot : g
arrêté
```

## Ce que je dois retenir

- `select` attend le premier cas prêt ; plusieurs prêts → choix **aléatoire**.
- `case <-time.After(d)` : un délai.
- `default` : opération non bloquante.
- Un channel nil désactive son cas ; un channel fermé est toujours prêt.
- Boucle de service : `for { select { …; case <-quit: return } }`.
- Abandonner une attente n'arrête pas le travail : il faut `context`.

---

➡️ [Exercices](exercices.md)
