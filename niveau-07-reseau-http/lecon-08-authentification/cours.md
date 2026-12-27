# Leçon 8 — Authentification

> L'authentification est le domaine où un code qui « marche » peut être catastrophiquement faux :
> un mot de passe haché avec SHA-256, un jeton comparé avec `==`, un message d'erreur qui dit « cet
> email n'existe pas », un cookie sans `HttpOnly`. Aucun test fonctionnel ne détecte ces fautes ;
> seuls des **principes** les évitent. Cette leçon les pose, avec la bibliothèque standard et
> `golang.org/x/crypto` — et la règle d'or : **ne jamais inventer sa propre cryptographie**.

## Objectifs

1. Stocker des mots de passe correctement (bcrypt ou argon2id), et dimensionner leur coût.
2. Gérer des sessions par jetons aléatoires et cookies sûrs.
3. Comprendre les jetons signés (JWT) et les clés d'API, et leurs compromis.
4. Éviter les fuites d'information (énumération, comparaisons non constantes).

## Explication

### Authentifier, autoriser

- **Authentification** : *qui* êtes-vous ? (mot de passe, jeton, certificat) — échec → **401**.
- **Autorisation** : avez-vous le *droit* ? (rôle, propriétaire de la ressource) — échec → **403** (ou
  404, leçon 5).

Cette leçon traite la première ; la seconde est une règle métier, vérifiée dans le service.

#### Programme complet

```go
package main

import (
	"context"
	"fmt"
	"net/http"
	"net/http/httptest"
	"strings"
)

type user struct {
	name  string
	admin bool
}

type userKey struct{}

// authenticate : QUI ? Sans identité reconnue, 401 et l'indication du moyen de s'identifier.
func authenticate(lookup func(token string) (user, bool), next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		token, ok := strings.CutPrefix(r.Header.Get("Authorization"), "Bearer ")
		u, known := lookup(token)
		if !ok || !known {
			w.Header().Set("WWW-Authenticate", "Bearer")
			http.Error(w, "authentification requise", http.StatusUnauthorized)
			return
		}
		next.ServeHTTP(w, r.WithContext(context.WithValue(r.Context(), userKey{}, u)))
	})
}

// authorize : A-T-IL LE DROIT ? L'identité est déjà établie.
func authorize(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if u, _ := r.Context().Value(userKey{}).(user); !u.admin {
			http.Error(w, "réservé aux administrateurs", http.StatusForbidden)
			return
		}
		next.ServeHTTP(w, r)
	})
}

func main() {
	tokens := map[string]user{"t-awa": {"awa", true}, "t-bob": {"bob", false}} // simulé ; voir « Les sessions »
	lookup := func(t string) (user, bool) { u, ok := tokens[t]; return u, ok }
	h := authenticate(lookup, authorize(http.HandlerFunc(func(w http.ResponseWriter, _ *http.Request) {
		fmt.Fprint(w, "tableau de bord")
	})))
	for _, auth := range []string{"", "Bearer inconnu", "Bearer t-bob", "Bearer t-awa"} {
		req := httptest.NewRequest("GET", "/admin", nil)
		req.Header.Set("Authorization", auth)
		rec := httptest.NewRecorder()
		h.ServeHTTP(rec, req)
		fmt.Printf("%-16q %d %q %s\n", auth, rec.Code, rec.Body, rec.Header().Get("WWW-Authenticate"))
	}
}
```

Sortie :

```
""               401 "authentification requise\n" Bearer
"Bearer inconnu" 401 "authentification requise\n" Bearer
"Bearer t-bob"   403 "réservé aux administrateurs\n" 
"Bearer t-awa"   200 "tableau de bord"
```

### Les mots de passe : un hachage **lent**

On ne stocke **jamais** un mot de passe, ni chiffré (une clé de déchiffrement peut fuir), ni haché avec
une fonction rapide (`sha256`). Une fonction de hachage rapide permet à un attaquant qui a volé la base
d'essayer des **milliards** de mots de passe par seconde sur une carte graphique.

On utilise une fonction de dérivation **volontairement lente** et **salée** :

| Algorithme | Où | Remarque |
|---|---|---|
| **argon2id** | `golang.org/x/crypto/argon2` | le choix recommandé aujourd'hui (coûteux en mémoire, résiste aux GPU) |
| **bcrypt** | `golang.org/x/crypto/bcrypt` | éprouvé, simple ; mots de passe limités à 72 octets |
| scrypt | `golang.org/x/crypto/scrypt` | coûteux en mémoire |
| PBKDF2 | `crypto/pbkdf2` (stdlib, Go 1.24) | quand une norme l'impose (FIPS) ; nombre d'itérations très élevé requis |

Le **sel** (une valeur aléatoire par mot de passe) empêche les tables précalculées et fait que deux
utilisateurs au même mot de passe ont des hachages différents. bcrypt le génère et le stocke **dans**
le hachage : on n'a rien à gérer.

Le **coût** est le paramètre de sécurité. Mesuré sur la machine de rédaction :

| Coût bcrypt | Une vérification |
|---|---|
| 4 (minimum, tests seulement) | 1,7 ms |
| 10 (défaut) | 62 ms |
| 12 | 247 ms |

Chaque +1 double le temps — pour vous **et** pour l'attaquant. On vise de l'ordre de 100 à 300 ms par
connexion, et on remonte le coût avec les années. Revers : la connexion devient une opération coûteuse,
qu'il faut **protéger contre les abus** (limite de débit par compte et par IP, leçon 3).

Avec `argon2`, le sel et les paramètres sont à votre charge : on les stocke **avec** l'empreinte, sinon on ne pourra plus vérifier le jour où l'on augmente le coût. Les paramètres du programme (1 passe, 64 Mio, 4 fils) sont ceux que propose la documentation du paquet pour `IDKey` ; ils se mesurent sur la machine de production, comme le coût de bcrypt.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require golang.org/x/crypto v0.52.0

require golang.org/x/sys v0.45.0 // indirect
```

```go
// Fichier : main.go
package main

import (
	"crypto/pbkdf2"
	"crypto/rand"
	"crypto/sha256"
	"crypto/subtle"
	"errors"
	"fmt"
	"strings"

	"golang.org/x/crypto/argon2"
	"golang.org/x/crypto/bcrypt"
)

// hashed garde tout ce qu'il faut pour vérifier plus tard.
type hashed struct {
	salt, key    []byte
	time, memory uint32
	threads      uint8
}

func hash(password string) hashed {
	h := hashed{salt: make([]byte, 16), time: 1, memory: 64 * 1024, threads: 4} // memory en Kio
	rand.Read(h.salt)                                                           // ne rend jamais d'erreur depuis Go 1.24
	h.key = argon2.IDKey([]byte(password), h.salt, h.time, h.memory, h.threads, 32)
	return h
}

func (h hashed) verify(password string) bool {
	got := argon2.IDKey([]byte(password), h.salt, h.time, h.memory, h.threads, uint32(len(h.key)))
	return subtle.ConstantTimeCompare(got, h.key) == 1
}

func main() {
	h := hash("cheval agrafe pile")
	fmt.Println("argon2id :", h.verify("cheval agrafe pile"), h.verify("cheval agrafe face"))

	// bcrypt : sel et coût sont dans le hachage.
	old, err := bcrypt.GenerateFromPassword([]byte("cheval agrafe pile"), bcrypt.MinCost)
	if err != nil {
		panic(err)
	}
	err = bcrypt.CompareHashAndPassword(old, []byte("autre"))
	fmt.Println("bcrypt   :", errors.Is(err, bcrypt.ErrMismatchedHashAndPassword))
	// À la connexion, le mot de passe est en clair en mémoire : l'occasion de remonter le coût.
	if cost, _ := bcrypt.Cost(old); cost < bcrypt.DefaultCost {
		fmt.Println("           coût", cost, "→ à rehacher au coût", bcrypt.DefaultCost)
	}
	_, err = bcrypt.GenerateFromPassword([]byte(strings.Repeat("é", 37)), bcrypt.MinCost) // 37 lettres, 74 octets
	fmt.Println("          ", err)

	// PBKDF2, bibliothèque standard.
	key, err := pbkdf2.Key(sha256.New, "cheval agrafe pile", h.salt, 600_000, 32)
	fmt.Println("pbkdf2   :", len(key), "octets", err)
}
```

Sortie :

```
argon2id : true false
bcrypt   : true
           coût 4 → à rehacher au coût 10
           bcrypt: password length exceeds 72 bytes
pbkdf2   : 32 octets <nil>
```

### Ne rien révéler

- **Un seul message** pour « email inconnu » et « mauvais mot de passe » : sinon l'attaquant découvre
  quels comptes existent (énumération).
- **Le même temps** dans les deux cas : vérifier un hachage factice quand l'email est inconnu, sinon la
  réponse instantanée trahit l'absence du compte.
- **Comparaisons en temps constant** pour les secrets (jetons, signatures) : `crypto/subtle.
  ConstantTimeCompare` ou `hmac.Equal`. Un `==` s'arrête au premier octet différent, et le temps de
  réponse révèle combien d'octets étaient justes.

Le programme compte les octets examinés, au lieu de mesurer un temps : c'est cette différence de travail que l'attaquant devine au chronomètre.

#### Programme complet

```go
package main

import (
	"crypto/subtle"
	"fmt"
)

// naive imite ce que fait une comparaison ordinaire : s'arrêter à la première différence.
func naive(a, b string) (equal bool, looked int) {
	if len(a) != len(b) {
		return false, 0
	}
	for i := range len(a) {
		looked++
		if a[i] != b[i] {
			return false, looked
		}
	}
	return true, looked
}

func main() {
	const secret = "k7Qx92"
	for _, guess := range []string{"aaaaaa", "kaaaaa", "k7Qaaa", "k7Qx92", "court"} {
		ok, looked := naive(guess, secret)
		constant := subtle.ConstantTimeCompare([]byte(guess), []byte(secret)) == 1
		fmt.Printf("%-7s naïve : %-5t après %d octets | temps constant : %t\n", guess, ok, looked, constant)
	}
	// À longueurs différentes, ConstantTimeCompare rend 0 tout de suite :
	// la longueur du secret n'est pas protégée.
}
```

Sortie :

```
aaaaaa  naïve : false après 1 octets | temps constant : false
kaaaaa  naïve : false après 2 octets | temps constant : false
k7Qaaa  naïve : false après 4 octets | temps constant : false
k7Qx92  naïve : true  après 6 octets | temps constant : true
court   naïve : false après 0 octets | temps constant : false
```

### Les sessions

Après la connexion, le serveur crée une **session** : un jeton **aléatoire** (`crypto/rand`, 128 bits
au moins — `rand.Text()`), associé côté serveur à l'utilisateur et à une échéance. Le jeton est envoyé
dans un **cookie** :

| Attribut | Protège contre |
|---|---|
| `HttpOnly` | le vol du jeton par un script injecté (XSS) |
| `Secure` | l'envoi en clair sur HTTP |
| `SameSite=Lax` (ou `Strict`) | l'envoi du cookie depuis un autre site (CSRF) |
| `Path=/`, `MaxAge` | la portée et la durée |

Côté serveur, on stocke une **empreinte** du jeton (SHA-256) plutôt que le jeton lui-même : une fuite
de la table des sessions ne donne pas de jetons utilisables. (Un hachage rapide suffit ici : le jeton
est long et aléatoire, il n'y a rien à deviner par force brute.)

Avantages des sessions : révocables **immédiatement** (déconnexion, compte suspendu), jeton opaque,
rien de sensible chez le client. Inconvénient : un stockage partagé si plusieurs instances du service.

#### Programme complet

```go
package main

import (
	"crypto/rand"
	"crypto/sha256"
	"fmt"
	"net/http"
	"net/http/httptest"
	"strings"
	"time"
)

type session struct {
	user    string
	expires time.Time
}

// store : la clé est l'empreinte du jeton, jamais le jeton. (Un verrou serait nécessaire dans un serveur.)
type store struct {
	now  func() time.Time
	byID map[[32]byte]session
}

func (s *store) create(user string, ttl time.Duration) (token string) {
	token = rand.Text()
	s.byID[sha256.Sum256([]byte(token))] = session{user, s.now().Add(ttl)}
	return token
}

func (s *store) user(token string) (string, bool) {
	sess, ok := s.byID[sha256.Sum256([]byte(token))]
	if !ok || !s.now().Before(sess.expires) {
		return "", false
	}
	return sess.user, true
}

func (s *store) revoke(token string) { delete(s.byID, sha256.Sum256([]byte(token))) }

func main() {
	clock := time.Date(2026, 1, 1, 8, 0, 0, 0, time.UTC)
	s := &store{now: func() time.Time { return clock }, byID: map[[32]byte]session{}}
	a, b := s.create("awa", time.Hour), s.create("awa", time.Hour)
	fmt.Println("longueur du jeton :", len(a), "| deux jetons différents :", a != b)

	rec := httptest.NewRecorder()
	http.SetCookie(rec, &http.Cookie{Name: "session", Value: a, Path: "/", MaxAge: 3600,
		HttpOnly: true, Secure: true, SameSite: http.SameSiteLaxMode})
	fmt.Println("Set-Cookie:", strings.Replace(rec.Header().Get("Set-Cookie"), a, "<jeton>", 1))

	show := func(when string) {
		_, okA := s.user(a)
		_, okB := s.user(b)
		fmt.Printf("%-26s a=%t b=%t\n", when, okA, okB)
	}
	show("après connexion")
	s.revoke(a) // déconnexion sur un appareil : effet immédiat
	show("après révocation de a")
	clock = clock.Add(time.Hour)
	show("une heure plus tard")

	// Effacer un cookie : même nom, même chemin, MaxAge négatif.
	rec = httptest.NewRecorder()
	http.SetCookie(rec, &http.Cookie{Name: "session", Path: "/", MaxAge: -1})
	fmt.Println("Set-Cookie:", rec.Header().Get("Set-Cookie"))
}
```

Sortie :

```
longueur du jeton : 26 | deux jetons différents : true
Set-Cookie: session=<jeton>; Path=/; Max-Age=3600; HttpOnly; Secure; SameSite=Lax
après connexion            a=true b=true
après révocation de a      a=false b=true
une heure plus tard        a=false b=false
Set-Cookie: session=; Path=/; Max-Age=0
```

### Les jetons signés (JWT)

Un JWT contient les informations elles-mêmes (identifiant, rôles, échéance), **signées** par le
serveur. Il se vérifie **sans stockage** : pratique entre services, ou pour des clients non navigateurs.

Ses pièges sont nombreux et célèbres : algorithme `none` accepté, confusion entre algorithmes
(HMAC/RSA), clé faible, durée trop longue — et surtout, un JWT **ne se révoque pas** avant son échéance.
Règles : une bibliothèque éprouvée (`github.com/golang-jwt/jwt/v5`), un algorithme **imposé** à la
vérification, une durée courte (minutes) avec un jeton de rafraîchissement, et pas de JWT comme session
de navigateur si des sessions classiques suffisent.

Avec la bibliothèque citée. Deux points se voient à l'exécution : le contenu d'un JWT est **lisible par tous** (signé n'est pas chiffré), et l'algorithme attendu est imposé par `WithValidMethods`.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require github.com/golang-jwt/jwt/v5 v5.3.1
```

```go
// Fichier : main.go
package main

import (
	"crypto/rand"
	"encoding/base64"
	"errors"
	"fmt"
	"strings"
	"time"

	"github.com/golang-jwt/jwt/v5"
)

func main() {
	key := make([]byte, 32)
	rand.Read(key)
	now := time.Date(2026, 1, 1, 8, 0, 0, 0, time.UTC)
	claims := jwt.RegisteredClaims{Subject: "awa", ExpiresAt: jwt.NewNumericDate(now.Add(5 * time.Minute))}

	token, err := jwt.NewWithClaims(jwt.SigningMethodHS256, claims).SignedString(key)
	if err != nil {
		panic(err)
	}
	parts := strings.Split(token, ".") // en-tête.contenu.signature
	payload, _ := base64.RawURLEncoding.DecodeString(parts[1])
	fmt.Println("lisible sans la clé :", string(payload))

	verify := func(token string, at time.Time) (string, error) {
		var c jwt.RegisteredClaims
		_, err := jwt.ParseWithClaims(token, &c, func(*jwt.Token) (any, error) { return key, nil },
			jwt.WithValidMethods([]string{"HS256"}), // l'algorithme vient de NOUS, pas du jeton
			jwt.WithExpirationRequired(),
			jwt.WithTimeFunc(func() time.Time { return at }))
		if err != nil {
			return "", err
		}
		return c.Subject, nil
	}
	sub, err := verify(token, now)
	fmt.Printf("valide   : %q %v\n", sub, err)

	_, err = verify(token, now.Add(6*time.Minute))
	fmt.Println("expiré   :", errors.Is(err, jwt.ErrTokenExpired))

	forged := base64.RawURLEncoding.EncodeToString([]byte(strings.Replace(string(payload), "awa", "root", 1)))
	_, err = verify(parts[0]+"."+forged+"."+parts[2], now)
	fmt.Println("modifié  :", errors.Is(err, jwt.ErrTokenSignatureInvalid))

	none, err := jwt.NewWithClaims(jwt.SigningMethodNone, claims).SignedString(jwt.UnsafeAllowNoneSignatureType)
	if err != nil {
		panic(err)
	}
	_, err = verify(none, now)
	fmt.Println("alg none :", err)
}
```

Sortie :

```
lisible sans la clé : {"sub":"awa","exp":1767254700}
valide   : "awa" <nil>
expiré   : true
modifié  : true
alg none : token signature is invalid: signing method none is invalid
```

### Les clés d'API

Pour les machines (scripts, intégrations) : une clé longue et aléatoire, transmise dans un en-tête
(`Authorization: Bearer …`), **stockée hachée** comme un jeton de session, avec un préfixe visible qui
permet de l'identifier dans les journaux sans la révéler (`sk_live_ab12…`), révocable et limitée en
droits.

#### Programme complet

```go
package main

import (
	"crypto/rand"
	"crypto/sha256"
	"errors"
	"fmt"
	"slices"
	"strings"
)

type apiKey struct {
	label   string // visible : préfixe et premiers caractères
	scopes  []string
	revoked bool
}

type keys map[[32]byte]*apiKey // empreinte → clé ; (verrou nécessaire dans un serveur)

// issue rend la clé complète UNE seule fois ; ensuite, plus personne ne peut la relire.
func (k keys) issue(scopes ...string) (secret string, info *apiKey) {
	random := rand.Text()
	secret = "sk_live_" + random
	info = &apiKey{label: "sk_live_" + random[:4] + "…", scopes: scopes}
	k[sha256.Sum256([]byte(secret))] = info
	return secret, info
}

var (
	errUnknown = errors.New("clé inconnue ou révoquée")
	errScope   = errors.New("droit manquant")
)

func (k keys) check(secret, scope string) error {
	info, ok := k[sha256.Sum256([]byte(secret))]
	if !ok || info.revoked {
		return errUnknown
	}
	if !slices.Contains(info.scopes, scope) {
		return errScope
	}
	return nil
}

func main() {
	k := keys{}
	secret, info := k.issue("orders:read")
	fmt.Println("préfixe :", strings.HasPrefix(secret, "sk_live_"), "| longueurs :", len(secret), "complète,", len([]rune(info.label)), "au journal")

	fmt.Println("lire     :", k.check(secret, "orders:read"))
	fmt.Println("écrire   :", k.check(secret, "orders:write"))
	fmt.Println("inventée :", k.check("sk_live_AAAA", "orders:read"))
	info.revoked = true
	fmt.Println("révoquée :", k.check(secret, "orders:read"))
}
```

Sortie :

```
préfixe : true | longueurs : 34 complète, 13 au journal
lire     : <nil>
écrire   : droit manquant
inventée : clé inconnue ou révoquée
révoquée : clé inconnue ou révoquée
```

### Déléguer : OAuth2 / OpenID Connect

« Se connecter avec… » repose sur OAuth2 et OpenID Connect : le fournisseur d'identité authentifie
l'utilisateur et votre service reçoit un jeton. `golang.org/x/oauth2` implémente le côté client. C'est
souvent le meilleur choix : pas de mots de passe à stocker du tout.

Les deux premières étapes du parcours, face à un **faux** fournisseur local. `state` relie la réponse au navigateur qui a fait la demande ; PKCE (`S256ChallengeOption`, puis `VerifierOption`) empêche d'utiliser un code intercepté. OpenID Connect ajoute un jeton d'identité signé, à vérifier : ce programme s'arrête avant.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require golang.org/x/oauth2 v0.36.0
```

```go
// Fichier : main.go
package main

import (
	"context"
	"crypto/rand"
	"fmt"
	"net/http"
	"net/http/httptest"
	"net/url"

	"golang.org/x/oauth2"
)

func main() {
	var challenge string // reçu à l'étape 1, contrôlé à l'étape 2
	provider := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if r.FormValue("code") != "code-42" || oauth2.S256ChallengeFromVerifier(r.FormValue("code_verifier")) != challenge {
			http.Error(w, `{"error":"invalid_grant"}`, http.StatusBadRequest)
			return
		}
		w.Header().Set("Content-Type", "application/json")
		fmt.Fprint(w, `{"access_token":"jeton-d-acces","token_type":"Bearer","expires_in":3600}`)
	}))
	defer provider.Close()

	conf := &oauth2.Config{
		ClientID: "mon-service", ClientSecret: "secret-de-demo", Scopes: []string{"openid", "email"},
		RedirectURL: "https://exemple.invalid/callback",
		Endpoint:    oauth2.Endpoint{AuthURL: provider.URL + "/auth", TokenURL: provider.URL + "/token"},
	}

	// 1. On envoie le navigateur chez le fournisseur. state et verifier restent dans la session.
	state, verifier := rand.Text(), oauth2.GenerateVerifier()
	u, err := url.Parse(conf.AuthCodeURL(state, oauth2.S256ChallengeOption(verifier)))
	if err != nil {
		panic(err)
	}
	q := u.Query()
	challenge = q.Get("code_challenge")
	fmt.Println(u.Path, q.Get("response_type"), q.Get("client_id"), q.Get("scope"), q.Get("code_challenge_method"))
	fmt.Println("le secret voyage dans l'URL ?", q.Has("client_secret"))

	// 2. Le navigateur revient avec state et un code ; le service l'échange contre un jeton.
	callback := url.Values{"state": {state}, "code": {"code-42"}}
	if callback.Get("state") != state {
		fmt.Println("state inattendu : refuser")
		return
	}
	tok, err := conf.Exchange(context.Background(), callback.Get("code"), oauth2.VerifierOption(verifier))
	if err != nil {
		panic(err)
	}
	fmt.Println(tok.AccessToken, tok.Type(), tok.Valid())

	// Un voleur a le code, mais pas le verifier.
	_, err = conf.Exchange(context.Background(), "code-42", oauth2.VerifierOption(oauth2.GenerateVerifier()))
	fmt.Println("code volé refusé :", err != nil)
}
```

Sortie :

```
/auth code mon-service openid email S256
le secret voyage dans l'URL ? false
jeton-d-acces Bearer true
code volé refusé : true
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27

require golang.org/x/crypto v0.52.0
```

```go
// Fichier : auth/auth.go
// Package auth gère comptes, mots de passe et sessions.
package auth

import (
	"context"
	"crypto/rand"
	"crypto/sha256"
	"encoding/hex"
	"errors"
	"net/http"
	"sync"
	"time"

	"golang.org/x/crypto/bcrypt"
)

var (
	ErrInvalidCredentials = errors.New("identifiants invalides") // UN seul message : on ne dit pas lequel est faux
	ErrEmailTaken         = errors.New("adresse déjà utilisée")
	ErrWeakPassword       = errors.New("mot de passe trop court (12 caractères minimum)")
)

type session struct {
	email   string
	expires time.Time
}

type Service struct {
	mu       sync.Mutex
	users    map[string][]byte  // email → hash bcrypt ; jamais le mot de passe
	sessions map[string]session // empreinte SHA-256 du jeton → session ; jamais le jeton lui-même
	cost     int
	ttl      time.Duration
	now      func() time.Time
	dummy    []byte // hash factice, pour un temps de réponse identique si l'email est inconnu
}

func New(cost int, ttl time.Duration, now func() time.Time) *Service {
	dummy, _ := bcrypt.GenerateFromPassword([]byte("mot-de-passe-factice"), cost)
	return &Service{users: map[string][]byte{}, sessions: map[string]session{}, cost: cost, ttl: ttl, now: now, dummy: dummy}
}

func (s *Service) Register(email, password string) error {
	if len([]rune(password)) < 12 {
		return ErrWeakPassword
	}
	if len(password) > 72 { // limite de bcrypt : au-delà, GenerateFromPassword rend ErrPasswordTooLong
		return errors.New("mot de passe trop long (72 octets maximum)")
	}
	hash, err := bcrypt.GenerateFromPassword([]byte(password), s.cost) // sel aléatoire inclus dans le hash
	if err != nil {
		return err
	}
	s.mu.Lock()
	defer s.mu.Unlock()
	if _, ok := s.users[email]; ok {
		return ErrEmailTaken
	}
	s.users[email] = hash
	return nil
}

func tokenKey(token string) string {
	sum := sha256.Sum256([]byte(token))
	return hex.EncodeToString(sum[:])
}

// Login vérifie le mot de passe et crée une session. Il rend le jeton à placer dans un cookie.
func (s *Service) Login(email, password string) (string, error) {
	s.mu.Lock()
	hash, ok := s.users[email]
	s.mu.Unlock()
	if !ok {
		hash = s.dummy // même travail que pour un compte existant : pas d'énumération par le temps
	}
	if err := bcrypt.CompareHashAndPassword(hash, []byte(password)); err != nil || !ok {
		return "", ErrInvalidCredentials
	}
	token := rand.Text() // au moins 128 bits, crypto/rand (N4 L3)
	s.mu.Lock()
	s.sessions[tokenKey(token)] = session{email: email, expires: s.now().Add(s.ttl)}
	s.mu.Unlock()
	return token, nil
}

func (s *Service) Logout(token string) {
	s.mu.Lock()
	delete(s.sessions, tokenKey(token))
	s.mu.Unlock()
}

func (s *Service) userFor(token string) (string, bool) {
	s.mu.Lock()
	defer s.mu.Unlock()
	sess, ok := s.sessions[tokenKey(token)]
	if !ok || !s.now().Before(sess.expires) {
		return "", false
	}
	return sess.email, true
}

// ---- HTTP ----

const cookieName = "session"

func SetSessionCookie(w http.ResponseWriter, token string, ttl time.Duration) {
	http.SetCookie(w, &http.Cookie{
		Name:     cookieName,
		Value:    token,
		Path:     "/",
		MaxAge:   int(ttl.Seconds()),
		HttpOnly: true,                 // inaccessible au JavaScript : un XSS ne vole pas la session
		Secure:   true,                 // envoyé seulement en HTTPS
		SameSite: http.SameSiteLaxMode, // pas envoyé sur les POST venant d'autres sites (CSRF)
	})
}

type userKey struct{}

// UserFrom rend l'utilisateur authentifié placé dans le contexte par RequireUser.
func UserFrom(ctx context.Context) (string, bool) {
	u, ok := ctx.Value(userKey{}).(string)
	return u, ok
}

// RequireUser est un middleware (leçon 3) : 401 sans session valide.
func (s *Service) RequireUser(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		c, err := r.Cookie(cookieName)
		if err != nil {
			http.Error(w, "authentification requise", http.StatusUnauthorized)
			return
		}
		email, ok := s.userFor(c.Value)
		if !ok {
			http.Error(w, "session invalide ou expirée", http.StatusUnauthorized)
			return
		}
		next.ServeHTTP(w, r.WithContext(context.WithValue(r.Context(), userKey{}, email)))
	})
}
```

```go
// Fichier : auth/auth_test.go
package auth

import (
	"errors"
	"fmt"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
	"time"

	"golang.org/x/crypto/bcrypt"
)

func TestAuth(t *testing.T) {
	now := time.Date(2026, 11, 2, 9, 0, 0, 0, time.UTC)
	s := New(bcrypt.MinCost, time.Hour, func() time.Time { return now }) // coût minimal : tests rapides

	if err := s.Register("awa@x.fr", "court"); !errors.Is(err, ErrWeakPassword) {
		t.Errorf("mot de passe court : %v", err)
	}
	if err := s.Register("awa@x.fr", "correct horse battery"); err != nil {
		t.Fatal(err)
	}
	if err := s.Register("awa@x.fr", "autre mot de passe"); !errors.Is(err, ErrEmailTaken) {
		t.Errorf("doublon : %v", err)
	}
	if strings.Contains(string(s.users["awa@x.fr"]), "horse") {
		t.Fatal("le mot de passe est stocké en clair")
	}

	_, errWrongPw := s.Login("awa@x.fr", "mauvais mot de passe")
	_, errNoUser := s.Login("inconnu@x.fr", "correct horse battery")
	if !errors.Is(errWrongPw, ErrInvalidCredentials) || !errors.Is(errNoUser, ErrInvalidCredentials) {
		t.Errorf("les deux échecs doivent être indiscernables : %v / %v", errWrongPw, errNoUser)
	}

	token, err := s.Login("awa@x.fr", "correct horse battery")
	if err != nil {
		t.Fatal(err)
	}
	if _, stored := s.sessions[token]; stored {
		t.Error("le jeton brut ne doit pas être la clé de stockage")
	}

	protected := s.RequireUser(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		u, _ := UserFrom(r.Context())
		fmt.Fprint(w, "bonjour ", u)
	}))
	get := func(cookie string) (int, string) {
		req := httptest.NewRequest("GET", "/me", nil)
		if cookie != "" {
			req.AddCookie(&http.Cookie{Name: "session", Value: cookie})
		}
		rec := httptest.NewRecorder()
		protected.ServeHTTP(rec, req)
		return rec.Code, rec.Body.String()
	}
	if code, body := get(token); code != 200 || body != "bonjour awa@x.fr" {
		t.Errorf("session valide : %d %q", code, body)
	}
	if code, _ := get(""); code != 401 {
		t.Errorf("sans cookie : %d", code)
	}
	if code, _ := get("jeton-invente"); code != 401 {
		t.Errorf("jeton inventé : %d", code)
	}
	now = now.Add(2 * time.Hour) // la session (1 h) a expiré
	if code, _ := get(token); code != 401 {
		t.Errorf("session expirée : %d", code)
	}

	rec := httptest.NewRecorder()
	SetSessionCookie(rec, "abc", time.Hour)
	if c := rec.Header().Get("Set-Cookie"); !strings.Contains(c, "HttpOnly") || !strings.Contains(c, "Secure") || !strings.Contains(c, "SameSite=Lax") {
		t.Errorf("attributs de cookie manquants : %s", c)
	}
}

// Le coût de bcrypt, mesuré : c'est le paramètre de sécurité.
func BenchmarkBcrypt(b *testing.B) {
	for _, cost := range []int{bcrypt.MinCost, 10, 12} {
		hash, _ := bcrypt.GenerateFromPassword([]byte("correct horse battery"), cost)
		b.Run(fmt.Sprint("coût=", cost), func(b *testing.B) {
			for b.Loop() {
				bcrypt.CompareHashAndPassword(hash, []byte("correct horse battery"))
			}
		})
	}
}
```

`go get golang.org/x/crypto` puis `go test -race ./auth` : tout passe. Le benchmark
(`go test -run '^$' -bench . ./auth`) produit le tableau des coûts du cours.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `users` stocke un hachage bcrypt | Le test vérifie que le mot de passe n'apparaît pas en clair. |
| 12 caractères minimum, 72 octets maximum | La longueur compte plus que la complexité ; l'algorithme bcrypt s'arrête à 72 octets, et le paquet Go refuse au-delà (`ErrPasswordTooLong`) : autant le dire clairement à l'utilisateur. |
| `ErrInvalidCredentials` pour les deux échecs | Indiscernables pour l'attaquant — le test le vérifie. |
| `s.dummy` comparé quand l'email est inconnu | Même durée de réponse : pas d'énumération par le temps. |
| `rand.Text()` | Au moins 128 bits d'aléa cryptographique. |
| Sessions indexées par `sha256(jeton)` | Le test vérifie que le jeton brut n'est pas la clé. |
| Expiration comparée à une horloge injectée | Le test fait avancer le temps de 2 h et constate le 401. |
| Cookie `HttpOnly`, `Secure`, `SameSite=Lax` | Trois attributs, trois attaques évitées — le test lit l'en-tête `Set-Cookie`. |
| `RequireUser` | Un middleware (leçon 3) : 401 sans session, utilisateur dans le contexte sinon. |
| `bcrypt.MinCost` dans les tests | Les tests restent rapides ; la production utilise 10 à 12. |

## Erreurs fréquentes

1. **Mot de passe en clair, chiffré, ou haché avec `sha256`/`md5`.**
2. **Un coût bcrypt de test en production.**
3. **Messages qui distinguent** « email inconnu » et « mot de passe faux ».
4. **`==` pour comparer des jetons ou des signatures.**
5. **`math/rand` pour un jeton** (N4 L3).
6. **Cookie sans `HttpOnly`/`Secure`/`SameSite`.**
7. **Jeton de session stocké tel quel** en base.
8. **JWT à longue durée sans révocation**, algorithme non imposé.
9. **Pas de limite de débit** sur la connexion : force brute en ligne.
10. **Écrire sa propre cryptographie.**

Erreur 5 : un générateur `math/rand` à graine connue (ou devinable, comme l'heure) se rejoue.

#### Programme complet

```go
package main

import (
	crand "crypto/rand"
	"fmt"
	"math/rand/v2"
)

func weakToken(seed uint64) string {
	r := rand.New(rand.NewPCG(seed, 0))
	return fmt.Sprintf("%016x", r.Uint64())
}

func main() {
	const started = 1767254400 // la seconde de démarrage du serveur, utilisée comme graine
	victim := weakToken(started)

	// L'attaquant connaît l'heure à une heure près : 3 600 essais suffisent.
	for guess := uint64(started - 1800); guess < started+1800; guess++ {
		if weakToken(guess) == victim {
			fmt.Println("jeton retrouvé en", guess-(started-1800)+1, "essais")
			break
		}
	}
	fmt.Println("crypto/rand, deux tirages égaux :", crand.Text() == crand.Text())
}
```

Sortie :

```
jeton retrouvé en 1801 essais
crypto/rand, deux tirages égaux : false
```

## Bonnes pratiques Go

- argon2id ou bcrypt (`golang.org/x/crypto`), coût mesuré sur la machine de production.
- Jetons par `crypto/rand`, stockés hachés, comparés en temps constant.
- Cookies `HttpOnly; Secure; SameSite`.
- Un message et un temps identiques pour tous les échecs de connexion.
- Limites de débit sur la connexion et l'inscription.
- Un middleware d'authentification qui place l'utilisateur dans le contexte.
- Déléguer à un fournisseur d'identité quand c'est possible.

La limite de débit de la connexion, comptée **par compte** : sans elle, un mot de passe faible finit par tomber, si lent que soit le hachage. (La version par IP et par email est dans l'exercice intermédiaire.)

#### Programme complet

```go
package main

import (
	"fmt"
	"time"
)

// guard bloque un compte après max échecs, pour une durée fixe.
type guard struct {
	max    int
	block  time.Duration
	now    func() time.Time
	failed map[string]int
	until  map[string]time.Time
}

func (g *guard) allowed(account string) bool { return !g.now().Before(g.until[account]) }

func (g *guard) result(account string, ok bool) {
	if ok {
		delete(g.failed, account)
		return
	}
	if g.failed[account]++; g.failed[account] >= g.max {
		g.until[account] = g.now().Add(g.block)
		delete(g.failed, account)
	}
}

func main() {
	clock := time.Date(2026, 1, 1, 8, 0, 0, 0, time.UTC)
	g := &guard{max: 5, block: time.Minute, now: func() time.Time { return clock },
		failed: map[string]int{}, until: map[string]time.Time{}}

	// Un robot essaie un mot de passe par seconde pendant une heure.
	tried := 0
	for range 3600 {
		if g.allowed("awa") {
			tried++
			g.result("awa", false)
		}
		clock = clock.Add(time.Second)
	}
	fmt.Println("essais réellement vérifiés en une heure :", tried, "au lieu de 3600")
	fmt.Println("un autre compte n'est pas gêné :", g.allowed("bob"))
	// Revers : n'importe qui peut bloquer le compte d'un autre. D'où une durée courte,
	// et une limite par adresse en complément.
}
```

Sortie :

```
essais réellement vérifiés en une heure : 285 au lieu de 3600
un autre compte n'est pas gêné : true
```

## Ce que je dois retenir

- Authentification (401) ≠ autorisation (403).
- Mots de passe : hachage **lent et salé** (argon2id, bcrypt) ; le coût est un paramètre de sécurité.
- Rien ne doit révéler qu'un compte existe : même message, même temps.
- Secrets comparés en **temps constant**.
- Sessions : jeton aléatoire, stocké haché, cookie `HttpOnly` + `Secure` + `SameSite`.
- JWT : sans état mais non révocable ; bibliothèque éprouvée, algorithme imposé, durée courte.

---

➡️ [Exercices](exercices.md)
