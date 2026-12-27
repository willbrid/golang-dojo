# Leçon 5 — Readers et Writers

> `io.Reader` et `io.Writer` sont deux interfaces d'**une** méthode chacune (niveau 2, leçon 4).
> Presque tout ce qui produit ou consomme des octets en Go les implémente : fichiers, sockets,
> requêtes HTTP, compresseurs, chiffreurs, hachages, buffers en mémoire. Les maîtriser, c'est
> pouvoir brancher n'importe quoi sur n'importe quoi — et c'est la condition pour comprendre
> JSON, fichiers et HTTP dans les leçons suivantes.

## Objectifs

1. Connaître le **contrat** exact de `Read` et de `Write`, avec ses cas surprenants.
2. Copier, limiter, dupliquer et combiner des flux avec le paquet `io`.
3. Bufferiser avec `bufio`, et savoir quand il faut appeler `Flush`.
4. Écrire ses propres `Reader`/`Writer` décorateurs.

## Explication

### Le contrat de `Read`

```go
type Reader interface {
	Read(p []byte) (n int, err error)
}
```

`Read` remplit **au plus** `len(p)` octets de `p` et rend combien il en a mis. Le contrat
complet, à connaître mot pour mot :

1. `Read` peut rendre **moins** que `len(p)` octets **sans** que ce soit la fin : une socket
   rend ce qui est arrivé. Ne jamais supposer qu'un `Read` remplit le buffer.
2. À la fin du flux, `Read` rend `io.EOF`. **EOF n'est pas une erreur** : c'est le signal
   normal de fin.
3. `Read` peut rendre `n > 0` **et** une erreur (y compris `io.EOF`) en même temps. Il faut
   **traiter les `n` octets d'abord**, puis regarder l'erreur.

D'où la boucle canonique — que l'on n'écrit presque jamais soi-même, parce que `io` le fait :

```go
buf := make([]byte, 4096)
for {
	n, err := r.Read(buf)
	process(buf[:n])          // D'ABORD les octets, même si err != nil
	if err == io.EOF {
		break
	}
	if err != nil {
		return err
	}
}
```

`slowReader` rend trois octets à la fois et donne `io.EOF` **avec** les derniers : un `Reader`
parfaitement légal, qui piège les boucles mal écrites.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
)

type slowReader struct{ data string }

func (s *slowReader) Read(p []byte) (int, error) {
	n := copy(p[:min(3, len(p))], s.data)
	s.data = s.data[n:]
	if s.data == "" {
		return n, io.EOF // des octets ET la fin
	}
	return n, nil
}

func readAll(r io.Reader) (string, error) {
	var out []byte
	buf := make([]byte, 8)
	for {
		n, err := r.Read(buf)
		out = append(out, buf[:n]...) // d'abord les octets
		if err == io.EOF {
			return string(out), nil
		}
		if err != nil {
			return string(out), err
		}
	}
}

// readBad regarde l'erreur en premier : les derniers octets sont perdus.
func readBad(r io.Reader) string {
	var out []byte
	buf := make([]byte, 8)
	for {
		n, err := r.Read(buf)
		if err != nil {
			return string(out)
		}
		out = append(out, buf[:n]...)
	}
}

func main() {
	buf := make([]byte, 8)
	n, err := (&slowReader{"bonjour"}).Read(buf)
	fmt.Println(n, err) // moins que demandé, sans être la fin

	fmt.Println(readAll(&slowReader{"bonjour"}))
	fmt.Println(readBad(&slowReader{"bonjour"}))
}
```

Sortie :

```
3 <nil>
bonjour <nil>
bonjou
```

### Le contrat de `Write`

```go
type Writer interface {
	Write(p []byte) (n int, err error)
}
```

`Write` doit écrire **tous** les octets ou rendre une erreur : `n < len(p)` implique
`err != nil`. Et il ne doit **pas** modifier ni conserver `p` — l'appelant peut réutiliser son
buffer aussitôt.

Conséquence pratique : **toujours vérifier l'erreur de `Write`**, et surtout celle du dernier
`Write`/`Flush`/`Close` — c'est souvent là qu'un disque plein se révèle.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"io"
)

var errFull = errors.New("disque plein")

// quota accepte n octets, puis échoue en disant combien il en a pris.
type quota struct{ left int }

func (q *quota) Write(p []byte) (int, error) {
	n := min(len(p), q.left)
	q.left -= n
	if n < len(p) {
		return n, errFull // n < len(p) IMPOSE une erreur
	}
	return n, nil
}

// keeper viole le contrat : il garde p au lieu de le copier.
type keeper struct{ lines [][]byte }

func (k *keeper) Write(p []byte) (int, error) {
	k.lines = append(k.lines, p)
	return len(p), nil
}

func main() {
	q := &quota{left: 8}
	for _, s := range []string{"bonjour", "monde"} {
		n, err := io.WriteString(q, s)
		fmt.Println(n, err, errors.Is(err, errFull))
	}

	k := &keeper{}
	buf := make([]byte, 2)
	for _, s := range []string{"un", "de", "tr"} {
		copy(buf, s)
		k.Write(buf) // l'appelant réutilise son tampon : c'est permis
	}
	fmt.Printf("%s\n", k.lines) // trois fois le dernier contenu
}
```

Sortie :

```
7 <nil> false
1 disque plein true
[tr tr tr]
```

### Les outils du paquet `io`

| Fonction | Rôle |
|---|---|
| `io.Copy(dst, src)` | copie jusqu'à EOF, rend le nombre d'octets ; EOF n'est **pas** rendu comme erreur |
| `io.CopyN(dst, src, n)` | copie exactement `n` octets |
| `io.ReadAll(r)` | lit tout en mémoire — **à éviter** sur des données non bornées |
| `io.ReadFull(r, buf)` | remplit **tout** `buf`, ou erreur : `io.EOF` si rien n'a été lu, `io.ErrUnexpectedEOF` si le flux s'arrête en cours de route |
| `io.LimitReader(r, n)` | un `Reader` qui s'arrête après `n` octets |
| `io.TeeReader(r, w)` | ce qui est lu de `r` est **aussi** écrit dans `w` |
| `io.MultiWriter(w1, w2…)` | un `Writer` qui écrit dans tous |
| `io.MultiReader(r1, r2…)` | un `Reader` qui enchaîne les flux |
| `io.Pipe()` | relie un `Writer` à un `Reader` (entre deux goroutines, niveau 6) |
| `io.Discard` | un `Writer` qui jette tout |

`io.ReadAll` est la fonction la plus dangereuse de la liste : sur un corps de requête HTTP ou
un fichier fourni par un utilisateur, elle laisse un attaquant **remplir la mémoire**. Toujours
la combiner avec `io.LimitReader` quand la source n'est pas maîtrisée.

#### Programme complet

```go
package main

import (
	"bytes"
	"errors"
	"fmt"
	"io"
	"strings"
)

func main() {
	src := func() io.Reader { return strings.NewReader("bonjour le monde") }
	var a, b bytes.Buffer

	n, err := io.Copy(&a, src())
	fmt.Println(n, err) // EOF n'est pas rendu comme erreur

	_, err = io.CopyN(io.Discard, src(), 99)
	fmt.Println("CopyN      :", err)

	head := make([]byte, 7)
	_, err = io.ReadFull(src(), head)
	fmt.Printf("ReadFull   : %s %v\n", head, err)
	_, err = io.ReadFull(strings.NewReader("abc"), head)
	fmt.Println("trop court :", err, errors.Is(err, io.ErrUnexpectedEOF))
	_, err = io.ReadFull(strings.NewReader(""), head)
	fmt.Println("vide       :", err)

	part, _ := io.ReadAll(io.LimitReader(src(), 10))
	fmt.Printf("Limit      : %q\n", part)

	var seen bytes.Buffer
	io.Copy(io.Discard, io.TeeReader(src(), &seen))
	fmt.Println("Tee        :", seen.String())

	a.Reset()
	io.WriteString(io.MultiWriter(&a, &b), "partout")
	fmt.Println("MultiWriter:", a.String(), b.String())

	all, _ := io.ReadAll(io.MultiReader(strings.NewReader("[début] "), src(), strings.NewReader(" [fin]")))
	fmt.Println("MultiReader:", string(all))
}
```

Sortie :

```
16 <nil>
CopyN      : EOF
ReadFull   : bonjour <nil>
trop court : unexpected EOF true
vide       : EOF
Limit      : "bonjour le"
Tee        : bonjour le monde
MultiWriter: partout partout
MultiReader: [début] bonjour le monde [fin]
```

### Composer : tout est un décorateur

Les fonctions de `io` (et de dizaines d'autres paquets) **prennent** un `Reader`/`Writer` et
en **rendent** un autre. On compose donc comme des tuyaux Unix :

```go
f, _ := os.Open("data.csv.gz")
gz, _ := gzip.NewReader(f)             // décompresse
h := sha256.New()                      // un hash.Hash est un io.Writer
r := io.TeeReader(io.LimitReader(gz, 100<<20), h)  // ≤ 100 Mio, hachés au passage
io.Copy(os.Stdout, r)
fmt.Printf("%x\n", h.Sum(nil))
```

Un seul passage sur les données, mémoire constante, quatre comportements combinés. Aucun des
paquets ne connaît les autres : ils ne partagent que les deux interfaces.

Le programme fabrique lui-même son fichier compressé en mémoire, puis le relit à travers la chaîne
complète.

#### Programme complet

```go
package main

import (
	"bytes"
	"compress/gzip"
	"crypto/sha256"
	"fmt"
	"io"
	"os"
	"strings"
)

func compress(text string) (*bytes.Buffer, error) {
	var buf bytes.Buffer
	zw := gzip.NewWriter(&buf)
	if _, err := io.WriteString(zw, text); err != nil {
		return nil, err
	}
	return &buf, zw.Close() // Close termine le flux gzip
}

func main() {
	text := strings.Repeat("nom;ville\nada;londres\n", 200)
	packed, err := compress(text)
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(len(text), "octets, compressés :", packed.Len() < 200)

	zr, err := gzip.NewReader(packed) // 1. décompresse
	if err != nil {
		fmt.Println(err)
		return
	}
	h := sha256.New()
	limited := io.LimitReader(zr, 22) // 2. borne la taille DÉCOMPRESSÉE
	r := io.TeeReader(limited, h)     // 3. hache au passage
	n, err := io.Copy(os.Stdout, r)   // 4. écrit
	fmt.Println(n, err)
	fmt.Printf("%x\n", h.Sum(nil)[:4])
	fmt.Printf("%x\n", sha256.Sum256([]byte(text[:22])))
}
```

Sortie :

```
4400 octets, compressés : true
nom;ville
ada;londres
22 <nil>
d7bad00b
d7bad00b1bff57da9f0f70609097236b30617faa41cf7f9114ccab011aa5206a
```

### Les buffers en mémoire

| Type | Rôle |
|---|---|
| `strings.NewReader(s)` | un `Reader` sur une chaîne (tests, constantes) |
| `bytes.NewReader(b)` | idem sur un `[]byte` |
| `bytes.Buffer` | à la fois `Reader` **et** `Writer` : on écrit dedans, on relit ensuite |
| `strings.Builder` | `Writer` seulement, pour produire une `string` |

Leur zéro-valeur est prête à l'emploi : `var buf bytes.Buffer`. Et `*bytes.Buffer` (pas
`bytes.Buffer`) implémente `io.Writer` : on passe `&buf`.

#### Programme complet

```go
package main

import (
	"bytes"
	"fmt"
	"io"
	"strings"
)

func greet(w io.Writer) { fmt.Fprint(w, "bonjour") }

func main() {
	var buf bytes.Buffer // zéro-valeur prête
	greet(&buf)
	// greet(buf) // ERREUR : bytes.Buffer does not implement io.Writer (method Write has pointer receiver)

	// Buffer : ce qu'on lit est consommé.
	p := make([]byte, 3)
	n, _ := buf.Read(p)
	fmt.Printf("%q reste %q (%d)\n", p[:n], buf.String(), buf.Len())
	buf.WriteString(" !")
	fmt.Println(buf.String())

	var sb strings.Builder // écriture seule
	greet(&sb)
	fmt.Println(sb.String())
	// io.ReadAll(&sb) // ERREUR : *strings.Builder does not implement io.Reader (missing method Read)

	// strings.Reader : lecture, et retour en arrière avec Seek.
	r := strings.NewReader("abc")
	first, _ := io.ReadAll(r)
	second, _ := io.ReadAll(r)
	r.Seek(0, io.SeekStart)
	third, _ := io.ReadAll(r)
	fmt.Printf("%q %q %q\n", first, second, third)
}
```

Sortie :

```
"bon" reste "jour" (4)
jour !
bonjour
"abc" "" "abc"
```

### `bufio` : bufferiser

Chaque `Read` ou `Write` sur un fichier ou une socket est un **appel système**, coûteux
(quelques centaines de nanosecondes à quelques microsecondes). Écrire un fichier octet par
octet, c'est un appel système par octet.

`bufio.Writer` accumule les écritures en mémoire (4 Kio par défaut) et ne fait un appel
système que quand le buffer est plein. Le prix : **il faut appeler `Flush`** à la fin, sinon
les derniers octets restent en mémoire et sont perdus.

```go
w := bufio.NewWriter(f)
defer w.Flush()   // ⚠️ ignore l'erreur : acceptable pour un essai, pas en production
```

En production, on vérifie l'erreur du `Flush` (voir l'exemple).

`bufio.Reader` fait l'inverse en lecture et ajoute `ReadString('\n')`, `ReadRune`, `Peek`.
`bufio.Scanner` (déjà vu) découpe en lignes, mots ou jetons personnalisés, avec sa limite de
64 Kio par jeton (`sc.Buffer` pour l'augmenter).

`counter` compte les appels qui atteindraient le système.

#### Programme complet

```go
package main

import (
	"bufio"
	"fmt"
	"io"
	"strings"
)

type counter struct{ calls, bytes int }

func (c *counter) Write(p []byte) (int, error) {
	c.calls++
	c.bytes += len(p)
	return len(p), nil
}

func main() {
	var direct, buffered counter
	bw := bufio.NewWriter(&buffered)
	for range 1000 {
		io.WriteString(&direct, "0123456789")
		bw.WriteString("0123456789")
	}
	fmt.Printf("direct : %+v\n", direct)
	fmt.Printf("avant Flush : %+v, en attente : %d\n", buffered, bw.Buffered())
	if err := bw.Flush(); err != nil {
		fmt.Println(err)
	}
	fmt.Printf("après Flush : %+v\n", buffered)

	br := bufio.NewReader(strings.NewReader("clé: é\nreste"))
	peek, _ := br.Peek(3) // regarde sans consommer
	line, _ := br.ReadString('\n')
	fmt.Printf("%q %q\n", peek, line)
	r, size, _ := br.ReadRune()
	fmt.Println(string(r), size)

	// Une ligne plus longue que la limite du Scanner.
	long := strings.Repeat("x", 70_000)
	sc := bufio.NewScanner(strings.NewReader(long))
	fmt.Println(sc.Scan(), sc.Err())
	sc = bufio.NewScanner(strings.NewReader(long))
	sc.Buffer(nil, 1<<20)
	fmt.Println(sc.Scan(), len(sc.Text()))
}
```

Sortie :

```
direct : {calls:1000 bytes:10000}
avant Flush : {calls:2 bytes:8192}, en attente : 1808
après Flush : {calls:3 bytes:10000}
"cl\xc3" "clé: é\n"
r 1
false bufio.Scanner: token too long
true 70000
```

### `Closer` et les interfaces composées

`io.Closer` (`Close() error`) se combine aux autres : `io.ReadCloser`, `io.WriteCloser`,
`io.ReadWriteCloser`. Règle : **celui qui ouvre ferme**. Une fonction qui reçoit un
`io.Reader` ne le ferme pas — elle ne sait même pas s'il peut l'être.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"strings"
)

// source est un ReadCloser qui signale sa fermeture.
type source struct{ io.Reader }

func (source) Close() error { fmt.Println("  fermée"); return nil }

func open() io.ReadCloser { return source{strings.NewReader("données")} }

// size reçoit un Reader : elle lit, elle ne ferme pas.
func size(r io.Reader) (int64, error) { return io.Copy(io.Discard, r) }

func run() error {
	src := open()
	defer src.Close() // celui qui ouvre ferme

	n, err := size(src)
	fmt.Println("  lus :", n)
	return err
}

func main() {
	fmt.Println("run")
	fmt.Println(run())

	// Donner un Close sans effet à un simple Reader.
	rc := io.NopCloser(strings.NewReader("x"))
	fmt.Println(rc.Close())

	var _ io.ReadWriteCloser // = Reader + Writer + Closer
}
```

Sortie :

```
run
  lus : 8
  fermée
<nil>
<nil>
```

### Interfaces optionnelles

`io.Copy` vérifie si `src` implémente `io.WriterTo` ou si `dst` implémente `io.ReaderFrom`,
et délègue alors la copie. C'est le patron des **interfaces optionnelles** (défi de N2 L4) :
copier un fichier vers une socket peut ainsi utiliser `sendfile` côté noyau, sans passer les
octets par le programme. On en profite gratuitement en utilisant `io.Copy` plutôt qu'une
boucle à la main.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"os"
	"strings"
)

// fast implémente WriterTo : io.Copy lui délègue toute la copie.
type fast struct{ s string }

func (f *fast) Read(p []byte) (int, error) {
	fmt.Println("  Read")
	return strings.NewReader(f.s).Read(p)
}

func (f *fast) WriteTo(w io.Writer) (int64, error) {
	fmt.Println("  WriteTo")
	n, err := io.WriteString(w, f.s)
	return int64(n), err
}

// plain ne montre QUE Read : le décorateur masque WriteTo.
type plain struct{ r io.Reader }

func (p plain) Read(b []byte) (int, error) {
	n, err := p.r.Read(b)
	if err == nil {
		err = io.EOF // un seul tour suffit à la démonstration
	}
	return n, err
}

func main() {
	n, err := io.Copy(io.Discard, &fast{"abc"})
	fmt.Println(n, err)
	n, err = io.Copy(struct{ io.Writer }{io.Discard}, plain{&fast{"abc"}})
	fmt.Println(n, err)

	var r io.Reader = os.Stdin
	_, hasWriterTo := r.(io.WriterTo)
	var w io.Writer = os.Stdout
	_, hasReaderFrom := w.(io.ReaderFrom)
	fmt.Println("*os.File :", hasWriterTo, hasReaderFrom)
}
```

Sortie :

```
  WriteTo
3 <nil>
  Read
3 <nil>
*os.File : true true
```

## Exemple

```go
package main

import (
	"bufio"
	"bytes"
	"crypto/sha256"
	"errors"
	"fmt"
	"io"
	"os"
	"strings"
)

// countingWriter est un décorateur : il compte les octets et les lignes
// qui le traversent, puis délègue au Writer enveloppé.
type countingWriter struct {
	w            io.Writer
	bytes, lines int
}

func (c *countingWriter) Write(p []byte) (int, error) {
	n, err := c.w.Write(p)
	c.bytes += n
	c.lines += bytes.Count(p[:n], []byte("\n"))
	return n, err
}

// upperReader transforme en majuscules ASCII ce qu'il lit.
type upperReader struct{ r io.Reader }

func (u upperReader) Read(p []byte) (int, error) {
	n, err := u.r.Read(p)
	for i := range p[:n] {
		if 'a' <= p[i] && p[i] <= 'z' {
			p[i] -= 'a' - 'A'
		}
	}
	return n, err // n octets valides ET éventuellement io.EOF : on transmet les deux
}

// process copie src vers dst en majuscules, au plus max octets,
// et rend l'empreinte SHA-256 de ce qui a été LU.
func process(dst io.Writer, src io.Reader, max int64) ([]byte, error) {
	h := sha256.New()
	r := upperReader{io.TeeReader(io.LimitReader(src, max), h)}

	bw := bufio.NewWriter(dst)
	if _, err := io.Copy(bw, r); err != nil {
		return nil, fmt.Errorf("copie : %w", err)
	}
	if err := bw.Flush(); err != nil { // l'erreur d'écriture finale se révèle souvent ICI
		return nil, fmt.Errorf("vidage : %w", err)
	}
	return h.Sum(nil), nil
}

// failAfter simule un disque qui se remplit après n octets.
type failAfter struct{ n int }

func (f *failAfter) Write(p []byte) (int, error) {
	if len(p) > f.n {
		w := f.n
		f.n = 0
		return w, errors.New("plus de place sur le périphérique")
	}
	f.n -= len(p)
	return len(p), nil
}

func main() {
	text := "bonjour\nle monde\nde go\n"

	cw := &countingWriter{w: os.Stdout}
	sum, err := process(cw, strings.NewReader(text), 1<<20)
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Printf("%d octets, %d lignes, sha256=%x…\n", cw.bytes, cw.lines, sum[:4])

	// Limite : seuls 10 octets passent.
	var buf bytes.Buffer
	process(&buf, strings.NewReader(text), 10)
	fmt.Printf("%q\n", buf.String())

	// Disque plein : l'erreur ne sort qu'au Flush, parce que bufio a tout gardé en mémoire.
	_, err = process(&failAfter{n: 5}, strings.NewReader(text), 1<<20)
	fmt.Println("erreur :", err)
}
```

Sortie :

```
BONJOUR
LE MONDE
DE GO
23 octets, 3 lignes, sha256=0ae119f9…
"BONJOUR\nLE"
erreur : vidage : plus de place sur le périphérique
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `countingWriter` | Un `Writer` qui en enveloppe un autre : le patron décorateur de N2 L5, appliqué aux flux. Il compte `p[:n]`, pas `p` : seulement ce qui a vraiment été écrit. |
| `upperReader.Read` | Transforme `p[:n]` **avant** de regarder l'erreur, et rend `n` et `err` ensemble : le contrat de `Read` respecté. |
| Ordre des décorateurs | `LimitReader` → `TeeReader` → `upperReader` : le hash porte sur le texte **original** limité. Inverser `Tee` et `upper` hacherait le texte en majuscules. |
| `io.Copy(bw, r)` | Pas de boucle à la main ; EOF n'est pas une erreur pour `Copy`. |
| `bw.Flush()` vérifié | Avec `failAfter`, `Copy` **réussit** (tout tient dans le buffer de 4 Kio) ; c'est `Flush` qui échoue. Un `defer bw.Flush()` aurait avalé l'erreur. |
| `process(&buf, …)` | `&buf` : c'est `*bytes.Buffer` qui implémente `io.Writer`. |
| `"BONJOUR\nLE"` | 10 octets exactement : `LimitReader` coupe au milieu d'une ligne, sans état d'âme. |

## Erreurs fréquentes

1. **Supposer qu'un `Read` remplit le buffer.**
2. **Traiter EOF comme une erreur**, ou **ignorer les `n` octets** rendus avec une erreur.
3. **`io.ReadAll` sur une source non bornée.**
4. **Oublier `Flush`**, ou le mettre en `defer` sans vérifier son erreur.
5. **Fermer un `Reader` reçu en paramètre.**
6. **Passer `buf` au lieu de `&buf`** pour un `bytes.Buffer`.
7. **Écrire une boucle `Read`/`Write` à la main** là où `io.Copy` suffit (et se prive des
   optimisations `WriterTo`/`ReaderFrom`).
8. **Conserver le slice `p`** dans un `Write` personnalisé : l'appelant va le réutiliser.

#### Programme complet

```go
package main

import (
	"bufio"
	"bytes"
	"errors"
	"fmt"
	"io"
	"strings"
	"testing/iotest"
)

type full struct{}

func (full) Write([]byte) (int, error) { return 0, errors.New("disque plein") }

// saveBad avale l'erreur de Flush : elle annonce un succès.
func saveBad(w io.Writer, s string) error {
	bw := bufio.NewWriter(w)
	defer bw.Flush()
	_, err := bw.WriteString(s)
	return err
}

func save(w io.Writer, s string) error {
	bw := bufio.NewWriter(w)
	if _, err := bw.WriteString(s); err != nil {
		return err
	}
	return bw.Flush()
}

func main() {
	// 1. Un Read ne remplit pas le tampon. iotest.OneByteReader rend un octet à la fois.
	buf := make([]byte, 4)
	n, _ := iotest.OneByteReader(strings.NewReader("abcd")).Read(buf)
	m, _ := io.ReadFull(iotest.OneByteReader(strings.NewReader("abcd")), buf)
	fmt.Println(n, m)

	// 3. ReadAll sans borne sur une source infinie remplirait la mémoire.
	data, _ := io.ReadAll(io.LimitReader(zeros{}, 1000))
	fmt.Println(len(data))

	// 4. Flush oublié ou ignoré.
	fmt.Println("saveBad :", saveBad(full{}, "x"))
	fmt.Println("save    :", save(full{}, "x"))
	var out bytes.Buffer
	bufio.NewWriter(&out).WriteString("perdu")
	fmt.Println(out.Len())
}

type zeros struct{}

func (zeros) Read(p []byte) (int, error) { clear(p); return len(p), nil }
```

Sortie :

```
1 4
1000
saveBad : <nil>
save    : disque plein
0
```

## Bonnes pratiques Go

- Accepter `io.Reader`/`io.Writer` plutôt que des chemins de fichier ou des `[]byte`.
- `io.Copy` pour copier, `io.LimitReader` pour borner, `TeeReader`/`MultiWriter` pour dupliquer.
- `bufio` pour les écritures nombreuses et petites ; `Flush` explicite et vérifié.
- `strings.NewReader` et `bytes.Buffer` pour tester sans fichier.
- Celui qui ouvre ferme.
- Écrire un décorateur plutôt que de modifier le code qui lit ou écrit.

#### Programme complet

```go
package main

import (
	"bufio"
	"bytes"
	"errors"
	"fmt"
	"io"
	"strings"
)

var errTooLong = errors.New("entrée trop longue")

// Number numérote les lignes de src dans dst, sans lire plus de max octets.
// Elle ne connaît ni fichier ni réseau : deux interfaces suffisent.
func Number(dst io.Writer, src io.Reader, max int64) (lines int, err error) {
	limited := &io.LimitedReader{R: src, N: max + 1}
	sc := bufio.NewScanner(limited)
	bw := bufio.NewWriter(dst)
	for sc.Scan() {
		lines++
		fmt.Fprintf(bw, "%3d  %s\n", lines, sc.Text())
	}
	if err := sc.Err(); err != nil {
		return lines, fmt.Errorf("lecture : %w", err)
	}
	if limited.N == 0 {
		return lines, errTooLong
	}
	if err := bw.Flush(); err != nil { // retient aussi l'erreur des Fprintf
		return lines, fmt.Errorf("écriture : %w", err)
	}
	return lines, nil
}

func main() {
	var out bytes.Buffer // pas de fichier : facile à tester
	n, err := Number(&out, strings.NewReader("un\ndeux\ntrois"), 100)
	fmt.Print(out.String())
	fmt.Println(n, err)

	_, err = Number(io.Discard, strings.NewReader("un\ndeux\ntrois"), 5)
	fmt.Println(err, errors.Is(err, errTooLong))
}
```

Sortie :

```
  1  un
  2  deux
  3  trois
3 <nil>
entrée trop longue true
```

## Ce que je dois retenir

- `Read` : peut rendre moins que demandé ; `io.EOF` est la fin normale ; traiter `n` **avant** `err`.
- `Write` : tout ou erreur ; ne pas garder `p`.
- `io.Copy`, `LimitReader`, `TeeReader`, `MultiWriter`, `ReadFull`.
- `io.ReadAll` uniquement sur des sources bornées.
- `bufio.Writer` → `Flush`, et son erreur.
- Les flux se **composent** : chaque paquet ne connaît que les deux interfaces.

---

🧵 **Fil rouge :** un `bytes.Buffer` contient un slice ; un `Write` qui garde `p` crée un partage invisible. Une ligne de plus pour *[Copié ou partagé ?](../../ressources/copie-ou-partage.md)*.

➡️ [Exercices](exercices.md)
