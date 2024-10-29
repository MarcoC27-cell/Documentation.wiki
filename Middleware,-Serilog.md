# Concepto Middleware:

Un middleware es un componente en una aplicación de software que actúa como intermediario en la cadena de procesamiento de solicitudes. En desarrollo web, especialmente en aplicaciones de backend, los middlewares permiten interceptar y manipular solicitudes HTTP antes de que lleguen a los controladores o rutas finales, o antes de que la respuesta sea enviada al cliente.

## Principales funciones del middleware:


Autenticación y Autorización: Validar si el usuario tiene permisos para acceder a una ruta específica.

Registro y Monitoreo: Registrar solicitudes y respuestas para análisis de rendimiento o auditoría.

Manejo de Errores: Capturar y manejar errores para enviar respuestas coherentes al cliente.

Transformación de Solicitudes/Respuestas: Modificar datos en las solicitudes o respuestas antes de que lleguen a su destino.

# Concepto Serilog:

Serilog es una biblioteca de registro (logging) para aplicaciones .NET que permite registrar eventos y mensajes de una manera estructurada, lo que facilita su almacenamiento, consulta y análisis. A diferencia de los sistemas de logging tradicionales, Serilog enfoca su funcionalidad en el logging estructurado, que organiza los datos en un formato estructurado (como JSON), lo que facilita la búsqueda y el análisis en herramientas de monitoreo y análisis de logs.

## Características principales de Serilog
Logging estructurado: Serilog registra datos en un formato estructurado, lo que permite incluir metadatos específicos (como el nombre de usuario, ID de solicitud, o cualquier otra información contextual) y mejorar la claridad de los registros.

Configuración de sinks: Los "sinks" en Serilog son los destinos a los que se envían los logs. Serilog ofrece integración con múltiples sinks, como:

- Consola

- Archivos de texto o JSON

- Bases de datos (SQL Server, MongoDB)

- Servicios en la nube (Azure Application Insights, Amazon CloudWatch)

- Sistemas de análisis de logs como Elasticsearch

- Filtros personalizados: Serilog permite configurar filtros para registrar solo los eventos que cumplan con ciertos criterios. Por ejemplo, puedes registrar solo eventos de error en producción y solo eventos de información en desarrollo.

- Integración fácil con ASP.NET Core: Serilog es compatible con ASP.NET Core, permitiendo configurar y centralizar el logging para toda la aplicación con solo una línea en Program.cs.

# Seguridad basada en tokens (JWT):

La seguridad basada en tokens, y específicamente los JSON Web Tokens (JWT), es una forma de autenticación y autorización en aplicaciones web, donde un token seguro es utilizado para verificar la identidad y los permisos de un usuario o cliente. Es común en aplicaciones modernas, especialmente en sistemas distribuidos y APIs, debido a su capacidad para ser almacenado en el cliente y para ser fácilmente validado sin necesidad de almacenamiento de estado en el servidor.


La seguridad basada en tokens, y específicamente los JSON Web Tokens (JWT), es una forma de autenticación y autorización en aplicaciones web, donde un token seguro es utilizado para verificar la identidad y los permisos de un usuario o cliente. Es común en aplicaciones modernas, especialmente en sistemas distribuidos y APIs, debido a su capacidad para ser almacenado en el cliente y para ser fácilmente validado sin necesidad de almacenamiento de estado en el servidor.

**Qué es un JSON Web Token (JWT)**

Un JWT es un token que contiene datos en formato JSON y que está firmado para garantizar su integridad y autenticidad. Un JWT típico tiene tres partes:

Header (Encabezado): Incluye el tipo de token y el algoritmo de cifrado utilizado.

Payload (Carga útil): Contiene la información o "claims" sobre el usuario o cliente, como su ID, roles, permisos, etc.

Signature (Firma): La firma asegura que el contenido del token no ha sido alterado. Se genera mediante una combinación de un secreto (clave secreta o clave pública/privada en el caso de un algoritmo asimétrico) y el contenido del header y payload.

## Cómo funciona la seguridad basada en tokens (JWT)

Autenticación: El usuario envía sus credenciales (como nombre de usuario y contraseña) al servidor.

Si las credenciales son correctas, el servidor genera un JWT con la información del usuario y lo firma.

El JWT se devuelve al cliente (por ejemplo, a la aplicación web o móvil).

Almacenamiento: El cliente almacena el JWT (comúnmente en el almacenamiento local o en una cookie) y lo incluye en los encabezados HTTP (Authorization: Bearer <token>) de las solicitudes posteriores.

Validación: Cada vez que el cliente realiza una solicitud protegida al servidor, incluye el JWT en el encabezado.

- El servidor recibe el JWT y verifica su validez (firma y expiración).

- Si el token es válido y no ha expirado, el servidor autoriza la solicitud y responde con los datos solicitados.

Renovación o cierre de sesión: Dado que los JWT tienen una expiración, el servidor o el cliente puede manejar la renovación del token (mediante un token de actualización, por ejemplo) o solicitar un nuevo token al iniciar sesión nuevamente.

**Ventajas de la seguridad basada en tokens (JWT)**

Sin estado (stateless): El servidor no necesita almacenar tokens, lo que facilita la escalabilidad.

Flexible: Los JWT pueden ser usados en diferentes servicios o dominios, permitiendo una autenticación centralizada.

JSON como estándar: Al estar en JSON, el JWT es fácilmente parseable y compatible con la mayoría de los lenguajes de programación.

