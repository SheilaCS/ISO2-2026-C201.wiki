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

Se han planificado **22 casos de uso**. Para asegurar un producto utilizable, se estableció primero una versión denominada Producto Mínimo Viable (MVP), que permite completar el flujo clínico principal: iniciar sesión, solicitar una prueba, asignar una cita, realizarla y consultar los resultados.

El plan inicial dividía el proyecto en **tres versiones**. Tras revisar el calendario, se ha reducido a **dos** (1.0.0 y 1.1.0), porque la entrega es el 15 de diciembre y no hay margen para una tercera liberación:

- **🔄 Versión 1.0.0 (MVP) – prevista el 26 de noviembre, liberada el 30 de noviembre:** incluye 16 casos de uso (CDU1 a CDU15 y CDU18). Además de los 9 del MVP inicial, se adelantaron los terminados y aprobados: roles y permisos (RF18), auditoría (RF19), historial de pruebas (RF04), notificaciones (RF03), estado de solicitudes (RF08), listas de espera (RF15) e incidencias y encuestas (RF05).
- **⚙️ Versión 1.1.0 – prevista el 9 de diciembre, liberada el 11 de diciembre:** incluye todos los casos de uso pendientes: seguimientos periódicos (RF07 y RF22), estadísticas e informes (RF11, RF16 y RF21) y configuración de integraciones (RF20). Es la última versión del proyecto.
- **📊 Versión 1.2.0 – prevista inicialmente el 24 de diciembre:** **no se liberó**. Su contenido se adelantó a la 1.1.0 para entregar el 15 de diciembre.

Aunque la **seguridad es una prioridad**, la gestión de roles y permisos y la auditoría no estaban previstas en el MVP inicial. Como solución temporal se utilizaron cuatro roles predefinidos (paciente, médico, administrativo y administrador); finalmente ambas funcionalidades se adelantaron y se integraron en la v1.0.0.

Los casos de uso terminados antes de la liberación (CDU10 a CDU15 y CDU18) se añadieron al MVP, empezando por roles y permisos (RF18) y auditoría (RF19).

## ⏱️3.3. Esfuerzo por caso de uso

Para estimar el esfuerzo, cada caso de uso se desglosa por disciplinas (r: requisitos, a: análisis, d: diseño, i: implementación y p: pruebas), separando la parte de servidor y la de cliente, y se reparte entre las personas del grupo que lo desarrolla. La suma de cada tabla es el esfuerzo de la iteración. Las horas de implementación ya incluyen la reducción del 30 % por el uso de agentes de IA, que no se aplica al resto de disciplinas.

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

La **iteración 0** se realiza del 2 al 6 de noviembre y las **iteraciones 1 a 22** comienzan el 9 de noviembre. Los tres grupos trabajan en paralelo, iniciando cada nueva iteración al finalizar la anterior. En el plan inicial, las parejas terminan el 17 de diciembre, mientras que el trío continúa hasta el 24, y la iteración final se realiza del 28 al 31 de diciembre. Este calendario se revisó después para ajustarse a la entrega (ver 3.4.4).

No se trabaja los fines de semana ni los festivos del 8 y 25 de diciembre y 1 de enero. Las estrellas (⋆) del calendario indican la entrega de cada versión.

**⚠️ Justificación de la planificación**

Según el calendario inicial, con la dedicación prevista de **15 horas semanales por persona, no era posible terminar los 22 casos de uso antes de la entrega del 15 de diciembre**. Lo señalamos con claridad porque **preferimos presentar un plan sincero a uno que cuadre solo sobre el papel**. El plan se revisó después y terminó ajustándose a la entrega (ver la actualización más abajo).

**📅 Calendario de versiones (plan inicial):**

- **Versión 1.0.0 (MVP):** 30 de noviembre. Incluye los CDU1 a CDU9 y permite completar el flujo clínico principal: iniciar sesión, solicitar una prueba, citarla, realizarla y consultar el resultado.
- **Versión 1.1.0:** 9 de diciembre. Incluye los CDU10 a CDU15.
- **Versión 1.2.0:** 24 de diciembre. Completa los 22 casos de uso.
- **Cierre del proyecto:** 31 de diciembre, tras la integración, las pruebas de integración, el despliegue y el manual de usuario.


**📌 Situación real en la entrega del 15 de diciembre:**

Para esa fecha están completas las **versiones 1.0.0 y 1.1.0** y los 22 casos de uso: todos estaban integrados en `develop` el 08/12 y la transición terminó con la publicación de la v1.1.0 el 11/12.

> **Actualización (09/12/2026).** Este calendario es el del plan inicial. El equipo decidió el 06/12 concentrar todos los casos de uso pendientes en la v1.1.0, prevista como muy tarde el 14/12 para entregar el 15/12. La v1.1.0 se liberó finalmente el 11/12/2026 y la v1.2.0 no se liberó.

**⚠️ Riesgos y posibles soluciones (plan inicial):**

En el plan inicial, el desarrollo finalizaba **7 días laborables después de la entrega** y el cierre del proyecto se retrasaba unas dos semanas. Finalmente los 22 casos de uso estuvieron integrados el 08/12 y el cierre se adelantó al 11/12, antes de la entrega.

El principal cuello de botella es el **trío**, que tiene 8 casos de uso frente a los 7 de cada pareja. Otros riesgos son la entrega del documento el 13 de noviembre y las estimaciones optimistas de la IA.

Por ello, se mantiene una **reserva de contingencia del 20 %** (aproximadamente 118 horas y 2.960 €), no incluida en el presupuesto.

Para reducir el retraso, se proponía aumentar la dedicación de **15 a 20 horas semanales por persona (4 horas diarias)**. Redistribuir el último caso de uso del trío no sería eficaz, ya que, en el plan inicial, las parejas no quedan libres hasta el 18 de diciembre.

El avance y los posibles cambios se revisarán en las reuniones del equipo y se registrarán en las actas correspondientes.

<img width="455" height="634" alt="Captura de pantalla 2026-11-30 a las 8 50 49" src="https://github.com/user-attachments/assets/5eb52e5e-b981-4e1e-8741-c27ef3cea59d" />



### 🏷️3.4.3. Calendario de versiones

La versión 1.0.0 (MVP) se liberó el 30 de noviembre (prevista el 26) y la versión 1.1.0, que incluye todos los casos de uso pendientes (CDU16, CDU17 y CDU19 a CDU22), se liberó el 11 de diciembre (prevista inicialmente el 9 y, tras la revisión del 06/12, el 14 como muy tarde). La v1.2.0 del plan inicial (24 de diciembre) no se liberó.

La iteración final (integración, pruebas de integración, despliegue y manual de usuario) estaba prevista del 28 al 31 de diciembre en el plan inicial, es decir, después de la entrega. Se adelantó al 10–14 de diciembre y terminó el 11/12 con la publicación de la v1.1.0, antes de la entrega del 15 de diciembre.

### 📋 3.4.4. Seguimiento y planificación de las iteraciones

Para facilitar el seguimiento y control del proyecto, la siguiente tabla recoge todas las iteraciones: la fase del PUD a la que pertenecen, el caso de uso que desarrollan, la fecha de inicio, la fecha de finalización prevista, la fecha de finalización real, las horas previstas y reales, la versión de los módulos y la release en la que se publica cada caso de uso.

- **Inicio y fin previsto:** son los de la planificación inicial y **no se borran nunca**. La fecha real se escribe al lado, para que se vean las desviaciones. Cuando el plan se revisó (nota ¹⁰), la fecha inicial se conserva tachada.
- **Horas previstas / reales:** las previstas son las del plan (esfuerzo total de la iteración) y las reales son las registradas por el equipo al cerrar cada iteración, recogidas también en la página de cada una.
- **Fin real:** es el día en que el caso de uso queda integrado en `develop` mediante su pull request. Si una iteración se desvía, el motivo se recoge en el acta de la reunión y el cambio en `DECISIONS.md`.
- **Versión del módulo:** es la asignada a cada caso de uso en el plan de versiones de los módulos (trabajo teórico 1, apartado 4.5.3 y Tabla 32). Los módulos `servidor` y `cliente` empiezan en 1.0.0 con el CDU1 y suben una versión menor con cada caso de uso, siguiendo el orden de integración previsto en el calendario. Desde la v1.1.0 existe además el módulo `comun`, que se versiona junto a ellos.
- **Release:** es la versión del producto (POM padre) en la que se publica el caso de uso, con su etiqueta en `main` y su Release en GitHub. El proceso de cada liberación se detalla en la página [Liberaciones](Liberaciones).

| Iteración | Fase | Caso de uso | Inicio | Fin previsto | Fin real | Horas prev. / real | Versión del módulo | Release |
|---|---|---|---|---|---|---|---|---|
| It0 | Inicio | Plan del proyecto, estructura Maven e interfaces | 02/11 | 06/11 | 06/11 | 40 / ≈ 2 días ¹¹ | servidor y cliente 1.0.0-SNAPSHOT | — ¹ |
| It1 | Elaboración | CDU1 · Iniciar sesión (SSO) | 09/11 | 12/11 | 06/11 ² | 25 / 15 | servidor y cliente 1.0.0 | v1.0.0 (MVP) |
| It2 | Elaboración | CDU2 · Solicitar prueba diagnóstica | 09/11 | 13/11 | 28/11 ³ | 25 / 12 | servidor y cliente 1.1.0 | v1.0.0 (MVP) |
| It3 | Elaboración | CDU3 · Gestionar citas | 09/11 | 13/11 | 19/11 ⁷ | 25 / 12 | servidor y cliente 1.2.0 | v1.0.0 (MVP) |
| It4 | Construcción | CDU4 · Gestión de pacientes | 13/11 | 18/11 | 24/11 | 23 / 12 | servidor y cliente 1.3.0 | v1.0.0 (MVP) |
| It5 | Construcción | CDU5 · Configurar parámetros | 16/11 | 19/11 | 29/11 ³ | 20 / 16 | servidor y cliente 1.4.0 | v1.0.0 (MVP) |
| It6 | Construcción | CDU6 · Gestionar agendas | 16/11 | 20/11 | 19/11 ⁷ | 23 / 16 | servidor y cliente 1.5.0 | v1.0.0 (MVP) |
| It7 | Construcción | CDU7 · Registrar realización e incidencias | 19/11 | 24/11 | 25/11 | 20 / 24 | servidor y cliente 1.6.0 | v1.0.0 (MVP) |
| It8 | Construcción | CDU8 · Informes e imágenes | 20/11 | 26/11 | 29/11 ³ | 25 / 48 | servidor y cliente 1.8.0 | v1.0.0 (MVP) |
| It9 | Construcción | CDU9 · Gestionar mis citas | 23/11 | 25/11 | 21/11 ⁷ | 18 / 48 | servidor y cliente 1.7.0 | v1.0.0 (MVP) |
| It10 | Construcción | CDU10 · Roles y permisos | 25/11 | 30/11 | 28/11 ⁷ | 23 / 24 | servidor y cliente 1.9.0 | v1.0.0 (MVP) ⁴ |
| It11 | Construcción | CDU11 · Auditoría | 27/11 | 02/12 | 28/11 ³ | 16 / 24 | servidor y cliente 1.11.0 | v1.0.0 (MVP) ⁴ |
| It12 | Construcción | CDU12 · Historial de pruebas | 26/11 | 30/11 | 25/11 | 18 / 24 | servidor y cliente 1.10.0 | v1.0.0 (MVP) ⁴ |
| It13 | Construcción | CDU13 · Notificaciones y recordatorios | 01/12 | 04/12 | 30/11 | 23 / 14 | servidor y cliente 1.12.0 | v1.0.0 (MVP) ⁴ |
| It14 | Construcción | CDU14 · Estado de solicitudes y agendas | 03/12 | 09/12 | 30/11 | 19 / 23 | servidor y cliente 1.14.0 | v1.0.0 (MVP) ⁴ |
| It15 | Construcción | CDU15 · Listas de espera y huecos | 01/12 | 07/12 | 26/11 ⁷ | 22 / 23 | servidor y cliente 1.13.0 | v1.0.0 (MVP) ⁴ |
| It16 | Construcción | CDU16 · Prescribir seguimientos | 07/12 | 11/12 | 01/12 ⁷ | 23 / 13 | servidor y cliente 1.15.0 | v1.1.0 ⁶ |
| It17 | Construcción | CDU17 · Consultar seguimiento (paciente) | 10/12 | 11/12 | 05/12 ⁹ | 12 / 10 | servidor y cliente 1.16.0 | v1.1.0 ⁶ |
| It18 | Construcción | CDU18 · Incidencias y encuestas | 09/12 | 11/12 | 26/11 ⁷ | 18 / 4,5 | servidor y cliente 1.17.0 ⁵ | v1.0.0 (MVP) ⁴ |
| It19 | Construcción | CDU19 · Estadísticas del médico | 14/12 | 17/12 | 04/12 | 23 / 22 | servidor y cliente 1.18.0 | v1.1.0 ⁸ |
| It20 | Construcción | CDU20 · Informes operativos | 14/12 | 17/12 | 05/12 | 21 / 17 | servidor y cliente 1.19.0 | v1.1.0 ⁸ |
| It21 | Construcción | CDU21 · Estadísticas globales | 14/12 | 17/12 | 07/12 | 21 / 10 | servidor y cliente 1.20.0 | v1.1.0 ⁸ |
| It22 | Construcción | CDU22 · Configurar integraciones | ~~18/12~~ 05/12 | ~~24/12~~ 09/12 | 08/12 ¹⁰ | 29 / 16 | servidor y cliente 1.21.0 | v1.1.0 ⁸ |
| Final | Transición | Integración, pruebas de integración, despliegue y manual de usuario | ~~28/12~~ 10/12 | ~~31/12~~ 14/12 | 11/12 ¹⁰ | 80 / ≈ 2 días ¹¹ | servidor y cliente 1.21.0 | v1.1.0 ¹⁰ |

¹ La línea base v0.1.0 estaba prevista como hito interno de la iteración 0 (Tabla 32). No se etiquetó, porque esa etapa no produce software liberable; la decisión se recoge en la página [Liberaciones](Liberaciones).

² El CDU1 se integró en `develop` durante la semana de la iteración 0 (PR #35). Sus pruebas se completaron después: revisión y ampliación el 15/11 (PR #37 y #40) y pruebas de la pantalla el 21/11 (PR #50).

³ Iteración integrada y corregida antes de la liberación. La fecha real es la de la corrección, que es cuando el caso de uso cumple su requisito:
- **It2:** integrada el 24/11 (PR #57) y corregida el 28/11 (PR #82).
- **It5:** integrada el 24/11 (PR #60) y corregida el 29/11 (PR #83).
- **It8:** integrada el 24/11 (PR #61), rehecha el 29/11 (PR #84) y con la cobertura de pruebas mejorada el 30/11 (PR #87).
- **It11:** integrada el 26/11 (PR #72) y corregida el 28/11 (PR #81).

La corrección y sus motivos se recogen en `DECISIONS.md` y en el acta correspondiente.

⁴ Los CDU10 a CDU15 y el CDU18, previstos para las versiones 1.1.0 y 1.2.0, ya estaban terminados y aprobados en la fecha de la liberación, por lo que se adelantaron a la v1.0.0 (decisión 4 de la página Liberaciones).

⁵ La v1.0.0 se publicó con los módulos en **1.14.0**, que según la Tabla 32 es la versión del último caso de uso de la v1.1.0 (CDU14). El CDU18, adelantado, se publicó dentro de esa versión, aunque su número previsto en el plan es el 1.17.0.

⁶ El contenido de la v1.1.0 se ha redefinido: los casos de uso previstos inicialmente para ella (CDU10 a CDU15) se publicaron en la v1.0.0, y la v1.1.0 incluye ahora todos los pendientes (CDU16, CDU17 y CDU19 a CDU22). Tras la liberación de la v1.0.0, `develop` trabaja en `1.1.0-SNAPSHOT` (POM padre) y `1.15.0-SNAPSHOT` (módulos), que corresponde al CDU16.

⁷ Tras la liberación se completaron las pruebas de estas iteraciones con casos pairwise y de clases de equivalencia, en ramas de bugfix que solo añaden pruebas y no modifican el código ni la v1.0.0: `bugfix/tests-pairwise` (It3, It6, It9, It15 e It18; PR #99), `bugfix/tests-pairwise-cdu10` (It10; PR #101) y `bugfix/tests-pairwise-cdu16` (It16; PR #102). No cambian el "Fin real". El detalle está en `DECISIONS.md`.

⁸ Revisión del 06/12/2026: la v1.2.0 no se liberó. Los casos de uso CDU19 a CDU22 pasaron a la v1.1.0, publicada el 11/12/2026, antes de la entrega. Las fechas de "Fin previsto" son las del plan inicial y se conservan; la revisión se recoge en las actas y en `DECISIONS.md`.

⁹ El CDU17 se integró en dos pull requests: la PR #104 (04/12) y la PR #114 (05/12). La fecha real es la de la segunda, con la que el caso de uso queda completo.

¹⁰ Revisión del 09/12/2026 tras la revisión de la profesora: la iteración 22 y la transición se adelantaron para terminar antes de la entrega del 15/12. Se conservan tachadas las fechas del plan inicial. La transición (pruebas de integración, despliegue y manual de usuario) terminó con la publicación de la v1.1.0 el 11/12, tres días antes de la fecha revisada (14/12).

¹¹ No se registraron las horas reales de esta iteración. La duración indicada es una estimación del equipo: unos dos días de trabajo.

#### 📅 Seguimiento de las releases

Debido a la incorporación de las actividades adicionales del Plan de Gestión de la Calidad, se ha realizado una revisión del calendario inicial del proyecto.

| Release | Casos de uso | Versión de los módulos | Fecha prevista inicial | Fecha prevista revisada | Fecha real de publicación |
|---|---|---|---|---|---|
| v0.1.0 | Ninguno (estructura Maven e interfaces) | 1.0.0-SNAPSHOT | 06/11/2026 | — | No etiquetada ¹ |
| v1.0.0 (MVP) | CDU1 – CDU15 y CDU18 | 1.14.0 | 26/11/2026 | 30/11/2026 | 30/11/2026 ([PR #92](https://github.com/SheilaCS/ISO2-2026-C201/pull/92), etiqueta `v1.0.0`) |
| v1.1.0 | CDU16, CDU17 y CDU19 a CDU22 ⁶ | Desde 1.15.0 hasta 1.21.0 | 09/12/2026 | 14/12/2026 | 11/12/2026 (etiqueta `v1.1.0`) |
| v1.2.0 | Sin casos de uso propios: integrada en la v1.1.0 | — | 24/12/2026 | No se liberó | — |

La v1.0.0 se publicó con 4 días de retraso respecto a la fecha prevista inicial (26/11), debido a las actividades del Plan de Gestión de la Calidad. Coincide con la fecha prevista revisada. El motivo queda registrado en el acta del 30/11/2026 y en la página [Liberaciones](Liberaciones).

La v1.1.0 se publicó el 11/12/2026, 2 días laborables después de la fecha prevista inicial (09/12) y 3 antes de la fecha prevista revisada (14/12). Se liberó antes de la entrega del 15/12.

La v1.2.0 se suprimió porque la entrega del proyecto es el 15/12/2026 y no había margen para una tercera liberación. Todos los casos de uso pendientes se agruparon en la v1.1.0, que fue la última versión. La decisión se recoge en la página [Liberaciones](Liberaciones).

Las fechas de la planificación inicial se conservarán durante todo el desarrollo del proyecto. Las desviaciones, los retrasos y las modificaciones de la planificación se analizarán en las reuniones semanales del equipo y quedarán registrados en las actas correspondientes.

La versión de los módulos `comun`, cliente y servidor se incrementará con la integración de cada nuevo caso de uso, mientras que la versión del POM padre se actualizará conforme al calendario de releases establecido en el Plan de Gestión de Configuración.

#### 📈 Diagrama de Gantt

```mermaid
gantt
    title Plan inicial (barras) y fecha real de integración (rombos grises) de cada iteración
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    todayMarker off
    section Inicio
    It0 · Plan y estructura Maven (previsto) :it0, 2026-11-02, 2026-11-06
    It0 integrada :done, milestone, it0r, 2026-11-06, 0d
    section Elaboración
    It1 · CDU1 Iniciar sesión (previsto) :it1, 2026-11-09, 2026-11-12
    It1 integrada :done, milestone, it1r, 2026-11-06, 0d
    It2 · CDU2 Solicitar prueba (previsto) :it2, 2026-11-09, 2026-11-13
    It2 integrada :done, milestone, it2r, 2026-11-28, 0d
    It3 · CDU3 Gestionar citas (previsto) :it3, 2026-11-09, 2026-11-13
    It3 integrada :done, milestone, it3r, 2026-11-19, 0d
    section Construcción
    It4 · CDU4 Pacientes (previsto) :it4, 2026-11-13, 2026-11-18
    It4 integrada :done, milestone, it4r, 2026-11-24, 0d
    It5 · CDU5 Parámetros (previsto) :it5, 2026-11-16, 2026-11-19
    It5 integrada :done, milestone, it5r, 2026-11-29, 0d
    It6 · CDU6 Agendas (previsto) :it6, 2026-11-16, 2026-11-20
    It6 integrada :done, milestone, it6r, 2026-11-19, 0d
    It7 · CDU7 Realización (previsto) :it7, 2026-11-19, 2026-11-24
    It7 integrada :done, milestone, it7r, 2026-11-25, 0d
    It8 · CDU8 Informes e imágenes (previsto) :it8, 2026-11-20, 2026-11-26
    It8 integrada :done, milestone, it8r, 2026-11-29, 0d
    It9 · CDU9 Mis citas (previsto) :it9, 2026-11-23, 2026-11-25
    It9 integrada :done, milestone, it9r, 2026-11-21, 0d
    It10 · CDU10 Roles y permisos (previsto) :it10, 2026-11-25, 2026-11-30
    It10 integrada :done, milestone, it10r, 2026-11-28, 0d
    It11 · CDU11 Auditoría (previsto) :it11, 2026-11-27, 2026-12-02
    It11 integrada :done, milestone, it11r, 2026-11-28, 0d
    It12 · CDU12 Historial (previsto) :it12, 2026-11-26, 2026-11-30
    It12 integrada :done, milestone, it12r, 2026-11-25, 0d
    It13 · CDU13 Notificaciones (previsto) :it13, 2026-12-01, 2026-12-04
    It13 integrada :done, milestone, it13r, 2026-11-30, 0d
    It14 · CDU14 Estado de solicitudes (previsto) :it14, 2026-12-03, 2026-12-09
    It14 integrada :done, milestone, it14r, 2026-11-30, 0d
    It15 · CDU15 Listas de espera (previsto) :it15, 2026-12-01, 2026-12-07
    It15 integrada :done, milestone, it15r, 2026-11-26, 0d
    It16 · CDU16 Seguimientos (previsto) :it16, 2026-12-07, 2026-12-11
    It16 integrada :done, milestone, it16r, 2026-12-01, 0d
    It17 · CDU17 Seguimiento (paciente) (previsto) :it17, 2026-12-10, 2026-12-11
    It17 integrada :done, milestone, it17r, 2026-12-05, 0d
    It18 · CDU18 Incidencias y encuestas (previsto) :it18, 2026-12-09, 2026-12-11
    It18 integrada :done, milestone, it18r, 2026-11-26, 0d
    It19 · CDU19 Estadísticas médico (previsto) :it19, 2026-12-14, 2026-12-17
    It19 integrada :done, milestone, it19r, 2026-12-04, 0d
    It20 · CDU20 Informes operativos (previsto) :it20, 2026-12-14, 2026-12-17
    It20 integrada :done, milestone, it20r, 2026-12-05, 0d
    It21 · CDU21 Estadísticas globales (previsto) :it21, 2026-12-14, 2026-12-17
    It21 integrada :done, milestone, it21r, 2026-12-07, 0d
    It22 · CDU22 Integraciones (previsto) :it22, 2026-12-05, 2026-12-09
    It22 integrada :done, milestone, it22r, 2026-12-08, 0d
    section Transición
    Final · Integración y manual (previsto) :fin, 2026-12-10, 2026-12-14
    Final integrada :done, milestone, finr, 2026-12-11, 0d
    section Hitos
    Release v1.0.0 (MVP) :milestone, v100, 2026-11-30, 0d
    Release v1.1.0 :milestone, v110, 2026-12-11, 0d
    Entrega del trabajo :milestone, ent, 2026-12-15, 0d
    section Bugfix de pruebas pairwise
    It3 +5 pruebas :crit, hf3, 2026-12-01, 1d
    It6 +6 pruebas :crit, hf6, 2026-12-01, 1d
    It9 +4 pruebas :crit, hf9, 2026-12-01, 1d
    It15 +4 pruebas :crit, hf15, 2026-12-01, 1d
    It18 +9 pruebas :crit, hf18, 2026-12-01, 1d
    It10 +25 pruebas :crit, hf10, 2026-12-02, 1d
    It16 +13 pruebas :crit, hf16, 2026-12-02, 1d
```
**Leyenda:** las barras azules son el plan inicial de cada iteración; los rombos grises, el "Fin real" de la tabla anterior; las barras rojas, las pruebas pairwise y de clases de equivalencia añadidas en las ramas de bugfix (01/12 y 02/12). Las barras de la It22 y de la transición muestran las fechas revisadas el 09/12.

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