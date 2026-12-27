# Leçon 8 — Sécurité et secrets

> Un service en production est exposé à trois sortes de risques.
> - **Son propre code** : les failles traitées au niveau 7 (injection, SSRF, authentification).
> - **Le code des autres** : des dépendances vulnérables, une chaîne d'approvisionnement compromise.
> - **Ses secrets** : mots de passe, jetons et clés, qui fuient par un dépôt, une image ou un journal.
>
> Cette leçon traite les deux dernières, avec les outils de l'écosystème Go : `govulncheck`, les sommes
> de contrôle des modules, la gestion du cycle de vie d'un secret. Elle se termine par la liste de
> durcissement d'un service, qui rassemble tout le niveau.

## Objectifs

- Trouver les vulnérabilités **réellement atteignables** dans le code et dans un binaire avec `govulncheck`.
- Comprendre ce qui protège la chaîne d'approvisionnement des modules Go, et ce qui ne la protège pas.
- Gérer un secret sur tout son cycle de vie : création, stockage, distribution, rotation, révocation.
- Savoir pourquoi un secret validé dans Git est compromis, même après suppression.
- Vérifier un jeton en temps constant, et mesurer pourquoi.
- Réduire la surface d'attaque d'un service, point par point.

## Explication

### Les vulnérabilités des dépendances : `govulncheck`

`govulncheck` (présenté en N5 L8) confronte les dépendances d'un module à la base de vulnérabilités de Go
(vuln.go.dev). Sa particularité est l'**analyse d'atteignabilité** : il ne se contente pas de dire « ce
module a une vulnérabilité », il cherche si **ton code appelle** la fonction vulnérable.

L'exemple le mesure avec une ancienne version de `golang.org/x/text` (v0.3.5), qui a plusieurs
vulnérabilités connues :

| Situation | Résultat | Code de sortie |
|---|---|---|
| le paquet `language` est importé, `language.Parse` n'est pas appelée | « Your code is affected by 0 vulnerabilities », avec 2 vulnérabilités dans les paquets importés et 2 dans les modules requis, signalées pour information | 0 |
| `language.Parse` est appelée sur une entrée de l'utilisateur | GO-2021-0113 (lecture hors limites), avec la **trace d'appel** : `svc.main calls language.Parse` | **3** |
| le **binaire** construit (`-mode binary`) | la même vulnérabilité, trouvée sans le code source | 3 |
| après `go get golang.org/x/text@latest` (v0.43.0) | « No vulnerabilities found » | 0 |

L'analyse d'atteignabilité réduit le bruit : on corrige d'abord ce qui est appelé. Mais une vulnérabilité
« non appelée » aujourd'hui peut le devenir au prochain commit. On met donc à jour **régulièrement**
(Dependabot, leçon 4), pas seulement quand `govulncheck` échoue.

En CI, `govulncheck ./...` échoue (code 3) si une vulnérabilité est atteignable (leçon 4). Le mode binaire sert
à vérifier un binaire **déjà publié** quand une nouvelle vulnérabilité est annoncée : faut-il republier ?

La bibliothèque standard est concernée aussi. Une vulnérabilité de `net/http` se corrige en changeant de
version de Go (`toolchain` dans `go.mod`, leçon 2). C'est une raison de suivre les versions correctives
(1.27.x).

D'où `govulncheck -mode binary` tire ses informations : les versions de modules inscrites dans le binaire. Ce programme les relit, puis les confronte à une petite liste. Il ne fait que la moitié du travail : il ignore si le code **appelle** la fonction fautive, ce que l'analyse d'atteignabilité ajoute.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require golang.org/x/text v0.3.5
```

```
# Fichier : go.sum
golang.org/x/text v0.3.5 h1:i6eZZ+zk0SOf0xgBpEpPD18qWcJda6q1sxt3S0kzyUQ=
golang.org/x/text v0.3.5/go.mod h1:5Zoc/QRtKVWzQhOtBMvqHzDpF6irO9z98xDceosuGiQ=
golang.org/x/tools v0.0.0-20180917221912-90fa682c2a6e/go.mod h1:n7NCudcB/nEzxVGmLbDWY5pfWTLqBcC2KZ6jyYvM4mQ=
```

```go
// Fichier : main.go
package main

import (
	"debug/buildinfo"
	"fmt"
	"go/version"
	"os"
	"strings"

	"golang.org/x/text/language"
)

// known : module → première version corrigée (deux entrées de la base, citées dans la leçon).
var known = map[string][]struct{ id, fixed string }{
	"golang.org/x/text": {{"GO-2021-0113", "v0.3.7"}, {"GO-2022-1059", "v0.3.8"}},
}

func main() {
	fmt.Println("paquet importé, utilisé sans Parse :", language.English)
	path, _ := os.Executable()
	info, err := buildinfo.ReadFile(path) // fonctionne sur n'importe quel binaire Go, sans son code source
	if err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println("bibliothèque standard :", version.Lang(info.GoVersion), "ou suivante")
	for _, dep := range info.Deps {
		fmt.Println("module :", dep.Path, dep.Version)
		for _, v := range known[dep.Path] {
			if older(dep.Version, v.fixed) {
				fmt.Println("  à examiner :", v.id, "corrigée en", v.fixed)
			}
		}
	}
}

// older compare deux versions vX.Y.Z simples, sans préversion (golang.org/x/mod/semver fait le cas général).
func older(a, b string) bool {
	var x, y [3]int
	fmt.Sscanf(strings.TrimPrefix(a, "v"), "%d.%d.%d", &x[0], &x[1], &x[2])
	fmt.Sscanf(strings.TrimPrefix(b, "v"), "%d.%d.%d", &y[0], &y[1], &y[2])
	for i := range x {
		if x[i] != y[i] {
			return x[i] < y[i]
		}
	}
	return false
}
```

Sortie :

```
$ go build -o svc . && ./svc
paquet importé, utilisé sans Parse : en
bibliothèque standard : go1.27 ou suivante
module : golang.org/x/text v0.3.5
  à examiner : GO-2021-0113 corrigée en v0.3.7
  à examiner : GO-2022-1059 corrigée en v0.3.8
```

### La chaîne d'approvisionnement des modules

Ce que l'outil `go` garantit :

- **`go.sum`** contient l'empreinte de chaque version de module utilisée. Un module dont le contenu ne
  correspond pas est refusé (N2 L9). `go mod verify` revérifie le cache local.
- **La base de sommes de contrôle** (`sum.golang.org`) est un journal public, en ajout seul, des empreintes
  de toutes les versions publiques. Le premier qui télécharge une version fixe son empreinte **pour tout le
  monde**. Un auteur, ou un attaquant qui prend son compte, ne peut pas servir un contenu différent à
  certains utilisateurs sans être détecté (leçon 1, le tag déplacé).
- **`go build` ne modifie jamais `go.mod`** (mode `-mod=readonly` par défaut). Une dépendance ne s'ajoute pas
  « toute seule » pendant un build.
- **Le téléchargement d'une version de Go** (`GOTOOLCHAIN`) est vérifié de la même façon.

Ce que l'outil `go` ne garantit **pas** :

- **qu'une dépendance est honnête.** La base garantit que tout le monde reçoit le **même** code, pas que ce
  code est sain. Une version malveillante publiée par son auteur sera la même pour tous.
- **qu'un nom est le bon.** Un module au nom presque identique (`github.com/sirupsen/logrus` contre une
  imitation) est un autre module, parfaitement vérifié.

D'où les règles :

- **peu de dépendances.** Chaque dépendance est du code exécuté avec les droits du service. La bibliothèque
  standard de Go couvre déjà HTTP, JSON, crypto et SQL ;
- **une revue de chaque nouvelle dépendance** : qui la maintient, depuis quand, avec quelles dépendances à
  elle (`go mod graph`), et pour quoi faire (`go mod why -m <module>`) ;
- **des modules privés hors de la base publique.** `GOPRIVATE=github.com/monentreprise/*` : ni le proxy
  public ni `sum.golang.org` ne sont interrogés pour eux. Leur nom ne fuit pas, et ils sont téléchargés
  directement, avec les identifiants Git.

L'empreinte `h1:` de `go.sum`, recalculée. C'est l'empreinte SHA-256 d'une liste triée : une ligne par fichier, avec l'empreinte et le nom de chacun. Changer un octet, ou ajouter un fichier, la change. Et l'autre risque, celui que `go.sum` ne voit pas : un nom presque identique.

#### Programme complet

```go
package main

import (
	"crypto/sha256"
	"encoding/base64"
	"fmt"
	"io/fs"
	"testing/fstest"
)

// hash1 suit la définition de l'empreinte h1 de go.sum ; WalkDir parcourt déjà en ordre lexical,
// ce qui suffit ici : ces fichiers sont tous au même niveau.
func hash1(prefix string, fsys fs.FS) (string, error) {
	h := sha256.New()
	err := fs.WalkDir(fsys, ".", func(p string, d fs.DirEntry, err error) error {
		if err != nil || d.IsDir() {
			return err
		}
		b, err := fs.ReadFile(fsys, p)
		if err != nil {
			return err
		}
		fmt.Fprintf(h, "%x  %s/%s\n", sha256.Sum256(b), prefix, p) // deux espaces
		return nil
	})
	return "h1:" + base64.StdEncoding.EncodeToString(h.Sum(nil)), err
}

// distance : le nombre de positions différentes, pour deux noms de même longueur.
func distance(a, b string) (n int) {
	if len(a) != len(b) {
		return max(len(a), len(b))
	}
	for i := range len(a) {
		if a[i] != b[i] {
			n++
		}
	}
	return n
}

func main() {
	mod := fstest.MapFS{
		"go.mod": {Data: []byte("module example.com/m\n")},
		"m.go":   {Data: []byte("package m\n")},
	}
	h, err := hash1("example.com/m@v1.0.0", mod)
	fmt.Println(h, err)
	mod["m.go"].Data = []byte("package m \n") // une espace de plus
	h, err = hash1("example.com/m@v1.0.0", mod)
	fmt.Println(h, err)

	known := "github.com/sirupsen/logrus"
	for _, name := range []string{"github.com/sirupsen/logrus", "github.com/sirupsem/logrus"} {
		if d := distance(name, known); d > 0 && d <= 2 {
			fmt.Println("suspect :", name, "ressemble à", known)
		} else {
			fmt.Println("connu   :", name)
		}
	}
}
```

Sortie :

```
h1:fCHMqo5ggHEQvwcrsN81zr5orRk5lClR36KRHpfUjKg= <nil>
h1:ZFaXvM54oJgbMOexNQHky+cdDOFmB67eZxpzVH5htB0= <nil>
connu   : github.com/sirupsen/logrus
suspect : github.com/sirupsem/logrus ressemble à github.com/sirupsen/logrus
```

### Le cycle de vie d'un secret

| Étape | Bonne pratique |
|---|---|
| **création** | aléatoire et long : `crypto/rand` (`rand.Text()` : au moins 128 bits), jamais `math/rand` ni un mot choisi par un humain |
| **stockage** | un gestionnaire de secrets (celui de l'hébergeur, ou un outil dédié), chiffré, avec des accès nominatifs et journalisés ; jamais Git, jamais une image (leçon 3), jamais un fichier de configuration validé (leçon 5) |
| **distribution** | un fichier monté au démarrage (`*_FILE`, leçon 5), ou une variable d'environnement à défaut |
| **usage** | lu une fois, jamais journalisé (leçon 6), jamais renvoyé dans une erreur |
| **rotation** | périodique, et **sans interruption** : le service accepte **deux** valeurs pendant la transition (l'ancienne et la nouvelle), puis on retire l'ancienne |
| **révocation** | immédiate en cas de doute ; on suppose compromis tout secret qui a pu être vu |

La rotation demande que le code sache vivre avec deux valeurs (un `Verifier` par jeton valide), et que la
configuration se recharge (leçon 5, défi) ou que le service redémarre sans interruption (leçon 9). Un secret
qu'on ne sait pas changer sans arrêter le service ne sera jamais changé.

Création, usage, rotation sans interruption et révocation d'un jeton. Le service ne garde que des empreintes. Chaque jeton a une date de fin : l'ancien reste valable pendant la transition, puis s'éteint tout seul.

#### Programme complet

```go
package main

import (
	"crypto/rand"
	"crypto/sha256"
	"crypto/subtle"
	"fmt"
	"time"
)

type entry struct {
	hash    [32]byte
	expires time.Time // zéro : sans limite
}

type Keys struct{ entries map[string]entry } // par identifiant public, journalisable

func (k *Keys) Create(id string) (secret string) {
	secret = rand.Text()
	k.entries[id] = entry{hash: sha256.Sum256([]byte(secret))}
	return secret // montré une seule fois : le service ne peut plus le retrouver
}

// Rotate crée le nouveau secret et laisse à l'ancien un délai de grâce.
func (k *Keys) Rotate(old, id string, now time.Time, grace time.Duration) string {
	e := k.entries[old]
	e.expires = now.Add(grace)
	k.entries[old] = e
	return k.Create(id)
}

func (k *Keys) Revoke(id string) { delete(k.entries, id) } // effet immédiat

func (k *Keys) Check(secret string, now time.Time) (id string, ok bool) {
	h := sha256.Sum256([]byte(secret))
	for name, e := range k.entries { // toutes les entrées, sans s'arrêter à la première qui convient
		match := subtle.ConstantTimeCompare(h[:], e.hash[:]) == 1
		if match && (e.expires.IsZero() || now.Before(e.expires)) {
			id, ok = name, true
		}
	}
	return id, ok
}

func main() {
	k := &Keys{entries: map[string]entry{}}
	now := time.Date(2026, 1, 1, 0, 0, 0, 0, time.UTC)
	v1 := k.Create("k1")
	v2 := k.Rotate("k1", "k2", now, time.Hour)
	fmt.Println("longueur :", len(v1), "; différents :", v1 != v2)
	for _, d := range []time.Duration{time.Minute, 2 * time.Hour} {
		id1, ok1 := k.Check(v1, now.Add(d))
		id2, ok2 := k.Check(v2, now.Add(d))
		fmt.Printf("après %-7v ancien %q %v, nouveau %q %v\n", d, id1, ok1, id2, ok2)
	}
	k.Revoke("k2") // compromis : pas de délai de grâce
	_, ok := k.Check(v2, now)
	fmt.Println("révoqué :", ok)
}
```

Sortie :

```
longueur : 26 ; différents : true
après 1m0s    ancien "k1" true, nouveau "k2" true
après 2h0m0s  ancien "" false, nouveau "k2" true
révoqué : false
```

### Un secret dans Git est compromis

Supprimer un fichier `.env` dans un commit ne le retire pas de l'**historique**. L'exemple le montre :
`git log -p -S` et `git grep` sur toutes les révisions retrouvent le mot de passe, alors qu'il n'est plus suivi
dans le dernier commit. Le dépôt a pu être cloné, mis en cache, sauvegardé, indexé.

La seule réponse sûre est la **révocation** : on change le secret, immédiatement. Réécrire l'historique
peut être utile ensuite, pour ne pas laisser traîner l'ancien, mais cela ne rend pas secret ce qui a été
publié.

La prévention : un `.gitignore` dès le premier commit (leçon 1), et un **analyseur de secrets** en CI et
avant chaque commit. Il en existe plusieurs, libres. Ils reconnaissent les formats de clés connus et les
chaînes à forte entropie.

Le principe d'un analyseur de secrets : un format connu (ici, un mot de passe dans une URL ou une clé privée PEM), ou une longue chaîne à forte **entropie**, c'est-à-dire dont les caractères sont très variés. Un vrai analyseur connaît beaucoup plus de formats, et parcourt aussi l'historique.

#### Programme complet

```go
package main

import (
	"fmt"
	"math"
	"regexp"
	"strings"
)

var formats = map[string]*regexp.Regexp{
	"mot de passe dans une URL": regexp.MustCompile(`://[^:/\s]+:[^@\s]+@`),
	"clé privée":                regexp.MustCompile(`-----BEGIN [A-Z ]*PRIVATE KEY-----`),
}
var word = regexp.MustCompile(`[A-Za-z0-9+/_-]{20,}`)

// entropy : bits d'information par caractère, d'après la fréquence de chacun.
func entropy(s string) (e float64) {
	for _, r := range uniq(s) {
		p := float64(strings.Count(s, string(r))) / float64(len(s))
		e -= p * math.Log2(p)
	}
	return e
}

func uniq(s string) (out []rune) {
	for _, r := range s {
		if !strings.ContainsRune(string(out), r) {
			out = append(out, r)
		}
	}
	return out
}

func main() {
	content := `ADDR=:8080
DATABASE_URL=postgres://app:Pr0d-s3cr3t@db.interne/app
API_KEY=Q7ZK2MWX9TBVLR4HNC6PJDFG3S
SEPARATEUR=========================
NOM=aaaaaaaaaaaaaaaaaaaaaaaa
-----BEGIN PRIVATE KEY-----`
	for i, line := range strings.Split(content, "\n") {
		for name, re := range formats {
			if re.MatchString(line) {
				fmt.Printf("ligne %d : %s\n", i+1, name)
			}
		}
		for _, w := range word.FindAllString(line, -1) {
			fmt.Printf("ligne %d : chaîne de %d caractères, entropie %.1f, suspecte=%v\n", i+1, len(w), entropy(w), entropy(w) > 4)
		}
	}
}
```

Sortie :

```
ligne 2 : mot de passe dans une URL
ligne 3 : chaîne de 26 caractères, entropie 4.7, suspecte=true
ligne 5 : chaîne de 24 caractères, entropie 0.0, suspecte=false
ligne 6 : clé privée
```

### Vérifier un jeton en temps constant

N7 L8 l'a posé comme règle ; l'exemple le mesure. Pour un jeton attendu de 4 096 octets :

| Comparaison | Différence au premier octet | Différence au dernier octet |
|---|---|---|
| `got == want` | 3,9 ns | 65 ns |
| `subtle.ConstantTimeCompare` sur les empreintes SHA-256 | 12,7 µs | 12,7 µs |

La comparaison ordinaire s'arrête dès qu'elle trouve une différence. Son temps révèle donc **à peu près combien
de caractères du début sont corrects**. « À peu près », car sur cette machine (amd64) elle avance par **blocs**
de plusieurs octets, et non octet par octet. Mesuré, pour 4 096 octets : une différence en position 0 ou 63
prend le même temps (3,8 ns), en position 64 un peu plus (5,1 ns), en position 1 024 bien plus (19 ns). Avec un
jeton de 26 caractères, l'écart se réduit à 3,3 ns contre 5,9 ns.

Exploiter une si petite différence à travers un réseau est difficile. Mais la règle ne dépend pas de cette
difficulté : la fuite existe, elle change avec la machine et la version de Go, et la corriger tient en une ligne.
La comparaison en temps constant prend le même temps quelle que soit la position de la différence.

Comparer les **empreintes** (SHA-256) plutôt que les jetons a deux avantages :

- les deux valeurs comparées ont toujours la même longueur (32 octets), ce qui évite de révéler la
  longueur du jeton attendu ;
- le service ne garde en mémoire que l'empreinte.

Le coût (12,7 µs ici) vient du hachage de 4 Kio. Pour un jeton réaliste de 26 caractères, il est négligeable.

Les fonctions de la bibliothèque standard et leurs limites. `ConstantTimeCompare` renvoie tout de suite 0 si les longueurs diffèrent : comparer des empreintes de 32 octets l'évite. Pour la signature d'un message, on compare des HMAC avec `hmac.Equal`.

#### Programme complet

```go
package main

import (
	"crypto/hmac"
	"crypto/sha256"
	"crypto/subtle"
	"encoding/hex"
	"fmt"
)

func sign(key, msg []byte) []byte {
	m := hmac.New(sha256.New, key)
	m.Write(msg)
	return m.Sum(nil)
}

func main() {
	want := []byte("JETON-ATTENDU")
	for _, got := range []string{"JETON-ATTENDU", "XETON-ATTENDU", "JETON-ATTENDX", "JETON"} {
		direct := subtle.ConstantTimeCompare([]byte(got), want)
		g, w := sha256.Sum256([]byte(got)), sha256.Sum256(want)
		hashed := subtle.ConstantTimeCompare(g[:], w[:])
		fmt.Printf("%-14s direct=%d empreintes=%d\n", got, direct, hashed)
	}

	// Un appel entrant signé (webhook) : la signature arrive en hexadécimal, dans un en-tête.
	key, body := []byte("clé partagée"), []byte(`{"amount":10}`)
	header := hex.EncodeToString(sign(key, body))
	got, err := hex.DecodeString(header)
	fmt.Println("signature valable :", err == nil && hmac.Equal(got, sign(key, body)))
	fmt.Println("corps modifié     :", hmac.Equal(got, sign(key, []byte(`{"amount":99}`))))
}
```

Sortie :

```
JETON-ATTENDU  direct=1 empreintes=1
XETON-ATTENDU  direct=0 empreintes=0
JETON-ATTENDX  direct=0 empreintes=0
JETON          direct=0 empreintes=0
signature valable : true
corps modifié     : false
```

### Réduire la surface d'attaque

La surface d'attaque est tout ce qu'un attaquant peut atteindre. La liste de durcissement d'un service Go,
qui rassemble le niveau :

| Point | Leçon |
|---|---|
| délais (`ReadHeaderTimeout`…) et limites de taille sur le serveur HTTP | N7 L9 |
| `/debug/pprof` et `/metrics` sur l'adresse d'administration seulement | N10 L10, N11 L4, leçon 7 |
| image *distroless* `nonroot`, système de fichiers en lecture seule, aucune capacité | leçon 3 |
| binaire statique, `-trimpath` (pas de chemins de la machine de build) | leçon 2 |
| ports publiés sur `127.0.0.1` en local ; base de données jamais exposée | leçon 3 |
| configuration validée au démarrage ; secrets par fichier | leçon 5 |
| aucun secret ni donnée personnelle dans les journaux | leçon 6 |
| `govulncheck` en CI, dépendances à jour, versions correctives de Go | cette leçon, leçon 4 |
| CI aux permissions minimales, actions épinglées | leçon 4 |
| TLS pour tout trafic qui sort de la machine | N7 L11 |
| requêtes SQL paramétrées | N8 L2 |
| URL sortantes validées (SSRF) | N7 L9 |

Une partie de la liste peut se vérifier par le code, au démarrage ou dans un test : ici les délais, les limites et l'adresse d'administration d'un `http.Server`.

#### Programme complet

```go
package main

import (
	"fmt"
	"net"
	"net/http"
	"time"
)

// audit renvoie les points faibles d'une configuration ; une liste vide ne prouve pas que tout va bien.
func audit(public, admin *http.Server) (issues []string) {
	add := func(bad bool, msg string) {
		if bad {
			issues = append(issues, msg)
		}
	}
	add(public.ReadHeaderTimeout == 0 && public.ReadTimeout == 0, "aucun délai de lecture des en-têtes (Slowloris)")
	add(public.IdleTimeout == 0 && public.ReadTimeout == 0, "connexions inactives gardées sans limite")
	add(public.Handler == nil, "Handler nil : http.DefaultServeMux, où net/http/pprof s'enregistre")
	host, _, err := net.SplitHostPort(admin.Addr)
	ip := net.ParseIP(host)
	add(err != nil || ip == nil || !ip.IsLoopback(), "administration ouverte au-delà de la machine : "+admin.Addr)
	return issues
}

func main() {
	fmt.Println("== par défaut")
	for _, i := range audit(&http.Server{Addr: ":8080"}, &http.Server{Addr: ":6060"}) {
		fmt.Println("-", i)
	}
	fmt.Println("== durcie")
	public := &http.Server{Addr: ":8080", Handler: http.NewServeMux(),
		ReadHeaderTimeout: 5 * time.Second, IdleTimeout: time.Minute}
	fmt.Println(len(audit(public, &http.Server{Addr: "127.0.0.1:6060"})), "point")
}
```

Sortie :

```
== par défaut
- aucun délai de lecture des en-têtes (Slowloris)
- connexions inactives gardées sans limite
- Handler nil : http.DefaultServeMux, où net/http/pprof s'enregistre
- administration ouverte au-delà de la machine : :6060
== durcie
0 point
```

### Signer ce qu'on publie

`SHA256SUMS` (leçon 2) prouve qu'un fichier n'a pas été modifié **depuis** la publication du fichier de
sommes, mais pas **qui** l'a publié. Une **signature** le prouve. L'écosystème des conteneurs utilise
couramment Sigstore (`cosign`) en mode « sans clé ». En CI, le job reçoit une identité temporaire de GitHub
(`permissions: id-token: write`, leçon 4), signe l'image ou les sommes, et la signature est inscrite dans un
journal public. L'utilisateur vérifie que l'artefact a été signé par **ce** workflow, de **ce** dépôt.

Cette partie n'a pas été exécutée pour le cours : elle demande une vraie CI et un vrai registre. L'exercice
défi la met en œuvre dans ton dépôt de test.

La différence entre une somme et une signature, avec `crypto/ed25519`. L'attaquant qui remplace le fichier recalcule la somme sans peine ; il ne peut pas refaire la signature sans la clé privée. (Sigstore ajoute à ce principe la gestion des identités et un journal public.)

#### Programme complet

```go
package main

import (
	"crypto/ed25519"
	"crypto/sha256"
	"fmt"
	"log"
)

func sums(name string, content []byte) []byte {
	return fmt.Appendf(nil, "%x  %s\n", sha256.Sum256(content), name)
}

func main() {
	pub, priv, err := ed25519.GenerateKey(nil) // nil : la source aléatoire sûre du système
	if err != nil {
		log.Fatal(err)
	}
	binary := []byte("binaire v1.3.0")
	list := sums("svc", binary)
	sig := ed25519.Sign(priv, list) // publiée à côté de SHA256SUMS

	fmt.Println("== authentique")
	check(pub, binary, list, sig)

	fmt.Println("== fichier ET sommes remplacés")
	evil := []byte("binaire piégé")
	check(pub, evil, sums("svc", evil), sig)
	fmt.Println("tailles : clé publique", len(pub), "octets, signature", len(sig), "octets")
}

func check(pub ed25519.PublicKey, binary, list, sig []byte) {
	fmt.Println("somme correcte     :", string(sums("svc", binary)) == string(list))
	fmt.Println("signature correcte :", ed25519.Verify(pub, list, sig))
}
```

Sortie :

```
== authentique
somme correcte     : true
signature correcte : true
== fichier ET sommes remplacés
somme correcte     : true
signature correcte : false
tailles : clé publique 32 octets, signature 64 octets
```

## Exemple

Trois démonstrations : une dépendance vulnérable vue par `govulncheck`, un secret retrouvé dans
l'historique Git, et la vérification d'un jeton en temps constant.

**1. `govulncheck`.** Un programme qui importe `golang.org/x/text@v0.3.5` sans appeler `language.Parse` :

```go
package main

import (
	"fmt"

	"golang.org/x/text/language"
)

func main() {
	fmt.Println(language.English) // le paquet est importé, mais language.Parse n'est pas appelée
}
```

```
$ go run golang.org/x/vuln/cmd/govulncheck@v1.6.0 ./...
=== Symbol Results ===

No vulnerabilities found.

Your code is affected by 0 vulnerabilities.
This scan also found 2 vulnerabilities in packages you import and 2
vulnerabilities in modules you require, but your code doesn't appear to call
these vulnerabilities.
Use '-show verbose' for more details.
```

La même chose, en appelant `language.Parse` sur une entrée de l'utilisateur :

```go
func main() {
	// Une étiquette de langue venue de l'utilisateur (l'en-tête Accept-Language, par exemple).
	tag, err := language.Parse(os.Args[1])
	fmt.Println(tag, err)
}
```

```
$ go run golang.org/x/vuln/cmd/govulncheck@v1.6.0 ./...
=== Symbol Results ===

Vulnerability #1: GO-2021-0113
    Out-of-bounds read in golang.org/x/text/language
  More info: https://pkg.go.dev/vuln/GO-2021-0113
  Module: golang.org/x/text
    Found in: golang.org/x/text@v0.3.5
    Fixed in: golang.org/x/text@v0.3.7
    Example traces found:
      #1: cmd/svc/main.go:12:28: svc.main calls language.Parse

Your code is affected by 1 vulnerability from 1 module.
[…]
exit status 3
$ go build -o bin/svc ./cmd/svc && go run golang.org/x/vuln/cmd/govulncheck@v1.6.0 -mode binary bin/svc
Vulnerability #1: GO-2021-0113
Your code is affected by 1 vulnerability from 1 module.
$ go get golang.org/x/text@latest && go run golang.org/x/vuln/cmd/govulncheck@v1.6.0 ./...
go: upgraded golang.org/x/text v0.3.5 => v0.43.0
No vulnerabilities found.
$ go mod verify
all modules verified
```

(`-show verbose` détaille les vulnérabilités non atteignables, par exemple GO-2022-1059, un déni de service
par un en-tête `Accept-Language` forgé, corrigé en v0.3.8.)

**2. Le secret dans l'historique.**

```bash
git init -q -b main
echo "# svc" > README.md
printf 'DATABASE_URL=postgres://app:Pr0d-s3cr3t@db.interne/app\n' > .env
git add . && git commit -qm "feat: première version"     # l'erreur
git rm -q --cached .env && echo ".env" > .gitignore       # la « correction »
git add .gitignore && git commit -qm "chore: ne plus suivre .env"
```

```
$ git ls-files
.gitignore
README.md
$ git log -p --all -S 'Pr0d-s3cr3t' --format='%h %s' | grep -E '^[0-9a-f]{7} |Pr0d'
b62d0ad chore: ne plus suivre .env
-DATABASE_URL=postgres://app:Pr0d-s3cr3t@db.interne/app
e783688 feat: première version
+DATABASE_URL=postgres://app:Pr0d-s3cr3t@db.interne/app
$ git grep -n 'Pr0d-s3cr3t' $(git rev-list --all)
e7836885cf624eb30c65ce1c0cc551e41515abf2:.env:1:DATABASE_URL=postgres://app:Pr0d-s3cr3t@db.interne/app
```

**3. Le jeton.**

```go.mod
// Fichier : go.mod
module example.com/svc

go 1.27
```

```go
// Fichier : internal/auth/auth.go
// Package auth : vérifier un jeton d'API sans fuite par le temps, et en générer un.
package auth

import (
	"crypto/rand"
	"crypto/sha256"
	"crypto/subtle"
)

// NewToken renvoie un jeton aléatoire, imprévisible (crypto/rand, jamais math/rand).
func NewToken() string { return rand.Text() } // 26 caractères, au moins 128 bits d'aléa

// Verifier ne garde que l'empreinte du jeton attendu : une fuite de la mémoire ou d'une sauvegarde
// ne donne pas le jeton lui-même.
type Verifier struct{ want [32]byte }

func NewVerifier(token string) Verifier { return Verifier{sha256.Sum256([]byte(token))} }

// Check compare en temps constant : la durée ne dépend pas du nombre de caractères corrects.
func (v Verifier) Check(got string) bool {
	h := sha256.Sum256([]byte(got))
	return subtle.ConstantTimeCompare(h[:], v.want[:]) == 1
}

// CheckNaive : la comparaison ordinaire s'arrête au premier bloc différent.
func CheckNaive(got, want string) bool { return got == want }
```

```go
// Fichier : internal/auth/auth_test.go
package auth

import (
	"strings"
	"testing"
)

func TestCheck(t *testing.T) {
	tok := NewToken()
	v := NewVerifier(tok)
	if !v.Check(tok) || v.Check(tok+"x") || v.Check("") {
		t.Fatal("vérification incorrecte")
	}
	if len(tok) != 26 || NewToken() == tok {
		t.Fatalf("jeton : %q", tok)
	}
}

var sink bool

// Le temps de la comparaison naïve dépend de la position de la première différence.
func BenchmarkCompare(b *testing.B) {
	want := strings.Repeat("a", 4096)
	early := "b" + want[1:]          // différent dès le premier octet
	late := want[:len(want)-1] + "b" // différent au dernier octet
	v := NewVerifier(want)
	for _, tc := range []struct{ name, got string }{{"premier-octet", early}, {"dernier-octet", late}} {
		b.Run("naïve/"+tc.name, func(b *testing.B) {
			for b.Loop() {
				sink = CheckNaive(tc.got, want)
			}
		})
		b.Run("constant/"+tc.name, func(b *testing.B) {
			for b.Loop() {
				sink = v.Check(tc.got)
			}
		})
	}
}
```

```
$ go test -run XXX -bench Compare -count 5 ./internal/auth/      # médianes
BenchmarkCompare/naïve/premier-octet-8       3.86 ns/op
BenchmarkCompare/naïve/dernier-octet-8      65.3  ns/op
BenchmarkCompare/constant/premier-octet-8   12689 ns/op
BenchmarkCompare/constant/dernier-octet-8   12728 ns/op
```

## Explication du code

| Élément | Rôle |
|---|---|
| `rand.Text()` (`crypto/rand`) | Un jeton de 26 caractères en base 32 : au moins 128 bits d'aléa, imprévisible. `math/rand` est fait pour la simulation, et une graine connue (ou devinée) redonne la même suite. |
| `Verifier{want [32]byte}` | Seule l'empreinte du jeton est gardée. |
| `sha256.Sum256` des deux côtés | Deux valeurs de 32 octets : la comparaison ne dépend pas de la longueur du jeton proposé. |
| `subtle.ConstantTimeCompare(…) == 1` | Parcourt tous les octets, sans branche dépendant des données. Elle renvoie 1 si égales. |
| `CheckNaive` | `==` sur des `string` : le moyen le plus court de comparer, et le plus bavard sur le temps. |
| `early` / `late` dans le benchmark | Même longueur, une différence au début ou à la fin : seule la position change, et la comparaison naïve passe de 3,9 à 65 ns. |
| `-mode binary` | `govulncheck` lit les informations de construction du binaire (leçon 2) : versions des modules et symboles présents. |
| `git log -p -S chaîne` | Les commits qui ajoutent ou retirent une chaîne, avec leurs diffs. |

## Erreurs fréquentes

1. **Ignorer `govulncheck`** parce que « la vulnérabilité n'est pas appelée », et ne jamais mettre à jour.
2. **Ajouter une dépendance pour une fonction de dix lignes**, sans regarder qui la maintient.
3. **Croire que `go.sum` garantit qu'une dépendance est saine** : il garantit seulement qu'elle est la même
   pour tous.
4. **Un secret validé dans Git**, « corrigé » par un commit de suppression, sans révocation.
5. **Un secret qu'on ne sait pas changer** sans arrêter le service.
6. **`math/rand` pour un jeton**, un identifiant de session ou un sel.
7. **`==` pour comparer un jeton** ou une signature.
8. **Des modules privés interrogés sur le proxy public** : leurs noms fuient, et le téléchargement échoue.
9. **Ne jamais changer de version corrective de Go** : les failles de la bibliothèque standard restent.

L'erreur 6. Un jeton tiré avec `math/rand` et une graine devinable, ici l'heure de démarrage à la seconde près : l'attaquant essaie toutes les graines d'une heure et retrouve le jeton.

#### Programme complet

```go
package main

import (
	crand "crypto/rand"
	"fmt"
	"math/rand/v2"
	"time"
)

const letters = "ABCDEFGHIJKLMNOPQRSTUVWXYZ234567"

func weak(seed int64) string {
	r := rand.New(rand.NewPCG(uint64(seed), 0))
	b := make([]byte, 26)
	for i := range b {
		b[i] = letters[r.IntN(len(letters))]
	}
	return string(b)
}

func main() {
	started := time.Date(2026, 1, 1, 9, 41, 7, 0, time.UTC)
	token := weak(started.Unix())
	fmt.Println("jeton faible :", token) // il a l'air aléatoire

	// L'attaquant sait seulement que le service a démarré entre 9 h et 10 h.
	from := time.Date(2026, 1, 1, 9, 0, 0, 0, time.UTC).Unix()
	for i := range int64(3600) {
		if weak(from+i) == token {
			fmt.Println("retrouvé après", i+1, "essais")
			break
		}
	}
	fmt.Println("crypto/rand  :", len(crand.Text()), "caractères, aucune graine à deviner")
}
```

Sortie :

```
jeton faible : JQTHWZ45267LCMTCQCHRJZGJZD
retrouvé après 2468 essais
crypto/rand  : 26 caractères, aucune graine à deviner
```

## Bonnes pratiques Go

- `govulncheck ./...` en CI ; `-mode binary` sur les binaires publiés quand une alerte tombe.
- Dependabot (ou équivalent) pour `gomod`, `github-actions` et les images de base ; versions correctives de
  Go suivies (`toolchain`).
- Peu de dépendances, chacune revue (`go mod why`, `go mod graph`) ; `GOPRIVATE` pour les modules privés.
- Secrets créés par `crypto/rand`, stockés dans un gestionnaire de secrets, montés en fichier, jamais
  journalisés, et changeables sans interruption.
- Un analyseur de secrets en CI ; en cas de fuite : révoquer d'abord, nettoyer ensuite.
- `subtle.ConstantTimeCompare` (ou `hmac.Equal`) sur des empreintes pour tout secret comparé.
- La liste de durcissement relue à chaque nouveau service.

Le chargement d'un secret par fichier, avec les contrôles utiles : droits, longueur, et un type qui ne s'affiche jamais, ni par `fmt` ni en JSON ni dans un journal.

#### Programme complet

```go
package main

import (
	"crypto/rand"
	"encoding/json"
	"fmt"
	"log/slog"
	"os"
	"path/filepath"
	"strings"
)

// Secret garde sa valeur privée ; toutes les façons courantes de l'afficher donnent un masque.
type Secret struct{ v string }

func (Secret) String() string               { return "[masqué]" }
func (Secret) GoString() string             { return "[masqué]" } // %#v
func (Secret) MarshalText() ([]byte, error) { return []byte("[masqué]"), nil }
func (Secret) LogValue() slog.Value         { return slog.StringValue("[masqué]") }
func (s Secret) Reveal() string             { return s.v } // facile à chercher dans une revue

func Load(path string) (Secret, error) {
	info, err := os.Stat(path)
	if err != nil {
		return Secret{}, err
	}
	if perm := info.Mode().Perm(); perm&0o077 != 0 {
		return Secret{}, fmt.Errorf("%s : droits %o, lisible par d'autres", filepath.Base(path), perm)
	}
	b, err := os.ReadFile(path)
	if err != nil {
		return Secret{}, err
	}
	s := strings.TrimSpace(string(b))
	if len(s) < 20 {
		return Secret{}, fmt.Errorf("%s : %d caractères, 20 au moins", filepath.Base(path), len(s)) // jamais la valeur
	}
	return Secret{s}, nil
}

func main() {
	dir, err := os.MkdirTemp("", "secret")
	if err != nil {
		fmt.Println(err)
		return
	}
	defer os.RemoveAll(dir)
	p := filepath.Join(dir, "api_token")
	os.WriteFile(p, []byte(rand.Text()+"\n"), 0o600)
	s, err := Load(p)
	fmt.Println("chargé :", s, err, "; longueur", len(s.Reveal()))
	fmt.Printf("%v %+v %#v\n", s, s, s)
	b, _ := json.Marshal(map[string]any{"token": s})
	fmt.Println(string(b))

	os.Chmod(p, 0o644)
	_, err = Load(p)
	fmt.Println(err)
}
```

Sortie :

```
chargé : [masqué] <nil> ; longueur 26
[masqué] [masqué] [masqué]
{"token":"[masqué]"}
api_token : droits 644, lisible par d'autres
```

## Ce que je dois retenir

- `govulncheck` dit si **ton code appelle** une fonction vulnérable ; si c'est le cas, code de sortie 3.
- `go.sum` et `sum.golang.org` garantissent que tout le monde reçoit le même code, pas qu'il est sain.
- Un secret a un cycle de vie ; un secret qu'on ne peut pas changer sans arrêt finit par fuir pour de bon.
- Un secret validé dans Git reste dans l'historique : il est compromis, on le révoque.
- `==` sur un jeton fuit par le temps (3,9 ns contre 65 ns selon la position de l'erreur).

---

➡️ [Exercices](exercices.md)
