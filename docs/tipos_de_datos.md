# Tipos de datos

En Java, los **tipos de datos** se utilizan para definir qué tipo de información puede almacenar una variable.  
Cada tipo de dato ocupa una cantidad diferente de memoria y permite realizar distintas operaciones.

---

## Tipos de datos numéricos

Los tipos numéricos permiten almacenar **números enteros o decimales**.

| Tipo | Tamaño | Descripción |
|-----|------|-------------|
| `byte` | 1 byte | Números enteros pequeños |
| `short` | 2 bytes | Números enteros |
| `int` | 4 bytes | Tipo entero más utilizado |
| `long` | 8 bytes | Números enteros muy grandes |
| `float` | 4 bytes | Números decimales |
| `double` | 8 bytes | Números decimales con mayor precisión |

**Ejemplo**

```java
int edad = 20;
double precio = 19.99;
float temperatura = 25.5f;
```

## Tipo boolean

El tipo **boolean** se utiliza para almacenar valores lógicos.

Solo puede tener dos valores:

- true

- false

**Ejemplo**

```java
boolean activo = true;
```

## Tipo char

El tipo **char** permite almacenar un único carácter.

Los caracteres se escriben entre **comillas simples**.

**Ejemplo**

```java
char letra = 'A';
char simbolo = '#';
```

## Tipo String

El tipo **String** se utiliza para almacenar **cadenas de texto**.

Las cadenas se escriben entre **comillas dobles**.

**Ejemplo**

```java
String nombre = "Pedro";
String mensaje = "Hola mundo";
```