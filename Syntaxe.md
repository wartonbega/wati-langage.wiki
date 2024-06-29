# Types

Les types sont déclarés entre chevrons `<>`. 

Les types de base sont :
- les entiers `ent`, codés sur 8 octets : `<ent>`
- les booléens `bool`, codés sur 1 octet : `<bool>`
- les caractères `chr` codés sur 1 octet : `<chr>`
- les listes `liste[type]` codés sur 8 octet, qui représente un pointeur vers un emplacement dans la mémoire : `<[_]type>`
- les pointeurs `*type` codés (eux aussi) sur 8 octets. `<*type>`

Certains types peuvent être définis par l'utilisateur, avec le mot-clef `deftype [type] [taille];`. Le nom du type et la taille sont spécifiés par l'utilisateur. Par exemple, on peut définir des entiers 8 bits `deftype ent8 1;` (avec 1 <-> 1 octet = 8 bits).

L'utilisateur peut aussi définir des objets, avec la syntaxe de définition de classe : 
```wati
classe [nom] contient
    <type> attr1;
    <type> attr2;
    ...
fin
```

Les classes seront abordées plus tard.

On peut récupérer la taille d'un type avec la fonction `!taillede(<type>)` ou `!taillede("<type>")` qui renvoie un entier.

On peut connaître le type d'une valeur avec la fonction `!typede(val)`, qui renvoie une chaine de caractère `<[_]chr>`.

# Variables

La syntaxe pour définir une variable est optionnellement une des suivantes : 
- `<type>nom = valeur;`  
- `nom = valeur;`

La première syntaxe est autorisée si la variable `nom` n'a pas encore été définie. La seconde syntaxe prend le type implicite de `valeur`.

## Variables globales

On peut définir des variables globales en rajoutant `__` devant le nom de la variable. Elle sera accessible n'importe ou.

La taille de la valeur doit être de 8 octets, c'est à dire la taille d'un pointeur ou d'un entier.

## Valeurs
### Booléens

On définit les booléens avec `Vrai` ou `Faux`.

### Entiers

On peut définir des entiers avec la syntaxe _classique_ : `12345...`, ou en hexadécimal : `0xAf0298b`.

### Caractère

On définit un caractère avec des guillemets simples, `' '`. La valeur `''` correspond au caractère nul.

Exemple : `<chr> c = 'a';`

### Chaine de caractère & listes

On peut définir une chaine de caractère de type `liste[chr]` avec des doubles guillemets : `"chaine de caractère"`.

Exemple : `<[_]chr> s = "voici une chaine de caractère";`.

On peut accéder à un élément dans une liste avec la syntaxe _entre crochets_ : `liste[index]`, avec `index` de type `ent`.
