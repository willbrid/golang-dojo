# Leçon 10 — TCP et UDP

> Sous HTTP, il y a TCP — un flux d'octets fiable et ordonné, **sans aucune notion de message**.
> Bases de données, files de messages, caches, protocoles de jeux, le serveur clé-valeur du projet 5 :
> tous définissent leur propre façon de découper ce flux en messages. Cette leçon apprend à le faire
> correctement (*framing*), à écrire des protocoles binaires, et présente UDP et le DNS.

## Objectifs

1. Écrire un serveur et un client TCP avec `net.Listen`, `Accept`, `Dial`, et des délais.
2. Découper un flux en messages : préfixe de longueur et `io.ReadFull`.
3. Encoder un protocole binaire avec `encoding/binary`, en bornant tout ce qui vient du réseau.
4. Connaître UDP et la résolution DNS avec contexte.

## Explication

### TCP : un flux, pas des messages

```go
ln, err := net.Listen("tcp", "127.0.0.1:7070")   // ":0" : port choisi par le système
conn, err := ln.Accept()                           // bloque jusqu'à un client
conn, err := net.Dial("tcp", "127.0.0.1:7070")     // côté client ; DialContext avec un contexte
```

Un `net.Conn` est un `io.Reader` + `io.Writer` + `Close` (N4 L5). Le point fondamental : **TCP ne
conserve pas les frontières des écritures**. Deux `Write` de 10 octets peuvent arriver en un `Read` de
20 octets, ou en trois `Read` de 7, 7 et 6. Un programme qui suppose « un `Write` = un `Read` »
fonctionne en local (tout arrive d'un coup) et casse sur un vrai réseau. Il faut un **framing**.

#### Programme complet

```go
package main

import (
	"bytes"
	"context"
	"fmt"
	"io"
	"net"
	"time"
)

func main() {
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		panic(err)
	}
	defer ln.Close()

	sent := bytes.Repeat([]byte("0123456789"), 100_000) // 1 Mo
	go func() {
		conn, err := ln.Accept()
		if err != nil {
			return
		}
		defer conn.Close()
		conn.Write(sent) // UN seul Write : il rend la main quand tout est confié au noyau
	}()

	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
	defer cancel()
	var d net.Dialer
	conn, err := d.DialContext(ctx, "tcp", ln.Addr().String())
	if err != nil {
		panic(err)
	}
	defer conn.Close()

	var got []byte
	buf := make([]byte, 64<<10)
	reads := 0
	for {
		n, err := conn.Read(buf)
		got = append(got, buf[:n]...) // n d'abord, err ensuite (N4 L5)
		if err == io.EOF {            // le pair a fermé
			break
		}
		if err != nil {
			panic(err)
		}
		reads++
	}
	fmt.Println("1 Write, plusieurs Read :", reads > 1)
	fmt.Println("octets intacts et dans l'ordre :", bytes.Equal(got, sent))
}
```

Sortie :

```
1 Write, plusieurs Read : true
octets intacts et dans l'ordre : true
```

### Trois façons de découper

| Méthode | Exemple | Remarque |
|---|---|---|
| **délimiteur** | une commande par ligne (`\n`) — projet 5, SMTP, Redis | simple, lisible ; le délimiteur ne doit pas apparaître dans les données (ou être échappé) ; `bufio.Scanner` avec une limite (64 Kio par défaut) |
| **préfixe de longueur** | 4 octets de longueur puis la charge | données binaires quelconques ; lecture exacte avec `io.ReadFull` |
| longueur fixe | des enregistrements de 128 octets | rare |

Pour le préfixe de longueur :

```go
var hdr [5]byte
io.ReadFull(r, hdr[:])                         // EXACTEMENT 5 octets, quel que soit le découpage
n := binary.BigEndian.Uint32(hdr[1:])
if n > MaxPayload { … }                         // TOUJOURS borner avant d'allouer
payload := make([]byte, n)
io.ReadFull(r, payload)
```

`io.ReadFull` rend `io.EOF` si **rien** n'a été lu (fin propre entre deux messages) et
`io.ErrUnexpectedEOF` si la connexion s'est fermée **au milieu** d'un message — deux situations à
distinguer.

La borne `MaxPayload` est vitale : sans elle, quatre octets `FF FF FF FF` envoyés par n'importe qui
font allouer 4 Gio au serveur — la bombe de décompression de N5 L7, version réseau.

#### Programme complet

```go
package main

import (
	"bufio"
	"encoding/binary"
	"errors"
	"fmt"
	"io"
	"strings"
)

const maxPayload = 1000

// Préfixe de longueur : 4 octets, puis la charge.
func writeFrame(w io.Writer, p []byte) error {
	b := binary.BigEndian.AppendUint32(nil, uint32(len(p)))
	_, err := w.Write(append(b, p...))
	return err
}

func readFrame(r io.Reader) ([]byte, error) {
	var hdr [4]byte
	if _, err := io.ReadFull(r, hdr[:]); err != nil {
		return nil, err // io.EOF ici = fin propre, entre deux messages
	}
	n := binary.BigEndian.Uint32(hdr[:])
	if n > maxPayload {
		return nil, fmt.Errorf("%d octets annoncés, maximum %d", n, maxPayload)
	}
	p := make([]byte, n)
	if _, err := io.ReadFull(r, p); err != nil {
		if errors.Is(err, io.EOF) { // en-tête reçu mais aucune charge : ce n'est PAS une fin propre
			err = io.ErrUnexpectedEOF
		}
		return nil, err
	}
	return p, nil
}

func main() {
	fmt.Println("— délimiteur")
	sc := bufio.NewScanner(strings.NewReader("GET a\nSET b " + strings.Repeat("x", 50) + "\n"))
	sc.Buffer(make([]byte, 0, 16), 32) // lignes de 32 octets au plus
	for sc.Scan() {
		fmt.Printf("%q\n", sc.Text())
	}
	fmt.Println(sc.Err())

	fmt.Println("— préfixe de longueur")
	var wire strings.Builder
	writeFrame(&wire, []byte("deux\nlignes")) // le contenu est libre
	writeFrame(&wire, nil)                    // un message vide est un message
	for _, stream := range []string{wire.String(), wire.String()[:9], "\x00\x00\x00\x05", "\xff\xff\xff\xff"} {
		r := strings.NewReader(stream)
		for {
			p, err := readFrame(r)
			if err != nil {
				fmt.Println("  fin :", err)
				break
			}
			fmt.Printf("  %q\n", p)
		}
	}

	fmt.Println("— longueur fixe")
	r := strings.NewReader("AAAABBBBCC")
	var rec [4]byte
	for {
		_, err := io.ReadFull(r, rec[:])
		if err != nil {
			fmt.Println("  fin :", err)
			break
		}
		fmt.Printf("  %s\n", rec[:])
	}
}
```

Sortie :

```
— délimiteur
"GET a"
bufio.Scanner: token too long
— préfixe de longueur
  "deux\nlignes"
  ""
  fin : EOF
  fin : unexpected EOF
  fin : unexpected EOF
  fin : 4294967295 octets annoncés, maximum 1000
— longueur fixe
  AAAA
  BBBB
  fin : unexpected EOF
```

### `encoding/binary`

`binary.BigEndian.PutUint32(b, v)` / `Uint32(b)` encodent les entiers dans un ordre d'octets fixé.
Les protocoles réseau utilisent par convention le **gros-boutiste** (*big-endian*, « ordre réseau »).
`binary.Read`/`binary.Write` (et `binary.Append`, Go 1.23) encodent des structs entières, mais par
réflexion — plus lents ; pour un protocole chaud, on encode champ par champ, avec `PutUint32` ou
`binary.BigEndian.AppendUint32` (Go 1.19).

#### Programme complet

```go
package main

import (
	"bytes"
	"encoding/binary"
	"fmt"
)

type header struct { // taille fixe exigée : pas de string, de slice ni de int
	Kind   uint8
	Flags  uint8
	Length uint32
}

func main() {
	b := make([]byte, 4)
	binary.BigEndian.PutUint32(b, 0x01020304)
	fmt.Printf("gros-boutiste  % x\n", b)
	binary.LittleEndian.PutUint32(b, 0x01020304)
	fmt.Printf("petit-boutiste % x\n", b)
	fmt.Println("relu :", binary.LittleEndian.Uint32(b) == 0x01020304)

	// Champ par champ, sans réflexion : la forme des protocoles chauds.
	h := header{Kind: 7, Length: 300}
	msg := []byte{h.Kind, h.Flags}
	msg = binary.BigEndian.AppendUint32(msg, h.Length)

	// La struct entière ; aucun octet de remplissage n'est ajouté (contrairement à la mémoire, N2 L2).
	whole, err := binary.Append(nil, binary.BigEndian, h)
	fmt.Printf("% x | % x %v | taille %d\n", msg, whole, err, binary.Size(h))

	var back header
	err = binary.Read(bytes.NewReader(whole), binary.BigEndian, &back)
	fmt.Println(back == h, err)

	_, err = binary.Append(nil, binary.BigEndian, struct{ N int }{1})
	fmt.Println(err)
}
```

Sortie :

```
gros-boutiste  01 02 03 04
petit-boutiste 04 03 02 01
relu : true
07 00 00 00 01 2c | 07 00 00 00 01 2c <nil> | taille 6
true <nil>
binary.Append: some values are not fixed-sized in type struct { N int }
```

### Délais : `SetDeadline`

Une connexion n'a **aucun délai** par défaut. `conn.SetDeadline(t)` (ou `SetReadDeadline` /
`SetWriteDeadline`) fixe une **échéance absolue** : au-delà, les opérations en cours et futures
échouent avec une erreur dont `Timeout()` est vrai (`errors.Is(err, os.ErrDeadlineExceeded)`). Pour un
délai d'**inactivité**, on la **repousse** avant chaque lecture.

Le délai est aussi le moyen d'**interrompre** une lecture bloquée depuis une autre goroutine (avec
`SetReadDeadline(time.Now())`), tout comme `Close`. C'est ainsi qu'on relie un `context` à une
connexion : `context.AfterFunc(ctx, func() { conn.Close() })` (Go 1.21).

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"net"
	"os"
	"time"
)

func pair() (client, server net.Conn) {
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		panic(err)
	}
	defer ln.Close()
	client, err = net.Dial("tcp", ln.Addr().String())
	if err != nil {
		panic(err)
	}
	server, err = ln.Accept()
	if err != nil {
		panic(err)
	}
	return client, server
}

func main() {
	client, server := pair()
	defer client.Close()
	defer server.Close()
	buf := make([]byte, 10)

	server.SetReadDeadline(time.Now().Add(50 * time.Millisecond))
	_, err := server.Read(buf)
	fmt.Println("délai :", errors.Is(err, os.ErrDeadlineExceeded))

	client.Write([]byte("bonjour"))
	_, err = server.Read(buf)
	fmt.Println("échéance absolue, toujours dépassée :", errors.Is(err, os.ErrDeadlineExceeded))
	server.SetReadDeadline(time.Time{}) // la valeur zéro retire l'échéance ; la connexion est intacte
	n, err := server.Read(buf)
	fmt.Printf("après l'avoir retirée : %q %v\n", buf[:n], err)

	// Interrompre une lecture bloquée, depuis une autre goroutine.
	time.AfterFunc(50*time.Millisecond, func() { server.SetReadDeadline(time.Now()) })
	_, err = server.Read(buf)
	fmt.Println("débloquée par une échéance immédiate :", errors.Is(err, os.ErrDeadlineExceeded))

	// Relier un contexte à la connexion.
	ctx, cancel := context.WithCancel(context.Background())
	stop := context.AfterFunc(ctx, func() { server.Close() })
	defer stop()
	time.AfterFunc(50*time.Millisecond, cancel)
	server.SetReadDeadline(time.Time{})
	_, err = server.Read(buf)
	fmt.Println("débloquée par le contexte :", errors.Is(err, net.ErrClosed))
}
```

Sortie :

```
délai : true
échéance absolue, toujours dépassée : true
après l'avoir retirée : "bonjour" <nil>
débloquée par une échéance immédiate : true
débloquée par le contexte : true
```

### Le serveur type

Une boucle `Accept`, une goroutine par connexion, un arrêt par contexte qui **ferme le listener**
(pour débloquer `Accept`) et **ferme les connexions** (pour débloquer les `Read`), puis un `WaitGroup`
pour attendre leur fin. C'est la structure de l'exemple — et celle attendue au projet 5.

Un service qui rend chaque ligne en majuscules : la même structure que l'exemple, réduite à l'essentiel.

#### Programme complet

```go
package main

import (
	"bufio"
	"context"
	"errors"
	"fmt"
	"net"
	"strings"
	"sync"
	"time"
)

func serve(ctx context.Context, ln net.Listener) error {
	stop := context.AfterFunc(ctx, func() { ln.Close() }) // débloque Accept
	defer stop()
	var wg sync.WaitGroup
	defer wg.Wait() // ne rend la main qu'une fois toutes les connexions finies
	for {
		conn, err := ln.Accept()
		if err != nil {
			if ctx.Err() != nil {
				return nil // arrêt demandé : pas une erreur
			}
			return err
		}
		wg.Go(func() { handle(ctx, conn) })
	}
}

func handle(ctx context.Context, conn net.Conn) {
	defer conn.Close()
	stop := context.AfterFunc(ctx, func() { conn.Close() }) // débloque Read
	defer stop()
	sc := bufio.NewScanner(conn)
	for {
		conn.SetDeadline(time.Now().Add(time.Minute)) // inactivité, repoussée à chaque tour
		if !sc.Scan() {
			return
		}
		if _, err := fmt.Fprintln(conn, strings.ToUpper(sc.Text())); err != nil {
			return
		}
	}
}

func main() {
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		panic(err)
	}
	ctx, cancel := context.WithCancel(context.Background())
	done := make(chan error)
	go func() { done <- serve(ctx, ln) }()

	var readers []*bufio.Reader
	for i := range 3 { // trois clients ouverts en même temps
		conn, err := net.Dial("tcp", ln.Addr().String())
		if err != nil {
			panic(err)
		}
		defer conn.Close()
		fmt.Fprintf(conn, "client %d\n", i)
		r := bufio.NewReader(conn)
		line, _ := r.ReadString('\n')
		fmt.Print(line)
		readers = append(readers, r)
	}

	cancel() // les trois clients sont encore connectés, et silencieux
	fmt.Println("serve :", <-done)
	_, err = readers[0].ReadString('\n')
	fmt.Println("côté client, connexion terminée :", err != nil)
	_, err = net.Dial("tcp", ln.Addr().String())
	fmt.Println("nouvelle connexion refusée :", err != nil, "| listener fermé :", errors.Is(ln.Close(), net.ErrClosed))
}
```

Sortie :

```
CLIENT 0
CLIENT 1
CLIENT 2
serve : <nil>
côté client, connexion terminée : true
nouvelle connexion refusée : true | listener fermé : true
```

### UDP

UDP envoie des **datagrammes** indépendants : pas de connexion, pas de garantie de livraison ni d'ordre,
mais les **frontières sont conservées** (un envoi = une réception, ou rien). Utilisé pour le DNS, la
vidéo, les jeux, les métriques (StatsD), là où la latence prime et où une perte est acceptable.

```go
pc, _ := net.ListenPacket("udp", "127.0.0.1:9000")
buf := make([]byte, 1500)                       // taille typique d'un paquet (MTU)
n, addr, _ := pc.ReadFrom(buf)                  // un datagramme entier, et son expéditeur
pc.WriteTo(buf[:n], addr)                       // réponse
```

Un datagramme plus grand que le buffer est **tronqué** sans erreur sur la plupart des systèmes. Et
comme l'adresse source d'un paquet UDP se falsifie facilement, un serveur UDP qui répond plus gros qu'il
ne reçoit peut servir d'**amplificateur** dans une attaque.

La troncature et l'écho sont l'exercice E4. Ici : les frontières, l'absence d'accusé, et le délai indispensable.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"net"
	"net/netip"
	"os"
	"time"
)

func main() {
	pc, err := net.ListenUDP("udp", net.UDPAddrFromAddrPort(netip.MustParseAddrPort("127.0.0.1:0")))
	if err != nil {
		panic(err)
	}
	defer pc.Close()

	// « Dial » n'échange rien : il fixe seulement le destinataire.
	c, err := net.Dial("udp", pc.LocalAddr().String())
	if err != nil {
		panic(err)
	}
	defer c.Close()
	for _, metric := range []string{"requetes:1|c", "", "latence:12|ms"} { // un datagramme vide est permis
		c.Write([]byte(metric))
	}

	buf := make([]byte, 1500)
	for range 3 {
		n, from, err := pc.ReadFromUDPAddrPort(buf)
		fmt.Printf("%2d octets %-16q de notre client : %-5t %v\n", n, buf[:n], from.String() == c.LocalAddr().String(), err)
	}

	// Rien ne viendra, et rien ne le dira : sans échéance, attente éternelle.
	pc.SetReadDeadline(time.Now().Add(50 * time.Millisecond))
	_, _, err = pc.ReadFromUDPAddrPort(buf)
	fmt.Println("silence :", errors.Is(err, os.ErrDeadlineExceeded))

	pc.Close()
	n, err := c.Write([]byte("il y a quelqu'un ?"))
	fmt.Println("écrire vers personne :", n, err)
}
```

Sortie :

```
12 octets "requetes:1|c"   de notre client : true  <nil>
 0 octets ""               de notre client : true  <nil>
13 octets "latence:12|ms"  de notre client : true  <nil>
silence : true
écrire vers personne : 18 <nil>
```

### DNS

```go
r := &net.Resolver{}
addrs, err := r.LookupHost(ctx, "go.dev")       // avec contexte : délai et annulation
mx, err := r.LookupMX(ctx, "exemple.fr")
```

Go a son propre résolveur DNS (pur Go) et peut aussi utiliser celui du système (via cgo) selon la
plateforme ; `GODEBUG=netdns=go` ou `=cgo` force l'un ou l'autre. Toujours passer un contexte : une
résolution lente bloque sinon tout le `Dial`.

Sans réseau : le serveur DNS du programme est faux, et ne répond jamais.

#### Programme complet

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"net"
	"time"
)

func main() {
	silent, err := net.ListenPacket("udp", "127.0.0.1:0")
	if err != nil {
		panic(err)
	}
	defer silent.Close()

	r := &net.Resolver{
		PreferGo: true, // le résolveur écrit en Go : lui seul utilise Dial
		Dial: func(ctx context.Context, _, _ string) (net.Conn, error) {
			var d net.Dialer
			return d.DialContext(ctx, "udp", silent.LocalAddr().String())
		},
	}

	addrs, err := r.LookupHost(context.Background(), "192.0.2.7")
	fmt.Println("une adresse n'a pas besoin de DNS :", addrs, err)

	ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
	defer cancel()
	start := time.Now()
	_, err = r.LookupHost(ctx, "exemple.invalid.")
	if e, ok := errors.AsType[*net.DNSError](err); ok {
		fmt.Printf("nom %q, délai : %t, introuvable : %t\n", e.Name, e.IsTimeout, e.IsNotFound)
	}
	fmt.Println("abandon rapide :", time.Since(start) < time.Second)
}
```

Sortie :

```
une adresse n'a pas besoin de DNS : [192.0.2.7] <nil>
nom "exemple.invalid.", délai : true, introuvable : false
abandon rapide : true
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : frame/frame.go
// Package frame implémente un protocole binaire à messages préfixés par leur longueur :
//
//	+--------+-----------------+----------------------+
//	| type   | longueur (u32,  | charge utile         |
//	| 1 octet| gros-boutiste)  | « longueur » octets  |
//	+--------+-----------------+----------------------+
package frame

import (
	"bufio"
	"context"
	"encoding/binary"
	"errors"
	"fmt"
	"io"
	"net"
	"strings"
	"sync"
	"time"
)

const (
	TypeEcho  byte = 1
	TypeUpper byte = 2
	TypeError byte = 0xFF
)

// MaxPayload borne la taille annoncée : sans elle, un en-tête de 4 octets
// pourrait réclamer 4 Gio d'allocation (N5 L7 : la bombe).
const MaxPayload = 1 << 20

var ErrTooLarge = errors.New("message trop grand")

type Message struct {
	Type    byte
	Payload []byte
}

// Write écrit un message complet. Un seul Write sur un bufio.Writer vidé ensuite :
// l'en-tête et la charge partent ensemble.
func Write(w *bufio.Writer, m Message) error {
	if len(m.Payload) > MaxPayload {
		return ErrTooLarge
	}
	var hdr [5]byte
	hdr[0] = m.Type
	binary.BigEndian.PutUint32(hdr[1:], uint32(len(m.Payload)))
	if _, err := w.Write(hdr[:]); err != nil {
		return err
	}
	if _, err := w.Write(m.Payload); err != nil {
		return err
	}
	return w.Flush()
}

// Read lit exactement un message. io.ReadFull : un Read TCP peut rendre moins que demandé (N4 L5).
func Read(r io.Reader) (Message, error) {
	var hdr [5]byte
	if _, err := io.ReadFull(r, hdr[:]); err != nil {
		return Message{}, err // io.EOF propre si la connexion se ferme entre deux messages
	}
	n := binary.BigEndian.Uint32(hdr[1:])
	if n > MaxPayload {
		return Message{}, fmt.Errorf("longueur annoncée %d : %w", n, ErrTooLarge)
	}
	payload := make([]byte, n)
	if _, err := io.ReadFull(r, payload); err != nil {
		return Message{}, fmt.Errorf("charge tronquée : %w", err) // io.ErrUnexpectedEOF
	}
	return Message{Type: hdr[0], Payload: payload}, nil
}

// Serve accepte des connexions jusqu'à l'annulation de ctx ; une goroutine par connexion.
func Serve(ctx context.Context, ln net.Listener, idle time.Duration) error {
	var wg sync.WaitGroup
	defer wg.Wait()
	stop := context.AfterFunc(ctx, func() { ln.Close() }) // débloque Accept à l'annulation
	defer stop()
	for {
		conn, err := ln.Accept()
		if err != nil {
			if ctx.Err() != nil {
				return nil
			}
			return err
		}
		wg.Go(func() { handle(ctx, conn, idle) })
	}
}

func handle(ctx context.Context, conn net.Conn, idle time.Duration) {
	defer conn.Close()
	stop := context.AfterFunc(ctx, func() { conn.Close() }) // débloque Read à l'arrêt
	defer stop()
	r, w := bufio.NewReader(conn), bufio.NewWriter(conn)
	for {
		conn.SetDeadline(time.Now().Add(idle)) // délai d'inactivité, renouvelé à chaque message
		m, err := Read(r)
		if err != nil {
			if errors.Is(err, ErrTooLarge) {
				Write(w, Message{Type: TypeError, Payload: []byte(err.Error())})
			}
			return // EOF, délai, ou protocole violé : on ferme
		}
		var reply Message
		switch m.Type {
		case TypeEcho:
			reply = m
		case TypeUpper:
			reply = Message{Type: TypeUpper, Payload: []byte(strings.ToUpper(string(m.Payload)))}
		default:
			reply = Message{Type: TypeError, Payload: fmt.Appendf(nil, "type inconnu %d", m.Type)}
		}
		if err := Write(w, reply); err != nil {
			return
		}
	}
}
```

```go
// Fichier : frame/frame_test.go
package frame

import (
	"bufio"
	"bytes"
	"context"
	"encoding/binary"
	"errors"
	"io"
	"net"
	"testing"
	"time"
)

func startServer(t *testing.T) string {
	t.Helper()
	ln, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		t.Fatal(err)
	}
	ctx, cancel := context.WithCancel(context.Background())
	done := make(chan error, 1)
	go func() { done <- Serve(ctx, ln, 2*time.Second) }()
	t.Cleanup(func() {
		cancel()
		if err := <-done; err != nil {
			t.Errorf("Serve : %v", err)
		}
	})
	return ln.Addr().String()
}

func TestRoundTrip(t *testing.T) {
	conn, err := net.Dial("tcp", startServer(t))
	if err != nil {
		t.Fatal(err)
	}
	defer conn.Close()
	r, w := bufio.NewReader(conn), bufio.NewWriter(conn)
	for _, tc := range []struct {
		in, want Message
	}{
		{Message{TypeEcho, []byte("bonjour")}, Message{TypeEcho, []byte("bonjour")}},
		{Message{TypeUpper, []byte("été")}, Message{TypeUpper, []byte("ÉTÉ")}},
		{Message{TypeEcho, nil}, Message{TypeEcho, []byte{}}},
		{Message{42, []byte("x")}, Message{TypeError, []byte("type inconnu 42")}},
	} {
		if err := Write(w, tc.in); err != nil {
			t.Fatal(err)
		}
		got, err := Read(r)
		if err != nil || got.Type != tc.want.Type || !bytes.Equal(got.Payload, tc.want.Payload) {
			t.Errorf("%v → %v %q (%v), attendu %v %q", tc.in.Type, got.Type, got.Payload, err, tc.want.Type, tc.want.Payload)
		}
	}
}

// Un octet à la fois : le framing doit tenir, quel que soit le découpage TCP.
func TestByteByByte(t *testing.T) {
	var buf bytes.Buffer
	w := bufio.NewWriter(&buf)
	Write(w, Message{TypeEcho, []byte("fragmenté")})
	got, err := Read(iotestOneByte{&buf})
	if err != nil || string(got.Payload) != "fragmenté" {
		t.Errorf("%q, %v", got.Payload, err)
	}
}

type iotestOneByte struct{ r io.Reader }

func (o iotestOneByte) Read(p []byte) (int, error) { return o.r.Read(p[:min(1, len(p))]) }

func TestHugeLength(t *testing.T) {
	var hdr [5]byte
	hdr[0] = TypeEcho
	binary.BigEndian.PutUint32(hdr[1:], 0xFFFFFFFF) // annonce 4 Gio
	if _, err := Read(bytes.NewReader(hdr[:])); !errors.Is(err, ErrTooLarge) {
		t.Errorf("err = %v, attendu ErrTooLarge sans allocation", err)
	}
}

func TestTruncated(t *testing.T) {
	var hdr [5]byte
	binary.BigEndian.PutUint32(hdr[1:], 10)
	_, err := Read(bytes.NewReader(append(hdr[:], "abc"...)))
	if !errors.Is(err, io.ErrUnexpectedEOF) {
		t.Errorf("err = %v, attendu io.ErrUnexpectedEOF", err)
	}
}

func FuzzRead(f *testing.F) {
	f.Add([]byte{1, 0, 0, 0, 3, 'a', 'b', 'c'})
	f.Fuzz(func(t *testing.T, data []byte) {
		Read(bytes.NewReader(data)) // ne doit jamais paniquer ni allouer plus que MaxPayload
	})
}
```

`go test -race ./frame` passe, et `go test -run '^$' -fuzz FuzzRead -fuzztime 10s ./frame` ne trouve
rien : aucune entrée ne fait paniquer `Read` ni allouer plus de 1 Mio.

## Explication du code

| Élément | Ce qui compte |
|---|---|
| Le schéma en commentaire de paquet | Un protocole binaire se **documente** octet par octet ; c'est son contrat. |
| `io.ReadFull` pour l'en-tête et la charge | Correct quel que soit le découpage TCP — `TestByteByByte` le prouve en livrant un octet à la fois. |
| `n > MaxPayload` **avant** `make` | `TestHugeLength` envoie une longueur de 4 Gio : refus, sans allocation. |
| `io.ErrUnexpectedEOF` | `TestTruncated` : une charge coupée est distinguée d'une fin propre. |
| `bufio.Writer` + `Flush` | En-tête et charge sont regroupés dans le buffer : un petit message part en une seule écriture réseau. Un message plus grand que le buffer (4 Kio par défaut) en demande plusieurs. |
| `conn.SetDeadline` renouvelé à chaque message | Délai d'**inactivité** : un client silencieux est déconnecté. |
| `context.AfterFunc(ctx, ln.Close)` | L'annulation débloque `Accept` ; `Serve` rend alors `nil`. |
| `context.AfterFunc(ctx, conn.Close)` | Et débloque les `Read` en cours dans chaque connexion. |
| `defer wg.Wait()` dans `Serve` | `Serve` ne rend la main qu'une fois toutes les connexions fermées : aucune goroutine ne fuit. |
| `startServer` avec `t.Cleanup` | Chaque test arrête son serveur et vérifie que l'arrêt est propre. |
| `FuzzRead` | Toute fonction qui lit le réseau se fuzze (N5 L7). |

## Erreurs fréquentes

1. **Supposer qu'un `Read` rend un message entier.**
2. **`conn.Read(buf)` au lieu de `io.ReadFull`** pour un en-tête de taille fixe.
3. **Allouer la longueur annoncée sans borne.**
4. **Aucun délai** sur les connexions.
5. **Ne pas débloquer `Accept` et `Read` à l'arrêt** : le serveur ne s'arrête jamais.
6. **Ordre des octets non spécifié** (ou `NativeEndian` dans un protocole réseau).
7. **UDP avec un buffer trop petit** : troncature silencieuse.
8. **Résolution DNS sans contexte.**

Erreur 6 : les deux programmes « marchent », mais ne lisent pas le même nombre.

#### Programme complet

```go
package main

import (
	"encoding/binary"
	"fmt"
)

func main() {
	wire := binary.BigEndian.AppendUint32(nil, 5) // l'émetteur : « 5 octets suivent »
	fmt.Printf("sur le fil : % x\n", wire)
	fmt.Println("récepteur gros-boutiste  :", binary.BigEndian.Uint32(wire))
	fmt.Println("récepteur petit-boutiste :", binary.LittleEndian.Uint32(wire), "octets attendus")
	// NativeEndian donnerait l'un ou l'autre selon la machine : jamais dans un protocole.
}
```

Sortie :

```
sur le fil : 00 00 00 05
récepteur gros-boutiste  : 5
récepteur petit-boutiste : 83886080 octets attendus
```

## Bonnes pratiques Go

- Documenter le format octet par octet ; gros-boutiste.
- `io.ReadFull` pour les lectures de taille connue ; `bufio.Scanner` borné pour les protocoles en lignes.
- Borner toute longueur, tout compte, toute taille annoncés par le pair.
- `SetDeadline` systématique, renouvelé pour l'inactivité.
- Arrêt : fermer listener et connexions via le contexte, attendre les goroutines.
- Fuzzer le décodeur ; tester avec un lecteur qui livre un octet à la fois.

#### Programme complet

```go
// Fichier : record.go
// Package record code des mesures. Format, en gros-boutiste :
//
//	octet 0     longueur du nom (1 à 32)
//	octets 1…n  nom
//	8 octets    valeur, entier signé
package record

import (
	"encoding/binary"
	"errors"
	"fmt"
	"io"
)

const maxName = 32

type Record struct {
	Name  string
	Value int64
}

func (r Record) Append(b []byte) ([]byte, error) {
	if len(r.Name) == 0 || len(r.Name) > maxName {
		return nil, fmt.Errorf("nom de %d octets", len(r.Name))
	}
	b = append(b, byte(len(r.Name)))
	b = append(b, r.Name...)
	return binary.BigEndian.AppendUint64(b, uint64(r.Value)), nil
}

func Read(r io.Reader) (Record, error) {
	var n [1]byte
	if _, err := io.ReadFull(r, n[:]); err != nil {
		return Record{}, err // io.EOF : fin propre
	}
	if n[0] == 0 || n[0] > maxName {
		return Record{}, fmt.Errorf("nom de %d octets", n[0])
	}
	rest := make([]byte, int(n[0])+8)
	if _, err := io.ReadFull(r, rest); err != nil {
		if errors.Is(err, io.EOF) {
			err = io.ErrUnexpectedEOF
		}
		return Record{}, err
	}
	return Record{string(rest[:n[0]]), int64(binary.BigEndian.Uint64(rest[n[0]:]))}, nil
}
```

```go
// Fichier : record_test.go
package record

import (
	"bytes"
	"errors"
	"io"
	"testing"
	"testing/iotest"
)

func TestRoundTrip(t *testing.T) {
	want := Record{"température", -40}
	b, err := want.Append(nil)
	if err != nil {
		t.Fatal(err)
	}
	r := iotest.OneByteReader(bytes.NewReader(b)) // le pire découpage possible
	if got, err := Read(r); got != want || err != nil {
		t.Errorf("= %v, %v", got, err)
	}
	if _, err := Read(r); err != io.EOF {
		t.Errorf("fin propre : %v", err)
	}
	for i := 1; i < len(b); i++ { // coupé à CHAQUE endroit possible
		if _, err := Read(bytes.NewReader(b[:i])); !errors.Is(err, io.ErrUnexpectedEOF) {
			t.Errorf("coupé après %d octets : %v", i, err)
		}
	}
}

func FuzzRead(f *testing.F) {
	f.Add([]byte("\x01a\x00\x00\x00\x00\x00\x00\x00\x05"))
	f.Add([]byte("\xff"))
	f.Fuzz(func(t *testing.T, b []byte) {
		rec, err := Read(bytes.NewReader(b))
		if err != nil {
			return
		}
		again, err := rec.Append(nil)
		if err != nil || !bytes.HasPrefix(b, again) {
			t.Errorf("%q → %v → %q, %v", b, rec, again, err)
		}
	})
}
```

Sortie :

```
$ go test -v .
=== RUN   TestRoundTrip
--- PASS: TestRoundTrip (0.00s)
=== RUN   FuzzRead
=== RUN   FuzzRead/seed#0
=== RUN   FuzzRead/seed#1
--- PASS: FuzzRead (0.00s)
    --- PASS: FuzzRead/seed#0 (0.00s)
    --- PASS: FuzzRead/seed#1 (0.00s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- TCP = un **flux** : il faut un framing (délimiteur ou préfixe de longueur).
- `io.ReadFull` : `io.EOF` (rien lu) vs `io.ErrUnexpectedEOF` (message coupé).
- Toute longueur reçue est **bornée** avant allocation.
- `SetDeadline` (absolu) ; `Close` ou une échéance immédiate pour interrompre.
- UDP : datagrammes, frontières conservées, aucune garantie.
- DNS : `net.Resolver` avec contexte.

---

➡️ [Exercices](exercices.md)
