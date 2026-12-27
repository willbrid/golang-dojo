# Copié ou partagé ?

En Go, **tout est passé par valeur**. Sans exception, jamais. Cette phrase est vraie et
pourtant elle semble contredite tous les jours : on passe une map à une fonction, la fonction
la modifie, et l'appelant voit le changement. (La [FAQ officielle](https://go.dev/doc/faq#pass_by_value)
dit la même chose : une fonction reçoit toujours une copie de ce qu'on lui passe.)

Il n'y a pas de contradiction. Il y a une seule question à se poser, et c'est toujours la
même :

> **Qu'est-ce qui est copié exactement — et ce qui est copié contient-il un pointeur ?**

Copier une valeur qui *contient* un pointeur donne deux valeurs distinctes qui désignent la
**même** chose en mémoire. La copie a bien eu lieu ; elle a copié le papier avec l'adresse,
pas la maison.

Cette page est le fil rouge du cours. Elle se lit une première fois maintenant, puis se
relit après chaque leçon citée dans la colonne de droite.

---

## Le tableau

| Type | Ce que la copie duplique | Une fonction qui le reçoit peut-elle modifier l'original ? | Leçon |
|---|---|---|---|
| `int`, `float64`, `bool`, `rune` | la valeur entière | **non** | N1 L2 |
| `struct` | tous les champs, un par un | **non** pour les champs eux-mêmes · **oui** à travers un champ slice, map ou pointeur | N2 L2 |
| tableau `[3]int` | les 3 cases | **non** (sauf à travers des cases qui sont des pointeurs) — c'est ce qui le distingue d'un slice | N1 L6 |
| `string` | (pointeur vers octets, longueur) | **non**, elle est immuable | N1 L8 |
| **slice** `[]int` | (pointeur, longueur, capacité) | **oui** pour `s[i] = …` · **non** pour sa longueur : un `append` ne se voit pas | N1 L6 |
| **map** | le pointeur vers la table interne | **oui** pour `m[k] = …` · **non** pour `m = …` | N1 L7 |
| **channel** | le pointeur vers la structure interne | **oui** : envoyer, recevoir, fermer | N6 L2 |
| **fonction** (closure) | une référence vers le code et les variables capturées | **oui**, pour les variables capturées | N1 L11 |
| pointeur `*T` | l'adresse | **oui**, via `*p = …` | N2 L1 |
| **interface** | (type dynamique, valeur) | dépend de ce qu'elle contient | N2 L4 |
| récepteur valeur `func (t T)` | la valeur `T` entière | comme pour le type `T` passé en paramètre | N2 L3 |
| récepteur pointeur `func (t *T)` | l'adresse | **oui** | N2 L3 |

### Le vérifier soi-même

Les principales lignes du tableau, exécutées. Le programme utilise des notions des niveaux 1 et 2 : à la première
lecture, regarder seulement la sortie.

```go
package main

import "fmt"

type Counter struct {
	n    int
	tags map[string]bool
}

func (c Counter) Mark()  { c.n++; c.tags["vu"] = true } // copie : n est perdu, la map est partagée
func (c *Counter) Incr() { c.n++ }

func setArray(a [3]int)       { a[0] = 9 }
func setSlice(s []int)        { s[0] = 9; s = append(s, 7); _ = s }
func setMap(m map[string]int) { m["k"] = 9; m = nil; _ = m }
func setPointer(p *int)       { *p = 9; p = nil; _ = p }
func setInterface(v any) {
	if p, ok := v.(*int); ok {
		*p = 9
	}
}

func main() {
	a := [3]int{1, 2, 3}
	setArray(a)
	fmt.Println("tableau            ", a)

	s := make([]int, 1, 4) // capacité libre : append écrit dans le même tableau
	setSlice(s)
	fmt.Println("slice              ", s, "| au-delà de sa longueur :", s[:2])

	m := map[string]int{}
	setMap(m)
	fmt.Println("map                ", m)

	x, y, z := 1, 1, 1
	setPointer(&x)
	setInterface(y)
	setInterface(&z)
	fmt.Println("pointeur           ", x)
	fmt.Println("interface          ", y, "(contient un int),", z, "(contient un *int)")

	func() { y++ }()
	fmt.Println("closure            ", y)

	c := Counter{tags: map[string]bool{}}
	c.Mark()
	fmt.Println("récepteur valeur   ", c.n, c.tags)
	c.Incr()
	fmt.Println("récepteur pointeur ", c.n)
}
```

```
tableau             [1 2 3]
slice               [9] | au-delà de sa longueur : [9 7]
map                 map[k:9]
pointeur            9
interface           1 (contient un int), 9 (contient un *int)
closure             2
récepteur valeur    0 map[vu:true]
récepteur pointeur  1
```

Deux lignes méritent un arrêt. **slice** : la longueur vue par l'appelant n'a pas changé, mais le `7` a bien
été écrit dans le tableau commun, juste après. **récepteur valeur** : le compteur `n` est resté à 0, alors
que la map, partagée, a été modifiée.

---

## Les trois pièges que ce tableau explique

### 1. Le slice à moitié partagé

C'est la ligne la plus subtile du tableau : un slice est **partagé pour l'écriture d'un
élément** et **non partagé pour sa longueur**. `s[0] = 9` traverse le pointeur et se voit de
partout ; `s = append(s, 9)` réaffecte la *copie locale* du triplet — et parfois réalloue le
tableau sous-jacent, ce qui rompt le partage sans prévenir.

D'où deux surprises symétriques, qu'il faut savoir reconnaître :

- une fonction qui `append` sur son paramètre ne change ni la longueur ni les éléments **visibles** du
  slice de l'appelant ;
- deux slices issus du même tableau peuvent s'écraser mutuellement, y compris par `append` s'il reste de
  la capacité.

### 2. Le récepteur qui n'écrit nulle part

Une méthode à récepteur valeur reçoit une copie. Elle peut en modifier les champs autant
qu'elle veut : la copie meurt au `return`. Ni le compilateur ni `go vet` ne disent rien, parce que le
code est légal — il est simplement inutile. L'exception est celle du tableau : si un champ est une map ou
un slice, ce qu'on écrit **à travers lui** atteint l'original.

Un récepteur **n'est pas une créature spéciale** : c'est un paramètre ordinaire, écrit avant
le nom de la méthode au lieu d'être entre les parenthèses. Tout ce qui vaut pour les
paramètres vaut pour lui.

### 3. L'interface qui n'est pas nil

Une interface copie **deux** informations : le type dynamique et la valeur. Elle ne vaut
`nil` que si les **deux** sont vides. Y ranger un pointeur nil remplit la première case —
l'interface n'est donc pas nil, alors qu'elle « ne contient rien ».

---

## Ce que je dois retenir

- « Tout est passé par valeur » est vrai partout, sans exception.
- Ce qui varie, ce n'est pas la règle : c'est **ce que la valeur contient**.
- Trois types du langage donnent accès à des données modifiables sans montrer de pointeur : **slice**,
  **map**, **channel** (et les closures, par leurs variables capturées). Ce sont eux qui donnent l'illusion d'un passage par référence.
- Le slice est **partiellement** partagé : ses éléments le sont, sa longueur et sa capacité non. C'est
  la ligne à vérifier en premier devant un bug de partage.
