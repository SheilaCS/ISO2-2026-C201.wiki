# 🚀 Liberaciones

Esta página recoge las versiones liberadas del sistema, su contenido, las decisiones tomadas y los enlaces de trazabilidad. Las liberaciones siguen el proceso del apartado 4.7 del plan de gestión de la configuración.

## Resumen de liberaciones

| Versión | Fecha prevista inicial | Fecha prevista revisada | Fecha real | Contenido | Estado |
|---|---|---|---|---|---|
| v1.0.0 (MVP) | 26/11/2026 | 30/11/2026 | 30/11/2026 | 16 casos de uso (CDU1 a CDU15 y CDU18) | Liberada |
| v1.1.0 | 09/12/2026 | 14/12/2026 | 11/12/2026 | CDU16, CDU17 y CDU19 a CDU22, módulo común e inicio de sesión por HTTP | Liberada |
| v1.2.0 | 24/12/2026 | — | — | Integrada en la v1.1.0 | No se liberó |

> La *fecha prevista inicial* es la del plan de gestión de la configuración. La *fecha prevista revisada* es la que se sigue tras incorporar las actividades de calidad y ajustar la entrega al 15/12/2026. Ver [Planificación](Planificación).

---

## Versión 1.0.0 (MVP)

### Datos de la liberación

| Dato | Valor |
|---|---|
| Versión | v1.0.0 |
| Fecha prevista | 26/11/2026 |
| Fecha real | 30/11/2026 |
| Rama de liberación | `release/1.0.0` |
| Pull Request a `main` | [#92](https://github.com/SheilaCS/ISO2-2026-C201/pull/92) |
| Etiqueta | `v1.0.0` |
| Release en GitHub | [enlace a release](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.0.0) |
| Versión del POM padre | 1.0.0 |
| Versión de los módulos `servidor` y `cliente` | 1.14.0 |
| Paquetes publicados | `servidor-1.14.0.jar` y `cliente-1.14.0.jar` |
| Auditoría de configuración | [Documento de auditorías](https://github.com/SheilaCS/ISO2-2026-C201/blob/d5ef1f087351ff4654ae829e0e76fa624cb6b40e/Plantilla_Trabajo_Auditori%CC%81a_ISOii_v2_0-2.pdf) |
| Autorización del CCB | Acta del 30/11/2026 |

### Contenido de la versión

| CDU | Caso de uso | Requisito | Pull Request |
|---|---|---|---|
| 1 | Iniciar sesión | RF01 | #35, #50 |
| 2 | Solicitar pruebas diagnósticas | RF06 | #48 |
| 3 | Gestionar citas | RF13 | #45 |
| 4 | Gestión de pacientes | RF12 | #51 (servidor), #53 (cliente) |
| 5 | Configurar parámetros del sistema | RF17 | #47 |
| 6 | Gestionar agendas | RF14 | #46 |
| 7 | Registrar realización e incidencias | RF10 | #67 |
| 8 | Crear y consultar informes e imágenes | RF09 | #61 |
| 9 | Gestionar mis citas | RF02 | #52 |
| 10 | Gestionar roles y permisos | RF18 | #79 |
| 11 | Gestionar calidad y seguridad | RF18 | #72 |
| 12 | Historial de pruebas | RF04 | #70 |
| 13 | Notificaciones y recordatorios | RF03 | #89 |
| 14 | Consultar el estado de solicitudes y agendas | RF08 | #85, #88 |
| 15 | Listas de espera y huecos | RF15 | #74, #75 |
| 18 | Comunicar incidencias y responder encuestas de satisfacción | RF05 | #78 |

Los casos de uso CDU10 a CDU15 y CDU18 estaban previstos para las versiones 1.1.0 y 1.2.0 y se han integrado antes, por lo que forman parte de esta primera liberación.

### Resultado de la verificación

Medido sobre la rama `release/1.0.0` con `mvn clean verify`:

| Módulo | Pruebas | Fallos | Errores | Omitidas | Cobertura de instrucciones | Cobertura de ramas |
|---|---:|---:|---:|---:|---:|---:|
| Servidor | 1438 | 0 | 0 | 0 | 95 % | 91 % |
| Cliente | 958 | 0 | 0 | 0 | 98 % | 94 % |
| **Total** | **2396** | **0** | **0** | **0** | | |

El umbral de cobertura del proyecto es del 75 % y todos los paquetes lo superan.

### ¿Por qué esta versión es la 1.0.0 y no la 0.1.0?

El equipo ha decidido liberar el MVP como **1.0.0**, por estas razones:

- **Es la primera versión liberable del producto.** Una versión `0.x` indica que el producto sigue en fase inicial o experimental, sin un conjunto funcional cerrado. La v1.0.0 es la primera línea base que cumple los criterios de liberación del apartado 4.7.2 y que el CCB autoriza tras una auditoría de configuración.
- **Contiene un conjunto funcional completo.** Incluye los 16 casos de uso desarrollados (CDU1 a CDU15 y CDU18), con cliente y servidor integrados, y no un prototipo parcial.
- **Está verificada.** Se supera `mvn clean verify` sobre la rama de liberación, con 1468 pruebas automatizadas (827 en el servidor y 641 en el cliente) sin fallos, y con coberturas del 97 % y el 98 % en instrucciones.
- **Sigue la política de versionado del plan.** Según el apartado 4.5 (Tabla 32) del [trabajo teórico 1](https://github.com/SheilaCS/ISO2-2026-C201/blob/ecb70d5b79cbad37f0aa556644937af738f5bd38/ISOFT2-26%E2%80%9327-ET.01-C201.pdf), la primera liberación es la `1.0.0` y las siguientes suben la versión menor (1.1.0 y 1.2.0). Los módulos `servidor` y `cliente` empiezan también en `1.0.0` con el primer caso de uso y suben una versión menor por cada caso de uso integrado.
- **Coherencia con la planificación.** Las liberaciones previstas del proyecto (1.0.0, 1.1.0 y 1.2.0) ya estaban definidas en el plan, y no existe ninguna versión anterior liberada ni etiquetada, por lo que no hay una `0.x` que continuar.

Un posible uso de `0.1.0` habría sido etiquetar el cierre de la iteración 0 (la planificación y la preparación del proyecto). Esa etapa no produce software liberable, por lo que no se etiqueta como versión del producto.

### Decisiones tomadas

**1. Versionado del producto y de los módulos.** Se sigue la política del apartado 4.5 (Tabla 32) del [trabajo teórico 1](https://github.com/SheilaCS/ISO2-2026-C201/blob/ecb70d5b79cbad37f0aa556644937af738f5bd38/ISOFT2-26%E2%80%9327-ET.01-C201.pdf), que separa dos niveles:

- El **POM padre** es la versión del producto y solo cambia en las liberaciones. Esta es la primera versión liberable del sistema, el MVP, y por eso se libera como `1.0.0`.
- Los módulos `servidor` y `cliente` avanzan juntos. El primer caso de uso integrado deja los módulos en `1.0.0`, y cada caso de uso que se integra después sube una versión menor. La versión de los módulos refleja así cuántos casos de uso contiene el código, y la rama de liberación los lleva en `1.14.0`.

**2. Proceso de liberación.** Se crea la rama `release/1.0.0` desde `develop`, se quita `-SNAPSHOT` del POM padre, se ajustan las versiones de los módulos y se verifica con `mvn clean verify`. La rama se integra en `main` mediante la Pull Request #92 con un commit de fusión. Sobre ese commit se crea la etiqueta anotada `v1.0.0` y se publica la release de GitHub con los dos paquetes. Después se fusiona `main` en `develop`, que pasa a la siguiente versión de desarrollo (`-SNAPSHOT`).

**3. Versión de Java.** El plan de calidad menciona Java 21, pero el proyecto, tanto en el POM como en la integración continua de GitHub Actions, usa Java 17. Se mantiene Java 17 y la decisión queda registrada en `DECISIONS.md`.

**4. Casos de uso adelantados.** Los casos de uso de las versiones 1.1.0 y 1.2.0 que ya estaban terminados y aprobados se incluyen en la 1.0.0 en lugar de esperar. Así la primera versión contiene todo lo disponible.

**5. Retraso sobre la planificación.** La liberación estaba prevista para el 26/11/2026 y se realiza el 30/11/2026. Dicho retraso viene dado por los requisitos de calidad seleccionados que, en base a nuestra planificación así como en la práctica, nos ha retrasado 4 días la entrega de esta versión.

**6. Autorización.** El CCB autoriza la línea base tras la auditoría de configuración. No se crean etiquetas intermedias previas a la v1.0.0.

### Discrepancias detectadas y resueltas

Las discrepancias de la preparación de la versión (cliente del CDU4, CDU7 y CDU8 pendientes, versiones de POM, etiquetas, versión de Java, wiki, revisiones y `DECISIONS.md`) se recogen con su resolución en el [documento de auditorías](https://github.com/SheilaCS/ISO2-2026-C201/blob/d5ef1f087351ff4654ae829e0e76fa624cb6b40e/Plantilla_Trabajo_Auditori%CC%81a_ISOii_v2_0-2.pdf).

### Trazabilidad

- [Pull Request #92: release/1.0.0 a main](https://github.com/SheilaCS/ISO2-2026-C201/pull/92)
- [Auditoría de configuración de la v1.0.0](https://github.com/SheilaCS/ISO2-2026-C201/blob/d5ef1f087351ff4654ae829e0e76fa624cb6b40e/Plantilla_Trabajo_Auditori%CC%81a_ISOii_v2_0-2.pdf)
- [Planificación](Planificación)
- [Inventario](Inventario)

---

## Versión 1.1.0

### Datos de la liberación

| Dato | Valor |
|---|---|
| Versión | v1.1.0 |
| Fecha prevista inicial | 09/12/2026 |
| Fecha prevista revisada | 14/12/2026 |
| Fecha real | 11/12/2026 |
| Rama de liberación | `release/1.1.0` |
| Pull Request a `main` | [#141](https://github.com/SheilaCS/ISO2-2026-C201/pull/141) |
| Etiqueta | `v1.1.0` |
| Release en GitHub | [enlace a release](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.1.0) |
| Versión del POM padre | 1.1.0 |
| Versión de los módulos `comun`, `servidor` y `cliente` | 1.21.0 |
| Paquetes publicados | `comun-1.21.0.jar`, `servidor-1.21.0.jar` y `cliente-1.21.0.jar` |
| Autorización del CCB | Acta del 08/12/2026 |

### Contenido de la versión

| CDU | Caso de uso | Requisito | Pull Request |
|---|---|---|---|
| 16 | Prescribir seguimientos | RF07 | #98, #102 |
| 17 | Consultar seguimiento (paciente) | RF22 | #104, #114 |
| 19 | Estadísticas del médico | RF11 | #103 |
| 20 | Informes operativos | RF16 | #113 |
| 21 | Estadísticas globales | RF21 | #123 |
| 22 | Configurar integraciones | RF20 | #109, #111 |

Esta versión incluye todos los casos de uso que no estaban en la v1.0.0, por lo que con ella queda completo el sistema de los 22 casos de uso.

### Correcciones incluidas

Además de los casos de uso, la versión recoge las correcciones y ampliaciones de pruebas posteriores a la v1.0.0, integradas en `develop` mediante ramas `bugfix`:

| Pull Request | Rama | Contenido |
|---|---|---|
| [#99](https://github.com/SheilaCS/ISO2-2026-C201/pull/99) | `bugfix/tests-pairwise` | Pruebas de las iteraciones 3, 6, 9, 15 y 18 |
| [#101](https://github.com/SheilaCS/ISO2-2026-C201/pull/101) | `bugfix/tests-pairwise-cdu10` | Pruebas de la iteración 10 |
| [#102](https://github.com/SheilaCS/ISO2-2026-C201/pull/102) | `bugfix/tests-pairwise-cdu16` | Pruebas de la iteración 16 |
| [#106](https://github.com/SheilaCS/ISO2-2026-C201/pull/106) | `bugfix/arreglar-test` | Corrección de pruebas |
| [#107](https://github.com/SheilaCS/ISO2-2026-C201/pull/107) | `bugfix/tests-pairwise-cdu01` | Pruebas de la iteración 1 |
| [#115](https://github.com/SheilaCS/ISO2-2026-C201/pull/115) | `bugfix/puerto-cdu19` | Puerto del CDU19 |
| [#118](https://github.com/SheilaCS/ISO2-2026-C201/pull/118) | `bugfix/cdu13-interfaz-notificaciones` | Interfaz de notificaciones |
| [#119](https://github.com/SheilaCS/ISO2-2026-C201/pull/119) | `bugfix/lista-espera-demo` | Datos de demostración de la lista de espera |
| [#120](https://github.com/SheilaCS/ISO2-2026-C201/pull/120) | `bugfix/autenticacion-servidores` | Autenticación de los servidores de citas, agendas y Mis citas |
| [#128](https://github.com/SheilaCS/ISO2-2026-C201/pull/128) | `bugfix/modulo-comun` | Módulo común e inicio de sesión por HTTP |
| [#132](https://github.com/SheilaCS/ISO2-2026-C201/pull/132) | `bugfix/cdu21-sin-medicos` | El CDU21 genera el informe aunque no haya médicos configurados |
| [#133](https://github.com/SheilaCS/ISO2-2026-C201/pull/133) | `bugfix/tests-pairwise-cdu04` | Pruebas de la iteración 4 |
| [#134](https://github.com/SheilaCS/ISO2-2026-C201/pull/134) | `bugfix/tests-pairwise-cdu07` | Pruebas de la iteración 7 |
| [#137](https://github.com/SheilaCS/ISO2-2026-C201/pull/137) | `bugfix/cdu07-cita-cancelada` | El CDU7 rechaza las citas canceladas |
| [#138](https://github.com/SheilaCS/ISO2-2026-C201/pull/138) | `bugfix/tests-pairwise-cdu13` | Pruebas de la iteración 13 |

Estas ramas se llamaron `hotfix/*` durante el desarrollo y se renombraron a `bugfix/*` el 07/12/2026, porque salen de `develop`. Las pull requests conservan el nombre antiguo en su historial, salvo la #128 y las posteriores, que ya se crearon con el nombre definitivo. La explicación está en `DECISIONS.md`.

### Resultado de la verificación

Medido sobre la rama `release/1.1.0` con `mvn clean verify`:

| Módulo | Pruebas | Fallos | Errores | Omitidas | Cobertura de instrucciones | Cobertura de ramas |
|---|---:|---:|---:|---:|---:|---:|
| Servidor | 1411 | 0 | 0 | 0 | 95 % | 92 % |
| Cliente | 957 | 0 | 0 | 0 | 97 % | 92 % |
| **Total** | **2368** | **0** | **0** | **0** | | |

El módulo `comun` solo contiene tipos compartidos y no tiene pruebas propias: se prueba a través del servidor y del cliente. El umbral de cobertura del proyecto es del 75 % y todos los paquetes lo superan.

### Decisiones tomadas

**1. Una sola versión para todos los casos de uso pendientes.** El plan inicial preveía tres versiones (1.0.0, 1.1.0 y 1.2.0). Como la entrega del proyecto es el 15/12/2026, no hay margen para una tercera liberación. Todos los casos de uso pendientes (CDU16, CDU17 y CDU19 a CDU22) se agrupan en la v1.1.0, que es la última versión. La v1.2.0, prevista para el 24/12/2026, no se liberó. El detalle está en [Planificación](Planificación).

**2. Versionado.** Se mantiene la política de la v1.0.0: el POM padre es la versión del producto y solo cambia en las liberaciones (1.1.0). Los módulos `comun`, `servidor` y `cliente` suben una versión menor por cada caso de uso integrado, y la rama de liberación los lleva en `1.21.0`, que es la versión del último caso de uso (CDU22).

**3. Proceso de liberación.** Igual que en la v1.0.0: se crea la rama `release/1.1.0` desde `develop`, se quita `-SNAPSHOT` del POM padre, se ajustan las versiones de los módulos y se verifica con `mvn clean verify`. La rama se integra en `main` mediante una Pull Request con un commit de fusión. Sobre ese commit se crea la etiqueta anotada `v1.1.0` y se publica la release de GitHub con los paquetes y las notas de la versión. Después se fusiona `main` en `develop`.

**4. Fecha de la liberación.** Estaba prevista para el 09/12/2026 en el plan inicial. Tras revisar el calendario (06/12/2026) se fijó el 14/12/2026 como fecha máxima, y finalmente se libera el 11/12/2026, tres días antes de esa fecha y cuatro antes de la entrega.

**5. Ramas de corrección.** Las ramas que corrigen errores y salen de `develop` se llaman `bugfix/*`. El nombre `hotfix/*` queda reservado para las correcciones urgentes que salen de `main`.

**6. Módulo común y separación cliente-servidor.** Tras la revisión de la profesora (09/12/2026), que detectó que el cliente usaba clases internas del servidor (por ejemplo, `AutenticacionServiceImpl` en el inicio de sesión), se creó el módulo `comun` con los tipos compartidos (`Rol`, `Sesion`, `IAutenticacionService`, `Permiso` y `Prioridad`), que mantienen su paquete original. El cliente depende solo de `comun` y se comunica con el servidor únicamente por HTTP; su dependencia del servidor queda limitada a las pruebas. El inicio de sesión (CDU1) pasa a hacerse por HTTP, en el puerto 8101. El diagrama de componentes está en [Organización del proyecto](Organización-del-proyecto).

### Trazabilidad

- [Pull Request release/1.1.0 a main](https://github.com/SheilaCS/ISO2-2026-C201/pulls?q=is%3Apr+release%2F1.1.0)
- [Pull Request #128: módulo común e inicio de sesión por HTTP](https://github.com/SheilaCS/ISO2-2026-C201/pull/128)
- [Release v1.1.0 en GitHub](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.1.0)
- [Pull Request #141: release/1.1.0 a main](https://github.com/SheilaCS/ISO2-2026-C201/pull/141)
- [Planificación](Planificación)
- [Inventario](Inventario)

---

## Versiones no liberadas

**v1.2.0.** Estaba prevista para el 24/12/2026 y no se liberó: su contenido se adelantó a la v1.1.0 porque el proyecto se entrega el 15/12/2026. Todos los casos de uso pendientes se agrupan en la v1.1.0, que es la última versión. Se mantiene el versionado semántico: los módulos `comun`, `servidor` y `cliente` suben una versión menor por cada caso de uso integrado. El detalle está en [Planificación](Planificación).