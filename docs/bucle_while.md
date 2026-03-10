# Bucle While

El bucle **while** permite repetir un conjunto de instrucciones mientras una condición determinada sea verdadera.  

Antes de cada repetición, el programa evalúa la condición. Si esta se mantiene como verdadera, el bloque de código se ejecuta nuevamente. En el momento en que la condición se vuelve falsa, el bucle termina y el programa continúa con la siguiente instrucción.  

Este tipo de bucle es especialmente útil cuando **no se sabe exactamente cuántas veces se repetirá una acción**, ya que la repetición depende de una condición lógica.

```java
int i = 0;

while(i < 5) {

    System.out.println(i);
    i++;

}
```