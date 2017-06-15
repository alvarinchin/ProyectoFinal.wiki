### INTRODUCCIÓN

La autenticación por Token, es una forma de "securizar" una aplicación manteniéndola en todo momento sin información de estado (o stateless): Dicho "token" será almacenado en el lado del cliente, no habrá tal información de estado.

Las sigLas se traducirían como "Json Web Token", y hacen referencia a la utilización de dichos objetos Json para almacenar toda la información necesaria dentro de un contenedor para poder realizar la comprobación de datos, siempre en el lado cliente.

Su funcionamiento se basa principalmente en el siguiente esquema:

* El usuario se autentica en el Gestor de Competiciones con un par usuario/password.

* Una vez autenticado, cada petición que haga irá acompañado de un "token" recién generado en las cabeceras. Dicho token tendrá una composición determinada como se explicará más tarde. Este "token" no se almacenará en el lado servidor, si no en el lado cliente de tres maneras posibles: a través de almacenamiento con cookie; Almacenamiento con sesiones; O "localstorage". Para el proyecto hemos elegido el primero.

* Una vez realizada la petición el "token" es descifrado y atendiendo a la veracidad o existencia de su composición, se redirigirá la aplicación hacia un determinado punto.

### EL TOKEN

El "token" será el encargado de transportar consigo la información relativa al usuario que permita su navegación por la aplicación o por determinados puntos de ella. Este "token" tendrá una estructura definida, marcada por la existencia de tres partes diferenciadas:

1. Cabecera o Header: La cabecera contendrá información sobre el algoritmo de codificación ("alg") del token y el tipo de token ("typ").

2. Carga útil o Payload: Llevará consigo toda la información relativa a la creación, contenido, etc. del "token". Se puede parametrizar a través de un gran número de parámetros predefinidos o no. Los más importantes para nosotros por ser los que hemos utilizado, son:

* "iat": Indica la fecha de creación del "token".

* "data": Con formato de objeto, añadimos diferentes parámetros identificadores del usuario como su nombre, password o rol, que lo compondrán.

Existen otros también importantes pero que por mantener una estructura sencilla hemos desestimado, como son:

* "iss" - Identifica al creador del JWT.

* "sub" - Identifica la razón de creación del JWT.

* "aud" - Identifica quién va a recibir el JWT. Etc...

3. Firma o Signature: Contendrá los dos otros campos anteriores codificados en base64, junto a una clave secreta que estableceremos.

Por tanto, el aspecto visual de un token, visto lo anterior sería el siguiente, estando cada parte de las anteriores separada de la siguiente por un punto:

`eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpYXQiOjE0OTc1NDE0NDMsImRhdGEiOnsibG9naW4iOiJwZXBlIiwicGFzc3dvcmQiOiJwZXBlIiwicm9sIjoiMiJ9fQ.AKcpMSYMhAtg7pvCO70DBt5lxAfUYZ-eCjQl5iy71Ug`

### IMPLEMENTACIÓN EN EL PROYECTO





