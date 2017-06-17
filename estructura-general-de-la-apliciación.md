## Front End

La estructura de las vistas de la aplicación se basa en la tecnología de AngularJs, permitiendo tener dentro de cada página una aplicación que conecta mediante servicios REST para la realizar todas las acciones de un CRUD.

### Estructura de Angular JS:

Angular Js es un framework de desarrollo que se aplica sobre JavaScript, la principal ventaja frente a usar javascript puro es la inclusión de metodos y servicios que facilitan el acceso a datos como AJAX, intervals, etc.

Las aplicaciones de AngularJs, tienen una estructura de MVC, esto quiere decir que cada página de html que hay en este proyecto es en si mismo una aplicación funcional completa, solo requiere una fuente de datos y esto viene dado por la aplicación REST.

### otras tecnologías del Front End:

Jquery -> Nos permite tener un fácil acceso al DOM y usar recursos como los de JqueryUI que añaden funcionalidades.

BootStrap -> Este framework para html nos permite tener una aplicación funcional y visualmente atractiva de manera rápida y además añade la compatibilidad con otros formatos como puede ser Smartphone haciendo todo el contenido responsive.



## Back End

Toda la aplicación está desarrollada en PHP. Elegimos esta tecnología por ser muy cómoda y rápida, además con las tecnologías que aplicamos sobe esta el desarrollo se pudo hacer en menos tiempo y de manera más profesional.

Sobre PHP usamos Codeiginter, un framework de MVC muy sencillo pero potente, este permite el uso de helpers que facilitan el trabajo enormemente y la inclusión de librerias de terceros para añadir nuevas funcionalidad, estas mediante la configuración se cargan automaticamente permitiendo que esten accesibles sin necesidad de importarlas manualmente.

### Librerias externas:

Template -> Una pequeña librería que editamos para poder tener un servicio de templating, pudiendo crear las páginas web por un lado en pequeños trozos y poder separar entre los diferentes roles que tenemos.


JWT -> JSON web token, como nuestra aplicación iba a conformarse por servicios web necesitábamos una manera de validar el acceso a estos, la mejor manera y más cómoda es el uso de JWT, que codifica en una cadena de texto en tres partes los datos que nosotros le pasemos, en nuestro caso el usuario con el que estamos logueados, y así mantener el menor numero de datos en sesión evitando posibles ataques de XSS(cross site script).

JSON -> Los servicios REST que levantamos funcionan con tecnología JSON, esto permite un rápido intercambio de información ya que son texto plano, pero junto a angularJS tienen funcionalidades para recorrerlos y mostrarlos en pantalal muy potentes.

Persistencia de objetos -> Para facilitar el acceso a los datos y mejorar la seguridad de la aplicación usamos RedBeans php, un framework para trabajar con acceso a base de datos, un ORM, es cómodo, sencillo y no es necesario crear entidades como clases.

Librerías personalizadas -> Durante el desarrollo y con la finalidad de que el código sea más claro y evitar repetirnos sacamos varios métodos útiles a una librería externa.

### Servicios REST

La idea de la aplicación es que sea los más escalable posible, esto lo conseguimos convirtiendo la aplicación en un servicio REST, esto es, en esencia, separar al máximo el front del back. En nuestro caso pese a estar bastante separado podríamos haber estructurado la aplicación aun más ajena una de otra, haciendo que Front y back no compartieran Framework como hacen ahora. Gracias a angular JS podríamos tener esta aplicación sin apenas cambiar nada de esta, pero preferimos usar las facilidades que nos brindaba php a la hora de trabajar con páginas web y el sistema de templating que teniamos y editamos. En cualquier caso si por ejemplo esta aplicación se quisiera llevar a una app movil, es desarrollo sería mucho más fácil, ya que solo habría que desarrollar la parte visual de la aplicación y usar las URs de las que ya disponemos para realizar las acciones CRUD.


