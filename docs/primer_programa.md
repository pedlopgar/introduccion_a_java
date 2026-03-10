# Mi primer programa en Java

Cuando empezamos a aprender un lenguaje de programación, es habitual crear un programa muy sencillo llamado **Hola Mundo**.  
Este programa simplemente muestra un mensaje por pantalla y nos permite comprobar que todo funciona correctamente.

---

## Código del programa

El siguiente ejemplo muestra un programa básico en Java:

```java
class HolaMundo {

    public static void main(String[] args) {

        System.out.println("Hola Mundo");

    }

}
```

## ¿Qué hace el código?

| Elemento                    | Explicación                                                      |
|----------------------------|------------------------------------------------------------------|
| `class HolaMundo`          | Define una clase llamada **HolaMundo**                           |
| `public static void main`  | Es el método principal donde empieza la ejecución del programa   |
| `System.out.println()`     | Muestra un mensaje por pantalla                                  |

## Compilar el programa

Para ejecutar un programa en Java primero debemos compilarlo.
Esto genera un archivo con extensión `.class`.

En la terminal o consola escribimos:

```java
javac HolaMundo.java
```

## Ejecutar el programa

Una vez compilado el programa podemos ejecutarlo con el siguiente comando:

```java
java HolaMundo
```

Si todo esto funciona correctamente, el programa mostrará esto en la consola:

```java
Hola Mundo
```

## Conclusión

A lo largo de esta guía hemos visto los conceptos básicos necesarios para empezar a programar en **Java**.

Primero aprendimos qué es Java y por qué es uno de los lenguajes de programación más utilizados en el mundo. También vimos cómo instalar el **JDK** y preparar el entorno de desarrollo para poder crear y ejecutar programas.

Después creamos nuestro **primer programa en Java**, lo que nos permitió entender la estructura básica de un programa y cómo compilarlo y ejecutarlo desde la consola.

Más adelante estudiamos los **tipos de datos**, que permiten almacenar información dentro de los programas, y los **operadores**, que sirven para realizar cálculos y comparaciones.

También aprendimos a utilizar **estructuras condicionales** como `if`, `else`, `else if` y `switch`, que permiten que los programas tomen decisiones dependiendo de ciertas condiciones.

Por último vimos los **bucles** (`while`, `do while` y `for`), que permiten repetir instrucciones varias veces, así como el uso de **comentarios** y algunas **buenas prácticas** para escribir código más claro y organizado.

Todos estos conceptos son la base para empezar a desarrollar programas más complejos en Java y continuar aprendiendo nuevas herramientas y técnicas de programación.