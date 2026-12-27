# Leçon 7 — Fichiers et systèmes de fichiers

> Lire un fichier tient en une ligne. L'**écrire de façon sûre** — sans laisser un fichier à
> moitié écrit si le programme s'arrête, sans perdre l'erreur d'un disque plein, sans laisser
> un utilisateur lire `../../etc/passwd` — demande de connaître une dizaine de règles. C'est
> l'objet de cette leçon, qui s'appuie entièrement sur `io.Reader`/`io.Writer` (leçon 5).

## Objectifs

1. Ouvrir, lire, écrire et fermer des fichiers, en traitant **toutes** les erreurs.
2. Écrire de façon **atomique** (fichier temporaire + renommage).
3. Manipuler les chemins avec `path/filepath`, et se protéger de la traversée de répertoire avec `os.Root`.
4. Parcourir une arborescence, et abstraire le système de fichiers avec `io/fs`.
5. Embarquer des fichiers dans le binaire avec `//go:embed`.

## Explication

### Les fonctions d'un coup

```go
data, err := os.ReadFile("config.json")             // tout le fichier en mémoire
err = os.WriteFile("out.txt", data, 0o644)          // crée ou TRONQUE, puis écrit
entries, err := os.ReadDir(".")                     // triées par nom
```

Pratiques pour de petits fichiers dont la taille est maîtrisée. Pour un fichier de taille
inconnue, on ouvre et on traite en flux (leçon 5).

`0o644` est la **permission** Unix en octal (préfixe `0o`, Go 1.13) : lecture-écriture pour le
propriétaire, lecture pour les autres. `0o600` pour un fichier qui contient un secret.

Les programmes de cette leçon travaillent dans un répertoire temporaire, supprimé à la fin.

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"path/filepath"
)

func run() error {
	dir, err := os.MkdirTemp("", "demo-*")
	if err != nil {
		return err
	}
	defer os.RemoveAll(dir)

	name := filepath.Join(dir, "notes.txt")
	if err := os.WriteFile(name, []byte("première version, longue\n"), 0o644); err != nil {
		return err
	}
	if err := os.WriteFile(name, []byte("courte\n"), 0o600); err != nil { // tronque d'abord
		return err
	}
	data, err := os.ReadFile(name)
	if err != nil {
		return err
	}
	fmt.Printf("%q\n", data)

	info, err := os.Stat(name)
	if err != nil {
		return err
	}
	// La permission ne sert qu'à la CRÉATION : 0o600 n'a rien changé.
	fmt.Println(info.Name(), info.Size(), info.Mode())

	if err := os.Mkdir(filepath.Join(dir, "archives"), 0o755); err != nil {
		return err
	}
	entries, err := os.ReadDir(dir)
	for _, e := range entries {
		fmt.Println(e.Name(), e.IsDir())
	}
	return err
}

func main() {
	if err := run(); err != nil {
		fmt.Println(err)
	}
}
```

Sortie :

```
"courte\n"
notes.txt 7 -rw-r--r--
archives true
notes.txt false
```

### Ouvrir

| Fonction | Usage |
|---|---|
| `os.Open(name)` | lecture seule |
| `os.Create(name)` | écriture, **crée ou tronque** (perm. 0o666 avant umask) |
| `os.OpenFile(name, flags, perm)` | tout le reste : `os.O_APPEND`, `os.O_CREATE`, `os.O_EXCL`… |

```go
f, err := os.OpenFile("app.log", os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0o644)
```

`os.O_EXCL` avec `O_CREATE` échoue si le fichier existe : la seule façon **sûre** de créer un
fichier « seulement s'il n'existe pas » (tester d'abord avec `os.Stat` puis créer laisse une
fenêtre où un autre processus peut le créer entre les deux).

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"io/fs"
	"os"
	"path/filepath"
)

// appendLine ouvre en ajout : jamais de troncature.
func appendLine(name, line string) error {
	f, err := os.OpenFile(name, os.O_APPEND|os.O_CREATE|os.O_WRONLY, 0o644)
	if err != nil {
		return err
	}
	if _, err := fmt.Fprintln(f, line); err != nil {
		f.Close()
		return err
	}
	return f.Close()
}

// createNew échoue si le fichier existe déjà.
func createNew(name string) error {
	f, err := os.OpenFile(name, os.O_CREATE|os.O_EXCL|os.O_WRONLY, 0o644)
	if err != nil {
		return err
	}
	return f.Close()
}

func main() {
	dir, err := os.MkdirTemp("", "demo-*")
	if err != nil {
		fmt.Println(err)
		return
	}
	defer os.RemoveAll(dir)
	log := filepath.Join(dir, "app.log")

	fmt.Println(appendLine(log, "un"), appendLine(log, "deux"))
	b, _ := os.ReadFile(log)
	fmt.Printf("%q\n", b)

	fmt.Println(errors.Is(createNew(log), fs.ErrExist), createNew(filepath.Join(dir, "neuf")))

	f, err := os.Open(log) // lecture seule
	if err != nil {
		fmt.Println(err)
		return
	}
	defer f.Close()
	_, err = f.WriteString("x")
	fmt.Println(err != nil)

	c, err := os.Create(log) // tronque !
	if err != nil {
		fmt.Println(err)
		return
	}
	defer c.Close()
	info, _ := c.Stat()
	fmt.Println(info.Size())
}
```

Sortie :

```
<nil> <nil>
"un\ndeux\n"
true <nil>
true
0
```

### Fermer : lecture et écriture ne se traitent pas pareil

En **lecture**, l'erreur de `Close` n'apporte rien : `defer f.Close()` suffit.

En **écriture**, c'est différent : le système peut différer l'écriture réelle, et un disque plein
ou une erreur réseau (NFS) peut n'apparaître **qu'au `Close`**. Ignorer cette erreur, c'est
annoncer « sauvegardé » pour un fichier tronqué. Le patron :

```go
func save(name string, data []byte) (err error) {
	f, err := os.Create(name)
	if err != nil {
		return err
	}
	defer func() {
		if cerr := f.Close(); cerr != nil && err == nil {
			err = cerr   // résultat nommé : niveau 2, leçon 7
		}
	}()
	_, err = f.Write(data)
	return err
}
```

`flaky` simule un support dont la panne n'apparaît qu'à la fermeture.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"io"
	"os"
	"path/filepath"
)

type flaky struct{ io.Writer }

func (flaky) Close() error { return errors.New("close : plus d'espace disque") }

func saveBad(w io.WriteCloser, data string) error {
	defer w.Close() // erreur perdue
	_, err := io.WriteString(w, data)
	return err
}

func save(w io.WriteCloser, data string) (err error) {
	defer func() {
		if cerr := w.Close(); cerr != nil && err == nil {
			err = cerr
		}
	}()
	_, err = io.WriteString(w, data)
	return err
}

func main() {
	fmt.Println("saveBad :", saveBad(flaky{io.Discard}, "x"))
	fmt.Println("save    :", save(flaky{io.Discard}, "x"))

	name := filepath.Join(os.TempDir(), fmt.Sprintf("demo-%d.txt", os.Getpid()))
	f, err := os.Create(name)
	if err != nil {
		fmt.Println(err)
		return
	}
	defer os.Remove(name)
	fmt.Println("fichier :", save(f, "données"))
	fmt.Println("deux fois :", errors.Is(f.Close(), os.ErrClosed)) // déjà fermé

	// En lecture, defer f.Close() suffit.
	r, err := os.Open(name)
	if err != nil {
		fmt.Println(err)
		return
	}
	defer r.Close()
	b, err := io.ReadAll(r)
	fmt.Println(string(b), err)
}
```

Sortie :

```
saveBad : <nil>
save    : close : plus d'espace disque
fichier : <nil>
deux fois : true
données <nil>
```

### Écriture atomique

`os.WriteFile` **tronque** le fichier puis écrit. Si le programme s'arrête au milieu (panne,
`kill`, disque plein), le fichier reste **à moitié écrit** — et l'ancienne version est perdue.
Pour un fichier de configuration ou une base de tâches, c'est inacceptable.

La solution est universelle : écrire dans un fichier **temporaire du même répertoire**, puis le
**renommer** sur la destination.

```
1. os.CreateTemp(dir, ".tasks-*.tmp")
2. écrire, puis f.Sync() (forcer l'écriture physique), puis f.Close()
3. os.Rename(tmp, "tasks.json")
```

Sur un système POSIX, `rename` dans un même système de fichiers est **atomique** : un lecteur
voit soit l'ancien fichier entier, soit le nouveau entier, jamais un mélange. « Même répertoire »
est essentiel : un `rename` entre deux systèmes de fichiers (`/tmp` est souvent en mémoire)
échoue ou n'est plus atomique. En cas d'erreur, supprimer le temporaire.

Le programme interrompt volontairement les deux méthodes au milieu de l'écriture, et regarde ce qu'il
reste.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"os"
	"path/filepath"
)

var errCrash = errors.New("panne au milieu")

// inPlace tronque puis écrit : une panne laisse un fichier abîmé.
func inPlace(name, data string, crash bool) error {
	f, err := os.Create(name)
	if err != nil {
		return err
	}
	defer f.Close()
	if crash {
		f.WriteString(data[:len(data)/2])
		return errCrash
	}
	_, err = f.WriteString(data)
	return err
}

// atomic écrit à côté, puis renomme.
func atomic(name, data string, crash bool) (err error) {
	tmp, err := os.CreateTemp(filepath.Dir(name), ".tmp-*")
	if err != nil {
		return err
	}
	defer func() {
		if err != nil {
			os.Remove(tmp.Name())
		}
	}()
	if crash {
		tmp.WriteString(data[:len(data)/2])
		tmp.Close()
		return errCrash
	}
	if _, err = tmp.WriteString(data); err != nil {
		tmp.Close()
		return err
	}
	if err = tmp.Sync(); err != nil {
		tmp.Close()
		return err
	}
	if err = tmp.Close(); err != nil {
		return err
	}
	return os.Rename(tmp.Name(), name)
}

func main() {
	dir, err := os.MkdirTemp("", "demo-*")
	if err != nil {
		fmt.Println(err)
		return
	}
	defer os.RemoveAll(dir)

	for i, write := range []func(string, string, bool) error{inPlace, atomic} {
		name := filepath.Join(dir, fmt.Sprintf("tasks%d.json", i))
		fmt.Print(write(name, `["ancienne"]`, false), " | ", write(name, `["nouvelle"]`, true), " | ")
		b, _ := os.ReadFile(name)
		fmt.Printf("%s\n", b)
	}
	entries, _ := os.ReadDir(dir)
	fmt.Println(len(entries), "fichiers : aucun temporaire oublié")
}
```

Sortie :

```
<nil> | panne au milieu | ["nouv
<nil> | panne au milieu | ["ancienne"]
2 fichiers : aucun temporaire oublié
```

### Erreurs de fichiers

Les erreurs de `os` sont des `*fs.PathError` (opération, chemin, erreur sous-jacente) qui
enveloppent des sentinelles. On teste **avec `errors.Is`** (niveau 2, leçon 6) :

```go
_, err := os.Open("nope.txt")
errors.Is(err, fs.ErrNotExist)     // true
errors.Is(err, fs.ErrPermission)
errors.Is(err, fs.ErrExist)        // avec O_EXCL
```

`os.IsNotExist(err)` existe encore mais ne voit pas à travers un `%w` : préférer `errors.Is`.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"io/fs"
	"os"
)

func load(name string) ([]byte, error) {
	b, err := os.ReadFile(name)
	if err != nil {
		return nil, fmt.Errorf("configuration : %w", err)
	}
	return b, nil
}

func main() {
	_, err := load("absent.json")
	fmt.Println(err)
	fmt.Println(errors.Is(err, fs.ErrNotExist), os.IsNotExist(err)) // IsNotExist ne déballe pas %w

	// Le détail : opération, chemin, cause.
	if pe, ok := errors.AsType[*fs.PathError](err); ok { // Go 1.26 ; errors.As avant
		fmt.Printf("op=%s path=%s err=%v\n", pe.Op, pe.Path, pe.Err)
	}

	// Toutes les erreurs n'ont pas de sentinelle.
	_, err = os.ReadFile(".")
	fmt.Println(err, errors.Is(err, fs.ErrNotExist), errors.Is(err, fs.ErrPermission))

	// Le patron « absent = valeur par défaut ».
	b, err := load("absent.json")
	if errors.Is(err, fs.ErrNotExist) {
		b, err = []byte("{}"), nil
	}
	fmt.Println(string(b), err)
}
```

Sortie :

```
configuration : open absent.json: no such file or directory
true false
op=open path=absent.json err=no such file or directory
read .: is a directory false false
{} <nil>
```

### Chemins : `path/filepath`

| Fonction | Exemple | Résultat |
|---|---|---|
| `filepath.Join` | `Join("a", "../b", "/c")` | `b/c` — nettoie et utilise le bon séparateur |
| `filepath.Ext` | `Ext("x.tar.gz")` | `.gz` |
| `filepath.Base`, `Dir` | `Base("/a/b/")` | `b` |
| `filepath.Clean` | `Clean("a//b/./../c")` | `a/c` |
| `filepath.Abs`, `Rel` | | absolu, relatif |
| `filepath.IsLocal` (1.20) | `IsLocal("../x")` | `false` |

**Jamais** de concaténation avec `"/"` : le séparateur est `\` sous Windows. Le paquet `path`
(sans `file`) est pour les chemins **d'URL**, toujours en `/`.

#### Programme complet

```go
package main

import (
	"fmt"
	"path"
	"path/filepath"
	"strings"
)

func main() {
	fmt.Println(filepath.Join("a", "../b", "/c"), filepath.Join("base", "..", "..", "etc"))
	fmt.Println(filepath.Clean("a//b/./../c"))
	fmt.Println(filepath.Base("/a/b/"), filepath.Dir("/a/b/c.txt"), filepath.Ext("x.tar.gz"))

	name := "rapport.final.pdf"
	fmt.Println(strings.TrimSuffix(name, filepath.Ext(name))) // nom sans extension

	rel, err := filepath.Rel("/srv/app", "/srv/data/x.csv")
	fmt.Println(rel, err)

	for _, p := range []string{"docs/a.txt", "../x", "docs/../../x", "/etc/passwd", ""} {
		fmt.Printf("%-14q local : %t\n", p, filepath.IsLocal(p))
	}

	ok, err := filepath.Match("*.go", "main.go") // motifs, pas des regexps
	fmt.Println(ok, err)

	fmt.Println(path.Join("api", "v1", "users")) // chemin d'URL : toujours « / »
}
```

Sortie :

```
b/c ../etc
a/c
b /a/b .gz
rapport.final
../data/x.csv <nil>
"docs/a.txt"   local : true
"../x"         local : false
"docs/../../x" local : false
"/etc/passwd"  local : false
""             local : false
true <nil>
api/v1/users
```

### La traversée de répertoire et `os.Root`

Un serveur reçoit un nom de fichier d'un utilisateur et fait `os.Open(filepath.Join(baseDir,
name))`. Avec `name = "../../etc/passwd"`, `Join` nettoie le chemin… **et sort** de `baseDir`.
C'est la faille de *path traversal*, l'une des plus courantes du web.

`filepath.IsLocal` détecte les `..` et les chemins absolus, mais pas les **liens symboliques** :
un lien `uploads/evil → /etc/passwd` passe le test.

Go 1.24 a ajouté **`os.Root`**, qui confine **toutes** les opérations à un répertoire, liens
symboliques compris, au niveau du système :

```go
root, err := os.OpenRoot("uploads")
defer root.Close()

f, err := root.Open("../main.go")    // openat ../main.go: path escapes from parent
f, err := root.Open("evil")          // le lien vers /etc/passwd : refusé aussi
data, err := root.ReadFile("a.txt")  // ✓
```

`os.Root` offre `Open`, `Create`, `OpenFile`, `Mkdir`, `Remove`, `Stat`… et, depuis Go 1.25,
`ReadFile`, `WriteFile`, `MkdirAll`, `RemoveAll`, `Rename`. Dès qu'un nom de fichier vient de l'extérieur : **`os.Root`**.

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"path/filepath"
)

func setup() (dir string, err error) {
	if dir, err = os.MkdirTemp("", "demo-*"); err != nil {
		return "", err
	}
	up := filepath.Join(dir, "uploads")
	if err = os.Mkdir(up, 0o755); err != nil {
		return dir, err
	}
	if err = os.WriteFile(filepath.Join(dir, "secret"), []byte("CLÉ"), 0o600); err != nil {
		return dir, err
	}
	if err = os.WriteFile(filepath.Join(up, "a.txt"), []byte("public"), 0o644); err != nil {
		return dir, err
	}
	return dir, os.Symlink("../secret", filepath.Join(up, "evil"))
}

func main() {
	dir, err := setup()
	defer os.RemoveAll(dir)
	if err != nil {
		fmt.Println(err)
		return
	}
	base := filepath.Join(dir, "uploads")
	root, err := os.OpenRoot(base)
	if err != nil {
		fmt.Println(err)
		return
	}
	defer root.Close()

	for _, name := range []string{"a.txt", "../secret", "evil"} {
		naive, _ := os.ReadFile(filepath.Join(base, name)) // la faille
		safe, err := root.ReadFile(name)
		fmt.Printf("%-10s naïf=%q IsLocal=%-5t Root=%q %v\n", name, naive, filepath.IsLocal(name), safe, err)
	}

	// L'écriture est confinée aussi.
	fmt.Println(root.WriteFile("../pirate", []byte("x"), 0o644))
	fmt.Println(root.MkdirAll("sous/dossier", 0o755))
}
```

Sortie :

```
a.txt      naïf="public" IsLocal=true  Root="public" <nil>
../secret  naïf="CLÉ" IsLocal=false Root="" openat ../secret: path escapes from parent
evil       naïf="CLÉ" IsLocal=true  Root="" openat evil: path escapes from parent
openat ../pirate: path escapes from parent
<nil>
```

### Parcourir : `filepath.WalkDir`

```go
err := filepath.WalkDir("src", func(path string, d fs.DirEntry, err error) error {
	if err != nil {
		return err                  // répertoire illisible : on arrête (ou on continue : à choisir)
	}
	if d.IsDir() && d.Name() == ".git" {
		return filepath.SkipDir     // ne pas descendre
	}
	if !d.IsDir() && filepath.Ext(path) == ".go" {
		fmt.Println(path)
	}
	return nil
})
```

L'ordre est **lexical** (déterministe). Préférer `WalkDir` à l'ancien `Walk`, qui faisait un
`Stat` par fichier.

#### Programme complet

```go
package main

import (
	"fmt"
	"io/fs"
	"os"
	"path/filepath"
)

func main() {
	dir, err := os.MkdirTemp("", "demo-*")
	if err != nil {
		fmt.Println(err)
		return
	}
	defer os.RemoveAll(dir)
	for _, name := range []string{"main.go", "b/util.go", "b/notes.md", ".git/config.go", "a/doc.go"} {
		full := filepath.Join(dir, name)
		if err := os.MkdirAll(filepath.Dir(full), 0o755); err != nil {
			fmt.Println(err)
			return
		}
		if err := os.WriteFile(full, []byte("package x\n"), 0o644); err != nil {
			fmt.Println(err)
			return
		}
	}

	var total int64
	err = filepath.WalkDir(dir, func(p string, d fs.DirEntry, err error) error {
		if err != nil {
			return err
		}
		if d.IsDir() && d.Name() == ".git" {
			return filepath.SkipDir
		}
		if d.IsDir() || filepath.Ext(p) != ".go" {
			return nil
		}
		info, err := d.Info() // le Stat n'est fait que pour les fichiers retenus
		if err != nil {
			return err
		}
		total += info.Size()
		rel, err := filepath.Rel(dir, p)
		fmt.Println(filepath.ToSlash(rel))
		return err
	})
	fmt.Println(total, err)

	// Racine absente : l'erreur arrive dans la fonction.
	fmt.Println(filepath.WalkDir("absent", func(_ string, _ fs.DirEntry, err error) error { return err }))
}
```

Sortie :

```
a/doc.go
b/util.go
main.go
30 <nil>
lstat absent: no such file or directory
```

### `io/fs` : abstraire le système de fichiers

`fs.FS` est une interface d'**une** méthode, `Open(name string) (fs.File, error)` — dans
l'esprit d'`io.Reader`. Elle est satisfaite par :

- `os.DirFS("dir")` — un répertoire réel ;
- `embed.FS` — des fichiers embarqués dans le binaire ;
- `fstest.MapFS` — un système de fichiers **en mémoire**, pour les tests ;
- `zip.Reader` — le contenu d'une archive.

Les fonctions `fs.ReadFile`, `fs.WalkDir`, `fs.Glob`, `fs.Sub` marchent sur tous. Une fonction
qui accepte un `fs.FS` plutôt qu'un chemin se teste sans toucher au disque. Les chemins de
`fs.FS` utilisent **toujours** `/` et ne commencent pas par `/`.

#### Programme complet

```go
package main

import (
	"fmt"
	"io/fs"
	"os"
	"path/filepath"
	"testing/fstest"
)

// count ne sait pas d'où viennent les fichiers.
func count(fsys fs.FS, pattern string) (int, int64, error) {
	names, err := fs.Glob(fsys, pattern)
	if err != nil {
		return 0, 0, err
	}
	var size int64
	for _, n := range names {
		b, err := fs.ReadFile(fsys, n)
		if err != nil {
			return 0, 0, err
		}
		size += int64(len(b))
	}
	return len(names), size, nil
}

func main() {
	// En mémoire : rien à créer, rien à nettoyer.
	mem := fstest.MapFS{
		"a.txt":      {Data: []byte("abc")},
		"b.txt":      {Data: []byte("de")},
		"docs/c.txt": {Data: []byte("f")},
	}
	fmt.Println(count(mem, "*.txt"))

	// Sur le disque, avec la même fonction.
	dir, err := os.MkdirTemp("", "demo-*")
	if err != nil {
		fmt.Println(err)
		return
	}
	defer os.RemoveAll(dir)
	if err := os.WriteFile(filepath.Join(dir, "x.txt"), []byte("12345"), 0o644); err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(count(os.DirFS(dir), "*.txt"))

	// Une sous-arborescence est encore un fs.FS.
	docs, err := fs.Sub(mem, "docs")
	fmt.Println(err)
	fmt.Println(count(docs, "*.txt"))

	_, err = mem.Open("/a.txt") // pas de « / » initial
	fmt.Println(err)
}
```

Sortie :

```
2 5 <nil>
1 5 <nil>
<nil>
1 1 <nil>
open /a.txt: file does not exist
```

### `//go:embed`

```go
import "embed"

//go:embed templates/*.html static
var assets embed.FS

//go:embed VERSION
var version string
```

La directive, placée juste au-dessus d'une variable de paquet, demande au compilateur d'inclure
les fichiers dans le binaire. Un `string` ou un `[]byte` pour un fichier unique, un `embed.FS`
pour plusieurs. Le binaire reste **autonome** (niveau 1, leçon 1) : pas de fichiers à déployer à
côté. Les fichiers commençant par `.` ou `_` sont exclus des répertoires, sauf avec `all:`.

Quatre fichiers : le programme, un fichier de version et deux gabarits. Une fois compilé, le binaire
n'a plus besoin d'aucun d'eux.

#### Programme complet

```go
// Fichier : main.go
package main

import (
	"embed"
	"fmt"
	"io/fs"
	"strings"
)

//go:embed VERSION
var version string

//go:embed pages
var pages embed.FS

func main() {
	fmt.Println("version", strings.TrimSpace(version)) // le \n final est inclus

	err := fs.WalkDir(pages, ".", func(p string, d fs.DirEntry, err error) error {
		if err != nil || d.IsDir() {
			return err
		}
		b, err := pages.ReadFile(p)
		fmt.Printf("%s %q\n", p, b)
		return err
	})
	fmt.Println(err)

	_, err = pages.ReadFile("pages/_brouillon.txt") // « _ » et « . » sont exclus
	fmt.Println(err)
}
```

```
# Fichier : VERSION
1.4.2
```

```
# Fichier : pages/accueil.txt
Bienvenue
```

```
# Fichier : pages/_brouillon.txt
à finir
```

Sortie :

```
version 1.4.2
pages/accueil.txt "Bienvenue\n"
<nil>
open pages/_brouillon.txt: file does not exist
```

### Fichiers temporaires

`os.CreateTemp(dir, pattern)` et `os.MkdirTemp(dir, pattern)` créent un nom **unique** (le `*`
du motif est remplacé). `dir = ""` utilise le répertoire temporaire du système. Toujours
nettoyer : `defer os.Remove(f.Name())`, `defer os.RemoveAll(dir)`. Le niveau 5 offrira
`t.TempDir()`, nettoyé automatiquement.

#### Programme complet

```go
package main

import (
	"fmt"
	"os"
	"path/filepath"
	"strings"
)

// exists dit si un chemin existe encore.
func exists(name string) bool { _, err := os.Stat(name); return err == nil }

func work() (string, error) {
	dir, err := os.MkdirTemp("", "export-*")
	if err != nil {
		return "", err
	}
	defer os.RemoveAll(dir) // exécuté même en cas d'erreur plus bas

	f, err := os.CreateTemp(dir, "part-*.csv")
	if err != nil {
		return "", err
	}
	defer f.Close()

	base := filepath.Base(f.Name())
	fmt.Println(strings.HasPrefix(base, "part-"), filepath.Ext(base), exists(f.Name()))

	g, err := os.CreateTemp(dir, "part-*.csv")
	if err != nil {
		return "", err
	}
	defer g.Close()
	fmt.Println("noms différents :", f.Name() != g.Name())

	info, err := f.Stat()
	if err != nil {
		return "", err
	}
	fmt.Println(info.Mode()) // lisible par son seul propriétaire
	return dir, nil
}

func main() {
	dir, err := work()
	fmt.Println(err, "existe encore :", exists(dir))
}
```

Sortie :

```
true .csv true
noms différents : true
-rw-------
<nil> existe encore : false
```

## Exemple

```go
package main

import (
	"errors"
	"fmt"
	"io/fs"
	"os"
	"path/filepath"
	"strings"
)

// WriteAtomic remplace name par data sans jamais laisser de fichier à moitié écrit.
func WriteAtomic(name string, data []byte, perm fs.FileMode) (err error) {
	tmp, err := os.CreateTemp(filepath.Dir(name), "."+filepath.Base(name)+"-*.tmp")
	if err != nil {
		return err
	}
	defer func() {
		if err != nil {
			os.Remove(tmp.Name()) // nettoyage best effort en cas d'échec
		}
	}()
	if _, err = tmp.Write(data); err != nil {
		tmp.Close()
		return err
	}
	if err = tmp.Sync(); err != nil {
		tmp.Close()
		return err
	}
	if err = tmp.Close(); err != nil {
		return err
	}
	if err = os.Chmod(tmp.Name(), perm); err != nil {
		return err
	}
	return os.Rename(tmp.Name(), name)
}

// serveFile lit un fichier demandé par un utilisateur, confiné à root.
func serveFile(root *os.Root, name string) (string, error) {
	b, err := root.ReadFile(name)
	if err != nil {
		return "", fmt.Errorf("fichier %q : %w", name, err)
	}
	return strings.TrimSpace(string(b)), nil
}

func main() {
	dir, err := os.MkdirTemp("", "lecon07-*")
	if err != nil {
		fmt.Println(err)
		return
	}
	defer os.RemoveAll(dir)

	public := filepath.Join(dir, "public")
	os.MkdirAll(filepath.Join(public, "docs"), 0o755)
	os.WriteFile(filepath.Join(dir, "secret.txt"), []byte("mot de passe"), 0o600)
	os.Symlink(filepath.Join(dir, "secret.txt"), filepath.Join(public, "raccourci"))

	cfg := filepath.Join(public, "docs", "config.json")
	for i := 1; i <= 2; i++ {
		if err := WriteAtomic(cfg, fmt.Appendf(nil, `{"version": %d}`, i), 0o644); err != nil {
			fmt.Println(err)
			return
		}
	}

	root, err := os.OpenRoot(public)
	if err != nil {
		fmt.Println(err)
		return
	}
	defer root.Close()

	for _, name := range []string{"docs/config.json", "../secret.txt", "raccourci", "absent.txt"} {
		content, err := serveFile(root, name)
		switch {
		case errors.Is(err, fs.ErrNotExist):
			fmt.Printf("%-18s → 404\n", name)
		case err != nil:
			fmt.Printf("%-18s → refusé : %v\n", name, errors.Unwrap(err))
		default:
			fmt.Printf("%-18s → %s\n", name, content)
		}
	}

	// Aucun fichier temporaire ne doit traîner.
	filepath.WalkDir(public, func(p string, d fs.DirEntry, err error) error {
		if err != nil {
			return err
		}
		rel, _ := filepath.Rel(dir, p)
		fmt.Println("  ", rel)
		return nil
	})
}
```

Sortie :

```
docs/config.json   → {"version": 2}
../secret.txt      → refusé : openat ../secret.txt: path escapes from parent
raccourci          → refusé : openat raccourci: path escapes from parent
absent.txt         → 404
   public
   public/docs
   public/docs/config.json
   public/raccourci
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `CreateTemp(filepath.Dir(name), …)` | Le temporaire est dans le **même répertoire** que la cible : le `Rename` reste atomique. |
| `defer` + résultat nommé `err` | Une seule logique de nettoyage pour tous les chemins d'échec. |
| `Sync` puis `Close`, erreurs vérifiées | Sans `Sync`, une panne de courant juste après le `Rename` peut laisser un fichier vide ; l'erreur de `Close` peut révéler un disque plein. |
| `os.Chmod` | `CreateTemp` crée en `0o600` ; on applique la permission voulue avant de publier le fichier. |
| `fmt.Appendf` | Go 1.19 : formate directement dans un `[]byte`. |
| `root.ReadFile` | Le nom vient de l'utilisateur : **tout** passe par la racine confinée. |
| `raccourci` refusé | Le lien symbolique pointe hors de `public` : `IsLocal` l'aurait laissé passer, `os.Root` non. |
| `errors.Is(err, fs.ErrNotExist)` | À travers notre `%w` : `os.IsNotExist` aurait échoué. |
| Le parcours final | Aucun `.config.json-*.tmp` : les deux écritures atomiques ont bien renommé leur temporaire. |

## Erreurs fréquentes

1. **Ignorer l'erreur de `Close`** après une écriture.
2. **`os.WriteFile` sur un fichier important** : tronqué si le programme s'arrête.
3. **Temporaire dans `/tmp` puis `Rename`** vers un autre système de fichiers.
4. **`filepath.Join(base, userInput)`** sans `os.Root` : traversée de répertoire.
5. **Concaténer des chemins avec `"/"`**.
6. **`os.Stat` puis `os.Create`** pour « créer si absent » : condition de course ; `O_EXCL`.
7. **`os.IsNotExist` sur une erreur enveloppée.**
8. **`os.ReadFile` sur un fichier de taille non bornée.**
9. **Oublier de nettoyer** les fichiers et répertoires temporaires.
10. **Permissions 0o644 sur un fichier de secrets.**

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"io/fs"
	"os"
	"path/filepath"
)

func main() {
	dir, err := os.MkdirTemp("", "demo-*")
	if err != nil {
		fmt.Println(err)
		return
	}
	defer os.RemoveAll(dir) // 9. nettoyer
	name := filepath.Join(dir, "conf")

	// 6. Stat puis Create : un autre a pu créer le fichier entre-temps.
	if _, err := os.Stat(name); errors.Is(err, fs.ErrNotExist) {
		os.WriteFile(name, []byte("écrit par un autre"), 0o644) // simule l'autre processus
		f, err := os.Create(name)                               // écrase sans prévenir
		if err == nil {
			f.Close()
		}
	}
	b, _ := os.ReadFile(name)
	fmt.Printf("perdu : %q\n", b)

	// O_EXCL fait le test et la création d'un seul geste.
	_, err = os.OpenFile(name, os.O_CREATE|os.O_EXCL|os.O_WRONLY, 0o600)
	fmt.Println(errors.Is(err, fs.ErrExist))

	// 4. Join nettoie, il ne protège pas.
	fmt.Println(filepath.Join("/srv/public", "../../etc/passwd"))

	// 7. IsNotExist sur une erreur enveloppée.
	_, err = os.Open(filepath.Join(dir, "absent"))
	w := fmt.Errorf("lecture : %w", err)
	fmt.Println(os.IsNotExist(w), errors.Is(w, fs.ErrNotExist))

	// 10. Un secret : 0o600 dès la création.
	key := filepath.Join(dir, "cle.pem")
	fmt.Println(os.WriteFile(key, []byte("…"), 0o600))
	info, _ := os.Stat(key)
	fmt.Println(info.Mode().Perm())
}
```

Sortie :

```
perdu : ""
true
/etc/passwd
false true
<nil>
-rw-------
```

## Bonnes pratiques Go

- Fonctions qui acceptent `io.Reader`/`io.Writer` ou `fs.FS` plutôt que des chemins.
- Écriture atomique pour tout fichier dont la perte serait grave.
- `os.Root` dès qu'un nom de fichier vient de l'extérieur.
- `errors.Is(err, fs.ErrNotExist)` pour tester les erreurs.
- `filepath` pour les chemins du système, `path` pour les URL.
- `//go:embed` pour livrer gabarits, fichiers statiques et migrations dans le binaire.

Un petit magasin de notes confiné à son répertoire : `os.Root` pour les accès, écriture atomique, `fs.FS`
pour la lecture. `Root.FS()` rend une vue `fs.FS` du répertoire confiné.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"io/fs"
	"os"
)

type Notes struct{ root *os.Root }

func Open(dir string) (*Notes, error) {
	root, err := os.OpenRoot(dir)
	if err != nil {
		return nil, fmt.Errorf("ouverture du carnet : %w", err)
	}
	return &Notes{root}, nil
}

func (n *Notes) Close() error { return n.root.Close() }

// Save remplace la note d'un coup : temporaire voisin, puis renommage.
func (n *Notes) Save(name, text string) error {
	tmp := name + ".tmp"
	f, err := n.root.OpenFile(tmp, os.O_CREATE|os.O_TRUNC|os.O_WRONLY, 0o600)
	if err != nil {
		return err
	}
	_, werr := f.WriteString(text)
	if err := errors.Join(werr, f.Sync(), f.Close()); err != nil {
		return errors.Join(err, n.root.Remove(tmp))
	}
	return n.root.Rename(tmp, name)
}

func (n *Notes) List() ([]string, error) { return fs.Glob(n.root.FS(), "*.md") }

func main() {
	dir, err := os.MkdirTemp("", "demo-*")
	if err != nil {
		fmt.Println(err)
		return
	}
	defer os.RemoveAll(dir)
	notes, err := Open(dir)
	if err != nil {
		fmt.Println(err)
		return
	}
	defer notes.Close()

	fmt.Println(notes.Save("courses.md", "pain"), notes.Save("courses.md", "pain, lait"))
	fmt.Println(notes.Save("../evasion.md", "x"))
	fmt.Println(notes.List())
}
```

Sortie :

```
<nil> <nil>
openat ../evasion.md.tmp: path escapes from parent
[courses.md] <nil>
```

## Ce que je dois retenir

- `defer f.Close()` en lecture ; erreur de `Close` **vérifiée** en écriture.
- Écriture atomique : temporaire dans le **même répertoire**, `Sync`, `Close`, `Rename`.
- `fs.ErrNotExist`, `fs.ErrExist`, `fs.ErrPermission` avec `errors.Is`.
- `os.Root` (1.24) confine les accès, liens symboliques compris.
- `filepath.WalkDir`, `fs.FS`, `os.DirFS`, `fstest.MapFS`, `embed.FS`.
- `//go:embed` garde le binaire autonome.

---

➡️ [Exercices](exercices.md)
