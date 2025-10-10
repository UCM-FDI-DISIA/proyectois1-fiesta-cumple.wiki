## 1. Introducción
Este apartado de gestión de riesgos tiene como objetivo identificar, analizar y mitigar los posibles eventos que puedan afectar al desarrollo de nuestro proyecto. Esta sección describe los principales riesgos detectados, su probabilidad y gravedad, así como las medidas de reducción, supervisión y gestión propuestas, con el fin de aumentar la credibilidad y profesionalidad de nuestro producto.

## 2. Priorización de riesgos del proyecto
1. Falta de conocimientos extensos en cualquiera de los lenguajes utilizados
2. No poder implementar la parte de juegos cooperativos en línea
3. Falta de tiempo para poder desarrollar el software necesario en el cuatrimestre
4. Incapacidad para poder comunicar dos usuarios entre ellos a través de un servidor
5. Que se repita otro apagón durante una sesión crítica de programación
6. Mala estimación del tiempo necesario o el tamaño de desarrollo de una historia de usuario
7. Poca frecuencia de commits, que se traduce en una gran dificultad a la hora de hacer merges
8. Que la visión del proyecto sufra muchos cambios
9. Que nuestro scrum master (el profesor) sufra una baja laboral
10. Que un miembro del equipo deje la carrera
11. Planificar sprints con tamaños de tareas poco realistas
12. Desarrollo de funcionalidades incorrecto
13. Ausencia de uno o varios miembros del equipo por enfermedad
14. Todo el equipo tenga menos tiempo por motivo de exámenes o entregas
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

**3.1.3 Gestión:** En caso de que un miembro no pueda alcanzar el nivel requerido, redistribuir su carga hacia otros miembros y centrar su participación en áreas de menor complejidad técnica.

### 3.2 Riesgo 2 - No poder implementar la parte de juegos cooperativos en línea

**3.2.1 Reducción:** Diseñar una arquitectura modular que permita aislar la funcionalidad de red, facilitando pruebas tempranas y el uso de bibliotecas consolidadas.

**3.2.2 Supervisión:** Establecer hitos específicos para la comunicación cliente-servidor y realizar revisiones semanales del estado de la conexión y sincronización.

**3.2.3 Gestión:** Si el sistema cooperativo no se logra implementar a tiempo, ofrecer una versión alternativa offline o de turnos locales que mantenga la jugabilidad esencial.

### 3.3 Riesgo 3 - Falta de tiempo para poder desarrollar el software necesario en el cuatrimestre

**3.3.1 Reducción:** Elaborar una planificación realista desde el inicio, priorizando las funcionalidades esenciales y definiendo un calendario con márgenes para imprevistos. Dividir el trabajo en tareas pequeñas y alcanzables.

**3.3.2 Supervisión:** Revisar semanalmente el progreso del proyecto durante las reuniones de equipo y comparar el avance real con la planificación inicial.

**3.3.3 Gestión:** Si se detecta retraso significativo, reducir el alcance del proyecto eliminando funcionalidades secundarias o simplificando características sin comprometer la funcionalidad principal, priorizando funciones clasificadas como _Must_

### 3.10 Riesgo 10 - Planificar sprints con tamaños de tareas poco realistas

**3.10.1 Reducción:** Realizar una estimación colaborativa de tiempos y basarse en la velocidad observada de sprints anteriores usando nuestra sección de "Calendario".

**3.10.2 Supervisión:** Revisar al final de cada sprint el cumplimiento de tareas y ajustar el tamaño de los siguientes en función del rendimiento real.

**3.10.3 Gestión:** Si se detecta una desviación considerable, reestructurar el backlog priorizando funcionalidades "Must" y aplazando tareas "Should" o "Won't".

### 3.6 Riesgo 6 - Mala estimación del tiempo necesario o el tamaño de desarrollo de una historia de usuario

**3.6.1 Reducción:** Usar técnicas de estimación en grupo (como *Planning Poker* o comparación con tareas anteriores) y basarse en datos de sprints previos para mejorar la precisión.

**3.6.2 Supervisión:** Evaluar al final de cada sprint si las estimaciones fueron realistas y ajustar la metodología en función de los resultados obtenidos.

**3.6.3 Gestión:** Si se repiten desviaciones grandes, reestructurar las historias de usuario dividiéndolas en tareas más pequeñas o ajustando la velocidad de trabajo del equipo.

### 3.7 Riesgo 7 - Poca frecuencia de commits, que se traduce en una gran dificultad a la hora de hacer merges

**3.7.1 Reducción:** Establecer la norma de realizar *commits* frecuentes y pequeños, y de subir cambios al repositorio remoto al final de cada sesión de trabajo.

**3.7.2 Supervisión:** Revisar la actividad del repositorio semanalmente para comprobar que todos los miembros están realizando *commits* de manera constante.

**3.7.3 Gestión:** Si algún miembro acumula demasiados cambios sin subirlos, realizar sesiones de integración asistida para resolver conflictos y reforzar la práctica de trabajo colaborativo.



## 4. Planificación temporal

## 5. Resumen