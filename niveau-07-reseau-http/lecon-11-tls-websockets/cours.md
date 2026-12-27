# Leçon 11 — TLS et WebSockets

> Deux sujets qui transforment une connexion : **TLS** la rend confidentielle et authentifiée, la
> **mise à niveau** (*upgrade*) la fait sortir du modèle requête-réponse de HTTP pour en faire un canal
> bidirectionnel — c'est ainsi que naissent les WebSockets. La bibliothèque standard de Go contient une
> implémentation TLS complète et moderne, y compris l'échange de clés **post-quantique**, activé par
> défaut.

## Objectifs

1. Comprendre ce que garantit TLS, et configurer un serveur et un client correctement.
2. Mettre en place le TLS **mutuel** (mTLS) entre services.
3. Savoir ce qu'apporte l'échange de clés hybride post-quantique de Go.
4. Comprendre la mise à niveau de connexion (101, `Hijack`) sur laquelle reposent les WebSockets.

## Explication

### Ce que garantit TLS

- **Confidentialité** : personne sur le chemin ne lit les données.
- **Intégrité** : personne ne les modifie sans que ce soit détecté.
- **Authentification du serveur** : le client vérifie, grâce à un **certificat** signé par une
  **autorité de certification** (AC) en laquelle il a confiance, qu'il parle bien au bon serveur (le nom
  ou l'adresse doit figurer dans le certificat).

TLS ne protège **pas** ce qui se passe aux extrémités (un serveur compromis lit tout), et il
n'authentifie pas le **client** — sauf en TLS mutuel.

Les programmes de cette leçon fabriquent leurs certificats en mémoire. Ici on se place **sur le chemin** : un relais enregistre ce qui passe, puis modifie un octet.

#### Programme complet

```go
package main

import (
	"bytes"
	"crypto/tls"
	"fmt"
	"io"
	"net"
	"net/http"
	"net/http/httptest"
)

// tap est la connexion vue par un espion : il note tout, et peut altérer.
type tap struct {
	net.Conn
	seen   bytes.Buffer
	tamper bool
}

func (t *tap) Write(p []byte) (int, error) {
	t.seen.Write(p)
	if t.tamper {
		p = bytes.Clone(p)
		p[len(p)-1] ^= 1 // un seul bit
	}
	return t.Conn.Write(p)
}

// newServer lit tout ce qu'on lui envoie et rend le résultat de sa lecture.
func newServer(conf *tls.Config) (addr string, result chan string) {
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		panic(err)
	}
	result = make(chan string, 1)
	go func() {
		defer ln.Close()
		conn, err := ln.Accept()
		if err != nil {
			return
		}
		if conf != nil {
			conn = tls.Server(conn, conf)
		}
		defer conn.Close()
		b, err := io.ReadAll(conn)
		result <- fmt.Sprintf("reçu %q, erreur %v", b, err)
	}()
	return ln.Addr().String(), result
}

func main() {
	// Certificat de test de httptest, et le client qui lui fait confiance.
	src := httptest.NewTLSServer(nil)
	defer src.Close()
	serverConf := &tls.Config{Certificates: src.TLS.Certificates}
	clientConf := src.Client().Transport.(*http.Transport).TLSClientConfig.Clone()
	clientConf.ServerName = "example.com" // un des noms de ce certificat

	secret := []byte("code 4321")
	for _, c := range []struct {
		name        string
		tls, tamper bool
	}{{"TCP", false, false}, {"TCP altéré", false, true}, {"TLS", true, false}, {"TLS altéré", true, true}} {
		conf := serverConf
		if !c.tls {
			conf = nil
		}
		addr, result := newServer(conf)
		raw, err := net.Dial("tcp", addr)
		if err != nil {
			panic(err)
		}
		spy := &tap{Conn: raw}
		var conn net.Conn = spy
		if c.tls {
			tc := tls.Client(spy, clientConf)
			if err := tc.Handshake(); err != nil {
				panic(err)
			}
			conn = tc
		}
		spy.tamper = c.tamper
		conn.Write(secret)
		spy.tamper = false
		conn.Close()
		fmt.Printf("%-10s lisible par l'espion : %-5t → %s\n", c.name, bytes.Contains(spy.seen.Bytes(), secret), <-result)
	}
}
```

Sortie :

```
TCP        lisible par l'espion : true  → reçu "code 4321", erreur <nil>
TCP altéré lisible par l'espion : true  → reçu "code 4320", erreur <nil>
TLS        lisible par l'espion : false → reçu "code 4321", erreur <nil>
TLS altéré lisible par l'espion : false → reçu "", erreur local error: tls: bad record MAC
```

### Serveur et client

```go
srv := &http.Server{Addr: ":443", Handler: h, TLSConfig: &tls.Config{MinVersion: tls.VersionTLS12}}
srv.ListenAndServeTLS("cert.pem", "key.pem")
```

Les valeurs par défaut de `crypto/tls` sont **bonnes** : suites de chiffrement sûres, versions
obsolètes désactivées, TLS 1.3 privilégié. Les règles :

- ne **jamais** écrire `InsecureSkipVerify: true` hors d'un test jetable — c'est désactiver
  l'authentification du serveur, donc permettre l'interception ;
- pour faire confiance à une AC **interne**, la fournir dans `RootCAs` (client) — pas désactiver la
  vérification ;
- ne pas fixer de liste de suites de chiffrement « à la main » sans raison : on fige des choix qui
  vieilliront ;
- les certificats publics viennent d'une AC (Let's Encrypt ; `golang.org/x/crypto/acme/autocert` les
  obtient et les renouvelle automatiquement) ; en interne, d'une PKI d'entreprise.

En test, `httptest.NewTLSServer` fournit un serveur TLS et `srv.Client()` un client qui lui fait
confiance.

Le parcours réel, avec un certificat et une clé au format PEM. Le certificat est ici **auto-signé** : il est sa propre autorité, et c'est donc lui qu'on place dans `RootCAs`.

#### Programme complet

```go
package main

import (
	"crypto/ed25519"
	"crypto/rand"
	"crypto/tls"
	"crypto/x509"
	"crypto/x509/pkix"
	"encoding/pem"
	"fmt"
	"io"
	"log"
	"math/big"
	"net"
	"net/http"
	"time"
)

// selfSigned rend un certificat et sa clé en PEM, comme deux fichiers cert.pem et key.pem.
func selfSigned(ip string) (certPEM, keyPEM []byte) {
	pub, key, err := ed25519.GenerateKey(nil) // nil : crypto/rand
	if err != nil {
		panic(err)
	}
	tmpl := &x509.Certificate{
		SerialNumber: big.NewInt(1), Subject: pkix.Name{CommonName: "demo"},
		NotBefore: time.Now().Add(-time.Minute), NotAfter: time.Now().Add(time.Hour),
		IPAddresses: []net.IP{net.ParseIP(ip)}, // ce que le client vérifie
		IsCA:        true, BasicConstraintsValid: true,
	}
	der, err := x509.CreateCertificate(rand.Reader, tmpl, tmpl, pub, key)
	if err != nil {
		panic(err)
	}
	keyDER, err := x509.MarshalPKCS8PrivateKey(key)
	if err != nil {
		panic(err)
	}
	return pem.EncodeToMemory(&pem.Block{Type: "CERTIFICATE", Bytes: der}),
		pem.EncodeToMemory(&pem.Block{Type: "PRIVATE KEY", Bytes: keyDER})
}

func main() {
	certPEM, keyPEM := selfSigned("127.0.0.1")
	cert, err := tls.X509KeyPair(certPEM, keyPEM) // ListenAndServeTLS fait de même depuis les fichiers
	if err != nil {
		panic(err)
	}
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		panic(err)
	}
	srv := &http.Server{
		TLSConfig: &tls.Config{Certificates: []tls.Certificate{cert}, MinVersion: tls.VersionTLS12},
		Handler:   http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) { fmt.Fprint(w, r.Proto) }),
		ErrorLog:  log.New(io.Discard, "", 0), ReadHeaderTimeout: 5 * time.Second,
	}
	defer srv.Close()
	go srv.ServeTLS(ln, "", "") // noms vides : le certificat est déjà dans TLSConfig

	pool := x509.NewCertPool()
	pool.AppendCertsFromPEM(certPEM)
	for _, c := range []struct {
		name string
		conf *tls.Config
	}{
		{"autorité connue", &tls.Config{RootCAs: pool}},
		{"autorité inconnue", &tls.Config{}}, // autorités du système
		{"TLS 1.1 au plus", &tls.Config{RootCAs: pool, MinVersion: tls.VersionTLS10, MaxVersion: tls.VersionTLS11}},
	} {
		client := &http.Client{Timeout: 5 * time.Second,
			Transport: &http.Transport{TLSClientConfig: c.conf, ForceAttemptHTTP2: true}}
		resp, err := client.Get("https://" + ln.Addr().String())
		if err != nil {
			fmt.Printf("%-18s refusé\n", c.name)
			continue
		}
		body, _ := io.ReadAll(resp.Body)
		resp.Body.Close()
		fmt.Printf("%-18s %s, %s\n", c.name, tls.VersionName(resp.TLS.Version), body)
	}
}
```

Sortie :

```
autorité connue    TLS 1.3, HTTP/2.0
autorité inconnue  refusé
TLS 1.1 au plus    refusé
```

### Le TLS mutuel (mTLS)

Entre services, le **client** présente aussi un certificat, que le serveur vérifie :

```go
&tls.Config{
	ClientAuth: tls.RequireAndVerifyClientCert,
	ClientCAs:  pool,   // les AC habilitées à signer les certificats clients
}
```

L'identité du client devient son certificat (`r.TLS.PeerCertificates[0]`) : pas de mot de passe ni de
jeton à faire circuler. C'est le socle des architectures « zéro confiance » et des maillages de
services (*service mesh*). La difficulté n'est pas le code mais l'**exploitation** : émettre, renouveler
et révoquer les certificats de chaque service.

#### Programme complet

```go
package main

import (
	"crypto/ed25519"
	"crypto/rand"
	"crypto/tls"
	"crypto/x509"
	"crypto/x509/pkix"
	"fmt"
	"io"
	"log"
	"math/big"
	"net/http"
	"net/http/httptest"
	"time"
)

type authority struct {
	cert *x509.Certificate
	key  ed25519.PrivateKey
}

func newAuthority() *authority {
	pub, key, err := ed25519.GenerateKey(nil)
	if err != nil {
		panic(err)
	}
	tmpl := &x509.Certificate{SerialNumber: big.NewInt(1), Subject: pkix.Name{CommonName: "AC interne"},
		NotBefore: time.Now().Add(-time.Minute), NotAfter: time.Now().Add(time.Hour),
		IsCA: true, BasicConstraintsValid: true, KeyUsage: x509.KeyUsageCertSign}
	der, err := x509.CreateCertificate(rand.Reader, tmpl, tmpl, pub, key)
	if err != nil {
		panic(err)
	}
	cert, err := x509.ParseCertificate(der)
	if err != nil {
		panic(err)
	}
	return &authority{cert, key}
}

// client signe un certificat de CLIENT au nom du service.
func (a *authority) client(name string) tls.Certificate {
	pub, key, err := ed25519.GenerateKey(nil)
	if err != nil {
		panic(err)
	}
	tmpl := &x509.Certificate{SerialNumber: big.NewInt(2), Subject: pkix.Name{CommonName: name},
		NotBefore: time.Now().Add(-time.Minute), NotAfter: time.Now().Add(time.Hour),
		ExtKeyUsage: []x509.ExtKeyUsage{x509.ExtKeyUsageClientAuth}}
	der, err := x509.CreateCertificate(rand.Reader, tmpl, a.cert, pub, a.key)
	if err != nil {
		panic(err)
	}
	return tls.Certificate{Certificate: [][]byte{der}, PrivateKey: key}
}

func main() {
	ours, other := newAuthority(), newAuthority()
	pool := x509.NewCertPool()
	pool.AddCert(ours.cert)

	srv := httptest.NewUnstartedServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprint(w, "bonjour, service ", r.TLS.PeerCertificates[0].Subject.CommonName)
	}))
	srv.TLS = &tls.Config{ClientAuth: tls.RequireAndVerifyClientCert, ClientCAs: pool}
	srv.Config.ErrorLog = log.New(io.Discard, "", 0)
	srv.StartTLS()
	defer srv.Close()

	for _, c := range []struct {
		name  string
		certs []tls.Certificate
	}{
		{"signé par notre AC", []tls.Certificate{ours.client("facturation")}},
		{"sans certificat", nil},
		{"signé par une autre", []tls.Certificate{other.client("facturation")}}, // même nom, autre signature
	} {
		tr := srv.Client().Transport.(*http.Transport).Clone() // fait confiance au serveur de test
		tr.TLSClientConfig.Certificates = c.certs
		resp, err := (&http.Client{Transport: tr}).Get(srv.URL)
		if err != nil {
			fmt.Printf("%-20s connexion refusée\n", c.name)
			continue
		}
		body, _ := io.ReadAll(resp.Body)
		resp.Body.Close()
		tr.CloseIdleConnections()
		fmt.Printf("%-20s %s\n", c.name, body)
	}
}
```

Sortie :

```
signé par notre AC   bonjour, service facturation
sans certificat      connexion refusée
signé par une autre  connexion refusée
```

### Le post-quantique, par défaut

Un ordinateur quantique suffisamment puissant casserait les échanges de clés actuels (courbes
elliptiques). Le risque est **déjà** présent pour les données à longue durée de vie : un attaquant peut
enregistrer aujourd'hui des échanges chiffrés pour les déchiffrer plus tard (*harvest now, decrypt
later*).

Depuis Go 1.24, `crypto/tls` négocie par défaut un échange **hybride** : X25519 (classique) combiné à
ML-KEM-768 (algorithme post-quantique normalisé par le NIST, FIPS 203). La session reste sûre tant que
**l'un des deux** n'est pas cassé. Go 1.26 a ajouté d'autres combinaisons hybrides
(`SecP256r1MLKEM768`, `SecP384r1MLKEM1024`). Mesuré dans l'exemple : une connexion entre deux programmes
Go 1.27 négocie `X25519MLKEM768`, sans aucune configuration. `r.TLS.CurveID` (Go 1.25) permet de le
vérifier. Les **signatures** des certificats, elles, restent le plus souvent classiques. Go 1.27 sait
pourtant utiliser ML-DSA (post-quantique, FIPS 204) dans `crypto/x509` et, en TLS 1.3, dans `crypto/tls` :
la migration dépend désormais des autorités de certification.

Un client récent et un client ancien (qui ne connaît que les courbes classiques) face au même serveur : l'hybride est choisi quand les **deux** le proposent.

#### Programme complet

```go
package main

import (
	"crypto/tls"
	"fmt"
	"net/http"
	"net/http/httptest"
)

func main() {
	srv := httptest.NewTLSServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		fmt.Println("  serveur :", tls.VersionName(r.TLS.Version), r.TLS.CurveID)
	}))
	defer srv.Close()

	get := func(name string, curves ...tls.CurveID) {
		fmt.Println(name)
		tr := srv.Client().Transport.(*http.Transport).Clone()
		tr.TLSClientConfig.CurvePreferences = curves // nil : les choix par défaut de Go
		resp, err := (&http.Client{Transport: tr}).Get(srv.URL)
		if err != nil {
			fmt.Println("  erreur :", err)
			return
		}
		resp.Body.Close()
		tr.CloseIdleConnections()
		switch resp.TLS.CurveID {
		case tls.X25519MLKEM768, tls.SecP256r1MLKEM768, tls.SecP384r1MLKEM1024:
			fmt.Println("  hybride : une capture d'aujourd'hui résiste à un futur ordinateur quantique")
		default:
			fmt.Println("  classique seulement")
		}
	}
	get("client par défaut")
	get("client ancien", tls.X25519)
}
```

Sortie :

```
client par défaut
  serveur : TLS 1.3 X25519MLKEM768
  hybride : une capture d'aujourd'hui résiste à un futur ordinateur quantique
client ancien
  serveur : TLS 1.3 X25519
  classique seulement
```

### La mise à niveau de connexion

HTTP est requête-réponse : le serveur ne peut pas parler le premier. Pour un canal bidirectionnel
(messagerie, collaboration en temps réel, jeux), le client demande à **changer de protocole** sur la
connexion existante :

```
GET /chat HTTP/1.1
Connection: Upgrade
Upgrade: websocket
```

Le serveur répond `101 Switching Protocols`, et à partir de là, la connexion TCP n'est plus du HTTP.
En Go, le handler **détourne** la connexion :

```go
conn, brw, err := http.NewResponseController(w).Hijack()
```

Après `Hijack`, le serveur HTTP n'est plus responsable de rien : ni délais, ni fermeture, ni arrêt
gracieux (`Shutdown` ignore les connexions détournées, leçon 7). Côté client, après un 101, `resp.Body`
implémente aussi `io.Writer` : c'est un canal dans les deux sens.

Après `Hijack`, trois choses à savoir : `w` ne sert plus, `brw` peut déjà contenir des octets lus d'avance, et `Shutdown` ignore cette connexion.

#### Programme complet

```go
package main

import (
	"bufio"
	"context"
	"errors"
	"fmt"
	"io"
	"log"
	"net"
	"net/http"
	"net/http/httptest"
	"time"
)

func countdown(w http.ResponseWriter, r *http.Request) {
	if r.Header.Get("Upgrade") != "compte/1" {
		w.Header().Set("Upgrade", "compte/1")
		http.Error(w, "protocole compte/1 attendu", http.StatusUpgradeRequired)
		return
	}
	conn, brw, err := http.NewResponseController(w).Hijack()
	if err != nil {
		http.Error(w, "détournement impossible", http.StatusInternalServerError)
		return
	}
	defer conn.Close()                                // à nous de fermer…
	conn.SetDeadline(time.Now().Add(5 * time.Second)) // … et de borner
	_, err = w.Write([]byte("x"))
	fmt.Println("serveur, w.Write :", errors.Is(err, http.ErrHijacked))

	brw.WriteString("HTTP/1.1 101 Switching Protocols\r\nConnection: Upgrade\r\nUpgrade: compte/1\r\n\r\n")
	brw.Flush()
	for { // une ligne reçue, une ligne rendue
		line, err := brw.ReadString('\n') // brw, pas conn : des octets peuvent déjà être dans son buffer
		if err != nil {
			return
		}
		fmt.Fprintf(brw, "%d octets\n", len(line)-1)
		brw.Flush()
	}
}

func main() {
	srv := httptest.NewUnstartedServer(http.HandlerFunc(countdown))
	srv.Config.ErrorLog = log.New(io.Discard, "", 0) // le serveur signale aussi l'écriture fautive dans son journal
	srv.Start()
	resp, err := http.Get(srv.URL)
	if err != nil {
		panic(err)
	}
	resp.Body.Close()
	fmt.Println("sans Upgrade :", resp.Status)

	conn, err := net.Dial("tcp", srv.Listener.Addr().String())
	if err != nil {
		panic(err)
	}
	defer conn.Close()
	// La première ligne part dans le même envoi que la requête.
	fmt.Fprint(conn, "GET / HTTP/1.1\r\nHost: x\r\nConnection: Upgrade\r\nUpgrade: compte/1\r\n\r\nbonjour\n")
	r := bufio.NewReader(conn)
	resp, err = http.ReadResponse(r, nil)
	if err != nil {
		panic(err)
	}
	fmt.Println("avec Upgrade :", resp.Status)
	line, _ := r.ReadString('\n')
	fmt.Print("client : ", line)

	fmt.Println("Shutdown :", srv.Config.Shutdown(context.Background()))
	fmt.Fprint(conn, "toujours là\n")
	line, _ = r.ReadString('\n')
	fmt.Print("client, après Shutdown : ", line)
}
```

Sortie :

```
sans Upgrade : 426 Upgrade Required
serveur, w.Write : true
avec Upgrade : 101 Switching Protocols
client : 7 octets
Shutdown : <nil>
client, après Shutdown : 12 octets
```

### Les WebSockets

Le protocole WebSocket (RFC 6455) ajoute à ce mécanisme une poignée de main avec un en-tête de
contrôle, un **format de trames** (texte, binaire, ping, fermeture), le masquage des données du
client, et la gestion propre de la fermeture. La bibliothèque standard ne l'implémente pas ; on utilise
une bibliothèque, par exemple `github.com/coder/websocket` (maintenue, compatible `context`) ou
`github.com/gorilla/websocket`. Les règles de la leçon 9 s'y appliquent : vérifier l'**origine**
(`Origin`) pour éviter qu'un site tiers ouvre une WebSocket avec les cookies de l'utilisateur, borner la
taille des messages, poser des délais, envoyer des *pings*.

Si le serveur seul doit pousser des données (notifications, progression), les **Server-Sent Events**
suffisent : une réponse HTTP ordinaire en `text/event-stream`, streamée avec `Flush` (leçon 2), sans
mise à niveau.

Ce que fait une bibliothèque, sur les deux exemples donnés par la RFC 6455 elle-même : la réponse à la poignée de main (section 1.3) et une trame masquée (section 5.7). C'est pour comprendre ; en production, on utilise la bibliothèque.

#### Programme complet

```go
package main

import (
	"crypto/sha1"
	"encoding/base64"
	"errors"
	"fmt"
)

// accept prouve au client que le serveur a compris la demande. (SHA-1 n'a ici aucun rôle de sécurité.)
func accept(key string) string {
	sum := sha1.Sum([]byte(key + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11")) // constante fixée par la RFC
	return base64.StdEncoding.EncodeToString(sum[:])
}

// decode lit une trame courte (moins de 126 octets).
func decode(b []byte) (final bool, opcode byte, payload []byte, err error) {
	if len(b) < 2 {
		return false, 0, nil, errors.New("trame incomplète")
	}
	final, opcode = b[0]&0x80 != 0, b[0]&0x0f
	masked, n := b[1]&0x80 != 0, int(b[1]&0x7f)
	if n > 125 {
		return false, 0, nil, errors.New("longueur étendue : non traitée ici")
	}
	b = b[2:]
	if !masked {
		if len(b) < n {
			return false, 0, nil, errors.New("trame incomplète")
		}
		return final, opcode, b[:n], nil
	}
	if len(b) < 4+n {
		return false, 0, nil, errors.New("trame incomplète")
	}
	mask, data := b[:4], b[4:4+n]
	payload = make([]byte, n)
	for i := range data {
		payload[i] = data[i] ^ mask[i%4]
	}
	return final, opcode, payload, nil
}

func main() {
	fmt.Println("Sec-WebSocket-Accept:", accept("dGhlIHNhbXBsZSBub25jZQ=="))
	for _, frame := range [][]byte{
		{0x81, 0x05, 0x48, 0x65, 0x6c, 0x6c, 0x6f},                         // serveur → client
		{0x81, 0x85, 0x37, 0xfa, 0x21, 0x3d, 0x7f, 0x9f, 0x4d, 0x51, 0x58}, // client → serveur : masquée
		{0x81, 0x85, 0x37, 0xfa, 0x21, 0x3d, 0x7f},                         // coupée
	} {
		final, opcode, payload, err := decode(frame)
		fmt.Printf("finale=%t type=%d %q %v\n", final, opcode, payload, err)
	}
}
```

Sortie :

```
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
finale=true type=1 "Hello" <nil>
finale=true type=1 "Hello" <nil>
finale=false type=0 "" trame incomplète
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : secure/pki.go
// Package secure montre TLS mutuel et la mise à niveau d'une connexion HTTP.
package secure

import (
	"crypto/ecdsa"
	"crypto/elliptic"
	"crypto/rand"
	"crypto/tls"
	"crypto/x509"
	"crypto/x509/pkix"
	"math/big"
	"net"
	"time"
)

// PKI de TEST : une autorité et des certificats signés par elle. En production, les
// certificats viennent d'une vraie autorité (Let's Encrypt, PKI interne), jamais du code.
type PKI struct {
	CA     *x509.Certificate
	caKey  *ecdsa.PrivateKey
	CAPool *x509.CertPool
}

func NewPKI() (*PKI, error) {
	key, err := ecdsa.GenerateKey(elliptic.P256(), rand.Reader)
	if err != nil {
		return nil, err
	}
	tmpl := &x509.Certificate{
		SerialNumber:          big.NewInt(1),
		Subject:               pkix.Name{CommonName: "AC de test"},
		NotBefore:             time.Now().Add(-time.Hour),
		NotAfter:              time.Now().Add(24 * time.Hour),
		IsCA:                  true,
		KeyUsage:              x509.KeyUsageCertSign,
		BasicConstraintsValid: true,
	}
	der, err := x509.CreateCertificate(rand.Reader, tmpl, tmpl, &key.PublicKey, key)
	if err != nil {
		return nil, err
	}
	ca, err := x509.ParseCertificate(der)
	if err != nil {
		return nil, err
	}
	pool := x509.NewCertPool()
	pool.AddCert(ca)
	return &PKI{CA: ca, caKey: key, CAPool: pool}, nil
}

// Issue délivre un certificat pour un serveur (ip non nulle) ou un client (cn seulement).
func (p *PKI) Issue(cn string, ip net.IP, usage x509.ExtKeyUsage) (tls.Certificate, error) {
	key, err := ecdsa.GenerateKey(elliptic.P256(), rand.Reader)
	if err != nil {
		return tls.Certificate{}, err
	}
	serial, _ := rand.Int(rand.Reader, big.NewInt(1<<62))
	tmpl := &x509.Certificate{
		SerialNumber: serial,
		Subject:      pkix.Name{CommonName: cn},
		NotBefore:    time.Now().Add(-time.Hour),
		NotAfter:     time.Now().Add(time.Hour),
		KeyUsage:     x509.KeyUsageDigitalSignature,
		ExtKeyUsage:  []x509.ExtKeyUsage{usage},
	}
	if ip != nil {
		tmpl.IPAddresses = []net.IP{ip} // le client vérifie que l'adresse jointe figure dans le certificat
	}
	der, err := x509.CreateCertificate(rand.Reader, tmpl, p.CA, &key.PublicKey, p.caKey)
	if err != nil {
		return tls.Certificate{}, err
	}
	return tls.Certificate{Certificate: [][]byte{der}, PrivateKey: key}, nil
}

// ServerConfig : TLS 1.3 minimum, certificat client EXIGÉ et vérifié par l'AC (mTLS).
func ServerConfig(cert tls.Certificate, clientCAs *x509.CertPool) *tls.Config {
	return &tls.Config{
		Certificates: []tls.Certificate{cert},
		MinVersion:   tls.VersionTLS13,
		ClientAuth:   tls.RequireAndVerifyClientCert,
		ClientCAs:    clientCAs,
	}
}
```

```go
// Fichier : secure/upgrade.go
package secure

import (
	"bufio"
	"fmt"
	"io"
	"net/http"
	"strings"
)

// Upgrade bascule la connexion HTTP vers un protocole maison « shout/1 » :
// après le 101, chaque ligne reçue est renvoyée en majuscules. C'est le mécanisme
// qu'utilise WebSocket (avec, en plus, sa poignée de main et son format de trames).
func Upgrade(w http.ResponseWriter, r *http.Request) {
	if !strings.EqualFold(r.Header.Get("Upgrade"), "shout/1") {
		http.Error(w, "Upgrade: shout/1 attendu", http.StatusUpgradeRequired)
		return
	}
	conn, brw, err := http.NewResponseController(w).Hijack() // on reprend la connexion TCP brute
	if err != nil {
		http.Error(w, "détournement impossible", http.StatusInternalServerError)
		return
	}
	defer conn.Close() // après Hijack, c'est NOUS qui fermons : le serveur HTTP ne gère plus rien
	fmt.Fprint(brw, "HTTP/1.1 101 Switching Protocols\r\nConnection: Upgrade\r\nUpgrade: shout/1\r\n\r\n")
	brw.Flush()
	for {
		line, err := brw.ReadString('\n')
		if err != nil {
			return
		}
		brw.WriteString(strings.ToUpper(line))
		if err := brw.Flush(); err != nil {
			return
		}
	}
}

// Shout est le client : après le 101, resp.Body est un io.ReadWriteCloser sur la connexion.
func Shout(c *http.Client, url string, lines []string) ([]string, error) {
	req, _ := http.NewRequest("GET", url, nil)
	req.Header.Set("Connection", "Upgrade")
	req.Header.Set("Upgrade", "shout/1")
	resp, err := c.Do(req)
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusSwitchingProtocols {
		return nil, fmt.Errorf("statut %d", resp.StatusCode)
	}
	rw := resp.Body.(io.ReadWriteCloser)
	r := bufio.NewReader(rw)
	var out []string
	for _, l := range lines {
		if _, err := io.WriteString(rw, l+"\n"); err != nil {
			return out, err
		}
		reply, err := r.ReadString('\n')
		if err != nil {
			return out, err
		}
		out = append(out, strings.TrimSuffix(reply, "\n"))
	}
	return out, nil
}
```

```go
// Fichier : secure/secure_test.go
package secure

import (
	"crypto/tls"
	"crypto/x509"
	"fmt"
	"net"
	"net/http"
	"net/http/httptest"
	"slices"
	"testing"
)

func TestMutualTLS(t *testing.T) {
	pki, err := NewPKI()
	if err != nil {
		t.Fatal(err)
	}
	serverCert, _ := pki.Issue("serveur", net.ParseIP("127.0.0.1"), x509.ExtKeyUsageServerAuth)
	clientCert, _ := pki.Issue("service-facturation", nil, x509.ExtKeyUsageClientAuth)

	srv := httptest.NewUnstartedServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// Avec mTLS, l'identité du client est son certificat, vérifié par TLS.
		fmt.Fprintf(w, "bonjour %s (TLS 1.%d, échange %v)", r.TLS.PeerCertificates[0].Subject.CommonName,
			r.TLS.Version-tls.VersionTLS10, r.TLS.CurveID)
	}))
	srv.TLS = ServerConfig(serverCert, pki.CAPool)
	srv.StartTLS()
	defer srv.Close()

	client := func(certs ...tls.Certificate) *http.Client {
		return &http.Client{Transport: &http.Transport{TLSClientConfig: &tls.Config{
			RootCAs:      pki.CAPool, // on fait confiance à NOTRE AC, pas à celles du système
			Certificates: certs,
		}}}
	}

	resp, err := client(clientCert).Get(srv.URL)
	if err != nil {
		t.Fatal(err)
	}
	var body [200]byte
	n, _ := resp.Body.Read(body[:])
	resp.Body.Close()
	t.Logf("%s", body[:n])
	if want := "bonjour service-facturation (TLS 1.3, échange X25519MLKEM768)"; string(body[:n]) != want {
		t.Errorf("= %q\nattendu %q", body[:n], want)
	}

	if _, err := client().Get(srv.URL); err == nil { // sans certificat client
		t.Error("connexion acceptée sans certificat client")
	}
	if _, err := http.Get(srv.URL); err == nil { // client ordinaire : notre AC lui est inconnue
		t.Error("un client qui ne connaît pas l'AC a fait confiance au serveur")
	}
}

func TestUpgrade(t *testing.T) {
	srv := httptest.NewServer(http.HandlerFunc(Upgrade))
	defer srv.Close()
	got, err := Shout(srv.Client(), srv.URL, []string{"bonjour", "fin"})
	if err != nil || !slices.Equal(got, []string{"BONJOUR", "FIN"}) {
		t.Errorf("= %q, %v", got, err)
	}
	resp, _ := http.Get(srv.URL) // sans en-tête Upgrade
	resp.Body.Close()
	if resp.StatusCode != http.StatusUpgradeRequired {
		t.Errorf("statut = %d, attendu 426", resp.StatusCode)
	}
}
```

Sortie de `go test -race -v ./secure` (extrait) :

```
secure_test.go:45: bonjour service-facturation (TLS 1.3, échange X25519MLKEM768)
--- PASS: TestMutualTLS (0.20s)
--- PASS: TestUpgrade (0.00s)
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `NewPKI` / `Issue` | Une autorité et des certificats fabriqués **pour les tests** avec `crypto/x509`. En production, ils viennent d'une vraie AC. |
| `IPAddresses: 127.0.0.1` | Le client vérifie que l'adresse jointe figure dans le certificat du serveur. |
| `ExtKeyUsage` serveur / client | Un certificat client ne peut pas servir à se faire passer pour un serveur, et inversement. |
| `RequireAndVerifyClientCert` + `ClientCAs` | mTLS : sans certificat signé par l'AC, la poignée de main échoue — le test le vérifie. |
| `RootCAs: pki.CAPool` | Le client fait confiance à **notre** AC, sans désactiver la vérification. |
| `http.Get` échoue | Un client ordinaire ne connaît pas notre AC : il refuse le serveur. C'est le comportement voulu. |
| `r.TLS.CurveID` → `X25519MLKEM768` | L'échange hybride post-quantique, négocié par défaut. |
| `Hijack` puis `101` écrit à la main | Après le détournement, on parle directement sur la connexion TCP. |
| `resp.Body.(io.ReadWriteCloser)` | Côté client, après un 101, le corps est un canal bidirectionnel. |
| 426 Upgrade Required | Réponse correcte quand le protocole demandé manque. |

## Erreurs fréquentes

1. **`InsecureSkipVerify: true`** « pour que ça marche ».
2. **Suites de chiffrement ou versions** figées à la main sans raison.
3. **Certificat sans le bon nom/IP** (SAN) : erreurs de vérification incomprises.
4. **mTLS sans plan de renouvellement** : tout tombe le jour où les certificats expirent.
5. **Clés privées dans le dépôt Git.**
6. **Oublier qu'après `Hijack`, on gère tout** : délais, fermeture, arrêt.
7. **WebSocket sans vérification de l'`Origin`.**
8. **WebSocket là où des Server-Sent Events suffisent.**

Erreur 1 : un imposteur, avec son propre certificat, prend la place du serveur.

#### Programme complet

```go
package main

import (
	"crypto/tls"
	"crypto/x509"
	"errors"
	"fmt"
	"io"
	"log"
	"net/http"
	"net/http/httptest"
)

func main() {
	impostor := httptest.NewUnstartedServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		fmt.Println("  l'imposteur lit :", r.Header.Get("Authorization"))
	}))
	impostor.Config.ErrorLog = log.New(io.Discard, "", 0)
	impostor.StartTLS() // certificat que rien ne relie à une autorité connue
	defer impostor.Close()

	for _, skip := range []bool{false, true} {
		fmt.Println("InsecureSkipVerify:", skip)
		client := &http.Client{Transport: &http.Transport{TLSClientConfig: &tls.Config{InsecureSkipVerify: skip}}}
		req, err := http.NewRequest("GET", impostor.URL, nil)
		if err != nil {
			panic(err)
		}
		req.Header.Set("Authorization", "Bearer secret")
		resp, err := client.Do(req)
		if err != nil {
			_, unknown := errors.AsType[x509.UnknownAuthorityError](err)
			fmt.Println("  refusé avant tout envoi, autorité inconnue :", unknown)
			continue
		}
		resp.Body.Close()
	}
}
```

Sortie :

```
InsecureSkipVerify: false
  refusé avant tout envoi, autorité inconnue : true
InsecureSkipVerify: true
  l'imposteur lit : Bearer secret
```

## Bonnes pratiques Go

- Garder les valeurs par défaut de `crypto/tls` ; au plus `MinVersion: tls.VersionTLS12` ou `13`.
- AC internes dans `RootCAs` / `ClientCAs`, jamais de vérification désactivée.
- mTLS entre services, avec rotation automatique des certificats.
- Tests avec `httptest.NewTLSServer` ou une PKI de test générée en mémoire.
- Une bibliothèque éprouvée pour les WebSockets ; délais, tailles et origines contrôlés.

Erreur 4 évitée par un test : surveiller l'échéance des certificats, à partir de ce que le serveur présente réellement.

#### Programme complet

```go
// Fichier : expiry.go
package expiry

import (
	"crypto/tls"
	"fmt"
	"time"
)

// Check rend une erreur si un des certificats présentés expire dans moins de margin.
func Check(state *tls.ConnectionState, now time.Time, margin time.Duration) error {
	if state == nil {
		return fmt.Errorf("connexion sans TLS")
	}
	for _, c := range state.PeerCertificates {
		if left := c.NotAfter.Sub(now); left < margin {
			return fmt.Errorf("certificat %v : %v avant expiration, minimum %v", c.Subject, left, margin)
		}
	}
	return nil
}
```

```go
// Fichier : expiry_test.go
package expiry

import (
	"crypto/tls"
	"net/http"
	"net/http/httptest"
	"testing"
	"time"
)

func TestCheck(t *testing.T) {
	srv := httptest.NewTLSServer(http.NotFoundHandler())
	defer srv.Close()
	resp, err := srv.Client().Get(srv.URL)
	if err != nil {
		t.Fatal(err)
	}
	resp.Body.Close()
	if resp.TLS.Version != tls.VersionTLS13 {
		t.Errorf("version %s", tls.VersionName(resp.TLS.Version))
	}
	end := srv.Certificate().NotAfter
	const month = 30 * 24 * time.Hour
	for _, tt := range []struct {
		name    string
		now     time.Time
		wantErr bool
	}{
		{"deux mois avant", end.Add(-2 * month), false},
		{"une semaine avant", end.Add(-7 * 24 * time.Hour), true},
		{"expiré", end.Add(time.Hour), true},
	} {
		if err := Check(resp.TLS, tt.now, month); (err != nil) != tt.wantErr {
			t.Errorf("%s : %v", tt.name, err)
		}
	}
	if Check(nil, end, month) == nil {
		t.Error("HTTP en clair accepté")
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestCheck
--- PASS: TestCheck (0.05s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- TLS : confidentialité, intégrité, authentification du serveur (du client en mTLS).
- Ne jamais désactiver la vérification ; fournir ses AC.
- mTLS : `RequireAndVerifyClientCert` + `ClientCAs` ; l'identité est le certificat.
- Go négocie par défaut un échange hybride post-quantique (X25519MLKEM768 depuis 1.24).
- Mise à niveau : `Upgrade` → `101` → `Hijack` ; WebSocket = ce mécanisme + un format de trames.

---

➡️ [Exercices](exercices.md)
