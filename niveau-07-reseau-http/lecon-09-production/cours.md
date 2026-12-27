# Leçon 9 — Serveur en production

> `http.ListenAndServe(":8080", mux)` suffit pour un exemple. Exposé à Internet, ce serveur tombe
> devant un seul client malveillant qui ouvre des milliers de connexions et envoie ses en-têtes un octet
> toutes les dix secondes (*slowloris*). Cette leçon rassemble ce qu'un serveur Go doit configurer avant
> d'être exposé : délais, limites de taille, en-têtes de sécurité — et la façon de se placer derrière (ou
> d'écrire) un **reverse proxy** sans se faire tromper sur l'adresse du client.

## Objectifs

1. Configurer les quatre délais de `http.Server` et savoir ce que chacun borne.
2. Limiter la taille des en-têtes et des corps, y compris le nombre de valeurs d'en-têtes (Go 1.27).
3. Ajouter les en-têtes de sécurité de base.
4. Écrire un reverse proxy avec `httputil.ReverseProxy`, et déterminer l'adresse réelle du client.

## Explication

### Les quatre délais

```go
srv := &http.Server{
	ReadHeaderTimeout: 5 * time.Second,
	ReadTimeout:       30 * time.Second,
	WriteTimeout:      60 * time.Second,
	IdleTimeout:       120 * time.Second,
}
```

| Délai | Borne | Protège contre |
|---|---|---|
| `ReadHeaderTimeout` | la lecture des en-têtes | *slowloris* : des en-têtes envoyés au compte-gouttes qui gardent des connexions ouvertes |
| `ReadTimeout` | en-têtes **et** corps | un corps envoyé au compte-gouttes |
| `WriteTimeout` | de la fin des en-têtes à la fin de la réponse | un client qui ne lit jamais ; un handler trop long |
| `IdleTimeout` | une connexion *keep-alive* inactive | l'accumulation de connexions dormantes |

Tous valent **zéro** par défaut, c'est-à-dire **aucun délai**. `go vet` ne le signale pas ; certains
linters oui (`gosec`). `ReadHeaderTimeout` est le minimum absolu.

Ces délais sont **globaux** : un `WriteTimeout` de 60 s coupe aussi un téléchargement légitime de 10
minutes. Pour une route particulière, `http.NewResponseController(w).SetWriteDeadline(…)` (leçon 2)
ajuste le délai de **cette** requête. Et le budget **métier** d'une requête reste le contexte (leçon 7).

`ReadHeaderTimeout` et `WriteTimeout` sont aux exercices E1 et E2. Voici les deux autres, vus par un client qui parle directement au socket.

#### Programme complet

```go
package main

import (
	"bufio"
	"fmt"
	"io"
	"net"
	"net/http"
	"net/http/httptest"
	"time"
)

func main() {
	srv := httptest.NewUnstartedServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		_, err := io.ReadAll(r.Body)
		ne, ok := err.(net.Error)
		fmt.Println("serveur, lecture du corps : délai =", ok && ne.Timeout())
	}))
	srv.Config.ReadTimeout = 100 * time.Millisecond // en-têtes + corps
	srv.Config.IdleTimeout = 200 * time.Millisecond // entre deux requêtes
	srv.Start()
	defer srv.Close()

	dial := func(request string) (*bufio.Reader, net.Conn) {
		conn, err := net.Dial("tcp", srv.Listener.Addr().String())
		if err != nil {
			panic(err)
		}
		conn.SetDeadline(time.Now().Add(5 * time.Second)) // le client aussi se protège
		io.WriteString(conn, request)
		return bufio.NewReader(conn), conn
	}

	// 100 octets annoncés, 5 envoyés.
	r, conn := dial("POST / HTTP/1.1\r\nHost: x\r\nContent-Length: 100\r\n\r\nabcde")
	r.ReadString('\n')
	conn.Close()

	// Une requête complète, puis plus rien.
	r, conn = dial("GET / HTTP/1.1\r\nHost: x\r\n\r\n")
	defer conn.Close()
	status, _ := r.ReadString('\n')
	start := time.Now()
	_, err := io.Copy(io.Discard, r) // jusqu'à la fermeture par le serveur
	idle := time.Since(start)
	fmt.Printf("%q puis fermeture (%v) après environ 200 ms : %t\n", status, err, idle > 150*time.Millisecond && idle < time.Second)
}
```

Sortie :

```
serveur, lecture du corps : délai = true
serveur, lecture du corps : délai = false
"HTTP/1.1 200 OK\r\n" puis fermeture (<nil>) après environ 200 ms : true
```

### Les limites de taille

| Limite | Réglage | Au-delà |
|---|---|---|
| taille totale des en-têtes | `MaxHeaderBytes` (défaut 1 Mio) | 431 |
| **nombre** de valeurs d'en-têtes | `MaxHeaderValueCount` (**Go 1.27**, défaut 500) | 431 |
| taille du corps | `http.MaxBytesReader` par handler (leçon 2) | 413 |

`MaxHeaderValueCount` ferme une attaque par épuisement : des milliers de petites lignes d'en-tête,
chacune sous la limite de taille, qui coûtent au serveur une allocation chacune. Une valeur répétée sur
plusieurs lignes compte plusieurs fois ; des valeurs séparées par des virgules sur une seule ligne
comptent une fois.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
)

func main() {
	srv := httptest.NewUnstartedServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		_, err := io.ReadAll(http.MaxBytesReader(w, r.Body, 1000))
		if tooBig, ok := errors.AsType[*http.MaxBytesError](err); ok {
			http.Error(w, fmt.Sprintf("corps : %d octets au plus", tooBig.Limit), http.StatusRequestEntityTooLarge)
		}
	}))
	srv.Config.MaxHeaderBytes = 8 << 10
	srv.Config.MaxHeaderValueCount = 50
	srv.Start()
	defer srv.Close()

	send := func(name string, headerSize, headerCount, body int) {
		req, err := http.NewRequest("POST", srv.URL, strings.NewReader(strings.Repeat("x", body)))
		if err != nil {
			panic(err)
		}
		req.Header.Set("X-Gros", strings.Repeat("a", headerSize))
		for range headerCount {
			req.Header.Add("X-Ligne", "1")
		}
		resp, err := http.DefaultClient.Do(req)
		if err != nil {
			panic(err)
		}
		resp.Body.Close()
		fmt.Printf("%-24s %s\n", name, resp.Status)
	}
	send("raisonnable", 100, 10, 500)
	send("en-tête de 20 Ko", 20_000, 10, 500)
	send("100 lignes d'en-tête", 100, 100, 500)
	send("corps de 1001 octets", 100, 10, 1001)
	fmt.Println("taille par défaut :", http.DefaultMaxHeaderBytes)
}
```

Sortie :

```
raisonnable              200 OK
en-tête de 20 Ko         431 Request Header Fields Too Large
100 lignes d'en-tête     431 Request Header Fields Too Large
corps de 1001 octets     413 Request Entity Too Large
taille par défaut : 1048576
```

### Les en-têtes de sécurité

| En-tête | Effet |
|---|---|
| `X-Content-Type-Options: nosniff` | le navigateur ne devine pas le type (un JSON exécuté comme script) |
| `Content-Security-Policy` | d'où la page peut charger scripts, styles, images — la défense principale contre le XSS |
| `X-Frame-Options: DENY` (ou CSP `frame-ancestors`) | pas d'affichage dans une iframe (*clickjacking*) |
| `Strict-Transport-Security` | le navigateur n'utilisera plus que HTTPS pour ce domaine (seulement sur une réponse HTTPS) |
| `Referrer-Policy` | ce que le navigateur envoie comme `Referer` vers d'autres sites |

Un middleware (leçon 3) les ajoute à toutes les réponses. Pour une API JSON pure, `nosniff` et une CSP
restrictive suffisent ; pour des pages HTML, la CSP demande un vrai travail de réglage.

La CSP peut autoriser un script en ligne précis grâce à un *nonce* : un nombre tiré à chaque réponse, que seule la page légitime connaît.

#### Programme complet

```go
package main

import (
	"crypto/rand"
	"fmt"
	"html/template"
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
)

var page = template.Must(template.New("").Parse(`<script nonce="{{.}}">demarrer()</script>`))

func secure(next func(w http.ResponseWriter, nonce string)) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		nonce := rand.Text()
		h := w.Header()
		h.Set("X-Content-Type-Options", "nosniff")
		h.Set("X-Frame-Options", "DENY")
		h.Set("Referrer-Policy", "no-referrer")
		h.Set("Content-Security-Policy", "default-src 'self'; script-src 'nonce-"+nonce+"'; frame-ancestors 'none'")
		if r.TLS != nil { // HSTS n'a de sens (et d'effet) qu'en HTTPS
			h.Set("Strict-Transport-Security", "max-age=63072000")
		}
		next(w, nonce)
	})
}

func main() {
	h := secure(func(w http.ResponseWriter, nonce string) { page.Execute(w, nonce) })
	plain, tls := httptest.NewServer(h), httptest.NewTLSServer(h)
	defer plain.Close()
	defer tls.Close()

	var nonces []string
	for _, srv := range []*httptest.Server{plain, tls} {
		resp, err := srv.Client().Get(srv.URL) // Client() fait confiance au certificat de test
		if err != nil {
			panic(err)
		}
		body, _ := io.ReadAll(resp.Body)
		resp.Body.Close()
		csp := resp.Header.Get("Content-Security-Policy")
		_, rest, _ := strings.Cut(csp, "'nonce-")
		nonce, _, _ := strings.Cut(rest, "'")
		nonces = append(nonces, nonce)
		fmt.Printf("%-5s HSTS=%q nosniff=%t, même nonce dans la page : %t\n", srv.URL[:strings.Index(srv.URL, ":")],
			resp.Header.Get("Strict-Transport-Security"),
			resp.Header.Get("X-Content-Type-Options") == "nosniff", strings.Contains(string(body), nonce))
	}
	fmt.Println("nonce différent à chaque réponse :", nonces[0] != nonces[1])
}
```

Sortie :

```
http  HSTS="" nosniff=true, même nonce dans la page : true
https HSTS="max-age=63072000" nosniff=true, même nonce dans la page : true
nonce différent à chaque réponse : true
```

### Derrière un reverse proxy

En production, le serveur Go est souvent derrière un répartiteur de charge ou un reverse proxy (nginx,
un *ingress* Kubernetes, un CDN) qui termine TLS. Conséquences :

- `r.RemoteAddr` est l'adresse **du proxy**, pas du client ;
- le proxy transmet l'adresse du client dans `X-Forwarded-For` (`client, proxy1, proxy2`) ;
- **n'importe quel client peut envoyer un faux `X-Forwarded-For`**.

La seule lecture sûre : ne croire l'en-tête que si la connexion vient d'un **proxy de confiance**
(liste d'adresses connues), et le lire **depuis la droite** en sautant nos propres proxys — la première
adresse qui n'est pas à nous est celle du client. Tout ce qui est plus à gauche a pu être inventé par le
client. Se tromper ici, c'est permettre de contourner les limites de débit par IP (leçon 3) ou de
falsifier les journaux.

Trois façons de lire l'adresse du client, face à un client honnête puis à deux tricheurs. Seule la dernière résiste.

#### Programme complet

```go
package main

import (
	"fmt"
	"net/http"
	"net/netip"
	"slices"
	"strings"
)

var ours = netip.MustParsePrefix("10.0.0.0/8") // nos proxys

func leftmost(h http.Header) string { // ✗ la plus à gauche : écrite par le client
	first, _, _ := strings.Cut(h.Get("X-Forwarded-For"), ",")
	return first
}

func rightOfFirstLine(h http.Header) string { return right(h.Get("X-Forwarded-For")) } // ✗ une seule ligne lue

func rightOfAll(h http.Header) string { return right(strings.Join(h.Values("X-Forwarded-For"), ",")) }

// right : depuis la droite, la première adresse qui n'est pas un de nos proxys.
func right(list string) string {
	for _, s := range slices.Backward(strings.Split(list, ",")) {
		a, err := netip.ParseAddr(strings.TrimSpace(s))
		if err != nil {
			return "illisible"
		}
		if !ours.Contains(a) {
			return a.String()
		}
	}
	return "inconnue"
}

func main() {
	// Le vrai client est toujours 198.51.100.7 ; 6.6.6.6 est inventée par lui.
	for _, c := range []struct {
		name  string
		lines []string
	}{
		{"honnête", []string{"198.51.100.7, 10.0.0.9"}},
		{"ajout à gauche", []string{"6.6.6.6, 198.51.100.7, 10.0.0.9"}},
		{"ligne en plus", []string{"6.6.6.6", "198.51.100.7, 10.0.0.9"}},
	} {
		h := http.Header{"X-Forwarded-For": c.lines}
		fmt.Printf("%-15s gauche %-13s 1re ligne %-13s tout %s\n", c.name, leftmost(h), rightOfFirstLine(h), rightOfAll(h))
	}
}
```

Sortie :

```
honnête         gauche 198.51.100.7  1re ligne 198.51.100.7  tout 198.51.100.7
ajout à gauche  gauche 6.6.6.6       1re ligne 198.51.100.7  tout 198.51.100.7
ligne en plus   gauche 6.6.6.6       1re ligne 6.6.6.6       tout 198.51.100.7
```

### Écrire un reverse proxy : `httputil.ReverseProxy`

```go
proxy := &httputil.ReverseProxy{
	Rewrite: func(pr *httputil.ProxyRequest) {
		pr.SetURL(target)     // destination
		pr.SetXForwarded()    // X-Forwarded-For/Host/Proto
	},
}
```

C'est un `http.Handler` complet : il gère la transmission en flux, les en-têtes « hop-by-hop » à ne
pas transmettre, HTTP/2, les WebSockets. Utiliser `Rewrite` (Go 1.20) plutôt que l'ancien `Director`,
déprécié depuis Go 1.26 :
`Rewrite` retire d'abord les en-têtes de transfert reçus du client, ce qui évite d'en relayer de faux.

#### Programme complet

```go
package main

import (
	"fmt"
	"io"
	"log"
	"net/http"
	"net/http/httptest"
	"net/http/httputil"
	"net/url"
)

func main() {
	backend := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "chemin=%s requête=%s\nhôte d'origine=%t XFF=%q Te=%q X-Via=%q",
			r.URL.Path, r.URL.RawQuery, r.Header.Get("X-Forwarded-Host") != "", r.Header.Get("X-Forwarded-For"),
			r.Header.Get("Te"), r.Header.Get("X-Via"))
	}))
	target, err := url.Parse(backend.URL + "/api")
	if err != nil {
		panic(err)
	}
	proxy := &httputil.ReverseProxy{
		ErrorLog: log.New(io.Discard, "", 0),
		Rewrite: func(pr *httputil.ProxyRequest) {
			pr.SetURL(target)
			pr.SetXForwarded()
			pr.Out.Header.Set("X-Via", "front") // on modifie Out ; In est la requête reçue, à lire seulement
		},
	}
	front := httptest.NewServer(proxy)
	defer front.Close()

	get := func() {
		req, err := http.NewRequest("GET", front.URL+"/users?page=2", nil)
		if err != nil {
			panic(err)
		}
		req.Header.Set("X-Forwarded-For", "6.6.6.6") // un client qui ment
		req.Header.Set("Te", "deflate")              // en-tête « hop-by-hop » : ne concerne que cette connexion
		resp, err := http.DefaultClient.Do(req)
		if err != nil {
			panic(err)
		}
		defer resp.Body.Close()
		b, _ := io.ReadAll(resp.Body)
		fmt.Println(resp.StatusCode, string(b))
	}
	get()
	backend.Close()
	get() // service d'origine en panne : 502, corps vide
}
```

Sortie :

```
200 chemin=/api/users requête=page=2
hôte d'origine=true XFF="127.0.0.1" Te="" X-Via="front"
502
```

### *Open redirect* et *SSRF*

Deux failles liées aux URL :

- **redirection ouverte** : `GET /login?next=https://site-malveillant` puis `http.Redirect(w, r, next,
  …)` — n'accepter que des chemins **relatifs** internes ;
- **SSRF** (*server-side request forgery*) : un service qui va chercher une URL fournie par
  l'utilisateur (aperçu de lien, *webhook*) peut être dirigé vers `http://169.254.169.254/` (les
  métadonnées du cloud) ou vers des services internes. Valider la destination (et l'adresse **résolue**,
  pas seulement le nom).

Les défenses sont à écrire dans l'exercice E5 et le défi. Le programme montre seulement pourquoi un contrôle « à vue » ne suffit pas.

#### Programme complet

```go
package main

import (
	"fmt"
	"net/netip"
	"net/url"
)

func main() {
	for _, next := range []string{"/compte", "//site.invalid/x", "https://site.invalid"} {
		u, err := url.Parse(next)
		if err != nil {
			fmt.Println(next, err)
			continue
		}
		fmt.Printf("%-21s commence par / : %-5t hôte : %q\n", next, next[0] == '/', u.Host)
	}
	// Toutes ces adresses mènent « à l'intérieur ».
	for _, s := range []string{"127.0.0.1", "10.1.2.3", "169.254.169.254", "::1", "fd00::1", "::ffff:127.0.0.1", "0.0.0.0", "93.184.215.14"} {
		a := netip.MustParseAddr(s)
		u := a.Unmap() // ::ffff:127.0.0.1 est 127.0.0.1 écrite en IPv6
		fmt.Printf("%-16s bouclage %-5t privée %-5t lien local %-5t non spécifiée %t\n",
			s, u.IsLoopback(), u.IsPrivate(), u.IsLinkLocalUnicast(), u.IsUnspecified())
	}
}
```

Sortie :

```
/compte               commence par / : true  hôte : ""
//site.invalid/x      commence par / : true  hôte : "site.invalid"
https://site.invalid  commence par / : false hôte : "site.invalid"
127.0.0.1        bouclage true  privée false lien local false non spécifiée false
10.1.2.3         bouclage false privée true  lien local false non spécifiée false
169.254.169.254  bouclage false privée false lien local true  non spécifiée false
::1              bouclage true  privée false lien local false non spécifiée false
fd00::1          bouclage false privée true  lien local false non spécifiée false
::ffff:127.0.0.1 bouclage true  privée false lien local false non spécifiée false
0.0.0.0          bouclage false privée false lien local false non spécifiée true
93.184.215.14    bouclage false privée false lien local false non spécifiée false
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : prod/prod.go
// Package prod rassemble la configuration d'un serveur HTTP exposé.
package prod

import (
	"net"
	"net/http"
	"net/http/httputil"
	"net/netip"
	"net/url"
	"strings"
	"time"
)

// NewServer : les délais et limites qu'un serveur exposé à Internet doit TOUJOURS avoir.
func NewServer(addr string, h http.Handler) *http.Server {
	return &http.Server{
		Addr:                addr,
		Handler:             SecurityHeaders(h),
		ReadHeaderTimeout:   5 * time.Second,   // en-têtes complets en 5 s : contre les clients « au compte-gouttes »
		ReadTimeout:         30 * time.Second,  // en-têtes + corps
		WriteTimeout:        60 * time.Second,  // jusqu'à la fin de l'écriture de la réponse
		IdleTimeout:         120 * time.Second, // connexion keep-alive inactive
		MaxHeaderBytes:      64 << 10,          // 64 Kio d'en-têtes (défaut : 1 Mio)
		MaxHeaderValueCount: 100,               // Go 1.27 : nombre de valeurs d'en-têtes (défaut : 500)
	}
}

// SecurityHeaders ajoute les en-têtes de sécurité de base à toutes les réponses.
func SecurityHeaders(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		h := w.Header()
		h.Set("X-Content-Type-Options", "nosniff") // pas de devinette de type (leçon 2)
		h.Set("X-Frame-Options", "DENY")           // pas d'affichage dans une iframe (clickjacking)
		h.Set("Referrer-Policy", "strict-origin-when-cross-origin")
		h.Set("Content-Security-Policy", "default-src 'self'")
		if r.TLS != nil {
			h.Set("Strict-Transport-Security", "max-age=63072000; includeSubDomains")
		}
		next.ServeHTTP(w, r)
	})
}

// ClientIP rend l'adresse du client. X-Forwarded-For n'est cru QUE si la connexion vient
// d'un proxy de confiance — sinon n'importe quel client pourrait l'inventer.
func ClientIP(r *http.Request, trusted []netip.Prefix) netip.Addr {
	host, _, _ := net.SplitHostPort(r.RemoteAddr)
	peer, err := netip.ParseAddr(host)
	if err != nil {
		return netip.Addr{}
	}
	if !isTrusted(peer, trusted) {
		return peer
	}
	// X-Forwarded-For : "client, proxy1, proxy2". On remonte depuis la DROITE
	// et on s'arrête à la première adresse qui n'est pas un de nos proxys.
	// Values et non Get : l'en-tête peut occuper plusieurs lignes, et Get ne rend que la première.
	parts := strings.Split(strings.Join(r.Header.Values("X-Forwarded-For"), ","), ",")
	for i := len(parts) - 1; i >= 0; i-- {
		a, err := netip.ParseAddr(strings.TrimSpace(parts[i]))
		if err != nil {
			return peer
		}
		if !isTrusted(a, trusted) {
			return a
		}
	}
	return peer
}

func isTrusted(a netip.Addr, trusted []netip.Prefix) bool {
	for _, p := range trusted {
		if p.Contains(a) {
			return true
		}
	}
	return false
}

// NewProxy est un reverse proxy vers target, qui transmet l'adresse du client.
func NewProxy(target *url.URL) *httputil.ReverseProxy {
	return &httputil.ReverseProxy{
		Rewrite: func(pr *httputil.ProxyRequest) {
			pr.SetURL(target)  // schéma, hôte, chemin de base
			pr.SetXForwarded() // X-Forwarded-For/Host/Proto
		},
	}
}
```

```go
// Fichier : prod/prod_test.go
package prod

import (
	"bufio"
	"fmt"
	"io"
	"net"
	"net/http"
	"net/http/httptest"
	"net/netip"
	"net/url"
	"strings"
	"testing"
	"time"
)

func TestHeaderValueCount(t *testing.T) {
	srv := httptest.NewUnstartedServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {}))
	srv.Config.MaxHeaderValueCount = 10
	srv.Start()
	defer srv.Close()
	req, _ := http.NewRequest("GET", srv.URL, nil)
	for i := range 20 {
		req.Header.Add("X-Bourrage", fmt.Sprint(i)) // 20 lignes d'en-tête
	}
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		t.Fatal(err)
	}
	resp.Body.Close()
	if resp.StatusCode != http.StatusRequestHeaderFieldsTooLarge {
		t.Errorf("statut = %d, attendu 431", resp.StatusCode)
	}
}

func TestSlowHeaders(t *testing.T) {
	srv := httptest.NewUnstartedServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {}))
	srv.Config.ReadHeaderTimeout = 200 * time.Millisecond
	srv.Start()
	defer srv.Close()
	conn, err := net.Dial("tcp", srv.Listener.Addr().String())
	if err != nil {
		t.Fatal(err)
	}
	defer conn.Close()
	fmt.Fprint(conn, "GET / HTTP/1.1\r\nHost: x\r\n") // en-têtes JAMAIS terminés (pas de ligne vide)
	start := time.Now()
	conn.SetReadDeadline(time.Now().Add(5 * time.Second))
	_, err = bufio.NewReader(conn).ReadString('\n') // le serveur doit couper la connexion
	if err == nil {
		t.Fatal("le serveur a répondu au lieu de couper")
	}
	if d := time.Since(start); d > 2*time.Second {
		t.Errorf("connexion coupée après %v : ReadHeaderTimeout non appliqué", d)
	}
}

func TestClientIP(t *testing.T) {
	trusted := []netip.Prefix{netip.MustParsePrefix("10.0.0.0/8")}
	tests := []struct {
		name, remote, xff, want string
	}{
		{"direct", "203.0.113.5:4000", "", "203.0.113.5"},
		{"XFF ignoré sans proxy de confiance", "203.0.113.5:4000", "1.2.3.4", "203.0.113.5"},
		{"derrière notre proxy", "10.0.0.2:4000", "198.51.100.7", "198.51.100.7"},
		{"usurpation à gauche ignorée", "10.0.0.2:4000", "6.6.6.6, 198.51.100.7", "198.51.100.7"},
		{"deux proxys internes", "10.0.0.2:4000", "198.51.100.7, 10.0.0.9", "198.51.100.7"},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			r := httptest.NewRequest("GET", "/", nil)
			r.RemoteAddr = tt.remote
			if tt.xff != "" {
				r.Header.Set("X-Forwarded-For", tt.xff)
			}
			if got := ClientIP(r, trusted); got.String() != tt.want {
				t.Errorf("= %s, attendu %s", got, tt.want)
			}
		})
	}
}

// Le client envoie sa propre ligne ; notre proxy ajoute la sienne en dessous.
func TestClientIPTwoLines(t *testing.T) {
	r := httptest.NewRequest("GET", "/", nil)
	r.RemoteAddr = "10.0.0.2:4000"
	r.Header.Add("X-Forwarded-For", "6.6.6.6")
	r.Header.Add("X-Forwarded-For", "198.51.100.7")
	if got := ClientIP(r, []netip.Prefix{netip.MustParsePrefix("10.0.0.0/8")}); got.String() != "198.51.100.7" {
		t.Errorf("= %s, attendu 198.51.100.7", got)
	}
}

func TestProxy(t *testing.T) {
	backend := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "%s %s xff=%q", r.Method, r.URL.Path, r.Header.Get("X-Forwarded-For"))
	}))
	defer backend.Close()
	u, _ := url.Parse(backend.URL + "/api")
	front := httptest.NewServer(SecurityHeaders(NewProxy(u)))
	defer front.Close()

	resp, err := http.Get(front.URL + "/users")
	if err != nil {
		t.Fatal(err)
	}
	defer resp.Body.Close()
	b, _ := io.ReadAll(resp.Body)
	if got := string(b); got != `GET /api/users xff="127.0.0.1"` {
		t.Errorf("corps = %s", got)
	}
	if resp.Header.Get("X-Content-Type-Options") != "nosniff" || !strings.Contains(resp.Header.Get("Content-Security-Policy"), "self") {
		t.Errorf("en-têtes de sécurité absents : %v", resp.Header)
	}
}
```

`go test -race -v ./prod` : les cinq tests passent. `TestSlowHeaders` montre une connexion coupée
après 200 ms au lieu de rester ouverte indéfiniment ; `TestHeaderValueCount` obtient bien un **431** avec
vingt en-têtes pour une limite de 10.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `NewServer` | Une fonction unique qui fixe délais et limites : aucun serveur du projet n'est créé sans. |
| `MaxHeaderValueCount: 100` | Nouveauté 1.27 ; le test vérifie le 431. |
| `TestSlowHeaders` avec `net.Dial` | Un client « slowloris » minimal : des en-têtes jamais terminés. Le serveur coupe au bout de `ReadHeaderTimeout`. |
| `SecurityHeaders` | HSTS seulement si la requête est arrivée en TLS (`r.TLS != nil`). |
| `ClientIP` lit `X-Forwarded-For` depuis la droite | Le cas « usurpation à gauche » montre qu'un `6.6.6.6` ajouté par le client est ignoré. |
| `netip.Prefix` | Le paquet `net/netip` (Go 1.18) : des adresses comparables, sans allocation. |
| `ReverseProxy` avec `Rewrite` + `SetXForwarded` | Le serveur d'origine voit le chemin réécrit (`/api/users`) et l'adresse du client. |
| `SecurityHeaders(NewProxy(u))` | Un proxy est un handler comme un autre : on le compose avec des middlewares. |

## Erreurs fréquentes

1. **`http.ListenAndServe` sans délais** exposé à Internet.
2. **`WriteTimeout` trop court** qui coupe les téléchargements, ou trop long pour être utile — et la
   croyance qu'il annule le handler (il ne fait que couper l'écriture).
3. **Corps non bornés.**
4. **Croire `X-Forwarded-For`** sans vérifier que la connexion vient d'un proxy de confiance.
5. **Prendre la première adresse** (la plus à gauche) de `X-Forwarded-For`.
6. **HSTS sur HTTP**, ou une CSP copiée sans être testée (pages cassées).
7. **`Director` au lieu de `Rewrite`** dans un reverse proxy.
8. **Rediriger vers une URL fournie** par l'utilisateur.

Erreur 2 : `WriteTimeout` coupe l'écriture, pas le handler.

#### Programme complet

```go
package main

import (
	"fmt"
	"net/http"
	"net/http/httptest"
	"time"
)

func main() {
	finished := make(chan string, 1)
	srv := httptest.NewUnstartedServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		time.Sleep(300 * time.Millisecond) // un calcul trois fois plus long que WriteTimeout
		finished <- fmt.Sprint("handler allé au bout ; r.Context().Err() = ", r.Context().Err())
		fmt.Fprint(w, "trop tard")
	}))
	srv.Config.WriteTimeout = 100 * time.Millisecond
	srv.Start()
	defer srv.Close()

	start := time.Now()
	_, err := http.Get(srv.URL)
	fmt.Println(<-finished)
	fmt.Println("client : erreur", err != nil, "| reçue après la fin du handler :", time.Since(start) >= 300*time.Millisecond)
}
```

Sortie :

```
handler allé au bout ; r.Context().Err() = <nil>
client : erreur true | reçue après la fin du handler : true
```

## Bonnes pratiques Go

- Une fonction `NewServer` avec les quatre délais et les limites.
- `MaxBytesReader` dans chaque handler qui lit un corps.
- Un middleware d'en-têtes de sécurité.
- Une liste explicite de proxys de confiance ; lecture de `X-Forwarded-For` depuis la droite.
- `httputil.ReverseProxy` avec `Rewrite`.
- Des tests qui simulent les attaques (client lent, en-têtes en masse, en-têtes falsifiés).

#### Programme complet

```go
// Fichier : server.go
package server

import (
	"net/http"
	"time"
)

// New est le seul endroit du projet qui construit un http.Server.
func New(addr string, h http.Handler) *http.Server {
	return &http.Server{
		Addr:              addr,
		Handler:           http.MaxBytesHandler(h, 1<<20), // borne le corps de TOUTES les routes
		ReadHeaderTimeout: 5 * time.Second,
		ReadTimeout:       30 * time.Second,
		WriteTimeout:      60 * time.Second,
		IdleTimeout:       2 * time.Minute,
		MaxHeaderBytes:    64 << 10,
	}
}
```

```go
// Fichier : server_test.go
package server

import (
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"
	"time"
)

// Si quelqu'un retire un délai, ce test le dit.
func TestNoZeroTimeout(t *testing.T) {
	s := New(":0", http.NotFoundHandler())
	for name, d := range map[string]time.Duration{
		"ReadHeaderTimeout": s.ReadHeaderTimeout, "ReadTimeout": s.ReadTimeout,
		"WriteTimeout": s.WriteTimeout, "IdleTimeout": s.IdleTimeout,
	} {
		if d <= 0 {
			t.Errorf("%s n'est pas réglé", name)
		}
	}
}

func TestBodyLimit(t *testing.T) {
	s := New(":0", http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if _, err := io.ReadAll(r.Body); err != nil {
			w.WriteHeader(http.StatusRequestEntityTooLarge)
		}
	}))
	for size, want := range map[int]int{1 << 20: 200, 1<<20 + 1: 413} {
		rec := httptest.NewRecorder()
		s.Handler.ServeHTTP(rec, httptest.NewRequest("POST", "/", strings.NewReader(strings.Repeat("x", size))))
		if rec.Code != want {
			t.Errorf("corps de %d octets : %d, attendu %d", size, rec.Code, want)
		}
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestNoZeroTimeout
--- PASS: TestNoZeroTimeout (0.00s)
=== RUN   TestBodyLimit
--- PASS: TestBodyLimit (0.00s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout`, `IdleTimeout` : zéro par défaut = aucun délai.
- `MaxHeaderBytes`, `MaxHeaderValueCount` (1.27, défaut 500) → 431 ; corps borné → 413.
- En-têtes de sécurité : `nosniff`, CSP, `X-Frame-Options`, HSTS (en HTTPS).
- `X-Forwarded-For` : seulement depuis un proxy de confiance, lu depuis la droite.
- `httputil.ReverseProxy` + `Rewrite` + `SetXForwarded`.

---

➡️ [Exercices](exercices.md)
