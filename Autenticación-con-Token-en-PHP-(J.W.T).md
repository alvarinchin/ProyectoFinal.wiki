***

### INTRODUCCIÓN

***

La autenticación por `token`, es una forma de "securizar" una aplicación manteniéndola en todo momento sin información de estado (o "stateless"): Dicho `token` será almacenado en el lado del cliente, evitando el mantenimiento de datos sensibles en el servidor.

Las siglas se traducirían como "Json Web Token", y hacen referencia a la utilización de dichos objetos `Json` para almacenar toda la información necesaria dentro de un contenedor para poder realizar la comprobación de los mismos, siempre en el lado cliente.

Su funcionamiento se basa principalmente en el siguiente esquema:

   * El usuario se autentica en el Gestor de Competiciones con un par usuario/"password".

   * Una vez autenticado, cada petición que haga irá acompañado de un `token` recién generado en las cabeceras (Éste 
   tendrá una composición determinada como se explicará más tarde). No se almacenará en el lado 
   servidor, si no en el lado cliente de tres maneras posibles: a través de almacenamiento con `Cookie`; Almacenamiento 
   con `Sesión`; O `localstorage`. (Para el proyecto hemos elegido el primero)

   * Una vez realizada la petición, el `token` es descifrado y atendiendo a la veracidad o existencia de su composición, 
   se redirigirá la aplicación hacia un determinado punto.

***

### EL TOKEN

***

El `token` será el encargado de transportar consigo la información relativa al usuario, que permita su navegación por la aplicación o por determinados puntos de ella. Este `token` tendrá una estructura definida, marcada por la existencia de tres partes diferenciadas:

1. _Cabecera o `Header`_: La cabecera contendrá información sobre el algoritmo de codificación (`alg`) del `token` y el tipo de `token` (`typ`).

2. _Carga útil o `Payload`_: Llevará consigo toda la información relativa a la creación, contenido, etc. del `token`. Se puede parametrizar a través de un gran número de atributos predefinidos o no (`claims`). Los más importantes para nosotros por ser los que hemos utilizado, son:

   * `iat`: Indica la fecha de creación del `token`.

   * `data`: Con formato de objeto, añadimos diferentes parámetros identificadores del usuario como su nombre, password 
   o rol, que lo compondrán.

   Existen otros también importantes pero que por mantener una estructura sencilla hemos desestimado, como son:

   * `iss` - Identifica al creador del `Jwt`.

   * `sub` - Identifica la razón de creación del `Jwt`.

   * `aud` - Identifica quién va a recibir el `Jwt`. Etc...

3. _Firma o `Signature`_: Contendrá los dos otros campos anteriores codificados en `base64`, junto a una clave secreta que estableceremos.

Por todo ello, el aspecto visual de un `token`, estando cada parte de las anteriores separada de la siguiente por un punto, sería:

`eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpYXQiOjE0OTc1NDE0NDMsImRhdGEiOnsibG9naW4iOiJwZXBlIiwicGFzc3dvcmQiOiJwZXBlIiwicm9sIjoiMiJ9fQ.AKcpMSYMhAtg7pvCO70DBt5lxAfUYZ-eCjQl5iy71Ug`

El almacenamiento del `token`, como se ha dicho ya, se realizará a nivel cliente, para mantener la navegación sin estado, de tal manera que toda la información que se necesite viaje insertada en el almacenamiento elegido. Existen tres formas diferenciadas de almacenarlo:

* `Almacenamiento Web HTML 5` (`HTML 5 Web Storage`): Ambos métodos de almacenamiento incluidos en esta categoría, son susceptibles a ataques de [Cross-Side Scripting](https://es.wikipedia.org/wiki/Cross-site_scripting) (XSS), pues cualquier código `Javascript` ejecutándose tendrá acceso al almacenamiento local. Aunque esta vulnerabilidad se ha ido corrigiendo mediante la utilización de `CDNs`o gestores de dependencias, no deja de ser una posible fuente problemática. En caso de utilizar esta vía, se recomienda enviar el `token` por protocolo `HTTPS`en lugar de `HTTP`. 

   1. _Almacenamiento por `sesión`_ (`sessionstorage`): Utiliza el almacenamiento en sesiones de usuario, de manera que, 
   cuando se cierra el navegador, se eliminan los datos que se requieren.

   2. _Almacenamiento `local`_ (`localstorage`): Utiliza el `almacenamiento Web HTML 5` para almacenar el `token`. Permite 
   una mayor capacidad de almacenamiento y el acceso por dominio y protocolo.

* Almacenamiento en cliente: Utiliza las `Cookies` para encapsular la información del `token` y el propio `Jwt`.

   3. _Almacenamiento por `Cookies`._: En principio, elimina la vulnerabilidad anterior, gracias a que imposibilita el 
   acceso `Javascript`mediante la utilización de la `flag` `HttpOnly`. A pesar de que tradicionalmente, las `Cookies` han 
   sido mecanismos de navegación con estado, en la actualidad esto no es necesario, gracias a `Json` y a `JWT`que 
   encapsula todo lo que el servidor necesita en el token, que, a su vez se guarda en la `Cookie`.

   A pesar de todo, este tipo de almacenamiento no está exento de peligro, ya que por sus características es vulnerable a 
   ataques de tipo [Cross-Side Request Forgery](https://es.wikipedia.org/wiki/Cross-site_request_forgery). Básicamente 
   esto se produce al explotar "la confianza" del sevidor que examina la `Cookie`, independientemente de su origen.

   Teniendo en cuenta este hecho, la mayoría de frameworks actuales cuentan con implementaciones que permiten erradicar o 
   impedir este tipo de vulnerabilidades, por ello, resulta más recomendable este método que los anteriores.

***

### IMPLEMENTACIÓN EN EL PROYECTO

***

En el proyecto hemos implementado la seguridad por `tokens`, usando como base la librería de `Firebase\JWT` que contiene los métodos necesarios para codificar y decodificar el `token`, y basándonos en diferentes clases y sus métodos creados por nosotros. Concretamente, serán utilizados, tanto en el `login`, como en cada uno de los `controllers` y métodos de los mismos, dentro de la aplicación. Concretamente, dichas clases son:

`jwtAuth`:

* _Descripción breve_: Es la clase principal utilizada para codificar o decodificar un `token`.

* _Autor_: José Manuel Samper.

* _Version_: 1.0.

* _Atributos_: `$key` (private)

Esta clase se ha creado con el objetivo de que funcionase a modo de librería para poder ser accedida desde cualquier otra clase que requiriera la codificación o decodificación de datos en un `token` Jwt. La clase contará con un atributo privado (`$key`), que será la clave necesaria para decodificar el `token`, y que podremos cambiar desde aquí. Básicamente cuenta con tres métodos:

   1. **Constructor**:
      * _Descripción breve_: Constructor para la clase `jwtAuth`.

      El uso de este constructor es crear una instancia de la clase `jwtAuth`, y asignarle una clave, a través de su 
      atributo privado `$key`. Dicha clave, por motivos de seguridad, será codificada en `base64`, pudiendo admitir otras 
      formas de `hash`. La clave será modificada a mano, según necesidad y dicha modificación afectará a la seguridad de 
      toda la aplicación, centralizando, por tanto, su modificación.

      * _Código_:

      `public function __construct() {`

	   `$this->key = base64_encode ( "_clave_" );}`

      
   2. **CodificarToken**:

      * Descripción breve: Permite codificar un `token` atendiendo a los campos del usuario introducido como 
      parámetro.

      * Params: `$usuario` (`Bean` Usuario).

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

`jwtController`:

* _Descripción breve_: Es la clase controller utilizada para realizar la redirección, en caso de existir el `token`.

* _Autor_: José Manuel Samper.

* _Version_: 1.0.

* _Atributos_: `$cookie` (private); `$datos`(private), `$rol`(private), `$zona` (private), `$raiz` (private), `$granted` (private).

Esta clase se ha creado con el objetivo de extender la clase `CI_Controller`, propia del "framework" `Code Igniter`, añadiéndole la funcionalidad de evaluar los datos y comprobar la existencia de la `Cookie`que contenga el `token`. Básicamente cuenta con cuatro métodos:

   1. **Constructor**:
      * _Descripción breve_: Constructor para la clase `jwtController`.

      El uso de este constructor es crear una instancia de la clase jwtController, y preparar los diferentes parámetros 
      relacionados con los datos del usuario o el otorgamiento de permisos al mismo. En el constructor, se examinará la 
      existencia de la `Cookie` predefinida y en caso de existir, se otorgarán los permisos de base y se le atribuirá un 
      rol, para realizar las acciones que estime necesarias o relanzarlo a la siguiente vista que estime.

      * _Código_:

     ` public function __construct(){

		parent::__construct ();

		$this->cookie = isset($_COOKIE['tkn'])?$_COOKIE['tkn']:null;

		$this->datos = '';

		$this->ruta = '';

	        $this->raiz = '';

		$this->rol = $this->comprobarCookie($this->cookie);

		if (isset($this->cookie)){

			$this->granted = true;

		}

		else {

			$this->granted = false;

		}

	}

      
   2. **comprobarCookie**:

      * Descripción breve: Comprueba los datos del usuario, encapsulados en la cookie insertada como parámetro y devuelve 
        un valor en función de su existencia o veracidad.

      * Params: `$cookie` (`Cookie` contenedora de cadena de caracteres en formato `Jwt`).

      * Return: `$rol` ó -1 (El rol del usuario o un código de error).

      Este método permite comprobar los diferentes parámetros de la carga útil de la cadena de caracteres de `Jwt`. Para 
      ello extrae el login y lanza, a través del `model`correspondiente una petición a la base de datos para recuperar un 
      usuario único con tal login. En caso afirmativo, comprobará que coincida a su vez el "password", y en tal caso 
      devolverá el rol del mismo para relanzar a la siguiente vista. En caso negativo, devolverá un código de error, que 
      redirigirá a una vista de error también.

      * Código: 

      `public function comprobarCookie($cookie){`
		
		`if (isset($cookie)){`
			
			$obj = $this->jwtauth->decodificarToken ( $cookie );

			$login = $obj->data->login;

			$password = password_hash ( $obj->data->password, PASSWORD_BCRYPT );

			$rol = $obj->data->rol;
			
			$this->load->model ( 'login_model' );

			$usuario = $this->login_model->getUsuarioPorLogin ( $login );

		}
		
		`if (! empty ( $usuario ) && password_verify ( $usuario->password, $password )) {`
			
			return $rol;
			
		} else {
			
			return -1;
		`}}`

   3. **redirigeTrasCheck**:

      * Descripción breve: Evalúa el atributo `$rol` de la clase y efectúa la redirección a dónde corresponda.

      * Params: `$datos` (Conjunto de datos a trasladar a la vista a la que se dirige); $rutaJuez (Vista a cargar en caso 
      de rol 2); $rutaAdmin (Vista a cargar en caso de rol 3); $rutaAdmin (Vista a cargar en caso de rol 1).     

      Permite, en función del atributo `$rol`, previamente checkeado y relleno con otros métodos de la clase, realizar una 
      redirección a la vista que corresponda, según este parámetro. En caso de comprobar el atributo y arrojar un valor 
      entre 1-3, redirigirá a la página correspondiente, cargando el `template`adecuado al rol del usuario. Un código de
      de error -1, devolverá a una vista de error.

      * Código: 
      
      `public function redirigeTrasCheck($datos = '', $rutaJuez, $rutaAdmin, $rutaEnlace){`
		
		`$this->zona= '';`

		`if ($this->rol==-1){`

			$this->datos = [];

			$this->datos ['mensaje'] = 'Login y contraseña necesarios. Redirigiendo';

			$this->datos ['destino'] = 'Pantalla de Login';

			$this->zona = 'errors/errorLogin';

			$this->rol='';

		`}`

		`else if ($this->rol ==1){`

			$this->zona = "enlace/".$rutaEnlace;

		`}`

		`else if ($this->rol == 2) {`

			$this->zona = "juez/".$rutaJuez;

		`}`

		`else if ($this->rol == 3) {`

			$this->zona = "administracion/".$rutaAdmin;

		`}`
               
		`$this->template->cargarVista ( $this->zona, $this->datos, $this->rol );}`
	
   4. **consultarPermisosAdmin**:

      * Descripción breve: Comprueba el atributo `$granted`de la clase `jwtController` y otorga la posibilidad de realizar 
      las acciones del controller en caso de comprobación positiva, con un rol de Administrador.
      
      * Return: `true` o redirige a `vista` de error.

      Este método comprueba el atributo `$granted`y el `$rol` de la instancia de `JwtController`. Si el usuario posee 
      permisos, es decir `$granted` es `true` y el rol es igual a 3, permitirá la ejecución. De ser un rol diferente (2 ó 
      1), redirigirá al inicio de cada usuario y no permitirá acceder a la acción. En caso de que no se cumpla ningún 
      requisito, significará que no se haya autenticado el usuario y redirigirá al "login".

      * Código:

       `public function consultarPermisosAdmin (){
		
		if ($this->granted && $this->rol==3){

			return true;

		}

		else if ($this->granted && ($this->rol==1 || $this->rol==2)){

			$zona = 'errors/errorPermiso';

			$datos['mensaje'] = 'Permisos incorrectos. Redirigiendo';

			$datos['destino'] = 'Inicio';

			$this->template->cargarVista ($zona, $datos, $this->rol);

		}

		else {

			$datos ['mensaje'] = 'Necesario usuario y contraseña. Redirigiendo';

			$datos ['destino'] = 'Pantalla de Login';

			$zona = 'errors/errorLogin';

			$this->template->cargarVista ($zona, $datos);

		}}`

   5. **consultarPermisosJuez**:

      * Descripción breve: Comprueba el atributo `$granted`de la clase `jwtController` y otorga la posibilidad de realizar 
      las acciones del controller en caso de comprobación positiva, con un rol de Juez.

      * See: **consultarPermisosAdmin**.
     
      * Return: `true` o redirige a `vista` de error.

      * Código: 

     ` public function consultarPermisosJuez (){`
		
		`if ($this->granted && $this->rol==2){`

			`return true;`

		`}`

		`else if ($this->granted && ($this->rol==1 || $this->rol==3)){`

			`$zona = 'errors/errorPermiso';`

			`$datos['mensaje'] = 'Permisos incorrectos. Redirigiendo';`

			`$datos['destino'] = 'Inicio';`

			`$this->template->cargarVista ($zona, $datos, $this->rol);`

		`}`

		`else {`

			`$datos ['mensaje'] = 'Login y Contraseña necesarios. Redirigiendo';`

			`$datos ['destino'] = '';`

			`$zona = 'errors/errorLogin';`

			`$this->template->cargarVista ($zona, $datos);`

		`}}`

5. **consultarPermisosListar**:

      * Descripción breve: Comprueba el atributo `$granted`de la clase `jwtController` y otorga la posibilidad de realizar 
      la acción del controller correspondiente a listar en caso de comprobación positiva, con un rol de Juez o 
      Administrador.

      * See: **consultarPermisosAdmin**.
     
      * Return: `true` o redirige a `vista` de error.

      * Código: 

      `public function consultarListar (){`
		
		`if ($this->granted && ($this->rol==2 || $this->rol==3)){`

			`return true;`

		`}		`

		`else if ($this->rol ==1 ){`

			`$zona = 'errors/errorPermiso';`

			`$datos['mensaje'] = 'Permisos insuficientes. Redirigiendo';`

			`$datos['destino'] = 'Inicio';`

			`$this->template->cargarVista ($zona, $datos, $this->rol);`

		`}`

		`else {`

			`$datos ['mensaje'] = 'Login y Contraseña necesarios. Redirigiendo';`

			`$datos ['destino'] = '';`

			`$zona = 'errors/errorLogin';`

			`$this->template->cargarVista ($zona, $datos);`

		`}}`
     
***
