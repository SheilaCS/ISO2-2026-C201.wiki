# 🚀 Liberaciones

Esta página recoge las versiones liberadas del sistema, su contenido, las decisiones tomadas y los enlaces de trazabilidad. Las liberaciones siguen el proceso del apartado 4.7 del plan de gestión de la configuración.

## Resumen de liberaciones

| Versión | Fecha prevista inicial | Fecha prevista revisada | Fecha real | Contenido | Estado |
|---|---|---|---|---|---|
| v1.0.0 (MVP) | 26/11/2026 | 30/11/2026 | 30/11/2026 | 16 casos de uso (CDU1 a CDU15 y CDU18) | Liberada |
| v1.1.0 | 09/12/2026 | 14/12/2026 | 11/12/2026 | CDU16, CDU17 y CDU19 a CDU22 | Liberada |
| v1.2.0 | 24/12/2026 | — | — | Integrada en la v1.1.0 | No se liberará |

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
| Servidor | 827 | 0 | 0 | 0 | 97 % | 93 % |
| Cliente | 641 | 0 | 0 | 0 | 98 % | 94 % |
| **Total** | **1468** | **0** | **0** | **0** | | |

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

## Próximas liberaciones

Tras la v1.0.0, `develop` continúa con la siguiente versión de desarrollo. Los casos de uso pendientes (CDU16, CDU17 y CDU19 a CDU22) se liberarán todos en la **v1.1.0, prevista el 14/12/2026**, un día antes de la entrega del proyecto (15/12/2026). La v1.2.0 prevista inicialmente para el 24/12/2026 no se liberará: su contenido se adelanta a la v1.1.0 porque el proyecto se entrega antes de esa fecha.

**Supresión de la v1.2.0.** El plan inicial preveía tres versiones (1.0.0, 1.1.0 y 1.2.0). Como la entrega del proyecto es el 15/12/2026, no hay margen para una tercera liberación. Todos los casos de uso pendientes se agrupan en la v1.1.0, que pasa a ser la última versión. Se mantiene el versionado semántico: los módulos `servidor` y `cliente` siguen subiendo una versión menor por cada caso de uso integrado. El detalle está en [Planificación](Planificación).