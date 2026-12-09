# 🔁 Iteración 13

📅 **Inicio previsto:** 01/12 · **Fin previsto:** 04/12 · **Fin real registrado:** 30/11 (con adelanto) · **Versión:** servidor y cliente 1.12.0 · **Release:** [v1.0.0 (MVP, adelantada)](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.0.0).

> La iteración se completó antes de su inicio previsto: el código se integró el 30/11 ([PR #89](https://github.com/SheilaCS/ISO2-2026-C201/pull/89)) y se incluyó en la v1.0.0. Las fechas previstas se mantienen sin cambios, como indica la Planificación.

### Horas y costes

⏱️ **Horas previstas:** 23 h.  
💰 **Coste previsto:** 575 € (23 h × 25 €/h).  
📅 **Duración prevista:** 4 días laborables.  
**Horas reales registradas:** 14 h.  
**Coste real registrado:** 350 € (14 h × 25 €/h).  
**Duración real registrada:** 3 días laborables.

## 📌 ¿Qué se ha realizado en la iteración 13?

El requisito funcional **RF03** se realiza mediante el **CDU13 — Recibir notificaciones y recordatorios**, que permite a pacientes y médicos consultar los avisos de citas, recordatorios, preparación de pruebas e informes disponibles, y marcarlos como leídos.

**RF03:** Recibir notificaciones y recordatorios de citas, preparación e informes.

**Actores:** paciente y médico.

Forma parte de la fase de **Construcción** y está asignado al trío formado por Juan Manuel Ferrero, Mateo Bretaño y Tomás Rodríguez. Se han implementado la parte de servidor y la de cliente. La iteración terminó antes de lo previsto y se incluyó en la v1.0.0 (MVP).

**Dependencias:** RF01 (autenticación), RF13 (citas), RF06 (solicitudes), RF09 (informes) y RF17 (parámetros, para los protocolos de preparación).

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#resumen)

---

## Requisitos

- Cada usuario solo consulta y marca **sus propias** notificaciones; el destinatario se obtiene del inicio de sesión, nunca de la petición.
- Solo pueden usarlo los roles `PACIENTE` y `MEDICO`.
- Tipos de aviso: `CITA`, `RECORDATORIO`, `PREPARACION` e `INFORME`.
- Los avisos se generan a partir de los otros módulos al consultar la bandeja: citas, solicitudes, informes y protocolos de preparación.
- El recordatorio se muestra 24 horas antes de la cita (configurable).
- Un mismo evento no genera avisos duplicados.
- Si una cita se reprograma o se cancela, se retira su recordatorio anterior.
- Marcar como leída es repetible y no afecta a avisos ajenos.
- Las notificaciones se muestran dentro de la aplicación, sin correo ni SMS.

### Análisis textual del caso de uso

<img width="922" height="695" alt="Análisis textual del caso de uso" src="https://github.com/user-attachments/assets/702686b9-669c-4252-b408-2a400f8fc16e" />

---

## Análisis

**Vista estática – Diagrama de clases de análisis**

### Aplicación Servidor

<img width="709" height="340" alt="Clases de análisis del servidor" src="https://github.com/user-attachments/assets/245b0e7e-1872-43f2-9975-d92314eb3260" />

### Aplicación Cliente

<img width="389" height="91" alt="Clases de análisis del cliente" src="https://github.com/user-attachments/assets/9395f96d-15dc-4d66-b2ab-89bb40edde81" />

---

## Diseño

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

<img width="1420" height="721" alt="Clase de diseño del servidor" src="https://github.com/user-attachments/assets/4261664f-f6aa-4777-ba0e-435ae5874be5" />

### Aplicación Cliente

<img width="887" height="358" alt="Clase de diseño del cliente" src="https://github.com/user-attachments/assets/503b50f8-59b5-4821-98b7-1cda5703e47f" />

---

**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor

El servidor autentica la petición y comprueba que el rol sea paciente o médico. Después consulta los módulos de origen mediante `IntegracionNotificaciones`, sincroniza los avisos en `INotificacionesService` y devuelve las notificaciones disponibles del usuario, de la más reciente a la más antigua. Si un origen no responde, devuelve `503` y conserva los avisos anteriores.

<img width="1599" height="765" alt="Diagrama de secuencia del servidor" src="https://github.com/user-attachments/assets/b76eca6e-ed7a-41e0-bee7-09e9b8a149ce" />

### Aplicación Cliente

El usuario introduce sus credenciales y pulsa «Actualizar». Si faltan credenciales, se le avisa; si no, la pantalla vacía la tabla, consulta el servidor mediante `NotificacionesHttpClient` y muestra los avisos o el error recibido.

<img width="1595" height="782" alt="Diagrama de secuencia del cliente" src="https://github.com/user-attachments/assets/932f3be2-f7ce-4aed-80b7-a42a91b3c278" />

---

## Implementación

### Aplicación Servidor

👤 **Realizado por:** Mateo Bretaño.

- **Rama:** `feature/cdu13-notificaciones`.
- **Paquete:** `com.sescam.radiodiagnostico.notificaciones`.
- **Pull request:** [PR #89](https://github.com/SheilaCS/ISO2-2026-C201/pull/89).

| Clase | Función |
|---|---|
| `Notificacion` | Datos inmutables del aviso: destinatario, tipo, asunto, mensaje, fecha y si está leído. |
| `INotificacionesService` | Contrato del servicio: publicar, consultar, marcar como leídas y sincronizar las notificaciones. |
| `NotificacionesServiceImpl` | Implementación en memoria del servicio, sin duplicar eventos. |
| `IntegracionNotificaciones` | Consulta por HTTP los módulos de citas, solicitudes, informes y parámetros, y genera los avisos. |
| `NotificacionesHttpServer` | Comunicación HTTP, autenticación y control de acceso. |

| Operación | Petición |
|---|---|
| Consultar mis notificaciones | `GET /notificaciones` |
| Marcar como leída | `POST /notificaciones/{id}/leida` |

El servidor escucha en el puerto **8094**. Utiliza autenticación HTTP Basic con el servicio del CDU1: responde `401` ante credenciales incorrectas, `403` si el rol no es paciente ni médico y `503` si un módulo de origen no está disponible. No admite parámetros de consulta, para que nadie pueda pedir los avisos de otro usuario.

### Aplicación Cliente

👤 **Realizado por:** Mateo Bretaño.

| Clase | Función |
|---|---|
| `NotificacionesHttpClient` | Consulta los avisos y los marca como leídos; decodifica cada campo por separado. |
| `NotificacionesGUI` | Pantalla con credenciales, tabla de avisos y botones «Actualizar» y «Marcar como leída». Las peticiones se ejecutan en segundo plano. |

### Integración

El cliente y el servidor se integraron en `develop` mediante la [PR #89](https://github.com/SheilaCS/ISO2-2026-C201/pull/89).

Para ejecutarla: arrancar los servidores de origen (citas 8080, solicitudes 8083, parámetros 8084 e informes 8085), después `NotificacionesHttpServer` (método `main`, puerto 8094) y por último `NotificacionesGUI`.

---

## Pruebas

### Aplicación Servidor

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `NotificacionesServiceTest` | 10 | 0 | 0 | 0 |
| `NotificacionesHttpServerTest` | 12 | 0 | 0 | 0 |
| `IntegracionNotificacionesTest` | 7 | 0 | 0 | 0 |
| **Total** | **29** | **0** | **0** | **0** |

<img width="913" height="219" alt="Pruebas del servidor" src="https://github.com/user-attachments/assets/4251d5fe-a4ee-4e2b-bf40-74878da53f47" />

Las pruebas del servicio comprueban los tipos admitidos, que no se dupliquen eventos, la separación por destinatario, la fecha de disponibilidad, el orden, el marcado como leído y que una sincronización incorrecta no deje cambios parciales. Las de integración comprueban la generación de los cuatro tipos de aviso, la retirada de recordatorios al reprogramar o cancelar y el rechazo de respuestas ajenas o mal formadas.

#### Cobertura con JaCoCo

| Métrica del paquete `notificaciones` | Resultado |
|---|---:|
| Líneas cubiertas | 349 de 370 |
| Cobertura de líneas | **94,32 %** |
| Cobertura de instrucciones | **94 %** |
| Cobertura de ramas | **89,08 %** |

<img width="1093" height="241" alt="Cobertura JaCoCo del servidor" src="https://github.com/user-attachments/assets/105d61d1-d4c5-4252-803d-82315b5e41de" />

### Aplicación Cliente

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `NotificacionesHttpClientTest` | 10 | 0 | 0 | 0 |
| `NotificacionesGUITest` | 7 | 0 | 0 | 0 |
| **Total** | **17** | **0** | **0** | **0** |

<img width="881" height="186" alt="Pruebas del cliente" src="https://github.com/user-attachments/assets/a75c52ef-9c8e-4d03-81cb-635c53cee60e" />

#### Cobertura con JaCoCo

| Métrica del paquete `cliente.notificaciones` | Resultado |
|---|---:|
| Líneas cubiertas | 152 de 163 |
| Cobertura de líneas | **93,25 %** |
| Cobertura de instrucciones | **96 %** |
| Cobertura de ramas | **95,24 %** |

<img width="1246" height="248" alt="Cobertura JaCoCo del cliente" src="https://github.com/user-attachments/assets/2dc4616e-bea1-4eac-b048-50ed77018540" />

### Clases de equivalencia y valores límite

Se aplican a la operación `publicar` del servicio, que crea el aviso que después ve el usuario en su bandeja.

| Campo o condición | Clase válida y valores seleccionados | Clase o condición no válida |
|---|---|---|
| Clave del evento | Texto presente, con o sin espacios exteriores (`"evento-N1"`, `"  evento-N2  "`). | Vacía o solo espacios. |
| Destinatario | Usuario presente, con o sin espacios exteriores (`paciente.demo`). | Vacío o solo espacios. |
| Tipo | `CITA`, `RECORDATORIO`, `PREPARACION` o `INFORME`. | Cualquier otro valor (`OTRO`). |
| Asunto y mensaje | Texto presente, con o sin espacios exteriores. | Vacío, solo espacios o nulo. |
| Fecha de disponibilidad | Pasada (un día antes) o igual al instante actual, que es el límite: el aviso aparece en la bandeja. Futura (un segundo después): se guarda, pero todavía no aparece. | Nula. |
| Evento repetido | Primer aviso del evento para ese destinatario. | Mismo evento y destinatario: no se duplica y se devuelve el aviso existente. |

Las clases no válidas se prueban por separado en `NotificacionesServiceTest` (casos «Valida campos obligatorios y tipos sin guardar avisos inválidos» y «Publica los tipos admitidos sin duplicar eventos»), para que un error no oculte a otro.

### Combinación de valores válidos mediante pairwise

Se combinan tres factores: el tipo (4 valores), la disponibilidad (pasada, límite y futura) y los textos con o sin espacios exteriores. Todas las combinaciones serían 4 × 3 × 2 = 24; los 12 casos de la tabla cubren todos los pares de valores. Se prueba en `NotificacionesServicePairwiseTest`.

| Caso | Tipo | Disponibilidad | Espacios exteriores | Resultado esperado |
|---|---|---|---|---|
| N1 | `CITA` | Pasada | No | En la bandeja; se puede marcar como leído |
| N2 | `CITA` | Límite (ahora) | Sí | En la bandeja; se puede marcar como leído |
| N3 | `CITA` | Futura | No | Guardado, aún no aparece ni se puede marcar |
| N4 | `RECORDATORIO` | Pasada | Sí | En la bandeja; se puede marcar como leído |
| N5 | `RECORDATORIO` | Límite (ahora) | No | En la bandeja; se puede marcar como leído |
| N6 | `RECORDATORIO` | Futura | Sí | Guardado, aún no aparece ni se puede marcar |
| N7 | `PREPARACION` | Pasada | No | En la bandeja; se puede marcar como leído |
| N8 | `PREPARACION` | Límite (ahora) | Sí | En la bandeja; se puede marcar como leído |
| N9 | `PREPARACION` | Futura | No | Guardado, aún no aparece ni se puede marcar |
| N10 | `INFORME` | Pasada | Sí | En la bandeja; se puede marcar como leído |
| N11 | `INFORME` | Límite (ahora) | No | En la bandeja; se puede marcar como leído |
| N12 | `INFORME` | Futura | Sí | Guardado, aún no aparece ni se puede marcar |

Cada caso comprueba que se genera el identificador, que se recortan los espacios exteriores de los textos, que se conservan el tipo y la fecha y que el aviso empieza sin leer. También comprueba si aparece al consultar la bandeja y si se puede marcar como leído.

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `NotificacionesServicePairwiseTest` | 12 | 0 | 0 | 0 |

[Código de las pruebas](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/servidor/src/test/java/com/sescam/radiodiagnostico/notificaciones/NotificacionesServicePairwiseTest.java). Se añadieron el 10/12/2026 mediante la [PR #138](https://github.com/SheilaCS/ISO2-2026-C201/pull/138).

### Pruebas de acceso no autorizado

Esta actividad evalúa **RNF-SEG-02** y **RNF-SEG-04** (confidencialidad) y, en el marcado como leída, **RNF-SEG-05** (integridad).

| Usuario | Rol | Acción | Resultado esperado | Resultado obtenido |
|---|---|---|---|---|
| `paciente.demo` | `PACIENTE` | Consultar y marcar sus avisos | Permitido | ✅ Permitido |
| `medico.demo` | `MEDICO` | Consultar y marcar sus avisos | Permitido | ✅ Permitido |
| `medico.demo` | `MEDICO` | Ver o marcar el aviso de otro destinatario | Rechazado | ✅ `404`, sin cambios |
| `administrativo.demo` | `ADMINISTRATIVO` | Consultar o marcar | `403` | ✅ `403`, sin cambios |
| `admin.demo` | `ADMINISTRADOR` | Consultar o marcar | `403` | ✅ `403`, sin cambios |
| Credenciales incorrectas | — | Cualquier operación | `401` | ✅ `401` |

**Prueba unitaria:** `NotificacionesHttpServerTest` («Los roles no destinatarios reciben 403 sin modificar datos» y «El médico no ve ni marca el aviso de otro destinatario»).

<img width="879" height="152" alt="Prueba unitaria de acceso no autorizado" src="https://github.com/user-attachments/assets/7a46bf5f-49e9-4546-af78-e87bd7d04c1b" />

**Comprobación manual:** desde la pantalla, con el usuario `administrativo.demo`, «Actualizar» muestra el aviso de acceso denegado.

<img width="981" height="488" alt="Comprobación manual de acceso no autorizado" src="https://github.com/user-attachments/assets/0eb5c1b2-3f8b-4339-ae37-2fd23d74e62c" />

### Revisión independiente

- [PR #89](https://github.com/SheilaCS/ISO2-2026-C201/pull/89): revisada y aprobada por Sheila antes del merge.

---

## Resumen

| Fase | Responsable | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Trío | Realizado | Reglas y análisis textual. |
| Análisis | Juan Manuel | Realizado | Clases de análisis del servidor y del cliente. |
| Diseño | Juan Manuel | Realizado | Clases y secuencias de diseño. |
| Implementación del servidor | Mateo | Realizada | Integrada mediante la PR #89. |
| Pruebas del servidor | Mateo | Superadas | 29 pruebas; cobertura de líneas del 94,32 %. |
| Implementación y pruebas del cliente | Mateo | Realizada | 17 pruebas; cobertura de líneas del 93,25 %. |
| Pruebas de acceso no autorizado | Trío | Realizadas | RNF-SEG-02, RNF-SEG-04 y RNF-SEG-05. |
| Clases de equivalencia y pairwise | Juan Manuel | Superadas | 12 combinaciones válidas de tipo, disponibilidad y textos. |
| Revisión e integración | Sheila | Realizada | PR #89 aprobada con checks correctos. |

⏱️ **Horas previstas — planificación base:** 23 h.  
💰 **Coste previsto — planificación base:** 575 €.  
📅 **Duración prevista — planificación base:** 4 días laborables.  
⏱️ **Horas reales:** 14 h.  
📅 **Duración real:** 3 días laborables.

**Seguimiento:** [Issue #22 — Entregar Iteración 13](https://github.com/SheilaCS/ISO2-2026-C201/issues/22).

**Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).