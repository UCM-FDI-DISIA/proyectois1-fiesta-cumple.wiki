## 1. Introducción
Este apartado de gestión de riesgos tiene como objetivo identificar, analizar y mitigar los posibles eventos que puedan afectar al desarrollo de nuestro proyecto. Esta sección describe los principales riesgos detectados, su probabilidad y gravedad, así como las medidas de reducción, supervisión y gestión propuestas, con el fin de aumentar la credibilidad y profesionalidad de nuestro producto.

## 2. Priorización de riesgos del proyecto
1. Falta de conocimientos extensos en cualquiera de los lenguajes utilizados
2. No poder implementar la parte de juegos cooperativos en línea
3. Falta de tiempo para poder desarrollar el software necesario en el cuatrimestre
4. Incapacidad para poder comunicar dos usuarios entre ellos a través de un servidor
5. Que se repita otro apagón durante una sesión crítica de programación
6. Mala estimación del tiempo necesario o el tamaño de desarrollo de una historia de usuario
7. Que todo el equipo tenga menos tiempo por motivo de exámenes o entregas
8. Que la visión del proyecto sufra muchos cambios
9. Que nuestro scrum master (el profesor) sufra una baja laboral
10. Que un miembro del equipo deje la carrera
11. Planificar sprints con tamaños de tareas poco realistas
12. Desarrollo de funcionalidades incorrecto
13. Ausencia de uno o varios miembros del equipo por enfermedad
14. Poca frecuencia de commits, que se traduce en una gran dificultad a la hora de hacer merges
15. Alta dependencia de IAs generativas
16. Errores de compatibilidad entre el código de cada miembro del equipo
17. Requisitos (o criterios de aceptación) mal definidos
18. Que alguno de los integrantes del proyecto no pueda acceder a entornos de programación como Visual Studio

| **Gravedad \\ Probabilidad** | **Frecuente** | **Probable** | **Ocasional** | **Remoto** | **Improbable** |
|-------------------------------|:-----------------:|:----------------:|:-----------------:|:---------------:|:------------------:|
| **Catastrófico** | 1 | 2 | 3 | 4 | 5 |
| **Crítico** | 6 | 7 | 8 | 9 | 10 |
| **Serio** | 11 | 12 | 13 | 14 |  |
| **Menor** | 15 |  | 16 |  |  |
| **Despreciable** |  |  | 17 |  | 18 |

## 3. Reducción, supervisión y gestión del riesgo
### 3.1 Riesgo 1 - Falta de conocimientos extensos en cualquiera de los lenguajes utilizados

**3.1.1 Reducción:** Fomentar el aprendizaje previo mediante tutoriales, documentación oficial y pequeñas prácticas individuales antes de abordar tareas críticas del proyecto.

**3.1.2 Supervisión:** Revisar periódicamente el progreso de cada miembro para detectar dificultades técnicas y reasignar tareas si es necesario.

**3.1.3 Gestión:** Si después de 1 semana del último sprint, un miembro no puede alcanzar el nivel requerido, se redistribuirán sus tareas críticas a otros miembros y se le asignarán tareas de menor complejidad técnica, tales como documentación, testing, etc.

### 3.2 Riesgo 2 - No poder implementar la parte de juegos cooperativos en línea

**3.2.1 Reducción:** Diseñar una arquitectura modular que permita aislar la funcionalidad de red, facilitando pruebas tempranas y el uso de bibliotecas consolidadas.

**3.2.2 Supervisión:** Establecer hitos específicos para la comunicación cliente-servidor y realizar revisiones semanales del estado de la conexión y sincronización.

**3.2.3 Gestión:** Si para el sprint 4 el sistema cooperativo no se logra implementar a tiempo, se activará el plan alternativa: ofrecer un modo local, offline, por turnos en un mismo dispositivo, manteniendo la jugabilidad base pero eliminando la conectividad online.

### 3.3 Riesgo 3 - Falta de tiempo para poder desarrollar el software necesario en el cuatrimestre

**3.3.1 Reducción:** Elaborar una planificación realista desde el inicio, priorizando las funcionalidades esenciales y definiendo un calendario con márgenes para imprevistos. Dividir el trabajo en tareas pequeñas y alcanzables.

**3.3.2 Supervisión:** Revisar semanalmente el progreso del proyecto durante las reuniones de equipo y comparar el avance real con la planificación inicial.

**3.3.3 Gestión:** Si se detecta retraso significativo (superior al 30% en cualquier sprint), se eliminarán 3 funcionalidades secundarias (2 _Could_ y 1 _Should_), seleccionadas por votación del equipo basándose en el valor que aporta para el producto, todas las _Won't_ y se eliminarán características que no comprometan la funcionalidad principal, priorizando funciones clasificadas como _Must_. Además, el equipo se dedicará 3 horas extra cada semana hasta recuperar el cronograma.

### 3.6 Riesgo 6 - Mala estimación del tiempo necesario o el tamaño de desarrollo de una historia de usuario

**3.6.1 Reducción:** Realizar una estimación colaborativa de tiempos y basarse en la velocidad observada de sprints anteriores usando nuestra sección de "Calendario".

**3.6.2 Supervisión:** Evaluar al final de cada sprint si las estimaciones fueron realistas y ajustar la metodología en función de los resultados obtenidos.

**3.6.3 Gestión:** Si en dos sprints consecutivos se detecta una desviación considerable (<70% completitud), se reestructurará el backlog priorizando funcionalidades "Must", se aplazarán las tareas _Should_ y _Could_ menos prioritarias y se eliminarán las _Won't_

### 3.7 Riesgo 7 - Que todo el equipo tenga menos tiempo por motivo de exámenes o entregas

**3.7.1 Reducción:** Planificar los sprints teniendo en cuenta los distintos exámenes y otros factores que pueden tener mucha influencia en el tiempo que todos los miembros del grupo invierten en el proyecto.

**3.7.2 Supervisión:** Revisar que la mayoría de las tareas propuestas dentro de un sprint se hayan podido terminar.

**3.7.3 Gestión:** Durante periodos de exámenes, la carga de trabajo se reducirá al 50%, enfocándose únicamente en resolver deuda técnica y bugs críticos, sin desarollar niguna nueva funcionalidad que no sea _Must_. Si el retraso que provoca este riesgo es significativo, se implementará la gestión del riesgo 3.3

## 4. Planificación temporal
Para poder controlar y evitar los riesgos seleccionados, al inicio de los sprints revisaremos el estado de dichos riesgos para poder actuar en caso de que alguno esté sucediendo. Esto se hará a la vez que la retrospectiva y la planificación del sprint, cada dos viernes después de clase.

## 5. Resumen
Hemos identificado algunos de los muchos riesgos que pueden aparecer en nuestro proyecto, y los hemos dividido según probabilidad de que sucedan y gravedad de sus consecuencias. A partir de ello y utilizando la regla de Pareto, hemos desarrollado un plan de reducción, supervisión y gestión para los riesgos más significativos, con el fin de poder evitar y reaccionar ante la aparición de alguno de ellos de una forma mucho más eficiente.