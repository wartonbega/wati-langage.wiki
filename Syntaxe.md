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

## Actions : 

Pour une variable, on peut la déréférencer, c'est à dire récupérer le pointeur qui pointe à son emplacement de la mémoire.
Exemple : 
```
<ent> a = 12;
<*ent> b = &a; // b pointe donc vers a
```

Pour un pointeur, on peut récupérer ce qui se trouve à l'adresse du pointeur avec `*ptr`.
Exemple : 
```
<ent> a = 12;
<*ent> b = &a;
<ent> c = *b; // c = 12
```

On peut assigner une valeur à l'adresse d'un pointeur avec la syntaxe `*ptr = valeur`.
Exemple : 
```
<ent> a = 12;
<*ent> b = &a;
<ent> c = *b; // c = 12
*b = 13; // Donc a = 13 (mais c = 12)
```

On peut faire une conversion de type (ou un _cast_) avec la syntaxe `<type>(valeur)` ou `<type> valeur`.
Elle permet de transformer un objet de type `a` en un objet de type `b` sans en modifier la valeur aux yeux du processeur. Attention toutes fois, la conversion marche pour des objets plus petits ou égaux à 8 octets.
Exemple : 
```
<ent> a = 1;
<bool> b = <bool>a; // Ou <bool>(a)
// b vaut donc 'Vrai'.
```

# Fonctions
Les fonctions sont définies avec la syntaxe suivant : 
```
fonction <type1> nom (<type2> arg, ...) fait
    ...
fin
```
Avec `type1` le type de retour de la fonction et les type des arguments précisés avant leurs noms.

La fonction renvoie une valeur avec le mot-clef `renvoie val;` (une fonction peut renvoyer `rien`, dans ce cas, on ne met rien derrière renvoie).
Exemple : 
```
// une implémentation 'naïve' de !a
fonction <ent> factoriel (<ent> a) fait
    <ent> f = 1;
    pour i dans [0, a] fait 
        f = f * i;
    fin
    renvoie f;
fin
```

# Classes

On définit des classes avec la syntaxe suivante : 
```
classe [optionnel : <t1, t2, ...>] nom [optionnel : IT] contient
    <type> attr1;
    <type> attr2;
    ...

    methode <type> nom_methode (<*nom<t1, t2, ...>> soit, <type1> arg1, ...) fait
        ...
    fin
    ...
fin
```
Les méthodes prennent toujours en premier argument `soit`, qui représente l'objet manipulé, et qui doit être de type _pointeur vers objet_.

Les classes ont un certain nombre de méthodes standards pour la création. Ici pour une classe de nom `toto` :
- `<*toto> constructeur (<*toto> soit, args...)`

    _Permet d'initialiser l'objet. Dans cette méthode, `soit` est initialement nul et doit être donc alloué dans la méthode._
- `<*toto> constructeur_stack(<*toto> soit, args...)`

    _Permet d'initialiser l'objet. Dans cette méthode, `soit` est déjà alloué sur le stack. Ainsi l'objet ne doit pas être libéré à la fin de son utilisation._

Les méthodes de calcul sont utilisées lorsque l'objet est utilisé avec un opérateur. L'objet doit être à gauche de l'opérateur.
- `<*toto> type_t._ou             (<*toto> soit, <autre>x)` --> `||`
- `<*toto> type_t._et             (<*toto> soit, <autre>x)` --> `&&`
- `<bool> type_t._plus_petit_eg    (<*toto> soit, <autre>x)` --> `<=`
- `<bool> type_t._plus_grand_eg    (<*toto> soit, <autre>x)` --> `>=`
- `<bool> type_t._pas_eg           (<*toto> soit, <autre>x)` --> `!=`
- `<bool> type_t._egal             (<*toto> soit, <autre>x)` --> `==`
- `<bool> type_t._plus_petit       (<*toto> soit, <autre>x)` --> `<`
- `<bool> type_t._plus_grand       (<*toto> soit, <autre>x)` --> `>`
- `<*toto> type_t._fois           (<*toto> soit, <autre>x)` --> `*`
- `<*toto> type_t._div            (<*toto> soit, <autre>x)` --> `/`
- `<*toto> type_t._plus           (<*toto> soit, <autre>x)` --> `+`
- `<*toto> type_t._moins          (<*toto> soit, <autre>x)` --> `-`
- `<*toto> type_t._modulo         (<*toto> soit, <autre>x)` --> `%`
- `<*toto> type_t._negatif (<*toto> soit)` --> `-x`
- `<*toto> type_t._shift_droit(<*toto> soit, <autre>x)` --> `>>`
- `<*toto> type_t._shift_gauche(<*toto> soit, <autre>x)` --> `<<`
- `<*toto> type_t._puissance (<*toto> soit, <ent> exp)` --> `^`

## Spécification de type

Dans le premier exemple, la première option permet de définir des noms de types qui seront remplacés lorsque la classe sera crée. Par exemple si on crée une classe prenant en argument de type `t1`, et `t2`, lorsqu'on appellera la classe, on précisera les types qui seront utilisés lors de la compilation de la classe : 
```
classe <t1, t2> exemple contient
    <t1> a;
    <t2> b;
    methode <*exemple<t1, t2>> constructeur (<*exemple<t1, t2>> soit, <t1> a, <t2> b) fait
        soit = <*exemple<t1, t2>>!mallom(!taillede(<exemple<t1, t2>>));
        soit.a = a;
        soit.b = b;
        renvoie soit;
    fin
fin

toto = <ent, chr>exemple(1, 'A');
// toto est donc de type *exemple<ent, chr>, et ses attributs sont : a (ent) et b(chr).
```

## Itérateurs

Dans le premier exemple, l'option `IT` permet de spécifier que la classe peut être considérée comme un opérateur. C'est à dire qu'elle peut être utilisée dans une boucle `pour _ dans iterateur fait ... fin`.

Un itérateur doit posséder (outre les méthodes standards des classes) trois méthodes : 
- `<rien> debut(<*classe> soit)` : initialise l'itérateur. Est appelé au début de la boucle.
- `<type> suivant(<*classe> soit)` : permet d'avoir l'élément suivant pour l'itérateur. Est appelé à chaque itération.
- `<bool> fin(<*classe> soit)` : permet de savoir si l'itération est terminée. Est appelé à chaque fin d'itération.

On peut donc définir une classe `plage(<ent> a, <ent> b)` qui permet d'obtenir un itérateur qui donne un interval $⟦a, b⟧$ :
```
classe plage IT contient 
    <ent> depart;
    <ent> arrivee;
    <ent> courant;

    methode <*plage> constructeur (<*plage> soit, <ent> dep, <ent> arr) fait 
        soit = <*plage>!mallom(!taillede(<plage>));
        soit.depart = dep;
        soit.arrivee = arr;
        soit.courant = dep;
        renvoie soit;
    fin

    methode <rien> debut (<*plage> soit) fait 
        soit.courant = soit.depart;
    fin

    methode <bool> fin (<*plage> soit) fait
        renvoie soit.courant == soit.arrivee; 
    fin

    methode <ent> suivant (<*plage> soit) fait 
        c = soit.courant;
        soit.courant = soit.courant + 1;
        renvoie c;
    fin
fin
```

C'est la définition (légèrement simplifiée pour l'exemple) de la classe `plage` dans la bibliothèque standard.
