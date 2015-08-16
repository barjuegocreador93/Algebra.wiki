# Crear variables: [ejemplo](https://github.com/barjuegocreador93/Algebra/blob/master/main.cpp)
Con `#include "polinomy.h" ` Podrás operar múltiples expresiones algebraicas de esta forma:

`polinomy a, b, c; `
Esto crea las variables de tipo polinomio!

`a.getMonomy(1,"x",3);`

Al tomar la variable y y escribir `.getMonomy(double,string,double) ` podemos crear un monomio donde su parte numeral es el primer double, la parte literal o de variable es string, y por ultimo el exponente de dicha variable!

## Si quiero expreasar: x al cuadrado es simple: 
`b.getMonomy(1,"x",2); `


## para realizar operaciones como: 
 (x ala 3 + x ala 2) entre 2x ala 6

es: 
 `a.getMonomy(1,"x",3);`
 `a.getMonomy(1,"x",2);`
 `b.getMonomy(2,"x",6);`
 `c=a/b;`
 `c.print();`

## Para integrar o dervar!!
 `c.integ("x");`
 `c.print();`

 `c.der("x");`
 `c.print();`

## elevar un polinomio!
para suvir de grado a un polinomio solos e necesita de `.pow_(double)`
si tengo x y quiero elevarlo a la 3:
`a.getMonomy(1,"x",1);`
`a.pow_(3)`

## Racionales
Si tenemos una variable x ala 3/2, hacemos:
`a.getMonomy(1,"x",frac(3,2));`
