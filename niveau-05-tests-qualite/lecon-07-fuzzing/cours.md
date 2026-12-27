# Leçon 7 — Fuzzing

> Un test vérifie les cas **auxquels on a pensé**. Les bugs, eux, se cachent dans les cas
> auxquels on n'a pas pensé : un octet invalide, un nombre gigantesque, un caractère qui
> ressemble à un séparateur. Le **fuzzing** confie à la machine la tâche de chercher ces
> entrées, des millions de fois par minute. Go l'intègre à `go test` depuis la version 1.18.
> Cette leçon raconte une vraie séance : trois bugs trouvés en moins de deux minutes dans un
> code qui passait tous ses tests.

## Objectifs

1. Écrire une cible de fuzzing (`FuzzXxx`) et la lancer.
2. Formuler des **propriétés** vérifiables sur des entrées arbitraires.
3. Comprendre le corpus, la minimisation et `testdata/fuzz`.
4. Savoir quoi fuzzer en priorité : tout ce qui **analyse** des données venues de l'extérieur.

## Explication

### Une cible de fuzzing

```go
func FuzzRoundTrip(f *testing.F) {
	f.Add("aaab")                       // corpus de départ (seed corpus)
	f.Fuzz(func(t *testing.T, s string) {
		got, err := Decode(Encode(s))
		if err != nil || got != s {
			t.Fatalf("Decode(Encode(%q)) = %q, %v", s, got, err)
		}
	})
}
```

- Dans un `_test.go`, une fonction `FuzzXxx(f *testing.F)`.
- `f.Add` fournit des exemples de départ ; leurs types fixent ceux des arguments de la fonction
  de `f.Fuzz` (types autorisés : `string`, `[]byte`, entiers, flottants, `bool`, `rune`, `byte`).
- `f.Fuzz` reçoit la fonction à appeler avec des entrées générées.

Deux modes d'exécution :

```bash
go test ./rle                                  # mode normal : exécute seulement le corpus (rapide, en CI)
go test -run '^$' -fuzz FuzzRoundTrip ./rle    # mode fuzzing : génère des entrées jusqu'à un échec
go test -run '^$' -fuzz FuzzRoundTrip -fuzztime 30s ./rle   # durée bornée
```

`-fuzz` n'accepte qu'**une** cible à la fois. Sans `-fuzztime`, le fuzzing tourne jusqu'à ce
qu'il trouve un échec ou qu'on l'interrompe (Ctrl-C).

#### Programme complet

```go
// Fichier : hexa.go
// Package hexa écrit des octets en hexadécimal.
package hexa

import "errors"

const digits = "0123456789abcdef"

func Encode(b []byte) string {
	out := make([]byte, 0, 2*len(b))
	for _, c := range b {
		out = append(out, digits[c>>4], digits[c&15])
	}
	return string(out)
}

var ErrFormat = errors.New("hexadécimal invalide")

func Decode(s string) ([]byte, error) {
	if len(s)%2 != 0 {
		return nil, ErrFormat
	}
	out := make([]byte, 0, len(s)/2)
	for i := 0; i < len(s); i += 2 {
		hi, lo := value(s[i]), value(s[i+1])
		if hi < 0 || lo < 0 {
			return nil, ErrFormat
		}
		out = append(out, byte(hi<<4|lo))
	}
	return out, nil
}

func value(c byte) int {
	switch {
	case '0' <= c && c <= '9':
		return int(c - '0')
	case 'a' <= c && c <= 'f':
		return int(c-'a') + 10
	}
	return -1
}
```

```go
// Fichier : hexa_test.go
package hexa

import (
	"bytes"
	"testing"
)

func FuzzHex(f *testing.F) {
	f.Add([]byte("Go")) // le type []byte fixe celui de l'argument b
	f.Add([]byte{0, 255})
	f.Fuzz(func(t *testing.T, b []byte) {
		got, err := Decode(Encode(b))
		if err != nil || !bytes.Equal(got, b) {
			t.Fatalf("Decode(Encode(%v)) = %v, %v", b, got, err)
		}
	})
}
```

Sortie :

```
$ go test -v .
=== RUN   FuzzHex
=== RUN   FuzzHex/seed#0
=== RUN   FuzzHex/seed#1
--- PASS: FuzzHex (0.00s)
    --- PASS: FuzzHex/seed#0 (0.00s)
    --- PASS: FuzzHex/seed#1 (0.00s)
PASS
ok  	exemple	(cached)
$ go test -run '^$' -fuzz FuzzHex -fuzztime 2s . | grep -v elapsed
PASS
ok  	exemple	2.138s
```

### Comment ça marche

Le moteur part du corpus, **mute** les entrées (insère, supprime, remplace des octets, recopie des
morceaux, injecte des valeurs intéressantes comme `0`, `-1`, `\xff`) et observe la **couverture**
du code. Une mutation qui fait passer par une branche jamais vue est gardée dans le corpus et
re-mutée. C'est un fuzzing **guidé par la couverture** : il explore le code au lieu de tirer au
hasard. Il utilise tous les cœurs (un *worker* par cœur).

`crash` ne panique que si l'entrée commence par `Go1!`, quatre octets précis. Un million de tirages au hasard
ne les trouvent pas ; le moteur, lui, garde l'entrée qui passe le premier `if`, la mute, passe le deuxième, etc.
La durée et l'entrée trouvée changent d'une exécution à l'autre.

#### Programme complet

```go
// Fichier : crash.go
package crash

func crash(s string) {
	if len(s) > 3 && s[0] == 'G' {
		if s[1] == 'o' {
			if s[2] == '1' {
				if s[3] == '!' {
					panic("branche profonde atteinte")
				}
			}
		}
	}
}
```

```go
// Fichier : crash_test.go
package crash

import (
	"math/rand/v2"
	"testing"
)

func TestRandom(t *testing.T) { // sans guidage : 1 chance sur 256⁴ par tirage
	rng := rand.New(rand.NewPCG(1, 2))
	b := make([]byte, 4)
	for range 1_000_000 {
		for i := range b {
			b[i] = byte(rng.UintN(256))
		}
		crash(string(b))
	}
	t.Log("un million de tirages : rien")
}

func FuzzCrash(f *testing.F) {
	f.Add("abcd")
	f.Fuzz(func(t *testing.T, s string) { crash(s) })
}
```

Sortie :

```
$ go test -v -run Random .
=== RUN   TestRandom
    crash_test.go:17: un million de tirages : rien
--- PASS: TestRandom (0.05s)
PASS
ok  	exemple	(cached)
$ go test -run '^$' -fuzz FuzzCrash -fuzztime 40s . | grep -E 'panic: |string|Failing|testdata|^FAIL|^ok' | head -5
        testing.go:2078: panic: branche profonde atteinte
    Failing input written to testdata/fuzz/FuzzCrash/c91f4bcff1abcc4c
FAIL
FAIL	exemple	0.812s
$ cat testdata/fuzz/FuzzCrash/*
go test fuzz v1
string("Go1!")
```

### Que vérifier ? Des propriétés

On ne connaît pas la sortie attendue pour une entrée aléatoire. On vérifie donc des
**propriétés** qui doivent être vraies pour **toute** entrée :

| Propriété | Exemple |
|---|---|
| **Ne jamais paniquer** (ni boucler, ni exploser en mémoire) | tout analyseur d'entrée externe |
| **Aller-retour** | `Decode(Encode(x)) == x`, `Unmarshal(Marshal(x)) == x` |
| **Idempotence** | `Normalize(Normalize(x)) == Normalize(x)` |
| **Équivalence** avec une implémentation de référence | version optimisée contre version simple |
| **Invariants** de sortie | un `Slug` ne contient que `[a-z0-9-]` ; un tri rend une sortie triée |

La plus simple — « ne pas paniquer » — est déjà extraordinairement rentable : un analyseur qui
panique sur une entrée réseau, c'est un serveur qu'on fait tomber avec une seule requête.

#### Programme complet

```go
package props

import (
	"bytes"
	"path"
	"slices"
	"strconv"
	"strings"
	"testing"
)

// insertionSort est la fonction testée.
func insertionSort(b []byte) {
	for i := 1; i < len(b); i++ {
		for j := i; j > 0 && b[j] < b[j-1]; j-- {
			b[j], b[j-1] = b[j-1], b[j]
		}
	}
}

func FuzzSort(f *testing.F) {
	f.Add([]byte("banane"))
	f.Fuzz(func(t *testing.T, in []byte) {
		got := bytes.Clone(in) // ne jamais modifier l'argument fourni par le moteur
		insertionSort(got)
		if !slices.IsSorted(got) { // invariant de sortie
			t.Fatalf("tri de %q = %q : non trié", in, got)
		}
		want := bytes.Clone(in)
		slices.Sort(want)
		if !bytes.Equal(got, want) { // équivalence avec une référence
			t.Fatalf("tri de %q = %q, attendu %q", in, got, want)
		}
	})
}

func FuzzClean(f *testing.F) {
	f.Add("/a/../b//c/.")
	f.Fuzz(func(t *testing.T, p string) {
		once := path.Clean(p)
		if twice := path.Clean(once); twice != once { // idempotence
			t.Fatalf("Clean(%q) = %q, puis %q", p, once, twice)
		}
		if strings.Contains(once, "//") { // invariant
			t.Fatalf("Clean(%q) = %q contient //", p, once)
		}
	})
}

func FuzzQuote(f *testing.F) {
	f.Add("l'été\n")
	f.Fuzz(func(t *testing.T, s string) {
		if got, err := strconv.Unquote(strconv.Quote(s)); err != nil || got != s { // aller-retour
			t.Fatalf("Unquote(Quote(%q)) = %q, %v", s, got, err)
		}
	})
}
```

Sortie :

```
$ go test -v . | grep -v RUN
--- PASS: FuzzSort (0.00s)
    --- PASS: FuzzSort/seed#0 (0.00s)
--- PASS: FuzzClean (0.00s)
    --- PASS: FuzzClean/seed#0 (0.00s)
--- PASS: FuzzQuote (0.00s)
    --- PASS: FuzzQuote/seed#0 (0.00s)
PASS
ok  	exemple	(cached)
$ go test -run '^$' -fuzz FuzzSort -fuzztime 2s . | grep -v elapsed
PASS
ok  	exemple	3.110s
$ go test -run '^$' -fuzz FuzzClean -fuzztime 2s . | grep -v elapsed
PASS
ok  	exemple	2.746s
```

### Quand le fuzzer trouve

1. Il **minimise** l'entrée : il cherche la plus petite variante qui échoue encore.
2. Il l'écrit dans `testdata/fuzz/FuzzXxx/<hash>`.
3. Il affiche la commande pour la rejouer : `go test -run=FuzzXxx/<hash>`.

Ce fichier doit être **commité**. À partir de là, `go test` (sans `-fuzz`) rejoue cette entrée à
chaque exécution : le bug devient un **test de non-régression** automatique.

`Initials` prend le premier **octet** de chaque mot, au lieu du premier caractère. La séance entière : recherche,
fichier enregistré, puis rejeu par un simple `go test`.

#### Programme complet

```go
// Fichier : initials.go
package initials

import "strings"

// Initials rend la première lettre de chaque mot.
func Initials(name string) string {
	var b strings.Builder
	for _, w := range strings.Fields(name) {
		b.WriteString(w[:1]) // le bug : un octet n'est pas un caractère
	}
	return b.String()
}
```

```go
// Fichier : initials_test.go
package initials

import (
	"testing"
	"unicode/utf8"
)

func TestInitials(t *testing.T) { // aucun accent : le bug est invisible
	if got := Initials("Ada Lovelace"); got != "AL" {
		t.Errorf("Initials = %q, attendu AL", got)
	}
}

func FuzzInitials(f *testing.F) {
	f.Add("Ada Lovelace")
	f.Add("Zoé") // l'accent n'est pas en tête de mot
	f.Fuzz(func(t *testing.T, s string) {
		if got := Initials(s); utf8.ValidString(s) && !utf8.ValidString(got) {
			t.Errorf("Initials(%q) = %q : UTF-8 invalide", s, got)
		}
	})
}
```

Sortie :

```
$ go test .
ok  	exemple	(cached)
$ go test -run '^$' -fuzz FuzzInitials -fuzztime 30s . | grep -v elapsed
--- FAIL: FuzzInitials (0.25s)
    --- FAIL: FuzzInitials (0.00s)
        initials_test.go:19: Initials("ᷩ") = "\xe1" : UTF-8 invalide
    
    Failing input written to testdata/fuzz/FuzzInitials/a0bee868397ab77a
    To re-run:
    go test -run=FuzzInitials/a0bee868397ab77a
FAIL
FAIL	exemple	0.345s
$ head testdata/fuzz/FuzzInitials/*
go test fuzz v1
string("ᷩ")
$ go test . | grep -v '^$'
--- FAIL: FuzzInitials (0.00s)
    --- FAIL: FuzzInitials/a0bee868397ab77a (0.00s)
        initials_test.go:19: Initials("ᷩ") = "\xe1" : UTF-8 invalide
FAIL
FAIL	exemple	0.008s
FAIL
```

### Le contrat d'abord

Une cible de fuzzing révèle souvent qu'on n'a jamais **décidé** du comportement sur certaines
entrées. Un octet UTF-8 invalide doit-il être accepté, refusé, remplacé ? Le fuzzing pose la
question ; c'est au développeur d'y répondre, puis de l'écrire : dans la documentation, et dans
la cible (`t.Skip` pour les entrées hors contrat, ou une vérification d'erreur).

Renverser un texte n'a pas de sens si l'UTF-8 est invalide : `[]rune` remplacerait les octets fautifs, et deux
renversements ne rendraient pas l'original. Contrat choisi : une erreur, documentée, et vérifiée par la cible.

#### Programme complet

```go
// Fichier : reverse.go
// Package reverse renverse des textes.
package reverse

import (
	"errors"
	"slices"
	"unicode/utf8"
)

// ErrUTF8 est rendue si le texte n'est pas de l'UTF-8 valide.
var ErrUTF8 = errors.New("UTF-8 invalide")

// Reverse rend les caractères de s dans l'ordre inverse, ou ErrUTF8.
func Reverse(s string) (string, error) {
	if !utf8.ValidString(s) {
		return "", ErrUTF8
	}
	r := []rune(s)
	slices.Reverse(r)
	return string(r), nil
}
```

```go
// Fichier : reverse_test.go
package reverse

import (
	"errors"
	"testing"
	"unicode/utf8"
)

func FuzzReverse(f *testing.F) {
	f.Add("été")
	f.Add("\xff") // l'entrée étrange fait partie du corpus
	f.Fuzz(func(t *testing.T, s string) {
		once, err := Reverse(s)
		if !utf8.ValidString(s) {
			if !errors.Is(err, ErrUTF8) {
				t.Fatalf("Reverse(%q) : err = %v, attendu ErrUTF8", s, err)
			}
			return
		}
		if err != nil {
			t.Fatalf("Reverse(%q) : %v", s, err)
		}
		if twice, _ := Reverse(once); twice != s {
			t.Fatalf("deux renversements de %q rendent %q", s, twice)
		}
	})
}
```

Sortie :

```
$ go test -v .
=== RUN   FuzzReverse
=== RUN   FuzzReverse/seed#0
=== RUN   FuzzReverse/seed#1
--- PASS: FuzzReverse (0.00s)
    --- PASS: FuzzReverse/seed#0 (0.00s)
    --- PASS: FuzzReverse/seed#1 (0.00s)
PASS
ok  	exemple	(cached)
$ go test -run '^$' -fuzz FuzzReverse -fuzztime 2s . | grep -v elapsed
PASS
ok  	exemple	3.085s
```

### Quoi fuzzer

En priorité, tout ce qui **transforme des données venues de l'extérieur** : analyseurs de formats
(JSON maison, CSV, protocoles binaires, en-têtes), décodeurs, décompresseurs, expressions de
filtre, chemins de fichiers. La bibliothèque standard de Go est elle-même fuzzée en continu ; de
nombreux bugs de `encoding/*`, `image/*`, `net/*` ont été trouvés ainsi.

Inutile de fuzzer : le code sans entrée variable, ou dont l'entrée vient uniquement du programme.

Un décodeur binaire : un octet de longueur, puis les données. Il fait confiance à la longueur annoncée ; le
moteur trouve en un instant une entrée qui ment.

#### Programme complet

```go
// Fichier : frame.go
// Package frame lit des messages précédés de leur longueur.
package frame

import "errors"

var ErrShort = errors.New("message tronqué")

// trusting croit l'expéditeur.
func trusting(b []byte) []byte {
	if len(b) == 0 {
		return nil
	}
	out := make([]byte, b[0])
	for i := range out {
		out[i] = b[1+i] // indice hors de b si la longueur annoncée ment
	}
	return out
}

// Careful vérifie que les données annoncées sont là.
func Careful(b []byte) (payload, rest []byte, err error) {
	if len(b) == 0 || len(b)-1 < int(b[0]) {
		return nil, nil, ErrShort
	}
	n := int(b[0])
	return b[1 : 1+n], b[1+n:], nil
}
```

```go
// Fichier : frame_test.go
package frame

import "testing"

func FuzzTrusting(f *testing.F) {
	f.Add([]byte("\x02Go"))
	f.Fuzz(func(t *testing.T, b []byte) { trusting(b) })
}

func FuzzCareful(f *testing.F) {
	f.Add([]byte("\x02Go\x01!"))
	f.Fuzz(func(t *testing.T, b []byte) {
		p, rest, err := Careful(b)
		if err == nil && 1+len(p)+len(rest) != len(b) {
			t.Fatalf("Careful(%q) : %d octets perdus", b, len(b)-1-len(p)-len(rest))
		}
	})
}
```

Sortie :

```
$ go test -run '^$' -fuzz FuzzTrusting -fuzztime 20s . | grep -E 'panic: |testdata' | head -2
        testing.go:2078: panic: runtime error: index out of range [1] with length 1
    Failing input written to testdata/fuzz/FuzzTrusting/582528ddfad69eb5
$ cat testdata/fuzz/FuzzTrusting/*
go test fuzz v1
[]byte("0")
$ go test -run '^$' -fuzz FuzzCareful -fuzztime 2s . | grep -v elapsed
PASS
ok  	exemple	2.138s
```

## Exemple : une vraie séance

Un compresseur RLE (*run-length encoding*) : `"aaab"` devient `"3a1b"`. Première version, qui
passait ses tests unitaires (`""`, `"a"`, `"aaab"`, `"été"`, `"abcabc"`) :

```go
// Première version (extrait) : Encode écrit <nombre><caractère>
b.WriteString(strconv.Itoa(j - i))
b.WriteRune(runes[i])
```

**Bug n° 1, trouvé en 0,02 s** par `FuzzRoundTrip` :

```
--- FAIL: FuzzRoundTrip (0.02s)
    rle_test.go:22: Decode(Encode("0")) : erreur position 0 : nombre puis caractère attendus (encodé : "10")
    Failing input written to testdata/fuzz/FuzzRoundTrip/771e938e4458e983
```

Le texte `"0"` s'encode en `"10"` (« un zéro »)… que `Decode` lit comme « dix, puis rien ».
Le format est **ambigu** dès que les données contiennent des chiffres. Aucun test unitaire n'en
avait. Correctif : un séparateur, `<nombre>:<caractère>` — `"0"` devient `"1:0"`.

**Bug n° 2, trouvé en 0,04 s** sur la version corrigée :

```
--- FAIL: FuzzRoundTrip (0.04s)
    rle_test.go:25: Decode(Encode("\xfb")) = "�" (encodé : "1:�")
```

L'octet `0xFB` seul n'est pas de l'UTF-8 valide ; la conversion `[]rune(s)` le remplace par U+FFFD
(N1 L8). L'aller-retour est impossible. Ce n'est pas un bug de code : c'est un **contrat non
décidé**. Décision : `Encode` n'accepte que de l'UTF-8 valide, c'est documenté, et la cible ignore
les entrées hors contrat (`t.Skip`).

**Bug n° 3** : une seconde cible, `FuzzDecode`, vérifie seulement que `Decode` ne panique jamais
sur une entrée quelconque. Le processus de fuzzing **s'arrête brutalement** :

```
--- FAIL: FuzzDecode (74.32s)
    fuzzing process hung or terminated unexpectedly while minimizing: EOF
    Failing input written to testdata/fuzz/FuzzDecode/1c26b68885d4f04c
```

L'entrée enregistrée : `"111111111111111:1"`. `Decode` tente de produire **111 billions** de
caractères avec `strings.Repeat` : la mémoire est épuisée. Quinze octets d'entrée suffisent à
faire tomber un serveur — une **bombe de décompression**. Correctif : borner la taille décodée.

Version finale :

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : rle/rle.go
// Package rle compresse les répétitions : "aaab" → "3:a1:b".
package rle

import (
	"errors"
	"fmt"
	"strconv"
	"strings"
)

// Encode remplace chaque suite de caractères identiques par <nombre>:<caractère>.
// s doit être de l'UTF-8 valide : un octet invalide est remplacé par U+FFFD.
func Encode(s string) string {
	var b strings.Builder
	runes := []rune(s)
	for i := 0; i < len(runes); {
		j := i
		for j < len(runes) && runes[j] == runes[i] {
			j++
		}
		b.WriteString(strconv.Itoa(j - i))
		b.WriteByte(':')
		b.WriteRune(runes[i])
		i = j
	}
	return b.String()
}

// MaxDecoded borne la taille du texte décodé : une entrée de quelques octets
// ne doit pas pouvoir réclamer des téraoctets de mémoire.
const MaxDecoded = 1 << 20

// ErrTooLarge est retournée quand le texte décodé dépasserait MaxDecoded runes.
var ErrTooLarge = errors.New("texte décodé trop volumineux")

// Decode inverse Encode.
func Decode(s string) (string, error) {
	var b strings.Builder
	total := 0
	runes := []rune(s)
	for i := 0; i < len(runes); {
		j := i
		for j < len(runes) && '0' <= runes[j] && runes[j] <= '9' {
			j++
		}
		if j == i || j+1 >= len(runes) || runes[j] != ':' {
			return "", fmt.Errorf("position %d : <nombre>:<caractère> attendu", i)
		}
		n, err := strconv.Atoi(string(runes[i:j]))
		if err != nil {
			return "", err
		}
		if n > MaxDecoded-total {
			return "", fmt.Errorf("position %d : %w", i, ErrTooLarge)
		}
		total += n
		b.WriteString(strings.Repeat(string(runes[j+1]), n))
		i = j + 2
	}
	return b.String(), nil
}
```

```go
// Fichier : rle/rle_test.go
package rle

import (
	"testing"
	"unicode/utf8"
)

func TestRoundTrip(t *testing.T) {
	for _, s := range []string{"", "a", "aaab", "été", "abcabc"} {
		got, err := Decode(Encode(s))
		if err != nil || got != s {
			t.Errorf("Decode(Encode(%q)) = %q, %v", s, got, err)
		}
	}
}

func FuzzRoundTrip(f *testing.F) {
	for _, s := range []string{"", "a", "aaab", "été"} {
		f.Add(s)
	}
	f.Fuzz(func(t *testing.T, s string) {
		if !utf8.ValidString(s) {
			t.Skip("contrat : Encode n'accepte que de l'UTF-8 valide")
		}
		enc := Encode(s)
		got, err := Decode(enc)
		if err != nil {
			t.Fatalf("Decode(Encode(%q)) : erreur %v (encodé : %q)", s, err, enc)
		}
		if got != s {
			t.Fatalf("Decode(Encode(%q)) = %q (encodé : %q)", s, got, enc)
		}
	})
}

// FuzzDecode : Decode reçoit des données quelconques ; il ne doit jamais paniquer.
func FuzzDecode(f *testing.F) {
	f.Add("3:a1:b")
	f.Add("")
	f.Fuzz(func(t *testing.T, s string) {
		Decode(s) // une erreur est acceptable, une panique non
	})
}
```

Après correction, 25 s de fuzzing sur chaque cible ne trouvent plus rien, et `go test ./rle`
rejoue à chaque exécution les trois entrées enregistrées dans `testdata/fuzz/` :

```
testdata/fuzz/FuzzDecode/1c26b68885d4f04c        string("111111111111111:1")
testdata/fuzz/FuzzRoundTrip/771e938e4458e983     string("0")
testdata/fuzz/FuzzRoundTrip/c600bf7f580fb7c0     string("\xfb")
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `TestRoundTrip` | Les cas pensés à la main. Tous passaient avec la première version. |
| `f.Add(…)` | Le corpus de départ : des entrées **valides et variées**, pour que le moteur explore à partir de vraies formes. |
| `t.Skip` sur l'UTF-8 invalide | Le contrat, décidé après le bug n° 2, est écrit **dans** la cible. |
| `FuzzDecode` sans vérification | « Ne pas paniquer, ne pas exploser » : la propriété la moins exigeante, et elle a trouvé le bug le plus grave. |
| `MaxDecoded` et `ErrTooLarge` | Une limite **exportée** : l'appelant la connaît et peut tester l'erreur. |
| `n > MaxDecoded-total` | Et non `total+n > MaxDecoded` : avec un `n` immense, `total+n` pourrait déborder (N1 L3). |
| `testdata/fuzz/` commité | Chaque bug trouvé devient un test permanent. |

## Erreurs fréquentes

1. **Ne jamais lancer `-fuzz`** : une cible exécutée seulement sur son corpus ne cherche rien.
2. **Un corpus de départ vide ou pauvre** : le moteur part de rien.
3. **Une cible non déterministe** (heure, aléatoire, état global) : les échecs ne se rejouent pas.
4. **Oublier de commiter `testdata/fuzz/`** : le bug peut revenir.
5. **Corriger la cible au lieu du code** quand l'échec dérange.
6. **Fuzzer avec une vérification trop faible** (`_ = f(x)`) en croyant tester un aller-retour.
7. **Ignorer un échec « bizarre »** (processus tué, délai dépassé) : c'est souvent le plus grave.

La même fonction fausse, deux cibles : la première ne vérifie rien et réussit, la seconde trouve le bug.

#### Programme complet

```go
// Fichier : csv.go
package csv

import "strings"

// Join et Split devraient être inverses l'une de l'autre.
func Join(fields []string) string { return strings.Join(fields, ",") } // aucune protection des virgules
func Split(line string) []string  { return strings.Split(line, ",") }
```

```go
// Fichier : csv_test.go
package csv

import (
	"slices"
	"testing"
)

func FuzzWeak(f *testing.F) { // 6. vérification trop faible
	f.Add("a", "b")
	f.Fuzz(func(t *testing.T, a, b string) {
		_ = Split(Join([]string{a, b}))
	})
}

func FuzzStrong(f *testing.F) {
	f.Add("a", "b")
	f.Fuzz(func(t *testing.T, a, b string) {
		in := []string{a, b}
		if got := Split(Join(in)); !slices.Equal(got, in) {
			t.Fatalf("Split(Join(%q)) = %q", in, got)
		}
	})
}
```

Sortie :

```
$ go test -run '^$' -fuzz FuzzWeak -fuzztime 2s . | tail -2
PASS
ok  	exemple	2.207s
$ go test -run '^$' -fuzz FuzzStrong -fuzztime 20s . | grep 'csv_test'
        csv_test.go:20: Split(Join(["," "0"])) = ["" "" "0"]
```

## Bonnes pratiques Go

- Une cible « ne panique pas » pour **chaque** fonction qui analyse une entrée externe.
- Une cible d'aller-retour pour chaque paire encodeur/décodeur.
- Des limites explicites (taille, profondeur, nombre d'éléments) sur tout décodeur.
- `go test ./...` en CI (rejoue le corpus) ; des séances de fuzzing régulières, plus longues, à part.
- Décider et documenter le contrat sur les entrées étranges.

#### Programme complet

```go
// Fichier : pairs.go
// Package pairs lit des paires « clé=valeur;clé=valeur ».
package pairs

import (
	"errors"
	"strings"
)

// MaxPairs borne le nombre de paires acceptées.
const MaxPairs = 100

var (
	ErrFormat = errors.New("paire sans « = »")
	ErrTooBig = errors.New("trop de paires")
)

type Pair struct{ Key, Value string }

func Parse(s string) ([]Pair, error) {
	if s == "" {
		return nil, nil
	}
	if strings.Count(s, ";") >= MaxPairs { // la limite avant l'allocation
		return nil, ErrTooBig
	}
	var out []Pair
	for part := range strings.SplitSeq(s, ";") {
		k, v, ok := strings.Cut(part, "=")
		if !ok {
			return nil, ErrFormat
		}
		out = append(out, Pair{k, v})
	}
	return out, nil
}

func Format(ps []Pair) string {
	var b strings.Builder
	for i, p := range ps {
		if i > 0 {
			b.WriteByte(';')
		}
		b.WriteString(p.Key + "=" + p.Value)
	}
	return b.String()
}
```

```go
// Fichier : pairs_test.go
package pairs

import (
	"strings"
	"testing"
)

func FuzzParse(f *testing.F) {
	for _, s := range []string{"a=1;b=2", "", "=", "a==b", "sans", strings.Repeat("a=1;", 200)} {
		f.Add(s) // valides, limites et invalides
	}
	f.Fuzz(func(t *testing.T, s string) {
		ps, err := Parse(s) // 1. ne panique pas
		if err != nil {
			return
		}
		if len(ps) > MaxPairs { // 2. la limite tient
			t.Fatalf("%d paires acceptées", len(ps))
		}
		if got := Format(ps); got != s { // 3. aller-retour
			t.Fatalf("Format(Parse(%q)) = %q", s, got)
		}
	})
}
```

Sortie :

```
$ go test -count=1 .
ok  	exemple	0.005s
$ go test -run '^$' -fuzz FuzzParse -fuzztime 2s . | grep -v elapsed
PASS
ok  	exemple	2.297s
```

## Ce que je dois retenir

- `func FuzzXxx(f *testing.F)`, `f.Add` (corpus), `f.Fuzz(func(t *testing.T, …))`.
- `go test` rejoue le corpus ; `go test -fuzz FuzzXxx -fuzztime 30s` cherche.
- On vérifie des **propriétés** : pas de panique, aller-retour, idempotence, équivalence, invariants.
- Entrée fautive minimisée et enregistrée dans `testdata/fuzz/` : à commiter.
- Le fuzzing révèle aussi les **contrats non décidés**.
- Tout décodeur d'entrée externe a besoin d'une limite de taille.

---

➡️ [Exercices](exercices.md)
