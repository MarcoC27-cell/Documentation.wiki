# Metodos de extencion:

Los métodos de extensión en C# son una forma de "extender" la funcionalidad de clases o tipos existentes sin tener que modificar su código original o derivar una nueva clase. Esto se logra mediante la definición de métodos estáticos que, desde el punto de vista del usuario del código, parecen ser métodos de instancia de la clase que se está extendiendo.

## ¿Qué son los métodos de extensión?

Un método de extensión es un método estático que se define en una clase estática, pero que se puede invocar como si fuera un método de instancia en el objeto de un tipo existente. Esto permite añadir nuevas funcionalidades a clases que no se pueden modificar directamente (por ejemplo, clases de tipos primitivos o clases de bibliotecas externas).

El compilador de C# "trata" estos métodos de extensión como si fueran parte de la clase a la que se aplican, lo que hace que la sintaxis sea muy similar a la de un método de instancia.

## ¿Cómo se definen los métodos de extensión?

- Para definir un método de extensión, se deben seguir estos pasos:

- Clase estática: El método debe estar dentro de una clase estática.

- Método estático: El propio método debe ser estático.

- Primer parámetro con this: El primer parámetro del método debe llevar el modificador this, seguido del tipo que deseas extender. Este es el tipo que recibirá la extensión.

Ejemplo:

public static class StringExtensions

{
    public static bool EsNumero(this string valor)

    {

        return int.TryParse(valor, out _);

    }

}

En este ejemplo, se está extendiendo la clase string añadiendo el método EsNumero, que verificará si una cadena es un número entero.

Uso de un método de extensión:

Una vez definido, puedes usar el método de extensión como si fuera parte de la clase string:

string texto = "123";}

bool esNumero = texto.EsNumero(); // Invoca el método de extensión

## Métodos de extensión más comunes en .NET:

Uno de los ejemplos más conocidos de métodos de extensión son los que proporciona LINQ. Cuando utilizas LINQ para hacer consultas a colecciones, estás utilizando métodos de extensión que se aplican sobre tipos como IEnumerable<T> y IQueryable<T>. Algunos de estos métodos son:

**Where:**

 Filtra una secuencia según una condición.

var numeros = new List<int> { 1, 2, 3, 4, 5 };
var pares = numeros.Where(n => n % 2 == 0); // Filtra números pares

**Select:**

 Proyecta cada elemento de una secuencia a un nuevo formulario.

var cuadrados = numeros.Select(n => n * n); // Eleva cada número al cuadrado

**OrderBy:**

 Ordena los elementos de una secuencia según una clave.

var ordenados = numeros.OrderBy(n => n); // Ordena la lista

**FirstOrDefault:**

 Devuelve el primer elemento de una secuencia, o un valor predeterminado si no existe.

int primerPar = numeros.Where(n => n % 2 == 0).FirstOrDefault();

## Ventajas de los métodos de extensión:

- Reutilización de código: Puedes añadir funcionalidad a clases sin necesidad de modificarlas o heredarlas.

- Legibilidad: Permiten escribir código más legible, ya que parecen métodos de instancia normales.

- Encapsulación: Puedes agregar funcionalidad adicional sin alterar el diseño original de la clase.

- Flexibilidad: Se pueden aplicar a tipos existentes como las clases de .NET o incluso a tipos que no están bajo tu control, como los de bibliotecas externas.

## Expresión Lambda


Una expresión lambda es una forma concisa de definir funciones anónimas que pueden ser utilizadas en lugares donde normalmente se espera un delegado o una función.
 
** Ejemplo básico de lambda:**
 

Func<int, int> cuadrado = x => x * x;

Console.WriteLine(cuadrado(5)); // Output: 25
 
En ASP.NET Core, se suelen utilizar lambdas para definir rutas en MapGet, MapPost, etc.:
 
app.MapGet("/saludo", () => "Hola Mundo");