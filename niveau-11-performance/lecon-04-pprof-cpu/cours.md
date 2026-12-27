# Leçon 4 — pprof : le profil CPU

> Un benchmark dit **combien** une fonction coûte ; il ne dit pas **où** passe le temps à l'intérieur d'un
> programme. Pour cela, on échantillonne : cent fois par seconde, on note ce que chaque fil d'exécution est
> en train de faire, et on compte. C'est le **profil CPU**, et Go le fournit d'origine avec `pprof`. Cette
> leçon apprend à le collecter (dans un test, dans un programme, dans un service en production), à le lire,
> et à s'en servir pour corriger, mesurer, puis recommencer — sans jamais deviner.

## Objectifs

1. Collecter un profil CPU avec `go test -cpuprofile`, `runtime/pprof` et `net/http/pprof`.
2. Lire `go tool pprof` : `top`, `top -cum`, `list`, la vue graphique et le *flamegraph*.
3. Distinguer temps **propre** (*flat*) et temps **cumulé** (*cum*).
4. Suivre la boucle : profiler, corriger le premier poste, vérifier, reprofiler.
5. Savoir ce qu'est l'optimisation guidée par profil (PGO).

## Explication

### Collecter

Trois façons, selon le contexte :

```sh
# 1. Dans un benchmark (le plus simple) :
go test -run XXX -bench TopSlow -cpuprofile cpu.out
go tool pprof words.test cpu.out      # le binaire de test est laissé à côté
```

```go
// 2. Dans un programme : écrire le profil d'une portion d'exécution.
f, _ := os.Create("cpu.out")
pprof.StartCPUProfile(f) // paquet runtime/pprof
defer pprof.StopCPUProfile()
```

```go
// 3. Dans un service qui tourne : les routes /debug/pprof/, sur une adresse d'ADMINISTRATION.
import _ "net/http/pprof" // enregistre ses routes sur http.DefaultServeMux

go http.ListenAndServe("127.0.0.1:6060", nil) // jamais exposé à Internet (N10 L10)
```

Puis, depuis la machine de l'exploitant : `go tool pprof http://127.0.0.1:6060/debug/pprof/profile?seconds=30`
collecte 30 secondes de profil **en production**, sur le vrai trafic. Le coût de l'échantillonnage est
faible (de l'ordre de quelques pour cent pendant la collecte), ce qui permet de le faire sur un service en
service.

Le profil est un **échantillonnage** : environ 100 fois par seconde et par processeur, le *runtime* note la
pile d'appels en cours. Une fonction qui apparaît dans 40 % des échantillons a consommé environ 40 % du temps
processeur. Il faut donc assez d'échantillons (quelques secondes de travail) pour que les proportions soient
fiables.

Les deux dernières façons, réunies dans un programme : un profil écrit en mémoire, puis les routes `/debug/pprof/` sur un `ServeMux` d'administration. L'adresse publique, elle, ne les connaît pas.

#### Programme complet

```go
package main

import (
	"bytes"
	"fmt"
	"net/http"
	"net/http/httptest"
	httppprof "net/http/pprof"
	"runtime/pprof"
	"time"
)

func busy(d time.Duration) (n int) {
	for stop := time.Now().Add(d); time.Now().Before(stop); {
		n++
	}
	return n
}

func main() {
	var buf bytes.Buffer // un fichier, d'ordinaire
	if err := pprof.StartCPUProfile(&buf); err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println("un second profil en même temps :", pprof.StartCPUProfile(&bytes.Buffer{}))
	busy(200 * time.Millisecond)
	pprof.StopCPUProfile() // sans lui, le profil est incomplet
	fmt.Println("profil écrit, compressé (gzip) :", bytes.HasPrefix(buf.Bytes(), []byte{0x1f, 0x8b}))

	admin := http.NewServeMux() // sans http.DefaultServeMux : on choisit ce qu'on expose, et où
	admin.HandleFunc("GET /debug/pprof/", httppprof.Index)
	admin.HandleFunc("GET /debug/pprof/profile", httppprof.Profile)
	public := http.NewServeMux()
	public.HandleFunc("GET /{$}", func(http.ResponseWriter, *http.Request) {})

	for _, c := range []struct {
		name string
		h    http.Handler
	}{{"administration", admin}, {"public", public}} {
		for _, path := range []string{"/debug/pprof/", "/debug/pprof/heap"} {
			rec := httptest.NewRecorder()
			c.h.ServeHTTP(rec, httptest.NewRequest("GET", path, nil))
			fmt.Printf("%-14s %-18s → %d\n", c.name, path, rec.Code)
		}
	}
}
```

Sortie :

```
un second profil en même temps : cpu profiling already in use
profil écrit, compressé (gzip) : true
administration /debug/pprof/      → 200
administration /debug/pprof/heap  → 200
public         /debug/pprof/      → 404
public         /debug/pprof/heap  → 404
```

### Lire : *flat* et *cum*

```
      flat  flat%   sum%        cum   cum%
     110ms  7.91%  7.91%      420ms 30.22%  regexp/syntax.appendRange
      90ms  6.47% 22.30%      510ms 36.69%  regexp/syntax.appendTable
```

- **flat** : le temps passé **dans** la fonction elle-même ;
- **cum** : le temps passé dans la fonction **et tout ce qu'elle appelle**.

`top` trie par *flat* : il montre les fonctions **feuilles** où le processeur travaille, souvent dans la
bibliothèque standard ou le *runtime* (`memmove`, `mallocgc`…), ce qui ne dit pas quoi changer. `top -cum`
trie par *cum* : il montre les fonctions **de votre code** qui, directement ou non, coûtent le plus. On
commence presque toujours par `top -cum`, puis on descend.

`list NomDeFonction` affiche le source avec le temps par ligne : c'est là qu'on voit la coupable.

```
         .      860ms     22:		re := regexp.MustCompile(`[\p{L}']+`) // compilée à chaque ligne
         .      140ms     23:		for _, w := range re.FindAllString(line, -1) {
         .       50ms     24:			counts[strings.ToLower(w)]++
```

La vue interactive (`go tool pprof -http=:8080 words.test cpu.out`) ajoute le graphe d'appels et le
***flamegraph*** : chaque pile est une colonne, chaque fonction un rectangle dont la **largeur** est
proportionnelle à son temps cumulé. pprof dessine la racine en haut et les fonctions appelées en dessous :
les rectangles restés larges tout en bas sont les cibles. (La vue
graphique demande Graphviz ; le *flamegraph* et `top` non.)

D'où viennent ces deux colonnes ? On refait le calcul à partir de dix échantillons, comme le fait `pprof`.

#### Programme complet

```go
package main

import (
	"cmp"
	"fmt"
	"maps"
	"slices"
	"strings"
)

// Chaque échantillon : une pile d'appels, de la racine à la fonction en cours.
var samples = strings.Fields(strings.Repeat("main;TopSlow;MustCompile;appendRange ", 4) +
	strings.Repeat("main;TopSlow;MustCompile;memmove ", 2) +
	strings.Repeat("main;TopSlow;FindAllString ", 2) +
	"main;TopSlow;memmove main;TopSlow")

func main() {
	flat, cum := map[string]int{}, map[string]int{}
	for _, s := range samples {
		stack := strings.Split(s, ";")
		flat[stack[len(stack)-1]]++ // la feuille : c'est elle qui tournait
		seen := map[string]bool{}
		for _, f := range stack {
			if !seen[f] { // une fonction récursive ne compte qu'une fois par échantillon
				seen[f] = true
				cum[f]++
			}
		}
	}
	for _, view := range []struct {
		name string
		by   map[string]int
	}{{"top (trié par flat)", flat}, {"top -cum", cum}} {
		fmt.Println(view.name)
		names := slices.SortedFunc(maps.Keys(cum), func(a, b string) int {
			return cmp.Or(cmp.Compare(view.by[b], view.by[a]), cmp.Compare(a, b))
		})
		for _, f := range names[:4] {
			fmt.Printf("  flat %3d %%   cum %3d %%   %s\n", flat[f]*10, cum[f]*10, f)
		}
	}
}
```

Sortie :

```
top (trié par flat)
  flat  40 %   cum  40 %   appendRange
  flat  30 %   cum  30 %   memmove
  flat  20 %   cum  20 %   FindAllString
  flat  10 %   cum 100 %   TopSlow
top -cum
  flat  10 %   cum 100 %   TopSlow
  flat   0 %   cum 100 %   main
  flat   0 %   cum  60 %   MustCompile
  flat  40 %   cum  40 %   appendRange
```

### La boucle de travail

1. **Profiler** sur une charge réaliste.
2. Prendre le **premier** poste de `top -cum` dans votre code ; `list` pour la ligne.
3. **Corriger** cela seulement.
4. **Vérifier** : même résultat (un test d'équivalence), et un benchmark avant/après (leçon 1).
5. **Reprofiler** : le paysage a changé, le poste suivant n'est plus le même.

C'est exactement le déroulement de l'exemple :

| Version | Temps (médiane de 5) | Mémoire / op | Allocations / op | Premier poste du profil |
|---|---|---|---|---|
| `TopSlow` | 570 ms | 459 Mo | 780 974 | `regexp.MustCompile` (62 % du temps), dans la boucle |
| `TopRegexp` (compilée une fois) | 191 ms | 27 Mo | 240 098 | `FindAllString` (76 %) |
| `TopScan` (découpage manuel) | 36 ms | 4 Mo | 240 030 | `strings.ToLower` (61 %) |

Trois profils, trois cibles différentes, un facteur 16 au total. Deviner aurait mené ailleurs : ni le tri
final ni la map, qu'on soupçonne volontiers, n'apparaissent en tête.

La même démarche sur un autre problème, dédoublonner une liste. À chaque étape : même résultat d'abord, puis la mesure.

#### Programme complet

```go
package main

import (
	"fmt"
	"math/rand/v2"
	"slices"
	"time"
)

// v1 : le profil désignerait slices.Contains, appelé n fois sur une liste qui grandit.
func dedupScan(xs []int) (out []int) {
	for _, x := range xs {
		if !slices.Contains(out, x) {
			out = append(out, x)
		}
	}
	return out
}

// v2 : une map à la place. Nouveau premier poste : la croissance de la map.
func dedupMap(xs []int) (out []int) {
	seen := map[int]bool{}
	for _, x := range xs {
		if !seen[x] {
			seen[x] = true
			out = append(out, x)
		}
	}
	return out
}

// v3 : tailles prévues d'avance.
func dedupSized(xs []int) []int {
	seen := make(map[int]struct{}, len(xs))
	out := make([]int, 0, len(xs))
	for _, x := range xs {
		if _, ok := seen[x]; !ok {
			seen[x] = struct{}{}
			out = append(out, x)
		}
	}
	return out
}

func best(f func([]int) []int, xs []int) time.Duration {
	var ds []time.Duration
	for range 5 {
		start := time.Now()
		f(xs)
		ds = append(ds, time.Since(start))
	}
	return slices.Min(ds)
}

func main() {
	r := rand.New(rand.NewPCG(1, 2))
	xs := make([]int, 20_000)
	for i := range xs {
		xs[i] = r.IntN(1 << 40)
	}
	want := dedupScan(xs)
	fmt.Println("v2 : même résultat", slices.Equal(dedupMap(xs), want), "| v3 : même résultat", slices.Equal(dedupSized(xs), want))
	t1, t2, t3 := best(dedupScan, xs), best(dedupMap, xs), best(dedupSized, xs)
	fmt.Println("v2 au moins 10 fois plus rapide que v1 :", t2*10 < t1)
	fmt.Println("v3 plus rapide que v2, mais de bien moins :", t3 < t2 && t3*10 > t2)
}
```

Sortie :

```
v2 : même résultat true | v3 : même résultat true
v2 au moins 10 fois plus rapide que v1 : true
v3 plus rapide que v2, mais de bien moins : true
```

### L'optimisation guidée par profil (PGO)

Le compilateur Go sait utiliser un profil CPU pour mieux optimiser (*inlining* plus agressif des fonctions
chaudes, notamment) : il suffit de placer un profil représentatif de la production dans le paquet
principal sous le nom `default.pgo`, et `go build` l'utilise automatiquement (Go 1.21). Les gains annoncés
par l'équipe Go sont de l'ordre de 2 à 14 % ; ils dépendent du programme et se mesurent (exercice E5). C'est
un gain **gratuit** une fois le profil collecté, mais pas un substitut à la correction d'un algorithme
coûteux.

Un programme qui produit son propre profil, puis la preuve que `go build` l'a utilisé : le réglage `-pgo` est inscrit dans le binaire. (Le gain, lui, se mesure : exercice 5.)

#### Programme complet

```go
package main

import (
	"fmt"
	"log"
	"os"
	"runtime/pprof"
	"strings"
	"time"
)

func count(text string) map[string]int {
	m := map[string]int{}
	for w := range strings.FieldsSeq(text) {
		m[strings.ToLower(w)]++
	}
	return m
}

func main() {
	f, err := os.Create("default.pgo") // en vrai : un profil venu de la PRODUCTION
	if err != nil {
		log.Fatal(err)
	}
	if err := pprof.StartCPUProfile(f); err != nil {
		log.Fatal(err)
	}
	text := strings.Repeat("Le chat et le chien ", 1000)
	for stop := time.Now().Add(time.Second); time.Now().Before(stop); {
		count(text)
	}
	pprof.StopCPUProfile()
	if err := f.Close(); err != nil {
		log.Fatal(err)
	}
	fmt.Println("default.pgo écrit")
}
```

Sortie :

```
$ go build -o app . && go version -m app | grep -c -- -pgo=
0
$ ./app
default.pgo écrit
$ go build -o app . && go version -m app | grep -c -- -pgo=
1
$ go build -pgo=off -o app . && go version -m app | grep -c -- -pgo=
0
```

### Quand ne pas profiler… et ce qu'il ne montre pas

- Le profil CPU ne montre que le temps **processeur**. Une requête lente parce qu'elle **attend** (la base,
  le réseau, un verrou) n'y apparaît pas : il faut le profil de blocage (leçon 5) ou une trace (N10 L10).
- Sur une charge irréaliste (dix entrées au lieu de dix mille), le profil désigne de faux coupables.
- Pas besoin de profil pour un programme dont la performance est suffisante.

Le temps écoulé et le temps **processeur** du processus (`getrusage`, sous Linux et macOS), pour un travail qui calcule et pour un travail qui attend.

#### Programme complet

```go
package main

import (
	"fmt"
	"syscall"
	"time"
)

func cpu() time.Duration {
	var u syscall.Rusage
	if err := syscall.Getrusage(syscall.RUSAGE_SELF, &u); err != nil {
		panic(err)
	}
	return time.Duration(u.Utime.Nano() + u.Stime.Nano())
}

func measure(name string, f func()) {
	c0, t0 := cpu(), time.Now()
	f()
	c, t := cpu()-c0, time.Since(t0)
	fmt.Printf("%-8s dure au moins 200 ms : %-5t  occupe le processeur plus de la moitié du temps : %t\n",
		name, t >= 200*time.Millisecond, c > t/2)
}

func main() {
	measure("calcul", func() {
		n := 0
		for stop := time.Now().Add(200 * time.Millisecond); time.Now().Before(stop); {
			n++
		}
	})
	measure("attente", func() { time.Sleep(200 * time.Millisecond) }) // un profil CPU serait presque vide
}
```

Sortie :

```
calcul   dure au moins 200 ms : true   occupe le processeur plus de la moitié du temps : true
attente  dure au moins 200 ms : true   occupe le processeur plus de la moitié du temps : false
```

## Exemple

Un compteur des mots les plus fréquents, en trois versions : naïve, puis corrigée deux fois en suivant le
profil. Un test vérifie que les trois rendent le même résultat.

```go
// Fichier : words.go
// Package words : les mots les plus fréquents d'un texte.
package words

import (
	"cmp"
	"regexp"
	"slices"
	"sort"
	"strings"
	"unicode"
)

type Count struct {
	Word string
	N    int
}

// TopSlow : la version « qui marche ». Où passe le temps ? Le profil le dira.
func TopSlow(text string, k int) []Count {
	counts := map[string]int{}
	for _, line := range strings.Split(text, "\n") {
		re := regexp.MustCompile(`[\p{L}']+`) // compilée à chaque ligne
		for _, w := range re.FindAllString(line, -1) {
			counts[strings.ToLower(w)]++
		}
	}
	var out []Count
	for w, n := range counts {
		out = append(out, Count{w, n})
	}
	sort.Slice(out, func(i, j int) bool {
		if out[i].N != out[j].N {
			return out[i].N > out[j].N
		}
		return out[i].Word < out[j].Word
	})
	if len(out) > k {
		out = out[:k]
	}
	return out
}

var wordRe = regexp.MustCompile(`[\p{L}']+`)

// TopRegexp : étape 1, l'expression régulière compilée UNE fois.
func TopRegexp(text string, k int) []Count {
	counts := map[string]int{}
	for _, w := range wordRe.FindAllString(text, -1) {
		counts[strings.ToLower(w)]++
	}
	return top(counts, k)
}

// TopScan : étape 2, un découpage à la main, sans expression régulière.
func TopScan(text string, k int) []Count {
	counts := map[string]int{}
	start := -1
	for i, r := range text {
		if unicode.IsLetter(r) || r == '\'' {
			if start < 0 {
				start = i
			}
			continue
		}
		if start >= 0 {
			counts[strings.ToLower(text[start:i])]++
			start = -1
		}
	}
	if start >= 0 {
		counts[strings.ToLower(text[start:])]++
	}
	return top(counts, k)
}

func top(counts map[string]int, k int) []Count {
	out := make([]Count, 0, len(counts))
	for w, n := range counts {
		out = append(out, Count{w, n})
	}
	slices.SortFunc(out, func(a, b Count) int {
		if c := cmp.Compare(b.N, a.N); c != 0 {
			return c
		}
		return strings.Compare(a.Word, b.Word)
	})
	return out[:min(k, len(out))]
}
```

```go
// Fichier : words_test.go
package words

import (
	"fmt"
	"math/rand/v2"
	"slices"
	"strings"
	"testing"
)

// Un texte de 20 000 lignes, vocabulaire de 5 000 mots, fréquences inégales.
var text = func() string {
	rng := rand.New(rand.NewPCG(1, 2))
	vocab := make([]string, 5000)
	for i := range vocab {
		// des mots faits de lettres seulement : les chiffres de i deviennent a…j
		vocab[i] = "Mot" + strings.Map(func(r rune) rune { return 'a' + r - '0' }, fmt.Sprint(i)) + "é"
	}
	var b strings.Builder
	for range 20_000 {
		for j := range 12 {
			if j > 0 {
				b.WriteByte(' ')
			}
			i := int(rng.ExpFloat64()*400) % len(vocab)
			b.WriteString(vocab[i])
		}
		b.WriteByte('\n')
	}
	return b.String()
}()

func BenchmarkTopSlow(b *testing.B) {
	for b.Loop() {
		TopSlow(text, 10)
	}
}

func BenchmarkTopRegexp(b *testing.B) {
	for b.Loop() {
		TopRegexp(text, 10)
	}
}

func BenchmarkTopScan(b *testing.B) {
	for b.Loop() {
		TopScan(text, 10)
	}
}

func TestSameResult(t *testing.T) {
	want := TopSlow(text, 10)
	for name, f := range map[string]func(string, int) []Count{"regexp": TopRegexp, "scan": TopScan} {
		if got := f(text, 10); !slices.Equal(got, want) {
			t.Errorf("%s : %v\nattendu %v", name, got, want)
		}
	}
	t.Log(want[:3])
}
```

```sh
go test -run XXX -bench . -benchmem -count 5
go test -run XXX -bench TopSlow -cpuprofile cpu.out
go tool pprof -top -cum words.test cpu.out
go tool pprof -list 'words.TopSlow' words.test cpu.out
```

Les mesures sont dans le tableau de l'explication. `go test -run Same -v` affiche les trois mots les plus
fréquents, identiques pour les trois versions : `[{motcbé 638} {mothé 612} {motbgé 610}]`.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `text` construit une fois, de façon déterministe | Une charge réaliste (20 000 lignes, 5 000 mots, fréquences inégales) et identique à chaque exécution. |
| Vocabulaire fait de **lettres** seulement | Une première version avec des chiffres (`Mot12é`) se découpait en deux « mots » : les mesures portaient sur un cas dégénéré. Le test d'équivalence l'a révélé. |
| `TestSameResult` | Une optimisation qui change le résultat est un bug : on vérifie avant de mesurer. |
| `regexp.MustCompile` dans la boucle | 62 % du temps : compiler une expression régulière coûte bien plus que l'appliquer. |
| `wordRe` au niveau du paquet | Compilée une fois, au démarrage ; `*regexp.Regexp` est sûr en concurrence. |
| `TopScan` avec `unicode.IsLetter` | Un parcours unique du texte, sans machine à états d'expression régulière. |
| `text[start:i]` | Une sous-chaîne ne copie rien ; seul `strings.ToLower` alloue — la cible suivante. |
| `top` et `slices.SortFunc` + `cmp.Compare` | Tri par fréquence décroissante puis par mot : un ordre total, donc des résultats comparables. |

## Erreurs fréquentes

1. **Optimiser sans profil**, au flair.
2. **Lire `top` (flat) et conclure** qu'il faut optimiser `memmove` ou `mallocgc`.
3. **Corriger plusieurs choses à la fois** : impossible de savoir laquelle a compté.
4. **Ne pas reprofiler** après une correction.
5. **Profiler une charge irréaliste.**
6. **Exposer `/debug/pprof` sur l'adresse publique** du service.
7. **Chercher dans le profil CPU** une lenteur qui vient d'une attente.
8. **Changer le résultat en optimisant**, faute de test d'équivalence.

L'erreur 8 : « `ToLower` coûte cher, convertissons les octets nous-mêmes ». Plus rapide, et faux dès la première majuscule accentuée. Le test d'équivalence doit contenir de **vraies** données.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
	"unicode/utf8"
)

// asciiLower : FAUX pour les lettres accentuées.
func asciiLower(s string) string {
	b := []byte(s)
	for i, c := range b {
		if 'A' <= c && c <= 'Z' {
			b[i] = c + 32
		}
	}
	return string(b)
}

// fastLower : le chemin rapide quand il est valable, la bibliothèque sinon.
func fastLower(s string) string {
	for i := range len(s) {
		if s[i] >= utf8.RuneSelf {
			return strings.ToLower(s)
		}
	}
	return asciiLower(s)
}

func check(name string, f func(string) string, inputs []string) {
	for _, in := range inputs {
		if got, want := f(in), strings.ToLower(in); got != want {
			fmt.Printf("%s(%q) = %q, attendu %q\n", name, in, got, want)
			return
		}
	}
	fmt.Printf("%s : équivalent sur %d entrées\n", name, len(inputs))
}

func main() {
	check("asciiLower", asciiLower, []string{"Go", "PROFIL", "déjà"}) // des données trop gentilles
	real := []string{"Go", "PROFIL", "déjà", "École", "ŒUVRE", "ΣΟΦΙΑ", ""}
	check("asciiLower", asciiLower, real)
	check("fastLower", fastLower, real)
}
```

Sortie :

```
asciiLower : équivalent sur 3 entrées
asciiLower("École") = "École", attendu "école"
fastLower : équivalent sur 7 entrées
```

## Bonnes pratiques Go

- `-cpuprofile` sur un benchmark réaliste ; `net/http/pprof` sur une adresse d'administration en production.
- `top -cum` d'abord, `list` ensuite, *flamegraph* pour la vue d'ensemble.
- Une correction à la fois ; test d'équivalence ; benchmark avant/après ; nouveau profil.
- Expressions régulières compilées une fois ; découpage manuel sur les chemins très chauds.
- Un profil de production en `default.pgo` pour profiter de PGO.

Dans un service, des **étiquettes** séparent le profil par route ou par tâche : `pprof.Do` les attache à la goroutine, et `go tool pprof -tagfocus` filtre dessus. On les voit ici dans le profil des goroutines.

#### Programme complet

```go
package main

import (
	"context"
	"fmt"
	"runtime/pprof"
	"strings"
)

func work(ctx context.Context, started chan<- string, stop <-chan struct{}) {
	route, _ := pprof.Label(ctx, "route")
	started <- route
	<-stop
}

func main() {
	started, stop, done := make(chan string), make(chan struct{}), make(chan struct{})
	for _, route := range []string{"GET /books", "POST /loans"} {
		go func() {
			defer func() { done <- struct{}{} }()
			// Peu de valeurs possibles, comme pour les métriques (N10 L10) : la route, pas l'identifiant.
			pprof.Do(context.Background(), pprof.Labels("route", route), func(ctx context.Context) {
				work(ctx, started, stop)
			})
		}()
		fmt.Println("démarrée :", <-started)
	}

	var out strings.Builder
	pprof.Lookup("goroutine").WriteTo(&out, 1)
	for _, route := range []string{"GET /books", "POST /loans", "GET /autre"} {
		fmt.Printf("%-12s visible dans le profil : %t\n", route, strings.Contains(out.String(), route))
	}
	close(stop)
	<-done
	<-done
}
```

Sortie :

```
démarrée : GET /books
démarrée : POST /loans
GET /books   visible dans le profil : true
POST /loans  visible dans le profil : true
GET /autre   visible dans le profil : false
```

## Ce que je dois retenir

- Le profil CPU échantillonne les piles ~100 fois par seconde ; il dit où passe le temps processeur.
- *flat* : dans la fonction ; *cum* : avec tout ce qu'elle appelle. Commencer par `top -cum`.
- `list` montre la ligne coupable.
- Profiler, corriger le premier poste, vérifier, reprofiler : la cible change à chaque tour.
- Le profil CPU ne voit pas les attentes ; PGO réutilise un profil pour mieux compiler.

---

➡️ [Exercices](exercices.md)
