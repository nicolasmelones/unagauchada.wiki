# Entrega 1

Integrantes del Grupo: Lattaro Guido, Fernandez Juan Ignacio, Melones Nicolás

Grupo: 19

[SRS](https://drive.google.com/file/d/0By8CAL6UpX3CNGpKb3hxejdvc0U/view?usp=sharing)
 
[Entrevista](https://drive.google.com/file/d/0By8CAL6UpX3CS1J2SmFxcHVkZE0/view?usp=sharing)

# Entrega 2

[DER](https://drive.google.com/open?id=0Bz5mktZewsioV0FTbklvUUVJN3c)

# Entrega 3

[PGP](https://drive.google.com/file/d/0By8CAL6UpX3CZ3l1MlZEMzhzOGc/view?usp=sharing)

[Riesgos](https://drive.google.com/open?id=0Bz5mktZewsiobzMzYm1iVzVxTmc)

# Documentación

Scrum Master: Nicolás Melones

## 19/05/2017 
Se comenzó a utilizar el framework CodeIgniter. Se presentaron problemas de comprensión debido al desconocimiento de la arquitectura MVC y la utilización del framework. Se buscó información sobre la arquitectura MVC y se miraron tutoriales y se buscó información sobro como funciona este framework.

## 20/05/2017
Se realizó un formulario de prueba de lo que sería el formulario para registrarse como usuario, y la creación de la consulta que inserta el nuevo usuario en la base de datos. Se comprendieron algunos aspectos del funcionamiento de la arquitectura MVC y como sus componentes (modelo, vista, controlador) interactúan entre si.

## 21/05/2017
Se probaron validaciones de campo obligatorio en algunos campos del formulario de registrarse como usuario.

## 22/05/2017
Se realizaron las validaciones de campo obligatorio en el formulario de registro de usuario. Se presentó un problema al momento de validar un select que aun no se resolvió. Se realizó el formulario de inicio de sesión con las validaciones de campo obligatorio. Aún faltan las validaciones de expresiones regulares.

## 27/05/17
Se realizaron las validaciones faltantes para los formularios de registro y de iniciar sesión. También para el formulario de registro se valida que no exista el email en la base de datos.
Se realizó la historia "Cerrar sesión".
Se realizó el listado de gauchadas en la página de inicio. Se presentaron problemas al momento de traer los datos desde la base de datos.El problema residía en el pasaje de información entre los componentes modelo, vista, controlador. Estos fueron resueltos, faltando resolver solamente el proceso de mostrar las imágenes.
También se realizo la pagina para mostrar una gauchada seleccionada. En este caso también se presentaron problemas al momento de traer los datos de la base de datos. Estos fueron resueltos.
Aún surgen algunos problemas debido al poco tiempo de utilización de esta arquitectura.
Aún falta comenzar el desarrollo de las historias de usuario "Comprar créditos", "Pedir favor".
Se comenzó a desarrollar el estilo de la página.

## 29/05/17
Se realizo la historia de usuario "Comprar Crédito". Se creó el formulario y se hicieron las validaciones necesarias. Se presentaron algunos problemas con la sintaxis que utiliza el framework para las consultas a la base de datos. Estos problemas se resolvieron. También se estableció como tarjeta valida un número mayor a 5555555555555555 y tarjeta invalida un número menor a este, para en la demo poder mostrar los distintos casos.
Se modificó la forma de mostrar los mensajes de error y mensajes de acciones correctas. También se desarrolló un estilo para estos mensajes.
Se realizó el auto completado de los campos de los formularios en el caso de que algún campo del formulario sea completado erróneamente o no sea completado.

## 31/05/2017
Se realizó el formulario para la historia de usuario "Alta de gauchada". Se presentaron problemas al momento de mostrar las imágenes que están guardadas en la base de datos.

## 01/06/2017
Se realizaron las validaciones con javascript. Se realizo la función para cargar la imagen en el formulario para subir un pedido de gauchada. Se realizaron también los mensajes de error. Se solucionó el problema para mostrar imágenes de la base de datos y surgió un problema al cargar las imágenes en la base de datos que fue solucionado.

## 02/06/2017
Se configuró el orden de las gauchadas para que en la pagina de inicio aparezca la ultima gauchada publicada en el tope de la lista y también se dispuso que las gauchadas con fecha limite anterior al día de la fecha no aparezcan en la lista.
Ademas se bloqueó el boton de responder en la pagina de ver una gauchada, cuando se accede a una gauchada vencida a través de la url, ya que en la lista no aparecen.

---------------------------------------------------------------------------------------------------------------------------

Scrum Master: Juan Ignacio Fernández.

## 13/06/2017
Habiendo ya asignado las HU para la segunda demo, iniciamos el desarrollo. En este primer día se completaron tres funcionalidades, "Buscar gauchada por palabras", "Buscar gauchada por ciudad" y "Ver perfil", para las cuales se añadieron funciones a la barra/menú principal del sistema y una secundaria de búsqueda en el index, y una vista nueva para los perfiles con permisos distintos cuando el perfil es el propio o ajeno, aunque aún no completa debido a la dependencia con funcionalidades futuras.

## 20/06/2017
Iniciamos las historias "Editar perfil", "Editar gauchada" y "Eliminar gauchada", y dimos por terminadas "Buscar gauchada por palabra" y "Buscar gauchada por ciudad". Para esto se agregaron los formularios con los campos modificables correspondientes del perfil y la gauchada, las verificaciones de seguridad, dependencia y requisitos, y los botones/links, aún sin estilo.

## 24/06/2017
Las historias "Buscar gauchada por sección" y "Comentar gauchada" fueron iniciadas y terminadas, para esto fue necesario agregar las tablas correspondientes a la base de datos y modificar las anteriores para referenciar. Se agregó el campo "Seleccione una sección" a "Editar gauchada" y "Alta de gauchada", que también se puede ver en "Ver una gauchada". A la barra de búsqueda del index se le agregó el nuevo campo, por lo que ahora consta de tres campos independientes para buscar por palabra, ciudad y sección. Respecto a la funcionalidad "Comentar gauchada", se puede utilizar cuando se ve una y próximamente el dueño de esta podrá responderlos.

## 27/06/2017
La historia "Responder comentario" fue hecha por completa en esta fecha. En esta se puede comentar una gauchada para que el dueño de esta responda a una duda o cualquier otro comentario. Además se modificó la HU "Eliminar gauchada", que ahora efectúa una baja lógica y no física, se agregó "Eliminar imagen" a la historia "Editar gauchada", lo que deja la imagen por defecto, y en el index no se listan las historias eliminadas.

## 28/06/2017
La historia "Ofrecerse" y "Aceptar ofrecimiento" fueron hechas en esta sesión de desarrollo con todas sus verificaciones y controles correspondientes. Estos ofrecimientos se vinculan a la gauchada, el dueño de esta podrá verlos, elegir uno para que esta se realice y así valorar su acción para que este gane créditos y puntos.

## 29/06/2017
Por último quedó la historia "Valorar realización de gauchada", esta se puede utilizar accediendo al perfil donde se encuentra un link a una lista con las valoraciones pendientes y ahí se elige "Bueno", "Neutro" y "Malo". "Bueno" suma un punto y un crédito a quien se ofreció, "Neutro" no genera cambio alguno y "Malo" le resta dos puntos. Además de esto, se modificaron anteriores funcionalidades: "Editar gauchada" no se puede utilizar si la gauchada tiene ofrecimientos, "Eliminar gauchada" no devuelve el crédito si esta tiene ofrecimientos, "Alta de gauchada" no se puede utilizar si tenemos valoraciones pendientes y "Ver perfil" muestra el puntaje del usuario en su perfil.

---------------------------------------------------------------------------------------------------------------------------

Scrum Master: Láttaro Guido.


## 31/07/2017
Una vez puntuadas todas las historias, se comenzó con la realización de éstas, habiendo terminado "Ver gauchadas", "Ver ofrecimientos", "Ver ranking" y "Ver balances",y "Agregar categoría", "Editar categoría" y "Eliminar categoría" fueron empezadas.


## 01/08/2017
Se comenzó y se finalizaron las historias "Agregar sección", "Editar sección" y "Eliminar Sección", siendo estas funciones exclusivas del administrador. Se creó una vista para dichas secciones, teniendo ahí mismo las opciones a realizar.


## 02/08/2017
Se terminaron por completo las historias "Agregar categoría" y "Eliminar categoría", quedando "Editar categoría" solamente por terminar para la finalización de las funciones a realizar.


## 03/08/2017
En el día de la fecha se finalizó la historia "Editar categoría", pudiendo el administrador cambiar el nombre y/o el puntaje mínimo de las categorías existentes. Terminando con todas las historias propuestas.


## 04/08/2017
Se llevaron a cabo las pruebas y verificaciones correspondientes para asegurar la funcionalidad y la calidad del sistema





 