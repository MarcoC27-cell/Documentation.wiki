# **1. GET:**


**Descripción:** El método GET se utiliza para solicitar datos del servidor. El servidor devuelve los datos solicitados (como una página web, un archivo o una imagen).


**Cuándo usarlo:** Cuando deseas obtener datos de un recurso específico sin modificarlo.


**Ejemplo:** Solicitar el perfil de un usuario o una página HTML.


**Características:**
Los parámetros de la solicitud suelen enviarse en la URL.
Es idempotente, lo que significa que varias solicitudes iguales no deberían cambiar el estado del servidor.


#  2. POST:


**Descripción:** El método POST se usa para enviar datos al servidor, generalmente para crear un nuevo recurso. Los datos se envían en el cuerpo de la solicitud.


**Cuándo usarlo:** Cuando quieres enviar información al servidor, como cuando un usuario rellena un formulario.


**Ejemplo:** Crear un nuevo registro de usuario en una base de datos o enviar un comentario.


**Características:**
No es idempotente, lo que significa que múltiples solicitudes pueden generar múltiples recursos o acciones.


# 3. PUT:


**Descripción:** El método PUT se utiliza para actualizar o reemplazar un recurso existente en el servidor. Si el recurso no existe, en muchos casos lo crea.


**Cuándo usarlo:** Cuando quieres actualizar completamente un recurso existente.


**Ejemplo:** Actualizar toda la información de un perfil de usuario.


**Características:**
Es idempotente, lo que significa que realizar la misma solicitud varias veces producirá el mismo resultado (el recurso siempre tendrá el mismo estado).


# 4. DELETE:
**Descripción:** El método DELETE se usa para eliminar un recurso del servidor.


**Cuándo usarlo:** Cuando necesitas eliminar un recurso, como borrar un archivo o eliminar un registro en la base de datos.


**Ejemplo:** Eliminar una cuenta de usuario.


**Características:**
Es idempotente; si envías múltiples solicitudes para eliminar un recurso, solo la primera tendrá efecto, las siguientes no tendrán impacto porque el recurso ya no existirá.


# 5. PATCH:


**Descripción:** El método PATCH se utiliza para actualizar parcialmente un recurso existente. Solo cambia los atributos especificados en la solicitud, sin reemplazar todo el recurso.


**Cuándo usarlo:** Cuando solo necesitas modificar parte de un recurso sin reemplazarlo por completo.


**Ejemplo:** Actualizar solo la dirección de un usuario en su perfil.


**Características:**
Puede o no ser idempotente, dependiendo de cómo se implementa en el servidor, pero normalmente se considera idempotente cuando se aplica correctamente.


# 6. HEADER:


**Descripción:** Un Header (encabezado) HTTP es un componente de las solicitudes y respuestas HTTP que contiene información adicional sobre la transacción. Los encabezados se usan para transmitir metadatos como el tipo de contenido, el formato de datos, autenticación, entre otros.


**Cuándo usarlo:** Se usa en todas las solicitudes y respuestas HTTP para intercambiar información adicional sobre los datos o la sesión.


**Ejemplo:**


_**Content-Type: application/json:**_ Indica que el cuerpo de la solicitud o respuesta está en formato JSON.


_**Authorization: Bearer <token>:**_ Encabezado para autenticar una solicitud con un token.


**Tipos de encabezados:**


**Encabezados de solicitud:** Información enviada por el cliente al servidor (por ejemplo, tipo de contenido, autenticación).


**Encabezados de respuesta:** Información que el servidor envía al cliente (por ejemplo, el estado de la solicitud, tipo de datos devueltos).


**Encabezados generales:** Información que aplica tanto a solicitudes como a respuestas (por ejemplo, control de caché).