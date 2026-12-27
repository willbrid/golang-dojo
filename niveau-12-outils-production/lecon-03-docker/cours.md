# Leçon 3 — Docker

> Un binaire Go statique (leçon 2) n'a besoin de presque rien pour tourner. Une image Docker peut donc ne
> contenir **que lui**, quelques certificats et les fuseaux horaires. On obtient une image de 8 Mo au lieu de
> près d'un gigaoctet, sans shell, sans gestionnaire de paquets, et sans rien qu'un attaquant pourrait
> utiliser. Cette leçon construit cette image pas à pas, et mesure ce que chaque choix change : la taille, le
> temps de reconstruction, l'arrêt du conteneur, les certificats, l'utilisateur.

## Objectifs

- Écrire un Dockerfile **multi-étapes** : construire avec l'image Go, livrer une image minimale.
- Choisir l'image de base (`scratch`, *distroless*) et savoir ce qui y manque.
- Ordonner les instructions pour profiter du cache, et accélérer `go build` avec des caches montés.
- Faire tourner le service sous un utilisateur non privilégié, avec une sonde de santé.
- Comprendre la gestion des signaux dans un conteneur, et ce qui fait attendre `docker stop` 10 secondes.

## Explication

### Rappel : image, couche, conteneur

- Une **image** est un système de fichiers en lecture seule, accompagné d'une configuration : la commande à
  lancer, l'utilisateur, les ports.
- Elle est faite de **couches** empilées. Chaque instruction `RUN`, `COPY` ou `ADD` d'un Dockerfile en ajoute
  une.
- Un **conteneur** est un processus lancé à partir d'une image, isolé du reste de la machine, avec une couche
  inscriptible par-dessus.
- `docker build` construit l'image à partir du **contexte** : le répertoire envoyé au moteur, moins ce
  qu'exclut `.dockerignore`.

Docker a déjà servi au niveau 8 pour lancer PostgreSQL (`docker run`, `docker exec`).

Un modèle réduit de l'empilement. Chaque couche ajoute, remplace ou **masque** des fichiers. Supprimer un fichier dans une couche ne le retire pas de la précédente : l'image garde son poids, et le contenu reste lisible par qui ouvre la couche.

#### Programme complet

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

// layer : ce qu'une instruction ajoute (contenu), ou supprime (nil).
type layer struct {
	instr string
	files map[string][]byte
}

// view empile les couches : c'est le système de fichiers que voit le conteneur.
func view(layers []layer) map[string][]byte {
	fs := map[string][]byte{}
	for _, l := range layers {
		for name, data := range l.files {
			if data == nil {
				delete(fs, name) // masqué, pas effacé
			} else {
				fs[name] = data
			}
		}
	}
	return fs
}

func main() {
	image := []layer{
		{"COPY jeton.txt /", map[string][]byte{"/jeton.txt": []byte("s3cr3t")}},
		{"COPY svc /", map[string][]byte{"/svc": make([]byte, 5_000)}},
		{"RUN rm /jeton.txt", map[string][]byte{"/jeton.txt": nil}},
	}
	size := 0
	for _, l := range image {
		for _, data := range l.files {
			size += len(data)
		}
	}
	fmt.Println("visible :", slices.Sorted(maps.Keys(view(image))))
	fmt.Println("taille de l'image :", size, "octets")
	fmt.Printf("dans la première couche : %q\n", image[0].files["/jeton.txt"])

	// Un conteneur ajoute SA couche inscriptible ; l'image ne change pas.
	conteneur := append(slices.Clip(image), layer{"(conteneur)", map[string][]byte{"/tmp/x": []byte("1")}})
	fmt.Println("conteneur :", len(view(conteneur)), "fichiers ; image :", len(view(image)), "fichier")
}
```

Sortie :

```
visible : [/svc]
taille de l'image : 5006 octets
dans la première couche : "s3cr3t"
conteneur : 2 fichiers ; image : 1 fichier
```

### Le Dockerfile multi-étapes

L'image officielle `golang:1.27.3` contient la chaîne de compilation, Git, gcc et une distribution Debian :
983 Mo. On en a besoin pour **construire**, pas pour **exécuter**. Un Dockerfile multi-étapes a plusieurs
`FROM` :

```dockerfile
FROM golang:1.27.3 AS build        # étape 1 : construire
…
RUN CGO_ENABLED=0 go build … -o /out/svc ./cmd/svc

FROM gcr.io/distroless/static-debian12:nonroot   # étape 2 : l'image livrée
COPY --from=build /out/svc /svc
ENTRYPOINT ["/svc"]
```

Seule la dernière étape devient l'image. Les précédentes ne servent qu'à fabriquer des fichiers qu'on y
copie (`COPY --from=build`). Le binaire doit être **statique** (`CGO_ENABLED=0`, leçon 2) : l'image finale n'a
pas de libc.

Un lecteur de Dockerfile minimal : les étapes, celle qui sera livrée, et ce qu'elle reçoit des autres.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

const dockerfile = `
FROM golang:1.27.3 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /out/svc ./cmd/svc

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/svc /svc
ENTRYPOINT ["/svc"]
`

type stage struct {
	base, name string
	instrs     []string
}

func parse(src string) (stages []stage) {
	for line := range strings.Lines(src) {
		f := strings.Fields(line)
		if len(f) == 0 || strings.HasPrefix(f[0], "#") {
			continue
		}
		if f[0] == "FROM" {
			s := stage{base: f[1]}
			if len(f) == 4 && f[2] == "AS" {
				s.name = f[3]
			}
			stages = append(stages, s)
			continue
		}
		last := &stages[len(stages)-1]
		last.instrs = append(last.instrs, strings.TrimSpace(line))
	}
	return stages
}

func main() {
	stages := parse(dockerfile)
	for i, s := range stages {
		status := "jetée après le build"
		if i == len(stages)-1 {
			status = "LIVRÉE"
		}
		fmt.Printf("étape %d %-8q base %-46s %s\n", i+1, s.name, s.base, status)
	}
	for _, in := range stages[len(stages)-1].instrs {
		if strings.HasPrefix(in, "COPY --from=") {
			fmt.Println("vient d'une autre étape :", in)
		}
	}
}
```

Sortie :

```
étape 1 "build"  base golang:1.27.3                                  jetée après le build
étape 2 ""       base gcr.io/distroless/static-debian12:nonroot      LIVRÉE
vient d'une autre étape : COPY --from=build /out/svc /svc
```

### Quelle image de base ?

| Base | Contenu | Taille de l'image de l'exemple |
|---|---|---|
| `golang:1.27.3` (pas de multi-étapes) | Debian, Go, gcc, Git, shell | 983 Mo |
| `scratch` | **rien** : un système de fichiers vide | 6,4 Mo |
| `gcr.io/distroless/static-debian12:nonroot` | certificats racine, fuseaux horaires, `/etc/passwd` avec un utilisateur `nonroot` (uid 65532), pas de shell | 8,5 Mo |

`scratch` est tentante, mais l'exemple mesure ce qui y manque :

- **Les certificats racine.** Tout appel HTTPS échoue : `x509: certificate signed by unknown authority`.
- **Les fuseaux horaires.** `time.LoadLocation("Europe/Paris")` échoue : `unknown time zone Europe/Paris`.
  Une conversion d'heure passée inaperçue en développement devient une erreur en production.
- **Un utilisateur non privilégié.** Le service tourne en `root` (uid 0).

On peut les ajouter à la main : copier `/etc/ssl/certs/ca-certificates.crt` depuis l'étape de build,
importer `time/tzdata` (le paquet embarque la base des fuseaux dans le binaire), et déclarer `USER 65532`.
Mais l'image *distroless* `static` fournit exactement cela, maintenu et mis à jour. C'est le choix par défaut
pour un binaire Go statique. Le suffixe `:nonroot` fixe aussi l'utilisateur par défaut.

L'absence de shell est une **qualité**. Un attaquant qui obtient l'exécution de code dans le conteneur n'y
trouve ni `sh`, ni `curl`, ni gestionnaire de paquets. La contrepartie : on ne peut pas faire
`docker exec -it … sh` pour déboguer. La leçon 9 montre comment faire autrement.

Ce que contient la racine d'un système de fichiers, du point de vue d'un service Go. `os.DirFS("/")` examine la machine où l'on se trouve ; `fstest.MapFS` représente ici `scratch` et *distroless* (contenus d'après le tableau).

#### Programme complet

```go
package main

import (
	"fmt"
	"io/fs"
	"os"
	"testing/fstest"
)

// needs : ce qu'un service peut attendre de son image, et où Go le cherche sous Linux.
var needs = []struct{ what, path string }{
	{"certificats racine (HTTPS)", "etc/ssl/certs/ca-certificates.crt"},
	{"fuseaux horaires", "usr/share/zoneinfo/Europe/Paris"},
	{"noms d'utilisateurs", "etc/passwd"},
	{"shell (à éviter)", "bin/sh"},
}

func main() {
	file := &fstest.MapFile{}
	roots := []struct {
		name string
		fsys fs.FS
	}{
		{"scratch", fstest.MapFS{"svc": file}},
		{"distroless", fstest.MapFS{"svc": file, "etc/ssl/certs/ca-certificates.crt": file,
			"usr/share/zoneinfo/Europe/Paris": file, "etc/passwd": file}},
		{"ma machine", os.DirFS("/")},
	}
	fmt.Printf("%-28s", "")
	for _, r := range roots {
		fmt.Printf("%-12s", r.name)
	}
	fmt.Println()
	for _, n := range needs {
		fmt.Printf("%-28s", n.what)
		for _, r := range roots {
			_, err := fs.Stat(r.fsys, n.path)
			fmt.Printf("%-12v", err == nil)
		}
		fmt.Println()
	}
}
```

Sortie :

```
                            scratch     distroless  ma machine  
certificats racine (HTTPS)  false       true        true        
fuseaux horaires            false       true        true        
noms d'utilisateurs         false       true        true        
shell (à éviter)            false       false       true
```

### Le cache des couches

`docker build` réutilise une couche si l'instruction **et** ses entrées n'ont pas changé. Dès qu'une couche
change, toutes celles qui suivent sont reconstruites. D'où l'ordre :

```dockerfile
COPY go.* ./                      # change rarement
RUN go mod download               # rejoué seulement si go.mod ou go.sum changent
COPY . .                          # change à chaque modification du code
RUN go build …
```

Si l'on écrit `COPY . .` en premier, chaque modification d'un fichier `.go` télécharge à nouveau toutes les
dépendances.

Même ainsi, `go build` repart de zéro à chaque reconstruction : son **cache de compilation**
(`/root/.cache/go-build`) est dans une couche qui vient d'être invalidée. BuildKit, le moteur de construction
de Docker, permet de **monter** un cache qui persiste d'un build à l'autre, sans entrer dans l'image :

```dockerfile
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    go build …
```

Mesuré sur l'exemple, après la modification d'un fichier `.go`, la reconstruction prend 16,5 s sans les caches
montés et 1,7 s avec (×10). La première ligne du Dockerfile, `# syntax=docker/dockerfile:1`, demande la
syntaxe récente qui les permet.

La règle de réutilisation, simulée : la clé d'une couche dépend de l'instruction, de ses entrées **et** de la clé de la couche précédente. On modifie `main.go`, puis `go.mod`, avec les deux ordres de `COPY`.

#### Programme complet

```go
package main

import (
	"crypto/sha256"
	"fmt"
)

type step struct {
	instr  string
	inputs []string // les fichiers du contexte que l'instruction lit
}

// build renvoie les instructions réellement exécutées ; cache garde les clés déjà vues.
func build(steps []step, files map[string]string, cache map[string]bool) (run []string) {
	key := ""
	for _, s := range steps {
		in := key + s.instr
		for _, f := range s.inputs {
			in += files[f]
		}
		key = fmt.Sprintf("%x", sha256.Sum256([]byte(in)))
		if !cache[key] {
			run = append(run, s.instr)
			cache[key] = true
		}
	}
	return run
}

func main() {
	modules, all := []string{"go.mod"}, []string{"go.mod", "main.go"}
	orders := []struct {
		name  string
		steps []step
	}{
		{"go.mod d'abord", []step{{"COPY go.*", modules}, {"RUN go mod download", nil}, {"COPY . .", all}, {"RUN go build", nil}}},
		{"COPY . . d'abord", []step{{"COPY . .", all}, {"RUN go mod download", nil}, {"RUN go build", nil}}},
	}
	for _, o := range orders {
		cache := map[string]bool{}
		files := map[string]string{"go.mod": "v1", "main.go": "v1"}
		build(o.steps, files, cache) // le premier build exécute tout
		fmt.Println("==", o.name)
		files["main.go"] = "v2"
		fmt.Printf("  main.go modifié : %q\n", build(o.steps, files, cache))
		files["go.mod"] = "v2"
		fmt.Printf("  go.mod modifié  : %q\n", build(o.steps, files, cache))
		fmt.Printf("  rien de modifié : %q\n", build(o.steps, files, cache))
	}
}
```

Sortie :

```
== go.mod d'abord
  main.go modifié : ["COPY . ." "RUN go build"]
  go.mod modifié  : ["COPY go.*" "RUN go mod download" "COPY . ." "RUN go build"]
  rien de modifié : []
== COPY . . d'abord
  main.go modifié : ["COPY . ." "RUN go mod download" "RUN go build"]
  go.mod modifié  : ["COPY . ." "RUN go mod download" "RUN go build"]
  rien de modifié : []
```

### `.dockerignore`

Le contexte envoyé au moteur doit être **petit** et **sans secrets**. `.dockerignore` exclut :

- `.git` (volumineux) ;
- les binaires et les artefacts (`bin/`, `dist/`) ;
- les fichiers `.env`, qui finiraient dans une couche de l'étape de build, lisible par quiconque a l'image de
  cette étape.

**Les motifs partent de la racine du contexte**, contrairement à ceux de `.gitignore`. `.env` n'exclut que
`./.env`, pas `cmd/svc/.env`, et `*.test` seulement les fichiers de la racine. Le préfixe `**/` les étend à tous
les niveaux. Vérifié avec `COPY . /` : sous `.env` seul, `sub/.env` se retrouve dans l'image ; sous `**/.env`,
non. Pour un secret, la différence compte.

Exclure `.git` a une conséquence vue à la leçon 1 : `go build` n'a plus d'informations Git, et la version
inscrite vaut `(devel)` avec un commit inconnu. On transmet donc la version par un argument de build :

```dockerfile
ARG VERSION=dev
RUN go build -ldflags "-X main.version=${VERSION}" …
```

```
docker build --build-arg VERSION=$(git describe --tags --always) -t svc:v1.3.0 .
```

Ce qui entre dans le contexte avec des motifs relatifs à la racine, puis avec `**/`. La fonction `match` ne couvre que ces deux formes, pas toute la syntaxe de Docker.

#### Programme complet

```go
package main

import (
	"fmt"
	"path"
	"strings"
)

// match : pattern exclut-il name ? Un motif désigne un fichier, ou un répertoire avec son contenu.
func match(pattern, name string) bool {
	pattern, anywhere := strings.CutPrefix(strings.TrimSuffix(pattern, "/"), "**/")
	parts := strings.Split(name, "/")
	for i := range parts {
		if anywhere { // l'élément i, à n'importe quel niveau
			if ok, _ := path.Match(pattern, parts[i]); ok {
				return true
			}
		} else if ok, _ := path.Match(pattern, strings.Join(parts[:i+1], "/")); ok { // depuis la racine
			return true
		}
	}
	return false
}

func context(files, ignore []string) (kept []string) {
next:
	for _, f := range files {
		for _, p := range ignore {
			if match(p, f) {
				continue next
			}
		}
		kept = append(kept, f)
	}
	return kept
}

func main() {
	files := []string{".git/config", ".env", "cmd/svc/.env", "cmd/svc/main.go", "bin/svc", "go.mod", "internal/x.test"}
	fmt.Println("motifs simples :", context(files, []string{".git", "bin/", ".env", "*.test"}))
	fmt.Println("motifs avec ** :", context(files, []string{".git", "bin/", "**/.env", "**/*.test"}))
}
```

Sortie :

```
motifs simples : [cmd/svc/.env cmd/svc/main.go go.mod internal/x.test]
motifs avec ** : [cmd/svc/main.go go.mod]
```

### L'utilisateur

Un processus `root` dans un conteneur n'est pas `root` sur la machine, mais il en est plus proche : une faille
du noyau ou une configuration trop permissive (un volume monté, un *socket* Docker) suffit à franchir la
frontière. `USER nonroot:nonroot`, l'utilisateur 65532 de l'image *distroless*, réduit ce risque.

Le service écoute sur `:8080`. Sur une machine Linux, seuls les processus privilégiés peuvent écouter
sous le port 1024. Dans un conteneur Docker récent, ce seuil est abaissé à 0 : `ip_unprivileged_port_start`
vaut 0 dans le conteneur et 1024 sur la machine, mesuré. L'utilisateur `nonroot` pourrait donc écouter sur
`:80`, mais rien ne garantit que tous les environnements d'exécution font de même. Un port au-dessus de 1024
fonctionne partout. On publie ensuite le port de son choix (`-p 80:8080`).

On peut aller plus loin au lancement :
- `--read-only` : système de fichiers en lecture seule ;
- `--cap-drop=ALL` : aucune capacité spéciale ;
- `--security-opt=no-new-privileges` : pas d'élévation de privilèges.

L'identité du processus, le seuil des ports privilégiés, et l'erreur obtenue sous ce seuil. Ici sur une machine ; dans un conteneur Docker récent, le seuil lu vaut 0 et l'écoute sur `:80` réussit (exercice E5).

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"net"
	"os"
	"strings"
	"syscall"
)

func main() {
	fmt.Println("root ?", os.Getuid() == 0) // le noyau ne connaît que des numéros (65532 : nonroot)
	if b, err := os.ReadFile("/proc/sys/net/ipv4/ip_unprivileged_port_start"); err == nil {
		fmt.Println("ports libres d'accès à partir de", strings.TrimSpace(string(b)))
	}
	for _, addr := range []string{"127.0.0.1:81", "127.0.0.1:0"} { // 0 : un port libre, au-dessus du seuil
		ln, err := net.Listen("tcp", addr)
		if err != nil {
			fmt.Println(addr, "refusé, permission :", errors.Is(err, syscall.EACCES))
			continue
		}
		fmt.Println(addr, "accepté")
		ln.Close()
	}
}
```

Sortie :

```
root ? false
ports libres d'accès à partir de 1024
127.0.0.1:81 refusé, permission : true
127.0.0.1:0 accepté
```

### Les signaux et `docker stop`

`docker stop` envoie `SIGTERM` au **processus 1** du conteneur, attend 10 secondes, puis envoie `SIGKILL`.
Trois situations, mesurées :

| Processus 1 | `docker stop` | Code de sortie |
|---|---|---|
| le service, avec `signal.NotifyContext(…, SIGTERM)` et arrêt propre (N7 L7) | 0,18 s | 0, « arrêt terminé » dans les journaux |
| un programme Go **sans** gestion des signaux | 0,16 s | 143 (= 128 + 15, tué par `SIGTERM`) |
| un **shell** qui lance le programme (`CMD /svc; echo fin`) | **10,25 s** | 137 (= 128 + 9, tué par `SIGKILL`) |

- **Un programme Go s'arrête**, même sans rien prévoir : son *runtime* termine le processus à la réception de
  `SIGTERM`, y compris en processus 1. Mais il s'arrête **brutalement**, sans finir les requêtes en cours.
- **Le shell ne transmet pas `SIGTERM`** à son enfant. Rien ne se passe pendant 10 s, puis tout est tué.

D'où deux règles :

- la forme **tableau** de `ENTRYPOINT`/`CMD` (`["/svc"]`), qui lance le programme directement, sans shell ;
- un service qui gère `SIGTERM` (arrêt propre) et termine avant le délai de `docker stop` (ou celui de
  l'orchestrateur, leçon 9).

Ce que fait `docker stop`, reproduit sans Docker : `SIGTERM`, un délai (1 s ici), puis `SIGKILL`. Le programme se relance lui-même dans les trois situations du tableau. Dans le dernier cas, le signal atteint le shell mais pas son enfant ; un shell ordinaire meurt alors aussitôt. Pour reproduire le processus 1, que le noyau protège des signaux qu'il ne gère pas, le script ignore explicitement `TERM` (`trap '' TERM`), et l'enfant hérite de ce réglage.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"os"
	"os/exec"
	"os/signal"
	"syscall"
	"time"
)

func child(mode string) {
	if mode == "propre" {
		ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGTERM)
		defer stop()
		<-ctx.Done()
		time.Sleep(50 * time.Millisecond) // finir les requêtes en cours
		os.Exit(0)
	}
	time.Sleep(time.Minute) // ne prévoit rien
}

// stop imite docker stop : SIGTERM, attente, SIGKILL.
func stop(cmd *exec.Cmd, grace time.Duration) (code int, forced bool) {
	cmd.Process.Signal(syscall.SIGTERM)
	t := time.AfterFunc(grace, func() { forced = true; cmd.Process.Kill() })
	err := cmd.Wait()
	t.Stop()
	if ee, ok := errors.AsType[*exec.ExitError](err); ok {
		if ws := ee.Sys().(syscall.WaitStatus); ws.Signaled() {
			return 128 + int(ws.Signal()), forced // la convention des shells et de Docker
		}
		return ee.ExitCode(), forced
	}
	return 0, forced
}

func main() {
	if len(os.Args) > 1 {
		child(os.Args[1])
		return
	}
	self, _ := os.Executable()
	for _, c := range []struct {
		name string
		args []string
	}{
		{"gère SIGTERM", []string{self, "propre"}},
		{"ne prévoit rien", []string{self, "rien"}},
		{"derrière un shell", []string{"sh", "-c", "trap '' TERM; sleep 3; echo fin"}},
	} {
		cmd := exec.Command(c.args[0], c.args[1:]...)
		if err := cmd.Start(); err != nil {
			fmt.Println(err)
			return
		}
		time.Sleep(200 * time.Millisecond) // laisser le processus s'installer
		code, forced := stop(cmd, time.Second)
		fmt.Printf("%-18s code %3d, SIGKILL nécessaire : %v\n", c.name, code, forced)
	}
}
```

Sortie :

```
gère SIGTERM       code   0, SIGKILL nécessaire : false
ne prévoit rien    code 143, SIGKILL nécessaire : false
derrière un shell  code 137, SIGKILL nécessaire : true
```

### La sonde de santé

`HEALTHCHECK` fait exécuter périodiquement une commande **dans** le conteneur. Docker marque le conteneur
`healthy` ou `unhealthy` selon son code de retour. L'image *distroless* n'a ni `curl` ni `wget` : c'est le
**binaire lui-même** qui sert de sonde, avec une sous-commande `healthcheck` qui interroge `/healthz` et sort avec
0 ou 1. Un client HTTP de quelques lignes dans le binaire vaut mieux que d'ajouter un outil à l'image.

Les orchestrateurs (Kubernetes, leçon 9) ont leurs propres sondes et ignorent `HEALTHCHECK`. Celui-ci reste
utile avec `docker run` et Docker Compose.

La sous-commande `healthcheck` réduite à sa fonction, essayée contre un serveur sain, un serveur en erreur, un serveur trop lent et un serveur absent : 0 ou 1, jamais d'attente sans fin.

#### Programme complet

```go
package main

import (
	"fmt"
	"net/http"
	"net/http/httptest"
	"time"
)

// healthcheck renvoie le code de sortie attendu par HEALTHCHECK : 0 sain, 1 malade.
func healthcheck(url string) int {
	c := http.Client{Timeout: 200 * time.Millisecond} // plus court que --timeout du Dockerfile
	resp, err := c.Get(url)
	if err != nil {
		return 1
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return 1
	}
	return 0
}

func main() {
	for _, tc := range []struct {
		name string
		h    http.HandlerFunc
	}{
		{"sain", func(w http.ResponseWriter, r *http.Request) { fmt.Fprintln(w, "ok") }},
		{"en erreur", func(w http.ResponseWriter, r *http.Request) { http.Error(w, "non", http.StatusServiceUnavailable) }},
		{"trop lent", func(w http.ResponseWriter, r *http.Request) { time.Sleep(400 * time.Millisecond) }},
	} {
		srv := httptest.NewServer(tc.h)
		fmt.Printf("%-10s code %d\n", tc.name, healthcheck(srv.URL+"/healthz"))
		srv.Close()
		if tc.name == "trop lent" {
			fmt.Printf("%-10s code %d\n", "absent", healthcheck(srv.URL+"/healthz")) // serveur fermé
		}
	}
}
```

Sortie :

```
sain       code 0
en erreur  code 1
trop lent  code 1
absent     code 1
```

## Exemple

Le service (une version réduite d'un vrai service). Au démarrage, il affiche ce que son environnement lui
fournit : version, utilisateur, certificats, fuseaux horaires. Puis il sert `/healthz` et s'arrête proprement
sur `SIGTERM`.

```go.mod
// Fichier : go.mod
module example.com/svc

go 1.27

toolchain go1.27.3
```

```go
// Fichier : cmd/svc/main.go
// Commande svc : un service minimal, pour observer son comportement dans un conteneur.
package main

import (
	"context"
	"crypto/x509"
	"errors"
	"fmt"
	"log"
	"net/http"
	"os"
	"os/signal"
	"runtime/debug"
	"syscall"
	"time"
)

var version = "dev" // remplacée par -ldflags -X au build de l'image

func main() {
	if len(os.Args) > 1 && os.Args[1] == "healthcheck" { // pour HEALTHCHECK : pas de shell ni de curl dans l'image
		os.Exit(healthcheck())
	}
	if err := run(); err != nil {
		log.Fatal(err)
	}
}

func run() error {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()
	report()
	mux := http.NewServeMux()
	mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, r *http.Request) { fmt.Fprintln(w, "ok") })
	srv := &http.Server{Addr: ":8080", Handler: mux, ReadHeaderTimeout: 5 * time.Second}
	errc := make(chan error, 1)
	go func() { errc <- srv.ListenAndServe() }()
	select {
	case err := <-errc:
		return err
	case <-ctx.Done():
	}
	log.Print("arrêt demandé")
	sctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	if err := srv.Shutdown(sctx); err != nil {
		return err
	}
	if err := <-errc; !errors.Is(err, http.ErrServerClosed) {
		return err
	}
	log.Print("arrêt terminé")
	return nil
}

// report affiche ce que l'environnement fournit : identité, version, certificats, fuseaux horaires.
func report() {
	commit := "(inconnu)"
	if bi, ok := debug.ReadBuildInfo(); ok {
		for _, s := range bi.Settings {
			if s.Key == "vcs.revision" {
				commit = s.Value[:12]
			}
		}
	}
	log.Printf("svc %s, commit %s, uid %d", version, commit, os.Getuid())
	if pool, err := x509.SystemCertPool(); err != nil {
		log.Printf("certificats : %v", err)
	} else {
		resp, err := http.Get("https://proxy.golang.org/")
		if err == nil {
			resp.Body.Close()
		}
		log.Printf("certificats : pool chargé, HTTPS : %v", errOrOK(err))
		_ = pool
	}
	if _, err := time.LoadLocation("Europe/Paris"); err != nil {
		log.Printf("fuseau Europe/Paris : %v", err)
	} else {
		log.Print("fuseau Europe/Paris : ok")
	}
}

func errOrOK(err error) string {
	if err != nil {
		return err.Error()
	}
	return "ok"
}

func healthcheck() int {
	c := http.Client{Timeout: 2 * time.Second}
	resp, err := c.Get("http://127.0.0.1:8080/healthz")
	if err != nil || resp.StatusCode != http.StatusOK {
		return 1
	}
	return 0
}
```

Le Dockerfile :

```dockerfile
# syntax=docker/dockerfile:1

# --- Étape 1 : la construction, dans l'image officielle de Go ---
FROM golang:1.27.3 AS build
WORKDIR /src

# Les dépendances d'abord : cette couche ne change que si go.mod ou go.sum changent.
COPY go.* ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download

# Puis le code. Le cache de compilation survit d'un build à l'autre.
COPY . .
ARG VERSION=dev
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 go build -trimpath -ldflags "-s -w -X main.version=${VERSION}" -o /out/svc ./cmd/svc

# --- Étape 2 : l'image livrée, qui ne contient que le binaire ---
FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/svc /svc
USER nonroot:nonroot
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --retries=3 CMD ["/svc", "healthcheck"]
ENTRYPOINT ["/svc"]
```

Le `.dockerignore` :

```
.git
bin/
dist/
**/*.test
**/*.out
**/.env
Dockerfile*
```

Pour comparer, deux autres Dockerfiles : `Dockerfile.naif` construit et livre dans l'image Go, et
`Dockerfile.scratch` livre le binaire seul dans `scratch`.

```dockerfile
# Dockerfile.naif
FROM golang:1.27.3
WORKDIR /src
COPY . .
RUN go build -o /svc ./cmd/svc
CMD ["/svc"]
```

```dockerfile
# Dockerfile.scratch
FROM golang:1.27.3 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -ldflags "-s -w" -o /svc ./cmd/svc

FROM scratch
COPY --from=build /svc /svc
ENTRYPOINT ["/svc"]
```

```
$ docker build -f Dockerfile.naif -t svc:naif .
$ docker build -f Dockerfile.scratch -t svc:scratch .
$ docker build --build-arg VERSION=v1.3.0 -t svc:distroless .
$ docker images svc --format '{{.Tag}} {{.Size}}'
distroless 8.51MB
scratch 6.39MB
naif 983MB
```

Chaque image lancée par `docker run --rm -d --name svc-… svc:…`, puis `docker logs` :

```
== naif
2026/11/03 12:45:33 svc dev, commit (inconnu), uid 0
2026/11/03 12:45:34 certificats : pool chargé, HTTPS : ok
2026/11/03 12:45:34 fuseau Europe/Paris : ok
== scratch
2026/11/03 12:45:38 svc dev, commit (inconnu), uid 0
2026/11/03 12:45:38 certificats : pool chargé, HTTPS : Get "https://proxy.golang.org/": tls: failed to verify certificate: x509: certificate signed by unknown authority
2026/11/03 12:45:38 fuseau Europe/Paris : unknown time zone Europe/Paris
== distroless
2026/11/03 12:45:42 svc v1.3.0, commit (inconnu), uid 65532
2026/11/03 12:45:42 certificats : pool chargé, HTTPS : ok
2026/11/03 12:45:42 fuseau Europe/Paris : ok
```

La sonde de santé et l'arrêt :

```
$ docker run -d --name hc svc:distroless && sleep 13      # sans --rm : les journaux restent lisibles après l'arrêt
$ docker inspect --format 'santé : {{.State.Health.Status}}' hc
santé : healthy
$ docker stop hc && docker logs hc 2>&1 | tail -2
2026/11/03 12:50:02 arrêt demandé
2026/11/03 12:50:02 arrêt terminé
$ docker inspect --format 'code de sortie {{.State.ExitCode}}' hc
code de sortie 0
```

## Explication du code

| Élément | Rôle |
|---|---|
| `os.Args[1] == "healthcheck"` | Le même binaire sert de sonde : pas d'outil à ajouter dans une image sans shell. Il sort avec 0 si `/healthz` répond 200. |
| `signal.NotifyContext(…, os.Interrupt, syscall.SIGTERM)` | `SIGTERM` (envoyé par `docker stop`) annule le contexte, et le service s'arrête proprement : `Shutdown` attend la fin des requêtes, 5 s au plus. |
| `x509.SystemCertPool()` | Charge les certificats racine du système. Dans `scratch`, le pool est vide : la fonction réussit, mais toute vérification TLS échoue ensuite. |
| `time.LoadLocation("Europe/Paris")` | Lit la base des fuseaux du système (`/usr/share/zoneinfo`), absente de `scratch`. |
| `COPY go.* ./` puis `go mod download` | Couche des dépendances, réutilisée tant que `go.mod`/`go.sum` ne changent pas. `go.*` copie `go.sum` s'il existe, sans erreur s'il n'existe pas (ce module n'a pas de dépendances). |
| `--mount=type=cache,…` | Caches de modules et de compilation conservés par BuildKit entre deux builds, sans entrer dans l'image. |
| `ARG VERSION=dev` | Argument de build, avec une valeur par défaut. Il n'existe qu'à la construction, pas dans l'image finale. |
| `USER nonroot:nonroot` | Uid 65532. Déjà le défaut de l'image `:nonroot`, répété pour que l'intention soit lisible. |
| `ENTRYPOINT ["/svc"]` | Forme tableau : `/svc` est le processus 1 et reçoit les signaux. |
| `HEALTHCHECK … CMD ["/svc", "healthcheck"]` | Toutes les 10 s, 3 s au plus, `unhealthy` après 3 échecs. |

## Erreurs fréquentes

1. **Livrer l'image de build** (983 Mo, un compilateur et un shell en production).
2. **Un binaire lié dynamiquement** dans `scratch` ou *distroless* `static` : `no such file or directory` au
   démarrage.
3. **`scratch` sans certificats ni fuseaux horaires**, découvert à la première requête HTTPS.
4. **`COPY . .` avant `go mod download`** : toutes les dépendances à chaque modification du code.
5. **Pas de `.dockerignore`** : `.git`, binaires et `.env` dans le contexte, et parfois dans une couche.
6. **La forme shell de `CMD`** (`CMD /svc --port 8080`) : selon le shell, `SIGTERM` n'arrive jamais au
   service.
7. **Tourner en `root`** sans raison.
8. **Un secret passé en `ARG` ou copié dans l'image** : il reste lisible dans l'historique des couches
   (`docker history`). Les secrets arrivent à l'exécution (leçons 5 et 8).

Un contrôle de Dockerfile qui repère les erreurs 1, 4, 6, 7 et 8. Les contrôles sont volontairement simples ; `docker build --check` en propose d'autres.

#### Programme complet

```go
package main

import (
	"fmt"
	"strings"
)

const bad = `
FROM golang:1.27.3
ARG DB_PASSWORD
COPY . .
RUN go mod download
RUN go build -o /svc ./cmd/svc
CMD /svc --port 8080
`

func lint(src string) (out []string) {
	copied, user, final := false, false, ""
	for line := range strings.Lines(src) {
		instr, rest, _ := strings.Cut(strings.TrimSpace(line), " ")
		up := strings.ToUpper(rest)
		switch instr {
		case "FROM":
			final, copied, user = rest, false, strings.Contains(rest, "nonroot")
		case "COPY":
			copied = copied || rest == ". ."
		case "RUN":
			if copied && strings.Contains(rest, "go mod download") {
				out = append(out, "COPY . . avant go mod download : dépendances retéléchargées à chaque modification")
			}
		case "USER":
			user = rest != "root" && rest != "0"
		case "ARG", "ENV":
			if strings.Contains(up, "PASSWORD") || strings.Contains(up, "TOKEN") || strings.Contains(up, "SECRET") {
				out = append(out, instr+" "+rest+" : un secret dans l'historique de l'image")
			}
		case "CMD", "ENTRYPOINT":
			if !strings.HasPrefix(rest, "[") {
				out = append(out, instr+" sans crochets : un shell devient le processus 1")
			}
		}
	}
	if strings.HasPrefix(final, "golang:") {
		out = append(out, "image finale "+final+" : compilateur et shell livrés")
	}
	if !user {
		out = append(out, "pas d'utilisateur non privilégié")
	}
	return out
}

func main() {
	for _, m := range lint(bad) {
		fmt.Println("-", m)
	}
}
```

Sortie :

```
- ARG DB_PASSWORD : un secret dans l'historique de l'image
- COPY . . avant go mod download : dépendances retéléchargées à chaque modification
- CMD sans crochets : un shell devient le processus 1
- image finale golang:1.27.3 : compilateur et shell livrés
- pas d'utilisateur non privilégié
```

## Bonnes pratiques Go

- Multi-étapes : `golang:<version exacte>` pour construire, `distroless/static:nonroot` pour livrer.
- `CGO_ENABLED=0 go build -trimpath -ldflags "-s -w -X main.version=${VERSION}"` (leçon 2).
- `COPY go.* ./` et `go mod download` avant `COPY . .` ; caches montés pour `go build`.
- `.dockerignore` qui exclut `.git`, les artefacts et les secrets.
- `ENTRYPOINT` en forme tableau ; arrêt propre sur `SIGTERM`, plus court que le délai de l'orchestrateur.
- Le binaire comme sonde de santé ; `USER` non privilégié ; port au-dessus de 1024, qui fonctionne partout.
- La même version de Go dans l'image de build et dans `go.mod` (`toolchain`) : sinon la version de Go,
  et donc le binaire, dépendent de l'image (leçon 2, défi).

Le squelette d'un programme fait pour un conteneur : une sous-commande de sonde, un port au-dessus de 1024, un arrêt borné. Pour l'essayer ici, il s'envoie lui-même le `SIGTERM` que Docker lui enverrait.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"
)

const addr = "127.0.0.1:18089" // dans un conteneur : ":8080"

func main() {
	if len(os.Args) > 1 && os.Args[1] == "healthcheck" {
		os.Exit(healthcheck())
	}
	if err := run(); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}

func run() error {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()
	mux := http.NewServeMux()
	mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, r *http.Request) { fmt.Fprintln(w, "ok") })
	srv := &http.Server{Addr: addr, Handler: mux, ReadHeaderTimeout: 5 * time.Second}
	errc := make(chan error, 1)
	go func() { errc <- srv.ListenAndServe() }()

	go func() { // la démonstration : une sonde, puis « docker stop »
		time.Sleep(100 * time.Millisecond)
		fmt.Println("sonde :", healthcheck())
		syscall.Kill(os.Getpid(), syscall.SIGTERM)
	}()

	select {
	case err := <-errc:
		return err // port pris, par exemple
	case <-ctx.Done():
		fmt.Println("arrêt demandé")
	}
	sctx, cancel := context.WithTimeout(context.Background(), 5*time.Second) // < les 10 s de docker stop
	defer cancel()
	if err := srv.Shutdown(sctx); err != nil {
		return err
	}
	if err := <-errc; !errors.Is(err, http.ErrServerClosed) {
		return err
	}
	fmt.Println("arrêt terminé")
	return nil
}

func healthcheck() int {
	c := http.Client{Timeout: 2 * time.Second}
	resp, err := c.Get("http://" + addr + "/healthz")
	if err != nil {
		return 1
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return 1
	}
	return 0
}
```

Sortie :

```
sonde : 0
arrêt demandé
arrêt terminé
```

## Ce que je dois retenir

- Un binaire Go statique tient dans une image de quelques mégaoctets : multi-étapes, et `distroless/static`.
- `scratch` n'a ni certificats, ni fuseaux horaires, ni utilisateur ; *distroless* les fournit.
- L'ordre des couches et les caches montés font passer une reconstruction de 16,5 s à 1,7 s.
- `docker stop` envoie `SIGTERM` au processus 1 ; un shell en processus 1 fait attendre 10 s, puis tue.
- Sans `.git` dans le contexte, la version vient d'un argument de build.

---

➡️ [Exercices](exercices.md)
