**# SATUS CODE **


Códigos de estado HTTP:


Los códigos de estado HTTP son cruciales en la respuesta, ya que indican el resultado de la solicitud. Se dividen en cinco categorías:


**1xx: Informativo (provisional):**


100 Continue: El servidor ha recibido los encabezados y el cliente puede proceder con el cuerpo de la solicitud.


101 Switching Protocols: El servidor está cambiando a un protocolo diferente solicitado por el cliente.


**2xx: Éxito:**

200 OK: La solicitud ha sido exitosa.


201 Created: El recurso ha sido creado exitosamente.


202 Accepted: La solicitud ha sido aceptada para procesamiento, pero no se ha completado.


204 No Content: La solicitud fue exitosa, pero no hay contenido para devolver (como una respuesta después de una operación DELETE).


**3xx: Redirección:**


301 Moved Permanently: El recurso se ha movido permanentemente a una nueva URL.


302 Found: El recurso ha sido temporalmente movido a una nueva URL.


304 Not Modified: El recurso no ha sido modificado desde la última solicitud, por lo que el cliente puede usar la copia en caché.


**4xx: Error del cliente:**



400 Bad Request: La solicitud no se pudo entender debido a una sintaxis incorrecta.


401 Unauthorized: La autenticación es necesaria para acceder al recurso.


403 Forbidden: El cliente no tiene permisos para acceder al recurso.


404 Not Found: El recurso solicitado no se encuentra en el servidor.


**5xx: Error del servidor:**


500 Internal Server Error: El servidor encontró un error y no pudo completar la solicitud.


502 Bad Gateway: El servidor, actuando como un proxy o gateway, recibió una respuesta inválida del servidor al que intentaba conectarse.


503 Service Unavailable: El servidor no está disponible temporalmente, generalmente debido a mantenimiento o sobrecarga.