### Grupo LogBait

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
- Algunas historias demasiado grandes 

### Grupo Scrabble

En general, la gestión de riesgos está bien planteada: destaca la clasificación por tipo de riesgo y el formato en tabla, que la hace muy visual y fácil de leer. Sin embargo, se echa en falta algo más de profundidad en el contenido.

Sería recomendable distinguir entre las fases de reducción, supervisión y gestión, en lugar de agruparlo todo bajo “mitigación”, para reflejar mejor cómo se abordará cada riesgo a lo largo del proyecto. Por ejemplo, el riesgo número 8, que trata sobre la descoordinación entre los miembros del equipo, incluye en la sección de “mitigación” una breve explicación sobre cómo se puede intentar reducir el problema, pero no detalla cómo se va a supervisar ni cómo se actuará en caso de que dicha descoordinación ocurra, algo que además es bastante frecuente en proyectos grupales.

También sería conveniente incluir una introducción, una planificación temporal de seguimiento y un resumen final, para darle una estructura más completa y alineada con una gestión de riesgos formal.

Como sugerencia adicional, se podría añadir una tabla con ejes de probabilidad y severidad que muestre gráficamente en qué casilla cae cada riesgo según su frecuencia y nivel de seriedad. Esto haría la gestión más clara, visual y profesional.

Nos han comentado lo siguiente:
> * El contenido podría estar más equilibrado, ya que solo se desarrolllan algunos de los riesgos identificados en la tabla inicial
> * Sería recomendable incluir un plan de contigencia para los riesgos relevantes que no se desarrollan
> * Sería útil clasificar los riesgo por tipo para ayudar a priorizarlos
> * Algunas medidas de gestión son genéricas y podrían detallarse más
> * Es necesario concretar mejor los planes de contingencia, especificando qué se aplicaría si el riesgo finalmente ocurre



COSAS QUE HACER
rtf logbait nueva
revisar rtf scrabel nueva
rtf feudalia
revision
retrospectiva
planificación tareas

Grupo Feudalia

Las Lo evaluamos según : 
- E: Erróneo
- I: Incompleto
- P: Perfecto

Sprint 1 finalizadas (Prototipo inicial básico)
| ID  | Independencia una de otras | Claridad | Relevancia para los clientes   | Verificables |
|-----|--------|----------|---------|--------------------------|-----------|
| "Como jugador experimentado, quiero un control preciso del personaje para explorar el mapa, alcanzar recursos y evaluar zonas de combate" |  | I | P | I | 
| "Como jugadora con experiencia en estrategia, quiero que mi personaje se ubique correctamente en la pantalla desde el primer momento| | P | P | P | 
| "Como jugadora casula, quiero poder entrar al juego mediante un menú intuitivo y simple para poder jugar una partida | P | I | I | E | 
| "Como jugador, quiero recibir un estímulo visual  al moverme por el entorno" | | I | I | E | 

Sprint 1
| "Como desarrollador, quiero que quede organizado un repositorio de trabajo compartido para que podamos colaborar dentro del equipo" //NO ES HISTORIA DE USUARIO |  | P | E | P |  
| "Como equipo, queremos establecer los objetivos a cumplir en el siguiente sprint, con prioridades, para poder ejecutarlos de manera más óptima" //NO ES HISTORIA DE USUARIO |  | E | E | I | 
| "Como futuro jugador, quiero una descrición general del juego para saber de que tratará" //NO ES HISTORIA DE USUARIO | | P | P | P | 
| "Como desarrollador del proyecto, quiero tener una idea clara del propósito, los límites y el alcance de las mecánicas de Feudalia para poder gestionar cómo implementarlas" //NO ES HISTORIA DE USUARIO |  | I | E | E |  
| "Como diseñador, quiero contar con un boceto o idea visual del juego, para poder orientar mi trabajo a ello" // NO ES HISTORIA DE USUARIO | | I | E | P |  
| "Como miembro del equipo, quiero que se estableza cómo se va a desarrollar el juego (lenguajes, motor, etc) para trabajar alineados y organizar acorde a ello" |  | I | E |  P |  

Usuario Persona 1 (Usuario Intensivo)
| "Como jugador competitivo, quiero ver en todo momento mis recursos para optimizar mi economía y planificar rutas estratégicas de recolección" | Usuario | I | P | P |  
| "Como jugador experimentado, quiero un control preciso del personaje para explorar, alcanzar recursos y evaluar zonas de combate" // REPETIDO |  | I | P | I | 
| "Como jugador competitivo, quiero mejorar y hacer más eficientes las acciones que realizo para fortalecer mi ejército, edificios y recolección" |  | I | I | E | 
| "Como jugadora con experiencia en estrategia, quiero que mi personaje se ubique correctamente al inicio para evaluar mis opciones estratégicas desde el primer momento" //REPETIDA xd |  | E | P | P | 
| "Como jugadora estratégica, quiero que el mapa refleje claramente las áreas de combate y recursos, de modo que pueda distinguir visualmente cada zona para así tomar decisiones rápidas y seguras con facilidad. | Usuario | I| P | P |  
| "Como jugadora intensiva, quiero recibir un feedback visual inmediato al recolectar recursos o interactuar con zonas del mapa para confirmar que mis acciones se registran correctamente" | Usuario | I | P | P | 
| "Como jugador, quiero asignar aldeanos a tareas de recolección, para automatizar la obtención de recursos con animaciones visibles"  | Usuario | P | I | P |

 
| "Como jugadora casual, quiero poder ver la cantidad que tengo de cada recurso para saber a qué funcionalidades del juego puedo acceder" | Usuario | P | P | P | 
| "Como jugadora casual, quiero poder entrar al juego mediante un sistema de login para poder jugar una partida." | P | P | P | P | 
| "Como jugadora casual, quiero poder declarar combate a mis enemigos para aumentar mi territorio y ganar la partida" | I | P | P | P |  
| "Como jugador, quiero poder acceder al juego mediante un menú inicial, que me permita jugar" | P | P | P | P | 
| "Como jugador casual, quiero obtener el territorio del enemigo al que he derrotado en combate, para expandir el mío y acercarme a la victoria" | I | I | I | P | 
| "Como jugador casual, quiero poder ganar una partida al conquistar los territorios del enemigo para poder salir de esta y empezar otra" | I | E | P| I | 
| "Como jugador, quiero poder acceder a un menú de construcción para ser capaz de ordenar la construcción de edificios" | P | I | I | P | 
| "Como jugador, quiero enviar una orden para expandir mi territorio tomando tierras adyacentes, para aumentar mis recursos y tropas junto con mi dominio" | E | I | I | P |
| "Como jugador, quiero enviar mensajes a otros jugadores conectados para planear alianzas estratégicas o hacer trueques" | P | P | I | P | 


| "Como jugadora interesada en juegos de expansión de imperios, quiero ver claramente cómo mi imperio crece, para sentir que avanzo y personalizo mi espacio" // NO ES HISTORIA DE USUARIO | E | E | I | E | 
| "Como jugadora que valora la facilidad de uso, quiero una interfaz sencilla e intuitiva, para concentrarme en las decisiones estratégicas sin perderme en los menús" //NO ES HISTORIA DE USUARIO | I | E | P | I | 
| "Como jugador, quiero poder construir edificios como el de leñadores o el de mineros, para asignar trabajadores que recolecten recursos automáticamente"  | P | E | E | I | 
| "Como jugador, quiero que el progreso se transmita a través de mecánicas, para no depender de largos textos para comprender las acciones" //NO ES HISTORIA DE USUARIO | E | E | E | E | 
| "Como jugador, quiero poder construir una casa para aumentar mi población." | P | I | P | P |
| "Como jugadora, quiero construir un cuartel y poder reclutar soldados desde él, para aumentar mi ejército utilizando los recursos y la población que tengo disponibles" | I | I | P | P | 




| "Como jugador sin experiencia previa, quiero un breve tutorial interactivo al inicio del juego, para aprender las mecánicas básicas y poder empezar a jugar con confianza" | P | P | P | P | 
| "Como jugador social, quiero tener la opción de partidas multijugador rápidas, para jugar con amigos sin necesidad de largas sesiones" | I | P | P | P | 
| "Como jugador, quiero poder recolectar recursos yo mismo interactuando directamente con los nodos (árboles, piedras), para obtener materiales rápidamente sin depender de los edificios o trabajadores" | I | I | P | P | 
| "Como jugador, quiero acceder a un menú donde pueda ver a mis soldados reclutados, para conocer el estado de mi ejército y planificar mis decisiones" | P | I | P | P| 

