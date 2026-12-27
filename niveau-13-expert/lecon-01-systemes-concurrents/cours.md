# Module 1 — Systèmes concurrents

> Le niveau 6 a donné les briques : goroutines, canaux, verrous, `context`, et les pathologies à éviter.
> Ce module change d'échelle : comment **concevoir** un composant concurrent dont on peut affirmer qu'il est
> correct, au lieu d'espérer qu'il l'est parce que les tests passent. La méthode tient en trois gestes :
> - écrire l'**état** et ses **invariants** avant le code ;
> - **justifier** par une preuve informelle que chaque opération les préserve et que personne n'attend
>   indéfiniment ;
> - **tester** ces invariants, pas seulement des exemples.
>
> Le module le fait sur un pool de ressources borné. Il montre qu'un défaut de conception passe à travers
> `-race` **et** à travers les invariants internes, et qu'il faut un invariant qui relie le composant au
> monde extérieur pour le voir.

## Objectifs

- Décrire un composant concurrent par son état, ses invariants et ses propriétés de progrès.
- Raisonner avec le modèle mémoire de Go : sections critiques, relations « arrivé-avant », transfert de
  propriété.
- Écrire une preuve informelle : chaque opération préserve les invariants, chaque attente se termine.
- Repérer les fenêtres de course **logiques**, celles que le détecteur de races ne voit pas.
- Tester les invariants sous contrainte, y compris ceux qui portent sur l'extérieur du composant.

## Explication

### L'état d'abord, le code ensuite

Avant d'écrire une ligne, on écrit **ce que le composant mémorise** et **ce qui doit toujours être vrai**.
Pour un pool qui prête au plus `max` ressources coûteuses (des connexions, par exemple) :

```
État (protégé par mu) :
  open     ressources créées et non détruites
  idle     ressources libres
  lent     ressources prêtées
  creating créations en cours (faites hors du verrou)
  waiters  appelants qui attendent, dans l'ordre d'arrivée

Invariants (vrais chaque fois que mu est libre) :
  I1  open == len(idle) + lent + creating
  I2  open <= max
  I3  len(waiters) > 0  ⇒  len(idle) == 0  et  open == max
  I4  une ressource prêtée l'est à un seul appelant
  I5  lent == nombre d'appelants qui tiennent réellement une ressource
```

- **I1** dit qu'aucune ressource n'est perdue ni comptée deux fois.
- **I2** est la raison d'être du pool.
- **I3** est une propriété d'**efficacité** : personne n'attend pendant qu'une ressource dort, ni pendant qu'il
  reste de la place pour en créer une.
- **I4** est la sûreté vue par les appelants.
- **I5** relie le pool à l'**extérieur** : c'est celui que l'exemple trouvera violé.

Écrire ces lignes oblige à des décisions qu'on aurait sinon prises sans les voir. Que vaut `open` pendant
une création ? D'où le compteur `creating`. Qui compte un prêt fait directement à un attendant ? `Put`, au nom
de l'attendant.

Il y a aussi des propriétés de **progrès**, qui disent que quelque chose finit par arriver :
- **P1** : un appelant qui attend finit par recevoir une ressource, ou par voir son `ctx` annulé ;
- **P2** : un appelant n'est jamais servi avant un appelant arrivé plus tôt, sauf annulation (équité FIFO).

Un stock avec réservations, écrit dans l'ordre conseillé : état, invariants, puis opérations. `Check` traduit les invariants en code, et une opération fautive est prise sur le fait. Un seul fil d'exécution suffit pour cette étape.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

// Stock. État :
//
//	free, reserved, sold : exemplaires libres, réservés, vendus
//
// Invariants :
//
//	S1  free + reserved + sold == total   (aucun exemplaire perdu ni compté deux fois)
//	S2  free >= 0 et reserved >= 0        (on ne promet pas ce qu'on n'a pas)
type Stock struct{ total, free, reserved, sold int }

func (s *Stock) Check() error {
	var errs []error
	if s.free+s.reserved+s.sold != s.total {
		errs = append(errs, fmt.Errorf("S1 : %d + %d + %d != %d", s.free, s.reserved, s.sold, s.total))
	}
	if s.free < 0 || s.reserved < 0 {
		errs = append(errs, fmt.Errorf("S2 : libres %d, réservés %d", s.free, s.reserved))
	}
	return errors.Join(errs...)
}

func (s *Stock) Reserve() { // faux si free == 0 : S2 oblige à prévoir ce cas
	s.free--
	s.reserved++
}
func (s *Stock) Pay()    { s.reserved--; s.sold++ }
func (s *Stock) Cancel() { s.reserved-- } // oubli : l'exemplaire devrait redevenir libre

func main() {
	run := func(name string, ops ...func(*Stock)) {
		s := &Stock{total: 1, free: 1}
		for i, op := range ops {
			op(s)
			if err := s.Check(); err != nil {
				fmt.Printf("%-24s opération %d : %v\n", name, i+1, err)
				return
			}
		}
		fmt.Printf("%-24s ok, %+v\n", name, *s)
	}
	run("réserver, payer", (*Stock).Reserve, (*Stock).Pay)
	run("réserver, annuler", (*Stock).Reserve, (*Stock).Cancel)
	run("réserver, réserver", (*Stock).Reserve, (*Stock).Reserve)
}
```

Sortie :

```
réserver, payer          ok, {total:1 free:0 reserved:0 sold:1}
réserver, annuler        opération 2 : S1 : 0 + 0 + 0 != 1
réserver, réserver       opération 2 : S2 : libres -1, réservés 2
```

### Les outils du raisonnement

**La section critique.** Entre `mu.Lock()` et `mu.Unlock()`, un invariant peut être **temporairement** faux
(on a décrémenté `lent`, pas encore ajouté à `idle`). L'important est qu'il soit vrai à chaque `Unlock`. Pour
prouver un invariant, on vérifie donc, pour chaque section critique : « s'il était vrai en entrant, il est
vrai en sortant ».

**Les relations « arrivé-avant »** du modèle mémoire de Go (go.dev/ref/mem, la référence officielle) :
- un `Unlock` arrive avant le `Lock` suivant ;
- un envoi sur un canal arrive avant la fin de la réception correspondante ;
- la fermeture d'un canal arrive avant une réception qui voit le canal fermé.

Ce qui a été écrit avant l'un est visible après l'autre. Sans une telle relation, deux accès à la même
variable, dont l'un en écriture, forment une **course de données**. C'est toujours une erreur : une lecture peut
voir une valeur ancienne, ou, pour une valeur de plusieurs mots (une interface, une slice, une chaîne), un
mélange de deux valeurs. Le détecteur de races la signale quand elle se produit pendant l'exécution.

**Le transfert de propriété.** Une ressource envoyée sur un canal **change de propriétaire**. L'expéditeur
ne doit plus y toucher, et le destinataire en est seul responsable. C'est ce qui rend sûr `w <- r` dans
`Put` : après l'envoi, le pool ne touche plus à `r`. C'est aussi ce qui crée le piège de l'annulation (plus
bas). Si le destinataire disparaît, la ressource reste dans le canal, sans propriétaire.

**Ne jamais bloquer en tenant le verrou.** Un blocage sous verrou bloque tout le composant, et c'est la
première cause d'interblocage (N6 L10). `Put` envoie sur `w` en tenant `mu`. C'est sûr parce que `w` a une
capacité de 1, et que **seul** le `Put` qui a retiré `w` de la file peut y envoyer : `w` ne peut être plein.
Cette justification doit figurer en commentaire. C'est elle qu'un relecteur doit pouvoir vérifier.

Les trois relations « arrivé-avant » de la leçon, chacune rendant visible une écriture ordinaire, puis un transfert de propriété. Le programme tourne avec le détecteur de courses, qui ne trouve rien à redire.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	// 1. Unlock → Lock suivant.
	var mu sync.Mutex
	var a int
	mu.Lock()
	go func() {
		a = 1
		mu.Unlock() // un Mutex n'appartient pas à la goroutine qui l'a pris
	}()
	mu.Lock() // rend la main après le Unlock : a est visible
	fmt.Println("verrou    :", a)
	mu.Unlock()

	// 2. Envoi → fin de la réception.
	var b int
	ch := make(chan struct{}, 1)
	go func() { b = 2; ch <- struct{}{} }()
	<-ch
	fmt.Println("envoi     :", b)

	// 3. Fermeture → réception qui voit le canal fermé.
	var c int
	done := make(chan struct{})
	go func() { c = 3; close(done) }()
	<-done
	fmt.Println("fermeture :", c)

	// Transfert de propriété : après l'envoi, le producteur ne touche plus à buf. Aucun verrou.
	out := make(chan []byte)
	go func() {
		defer close(out)
		for i := range 3 {
			buf := []byte{byte('a' + i)} // une NOUVELLE slice à chaque tour
			out <- buf
		}
	}()
	for buf := range out {
		buf[0] -= 'a' - 'A' // le destinataire en est seul propriétaire : il peut modifier
		fmt.Print(string(buf), " ")
	}
	fmt.Println()
}
```

Sortie :

```
verrou    : 1
envoi     : 2
fermeture : 3
A B C
```

### La preuve informelle

Pour chaque opération et chaque chemin, on montre que I1 à I3 sont préservés :

| Chemin | Effet | I1 | I2 | I3 |
|---|---|---|---|---|
| `Get`, une ressource libre | `idle` −1, `lent` +1 | conservé | inchangé | `idle` diminue : ne peut pas devenir faux |
| `Get`, de la place | `open` +1, `creating` +1, puis `creating` −1 et `lent` +1 | conservé à chaque `Unlock` | `open < max` vérifié sous le verrou | `idle` inchangé et vide |
| création en échec, un attendant | la place lui est donnée : `waiters` −1, `open` et `creating` inchangés | inchangé | inchangé | `open` reste à `max` |
| création en échec, personne | `creating` −1, `open` −1 | conservé | `open` diminue | `waiters` est vide |
| `Get`, attente | `waiters` +1 | inchangé | inchangé | on n'attend que si `idle` est vide et `open == max` |
| `Put`, un attendant | `lent` −1 puis +1, `waiters` −1 | conservé | inchangé | `idle` reste vide |
| `Put`, personne | `lent` −1, `idle` +1 | conservé | inchangé | `waiters` est vide, sinon on serait dans le cas précédent |

**Une ligne oubliée, un bug.** La première version de ce pool n'avait pas de ligne pour « création en échec, un
attendant » : la place était supprimée (`open` −1), sans réveiller personne. Avec `max = 1`, A crée, B attend, la
création de A échoue : le pool est vide, B pourrait créer, et il attend pour toujours. Tous les tests passaient,
et l'invariant I3 d'alors (`idle` vide) restait vrai. Il disait trop peu. C'est en y ajoutant `open == max`, ce
que l'attente **justifie** vraiment, que le cas saute aux yeux. La correction : la place libérée est **remise** à
l'attendant, exactement comme une ressource, et c'est lui qui crée.

Puis les **attentes**. Un appelant qui attend sort de son `select` par l'une des deux branches. Le cas délicat
est l'**annulation**, parce qu'elle peut **croiser** une remise :

1. le `ctx` est annulé, l'appelant sort du `select` par `ctx.Done()` ;
2. **entre-temps**, ou juste avant, un `Put` a retiré `w` de la file et y a déposé une ressource, en la
   comptant comme prêtée (`lent` +1).

Les deux cas sont distingués **sous le verrou**. Si `w` est encore dans `waiters`, personne ne l'a servi : on
le retire et on part. Si `w` n'y est plus, c'est qu'un `Put` l'a choisi : la ressource est **dans** `w`, et on
la rend aussitôt (`putLocked`, ou `freeSlotLocked` si c'est une place). La réception ne bloque pas : le retrait
de `w` et le dépôt se font dans la même section critique.

La version erronée (`BuggyCancel`) ne traite aucun des deux cas. Elle rend `ctx.Err()` et abandonne `w`, sans
même le retirer de la file : un `Put` peut encore le choisir bien après le départ de l'appelant. La
ressource reste dans un canal que plus personne ne lira, et `lent` la compte comme prêtée **pour toujours**.

La table de la preuve, vérifiée par énumération : on part de **tous** les états qui respectent I1 à I3 pour un petit pool, on applique chaque transition possible, et on regarde si le résultat les respecte encore. La transition « échec de création » sous sa première forme est trouvée aussitôt.

#### Programme complet

```go
package main

import "fmt"

const max = 2

type state struct{ open, idle, lent, creating, waiters int }

func (s state) valid() bool {
	return s.open == s.idle+s.lent+s.creating && // I1
		s.open <= max && // I2
		(s.waiters == 0 || s.idle == 0 && s.open == max) // I3
}

type transition struct {
	name    string
	enabled func(state) bool
	apply   func(*state)
}

func common() []transition {
	return []transition{
		{"Get, une libre", func(s state) bool { return s.idle > 0 }, func(s *state) { s.idle--; s.lent++ }},
		{"Get, de la place", func(s state) bool { return s.idle == 0 && s.open < max }, func(s *state) { s.open++; s.creating++ }},
		{"Get, attente", func(s state) bool { return s.idle == 0 && s.open == max }, func(s *state) { s.waiters++ }},
		{"création réussie", func(s state) bool { return s.creating > 0 }, func(s *state) { s.creating--; s.lent++ }},
		{"annulation", func(s state) bool { return s.waiters > 0 }, func(s *state) { s.waiters-- }},
		{"Put", func(s state) bool { return s.lent > 0 }, func(s *state) {
			if s.waiters > 0 {
				s.waiters-- // la ressource passe de main en main : lent ne change pas
			} else {
				s.lent--
				s.idle++
			}
		}},
	}
}

func verify(name string, failed func(*state)) {
	ts := append(common(), transition{"création en échec", func(s state) bool { return s.creating > 0 }, failed})
	checked := 0
	for open := range max + 1 {
		for idle := range open + 1 {
			for lent := range open - idle + 1 {
				for waiters := range 3 {
					s := state{open, idle, lent, open - idle - lent, waiters}
					if !s.valid() {
						continue
					}
					for _, t := range ts {
						if !t.enabled(s) {
							continue
						}
						next := s
						t.apply(&next)
						checked++
						if !next.valid() {
							fmt.Printf("%s : %q casse un invariant\n  avant %+v\n  après %+v\n", name, t.name, s, next)
							return
						}
					}
				}
			}
		}
	}
	fmt.Printf("%s : %d transitions vérifiées, invariants préservés\n", name, checked)
}

func main() {
	verify("première version", func(s *state) { s.creating--; s.open-- })
	verify("version corrigée", func(s *state) {
		if s.waiters > 0 {
			s.waiters-- // la place est remise : open et creating ne changent pas
			return
		}
		s.creating--
		s.open--
	})
}
```

Sortie :

```
première version : "création en échec" casse un invariant
  avant {open:2 idle:0 lent:0 creating:2 waiters:1}
  après {open:1 idle:0 lent:0 creating:1 waiters:1}
version corrigée : 46 transitions vérifiées, invariants préservés
```

### Ce que les tests voient, et ce qu'ils ne voient pas

L'exemple soumet les deux versions à 32 emprunteurs impatients (délais de 0 à 300 µs) pendant une seconde,
avec un vérificateur qui appelle `Check` (I1 à I3) en continu, sous `-race`.

| | Version correcte | Version erronée |
|---|---|---|
| détecteur de races | rien | **rien** |
| violations de I1 à I4 pendant la charge | 0 | **0** |
| état final, plus personne ne tenant de ressource | `open=4 idle=4 prêtées=0` | `open=4 idle=0 prêtées=4` |
| un `Get` patient (200 ms) ensuite | réussit | `context deadline exceeded` : **le pool est mort** |

- **Le détecteur de races ne voit rien** : il n'y a **pas** de course de données. Tous les accès sont
  protégés, et la ressource passe par un canal. Le défaut est une course **logique** : un ordre
  d'événements que la conception n'a pas prévu.
- **Les invariants internes restent vrais** : le pool compte de façon parfaitement cohérente 4 ressources
  prêtées. Il a seulement tort sur le monde.
- **Seul I5 le révèle**, l'invariant qui compare le pool aux appelants. On ne peut le vérifier qu'à un
  moment où l'on connaît la vérité extérieure. Ici, c'est la fin du test, quand plus personne ne tient rien :
  `lent` doit valoir 0.

D'où la règle : **chercher les invariants qui relient le composant à l'extérieur**. Exemples : des octets lus
égaux aux octets envoyés, des messages acquittés égaux aux messages traités, des ressources prêtées égales
aux détenteurs. On les vérifie au **repos** (fin de test, arrêt), et en production par une métrique : un pool
dont `lent` ne redescend jamais la nuit fuit.

Une course logique réduite à l'essentiel : lire le solde, puis débiter, dans **deux** sections critiques. Tous les accès sont protégés et le détecteur se tait. Seul l'invariant extérieur, argent sorti = argent débité, révèle les retraits de trop. Une pause élargit la fenêtre pour que la démonstration soit fiable.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
	"time"
)

type Account struct {
	mu      sync.Mutex
	balance int
}

func (a *Account) Balance() int { a.mu.Lock(); defer a.mu.Unlock(); return a.balance }
func (a *Account) Set(n int)    { a.mu.Lock(); defer a.mu.Unlock(); a.balance = n }

func twoSections(a *Account) bool {
	b := a.Balance()
	if b < 10 {
		return false
	}
	time.Sleep(time.Millisecond) // une autre goroutine lit le même solde ici
	a.Set(b - 10)
	return true
}

func oneSection(a *Account) bool {
	a.mu.Lock()
	defer a.mu.Unlock()
	if a.balance < 10 {
		return false
	}
	a.balance -= 10
	return true
}

func main() {
	for _, tc := range []struct {
		name     string
		withdraw func(*Account) bool
	}{{"deux sections", twoSections}, {"une section", oneSection}} {
		a := &Account{balance: 100}
		var paid atomic.Int64
		var wg sync.WaitGroup
		for range 50 {
			wg.Go(func() {
				if tc.withdraw(a) {
					paid.Add(10)
				}
			})
		}
		wg.Wait() // au repos : c'est le moment de vérifier l'invariant extérieur
		fmt.Printf("%-14s solde jamais négatif : %v ; argent sorti = argent débité : %v\n",
			tc.name, a.balance >= 0, int(paid.Load()) == 100-a.balance)
	}
}
```

Sortie :

```
deux sections  solde jamais négatif : true ; argent sorti = argent débité : false
une section    solde jamais négatif : true ; argent sorti = argent débité : true
```

### Choisir entre canaux et verrous

| Situation | Outil naturel |
|---|---|
| un **état partagé** avec des invariants sur plusieurs variables | un `sync.Mutex`, une section critique par opération |
| **transférer** une valeur et sa responsabilité | un canal |
| **attendre** un événement, avec annulation | un canal dans un `select`, avec `ctx.Done()` |
| un compteur ou un drapeau isolé | `sync/atomic` (N6 L7) |

Le pool combine les deux : un verrou pour l'état et ses invariants, un canal par attendant pour la remise et
l'annulation. Un pool écrit **seulement** avec des canaux (un canal de ressources bufferisé de `max`) est plus
court. Mais il ne sait pas créer à la demande, ni être équitable, ni compter ce qui est prêté. Le choix
dépend des invariants qu'on veut tenir.

Une situation de la table par bloc : deux variables liées sous un verrou, un compteur isolé en atomique, un résultat transféré par canal, et une attente avec annulation.

#### Programme complet

```go
package main

import (
	"context"
	"fmt"
	"sync"
	"sync/atomic"
	"time"
)

// Mean : deux variables liées (la moyenne n'a de sens que si elles vont ensemble) → un verrou.
type Mean struct {
	mu  sync.Mutex
	sum float64
	n   int
}

func (m *Mean) Add(v float64) { m.mu.Lock(); defer m.mu.Unlock(); m.sum += v; m.n++ }
func (m *Mean) Value() float64 {
	m.mu.Lock()
	defer m.mu.Unlock()
	return m.sum / float64(max(m.n, 1))
}

func main() {
	var mean Mean
	var calls atomic.Int64 // une variable isolée → atomique
	var wg sync.WaitGroup
	for i := range 100 {
		wg.Go(func() { mean.Add(float64(i)); calls.Add(1) })
	}
	wg.Wait()
	fmt.Println("moyenne", mean.Value(), "sur", calls.Load(), "appels")

	result := make(chan string, 1) // transférer une valeur → un canal (tampon de 1 : pas de fuite)
	go func() {
		time.Sleep(200 * time.Millisecond)
		result <- "rapport"
	}()
	ctx, cancel := context.WithTimeout(context.Background(), 20*time.Millisecond)
	defer cancel()
	select { // attendre, avec annulation → select
	case r := <-result:
		fmt.Println(r)
	case <-ctx.Done():
		fmt.Println("abandon :", ctx.Err())
	}
	fmt.Println("plus tard :", <-result) // la valeur était en route : elle n'est pas perdue
}
```

Sortie :

```
moyenne 49.5 sur 100 appels
abandon : context deadline exceeded
plus tard : rapport
```

### Les limites

Une preuve informelle peut être fausse, et un test de stress peut ne pas tomber sur le mauvais
entrelacement. Ils se complètent, sans garantie absolue. Pour un composant **critique** (un verrou distribué,
un protocole), il existe des outils de vérification de modèles. Ils explorent **tous** les entrelacements
d'une description abstraite du protocole, et c'est un investissement qui se justifie rarement pour du code
d'application. Le minimum professionnel est celui de ce module : invariants écrits, preuve en commentaire,
tests de stress sous `-race` avec vérification des invariants, y compris extérieurs.

L'idée d'un vérificateur de modèles, en miniature. L'annulation et la remise sont découpées en étapes indivisibles, et le programme essaie **tous** les entrelacements. Un test de stress doit tomber sur le mauvais ordre ; celui-ci ne peut pas le manquer. Il ne vérifie que le modèle, pas le vrai code.

#### Programme complet

```go
package main

import "fmt"

// world : un attendant et un Put, sur un pool d'une seule ressource.
type world struct {
	inQueue, inChannel bool // l'attendant est dans la file ; la ressource est dans son canal
	idle, lent         int
	holds              bool // l'attendant tient la ressource
}

type step func(*world)

var put = []step{func(w *world) { // une seule section critique : une seule étape
	if w.inQueue {
		w.inQueue, w.inChannel = false, true // remise ; lent reste à 1, au nom de l'attendant
	} else {
		w.lent, w.idle = 0, 1
	}
}}

func cancel(buggy bool) []step {
	return []step{
		func(w *world) {}, // le select sort par ctx.Done() ; le verrou n'est pas encore pris
		func(w *world) {
			switch {
			case buggy: // on s'en va sans regarder
			case w.inQueue:
				w.inQueue = false
			case w.inChannel:
				w.inChannel, w.lent, w.idle = false, 0, 1 // reçue, puis rendue
			}
		},
	}
}

// explore exécute tous les ordres possibles des étapes restantes de a et de b.
func explore(w world, a, b []step, trace string, check func(world, string)) {
	if len(a) == 0 && len(b) == 0 {
		check(w, trace)
		return
	}
	if len(a) > 0 {
		next := w // une copie : chaque branche a son propre monde
		a[0](&next)
		explore(next, a[1:], b, trace+" annule", check)
	}
	if len(b) > 0 {
		next := w
		b[0](&next)
		explore(next, a, b[1:], trace+" Put", check)
	}
}

func main() {
	for _, buggy := range []bool{false, true} {
		total, bad := 0, 0
		explore(world{inQueue: true, lent: 1}, cancel(buggy), put, "", func(w world, trace string) {
			total++
			if w.lent != 0 && !w.holds { // I5 : comptée prêtée, tenue par personne
				bad++
				fmt.Println("  perdue par l'ordre :", trace)
			}
		})
		fmt.Printf("version erronée=%v : %d ordres, %d fautifs\n", buggy, total, bad)
	}
}
```

Sortie :

```
version erronée=false : 3 ordres, 0 fautifs
  perdue par l'ordre :  annule annule Put
  perdue par l'ordre :  annule Put annule
  perdue par l'ordre :  Put annule annule
version erronée=true : 3 ordres, 3 fautifs
```

## Exemple

```go.mod
// Fichier : go.mod
module example.com/pool

go 1.27
```

```go
// Fichier : pool/pool.go
// Package pool : un pool borné de ressources (connexions, clients…), conçu à partir de ses invariants.
//
// État, protégé par mu :
//
//	open     : ressources créées et non détruites
//	idle     : ressources libres, prêtes à être prêtées
//	lent     : ressources prêtées (rendues à un appelant de Get, pas encore rendues par Put)
//	waiters  : appelants de Get qui attendent, dans l'ordre d'arrivée
//
// Invariants, vrais chaque fois que mu est libre :
//
//	I1  open == len(idle) + lent + creating      (aucune ressource n'est perdue ni comptée deux fois)
//	I2  open <= max                              (la borne est respectée)
//	I3  len(waiters) > 0  ⇒  len(idle) == 0 && open == max   (personne n'attend sans raison)
//	I4  une ressource prêtée l'est à un seul appelant à la fois
package pool

import (
	"context"
	"errors"
	"sync"
)

// handoff est ce qu'on remet à un attendant : une ressource, ou (slot) une place déjà comptée dans
// open et creating, que l'attendant remplit lui-même.
type handoff[T any] struct {
	r    T
	slot bool
}

type Pool[T any] struct {
	mu       sync.Mutex
	max      int
	open     int
	creating int // créations en cours, hors verrou
	lent     int
	idle     []T
	waiters  []chan handoff[T] // chacun bufferisé de 1 : la remise n'y bloque jamais
	create   func(context.Context) (T, error)

	// BuggyCancel reproduit une erreur de conception (voir le cours) : à l'annulation, l'appelant
	// abandonne son canal sans vérifier qu'une ressource ne lui a pas déjà été remise.
	BuggyCancel bool
}

func New[T any](max int, create func(context.Context) (T, error)) *Pool[T] {
	return &Pool[T]{max: max, create: create}
}

// Get prête une ressource, ou attend qu'il y en ait une, ou échoue à l'annulation de ctx.
func (p *Pool[T]) Get(ctx context.Context) (T, error) {
	var zero T
	p.mu.Lock()
	if n := len(p.idle); n > 0 { // une ressource libre : on la prend
		r := p.idle[n-1]
		p.idle = p.idle[:n-1]
		p.lent++
		p.mu.Unlock()
		return r, nil
	}
	if p.open < p.max { // de la place : on crée, HORS du verrou (la création peut être lente)
		p.open++
		p.creating++
		p.mu.Unlock()
		return p.fill(ctx)
	}
	w := make(chan handoff[T], 1) // sinon : on attend
	p.waiters = append(p.waiters, w)
	p.mu.Unlock()

	select {
	case h := <-w:
		if h.slot {
			return p.fill(ctx) // une création a échoué ailleurs : la place est à nous
		}
		return h.r, nil // Put a déjà compté le prêt (lent++) pour nous
	case <-ctx.Done():
	}
	if p.BuggyCancel {
		return zero, ctx.Err() // ERREUR : une ressource a peut-être déjà été déposée dans w
	}
	p.mu.Lock()
	defer p.mu.Unlock()
	for i, x := range p.waiters {
		if x == w { // toujours en attente : personne ne nous a rien donné, on se retire
			p.waiters = append(p.waiters[:i], p.waiters[i+1:]...)
			return zero, ctx.Err()
		}
	}
	// Plus dans la file : on nous a choisis entre-temps, la remise est dans w. On la rend.
	if h := <-w; h.slot {
		p.freeSlotLocked()
	} else {
		p.putLocked(h.r)
	}
	return zero, ctx.Err()
}

// fill crée une ressource dans une place déjà réservée (open et creating comptés), hors du verrou.
func (p *Pool[T]) fill(ctx context.Context) (T, error) {
	r, err := p.create(ctx)
	p.mu.Lock()
	defer p.mu.Unlock()
	if err != nil {
		p.freeSlotLocked()
		var zero T
		return zero, err
	}
	p.creating--
	p.lent++
	return r, nil
}

// freeSlotLocked rend une place réservée : au plus ancien attendant, sinon elle est supprimée.
func (p *Pool[T]) freeSlotLocked() {
	if len(p.waiters) > 0 {
		w := p.waiters[0]
		p.waiters = p.waiters[1:]
		w <- handoff[T]{slot: true} // la place reste comptée, au nom de l'attendant
		return
	}
	p.creating--
	p.open--
}

// Put rend une ressource prêtée.
func (p *Pool[T]) Put(r T) {
	p.mu.Lock()
	defer p.mu.Unlock()
	p.putLocked(r)
}

func (p *Pool[T]) putLocked(r T) {
	p.lent--
	if len(p.waiters) > 0 { // remise directe au plus ancien en attente (équité FIFO)
		w := p.waiters[0]
		p.waiters = p.waiters[1:]
		p.lent++ // prêtée à nouveau, au nom de l'attendant
		w <- handoff[T]{r: r} // ne bloque pas : capacité 1, et w n'a qu'un seul expéditeur possible
		return
	}
	p.idle = append(p.idle, r)
}

// ErrInvariant signale un état incohérent ; Check n'est appelé que par les tests.
var ErrInvariant = errors.New("invariant violé")

// Check vérifie I1 à I3 sous le verrou. (I4 se vérifie côté appelants, dans le test.)
func (p *Pool[T]) Check() error {
	p.mu.Lock()
	defer p.mu.Unlock()
	switch {
	case p.open != len(p.idle)+p.lent+p.creating:
		return errors.Join(ErrInvariant, errors.New("I1 : open != idle + prêtées + en création"))
	case p.open > p.max:
		return errors.Join(ErrInvariant, errors.New("I2 : open > max"))
	case len(p.waiters) > 0 && (len(p.idle) > 0 || p.open < p.max):
		return errors.Join(ErrInvariant, errors.New("I3 : des appelants attendent sans raison"))
	}
	return nil
}

// Stats renvoie l'état, pour les métriques et les tests.
func (p *Pool[T]) Stats() (open, idle, lent, waiting int) {
	p.mu.Lock()
	defer p.mu.Unlock()
	return p.open, len(p.idle), p.lent, len(p.waiters)
}
```

```go
// Fichier : pool/pool_test.go
package pool

import (
	"context"
	"errors"
	"fmt"
	"math/rand/v2"
	"sync"
	"sync/atomic"
	"testing"
	"testing/synctest"
	"time"
)

type res struct {
	id      int
	holders atomic.Int32 // I4 : jamais plus d'un
}

// stress lance des emprunteurs impatients (délais aléatoires très courts) pendant d, et vérifie les
// invariants en continu. Il renvoie le nombre de violations et l'état final.
func stress(t *testing.T, p *Pool[*res], d time.Duration) (violations int64, open, idle, lent int) {
	var viol atomic.Int64
	stop := make(chan struct{})
	var wg sync.WaitGroup
	for g := range 32 {
		wg.Go(func() {
			rng := rand.New(rand.NewPCG(uint64(g), 1))
			for {
				select {
				case <-stop:
					return
				default:
				}
				ctx, cancel := context.WithTimeout(context.Background(), time.Duration(rng.IntN(300))*time.Microsecond)
				r, err := p.Get(ctx)
				cancel()
				if err != nil {
					continue
				}
				if r.holders.Add(1) != 1 {
					viol.Add(1) // I4 violé : deux appelants tiennent la même ressource
				}
				time.Sleep(time.Duration(rng.IntN(100)) * time.Microsecond)
				r.holders.Add(-1)
				p.Put(r)
			}
		})
	}
	wg.Go(func() { // le vérificateur
		for {
			select {
			case <-stop:
				return
			default:
			}
			if err := p.Check(); err != nil {
				viol.Add(1)
			}
		}
	})
	time.Sleep(d)
	close(stop)
	wg.Wait()
	open, idle, lent, _ = p.Stats()
	return viol.Load(), open, idle, lent
}

func newPool(buggy bool) *Pool[*res] {
	var n atomic.Int64
	p := New(4, func(context.Context) (*res, error) { return &res{id: int(n.Add(1))}, nil })
	p.BuggyCancel = buggy
	return p
}

func TestStress(t *testing.T) {
	p := newPool(false)
	viol, open, idle, lent := stress(t, p, time.Second)
	t.Logf("correct : violations %d ; fin : open=%d idle=%d prêtées=%d", viol, open, idle, lent)
	if viol != 0 || lent != 0 || open != idle {
		t.Fatal("état incohérent")
	}
}

func TestBuggyCancelLeaks(t *testing.T) {
	p := newPool(true)
	viol, open, idle, lent := stress(t, p, time.Second)
	t.Logf("erroné : violations %d ; fin : open=%d idle=%d prêtées=%d (aucun appelant ne tient plus rien)", viol, open, idle, lent)
	if lent == 0 {
		t.Skip("fuite non reproduite cette fois-ci")
	}
	// La conséquence : un Get patient finit par attendre indéfiniment, une fois toutes les ressources perdues.
	ctx, cancel := context.WithTimeout(context.Background(), 200*time.Millisecond)
	defer cancel()
	_, err := p.Get(ctx)
	fmt.Println("Get avec 200 ms de patience :", err)
}

// Une création qui échoue libère une place : l'attendant doit en profiter (I3 et P1).
func TestFailedCreateWakesWaiter(t *testing.T) {
	synctest.Test(t, func(t *testing.T) { // temps virtuel (N6 L10)
		var calls atomic.Int64
		p := New(1, func(context.Context) (*res, error) {
			if calls.Add(1) == 1 {
				time.Sleep(time.Second) // lente, puis en échec
				return nil, errors.New("connexion refusée")
			}
			return &res{}, nil
		})
		go p.Get(t.Context())
		synctest.Wait() // la première création est en cours
		ctx, cancel := context.WithTimeout(t.Context(), time.Hour)
		defer cancel()
		if _, err := p.Get(ctx); err != nil {
			t.Fatalf("l'attendant n'a pas été réveillé : %v", err)
		}
		if err := p.Check(); err != nil {
			t.Fatal(err)
		}
	})
}
```

```
$ go test -race -v ./pool/
    pool_test.go:79: correct : violations 0 ; fin : open=4 idle=4 prêtées=0
--- PASS: TestStress (1.00s)
    pool_test.go:88: erroné : violations 0 ; fin : open=4 idle=0 prêtées=4 (aucun appelant ne tient plus rien)
Get avec 200 ms de patience : context deadline exceeded
--- PASS: TestBuggyCancelLeaks (1.21s)
--- PASS: TestFailedCreateWakesWaiter (0.00s)
PASS
ok  	example.com/pool/pool	3.329s
```

(Trois exécutions ont donné les mêmes états finaux. La fuite de la version erronée est reproductible : il
suffit de quatre remises à des attendants déjà partis pour vider le pool, et la charge en produit en moins
d'une seconde.)

## Explication du code

| Élément | Rôle |
|---|---|
| Le commentaire de paquet | État et invariants **écrits**, là où le relecteur les trouve. |
| `creating` | Sans lui, I1 serait faux pendant une création, faite hors du verrou parce qu'elle peut être lente. |
| `make(chan T, 1)` par attendant | Un canal **privé** : `Put` y dépose sans bloquer, et l'attendant le lit dans un `select` avec `ctx.Done()`. |
| `p.lent++` dans `putLocked` avant `w <- r` | Le prêt est compté **au moment de la remise**, sous le verrou, au nom de l'attendant. C'est ce qui rend l'annulation délicate. |
| `handoff` et `freeSlotLocked` | Une création en échec remet sa **place** au plus ancien attendant, au lieu de la supprimer. |
| La boucle sur `p.waiters` après l'annulation | Distingue « personne ne m'a servi » (on se retire) de « on m'a servi pendant que je partais » (on rend la ressource). |
| `BuggyCancel` | La même conception, sans aucun traitement après l'annulation. |
| `Check` | I1 à I3 vérifiés sous le verrou. Exporté pour les tests ; en production, les mêmes valeurs sortent en métriques (`Stats`). |
| `holders atomic.Int32` dans le test | Vérifie I4 côté appelants : jamais deux détenteurs à la fois. |
| L'état final de `stress` | I5 : au repos, `lent` doit valoir 0 et `open == idle`. |

## Erreurs fréquentes

1. **Écrire le code avant l'état et les invariants** : les cas limites sont découverts en production.
2. **Considérer que `-race` silencieux prouve la correction** : il ne voit que les courses de **données**.
3. **Libérer de la place sans réveiller personne** : après chaque diminution de `open`, se demander qui attendait.
4. **Oublier qu'une annulation peut croiser une remise** : `select` sur `ctx.Done()` sans traiter le cas « la
   valeur était déjà en route ».
5. **Bloquer en tenant un verrou**, sur un canal non bufferisé ou un appel réseau.
6. **Des invariants seulement internes** : le composant peut être cohérent avec lui-même et faux sur le
   monde.
7. **Des tests de stress sans vérification** : ils passent tant que rien ne panique, et ne prouvent rien.
8. **Créer ou détruire une ressource sous le verrou**, et sérialiser tout le pool derrière une connexion
   lente.

L'erreur 8 : créer une ressource en tenant le verrou. Quatre créations de 50 ms se suivent au lieu de se chevaucher, et même `Stats`, qui ne fait que lire, doit attendre.

#### Programme complet

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

type Pool struct {
	mu   sync.Mutex
	open int
}

func create() { time.Sleep(50 * time.Millisecond) } // une connexion réseau, par exemple

func (p *Pool) getUnderLock() {
	p.mu.Lock()
	defer p.mu.Unlock()
	create()
	p.open++
}

func (p *Pool) getOutside() {
	p.mu.Lock()
	p.open++ // la place est réservée sous le verrou…
	p.mu.Unlock()
	create() // …et la création se fait dehors
}

func (p *Pool) Stats() int { p.mu.Lock(); defer p.mu.Unlock(); return p.open }

func measure(name string, get func(*Pool)) {
	var p Pool
	var wg sync.WaitGroup
	start := time.Now()
	for range 4 {
		wg.Go(func() { get(&p) })
	}
	time.Sleep(10 * time.Millisecond)
	s := time.Now()
	p.Stats()
	stats := time.Since(s)
	wg.Wait()
	fmt.Printf("%-13s 4 créations en %v, Stats en %v\n", name, time.Since(start).Round(10*time.Millisecond), stats.Round(10*time.Millisecond))
}

func main() {
	measure("sous verrou", (*Pool).getUnderLock)
	measure("hors verrou", (*Pool).getOutside)
}
```

Sortie :

```
sous verrou   4 créations en 200ms, Stats en 190ms
hors verrou   4 créations en 50ms, Stats en 0s
```

## Bonnes pratiques Go

- État et invariants en commentaire du type ; justification en commentaire de chaque opération non
  évidente (« ne bloque pas parce que… »).
- Un verrou pour un état à plusieurs variables ; des canaux pour transférer et attendre.
- Chaque `select` sur `ctx.Done()` se demande : « et si l'autre branche venait d'arriver ? ».
- Une méthode de vérification des invariants, appelée en continu par les tests de stress.
- Des invariants extérieurs vérifiés au repos dans les tests, et suivis en production par une métrique.
- `-race` toujours, en sachant ce qu'il ne voit pas.

La forme complète, sur un composant minuscule : un quota de réservations simultanées. Invariants dans le commentaire du type, `Check` appelée en continu par le test de stress, et invariant extérieur vérifié au repos.

#### Programme complet

```go
// Fichier : quota.go
// Package quota : au plus max réservations simultanées, sans attente.
package quota

import (
	"errors"
	"sync"
)

// Quota. État, protégé par mu : used, le nombre de réservations accordées et pas encore rendues.
//
//	Q1  0 <= used <= max
//	Q2  (extérieur) used == nombre d'appelants entre un Try réussi et leur Release
type Quota struct {
	mu        sync.Mutex
	max, used int
}

func New(max int) *Quota { return &Quota{max: max} }

// Try ne bloque jamais. Le release renvoyé peut être appelé plusieurs fois : seul le premier compte,
// sinon un appelant maladroit casserait Q2 pour tous les autres.
func (q *Quota) Try() (release func(), ok bool) {
	q.mu.Lock()
	defer q.mu.Unlock()
	if q.used == q.max {
		return nil, false
	}
	q.used++
	return sync.OnceFunc(func() {
		q.mu.Lock()
		q.used--
		q.mu.Unlock()
	}), true
}

func (q *Quota) Check() error {
	q.mu.Lock()
	defer q.mu.Unlock()
	if q.used < 0 || q.used > q.max {
		return errors.New("Q1 violé")
	}
	return nil
}
```

```go
// Fichier : quota_test.go
package quota

import (
	"sync"
	"sync/atomic"
	"testing"
)

func TestStress(t *testing.T) {
	q := New(3)
	var holders, granted atomic.Int64
	var wg sync.WaitGroup
	for range 16 {
		wg.Go(func() {
			for range 2000 {
				release, ok := q.Try()
				if !ok {
					continue
				}
				granted.Add(1)
				if n := holders.Add(1); n > 3 { // vu de l'extérieur, pas d'après used
					t.Errorf("%d détenteurs", n)
				}
				if err := q.Check(); err != nil {
					t.Error(err)
				}
				holders.Add(-1)
				release()
				release() // maladroit, et sans effet
			}
		})
	}
	wg.Wait()
	if q.used != 0 { // Q2, au repos
		t.Errorf("au repos, used = %d", q.used)
	}
	if granted.Load() == 0 {
		t.Error("le test n'a rien éprouvé")
	}
}
```

Sortie :

```
$ go test -race -v .
=== RUN   TestStress
--- PASS: TestStress (0.03s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- Concevoir un composant concurrent, c'est d'abord écrire son état, ses invariants et ses propriétés de
  progrès.
- Un invariant est vrai à chaque libération du verrou ; on le prouve section critique par section critique.
- Une annulation peut croiser une remise : c'est la course logique la plus courante, et `-race` ne la voit
  pas.
- Mesuré : une version erronée sans course de données, aux invariants internes intacts, perd ses quatre
  ressources en une seconde.
- Les invariants qui relient le composant à l'extérieur sont ceux qui trouvent ces bugs.

---

➡️ [Exercices](exercices.md)
