# Grupo LogBait

**Revisor:** Veneris

**Revisado:** Gestión de riesgos grupo *Logbait*

- No se aplica la regla de Pareto y se desarrollan medidas para todos los riesgos en vez de solo para los más graves y probables.
- No se establece un plan de supervisión para ninguno de los riesgos identificados
- Los planes de mitigación se pueden incluir como estrategias de prevención
- No se define una planificación temporal para revisar la gestión de riesgos durante los sprints
- La gravedad y probabilidad de los riesgos debería revisarse en base a la experiencia adquirida en los distintos sprints

**Revisor:** Logbait

**Revisado:** Planificación, revisión y retrospectiva

- Solo hay planificación en el backlog no en la Wiki
- Falta sprint goal en el sprint 2
- Algunas historias son demasiado grandes 

# Grupo Scrabble

**Revisor:** Veneris

**Revisado:** Planificación, retrospectiva y revisión de *Scrable*

- Falta sprint goal de este sprint
- No se especifica ningún tipo de revisión de la gestión de riesgos. Si los riesgos especificados siguen estando correctos se debería ver reflejado en la retrospectiva, igual que si hace falta cambiar algo. 
- En la retrospectiva entrar más a fondo en la parte de que se ha hecho mal

**Revisor:** Scrable

**Revisado:** Gestión de riesgos

- El contenido podría estar más equilibrado, ya que solo se desarrolllan algunos de los riesgos identificados en la tabla inicial
- Sería recomendable incluir un plan de contigencia para los riesgos relevantes que no se desarrollan
- Sería útil clasificar los riesgo por tipo para ayudar a priorizarlos
- Algunas medidas de gestión son genéricas y podrían detallarse más
- Es necesario concretar mejor los planes de contingencia, especificando qué se aplicaría si el riesgo finalmente ocurre

# Grupo Feudalia

**Revisor:** Veneris

**Revisado:** Historias de usuario grupo *Feudalia*

En general, la mayoría de las historias de usuario están correctamente enfocadas en funcionalidades del sistema y cuentan con condiciones de aceptación adecuadas.
Además, se destaca la diferenciación de tipos de usuario (casual, competitivo, estratégico), lo que permite comprender de manera más realista las necesidades específicas de cada perfil.

**Cosas a mejorar**
- Hay historias que solo imitan la estructura, pero no representan un requerimiento funcional, como aquellas relacionadas con tareas del equipo, decisiones internas o conceptos abstractos.
- La organización de las historias de usuario en la wiki resulta confusa, ya que al inicio se destacan las historias completadas en el primer sprint. La página de historias de usuario, que debería consistir únicamente en la descripción de estas, no es el lugar adecuado para ello, y su inclusión provoca que algunas historias se repitan.
- Varias historias carecen de independencia, pues dependen de otras funcionalidades.
- Hay historias que carecen de claridad, aunque se pueden entender con las condiciones de aceptación, cada historia debería ser clara por sí misma.
- Algunas historias son demasiado largas o abarcan múltiples funcionalidades, lo que dificulta entender claramente su objetivo y puede complicar su desarrollo independiente.

**Recomendaciones**
- Eliminar historias relacionadas con tareas del equipo, decisiones internas o conceptos abstractos, o colocarlas en otro apartado separados de las historias de usuario.
- Evitar lenguaje ambiguo o conceptos genéricos; ser concreto en lo que se quiere lograr.
- Si una historia incluye varias acciones o objetivos, dividirla en varias historias más pequeñas.

Hemos analizado cada historia de usuario, según las características:
- Independencia entre HU: ¿puede desarrollarse sin depender de otra?
- Claridad: ¿ se entiende fácilmente?
- Relevancia para los clientes : ¿aporta valor para el usuario final?
- Verificabilidad: ¿puede comprobarse objetivamente una vez acabada?

Para ello, hemos evaluado cada historia de usuario en una tabla:
- E: Erróneo
- I: Incompleto
- P: Perfecto

## Sprint 1 finalizadas (Prototipo inicial básico)

| Historia de usuario | Independencia una de otras | Claridad | Relevancia para los clientes | Verificables |
|----|:----------------------------:|:----------:|:------------------------------:|:--------------:|
| Como jugador experimentado, quiero un control preciso del personaje para explorar el mapa, alcanzar recursos y evaluar zonas de combate | P | I | P | I |
| Como jugadora con experiencia en estrategia, quiero que mi personaje se ubique correctamente en la pantalla desde el primer momento | P | P | P | P |
| Como jugadora casual, quiero poder entrar al juego mediante un menú intuitivo y simple para poder jugar una partida | P | I | I | I |
| Como jugador, quiero recibir un estímulo visual al moverme por el entorno | I | I | I | E |

## Sprint 1

| Historia de usuario | Independencia una de otras | Claridad | Relevancia para los clientes | Verificables |
|----|:----------------------------:|:----------:|:------------------------------:|:--------------:|
| Como desarrollador, quiero que quede organizado un repositorio de trabajo compartido para poder colaborar dentro del equipo (NO ES HISTORIA DE USUARIO) | P | P | E | P |
| Como equipo, queremos establecer los objetivos a cumplir en el siguiente sprint (NO ES HISTORIA DE USUARIO) | I | E | E | I |
| Como futuro jugador, quiero una descripción general del juego para saber de qué tratará | P | P | P | P |
| Como desarrollador del proyecto, quiero tener una idea clara del propósito y alcance de las mecánicas (NO ES HISTORIA DE USUARIO) | P | I | E | E |
| Como diseñador, quiero contar con un boceto visual del juego (NO ES HISTORIA DE USUARIO) | P | I | E | P |
| Como miembro del equipo, quiero que se establezca cómo se va a desarrollar el juego (NO ES HISTORIA DE USUARIO) | P | I | E | P |

## Usuario Persona 1 (Usuario Intensivo)

| Historia de usuario | Independencia una de otras | Claridad | Relevancia para los clientes | Verificables |
|----|:----------------------------:|:----------:|:------------------------------:|:--------------:|
| Como jugador competitivo, quiero ver en todo momento mis recursos para optimizar mi economía y planificar rutas estratégicas | I | P | P | P |
| Como jugador experimentado, quiero un control preciso del personaje para explorar, alcanzar recursos y evaluar zonas de combate (REPETIDA) | P | I | P | I |
| Como jugador competitivo, quiero mejorar y hacer más eficientes mis acciones para fortalecer ejército, edificios y recolección | E | I | P | E |
| Como jugadora con experiencia en estrategia, quiero que mi personaje se ubique correctamente al inicio (REPETIDA) | P | E | P | P |
| Como jugadora estratégica, quiero que el mapa refleje claramente áreas de combate y recursos | P | I | P | P |
| Como jugadora intensiva, quiero recibir feedback visual inmediato al recolectar recursos o interactuar con el mapa | I | I | P | P |
| Como jugador, quiero asignar aldeanos a tareas de recolección para automatizar la obtención de recursos | I | P | I | P |

## Usuario Persona 2 (Usuario Casual)

| Historia de usuario | Independencia una de otras | Claridad | Relevancia para los clientes | Verificables |
|----|:----------------------------:|:----------:|:------------------------------:|:--------------:|
| Como jugadora casual, quiero ver la cantidad de cada recurso para saber qué funcionalidades puedo usar | P | P | P | P |
| Como jugadora casual, quiero poder entrar al juego mediante un sistema de login | P | P | P | P |
| Como jugadora casual, quiero poder declarar combate a mis enemigos | I | P | P | P |
| Como jugador, quiero poder acceder al juego mediante un menú inicial que me permita jugar | P | P | P | P |
| Como jugador casual, quiero obtener el territorio del enemigo derrotado | I | I | I | P |
| Como jugador casual, quiero poder ganar una partida al conquistar territorios enemigos | I | E | P | I |
| Como jugador, quiero poder acceder a un menú de construcción | P | I | I | P |
| Como jugador, quiero enviar una orden para expandir mi territorio | E | I | I | P |
| Como jugador, quiero enviar mensajes a otros jugadores para planear alianzas o trueques | P | P | I | P |

## User Persona 3 (Usuario Tangencial)

| Historia de usuario | Independencia una de otras | Claridad | Relevancia para los clientes | Verificables |
|----|:----------------------------:|:----------:|:------------------------------:|:--------------:|
| Como jugadora interesada en expansión de imperios, quiero ver claramente cómo crece mi imperio (NO ES HISTORIA DE USUARIO) | E | E | I | E |
| Como jugadora que valora facilidad de uso, quiero una interfaz sencilla e intuitiva (NO ES HISTORIA DE USUARIO) | I | E | P | I |
| Como jugador, quiero poder construir edificios como leñadores o mineros | P | E | E | I |
| Como jugador, quiero que el progreso se transmita mediante mecánicas (NO ES HISTORIA DE USUARIO) | E | E | E | E |
| Como jugador, quiero poder construir una casa para aumentar mi población | P | I | P | P |
| Como jugadora, quiero construir un cuartel y reclutar soldados | I | I | P | P |

## User Persona 4 (Usuario inexperimentado)

| Historia de usuario | Independencia una de otras | Claridad | Relevancia para los clientes | Verificables |
|----|:----------------------------:|:----------:|:------------------------------:|:--------------:|
| Como jugador sin experiencia, quiero un tutorial interactivo inicial | P | P | P | P |
| Como jugador social, quiero tener partidas multijugador rápidas | I | P | P | P |
| Como jugador, quiero recolectar recursos manualmente interactuando con los nodos | I | I | P | P |
| Como jugador, quiero acceder a un menú donde pueda ver a mis soldados reclutados | P | I | P | P |

**Revisor:** Feudalia

**Revisado** Historias de usuario

1. Crear un documento unificado con todas las Historias de Usuario
2. Mantener todas las historias desde el enfoque del usuario, es decir, asegurarse de que cada historia esté escrita desde el punto de vista del jugador o usuario final, como indica el estándar de control de calidad.
3. Definir previamente los tipos de usuario, crear perfiles coherentes, como:
    Usuario social
    Usuario competitivo
    Usuario novato
    Usuario experto
4. Añadir criterios de aceptación claros y verificables a todas las historias
5. Mantener separado en el backlog las historias de usuario, tareas técnicas, subtareas y bugs
6. Enlazar cada historia desde el Kanban a su documento correspondiente
7. Evitar subjetividades y requisitos no verificables