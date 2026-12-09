# 📝 Autoevaluación del Proyecto
En esta sección de la wiki de nuestro proyecto recogemos nuestra valoración del trabajo desarrollado a lo largo de la asignatura. El propósito de esta autoevaluación es analizar de forma crítica el proceso seguido, los desafíos que hemos tenido que afrontar y los conocimientos y competencias adquiridos durante su realización.

A través de esta reflexión, evaluamos tanto el desempeño del equipo como la contribución individual de cada integrante, destacando los aspectos que han funcionado correctamente y aquellos que podrían mejorarse en futuros proyectos. Asimismo, esta valoración nos permite medir el impacto que la asignatura ha tenido en nuestra formación y crecimiento como futuros profesionales de la ingeniería del software.

En este espacio encontraréis:
* **Autoevaluación grupal:** análisis y reflexión sobre el desempeño del equipo. A través de esta reflexión, analizamos el grado de cumplimiento de los objetivos planteados, la eficacia de la organización interna, la distribución de tareas y la capacidad del grupo para afrontar los distintos retos surgidos durante el desarrollo del proyecto.

* **Autoevaluación individual:** valoración personal del trabajo realizado. El objetivo es analizar nuestra implicación en las diferentes tareas desarrolladas, el cumplimiento de las responsabilidades asignadas y la manera en la que hemos colaborado con el resto del equipo para alcanzar los objetivos establecidos. Asimismo, esta autoevaluación nos permite identificar los conocimientos y habilidades que hemos adquirido durante el desarrollo del proyecto.
---

---
## 📓 Diario de proyecto

Resumen cronológico del proyecto, desde la creación del repositorio hasta la entrega. Las fechas de integración son las de las pull requests en `develop`. Las decisiones de cada iteración están en `DECISIONS.md` y las reuniones en [Actas de reuniones](Actas-de-Reuniones).

### 🧭 Fase 1 · Inicio y organización (1 al 5 de noviembre)

| Fecha | Qué ocurrió |
|---|---|
| 01/10 | Se crea el repositorio. El 05/10 se añade la plantilla de issues de caso de uso y el 08/10 el README con el equipo. |
| 11/10 | Primera decisión del proyecto (D-001): un único repositorio con estructura Maven multimódulo. |
| 26/10 | Se integra la estructura Maven ([PR #6](https://github.com/SheilaCS/ISO2-2026-C201/pull/6)) y la wiki de requisitos y casos de uso ([PR #4](https://github.com/SheilaCS/ISO2-2026-C201/pull/4)). |
| 27/10 | **Acta 1.** El equipo de siete personas se organiza en un trío y dos parejas, para trabajar en paralelo en las iteraciones 1, 2 y 3. Se acuerda usar una misma herramienta de IA de referencia. |
| 06/11 | Termina la Iteración 0 y se integra la Iteración 1, inicio de sesión ([PR #35](https://github.com/SheilaCS/ISO2-2026-C201/pull/35)). |

### 🔧 Fase 2 · Primeras iteraciones (5 al 24 de noviembre)

| Fecha | Qué ocurrió |
|---|---|
| 05/11 | **Acta 2.** Se separan las tareas de teoría y de laboratorio. Las iteraciones 2 y 3 ya tienen código de cliente y servidor. |
| 10/11 | **Acta 3.** Se reparten las iteraciones 4, 5 y 6. Se revisan las pruebas JUnit de las iteraciones 1 a 3. |
| 16/11 | Se integran en `develop` las iteraciones 2, 3 (cliente) y 5. |
| 17/11 | **Acta 4.** Se fija un mínimo del 75 % de cobertura con JaCoCo, se decide renombrar las carpetas por funcionalidad y se presenta el segundo trabajo teórico (testing). |
| 19/11 | Se integran la Iteración 3 ([PR #45](https://github.com/SheilaCS/ISO2-2026-C201/pull/45)) y la 6 ([PR #46](https://github.com/SheilaCS/ISO2-2026-C201/pull/46)). |
| 20/11 | Se sube el primer trabajo teórico. |
| 21/11 | Se integran la Iteración 9 ([PR #52](https://github.com/SheilaCS/ISO2-2026-C201/pull/52)), el servidor de la 4 y las pruebas de la pantalla de inicio de sesión. |
| 23/11 | Se integra el cliente de la Iteración 4 ([PR #53](https://github.com/SheilaCS/ISO2-2026-C201/pull/53)). |
| 24/11 | **Acta 5.** Se organiza el segundo trabajo teórico en tres problemas, con tres repositorios. Se integran las iteraciones 2, 5 y 8, que se corregirían días después. |

### 🏗️ Fase 3 · Construcción del MVP (25 al 30 de noviembre)

| Fecha | Qué ocurrió |
|---|---|
| 25/11 | Se integran las iteraciones 7 y 12. |
| 26/11 | Se integran las iteraciones 11, 15 y 18. |
| 28 al 30/11 | **Corrección de errores de requisitos.** Al contrastar las iteraciones con el enunciado se ve que la 11 implementaba roles en lugar de auditoría y que la 8 implementaba informes de mantenimiento, que no existen en el enunciado. Se corrigen las iteraciones 2 ([PR #82](https://github.com/SheilaCS/ISO2-2026-C201/pull/82)), 5 ([PR #83](https://github.com/SheilaCS/ISO2-2026-C201/pull/83)), 8 ([PR #84](https://github.com/SheilaCS/ISO2-2026-C201/pull/84) y [#87](https://github.com/SheilaCS/ISO2-2026-C201/pull/87)) y 11 ([PR #81](https://github.com/SheilaCS/ISO2-2026-C201/pull/81)). Se integra la Iteración 10 el 28/11. |
| 30/11 | Se integran las iteraciones 13 y 14. Se publican la evaluación de calidad y la auditoría de la v1.0.0. |
| 30/11 | **Release v1.0.0 (MVP).** Se publica con los casos de uso 1 a 15 y 18 ([PR #92](https://github.com/SheilaCS/ISO2-2026-C201/pull/92)), adelantando a ella los que estaban previstos para versiones posteriores. |

### 🧪 Fase 4 · Casos de uso restantes y refuerzo de pruebas (1 al 6 de diciembre)

| Fecha | Qué ocurrió |
|---|---|
| 01/12 | **Acta 6.** Se revisan las desviaciones de la planificación y se pide documentar el uso de IA en `DECISIONS.md`. Se integra la Iteración 16. |
| 01 y 02/12 | Se añaden pruebas con clases de equivalencia y pairwise a las iteraciones 3, 6, 9, 12, 15 y 18 ([PR #99](https://github.com/SheilaCS/ISO2-2026-C201/pull/99)), a la 10 ([PR #101](https://github.com/SheilaCS/ISO2-2026-C201/pull/101)) y a la 16 ([PR #102](https://github.com/SheilaCS/ISO2-2026-C201/pull/102)), sin tocar el código ni la v1.0.0. |
| 04/12 | Se integran la Iteración 19 ([PR #103](https://github.com/SheilaCS/ISO2-2026-C201/pull/103)) y la 17. Se amplían las pruebas de la Iteración 1. |
| 05/12 | Se integran las iteraciones 20 y 22. |
| 06/12 | Se corrigen el puerto del CDU19, la interfaz de notificaciones, los datos de demostración de la lista de espera y la autenticación de los servidores de citas, agendas y Mis citas ([PR #120](https://github.com/SheilaCS/ISO2-2026-C201/pull/120), hallazgos H-01 y H-02). Se publica el manual de usuario. Se revisa el plan de releases: la v1.2.0 no se liberará y los casos de uso 19 a 22 pasan a la v1.1.0. |

### 🏁 Fase 5 · Cierre (7 de diciembre en adelante)

| Fecha | Qué ocurrió |
|---|---|
| 07/12 | Se integra la Iteración 21 ([PR #123](https://github.com/SheilaCS/ISO2-2026-C201/pull/123)) con 131 pruebas propias. `mvn clean verify` termina con 1404 pruebas en el servidor y 952 en el cliente, sin fallos. |
| 07/12 | **Repositorios del segundo trabajo teórico.** Se detecta que las ramas con las pruebas se habían creado desde `develop` en lugar de `main`. Se rehace el flujo en los tres repositorios: la release lleva solo el código y las pruebas llegan a `main` mediante un hotfix. |
| 07/12 | **Corrección en el repositorio principal.** Las nueve ramas `hotfix/` que salían de `develop` se renombran a `bugfix/`. Se documenta en `DECISIONS.md`. |
| 07 y 08/12 | Se redacta `Plan.md`, la guía común de trabajo, y se actualizan las cabeceras de las iteraciones y los informes de cobertura. |
| 08/12 | **Acta 7.** Se revisan el renombrado de las ramas `bugfix`, `Plan.md`, las autoevaluaciones, el diario y los informes de cobertura, y se fija la release para el 11/12 si todo está correcto. Se completa la documentación de la Iteración 22 y los 22 casos de uso quedan integrados en `develop`. |
| 09/12 | **Revisión de la profesora.** Pide actualizar la tabla de iteraciones y ajustar el plan a la entrega, completar las autoevaluaciones, cerrar las issues, añadir las horas reales y separar el cliente del servidor con un módulo común. También pide que las ramas que salen de `develop` sean `bugfix` y que no se creen ramas desde la web. |
| 09/12 | **Módulo común.** El cliente deja de usar clases internas del servidor: se crea el módulo `comun` y el inicio de sesión pasa a hacerse por HTTP ([PR #128](https://github.com/SheilaCS/ISO2-2026-C201/pull/128)). Se actualizan la wiki y el manual. |
| 11/12 | **Release v1.1.0.** Se publica con los casos de uso 16, 17 y 19 a 22, el módulo común y las correcciones posteriores a la v1.0.0. Con ella el sistema queda completo, con los 22 casos de uso. |
| 15/12 *(prevista)* | Fecha de entrega. |

### 📌 Lo que muestra el diario

- El ritmo del proyecto se aceleró desde el 24/11. Parte de las iteraciones previstas para diciembre ya estaban terminadas antes de la v1.0.0.
- Los mayores esfuerzos de corrección fueron los errores de requisitos (28 al 30/11) y la seguridad de los servidores (23/11 y 06/12).
- Varios problemas de organización, como el flujo de ramas, la documentación tardía o el uso de la IA, se detectaron al cerrar y están recogidos como lecciones en `Plan.md`.
- La revisión de la profesora del 09/12 detectó que el cliente dependía de clases internas del servidor. Corregirlo exigió crear un módulo común y cambiar el inicio de sesión, y por eso conviene revisar la arquitectura antes del cierre y no al final.

---

## 📋 Evaluación individual

### 👤 Yasmine Hamzat — Pareja B 

#### 🎯 Responsabilidades asumidas

Dentro de la pareja B me he encargado principalmente de la **implementación** del cliente y del servidor de nuestros casos de uso, mientras que Miriam se ha encargado de las **pruebas**, siguiendo la norma del equipo de que quien implementa una parte no la prueba. Los requisitos, el análisis y el diseño los hemos realizado entre las dos.

| Iteración | Caso de uso | Requisito | Mi papel |
|---|---|---|---|
| It2 | CDU2 · Solicitar prueba diagnóstica | RF06 | Implementación y corrección |
| It5 | CDU5 · Configurar parámetros | RF17 | Implementación y corrección |
| It8 | CDU8 · Informes e imágenes | RF09 | Implementación (rehecha) |
| It11 | CDU11 · Auditoría | RF19 | Implementación y corrección |
| It14 | CDU14 · Estado de solicitudes y agendas | RF08 | Implementación completa |
| It17 | CDU17 · Consultar seguimiento (paciente) | RF22 | Implementación completa |
| It20 | CDU20 · Informes operativos | RF16 | Implementación completa |

Además, he participado en:

- La documentación de nuestras iteraciones en la wiki y en `DECISIONS.md`.
- Los diagramas de análisis, diseño y secuencia, obtenidos mediante ingeniería inversa del código.
- La tabla de seguimiento de iteraciones y releases de la página de Planificación.

#### ✅ Aspectos positivos

- **Detección y corrección de errores en los requisitos.** Al revisar nuestras iteraciones con el enunciado y la página de requisitos, detectamos que varias no correspondían a su requisito: la Iteración 11 implementaba la gestión de roles y permisos (RF18, que es del CDU10) en lugar de la auditoría (RF19), y la Iteración 8 implementaba informes de mantenimiento de equipos, que no existen en el enunciado, en lugar de los informes e imágenes de pacientes (RF09). También corregí el CDU2, al que le faltaban la indicación clínica y la justificación que exige el RF06, y el CDU5, que no organizaba los parámetros por las categorías del RF17.
- **Seguridad.** En las versiones iniciales, el rol lo enviaba el cliente, de modo que cualquiera podía acceder escribiendo "ADMINISTRADOR". En las correcciones, todos mis servidores identifican al usuario con el servicio de autenticación del CDU1 y comprueban sus permisos con el servicio de roles del CDU10, respondiendo con los códigos HTTP adecuados (400, 401, 403, 404 y 503).
- **Integración sin romper el trabajo de los demás.** En la Iteración 14 diseñé el módulo para que consultara por HTTP los servidores de solicitudes, citas, realizaciones y agendas sin modificar ninguno de ellos, siguiendo la misma pauta que el CDU12 y el requisito RNF-MAN-07.
- **Trazabilidad.** He mantenido enlazados los issues, las pull requests, `DECISIONS.md` y las páginas de la wiki, y he dejado documentadas las limitaciones conocidas de cada iteración.

#### ⚠️ Aspectos a mejorar

- **Revisar los requisitos antes de implementar.** Los errores de las iteraciones 8 y 11 se habrían evitado comprobando desde el principio el número de RF, el actor y las dependencias en la página de requisitos. Corregirlos después supuso rehacer código, pruebas, diagramas y documentación.
- **Documentar al terminar cada iteración.** En algunas páginas quedaron datos incompletos o mal copiados (fechas y duraciones reales), que hubo que revisar más tarde.
- **Control de versiones.** Al principio no subíamos la versión de los módulos con cada caso de uso ni publicábamos las releases en `main`. También debo asegurarme de hacer los commits con la cuenta de la universidad.
- **Planificación.** Varias de mis iteraciones terminaron más tarde de lo previsto, sobre todo por las correcciones, y debería haber avisado antes al equipo para registrarlo en las actas.

#### 🤖 Uso de la inteligencia artificial

He utilizado un agente de IA (Claude) como apoyo para:

- Generar una propuesta del código corregido de cliente y servidor.
- Redactar los textos de `DECISIONS.md` y de la wiki.
- Obtener los diagramas en PlantUML para importarlos en Visual Paradigm.

Todo lo generado lo he revisado y probado antes de subirlo: he ejecutado los servidores y las pantallas, he comprobado los casos de error (credenciales incorrectas, usuarios sin permiso, datos vacíos) y he corregido los diagramas tras importarlos. La IA me ha ahorrado tiempo de implementación, pero también me ha enseñado que no basta con aceptar su propuesta: hay que contrastarla siempre con los requisitos y con el código real del proyecto.

#### 📚 Aprendizajes

- Aplicar el **Proceso Unificado** en la práctica: cada iteración pasa por requisitos, análisis, diseño, implementación y pruebas, y los errores de una fase arrastran a todas las demás.
- Trabajar con **Git Flow**: ramas `feature`, pull requests revisadas, resolución de conflictos y la importancia de mantener actualizada cada rama con `develop`.
- Diseñar con **interfaces** para reducir el acoplamiento entre casos de uso y poder probar cada parte por separado.
- Hacer **ingeniería inversa** del código para obtener diagramas coherentes con la implementación.
- La importancia de la **gestión de la configuración**: versiones, releases y trazabilidad entre requisitos, código, pruebas y documentación.
- Coordinarme con mi compañera y con el resto de grupos, sobre todo cuando un caso de uso depende de otro.

#### 🏁 Valoración global

Valoro positivamente mi participación en el proyecto. Me he implicado en todas las iteraciones de nuestra pareja y he asumido la corrección de los errores cuando los detectamos, aunque reconozco que muchos se habrían evitado con una revisión más cuidadosa de los requisitos al inicio. La experiencia me ha servido para entender que el trabajo no termina cuando el código funciona: tiene que cumplir el requisito, estar probado, documentado y reflejado en Git.

**Calificación que me otorgo:** 8/10.

## 👤 Miriam Gómez Palomares - Pareja B
### 🎯 Responsabilidades asumidas

Dentro de la pareja B me he encargado principalmente de la implementación de pruebas, validación de resultados, análisis de cobertura y corrección de errores detectados durante el proceso de testing, mientras que Yasmine se ha centrado principalmente en la implementación de los casos de uso. Siguiendo la organización del equipo, quien desarrollaba una funcionalidad no era la encargada principal de probarla. Los requisitos, el análisis y el diseño los hemos realizado conjuntamente.

Iteración | Caso de uso | Requisito | Mi papel
-- | -- | -- | --
It2 | CDU2 · Solicitar prueba diagnóstica | RF06 | Implementación de pruebas y corrección
It5 | CDU5 · Configurar parámetros | RF17 | Implementación de pruebas y corrección
It8 | CDU8 · Informes e imágenes | RF09 | Implementación de pruebas y corrección
It11 | CDU11 · Auditoría | RF19 | Implementación de pruebas al completo
It14 | CDU14 · Estado de solicitudes y agendas | RF08 | Implementación de pruebas al completo
It17 | CDU17 · Consultar información sobre pruebas de seguimiento y revisiones periódicas del paciente | RF22 | Implementación de pruebas al completo
It20 | CDU20 · Generar informes operativos (ocupación, esperas y cancelaciones) | RF16 | Implementación de pruebas al completo

Además, he participado en:

* La elaboración y actualización de la documentación de pruebas en la wiki.
* La definición de clases de equivalencia, valores límite y casos de prueba.
* El análisis de resultados de cobertura mediante JaCoCo.
* La revisión de incidencias detectadas durante las pruebas y su comunicación al equipo.
* La validación de los casos de uso antes de cada entrega y release.
* La trazabilidad entre requisitos, pruebas implementadas y resultados obtenidos.

### ✅ Aspectos positivos
#### Cobertura de pruebas elevada

Además de implementar los casos de prueba derivados de las clases de equivalencia y valores seleccionados durante el análisis, amplié las baterías de tests para cubrir situaciones adicionales que no estaban contempladas inicialmente. Esto permitió incrementar significativamente la cobertura de código y, especialmente, la cobertura de ramas, detectando comportamientos que no habrían aparecido únicamente con los casos mínimos necesarios.

#### Detección temprana de errores

La ejecución continua de las pruebas facilitó la identificación de errores funcionales y de integración antes de las fases finales del proyecto. En varias iteraciones se detectaron validaciones incorrectas, respuestas HTTP incompletas y casos límite que no se habían tenido en cuenta durante la implementación inicial.

#### Mejora de la calidad del software

La incorporación progresiva de nuevas pruebas permitió aumentar la robustez de los módulos y reducir el riesgo de regresiones cuando se realizaban modificaciones. Gracias a ello, las correcciones realizadas en determinadas iteraciones pudieron verificarse rápidamente sin afectar al comportamiento ya validado.

### ⚠️ Aspectos a mejorar
#### Diseño inicial de los casos de prueba

Aunque las clases de equivalencia y los valores seleccionados permitían identificar claramente los casos principales, en algunas iteraciones no se planificaron desde el inicio suficientes escenarios alternativos y excepcionales. Esto provocó que parte de las pruebas adicionales tuvieran que añadirse más tarde.

#### Cobertura completa de ramas

La parte más compleja del proyecto ha sido conseguir una cobertura elevada respetando al mismo tiempo los casos de prueba definidos en el análisis. Alcanzar porcentajes altos de cobertura de ramas obligó a estudiar en detalle múltiples caminos de ejecución y a crear pruebas específicas para situaciones poco frecuentes.

### 🤖 Uso de la inteligencia artificial

He utilizado herramientas de inteligencia artificial como apoyo para:

* Proponer estructuras iniciales de pruebas unitarias.
* Generar ejemplos de clases de equivalencia y escenarios de prueba.
* Revisar código de test para identificar posibles casos no contemplados.
* Redactar documentación relacionada con pruebas y cobertura.
* Obtener sugerencias para mejorar los porcentajes de cobertura de ramas y decisiones.

Todo el material generado fue revisado manualmente antes de incorporarlo al proyecto. Además, cada prueba implementada fue ejecutada y validada sobre el código real del sistema para comprobar que reflejaba correctamente el comportamiento esperado. La experiencia me ha permitido comprobar que la IA puede acelerar tareas repetitivas, pero que la comprensión de los requisitos y la interpretación de los resultados siguen dependiendo del desarrollador.

### 📚 Aprendizajes

* Aplicar técnicas de testing sistemático mediante clases de equivalencia y valores límite.
* Comprender la diferencia entre cobertura de instrucciones, cobertura de líneas y cobertura de ramas.
* Utilizar JUnit 5 para el desarrollo y automatización de pruebas.
* Analizar resultados de cobertura mediante JaCoCo y detectar zonas insuficientemente probadas.
* Diseñar pruebas que validen tanto escenarios correctos como situaciones de error y casos límite.
* Trabajar con Git Flow, colaborando mediante ramas de desarrollo, pull requests y revisión de cambios.
* Entender la importancia de la trazabilidad entre requisitos, implementación y pruebas.
* Mejorar la calidad del software mediante la detección temprana de defectos y la prevención de regresiones.
* Coordinar la actividad de pruebas con el resto del equipo para validar correctamente las distintas iteraciones.

### 🏁 Valoración global

Valoro de forma positiva mi participación en el proyecto. Mi principal aportación ha estado relacionada con la validación del sistema mediante pruebas unitarias y el análisis de cobertura, tareas que han contribuido a mejorar la calidad y fiabilidad del software desarrollado. Aunque los casos de prueba principales estaban claramente definidos gracias a las clases de equivalencia y valores seleccionados, gran parte del esfuerzo consistió en ampliar las pruebas para cubrir situaciones adicionales y alcanzar mayores niveles de cobertura de código y de ramas.

Considero que el proyecto me ha permitido entender mejor la importancia del testing dentro del ciclo de desarrollo y comprobar que una funcionalidad no puede considerarse terminada únicamente porque funcione en los casos habituales. También debe estar correctamente validada, documentada y ser resistente ante situaciones inesperadas.

Calificación que me otorgo: 8/10.

## 👤 Celia Barba García — Pareja C

### 🎯 Responsabilidades asumidas

Dentro de la pareja C, junto con Sheila Calzado Salcedo, me he encargado de participar en las diferentes disciplinas del desarrollo de nuestros casos de uso: requisitos, análisis, diseño, implementación y pruebas.

Mi trabajo se ha centrado principalmente en la implementación de funcionalidades, la elaboración de pruebas, la generación de informes de cobertura y la documentación de nuestras iteraciones en la wiki. El reparto de las tareas se ha realizado respetando la norma del equipo de que quien implementa una parte del sistema no es la misma persona que realiza sus pruebas.

| Iteración | Caso de uso | Requisito | Mi papel |
|---|---|---|---|
| It3 | CDU3 · Gestionar citas | RF13 | Implementación del cliente y documentación |
| It6 | CDU6 · Gestionar agendas | RF14 | Desarrollo, pruebas y cobertura |
| It9 | CDU9 · Gestionar mis citas | RF02 | Implementación, integración y cobertura |
| It12 | CDU12 · Historial de pruebas | RF04 | Participación en las tareas de la pareja |
| It15 | CDU15 · Listas de espera y huecos | RF15 | Análisis, diagramas y documentación |
| It18 | CDU18 · Incidencias y encuestas | RF05 | Implementación, integración y documentación |
| It21 | CDU21 · Estadísticas globales | RF21 | Análisis, diagramas y documentación|

Además de las tareas asociadas a nuestras iteraciones, he participado en:

- La elaboración y actualización de las páginas de la wiki del proyecto.
- La elaboración de los diagramas de casos de uso, clases de análisis, diseño y secuencia mediante Visual Paradigm.
- La documentación de las decisiones técnicas en el fichero `DECISIONS.md`.
- La elaboración de las actas de las reuniones del equipo.
- La revisión y actualización de la planificación del proyecto.
- La generación de informes de cobertura mediante JaCoCo.
- La gestión de ramas, commits y pull requests mediante Git y GitHub.

En relación con el Plan de Gestión de Configuración, también tengo asignadas las siguientes responsabilidades:

- Suplente de la coordinación del proyecto.
- Miembro del Consejo de Control de Configuración (CCB), encargado de evaluar las peticiones de cambio y participar en la toma de decisiones relacionadas con la configuración del proyecto.

### ✅ Aspectos positivos

- **Compromiso con el proyecto.** He participado activamente en las diferentes tareas asignadas a nuestra pareja, procurando cumplir los objetivos establecidos en cada iteración y colaborando con el resto de los integrantes del equipo.

- **Calidad del software.** He dedicado especial atención a las pruebas unitarias y a los informes de cobertura, consiguiendo alcanzar una cobertura del 100 % en los módulos de cliente y servidor de las iteraciones 6 y 9. Esto me ha permitido comprender mejor la importancia de comprobar tanto los casos de funcionamiento correcto como los posibles casos de error.

- **Integración entre casos de uso.** He trabajado con funcionalidades que dependen de otras iteraciones del proyecto, como la gestión de citas, las agendas y las encuestas. Esto me ha permitido comprender la importancia de definir correctamente las interfaces y mantener una comunicación adecuada entre los diferentes módulos.

- **Documentación y trazabilidad.** He contribuido a la elaboración de la documentación de nuestras iteraciones, incluyendo los diagramas, las decisiones técnicas y los informes de pruebas. He procurado mantener la coherencia entre los requisitos funcionales, el código desarrollado y la documentación de la wiki.

- **Resolución de problemas técnicos.** Durante el desarrollo he adquirido experiencia en la identificación y resolución de errores relacionados con Maven, las dependencias, la comunicación HTTP entre cliente y servidor y la actualización de las ramas del repositorio.

- **Trabajo en equipo.** La colaboración con mi compañera y con el resto del equipo me ha permitido resolver dudas, compartir conocimientos y coordinar el desarrollo de funcionalidades que presentaban dependencias entre sí.

### ⚠️ Aspectos a mejorar

- **Gestión del tiempo.** Considero que debo mejorar la organización del tiempo dedicado a cada disciplina, especialmente cuando coinciden varias tareas de implementación, pruebas y documentación.

- **Revisión inicial de los requisitos.** Debo dedicar más tiempo a comprobar los requisitos funcionales y las dependencias de cada caso de uso antes de comenzar su desarrollo, evitando posibles correcciones posteriores.

- **Documentación durante el desarrollo.** En lugar de completar toda la documentación al finalizar una iteración, considero que sería más adecuado actualizarla progresivamente conforme se realizan las diferentes tareas.

- **Autonomía en el control de versiones.** Aunque he mejorado considerablemente en el uso de Git y GitHub, todavía puedo adquirir mayor soltura en la resolución de conflictos, la gestión de ramas y la integración de cambios.

- **Estimación del esfuerzo.** Debo mejorar la estimación del tiempo necesario para realizar las tareas, teniendo en cuenta las dificultades técnicas que pueden aparecer durante el desarrollo y las dependencias con otros casos de uso.

### 🤖 Uso de la inteligencia artificial

Durante el desarrollo del proyecto he utilizado principalmente Gemini como herramienta de apoyo para realizar las siguientes actividades:

- Generar propuestas de implementación para los módulos de cliente y servidor.
- Identificar y resolver errores de compilación y ejecución.
- Elaborar propuestas de pruebas unitarias y mejorar la cobertura del código.
- Comprender las dependencias entre los diferentes casos de uso.
- Resolver dudas relacionadas con Java, Maven, Git y GitHub.
- Apoyar la elaboración de los diagramas de análisis y diseño.
- Estructurar y redactar la documentación de las iteraciones en la wiki.
- Documentar las decisiones técnicas en el fichero `DECISIONS.md`.

El uso de la inteligencia artificial me ha permitido reducir el tiempo dedicado a determinadas tareas y comprender mejor algunos conceptos técnicos. Sin embargo, también he comprobado que las soluciones propuestas no siempre se ajustan completamente a los requisitos o a la estructura del proyecto, por lo que es necesario revisarlas, adaptarlas y comprobar su funcionamiento.

Considero que la inteligencia artificial ha sido una herramienta complementaria durante el desarrollo, pero que la responsabilidad sobre las decisiones adoptadas, la calidad del código y el cumplimiento de los requisitos sigue correspondiendo a los integrantes del equipo.

### 📚 Aprendizajes

- **Proceso Unificado de Desarrollo (PUD).** He aprendido a aplicar un proceso de desarrollo iterativo e incremental en un proyecto real, comprendiendo la relación entre las disciplinas de requisitos, análisis, diseño, implementación y pruebas.

- **Arquitectura cliente-servidor.** He adquirido experiencia en la separación de responsabilidades entre el cliente y el servidor y en la comunicación entre ambos mediante peticiones HTTP.

- **Gestión de proyectos con Maven.** He aprendido a trabajar con un proyecto multimódulo, gestionar dependencias y ejecutar la compilación y las pruebas de los diferentes componentes.

- **Pruebas y cobertura del código.** He adquirido experiencia en el uso de JUnit y JaCoCo, comprendiendo cómo interpretar los informes de cobertura y detectar aquellas partes del código que necesitan pruebas adicionales.

- **Gestión de configuración y control de versiones.** He aprendido a trabajar siguiendo Git Flow, utilizando ramas `feature`, commits, pull requests y la integración de cambios en `develop`.

- **Modelado UML.** He mejorado mis conocimientos sobre la elaboración de diagramas mediante Visual Paradigm y su relación con el código desarrollado.

- **Trazabilidad del software.** He comprendido la importancia de mantener relacionados los requisitos, los casos de uso, las iteraciones, el código, las pruebas y la documentación.

- **Trabajo colaborativo.** He aprendido a coordinarme con mi compañera y con el resto del equipo, especialmente cuando existen dependencias entre las funcionalidades desarrolladas por diferentes grupos.

### 🏁 Valoración global

Valoro positivamente mi participación en el proyecto, ya que considero que he mantenido una implicación constante en las tareas asignadas a nuestra pareja y he contribuido tanto al desarrollo técnico como a la documentación y al seguimiento del proyecto.

La realización de este trabajo me ha permitido aplicar de manera práctica los conocimientos adquiridos durante la asignatura de Ingeniería del Software II y comprender que el desarrollo de un sistema software no consiste únicamente en implementar funcionalidades, sino también en garantizar su calidad, mantenibilidad, trazabilidad y correcta integración.

Aunque considero que existen aspectos que puedo mejorar, especialmente en la planificación del tiempo y en la autonomía con determinadas herramientas, estoy satisfecha con el trabajo realizado, los conocimientos adquiridos y mi evolución a lo largo del proyecto.

**Calificación que me otorgo:** 8/10.


## 👤 Sheila Calzado Salcedo -Pareja C
### 🎯 Responsabilidades asumidas

Dentro de la pareja C, junto con Celia Barba García, he participado en las disciplinas de nuestros casos de uso: requisitos, análisis, diseño, implementación y pruebas, respetando la norma del equipo de que quien implementa una parte no la prueba. Hemos estado turnándonos sobre las disciplinas así como con la creación y documentación de las wikis de las iteraciones realizadas. 



| Iteración | Caso de uso | Requisito | Mi papel |
|---|---|---|---|
| It3 | CDU3 · Gestionar citas | RF13 | Implementación del servidor y wikis |
| It6 | CDU6 · Gestionar agendas | RF14 | Documentación y cliente |
| It9 | CDU9 · Gestionar mis citas | RF02 | Implementación en su completo |
| It12 | CDU12 · Historial de pruebas | RF04 | Implementación en su completo|
| It15 | CDU15 · Listas de espera y huecos | RF15 | Implementación en su completo |
| It18 | CDU18 · Incidencias y encuestas | RF05 | Pruebas y wikis |
| It21 | CDU21 · Estadísticas globales | RF21 | Casos de prueba y wikis |


Además, en el Plan de Gestión de Configuración soy la **titular de la coordinación del proyecto** y suplente en el Consejo de Control de Configuración (CCB). He participado también en:

- La coordinación de las entregas y la preparación de la wiki.
- El trabajo teórico 2 (testing): el diseño de los casos de prueba del Problema 3 (riego del invernadero: valores por clases de equivalencia, límites y conjetura de errores, each use, pairwise, decisiones y MC/DC) y la integración de la implementación de las pruebas del Problema 2.
- Otras tareas: planificación, diagramas, DECISIONS.md…

Por otra parte, al ser la coordinadora del grupo he sido la encargada de solucionar cualquier problema dentro de la elaboración del proyecto, desde su planificación hasta las liberaciones, realizando los documentos necesarios, tales como las auditorías y evaluación de la calidad en su respectiva release. Asimismo, he sido la persona que ha guiado principalmente al grupo en sus dudas o preguntas sobre el proyecto, estructurando las acciones a realizar a lo largo del trabajo, asegurándome de que, dentro de lo que cabe, pueda salir adelante con todo el conocimiento obtenido a lo largo de la asignatura. 

### ✅ Aspectos positivos

- **Coordinación y entregas.** A través de las reuniones semanales así como mediante canales de comunicación (Temas y WhatsApp), en el desarrollo de la práctica y en los trabajos teóricos. 
- **Rigor en las pruebas.** En el diseño de casos de prueba justifiqué cada elección de variables y valores, y comprobé que los conjuntos cubrían todos los pares y todas las decisiones. Eso me llevó a detectar casos que no se habían tenido en cuenta.
- **Coherencia entre documentación y código.** Al preparar la entrega del trabajo teórico 2 detectamos varias inconsistencias entre el documento y el repositorio  y las corregimos antes de entregar. Sobre la práctica, la detección de casos no cubiertos en las pruebas de las iteraciones ya existentes, subidas en la primera versión, y corregidas en la última release.


### ⚠️ Aspectos a mejorar

- **Revisar la documentación completa antes de cerrar.** Varias inconsistencias solo salieron en la revisión final. Debería haberlas detectado antes, comparando el documento con el código a medida que cambiaba.
- Personalmente, quizá debería mejorar a la hora de gestionar tantas partes de las diferentes iteraciones a la vez, para poder resolver de manera eficiente y mejor las dudas planteadas por el equipo.

### 🤖 Uso de la inteligencia artificial

He utilizado Claude como apoyo para:

- Revisar inconsistencias en los trabajos, no percibidas en un inicio. 
- En la parte de implementación, con la generación del código, y testing


Todo lo generado lo he revisado antes de usarlo: comprobé las cifras ejecutando los cálculos y contrasté el contenido con el enunciado y con el código real. La IA no sustituye esa revisión: hay que contrastarla siempre con los requisitos y con el código del proyecto.

### 📚 Aprendizajes

- **Diseño de pruebas:** clases de equivalencia, valores límite, conjetura de errores, each use, pairwise y MC/DC, y sus límites.
- **Gestión de la configuración:** Git Flow, pull requests revisadas por otra persona, trazabilidad entre requisitos, código, pruebas y documentación.
- **Coordinación:** organización del grupo, actividades e iteraciones, así como la asignación de tareas a cada miembro/pareja/trío del equipo.
- Otros: Maven, JaCoCo, PICT …

### 🏁 Valoración global
En general, considero que mi valoración es buena. Creo que he podido gestionar bien el proyecto, con ayuda del resto del equipo, y resolviendo problemas y dudas generadas a lo largo del desarrollo, tanto de los trabajos teóricos como de la práctica. Considero que sé administrar al equipo y apoyarles en las dificultades que puedan salir en el trabajo. 
Sobre la parte de iteraciones, no he encontrado dificultad, salvo aquellas nuevas tecnologías como Jacoco y Maven, que han sido resueltas en las sesiones de clase así como con ayuda de la IA. He conseguido realizar las iteraciones asignadas a mi cargo y al de Celia, antes de lo planificado, al darnos cuenta de que no podíamos terminar para la fecha propuesta. 


**Calificación que me otorgo:** 8,75/10.


### 👤 Mateo Bretaño — Trío

#### 🎯 Responsabilidades asumidas

Durante el proyecto he trabajado con Juan Manuel Ferrero y Tomás Rodríguez en las iteraciones asignadas al trío. He participado en la implementación, las pruebas, las revisiones y la documentación.

| Iteración | Caso de uso | Requisito | Mi papel |
|---|---|---|---|
| It1 | CDU1 · Iniciar sesión | RF01 | Cliente, ampliación de tests y wiki |
| It4 | CDU4 · Gestionar pacientes | RF12 | Servidor, mejoras del cliente, tests y documentación |
| It7 | CDU7 · Registrar realización de pruebas | RF10 | Wiki y diagramas |
| It10 | CDU10 · Gestionar roles y permisos | RF18 | Participación en la revisión y pruebas del codigo|
| It13 | CDU13 · Notificaciones y recordatorios | RF03 | Cliente, servidor, integración HTTP y tests |
| It19 | CDU19 · Consultar estadísticas del médico | RF11 | Revision del codigo e integración |
| It22 | CDU22 · Configurar integraciones | RF20 | Cliente, servidor, tests, wiki y diagramas |

También he participado en la incorporación de las correcciones propuestas por el equipo.

#### ✅ Aspectos positivos

Considero que me he implicado en el proyecto y he mantenido una actitud de colaboración. He trabajado en tareas diferentes y he intentado resolver las dudas y corregir los errores que iban apareciendo.

Uno de los aspectos que más valoro es mi evolución con las herramientas. Al principio necesitaba bastante orientación y, a medida que avanzaba el proyecto, he comprendido mejor el funcionamiento de las ramas, las pruebas, los informes de cobertura y los diagramas.

También he aprendido a prestar más atención a la relación entre el código y la documentación. Elaborar las wikis y los diagramas me ha ayudado a entender mejor las funcionalidades en las que trabajaba.

#### ⚠️ Aspectos a mejorar

Debo mejorar la organización para completar la documentación junto con cada iteración y evitar acumular tareas al final.

También debería haber dedicado más tiempo al principio a comprender Git y el flujo de trabajo del equipo. Algunas dudas sobre las ramas, los commits y las fusiones podrían haberse resuelto antes con una preparación más cuidadosa.

Otro aspecto que puedo mejorar es revisar los requisitos y las dependencias antes de implementar. Concretar desde el principio qué debe hacer cada funcionalidad habría evitado parte de las correcciones posteriores.

#### 🤖 Uso de la inteligencia artificial

He utilizado ChatGPT como apoyo para preparar propuestas de código y pruebas, interpretar errores y redactar documentación.

He incorporado las propuestas al proyecto y comprobado su compilación, la ejecución de los tests y los informes de cobertura. También he realizado correcciones cuando las revisiones han señalado diferencias con los requisitos o con la estructura del proyecto.

La experiencia me ha enseñado que debo comprender y contrastar las respuestas antes de utilizarlas. La IA facilita algunas tareas, pero sigue siendo necesario revisar el resultado y comprobarlo en el proyecto.

#### 📚 Aprendizajes

He adquirido mayor soltura utilizando GitHub, Maven, JUnit, JaCoCo y Visual Paradigm.

Además, he comprendido mejor:

- La relación entre requisitos, análisis, diseño, implementación y pruebas.
- La utilidad de separar responsabilidades mediante interfaces.
- La diferencia entre comprobar una funcionalidad aislada y probar su integración.
- La selección de datos mediante clases de equivalencia, valores límite y pairwise.
- La importancia de mantener la trazabilidad entre código, pruebas, decisiones y documentación.

#### 🏁 Valoración global

Mi valoración es positiva porque he contribuido de forma constante y he mejorado durante el desarrollo del proyecto. He trabajado en distintas partes y he asumido las correcciones necesarias, aunque reconozco que todavía puedo ganar autonomía técnica y organizar mejor las tareas.

Considero que he aprendido tanto de lo que ha funcionado como de los errores y las revisiones. El proyecto me ha ayudado a comprender mejor las responsabilidades de trabajar en equipo y la importancia de comprobar y documentar el trabajo realizado.

**Calificación que me otorgo: 8/10.**

### 👤 Tomás Rodríguez Bordallo — Trío

#### 🎯 Responsabilidades asumidas

Durante el proyecto he trabajado con Juan Manuel Ferrero y Mateo Bretaño en las iteraciones asignadas al trío, participando en la implementación, las pruebas, la integración y la documentación.

| Iteración | Caso de uso | Requisito | Mi papel |
|---|---|---|---|
| It1 | CDU1 · Iniciar sesión | RF01 | Documentación |
| It4 | CDU4 · Gestionar pacientes | RF12 | Cliente y pruebas |
| It7 | CDU7 · Registrar realización de pruebas | RF10 | Servidor, cliente y pruebas |
| It10 | CDU10 · Gestionar roles y permisos | RF18 | Análisis, diseño y documentación |
| It16 | CDU16 · Prescribir seguimientos | RF07 | Iteración completa |
| It19 | CDU19 · Consultar estadísticas del médico | RF11 | Revisión |

#### ✅ Aspectos positivos

- **Implicación en todo el ciclo:** he trabajado en todas las fases, desde los requisitos y el diseño hasta la implementación, las pruebas y la documentación.
- **Calidad de las pruebas:** mis iteraciones tienen una cobertura alta y pruebas con clases de equivalencia, valores límite y pairwise.
- **Trazabilidad:** he mantenido enlazados la wiki, `DECISIONS.md` y las pull requests de mis iteraciones.
- **Colaboración:** he revisado el trabajo de mis compañeros y he participado en las decisiones del equipo.

#### ⚠️ Aspectos a mejorar

- **Documentar a tiempo:** algunos datos de la wiki los completé días después de terminar cada iteración.
- **Probar la integración antes de subir:** en alguna iteración tuve que hacer pequeñas correcciones tras integrarla con los demás servidores.

#### 🤖 Uso de la inteligencia artificial

He utilizado un agente de IA (Claude) como apoyo en el código, las pruebas y la documentación de la parte final del proyecto. Todo lo generado lo he revisado, integrado y probado antes de subirlo.

#### 📚 Aprendizajes

- Diseñar pruebas con **clases de equivalencia** y **pairwise**.
- Trabajar con **Git** en equipo: ramas, pull requests y revisiones.
- Interpretar los informes de cobertura de **JaCoCo**.
- Entender que una funcionalidad no está terminada hasta que está probada, documentada y trazable.

#### 🏁 Valoración global

Valoro positivamente mi participación en el proyecto. He trabajado en seis iteraciones del trío, me he implicado en todas las fases del desarrollo y he colaborado con el equipo para cumplir los objetivos.

**Calificación que me otorgo:** 8/10.

### 👤 Juan Manuel Ferrero Martín — Trío

#### 🎯 Responsabilidades asumidas

Dentro del trío, con Mateo Bretaño y Tomás Rodríguez, he sido el experto en Maven del equipo: me he encargado del `pom.xml` padre y de la estructura multimódulo. Además, he participado en la implementación, las pruebas, el diseño y la revisión de nuestras iteraciones.

| Iteración | Caso de uso | Requisito | Mi papel |
|---|---|---|---|
| It1 | CDU1 · Iniciar sesión | RF01 | Integración de cliente y servidor (PR #35), pruebas con clases de equivalencia y valores límite (PR #40) y pruebas de la pantalla de inicio de sesión (PR #50) |
| It4 | CDU4 · Gestionar pacientes | RF12 | Análisis, diseño, pruebas de acceso no autorizado (PR #62), revisión del cliente (PR #53) y corrección del puerto (PR #80) |
| It7 | CDU7 · Registrar realización de pruebas | RF10 | Revisión del código (PR #67) y validación de la corrección de las citas canceladas |
| It10 | CDU10 · Gestionar roles y permisos | RF18 | Implementación del cliente y del servidor (PR #79) y pruebas pairwise (PR #101) |
| It13 | CDU13 · Notificaciones y recordatorios | RF03 | Análisis, diseño y separación de la interfaz y la implementación del servicio (PR #118) |
| It19 | CDU19 · Estadísticas del médico | RF11 | Iteración completa: requisitos, análisis, diseño, implementación, pruebas y wiki (PR #103 y #115) |

Además, he documentado las decisiones de las iteraciones 1 y 4 en `DECISIONS.md` (PR #64), he revisado pull requests de otros grupos (por ejemplo, la PR #119 de la pareja C) y, antes de la v1.1.0, hice una revisión completa del proyecto que compartí con el equipo.

#### ✅ Aspectos positivos

- **Implicación en todas las fases.** He trabajado desde los requisitos y el diseño hasta la implementación, las pruebas y la documentación, y en la It19 he hecho la iteración completa.
- **Pruebas.** He aplicado clases de equivalencia, valores límite y pairwise, he incluido pruebas de acceso no autorizado y he mantenido una cobertura alta (más del 95 % de líneas en el servidor del CDU19).
- **Revisión.** Antes de aprobar una pull request la he descargado, compilado y probado con `mvn clean verify`, y he contrastado el número de pruebas y la cobertura con lo que documentaba `DECISIONS.md`.
- **Corrección de errores.** Cuando he detectado un fallo, he abierto su corrección con su propia rama y su pull request: los puertos duplicados de pacientes y del CDU19 y la interfaz del servicio de notificaciones.

#### ⚠️ Aspectos a mejorar

- **Puertos.** Dos de mis correcciones fueron por puertos que coincidían con los de otros servidores. Tendría que haber comprobado antes los puertos usados en todas las ramas.
- **Diseño antes de programar.** El CDU13 se integró sin interfaz y hubo que corregirlo después. Revisar antes el diseño con las convenciones del proyecto lo habría evitado.
- **Git.** Al principio borraba las ramas al integrar las pull requests, y el equipo había acordado conservarlas; tuve que restaurarlas. También debo documentar cada iteración el mismo día que la termino.

#### 🤖 Uso de la inteligencia artificial

He utilizado un agente de IA (Claude) como apoyo para generar propuestas de código y pruebas, redactar documentación, preparar las copias simplificadas del código para la ingeniería inversa de los diagramas y revisar las pull requests.

Yo he decidido el alcance de cada tarea y las convenciones que tenía que seguir. He revisado cada propuesta antes de incorporarla, he ejecutado las pruebas y `mvn clean verify`, he hecho las pruebas manuales y he corregido lo que no se ajustaba a los requisitos o a la estructura del proyecto. He aprendido que la IA ahorra tiempo, pero solo si se le da el contexto adecuado y se comprueba todo lo que propone.

#### 📚 Aprendizajes

- Gestionar un proyecto **Maven multimódulo**: el POM padre, las dependencias entre módulos y las versiones.
- Trabajar con **Git Flow**: ramas `feature` y `bugfix`, pull requests revisadas y resolución de conflictos.
- Diseñar pruebas con **clases de equivalencia, valores límite y pairwise**, e interpretar la cobertura con **JaCoCo**.
- Separar contrato e implementación mediante **interfaces**, para que cada servidor dependa de la interfaz y no de la clase concreta.
- Obtener los diagramas de diseño y de secuencia por **ingeniería inversa** con Visual Paradigm.
- Revisar el trabajo de otros con criterios objetivos: que compile, que pasen las pruebas y que la documentación coincida con el código.

#### 🏁 Valoración global

Valoro positivamente mi participación. He trabajado en seis de las iteraciones del trío, he hecho una completa, he corregido los errores que he encontrado y he revisado el trabajo de los compañeros con cuidado. Reconozco que algunos fallos, como los de los puertos o las versiones, se habrían evitado con una comprobación previa más sistemática.

**Calificación que me otorgo:** 8/10.

---

## 📋 Evaluación grupal

### 🎯 Cumplimiento de los objetivos

El equipo (siete personas) planificó y desarrolló un sistema cliente-servidor para el servicio de Radiodiagnóstico del SESCAM, con 22 casos de uso, uno por iteración, siguiendo el Proceso Unificado y gestionando el código como un proyecto Maven multimódulo con Semantic Versioning. 
Se está procediendo a terminar las iteraciones restantes, antes de hacer la última release (con fecha del 14.Dic, aunque esperamos terminar antes). 

### 🧩 Organización interna

- **Reparto por casos de uso**, no por capas, para que cada iteración entregara un incremento completo (servidor y cliente).
- **Un trío y dos parejas (B y C)**, cada grupo con un patrón fijo de casos de uso, de modo que las iteraciones se ejecutaban de tres en tres, y rotación de personas entre grupos para que todos trabajaran en todas las partes.
- **Normas del equipo:** quien implementa una parte no la prueba; nadie aprueba sus propios cambios; toda integración con pull request revisada por otra persona; ramas `feature` y Git Flow.
- **Gestión de la configuración:** coordinación del proyecto, CCB y roles de configuración con titular y suplente, y registro de decisiones en `DECISIONS.md` y en actas.
- **Uso de IA:** los agentes de IA implementan, y las personas se ocupan de los requisitos, el diseño y las decisiones, con revisión humana de todo el código.

### 🔀 Distribución de tareas
El reparto fue equilibrado, siendo el trío quienes tenían la iteración sobrante (una más que las parejas B y C), dado que hay que una persona más. Todos los repartos fueron igualitarios en ambas partes (trabajo teórico y prácticas), quedando reflejado en los porcentajes incorporados en los trabajos.

### ⚔️ Retos afrontados

- **Errores de requisitos detectados tarde.** Al revisar las iteraciones con el enunciado se vio que algunas no correspondían a su requisito (por ejemplo, las iteraciones 8 y 11), y hubo que rehacer código, pruebas, diagramas y documentación.
- **Dependencias entre casos de uso.** Se resolvieron con interfaces acordadas al principio y componentes simulados, y la integración real se hizo después. En la iteración 22, el SSO real prometido en el trabajo teórico no coincidía con lo implementado. 
- **Control de versiones y releases.** Al principio no se subía la versión de los módulos con cada caso de uso ni se publicaban las releases en `main`.
- **Planificación.** Varias iteraciones terminaron más tarde de lo previsto, sobre todo por las correcciones.
- **Coherencia de la documentación.** Al preparar las entregas aparecieron inconsistencias entre documentos, código y repositorios.

### ✅ Lo que ha funcionado bien

- La separación entre quien implementa y quien prueba, y la revisión cruzada de las pull requests.
- La trazabilidad entre requisitos, issues, código, pruebas y wiki.
- El uso crítico de la IA: se aprovechó para ahorrar tiempo, pero nada se integró sin revisarlo.


### ⚠️ Lo que mejoraríamos

- Revisar los requisitos, el actor y las dependencias antes de empezar cada iteración.
- Documentar al terminar cada iteración y no al final.
- Subir la versión y publicar las releases desde el principio.
- Avisar antes de los retrasos y registrarlos en las actas.


## 🎓 Evaluación de la asignatura

### 👤 Sheila Calzado Salcedo (Coordinadora)


#### 🌟 Valoración general

Me han gustado las dos partes de la asignatura. La parte teórica me ha parecido excelente y la práctica, muy formativa, aunque exigente. Mi interés por la ingeniería del software ha aumentado a lo largo del curso.

#### 📘 Parte teórica

La parte teórica me ha gustado y me ha interesado mucho. Los contenidos están muy bien cubiertos y se explican de forma clara. Es la parte que más ha despertado mi interés por la materia.

#### 🧪 Parte práctica (laboratorio)

La práctica también me ha gustado, aunque con matices:

- **Lo que me ha gustado:** poder ponerme en la piel de una ingeniera de software y seguir un proceso de desarrollo completo. Además, me ha ayudado a entender mucho mejor el Proceso Unificado de Desarrollo (PUD).
- **Lo que me ha resultado más difícil:** la práctica es muy larga y, a ratos, tediosa. Los cambios continuos obligan a modificar muchas partes a la vez (código, pruebas, documentación y wiki). Aun así, creo que gracias a esos cambios es cuando mejor se aprende, de modo que lo tedioso y lo formativo han ido de la mano.
- **La carga de trabajo:** al ser el laboratorio de una sola asignatura, me parece demasiado extensa para coordinarla bien y dedicarle el tiempo necesario para que salga perfecta. Compaginarla con el resto de asignaturas ha sido complicado en el día a día.

#### 🔄 Qué cambiaría

- **Reducir la extensión de la práctica.** Mantendría el enfoque y el método, pero con menos carga, para poder coordinarla mejor y compaginarla con el resto de las asignaturas.

#### ✅ Lo que mantendría

- La parte teórica tal y como está.
- El enfoque práctico de trabajar como en un proyecto real, con iteraciones, pruebas y documentación.

#### 💬 Resumen

Me han gustado las dos partes. La teórica, mucho. La práctica ha sido a ratos un dolor de cabeza, pero es lo esperable en un proyecto donde cada cambio afecta a todo lo demás, y es donde más he aprendido.



## 💡 Consejo para los próximos alumnos

**Empezad cuanto antes.** La práctica es larga y los cambios continuos afectan a todo: código, pruebas, documentación y wiki. Si se deja para el final, no da tiempo a hacerlo bien. Es mejor avanzar un poco cada semana, sobre todo si hay que compaginarla con el resto de asignaturas.

Algunas cosas que nos habría gustado hacer desde el principio:

- **Acordad el método de trabajo al inicio.** Decidid pronto el flujo de ramas, los nombres, cómo se revisan las pull requests y cómo se documentan las decisiones. Nosotros lo fijamos tarde y tuvimos que corregirlo al final.
- **Documentad a medida que avanzáis.** Dejar la wiki, las actas y las decisiones para el final cuesta mucho más que escribirlas cuando se toman.
- **Escribid las pruebas junto con el código.** Añadirlas después supone volver sobre cada iteración.
- **Probad el código de los compañeros con frecuencia.** Los fallos de integración aparecen antes si se hace pronto.
- **Contad con los cambios.** Son tediosos, pero es donde más se aprende. Conviene dejar margen de tiempo para ellos.

En resumen: es una práctica muy formativa y merece la pena, pero la clave está en organizarse bien y empezar pronto.


### 👤 Celia Barba García — Pareja C

#### 🌟 Valoración general

Mi experiencia en la asignatura de Ingeniería del Software II ha sido positiva, aunque considero que ha sido una de las asignaturas que más dedicación me ha exigido durante el cuatrimestre.

Gracias a ella he comprendido que desarrollar software no consiste únicamente en programar, sino que requiere una organización previa, una buena comunicación entre los integrantes del equipo y un seguimiento constante del trabajo realizado.

#### 📘 Parte teórica

La parte teórica me ha permitido conocer aspectos del desarrollo de software que anteriormente no tenía tan presentes, especialmente la gestión de la configuración, la planificación de proyectos y los mecanismos de control de la calidad.

Me ha parecido interesante poder relacionar los conceptos explicados en clase con las situaciones que iban surgiendo durante el desarrollo de la práctica. Considero que las explicaciones y los ejemplos proporcionados por los profesores han sido útiles para comprender los contenidos y aplicarlos posteriormente en el proyecto.

#### 💻 Parte práctica

La práctica ha sido la parte que más esfuerzo me ha supuesto, pero también aquella en la que he podido apreciar más mi evolución durante el cuatrimestre.

- **Aprendizaje de nuevas herramientas.** He adquirido mayor soltura utilizando GitHub, Maven, Visual Paradigm, JUnit y JaCoCo, herramientas con las que inicialmente no tenía tanta experiencia.

- **Resolución de problemas.** Uno de los aspectos que más me ha aportado ha sido tener que solucionar errores de compilación, conflictos entre ramas y problemas de comunicación entre los diferentes módulos del sistema.

- **Dependencias entre compañeros.** En algunas ocasiones, una funcionalidad que funcionaba correctamente de manera independiente dejaba de hacerlo al integrar los cambios del resto del equipo. Esto me ha enseñado la importancia de comprobar el funcionamiento del sistema en su conjunto.

- **Carga de trabajo.** Considero que la cantidad de tareas necesarias para completar cada iteración es elevada. No solo hay que desarrollar el código, sino también realizar los diagramas, las pruebas, los informes de cobertura y la documentación correspondiente.

#### 🔄 Propuestas de mejora

- **Reducir la carga de trabajo del laboratorio.** Mantendría la metodología de desarrollo y los objetivos de aprendizaje, pero reduciría la extensión del proyecto para poder dedicar más tiempo a la calidad de cada funcionalidad.

- **Equilibrar la carga de trabajo a lo largo del cuatrimestre.** Intentaría evitar que las tareas más exigentes del proyecto coincidieran con las últimas semanas de clase, cuando también se acumulan las entregas y los exámenes de otras asignaturas.

- **Dedicar más tiempo a la integración del sistema.** Considero que sería interesante disponer de un mayor margen de tiempo para comprobar el funcionamiento conjunto de todos los casos de uso y solucionar los problemas derivados de las dependencias entre ellos.

#### ✅ Aspectos que mantendría

- El desarrollo de un proyecto común entre todos los integrantes del equipo.

- La utilización de herramientas habituales en el ámbito profesional.

- La incorporación de la inteligencia artificial como herramienta de apoyo, siempre acompañada de una revisión de los resultados.

- La aplicación práctica de los conocimientos adquiridos durante las clases de teoría.

- El seguimiento del proyecto por parte de los profesores y las indicaciones proporcionadas durante las sesiones de laboratorio.

#### 💬 Reflexión personal

Al comenzar la asignatura no era plenamente consciente de la cantidad de actividades que implica el desarrollo de un proyecto software. A lo largo del cuatrimestre he aprendido a desenvolverme mejor ante los problemas técnicos y a comprender cómo mis decisiones pueden afectar al trabajo de otras personas.

Aunque en determinados momentos la práctica ha resultado bastante exigente y ha sido complicado compaginarla con el resto de las asignaturas, considero que los conocimientos adquiridos son útiles para mi futuro profesional.


#### 💡 Consejos para los próximos alumnos

A partir de mi experiencia, recomendaría:

- **Empezar desde el primer día.** Avanzar de manera constante desde el comienzo de la asignatura y no acumular el trabajo para las últimas semanas, especialmente porque coincide con otras entregas y exámenes.

- **Organizar bien el reparto de tareas.** Establecer desde el principio las responsabilidades de cada integrante y mantener una comunicación frecuente con el equipo.

- **Aprender a utilizar GitHub desde el principio.** Conocer los comandos básicos de Git y entender el funcionamiento de las ramas facilita considerablemente el desarrollo del proyecto.

- **No dejar la documentación y las pruebas para el final.** Es preferible completar todos los apartados de cada iteración antes de comenzar la siguiente, evitando así acumular tareas pendientes.

- **Aprovechar las sesiones de laboratorio.** Consultar las dudas con los profesores y tener en cuenta sus recomendaciones para evitar errores que posteriormente puedan requerir modificaciones en el proyecto.

En definitiva, considero que la clave para afrontar esta asignatura es la constancia. Empezar pronto, mantener una buena organización y dedicar tiempo al proyecto todas las semanas permite afrontar las últimas iteraciones con mayor tranquilidad.



### 👤 Mateo Bretaño

#### 🌟 Valoración general

Mi valoración de la asignatura es positiva. Me ha gustado mucho la parte teórica y la práctica me ha permitido aplicar los conceptos en un proyecto compartido, aunque ha sido larga y exigente.

La asignatura me ha ayudado a entender que desarrollar software implica organizarse, tomar decisiones, comprobar los resultados y mantener la documentación, además de programar.

#### 📘 Parte teórica

La teoría ha sido una de las partes que más me han gustado. Me ha parecido interesante conocer cómo se planifica y controla un proyecto y entender la importancia de la gestión de la configuración, la calidad y el diseño de pruebas.

También he valorado poder relacionar los contenidos de clase con situaciones que aparecían en la práctica. Conceptos que inicialmente podían parecer abstractos se entendían mejor cuando teníamos que aplicarlos al reparto de tareas, las versiones, las revisiones o las pruebas.

#### 🧪 Parte práctica

La práctica me ha resultado formativa porque nos ha permitido seguir un proceso de desarrollo y utilizar herramientas con las que no tenía tanta experiencia.

Lo que más destacaría es haber trabajado con un repositorio compartido, revisiones de cambios, pruebas automatizadas, informes de cobertura y diagramas. Resolver los problemas que iban apareciendo me ha ayudado a ganar soltura y a comprender cómo mis cambios podían afectar al trabajo de otras personas.

La parte más difícil ha sido su extensión. Completar el código, los tests, los diagramas y la documentación de cada iteración requiere bastante dedicación, especialmente al compaginarlo con otras asignaturas. En algunos momentos se acumulaban tareas y resultaba complicado mantenerlo todo actualizado.

Aun así, considero que ese seguimiento nos ha enseñado a prestar atención a aspectos que en otros trabajos suelen quedar en segundo plano.

#### 👥 Valoración del trabajo en grupo

La experiencia de trabajar en equipo ha sido positiva. Hemos podido repartir las tareas, compartir dudas y revisar las aportaciones de los demás.

La organización en parejas y trío nos ha permitido avanzar en paralelo, aunque también ha hecho necesaria una comunicación frecuente para coordinar las dependencias y las integraciones.

Como mejora, intentaría definir antes algunos criterios comunes y mantener un seguimiento más claro de las tareas pendientes. Esto habría evitado parte del trabajo de corrección al final.

#### 🔄 Propuestas de mejora

- Reducir el número de funcionalidades, manteniendo las fases del proceso, para dedicar más atención a la integración y la calidad.


#### ✅ Aspectos que mantendría

Mantendría la parte teórica, el trabajo en equipo y la relación entre los contenidos de clase y el proyecto.

También mantendría el uso de herramientas como GitHub, Maven, JUnit y JaCoCo, las revisiones entre compañeros y el seguimiento del profesorado. Considero que son elementos que aportan una experiencia útil para futuros proyectos.

#### 💡 Consejos para los próximos alumnos

Recomendaría empezar desde el principio y dedicar tiempo al proyecto todas las semanas. Aprender las bases de Git y acordar pronto el reparto y el método de trabajo facilita mucho el desarrollo.

También aconsejaría completar las pruebas y la documentación junto con cada funcionalidad, aprovechar las sesiones de laboratorio y revisar los requisitos antes de programar.

Por último, conviene comprobar las propuestas de la IA y probar con frecuencia el funcionamiento conjunto de los módulos. Resolver las dudas pronto resulta más sencillo que corregirlas cuando ya afectan a varias partes del proyecto.


### 👤 Tomás Rodríguez Bordallo — Trío

#### 🌟 Valoración general

La asignatura me ha parecido muy útil porque obliga a trabajar como en un proyecto real, con requisitos, planificación, control de versiones, pruebas y documentación.

#### 📘 Parte teórica

Los trabajos teóricos me han ayudado a entender por qué se planifica, se gestiona la configuración y se diseñan las pruebas antes de programar.

#### 🧪 Parte práctica

Trabajar siete personas en el mismo repositorio ha sido lo más difícil y lo que más me ha enseñado.

#### 🔄 Propuestas de mejora

- Explicar desde el principio el flujo de ramas y los requisitos de las pruebas, para no tener que corregir iteraciones ya terminadas.

#### ✅ Aspectos que mantendría

- Las reuniones de seguimiento con el profesorado.
- La exigencia de trazabilidad entre requisitos, código, pruebas y documentación.

#### 💡 Consejos para los próximos alumnos

- Actualizad `develop` antes de crear cada rama.
- Documentad cada iteración el mismo día que la terminéis.
- Si usáis IA, entended y probad lo que genera antes de subirlo.

### 👤 Juan Manuel Ferrero Martín — Trío

#### 🌟 Valoración general

Mi valoración de la asignatura es positiva. Es de las pocas en las que se trabaja como en un proyecto real: con requisitos, planificación, control de versiones, pruebas, revisiones y documentación, y no solo programando.

#### 📘 Parte teórica

Los trabajos teóricos han tenido sentido al aplicarlos en la práctica. El plan de gestión de la configuración, el plan de versiones y el diseño de pruebas han resultado ser reglas que hemos tenido que cumplir y corregir cuando no lo hacíamos.

#### 🧪 Parte práctica

Lo más formativo ha sido trabajar siete personas sobre el mismo repositorio: coordinar las dependencias entre casos de uso, revisar el código de otros grupos y resolver los problemas de integración. Lo más difícil, mantener a la vez el código, las pruebas, los diagramas y la wiki de cada iteración.

#### 🔄 Propuestas de mejora

- Dar desde el principio una plantilla de página de iteración y de pull request, para que todos los grupos documenten igual.
- Hacer una revisión intermedia del repositorio antes de la primera liberación, para detectar antes los errores de estructura.

#### ✅ Aspectos que mantendría

- Las revisiones del profesorado sobre el repositorio, porque señalan errores reales.
- El uso de Maven, JUnit, JaCoCo y GitHub con pull requests revisadas.
- La exigencia de trazabilidad entre requisitos, código, pruebas y documentación.

#### 💡 Consejos para los próximos alumnos

- Acordad desde el primer día los puertos, los nombres de las ramas y las versiones, y apuntadlos en un sitio común.
- Antes de aprobar una pull request, descargadla y ejecutad `mvn clean verify`: no basta con leer el código.
- Separad desde el principio la interfaz de la implementación en cada servicio.
- Cuando useis la IA debeis dadle las convenciones del proyecto y comprobad todo lo que genera antes de subirlo.

### 👤 Yasmine Hamzat — Pareja B

#### 🌟 Valoración general

Mi valoración de la asignatura es positiva. Ha sido una de las que más trabajo me ha exigido durante el cuatrimestre, pero también una de las que más me ha enseñado sobre cómo se desarrolla realmente un proyecto software.

He comprendido que un caso de uso no está terminado cuando el código funciona: tiene que cumplir su requisito, estar probado, documentado, integrado en Git y ser coherente con el trabajo del resto del equipo.

#### 📘 Parte teórica

La parte teórica me ha resultado útil porque la hemos aplicado directamente en la práctica. El plan de gestión de la configuración, el plan de versiones y la planificación de las iteraciones no se han quedado en un documento, sino que han sido las reglas con las que hemos trabajado y con las que hemos tenido que justificar nuestras decisiones.

Por ejemplo, entender cuándo corresponde una rama `feature`, una `release` o un `hotfix` me ayudó a explicar por qué las correcciones de mis iteraciones se hicieron en la rama del propio caso de uso y no en un `hotfix`. También me ha servido para comprender la importancia de la trazabilidad entre requisitos, código, pruebas y documentación.

#### 🧪 Parte práctica

La práctica ha sido la parte más exigente, pero también en la que más he aprendido.

- **Lo que más me ha aportado:** corregir mis propias iteraciones. Al revisarlas con el enunciado descubrí que algunas no correspondían a su requisito, y rehacerlas me enseñó a leer con atención el RF, el actor y las dependencias antes de programar.
- **La integración entre casos de uso:** en las iteraciones 14, 17 y 20 tuve que obtener los datos de los servidores de otros compañeros sin modificar su código. Esto me ha enseñado la importancia de diseñar con interfaces y de conocer bien cómo funcionan los módulos de los demás.
- **Las herramientas:** he ganado soltura con Git y GitHub (ramas, pull requests, conflictos), Maven, JUnit, JaCoCo y Visual Paradigm. Importar los diagramas en Visual Paradigm me dio bastantes problemas al principio, pero aprendí a obtenerlos mediante ingeniería inversa del código.
- **La carga de trabajo:** cada iteración incluye código, pruebas, diagramas, wiki, `DECISIONS.md` y pull request. Cuando hay que corregir algo, el cambio afecta a todo a la vez, y compaginarlo con el resto de asignaturas ha sido complicado.

#### 🔄 Propuestas de mejora

- **Reducir la extensión del laboratorio**, manteniendo las fases del proceso, para dedicar más tiempo a la calidad y a la integración de cada caso de uso.
- **Revisar los requisitos de cada iteración al principio del curso**, por ejemplo con una revisión intermedia del profesorado, para detectar antes los errores y no tener que rehacer iteraciones ya integradas.
- **Facilitar una plantilla común** de página de iteración, de pull request y de diagramas, para que todos los grupos documenten de la misma forma desde el principio.

#### ✅ Aspectos que mantendría

- El desarrollo de un proyecto común entre todo el equipo, con dependencias reales entre casos de uso.
- El uso de herramientas profesionales como GitHub, Maven, JUnit y JaCoCo, con pull requests revisadas.
- La norma de que quien implementa no prueba, porque obliga a revisar el trabajo con otra mirada.
- La posibilidad de usar la inteligencia artificial como apoyo, siempre que se revise y se pruebe lo que genera.
- El seguimiento del profesorado y sus indicaciones sobre el repositorio, porque señalan errores reales.

#### 💬 Reflexión personal

Al empezar la asignatura pensaba que lo más difícil sería programar, pero lo que más esfuerzo me ha supuesto ha sido todo lo que rodea al código: entender bien el requisito, coordinarme con mi compañera y con el resto del equipo, mantener la documentación y cumplir el flujo de trabajo acordado. Aunque en algunos momentos ha sido agotador, me llevo una forma de trabajar mucho más ordenada que me será útil en mi futuro profesional.

#### 💡 Consejos para los próximos alumnos

- **Leed bien el requisito antes de programar.** Comprobad el número de RF, el actor y las dependencias en el enunciado: corregir una iteración ya integrada cuesta mucho más.
- **Empezad pronto y avanzad cada semana.** La práctica es larga y los cambios afectan a todo.
- **Actualizad `develop` antes de crear cada rama** y aprended desde el principio los comandos básicos de Git.
- **Documentad cada iteración al terminarla**, con sus fechas, horas y pull requests reales.
- **Si usáis IA, revisad y probad todo lo que genera** antes de subirlo, y contrastadlo siempre con los requisitos y con el código del proyecto.