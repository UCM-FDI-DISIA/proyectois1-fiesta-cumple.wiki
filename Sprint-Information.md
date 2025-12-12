En esta página se reflejará la información referida a cada sprint en particular a lo largo del desarrollo del proyecto.

## Sprint 1
**Sprint Retrospective:**
- Hemos creado las historias de usuarios y posibles perfiles de usuarios de la app/web
- Hemos introducido todas las historias de usuario en el GitHub, clasificándolas por tamaño estimado (tiempo de implementación) y prioridad

**Sprint Review:**
- Identificado algunas historias de usuario que tenemos que modificar
 Tenemos un proyecto de GitHub bien organizado en distintas ventanas
- Tenemos que establecer un punto de partida del proyecto

***

## Sprint 2

**Sprint goal:**

**Sprint review:**  
En este sprint hemos desarrollado la arquitectura básica de la página web, así como un sistema de inicio de sesión local para poder crear y guardar usuarios. También se ha empezado a implementar una forma de guardar datos adicionales de cada usuario como nombre, hábitos o foto. 

**Sprint retrospective:**  
Cosas a mejorar:
- Hemos subestimado el tiempo que teníamos y hemos asignado al sprint 2 más tareas de las que hemos podido hacer.
- Hemos usado poco github y las facilidades que ofrece, sobre todo el kanban del sprint y el calendario.
- No había un objetivo claro del sprint.
- Hemos dividido las historias en tareas demasiado grandes, que requerían de varios días para ser completadas.
- Hay que centrarse más en la funcionalidad principal del proyecto.

Para mejorar estos aspectos, hemos decidido tomar las siguientes medidas: 
- Coger menos historias de usuario en este sprint y medir la velocidad del equipo scrum en líneas de código y tamaño de las historias realizadas por horas de trabajo, para que nos sea más fácil estimar nuestra capacidad de incremento en el futuro.
- Apoyarnos más en la tabla kanban para organizarnos, así como utilizar distintas branches a la hora de trabajar en paralelo.
- Definir el objetivo del sprint desde el primer día del mismo.
- Dividir las historias de usuario en más tareas más pequeñas, para que sean más cómodas de realizar y no nos quedemos tan atascados. Si vemos que una tarea se está alargando demasiado, intentar dividirla en subtareas separadas en distintos pushes para que el resto del equipo pueda colaborar en las mismas.
- Elegir historias más dirigidas a la parte visible y llamativa del proyecto en vez de centrarnos en la funcionalidad.

Además, de los riesgos tratados en la gestión de riesgos, hemos detectado que se ha empezado a cumplir el número 6 al estimar mal el tamaño de las historias de usuario. De momento se tomarán las medidas explicadas más arriba, pero de persistir el problema en futuros sprints se revalorará el riesgo y la forma de actuar ante el mismo.

***

## Sprint 3
**Sprint goal:** 
- Conseguir un chat funcional
- Conseguir un sistema de búsqueda (scroll) funcional 
- Hacer que nuestra web tenga un host online (se pueda acceder desde internet)
- Tener un esquema de la interfaz sencillo e intuitivo

**Sprint review:**  
En este sprint hemos hecho una nueva página con el fin de sustituir a la anterior, y así poder tener un chat online y la posibilidad de almacenar los usuarios en línea, usando FireBase. Asimismo, hemos implementado un nuevo sistema mediante el cual se pide al usuario iniciar sesión o registrarse, para así poder ver la página con todos los botones. Hablando de los botones, estos han sido implementados de forma que abren diversas ventanas, como la Lista de Usuarios, el Chat, y el botón de perfil.

Centrándonos en la Lista de Usuarios, se trata de una ventana que muestra todos los id de los usuarios existentes, al lado de cada nombre hemos configurado un botón para copiar el id sin complicaciones.
En la ventana de Chat, la cuál ha sido el principal objetivo en este sprint, la hemos desarrollado mediante FireBase, donde almacenamos los usuarios, los chats y los mensajes. En ella hemos implementado un sistema mediante el cuál un usuario puede añadirte y enviarte un mensaje, haciendo que aparezca el primero en la lista de mensajes.
Por su parte, el botón de perfil permite abrir un mini menú con dos opciones, cerrar sesión y ver perfil; este último botón abre otra ventana flotante con dos menús, ver perfil para revisar todos tus datos, y editar perfil, dónde el usuario podrá editar toda la información que ha puesto en su perfil.
La información del perfil contiene un área de foto, una zona para escribir a mano intereses y demás, así mismo el usuario puede introducir su edad y rellenar una lista de opciones (deportista, lector, gamer...).

Finalmente, hemos buscado un nombre para la web, diseñado un logo y cambiado la paleta de colores.

**Sprint retrospective:**  
A diferencia del sprint anterior, en el que habíamos subestimado el tamaño de las tareas y el tiempo que nos iban a tomar, hemos conseguido organizarnos de una manera más realista que nos ha permitido realizar todas las tareas de una manera satisfactoria. Tuvimos una reunión el Martes 28 de octubre de 2025 donde nos pusimos al día del trabajo que había hecho cada uno y pudimos cooperar de una manera bastante eficiente. No nos ha quedado ni una sola tarea por hacer, por tanto hemos aprovechado bien el tiempo y la organización realista con unas pocas historias de usuario que cumplir ha sido efectiva.

Cosas a mejorar:
- Falta de comunicación a la hora de repartirse las tareas.
- Ausencia de pruebas unitaria y control de calidad.
- Poca modularidad, archivos muy extensos.
- Pocos daily-meetings durante los sprints, que se traduce en falta de coordinación dentro del equipo.

Como mejorarlas:
- Para mayor comunicación, hemos decidido realizar más reuniones diarias para revisar lo que ha realizado cada uno hasta el momento. Además de una reunión semanal más extensa para realizar avances más complejos en grupo, y con la opinión y aportación de todos en las decisiones más importantes.
- Dedicarle parte del actual sprint a las pruebas unitarias y al control de calidad.
- Utilizar nuevos scripts para las nuevas funciones del proyecto.

Además, hemos identificado que nuestra gestión de riesgos necesitaba algunos cambios, para ser más fiel a la situación real. Hemos decidido intercambiar el riesgo 7 y el 14 dado que la frecuencia de commits no está siendo un problema como pensamos, y en cambio el examen de Cálculo Diferencial si que nos quitó un tiempo bastante significativo influyendo en el trabajo durante el sprint. Por ello elaboraremos un análisis de este último más extenso en vista a futuros exámenes de otras asignaturas.


***

## Sprint 4
**Sprint goal:** 
- Implementar el juego de dos verdades y una mentira
- Implementar el juego de cuatro en raya
- Poder jugar a los juegos entre dos usuarios en línea 
- Crear un dominio para que la página web pueda ser accesible por todo el mundo como parte del control de calidad.
- Arreglar la parte de las imágenes de los usuarios 

**Sprint review:**  
En este sprint hemos terminado de pulir detalles visuales de la página de inicio, como los colores o la distribución de los botones para moverte por las distintas funciones más fácilmente. Además, hemos añadido la opción de jugar a distintos juegos dentro de los chats, por ahora se tratan del conecta 4 y 2 verdades y 1 mentira, para conocer más a la otra persona y entretenerte. Para seguir, hemos implementado la opción de añadir imágenes como foto de perfil para los usuarios y que así se conozcan. A continuación, conseguimos crear un dominio web para el acceso de cualquier persona a la página web. Para pulir los últimos detalles, hemos corregido algunos errores generados en el anterior sprint que no habían sido descubiertos, además de los que hemos encontrado en las nuevas implementaciones.

Finalmente, hemos cambiado las historias de usuarios, tras votar un cambio en las ideas principales de la página web. Hemos decidido cancelar la necesidad de jugar un mínimo de partidas antes de poder hablar con un usuario, al ser el principal objetivo de la página conocer a otras personas, no jugar con ellas.

**Sprint retrospective:**  
Durante este sprint hemos logrado cumplir nuestros objetivos, sin embargo, y como teníamos previsto en la gestión de riesgos, los exámenes de otras asignaturas han dificultado, sobre todo, la posibilidad de trabajar todos juntos al mismo tiempo, o hacer los daily meetings que solemos hacer en la cafetería para hablar de qué ha hecho cada uno hasta ahora. Este inconveniente ha generado mucha falta de comunicación, que por suerte no ha causado muchos problemas, pero influía en la fluidez del trabajo.

Cosas a mejorar:  
Falta de comunicación a la hora de repartirse las tareas.
Pocos daily-meetings durante los sprints, que se traduce en falta de coordinación dentro del equipo.
Intervalos de poco trabajo durante fechas de exámenes.

Como mejorarlas:  
Dado que no podemos cambiar las fechas de exámenes a nuestro gusto, la única solución posible es realizar reuniones telemáticas durante las fechas más densas de trabajo. Esto podrá solucionar el problema principal que hemos encontrado durante este sprint. Además, de usar las horas libres entre clases para hacer reuniones muy breves, que a pesar de su corta duración ayudan a la hora de ponerse de acuerdo en ciertas decisiones y tareas.

***

## Sprint 5
**Sprint goal:** 
- Cambiar la parte de la lista de usuarios para que se asemeje más a una app de citas 
- Implementar un sistema de puntos en los juegos
- Implementar el juego de dos verdades y una mentira 
- Definir gustos amorosos y filtrar la búsqueda de usuario según dicho criterio

**Planificación:**
En este sprint nos hemos centrado principalmente en 3 historias de usuario:
- Como usuario 1, quiero jugar a juegos cooperativos para poder conocer mas al usuario 2: centrada en el desarrollo e introducción en la web del juego de dos verdades y una mentira. Al darle al botón de juegos ya existente en la ventana de chat se debe mostrar un desplegable con los dos juegos en vez de enviar la invitación del cuatro en raya. Después, de hacer click en uno de los dos juegos se envía una invitación de dicho juego, que debe mantener la funcionalidad actual. El juego debe funcionar de forma que cada usuario escriba dos verdades y una mentira sobre si mismo, eligiendo cual es la mentira. Cuando ambos usuarios hayan enviado sus tres opciones, el otro usuario debe tener la opción de elegir la mentira, y al hacerlo saber la solución correcta y volver a la pantalla de chat.  
Con el mvp ya alcanzado esto pretende ampliar una de las dos partes principales de la página web, que son los juegos y la función de chatear. Queremos que haya varias opciones diferentes de juegos para que no se hagan repetitivos y siga siendo divertido jugar a los mismo durante un tiempo.

- Como usuario 1, quiero ganar puntos jugando con el usuario 2 para ver cómo de compatibles somos: se debe implementar un sistema que cada vez que se complete un juego con otro usuario sume puntos a ese chat para que cuanto más se juegue más puntos se tenga. Además, los puntos se deben mostrar en la ventana de chat para que los usuarios correspondientes puedan verlos.  
Al igual que la historia anterior, esta pretende ampliar la parte de jugabilidad para que sea más llamativa. Además se enfoca más a la parte de encontrar a tu pareja ideal con un sistema para ver claramente con qué personas conectas mejor.

- Como usuario general, quiero definir mis intereses amorosos para poder encontrar una pareja adecuada para mi: se debe implementar un sistema tanto al crear como al modificar usuario para elegir los intereses amorosos entre hombre mujer y ambos. Además, en la lista de usuarios se deben mostrar solo perfiles que sean compatibles con tus gustos, para lo que se tiene que añadir la opción de si eres hombre o mujer.  
Esta es una parte esencial de la página web, para que cada usuario tenga una experiencia mucho más personalizada. 

Además aunque no se trate de una historia de usuario existente, nos hemos propuesto refactorizar la lista de usuarios para que tenga un formato más llamativo. Para ello queremos cambiar el nombre a "Descubre gente", así como mostrar a los usuarios en cuadrados grandes en vez de cada uno en una línea, con la foto mucho más visible. También hemos planteado la idea de cambiar el botón de copiar nombre por uno de chatear directamente, para que sea más cómodo.  
Por último, revisaremos los documentos del github según lo comentado en las rtfs del sprint anterior. También arreglaremos algunos errores que detectamos pero no nos dio tiempo a tratar, y seguiremos desarrollando pruebas unitarias para nuestro código. 

**Sprint review:**  
Durante este sprint, hemos finalizado todas las tareas que nos hemos planteado.
En cuanto a la sección de juegos, hemos implementado un sistema de puntos, que, tras finalizar una partida se suman los puntos correspondientes y se muestran los puntos totales en un banner dentro del chat. 
Además, hemos añadido un nuevo juego, el de dos verdades y una mentira. Pulsando el botón de juego que se encuentra dentro del chat, se crea la solicitud, en el que el usuario escribe los enunciados y elige cuál es la mentira. Será misión del otro usuario elegir cuál proposición cree que es la mentira, una vez enviada la solución se sumarán los puntos correspondientes.

Por otra parte, hemos mejorado la estética de la interfaz, cambiando la estructura de la página principal y añadiendo widgets decorativos. Además de eso, hemos añadido easter eggs en toda la página web, para hacerla más apelativa y entretenida. 

En cuanto al sistema del scroll, hemos mejorado el sistema de descubrir personas. Para ello hemos añadido para cada perfil un campo de género y gustos e intereses. Con esto, se filtra la búsqueda automáticamente según los intereses de cada uno, y solo muestra los usuarios que correspondan con tus gustos.

Finalmente, hemos aplicado las opiniones y las recomendaciones y opiniones que nos han comentado los otros grupos en sus RTF.

**Sprint retrospective:**  
En este sprint hemos conseguido completar todas las tareas propuestas sin que nos sobrara demasiado tiempo, y hemos conseguido progresar significativamente en la página web. Crear la planificación detallada al inicio del sprint nos ha ayudado a organizarnos mejor con las tareas para ver cuáles podían hacerse en paralelo para progresar más. Además, se nota como la autoasignación de tareas va mejorando dentro del grupo, lo que se refleja en la productividad del grupo. Por último, el tamaño y duración estimado de las tareas cada vez es más adecuado, lo que ayuda a la hora de no dejar tareas a medias. 

Cosas a mejorar:
- A la hora de hacer el merge con el dos verdades y una mentira, hubo errores en el github que no supimos como tratar, que se tradujeron en marcas automáticas del github en el código que no sabíamos que estaban ahí y nos costó identificar como problema. 

Como mejorarlas: 
- Si se repite, antes de hacer el merge automático con github hacerlo a mano para saber en todo momento que partes del código se han cambiado.

***

## Sprint 6
**Sprint goal:**  
- Introducir el sistema de contraseña
- Borrar cuentas en el firebase
- Poder eliminar y bloquear usuarios
- Tener una gran cantidad de usuarios registrados para poder hacer pruebas
- Desbloquear cosas con el sistema de puntos

**Planificación**
En este sprint, nos vamos a centrar principalmente en 3 historias de usuario: 
- Como usuario, quiero que mi perfil tenga una contraseña para poder poner la cuenta en distintos aparatos: pretendemos conseguir que al registrar un usuario te pida una contraseña, de esa manera, a dicho usuario se le queda una contraseña asociada, que necesitarás a la hora de iniciar sesión. Con esto queremos garantizar la privacidad y seguridad de cada usuario.
En la mini ventana de registrar aparecerá un campo de contraseña, que estará codificada. Análogo en la de iniciar sesión.

- Como usuario, quiero desbloquear nuevas funcionalidades al conseguir puntos, para conocer más a otra persona: Vamos a añadir opciones que solo se desbloquean al alcanzar cierta cantidad de puntos.
Por ejemplo, ciertas características de cada usuario, como el peso o la estatura. Para ello, antes de conseguir la cantidad de puntos necesarios, en la parte de ver perfil, no aparecerán dichas características. Una vez consigan los puntos, se actualizará.
Por otra parte, a cada usuario se le pedirá como mínimo subir dos fotos a su perfil. De esos solo se mostrará una como foto de perfil, mientras que la otra únicamente se desbloqueará al alcanzar los puntos necesarios.

- Como usuario versátil, quiero que la página web funcione y se vea igual en todos los dispositivos: la interfaz de la página web se adaptará al dispositivo que esté usando el usuario, para evitar errores visuales y estéticos. Haremos que el tamaño de los widgets decorativos y la mini ventana de bienvenido se adapte al tamaño de cada dispositivo, para que se mantenga la estética de la página principal.

Además, queremos que el producto esté cerrado y funcional, por lo que nos centraremos en solucionar posibles errores y aspectos de la página web para conseguir un resultado final más pulido. Así, revisaremos qué pasa al cambiar los gustos, limitaremos peso y alturas para no poder introducir valores irracionales, y solucionaremos errores visuales como la foto de la ventana de chat al entrar por primera vez en la página web. También permitiremos iniciar sesión con el nombre de usuario en vez de con el email, e introduciremos 100 usuarios a firebase para ver cómo se comporta la página web bajo un flujo de datos más grande.

**Sprint review:**  
Durante este sprint hemos logrado finalizar todas las tareas propuestas, terminando así con todas los requisitos que teníamos en nuestro MVP, además de muchas otras implementaciones adicionales. La página web ha mejorado exponencialmente en detalles que mejoran la comodidad y versatilidad de algunas funciones esenciales para el confort de los usuarios. Al principio del sprint decidimos hacer una planificación como veníamos haciendo últimamente, lo cual siempre ha sido una mejora en organización y orden en la realización de las tareas, y en esta ocasión, no ha sido distinto. Esta planificación fue ambiciosa, aún así, hemos sido capaces de realizar todo lo que nos propusimos con éxito.

En este sprint hemos añadido una mayor funcionalidad a los puntos para ver más información de los usuarios con los que interactuas, como puede ser altura, otra foto, etc.

Hemos añadido la opción de bloquear y desbloquear a otros usuarios en caso de no querer interactuar con ellos. Junto a esta  opción, hemos añadido también la opción de poder borrar tu cuenta en caso de no querer seguir usando la web.

En el apartado de creación de cuentas e inicio de sesión, hemos implementado las contraseñas, para hacer más seguros los perfiles. Además, para poner a prueba la capacidad del servidor, hemos añadido 100 usuarios con un script, teniendo un resultado exitoso.

Para finalizar, en este sprint hemos hecho la presentación de la defensa final del proyecto, junto a la memoria del trabajo, la cual está casi finalizada a falta de algunos detalles.

**Sprint retrospective:**  
En este último sprint hemos conseguido completar también todas las tareas que nos propusimos en un principio, por lo que podemos decir que en el estado actual hemos ganado bastante experiencia a la hora de estimar la cantidad de trabajo que podemos realizar y el tamaño de cada tarea. Otra cosa en la que hemos notado una mejora significativa es en la autoasignación de tareas, de forma que ya no hacemos trabajo duplicado en ningún momento. Además, hicimos bien al tener muy en cuenta a la hora de planificar el sprint la presentación del proyecto y la realización de la memoria que iban a consumir bastante tiempo en relación con otras tareas. Por último, hemos mejorado respecto al sprint anterior la forma de realizar los merges, consiguiendo hacerlos a mano y que github no añadiera marcas que luego causaran errores.

Cosas a mejorar:  
- Aunque hayamos mejorado la forma de hacer los merges, todavía no conocemos bien cómo funciona del todo, por lo que ha habido bastantes problemas de desinformación y no saber cómo hacer las cosas. 

Cómo mejorarlas:  
- Para futuros proyectos, investigar sobre los detalles del merge de github y sus funcionalidades (al menos las principales) para juntar nuestro trabajo de forma mucho más ágil.
