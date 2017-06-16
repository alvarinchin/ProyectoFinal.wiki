***

### INTRODUCCIÓN

***

La autenticación por Token, es una forma de "securizar" una aplicación manteniéndola en todo momento sin información de estado (o stateless): Dicho "token" será almacenado en el lado del cliente, no habrá tal información de estado.

Las siglas se traducirían como "Json Web Token", y hacen referencia a la utilización de dichos objetos Json para almacenar toda la información necesaria dentro de un contenedor para poder realizar la comprobación de datos, siempre en el lado cliente.

Su funcionamiento se basa principalmente en el siguiente esquema:

   * El usuario se autentica en el Gestor de Competiciones con un par usuario/password.

   * Una vez autenticado, cada petición que haga irá acompañado de un "token" recién generado en las cabeceras. Dicho 
   token tendrá una composición determinada como se explicará más tarde. Este "token" no se almacenará en el lado 
   servidor, si no en el lado cliente de tres maneras posibles: a través de almacenamiento con cookie; Almacenamiento con 
   sesiones; O "localstorage". Para el proyecto hemos elegido el primero.

   * Una vez realizada la petición el "token" es descifrado y atendiendo a la veracidad o existencia de su composición, se 
   redirigirá la aplicación hacia un determinado punto.

***

### EL TOKEN

***

El "token" será el encargado de transportar consigo la información relativa al usuario que permita su navegación por la aplicación o por determinados puntos de ella. Este "token" tendrá una estructura definida, marcada por la existencia de tres partes diferenciadas:

1. _Cabecera o Header_: La cabecera contendrá información sobre el algoritmo de codificación ("alg") del token y el tipo de token ("typ").

2. _Carga útil o Payload_: Llevará consigo toda la información relativa a la creación, contenido, etc. del "token". Se puede parametrizar a través de un gran número de parámetros predefinidos o no. Los más importantes para nosotros por ser los que hemos utilizado, son:

   * _"iat"_: Indica la fecha de creación del "token".

   * _"data"_: Con formato de objeto, añadimos diferentes parámetros identificadores del usuario como su nombre, password 
   o rol, que lo compondrán.

   Existen otros también importantes pero que por mantener una estructura sencilla hemos desestimado, como son:

   * _"iss"_ - Identifica al creador del JWT.

   * _"sub"_ - Identifica la razón de creación del JWT.

   * _"aud"_ - Identifica quién va a recibir el JWT. Etc...

3. _Firma o Signature_: Contendrá los dos otros campos anteriores codificados en base64, junto a una clave secreta que estableceremos.

Por tanto, el aspecto visual de un token, visto lo anterior sería el siguiente, estando cada parte de las anteriores separada de la siguiente por un punto:

`eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpYXQiOjE0OTc1NDE0NDMsImRhdGEiOnsibG9naW4iOiJwZXBlIiwicGFzc3dvcmQiOiJwZXBlIiwicm9sIjoiMiJ9fQ.AKcpMSYMhAtg7pvCO70DBt5lxAfUYZ-eCjQl5iy71Ug`

El almacenamiento del token, como se ha dicho ya, se realizará a nivel local, para mantener la navegación sin estado, de tal manera que toda la información que se necesite viaje insertada en el almacenamiento elegido. Existen tres formas diferenciadas de almacenarlo:

* Almacenamiento Web HTML 5 (HTML 5 Web Storage): Ambos métodos de almacenamiento incluídos en esta categoría, son susceptibles a ataques de [Cross-Side Scripting](https://es.wikipedia.org/wiki/Cross-site_scripting) (XSS), pues cualquier código `Javascript` ejecutándose tendrá acceso al almacenamiento local. Aunque esta vulnerabilidad se ha ido corrigiendo mediante la utilización de `CDNs`o gestores de dependencias, no deja de ser una posible fuente problemática. En caso de utilizar esta vía, se recomienda enviar el token por protocolo `HTTPS`en lugar de `HTTP`. 

   1. _Almacenamiento por sesión_ (sessionstorage): Utiliza el almacenamiento en sesiones de usuario, de manera que, 
   cuando se cierra el navegador, se eliminan los datos que se requieren.

   2. _Almacenamiento local_ (localstorage): Utiliza el almacenamiento Web HTML 5 para almacenar el token. Permite una 
   mayor capacidad de almacenamiento y el acceso por dominio y protocolo.

* Almacenamiento en cliente: Utiliza las cookies para encapsular la información del token y el propio JWT.

   3. _Almacenamiento por cookies._: En principio, elimina la vulnerabilidad anterior, gracias a que imposibilita el 
   acceso `Javascript`mediante la utilización de la `flag` `HttpOnly`. A pesar de que tradicionalmente, las cookies han 
   sido mecanismos de navegación con estado, en la actualidad esto no es necesario, gracias a `Json` y a `JWT`que 
   encapsula todo lo que el servidor necesita en el token, que, a su vez se guarda en la `Cookie`.

   A pesar de todo, este tipo de almacenamiento no está exento de peligro, ya que por sus características es vulnerable a 
   ataques de tipo [Cross-Side Request Forgery](https://es.wikipedia.org/wiki/Cross-site_request_forgery). Básicamente 
   esto se produce al explotar "la confianza" del sevidor que examina la cookie, independientemente de su origen.

   Teniendo en cuenta este hecho, la mayoría de frameworks actuales cuentan con implementaciones que permiten erradicar o 
   impedir este tipo de vulnerabilidades, por ello, resulta más recomendable este método que los anteriores.

***

### IMPLEMENTACIÓN EN EL PROYECTO

***

En el proyecto hemos implementado la seguridad por tokens, usando como base la librería de `Firebase\JWT` que contiene los métodos necesarios para codificar y decodificar el `token`, y basándonos en diferentes clases y sus métodos:

`jwtAuth`:

* _Descripción breve_: Es la clase principal utilizada para codificar o decodificar un token.
* _Autor_: José Manuel Samper.
* _Version_: 1.0.
* _Atributos_: `$key` (private)

Esta clase se ha creado con el objetivo de que funcionase a modo de librería para poder ser accedida desde cualquier otra clase que requiriera la codificación o decodificación de datos en un `token` Jwt. La clase contará con un atributo privado (`$key`), que será la clave necesaria para decodificar el token, y que podremos cambiar desde aquí. Básicamente cuenta con tres métodos:

   1. **Constructor**:
      * _Descripción breve_: Constructor para la clase `jwtAuth`.

      El uso de este constructor es crear una instancia de la clase jwtAuth, y asignarle una clave, a través de su 
      atributo privado `$key`. Dicha clave, por motivos de seguridad, será codificada en base64, pudiendo admitir otras 
      formas de `hash`. La clave será modificada a mano, según necesidad y dicha modificación afectará a la seguridad de 
      toda la aplicación, centralizando, por tanto, su modificación.

      * _Código_:

      `public function __construct() {`

	   `$this->key = base64_encode ( "_clave_" );}`

      
   2. **CodificarToken**:

      * Descripción breve: Permite codificar un token atendiendo a los parámetros del usuario introducido como parámetro.
      * Params: `$usuario` (Bean Usuario).
      * Return: `$jwt` (Datos de usuario encapsulados en `token` `Jwt`).

      Este método permite codificar los datos encapsulados en un objeto del `bean` Usuario, tras haber consultado los 
      mismos en la Base de datos. Solo introduce en el `token`, datos de usuario, password y su rol, así como la fecha de 
      creación del `token`. La cabecera del mismo, será introducida automáticamente. Devolverá una cadena de caracteres 
      con un `token`, incluyendo sus tres partes: `cabecera, payload y firma`.

      * Código: 

      `public function codificarToken($usuario) {`
		
                $key = $this->key;

		`$tok = [`

			"iat" => time (),
	
			"data" => [

				"login" => $usuario->login,

				"password" => $usuario->password,

				"rol" => $usuario->rol]

		`];`

		`$jwt = JWT::encode ( $tok, $key);`

		`return $jwt;}`
      

   3. **DecodificarToken**:

      * Descripción breve: Permite decodificar un `token`, introducido como parámetro.
      * Params: `$jwt` (Cadena de caracteres con formato `token` `Jwt`).
      * Return: (Un `token` `Jwt` con forma de objeto de `PHP`) o `null`

      Este método permite decodificar la cadena de caracteres propia de un `token` `Jwt`, introducida como parámetro. 
      siempre que, al tomar la clave de la instancia del objeto `jwtAuth`, esta coincida con la clave de la `cabecera` 
      de la cadena de caracteres y se trate de un objeto válido. En caso contrario, devolverá `null`.

      * Código: 

     public function decodificarToken($jwt) {
		$key = $this->key;
		
		if (is_object ( JWT::decode ( $jwt, $key, array('HS256')) )) {
			return JWT::decode ( $jwt, $key, array('HS256'));
		} else {
			return null;
		}
	}      

***

Keep it secret. Keep it safe. The signing key should be treated like any other credentials and revealed only to services that absolutely need it.

Do not add sensitive data to the payload. Tokens are signed to protect against manipulation and are easily decoded. Add the bare minimum number of claims to the payload for best performance and security.

Give tokens an expiration. Technically, once a token is signed – it is valid forever – unless the signing key is changed or expiration explicitly set. This could pose potential issues so have a strategy for expiring and/or revoking tokens.

Embrace HTTPS. Do not send tokens over non-HTTPS connections as those requests can be intercepted and tokens compromised.

Consider all of your authorization use cases. Adding a secondary token verification system that ensure tokens were generated from your server, for example, may not be common practice, but may be necessary to meet your requirements.



