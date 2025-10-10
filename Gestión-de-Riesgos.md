## 1. Introducción
Este apartado de gestión de riesgos tiene como objetivo identificar, analizar y mitigar los posibles eventos que puedan afectar al desarrollo de nuestro proyecto. Esta sección describe los principales riesgos detectados, su probabilidad y gravedad, así como las medidas de reducción, supervisión y gestión propuestas, con el fin de aumentar la credibilidad y profesionalidad de nuestro producto.

## 2. Priorización de riesgos del proyecto
1. Falta de conocimientos extensos en cualquiera de los lenguajes utilizados
2. No poder implementar la parte de juegos cooperativos en línea
3. Falta de tiempo para poder desarrollar el software necesario en el cuatrimestre
4. Incapacidad para poder comunicar dos usuarios entre ellos a través de un servidor
5. Que se repita otro apagón durante una sesión crítica de programación
6. Que un miembro del equipo deje la carrera
7. Ausencia de uno o varios miembros del equipo por enfermedad
8. Desarrollo de funcionalidades incorrecto
9. Todo el equipo tenga menos tiempo por motivo de exámenes o entregas
10. Planificar sprints con tamaños de tareas poco realistas
11. Errores de compatibilidad entre el código de cada miembro del equipo
12. Mala estimación del tiempo necesario o el tamaño de desarrollo de una historia de usuario
13. Requisitos (o criterios de aceptación) mal definidos
14. Alta dependencia de IAs generativas
15. Poca frecuencia de _commits_, que se traduce en una gran dificultad a la hora de hacer _merges_
16. Que nuestro scrum master (el profesor) sufra una baja laboral
17. Que la visión del proyecto sufra muchos cambios
18. Que alguno de los integrantes del proyecto no pueda acceder a entornos de programación como el Visual Studio

| **Gravedad \\ Probabilidad** | **Frecuente** | **Probable** | **Ocasional** | **Remoto** | **Improbable** |
|-------------------------------|:-----------------:|:----------------:|:-----------------:|:---------------:|:------------------:|
| **Catastrófico** | 1 | 2 | 3 | 4 | 5 |
| **Crítico** | 12 | 15 | 17 | 16 | 6 |
| **Serio** | 10 | 8 | 7 | 9 |  |
| **Menor** | 14 |  | 11 |  |  |
| **Despreciable** |  |  | 13 |  | 18 |

## 3. Reducción, supervisión y gestión del riesgo
### 3.1 Riesgo 1 - Falta de conocimientos extensos en cualquiera de los lenguajes utilizados

**3.1.1 Reducción:** Fomentar el aprendizaje previo mediante tutoriales, documentación oficial y pequeñas prácticas individuales antes de abordar tareas críticas del proyecto.

**3.1.2 Supervisión:** Revisar periódicamente el progreso de cada miembro para detectar dificultades técnicas y reasignar tareas si es necesario.

**3.1.3 Gestión:** En caso de que un miembro no pueda alcanzar el nivel requerido, redistribuir su carga hacia otros miembros y centrar su participación en áreas de menor complejidad técnica.

### 3.2 Riesgo 2 - No poder implementar la parte de juegos cooperativos en línea

**3.2.1 Reducción:** Diseñar una arquitectura modular que permita aislar la funcionalidad de red, facilitando pruebas tempranas y el uso de bibliotecas consolidadas.

**3.2.2 Supervisión:** Establecer hitos específicos para la comunicación cliente-servidor y realizar revisiones semanales del estado de la conexión y sincronización.

**3.2.3 Gestión:** Si el sistema cooperativo no se logra implementar a tiempo, ofrecer una versión alternativa offline o de turnos locales que mantenga la jugabilidad esencial.

### 3.4 Riesgo 4 - Incapacidad para poder comunicar dos usuarios entre ellos a través de un servidor

**3.4.1 Reducción:** Empezar pronto con las pruebas de comunicación entre usuarios y usar ejemplos o plantillas sencillas para entender cómo funciona la conexión. Dividir esta parte en pequeñas tareas para detectar problemas rápidamente.

**3.4.2 Supervisión:** Comprobar en cada sprint que los usuarios pueden conectarse y enviarse información básica. Hacer pruebas periódicas para asegurarse de que sigue funcionando.

**3.4.3 Gestión:** Si la comunicación directa entre usuarios no funciona, optar por una versión más simple (por ejemplo, que los datos se intercambien de forma local o simulada) para que el juego o la aplicación siga siendo funcional.

### 3.5 Riesgo 5 - Que se repita otro apagón durante una sesión crítica de programación

**3.5.1 Reducción:** Trabajar en entornos con respaldo energético (como portátiles con autonomía suficiente) y realizar commits frecuentes al repositorio remoto.

**3.5.2 Supervisión:** Verificar regularmente que el trabajo se sincroniza correctamente con GitHub y que ningún miembro depende exclusivamente de un entorno local.

**3.5.3 Gestión:** En caso de pérdida de progreso, restaurar versiones anteriores del código desde Git y reorganizar el sprint para priorizar la recuperación del trabajo afectado.

### 3.10 Riesgo 10 - Planificar sprints con tamaños de tareas poco realistas

**3.10.1 Reducción:** Realizar una estimación colaborativa de tiempos y basarse en la velocidad observada de sprints anteriores usando nuestra sección de "Calendario".

**3.10.2 Supervisión:** Revisar al final de cada sprint el cumplimiento de tareas y ajustar el tamaño de los siguientes en función del rendimiento real.

**3.10.3 Gestión:** Si se detecta una desviación considerable, reestructurar el backlog priorizando funcionalidades "Must" y aplazando tareas "Should" o "Won't".

### 3.13 Riesgo 13 - Requisitos (o criterios de aceptación) mal definidos

**3.13.1 Reducción:** Asegurar una definición clara y consensuada de los requisitos dentro del equipo, revisándolos conjuntamente antes de iniciar cada sprint. Documentar las funcionalidades acordadas en la wiki y validar su coherencia con los objetivos generales del proyecto.

**3.13.2 Supervisión:** Revisar la coherencia de los criterios de aceptación en cada iteración y comprobar que los entregables cumplen con ellos.

**3.13.3 Gestión:** Si se detectan ambigüedades en mitad del desarrollo, redefinir los requisitos afectados y comunicar los cambios a todo el equipo antes del siguiente sprint.

## 4. Planificación temporal

## 5. Resumen