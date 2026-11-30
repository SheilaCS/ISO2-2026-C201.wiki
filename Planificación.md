# 📘3. Planificación del Proyecto

Una vez presentados los requisitos, los casos de uso y las dependencias que existen entre ellos, el siguiente paso es decidir cómo, cuándo y con qué recursos se va a construir el sistema.Esta sección recoge esa planificación. Antes de llegar a las tablas de horas, costes y fechas, explicamos los supuestos de los que partimos y las decisiones de organización que hemos tomado, porque de ellas dependen todos los cálculos posteriores.

## 🎯3.1. Punto de partida y supuestos de la planificación

El objetivo de la planificación es determinar el coste, calendario, fecha de finalización y versiones del proyecto. Las estimaciones son aproximadas y podrán revisarse durante el desarrollo.

El equipo está formado por 7 personas, sin especialidades fijas, con una dedicación de 15 horas semanales (3 horas diarias) y un coste teórico de 25€/hora. Todos pueden participar en las distintas disciplinas, pero quien implementa una parte del sistema no la prueba.

Se utilizará **inteligencia artificial** como apoyo, con revisión humana, estimando una reducción del 30 % en el esfuerzo de implementación. Además, se establece una reserva de contingencia del 20 % (118 horas y unos 2.960 €),  no incluida en el presupuesto.

Los costes corresponden únicamente a recursos humanos, ya que las herramientas y modelos de IA utilizados son gratuitos o cuentan con licencias académicas.

Se establecen dos iteraciones especiales:

- **Iteración 0 (inicio):** del 2 al 6 de noviembre, con un coste de 1.000 €.
- **Iteración final (transición):** 4 días, 80 horas de esfuerzo y un coste de 2.000€.

Las iteraciones de distintos grupos pueden realizarse en paralelo, pero las de un mismo grupo no. La construcción puede comenzar el mismo día que finaliza la elaboración. No se trabaja los fines de semana ni los festivos del 8 y 25 de diciembre y 1 de enero.

Las iteraciones 1 a 22 comienzan el 9 de noviembre de 2026.

## 🚀3.2. Alcance de la primera versión (MVP)

Aunque se han planificado **22 casos de uso**, no todos estarán terminados antes de la entrega del 15 de diciembre. Por ello, se establece una primera versión denominada Producto Mínimo Viable (MVP), que permite completar el flujo clínico principal: iniciar sesión, solicitar una prueba, asignar una cita, realizarla y consultar los resultados.

El proyecto se divide en **tres versiones**:

- **🔄 Versión 1.0.0 (MVP) – 26 de noviembre:** incluye 9 casos de uso: inicio de sesión (RF01), gestión de pacientes (RF12), configuración de parámetros (RF17), gestión de agendas (RF14), solicitud de pruebas (RF06), gestión de citas (RF13), realización de pruebas (RF10), informes e imágenes (RF09) y gestión de citas del paciente (RF02). Sin embargo, teniendo en cuenta los criterios de calidad que hemos seleccionado, hemos recalculado el calendario, planificando nuestra primera versión al 30 de noviembre. 

- **⚙️ Versión 1.1.0 – 9 de diciembre:** incorpora roles y permisos (RF18), auditoría (RF19), historial de pruebas (RF04), notificaciones (RF03), consulta del estado de solicitudes (RF08) y listas de espera (RF15). Lo mismo que sucede con la anterior versión, tenemos está versión el 14 de diciembre.

- **📊 Versión 1.2.0 – 24 de diciembre:** añade seguimientos periódicos (RF07 y RF22), incidencias y encuestas (RF05), estadísticas e informes (RF11, RF16 y RF21) y configuración de integraciones (RF20). Finalmente, nuestra última versión acabaría el 5 de enero pero, dado la fecha de entrega, intentaremos acabar todo para antes de 15 de diciembre, sin seguir del todo la planificación, para poder finalizar antes de lo previsto. 

Aunque la **seguridad es una prioridad**, la gestión de roles y permisos y la auditoría no se incluyen en el MVP. Como solución temporal, se utilizan cuatro roles predefinidos (paciente, médico, administrativo y administrador), incorporando estas funcionalidades al inicio de la segunda versión.

Si el equipo dispone de más tiempo del previsto, RF18 y RF19 serán los primeros casos de uso en añadirse al MVP.

## ⏱️3.3. Esfuerzo por caso de uso

Para estimar el esfuerzo, cada caso de uso se desglosa por disciplinas (r: requisitos, a: análisis, d: diseño, i: implementación y p: pruebas), separando la parte de servidor y la de cliente, y se reparte entre las personas del grupo que lo desarrolla. La suma de cada tabla es el esfuerzo de la iteración, que alimenta la Tabla ??. Las horas de implementación ya incluyen la reducción del 30 % por el uso de agentes de IA, que no se aplica al resto de disciplinas.

En cada tabla, la fila Total suma las horas de todas las personas y representa el esfuerzo, del que sale el coste. La duración se calcula aparte: para cada disciplina se toma la persona que más horas dedica (sumando sus horas de servidor y de cliente), porque las demás trabajan a la vez, y se suman esos cinco máximos.

Por ejemplo, si en diseño dos personas dedican 1 hora cada una, el esfuerzo es de 2 horas pero la disciplina dura 1. El total de horas se convierte en días laborables a razón de 3 horas diarias por persona (15 horas semanales repartidas en cinco días), redondeando hacia arriba.

En el CDU2, los máximos por disciplina son 1, 2, 3, 6 y 3 horas, que suman 15 horas, es decir, 5 días. El coste es el esfuerzo total multiplicado por la tasa de 25€/hora.

## 💰3.4. Calendario y costes

### 📊3.4.1. Resumen de fases

La Tabla 26 agrupa las iteraciones por fases del PUD, con el coste, el esfuerzo y la duración de cada una. El coste y el esfuerzo de cada fase son la suma de los de sus iteraciones.

Los días, en cambio, no se pueden sumar sin más, porque los tres grupos trabajan a la vez y sus iteraciones se solapan en el tiempo. Cada grupo empieza su siguiente iteración el día después de terminar la suya, sin esperar a los demás.

Por eso la elaboración ocupa los días 1 a 5, y la construcción empieza el día 5, cuando el trío inicia la iteración 4 mientras las parejas B y C terminan las iteraciones 2 y 3. Es la única ocasión en que una fase empieza el mismo día en que termina la anterior, y la aceptamos para no dejar a un grupo parado.

La construcción termina el día 33 y la iteración final ocupa los días 34 a 37. Como consecuencia, las duraciones de las fases suman 43 días, pero el proyecto dura 42 días laborables: 5 de la iteración 0, que se realiza la semana anterior, y 37 desde el 9 de noviembre.

<p align="center">
  <img src="https://github.com/user-attachments/assets/bf91aa16-15a9-4cb6-86ae-c091f7ab138d" alt="Tabla 26: Resumen de la planificación por fases" width="400">
</p>

### 📅3.4.2. Calendario

La **Tabla 27** muestra el calendario del proyecto, indicando las iteraciones de cada grupo (**T: trío, B: pareja B y C: pareja C**).

La **iteración 0** se realiza del 2 al 6 de noviembre y las **iteraciones 1 a 22** comienzan el 9 de noviembre. Los tres grupos trabajan en paralelo, iniciando cada nueva iteración al finalizar la anterior. Las parejas terminan el 17 de diciembre, mientras que el trío continúa hasta el 24. La iteración final se realiza del 28 al 31 de diciembre.

No se trabaja los fines de semana ni los festivos del 8 y 25 de diciembre y 1 de enero. Las estrellas (⋆) del calendario indican la entrega de cada versión.

**⚠️ Justificación de la planificación**

Según el calendario, con la dedicación prevista de **15 horas semanales por persona, no será posible terminar los 22 casos de uso antes de la entrega del 15 de diciembre**. Lo señalamos con claridad porque **preferimos presentar un plan sincero a uno que cuadre solo sobre el papel**.

**📅 Calendario de versiones:**

- **Versión 1.0.0 (MVP):** 30 de noviembre. Incluye los CDU1 a CDU9 y permite completar el flujo clínico principal: iniciar sesión, solicitar una prueba, citarla, realizarla y consultar el resultado.
- **Versión 1.1.0:** 9 de diciembre. Incluye los CDU10 a CDU15.
- **Versión 1.2.0:** 24 de diciembre. Completa los 22 casos de uso.
- **Cierre del proyecto:** 31 de diciembre, tras la integración, las pruebas de integración, el despliegue y el manual de usuario.

**📌 Situación en la entrega del 15 de diciembre:**

Para esa fecha, las **versiones 1.0.0 y 1.1.0 estarán completas**, junto con los CDU16, CDU17 y CDU18. Los CDU19, CDU20 y CDU21 estarán en desarrollo, mientras que el CDU22 todavía no habrá comenzado.

**⚠️ Riesgos y posibles soluciones:**

El desarrollo finalizará **7 días laborables después de la entrega**, mientras que el cierre del proyecto se retrasará unas dos semanas.

El principal cuello de botella es el **trío**, que tiene 8 casos de uso frente a los 7 de cada pareja. Otros riesgos son la entrega del documento el 13 de noviembre y las estimaciones optimistas de la IA.

Por ello, se mantiene una **reserva de contingencia del 20 %** (aproximadamente 118 horas y 2.960 €), no incluida en el presupuesto.

Para reducir el retraso, se propone aumentar la dedicación de **15 a 20 horas semanales por persona (4 horas diarias)**. Redistribuir el último caso de uso del trío no sería eficaz, ya que las parejas no quedan libres hasta el 18 de diciembre.

El avance y los posibles cambios se revisarán en las reuniones del equipo y se registrarán en las actas correspondientes.

<img width="455" height="634" alt="Captura de pantalla 2026-11-30 a las 8 50 49" src="https://github.com/user-attachments/assets/5eb52e5e-b981-4e1e-8741-c27ef3cea59d" />



### 🏷️3.4.3. Calendario de versiones

La versión 1.0.0 (MVP, CDU1 a CDU9) termina el 26 de noviembre, con la iteración 8. La versión 1.1.0 (CDU10 a CDU15) termina el 9 de diciembre, con la iteración 14, y la versión 1.2.0 (CDU16 a CDU22) el 24 de diciembre, con la iteración 22.

La iteración final cierra el proyecto el 31 de diciembre.

### 📋 3.4.4. Seguimiento y planificación de las iteraciones

Para facilitar el seguimiento y control del proyecto, la siguiente tabla recoge las iteraciones del proyecto: la fase del PUD a la que pertenecen, el caso de uso que desarrollan, la fecha de inicio, la fecha de finalización prevista, la fecha de finalización real, la versión de los módulos tras integrar el caso de uso y la release en la que se publica.

- **Fecha prevista:** es la de la planificación inicial y **no se borra nunca**. La fecha real se escribe al lado, para que se vean las desviaciones.
- **Fecha real:** es el día en que el caso de uso queda integrado en `develop` mediante su pull request. Si una iteración se desvía, el motivo se recoge en el acta de la reunión y el cambio en `DECISIONS.md`.
- **Versión del módulo:** cada caso de uso sube la versión *minor* de los módulos `servidor` y `cliente`, siguiendo el orden real de integración en `develop`. El POM padre solo cambia en las releases.
- **Release:** cada hito del plan de versiones tiene su release, con una etiqueta en `main` y una Release en GitHub, como mínimo al terminar la Elaboración, la Construcción y la Transición. El resto de iteraciones no publican release (—).

| Iteración | Fase | Caso de uso | Inicio | Fin previsto | Fin real | Versión del módulo | Release |
|---|---|---|---|---|---|---|---|
| It0 | Inicio | Plan del proyecto | 02/11 | 06/11 | 06/11 | — | — |
| It1 | Elaboración | CDU1 · Iniciar sesión (SSO) | 09/11 | 12/11 | 06/11 ¹ | servidor 1.0.0 · cliente 1.0.0 | — |
| It2 | Elaboración | CDU2 · Solicitar prueba diagnóstica | 09/11 | 13/11 | 28/11 ² | servidor 1.11.0 · cliente 1.11.0 | — |
| It3 | Elaboración | CDU3 · Gestionar citas | 09/11 | 13/11 | 19/11 | servidor 1.1.0 · cliente 1.1.0 | v0.1.0 · línea base (fin de Elaboración) |
| It4 | Construcción | CDU4 · Gestión de pacientes | 13/11 | 18/11 | 23/11 | servidor 1.4.0 · cliente 1.4.0 | — |
| It5 | Construcción | CDU5 · Configurar parámetros | 16/11 | 19/11 | 29/11 ² | servidor 1.12.0 · cliente 1.12.0 | — |
| It6 | Construcción | CDU6 · Gestionar agendas | 16/11 | 20/11 | 19/11 | servidor 1.2.0 · cliente 1.2.0 | — |
| It7 | Construcción | CDU7 · Registrar realización e incidencias | 19/11 | 24/11 | 25/11 | servidor 1.5.0 · cliente 1.5.0 | — |
| It8 | Construcción | CDU8 · Informes e imágenes | 20/11 | 26/11 | 29/11 ² | servidor 1.13.0 · cliente 1.13.0 | v1.0.0 · MVP (CDU1–CDU9) ³ |
| It9 | Construcción | CDU9 · Gestionar mis citas | 23/11 | 25/11 | 21/11 | servidor 1.3.0 · cliente 1.3.0 | — |
| It10 | Construcción | CDU10 · Roles y permisos | 25/11 | 30/11 | 28/11 | servidor 1.9.0 · cliente 1.9.0 | — |
| It11 | Construcción | CDU11 · Auditoría | 27/11 | 02/12 | 28/11 ² | servidor 1.10.0 · cliente 1.10.0 | — |
| It12 | Construcción | CDU12 · Historial de pruebas | 26/11 | 30/11 | 25/11 | servidor 1.6.0 · cliente 1.6.0 | — |
| It13 | Construcción | CDU13 · Notificaciones y recordatorios | 01/12 | 04/12 | 30/11 | servidor 1.15.0 · cliente 1.15.0 | — |
| It14 | Construcción | CDU14 · Estado de solicitudes y agendas | 03/12 | 09/12 | 30/11 | servidor 1.14.0 · cliente 1.14.0 | v1.1.0 (CDU10–CDU15) |
| It15 | Construcción | CDU15 · Listas de espera y huecos | 01/12 | 07/12 | 26/11 | servidor 1.7.0 · cliente 1.7.0 | — |
| It16 | Construcción | CDU16 · Prescribir seguimientos | 07/12 | 11/12 | | servidor 1.16.0 · cliente 1.16.0 | — |
| It17 | Construcción | CDU17 · Consultar seguimiento (paciente) | 10/12 | 11/12 | | servidor 1.17.0 · cliente 1.17.0 | — |
| It18 | Construcción | CDU18 · Incidencias y encuestas | 09/12 | 11/12 | 26/11 | servidor 1.8.0 · cliente 1.8.0 | — |
| It19 | Construcción | CDU19 · Estadísticas del médico | 14/12 | 17/12 | | servidor 1.18.0 · cliente 1.18.0 | — |
| It20 | Construcción | CDU20 · Informes operativos | 14/12 | 17/12 | | servidor 1.19.0 · cliente 1.19.0 | — |
| It21 | Construcción | CDU21 · Estadísticas globales | 14/12 | 17/12 | | servidor 1.20.0 · cliente 1.20.0 | — |
| It22 | Construcción | CDU22 · Configurar integraciones | 18/12 | 24/12 | | servidor 1.21.0 · cliente 1.21.0 | v1.2.0 (CDU16–CDU22, fin de Construcción) |
| Final | Transición | Integración, pruebas de integración, despliegue y manual de usuario | 28/12 | 31/12 | | — | v2.0.0 · entrega final (fin de Transición) |

¹ El CDU1 se integró en `develop` durante la semana de la iteración 0 (PR #35). Sus pruebas se completaron después: revisión y ampliación el 15/11 (PR #37 y #40) y pruebas de la pantalla el 21/11 (PR #50).

² Iteración integrada y corregida después. La fecha real es la de la corrección, que es cuando la iteración cumple su requisito:
- **It2:** integrada el 24/11 (PR #57) y corregida el 28/11 (PR #82).
- **It5:** integrada el 24/11 (PR #60) y corregida el 29/11 (PR #83).
- **It8:** integrada el 24/11 (PR #61), rehecha el 29/11 (PR #84) y con la cobertura de pruebas mejorada el 30/11 (PR #87).
- **It11:** integrada el 26/11 (PR #72) y corregida el 28/11 (PR #81).

La corrección y sus motivos se recogen en `DECISIONS.md` y en el acta correspondiente.

³ La release v1.0.0 (MVP) estaba prevista para el 26/11 y sale con retraso. La fecha real de publicación se anotará en la tabla de seguimiento de las releases y el motivo en el acta de la reunión.

Las versiones de los módulos de las iteraciones 16, 17 y 19 a 22 son las previstas y se confirmarán según el orden real de integración.

#### 📅 Seguimiento de las releases

Debido a la incorporación de las actividades adicionales del Plan de Gestión de la Calidad, se ha realizado una revisión del calendario inicial del proyecto.

| Release | Hito | Casos de uso | Fecha prevista inicial | Fecha prevista revisada | Fecha real de publicación |
|---|---|---|---|---|---|
| v0.1.0 | Línea base, fin de Elaboración (It3) | CDU1 – CDU3 | 13/11/2026 | — | |
| v1.0.0 (MVP) | It8 | CDU1 – CDU9 | 26/11/2026 | 30/11/2026 | |
| v1.1.0 | It14 | CDU10 – CDU15 | 09/12/2026 | 14/12/2026 | |
| v1.2.0 | It22, fin de Construcción | CDU16 – CDU22 | 24/12/2026 | 05/01/2027 | |
| v2.0.0 | Iteración final, fin de Transición | Proyecto completo | 31/12/2026 | — | |

Las fechas de la planificación inicial se conservarán durante todo el desarrollo del proyecto. Las desviaciones, los retrasos y las modificaciones de la planificación se analizarán en las reuniones semanales del equipo y quedarán registrados en las actas correspondientes.

La versión de los módulos cliente y servidor se incrementará con la integración de cada nuevo caso de uso, mientras que la versión del POM padre se actualizará conforme al calendario de releases establecido en el Plan de Gestión de Configuración.

### ⚖️3.4.5. Comparación de escenarios

Asimismo, comparamos el plan con otros dos escenarios. La Tabla 28 contrapone el plan solapado, en el que los tres grupos trabajan a la vez, con un escenario secuencial en el que solo se realiza una iteración cada vez.

El esfuerzo y el coste son los mismos, pero la duración cambia mucho: la suma de las duraciones de las 22 iteraciones es de 89 días, a los que se añaden los 4 de la iteración final.

La opción solapada es claramente más razonable, porque acorta el proyecto a menos de la mitad sin aumentar el coste, a cambio de gestionar dependencias entre iteraciones simultáneas mediante interfaces y componentes simulados.

<p align="center">
  <img src="https://github.com/user-attachments/assets/db1be918-a4bf-4c70-870d-e6e200d5da7a" alt="Tabla 28: Comparación entre el plan solapado y el secuencial" width="700">
</p>

La Tabla 29 compara el resultado con y sin agente de IA. Las 167 horas de implementación que hemos estimado con agente serían unas 239 horas sin él (167 entre 0,7), es decir, unas 72 horas más y unos 1.800 € adicionales.La reducción afecta solo a la implementación, por lo que el ahorro total es de en torno al 11 % del presupuesto. No hemos recalculado las duraciones sin agente, que serían algo mayores.

<p align="center">
  <img src="https://github.com/user-attachments/assets/39b02298-f851-4a5d-9e9b-301fff9867ef" alt="Tabla 29: Comparación entre el desarrollo con y sin agente de IA" width="700">
</p>