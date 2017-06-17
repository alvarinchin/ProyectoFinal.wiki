A la hora de desarrollar la aplicación utilizamos varios patrones de diseño que nos facilitaron mucho el código y mantuvieron la aplicación eficiente.

### MVC
Modelo-vista-controlador
El patrón mas común a la hora de desarrollar una aplicación, este separa la vista (HTML) del controlador ( PHP ) y el modelo ( MySql ). Permite un desarrollo más limpio y cómodo, evita muchos problemas de seguridad y además a la hora de trabajar se puede separar el trabajo más fácilmente que si estuviera mezclado el código. 

### Patrón adaptador

Una vez empezamos a desarrollar los CRUD de la mayor parte de los elementos de la aplicación vimos que nos repetiamos muchas veces y que en esencia el acceso a base de datos de la mayor parte de las entidades era identico salvo por el nombre de los campos. Para evitar mucho de ese trábajo posterior creamos una clase que servía para funcionar con cualquiera de los beans de la aplicación. A pesar de esto para algunos de los beans tuvimos que crear un model propio ya que la recuperación de datos era un poco distinta y requería una consulta y filtrado de datos específico. pese a todo al final usamos el "adaptador_model" para casi todos los accesos a base de datos.