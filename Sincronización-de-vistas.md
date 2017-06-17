A la hora de desarrollar la pantalla de puntuaciones, esta debía mantenerse siempre actualizada con los últimos datos subidos a la base de datos, para ello la mejor opción era un Websocket.

Un websocket es una conexión entre el controller y la vista que se mantiene siempre abierta y es bidireccional. Esto quiere decir que a diferencia de un modelo http normal donde el cliente hace una petición y el servidor response, con un websocket el servidor también puede mandar de manera autónoma una respuesta sin necesidad de petición previa. En esencia un websocket es una llamada http que no muere nunca.

Al intentar implementarlo nos vimos con varios problemas:
1-Para tener este websocket es preciso levantar un servidor específico para esta finalidad y no todos los servicios de host permiten acceso a la pantalla de comandos del servidor.
2-La compatibilidad con CodeIgniter es muy mala. CI utiliza un sistema propio de clases y herencias para montar el routing de la aplicación y para levantar la mayor parte de los websockets teníamos que crear clases que heredaban de unas específicas.

viendo estos dos grandes problemas decidimos crear un sistema que emule este servicio, de esta manera mediante Jquery y angular emulamos un servicio de websocket salvando los problemas que encontramos. 