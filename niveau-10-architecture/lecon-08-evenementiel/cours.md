# Leçon 8 — Événementiel et messaging

> Quand un adhérent emprunte un livre, trois choses doivent suivre : un courriel de confirmation, la mise à
> jour des statistiques, la levée d'une éventuelle réservation. Les faire dans la requête HTTP, c'est
> ralentir l'emprunt et le faire échouer quand le serveur de courriel est en panne. Les confier à des
> **événements** traités ailleurs, plus tard, découple les parties — à condition de régler les deux
> problèmes qui font échouer la plupart des systèmes événementiels : l'événement **perdu** et l'événement
> traité **deux fois**. Cette leçon les règle avec le patron *outbox* et des consommateurs idempotents,
> contre une vraie base.

## Objectifs

1. Distinguer appel synchrone, file de messages et publication/abonnement.
2. Connaître les garanties de livraison (au plus une fois, au moins une fois) et ce que vaut « exactement
   une fois ».
3. Reconnaître le problème de la **double écriture** et le résoudre par l'*outbox* transactionnelle.
4. Écrire un relais qui publie l'*outbox* en parallèle sans doublon de traitement ni blocage.
5. Écrire un consommateur **idempotent**.
6. Savoir ce que deviennent l'ordre, les messages empoisonnés et les versions d'événements.

## Explication

### Synchrone, file, publication

| Style | Principe | Couplage |
|---|---|---|
| **Appel synchrone** | l'émetteur appelle et attend la réponse | fort : l'émetteur dépend de la disponibilité et de la vitesse du destinataire |
| **File** (*queue*) | un message déposé est traité par **un** consommateur parmi plusieurs | l'émetteur ne connaît pas qui traite ; la file absorbe les pointes (backpressure, N6 L11) |
| **Publication / abonnement** (*pub/sub*) | un événement est reçu par **tous** les abonnés | l'émetteur ne connaît même pas l'existence des abonnés |

Un **événement** dit ce qui s'est passé (« emprunt créé »), au passé ; une **commande** dit ce qu'il faut
faire (« envoie ce courriel »). Les événements de domaine de la leçon 6 sont la matière première.

#### Programme complet

```go
package main

import (
	"fmt"
	"slices"
	"sync"
	"time"
)

type LoanCreated struct{ Member, Book string } // un événement : au passé
type SendMail struct{ To, Text string }        // une commande : à l'impératif

// Queue : chaque message va à UN consommateur parmi plusieurs. Un canal suffit dans un processus.
func queue(msgs []SendMail, workers int) []string {
	ch := make(chan SendMail, 2) // borné : le producteur ralentit quand la file est pleine
	var mu sync.Mutex
	var done []string
	var wg sync.WaitGroup
	for range workers {
		wg.Go(func() {
			for m := range ch {
				mu.Lock()
				done = append(done, m.To)
				mu.Unlock()
			}
		})
	}
	for _, m := range msgs {
		ch <- m
	}
	close(ch)
	wg.Wait()
	slices.Sort(done)
	return done
}

// Topic : chaque événement va à TOUS les abonnés, que l'émetteur ne connaît pas.
type Topic struct{ subs []func(LoanCreated) }

func (t *Topic) Subscribe(f func(LoanCreated)) { t.subs = append(t.subs, f) }
func (t *Topic) Publish(e LoanCreated) {
	for _, f := range t.subs {
		f(e)
	}
}

func main() {
	// Synchrone : l'émetteur attend, et dépend du plus lent.
	mail := func(string) { time.Sleep(20 * time.Millisecond) }
	start := time.Now()
	mail("ada")
	fmt.Println("synchrone : l'emprunt a attendu le courriel :", time.Since(start) >= 20*time.Millisecond)

	fmt.Println("file      :", queue([]SendMail{{"ada", "…"}, {"bob", "…"}, {"zoé", "…"}}, 2), "← chacun une seule fois")

	var t Topic
	t.Subscribe(func(e LoanCreated) { fmt.Println("abonné statistiques :", e.Member) })
	t.Subscribe(func(e LoanCreated) { fmt.Println("abonné réservations :", e.Book) })
	t.Publish(LoanCreated{"ada", "Nana"})
}
```

Sortie :

```
synchrone : l'emprunt a attendu le courriel : true
file      : [ada bob zoé] ← chacun une seule fois
abonné statistiques : ada
abonné réservations : Nana
```

### Les garanties de livraison

Entre un émetteur et un courtier (Kafka, RabbitMQ, NATS…), ou entre le courtier et un consommateur, un
message peut se perdre (panne avant l'envoi) ou être livré deux fois (l'accusé de réception se perd, le
message est renvoyé). On choisit :

- **au plus une fois** : on n'envoie qu'une fois, sans réessai ; les pertes sont possibles ;
- **au moins une fois** : on réessaie jusqu'à confirmation ; les **doublons** sont possibles.

« **Exactement une fois** », au sens de la livraison, n'existe pas à travers un réseau qui peut tomber.
Ce qui existe, c'est un **effet** exactement une fois : livraison au moins une fois **+** consommateur
idempotent, qui reconnaît et ignore les doublons. C'est la combinaison de cette leçon.

Un réseau simulé peut perdre l'**aller** ou le **retour** (l'accusé). L'émetteur voit la même chose dans les deux cas : un silence. C'est pour cela qu'il doit choisir entre perdre et doubler.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
)

var errTimeout = errors.New("pas de réponse")

type network struct {
	fate     []string // sort des envois successifs : "ok", "aller perdu", "retour perdu"
	received []int
}

func (n *network) send(id int) error {
	f := "ok"
	if len(n.fate) > 0 {
		f, n.fate = n.fate[0], n.fate[1:]
	}
	if f == "aller perdu" {
		return errTimeout
	}
	n.received = append(n.received, id)
	if f == "retour perdu" {
		return errTimeout // arrivé, mais l'émetteur n'en sait rien
	}
	return nil
}

func atMostOnce(n *network, ids ...int) {
	for _, id := range ids {
		_ = n.send(id)
	}
}

func atLeastOnce(n *network, ids ...int) {
	for _, id := range ids {
		for n.send(id) != nil { // (à borner et à espacer en vrai : leçon 9)
		}
	}
}

func effect(received []int) (sum int) { // un consommateur idempotent
	seen := map[int]bool{}
	for _, id := range received {
		if !seen[id] {
			seen[id] = true
			sum += id
		}
	}
	return sum
}

func main() {
	fate := func() []string { return []string{"ok", "aller perdu", "retour perdu"} }
	a := &network{fate: fate()}
	atMostOnce(a, 1, 2, 3)
	fmt.Println("au plus une fois  :", a.received, "← 2 est perdu")
	b := &network{fate: fate()}
	atLeastOnce(b, 1, 2, 3)
	fmt.Println("au moins une fois :", b.received, "← 2 est doublé")
	fmt.Println("effet, doublons reconnus :", effect(b.received), "= 1+2+3")
}
```

Sortie :

```
au plus une fois  : [1 3] ← 2 est perdu
au moins une fois : [1 2 2 3] ← 2 est doublé
effet, doublons reconnus : 6 = 1+2+3
```

### La double écriture

Le code naïf :

```go
tx.ExecContext(ctx, `INSERT INTO loans …`)   // 1. la base
tx.Commit()
bus.Publish(ctx, LoanCreated{…})             // 2. le courtier
```

Deux systèmes, deux écritures, aucune transaction commune. Si le programme s'arrête entre 1 et 2 (un
déploiement, une panne, un `SIGKILL`), l'emprunt existe et l'événement n'a jamais été publié : le courriel
ne part pas, les statistiques sont fausses, **pour toujours**. Inverser l'ordre (publier, puis valider) donne
l'inverse : un événement pour un emprunt qui n'existe pas, si la transaction échoue.

Tous les points de panne possibles, énumérés pour les trois écritures. Après la panne, le programme redémarre : seul ce qui est écrit dans la base permet de reprendre. (La mesure contre une vraie base est l'exercice 1.)

#### Programme complet

```go
package main

import "fmt"

type world struct {
	loan, outbox, published bool
}

type step struct {
	name string
	do   func(*world)
}

func verdict(w world) string {
	switch {
	case w.loan && !w.published && w.outbox:
		return "en retard, sera publié au redémarrage"
	case w.loan && !w.published:
		return "PERDU : personne ne saura jamais"
	case !w.loan && w.published:
		return "FANTÔME : événement sans emprunt"
	default:
		return "cohérent"
	}
}

func main() {
	loan := step{"base", func(w *world) { w.loan = true }}
	pub := step{"courtier", func(w *world) { w.published = true }}
	both := step{"base (emprunt + outbox)", func(w *world) { w.loan, w.outbox = true, true }}

	for _, plan := range [][]step{{loan, pub}, {pub, loan}, {both, pub}} {
		fmt.Printf("%s puis %s\n", plan[0].name, plan[1].name)
		for crashAfter := range len(plan) + 1 {
			var w world
			for _, s := range plan[:crashAfter] {
				s.do(&w)
			}
			fmt.Printf("  panne après %d étape(s) : %s\n", crashAfter, verdict(w))
		}
	}
}
```

Sortie :

```
base puis courtier
  panne après 0 étape(s) : cohérent
  panne après 1 étape(s) : PERDU : personne ne saura jamais
  panne après 2 étape(s) : cohérent
courtier puis base
  panne après 0 étape(s) : cohérent
  panne après 1 étape(s) : FANTÔME : événement sans emprunt
  panne après 2 étape(s) : cohérent
base (emprunt + outbox) puis courtier
  panne après 0 étape(s) : cohérent
  panne après 1 étape(s) : en retard, sera publié au redémarrage
  panne après 2 étape(s) : cohérent
```

### L'*outbox* transactionnelle

La solution : n'écrire **que dans la base**. L'événement est inséré dans une table `outbox`, **dans la
même transaction** que l'emprunt. Les deux existent ou aucun (`TestNoEventWithoutLoan`). Un **relais**,
ailleurs, lit l'*outbox*, publie, et marque publié.

```
requête ──► transaction { INSERT loans ; INSERT outbox } ──► COMMIT
                                                    │
relais (boucle) ──► SELECT … FOR UPDATE SKIP LOCKED ┘──► Publish ──► UPDATE published_at ──► COMMIT
```

Si le relais s'arrête après avoir publié et avant de marquer, l'événement sera republié au tour suivant :
c'est la livraison **au moins une fois**, et c'est voulu. Ce qui ne peut plus arriver, c'est la **perte**.

`FOR UPDATE SKIP LOCKED` permet de faire tourner **plusieurs** relais : chacun verrouille un lot de lignes,
et les autres sautent les lignes verrouillées au lieu d'attendre. C'est aussi la base des files de travail
construites sur PostgreSQL (projet 7).

`SKIP LOCKED` à l'œuvre, contre PostgreSQL : deux relais ouverts **en même temps** reçoivent des lignes différentes. Quand le premier abandonne, ses lignes redeviennent disponibles.

#### Programme complet

```go
package main

import (
	"context"
	"database/sql"
	"fmt"
	"log"
	"os"

	_ "github.com/jackc/pgx/v5/stdlib"
)

// take verrouille au plus n événements en attente et rend leurs numéros.
func take(ctx context.Context, tx *sql.Tx, n int) (ids []int64, err error) {
	rows, err := tx.QueryContext(ctx, `
		SELECT id FROM demo_outbox WHERE published_at IS NULL
		ORDER BY id LIMIT $1 FOR UPDATE SKIP LOCKED`, n)
	if err != nil {
		return nil, err
	}
	defer rows.Close()
	for rows.Next() {
		var id int64
		if err := rows.Scan(&id); err != nil {
			return nil, err
		}
		ids = append(ids, id)
	}
	return ids, rows.Err()
}

func run(ctx context.Context, db *sql.DB) error {
	if _, err := db.ExecContext(ctx, `
		DROP TABLE IF EXISTS demo_outbox;
		CREATE TABLE demo_outbox (id int PRIMARY KEY, published_at timestamptz);
		INSERT INTO demo_outbox (id) SELECT generate_series(1, 5)`); err != nil {
		return err
	}
	defer db.ExecContext(context.WithoutCancel(ctx), `DROP TABLE demo_outbox`)

	a, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer a.Rollback()
	b, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer b.Rollback()

	idsA, err := take(ctx, a, 2)
	if err != nil {
		return err
	}
	idsB, err := take(ctx, b, 2) // n'attend pas A
	if err != nil {
		return err
	}
	fmt.Println("relais A :", idsA, "| relais B :", idsB)

	// B publie et valide ; A tombe avant d'avoir marqué quoi que ce soit.
	for _, id := range idsB {
		if _, err := b.ExecContext(ctx, `UPDATE demo_outbox SET published_at = now() WHERE id = $1`, id); err != nil {
			return err
		}
	}
	if err := b.Commit(); err != nil {
		return err
	}
	if err := a.Rollback(); err != nil {
		return err
	}

	c, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer c.Rollback()
	idsC, err := take(ctx, c, 10)
	fmt.Println("relais C :", idsC, "← les lignes de A sont revenues")
	return err
}

func main() {
	db, err := sql.Open("pgx", os.Getenv("DATABASE_URL"))
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()
	if err := run(context.Background(), db); err != nil {
		log.Fatal(err)
	}
}
```

Sortie :

```
relais A : [1 2] | relais B : [3 4]
relais C : [1 2 5] ← les lignes de A sont revenues
```

### Le consommateur idempotent

Le consommateur enregistre, **dans la même transaction que son effet**, qu'il a traité cet événement :

```sql
INSERT INTO processed (consumer, event_id) VALUES ($1, $2) ON CONFLICT DO NOTHING
-- 0 ligne insérée : déjà traité → on s'arrête
-- 1 ligne : on applique l'effet, puis COMMIT des deux ensemble
```

Si la transaction échoue, ni la trace ni l'effet ne sont enregistrés : le message sera retraité. Si elle
réussit, un doublon ultérieur sera reconnu. C'est ce qui transforme « au moins une fois » en « effet
exactement une fois ». Les effets naturellement idempotents (« fixer le statut à rendu ») n'ont pas besoin
de la table ; les effets cumulatifs (« incrémenter un compteur », « envoyer un courriel ») en ont besoin.

Ce qui compte n'est pas d'avoir une table de traces, mais de l'écrire **avec** l'effet. Trois consommateurs, une panne au milieu du traitement, puis une relivraison.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"maps"
)

var errCrash = errors.New("arrêt brutal")

type db struct {
	seen  map[int]bool
	loans int
}

// tx : tout ou rien.
func (d *db) tx(fn func(*db) error) error {
	draft := &db{maps.Clone(d.seen), d.loans}
	if err := fn(draft); err != nil {
		return err
	}
	*d = *draft
	return nil
}

type consumer func(d *db, id int, crash bool) error

// FAUTE 1 : la trace d'abord. La panne laisse une trace sans effet.
func traceFirst(d *db, id int, crash bool) error {
	if d.seen[id] {
		return nil
	}
	d.seen[id] = true
	if crash {
		return errCrash
	}
	d.loans++
	return nil
}

// FAUTE 2 : l'effet d'abord. La panne laisse un effet sans trace.
func effectFirst(d *db, id int, crash bool) error {
	if d.seen[id] {
		return nil
	}
	d.loans++
	if crash {
		return errCrash
	}
	d.seen[id] = true
	return nil
}

// JUSTE : ensemble.
func together(d *db, id int, crash bool) error {
	return d.tx(func(d *db) error { return effectFirst(d, id, crash) })
}

func main() {
	for _, c := range []struct {
		name string
		f    consumer
	}{{"trace puis effet", traceFirst}, {"effet puis trace", effectFirst}, {"une transaction", together}} {
		d := &db{seen: map[int]bool{}}
		err := c.f(d, 1, true) // première livraison : panne au milieu
		c.f(d, 1, false)       // relivraison
		c.f(d, 1, false)       // et un doublon
		fmt.Printf("%-17s (%v) : effet appliqué %d fois\n", c.name, err, d.loans)
	}
}
```

Sortie :

```
trace puis effet  (arrêt brutal) : effet appliqué 0 fois
effet puis trace  (arrêt brutal) : effet appliqué 2 fois
une transaction   (arrêt brutal) : effet appliqué 1 fois
```

### Un piège rencontré en écrivant cette leçon

La première version du relais **annulait tout le lot** dès qu'une publication échouait (« rien n'est
marqué, tout sera republié »). Avec un courtier qui échoue sur un message sur sept et des lots de dix, chaque
lot contenait un échec : le relais republiait les six premiers messages, échouait au septième, annulait…
**indéfiniment**. Mesuré : le test ne se terminait jamais, et chaque tour ajoutait six doublons. C'est un
*livelock* : le système travaille sans progresser. La correction : **valider ce qui a été publié** avant de
rendre l'erreur, pour que chaque tour fasse avancer la file. Règle générale : un traitement par lots qui
réessaie doit conserver sa progression partielle.

Conserver la progression ne suffit pas toujours. Si un message est refusé **à chaque fois** par le courtier (trop gros, par exemple), le relais de l'exemple s'arrête toujours sur lui, et tout ce qui suit attend. Il faut aussi compter les tentatives et mettre ce message de côté.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"strings"
)

type event struct {
	id       int
	body     string
	attempts int
	state    string // "" en attente, "publié", "rebut"
}

var errTooBig = errors.New("message trop gros")

func publish(e *event) error {
	if len(e.body) > 10 {
		return errTooBig
	}
	return nil
}

// round traite la file dans l'ordre ; il s'arrête au premier échec, sauf si maxAttempts est atteint.
func round(outbox []*event, maxAttempts int) {
	for _, e := range outbox {
		if e.state != "" {
			continue
		}
		if err := publish(e); err != nil {
			e.attempts++
			if maxAttempts > 0 && e.attempts >= maxAttempts {
				e.state = "rebut" // gardé, avec sa cause, pour examen humain
				continue
			}
			return // peut-être une panne passagère : on réessaiera au prochain tour
		}
		e.state = "publié"
	}
}

func pending(outbox []*event) (ids []int) {
	for _, e := range outbox {
		if e.state == "" {
			ids = append(ids, e.id)
		}
	}
	return ids
}

func main() {
	for _, max := range []int{0, 3} {
		outbox := []*event{{id: 1, body: "a"}, {id: 2, body: strings.Repeat("x", 99)}, {id: 3, body: "c"}, {id: 4, body: "d"}}
		for range 100 {
			round(outbox, max)
		}
		fmt.Printf("tentatives max=%d : en attente après 100 tours %v, message 2 : %q après %d essais\n",
			max, pending(outbox), outbox[1].state, outbox[1].attempts)
	}
}
```

Sortie :

```
tentatives max=0 : en attente après 100 tours [2 3 4], message 2 : "" après 100 essais
tentatives max=3 : en attente après 100 tours [], message 2 : "rebut" après 3 essais
```

### Ordre, messages empoisonnés, versions

- **L'ordre.** Avec plusieurs relais et `SKIP LOCKED`, deux événements peuvent être publiés dans le
  désordre. Même avec un seul : les numéros de la colonne `id` sont attribués à l'`INSERT`, et la
  transaction qui a le plus petit peut valider la dernière. Quand l'ordre compte **pour une même entité** (les événements d'un même adhérent), on
  partitionne : par clé (un seul relais par partition, ou la clé de partition du courtier), et le
  consommateur rejette ou met de côté un événement plus ancien que ce qu'il a déjà vu (numéro de version
  de l'agrégat, leçon 6). L'ordre **global** est rarement nécessaire, et très coûteux.
- **Les messages empoisonnés.** Un message que le consommateur ne pourra jamais traiter (JSON invalide,
  référence inexistante) ne doit pas bloquer la file : après N échecs, il part dans une file de rebut
  (*dead letter queue*) pour examen humain.
- **Les versions.** Un événement est un **contrat** entre équipes et entre versions du code : on ajoute des
  champs, on n'en supprime ni n'en renomme ; un changement incompatible est un nouveau type d'événement
  (`loan.created.v2`).

Un consommateur qui garde le **dernier état** d'une entité n'a pas besoin de recevoir tout dans l'ordre : il lui suffit d'écarter ce qui est plus ancien que ce qu'il a. Et un format qui n'évolue que par ajouts reste lisible des deux côtés. (La mise en ordre stricte est l'exercice intermédiaire.)

#### Programme complet

```go
package main

import (
	"encoding/json"
	"errors"
	"fmt"
)

type envelope struct {
	Type    string          `json:"type"`
	Version int             `json:"version"` // version de l'AGRÉGAT, croissante
	Data    json.RawMessage `json:"data"`    // lu seulement une fois le type connu
}

type memberChanged struct {
	ID    string `json:"id"`
	Email string `json:"email"`
	Phone string `json:"phone"` // ajouté plus tard : vide dans les anciens messages
}

var (
	errPoison  = errors.New("illisible")
	errUnknown = errors.New("type inconnu")
)

type view struct {
	version int
	memberChanged
}

func apply(views map[string]view, raw string) (string, error) {
	var e envelope
	if err := json.Unmarshal([]byte(raw), &e); err != nil {
		return "", fmt.Errorf("%w : %v", errPoison, err)
	}
	if e.Type != "member.changed" {
		return "", fmt.Errorf("%w : %s", errUnknown, e.Type) // p. ex. un futur member.changed.v2
	}
	var m memberChanged
	if err := json.Unmarshal(e.Data, &m); err != nil {
		return "", fmt.Errorf("%w : %v", errPoison, err)
	}
	if cur, ok := views[m.ID]; ok && e.Version <= cur.version {
		return fmt.Sprintf("version %d écartée (déjà à %d)", e.Version, cur.version), nil
	}
	views[m.ID] = view{e.Version, m}
	return fmt.Sprintf("version %d appliquée", e.Version), nil
}

func main() {
	views := map[string]view{}
	for _, raw := range []string{
		`{"type":"member.changed","version":1,"data":{"id":"ada","email":"a@example.org"}}`,
		`{"type":"member.changed","version":3,"data":{"id":"ada","email":"c@example.org","phone":"01","futur":true}}`,
		`{"type":"member.changed","version":2,"data":{"id":"ada","email":"b@example.org"}}`,
		`{"type":"member.changed","version":`,
		`{"type":"member.changed.v2","version":4,"data":{}}`,
	} {
		msg, err := apply(views, raw)
		if err != nil {
			fmt.Println("mis de côté :", err)
			continue
		}
		fmt.Println(msg)
	}
	fmt.Printf("%+v\n", views["ada"])
}
```

Sortie :

```
version 1 appliquée
version 3 appliquée
version 2 écartée (déjà à 3)
mis de côté : illisible : unexpected end of JSON input
mis de côté : type inconnu : member.changed.v2
{version:3 memberChanged:{ID:ada Email:c@example.org Phone:01}}
```

### Quand ne pas le faire

- **Une seule action, dans le même module, qui doit réussir avec la requête** : un appel de fonction dans
  la transaction suffit. Les événements ajoutent de la cohérence **à terme**, des tables, un relais, de la
  surveillance.
- **Un courtier de messages** pour un système qui tient dans un processus : une table *outbox* et des
  consommateurs dans le même programme suffisent souvent (le relais et le consommateur de l'exemple
  pourraient être une goroutine du service).
- **Des événements partout**, y compris pour des lectures (« demande de titre ») : un appel synchrone est
  plus simple quand on a besoin de la réponse tout de suite.

Le même besoin, « mettre à jour le compteur quand on emprunte », sans événement : les deux données sont dans la même base et doivent changer ensemble. Une transaction, une fonction.

#### Programme complet

```go
package main

import (
	"errors"
	"fmt"
	"sync"
)

type store struct {
	mu    sync.Mutex
	loans []string
	count map[string]int
}

var errLimit = errors.New("3 emprunts au plus")

// borrow : ni outbox, ni relais, ni doublon, ni retard. Et l'appelant sait tout de suite si c'est refusé.
func (s *store) borrow(member, book string) error {
	s.mu.Lock()
	defer s.mu.Unlock()
	if s.count[member] >= 3 { // avec un compteur mis à jour « plus tard », cette règle serait fausse
		return errLimit
	}
	s.loans = append(s.loans, member+":"+book)
	s.count[member]++
	return nil
}

func main() {
	s := &store{count: map[string]int{}}
	for _, b := range []string{"a", "b", "c", "d"} {
		fmt.Println(b, s.borrow("ada", b))
	}
	fmt.Println(s.count["ada"], len(s.loans))
}
```

Sortie :

```
a <nil>
b <nil>
c <nil>
d 3 emprunts au plus
3 3
```

## Exemple

Un emprunt écrit avec son événement ; trois relais concurrents vers un courtier qui **échoue** une fois
sur sept et **duplique** un message sur trois ; un consommateur idempotent. Contre PostgreSQL, un schéma
par test (N8 L7).

```go
// Fichier : outbox/schema.go
package outbox

const Schema = `
	CREATE TABLE loans (
		id     bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
		member text NOT NULL,
		book   text NOT NULL);
	CREATE TABLE outbox (
		id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
		topic        text NOT NULL,
		payload      jsonb NOT NULL,
		published_at timestamptz);
	CREATE INDEX outbox_pending ON outbox (id) WHERE published_at IS NULL;
	-- côté consommateur : les événements déjà traités, et l'effet du traitement
	CREATE TABLE processed (consumer text, event_id bigint, PRIMARY KEY (consumer, event_id));
	CREATE TABLE loan_stats (member text PRIMARY KEY, loans int NOT NULL);`
```

```go
// Fichier : outbox/borrow.go
package outbox

import (
	"context"
	"database/sql"
	"encoding/json"
)

type LoanCreated struct {
	Member string `json:"member"`
	Book   string `json:"book"`
}

// Borrow écrit l'emprunt ET son événement dans la MÊME transaction :
// les deux existent, ou aucun. Aucun appel réseau ici.
func Borrow(ctx context.Context, db *sql.DB, member, book string) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()
	if _, err := tx.ExecContext(ctx, `INSERT INTO loans (member, book) VALUES ($1, $2)`, member, book); err != nil {
		return err
	}
	payload, _ := json.Marshal(LoanCreated{member, book})
	if _, err := tx.ExecContext(ctx,
		`INSERT INTO outbox (topic, payload) VALUES ('loan.created', $1)`, payload); err != nil {
		return err
	}
	return tx.Commit()
}
```

```go
// Fichier : outbox/relay.go
package outbox

import (
	"context"
	"database/sql"
)

type Message struct {
	ID      int64
	Topic   string
	Payload []byte
}

// Publisher : le courtier de messages (Kafka, RabbitMQ, NATS…), vu par le relais.
type Publisher interface {
	Publish(ctx context.Context, m Message) error
}

// RelayOnce publie au plus batch événements en attente, et marque publiés ceux qui l'ont été.
// FOR UPDATE SKIP LOCKED : plusieurs relais en parallèle se partagent les lignes sans
// s'attendre. Si le relais s'arrête APRÈS Publish et AVANT le Commit, l'événement sera
// republié : livraison AU MOINS UNE FOIS.
func RelayOnce(ctx context.Context, db *sql.DB, pub Publisher, batch int) (int, error) {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return 0, err
	}
	defer tx.Rollback()
	rows, err := tx.QueryContext(ctx, `
		SELECT id, topic, payload FROM outbox
		WHERE published_at IS NULL ORDER BY id LIMIT $1
		FOR UPDATE SKIP LOCKED`, batch)
	if err != nil {
		return 0, err
	}
	var msgs []Message
	for rows.Next() {
		var m Message
		if err := rows.Scan(&m.ID, &m.Topic, &m.Payload); err != nil {
			rows.Close()
			return 0, err
		}
		msgs = append(msgs, m)
	}
	rows.Close()
	if err := rows.Err(); err != nil {
		return 0, err
	}
	done := 0
	var pubErr error
	for _, m := range msgs {
		if pubErr = pub.Publish(ctx, m); pubErr != nil {
			break // on s'arrête, mais on GARDE ce qui a été publié (voir ci-dessous)
		}
		if _, err := tx.ExecContext(ctx, `UPDATE outbox SET published_at = now() WHERE id = $1`, m.ID); err != nil {
			return 0, err
		}
		done++
	}
	// Valider même en cas d'échec de publication : sinon un lot qui contient toujours un
	// message en échec serait republié à l'infini, sans jamais progresser.
	if err := tx.Commit(); err != nil {
		return 0, err
	}
	return done, pubErr
}
```

```go
// Fichier : outbox/consumer.go
package outbox

import (
	"context"
	"database/sql"
	"encoding/json"
)

// Handle traite un message de façon IDEMPOTENTE : la trace « déjà traité » et l'effet
// sont écrits dans la même transaction. Un doublon est reconnu et ignoré.
func Handle(ctx context.Context, db *sql.DB, consumer string, m Message) (bool, error) {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return false, err
	}
	defer tx.Rollback()
	res, err := tx.ExecContext(ctx,
		`INSERT INTO processed (consumer, event_id) VALUES ($1, $2) ON CONFLICT DO NOTHING`, consumer, m.ID)
	if err != nil {
		return false, err
	}
	if n, _ := res.RowsAffected(); n == 0 {
		return false, nil // doublon : déjà traité
	}
	var e LoanCreated
	if err := json.Unmarshal(m.Payload, &e); err != nil {
		return false, err
	}
	if _, err := tx.ExecContext(ctx, `
		INSERT INTO loan_stats (member, loans) VALUES ($1, 1)
		ON CONFLICT (member) DO UPDATE SET loans = loan_stats.loans + 1`, e.Member); err != nil {
		return false, err
	}
	return true, tx.Commit()
}
```

```go
// Fichier : outbox/outbox_test.go
package outbox

import (
	"context"
	"crypto/rand"
	"database/sql"
	"errors"
	"fmt"
	"os"
	"strings"
	"sync"
	"sync/atomic"
	"testing"

	_ "github.com/jackc/pgx/v5/stdlib"
)

func newDB(t *testing.T) *sql.DB {
	t.Helper()
	dsn := os.Getenv("DATABASE_URL")
	if dsn == "" {
		t.Skip("DATABASE_URL non définie")
	}
	admin, err := sql.Open("pgx", dsn)
	if err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { admin.Close() })
	schema := "test_" + strings.ToLower(rand.Text()[:12])
	if _, err := admin.ExecContext(t.Context(), "CREATE SCHEMA "+schema); err != nil {
		t.Fatal(err)
	}
	t.Cleanup(func() { admin.ExecContext(context.Background(), "DROP SCHEMA "+schema+" CASCADE") })
	db, err := sql.Open("pgx", dsn+"&search_path="+schema)
	if err != nil {
		t.Fatal(err)
	}
	db.SetMaxOpenConns(20)
	t.Cleanup(func() { db.Close() })
	if _, err := db.ExecContext(t.Context(), Schema); err != nil {
		t.Fatal(err)
	}
	return db
}

// flakyBus : un courtier en mémoire qui DUPLIQUE un message sur trois (cas réel :
// accusé de réception perdu, réémission) et fait échouer certaines publications.
type flakyBus struct {
	mu        sync.Mutex
	delivered []Message
	n         int
	failEvery int
}

var errBroker = errors.New("courtier indisponible")

func (b *flakyBus) Publish(_ context.Context, m Message) error {
	b.mu.Lock()
	defer b.mu.Unlock()
	b.n++
	if b.failEvery > 0 && b.n%b.failEvery == 0 {
		return errBroker
	}
	b.delivered = append(b.delivered, m)
	if b.n%3 == 0 {
		b.delivered = append(b.delivered, m) // doublon
	}
	return nil
}

func TestOutboxEndToEnd(t *testing.T) {
	db := newDB(t)
	ctx := t.Context()

	// 1. 200 emprunts, répartis entre 4 adhérents, écrits en parallèle.
	var wg sync.WaitGroup
	for i := range 200 {
		wg.Go(func() {
			if err := Borrow(ctx, db, fmt.Sprintf("m%d", i%4), fmt.Sprintf("b%d", i)); err != nil {
				t.Error(err)
			}
		})
	}
	wg.Wait()

	// 2. Trois relais concurrents, avec un courtier qui échoue une fois sur 7.
	bus := &flakyBus{failEvery: 7}
	var failures atomic.Int64
	for range 3 {
		wg.Go(func() {
			for {
				n, err := RelayOnce(ctx, db, bus, 10)
				if errors.Is(err, errBroker) {
					failures.Add(1)
					continue // la progression est conservée ; en vrai : attendre un peu (leçon 9)
				}
				if err != nil {
					t.Error(err)
					return
				}
				if n == 0 {
					return
				}
			}
		})
	}
	wg.Wait()
	var pending int
	db.QueryRowContext(ctx, `SELECT count(*) FROM outbox WHERE published_at IS NULL`).Scan(&pending)

	// 3. Le consommateur reçoit tout, doublons compris.
	applied, dups := 0, 0
	for _, m := range bus.delivered {
		ok, err := Handle(ctx, db, "stats", m)
		if err != nil {
			t.Fatal(err)
		}
		if ok {
			applied++
		} else {
			dups++
		}
	}
	var total int
	db.QueryRowContext(ctx, `SELECT coalesce(sum(loans), 0) FROM loan_stats`).Scan(&total)
	t.Logf("livrés=%d (dont doublons ignorés=%d), appliqués=%d, échecs de publication=%d, en attente=%d, total des stats=%d",
		len(bus.delivered), dups, applied, failures.Load(), pending, total)
	if pending != 0 || applied != 200 || total != 200 {
		t.Fatalf("chaque événement doit être appliqué exactement une fois")
	}
}

func TestNoEventWithoutLoan(t *testing.T) {
	db := newDB(t)
	ctx, cancel := context.WithCancel(t.Context())
	cancel() // la transaction ne peut pas aboutir
	_ = Borrow(ctx, db, "ada", "x")
	var loans, events int
	db.QueryRowContext(t.Context(), `SELECT (SELECT count(*) FROM loans), (SELECT count(*) FROM outbox)`).Scan(&loans, &events)
	if loans != 0 || events != 0 {
		t.Fatalf("emprunt=%d événements=%d : jamais l'un sans l'autre", loans, events)
	}
}
```
`go test -race ./...` (avec `DATABASE_URL`) :

```
livrés=266 (dont doublons ignorés=66), appliqués=200, échecs de publication=33, en attente=0, total des stats=200
--- PASS: TestOutboxEndToEnd
--- PASS: TestNoEventWithoutLoan
```

(Les nombres de doublons et d'échecs varient d'une exécution à l'autre ; « appliqués=200 » et « en
attente=0 » ne varient jamais.)

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `Borrow` : deux `INSERT`, une transaction | Pas de double écriture : l'événement n'existe que si l'emprunt existe. |
| Aucun appel au courtier dans `Borrow` | L'emprunt ne dépend plus de la disponibilité du courtier. |
| Index partiel `WHERE published_at IS NULL` | Le relais ne lit que les événements en attente, même avec des millions d'événements publiés. |
| `FOR UPDATE SKIP LOCKED` | Plusieurs relais sans attente ni double publication **simultanée**. |
| Commit malgré l'échec de publication | La progression partielle est conservée : pas de *livelock*. |
| `Publish` puis `UPDATE` | Une panne entre les deux produit un doublon, jamais une perte. |
| `processed` + `ON CONFLICT DO NOTHING` | Le doublon est reconnu dans la même transaction que l'effet. |
| `flakyBus` | Échecs et doublons injectés : le test vérifie ce qui doit **toujours** tenir. |
| `appliqués=200`, `total=200` | Au moins une fois + idempotence = effet exactement une fois. |

## Erreurs fréquentes

1. **La double écriture** : écrire en base puis publier (ou l'inverse) sans *outbox*.
2. **Publier depuis la transaction de la requête** (appel réseau dans une transaction, N8 L4). Le relais
   publie, lui, pendant **sa** transaction : c'est ce qui garde les lignes verrouillées. D'où des lots
   courts, et un délai sur `Publish` (leçon 9).
3. **Croire à la livraison « exactement une fois »** et écrire un consommateur non idempotent.
4. **Une trace « déjà traité » écrite hors de la transaction de l'effet.**
5. **Un relais qui annule tout le lot** à chaque échec : *livelock*.
6. **Compter sur l'ordre global** des événements.
7. **Un message empoisonné qui bloque la file.**
8. **Modifier le format d'un événement** de façon incompatible.
9. **Une *outbox* qui grossit sans fin** : purger les événements publiés anciens.

L'erreur 6 : compter sur l'ordre. Un seul consommateur lit dans l'ordre ; dès qu'il y en a plusieurs, seul un partage **par clé** préserve l'ordre de chaque adhérent.

#### Programme complet

```go
package main

import (
	"fmt"
	"hash/fnv"
	"slices"
	"sync"
)

type event struct {
	member string
	seq    int
}

// partition : une même clé va toujours au même travailleur.
func partition(key string, n int) int {
	h := fnv.New32a()
	h.Write([]byte(key))
	return int(h.Sum32() % uint32(n))
}

// consume distribue les événements à n travailleurs et rend l'ordre d'application, par adhérent.
func consume(events []event, n int, route func(i int, e event) int) map[string][]int {
	queues := make([]chan event, n)
	var mu sync.Mutex
	var wg sync.WaitGroup
	got := map[string][]int{}
	for i := range queues {
		queues[i] = make(chan event, 16)
		wg.Go(func() {
			for e := range queues[i] {
				mu.Lock()
				got[e.member] = append(got[e.member], e.seq)
				mu.Unlock()
			}
		})
	}
	for i, e := range events {
		queues[route(i, e)] <- e
	}
	for _, q := range queues {
		close(q)
	}
	wg.Wait()
	return got
}

func disordered(rounds int, events []event, route func(int, event) int) (n int) {
	for range rounds {
		for _, seqs := range consume(events, 4, route) {
			if !slices.IsSorted(seqs) {
				n++
			}
		}
	}
	return n
}

func main() {
	var events []event
	for seq := range 200 {
		for _, m := range []string{"ada", "bob", "zoé"} {
			events = append(events, event{m, seq})
		}
	}
	roundRobin := func(i int, _ event) int { return i % 4 }
	byMember := func(_ int, e event) int { return partition(e.member, 4) }
	fmt.Println("à tour de rôle, désordre observé :", disordered(50, events, roundRobin) > 0)
	fmt.Println("par adhérent, suites en désordre :", disordered(50, events, byMember))
}
```

Sortie :

```
à tour de rôle, désordre observé : true
par adhérent, suites en désordre : 0
```

## Bonnes pratiques Go

- Événement écrit dans l'*outbox*, dans la transaction de l'agrégat.
- Relais : lots bornés, `FOR UPDATE SKIP LOCKED`, progression partielle conservée, attente en cas d'erreur.
- Consommateurs idempotents : table de traces dans la transaction de l'effet, ou effet naturellement
  idempotent.
- Partitionner par clé quand l'ordre compte pour une entité ; versionner les événements.
- File de rebut pour les messages empoisonnés ; métriques sur l'âge du plus vieil événement en attente
  (leçon 10).
- Tester avec un courtier qui échoue et duplique.

Une boucle de relais testée **sans attendre** : `testing/synctest` (N6 L4) simule l'horloge. On vérifie qu'elle traite tout, qu'elle ralentit quand le courtier est en panne, et qu'elle s'arrête quand on le lui demande.

#### Programme complet

```go
// Fichier : relay.go
package relay

import (
	"context"
	"time"
)

// Loop appelle once tant que ctx vit. once rend le nombre d'événements traités.
func Loop(ctx context.Context, idle, maxWait time.Duration, once func(context.Context) (int, error)) {
	wait := idle
	for {
		n, err := once(ctx)
		switch {
		case err != nil:
			wait = min(wait*2, maxWait) // de plus en plus patient
		case n > 0:
			wait = 0 // il en reste peut-être
		default:
			wait = idle
		}
		select {
		case <-ctx.Done():
			return
		case <-time.After(wait):
		}
		wait = max(wait, idle)
	}
}
```

```go
// Fichier : relay_test.go
package relay

import (
	"context"
	"errors"
	"testing"
	"testing/synctest"
	"time"
)

func TestLoop(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		start := time.Now()
		ctx, cancel := context.WithTimeout(t.Context(), time.Minute)
		defer cancel()
		pending, failures := 3, 4
		var last time.Duration
		calls := 0
		Loop(ctx, time.Second, 10*time.Second, func(context.Context) (int, error) {
			calls++
			if failures > 0 {
				failures--
				return 0, errors.New("courtier en panne")
			}
			if pending == 0 {
				return 0, nil
			}
			pending--
			last = time.Since(start)
			return 1, nil
		})
		t.Logf("tout publié à %v ; %d appels en %v simulées", last, calls, time.Since(start))
		if pending != 0 || last != 24*time.Second { // 2 + 4 + 8 + 10 s d'attente
			t.Fatalf("reste %d, dernier à %v", pending, last)
		}
	})
}
```

Sortie :

```
$ go test -v .
=== RUN   TestLoop
    relay_test.go:32: tout publié à 24s ; 44 appels en 1m0s simulées
--- PASS: TestLoop (0.00s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- Événement = ce qui s'est passé ; file = un consommateur ; pub/sub = tous les abonnés.
- Au moins une fois + idempotence = effet exactement une fois ; la livraison exactement une fois n'existe
  pas.
- La double écriture perd des événements ; l'*outbox* transactionnelle l'empêche.
- `SKIP LOCKED` pour paralléliser un relais ; conserver la progression partielle.
- Ordre par entité seulement, messages empoisonnés mis de côté, événements versionnés.

---

➡️ [Exercices](exercices.md)
