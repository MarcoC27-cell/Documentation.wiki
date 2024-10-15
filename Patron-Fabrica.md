# **¿Qué es un patrón de fabrica?**
Un patrón fábrica (Factory Pattern) es un patrón de diseño creacional que se utiliza para crear objetos sin necesidad de especificar la clase exacta del objeto que se va a crear. En lugar de instanciar objetos directamente utilizando el operador new, el patrón fábrica proporciona una interfaz o clase abstracta que define un método para crear objetos, delegando así la responsabilidad de creación a las subclases o a una clase concreta.


## Objetivo:
El principal objetivo es encapsular la lógica de creación de objetos, permitiendo flexibilidad y control sobre cómo y cuándo se crean los objetos, sin que el código cliente dependa directamente de las clases concretas.

## Ventajas:
**Desacoplamiento:** Separa el código de creación de objetos del código que los utiliza, promoviendo un diseño más flexible.


**Facilidad de extensión:** Permite agregar nuevas clases de productos sin modificar el código existente que usa el patrón fábrica.


**Centralización de la creación:** Proporciona un punto central para la creación de objetos, lo que facilita la gestión de la lógica de creación.

## **Tipos comunes de patrones Fábrica:**
**Factory Method (Método Fábrica):**

Define un método que debe ser implementado por las subclases para crear objetos.


La clase base o interfaz especifica el contrato, pero la creación de objetos está delegada a las subclases.

**Abstract Factory (Fábrica Abstracta):**

Permite crear familias de objetos relacionados sin especificar sus clases concretas. Proporciona una interfaz para crear diferentes productos que pertenecen a la misma familia o conjunto.

![image](https://github.com/user-attachments/assets/b5f9cb15-0856-420a-bcd2-a831b5360994)
