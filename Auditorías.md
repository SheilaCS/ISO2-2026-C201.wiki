# ⚒️ Auditorías

> **Auditoría de la versión 1.0.0 (MVP).** El informe completo, con los indicadores, la evaluación por iteración, el registro de hallazgos de seguridad y los requisitos no funcionales, está en el documento [Evaluación de calidad v1.0.0 (PDF)](https://github.com/SheilaCS/ISO2-2026-C201/blob/5de832bc98442a68cf267f7b071d745643f7b7a6/Plantilla_Trabajo_Evaluacio%CC%81n_de_Calidad_ISOii_v2_0.pdf)
## Datos de auditoría
La auditoría de configuración de la versión 1.0.0 (MVP) se realizó sobre la rama de liberación correspondiente antes de su publicación definitiva. Su objetivo fue verificar que la línea base del proyecto estuviera correctamente preparada para la entrega, comprobando tanto los aspectos funcionales como los elementos de configuración asociados a la versión. La auditoría fue realizada por miembros independientes del equipo de desarrollo, garantizando la objetividad del proceso. La revisión se llevó a cabo tras la autorización del Comité de Control de Cambios (CCB).

| Dato | Valor |
|------|--------|
| Versión auditada | v1.0.0 (MVP: CDU1 a CDU9, CDU11 y CDU12) |
| Configuración examinada | Rama release/1.0.0 |
| Auditor | Tomás y Sheila |
| CCB | Equipo al completo |
| Referencias | Apartados 4.7 (liberaciones) y 4.8.5 (auditorías de configuración) |

## Auditoría funcional
La auditoría funcional tuvo como finalidad comprobar que todos los casos de uso previstos para la versión 1.0.0 estuvieran efectivamente integrados y disponibles en la configuración liberada. Durante la revisión se verificó que los requisitos incluidos en el alcance del MVP se encontraban incorporados en la rama de liberación y que las correspondientes solicitudes de integración habían sido completadas correctamente.

Además, se revisaron los resultados de las pruebas automatizadas y del proceso de integración continua. Las ejecuciones de validación finalizaron satisfactoriamente, sin errores ni fallos críticos, y los informes de cobertura mostraron valores superiores a los mínimos establecidos por el proyecto. Como resultado, se concluyó que la funcionalidad prevista para la versión estaba correctamente implementada y validada.

| CDU | Caso de uso | Estado |
|------|----------|-----------|
| CDU1 | Iniciar sesión (RF01) | Integrado |
| CDU2 | Solicitar pruebas médicas (RF03) | Integrado |
| CDU3 | Gestionar citas (RF13) | Integrado |
| CDU4 | Gestión de pacientes (RF12) | Integrado |
| CDU5 | Configurar parámetros (RF05) | Integrado |
| CDU6 | Gestionar agendas (RF14) | Integrado |
| CDU7 | Registrar realización e incidencias (RF10) | Integrado |
| CDU8 | Generar informes de mantenimiento (RF08) | Integrado |
| CDU9 | Gestionar mis citas (RF02) | Integrado |
| CDU11 | Gestionar calidad y seguridad (RF18) | Integrado |
| CDU12 | Historial de pruebas (RF04) | Integrado |
| CDU15 | Listas de espera y huecos (RF15) | No aplica (Fuera de la v1.0.0) |

### Resultados de pruebas

| Comprobación | Resultado |
|-------------|------------|
| Pruebas JUnit | Correctas |
| Errores | 0 |
| Fallos | 0 |
| Cobertura servidor | 96% instrucciones / 94% ramas |
| Cobertura cliente | 98% instrucciones / 93% ramas |
| Cobertura mínima exigida | Superada por todos los paquetes |

## Auditoría física
La auditoría física se centró en comprobar la coherencia entre los elementos almacenados en el repositorio y la configuración que iba a ser liberada. Se verificó la correspondencia entre el inventario de configuración y los artefactos existentes, la correcta creación de etiquetas de versión, la consistencia de las versiones declaradas en los archivos de construcción y la adecuación de los paquetes generados.

| Comprobación | Resultado | Observaciones |
|-------------|------------|---------------|
| Inventario actualizado | Cumple | Coincide con los elementos almacenados |
| Etiqueta de versión correcta | Cumple | La etiqueta apunta al commit auditado |
| Versiones de los POM coherentes | Cumple | Sin versiones SNAPSHOT |
| Versión de Java coherente | Cumple | Java 17 en POM y Github Actions |
| Paquetes publicados correctos | Cumple | Corresponden a la versión liberada |
| Wiki coherente con el código | Cumple | Documentación actualizada |
| Página de liberaciones creada | Cumple | Incluye la versión v1.0.0 |

## Criterios de liberación
Antes de autorizar la publicación de la versión se verificó el cumplimiento de los criterios de liberación definidos en el plan de configuración. Entre ellos se encontraba la finalización de los casos de uso previstos, el cierre de las solicitudes de cambio asociadas, la correcta ejecución del proceso de construcción y validación, la inexistencia de cambios aprobados pendientes de integrar y la actualización de la documentación de trazabilidad.

La auditoría confirmó que todos estos requisitos habían sido satisfechos, por lo que la configuración podía considerarse apta para su liberación oficial.

| Criterio | Estado |
|-----------|---------|
| Casos de uso previstos completados | Cumple |
| Pull Requests cerradas | Cumple |
| mvn clean verify correcto | Cumple |
| GitHub Actions correcto | Cumple |
| Sin cambios pendientes aprobados | Cumple |
| Trazabilidad actualizada | Cumple |
| Auditoría realizada | Cumple |
| Línea base aprobada por el CCB | Cumple |

## Discrepancias detectadas y resolución
Durante la preparación de la versión se identificaron diversas discrepancias relacionadas con funcionalidades pendientes de integrar, inconsistencias en las versiones de construcción, ausencia de determinadas etiquetas de configuración y documentación desactualizada. También se detectaron algunos errores de trazabilidad y diferencias entre las decisiones técnicas registradas y las inicialmente planificadas.

Todas las incidencias fueron corregidas antes de la publicación de la versión mediante la integración de los cambios pendientes, la actualización de la documentación, la normalización de las versiones y el registro adecuado de las decisiones adoptadas. Al cierre de la auditoría no permanecía ninguna discrepancia abierta.

| ID | Discrepancia | Resolución | Estado |
|----|-------------|-----------|---------|
| D1 | CDU4 cliente sin integrar | Integrado mediante la PR correspondiente | Resuelta |
| D2 | CDU7 pendiente | Integrado | Resuelta |
| D3 | CDU8 pendiente | Integrado | Resuelta |
| D4 | Versiones de POM incoherentes | Ajuste de versiones y eliminación de SNAPSHOT | Resuelta |
| D5 | Ausencia de etiquetas de liberación | Creación de la versión etiquetada | Resuelta |
| D6 | Diferencia entre Java 17 y Java 21 | Se adopta Java 17 como versión oficial | Resuelta |
| D7 | Wiki desactualizada | Actualización completa de la documentación | Resuelta |
| D8 | Revisión independiente sin registrar | Registro añadido en la documentación | Resuelta |
| D9 | Errores en DECISIONS.md y trazabilidad | Corrección de referencias y enlaces | Resuelta |
| D10 | Retraso en la publicación de la release | Publicación realizada y retraso documentado | Resuelta |

## Hitos de liberación
El proceso de liberación incluyó la finalización de los últimos casos de uso del MVP, la creación de la rama de liberación, la ejecución de las pruebas de preproducción, la realización de la auditoría de configuración y la aprobación final por parte del Comité de Control de Cambios.

Aunque la fecha inicialmente prevista para la publicación no pudo cumplirse, el retraso fue documentado formalmente y no afectó a la calidad de la configuración liberada. Tras superar todas las verificaciones, la versión fue etiquetada y publicada oficialmente.

| Fecha | Actividad |
|---------|-----------|
| 26/11/2026 | Integración del último caso de uso del MVP |
| 26/11/2026 | Fecha prevista para la liberación de la versión |
| 30/11/2026 | Creación de la rama release/1.0.0 |
| 30/11/2026 | Construcción y pruebas de preproducción |
| 30/11/2026 | Auditoría de la línea base |
| 30/11/2026 | Aprobación del CCB |
| 30/11/2026 | Etiquetado y publicación de la release |
| 30/11/2026 | Actualización de trazabilidad y documentación |

## Conclusión
Las funcionalidades incluidas en el alcance del MVP fueron verificadas satisfactoriamente, los artefactos de configuración mostraron un estado coherente y todas las discrepancias identificadas fueron resueltas antes de la entrega.
Por tanto, la auditoría recomendó la aprobación de la versión y su publicación como primera liberación estable del proyecto.

| Aspecto evaluado | Resultado |
|------------------|------------|
| Casos de uso incluidos en el alcance | Verificados |
| Pruebas y validación | Superadas |
| Coherencia de la configuración | Correcta |
| Discrepancias detectadas | Resueltas |
| Criterios de liberación | Cumplidos |
| Estado final de la versión | Aprobada para liberación |