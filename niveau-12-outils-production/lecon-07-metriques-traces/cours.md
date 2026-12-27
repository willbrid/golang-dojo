# Leçon 7 — Métriques et traces

> La leçon 10 du niveau 10 a décidé **quoi** observer : les signaux RED, des étiquettes à faible cardinalité,
> un identifiant propagé d'un service à l'autre. Elle le faisait avec un registre écrit à la main. Cette
> leçon passe aux outils standards de l'industrie : **Prometheus** pour les métriques et **OpenTelemetry**
> pour les traces. Elle relie les trois signaux, métriques, traces et journaux, par un même identifiant :
> une alerte sur une métrique mène à une trace, et la trace aux lignes de journal de chaque service
> traversé.

## Objectifs

- Exposer des métriques Prometheus : compteurs, jauges, histogrammes, étiquettes, registre.
- Choisir les bornes d'un histogramme, et savoir en tirer un percentile.
- Tracer une requête à travers deux services avec OpenTelemetry : fournisseur, spans, propagation,
  échantillonnage.
- Ajouter `trace_id` et `span_id` à chaque ligne de journal.
- Mesurer ce que coûte l'instrumentation.

## Explication

### Prometheus : le modèle

Un serveur Prometheus **interroge** (*scrape*) périodiquement, par exemple toutes les 15 s, l'URL
`/metrics` de chaque instance. Il reçoit un texte de la forme :

```
# TYPE http_requests_total counter
http_requests_total{route="GET /books/{id}",service="catalogue",status="200"} 2
```

Chaque combinaison de nom et d'étiquettes est une **série temporelle**. Prometheus les conserve et permet de
les interroger avec son langage, PromQL.

| Type | Ce qu'il représente | Opérations | Exemple |
|---|---|---|---|
| compteur (*counter*) | un total qui ne fait que croître (remis à zéro au redémarrage) | `Inc`, `Add` | requêtes, erreurs, octets envoyés |
| jauge (*gauge*) | une valeur qui monte et descend | `Set`, `Inc`, `Dec` | requêtes en cours, taille d'une file |
| histogramme | une distribution : un compteur par intervalle (*bucket*), plus la somme et le nombre | `Observe` | durées, tailles |

On n'expose jamais un **taux** : on expose un compteur, et Prometheus calcule le taux
(`rate(http_requests_total[5m])`) à partir des relevés de la fenêtre. C'est ce qui rend le comptage robuste.
Un relevé manqué ne perd rien, puisque le suivant porte le total. Après un redémarrage, le compteur repart de
zéro : `rate` reconnaît la baisse et en tient compte. Seul est perdu ce qui a été compté entre le dernier relevé
et l'arrêt.

Les conventions de nommage :

- **un suffixe d'unité** au pluriel, en unité de base : `_seconds`, `_bytes`, jamais `_ms` ;
- **`_total`** pour un compteur ;
- **des étiquettes en minuscules**.

Les étiquettes suivent la règle de **cardinalité** de N10 L10 : la route (le **motif**), le statut, le
service, et jamais un identifiant, un chemin brut ou une adresse e-mail.

Pourquoi on expose un total, et non un taux. Trois relevés d'un compteur, dont un manqué, puis un redémarrage. La fonction `increase` reproduit l'idée du calcul de Prometheus, sans l'extrapolation aux bords de la fenêtre que fait le vrai `rate`.

#### Programme complet

```go
package main

import "fmt"

type sample struct {
	t     int // seconde du relevé
	total float64
}

// increase additionne les hausses ; une baisse signifie que le compteur est reparti de zéro.
func increase(s []sample) (sum float64) {
	for i := 1; i < len(s); i++ {
		if d := s[i].total - s[i-1].total; d >= 0 {
			sum += d
		} else {
			sum += s[i].total
		}
	}
	return sum
}

func show(name string, s []sample) {
	seconds := s[len(s)-1].t - s[0].t
	fmt.Printf("%-16s +%.0f requêtes en %d s : %.1f req/s\n", name, increase(s), seconds, increase(s)/float64(seconds))
}

func main() {
	show("tous les relevés", []sample{{0, 1000}, {15, 1150}, {30, 1300}, {45, 1450}})
	show("un relevé manqué", []sample{{0, 1000}, {30, 1300}, {45, 1450}}) // même résultat
	show("redémarrage", []sample{{0, 1000}, {15, 1150}, {30, 120}, {45, 270}})

	// Ce que l'instance expose : le nom, le type, les étiquettes, la valeur.
	fmt.Println("# TYPE http_requests_total counter")
	fmt.Printf("http_requests_total{route=%q,status=%q} %d\n", "GET /books/{id}", "200", 1450)
	fmt.Println("# TYPE http_requests_in_flight gauge") // monte et descend : rate n'y a pas de sens
	fmt.Println("http_requests_in_flight 3")
}
```

Sortie :

```
tous les relevés +450 requêtes en 45 s : 10.0 req/s
un relevé manqué +450 requêtes en 45 s : 10.0 req/s
redémarrage      +420 requêtes en 45 s : 9.3 req/s
# TYPE http_requests_total counter
http_requests_total{route="GET /books/{id}",status="200"} 1450
# TYPE http_requests_in_flight gauge
http_requests_in_flight 3
```

### Les histogrammes et les percentiles

Un histogramme Prometheus compte les observations **inférieures ou égales** à chaque borne (`le`, *less or
equal*). PromQL en déduit un percentile **approché** :

```
histogram_quantile(0.99, sum by (le, route) (rate(http_request_duration_seconds_bucket[5m])))
```

La précision dépend des **bornes**. Si toutes les requêtes durent entre 100 et 250 ms et que les bornes
sont 0,1 et 0,25, le p99 calculé est une interpolation dans cet intervalle. On choisit donc les bornes
**autour de l'objectif** : si l'objectif est un p99 sous 250 ms, il faut plusieurs bornes entre 50 ms et
500 ms. Les bornes par défaut (de 5 ms à 10 s) conviennent à un service web ordinaire.

Les histogrammes s'**agrègent** : on additionne les compteurs de toutes les instances, puis on calcule le
percentile global. Les percentiles ne se moyennent pas, eux (N11 L7). C'est la raison de préférer
l'histogramme au type *summary*, qui calcule ses percentiles dans chaque instance.

Chaque borne est une série de plus. Avec les 9 bornes de l'exemple, une route donne 12 séries : les 9 bornes,
`+Inf`, la somme et le nombre. Pour 20 routes, cela fait 240 séries, multipliées par le nombre d'instances. Il
faut rester sobre.

Deux instances, dont une lente et peu sollicitée. Les compteurs s'additionnent, et le total situe le p99 dans le bon intervalle ; la moyenne des deux p99 ne correspond à rien. L'interpolation à l'intérieur de l'intervalle est l'objet de l'exercice E2.

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
	"slices"
)

var bounds = []float64{.05, .1, .25, .5, 1} // secondes ; +Inf est implicite

type histogram [6]int // compteurs CUMULÉS : h[i] = observations <= bounds[i], h[5] = toutes

func (h *histogram) observe(v float64) {
	for i, b := range bounds {
		if v <= b {
			h[i]++
		}
	}
	h[len(bounds)]++
}

// bucket donne l'intervalle qui contient le centile q.
func (h histogram) bucket(q float64) string {
	rank := int(math.Ceil(q * float64(h[len(bounds)])))
	i := slices.IndexFunc(h[:], func(n int) bool { return n >= rank })
	lo, hi := 0.0, math.Inf(1)
	if i > 0 {
		lo = bounds[i-1]
	}
	if i < len(bounds) {
		hi = bounds[i]
	}
	return fmt.Sprintf("]%v, %v]", lo, hi)
}

func exact(v []float64, q float64) float64 {
	s := slices.Sorted(slices.Values(v))
	return s[int(math.Ceil(q*float64(len(s))))-1]
}

func main() {
	var a, b []float64 // a : 9 900 requêtes de 20 à 80 ms ; b : 100 requêtes de 600 à 900 ms
	for i := range 9900 {
		a = append(a, .020+.060*float64(i)/9900)
	}
	for i := range 100 {
		b = append(b, .600+.300*float64(i)/100)
	}
	var ha, hb, sum histogram
	for _, v := range a {
		ha.observe(v)
	}
	for _, v := range b {
		hb.observe(v)
	}
	for i := range sum {
		sum[i] = ha[i] + hb[i] // c'est ce que fait sum by (le)
	}
	fmt.Println("a", ha, "\nb", hb, "\n∑", sum)
	pa, pb := exact(a, .99), exact(b, .99)
	fmt.Printf("p99 de a %.3f s, de b %.3f s ; leur moyenne : %.3f s\n", pa, pb, (pa+pb)/2)
	fmt.Printf("p99 exact de l'ensemble : %.3f s ; d'après l'histogramme : %s\n", exact(slices.Concat(a, b), .99), sum.bucket(.99))
}
```

Sortie :

```
a [4951 9900 9900 9900 9900 9900] 
b [0 0 0 0 100 100] 
∑ [4951 9900 9900 9900 10000 10000]
p99 de a 0.079 s, de b 0.894 s ; leur moyenne : 0.487 s
p99 exact de l'ensemble : 0.080 s ; d'après l'histogramme : ]0.05, 0.1]
```

### Prometheus en Go

La bibliothèque officielle est `github.com/prometheus/client_golang` (v1.25.0 ici).

- **Un registre à soi** (`prometheus.NewRegistry()`), plutôt que le registre global : il est testable, et
  aucune bibliothèque n'y enregistre de métriques à notre insu.
- **Les métriques avec étiquettes** se déclarent en `CounterVec` et `HistogramVec`. `WithLabelValues(route,
  status)` renvoie la série.
- **`collectors.NewGoCollector()`** expose le *runtime* : goroutines, tas, cycles du GC, à partir de
  `runtime/metrics` (N11 L3). **`collectors.NewProcessCollector`** expose processeur, mémoire et descripteurs
  du processus.
- **`promhttp.HandlerFor(reg, …)`** sert `/metrics`, sur l'adresse d'**administration** (N10 L10), comme
  `pprof` (N11 L4).
- **`prometheus/testutil`** permet de lire une valeur dans un test (`ToFloat64`) et de compter les séries
  (`CollectAndCount`).

Les trois types, un registre à soi, l'exposition sur `/metrics` et la lecture d'une valeur avec `testutil`. À la fin, ce qui arrive quand un nom est enregistré deux fois : `Register` renvoie une erreur, `MustRegister` panique.

#### Programme complet

```go
package main

import (
	"fmt"
	"net/http/httptest"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promhttp"
	"github.com/prometheus/client_golang/prometheus/testutil"
)

func main() {
	reg := prometheus.NewRegistry() // vide : pas même les métriques du runtime
	loans := prometheus.NewCounterVec(prometheus.CounterOpts{
		Name: "library_loans_total", Help: "Prêts demandés, par résultat."}, []string{"result"})
	queue := prometheus.NewGauge(prometheus.GaugeOpts{
		Name: "library_queue_length", Help: "Demandes en attente."})
	size := prometheus.NewHistogram(prometheus.HistogramOpts{
		Name: "library_export_bytes", Help: "Taille des exports.",
		Buckets: prometheus.ExponentialBuckets(1024, 4, 3)}) // 1 Kio, 4 Kio, 16 Kio
	reg.MustRegister(loans, queue, size)

	loans.WithLabelValues("ok").Add(3)
	loans.WithLabelValues("refused").Inc()
	queue.Set(5)
	queue.Dec()
	for _, n := range []float64{800, 1024, 3000, 99_000} {
		size.Observe(n) // 1024 compte dans le="1024" : la borne est comprise
	}

	rec := httptest.NewRecorder()
	promhttp.HandlerFor(reg, promhttp.HandlerOpts{}).ServeHTTP(rec, httptest.NewRequest("GET", "/metrics", nil))
	fmt.Print(rec.Body.String())

	fmt.Println("prêts ok :", testutil.ToFloat64(loans.WithLabelValues("ok")), "; séries :", testutil.CollectAndCount(loans))
	err := reg.Register(prometheus.NewGauge(prometheus.GaugeOpts{Name: "library_queue_length", Help: "Demandes en attente."}))
	fmt.Println("doublon  :", err)
}
```

Sortie :

```
# HELP library_export_bytes Taille des exports.
# TYPE library_export_bytes histogram
library_export_bytes_bucket{le="1024"} 2
library_export_bytes_bucket{le="4096"} 3
library_export_bytes_bucket{le="16384"} 3
library_export_bytes_bucket{le="+Inf"} 4
library_export_bytes_sum 103824
library_export_bytes_count 4
# HELP library_loans_total Prêts demandés, par résultat.
# TYPE library_loans_total counter
library_loans_total{result="ok"} 3
library_loans_total{result="refused"} 1
# HELP library_queue_length Demandes en attente.
# TYPE library_queue_length gauge
library_queue_length 4
prêts ok : 3 ; séries : 2
doublon  : duplicate metrics collector registration attempted
```

### Les traces : le modèle

Une **trace** est l'histoire d'une requête à travers le système. Elle est faite de **spans**, chacun
représentant une opération : la requête reçue par le catalogue, l'appel au service de stock, la requête
reçue par le stock, une étape interne.

Un span a :
- un nom, un début et une fin ;
- des attributs (`book.id=42`) ;
- un statut ;
- l'identifiant de la trace et celui de son span **parent**.

On reconstruit ainsi l'arbre des appels, et l'on voit où le temps a été passé.

Le **contexte de trace** (identifiant de trace, identifiant du span courant, décision d'échantillonnage)
voyage :
- dans un processus, par le `context.Context` (N6 L8) ;
- d'un service à l'autre, par l'en-tête W3C `traceparent`, déjà écrit à la main en N10 L10.

Une trace construite avec le SDK et gardée en mémoire (`tracetest`), puis affichée en arbre : même trace, parents, attributs, statut. Les spans sont exportés dans l'ordre où ils **finissent**, donc les enfants d'abord.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"strings"

	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/codes"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	"go.opentelemetry.io/otel/sdk/trace/tracetest"
	"go.opentelemetry.io/otel/trace"
)

func handle(ctx context.Context, tr trace.Tracer) {
	ctx, span := tr.Start(ctx, "GET /books/{id}")
	defer span.End()
	load(ctx, tr) // le contexte porte le span courant : load crée un enfant
	stock(ctx, tr)
}

func load(ctx context.Context, tr trace.Tracer) {
	_, span := tr.Start(ctx, "charger le livre", trace.WithAttributes(attribute.Int("book.id", 42)))
	defer span.End()
}

func stock(ctx context.Context, tr trace.Tracer) {
	_, span := tr.Start(ctx, "lire le stock")
	defer span.End()
	err := errors.New("délai dépassé")
	span.RecordError(err)                    // un événement dans le span
	span.SetStatus(codes.Error, err.Error()) // RecordError seul ne change pas le statut
}

func main() {
	exp := tracetest.NewInMemoryExporter()
	tp := sdktrace.NewTracerProvider(sdktrace.WithSyncer(exp)) // synchrone : réservé aux tests
	handle(context.Background(), tp.Tracer("demo"))

	spans := exp.GetSpans()
	children := map[trace.SpanID][]tracetest.SpanStub{}
	for _, s := range spans {
		fmt.Println("terminé :", s.Name)
		children[s.Parent.SpanID()] = append(children[s.Parent.SpanID()], s)
	}
	var show func(parent trace.SpanID, depth int)
	show = func(parent trace.SpanID, depth int) {
		for _, s := range children[parent] {
			fmt.Printf("%s%s", strings.Repeat("  ", depth), s.Name)
			for _, a := range s.Attributes {
				fmt.Printf(" %s=%s", a.Key, a.Value.Emit())
			}
			fmt.Printf(" [%v]\n", s.Status.Code)
			show(s.SpanContext.SpanID(), depth+1)
		}
	}
	show(trace.SpanID{}, 0) // la racine n'a pas de parent : identifiant nul
	fmt.Println("une seule trace :", spans[0].SpanContext.TraceID() == spans[2].SpanContext.TraceID())
}
```

Sortie :

```
terminé : charger le livre
terminé : lire le stock
terminé : GET /books/{id}
GET /books/{id} [Unset]
  charger le livre book.id=42 [Unset]
  lire le stock [Error]
une seule trace : true
```

### OpenTelemetry en Go

OpenTelemetry est le standard ouvert de l'instrumentation : une API, un SDK et un protocole d'export (OTLP),
reçus par tous les outils du marché (Jaeger, Tempo, les services des fournisseurs de nuage). Les modules :

| Module | Rôle |
|---|---|
| `go.opentelemetry.io/otel` (v1.47.0) | l'API : `Tracer`, `Span`, propagateurs |
| `go.opentelemetry.io/otel/sdk` | l'implémentation : `TracerProvider`, échantillonneurs, export par lots |
| `…/exporters/stdout/stdouttrace` | un exportateur qui écrit les spans en JSON (démonstration, tests) ; en production : `…/exporters/otlp/otlptrace/otlptracegrpc` vers un collecteur |
| `go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp` (v0.72.0) | l'instrumentation HTTP prête à l'emploi : un span par requête entrante (`NewHandler`) et sortante (`NewTransport`), avec propagation de `traceparent` |

Le **fournisseur** (`TracerProvider`) se configure une fois dans `main` :
- l'exportateur, par lots (`WithBatcher`) : les spans sont envoyés en arrière-plan, pas pendant la requête ;
- la **ressource** : le nom du service ;
- l'**échantillonneur**.

On l'arrête avec `Shutdown` à la fin du programme, pour vider les spans en attente.

**L'échantillonnage.** Tracer 100 % des requêtes coûte cher : temps de processeur, réseau, stockage. On garde
une fraction des **nouvelles** traces, avec `TraceIDRatioBased(0.05)`, soit 5 %. Une requête qui arrive avec
une trace déjà commencée suit la décision de l'amont, avec `ParentBased(…)`. Sans cela, une trace serait
gardée dans un service et pas dans l'autre, et elle serait incomplète.

Un premier essai de l'exemple nommait les spans d'après le **chemin** (`GET /books/42`) : un nom par livre,
la même faute de cardinalité que pour les métriques. `otelhttp` fait mieux par défaut. Il nomme le span
d'après le **motif** de route (`GET /books/{id}`), qu'il lit dans `r.Pattern` après le passage dans le
`ServeMux`.

Le fournisseur sous ses trois réglages : l'export par lots (rien n'est encore sorti avant `Shutdown`), la ressource, et l'échantillonneur. Puis `ParentBased` : la décision prise en amont l'emporte sur le ratio local.

#### Programme complet

```go
package main

import (
	"context"
	"fmt"
	"net/http"

	"go.opentelemetry.io/otel/propagation"
	"go.opentelemetry.io/otel/sdk/resource"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	semconv "go.opentelemetry.io/otel/semconv/v1.43.0"
	"go.opentelemetry.io/otel/trace"
)

// counter est un exportateur minimal : il compte.
type counter struct{ n int }

func (c *counter) ExportSpans(_ context.Context, s []sdktrace.ReadOnlySpan) error {
	c.n += len(s)
	return nil
}
func (c *counter) Shutdown(context.Context) error { return nil }

func provider(e sdktrace.SpanExporter, ratio float64) *sdktrace.TracerProvider {
	return sdktrace.NewTracerProvider(
		sdktrace.WithBatcher(e), // un lot part toutes les 5 s, ou dès 512 spans, par défaut
		sdktrace.WithResource(resource.NewSchemaless(semconv.ServiceName("catalogue"))),
		sdktrace.WithSampler(sdktrace.ParentBased(sdktrace.TraceIDRatioBased(ratio))))
}

func main() {
	ctx := context.Background()
	for _, ratio := range []float64{1, 0} {
		exp := &counter{}
		tp := provider(exp, ratio)
		for range 3 {
			_, span := tp.Tracer("demo").Start(ctx, "op")
			span.End()
		}
		before := exp.n
		tp.Shutdown(ctx) // vide le lot
		fmt.Printf("ratio %v : %d span exporté avant Shutdown, %d après\n", ratio, before, exp.n)
	}

	// Une requête qui arrive avec une trace déjà commencée. Dernier champ : 01 = gardée, 00 = écartée.
	tp0, tp1 := provider(&counter{}, 0), provider(&counter{}, 1)
	defer tp0.Shutdown(ctx)
	defer tp1.Shutdown(ctx)
	show := func(flags string, tp *sdktrace.TracerProvider, ratio int) {
		h := http.Header{"Traceparent": {"00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-" + flags}}
		in := propagation.TraceContext{}.Extract(ctx, propagation.HeaderCarrier(h))
		_, span := tp.Tracer("demo").Start(in, "op")
		defer span.End()
		sc := span.SpanContext()
		fmt.Printf("amont %s, ratio local %d : gardée=%v, même trace=%v\n", flags, ratio,
			sc.IsSampled(), sc.TraceID() == trace.SpanContextFromContext(in).TraceID())
	}
	show("01", tp0, 0)
	show("00", tp1, 1)
}
```

Sortie :

```
ratio 1 : 0 span exporté avant Shutdown, 3 après
ratio 0 : 0 span exporté avant Shutdown, 0 après
amont 01, ratio local 0 : gardée=true, même trace=true
amont 00, ratio local 1 : gardée=false, même trace=true
```

### Corréler les trois signaux

Le gestionnaire de journaux de la leçon 6 sait ajouter des attributs tirés du contexte. `TraceHandler` y
ajoute `trace_id` et `span_id`, lus par `trace.SpanContextFromContext(ctx)`. Le chemin d'un diagnostic
devient :

1. une **métrique** déclenche l'alerte : le p99 de `GET /books/{id}` dépasse 250 ms ;
2. on ouvre une **trace** lente de cette route, dans l'outil de traces : le temps est passé dans l'appel au
   stock ;
3. on filtre les **journaux** sur son `trace_id` : on y lit l'erreur du stock, dans le service de stock.

L'identifiant de requête de N10 L10 devient inutile : le `trace_id` joue ce rôle, et il est propagé par
OpenTelemetry.

Une requête en erreur suivie d'un signal à l'autre : le compteur dit qu'il y a eu une erreur, la trace dit où, et le journal filtré sur `trace_id` dit pourquoi.

#### Programme complet

```go
package main

import (
	"bytes"
	"context"
	"fmt"
	"log/slog"
	"strings"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/testutil"
	"go.opentelemetry.io/otel/codes"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	"go.opentelemetry.io/otel/sdk/trace/tracetest"
	"go.opentelemetry.io/otel/trace"
)

type traceHandler struct{ slog.Handler } // version courte : sans WithAttrs, voir l'exemple

func (h traceHandler) Handle(ctx context.Context, r slog.Record) error {
	if sc := trace.SpanContextFromContext(ctx); sc.IsValid() {
		r.AddAttrs(slog.String("trace_id", sc.TraceID().String()))
	}
	return h.Handler.Handle(ctx, r)
}

func main() {
	var journal bytes.Buffer
	log := slog.New(traceHandler{slog.NewTextHandler(&journal, &slog.HandlerOptions{
		ReplaceAttr: func(g []string, a slog.Attr) slog.Attr {
			if a.Key == slog.TimeKey {
				return slog.Attr{}
			}
			return a
		}})})
	errs := prometheus.NewCounter(prometheus.CounterOpts{Name: "errors_total", Help: "Erreurs."})
	exp := tracetest.NewInMemoryExporter()
	tr := sdktrace.NewTracerProvider(sdktrace.WithSyncer(exp)).Tracer("demo")

	for book := range 5 { // cinq requêtes ; la quatrième échoue
		ctx, span := tr.Start(context.Background(), "GET /books/{id}")
		log.InfoContext(ctx, "requête", "book_id", book)
		if book == 3 {
			log.ErrorContext(ctx, "stock illisible", "err", "disque plein")
			span.SetStatus(codes.Error, "stock")
			errs.Inc()
		}
		span.End()
	}

	fmt.Println("1. métrique :", testutil.ToFloat64(errs), "erreur") // un nombre, sans détail
	for _, s := range exp.GetSpans() {
		if s.Status.Code != codes.Error {
			continue
		}
		id := s.SpanContext.TraceID().String()
		fmt.Println("2. trace    :", s.Name, "en erreur (", s.Status.Description, ")")
		for l := range strings.Lines(journal.String()) {
			if strings.Contains(l, id) {
				fmt.Print("3. journal  : ", strings.Replace(l, id, "…", 1))
			}
		}
	}
}
```

Sortie :

```
1. métrique : 1 erreur
2. trace    : GET /books/{id} en erreur ( stock )
3. journal  : level=INFO msg=requête book_id=3 trace_id=…
3. journal  : level=ERROR msg="stock illisible" err="disque plein" trace_id=…
```

### Le coût

Mesuré dans l'exemple (un handler qui ne fait rien, pour isoler le coût de l'instrumentation) :

| Instrumentation | Temps par requête | Allocations |
|---|---|---|
| aucune | 1,15 µs | 11 |
| métriques (compteur + histogramme + jauge) | 1,56 µs (+0,4) | 13 |
| `otelhttp`, 100 % des traces | 9,47 µs (+8,3) | 75 |
| `otelhttp`, 0 % des traces | 5,00 µs (+3,9) | 42 |
| métriques + traces à 100 % | 10,9 µs | 80 |

- **Les métriques sont presque gratuites** : on les met partout.
- **Une trace coûte environ 8 µs par requête** dans le service, sans compter l'export, qui se fait en
  arrière-plan dans un autre fil et n'est donc pas mesuré ici. C'est négligeable pour un service qui fait
  des requêtes en base de quelques millisecondes, et réel pour un service qui répond en 50 µs.
- **Même à 0 %, `otelhttp` coûte 3,9 µs** : il lit l'en-tête, crée un span non enregistré, enveloppe le
  `ResponseWriter`. L'échantillonnage réduit le coût de l'export, pas tout celui de l'instrumentation.

Les allocations se comptent de façon reproductible, contrairement aux durées. Trois opérations de métriques n'allouent rien si l'on garde la série ; un span enregistré alloue, et un span écarté alloue encore, deux fois moins ici.

#### Programme complet

```go
package main

import (
	"context"
	"fmt"
	"testing"

	"github.com/prometheus/client_golang/prometheus"
	"go.opentelemetry.io/otel/attribute"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
)

func main() {
	c := prometheus.NewCounterVec(prometheus.CounterOpts{Name: "c_total", Help: "c"}, []string{"route"})
	h := prometheus.NewHistogram(prometheus.HistogramOpts{Name: "h", Help: "h", Buckets: prometheus.DefBuckets})
	serie := c.WithLabelValues("GET /books/{id}") // gardée : évite de rechercher la série à chaque fois
	fmt.Println("Inc, série gardée     :", testing.AllocsPerRun(1000, func() { serie.Inc() }))
	fmt.Println("WithLabelValues + Inc :", testing.AllocsPerRun(1000, func() { c.WithLabelValues("GET /books/{id}").Inc() }))
	fmt.Println("Observe               :", testing.AllocsPerRun(1000, func() { h.Observe(.012) }))

	ctx := context.Background()
	for _, ratio := range []float64{0, 1} {
		// Aucun exportateur : on ne mesure que la création du span.
		tr := sdktrace.NewTracerProvider(sdktrace.WithSampler(sdktrace.TraceIDRatioBased(ratio))).Tracer("demo")
		n := testing.AllocsPerRun(1000, func() {
			_, span := tr.Start(ctx, "op")
			if span.IsRecording() { // ne préparer les attributs que s'ils servent
				span.SetAttributes(attribute.String("book.id", "42"))
			}
			span.End()
		})
		fmt.Printf("span, ratio %v         : %v\n", ratio, n)
	}
}
```

Sortie :

```
Inc, série gardée     : 0
WithLabelValues + Inc : 0
Observe               : 0
span, ratio 0         : 2
span, ratio 1         : 4
```

## Exemple

Deux services, `catalogue` et `stock`, chacun avec ses métriques, son fournisseur de traces et son logger.
Une requête `GET /books/42` sur le catalogue appelle `GET /stock/42` sur le stock. Les deux services
tournent dans le même processus (`httptest`), pour que tout tienne dans un programme.

```go.mod
// Fichier : go.mod
module example.com/svc

go 1.27

require (
	github.com/prometheus/client_golang v1.25.0
	go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp v0.72.0
	go.opentelemetry.io/otel v1.47.0
	go.opentelemetry.io/otel/exporters/stdout/stdouttrace v1.47.0
	go.opentelemetry.io/otel/sdk v1.47.0
	go.opentelemetry.io/otel/trace v1.47.0
)
```

(Les dépendances indirectes, ajoutées par `go mod tidy`, ne sont pas recopiées.)

```go
// Fichier : internal/obs/metrics.go
// Package obs : métriques Prometheus, traces OpenTelemetry, et leur corrélation avec les journaux.
package obs

import (
	"net/http"
	"strconv"
	"time"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/collectors"
	"github.com/prometheus/client_golang/prometheus/promhttp"
)

// Metrics regroupe les métriques RED du service (N10 L10), dans un registre à lui.
type Metrics struct {
	reg      *prometheus.Registry
	requests *prometheus.CounterVec
	duration *prometheus.HistogramVec
	inFlight prometheus.Gauge
}

func NewMetrics(service string) *Metrics {
	reg := prometheus.NewRegistry() // pas le registre global : testable, et rien d'imprévu dedans
	m := &Metrics{
		reg: reg,
		requests: prometheus.NewCounterVec(prometheus.CounterOpts{
			Name:        "http_requests_total",
			Help:        "Requêtes HTTP terminées, par route et statut.",
			ConstLabels: prometheus.Labels{"service": service},
		}, []string{"route", "status"}),
		duration: prometheus.NewHistogramVec(prometheus.HistogramOpts{
			Name:        "http_request_duration_seconds",
			Help:        "Durée des requêtes HTTP.",
			ConstLabels: prometheus.Labels{"service": service},
			// Des bornes choisies autour de l'objectif (p99 < 250 ms) : la précision est là où elle sert.
			Buckets: []float64{.005, .01, .025, .05, .1, .25, .5, 1, 2.5},
		}, []string{"route"}),
		inFlight: prometheus.NewGauge(prometheus.GaugeOpts{
			Name:        "http_requests_in_flight",
			Help:        "Requêtes en cours.",
			ConstLabels: prometheus.Labels{"service": service},
		}),
	}
	reg.MustRegister(m.requests, m.duration, m.inFlight,
		collectors.NewGoCollector(),                                       // GC, goroutines, mémoire : runtime/metrics
		collectors.NewProcessCollector(collectors.ProcessCollectorOpts{}), // processeur, mémoire, descripteurs
	)
	return m
}

// Handler expose /metrics. À monter sur l'adresse d'ADMINISTRATION, jamais sur l'adresse publique.
func (m *Metrics) Handler() http.Handler {
	return promhttp.HandlerFor(m.reg, promhttp.HandlerOpts{})
}

type statusWriter struct {
	http.ResponseWriter
	status int
}

func (s *statusWriter) WriteHeader(code int) { s.status = code; s.ResponseWriter.WriteHeader(code) }

// Unwrap laisse http.ResponseController atteindre le vrai ResponseWriter (Flush, délais ; N7 L3).
func (s *statusWriter) Unwrap() http.ResponseWriter { return s.ResponseWriter }

// Middleware mesure chaque requête. L'étiquette route est le MOTIF (r.Pattern), jamais le chemin.
func (m *Metrics) Middleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		m.inFlight.Inc()
		defer m.inFlight.Dec()
		sw := &statusWriter{ResponseWriter: w, status: http.StatusOK}
		start := time.Now()
		next.ServeHTTP(sw, r)
		route := r.Pattern
		if route == "" {
			route = "aucune"
		}
		m.requests.WithLabelValues(route, strconv.Itoa(sw.status)).Inc()
		m.duration.WithLabelValues(route).Observe(time.Since(start).Seconds())
	})
}
```

```go
// Fichier : internal/obs/tracing.go
package obs

import (
	"context"
	"io"
	"log/slog"

	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/exporters/stdout/stdouttrace"
	"go.opentelemetry.io/otel/propagation"
	"go.opentelemetry.io/otel/sdk/resource"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	semconv "go.opentelemetry.io/otel/semconv/v1.43.0"
	"go.opentelemetry.io/otel/trace"
)

// NewTracerProvider crée le fournisseur de traces d'un service. Ici, les spans sont écrits en JSON
// sur w (exportateur stdout) ; en production, on utilise l'exportateur OTLP vers un collecteur.
func NewTracerProvider(service string, w io.Writer, ratio float64) (*sdktrace.TracerProvider, error) {
	exp, err := stdouttrace.New(stdouttrace.WithWriter(w))
	if err != nil {
		return nil, err
	}
	return sdktrace.NewTracerProvider(
		sdktrace.WithBatcher(exp),
		sdktrace.WithResource(resource.NewSchemaless(semconv.ServiceName(service))),
		// On garde une fraction des traces NOUVELLES ; une trace commencée en amont suit la décision de l'amont.
		sdktrace.WithSampler(sdktrace.ParentBased(sdktrace.TraceIDRatioBased(ratio))),
	), nil
}

// Propagation W3C (en-tête traceparent, N10 L10), réglée une fois pour tout le processus.
func init() {
	otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator(
		propagation.TraceContext{}, propagation.Baggage{}))
}

// TraceHandler ajoute trace_id et span_id à chaque ligne de journal écrite avec un contexte tracé.
type TraceHandler struct{ slog.Handler }

func (h TraceHandler) Handle(ctx context.Context, r slog.Record) error {
	if sc := trace.SpanContextFromContext(ctx); sc.IsValid() {
		r.AddAttrs(slog.String("trace_id", sc.TraceID().String()), slog.String("span_id", sc.SpanID().String()))
	}
	return h.Handler.Handle(ctx, r)
}

func (h TraceHandler) WithAttrs(a []slog.Attr) slog.Handler {
	return TraceHandler{h.Handler.WithAttrs(a)}
}
func (h TraceHandler) WithGroup(n string) slog.Handler { return TraceHandler{h.Handler.WithGroup(n)} }
```

```go
// Fichier : internal/obs/obs_test.go
package obs

import (
	"bytes"
	"context"
	"io"
	"log/slog"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"

	"github.com/prometheus/client_golang/prometheus/testutil"
	"go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp"
)

func mux() *http.ServeMux {
	m := http.NewServeMux()
	m.HandleFunc("GET /books/{id}", func(w http.ResponseWriter, r *http.Request) { w.Write([]byte("ok")) })
	return m
}

func TestMetricsMiddleware(t *testing.T) {
	m := NewMetrics("test")
	h := m.Middleware(mux())
	for _, p := range []string{"/books/1", "/books/2", "/books/3", "/nope"} {
		h.ServeHTTP(httptest.NewRecorder(), httptest.NewRequest("GET", p, nil))
	}
	if got := testutil.ToFloat64(m.requests.WithLabelValues("GET /books/{id}", "200")); got != 3 {
		t.Errorf("route connue : %v", got)
	}
	if got := testutil.ToFloat64(m.requests.WithLabelValues("aucune", "404")); got != 1 {
		t.Errorf("404 : %v", got)
	}
	// Trois livres différents, UNE seule série : la cardinalité ne dépend pas des identifiants.
	if n := testutil.CollectAndCount(m.requests); n != 2 {
		t.Errorf("%d séries, attendu 2", n)
	}
}

func TestTraceIDInLogs(t *testing.T) {
	tp, err := NewTracerProvider("test", io.Discard, 1)
	if err != nil {
		t.Fatal(err)
	}
	defer tp.Shutdown(context.Background())
	var buf bytes.Buffer
	log := slog.New(TraceHandler{Handler: slog.NewTextHandler(&buf, nil)})
	ctx, span := tp.Tracer("t").Start(context.Background(), "op")
	log.InfoContext(ctx, "dans le span")
	span.End()
	log.Info("hors span")
	lines := strings.Split(strings.TrimSpace(buf.String()), "\n")
	if !strings.Contains(lines[0], "trace_id="+span.SpanContext().TraceID().String()) {
		t.Errorf("trace_id absent : %s", lines[0])
	}
	if strings.Contains(lines[1], "trace_id") {
		t.Errorf("trace_id inattendu : %s", lines[1])
	}
}

// Le coût de l'instrumentation, par requête.
func BenchmarkInstrumentation(b *testing.B) {
	req := httptest.NewRequest("GET", "/books/42", nil)
	m := NewMetrics("bench")
	tp1, _ := NewTracerProvider("bench", io.Discard, 1)
	tp0, _ := NewTracerProvider("bench", io.Discard, 0)
	defer tp1.Shutdown(context.Background())
	defer tp0.Shutdown(context.Background())
	for _, tc := range []struct {
		name string
		h    http.Handler
	}{
		{"nu", mux()},
		{"métriques", m.Middleware(mux())},
		{"traces-100%", otelhttp.NewHandler(mux(), "s", otelhttp.WithTracerProvider(tp1))},
		{"traces-0%", otelhttp.NewHandler(mux(), "s", otelhttp.WithTracerProvider(tp0))},
		{"métriques+traces-100%", otelhttp.NewHandler(m.Middleware(mux()), "s", otelhttp.WithTracerProvider(tp1))},
	} {
		b.Run(tc.name, func(b *testing.B) {
			for b.Loop() {
				tc.h.ServeHTTP(httptest.NewRecorder(), req)
			}
		})
	}
}
```

```go
// Fichier : cmd/demo/main.go
// Commande demo : deux services instrumentés ; une requête traverse les deux.
package main

import (
	"bufio"
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"log"
	"log/slog"
	"net/http"
	"net/http/httptest"
	"strings"

	"go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp"
	"go.opentelemetry.io/otel/attribute"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	"go.opentelemetry.io/otel/trace"

	"example.com/svc/internal/obs"
)

type service struct {
	name    string
	spans   bytes.Buffer // ce que l'exportateur écrit
	metrics *obs.Metrics
	tp      *sdktrace.TracerProvider
	tracer  trace.Tracer
	log     *slog.Logger
	srv     *httptest.Server
}

func newService(name string, logs io.Writer, routes func(s *service, mux *http.ServeMux)) *service {
	s := &service{name: name, metrics: obs.NewMetrics(name)}
	tp, err := obs.NewTracerProvider(name, &s.spans, 1.0) // 100 % des traces, pour la démonstration
	if err != nil {
		log.Fatal(err)
	}
	s.tp, s.tracer = tp, tp.Tracer("example.com/svc")
	s.log = slog.New(obs.TraceHandler{Handler: slog.NewTextHandler(logs, &slog.HandlerOptions{
		ReplaceAttr: func(g []string, a slog.Attr) slog.Attr {
			if a.Key == slog.TimeKey {
				return slog.Attr{}
			}
			return a
		}})}).With("service", name)
	mux := http.NewServeMux()
	routes(s, mux)
	// otelhttp : un span par requête entrante, contexte de trace repris de l'en-tête traceparent.
	h := otelhttp.NewHandler(s.metrics.Middleware(mux), "http.server",
		otelhttp.WithTracerProvider(tp))
	s.srv = httptest.NewServer(h)
	return s
}

func main() {
	var logs bytes.Buffer
	stock := newService("stock", &logs, func(s *service, mux *http.ServeMux) {
		mux.HandleFunc("GET /stock/{id}", func(w http.ResponseWriter, r *http.Request) {
			s.log.InfoContext(r.Context(), "stock lu", "book_id", r.PathValue("id"))
			fmt.Fprintln(w, 3)
		})
	})
	catalog := newService("catalogue", &logs, func(s *service, mux *http.ServeMux) {
		// Le client sortant crée un span client et propage le contexte de trace (en-tête traceparent).
		client := &http.Client{Transport: otelhttp.NewTransport(http.DefaultTransport, otelhttp.WithTracerProvider(s.tp))}
		mux.HandleFunc("GET /books/{id}", func(w http.ResponseWriter, r *http.Request) {
			ctx, span := s.tracer.Start(r.Context(), "charger le livre") // un span à nous, dans la requête
			span.SetAttributes(attribute.String("book.id", r.PathValue("id")))
			s.log.InfoContext(ctx, "livre chargé", "book_id", r.PathValue("id"))
			span.End()
			req, _ := http.NewRequestWithContext(r.Context(), "GET", stock.srv.URL+"/stock/"+r.PathValue("id"), nil)
			resp, err := client.Do(req)
			if err != nil {
				http.Error(w, "stock indisponible", http.StatusBadGateway)
				return
			}
			resp.Body.Close()
			fmt.Fprintln(w, "ok")
		})
	})
	for _, id := range []string{"42", "7"} {
		resp, err := http.Get(catalog.srv.URL + "/books/" + id)
		if err != nil {
			log.Fatal(err)
		}
		resp.Body.Close()
	}
	catalog.srv.Close()
	stock.srv.Close()
	for _, s := range []*service{catalog, stock} {
		s.tp.Shutdown(context.Background()) // vide le lot de spans en attente vers l'exportateur
	}

	fmt.Println("== journaux")
	fmt.Print(logs.String())
	fmt.Println("== spans")
	for _, s := range []*service{catalog, stock} {
		printSpans(s.name, &s.spans)
	}
	fmt.Println("== /metrics du catalogue (extrait)")
	rec := httptest.NewRecorder()
	catalog.metrics.Handler().ServeHTTP(rec, httptest.NewRequest("GET", "/metrics", nil))
	sc := bufio.NewScanner(rec.Body)
	for sc.Scan() {
		l := sc.Text()
		if strings.HasPrefix(l, "http_requests_total") || strings.HasPrefix(l, "# TYPE http_") ||
			strings.Contains(l, `le="0.01"`) || strings.Contains(l, `le="+Inf"`) ||
			strings.HasPrefix(l, "http_request_duration_seconds_count") || strings.HasPrefix(l, "go_goroutines") {
			fmt.Println(l)
		}
	}
}

func printSpans(service string, r io.Reader) {
	dec := json.NewDecoder(r)
	for {
		var s struct {
			Name        string
			SpanContext struct{ TraceID, SpanID string }
			Parent      struct{ SpanID string }
			SpanKind    int
		}
		if err := dec.Decode(&s); err != nil {
			return
		}
		fmt.Printf("%-9s %-24q trace=%s… span=%s parent=%s\n", service, s.Name,
			s.SpanContext.TraceID[:8], s.SpanContext.SpanID[:8], short(s.Parent.SpanID))
	}
}

func short(id string) string {
	if id == "" || strings.Trim(id, "0") == "" {
		return "(racine)"
	}
	return id[:8]
}
```

```
$ go run ./cmd/demo
== journaux
level=INFO msg="livre chargé" service=catalogue book_id=42 trace_id=42fc239b3b07139bfef1f0dfdb393ad0 span_id=a5dd26b6e96f2c6f
level=INFO msg="stock lu" service=stock book_id=42 trace_id=42fc239b3b07139bfef1f0dfdb393ad0 span_id=d615a6e2813644f1
level=INFO msg="livre chargé" service=catalogue book_id=7 trace_id=0c6cfbbff97d0ebe95cb1387df09e7a6 span_id=983338f43587e69b
level=INFO msg="stock lu" service=stock book_id=7 trace_id=0c6cfbbff97d0ebe95cb1387df09e7a6 span_id=322d72e0e56ca2cb
== spans
catalogue "charger le livre"       trace=42fc239b… span=a5dd26b6 parent=31ed8892
catalogue "HTTP GET"               trace=42fc239b… span=d94915f6 parent=31ed8892
catalogue "GET /books/{id}"        trace=42fc239b… span=31ed8892 parent=(racine)
catalogue "charger le livre"       trace=0c6cfbbf… span=983338f4 parent=baed9187
catalogue "HTTP GET"               trace=0c6cfbbf… span=f664ecb7 parent=baed9187
catalogue "GET /books/{id}"        trace=0c6cfbbf… span=baed9187 parent=(racine)
stock     "GET /stock/{id}"        trace=42fc239b… span=d615a6e2 parent=d94915f6
stock     "GET /stock/{id}"        trace=0c6cfbbf… span=322d72e0 parent=f664ecb7
== /metrics du catalogue (extrait)
go_goroutines 4
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{route="GET /books/{id}",service="catalogue",le="0.01"} 2
http_request_duration_seconds_bucket{route="GET /books/{id}",service="catalogue",le="+Inf"} 2
http_request_duration_seconds_count{route="GET /books/{id}",service="catalogue"} 2
# TYPE http_requests_in_flight gauge
# TYPE http_requests_total counter
http_requests_total{route="GET /books/{id}",service="catalogue",status="200"} 2
```

```
$ go test -v ./internal/obs/
--- PASS: TestMetricsMiddleware (0.00s)
--- PASS: TestTraceIDInLogs (0.00s)
ok  	example.com/svc/internal/obs	0.005s
```

**Lecture de la sortie :**

- **Les journaux** des deux services portent le **même** `trace_id` pour une même requête
  (`42fc239b…` pour le livre 42), avec un `span_id` différent. On les retrouve ensemble par un seul filtre.
- **Les spans** forment un arbre :
  - `GET /books/{id}` (catalogue, racine) a pour enfants `charger le livre` (notre span) et `HTTP GET`
    (l'appel sortant, créé par `NewTransport`) ;
  - `GET /stock/{id}` (stock) a pour **parent** ce span `HTTP GET`. Le parent vient d'un autre service : il
    est arrivé par l'en-tête `traceparent`.
- **Les métriques** : deux livres différents, mais **une** série `route="GET /books/{id}"`. Les deux requêtes
  ont duré moins de 10 ms (`le="0.01"` vaut 2).

Les identifiants de trace sont aléatoires : ils changent à chaque exécution.

## Explication du code

| Élément | Rôle |
|---|---|
| `prometheus.NewRegistry()` | Un registre par service ; `MustRegister` panique au démarrage si deux métriques ont le même nom, ce qui est voulu. |
| `ConstLabels: {"service": …}` | Une étiquette fixe, la même pour toutes les séries du service. En vrai, c'est souvent Prometheus qui l'ajoute, d'après la cible interrogée. |
| `Buckets: […]` | Des bornes resserrées autour de l'objectif de latence. |
| `m.inFlight.Inc()` / `defer Dec()` | Une jauge : le nombre de requêtes en cours (la loi de Little de N11 L7 relie cette valeur au débit et à la latence). |
| `route := r.Pattern` | Le motif rempli par le `ServeMux`, lu **après** `next.ServeHTTP`. `aucune` pour un 404 du routeur. |
| `sdktrace.WithBatcher(exp)` | Export par lots, en arrière-plan. `WithSyncer` (export à chaque span) ne sert qu'aux tests. |
| `ParentBased(TraceIDRatioBased(ratio))` | Échantillonnage cohérent d'un service à l'autre. |
| `otel.SetTextMapPropagator(…)` | Le format de propagation : W3C `traceparent` (et `baggage`). À régler **une fois** par processus, d'où le `init`. |
| `otelhttp.NewHandler(…, WithTracerProvider(tp))` | Un span par requête entrante, nommé d'après `r.Pattern`. Le fournisseur est passé explicitement plutôt que par la variable globale d'`otel`, pour que deux services coexistent dans le même processus. |
| `otelhttp.NewTransport(…)` | Un span client par appel sortant, et l'en-tête `traceparent` ajouté à la requête. La requête doit être créée avec le contexte de la requête entrante (`NewRequestWithContext(r.Context(), …)`). |
| `s.tracer.Start(ctx, "charger le livre")` puis `span.End()` | Un span à soi, enfant du span courant. On utilise le **nouveau** contexte (`ctx`) pour journaliser : la ligne porte alors le `span_id` de ce span. |
| `tp.Shutdown(ctx)` | Vide les spans en attente. Sans lui, les derniers spans d'un programme qui s'arrête sont perdus. |
| `TraceHandler` | Ajoute `trace_id` et `span_id` aux journaux, avec `WithAttrs`/`WithGroup` comme en leçon 6. |
| `testutil.CollectAndCount` | Compte les séries : le test vérifie la cardinalité, pas seulement les valeurs. |

## Erreurs fréquentes

1. **Un identifiant, un chemin brut ou un e-mail en étiquette**, ou en nom de span.
2. **Exposer un taux ou une moyenne** au lieu d'un compteur et d'un histogramme.
3. **Des unités dans tous les sens** (`_ms`, `_secs`) au lieu de l'unité de base dans le nom.
4. **Le registre global** et `promhttp.Handler()` sans réfléchir : des métriques venues de bibliothèques, des
   tests qui interfèrent.
5. **`/metrics` sur l'adresse publique.**
6. **Créer une requête sortante sans le contexte entrant** : la trace s'arrête au premier service.
7. **Oublier `tp.Shutdown`** : les derniers spans disparaissent.
8. **Échantillonner sans `ParentBased`** : des traces à trous.
9. **100 % des traces en production** sans avoir mesuré le coût et le volume.
10. **Journaliser avec `log.Info` sans contexte** dans un code tracé : pas de `trace_id`.

La première : le chemin brut comme étiquette crée une série par livre visité, et une par adresse inventée par un robot. Le motif donne une série par route.

#### Programme complet

```go
package main

import (
	"fmt"
	"net/http"
	"net/http/httptest"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/testutil"
)

func main() {
	vec := func(name string) *prometheus.HistogramVec {
		return prometheus.NewHistogramVec(prometheus.HistogramOpts{Name: name, Help: name}, []string{"route"})
	}
	byPath, byPattern := vec("par_chemin"), vec("par_motif")
	mux := http.NewServeMux()
	mux.HandleFunc("GET /books/{id}", func(w http.ResponseWriter, r *http.Request) {})
	h := http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		mux.ServeHTTP(w, r)
		byPath.WithLabelValues(r.URL.Path).Observe(.01)
		route := r.Pattern // lu APRÈS le passage dans le ServeMux
		if route == "" {
			route = "aucune"
		}
		byPattern.WithLabelValues(route).Observe(.01)
	})
	for i := range 1000 {
		h.ServeHTTP(httptest.NewRecorder(), httptest.NewRequest("GET", fmt.Sprintf("/books/%d", i), nil))
		h.ServeHTTP(httptest.NewRecorder(), httptest.NewRequest("GET", fmt.Sprintf("/wp-admin/%d", i), nil))
	}
	perSerie := len(prometheus.DefBuckets) + 3 // les bornes, +Inf, _sum et _count
	show := func(name string, v *prometheus.HistogramVec) {
		n := testutil.CollectAndCount(v) // un histogramme compte pour une métrique
		fmt.Println(name, n, "histogrammes, soit", n*perSerie, "séries")
	}
	show("chemin :", byPath)
	show("motif  :", byPattern)
}
```

Sortie :

```
chemin : 2000 histogrammes, soit 28000 séries
motif  : 2 histogrammes, soit 28 séries
```

## Bonnes pratiques Go

- Métriques RED par un middleware : compteur `_total` par route et statut, histogramme `_seconds` par route,
  jauge des requêtes en cours.
- Un registre par service, les collecteurs Go et processus, `/metrics` sur l'adresse d'administration.
- Des bornes d'histogramme choisies d'après les objectifs.
- OpenTelemetry : fournisseur configuré dans `main`, export par lots vers un collecteur (OTLP),
  `ParentBased(TraceIDRatioBased(…))`, `Shutdown` à l'arrêt.
- `otelhttp` pour les requêtes entrantes et sortantes ; des spans à soi pour les étapes importantes
  seulement.
- `trace_id` et `span_id` dans chaque ligne de journal.
- Tester la cardinalité (`CollectAndCount`) et la présence du `trace_id` dans les journaux.

Deux pratiques vérifiées ensemble. Les conventions de nommage se contrôlent dans un test, avec `testutil.GatherAndLint`. Et une enveloppe de `ResponseWriter` doit offrir `Unwrap`, sinon `http.ResponseController` ne trouve plus `Flush` ni les délais.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"net/http"
	"net/http/httptest"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/testutil"
)

type opaque struct{ http.ResponseWriter }

type transparent struct{ http.ResponseWriter }

func (t transparent) Unwrap() http.ResponseWriter { return t.ResponseWriter }

func main() {
	reg := prometheus.NewRegistry()
	reg.MustRegister(
		prometheus.NewCounter(prometheus.CounterOpts{Name: "loans", Help: "Prêts."}),
		prometheus.NewHistogram(prometheus.HistogramOpts{Name: "request_duration_ms", Help: "Durée."}),
		prometheus.NewCounter(prometheus.CounterOpts{Name: "http_requests_total", Help: "Requêtes."}))
	problems, err := testutil.GatherAndLint(reg)
	fmt.Println(len(problems), "problèmes de nommage", err)
	for _, p := range problems {
		fmt.Printf("- %s : %s\n", p.Metric, p.Text)
	}

	for _, w := range []http.ResponseWriter{opaque{httptest.NewRecorder()}, transparent{httptest.NewRecorder()}} {
		err := http.NewResponseController(w).Flush()
		fmt.Printf("%T : Flush possible = %v\n", w, !errors.Is(err, http.ErrNotSupported))
	}
}
```

Sortie :

```
2 problèmes de nommage <nil>
- loans : counter metrics should have "_total" suffix
- request_duration_ms : metric names should not contain abbreviated units
main.opaque : Flush possible = false
main.transparent : Flush possible = true
```

## Ce que je dois retenir

- Prometheus interroge `/metrics` ; compteurs, jauges et histogrammes ; le taux se calcule, il ne s'expose
  pas.
- Les percentiles se calculent depuis des histogrammes agrégés ; leur précision dépend des bornes.
- Une trace est un arbre de spans, propagé par le contexte et par l'en-tête `traceparent`.
- `ParentBased` garde des traces complètes ; `Shutdown` vide les spans en attente.
- Un même `trace_id` relie l'alerte, la trace et les journaux.
- Métriques : +0,4 µs par requête ; traces : +8 µs, et +4 µs même à 0 %.

---

➡️ [Exercices](exercices.md)
