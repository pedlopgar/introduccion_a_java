# Bucle Do While

El bucle **do while** es una variante del bucle `while`.  
La principal diferencia es que en este caso **la condición se evalúa después de ejecutar el bloque de código**.

Esto significa que el conjunto de instrucciones dentro del bucle se ejecutará **al menos una vez**, independientemente de si la condición es verdadera o falsa.  

El `do while` se utiliza cuando se necesita ejecutar una acción inicial antes de comprobar si debe repetirse.

```java
int i = 0;

do {

    System.out.println(i);
    i++;

} while(i < 5);
```