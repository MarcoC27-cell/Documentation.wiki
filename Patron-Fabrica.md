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


El diagrama de la arquitectura que describes sigue una estructura basada en el enfoque de Domain-Driven Design (DDD), pero también parece inspirarse en la Arquitectura Limón o la Arquitectura Hexagonal (o Arquitectura de Puertos y Adaptadores), donde el dominio y la lógica de negocio son el núcleo, y las demás capas son "adaptadores" para interactuar con el exterior.

### ** Entities (Entidades):**
Descripción: Las entidades son objetos del dominio que tienen una identidad propia y única. Estas entidades representan conceptos importantes en el negocio y son la base de la lógica de negocio.

### **Use Cases (Casos de Uso):**
Descripción: Los casos de uso definen las acciones o flujos de trabajo del sistema desde el punto de vista del negocio. Especifican cómo las entidades y otros objetos del dominio interactúan para lograr un resultado específico.

### **Controllers (Controladores):**
Descripción: Los controladores se encuentran en la capa de aplicación y actúan como intermediarios entre la interfaz de usuario o la interfaz externa (API) y los casos de uso. Son responsables de recibir las solicitudes del exterior y dirigirlas a los casos de uso apropiados.


### **Presenters (Presentadores):**
Descripción: Los presentadores son responsables de formatear y preparar los datos que serán devueltos a la capa de presentación (UI). Se aseguran de que la respuesta esté en el formato correcto para ser consumida por la interfaz de usuario, un API u otros servicios.

### **Gateways (Puertas de enlace o adaptadores):**
Descripción: Los gateways (también llamados repositorios o adaptadores) son las interfaces que permiten que los casos de uso accedan a sistemas externos o interactúen con la infraestructura, como bases de datos, APIs externas o sistemas de archivos. Implementan la lógica de comunicación con los servicios externos.

### **Devices, Web, UI, External Interfaces, DB (Dispositivos, Web, Interfaces externas, Base de datos):**
Descripción: Estos son los sistemas externos o interfaces externas con las que interactúa el sistema. Incluyen dispositivos físicos (como sensores o dispositivos móviles), la interfaz de usuario (UI) que consume los datos, sistemas web, servicios externos (como APIs de terceros) y la base de datos.