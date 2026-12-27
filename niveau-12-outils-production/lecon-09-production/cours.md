# Leçon 9 — Production

> Le service est versionné, construit, emballé, intégré, configuré, observable et durci. Il reste à le faire
> **vivre** : le déployer sans couper les utilisateurs, dire à l'orchestrateur s'il est vivant et prêt,
> revenir en arrière quand une version se comporte mal, et comprendre ce qui se passe dans un processus en
> marche sans l'arrêter. Cette leçon mesure ce qu'un déploiement fait perdre comme requêtes, selon la façon
> dont l'ancienne instance s'arrête. Elle rassemble ensuite les gestes du diagnostic en production.

## Objectifs

- Déployer une nouvelle version instance par instance, sans erreur visible des clients.
- Distinguer les sondes de vie (*liveness*), de disponibilité (*readiness*) et de démarrage (*startup*).
- Arrêter une instance dans le bon ordre, et dimensionner les délais.
- Rendre une version réversible : migrations compatibles, retour arrière, drapeaux.
- Diagnostiquer un service en marche sans l'interrompre.

## Explication

### Le déploiement progressif

Un service tourne en plusieurs **instances** derrière un répartiteur de charge : un *load balancer*, ou le
`Service` d'un orchestrateur comme Kubernetes. Un **déploiement progressif** (*rolling update*) remplace les
instances une par une :

1. démarrer une instance de la nouvelle version ;
2. attendre qu'elle soit **prête**, et que le répartiteur lui envoie du trafic ;
3. arrêter une instance de l'ancienne version ;
4. recommencer jusqu'à la dernière.

Pendant tout le déploiement, **deux versions tournent en même temps**. D'où une contrainte qui dépasse le
code Go : la nouvelle version doit fonctionner avec le schéma de base de l'ancienne, et inversement. C'est la
migration en deux temps « étendre, puis contracter » de N8 L6.

La capacité disponible à chaque étape, pour trois instances. Démarrer avant d'arrêter garde toujours trois instances prêtes, au prix d'une instance de plus ; l'ordre inverse en perd une pendant tout le déploiement.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

func rolling(n int, startFirst bool) (minReady int) {
	fleet := strings.Split(strings.Repeat("v1 ", n), " ")[:n]
	minReady = n
	step := func(what string) {
		ready := 0
		for _, v := range fleet {
			if v == "v1" || v == "v2" {
				ready++
			}
		}
		minReady = min(minReady, ready)
		fmt.Printf("  %-9s %-14s prêtes : %d\n", what, strings.Join(fleet, " "), ready)
	}
	for range n {
		if startFirst {
			fleet = append(fleet, "…") // elle démarre : pas encore de trafic
			step("démarrer")
			fleet[len(fleet)-1] = "v2"
			fleet = fleet[1:]
			step("arrêter")
		} else {
			fleet = fleet[1:]
			step("arrêter")
			fleet = append(fleet, "v2")
			step("démarrer")
		}
	}
	return minReady
}

func main() {
	for _, first := range []bool{true, false} {
		fmt.Println("démarrer d'abord :", first)
		fmt.Println("  minimum :", rolling(3, first))
	}
	// Entre la première et la dernière étape, v1 et v2 répondent toutes les deux aux clients.
}
```

Sortie :

```
démarrer d'abord : true
  démarrer  v1 v1 v1 …     prêtes : 3
  arrêter   v1 v1 v2       prêtes : 3
  démarrer  v1 v1 v2 …     prêtes : 3
  arrêter   v1 v2 v2       prêtes : 3
  démarrer  v1 v2 v2 …     prêtes : 3
  arrêter   v2 v2 v2       prêtes : 3
  minimum : 3
démarrer d'abord : false
  arrêter   v1 v1          prêtes : 2
  démarrer  v1 v1 v2       prêtes : 3
  arrêter   v1 v2          prêtes : 2
  démarrer  v1 v2 v2       prêtes : 3
  arrêter   v2 v2          prêtes : 2
  démarrer  v2 v2 v2       prêtes : 3
  minimum : 2
```

### Trois sondes

L'orchestrateur interroge chaque instance pour décider quoi en faire.

| Sonde | Question | Si elle échoue | Ce qu'elle vérifie |
|---|---|---|---|
| **vie** (`/livez`) | le processus est-il encore capable de répondre ? | l'instance est **redémarrée** | presque rien : que le serveur HTTP répond. **Jamais** une dépendance |
| **disponibilité** (`/readyz`) | l'instance accepte-t-elle du trafic **maintenant** ? | elle est **retirée** du répartiteur, sans être tuée | le démarrage terminé (caches chargés, connexions ouvertes), et pas d'arrêt en cours |
| **démarrage** (*startup*) | le démarrage est-il fini ? | on attend encore, dans une limite | les deux autres sondes sont suspendues tant qu'elle n'a pas réussi |

Deux erreurs classiques :

- **Une sonde de vie qui vérifie la base de données.** La base a un incident de 30 secondes : **toutes** les
  instances échouent leur sonde de vie et sont redémarrées en même temps. La panne de la base devient une
  panne du service, puis une tempête de redémarrages qui ouvrent toutes leurs connexions à la base au moment
  où elle revient.
- **Une sonde de disponibilité qui suit exactement une dépendance partagée.** Si la base tombe, toutes les
  instances se déclarent non prêtes, et le répartiteur n'a plus personne à qui envoyer les requêtes. Les
  clients reçoivent « aucune instance » au lieu d'un message d'erreur utile. La disponibilité exprime
  l'état **local** de l'instance. Une dépendance en panne se traite par des erreurs claires et un disjoncteur
  (N10 L9).

Un orchestrateur simulé, une seconde par ligne de temps, pendant une panne de la base entre les secondes 5 et 35. Trois échecs de suite de la sonde de vie provoquent un redémarrage. L'exercice E4 écrit les vraies sondes HTTP.

#### Programme complet

```go
package main

import "fmt"

type instance struct {
	start    int // seconde de départ
	fails    int
	restarts int
}

const boot = 5 // secondes de démarrage : la sonde « startup » suspend les autres pendant ce temps

func simulate(livenessChecksDB, readinessChecksDB bool) (restarts, noInstance int) {
	fleet := make([]instance, 3)
	for i := range fleet {
		fleet[i].start = -boot // déjà démarrées
	}
	for t := range 60 {
		dbUp := t < 5 || t >= 35
		ready := 0
		for i := range fleet {
			in := &fleet[i]
			if t-in.start < boot {
				continue // démarrage en cours : ni vie ni disponibilité
			}
			if livenessChecksDB && !dbUp {
				in.fails++
			} else {
				in.fails = 0
			}
			if in.fails == 3 {
				*in = instance{start: t, restarts: in.restarts + 1}
				continue
			}
			if dbUp || !readinessChecksDB {
				ready++
			}
		}
		if ready == 0 {
			noInstance++
		}
	}
	for _, in := range fleet {
		restarts += in.restarts
	}
	return restarts, noInstance
}

func main() {
	fmt.Println("panne de la base : 30 s")
	for _, c := range []struct {
		name        string
		live, ready bool
	}{
		{"la vie vérifie la base", true, false},
		{"la disponibilité vérifie la base", false, true},
		{"aucune ne vérifie la base", false, false},
	} {
		r, n := simulate(c.live, c.ready)
		fmt.Printf("%-34s redémarrages %2d, secondes sans aucune instance prête %2d\n", c.name, r, n)
	}
}
```

Sortie :

```
panne de la base : 30 s
la vie vérifie la base             redémarrages 12, secondes sans aucune instance prête 20
la disponibilité vérifie la base   redémarrages  0, secondes sans aucune instance prête 30
aucune ne vérifie la base          redémarrages  0, secondes sans aucune instance prête  0
```

### L'ordre de l'arrêt

Quand l'orchestrateur arrête une instance, il lui envoie `SIGTERM` (leçon 3) **et**, en parallèle, la
retire du répartiteur. Mais ce retrait prend du temps : le répartiteur ne le voit qu'à sa prochaine sonde ou
mise à jour. Si l'instance cesse aussitôt d'accepter des connexions, les requêtes qui arrivent pendant ce
délai échouent. L'exemple compare trois façons de s'arrêter, pendant un déploiement sous charge :

| Arrêt de l'ancienne instance | Requêtes en erreur (3 exécutions) |
|---|---|
| `srv.Close()` : brutal | 7, 6, 41 |
| `srv.Shutdown()` immédiat | 38, 32, 13 |
| `/readyz` → 503, attente de 3 périodes de sonde, **puis** `Shutdown` | **0, 0, 0** |

`Shutdown` seul ne suffit pas. Il termine bien les requêtes **en cours**, mais il ferme aussitôt l'écoute, alors
que le répartiteur envoie encore du trafic vers cette instance. La séquence correcte :

1. **ne plus être prêt** : `/readyz` répond 503 ;
2. **attendre** que le répartiteur l'ait vu : au moins une période de sonde, plus une marge. En Kubernetes,
   c'est souvent un `preStop` qui attend quelques secondes ;
3. **`Shutdown(ctx)`** : plus de nouvelles connexions, et attente des requêtes en cours dans la limite de
   `ctx` ;
4. **fermer le reste** : pool de base de données, `TracerProvider.Shutdown` (leçon 7), journaux.

Et les délais doivent s'emboîter :

```
attente de propagation + plus longue requête légitime + fermeture  <  délai de l'orchestrateur
```

Le délai de l'orchestrateur est de 30 s par défaut dans Kubernetes (`terminationGracePeriodSeconds`), et de
10 s pour `docker stop`. La leçon 3 (E4) a montré ce qui arrive au-delà : `SIGKILL`.

Un détail mesuré dans l'exemple : `Shutdown` attend **5 à 6 secondes** une connexion ouverte sur laquelle
aucune requête n'est encore arrivée (état `StateNew`), avant de l'abandonner. Le code de `net/http` compare des
secondes entières et ne regarde les connexions que de temps en temps (toutes les 500 ms au plus), d'où cette
imprécision. Sans une telle connexion, l'arrêt est immédiat ; avec, il a pris 5,33 s. Un répartiteur ou un
client qui ouvre des connexions à l'avance peut donc allonger chaque arrêt d'autant. Il faut le compter dans le
budget.

Ce que fait `Shutdown` seul : la requête en cours se termine, mais une nouvelle connexion est refusée aussitôt. C'est pourquoi il faut avoir prévenu le répartiteur avant. Puis un délai trop court : `Shutdown` rend la main avec une erreur, sans couper la requête.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"io"
	"net"
	"net/http"
	"syscall"
	"time"
)

func try(limit time.Duration) {
	started := make(chan struct{})
	srv := &http.Server{ReadHeaderTimeout: time.Second,
		Handler: http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			close(started)
			time.Sleep(200 * time.Millisecond)
			io.WriteString(w, "terminée")
		})}
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		fmt.Println(err)
		return
	}
	go srv.Serve(ln)

	result := make(chan string)
	go func() {
		resp, err := http.Get("http://" + ln.Addr().String())
		if err != nil {
			result <- err.Error()
			return
		}
		defer resp.Body.Close()
		b, _ := io.ReadAll(resp.Body)
		result <- string(b)
	}()
	<-started // une requête est en cours

	ctx, cancel := context.WithTimeout(context.Background(), limit)
	defer cancel()
	stopped := make(chan error)
	go func() { stopped <- srv.Shutdown(ctx) }()
	time.Sleep(20 * time.Millisecond)
	_, err = net.Dial("tcp", ln.Addr().String())
	fmt.Println("  nouvelle connexion refusée :", errors.Is(err, syscall.ECONNREFUSED))
	fmt.Println("  Shutdown :", <-stopped)
	fmt.Println("  requête en cours :", <-result)
}

func main() {
	fmt.Println("délai suffisant (2 s)")
	try(2 * time.Second)
	fmt.Println("délai trop court (50 ms)")
	try(50 * time.Millisecond) // un programme qui quitterait maintenant perdrait la requête
}
```

Sortie :

```
délai suffisant (2 s)
  nouvelle connexion refusée : true
  Shutdown : <nil>
  requête en cours : terminée
délai trop court (50 ms)
  nouvelle connexion refusée : true
  Shutdown : context deadline exceeded
  requête en cours : terminée
```

### Revenir en arrière

Une version qui se comporte mal en production doit pouvoir être **retirée en minutes**, sans réfléchir.

- **Le retour arrière est un déploiement comme un autre**, de l'image précédente. Il suppose que l'image
  précédente existe encore, désignée par une étiquette immuable (`1.3.0`) ou par son empreinte, et jamais
  par `latest`.
- **Il suppose aussi un schéma compatible** : une migration qui supprime une colonne dont l'ancienne version a
  besoin rend le retour impossible. On ne supprime qu'**après** que plus aucune version en service ne
  l'utilise (N8 L6).
- **Un drapeau de fonctionnalité** (leçon 5) permet de désactiver une nouveauté **sans** redéployer.
- **Un déploiement « canari »** envoie d'abord une petite part du trafic (5 %) à la nouvelle version. On
  compare ses métriques RED (leçon 7) à celles de l'ancienne avant d'aller plus loin.

En incident, on **rétablit d'abord** (retour arrière, drapeau), et on **comprend ensuite**. Diagnostiquer
pendant que les utilisateurs subissent la panne est une perte de temps pour eux.

Quand le retour arrière est-il possible ? Chaque version déclare les colonnes qu'elle utilise, chaque migration change le schéma. On renomme `name` en `title` en une seule fois, puis en « étendre, puis contracter ».

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
)

type release struct {
	name    string
	schema  []string // après la migration de cette version
	columns []string // ce que son code utilise
}

func works(r release, schema []string) bool {
	for _, c := range r.columns {
		if !slices.Contains(schema, c) {
			return false
		}
	}
	return true
}

func check(plan []release) {
	for i := 1; i < len(plan); i++ {
		// Pendant le déploiement de plan[i], et après un retour arrière, l'ancien code voit le NOUVEAU schéma.
		fmt.Printf("  %s → %s : retour arrière possible = %v\n", plan[i-1].name, plan[i].name, works(plan[i-1], plan[i].schema))
	}
}

func main() {
	fmt.Println("renommage en une fois")
	check([]release{
		{"1.0", []string{"id", "name"}, []string{"id", "name"}},
		{"1.1", []string{"id", "title"}, []string{"id", "title"}},
	})
	fmt.Println("étendre, puis contracter")
	check([]release{
		{"1.0", []string{"id", "name"}, []string{"id", "name"}},
		{"1.1", []string{"id", "name", "title"}, []string{"id", "name", "title"}}, // écrit dans les deux
		{"1.2", []string{"id", "name", "title"}, []string{"id", "title"}},         // n'utilise plus name
		{"1.3", []string{"id", "title"}, []string{"id", "title"}},                 // name supprimée
	})
}
```

Sortie :

```
renommage en une fois
  1.0 → 1.1 : retour arrière possible = false
étendre, puis contracter
  1.0 → 1.1 : retour arrière possible = true
  1.1 → 1.2 : retour arrière possible = true
  1.2 → 1.3 : retour arrière possible = true
```

### Diagnostiquer un service en marche

Tout ce que le niveau a construit sert ici :

| Question | Outil | Leçon |
|---|---|---|
| quelle version tourne ? | `/version`, journal de démarrage, `go version -m` sur le binaire | 1 |
| les utilisateurs souffrent-ils ? | métriques RED, p99, taux d'erreurs, alertes | 7 |
| où passe le temps d'une requête lente ? | une trace, puis ses journaux (`trace_id`) | 6, 7 |
| où passe le processeur ? la mémoire ? | `go tool pprof http://…:6060/debug/pprof/profile` (et `heap`) | N11 L4–L5 |
| des goroutines bloquées ou en fuite ? | `/debug/pprof/goroutine?debug=2`, profil `goroutineleak` | N11 L5 |
| plus de détail sur un composant ? | niveau de journal relevé à chaud, puis rabaissé | 5 (défi) |

Quelques règles :

- **L'adresse d'administration n'est pas exposée** : on y accède par un tunnel (`ssh -L`, `kubectl
  port-forward`), jamais en la publiant (leçon 8).
- **Pas de `SIGQUIT` pour voir les goroutines.** Il affiche bien la pile de toutes les goroutines, mais il
  **arrête** le processus (code de sortie 2, mesuré). En production, on interroge
  `/debug/pprof/goroutine?debug=2`, qui ne coûte qu'un instant d'arrêt du monde.
- **Une image sans shell** (leçon 3) se diagnostique de l'extérieur. On lance un conteneur d'outils qui
  partage son espace de processus et son réseau (`docker run --pid container:X --network container:X …`, ou
  `kubectl debug`). On n'installe rien dans le conteneur du service.
- **On ne modifie jamais une instance à la main** (« je redémarre juste celle-là », « je change ce
  réglage »). La correction passe par le dépôt, la CI et le déploiement. Sinon, l'instance ne correspond plus
  à aucune version, et le prochain déploiement efface la correction.

La forme **groupée** du profil de goroutines (`debug=1`) : une entrée par pile identique, avec un nombre. C'est la plus lisible quand il y en a des milliers. Le programme répond aussi à « quelle version tourne ? », et continue ensuite : rien n'a été arrêté.

#### Programme complet

```go
package main

import (
	"bytes"
	"fmt"
	"regexp"
	"runtime"
	"runtime/debug"
	"runtime/pprof"
	"strings"
	"time"
)

func waitForever(ch chan int) { <-ch } // une fuite : personne n'écrira jamais

func ticker() {
	for {
		time.Sleep(time.Hour)
	}
}

var header = regexp.MustCompile(`^(\d+) @`)

func main() {
	ch := make(chan int)
	for range 50 {
		go waitForever(ch)
	}
	go ticker()
	time.Sleep(20 * time.Millisecond)

	var buf bytes.Buffer
	pprof.Lookup("goroutine").WriteTo(&buf, 1) // ce que sert /debug/pprof/goroutine?debug=1
	count := ""
	for line := range strings.Lines(buf.String()) {
		if m := header.FindStringSubmatch(line); m != nil {
			count = m[1]
		}
		if i := strings.Index(line, "main."); i >= 0 && count != "" && !strings.Contains(line, "main.main+") {
			name, _, _ := strings.Cut(line[i:], "+")
			fmt.Printf("%s goroutine(s) dans %s\n", count, name)
			count = ""
		}
	}
	if info, ok := debug.ReadBuildInfo(); ok {
		fmt.Println("module :", info.Main.Path, info.Main.Version)
	}
	fmt.Println("toujours vivant,", runtime.NumGoroutine(), "goroutines")
}
```

Sortie :

```
50 goroutine(s) dans main.waitForever
1 goroutine(s) dans main.ticker
module : exemple (devel)
toujours vivant, 52 goroutines
```

### Après l'incident

Un incident se termine par une **analyse sans recherche de coupable** (*postmortem*) : la chronologie,
l'impact mesuré (métriques), la cause, et surtout ce qui l'a rendu possible et ce qui a ralenti sa détection.
Chaque action qui en sort est un ticket. Un nouveau test, une nouvelle alerte ou un point ajouté à la liste
de durcissement (leçon 8) empêchent la même panne de revenir.

La chronologie d'un incident réduite à des nombres : le temps de détection, le temps de rétablissement et l'impact. Les données sont inventées pour l'exemple ; dans une vraie analyse, elles viennent des métriques.

#### Programme complet

```go
package main

import (
	"fmt"
	"time"
)

type event struct {
	at   string
	what string
}

func main() {
	timeline := []event{
		{"14:02", "déploiement de 1.4.0"},
		{"14:03", "le taux d'erreurs passe de 0,1 % à 8 %"},
		{"14:15", "alerte reçue"},
		{"14:19", "retour à 1.3.2"},
		{"14:21", "taux d'erreurs normal"},
	}
	at := func(i int) time.Time {
		t, err := time.Parse("15:04", timeline[i].at)
		if err != nil {
			panic(err)
		}
		return t
	}
	for i, e := range timeline {
		fmt.Printf("%s +%-6v %s\n", e.at, at(i).Sub(at(0)), e.what)
	}
	detect, restore := at(2).Sub(at(1)), at(4).Sub(at(2))
	fmt.Println("détection :", detect, "; rétablissement après l'alerte :", restore)

	const perMinute, before, during = 12_000, 0.001, 0.08
	outage := at(4).Sub(at(1))
	fmt.Printf("impact : %.0f requêtes en erreur de plus que d'habitude\n", outage.Minutes()*perMinute*(during-before))
	if detect > restore {
		fmt.Println("à améliorer d'abord : l'alerte") // un ticket, avec un responsable et une date
	}
}
```

Sortie :

```
14:02 +0s     déploiement de 1.4.0
14:03 +1m0s   le taux d'erreurs passe de 0,1 % à 8 %
14:15 +13m0s  alerte reçue
14:19 +17m0s  retour à 1.3.2
14:21 +19m0s  taux d'erreurs normal
détection : 12m0s ; rétablissement après l'alerte : 6m0s
impact : 17064 requêtes en erreur de plus que d'habitude
à améliorer d'abord : l'alerte
```

## Exemple

Un paquet `deploy` : une instance (`Backend`) avec ses sondes et ses deux façons de s'arrêter, et un
répartiteur (`Balancer`) qui ne route que vers les instances prêtes, sondées toutes les 100 ms, comme un
équilibreur de charge. Le programme `rolling` remplace deux instances une par une sous la charge de 8 clients,
avec chacune des trois méthodes d'arrêt.

```go.mod
// Fichier : go.mod
module example.com/svc

go 1.27
```

```go
// Fichier : internal/deploy/backend.go
// Package deploy : une instance de service qui sait s'arrêter sans perdre de requêtes, et un
// répartiteur qui, comme un équilibreur de charge, n'envoie du trafic qu'aux instances prêtes.
package deploy

import (
	"context"
	"errors"
	"net"
	"net/http"
	"sync/atomic"
	"time"
)

// Backend est une instance du service.
type Backend struct {
	srv      *http.Server
	ln       net.Listener
	draining atomic.Bool
	URL      string
}

// Start démarre une instance sur un port libre. work est la durée de traitement d'une requête.
func Start(work time.Duration) (*Backend, error) {
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		return nil, err
	}
	b := &Backend{ln: ln, URL: "http://" + ln.Addr().String()}
	mux := http.NewServeMux()
	// Vivant : le processus répond. Ne dépend de RIEN d'autre (ni base, ni dépendance) :
	// un échec ici fait redémarrer l'instance.
	mux.HandleFunc("GET /livez", func(w http.ResponseWriter, r *http.Request) { w.Write([]byte("ok")) })
	// Prêt : l'instance accepte du trafic. Faux pendant le démarrage et dès le début de l'arrêt.
	mux.HandleFunc("GET /readyz", func(w http.ResponseWriter, r *http.Request) {
		if b.draining.Load() {
			http.Error(w, "arrêt en cours", http.StatusServiceUnavailable)
			return
		}
		w.Write([]byte("ok"))
	})
	mux.HandleFunc("GET /work", func(w http.ResponseWriter, r *http.Request) {
		time.Sleep(work)
		w.Write([]byte("ok"))
	})
	b.srv = &http.Server{Handler: mux, ReadHeaderTimeout: 5 * time.Second}
	go b.srv.Serve(ln)
	return b, nil
}

// Kill arrête brutalement : les connexions ouvertes sont coupées, les requêtes en cours perdues.
func (b *Backend) Kill() error { return b.srv.Close() }

// Stop arrête proprement, en trois temps :
//  1. ne plus être prêt (readyz → 503) : le répartiteur cesse d'envoyer du trafic ;
//  2. attendre que le répartiteur l'ait remarqué (au moins une période de sonde) ;
//  3. Shutdown : attendre la fin des requêtes en cours, dans la limite du délai.
func (b *Backend) Stop(ctx context.Context, propagation time.Duration) error {
	b.draining.Store(true)
	select {
	case <-time.After(propagation):
	case <-ctx.Done():
		return ctx.Err()
	}
	if err := b.srv.Shutdown(ctx); err != nil && !errors.Is(err, http.ErrServerClosed) {
		return err
	}
	return nil
}
```

```go
// Fichier : internal/deploy/balancer.go
package deploy

import (
	"net/http"
	"net/http/httputil"
	"net/url"
	"sync"
	"sync/atomic"
	"time"
)

// Balancer répartit les requêtes entre les instances PRÊTES, sondées toutes les period.
type Balancer struct {
	mu       sync.Mutex
	backends map[string]*target
	ready    atomic.Pointer[[]*target]
	next     atomic.Uint64
	client   *http.Client
}

type target struct {
	url   string
	proxy *httputil.ReverseProxy
}

func NewBalancer(period time.Duration) *Balancer {
	lb := &Balancer{backends: map[string]*target{}, client: &http.Client{Timeout: period}}
	lb.ready.Store(&[]*target{})
	go func() { // simplification : cette goroutine ne s'arrête qu'avec le programme
		for range time.Tick(period) {
			lb.probe()
		}
	}()
	return lb
}

func (lb *Balancer) Add(rawURL string) {
	u, _ := url.Parse(rawURL)
	p := &httputil.ReverseProxy{
		Rewrite: func(r *httputil.ProxyRequest) { r.SetURL(u) },
		ErrorHandler: func(w http.ResponseWriter, r *http.Request, err error) {
			http.Error(w, "instance injoignable", http.StatusBadGateway)
		},
	}
	lb.mu.Lock()
	lb.backends[rawURL] = &target{rawURL, p}
	lb.mu.Unlock()
}

func (lb *Balancer) Remove(rawURL string) {
	lb.mu.Lock()
	delete(lb.backends, rawURL)
	lb.mu.Unlock()
}

// probe interroge /readyz de chaque instance connue et publie la liste des prêtes.
func (lb *Balancer) probe() {
	lb.mu.Lock()
	all := make([]*target, 0, len(lb.backends))
	for _, t := range lb.backends {
		all = append(all, t)
	}
	lb.mu.Unlock()
	var ready []*target
	for _, t := range all {
		resp, err := lb.client.Get(t.url + "/readyz")
		if err == nil {
			resp.Body.Close()
			if resp.StatusCode == http.StatusOK {
				ready = append(ready, t)
			}
		}
	}
	lb.ready.Store(&ready)
}

func (lb *Balancer) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	ready := *lb.ready.Load()
	if len(ready) == 0 {
		http.Error(w, "aucune instance prête", http.StatusServiceUnavailable)
		return
	}
	ready[lb.next.Add(1)%uint64(len(ready))].proxy.ServeHTTP(w, r)
}
```

```go
// Fichier : internal/deploy/backend_test.go
package deploy

import (
	"context"
	"net/http"
	"testing"
	"time"
)

func get(t *testing.T, url string) int {
	t.Helper()
	resp, err := http.Get(url)
	if err != nil {
		return 0 // connexion refusée ou coupée
	}
	resp.Body.Close()
	return resp.StatusCode
}

// Pendant l'arrêt propre : readyz passe à 503, livez reste à 200, et la requête en cours se termine.
func TestGracefulStop(t *testing.T) {
	b, err := Start(300 * time.Millisecond)
	if err != nil {
		t.Fatal(err)
	}
	inFlight := make(chan int)
	go func() { inFlight <- get(t, b.URL+"/work") }()
	time.Sleep(50 * time.Millisecond) // la requête est en cours

	done := make(chan error)
	go func() { done <- b.Stop(context.Background(), 100*time.Millisecond) }()
	time.Sleep(20 * time.Millisecond)
	if got := get(t, b.URL+"/readyz"); got != http.StatusServiceUnavailable {
		t.Errorf("readyz pendant l'arrêt : %d", got)
	}
	if got := get(t, b.URL+"/livez"); got != http.StatusOK {
		t.Errorf("livez pendant l'arrêt : %d (l'instance ne doit pas être tuée)", got)
	}
	if got := <-inFlight; got != http.StatusOK {
		t.Errorf("requête en cours : %d", got)
	}
	if err := <-done; err != nil {
		t.Fatal(err)
	}
	if got := get(t, b.URL+"/livez"); got != 0 {
		t.Errorf("après l'arrêt : %d", got)
	}
}

func TestKillLosesInFlight(t *testing.T) {
	b, err := Start(300 * time.Millisecond)
	if err != nil {
		t.Fatal(err)
	}
	inFlight := make(chan int)
	go func() { inFlight <- get(t, b.URL+"/work") }()
	time.Sleep(50 * time.Millisecond)
	b.Kill()
	if got := <-inFlight; got == http.StatusOK {
		t.Error("la requête en cours a survécu à Close")
	}
}
```

```go
// Fichier : internal/deploy/probe_test.go
package deploy

import (
	"context"
	"fmt"
	"net"
	"testing"
	"time"
)

// Une connexion ouverte mais sur laquelle aucune requête n'est encore arrivée (état « new »).
func TestShutdownWithNewConn(t *testing.T) {
	for _, open := range []bool{false, true} {
		b, _ := Start(time.Millisecond)
		if open {
			c, err := net.Dial("tcp", b.ln.Addr().String())
			if err != nil {
				t.Fatal(err)
			}
			defer c.Close()
			time.Sleep(10 * time.Millisecond)
		}
		start := time.Now()
		b.Stop(context.Background(), 0)
		fmt.Printf("connexion neuve ouverte=%-5v Shutdown en %v\n", open, time.Since(start).Round(10*time.Millisecond))
	}
}
```

```go
// Fichier : cmd/rolling/main.go
// Commande rolling : un déploiement progressif sous charge, avec un arrêt brutal puis propre.
package main

import (
	"context"
	"fmt"
	"log"
	"net/http"
	"net/http/httptest"
	"sync"
	"sync/atomic"
	"time"

	"example.com/svc/internal/deploy"
)

const (
	work   = 20 * time.Millisecond  // durée d'une requête
	period = 100 * time.Millisecond // période de sonde du répartiteur
)

func main() {
	for _, m := range []mode{brutal, shutdownOnly, graceful} {
		ok, errs := scenario(m)
		fmt.Printf("%-42s %5d requêtes réussies, %3d en erreur\n", names[m], ok, errs)
	}
}

type mode int

const (
	brutal       mode = iota // srv.Close()
	shutdownOnly             // srv.Shutdown() tout de suite, sans prévenir le répartiteur
	graceful                 // readyz à 503, attente, puis Shutdown
)

var names = map[mode]string{
	brutal:       "arrêt brutal (Close)",
	shutdownOnly: "Shutdown sans attente",
	graceful:     "arrêt propre (readyz, attente, Shutdown)",
}

func scenario(m mode) (ok, errs int64) {
	lb := deploy.NewBalancer(period)
	front := httptest.NewServer(lb)
	defer front.Close()
	var live []*deploy.Backend
	for range 2 {
		b := must(deploy.Start(work))
		lb.Add(b.URL)
		live = append(live, b)
	}
	time.Sleep(3 * period) // les deux instances sont vues prêtes

	var nOK, nErr atomic.Int64
	stop := make(chan struct{})
	var wg sync.WaitGroup
	client := &http.Client{Timeout: 2 * time.Second}
	for range 8 { // 8 clients en boucle
		wg.Go(func() {
			for {
				select {
				case <-stop:
					return
				default:
				}
				resp, err := client.Get(front.URL + "/work")
				if err == nil && resp.StatusCode == http.StatusOK {
					nOK.Add(1)
				} else {
					nErr.Add(1)
				}
				if err == nil {
					resp.Body.Close()
				}
			}
		})
	}
	// Le déploiement : on remplace les instances une par une.
	for i := range live {
		time.Sleep(time.Second)
		next := must(deploy.Start(work)) // la nouvelle version
		lb.Add(next.URL)
		time.Sleep(3 * period) // elle est prête et reçoit du trafic
		old := live[i]
		ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		switch m {
		case brutal:
			old.Kill()
		case shutdownOnly:
			if err := old.Stop(ctx, 0); err != nil {
				log.Fatal(err)
			}
		case graceful:
			if err := old.Stop(ctx, 3*period); err != nil {
				log.Fatal(err)
			}
		}
		cancel()
		lb.Remove(old.URL)
		live[i] = next
	}
	time.Sleep(time.Second)
	close(stop)
	wg.Wait()
	for _, b := range live {
		b.Kill()
	}
	return nOK.Load(), nErr.Load()
}

func must[T any](v T, err error) T {
	if err != nil {
		log.Fatal(err)
	}
	return v
}
```

```
$ for i in 1 2 3; do go run ./cmd/rolling; done
arrêt brutal (Close)                        1316 requêtes réussies,   7 en erreur
Shutdown sans attente                       1343 requêtes réussies,  38 en erreur
arrêt propre (readyz, attente, Shutdown)    1525 requêtes réussies,   0 en erreur
arrêt brutal (Close)                        1285 requêtes réussies,   6 en erreur
Shutdown sans attente                       1288 requêtes réussies,  32 en erreur
arrêt propre (readyz, attente, Shutdown)    1504 requêtes réussies,   0 en erreur
arrêt brutal (Close)                        1295 requêtes réussies,  41 en erreur
Shutdown sans attente                       1311 requêtes réussies,  13 en erreur
arrêt propre (readyz, attente, Shutdown)    1498 requêtes réussies,   0 en erreur
$ go test -race -v ./internal/deploy/
--- PASS: TestGracefulStop (5.43s)
--- PASS: TestKillLosesInFlight (0.05s)
connexion neuve ouverte=false Shutdown en 0s
connexion neuve ouverte=true  Shutdown en 5.33s
--- PASS: TestShutdownWithNewConn (5.34s)
PASS
ok  	example.com/svc/internal/deploy	11.849s
```

**Lecture :**

- **Seul l'arrêt propre ne perd aucune requête**, aux trois exécutions. Les deux autres méthodes perdent les
  requêtes envoyées pendant les 100 à 300 ms où le répartiteur croit encore l'instance prête.
- **L'arrêt propre compte plus de requêtes réussies** (environ 1 500 contre 1 300), mais il n'est pas plus rapide.
  Son scénario dure simplement plus longtemps : deux attentes de 300 ms de plus, soit environ 4,2 s contre 3,6 s.
  Rapporté à la durée, le débit est le même, environ 365 requêtes par seconde. On compare donc les **erreurs**,
  pas les totaux.
- **`TestGracefulStop` prend 5,43 s**, et non 0,3 s. Le client du test a ouvert une connexion qu'il n'a pas
  encore utilisée, et `Shutdown` l'attend plus de 5 s : c'est le détail `StateNew` du cours, isolé par
  `TestShutdownWithNewConn`.

Le `SIGQUIT`, sur un petit programme qui a trois goroutines bloquées :

```
$ ./quit & sleep 1; kill -QUIT %1; wait %1; echo "code de sortie $?"
SIGQUIT: quit
goroutine 1 gp=… m=nil [sleep]:
main.main()
…
goroutine 8 gp=… m=nil [chan receive]:
main.main.func1()
…
code de sortie 2
```

Le vidage est complet (12 goroutines, celles du *runtime* comprises), mais le programme est mort.

## Explication du code

| Élément | Rôle |
|---|---|
| `net.Listen("tcp", "127.0.0.1:0")` | Un port libre choisi par le système : plusieurs instances dans le même processus, comme dans les tests. |
| `/livez` | Ne vérifie rien d'autre que le serveur HTTP : un échec signifie « redémarre-moi ». |
| `/readyz` et `draining` | Un `atomic.Bool` : le gestionnaire de `SIGTERM` le passe à vrai, et les sondes le lisent sans verrou. |
| `Stop(ctx, propagation)` | Les trois temps de l'arrêt. `propagation` doit couvrir au moins une période de sonde du répartiteur. |
| `Kill` | `srv.Close()` : ferme écoute **et** connexions en cours. Les requêtes en cours sont perdues (`TestKillLosesInFlight`). |
| `Balancer.probe` | Toutes les `period`, interroge `/readyz` de chaque instance et publie la liste des prêtes (`atomic.Pointer`, N6 L7). |
| `ReverseProxy.Rewrite` et `SetURL` | Dirige la requête vers l'instance. `NewSingleHostReverseProxy` ferait la même chose, mais elle s'appuie sur le champ `Director`, déprécié. |
| `ReverseProxy.ErrorHandler` | Une instance injoignable donne 502 au client : c'est ce que comptent les « erreurs ». |
| `lb.Add(next)` puis `time.Sleep(3 * period)` | La nouvelle version reçoit du trafic **avant** qu'on arrête l'ancienne : la capacité ne baisse jamais. |
| `TestShutdownWithNewConn` | Ouvre une connexion TCP sans y envoyer de requête, et mesure la durée de `Shutdown`. |

## Erreurs fréquentes

1. **S'arrêter dès `SIGTERM`** (`Close`, ou `Shutdown` immédiat) : les requêtes arrivées pendant le retrait
   du répartiteur échouent.
2. **Une sonde de vie qui vérifie la base** : une panne de la base fait redémarrer toutes les instances.
3. **Une seule sonde pour tout** (`/health`), qui sert à la fois à la vie et à la disponibilité.
4. **Un délai d'arrêt du service plus long que celui de l'orchestrateur** : `SIGKILL` au milieu de la
   fermeture.
5. **Une migration qui casse l'ancienne version** encore en service pendant le déploiement, et rend le
   retour arrière impossible.
6. **Déployer `latest`** : on ne sait plus revenir à « la version d'avant ».
7. **`SIGQUIT` en production** pour voir les goroutines : le service s'arrête.
8. **Corriger une instance à la main** pendant un incident.
9. **Diagnostiquer avant de rétablir.**

Les erreurs 4 et 6 se détectent avant de déployer : des délais qui ne s'emboîtent pas, et une image dont l'étiquette ne désigne pas une version fixe.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"regexp"
	"strings"
	"time"
)

type Deployment struct {
	Image                             string
	Propagation, Request, Close, Kill time.Duration
}

var version = regexp.MustCompile(`:v?\d+\.\d+\.\d+$`)

func (d Deployment) Validate() error {
	var errs []error
	if !strings.Contains(d.Image, "@sha256:") && !version.MatchString(d.Image) {
		errs = append(errs, fmt.Errorf("image %q : étiquette X.Y.Z ou empreinte attendue", d.Image))
	}
	if need := d.Propagation + d.Request + d.Close; need >= d.Kill {
		errs = append(errs, fmt.Errorf("arrêt : %v nécessaires, SIGKILL après %v", need, d.Kill))
	}
	return errors.Join(errs...)
}

func main() {
	const s = time.Second
	for _, d := range []Deployment{
		{"registre.example/svc:1.3.0", 5 * s, 10 * s, 5 * s, 30 * s},
		{"registre.example/svc:latest", 5 * s, 30 * s, 5 * s, 30 * s},
		{"registre.example/svc", 1 * s, 5 * s, 1 * s, 10 * s}, // sans étiquette : latest
	} {
		fmt.Printf("%s\n  %v\n", d.Image, d.Validate())
	}
}
```

Sortie :

```
registre.example/svc:1.3.0
  <nil>
registre.example/svc:latest
  image "registre.example/svc:latest" : étiquette X.Y.Z ou empreinte attendue
arrêt : 40s nécessaires, SIGKILL après 30s
registre.example/svc
  image "registre.example/svc" : étiquette X.Y.Z ou empreinte attendue
```

## Bonnes pratiques Go

- `/livez` trivial, `/readyz` qui reflète l'état local (démarrage, arrêt en cours), sur l'adresse publique
  ou celle de l'orchestrateur, mais sans détails internes.
- Sur `SIGTERM` : `/readyz` → 503, attente de propagation, `Shutdown(ctx)` avec un délai, fermeture des
  ressources, sortie.
- Délais emboîtés et notés dans la configuration (leçon 5) : propagation + plus longue requête < délai de
  l'orchestrateur.
- Images désignées par une étiquette immuable ; migrations en deux temps ; drapeaux pour désactiver sans
  redéployer.
- Diagnostic par l'adresse d'administration (profils, goroutines), les métriques, les traces et les journaux,
  jamais par une modification à la main.
- Une analyse après chaque incident, dont les actions deviennent des tests et des alertes.

Recevoir `SIGTERM` avec `signal.NotifyContext`, et savoir **pourquoi** on s'arrête (`context.Cause`). Les ressources se ferment dans l'ordre inverse de leur ouverture, chacune même si la précédente a échoué, sous un délai commun. Le programme s'envoie le signal à lui-même ; l'exercice intermédiaire assemble le service complet.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"os"
	"os/signal"
	"slices"
	"syscall"
	"time"
)

type closer struct {
	name  string
	close func(context.Context) error
}

func closeAll(ctx context.Context, opened []closer) error {
	var errs []error
	for _, c := range slices.Backward(opened) {
		err := c.close(ctx)
		fmt.Printf("fermeture : %-10s %v\n", c.name, err)
		if err != nil {
			errs = append(errs, fmt.Errorf("%s : %w", c.name, err)) // et on continue
		}
	}
	return errors.Join(errs...)
}

func main() {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()
	quick := func(context.Context) error { return nil }
	opened := []closer{
		{"base", quick},
		{"traces", func(ctx context.Context) error { <-ctx.Done(); return ctx.Err() }}, // collecteur injoignable
		{"HTTP", quick},
	}

	syscall.Kill(os.Getpid(), syscall.SIGTERM) // ce que fait l'orchestrateur
	<-ctx.Done()
	fmt.Println("arrêt demandé :", context.Cause(ctx))
	stop() // un second signal retrouve son effet normal : il arrête tout de suite

	// Un contexte NEUF : ctx est déjà annulé, il ferait échouer toutes les fermetures.
	shutdown, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
	defer cancel()
	fmt.Println("bilan :", closeAll(shutdown, opened))
}
```

Sortie :

```
arrêt demandé : terminated signal received
fermeture : HTTP       <nil>
fermeture : traces     context deadline exceeded
fermeture : base       <nil>
bilan : traces : context deadline exceeded
```

## Ce que je dois retenir

- Un déploiement progressif fait tourner deux versions en même temps : code et schéma doivent le supporter.
- Vie : « redémarre-moi » ; disponibilité : « ne m'envoie plus de trafic ». Jamais une dépendance dans la vie.
- Arrêt : ne plus être prêt, attendre, `Shutdown`, fermer. Mesuré : 0 erreur, contre 6 à 41 sinon.
- `Shutdown` peut attendre 5 à 6 s une connexion neuve inutilisée : à compter dans le budget d'arrêt.
- En incident : rétablir d'abord (retour arrière, drapeau), comprendre ensuite, sans toucher aux instances.

---

➡️ [Exercices](exercices.md)
