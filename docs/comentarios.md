# Comentarios

Los **comentarios** se utilizan para explicar el código y hacerlo más fácil de entender para otros programadores o para nosotros mismos en el futuro.

Los comentarios **no se ejecutan** cuando el programa se ejecuta, solo sirven para documentar el código.

---

## Comentarios de una línea

Los comentarios de una sola línea comienzan con `//`.

Todo lo que esté después de `//` en esa línea será ignorado por el compilador.

**Ejemplo**

```java
// Este programa muestra un mensaje por pantalla
```

## Comentarios de varias líneas

Los comentarios multilínea se escriben entre `/*` y `*/`.

Se utilizan cuando queremos escribir comentarios más largos.

**Ejemplo**

```java
/*
Este programa calcula
el área de un rectángulo
*/
```

## Comentarios de documentación

Java también permite crear comentarios especiales para documentar el código.
Estos comentarios comienzan con `/**` y se utilizan normalmente para generar documentación automática con herramientas como **javadoc**.

```java
/**
 * Este método muestra un mensaje por pantalla
 */
```