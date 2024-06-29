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

# Variables

La syntaxe pour définir une variable est optionnellement une des suivantes : 
- `<type>nom = valeur;`  
- `nom = valeur;`

La première syntaxe est autorisée si la variable `nom` n'a pas encore été définie. La seconde syntaxe prend le type implicite de `valeur`.


