
***
### PANORÁMICA GENERAL DEL PRESENTE PROYECTO
***

El proyecto de creación de una herramienta de administración para los campeonatos de gimnasia acrobática en el que nos embarcamos, nace con la idea principal de acercarnos lo máximo posible a la gestión y desarrollo de un proyecto real de software.

Partiendo de ello, trataremos de adaptar metodologías (ágiles) de trabajo y conocimientos adquiridos durante nuestra formación con las ideas y necesidades reales de un cliente potencial. Principalmente, nuestra intención es desarrollarlo con el objetivo de empezar a adaptar nuestra visión y forma de trabajo a lo que nos vamos a encontrar en nuestro futuro laboral. 

Como propósito general del software, nos gustaría indicar que, este desarrollo nace con la intención de proporcionar al usuario final, en este caso los árbitros de competición, jueces y la propia federación, una herramienta para la gestión integral de las acciones llevadas a cabo durante los campeonatos de gimnasia acrobática que tengan lugar, en este caso dentro del ámbito de la Federación Madrileña. Es nuestra intención que gracias a esta herramienta que desarrollamos, se pueda automatizar toda acción que se deba llevar a cabo, facilitándola y haciéndola más amigable para el usuario final.

Teniendo todo ello en cuenta, y con la base formativa que hemos adquirido durante el periodo lectivo, planteamos el proyecto como una Arquitectura de Nivel 3, en la que, los diferentes tipos de usuario existentes, a través de una interfaz gráfica situada en el lado cliente, puedan acceder, pasando por la parte servidora, a los datos alojados en la base de datos correspondiente.

Para ello, la base de datos será creada con la idea de contener toda la información relativa a la administración y gestión de este tipo de campeonatos. Como tal, se le dotará de integridad relacional y coherencia para que el acceso a los datos de la misma pueda ser automatizado y lo más expedito posible. 
 
En ella, se contendrán datos tales como: información de los clubes de la federación; información de las inscripciones realizadas en cada campeonato; información sobre los componentes que han accedido a podio en cada campeonato, etc. Dado que el nivel de sensibilidad de los datos, sin ser muy alto, es netamente privado, trataremos de dotar, tanto en lado cliente como en lado servidor de los medios para restringir el acceso a los mismos desde elementos externos que escapen a nuestro control, así como de crear diferentes perfiles, que permitan diferenciar el acceso de distintos usuarios. 

Los diferentes actores:

-	Pantalla: Es la parte que se va a proyectar y sirve de marcador que visualice las puntuaciones de los participantes en la competición. Pretendemos que alterne la vista entre la pantalla de puntuaciones propiamente dicha y el “streaming”.

-	Enlace: Es la persona designada por los clubes para estar con los competidores. Tendrán acceso a las puntuaciones y éste estará limitado por contraseña que se generará con cada inscripción.

-	Juez de Mesa: Es el encargado de toda la gestión de la aplicación en el momento de la competición. Tiene acceso al registro de campeonatos, inscripciones, pódiums, rotaciones y deportistas.

-	Administrador: Es el súper-usuario de la aplicación. Tiene acceso a todos los formularios y registros, aunque el acceso al contenido dentro del campeonato es meramente simbólico, por si hubiera alguna incidencia que solucionar en un momento puntual.

Por su parte, la interfaz del usuario se desarrollará con la idea de ser lo más sencilla y accesible posible para el usuario, pero dotándola de personalidad propia y un aspecto cuidado y atrayente. Para ello nos serviremos de las siguientes tecnologías:

Más allá del lado cliente, trataremos de dotar a la parte servidora de entidad suficiente para conseguir facilitar la conexión y visualización de los datos que queden alojados en la base de datos. Como hemos visto en las actividades que hemos venido desarrollando, siguiendo el patrón MVC (Modelo, Vista, Controlador), que creemos se adapta fielmente a la naturaleza de nuestro proyecto, el servidor actúa y actuará como elemento de enlace entre dichos datos y su visualización en la parte cliente, anteriormente mencionada. Para conseguir estos propósitos, utilizaremos las siguientes tecnologías:
    
Nos gustaría incluir dentro del desarrollo temas tales como: la carga automática de datos de clubes y participantes; la formalización de inscripciones de las participantes; la gestión de las puntuaciones de las participantes así como su visualización; la conformidad de los podios de cada categoría; Así como aquellas funcionalidades solicitadas por el cliente potencial, llegado el caso.

También es nuestra intención añadir un servicio de “streaming”, utilizando alguna de las tecnologías o plataformas ya disponibles en Internet, con el objetivo de profesionalizar la aplicación, si bien no es nuestra prioridad.
