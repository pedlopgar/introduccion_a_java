# Estructura Switch

La estructura **switch** se utiliza para seleccionar entre **varias posibles opciones** basándose en el valor de una variable o expresión.  

En lugar de evaluar múltiples condiciones como ocurre con `if` y `else if`, el `switch` compara directamente el valor de una variable con diferentes casos posibles. Dependiendo del valor que coincida, se ejecutará el bloque de código correspondiente.  

Esta estructura suele utilizarse cuando se tienen **muchas alternativas basadas en un mismo valor**, ya que permite organizar el código de forma más clara y estructurada.

```java
int dia = 2;

switch(dia) {

    case 1:
        System.out.println("Lunes");
        break;

    case 2:
        System.out.println("Martes");
        break;

    default:
        System.out.println("Otro día");

}
```