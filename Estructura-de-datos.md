## monomy (monomio)
### publicas
1. **make()** void :8ball: Método que permite al del programa crear un monomio.
2. **get(double,string,double)** void: Método que permite al programador crear un monomio.
3.  **print()** void: Permite mostrar o imprimir en pantalla el monomio. 
4. **der(string)** void: Deriva el monomio con respecto a una variable.
5. **integ(string)** void: Integrar el monomio con respecto a una variable.
6. **operator ==** bool: puede comparar si un monimo es igual a otro o no.
7. **operator =** monomy: hace un monomio igual a otro.
8. **pow_(double)** monomy: eleva el monomio a un exponente
9. operator * monomy: multiplica un monomio con otro.

### privadas
1. **numerador** double
2. **literal** string[]
3. **exponente** double[]
4. **oper()** void: Permite operar la parte literal, reduciéndola lo más posible.

## 