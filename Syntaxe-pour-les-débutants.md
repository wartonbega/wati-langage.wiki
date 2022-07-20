
# Fonctionnement, syntaxe & exemples
Le wati est un langage de programmation orienté objet. [https://fr.wikipedia.org/wiki/Programmation_orientée_objet](Cf : La programmation orientée objet).
Dans la librairie standard, plusieurs types sont inclus, comme les listes, les flottants et les objets-strings.

## Syntaxe 

### Les types
Seuls trois types sont présent à la base du langage : les types 'int', 'char' et 'fonction'. Les _int_ sont la représentation des entiers. Les _char_ sont des chaînes de caractères mais sans être des objets, et les _fonction_ sont des fonctions, comme leurs nom l'indique.

Les trois types peuvent être déclarés de la manière suivante :
Pour les int `12345`, pour les char `"Salut tout le monde"` et les fonctions `!nom_de_la_fonction`.

### Déclaration d'une variable
Pour déclarer une variable : 

`[nom de la variable] = {valeur};`

Exemple : 
```wati
toto = "la tête à zéro";
```

### Définition d'une fonction
Pour définir une fonction : 

``` wati
fonction [nom de la fonction] (argument1, argument2, ...) fait
    ...
fin
```

Exemple : 
```wati
fonction cube (x) fait
    y = x ^ 3;
    renvoie y;
fin
```

### Appel d'une fonction
Pour appeler une fonction : 
`!nom_de_la_fonction(argument1, argument2)`

Exemple :
```wati
fonction cube (x) fait
    y = x ^ 3;
    renvoie y;
fin

!cube(3)
```

### Boucles _'pour'_
Les boucles _pour_ se présentent comme ça :
`pour [variable] allant de [borne1] a [borne2] fait ... fin`

Exemple : 
```wati
pour i allant de 0 a 10 fait
    !print(i, "\n")
fin
```

### Boucle _'tant que'_
Les boucles _tant que_ se présentent comme ça :
`tant que [condition] fait ... fin`

Exemple :
```wati
tant que 2 == 2 fait
    !print("Les maths fonctionnent\n")
fin
```

### Déclaration _'si'_
On peut déclarer un _si_ comme ça :
`si [condition] alors ... fin`

Exemple :
```wati
si "hello" == "world" alors
    !print("n'importe quoi!\n")
fin
```

## Exemple de code

### Fibonacci
```wati
fonction fib (n) fait
    a = 0;
    b = 1;
    tant que a < n fait
        !print(a, " ")
        c = b;
        b = a + b;
        a = c;
    fin
    !println("")
fin
```

### 