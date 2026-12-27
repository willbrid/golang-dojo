# Module 3 — Systèmes distribués

> Dès qu'un service a deux instances et une base répliquée, il devient un système distribué, que ses auteurs
> l'aient voulu ou non. Plusieurs certitudes disparaissent alors :
> - un appel peut avoir réussi sans qu'on le sache ;
> - deux horloges ne donnent pas la même heure ;
> - une réplique peut être en retard ;
> - le réseau peut couper le système en deux.
>
> Ce module ne réimplémente pas un algorithme de consensus : on n'en écrit jamais soi-même. Il donne les
> raisonnements qui évitent les erreurs classiques, et il **mesure** chacune d'elles par une simulation
> déterministe : écritures perdues à cause du décalage des horloges, lectures périmées selon les quorums,
> écrivain fantôme d'un verrou à bail, divergence pendant une partition.

## Objectifs

- Raisonner sur les pannes partielles : un délai expiré ne dit pas si l'opération a eu lieu.
- Savoir pourquoi l'heure murale ne sert pas à ordonner des événements entre machines, et ce qui la
  remplace.
- Choisir des quorums de lecture et d'écriture d'après la cohérence voulue.
- Comprendre le choix imposé par une partition : refuser ou diverger.
- Savoir ce que garantit un service de consensus, et protéger une ressource par un jeton de clôture.

## Explication

### Ce qui change avec plusieurs machines

Sur une seule machine, un appel de fonction réussit, échoue ou panique, et on le sait. Entre deux machines,
un appel a **trois** issues : réussi, échoué, ou **inconnu**. Un délai dépassé ne dit pas si le serveur a
traité la requête avant que la réponse ne se perde. Il faut donc :

- **des opérations idempotentes**, ou une clé d'idempotence (N10 L9), pour pouvoir réessayer sans dupliquer ;
- **accepter qu'« exactement une fois » n'existe pas** en transport. On a « au moins une fois » (réessayer)
  plus un traitement idempotent (dédoublonner), c'est le patron *outbox* et le consommateur idempotent de
  N10 L8 ;
- **des pannes partielles** : une instance répond, l'autre non, la base est lente pour une seule.

Les messages peuvent être perdus, dupliqués, retardés, réordonnés. Un composant qui suppose le contraire
fonctionne en test, sur une machine, et casse en production.

Les trois issues d'un appel, avec un vrai client HTTP. Les deux appels « sans réponse » renvoient la même erreur au client. Pourtant, l'un des deux a été exécuté.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"net/http"
	"net/http/httptest"
	"sync/atomic"
	"time"
)

var executed atomic.Int64

func handler(w http.ResponseWriter, r *http.Request) {
	switch r.PathValue("case") {
	case "ok":
		executed.Add(1)
	case "refus":
		http.Error(w, "solde insuffisant", http.StatusConflict)
	case "perdue-avant": // lent AVANT d'exécuter ; le client parti, on renonce
		select {
		case <-r.Context().Done():
		case <-time.After(time.Second):
			executed.Add(1)
		}
	case "perdue-après": // exécuté, mais la réponse n'arrive pas à temps
		executed.Add(1)
		<-r.Context().Done()
	}
}

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("POST /debit/{case}", handler)
	srv := httptest.NewServer(mux)
	defer srv.Close()
	for _, c := range []string{"ok", "refus", "perdue-avant", "perdue-après"} {
		before := executed.Load()
		ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
		req, _ := http.NewRequestWithContext(ctx, "POST", srv.URL+"/debit/"+c, nil)
		resp, err := http.DefaultClient.Do(req)
		outcome := ""
		switch {
		case errors.Is(err, context.DeadlineExceeded):
			outcome = "INCONNU (délai dépassé)"
		case err != nil:
			outcome = err.Error()
		default:
			outcome = resp.Status
			resp.Body.Close()
		}
		cancel()
		fmt.Printf("%-13s vu par le client : %-24s réellement exécuté : %v\n", c, outcome, executed.Load() > before)
	}
}
```

Sortie :

```
ok            vu par le client : 200 OK                   réellement exécuté : true
refus         vu par le client : 409 Conflict             réellement exécuté : false
perdue-avant  vu par le client : INCONNU (délai dépassé)  réellement exécuté : false
perdue-après  vu par le client : INCONNU (délai dépassé)  réellement exécuté : true
```

### L'heure murale ne sert pas à ordonner

Les horloges de deux machines diffèrent de quelques millisecondes, parfois de secondes, malgré la
synchronisation NTP. Une horloge peut aussi **reculer** quand elle est corrigée. En Go, `time.Now()` contient
une lecture **monotone** qui ne recule jamais. Elle ne vaut que dans le processus et n'est pas transmise par
`MarshalJSON` ni par `Format` : elle ne sert à rien d'une machine à l'autre.

La stratégie « le dernier écrit gagne », qui garde la valeur au plus grand horodatage, **perd des écritures**
dès que les horloges diffèrent. Mesuré dans l'exemple : deux écritures successives, séparées en temps réel
de 0 à 10 ms, la seconde sur une machine dont l'horloge retarde.

| Retard de l'horloge du second écrivain | Écritures plus récentes perdues |
|---|---|
| 0 | 0 % |
| 1 ms | 9,9 % |
| 5 ms | 49,9 % |
| 20 ms | **100 %** |

Avec 20 ms de décalage, ce qui reste raisonnable pour des machines mal synchronisées, **toutes** les
écritures rapprochées sont perdues, sans aucune erreur.

Une **horloge logique** (horloge de Lamport) ordonne les événements qui ont un lien de **cause** :
- chaque nœud incrémente un compteur à chaque événement ;
- il l'envoie avec ses messages ;
- en recevant, il prend le maximum des deux, plus un.

Si l'écriture B a été faite **après avoir lu** A, l'horodatage de B dépasse celui de A, quelles que soient les
horloges : 0 % de perte mesurée. Pour deux écritures **concurrentes**, qui ne se sont pas vues, aucune horloge
ne dit laquelle est « la bonne ». C'est un **conflit**, à résoudre explicitement :
- un numéro de version vérifié à l'écriture (verrouillage optimiste, N8 L4) ;
- une fusion propre au métier ;
- des structures de données faites pour se fusionner.

Une horloge murale corrigée recule entre deux événements ; la numérotation logique, elle, ne recule pas. Puis trois nœuds qui s'échangent des messages : l'horloge de Lamport respecte la cause, et donne le même numéro à deux événements concurrents.

#### Programme complet

```go
package main

import (
	"fmt"
	"time"
)

type wallClock struct {
	real   time.Time     // le temps vrai, que personne ne connaît
	offset time.Duration // l'erreur de cette machine
}

func (c *wallClock) now() string { return c.real.Add(c.offset).Format("15:04:05.000") }

type lamport struct {
	name string
	t    int
}

func (l *lamport) event(what string) int {
	l.t++
	fmt.Printf("  %d %s %s\n", l.t, l.name, what)
	return l.t
}
func (l *lamport) receive(t int, what string) int {
	l.t = max(l.t, t) // puis +1 dans event
	return l.event(what)
}

func main() {
	c := &wallClock{real: time.Date(2026, 1, 1, 10, 0, 0, 0, time.UTC), offset: 80 * time.Millisecond}
	first := c.now()
	c.real = c.real.Add(10 * time.Millisecond)
	c.offset = 0 // la synchronisation corrige l'horloge, d'un coup
	second := c.now()
	fmt.Println("1er événement", first, "; 2e événement", second, "; ordre conservé :", first < second)

	start := time.Now() // dans UN processus : lecture monotone, insensible aux corrections
	time.Sleep(time.Millisecond)
	fmt.Println("durée monotone positive :", time.Since(start) > 0)

	a, b, d := &lamport{name: "A"}, &lamport{name: "B"}, &lamport{name: "D"}
	m := a.event("écrit x")
	d.event("écrit y (concurrent : D n'a rien vu)")
	m = b.receive(m, "lit x")
	m = b.event("écrit x, après l'avoir lu")
	d.receive(m, "lit x")
}
```

Sortie :

```
1er événement 10:00:00.080 ; 2e événement 10:00:00.010 ; ordre conservé : false
durée monotone positive : true
  1 A écrit x
  1 D écrit y (concurrent : D n'a rien vu)
  2 B lit x
  3 B écrit x, après l'avoir lu
  4 D lit x
```

### Réplication et quorums

Une donnée copiée sur N répliques : une écriture est confirmée quand **W** répliques l'ont reçue, une lecture
interroge **R** répliques et garde la version la plus récente. Si **W + R > N**, tout ensemble de lecture
rencontre au moins une réplique qui a l'écriture, et la lecture voit toujours une écriture **déjà confirmée**.
(Cela ne suffit pas à la linéarisabilité : pendant une écriture en cours, ou après une écriture qui a échoué en
n'atteignant que quelques répliques, deux lectures successives peuvent voir la nouvelle valeur, puis
l'ancienne.) Mesuré sur 3
répliques (les autres reçoivent l'écriture avec un retard de 0 à 20 ms, la lecture part juste après la
confirmation) :

| W | R | W + R > 3 ? | Lectures périmées |
|---|---|---|---|
| 1 | 1 | non | 66,6 % |
| 1 | 2 | non | 33,1 % |
| 2 | 1 | non | 33,5 % |
| 2 | 2 | **oui** | **0 %** |
| 3 | 1 | **oui** | **0 %** |
| 1 | 3 | **oui** | **0 %** |
| 1 | 1, lecture 30 ms après | non | 0 % (tout est arrivé) |

Le choix de W et R est un arbitrage :

- **W = N** : des lectures rapides et à jour, mais une seule réplique en panne bloque les écritures.
- **W = R = 2 sur 3** : une panne tolérée, à la fois pour lire et pour écrire.
- **W = R = 1** : rapide et toujours disponible, mais une lecture juste après une écriture est périmée deux
  fois sur trois.

La dernière ligne montre la **cohérence à terme** (*eventual consistency*) : sans nouvelle écriture, toutes
les répliques finissent par converger, mais personne ne dit quand. « Lire ses propres écritures » se règle
autrement : lire sur le leader, ou sur une réplique qui a au moins la version qu'on vient d'écrire.

Les principaux modèles, du plus fort au plus faible :

| Modèle | Garantie | Exemple |
|---|---|---|
| linéarisable | chaque opération semble instantanée, dans l'ordre réel (module 1) | lecture sur le leader d'un système de consensus |
| séquentiel | un ordre global, compatible avec l'ordre de chaque client | — |
| causal | ce qui a pu causer un événement est vu avant lui | horloges logiques |
| à terme | les répliques finissent par converger | réplication asynchrone, caches |

La règle W + R > N vérifiée par énumération : pour chaque couple, on compare **tous** les ensembles d'écriture à tous les ensembles de lecture. Les deux dernières colonnes donnent le nombre de pannes supportées.

#### Programme complet

```go
package main

import (
	"fmt"
	"math/bits"
)

// overlap dit si tout ensemble de w répliques rencontre tout ensemble de r répliques, parmi n.
func overlap(n, w, r int) bool {
	for ws := range 1 << n { // un ensemble = un masque de bits
		if bits.OnesCount(uint(ws)) != w {
			continue
		}
		for rs := range 1 << n {
			if bits.OnesCount(uint(rs)) == r && ws&rs == 0 {
				return false // aucune réplique en commun : lecture périmée possible
			}
		}
	}
	return true
}

func main() {
	agree := true
	for n := 1; n <= 7; n++ {
		for w := 1; w <= n; w++ {
			for r := 1; r <= n; r++ {
				agree = agree && overlap(n, w, r) == (w+r > n)
			}
		}
	}
	fmt.Println("« se rencontrent toujours » équivaut à W + R > N, jusqu'à N = 7 :", agree)

	fmt.Println("N W R  à jour  pannes tolérées : écriture, lecture")
	for _, c := range [][3]int{{3, 1, 1}, {3, 2, 2}, {3, 3, 1}, {5, 3, 3}} {
		n, w, r := c[0], c[1], c[2]
		fmt.Printf("%d %d %d  %-6v %17d, %d\n", n, w, r, overlap(n, w, r), n-w, n-r)
	}
}
```

Sortie :

```
« se rencontrent toujours » équivaut à W + R > N, jusqu'à N = 7 : true
N W R  à jour  pannes tolérées : écriture, lecture
3 1 1  false                  2, 2
3 2 2  true                   1, 1
3 3 1  true                   0, 2
5 3 3  true                   2, 2
```

### Partitions : refuser ou diverger

Une **partition** coupe le réseau : le nœud 0 ne joint plus les nœuds 1 et 2, qui se joignent entre eux. Les
clients du côté du nœud 0 veulent écrire. Il n'y a que deux choix, mesurés dans l'exemple sur 1 000 écritures
de chaque côté :

| Politique | Acceptées côté majoritaire | Acceptées côté minoritaire | Refusées | Conflits à la réparation |
|---|---|---|---|---|
| quorum majoritaire (2 sur 3) | 1 000 | 0 | 1 000 | 0 |
| chacun accepte localement | 1 000 | 1 000 | 0 | **1 000** |

- **Refuser**, côté minoritaire, garde la cohérence : il n'y a qu'une histoire. Mais les clients de ce côté
  reçoivent des erreurs pendant toute la partition.
- **Accepter partout** garde la disponibilité, mais crée deux histoires. À la réparation, 1 000 clés ont deux
  valeurs, et il faut une règle pour choisir. C'est souvent « le dernier écrit gagne », avec les pertes de la
  section sur les horloges.

C'est le théorème dit « CAP » : pendant une partition, on choisit entre cohérence et disponibilité. Hors
partition, l'arbitrage continue entre cohérence et **latence** : attendre W répliques prend du temps. Ce choix
dépend du métier : un panier d'achat peut diverger, un solde bancaire non.

Le même compteur (des « j'aime »), modifié des deux côtés d'une partition, puis réconcilié. « Le dernier gagne » perd un côté. Un compteur fait pour fusionner garde un total **par nœud** et prend le maximum de chacun : rien n'est perdu, et recevoir deux fois le même état ne change rien.

#### Programme complet

```go
package main

import (
	"fmt"
	"maps"
)

// GCounter : un compteur qui ne fait que croître, un total par nœud.
type GCounter map[string]int

func (c GCounter) Inc(node string) { c[node]++ }

func (c GCounter) Value() (sum int) {
	for _, n := range c {
		sum += n
	}
	return sum
}

// Merge ne dépend ni de l'ordre ni du nombre de fusions : c'est ce qui rend la réconciliation sûre.
func Merge(a, b GCounter) GCounter {
	out := maps.Clone(a)
	for node, n := range b {
		out[node] = max(out[node], n)
	}
	return out
}

func main() {
	before := GCounter{"n0": 4, "n1": 6} // 10 avant la coupure
	left, right := maps.Clone(before), maps.Clone(before)
	for range 3 {
		left.Inc("n0")
	}
	for range 5 {
		right.Inc("n1")
	}
	fmt.Println("pendant la partition : gauche", left.Value(), ", droite", right.Value(), ", total réel 18")
	fmt.Println("le dernier gagne     :", right.Value(), "→ 3 « j'aime » perdus")
	m := Merge(left, right)
	fmt.Println("fusion               :", m.Value(), m)
	fmt.Println("dans l'autre sens    :", maps.Equal(m, Merge(right, left)))
	fmt.Println("fusion répétée       :", maps.Equal(m, Merge(Merge(m, left), left)))
}
```

Sortie :

```
pendant la partition : gauche 13 , droite 15 , total réel 18
le dernier gagne     : 15 → 3 « j'aime » perdus
fusion               : 18 map[n0:7 n1:11]
dans l'autre sens    : true
fusion répétée       : true
```

### Le consensus, et ce qu'on en fait

Le **consensus** fait décider à plusieurs nœuds une même suite de valeurs (un journal), même quand certains
tombent ou que le réseau se coupe, tant qu'une **majorité** se joint. Les algorithmes de référence, Raft et
Paxos, reposent sur une propriété : deux majorités d'un même ensemble ont toujours un nœud en commun. Une
décision prise par une majorité ne peut donc pas être contredite par une autre.

**On ne les implémente pas.** On les utilise à travers un système éprouvé : etcd, Consul, ZooKeeper, ou une
base qui l'intègre. On s'en sert pour l'élection d'un leader, un verrou réparti, une configuration partagée,
ou l'attribution de numéros uniques.

Le piège le plus courant est le **verrou à bail**. Un service accorde un verrou pour 100 ms renouvelables ; le
détenteur doit le renouveler avant l'échéance. Si le détenteur A s'arrête 150 ms, le bail expire et B obtient
le verrou. Les causes possibles : une pause du GC, une machine virtuelle suspendue, un réseau lent. Quand A se
réveille, il **croit** toujours tenir le verrou, et écrit :

| Ressource protégée | Écritures acceptées | L'écriture tardive de A |
|---|---|---|
| sans jeton | `[B A]` | **acceptée** : A écrase le travail de B |
| avec jeton de clôture | `[B]` | refusée |

Le **jeton de clôture** (*fencing token*) est un nombre qui croît à chaque attribution du verrou. Le
service de verrou le donne avec le bail (etcd fournit un numéro de révision qui joue ce rôle), et l'écrivain
le présente à la ressource. La ressource refuse tout jeton plus petit que le dernier vu. La vérification est
faite par la ressource, pas par le client : le client ne peut pas savoir qu'il a été mis en pause.

La propriété sur laquelle tout repose, vérifiée par énumération : cinq nœuds, un vote chacun par mandat. Sur tous les partages possibles des voix, jamais deux candidats n'ont la majorité. Mais parfois aucun ne l'a : il faut un nouveau mandat. Si un nœud vote deux fois, la garantie tombe.

#### Programme complet

```go
package main

import "fmt"

const n, majority = 5, 3

// elect essaie toutes les façons de voter. Chaque nœud choisit A (1), B (2) ou s'abstient (0) ;
// avec double, il peut aussi voter pour les deux (3).
func elect(double bool) (one, none, two int) {
	choices := 3
	if double {
		choices = 4
	}
	total := 1
	for range n {
		total *= choices
	}
	for v := range total {
		a, b := 0, 0
		for range n {
			switch v % choices {
			case 1:
				a++
			case 2:
				b++
			case 3:
				a++
				b++
			}
			v /= choices
		}
		switch {
		case a >= majority && b >= majority:
			two++
		case a >= majority || b >= majority:
			one++
		default:
			none++
		}
	}
	return
}

func main() {
	for _, double := range []bool{false, true} {
		one, none, two := elect(double)
		fmt.Printf("double vote permis=%-5v un leader : %3d, aucun : %3d, DEUX leaders : %d\n", double, one, none, two)
	}
	// D'où une exigence des vrais algorithmes : enregistrer son vote sur disque AVANT de répondre,
	// pour ne pas voter une seconde fois après un redémarrage.
}
```

Sortie :

```
double vote permis=false un leader : 102, aucun : 141, DEUX leaders : 0
double vote permis=true  un leader : 512, aucun : 256, DEUX leaders : 256
```

### Tester un système distribué

Les défauts d'un système distribué apparaissent sous des ordres d'événements rares. On les cherche par :

- **la simulation déterministe**, comme dans l'exemple : temps virtuel, réseau simulé, graine fixée. Un
  échec se rejoue à l'identique ;
- **l'injection de pannes** dans un vrai déploiement : coupures réseau, latences, horloges décalées,
  processus tués ;
- **la vérification des historiques** : la linéarisabilité du module 1 (défi), sur les opérations observées
  par les clients.

Une recherche de graine en miniature. Trois écritures partent vers une réplique, sur un réseau qui retarde et réordonne. La règle « j'applique ce qui arrive » finit parfois sur une vieille valeur. La graine trouvée rejoue exactement le même échec ; la version numérotée résiste à toutes.

#### Programme complet

```go
package main

import (
	"fmt"
	"math/rand/v2"
	"slices"
)

type message struct{ version, arrival int }

// run envoie les versions 1, 2, 3 et renvoie l'ordre d'arrivée et la version finale de la réplique.
func run(seed uint64, checkVersion bool) (order []int, final int) {
	rng := rand.New(rand.NewPCG(seed, 0)) // toute la part de hasard vient d'ici
	var net []message
	for v := 1; v <= 3; v++ {
		net = append(net, message{v, v*10 + rng.IntN(25)}) // émis toutes les 10 ms, retard de 0 à 24 ms
	}
	slices.SortStableFunc(net, func(a, b message) int { return a.arrival - b.arrival })
	for _, m := range net {
		order = append(order, m.version)
		if !checkVersion || m.version > final {
			final = m.version
		}
	}
	return order, final
}

func main() {
	for _, check := range []bool{false, true} {
		failures, first := 0, uint64(0)
		for seed := range uint64(10_000) {
			if _, final := run(seed, check); final != 3 { // la propriété : on finit sur la dernière version
				if failures == 0 {
					first = seed
				}
				failures++
			}
		}
		fmt.Printf("version vérifiée=%-5v échecs %4d / 10000", check, failures)
		if failures > 0 {
			a, fa := run(first, check)
			b, fb := run(first, check)
			fmt.Printf(" ; graine %d : arrivée %v, final %d ; rejouée à l'identique : %v", first, a, fa, slices.Equal(a, b) && fa == fb)
		}
		fmt.Println()
	}
}
```

Sortie :

```
version vérifiée=false échecs 1774 / 10000 ; graine 2 : arrivée [1 3 2], final 2 ; rejouée à l'identique : true
version vérifiée=true  échecs    0 / 10000
```

## Exemple

Quatre simulations en temps virtuel : aucune horloge réelle ni aucun réseau, donc des résultats identiques à
chaque exécution.

```go.mod
// Fichier : go.mod
module example.com/dist

go 1.27
```

```go
// Fichier : dist/lww.go
// Package dist : quatre expériences sur des systèmes répartis, simulées en temps virtuel (déterministes).
package dist

import (
	"math/rand/v2"
	"time"
)

// --- 1. « Le dernier écrit gagne » avec des horloges décalées ---

// LostWrites simule n paires d'écritures sur un registre répliqué qui garde la valeur au plus grand
// horodatage. Deux clients écrivent, l'un après l'autre en temps RÉEL (écart aléatoire de 0 à gap) ;
// l'horloge du second est en retard de skew. Renvoie la fraction d'écritures plus récentes perdues.
func LostWrites(seed uint64, n int, gap, skew time.Duration) float64 {
	rng := rand.New(rand.NewPCG(seed, 1))
	lost := 0
	for range n {
		realFirst := time.Duration(rng.Int64N(int64(time.Hour)))
		realSecond := realFirst + time.Duration(rng.Int64N(int64(gap)))
		tsFirst := realFirst          // horloge exacte
		tsSecond := realSecond - skew // horloge en retard
		if tsSecond <= tsFirst {      // le registre garde la PREMIÈRE : l'écriture réellement plus récente est perdue
			lost++
		}
	}
	return float64(lost) / float64(n)
}

// Lamport : une horloge logique. Chaque nœud avance son compteur à chaque événement, et prend le
// maximum de son compteur et de celui reçu, plus un, à chaque message.
type Lamport struct{ t uint64 }

func (l *Lamport) Tick() uint64              { l.t++; return l.t }
func (l *Lamport) Recv(remote uint64) uint64 { l.t = max(l.t, remote) + 1; return l.t }

// LostWritesLamport : le même scénario, mais le second client a LU la valeur du premier avant
// d'écrire (il en a donc reçu l'horodatage logique). Une écriture qui « a vu » l'autre la dépasse.
func LostWritesLamport(seed uint64, n int) float64 {
	lost := 0
	for range n {
		var a, b Lamport
		tsFirst := a.Tick()
		b.Recv(tsFirst) // le second client lit la valeur écrite (et son horodatage)
		tsSecond := b.Tick()
		if tsSecond <= tsFirst {
			lost++
		}
	}
	return float64(lost) / float64(n)
}
```

```go
// Fichier : dist/quorum.go
package dist

import (
	"math/rand/v2"
	"time"
)

// --- 2. Réplication et quorums ---

// StaleReads simule n cycles « écrire v, puis lire tout de suite » sur N répliques. Une écriture est
// acquittée quand W répliques l'ont reçue ; les autres la reçoivent avec un délai aléatoire (0..lag).
// La lecture interroge R répliques choisies au hasard et garde la version la plus récente.
// Renvoie la fraction de lectures qui ne voient pas l'écriture qu'elles suivent.
func StaleReads(seed uint64, n, N, W, R int, lag, readAfter time.Duration) float64 {
	rng := rand.New(rand.NewPCG(seed, 2))
	stale := 0
	for range n {
		// Instant de réception de l'écriture par chaque réplique, relatif à l'envoi.
		arrive := make([]time.Duration, N)
		for i := range arrive {
			arrive[i] = time.Duration(rng.Int64N(int64(lag)))
		}
		// L'acquittement arrive quand W répliques l'ont : le W-ième plus petit délai.
		sorted := append([]time.Duration(nil), arrive...)
		for i := range sorted { // tri par insertion, N est petit
			for j := i; j > 0 && sorted[j] < sorted[j-1]; j-- {
				sorted[j], sorted[j-1] = sorted[j-1], sorted[j]
			}
		}
		ack := sorted[W-1]
		readAt := ack + readAfter // la lecture part après l'acquittement
		seen := false
		for _, i := range rng.Perm(N)[:R] {
			if arrive[i] <= readAt {
				seen = true
			}
		}
		if !seen {
			stale++
		}
	}
	return float64(stale) / float64(n)
}
```

```go
// Fichier : dist/fencing.go
package dist

import "time"

// --- 3. Le verrou à bail, et le jeton de clôture ---

// LockService accorde un bail exclusif d'une durée fixe, avec un jeton croissant à chaque attribution.
type LockService struct {
	holder  string
	expires time.Duration
	token   uint64
	ttl     time.Duration
}

// Acquire accorde le verrou si personne ne le tient (ou si le bail a expiré) à l'instant now.
func (l *LockService) Acquire(who string, now time.Duration) (uint64, bool) {
	if l.holder != "" && now < l.expires {
		return 0, false
	}
	l.holder, l.expires = who, now+l.ttl
	l.token++
	return l.token, true
}

// Storage : la ressource protégée. Avec fencing, elle refuse un jeton plus ancien que le dernier vu.
type Storage struct {
	Fencing   bool
	lastToken uint64
	Writes    []string
}

func (s *Storage) Write(who string, token uint64) bool {
	if s.Fencing && token < s.lastToken {
		return false // jeton périmé : l'écrivain a perdu le verrou sans le savoir
	}
	s.lastToken = max(s.lastToken, token)
	s.Writes = append(s.Writes, who)
	return true
}

// PausedClient rejoue le scénario classique : A obtient le verrou, s'arrête (pause du GC, machine
// virtuelle suspendue, réseau lent) plus longtemps que le bail ; B obtient le verrou et écrit ;
// A se réveille, CROIT toujours tenir le verrou, et écrit à son tour.
func PausedClient(fencing bool, ttl, pause time.Duration) (writes []string, rejected bool) {
	lock := &LockService{ttl: ttl}
	st := &Storage{Fencing: fencing}
	tokA, _ := lock.Acquire("A", 0)
	// A est en pause de 0 à pause.
	if at := ttl + time.Millisecond; at < pause { // B essaie juste après l'échéance du bail de A
		if tokB, ok := lock.Acquire("B", at); ok {
			st.Write("B", tokB)
		}
	}
	okA := st.Write("A", tokA) // A, à son réveil, à l'instant pause
	return st.Writes, !okA
}
```

```go
// Fichier : dist/partition.go
package dist

// --- 4. Partition : refuser ou diverger ---

// PartitionResult décrit ce qui s'est passé pendant une partition {nœud 0} | {nœuds 1, 2}.
type PartitionResult struct {
	AcceptedMajority, AcceptedMinority, Rejected int
	ConflictsAtHeal                              int // clés écrites des deux côtés, à réconcilier
}

// Partition : des clients de chaque côté écrivent writesPerSide clés (les mêmes clés des deux côtés).
// quorum : une écriture exige 2 nœuds sur 3 (le côté minoritaire refuse) ; sinon, chaque côté accepte
// localement et réplique plus tard.
func Partition(quorum bool, writesPerSide int) PartitionResult {
	var r PartitionResult
	minority := map[int]bool{}
	majority := map[int]bool{}
	for k := range writesPerSide {
		majority[k] = true // le côté {1, 2} a 2 nœuds : il atteint toujours le quorum
		r.AcceptedMajority++
		if quorum {
			r.Rejected++ // le nœud 0, seul, ne peut pas réunir 2 nœuds : il refuse
		} else {
			minority[k] = true
			r.AcceptedMinority++
		}
	}
	for k := range minority {
		if majority[k] {
			r.ConflictsAtHeal++ // deux valeurs pour la même clé : qui gagne ?
		}
	}
	return r
}
```

```go
// Fichier : dist/dist_test.go
package dist

import (
	"fmt"
	"testing"
	"time"
)

func TestLWW(t *testing.T) {
	for _, skew := range []time.Duration{0, time.Millisecond, 5 * time.Millisecond, 20 * time.Millisecond, 100 * time.Millisecond} {
		fmt.Printf("écarts réels 0–10 ms, horloge en retard de %-6v : %5.1f %% d'écritures récentes perdues\n",
			skew, 100*LostWrites(1, 100_000, 10*time.Millisecond, skew))
	}
	fmt.Printf("horloges de Lamport, écriture qui a lu la précédente : %5.1f %% perdues\n", 100*LostWritesLamport(1, 100_000))
}

func TestQuorum(t *testing.T) {
	const lag = 20 * time.Millisecond
	for _, c := range []struct{ W, R int }{{1, 1}, {1, 2}, {2, 1}, {2, 2}, {3, 1}, {1, 3}} {
		fmt.Printf("N=3 W=%d R=%d (W+R %s N) : %5.1f %% de lectures périmées\n", c.W, c.R,
			map[bool]string{true: ">", false: "≤"}[c.W+c.R > 3], 100*StaleReads(1, 100_000, 3, c.W, c.R, lag, 0))
	}
	fmt.Printf("N=3 W=1 R=1, lecture 30 ms après l'acquittement : %5.1f %%\n", 100*StaleReads(1, 100_000, 3, 1, 1, lag, 30*time.Millisecond))
}

func TestFencing(t *testing.T) {
	for _, f := range []bool{false, true} {
		w, rej := PausedClient(f, 100*time.Millisecond, 150*time.Millisecond)
		fmt.Printf("jeton de clôture=%-5v écritures acceptées %v, écriture de A refusée : %v\n", f, w, rej)
	}
}

func TestPartition(t *testing.T) {
	for _, q := range []bool{true, false} {
		r := Partition(q, 1000)
		fmt.Printf("quorum=%-5v acceptées côté majoritaire %4d, côté minoritaire %4d, refusées %4d, conflits à la réparation %4d\n",
			q, r.AcceptedMajority, r.AcceptedMinority, r.Rejected, r.ConflictsAtHeal)
	}
}
```

```
$ go test -v ./dist/
écarts réels 0–10 ms, horloge en retard de 0s     :   0.0 % d'écritures récentes perdues
écarts réels 0–10 ms, horloge en retard de 1ms    :   9.9 % d'écritures récentes perdues
écarts réels 0–10 ms, horloge en retard de 5ms    :  49.9 % d'écritures récentes perdues
écarts réels 0–10 ms, horloge en retard de 20ms   : 100.0 % d'écritures récentes perdues
écarts réels 0–10 ms, horloge en retard de 100ms  : 100.0 % d'écritures récentes perdues
horloges de Lamport, écriture qui a lu la précédente :   0.0 % perdues
N=3 W=1 R=1 (W+R ≤ N) :  66.6 % de lectures périmées
N=3 W=1 R=2 (W+R ≤ N) :  33.1 % de lectures périmées
N=3 W=2 R=1 (W+R ≤ N) :  33.5 % de lectures périmées
N=3 W=2 R=2 (W+R > N) :   0.0 % de lectures périmées
N=3 W=3 R=1 (W+R > N) :   0.0 % de lectures périmées
N=3 W=1 R=3 (W+R > N) :   0.0 % de lectures périmées
N=3 W=1 R=1, lecture 30 ms après l'acquittement :   0.0 %
jeton de clôture=false écritures acceptées [B A], écriture de A refusée : false
jeton de clôture=true  écritures acceptées [B], écriture de A refusée : true
quorum=true  acceptées côté majoritaire 1000, côté minoritaire    0, refusées 1000, conflits à la réparation    0
quorum=false acceptées côté majoritaire 1000, côté minoritaire 1000, refusées    0, conflits à la réparation 1000
```

## Explication du code

| Élément | Rôle |
|---|---|
| `LostWrites` | Les instants **réels** sont tirés au hasard ; seuls les **horodatages** portent le décalage. Le registre garde le plus grand horodatage, comme une base en « dernier écrit gagne ». |
| `Lamport.Recv` | `max(local, reçu) + 1` : l'horodatage d'un événement dépasse celui de tout ce qu'il a vu. |
| `StaleReads` | Chaque réplique reçoit l'écriture avec un délai aléatoire. La confirmation arrive au W-ième délai, et la lecture est périmée si aucune des R répliques lues n'a encore l'écriture. |
| `rng.Perm(N)[:R]` | R répliques distinctes, choisies au hasard. |
| `LockService.Acquire` | Un bail à durée fixe, et un jeton incrémenté à **chaque** attribution. |
| `Storage.Write` | La vérification du jeton est faite **par la ressource**, la seule à voir toutes les écritures. |
| `PausedClient` | A obtient le verrou à 0, B à 101 ms (le bail de A a expiré), A écrit à son réveil, à 150 ms. |
| `Partition` | Le côté minoritaire, seul, ne réunit jamais 2 nœuds sur 3. |

## Erreurs fréquentes

1. **Traiter un délai expiré comme un échec** et réessayer une opération non idempotente : débit en double,
   courriel envoyé deux fois.
2. **Ordonner des écritures par l'heure de machines différentes.**
3. **Envoyer `time.Now()` d'une machine à l'autre** en croyant transmettre une heure monotone.
4. **Lire sur une réplique asynchrone juste après avoir écrit**, et s'étonner de ne pas voir sa propre
   écriture.
5. **Un verrou à bail sans jeton de clôture** : deux écrivains en même temps dès la première pause du GC.
6. **Écrire son propre algorithme de consensus** ou d'élection de leader.
7. **Choisir la disponibilité pendant une partition** sans avoir écrit la règle de réconciliation.
8. **Tester un protocole réparti seulement sur un réseau local parfait.**

L'erreur 3 : croire qu'une heure garde tout son sens après un voyage. La lecture monotone disparaît du JSON, `==` devient faux, et une durée calculée avec l'heure d'une autre machine peut être négative.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"fmt"
	"strings"
	"time"
)

func main() {
	sent := time.Now()
	b, err := json.Marshal(sent)
	if err != nil {
		fmt.Println(err)
		return
	}
	var received time.Time
	if err := json.Unmarshal(b, &received); err != nil {
		fmt.Println(err)
		return
	}
	mono := func(t time.Time) bool { return strings.Contains(t.String(), " m=") } // la partie monotone
	fmt.Println("lecture monotone : avant", mono(sent), ", après", mono(received))
	fmt.Println("==    :", sent == received)
	fmt.Println("Equal :", sent.Equal(received)) // même instant : c'est la bonne comparaison

	// La machine qui reçoit a 30 ms de retard sur celle qui envoie ; le message a mis 5 ms.
	remote := time.Date(2026, 1, 1, 10, 0, 0, 0, time.UTC)
	local := remote.Add(5 * time.Millisecond).Add(-30 * time.Millisecond)
	fmt.Println("« durée du trajet » :", local.Sub(remote))
}
```

Sortie :

```
lecture monotone : avant true , après false
==    : false
Equal : true
« durée du trajet » : -25ms
```

## Bonnes pratiques Go

- Clés d'idempotence et réessais bornés pour tout appel distant (N10 L9) ; « au moins une fois » plus
  dédoublonnage.
- Horloge monotone (`time.Since`) pour les durées dans un processus ; numéros de version ou horloges logiques
  entre machines.
- W + R > N quand la lecture doit voir la dernière écriture ; sinon, documenter le retard accepté.
- Un service de consensus existant (etcd, ou la base) pour les leaders et les verrous, toujours avec un jeton
  de clôture vérifié par la ressource.
- La politique de partition (refuser ou diverger, et comment réconcilier) écrite avant le code, et testée par
  simulation.
- Des simulations déterministes avec graine fixée pour les protocoles ; de l'injection de pannes pour le
  système réel.

Un numéro de version vérifié à l'écriture, à la place d'une date : deux clients qui ont lu la même version ne peuvent pas écrire tous les deux. Le perdant est **prévenu**, relit, refait son calcul et réécrit. Rien n'est perdu en silence.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"sync"
)

var ErrConflict = errors.New("version dépassée")

type Register struct {
	mu      sync.Mutex
	value   int
	version uint64
}

func (r *Register) Get() (int, uint64) { r.mu.Lock(); defer r.mu.Unlock(); return r.value, r.version }

// Put n'écrit que si personne n'a écrit depuis la lecture de version.
func (r *Register) Put(value int, version uint64) error {
	r.mu.Lock()
	defer r.mu.Unlock()
	if version != r.version {
		return ErrConflict
	}
	r.value, r.version = value, r.version+1
	return nil
}

// Update : lire, calculer, écrire si rien n'a changé, sinon recommencer un nombre borné de fois.
func Update(r *Register, f func(int) int) error {
	for range 1000 {
		v, version := r.Get()
		err := r.Put(f(v), version)
		if !errors.Is(err, ErrConflict) {
			return err
		}
	}
	return ErrConflict
}

func main() {
	r := &Register{value: 100}
	a, va := r.Get()
	b, vb := r.Get()                           // les deux clients ont lu la même version
	fmt.Println("client A :", r.Put(a-30, va)) // accepté
	fmt.Println("client B :", r.Put(b-50, vb)) // refusé : son calcul partait d'une vieille valeur
	fmt.Println("B recommence :", Update(r, func(v int) int { return v - 50 }))
	fmt.Println(r.Get())

	var wg sync.WaitGroup
	for range 20 {
		wg.Go(func() {
			if err := Update(r, func(v int) int { return v + 1 }); err != nil {
				fmt.Println(err)
			}
		})
	}
	wg.Wait()
	fmt.Println(r.Get()) // 20 ajouts, aucun perdu
}
```

Sortie :

```
client A : <nil>
client B : version dépassée
B recommence : <nil>
20 2
40 22
```

## Ce que je dois retenir

- Un appel distant a trois issues : réussi, échoué, inconnu. L'idempotence rend le réessai sûr.
- L'heure murale perd des écritures : 100 % avec 20 ms de décalage. Les horloges logiques ordonnent ce qui a un
  lien de cause.
- W + R > N supprime les lectures périmées (66,6 % → 0 %).
- Pendant une partition : refuser (cohérence) ou diverger (disponibilité), et réconcilier.
- Un verrou à bail protège mal ; le jeton de clôture vérifié par la ressource protège.

---

➡️ [Exercices](exercices.md)
