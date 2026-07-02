## Sprint 1 — Base técnica del proyecto

***

En este primer sprint me centré en levantar toda la estructura que iba a sostener el juego. La prioridad fue conseguir que los jugadores pudieran entrar en una sala y verse entre ellos en tiempo real, porque sin esa base el resto del proyecto no tendría sentido. Implementé la creación de salas con código único y la unión mediante dicho código, asegurándome de que el servidor gestionara correctamente la persistencia de las salas y la identificación de cada jugador.

La comunicación en tiempo real mediante WebSockets fue una decisión clave: quería evitar cualquier sistema basado en peticiones periódicas porque habría generado más complejidad y peor rendimiento. Opté por WebSockets desde el principio para garantizar fluidez y escalabilidad. También preparé una interfaz mínima, muy simple, porque en esta fase lo importante era validar el flujo técnico, no la estética.

Este sprint me sirvió para definir la arquitectura del backend y comprobar que la comunicación cliente-servidor funcionaba sin problemas. Decidí mantener el código lo más modular posible para facilitar los sprints posteriores, donde sabía que la lógica iba a crecer mucho.

## Sprint 2 — Roles y preparación de partida

***

En este sprint me enfoqué en que la partida pudiera empezar de forma ordenada. Implementé el sistema de roles automáticos, asegurándome de que cada jugador recibiera su rol de forma privada. Esta parte fue importante porque el juego depende de la información oculta, y cualquier filtración rompería la experiencia.

Decidí que el host fuera el único con permiso para iniciar la partida porque quería evitar situaciones en las que un jugador aleatorio pudiera iniciar sin que todos estuvieran listos. Esto también me permitió estructurar mejor el flujo de inicio y preparar la transición hacia las fases de noche y día.

La interfaz se actualizó para mostrar cuándo la partida estaba lista, algo que consideré necesario para que los jugadores entendieran el estado del juego sin depender de explicaciones externas. En este sprint confirmé que la base del backend del Sprint 1 había sido una buena decisión, porque permitió implementar los roles sin complicaciones.

## Sprint 3 — Lógica del juego (Noche / Día)

***

Este sprint fue el más exigente a nivel técnico. Aquí implementé toda la lógica del juego: las acciones de los roles durante la noche, la revelación de la víctima, la votación pública durante el día y el control automático de fases con temporizadores. Me obligó a pensar en cómo sincronizar acciones privadas y públicas sin generar inconsistencias.

Decidí separar completamente la lógica de noche y día en módulos distintos porque mezclar ambas fases habría generado errores difíciles de depurar. También opté por temporizadores automáticos para que la partida avanzara sin intervención manual, buscando un ritmo de juego más dinámico y menos dependiente del host.

Durante este sprint me di cuenta de que necesitaba un sistema de logs para entender mejor qué estaba ocurriendo en cada fase, especialmente cuando varios roles actuaban a la vez. También comprobé que la interfaz necesitaba mejoras para representar las votaciones de forma más clara, algo que dejé para el sprint siguiente.

## Sprint 4 — Interfaz completa

***

En este sprint me dediqué a transformar el juego en algo visualmente coherente y fácil de entender. Separé cada fase en pantallas independientes: lobby, roles, noche, día y resultados. Esta decisión la tomé porque quería que el jugador supiera siempre en qué parte del juego se encontraba, evitando confusiones y mejorando la experiencia general.

Añadí animaciones básicas y feedback visual para acciones como seleccionar víctima, votar o confirmar decisiones. También implementé el sistema multilingüe, que fue más complejo de lo esperado porque implicaba adaptar todos los textos y mensajes del juego. Aproveché este sprint para añadir más roles especiales y ajustar sus habilidades dentro de la interfaz.

Este rediseño me permitió detectar errores en la lógica del juego que no eran evidentes en la versión anterior. También comprobé que el rendimiento en móviles necesitaba optimización, algo que dejé para el sprint final.

## Sprint 5 — Extras y pulido final

***

Este sprint estuvo centrado en la estabilidad y en dejar el proyecto listo para su despliegue. Implementé la reconexión automática de jugadores, una funcionalidad que consideré imprescindible para un juego online, ya que evita que un jugador pierda la partida por un fallo de conexión. También añadí un sistema de logs para el host, que permite ver eventos importantes y facilita la moderación de la partida.

Completé todos los idiomas en todas las pantallas, optimicé el servidor para reducir latencia y mejoré el manejo de errores para que los mensajes fueran más claros y útiles. El chat integrado lo añadí como funcionalidad opcional porque mejora la experiencia, pero no es esencial para el funcionamiento del juego.

Finalmente, preparé el proyecto para su despliegue en Railway, Render o Vercel. En este punto el juego ya era estable, jugable de principio a fin y con una interfaz coherente. Este sprint me permitió cerrar el proyecto con una versión final pulida y lista para entreg