# Leçon 12 — RPC et gRPC

> REST et JSON conviennent aux API publiques : lisibles, universelles, testables avec `curl`. Entre
> services internes, d'autres critères pèsent : un **contrat typé** vérifié à la compilation des deux
> côtés, un format binaire compact, le **streaming** dans les deux sens. C'est ce qu'apporte gRPC —
> né chez Google, et très répandu dans l'écosystème Go (Kubernetes, etcd, beaucoup de bases de données
> l'utilisent). Cette leçon le met en œuvre, et dit quand **ne pas** l'utiliser.

## Objectifs

1. Décrire un service dans un fichier `.proto` et générer le code Go.
2. Implémenter un serveur gRPC unaire et en flux, et l'appeler.
3. Utiliser les codes d'état gRPC, le contexte et les intercepteurs.
4. Choisir entre REST et gRPC.

## Explication

### Le contrat d'abord : Protocol Buffers

Un fichier `.proto` décrit les **messages** et le **service** :

```proto
message Item {
  string sku = 1;
  int64 price_cents = 3;
}

service InventoryService {
  rpc GetItem(GetItemRequest) returns (Item);
}
```

Les **numéros de champ** (`= 1`, `= 3`) sont l'identité de chaque champ dans le format binaire — pas
le nom. D'où les règles d'évolution : on peut **ajouter** des champs, **renommer** un champ sans
casser le format binaire (le JSON et le code Go généré, eux, changent), mais **jamais réutiliser** un numéro ni changer le type d'un champ existant (on marque les
anciens numéros `reserved`). Un champ absent vaut sa zéro-valeur, comme en Go.

Sans rien générer : le paquet officiel `protowire` écrit et lit les octets d'un message. On y voit que seul le **numéro** voyage, jamais le nom.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require google.golang.org/protobuf v1.36.11
```

```go
// Fichier : main.go
package main

import (
	"encoding/json"
	"fmt"

	"google.golang.org/protobuf/encoding/protowire"
)

// encode écrit : sku = 1 (string), price_cents = 3 (int64), et description = 5 si elle est fournie.
func encode(sku string, price uint64, description string) []byte {
	b := protowire.AppendTag(nil, 1, protowire.BytesType)
	b = protowire.AppendString(b, sku)
	b = protowire.AppendTag(b, 3, protowire.VarintType)
	b = protowire.AppendVarint(b, price)
	if description != "" { // en proto3, une valeur zéro n'est pas envoyée
		b = protowire.AppendTag(b, 5, protowire.BytesType)
		b = protowire.AppendString(b, description)
	}
	return b
}

// decode est un ANCIEN lecteur : il connaît 1, 3 et 4, et saute le reste.
func decode(b []byte) (sku string, price, stock uint64, err error) {
	for len(b) > 0 {
		num, typ, n := protowire.ConsumeTag(b)
		if n < 0 {
			return "", 0, 0, protowire.ParseError(n)
		}
		b = b[n:]
		switch {
		case num == 1 && typ == protowire.BytesType:
			sku, n = protowire.ConsumeString(b)
		case num == 3 && typ == protowire.VarintType:
			price, n = protowire.ConsumeVarint(b)
		case num == 4 && typ == protowire.VarintType:
			stock, n = protowire.ConsumeVarint(b)
		default:
			n = protowire.ConsumeFieldValue(num, typ, b) // inconnu : sauté sans erreur
		}
		if n < 0 {
			return "", 0, 0, protowire.ParseError(n)
		}
		b = b[n:]
	}
	return sku, price, stock, nil
}

func main() {
	b := encode("KB-01", 4990, "")
	j, _ := json.Marshal(map[string]any{"sku": "KB-01", "price_cents": 4990})
	fmt.Printf("% x\n%d octets, contre %d en JSON\n", b, len(b), len(j))
	fmt.Println(decode(b)) // stock absent : zéro

	b = encode("KB-01", 4990, "clavier mécanique") // un écrivain plus récent
	fmt.Println(decode(b))
	_, _, _, err := decode(b[:4])
	fmt.Println("message coupé :", err)
}
```

Sortie :

```
0a 05 4b 42 2d 30 31 18 fe 26
10 octets, contre 34 en JSON
KB-01 4990 0 <nil>
KB-01 4990 0 <nil>
message coupé : unexpected EOF
```

### Générer le code

```bash
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
protoc --go_out=. --go_opt=module=exemple \
       --go-grpc_out=. --go-grpc_opt=module=exemple \
       proto/inventory/v1/inventory.proto
```

Deux fichiers sont produits : `inventory.pb.go` (les messages, avec leurs accesseurs `GetSku()` qui
tolèrent un pointeur nil) et `inventory_grpc.pb.go` (l'interface serveur à implémenter et le client).
Ils commencent par `// Code generated … DO NOT EDIT.` (N4 L8) et se **commitent**. L'outil `buf`
remplace avantageusement `protoc` dans les projets réels (configuration, *lint* et détection des
changements incompatibles du `.proto`).

Pour essayer sans installer `protoc` : le module gRPC contient un service **déjà généré**, `grpc_health_v1` (le contrôle de santé standard : `Check`, unaire, et `Watch`, un flux). Tous les programmes qui suivent s'en servent ; votre propre code généré s'emploie de la même manière.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require google.golang.org/grpc v1.82.0

require (
	golang.org/x/net v0.53.0 // indirect
	golang.org/x/sys v0.43.0 // indirect
	golang.org/x/text v0.36.0 // indirect
	google.golang.org/genproto/googleapis/rpc v0.0.0-20260414002931-afd174a4e478 // indirect
	google.golang.org/protobuf v1.36.11 // indirect
)
```

```go
// Fichier : main.go
package main

import (
	"fmt"

	healthpb "google.golang.org/grpc/health/grpc_health_v1"
)

// Vérifié à la compilation : mon type remplit-il l'interface générée ?
type myServer struct {
	healthpb.UnimplementedHealthServer
}

var _ healthpb.HealthServer = myServer{}

func main() {
	req := &healthpb.HealthCheckRequest{Service: "stock"} // une struct Go ordinaire, avec des accesseurs
	fmt.Printf("%q\n", req.GetService())

	var none *healthpb.HealthCheckRequest
	fmt.Printf("accesseur sur nil : %q\n", none.GetService()) // none.Service paniquerait

	status := healthpb.HealthCheckResponse_SERVING // un enum : un entier nommé
	fmt.Println(int32(status), status)

	// La description du service, produite elle aussi par le générateur.
	desc := healthpb.Health_ServiceDesc
	fmt.Print(desc.ServiceName, " :")
	for _, m := range desc.Methods {
		fmt.Print(" ", m.MethodName, " (unaire)")
	}
	for _, s := range desc.Streams {
		fmt.Print(" ", s.StreamName, " (flux)")
	}
	fmt.Println()
}
```

Sortie :

```
"stock"
accesseur sur nil : ""
1 SERVING
grpc.health.v1.Health : Check (unaire) List (unaire) Watch (flux)
```

### Le serveur

On implémente l'interface générée en **embarquant** `UnimplementedInventoryServiceServer` : si le
`.proto` gagne une méthode, le serveur compile encore et répond `Unimplemented` pour elle — la
compatibilité ascendante par la composition (N2 L5).

```go
srv := grpc.NewServer(grpc.UnaryInterceptor(logging))
inventoryv1.RegisterInventoryServiceServer(srv, impl)
srv.Serve(lis)                 // lis : un net.Listener (leçon 10)
```

Un vrai port, cette fois, et un arrêt gracieux : `GracefulStop` est le `Shutdown` de gRPC.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require google.golang.org/grpc v1.82.0

require (
	golang.org/x/net v0.53.0 // indirect
	golang.org/x/sys v0.43.0 // indirect
	golang.org/x/text v0.36.0 // indirect
	google.golang.org/genproto/googleapis/rpc v0.0.0-20260414002931-afd174a4e478 // indirect
	google.golang.org/protobuf v1.36.11 // indirect
)
```

```go
// Fichier : main.go
package main

import (
	"context"
	"fmt"
	"net"
	"time"

	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
	healthpb "google.golang.org/grpc/health/grpc_health_v1"
	"google.golang.org/grpc/status"
)

type server struct {
	healthpb.UnimplementedHealthServer // fournit les méthodes que nous n'écrivons pas
}

func (server) Check(_ context.Context, req *healthpb.HealthCheckRequest) (*healthpb.HealthCheckResponse, error) {
	fmt.Println("  serveur : Check", req.GetService())
	return &healthpb.HealthCheckResponse{Status: healthpb.HealthCheckResponse_SERVING}, nil
}

func main() {
	lis, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		panic(err)
	}
	srv := grpc.NewServer()
	healthpb.RegisterHealthServer(srv, server{})
	served := make(chan error)
	go func() { served <- srv.Serve(lis) }()

	// NewClient ne se connecte pas encore : la connexion s'ouvre au premier appel, puis elle est réutilisée.
	conn, err := grpc.NewClient(lis.Addr().String(), grpc.WithTransportCredentials(insecure.NewCredentials()))
	if err != nil {
		panic(err)
	}
	defer conn.Close()
	client := healthpb.NewHealthClient(conn)
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	resp, err := client.Check(ctx, &healthpb.HealthCheckRequest{Service: "stock"})
	fmt.Println(resp.GetStatus(), err)
	_, err = client.List(ctx, &healthpb.HealthListRequest{}) // méthode du contrat, absente de notre type
	fmt.Println("List :", status.Code(err))

	srv.GracefulStop() // attend la fin des appels en cours
	fmt.Println("Serve :", <-served)
}
```

Sortie :

```
  serveur : Check stock
SERVING <nil>
List : Unimplemented
Serve : <nil>
```

### Les erreurs : des codes, pas des statuts HTTP

Une méthode rend une `error` construite avec `status.Error(codes.X, msg)`. Les codes correspondent aux
cas de la leçon 5 : `InvalidArgument` (400/422), `NotFound` (404), `AlreadyExists` / `Aborted` (409),
`PermissionDenied` (403), `Unauthenticated` (401), `ResourceExhausted` (429), `Unavailable` (503,
réessayable), `DeadlineExceeded` (504), `Internal` (500). Côté client : `status.Code(err)`. Même règle
qu'en HTTP : la traduction erreur métier → code se fait **à un seul endroit**, et aucun détail interne ne
sort.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require google.golang.org/grpc v1.82.0

require (
	golang.org/x/net v0.53.0 // indirect
	golang.org/x/sys v0.43.0 // indirect
	golang.org/x/text v0.36.0 // indirect
	google.golang.org/genproto/googleapis/rpc v0.0.0-20260414002931-afd174a4e478 // indirect
	google.golang.org/protobuf v1.36.11 // indirect
)
```

```go
// Fichier : main.go
package main

import (
	"context"
	"errors"
	"fmt"
	"net"

	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/credentials/insecure"
	healthpb "google.golang.org/grpc/health/grpc_health_v1"
	"google.golang.org/grpc/status"
	"google.golang.org/grpc/test/bufconn"
)

var (
	errUnknown = errors.New("service inconnu") // erreurs du domaine
	errBusy    = errors.New("trop de demandes")
)

// toStatus est le seul endroit où une erreur métier devient un code.
func toStatus(err error) error {
	switch {
	case err == nil:
		return nil
	case errors.Is(err, errUnknown):
		return status.Error(codes.NotFound, "service inconnu")
	case errors.Is(err, errBusy):
		return status.Error(codes.ResourceExhausted, "réessayez plus tard")
	default:
		return status.Error(codes.Internal, "erreur interne") // le détail va au journal, pas au client
	}
}

func lookup(name string) error {
	switch name {
	case "stock":
		return nil
	case "charge":
		return fmt.Errorf("file pleine : %w", errBusy)
	case "panne":
		return errors.New("dial tcp 10.0.3.7:5432: connection refused")
	}
	return fmt.Errorf("recherche de %q : %w", name, errUnknown)
}

type server struct {
	healthpb.UnimplementedHealthServer
}

func (server) Check(_ context.Context, req *healthpb.HealthCheckRequest) (*healthpb.HealthCheckResponse, error) {
	if err := lookup(req.GetService()); err != nil {
		return nil, toStatus(err)
	}
	return &healthpb.HealthCheckResponse{Status: healthpb.HealthCheckResponse_SERVING}, nil
}

// start sert s en mémoire et rend un client. (bufconn est expliqué plus bas.)
func start(s healthpb.HealthServer, opts ...grpc.ServerOption) (healthpb.HealthClient, func()) {
	lis := bufconn.Listen(1 << 20)
	srv := grpc.NewServer(opts...)
	healthpb.RegisterHealthServer(srv, s)
	go srv.Serve(lis)
	conn, err := grpc.NewClient("passthrough:///bufnet",
		grpc.WithContextDialer(func(ctx context.Context, _ string) (net.Conn, error) { return lis.DialContext(ctx) }),
		grpc.WithTransportCredentials(insecure.NewCredentials()))
	if err != nil {
		panic(err)
	}
	return healthpb.NewHealthClient(conn), func() { conn.Close(); srv.Stop() }
}

func main() {
	client, stop := start(server{})
	defer stop()
	for _, name := range []string{"stock", "xyz", "charge", "panne"} {
		_, err := client.Check(context.Background(), &healthpb.HealthCheckRequest{Service: name})
		st, _ := status.FromError(err) // code et message ; Code(nil) vaut OK
		fmt.Printf("%-7s %-18v %q\n", name, st.Code(), st.Message())
	}
}
```

Sortie :

```
stock   OK                 ""
xyz     NotFound           "service inconnu"
charge  ResourceExhausted  "réessayez plus tard"
panne   Internal           "erreur interne"
```

### Le contexte traverse gRPC

Le client passe un `context.Context` à chaque appel ; son **échéance** est transmise au serveur dans la
requête, et son annulation interrompt l'appel des deux côtés. Tout ce que la leçon 7 a dit du contexte
de bout en bout s'applique, sans code supplémentaire.

Contrairement à HTTP (leçon 7), l'échéance elle-même est transmise : le serveur sait combien de temps il lui reste. (Le dépassement est l'exercice E3 ; ici, le client **annule**.)

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require google.golang.org/grpc v1.82.0

require (
	golang.org/x/net v0.53.0 // indirect
	golang.org/x/sys v0.43.0 // indirect
	golang.org/x/text v0.36.0 // indirect
	google.golang.org/genproto/googleapis/rpc v0.0.0-20260414002931-afd174a4e478 // indirect
	google.golang.org/protobuf v1.36.11 // indirect
)
```

```go
// Fichier : main.go
package main

import (
	"context"
	"fmt"
	"net"
	"time"

	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/credentials/insecure"
	healthpb "google.golang.org/grpc/health/grpc_health_v1"
	"google.golang.org/grpc/status"
	"google.golang.org/grpc/test/bufconn"
)

type server struct {
	healthpb.UnimplementedHealthServer
	gone chan error
}

func (s server) Check(ctx context.Context, req *healthpb.HealthCheckRequest) (*healthpb.HealthCheckResponse, error) {
	if d, ok := ctx.Deadline(); ok {
		fmt.Println("  serveur : il reste", time.Until(d).Round(time.Second))
	} else {
		fmt.Println("  serveur : aucune échéance")
	}
	if req.GetService() == "lent" {
		<-ctx.Done()
		s.gone <- ctx.Err()
		return nil, status.FromContextError(ctx.Err()).Err()
	}
	return &healthpb.HealthCheckResponse{}, nil
}

// start sert s en mémoire et rend un client. (bufconn est expliqué plus bas.)
func start(s healthpb.HealthServer, opts ...grpc.ServerOption) (healthpb.HealthClient, func()) {
	lis := bufconn.Listen(1 << 20)
	srv := grpc.NewServer(opts...)
	healthpb.RegisterHealthServer(srv, s)
	go srv.Serve(lis)
	conn, err := grpc.NewClient("passthrough:///bufnet",
		grpc.WithContextDialer(func(ctx context.Context, _ string) (net.Conn, error) { return lis.DialContext(ctx) }),
		grpc.WithTransportCredentials(insecure.NewCredentials()))
	if err != nil {
		panic(err)
	}
	return healthpb.NewHealthClient(conn), func() { conn.Close(); srv.Stop() }
}

func main() {
	s := server{gone: make(chan error, 1)}
	client, stop := start(s)
	defer stop()

	client.Check(context.Background(), &healthpb.HealthCheckRequest{})

	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()
	client.Check(ctx, &healthpb.HealthCheckRequest{})

	time.AfterFunc(100*time.Millisecond, cancel)
	_, err := client.Check(ctx, &healthpb.HealthCheckRequest{Service: "lent"})
	fmt.Println("client :", status.Code(err), status.Code(err) == codes.Canceled)
	fmt.Println("serveur prévenu :", <-s.gone)
}
```

Sortie :

```
  serveur : aucune échéance
  serveur : il reste 30s
  serveur : il reste 30s
client : Canceled true
serveur prévenu : context canceled
```

### Le streaming

| Forme | `.proto` | Usage |
|---|---|---|
| unaire | `rpc F(Req) returns (Resp)` | le cas courant |
| flux serveur | `returns (stream Resp)` | abonnement, gros résultats en morceaux |
| flux client | `rpc F(stream Req) returns (Resp)` | envoi par lots, téléversement |
| bidirectionnel | `stream` des deux côtés | conversation, synchronisation |

Côté serveur, `stream.Send` envoie ; côté client, `stream.Recv` reçoit jusqu'à `io.EOF`, la fin normale
du flux.

Un flux serveur sans fin prévue : c'est le client qui décide de s'arrêter, en annulant son contexte. (Les flux bidirectionnels sont le sujet du défi.)

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require google.golang.org/grpc v1.82.0

require (
	golang.org/x/net v0.53.0 // indirect
	golang.org/x/sys v0.43.0 // indirect
	golang.org/x/text v0.36.0 // indirect
	google.golang.org/genproto/googleapis/rpc v0.0.0-20260414002931-afd174a4e478 // indirect
	google.golang.org/protobuf v1.36.11 // indirect
)
```

```go
// Fichier : main.go
package main

import (
	"context"
	"errors"
	"fmt"
	"io"
	"net"

	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/credentials/insecure"
	healthpb "google.golang.org/grpc/health/grpc_health_v1"
	"google.golang.org/grpc/status"
	"google.golang.org/grpc/test/bufconn"
)

type server struct {
	healthpb.UnimplementedHealthServer
	ended chan error
}

func (s server) Watch(req *healthpb.HealthCheckRequest, stream grpc.ServerStreamingServer[healthpb.HealthCheckResponse]) error {
	for i := 0; ; i++ {
		if req.GetService() == "fini" && i == 2 {
			return nil // le client recevra io.EOF
		}
		// Send peut bloquer : si le client ne lit pas, le contrôle de flux freine le serveur.
		if err := stream.Send(&healthpb.HealthCheckResponse{Status: healthpb.HealthCheckResponse_ServingStatus(i % 3)}); err != nil {
			s.ended <- stream.Context().Err()
			return err
		}
	}
}

// start sert s en mémoire et rend un client. (bufconn est expliqué plus bas.)
func start(s healthpb.HealthServer, opts ...grpc.ServerOption) (healthpb.HealthClient, func()) {
	lis := bufconn.Listen(1 << 20)
	srv := grpc.NewServer(opts...)
	healthpb.RegisterHealthServer(srv, s)
	go srv.Serve(lis)
	conn, err := grpc.NewClient("passthrough:///bufnet",
		grpc.WithContextDialer(func(ctx context.Context, _ string) (net.Conn, error) { return lis.DialContext(ctx) }),
		grpc.WithTransportCredentials(insecure.NewCredentials()))
	if err != nil {
		panic(err)
	}
	return healthpb.NewHealthClient(conn), func() { conn.Close(); srv.Stop() }
}

func main() {
	s := server{ended: make(chan error, 1)}
	client, stop := start(s)
	defer stop()

	stream, err := client.Watch(context.Background(), &healthpb.HealthCheckRequest{Service: "fini"})
	if err != nil {
		panic(err)
	}
	for {
		ev, err := stream.Recv()
		if errors.Is(err, io.EOF) {
			fmt.Println("fin normale")
			break
		}
		if err != nil {
			panic(err)
		}
		fmt.Println("reçu", ev.GetStatus())
	}

	ctx, cancel := context.WithCancel(context.Background())
	stream, err = client.Watch(ctx, &healthpb.HealthCheckRequest{Service: "infini"})
	if err != nil {
		panic(err)
	}
	for range 3 {
		if _, err := stream.Recv(); err != nil {
			panic(err)
		}
	}
	cancel() // abandonner un flux sans l'annuler laisserait fuir ses ressources
	fmt.Println("serveur arrêté :", <-s.ended)
	for err == nil { // vider ce qui était déjà arrivé
		_, err = stream.Recv()
	}
	fmt.Println("client :", status.Code(err) == codes.Canceled)
}
```

Sortie :

```
reçu UNKNOWN
reçu SERVING
fin normale
serveur arrêté : context canceled
client : true
```

### Les intercepteurs

L'équivalent des middlewares (leçon 3) : une fonction qui enveloppe chaque appel, pour la
journalisation, l'authentification (lire les métadonnées, l'équivalent des en-têtes), les métriques,
le traçage (niveau 12), la récupération de panique. Unaires et de flux, côté serveur et côté client.

Un intercepteur de chaque côté : le client ajoute une métadonnée (l'équivalent d'un en-tête), le serveur la lit et mesure. L'authentification et la récupération de panique sont l'exercice intermédiaire.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require google.golang.org/grpc v1.82.0

require (
	golang.org/x/net v0.53.0 // indirect
	golang.org/x/sys v0.43.0 // indirect
	golang.org/x/text v0.36.0 // indirect
	google.golang.org/genproto/googleapis/rpc v0.0.0-20260414002931-afd174a4e478 // indirect
	google.golang.org/protobuf v1.36.11 // indirect
)
```

```go
// Fichier : main.go
package main

import (
	"context"
	"fmt"
	"net"

	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
	healthpb "google.golang.org/grpc/health/grpc_health_v1"
	"google.golang.org/grpc/metadata"
	"google.golang.org/grpc/status"
	"google.golang.org/grpc/test/bufconn"
)

type server struct {
	healthpb.UnimplementedHealthServer
}

func (server) Check(context.Context, *healthpb.HealthCheckRequest) (*healthpb.HealthCheckResponse, error) {
	fmt.Println("    méthode")
	return &healthpb.HealthCheckResponse{}, nil
}

// named trace l'ordre, comme les middlewares de la leçon 3.
func named(name string) grpc.UnaryServerInterceptor {
	return func(ctx context.Context, req any, info *grpc.UnaryServerInfo, next grpc.UnaryHandler) (any, error) {
		md, _ := metadata.FromIncomingContext(ctx)
		fmt.Println("  "+name, "avant", info.FullMethod, md.Get("x-langue"))
		resp, err := next(ctx, req)
		fmt.Println("  "+name, "après", status.Code(err))
		return resp, err
	}
}

func withLang(ctx context.Context, method string, req, reply any, cc *grpc.ClientConn, next grpc.UnaryInvoker, opts ...grpc.CallOption) error {
	ctx = metadata.AppendToOutgoingContext(ctx, "x-langue", "fr")
	return next(ctx, method, req, reply, cc, opts...)
}

func main() {
	lis := bufconn.Listen(1 << 20)
	srv := grpc.NewServer(grpc.ChainUnaryInterceptor(named("A"), named("B"))) // le premier est à l'extérieur
	healthpb.RegisterHealthServer(srv, server{})
	go srv.Serve(lis)
	defer srv.Stop()
	conn, err := grpc.NewClient("passthrough:///bufnet",
		grpc.WithContextDialer(func(ctx context.Context, _ string) (net.Conn, error) { return lis.DialContext(ctx) }),
		grpc.WithUnaryInterceptor(withLang),
		grpc.WithTransportCredentials(insecure.NewCredentials()))
	if err != nil {
		panic(err)
	}
	defer conn.Close()
	_, err = healthpb.NewHealthClient(conn).Check(context.Background(), &healthpb.HealthCheckRequest{})
	fmt.Println("client :", err)
}
```

Sortie :

```
  A avant /grpc.health.v1.Health/Check [fr]
  B avant /grpc.health.v1.Health/Check [fr]
    méthode
  B après OK
  A après OK
client : <nil>
```

### Tester sans réseau : `bufconn`

`google.golang.org/grpc/test/bufconn` fournit un `net.Listener` **en mémoire** : le vrai serveur et le
vrai client, sans port ni réseau. C'est l'équivalent gRPC de `httptest`.

Le module fournit aussi une implémentation toute faite du service de santé (`grpc/health`) : on la teste ici comme on testerait la vôtre.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require google.golang.org/grpc v1.82.0

require (
	golang.org/x/net v0.53.0 // indirect
	golang.org/x/sys v0.43.0 // indirect
	golang.org/x/text v0.36.0 // indirect
	google.golang.org/genproto/googleapis/rpc v0.0.0-20260414002931-afd174a4e478 // indirect
	google.golang.org/protobuf v1.36.11 // indirect
)
```

```go
// Fichier : health_test.go
package health_test

import (
	"context"
	"net"
	"testing"

	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/credentials/insecure"
	"google.golang.org/grpc/health"
	healthpb "google.golang.org/grpc/health/grpc_health_v1"
	"google.golang.org/grpc/status"
	"google.golang.org/grpc/test/bufconn"
)

func newClient(t *testing.T, impl healthpb.HealthServer) healthpb.HealthClient {
	t.Helper()
	lis := bufconn.Listen(1 << 20) // un net.Listener en mémoire
	srv := grpc.NewServer()
	healthpb.RegisterHealthServer(srv, impl)
	go srv.Serve(lis)
	t.Cleanup(srv.Stop)
	conn, err := grpc.NewClient("passthrough:///bufnet", // passthrough : pas de résolution DNS
		grpc.WithContextDialer(func(ctx context.Context, _ string) (net.Conn, error) { return lis.DialContext(ctx) }),
		grpc.WithTransportCredentials(insecure.NewCredentials()))
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { conn.Close() })
	return healthpb.NewHealthClient(conn)
}

func TestHealth(t *testing.T) {
	impl := health.NewServer()
	impl.SetServingStatus("stock", healthpb.HealthCheckResponse_NOT_SERVING)
	c := newClient(t, impl)
	for _, tt := range []struct {
		service string
		want    healthpb.HealthCheckResponse_ServingStatus
		code    codes.Code
	}{
		{"", healthpb.HealthCheckResponse_SERVING, codes.OK}, // "" : le serveur dans son ensemble
		{"stock", healthpb.HealthCheckResponse_NOT_SERVING, codes.OK},
		{"inconnu", healthpb.HealthCheckResponse_UNKNOWN, codes.NotFound},
	} {
		resp, err := c.Check(t.Context(), &healthpb.HealthCheckRequest{Service: tt.service})
		if resp.GetStatus() != tt.want || status.Code(err) != tt.code {
			t.Errorf("%q : %v, %v", tt.service, resp.GetStatus(), err)
		}
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestHealth
--- PASS: TestHealth (0.00s)
PASS
ok  	exemple	(cached)
```

### REST ou gRPC ?

| Critère | REST + JSON | gRPC |
|---|---|---|
| clients | navigateurs, tiers, tout langage, `curl` | services internes ; navigateur seulement via un proxy (gRPC-Web) |
| contrat | à documenter (OpenAPI) | **le `.proto`**, vérifié à la compilation |
| performance | texte, plus volumineux | binaire, compact, HTTP/2 |
| streaming | SSE, WebSocket | natif, dans les deux sens |
| débogage | lisible partout | outils dédiés (`grpcurl`) |

Règle raisonnable : **REST pour ce qui est public, gRPC entre services internes** quand le contrat typé
ou le streaming apportent quelque chose. Les deux peuvent coexister (`grpc-gateway` expose un service
gRPC en REST).

Le même résultat, servi des deux manières par la même logique : c'est la façade qui change.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require (
	google.golang.org/grpc v1.82.0
	google.golang.org/protobuf v1.36.11
)

require (
	golang.org/x/net v0.53.0 // indirect
	golang.org/x/sys v0.43.0 // indirect
	golang.org/x/text v0.36.0 // indirect
	google.golang.org/genproto/googleapis/rpc v0.0.0-20260414002931-afd174a4e478 // indirect
)
```

```go
// Fichier : main.go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"net"
	"net/http"
	"net/http/httptest"

	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
	healthpb "google.golang.org/grpc/health/grpc_health_v1"
	"google.golang.org/grpc/test/bufconn"
	"google.golang.org/protobuf/proto"
)

// ready est la logique métier : ni HTTP, ni gRPC.
func ready(service string) bool { return service == "stock" }

func rest(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]bool{"ready": ready(r.PathValue("name"))})
}

type server struct {
	healthpb.UnimplementedHealthServer
}

func (server) Check(_ context.Context, req *healthpb.HealthCheckRequest) (*healthpb.HealthCheckResponse, error) {
	s := healthpb.HealthCheckResponse_NOT_SERVING
	if ready(req.GetService()) {
		s = healthpb.HealthCheckResponse_SERVING
	}
	return &healthpb.HealthCheckResponse{Status: s}, nil
}

// start sert s en mémoire et rend un client. (bufconn est expliqué plus bas.)
func start(s healthpb.HealthServer, opts ...grpc.ServerOption) (healthpb.HealthClient, func()) {
	lis := bufconn.Listen(1 << 20)
	srv := grpc.NewServer(opts...)
	healthpb.RegisterHealthServer(srv, s)
	go srv.Serve(lis)
	conn, err := grpc.NewClient("passthrough:///bufnet",
		grpc.WithContextDialer(func(ctx context.Context, _ string) (net.Conn, error) { return lis.DialContext(ctx) }),
		grpc.WithTransportCredentials(insecure.NewCredentials()))
	if err != nil {
		panic(err)
	}
	return healthpb.NewHealthClient(conn), func() { conn.Close(); srv.Stop() }
}

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /v1/services/{name}/health", rest)
	rec := httptest.NewRecorder()
	mux.ServeHTTP(rec, httptest.NewRequest("GET", "/v1/services/stock/health", nil))
	fmt.Printf("REST : %d octets, lisibles : %s", rec.Body.Len(), rec.Body)

	client, stop := start(server{})
	defer stop()
	resp, err := client.Check(context.Background(), &healthpb.HealthCheckRequest{Service: "stock"})
	if err != nil {
		panic(err)
	}
	b, err := proto.Marshal(resp)
	if err != nil {
		panic(err)
	}
	fmt.Printf("gRPC : %d octets, à décoder : % x → %v\n", len(b), b, resp.GetStatus()) // charge seule, sans l'enveloppe
}
```

Sortie :

```
REST : 15 octets, lisibles : {"ready":true}
gRPC : 2 octets, à décoder : 08 01 → SERVING
```

## Exemple

Le contrat :

```proto
syntax = "proto3";

package inventory.v1;

option go_package = "exemple/gen/inventory/v1;inventoryv1";

// Le contrat : un service, ses méthodes, ses messages.
service InventoryService {
  // Unaire : une requête, une réponse.
  rpc GetItem(GetItemRequest) returns (Item);
  // Flux serveur : une requête, plusieurs réponses.
  rpc WatchStock(WatchStockRequest) returns (stream StockEvent);
}

message GetItemRequest {
  string sku = 1;
}

message Item {
  string sku = 1;
  string name = 2;
  int64 price_cents = 3;
  int32 stock = 4;
}

message WatchStockRequest {
  string sku = 1;
  int32 max_events = 2;
}

message StockEvent {
  string sku = 1;
  int32 stock = 2;
}
```

Après la génération (commande ci-dessus), le serveur :

```go
// inventory/server.go
// Package inventory implémente le service gRPC décrit dans proto/inventory/v1.
package inventory

import (
	"context"
	"fmt"
	"io"
	"time"

	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/status"

	inventoryv1 "exemple/gen/inventory/v1"
)

type Server struct {
	inventoryv1.UnimplementedInventoryServiceServer // compatibilité ascendante : méthodes futures « non implémentées »
	items                                           map[string]*inventoryv1.Item
}

func NewServer() *Server {
	return &Server{items: map[string]*inventoryv1.Item{
		"KB-01": {Sku: "KB-01", Name: "clavier", PriceCents: 4990, Stock: 3},
	}}
}

func (s *Server) GetItem(ctx context.Context, req *inventoryv1.GetItemRequest) (*inventoryv1.Item, error) {
	if req.GetSku() == "" {
		return nil, status.Error(codes.InvalidArgument, "sku requis") // l'équivalent gRPC d'un 400
	}
	it, ok := s.items[req.GetSku()]
	if !ok {
		return nil, status.Errorf(codes.NotFound, "article %q introuvable", req.GetSku())
	}
	return it, nil
}

// WatchStock envoie plusieurs messages sur un même appel, jusqu'à max_events ou l'annulation du client.
func (s *Server) WatchStock(req *inventoryv1.WatchStockRequest, stream grpc.ServerStreamingServer[inventoryv1.StockEvent]) error {
	it, ok := s.items[req.GetSku()]
	if !ok {
		return status.Errorf(codes.NotFound, "article %q introuvable", req.GetSku())
	}
	stock := it.GetStock()
	for i := range req.GetMaxEvents() {
		if err := stream.Send(&inventoryv1.StockEvent{Sku: it.GetSku(), Stock: stock - i}); err != nil {
			return err
		}
		select {
		case <-time.After(10 * time.Millisecond):
		case <-stream.Context().Done(): // le contexte traverse gRPC comme HTTP (leçon 7)
			return stream.Context().Err()
		}
	}
	return nil
}

// Logging est un intercepteur unaire : le middleware de gRPC (leçon 3).
func Logging(out io.Writer) grpc.UnaryServerInterceptor {
	return func(ctx context.Context, req any, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (any, error) {
		resp, err := handler(ctx, req)
		fmt.Fprintf(out, "%s %s\n", info.FullMethod, status.Code(err))
		return resp, err
	}
}
```

Et ses tests, avec `bufconn` :

```go
// inventory/server_test.go
package inventory

import (
	"bytes"
	"context"
	"errors"
	"io"
	"net"
	"testing"

	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/credentials/insecure"
	"google.golang.org/grpc/status"
	"google.golang.org/grpc/test/bufconn"

	inventoryv1 "exemple/gen/inventory/v1"
)

// newClient démarre le serveur sur une connexion EN MÉMOIRE (bufconn) : pas de port, pas de réseau.
func newClient(t *testing.T, log io.Writer) inventoryv1.InventoryServiceClient {
	t.Helper()
	lis := bufconn.Listen(1 << 20)
	srv := grpc.NewServer(grpc.UnaryInterceptor(Logging(log)))
	inventoryv1.RegisterInventoryServiceServer(srv, NewServer())
	go srv.Serve(lis)
	t.Cleanup(srv.Stop)

	conn, err := grpc.NewClient("passthrough:///bufnet",
		grpc.WithContextDialer(func(ctx context.Context, _ string) (net.Conn, error) { return lis.DialContext(ctx) }),
		grpc.WithTransportCredentials(insecure.NewCredentials()), // en test seulement : TLS en production (leçon 11)
	)
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { conn.Close() })
	return inventoryv1.NewInventoryServiceClient(conn)
}

func TestGetItem(t *testing.T) {
	var log bytes.Buffer
	c := newClient(t, &log)
	it, err := c.GetItem(t.Context(), &inventoryv1.GetItemRequest{Sku: "KB-01"})
	if err != nil || it.GetName() != "clavier" || it.GetPriceCents() != 4990 {
		t.Fatalf("GetItem = %v, %v", it, err)
	}
	for _, tc := range []struct {
		sku  string
		want codes.Code
	}{{"", codes.InvalidArgument}, {"XX", codes.NotFound}} {
		_, err := c.GetItem(t.Context(), &inventoryv1.GetItemRequest{Sku: tc.sku})
		if got := status.Code(err); got != tc.want {
			t.Errorf("sku %q : code %v, attendu %v", tc.sku, got, tc.want)
		}
	}
	want := "/inventory.v1.InventoryService/GetItem OK\n" +
		"/inventory.v1.InventoryService/GetItem InvalidArgument\n" +
		"/inventory.v1.InventoryService/GetItem NotFound\n"
	if log.String() != want {
		t.Errorf("journal :\n%s", log.String())
	}
}

func TestWatchStock(t *testing.T) {
	c := newClient(t, io.Discard)
	stream, err := c.WatchStock(t.Context(), &inventoryv1.WatchStockRequest{Sku: "KB-01", MaxEvents: 3})
	if err != nil {
		t.Fatal(err)
	}
	var stocks []int32
	for {
		ev, err := stream.Recv()
		if errors.Is(err, io.EOF) { // fin normale du flux
			break
		}
		if err != nil {
			t.Fatal(err)
		}
		stocks = append(stocks, ev.GetStock())
	}
	if len(stocks) != 3 || stocks[0] != 3 || stocks[2] != 1 {
		t.Errorf("événements = %v", stocks)
	}
}
```

Le `go.mod` du module :

```
module exemple

go 1.27

require (
	google.golang.org/grpc v1.82.0
	google.golang.org/protobuf v1.36.11
)

require (
	golang.org/x/net v0.53.0 // indirect
	golang.org/x/sys v0.43.0 // indirect
	golang.org/x/text v0.36.0 // indirect
	google.golang.org/genproto/googleapis/rpc v0.0.0-20260414002931-afd174a4e478 // indirect
)
```

`go test -race ./...` passe (vérifié avec grpc v1.82.0, protobuf v1.36.11, `protoc` 3.21).

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `package inventory.v1` et le chemin `proto/inventory/v1/` | La version fait partie du nom : `v2` coexistera, comme `/v1/` en REST (leçon 4). |
| `go_package` | Le chemin d'import et le nom du paquet Go générés. |
| `price_cents` en `int64` | L'argent en entiers (N4 L3), même en protobuf. |
| `UnimplementedInventoryServiceServer` embarqué | Le serveur compile encore si le contrat gagne une méthode. |
| `status.Error(codes.NotFound, …)` | Des codes typés ; le client les lit avec `status.Code(err)`. |
| `stream.Send` et `stream.Context()` | Un flux respecte aussi l'annulation du client. |
| `Logging` | Un intercepteur unaire : `info.FullMethod` donne `/paquet.Service/Méthode`. |
| `bufconn` + `passthrough:///bufnet` | Le vrai client parle au vrai serveur, en mémoire. |
| `items` sans verrou | La map et les articles ne sont que **lus** après `NewServer`. Dès qu'une méthode les modifie, il faut un verrou, et rendre une copie de l'article (voir le défi). |
| `insecure.NewCredentials()` | Sans TLS : **seulement** en test. En production, `credentials.NewTLS` avec la configuration de la leçon 11, souvent en mTLS. |
| `stream.Recv` jusqu'à `io.EOF` | La fin normale d'un flux serveur. |

## Erreurs fréquentes

1. **Réutiliser un numéro de champ** ou changer son type : corruption silencieuse des messages.
2. **Ne pas embarquer `Unimplemented…Server`.**
3. **Rendre une `error` ordinaire** : le client reçoit `Unknown`, sans code exploitable.
4. **Envoyer le texte d'erreurs internes** dans le message de statut.
5. **Appels sans échéance** côté client.
6. **gRPC pour une API publique** consommée par des navigateurs et des tiers.
7. **Désactiver TLS en production** (`insecure`).
8. **Ne pas commiter le code généré**, ou le modifier à la main.

Erreur 5 : un serveur injoignable. Sans échéance, avec `WaitForReady`, l'appel n'aurait pas de fin ; avec une échéance, on obtient un code exploitable.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require google.golang.org/grpc v1.82.0

require (
	golang.org/x/net v0.53.0 // indirect
	golang.org/x/sys v0.43.0 // indirect
	golang.org/x/text v0.36.0 // indirect
	google.golang.org/genproto/googleapis/rpc v0.0.0-20260414002931-afd174a4e478 // indirect
	google.golang.org/protobuf v1.36.11 // indirect
)
```

```go
// Fichier : main.go
package main

import (
	"context"
	"fmt"
	"net"
	"time"

	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
	healthpb "google.golang.org/grpc/health/grpc_health_v1"
	"google.golang.org/grpc/status"
)

func main() {
	lis, err := net.Listen("tcp", "127.0.0.1:0")
	if err != nil {
		panic(err)
	}
	addr := lis.Addr().String()
	lis.Close() // plus personne n'écoute à cette adresse

	conn, err := grpc.NewClient(addr, grpc.WithTransportCredentials(insecure.NewCredentials()))
	fmt.Println("NewClient ne vérifie rien :", err)
	defer conn.Close()
	client := healthpb.NewHealthClient(conn)

	_, err = client.Check(context.Background(), &healthpb.HealthCheckRequest{})
	fmt.Println("par défaut      :", status.Code(err)) // échec rapide

	ctx, cancel := context.WithTimeout(context.Background(), 200*time.Millisecond)
	defer cancel()
	_, err = client.Check(ctx, &healthpb.HealthCheckRequest{}, grpc.WaitForReady(true)) // attend que le serveur revienne
	fmt.Println("avec WaitForReady :", status.Code(err))
}
```

Sortie :

```
NewClient ne vérifie rien : <nil>
par défaut      : Unavailable
avec WaitForReady : DeadlineExceeded
```

## Bonnes pratiques Go

- Le `.proto` est le contrat : versionné dans le chemin du paquet, numéros jamais réutilisés (`reserved`).
- Code généré commité ; `buf` pour la génération et la détection des ruptures.
- Erreurs métier traduites en codes gRPC à un seul endroit.
- Contexte avec échéance sur chaque appel ; TLS (mTLS) entre services.
- Intercepteurs pour les préoccupations transverses ; tests avec `bufconn`.

Une échéance par défaut, posée une fois par un intercepteur client : aucun appel ne peut l'oublier.

#### Programme complet

```go.mod
// Fichier : go.mod
module exemple

go 1.27

require google.golang.org/grpc v1.82.0

require (
	golang.org/x/net v0.53.0 // indirect
	golang.org/x/sys v0.43.0 // indirect
	golang.org/x/text v0.36.0 // indirect
	google.golang.org/genproto/googleapis/rpc v0.0.0-20260414002931-afd174a4e478 // indirect
	google.golang.org/protobuf v1.36.11 // indirect
)
```

```go
// Fichier : deadline.go
package deadline

import (
	"context"
	"time"

	"google.golang.org/grpc"
)

// Default borne les appels qui n'ont pas d'échéance ; il respecte celle de l'appelant s'il en a une.
func Default(d time.Duration) grpc.UnaryClientInterceptor {
	return func(ctx context.Context, method string, req, reply any, cc *grpc.ClientConn, next grpc.UnaryInvoker, opts ...grpc.CallOption) error {
		if _, ok := ctx.Deadline(); !ok {
			var cancel context.CancelFunc
			ctx, cancel = context.WithTimeout(ctx, d)
			defer cancel()
		}
		return next(ctx, method, req, reply, cc, opts...)
	}
}
```

```go
// Fichier : deadline_test.go
package deadline

import (
	"context"
	"testing"
	"testing/synctest"
	"time"

	"google.golang.org/grpc"
)

// Un intercepteur est une fonction : on le teste en l'appelant, sans serveur.
func TestDefault(t *testing.T) {
	synctest.Test(t, func(t *testing.T) { // horloge virtuelle : des durées exactes
		var left time.Duration
		next := func(ctx context.Context, _ string, _, _ any, _ *grpc.ClientConn, _ ...grpc.CallOption) error {
			d, ok := ctx.Deadline()
			if !ok {
				t.Error("aucune échéance")
			}
			left = time.Until(d)
			return nil
		}
		mw := Default(5 * time.Second)

		mw(t.Context(), "/svc/M", nil, nil, nil, next)
		if left != 5*time.Second {
			t.Errorf("par défaut : %v", left)
		}
		ctx, cancel := context.WithTimeout(t.Context(), time.Second)
		defer cancel()
		mw(ctx, "/svc/M", nil, nil, nil, next)
		if left != time.Second {
			t.Errorf("celle de l'appelant : %v", left)
		}
	})
}
```

Sortie :

```
$ go test -v .
=== RUN   TestDefault
--- PASS: TestDefault (0.00s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- Contrat en Protocol Buffers ; les **numéros** de champ sont l'identité, jamais réutilisés.
- `protoc` + `protoc-gen-go` + `protoc-gen-go-grpc` génèrent messages, client et interface serveur.
- Erreurs : `status.Error(codes.X, …)`, lues par `status.Code(err)`.
- Le contexte (échéance, annulation) traverse l'appel.
- Unaire, flux serveur, flux client, bidirectionnel ; intercepteurs = middlewares.
- REST pour le public, gRPC entre services internes.

---

➡️ [Exercices](exercices.md)
