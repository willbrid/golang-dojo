# Aide-mémoire — la chaîne d'outils Go

Les commandes `go …` s'expliquent avec `go help <commande>` ; les outils `go tool …`, avec leur option
`-h` (`go tool trace -h`).

## Le quotidien

| Commande | Effet |
|---|---|
| `go run .` | Compile dans un répertoire temporaire **et** exécute. Ne produit pas de binaire. |
| `go build` | Compile. Pour **un** paquet `main`, écrit le binaire dans le répertoire courant ; sinon (`go build ./...`, ou un paquet qui n'est pas `main`), vérifie seulement que tout compile. |
| `go build -o bin/app .` | Idem, à l'emplacement choisi. |
| `go test ./...` | Lance tous les tests du module. |
| `go test -run '^TestFoo$' -v ./...` | Un seul test, en mode verbeux. C'est une expression régulière : sans `^` et `$`, `TestFooBar` serait lancé aussi. |
| `go test -race ./...` | Avec le détecteur de data races. **Indispensable dès le niveau 6.** Exige cgo (`CGO_ENABLED=1`). |
| `go test -cover ./...` | Avec la couverture. |
| `go fmt ./...` | Reformate selon le style officiel, qui ne se règle pas. |
| `go vet ./...` | Analyse statique : bugs probables que le compilateur laisse passer. |
| `go doc fmt.Sprintf` | Documentation dans le terminal. |
| `go doc -all strings` | Toute l'API d'un paquet. |

`./...` = « ce répertoire et tous ses sous-répertoires ».

## Modules

| Commande | Effet |
|---|---|
| `go mod init <chemin>` | Crée `go.mod`. Pour un module publié, le chemin est l'adresse du dépôt sans `https://` (et finit par `/v2`, `/v3`… à partir de la version 2). |
| `go mod tidy` | Ajoute les dépendances manquantes, retire les inutiles. |
| `go get exemple.com/pkg@v1.2.3` | Ajoute ou change une dépendance. |
| `go get -u ./...` | Met à jour les dépendances vers la dernière version mineure ou corrective, jamais vers une nouvelle version majeure. |
| `go list -m all` | Liste le graphe de modules effectif. |
| `go mod why exemple.com/pkg` | Explique pourquoi un **paquet** est nécessaire. Pour un module : `go mod why -m`. |

## Diagnostic

| Commande | Effet |
|---|---|
| `go env` | Toutes les variables d'environnement Go. |
| `go env GOROOT GOPATH GOMODCACHE` | Installation / espace de travail / cache des modules. |
| `go version -m ./bin/app` | Version de Go et dépendances d'un binaire compilé. |
| `go tool pprof` | Analyse de profils (niveau 11). |
| `go tool trace` | Trace d'exécution. Depuis 1.27, `-http=:6060` (un port seul) n'écoute que sur localhost. |
| `govulncheck ./...` | Vulnérabilités connues. À installer : `go install golang.org/x/vuln/cmd/govulncheck@latest`. |

## Spécifique à Go 1.27

| Commande | Effet |
|---|---|
| `go fix ./...` | Modernise le code (commande refondue en 1.26). Passages ajoutés en 1.27 : `atomictypes`, `embedlit`, `slicesbackward`, `unsafefuncs`. |
| `go doc exemple.com/pkg@v1.2.3` | Documentation d'un paquet, dans une version précise. |
| `go doc -ex strings` | Liste aussi les exemples exécutables ; `go doc strings.ExampleCut` affiche le code de l'un d'eux. |
| `go test` | Lance désormais la vérification `stdversion` par défaut : elle refuse un symbole de la bibliothèque standard plus récent que la version de `go.mod`. |

## Cross-compilation

```bash
GOOS=linux   GOARCH=amd64 go build -o bin/app-linux   .
GOOS=darwin  GOARCH=arm64 go build -o bin/app-mac     .
GOOS=windows GOARCH=amd64 go build -o bin/app.exe     .
go tool dist list        # toutes les cibles possibles
```

cgo est désactivé par défaut quand on compile pour une autre cible que sa propre machine.

## Liens officiels

- <https://go.dev/doc/> — documentation
- <https://go.dev/ref/spec> — spécification du langage
- <https://pkg.go.dev/> — documentation des paquets
- <https://go.dev/blog/> — le blog Go
- <https://go.dev/doc/effective_go> — Effective Go
- <https://go.dev/wiki/CodeReviewComments> — critères de revue de code Go
- <https://go.dev/doc/go1.27> — notes de version 1.27
