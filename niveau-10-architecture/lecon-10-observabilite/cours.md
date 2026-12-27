# Leçon 10 — Observabilité

> Un service en production est une boîte noire, sauf ce qu'on a décidé, à l'avance, de faire sortir. La
> question « pourquoi les emprunts sont-ils lents depuis 14 h ? » n'a de réponse que si le service mesure la
> durée de ses requêtes, par route, et que ses journaux permettent de suivre **une** requête à travers
> plusieurs services. Ce n'est pas un ajout de fin de projet : c'est une décision d'**architecture** —
> quels signaux, à quels endroits, avec quels identifiants. Les outils (`log/slog`, Prometheus,
> OpenTelemetry) sont l'objet du niveau 12 ; cette leçon décide de ce qu'ils devront faire, avec la seule
> bibliothèque standard.

## Objectifs

1. Distinguer les trois signaux — journaux, métriques, traces — et ce que chacun permet.
2. Instrumenter aux **frontières** (requêtes entrantes, appels sortants, messages), une fois.
3. Mesurer un service avec RED et une ressource avec USE.
4. Propager un **identifiant de corrélation** à travers les services.
5. Maîtriser la **cardinalité** des métriques.
6. Alerter sur des symptômes, avec des objectifs de service.

## Explication

### Trois signaux, trois questions

| Signal | Répond à | Forme | Coût |
|---|---|---|---|
| **Métriques** | « Est-ce que ça va ? Depuis quand ça se dégrade ? » | des nombres agrégés dans le temps (compteurs, histogrammes) | faible et **constant**, quel que soit le trafic |
| **Journaux** | « Que s'est-il passé pour **cette** requête ? » | un événement par ligne, avec ses détails | proportionnel au trafic |
| **Traces** | « Où le temps a-t-il été passé, de service en service ? » | l'arbre des appels d'une requête, avec leurs durées | élevé ; on échantillonne |

On les combine : une **métrique** déclenche l'alerte (« le taux d'erreurs dépasse 1 % »), les **journaux**
filtrés par route et par période montrent les erreurs, l'**identifiant** d'une requête fautive mène à sa
**trace**, qui montre que le temps est perdu dans l'appel au catalogue.

Les mêmes six requêtes, vues par les trois signaux. Les durées sont fixées pour que la sortie soit reproductible.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"time"
)

type span struct {
	name  string
	d     time.Duration
	depth int
}

type request struct {
	id     string
	route  string
	status int
	spans  []span // le premier est la requête entière
}

func main() {
	ms := time.Millisecond
	var reqs []request
	for i, sql := range []time.Duration{4, 5, 4, 380, 6, 5} {
		status, total := 200, sql*ms+3*ms
		if sql > 300 {
			status = 504
		}
		reqs = append(reqs, request{fmt.Sprintf("r%d", i+1), "GET /books/{id}", status, []span{
			{"GET /books/{id}", total, 0}, {"appel catalogue", total - ms, 1}, {"requête SQL", sql * ms, 2}}})
	}

	fmt.Println("MÉTRIQUES : est-ce que ça va ?")
	count := map[int]int{}
	slow := 0
	for _, r := range reqs {
		count[r.status]++
		if r.spans[0].d > 100*ms {
			slow++
		}
	}
	fmt.Printf("  requêtes=%d erreurs=%d plus de 100 ms=%d\n", len(reqs), count[504], slow)

	fmt.Println("JOURNAUX, filtrés sur status=504 : laquelle ?")
	var bad request
	for _, r := range reqs {
		if r.status == 504 {
			bad = r
			fmt.Printf("  id=%s route=%q status=%d durée=%v\n", r.id, r.route, r.status, r.spans[0].d)
		}
	}

	fmt.Println("TRACE de", bad.id, ": où est passé le temps ?")
	for _, s := range bad.spans {
		fmt.Printf("  %s%-*s %v\n", strings.Repeat("  ", s.depth), 24-2*s.depth, s.name, s.d)
	}
}
```

Sortie :

```
MÉTRIQUES : est-ce que ça va ?
  requêtes=6 erreurs=1 plus de 100 ms=1
JOURNAUX, filtrés sur status=504 : laquelle ?
  id=r4 route="GET /books/{id}" status=504 durée=383ms
TRACE de r4 : où est passé le temps ?
  GET /books/{id}          383ms
    appel catalogue        382ms
      requête SQL          380ms
```

### Instrumenter aux frontières

Le code métier ne doit pas être truffé d'instrumentation. Les mesures utiles se prennent aux
**frontières**, là où une requête entre ou sort :

- **requêtes entrantes** : un middleware HTTP (N7 L3), un intercepteur gRPC (N7 L12), l'enveloppe d'un
  consommateur de messages ;
- **appels sortants** : un `http.RoundTripper` décorateur, une enveloppe autour du client de base, du
  courtier, du client résilient (leçon 9) ;
- **tâches de fond** : chaque exécution d'un relais (leçon 8) ou d'un travail planifié.

C'est pour cela que l'observabilité est une décision d'architecture : si les dépendances sont des
interfaces (leçon 4), un décorateur les instrumente sans les modifier ; si le contexte est propagé
partout (N6 L8), l'identifiant de corrélation suit la requête. Un code qui crée ses clients au milieu des
fonctions, ou qui ne propage pas son contexte, est très difficile à observer après coup.

Les événements **métier** (« emprunt refusé : trop d'emprunts ») méritent aussi d'être comptés : une
métrique `loans_refused_total{reason=…}` dit au métier ce que le service fait réellement.

Le décorateur a la **même** interface que ce qu'il observe : `Service` ne sait pas qu'il est mesuré, et son code ne contient aucune métrique.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"time"
)

// ----- le métier : aucune trace d'instrumentation -----

type Titles interface {
	Title(ctx context.Context, isbn string) (string, error)
}

type Service struct{ titles Titles }

func (s Service) Receipt(ctx context.Context, isbn string) string {
	t, err := s.titles.Title(ctx, isbn)
	if err != nil {
		return "ISBN " + isbn
	}
	return t
}

type catalog map[string]string

func (c catalog) Title(_ context.Context, isbn string) (string, error) {
	if t, ok := c[isbn]; ok {
		return t, nil
	}
	return "", errors.New("inconnu")
}

// ----- la frontière : un décorateur, ajouté à l'assemblage -----

type stats struct {
	calls, errors int
	total         time.Duration
}

type observed struct {
	next Titles
	st   *stats
	now  func() time.Time
}

func (o observed) Title(ctx context.Context, isbn string) (t string, err error) {
	start := o.now()
	defer func() {
		o.st.calls++
		o.st.total += o.now().Sub(start)
		if err != nil {
			o.st.errors++
		}
	}()
	return o.next.Title(ctx, isbn)
}

func main() {
	clock := time.Date(2026, 3, 1, 0, 0, 0, 0, time.UTC)
	now := func() time.Time { clock = clock.Add(5 * time.Millisecond); return clock } // horloge simulée
	st := &stats{}
	real := catalog{"1": "La Peste"}

	for _, t := range []Titles{real, observed{real, st, now}} { // avec et sans : Service ne change pas
		s := Service{t}
		fmt.Println(s.Receipt(context.Background(), "1"), "|", s.Receipt(context.Background(), "2"))
	}
	fmt.Printf("%+v\n", *st)
}
```

Sortie :

```
La Peste | ISBN 2
La Peste | ISBN 2
{calls:2 errors:1 total:10000000}
```

### RED et USE

Deux grilles pour ne rien oublier :

- **RED**, pour chaque service et chaque route : **R**ate (requêtes par seconde), **E**rrors (part des
  erreurs), **D**uration (distribution des durées — un histogramme, pas une moyenne).
- **USE**, pour chaque ressource (pool de connexions, file, processeur) : **U**tilization (part occupée),
  **S**aturation (travail en attente), **E**rrors. Le pool de connexions de N8 L5 (`InUse`, `WaitCount`)
  et l'âge de l'*outbox* (leçon 8) en sont des exemples.

Une **moyenne** de durée cache tout : dans l'exemple, la moyenne vaut 15 ms alors qu'une requête sur trois a
pris 40 ms. Les histogrammes (nombre de requêtes par tranche de durée) permettent de calculer les
**percentiles** (le p99 : la durée sous laquelle se trouvent 99 % des requêtes), qui seuls décrivent
l'expérience des utilisateurs les moins chanceux. Le niveau 11 y revient.

Un percentile lu dans un histogramme est une **borne** : la vraie valeur se trouve quelque part dans la tranche. D'où l'importance de placer une borne sur l'objectif visé. USE, lui, se lit sur la ressource : ici, un petit pool.

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
	"time"
)

var bounds = []time.Duration{10, 50, 100, 300, 1000} // en ms

// quantile rend la tranche qui contient le q-ième centile.
func quantile(counts []int, n int, q float64) string {
	rank := int(q*float64(n) + 0.5) // rang de la requête cherchée, à partir de 1
	seen := 0
	for i, c := range counts {
		if seen += c; seen >= rank {
			if i == len(bounds) {
				return "> 1s"
			}
			return "≤ " + (bounds[i] * time.Millisecond).String()
		}
	}
	return "?"
}

type pool struct {
	size, inUse, waiting, errors int
}

func (p *pool) acquire() {
	if p.inUse < p.size {
		p.inUse++
		return
	}
	p.waiting++
}

func main() {
	// 1000 requêtes : 900 à 8 ms, 85 à 80 ms, 15 à 700 ms.
	var ds []time.Duration
	for range 900 {
		ds = append(ds, 8)
	}
	for range 85 {
		ds = append(ds, 80)
	}
	for range 15 {
		ds = append(ds, 700)
	}
	counts := make([]int, len(bounds)+1)
	var sum time.Duration
	for _, d := range ds {
		i, _ := slices.BinarySearch(bounds, d)
		counts[i]++
		sum += d
	}
	fmt.Println("RED  tranches :", counts)
	fmt.Println("     moyenne  :", sum*time.Millisecond/time.Duration(len(ds)))
	for _, q := range []float64{0.50, 0.95, 0.99} {
		exact := ds[int(q*float64(len(ds))+0.5)-1] * time.Millisecond // ds est déjà trié
		fmt.Printf("     p%.0f      : histogramme %-7s exact %v\n", q*100, quantile(counts, len(ds), q), exact)
	}

	p := &pool{size: 10}
	for range 13 {
		p.acquire()
	}
	fmt.Printf("USE  pool : utilisation %d %%, saturation %d en attente, erreurs %d\n", 100*p.inUse/p.size, p.waiting, p.errors)
}
```

Sortie :

```
RED  tranches : [900 0 85 0 15 0]
     moyenne  : 24.5ms
     p50      : histogramme ≤ 10ms  exact 8ms
     p95      : histogramme ≤ 100ms exact 80ms
     p99      : histogramme ≤ 1s    exact 700ms
USE  pool : utilisation 100 %, saturation 3 en attente, erreurs 0
```

### L'identifiant de corrélation

Chaque requête reçoit un identifiant à l'entrée (repris de l'appelant s'il en fournit un, borné en taille
— projet 3, D5), mis dans le contexte, écrit dans **chaque** ligne de journal et **propagé** dans les appels
sortants (en-tête `X-Request-ID`). On peut alors retrouver tous les journaux d'une requête dans tous les
services. Les traces généralisent cette idée : le standard W3C *Trace Context* (en-tête `traceparent`),
qu'OpenTelemetry implémente (niveau 12), propage un identifiant de trace **et** la position de chaque appel
dans l'arbre.

L'exemple le fait passer par HTTP. Une **file** pose le même problème : le contexte ne traverse pas un message. Il faut écrire l'identifiant dans le message, puis le remettre dans un contexte à l'arrivée.

#### Programme complet

```go
package main

import (
	"context"
	"encoding/json"
	"fmt"
)

type ctxKey struct{}

func withID(ctx context.Context, id string) context.Context {
	return context.WithValue(ctx, ctxKey{}, id)
}
func idOf(ctx context.Context) string {
	id, ok := ctx.Value(ctxKey{}).(string)
	if !ok {
		return "sans-id"
	}
	return id
}

// Toute ligne passe par ici : personne ne peut oublier l'identifiant… s'il transmet son contexte.
func logf(ctx context.Context, format string, args ...any) {
	fmt.Printf("id=%s "+format+"\n", append([]any{idOf(ctx)}, args...)...)
}

type message struct {
	RequestID string `json:"request_id"` // des métadonnées, à côté du contenu
	Book      string `json:"book"`
}

func borrow(ctx context.Context, queue chan<- []byte, book string) {
	logf(ctx, "emprunt de %s", book)
	b, _ := json.Marshal(message{idOf(ctx), book})
	queue <- b
}

func consume(queue <-chan []byte) {
	for raw := range queue {
		var m message
		if json.Unmarshal(raw, &m) != nil {
			continue
		}
		ctx := withID(context.Background(), m.RequestID) // rétabli de l'autre côté
		sendMail(ctx, m.Book)
	}
}

func sendMail(ctx context.Context, book string) {
	logf(ctx, "courriel pour %s", book)
	logf(context.Background(), "contexte oublié : ligne orpheline") // la faute classique
}

func main() {
	queue := make(chan []byte, 2)
	borrow(withID(context.Background(), "req-1"), queue, "Nana")
	borrow(withID(context.Background(), "req-2"), queue, "Germinal")
	close(queue)
	consume(queue)
}
```

Sortie :

```
id=req-1 emprunt de Nana
id=req-2 emprunt de Germinal
id=req-1 courriel pour Nana
id=sans-id contexte oublié : ligne orpheline
id=req-2 courriel pour Germinal
id=sans-id contexte oublié : ligne orpheline
```

### La cardinalité

Chaque **combinaison distincte** de valeurs d'étiquettes crée une **série** à stocker. Étiqueter par le
chemin brut (`/books/1`, `/books/2`…) crée une série par livre : mesuré, **1 000 séries** pour 1 000 livres,
contre **1** avec le motif de route (`GET /books/{id}`). Avec des millions d'identifiants, le système de
métriques s'effondre. Règles :

- étiquettes à **faible cardinalité** seulement : route (motif), méthode, statut, nom de dépendance ;
- jamais d'identifiant d'utilisateur, d'adresse IP, d'URL complète, de message d'erreur libre ;
- les détails par requête vont dans les **journaux** et les **traces**, pas dans les métriques.

Depuis Go 1.23, `r.Pattern` donne le motif de la route choisie par le `ServeMux` — y compris dans un
middleware placé **autour** du routeur, une fois `ServeHTTP` revenu (vérifié), à condition qu'aucun
middleware intermédiaire n'ait copié la requête (`WithContext`, `Clone`). Une route inconnue (404 du
routeur) laisse le motif vide : on la regroupe sous une seule valeur.

Les étiquettes se **multiplient** entre elles. Et `r.Pattern`, lui, doit être lu avec précaution : vide pour un 404 et un 405, et perdu si un middleware intermédiaire a copié la requête.

#### Programme complet

```go
package main

import (
	"context"
	"fmt"
	"net/http"
	"net/http/httptest"
)

func series(labels map[string]int) int {
	n := 1
	for _, values := range labels {
		n *= values
	}
	return n
}

// route lit le motif APRÈS le passage du ServeMux.
func route(next http.Handler, seen map[string]int) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		next.ServeHTTP(w, r)
		p := r.Pattern
		if p == "" {
			p = "aucune"
		}
		seen[p]++
	})
}

// copying : un middleware banal, qui ajoute une valeur au contexte.
func copying(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		next.ServeHTTP(w, r.WithContext(context.WithValue(r.Context(), "k", 1)))
	})
}

func main() {
	fmt.Println("route × méthode × statut           :", series(map[string]int{"route": 20, "méthode": 4, "statut": 8}))
	fmt.Println("… × adhérent (50 000), pire des cas :", series(map[string]int{"route": 20, "méthode": 4, "statut": 8, "adhérent": 50_000}))

	mux := http.NewServeMux()
	mux.HandleFunc("GET /books/{id}", func(http.ResponseWriter, *http.Request) {})
	call := func(h http.Handler) {
		for _, c := range [][2]string{{"GET", "/books/1"}, {"GET", "/books/2"}, {"GET", "/x"}, {"DELETE", "/books/1"}} {
			h.ServeHTTP(httptest.NewRecorder(), httptest.NewRequest(c[0], c[1], nil))
		}
	}
	good, lost := map[string]int{}, map[string]int{}
	call(route(mux, good))
	call(route(copying(mux), lost)) // la copie a reçu le motif, pas l'originale
	fmt.Println("route autour du mux      :", good)
	fmt.Println("copie entre les deux     :", lost)

	ok := map[string]int{}
	call(copying(route(mux, ok))) // corrigé : la mesure au plus près du mux
	fmt.Println("copie à l'extérieur      :", ok)
}
```

Sortie :

```
route × méthode × statut           : 640
… × adhérent (50 000), pire des cas : 32000000
route autour du mux      : map[GET /books/{id}:2 aucune:2]
copie entre les deux     : map[aucune:4]
copie à l'extérieur      : map[GET /books/{id}:2 aucune:2]
```

### Alerter sur les symptômes

On alerte sur ce que **voient les utilisateurs** — taux d'erreurs, durée au p99 — pas sur les causes
(processeur à 80 %, mémoire), qui ne sont souvent pas des problèmes. Un **objectif de service** (SLO) chiffre
l'attente : « 99,5 % des emprunts réussissent en moins de 300 ms, sur 30 jours ». L'écart toléré (0,5 %)
est le **budget d'erreurs** : tant qu'il n'est pas épuisé, on déploie ; quand il l'est, on stabilise.

Un objectif de 99,5 % sur 30 jours, avec un million de requêtes par mois, autorise 5 000 échecs. Ce qui compte pour une alerte n'est pas le nombre d'erreurs, mais la **vitesse** à laquelle elles consomment ce budget.

#### Programme complet

```go
package main

import (
	"fmt"
	"time"
)

type SLO struct {
	Target float64 // 0.995 : part de requêtes réussies
	Window time.Duration
}

// budget : nombre d'échecs tolérés sur la fenêtre.
func (s SLO) budget(requests int) int { return int(float64(requests)*(1-s.Target) + 0.5) }

// burn : 1 = le budget dure exactement la fenêtre ; 10 = il est épuisé dix fois plus vite.
func (s SLO) burn(failed, total int) float64 {
	if total == 0 {
		return 0
	}
	return float64(failed) / float64(total) / (1 - s.Target)
}

func main() {
	slo := SLO{Target: 0.995, Window: 30 * 24 * time.Hour}
	fmt.Println("échecs tolérés par mois :", slo.budget(1_000_000))

	for _, h := range []struct {
		what          string
		failed, total int
	}{
		{"nuit calme, 1 échec", 1, 40},
		{"heure normale", 7, 1400},
		{"petite dégradation", 28, 1400},
		{"panne d'une dépendance", 700, 1400},
	} {
		b := slo.burn(h.failed, h.total)
		left := time.Duration(float64(slo.Window) / b).Round(time.Hour)
		action := "rien"
		switch { // des seuils à choisir avec l'équipe ; exiger un volume minimal évite de réveiller pour 1 échec
		case b >= 14 && h.total >= 100:
			action = "RÉVEILLER quelqu'un"
		case b >= 3 && h.total >= 100:
			action = "ouvrir un ticket"
		}
		fmt.Printf("%-23s consommation ×%-5.1f budget épuisé en %-8v → %s\n", h.what, b, left, action)
	}
}
```

Sortie :

```
échecs tolérés par mois : 5000
nuit calme, 1 échec     consommation ×5.0   budget épuisé en 144h0m0s → rien
heure normale           consommation ×1.0   budget épuisé en 720h0m0s → rien
petite dégradation      consommation ×4.0   budget épuisé en 180h0m0s → ouvrir un ticket
panne d'une dépendance  consommation ×100.0 budget épuisé en 7h0m0s   → RÉVEILLER quelqu'un
```

### Quand ne pas le faire

- **Tout journaliser** : chaque appel de fonction, chaque valeur. Le volume coûte (stockage, temps), noie
  l'information, et finit par contenir des données personnelles ou des secrets (N7 L9, niveau 12).
- **Des métriques par utilisateur ou par identifiant** : la cardinalité explose.
- **Des traces distribuées pour un service unique et simple** : des métriques RED et des journaux corrélés
  suffisent.
- **Des tableaux de bord sans alerte** et des alertes sans action possible : une alerte doit dire quoi faire.

Moins de lignes, sans perdre l'essentiel : toutes les erreurs et les lenteurs, et un échantillon du reste. Les métriques, elles, comptent tout.

#### Programme complet

```go
package main

import (
	"fmt"
	"time"
)

type entry struct {
	id     int
	status int
	d      time.Duration
}

type sampler struct {
	every int
	seen  int
}

// keep : toujours ce qui est anormal ; sinon, une ligne sur every.
func (s *sampler) keep(e entry) (bool, string) {
	if e.status >= 500 {
		return true, "erreur"
	}
	if e.d > 300*time.Millisecond {
		return true, "lente"
	}
	s.seen++
	return s.seen%s.every == 1, "échantillon"
}

func main() {
	s := &sampler{every: 100}
	kept, total := map[string]int{}, 0
	for i := range 1000 {
		e := entry{i, 200, 5 * time.Millisecond}
		switch i {
		case 137, 512:
			e.status = 500
		case 700:
			e.d = 2 * time.Second
		}
		total++ // la métrique : exacte, et une seule série quel que soit le trafic
		if ok, why := s.keep(e); ok {
			kept[why]++
		}
	}
	fmt.Println("comptées par la métrique :", total)
	fmt.Println("lignes de journal gardées :", kept)
}
```

Sortie :

```
comptées par la métrique : 1000
lignes de journal gardées : map[erreur:2 lente:1 échantillon:10]
```

## Exemple

Un service « prêt » qui appelle un service « catalogue » : métriques RED par motif de route, une ligne de
journal par requête, identifiant propagé à l'appel sortant, et une démonstration de la cardinalité. Une
horloge simulée rend les durées déterministes ; la sortie est vérifiée par `go test`.

```go
// Fichier : obs/metrics.go
// Package obs : de l'observabilité avec la seule bibliothèque standard.
// (Le niveau 12 remplace ce registre par Prometheus et OpenTelemetry ; les DÉCISIONS restent.)
package obs

import (
	"fmt"
	"io"
	"slices"
	"strings"
	"sync"
	"time"
)

// Buckets : bornes supérieures des tranches de durée (la dernière, +Inf, est implicite).
var Buckets = []time.Duration{5 * time.Millisecond, 25 * time.Millisecond, 100 * time.Millisecond, 500 * time.Millisecond}

type histogram struct {
	counts []int64 // une case par borne, plus +Inf
	sum    time.Duration
	n      int64
}

type Registry struct {
	mu       sync.Mutex
	counters map[string]int64
	hists    map[string]*histogram
}

func NewRegistry() *Registry {
	return &Registry{counters: map[string]int64{}, hists: map[string]*histogram{}}
}

func key(name string, labels ...string) string {
	if len(labels) == 0 {
		return name
	}
	var b strings.Builder
	b.WriteString(name + "{")
	for i := 0; i+1 < len(labels); i += 2 {
		if i > 0 {
			b.WriteByte(',')
		}
		fmt.Fprintf(&b, "%s=%q", labels[i], labels[i+1])
	}
	b.WriteByte('}')
	return b.String()
}

func (r *Registry) Inc(name string, labels ...string) {
	r.mu.Lock()
	defer r.mu.Unlock()
	r.counters[key(name, labels...)]++
}

func (r *Registry) Observe(name string, d time.Duration, labels ...string) {
	r.mu.Lock()
	defer r.mu.Unlock()
	k := key(name, labels...)
	h, ok := r.hists[k]
	if !ok {
		h = &histogram{counts: make([]int64, len(Buckets)+1)}
		r.hists[k] = h
	}
	i, _ := slices.BinarySearch(Buckets, d)
	h.counts[i]++
	h.sum += d
	h.n++
}

// Series : le nombre de séries distinctes (compteurs + histogrammes) — leur coût de stockage.
func (r *Registry) Series() int {
	r.mu.Lock()
	defer r.mu.Unlock()
	return len(r.counters) + len(r.hists)
}

// WriteText écrit toutes les séries, triées, une par ligne.
func (r *Registry) WriteText(w io.Writer) {
	r.mu.Lock()
	defer r.mu.Unlock()
	var lines []string
	for k, v := range r.counters {
		lines = append(lines, fmt.Sprintf("%s %d", k, v))
	}
	for k, h := range r.hists {
		var parts []string
		for i, c := range h.counts {
			le := "+Inf"
			if i < len(Buckets) {
				le = Buckets[i].String()
			}
			parts = append(parts, fmt.Sprintf("≤%s:%d", le, c))
		}
		lines = append(lines, fmt.Sprintf("%s n=%d moyenne=%v [%s]", k, h.n, h.sum/time.Duration(h.n), strings.Join(parts, " ")))
	}
	slices.Sort(lines)
	for _, l := range lines {
		fmt.Fprintln(w, l)
	}
}
```

```go
// Fichier : obs/http.go
package obs

import (
	"context"
	"crypto/rand"
	"log"
	"net/http"
	"strconv"
	"time"
)

type ctxKey struct{}

// RequestID rend l'identifiant de la requête en cours (vide s'il n'y en a pas).
func RequestID(ctx context.Context) string {
	id, _ := ctx.Value(ctxKey{}).(string)
	return id
}

type statusWriter struct {
	http.ResponseWriter
	status int
}

func (s *statusWriter) WriteHeader(code int) { s.status = code; s.ResponseWriter.WriteHeader(code) }

// Unwrap laisse http.ResponseController atteindre le vrai ResponseWriter (Flush, délais… : N7 L3).
func (s *statusWriter) Unwrap() http.ResponseWriter { return s.ResponseWriter }

// Middleware : à la FRONTIÈRE du service, une seule fois pour toutes les routes :
//   - identifiant de requête (repris de l'appelant, ou créé), propagé par le contexte ;
//   - les métriques RED : taux (compteur), erreurs (étiquette status), durée (histogramme) ;
//   - UNE ligne de journal par requête.
//
// L'étiquette de route est le MOTIF (« GET /books/{id} »), jamais le chemin brut.
func Middleware(next http.Handler, reg *Registry, logger *log.Logger, now func() time.Time) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		id := r.Header.Get("X-Request-ID")
		if id == "" || len(id) > 64 {
			id = rand.Text()[:16]
		}
		r = r.WithContext(context.WithValue(r.Context(), ctxKey{}, id))
		w.Header().Set("X-Request-ID", id)
		sw := &statusWriter{ResponseWriter: w, status: http.StatusOK}
		start := now()
		next.ServeHTTP(sw, r)
		d := now().Sub(start)

		route := r.Pattern // rempli par le ServeMux pendant ServeHTTP
		if route == "" {
			route = "aucune" // 404 du routeur : une seule série, quel que soit le chemin
		}
		status := strconv.Itoa(sw.status)
		reg.Inc("http_requests_total", "route", route, "status", status)
		reg.Observe("http_request_duration", d, "route", route)
		logger.Printf("requête id=%s route=%q status=%s durée=%v", id, route, status, d)
	})
}

// Transport propage l'identifiant de requête aux appels SORTANTS : la même requête se
// retrouve dans les journaux de chaque service traversé.
type Transport struct{ Base http.RoundTripper }

func (t Transport) RoundTrip(r *http.Request) (*http.Response, error) {
	if id := RequestID(r.Context()); id != "" {
		r = r.Clone(r.Context()) // un RoundTripper ne modifie pas la requête reçue
		r.Header.Set("X-Request-ID", id)
	}
	return t.Base.RoundTrip(r)
}
```

```go
// Fichier : obs/example_test.go
package obs_test

import (
	"fmt"
	"log"
	"net/http"
	"net/http/httptest"
	"os"
	"time"

	"exemple/obs"
)

func Example() {
	// Une horloge simulée qui avance de 3, 40, 3… ms : des durées déterministes.
	steps := []time.Duration{3, 40, 3, 600, 1, 1}
	cur, i := time.Date(2026, 3, 1, 0, 0, 0, 0, time.UTC), 0
	now := func() time.Time {
		t := cur
		if i%2 == 1 { // la fin de la requête
			cur = cur.Add(steps[i/2] * time.Millisecond)
			t = cur
		}
		i++
		return t
	}
	logger := log.New(os.Stdout, "", 0)
	reg := obs.NewRegistry()

	// Le service « catalogue », appelé par le service « prêt ».
	catalog := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		fmt.Println("catalogue : reçu X-Request-ID =", r.Header.Get("X-Request-ID"))
	}))
	defer catalog.Close()
	client := &http.Client{Transport: obs.Transport{Base: http.DefaultTransport}}

	mux := http.NewServeMux()
	mux.HandleFunc("GET /books/{id}", func(w http.ResponseWriter, r *http.Request) {
		if r.PathValue("id") == "panne" {
			http.Error(w, "erreur interne", http.StatusInternalServerError)
			return
		}
		req, _ := http.NewRequestWithContext(r.Context(), "GET", catalog.URL, nil)
		if resp, err := client.Do(req); err == nil {
			resp.Body.Close()
		}
	})
	h := obs.Middleware(mux, reg, logger, now)

	for _, c := range []struct{ path, id string }{
		{"/books/1", "client-abc"}, {"/books/2", "client-def"}, {"/books/panne", "client-ghi"},
	} {
		req := httptest.NewRequest("GET", c.path, nil)
		req.Header.Set("X-Request-ID", c.id)
		h.ServeHTTP(httptest.NewRecorder(), req)
	}
	fmt.Println("--- /metrics")
	reg.WriteText(os.Stdout)

	// La cardinalité : 1 000 livres différents, deux façons d'étiqueter.
	byPath, byPattern := obs.NewRegistry(), obs.NewRegistry()
	for n := range 1000 {
		byPath.Inc("http_requests_total", "route", fmt.Sprintf("/books/%d", n))
		byPattern.Inc("http_requests_total", "route", "GET /books/{id}")
	}
	fmt.Println("séries, étiquette = chemin :", byPath.Series(), "; étiquette = motif :", byPattern.Series())
	// Output:
	// catalogue : reçu X-Request-ID = client-abc
	// requête id=client-abc route="GET /books/{id}" status=200 durée=3ms
	// catalogue : reçu X-Request-ID = client-def
	// requête id=client-def route="GET /books/{id}" status=200 durée=40ms
	// requête id=client-ghi route="GET /books/{id}" status=500 durée=3ms
	// --- /metrics
	// http_request_duration{route="GET /books/{id}"} n=3 moyenne=15.333333ms [≤5ms:2 ≤25ms:0 ≤100ms:1 ≤500ms:0 ≤+Inf:0]
	// http_requests_total{route="GET /books/{id}",status="200"} 2
	// http_requests_total{route="GET /books/{id}",status="500"} 1
	// séries, étiquette = chemin : 1000 ; étiquette = motif : 1
}
```
`go test -race ./...` passe.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `Middleware` autour du `mux` | **Un** endroit instrumente toutes les routes : RED, journal, identifiant. |
| Identifiant repris ou créé, borné à 64 caractères | Corrélation avec l'appelant, sans laisser un client injecter 10 000 caractères dans les journaux. |
| `context.WithValue(…, ctxKey{}, id)` | L'identifiant suit la requête dans tout le code qui reçoit le contexte. |
| `statusWriter` | Capte le statut écrit par le handler, pour l'étiquette `status`. |
| Pas de `defer` autour de la mesure | Un handler qui panique ne serait ni compté ni journalisé : placer le middleware de récupération (N7 L3) à l'**intérieur** de celui-ci, ou mesurer dans un `defer` (voir « Bonnes pratiques »). |
| `r.Pattern` après `ServeHTTP` | Le motif de route, rempli par le `ServeMux` ; `aucune` pour un 404 ou un 405 du routeur. |
| `http_requests_total{route, status}` | Le **R** et le **E** de RED. |
| `http_request_duration` en histogramme | Le **D** : 2 requêtes ≤ 5 ms, 1 ≤ 100 ms ; la moyenne (15 ms) ne dit rien de cette répartition. |
| `obs.Transport` | Décorateur de `RoundTripper` : l'identifiant part dans l'en-tête des appels sortants (le catalogue reçoit `client-abc`). |
| `r.Clone` dans `RoundTrip` | Un `RoundTripper` ne doit pas modifier la requête qu'on lui confie. |
| `Series()` : 1 000 contre 1 | La cardinalité, mesurée. |
| Horloge injectée | Des durées déterministes : l'instrumentation se teste comme le reste. |

## Erreurs fréquentes

1. **Instrumenter au milieu du code métier** plutôt qu'aux frontières.
2. **Des moyennes de durée** au lieu d'histogrammes et de percentiles.
3. **Des étiquettes à forte cardinalité** (chemin brut, identifiants, messages d'erreur).
4. **Un identifiant de corrélation non propagé** aux appels sortants, ou absent des journaux.
5. **Faire confiance à l'identifiant entrant** sans le borner.
6. **Alerter sur les causes** (processeur) plutôt que sur les symptômes (erreurs, latence).
7. **Journaliser les secrets** ou les données personnelles.
8. **Ajouter l'observabilité après coup**, dans un code sans contexte propagé ni dépendances injectées.

L'erreur 7 : un secret dans un journal. Un type dédié protège contre l'oubli : quel que soit le verbe, il s'écrit masqué. On ne lit la valeur que par un appel explicite, facile à chercher dans le code.

#### Programme complet

```go
package main

import (
	"encoding/json"
	"errors"
	"fmt"
)

type Secret struct{ v string }

func NewSecret(s string) Secret { return Secret{s} }

// Reveal est le SEUL accès à la valeur.
func (s Secret) Reveal() string { return s.v }

// Format répond à tous les verbes de fmt : %v, %+v, %#v, %s, %q, %x…
func (s Secret) Format(f fmt.State, _ rune)   { fmt.Fprint(f, "[masqué]") }
func (s Secret) MarshalJSON() ([]byte, error) { return json.Marshal("[masqué]") }

type Config struct {
	Host     string
	Password string
}

type SafeConfig struct {
	Host     string
	Password Secret
}

func connect(c SafeConfig) error {
	if c.Password.Reveal() == "" {
		return errors.New("mot de passe vide")
	}
	// Ne pas envelopper une erreur qui contient l'URL de connexion complète.
	return fmt.Errorf("connexion à %s refusée", c.Host)
}

func main() {
	fmt.Printf("FAUTE : %+v\n", Config{"db", "S3cret"})

	c := SafeConfig{"db", NewSecret("S3cret")}
	fmt.Printf("%+v | %#v | %s | %x\n", c, c.Password, c.Password, c.Password)
	b, _ := json.Marshal(c)
	fmt.Println(string(b))
	fmt.Println(connect(c))
}
```

Sortie :

```
FAUTE : {Host:db Password:S3cret}
{Host:db Password:[masqué]} | [masqué] | [masqué] | [masqué]
{"Host":"db","Password":"[masqué]"}
connexion à db refusée
```

## Bonnes pratiques Go

- Middleware HTTP et décorateur de `RoundTripper` : instrumentation aux frontières, une fois.
- RED par route (motif `r.Pattern`) ; USE par ressource (pool, file, *outbox*).
- Histogrammes pour les durées ; percentiles pour les objectifs.
- Identifiant de corrélation dans le contexte, dans chaque ligne de journal, dans chaque appel sortant.
- Étiquettes à faible cardinalité ; le détail dans les journaux et les traces.
- Horloge injectée pour tester l'instrumentation ; outils standards au niveau 12.

Mesurer dans un `defer` : même un handler qui panique est compté et journalisé, avec la durée. La panique est ensuite **relancée** : ce middleware observe, il ne décide pas de la réponse.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"time"
)

type recorder struct {
	http.ResponseWriter
	status int
}

func (r *recorder) WriteHeader(c int) {
	if r.status == 0 { // seul le premier appel compte, comme dans net/http
		r.status = c
	}
	r.ResponseWriter.WriteHeader(c)
}

func (r *recorder) Write(b []byte) (int, error) {
	if r.status == 0 {
		r.status = http.StatusOK
	}
	return r.ResponseWriter.Write(b)
}
func (r *recorder) Unwrap() http.ResponseWriter { return r.ResponseWriter }

func observe(next http.Handler, now func() time.Time, record func(route, result string, d time.Duration)) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		rec, start := &recorder{ResponseWriter: w}, now()
		defer func() {
			p := recover()
			result := fmt.Sprint(rec.status)
			switch {
			case p != nil:
				result = "panique"
			case rec.status == 0:
				result = "200" // rien écrit : net/http enverra 200
			}
			record(r.Pattern, result, now().Sub(start))
			if p != nil {
				panic(p)
			}
		}()
		next.ServeHTTP(rec, r)
	})
}

func main() {
	clock := time.Date(2026, 3, 1, 0, 0, 0, 0, time.UTC)
	now := func() time.Time { clock = clock.Add(7 * time.Millisecond); return clock }
	mux := http.NewServeMux()
	mux.HandleFunc("GET /ok", func(w http.ResponseWriter, _ *http.Request) { io.WriteString(w, "ok") })
	mux.HandleFunc("GET /vide", func(http.ResponseWriter, *http.Request) {})
	mux.HandleFunc("GET /non", func(w http.ResponseWriter, _ *http.Request) { http.Error(w, "non", http.StatusTeapot) })
	mux.HandleFunc("GET /boum", func(http.ResponseWriter, *http.Request) { panic("index hors limites") })
	h := observe(mux, now, func(route, result string, d time.Duration) { fmt.Printf("%-10s %-8s %v\n", route, result, d) })

	for _, p := range []string{"/ok", "/vide", "/non", "/boum"} {
		func() {
			defer func() {
				if v := recover(); v != nil {
					fmt.Println("  relancée, vue par le serveur :", v)
				}
			}()
			h.ServeHTTP(httptest.NewRecorder(), httptest.NewRequest("GET", p, nil))
		}()
	}
}
```

Sortie :

```
GET /ok    200      7ms
GET /vide  200      7ms
GET /non   418      7ms
GET /boum  panique  7ms
  relancée, vue par le serveur : index hors limites
```

## Ce que je dois retenir

- Métriques (est-ce que ça va ?), journaux (que s'est-il passé ?), traces (où est passé le temps ?).
- On instrumente aux frontières, grâce aux interfaces et au contexte : c'est une décision d'architecture.
- RED pour les services, USE pour les ressources ; histogrammes, pas moyennes.
- Un identifiant de corrélation, propagé partout.
- Cardinalité faible ; alertes sur les symptômes, chiffrées par des objectifs de service.

---

➡️ [Exercices](exercices.md)
