# Estructura Else

La estructura **else** se utiliza como complemento de la estructura `if`.  
Permite definir un bloque de código alternativo que se ejecutará cuando la condición del `if` **no se cumpla**.

Gracias al uso de `else`, un programa puede manejar dos posibles situaciones: cuando una condición es verdadera y cuando es falsa. Esto permite implementar **comportamientos alternativos dentro del flujo del programa**, mejorando su lógica y flexibilidad.

```java
int edad = 16;

if (edad >= 18) {
    System.out.println("Mayor de edad");
} else {
    System.out.println("Menor de edad");
}
```

---

# Estructura Else If

La estructura **else if** permite evaluar **múltiples condiciones de forma consecutiva** dentro de una misma estructura condicional.  

Cuando se utiliza `else if`, el programa comprueba cada condición en orden. En el momento en que una de ellas resulta verdadera, se ejecuta el bloque de código correspondiente y se ignoran las demás condiciones.  

Esta estructura es especialmente útil cuando existen **varias posibles decisiones** que dependen del valor de una variable o de diferentes situaciones dentro del programa.

```java
int nota = 7;

if (nota >= 9) {
    System.out.println("Sobresaliente");
} else if (nota >= 7) {
    System.out.println("Notable");
} else if (nota >= 5) {
    System.out.println("Aprobado");
} else {
    System.out.println("Suspenso");
}
```