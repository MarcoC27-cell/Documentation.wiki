# Scopes:
En Programación Orientada a Objetos (POO), el concepto de scope o ámbito se refiere a la región del código en la que una variable, función, objeto o clase es accesible y visible. El scope determina qué partes del código pueden interactuar con ciertos elementos. Existen varios tipos de scopes comunes en POO:


## Scope local: 

Las variables o funciones definidas dentro de un bloque de código (como un método, un bucle, o una estructura condicional) solo son accesibles dentro de ese bloque. Fuera de ese bloque, esas variables no existen.


**Ejemplo:** variables dentro de un método de una clase._


class Ejemplo {


    public void Metodo() {


        int x = 10; // x solo es accesible dentro de este método


    }

}


## Scope de instancia (o de objeto): 

Variables y métodos que pertenecen a una instancia específica de una clase, también conocidos como miembros de instancia. Son accesibles siempre que la instancia del objeto exista y se pueda referenciar.


**Ejemplo:** campos o propiedades de un objeto._


class Persona {


    public string nombre; // Es un miembro de instancia


    
    public void Saludar() {


        Console.WriteLine("Hola, " + nombre);


    }

}


## **Scope de clase (o estático): **

Los miembros estáticos son compartidos por todas las instancias de una clase y pertenecen a la clase en sí misma. Son accesibles a través del nombre de la clase y no necesitan que se cree una instancia.

Ejemplo: variables o métodos static en una clase.


class Calculadora {


    public static int contador = 0; // Accessible sin instanciar la clase


    public static void Sumar(int a, int b) {


        contador++;


        Console.WriteLine(a + b);


    }

}


**## Scope global (en algunos lenguajes):**

Algunas variables o funciones pueden tener un ámbito global, es decir, son accesibles desde cualquier parte del programa. Esto es menos común en POO, ya que va en contra del principio de encapsulación.

## LinkQ:

LINQ (Language Integrated Query) es una característica de .NET que permite realizar consultas a diferentes fuentes de datos (como colecciones en memoria, bases de datos, XML, etc.) de una manera uniforme y expresiva, utilizando sintaxis similar a las consultas SQL, directamente en el lenguaje de programación (como C# o VB.NET). LINQ integra las capacidades de consulta dentro del lenguaje, ofreciendo una forma más sencilla, legible y segura de interactuar con datos.

**Características principales de LINQ:**


**Consistencia:** LINQ proporciona una forma uniforme de acceder a diversos tipos de datos, como objetos en memoria (listas, arreglos), bases de datos (a través de LINQ to SQL o LINQ to Entities), XML, y otros. Esto permite que las consultas se realicen de manera similar, sin importar la fuente de datos.

**Expresividad y legibilidad:** LINQ permite escribir consultas de manera declarativa, lo que hace que el código sea más fácil de entender y mantener. Se puede expresar qué datos se quieren obtener, en lugar de describir cómo recuperarlos.

**Tipado estático y seguridad en tiempo de compilación:** Al ser parte del lenguaje, LINQ se beneficia del tipado estático de C#. Las consultas se validan en tiempo de compilación, lo que ayuda a detectar errores antes de ejecutar el programa, a diferencia de las consultas SQL tradicionales que se validan en tiempo de ejecución.

**Tipos de LINQ:**

_LINQ to Objects:_ Para realizar consultas sobre colecciones en memoria (listas, arrays, etc.).

var numeros = new List<int> { 1, 2, 3, 4, 5 };
var pares = from n in numeros

            where n % 2 == 0

            select n;

_LINQ to SQL:_ Para realizar consultas a bases de datos SQL Server utilizando clases de C# como si fueran tablas de la base de datos.

_LINQ to Entities:_ Para trabajar con bases de datos a través de Entity Framework.

_LINQ to XML:_ Para consultar y manipular documentos XML.

**Sintaxis:**

LINQ tiene dos formas principales de sintaxis:

**Sintaxis de consulta (query syntax):** Similar a SQL, usando palabras clave como from, where, select.

var resultado = from e in empleados

                where e.Salario > 5000

                select e.Nombre;
**Sintaxis de métodos (method syntax):** Utiliza métodos de extensión de LINQ como Where, Select, OrderBy, entre otros.

var resultado = empleados.Where(e => e.Salario > 5000)

                         .Select(e => e.Nombre);


**Ventajas de LINQ:**

- Facilita la lectura del código gracias a su sintaxis concisa y expresiva.

- Ahorra tiempo al reducir la cantidad de código necesario para realizar consultas.

- Compatibilidad con múltiples fuentes de datos, sin necesidad de aprender nuevas APIs para cada una.

- Validación en tiempo de compilación, lo que reduce la probabilidad de errores en las consultas.

