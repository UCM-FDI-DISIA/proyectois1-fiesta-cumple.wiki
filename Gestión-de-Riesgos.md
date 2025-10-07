## 1. Introducción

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
12. Mala estimación del tiempo necesario para desarrollar o el tamaño de una historia de usuario
13. Requisitos (o criterios de aceptación) mal definidos
14. Alta dependencia de IAs generativas

| **Gravedad \\ Probabilidad** | **Frecuente (F)** | **Probable (P)** | **Ocasional (O)** | **Remoto (R)** | **Improbable (I)** |
|-------------------------------|:-----------------:|:----------------:|:-----------------:|:---------------:|:------------------:|
| **Catastrófico (Cat)** | 1 | 2 | 3 | 4 | 5 |
| **Crítico (Crit)** |  |  |  |  | 6 |
| **Serio (S)** |  | 8 | 7 | 9 |  |
| **Menor (M)** | 10, 12 |  | 11 |  |  |
| **Despreciable (N)** | 14 |  | 13 |  |  |

## 3. Reducción, supervisión y gestión del riesgo
### 3.1 Riesgo 1 — Falta de conocimientos extensos en cualquiera de los lenguajes utilizados

**3.1.1 Reducción:** Fomentar el aprendizaje previo mediante tutoriales, documentación oficial y pequeñas prácticas individuales antes de abordar tareas críticas del proyecto.

**3.1.2 Supervisión:** Revisar periódicamente el progreso de cada miembro para detectar dificultades técnicas y reasignar tareas si es necesario.

**3.1.3 Gestión:** En caso de que un miembro no pueda alcanzar el nivel requerido, redistribuir su carga hacia otros miembros y centrar su participación en áreas de menor complejidad técnica.

### 3.2 Riesgo 2 — No poder implementar la parte de juegos cooperativos en línea

**3.2.1 Reducción:** Diseñar una arquitectura modular que permita aislar la funcionalidad de red, facilitando pruebas tempranas y el uso de bibliotecas consolidadas.

**3.2.2 Supervisión:** Establecer hitos específicos para la comunicación cliente-servidor y realizar revisiones semanales del estado de la conexión y sincronización.

**3.2.3 Gestión:** Si el sistema cooperativo no se logra implementar a tiempo, ofrecer una versión alternativa offline o de turnos locales que mantenga la jugabilidad esencial.

### 3.4 Riesgo 4 — Incapacidad para poder comunicar dos usuarios entre ellos a través de un servidor

**3.4.1 Reducción:** Emplear frameworks y APIs conocidas (por ejemplo, sockets de alto nivel o servicios de backend gestionado) y probar la comunicación desde etapas tempranas.

**3.4.2 Supervisión:** Monitorizar la estabilidad del servidor en cada sprint e incluir pruebas automatizadas de conexión entre clientes.

**3.4.3 Gestión:** Implementar una alternativa de comunicación indirecta (por ejemplo, intercambio de datos asíncrono o mensajes locales) para mantener la funcionalidad básica del proyecto.

### 3.5 Riesgo 5 — Que se repita otro apagón durante una sesión crítica de programación

**3.5.1 Reducción:** Trabajar en entornos con respaldo energético (baterías portátiles, portátiles con autonomía suficiente) y realizar commits frecuentes al repositorio remoto.

**3.5.2 Supervisión:** Verificar regularmente que el trabajo se sincroniza correctamente con GitHub y que ningún miembro depende exclusivamente de un entorno local.

**3.5.3 Gestión:** En caso de pérdida de progreso, restaurar versiones anteriores del código desde Git y reorganizar el sprint para priorizar la recuperación del trabajo afectado.

### 3.10 Riesgo 10 — Planificar sprints con tamaños de tareas poco realistas

**3.10.1 Reducción:** Realizar una estimación colaborativa de tiempos usando técnicas como Planning Poker y basarse en la velocidad observada de sprints anteriores.

**3.10.2 Supervisión:** Revisar al final de cada sprint el grado de cumplimiento de tareas y ajustar el tamaño de los siguientes en función del rendimiento real.

**3.10.3 Gestión:** Si se detecta una desviación considerable, reestructurar el backlog priorizando funcionalidades críticas y aplazando tareas accesorias.

### 3.13 Riesgo 13 — Requisitos (o criterios de aceptación) mal definidos

**3.13.1 Reducción:** Aclarar los requisitos con el cliente o responsable antes de comenzar el desarrollo, documentándolos claramente y validándolos en reuniones de equipo.

**3.13.2 Supervisión:** Revisar la coherencia de los criterios de aceptación en cada iteración y comprobar que los entregables cumplen con ellos.

**3.13.3 Gestión:** Si se detectan ambigüedades en mitad del desarrollo, redefinir los requisitos afectados y comunicar los cambios a todo el equipo antes del siguiente sprint.

## 4. Planificación temporal

## 5. Resumen