# Leçon 3 — Tester les dépendances

> Une fonction qui calcule est facile à tester. Une fonction qui lit l'heure, écrit sur le
> disque, envoie un courriel ou appelle une API l'est beaucoup moins : le résultat change
> d'une exécution à l'autre, le test est lent, ou il a des effets réels. Cette leçon montre
> comment **isoler** ces dépendances — et pourquoi la communauté Go préfère les **fakes**
> écrits à la main aux frameworks de mocks.

## Objectifs

1. Reconnaître une dépendance cachée qui rend un code intestable.
2. L'injecter : paramètre, champ, interface côté consommateur, fonction.
3. Écrire des **fakes** et savoir ce qui les distingue des **stubs** et des **mocks**.
4. Choisir ce qui mérite un double de test, et ce qui doit rester réel.

## Explication

### Les dépendances cachées

```go
func IsOverdue(t Task) bool {
	return time.Now().After(t.Due)          // ← dépend de l'instant où le test tourne
}

func SendReminders(tasks []Task) error {
	for _, t := range tasks {
		if IsOverdue(t) {
			smtp.SendMail("smtp.example.com:25", …)   // ← envoie un VRAI courriel
		}
	}
	return nil
}
```

Pour tester `IsOverdue`, il faudrait une échéance relative à « maintenant »… qui change entre la
construction du cas et la vérification. Pour tester `SendReminders`, il faudrait un serveur de
courriel. Les deux fonctions **cachent** leurs dépendances.

La règle de fond : **une fonction devrait recevoir tout ce dont elle a besoin**. Ce qu'elle va
chercher elle-même (`time.Now`, `os.Getenv`, une variable globale, `http.DefaultClient`) est
une dépendance cachée.

La première fonction va chercher elle-même l'heure et une variable d'environnement : son test dépend de
l'instant et de la machine. La seconde reçoit tout.

#### Programme complet

```go
// Fichier : greet.go
package greet

import (
	"os"
	"time"
)

// hidden : deux dépendances invisibles dans la signature.
func hidden() string {
	if time.Now().Hour() < 18 {
		return "Bonjour " + os.Getenv("APP_USER")
	}
	return "Bonsoir " + os.Getenv("APP_USER")
}

// Greeting reçoit tout ce dont elle a besoin.
func Greeting(user string, now time.Time) string {
	if now.Hour() < 18 {
		return "Bonjour " + user
	}
	return "Bonsoir " + user
}
```

```go
// Fichier : greet_test.go
package greet

import (
	"strings"
	"testing"
	"time"
)

func TestHidden(t *testing.T) {
	t.Setenv("APP_USER", "Ada") // possible, mais le lien avec hidden ne se voit nulle part
	got := hidden()
	// Impossible d'exiger « Bonjour » : le résultat change à 18 h.
	if !strings.HasSuffix(got, " Ada") {
		t.Errorf("hidden() = %q", got)
	}
}

func TestGreeting(t *testing.T) {
	at := func(h, m int) time.Time { return time.Date(2026, 11, 2, h, m, 0, 0, time.UTC) }
	for _, tt := range []struct {
		name string
		now  time.Time
		want string
	}{
		{"matin", at(8, 0), "Bonjour Ada"},
		{"juste avant 18 h", at(17, 59), "Bonjour Ada"},
		{"18 h pile", at(18, 0), "Bonsoir Ada"},
	} {
		t.Run(tt.name, func(t *testing.T) {
			if got := Greeting("Ada", tt.now); got != tt.want {
				t.Errorf("Greeting(Ada, %s) = %q, attendu %q", tt.now.Format("15:04"), got, tt.want)
			}
		})
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestHidden
--- PASS: TestHidden (0.00s)
=== RUN   TestGreeting
=== RUN   TestGreeting/matin
=== RUN   TestGreeting/juste_avant_18_h
=== RUN   TestGreeting/18_h_pile
--- PASS: TestGreeting (0.00s)
    --- PASS: TestGreeting/matin (0.00s)
    --- PASS: TestGreeting/juste_avant_18_h (0.00s)
    --- PASS: TestGreeting/18_h_pile (0.00s)
PASS
ok  	exemple	(cached)
```

### Quatre façons d'injecter

| Technique | Exemple | Quand |
|---|---|---|
| **Paramètre** | `IsOverdue(t Task, now time.Time) bool` | la plus simple ; toujours la première à envisager |
| **Champ de struct** | `type Service struct { now func() time.Time }` | la dépendance sert dans plusieurs méthodes |
| **Interface côté consommateur** | `type mailer interface { Send(to, body string) error }` | un comportement avec plusieurs opérations, ou un état |
| **Valeur de fonction** | `type sendFunc func(to, body string) error` | une seule opération : plus léger qu'une interface |

`IsOverdue(t, now)` est l'exemple parfait : la fonction devient **pure** — mêmes entrées,
même résultat — et son test tient en une ligne de table. C'est la contrainte 4 du projet 2.

L'interface **côté consommateur** (N2 L4) prend ici tout son sens : le paquet qui envoie les
rappels déclare une interface `mailer` d'**une** méthode, exactement ce dont il a besoin ; le
vrai client SMTP la satisfait sans le savoir, et le test fournit un faux de trois lignes.

#### Programme complet

```go
// Fichier : billing.go
// Package billing relance les factures impayées.
package billing

import (
	"fmt"
	"time"
)

type Invoice struct {
	ID  string
	Due time.Time
}

// 1. Paramètre : la fonction est pure.
func IsLate(inv Invoice, now time.Time) bool { return now.After(inv.Due) }

// 2. Interface côté consommateur : ce que Reminder utilise, rien de plus.
type mailer interface {
	Send(to, body string) error
}

type Reminder struct {
	now  func() time.Time // 3. champ
	mail mailer
}

func NewReminder(m mailer, now func() time.Time) *Reminder { return &Reminder{now: now, mail: m} }

func (r *Reminder) Remind(inv Invoice, to string) error {
	if !IsLate(inv, r.now()) {
		return nil
	}
	return r.mail.Send(to, "Facture "+inv.ID+" impayée")
}

// 4. Valeur de fonction : une seule opération.
func NotifyAll(ids []string, send func(id string) error) (failed int) {
	for _, id := range ids {
		if err := send(id); err != nil {
			failed++
		}
	}
	return failed
}

// SMTP est le vrai client ; il ne connaît pas l'interface mailer.
type SMTP struct{ Addr string }

func (s SMTP) Send(to, body string) error {
	return fmt.Errorf("%s : pas de réseau dans cet exemple", s.Addr)
}

var _ = NewReminder(SMTP{"smtp.exemple.com:25"}, time.Now) // l'assemblage de production
```

```go
// Fichier : billing_test.go
package billing

import (
	"errors"
	"slices"
	"testing"
	"time"
)

type fakeMailer struct{ sent []string }

func (f *fakeMailer) Send(to, body string) error {
	f.sent = append(f.sent, to+" : "+body)
	return nil
}

var noon = time.Date(2026, 11, 2, 12, 0, 0, 0, time.UTC)

func TestIsLate(t *testing.T) {
	if !IsLate(Invoice{Due: noon.Add(-time.Hour)}, noon) {
		t.Error("IsLate(échue il y a 1 h) = false, attendu true")
	}
}

func TestRemind(t *testing.T) {
	m := &fakeMailer{}
	r := NewReminder(m, func() time.Time { return noon })
	for _, inv := range []Invoice{{"F1", noon.Add(-time.Hour)}, {"F2", noon.Add(time.Hour)}} {
		if err := r.Remind(inv, "awa@x.fr"); err != nil {
			t.Fatal(err)
		}
	}
	if want := []string{"awa@x.fr : Facture F1 impayée"}; !slices.Equal(m.sent, want) {
		t.Errorf("envois = %q, attendu %q", m.sent, want)
	}
}

func TestNotifyAll(t *testing.T) {
	failed := NotifyAll([]string{"a", "b", "c"}, func(id string) error {
		if id == "b" {
			return errors.New("refusé")
		}
		return nil
	})
	if failed != 1 {
		t.Errorf("NotifyAll : %d échecs, attendu 1", failed)
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestIsLate
--- PASS: TestIsLate (0.00s)
=== RUN   TestRemind
--- PASS: TestRemind (0.00s)
=== RUN   TestNotifyAll
--- PASS: TestNotifyAll (0.00s)
PASS
ok  	exemple	(cached)
```

### Le vocabulaire des doubles de test

| Double | Ce qu'il fait | Exemple |
|---|---|---|
| **Stub** | rend des réponses préprogrammées | une horloge qui rend toujours 10 h |
| **Fake** | une **vraie implémentation simplifiée** | un stockage en `map` à la place de PostgreSQL ; un `fstest.MapFS` |
| **Spy** | un stub qui **enregistre** les appels pour vérification | un `mailer` qui garde la liste des messages « envoyés » |
| **Mock** | un objet qui **vérifie lui-même** qu'il a été appelé comme prévu | généré par un outil, avec des attentes du type « Send doit être appelé une fois avec ces arguments » |

#### Programme complet

```go
package doubles

import (
	"errors"
	"testing"
)

type rater interface {
	Rate(currency string) (float64, error)
}

type store interface {
	Get(id string) (string, error)
	Put(id, value string)
}

type sender interface{ Send(to string) }

// Stub : une réponse préprogrammée, quelle que soit la question.
type stubRater float64

func (s stubRater) Rate(string) (float64, error) { return float64(s), nil }

// Fake : une vraie implémentation, simplifiée.
var errNotFound = errors.New("introuvable")

type fakeStore map[string]string

func (f fakeStore) Put(id, v string) { f[id] = v }
func (f fakeStore) Get(id string) (string, error) {
	v, ok := f[id]
	if !ok {
		return "", errNotFound
	}
	return v, nil
}

// Spy : il enregistre ; le test regarde après coup.
type spySender struct{ to []string }

func (s *spySender) Send(to string) { s.to = append(s.to, to) }

// Mock : il connaît les appels attendus et fait lui-même échouer le test.
type mockSender struct {
	t    *testing.T
	want []string
}

func (m *mockSender) Send(to string) {
	m.t.Helper()
	if len(m.want) == 0 || m.want[0] != to {
		m.t.Errorf("appel inattendu : Send(%q)", to)
		return
	}
	m.want = m.want[1:]
}

func (m *mockSender) verify() {
	m.t.Helper()
	if len(m.want) > 0 {
		m.t.Errorf("appels manquants : %q", m.want)
	}
}

func convert(r rater, amount float64) float64 { x, _ := r.Rate("USD"); return amount * x }

func welcome(s store, out sender, id string) error {
	email, err := s.Get(id)
	if err != nil {
		return err
	}
	out.Send(email)
	return nil
}

func TestDoubles(t *testing.T) {
	if got := convert(stubRater(1.5), 10); got != 15 {
		t.Errorf("convert = %v, attendu 15", got)
	}

	st := fakeStore{}
	st.Put("u1", "ada@x.fr")
	spy := &spySender{}
	if err := welcome(st, spy, "u1"); err != nil || len(spy.to) != 1 {
		t.Errorf("welcome(u1) : err = %v, envois = %q", err, spy.to)
	}
	if err := welcome(st, spy, "absent"); !errors.Is(err, errNotFound) {
		t.Errorf("welcome(absent) : err = %v, attendu %v", err, errNotFound)
	}

	mock := &mockSender{t: t, want: []string{"ada@x.fr"}}
	welcome(st, mock, "u1")
	mock.verify()
}
```

Sortie :

```
$ go test -v .
=== RUN   TestDoubles
--- PASS: TestDoubles (0.00s)
PASS
ok  	exemple	(cached)
```

### Pourquoi Go préfère les fakes

Dans beaucoup d'écosystèmes, le réflexe est un framework de mocks. En Go, ils existent
(`go.uber.org/mock`, `testify/mock`), mais la culture dominante les évite, pour trois raisons :

1. **Les interfaces sont petites** : un fake d'une interface d'une ou deux méthodes s'écrit en
   cinq lignes. Le framework coûte plus qu'il ne rapporte.
2. **Un mock teste l'implémentation** : « `Send` a été appelé exactement une fois, avec ces
   arguments, avant `Close` ». Refactoriser sans changer le comportement (grouper deux envois)
   casse le test. Un fake teste le **résultat** : « après l'appel, la boîte contient un message
   pour Awa ».
3. **Un fake est réutilisable** dans tous les tests, et peut même servir en développement local
   (un stockage en mémoire pour lancer le service sans base de données).

Un bon fake est **correct** pour ce qu'il simule : un fake de stockage qui ne renvoie jamais
`ErrNotFound` cache les bugs de gestion d'erreur. Si le fake devient compliqué, c'est souvent
que l'interface est trop grosse.

Deux implémentations rendent le même service : l'une écrit ligne par ligne, l'autre regroupe tout en un seul
`Write`. Le test par comptage d'appels refuse la seconde ; le test du résultat accepte les deux.

#### Programme complet

```go
package lines

import (
	"bytes"
	"io"
	"strings"
	"testing"
)

func writeOneByOne(w io.Writer, lines []string) error {
	for _, l := range lines {
		if _, err := io.WriteString(w, l+"\n"); err != nil {
			return err
		}
	}
	return nil
}

func writeGrouped(w io.Writer, lines []string) error { // la version refactorisée
	_, err := io.WriteString(w, strings.Join(lines, "\n")+"\n")
	return err
}

// countingWriter retient COMMENT on l'a appelé.
type countingWriter struct{ calls int }

func (c *countingWriter) Write(p []byte) (int, error) { c.calls++; return len(p), nil }

func TestWrite(t *testing.T) {
	for _, tt := range []struct {
		name  string
		write func(io.Writer, []string) error
	}{{"une par une", writeOneByOne}, {"groupées", writeGrouped}} {
		t.Run(tt.name+"/résultat", func(t *testing.T) {
			var buf bytes.Buffer // un vrai Writer, en mémoire
			if err := tt.write(&buf, []string{"a", "b"}); err != nil {
				t.Fatal(err)
			}
			if got, want := buf.String(), "a\nb\n"; got != want {
				t.Errorf("écrit %q, attendu %q", got, want)
			}
		})
		t.Run(tt.name+"/appels", func(t *testing.T) {
			var c countingWriter
			tt.write(&c, []string{"a", "b"})
			if c.calls != 2 {
				t.Errorf("Write appelé %d fois, attendu 2", c.calls) // aucun comportement n'a changé…
			}
		})
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestWrite
=== RUN   TestWrite/une_par_une/résultat
=== RUN   TestWrite/une_par_une/appels
=== RUN   TestWrite/groupées/résultat
=== RUN   TestWrite/groupées/appels
    lines_test.go:47: Write appelé 1 fois, attendu 2
--- FAIL: TestWrite (0.00s)
    --- PASS: TestWrite/une_par_une/résultat (0.00s)
    --- PASS: TestWrite/une_par_une/appels (0.00s)
    --- PASS: TestWrite/groupées/résultat (0.00s)
    --- FAIL: TestWrite/groupées/appels (0.00s)
FAIL
FAIL	exemple	0.006s
FAIL
```

### Ce qu'il ne faut pas doubler

Doubler, c'est tester **contre une hypothèse** sur le comportement de la dépendance. Si
l'hypothèse est fausse, le test passe et la production casse. Donc :

- **Ne pas doubler ce qu'on peut utiliser réellement à faible coût** : le système de fichiers
  avec `t.TempDir()` (rapide, isolé), un `bytes.Buffer` comme `io.Writer`, `strings.NewReader`.
- **Ne pas doubler ses propres types** de calcul pur : les appeler.
- **Doubler** : le temps, l'aléatoire, le réseau, les services externes (courriel, paiement),
  ce qui est lent ou non déterministe.
- **Compléter** par quelques tests d'intégration contre la vraie dépendance (base de données
  réelle au niveau 8 avec `testcontainers`), lancés moins souvent.

#### Programme complet

```go
// Fichier : export.go
// Package export écrit des contacts, un par ligne.
package export

import (
	"bufio"
	"fmt"
	"io"
	"os"
)

func Write(w io.Writer, names []string) error {
	bw := bufio.NewWriter(w)
	for _, n := range names {
		fmt.Fprintln(bw, n)
	}
	return bw.Flush()
}

func WriteFile(path string, names []string) (err error) {
	f, err := os.Create(path)
	if err != nil {
		return err
	}
	defer func() {
		if cerr := f.Close(); err == nil {
			err = cerr
		}
	}()
	return Write(f, names)
}
```

```go
// Fichier : export_test.go
package export

import (
	"bytes"
	"errors"
	"io/fs"
	"os"
	"path/filepath"
	"testing"
)

func TestWrite(t *testing.T) { // un vrai Writer : bytes.Buffer
	var buf bytes.Buffer
	if err := Write(&buf, []string{"Ada", "Alan"}); err != nil {
		t.Fatal(err)
	}
	if got, want := buf.String(), "Ada\nAlan\n"; got != want {
		t.Errorf("écrit %q, attendu %q", got, want)
	}
}

func TestWriteFile(t *testing.T) { // un vrai système de fichiers : t.TempDir
	path := filepath.Join(t.TempDir(), "contacts.txt")
	if err := WriteFile(path, []string{"Ada"}); err != nil {
		t.Fatal(err)
	}
	if b, err := os.ReadFile(path); err != nil || string(b) != "Ada\n" {
		t.Errorf("fichier = %q, %v", b, err)
	}
	// La vraie erreur du système, sans hypothèse à inventer.
	err := WriteFile(filepath.Join(t.TempDir(), "absent", "x.txt"), nil)
	if !errors.Is(err, fs.ErrNotExist) {
		t.Errorf("err = %v, attendu fs.ErrNotExist", err)
	}
}

var errFull = errors.New("disque plein")

type fullDisk struct{} // une panne difficile à provoquer pour de vrai : ici, le double se justifie

func (fullDisk) Write([]byte) (int, error) { return 0, errFull }

func TestWriteFullDisk(t *testing.T) {
	if err := Write(fullDisk{}, []string{"Ada"}); !errors.Is(err, errFull) {
		t.Errorf("err = %v, attendu %v", err, errFull)
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestWrite
--- PASS: TestWrite (0.00s)
=== RUN   TestWriteFile
--- PASS: TestWriteFile (0.00s)
=== RUN   TestWriteFullDisk
--- PASS: TestWriteFullDisk (0.00s)
PASS
ok  	exemple	(cached)
```

### Le temps, cas particulier important

Trois façons d'injecter l'horloge, de la plus simple à la plus complète :

```go
// 1. Paramètre : pour les fonctions pures
func IsOverdue(t Task, now time.Time) bool

// 2. Champ fonction : pour un service
type Service struct{ now func() time.Time }        // en production : time.Now

// 3. Interface : quand il faut aussi des minuteries (After, Ticker)
type Clock interface {
	Now() time.Time
	After(d time.Duration) <-chan time.Time          // les channels arrivent au niveau 6
}
```

Ne **jamais** écrire `time.Sleep` dans un test pour « attendre que le temps passe » : le test
devient lent et instable. Pour le code concurrent qui utilise de vraies minuteries, Go 1.25 a
ajouté `testing/synctest`, qui fait avancer une horloge **virtuelle** — on le verra au niveau 6.

Les deux premières formes ; la troisième (`After`, minuteries) attend les channels du niveau 6.

#### Programme complet

```go
// Fichier : session.go
// Package session gère des jetons à durée limitée.
package session

import "time"

// Expired est pure : l'instant est un paramètre.
func Expired(created, now time.Time, ttl time.Duration) bool { return now.Sub(created) >= ttl }

// Sessions reçoit son horloge ; en production, New(time.Hour, time.Now).
type Sessions struct {
	ttl     time.Duration
	now     func() time.Time
	created map[string]time.Time
}

func New(ttl time.Duration, now func() time.Time) *Sessions {
	return &Sessions{ttl: ttl, now: now, created: map[string]time.Time{}}
}

func (s *Sessions) Open(id string) { s.created[id] = s.now() }

func (s *Sessions) Valid(id string) bool {
	c, ok := s.created[id]
	return ok && !Expired(c, s.now(), s.ttl)
}
```

```go
// Fichier : session_test.go
package session

import (
	"testing"
	"time"
)

// clock est une horloge qu'on avance à la main.
type clock struct{ t time.Time }

func (c *clock) Now() time.Time          { return c.t }
func (c *clock) Advance(d time.Duration) { c.t = c.t.Add(d) }

func TestSessions(t *testing.T) {
	c := &clock{time.Date(2026, 1, 1, 0, 0, 0, 0, time.UTC)}
	s := New(time.Hour, c.Now) // valeur de méthode : une func() time.Time
	s.Open("a")

	for _, step := range []struct {
		advance time.Duration
		want    bool
	}{
		{0, true},
		{59 * time.Minute, true},
		{time.Minute, false}, // une heure pile
	} {
		c.Advance(step.advance)
		if got := s.Valid("a"); got != step.want {
			t.Errorf("à %s : Valid = %v, attendu %v", c.t.Format("15:04"), got, step.want)
		}
	}
	if s.Valid("inconnue") {
		t.Error("Valid(inconnue) = true, attendu false")
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestSessions
--- PASS: TestSessions (0.00s)
PASS
ok  	exemple	(cached)
```

## Exemple

```go
// Fichier : go.mod
module exemple

go 1.27
```

```go
// Fichier : reminder/reminder.go
// Package reminder envoie des rappels pour les tâches en retard.
package reminder

import (
	"errors"
	"fmt"
	"time"
)

type Task struct {
	ID    int
	Title string
	Owner string
	Due   time.Time
}

// mailer : ce dont ce paquet a besoin, et rien de plus. Non exporté.
type mailer interface {
	Send(to, subject, body string) error
}

// Service envoie les rappels. Ses dépendances sont des champs, fournis par New.
type Service struct {
	mail mailer
	now  func() time.Time
}

func New(m mailer, now func() time.Time) *Service {
	return &Service{mail: m, now: now}
}

// IsOverdue est pure : l'instant de référence est un paramètre.
func IsOverdue(t Task, now time.Time) bool {
	return !t.Due.IsZero() && now.After(t.Due)
}

// Remind envoie un rappel par tâche en retard ; un échec n'arrête pas les autres envois.
func (s *Service) Remind(tasks []Task) (sent int, err error) {
	now := s.now()
	var errs []error
	for _, t := range tasks {
		if !IsOverdue(t, now) {
			continue
		}
		late := now.Sub(t.Due).Round(time.Hour)
		body := fmt.Sprintf("La tâche %q est en retard de %v.", t.Title, late)
		if err := s.mail.Send(t.Owner, "Rappel : "+t.Title, body); err != nil {
			errs = append(errs, fmt.Errorf("tâche %d : %w", t.ID, err))
			continue
		}
		sent++
	}
	return sent, errors.Join(errs...)
}
```

```go
// Fichier : reminder/reminder_test.go
package reminder

import (
	"errors"
	"strings"
	"testing"
	"time"
)

// fakeMailer est un spy : il enregistre les messages au lieu de les envoyer,
// et peut simuler une panne pour certains destinataires.
type fakeMailer struct {
	sent   []string          // destinataires, dans l'ordre
	bodies map[string]string // dernier corps par destinataire
	failTo map[string]bool
}

var errSMTP = errors.New("serveur indisponible")

func (f *fakeMailer) Send(to, subject, body string) error {
	if f.failTo[to] {
		return errSMTP
	}
	f.sent = append(f.sent, to)
	if f.bodies == nil {
		f.bodies = map[string]string{}
	}
	f.bodies[to] = body
	return nil
}

var noon = time.Date(2026, 11, 2, 12, 0, 0, 0, time.UTC)

func TestIsOverdue(t *testing.T) {
	tests := []struct {
		name string
		due  time.Time
		want bool
	}{
		{"hier", noon.Add(-24 * time.Hour), true},
		{"une seconde avant", noon.Add(-time.Second), true},
		{"pile maintenant", noon, false},
		{"demain", noon.Add(24 * time.Hour), false},
		{"sans échéance", time.Time{}, false},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			if got := IsOverdue(Task{Due: tt.due}, noon); got != tt.want {
				t.Errorf("IsOverdue(due=%v, now=%v) = %v, attendu %v", tt.due, noon, got, tt.want)
			}
		})
	}
}

func TestRemind(t *testing.T) {
	m := &fakeMailer{failTo: map[string]bool{"bob@x.fr": true}}
	s := New(m, func() time.Time { return noon }) // l'horloge est figée

	tasks := []Task{
		{ID: 1, Title: "Rapport", Owner: "awa@x.fr", Due: noon.Add(-50 * time.Hour)},
		{ID: 2, Title: "Facture", Owner: "bob@x.fr", Due: noon.Add(-time.Hour)},
		{ID: 3, Title: "Plus tard", Owner: "ines@x.fr", Due: noon.Add(time.Hour)},
	}
	sent, err := s.Remind(tasks)

	if sent != 1 {
		t.Errorf("sent = %d, attendu 1", sent)
	}
	if !errors.Is(err, errSMTP) {
		t.Errorf("err = %v, attendu une erreur enveloppant errSMTP", err)
	}
	if len(m.sent) != 1 || m.sent[0] != "awa@x.fr" {
		t.Errorf("destinataires = %v, attendu [awa@x.fr]", m.sent)
	}
	if body := m.bodies["awa@x.fr"]; !strings.Contains(body, "en retard de 50h0m0s") {
		t.Errorf("corps = %q, attendu la mention du retard", body)
	}
}
```

Sortie de `go test ./...` :

```
ok  	exemple/reminder	0.003s
```

## Explication du code

| Élément | Ce qui compte |
|---|---|
| `mailer` non exportée, une méthode | Définie par le consommateur ; le vrai client SMTP la satisfait sans en dépendre. |
| `now func() time.Time` | En production : `New(smtpClient, time.Now)`. En test : une closure qui rend un instant fixe. |
| `IsOverdue(t, now)` | Pure : testée par une table, sans aucun double. |
| `now := s.now()` **une fois** | Toutes les tâches sont évaluées au même instant : pas d'incohérence si la boucle dure. |
| `fakeMailer` | Un spy de 15 lignes, sans framework. Il simule aussi la **panne**, pour tester le chemin d'erreur. |
| `errors.Join` + `%w` | `errors.Is(err, errSMTP)` traverse le `Join` **et** l'enveloppe. |
| Ce qui est vérifié | Le **résultat** (qui a reçu quoi), pas la séquence d'appels : regrouper les envois plus tard ne cassera pas ce test. |
| `package reminder` (interne) | Nécessaire ici pour appeler `IsOverdue` et `New` sans préfixe ? Non : tout est exporté, et `fakeMailer` n'a pas besoin du type `mailer` pour le satisfaire. Le test pourrait être externe — c'est l'exercice E1. |

## Erreurs fréquentes

1. **`time.Now()` au fond d'une fonction** de logique métier.
2. **`time.Sleep` dans un test.**
3. **Une interface de 10 méthodes** pour pouvoir mocker un client : le fake devient impossible.
4. **Définir l'interface côté fournisseur** « pour les tests ».
5. **Des mocks qui vérifient l'ordre et le nombre d'appels** : tests fragiles.
6. **Un fake qui ne simule jamais d'erreur.**
7. **Doubler ce qui est bon marché** (fichiers en `TempDir`, `bytes.Buffer`).
8. **Variable globale remplacée dans le test** (`var now = time.Now` modifiée) : tests non
   parallélisables et effets de bord entre tests.

La variable globale `now`, remplacée par un test qui oublie de la restaurer, fausse le test suivant :
celui-ci échoue avec les autres, et réussit seul.

#### Programme complet

```go
package pitfalls

import (
	"testing"
	"time"
)

var now = time.Now // 8. dépendance globale remplaçable

func year() int { return now().Year() }

func TestReplacesGlobal(t *testing.T) {
	now = func() time.Time { return time.Date(1999, 1, 1, 0, 0, 0, 0, time.UTC) }
	if year() != 1999 { // jamais restauré : il faudrait un t.Cleanup
		t.Error("année")
	}
}

func TestAfter(t *testing.T) {
	if y := year(); y < 2026 {
		t.Errorf("année = %d : l'horloge truquée du test précédent est toujours là", y)
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestReplacesGlobal
--- PASS: TestReplacesGlobal (0.00s)
=== RUN   TestAfter
    pitfalls_test.go:21: année = 1999 : l'horloge truquée du test précédent est toujours là
--- FAIL: TestAfter (0.00s)
FAIL
FAIL	exemple	0.007s
FAIL
$ go test -run TestAfter .
ok  	exemple	0.005s
```

## Bonnes pratiques Go

- D'abord un **paramètre** ; un champ si plusieurs méthodes en ont besoin ; une interface pour
  un comportement riche.
- Interfaces **côté consommateur**, petites, non exportées.
- Des **fakes** écrits à la main, réutilisables, capables de simuler les erreurs.
- Vérifier des **résultats**, pas des séquences d'appels.
- Garder réels les systèmes de fichiers temporaires et les buffers.
- Quelques tests d'intégration contre les vraies dépendances.

#### Programme complet

```go
// Fichier : signup.go
// Package signup inscrit des utilisateurs.
package signup

import (
	"errors"
	"fmt"
	"strings"
	"time"
)

var ErrTaken = errors.New("adresse déjà prise")

type User struct {
	Email string
	Since time.Time
}

// userStore : non exportée, réduite à ce que Register utilise.
type userStore interface {
	Add(u User) error // ErrTaken si l'adresse existe
}

// Register reçoit ses dépendances en paramètres : une seule fonction en a besoin.
func Register(st userStore, email string, now time.Time) error {
	email = strings.ToLower(strings.TrimSpace(email))
	if err := st.Add(User{Email: email, Since: now}); err != nil {
		return fmt.Errorf("inscription de %s : %w", email, err)
	}
	return nil
}
```

```go
// Fichier : signup_test.go
package signup_test

import (
	"errors"
	"testing"
	"time"

	"exemple"
)

// memStore est un fake fidèle : il refuse les doublons, comme la vraie base.
type memStore struct {
	users map[string]signup.User
	down  error // panne simulée
}

func (m *memStore) Add(u signup.User) error {
	if m.down != nil {
		return m.down
	}
	if _, ok := m.users[u.Email]; ok {
		return signup.ErrTaken
	}
	m.users[u.Email] = u
	return nil
}

var now = time.Date(2026, 11, 2, 12, 0, 0, 0, time.UTC)

func TestRegister(t *testing.T) {
	st := &memStore{users: map[string]signup.User{}}
	if err := signup.Register(st, " Ada@X.fr ", now); err != nil {
		t.Fatal(err)
	}
	// On vérifie l'état final, pas les appels.
	if u, ok := st.users["ada@x.fr"]; !ok || !u.Since.Equal(now) {
		t.Errorf("utilisateurs = %v", st.users)
	}
	if err := signup.Register(st, "ada@x.fr", now); !errors.Is(err, signup.ErrTaken) {
		t.Errorf("doublon : err = %v, attendu %v", err, signup.ErrTaken)
	}
}

func TestRegisterStoreDown(t *testing.T) {
	down := errors.New("base indisponible")
	if err := signup.Register(&memStore{down: down}, "a@x.fr", now); !errors.Is(err, down) {
		t.Errorf("err = %v, attendu %v", err, down)
	}
}
```

Sortie :

```
$ go test -v .
=== RUN   TestRegister
--- PASS: TestRegister (0.00s)
=== RUN   TestRegisterStoreDown
--- PASS: TestRegisterStoreDown (0.00s)
PASS
ok  	exemple	(cached)
```

## Ce que je dois retenir

- Une dépendance cachée (`time.Now`, globale, client par défaut) rend le code intestable.
- Injecter par paramètre, champ, interface ou fonction.
- Stub (répond), fake (implémentation simplifiée), spy (enregistre), mock (vérifie les appels).
- Go préfère les fakes : petites interfaces, tests du résultat, pas de l'implémentation.
- Ne doubler que le lent, le non déterministe, l'externe.
- Jamais de `time.Sleep` dans un test.

---

➡️ [Exercices](exercices.md)
