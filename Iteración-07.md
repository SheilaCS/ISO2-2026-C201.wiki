# 🔁 Iteración 7

## 📌 ¿Qué se ha realizado en la iteración 7?

El requisito funcional **RF10** se realiza mediante el **CDU7 — Registrar la realización de la prueba e incidencias**, por parte del médico.

Forma parte de la fase de **Construcción** y está asignado al trío formado por Juan Manuel Ferrero, Mateo Bretaño y Tomás Rodríguez.

Se han implementado el servidor, el cliente y sus pruebas en la [PR #67](https://github.com/SheilaCS/ISO2-2026-C201/pull/67). Quedan pendientes los diagramas, las evidencias de pruebas y el cierre de la revisión.

**Dependencias:** RF01 para la autenticación, RF06 para la solicitud y RF13 para la cita. El servidor consulta el servicio de citas para comprobar su existencia y su correspondencia con la solicitud.

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#resumen)

---

## Requisitos

Las siguientes reglas describen el comportamiento implementado, pendiente de cerrar su revisión:

- Solo el rol `MEDICO` puede registrar y consultar realizaciones.
- Cada realización contiene un UUID, el identificador de cita, el de solicitud, la fecha, las observaciones, la incidencia y el estado.
- Los identificadores de cita y solicitud deben ser positivos.
- La cita debe existir y corresponder a la solicitud indicada.
- La fecha es obligatoria y no puede ser futura.
- Debe indicarse al menos una observación o una incidencia.
- Solo se permite una realización por cita.
- Sin incidencia, el estado es `REALIZADA`; con incidencia, `REALIZADA_CON_INCIDENCIA`.
- Se permite consultar por cita y listar las realizaciones registradas.
- El almacenamiento es en memoria.

**Pendiente de corregir en la versión revisada:** rechazar el registro de realizaciones sobre citas canceladas.

### Análisis textual gráfico del caso de uso

<img width="1841" height="682" alt="Captura de pantalla 2026-11-25 160214" src="https://github.com/user-attachments/assets/4de2c848-b3a5-42b5-b701-c8f527c80b83" />

---

## Análisis

**Vista estática – Diagrama de clases de análisis**

### Aplicación Servidor

<img width="1012" height="547" alt="image" src="https://github.com/user-attachments/assets/b6d66a44-8781-43cc-a7fb-425ffee88439" />


### Aplicación Cliente

<img width="592" height="387" alt="image" src="https://github.com/user-attachments/assets/cb5925ae-167b-440d-8483-2c69747603ba" />

---

## Diseño

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

<img width="1560" height="600" alt="image" src="https://github.com/user-attachments/assets/5fc1cf9d-ea15-41cd-b932-9c98b264d3e7" />


### Aplicación Cliente

<img width="1196" height="767" alt="image" src="https://github.com/user-attachments/assets/8f59cdff-45bb-4e07-a9e5-5013a050e7fb" />

---

**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor

El flujo representa el registro de una realización. El servidor autentica la petición y comprueba que el usuario tiene el rol `MEDICO`.

El servicio valida los datos, consulta la existencia de la cita y comprueba su correspondencia con la solicitud. Si no existe otra realización para esa cita, genera el UUID, guarda el registro en memoria y responde con `201`.

<img width="972" height="792" alt="image" src="https://github.com/user-attachments/assets/03638115-f4be-4606-98f9-d05602066c76" />

### Aplicación Cliente

El médico introduce las credenciales y los datos de la realización. La pantalla valida los identificadores, la fecha y la presencia de observaciones o incidencias.

Si son correctos, envía la petición HTTP en segundo plano. Si el servidor acepta la operación, muestra el registro en la tabla; si la rechaza, muestra el error.

<img width="972" height="770" alt="image" src="https://github.com/user-attachments/assets/f7b7b62f-204a-4abe-9a7d-b646e4ef4cbb" />

---

## Implementación

### Aplicación Servidor

👤 **Código aportado por:** Tomás Rodríguez.

- **Paquete:** `com.sescam.radiodiagnostico.realizacion`.
- **Pull request:** [PR #67](https://github.com/SheilaCS/ISO2-2026-C201/pull/67).

| Clase o interfaz | Función |
|---|---|
| `RealizacionPrueba` | Datos inmutables de la realización. |
| `IRealizacionService` | Contrato de registro y consulta. |
| `RealizacionServiceImpl` | Validaciones, estados y almacenamiento en memoria. |
| `IRealizacionProveedor` | Contrato para comprobar citas y su relación con solicitudes. |
| `ProveedorRealizacionHttp` | Consulta al servidor de citas mediante HTTP. |
| `RealizacionHttpServer` | Peticiones HTTP, autenticación y permisos. |

La comunicación utiliza formularios codificados en UTF-8.

| Operación | Petición |
|---|---|
| Registrar realización | `POST /realizaciones` |
| Consultar por cita | `GET /realizaciones?idCita=...` |
| Listar realizaciones | `GET /realizaciones` |

El servidor escucha por defecto en **8086**, configurable mediante `realizacion.puerto`.

La autenticación utiliza el servicio existente y HTTP Basic para la demostración local. Devuelve `401` si las credenciales son incorrectas y `403` si el rol no es `MEDICO`.

### Aplicación Cliente

👤 **Código aportado por:** Tomás Rodríguez.

- **Paquete:** `com.sescam.radiodiagnostico.cliente.realizacion`.
- **Pull request:** [PR #67](https://github.com/SheilaCS/ISO2-2026-C201/pull/67).

| Clase | Función |
|---|---|
| `RealizacionGUI` | Formulario, credenciales, tabla y acciones de registro y consulta. |
| `RealizacionHttpClient` | Comunicación HTTP y envío de credenciales. |
| `ValidacionesRealizacion` | Validación previa de identificadores, fecha y textos. |

La interfaz está desarrollada con Java Swing. Las peticiones se ejecutan mediante `SwingWorker` para no bloquear la ventana.

| Botón | Operación |
|---|---|
| Registrar realización | Envía los datos al servidor. |
| Consultar por cita | Recupera la realización de la cita indicada. |
| Listar todas | Recupera las realizaciones registradas. |

El cliente se conecta por defecto a `http://127.0.0.1:8086/realizaciones`.

### Integración

El proveedor consulta por defecto el servidor de citas en:

`http://127.0.0.1:8080/citas/consultar?id=...`

Durante la revisión se corrigieron el puerto de realización, la ruta de consulta de citas y la comprobación de la correspondencia entre cita y solicitud.

Para utilizar el flujo completo deben estar arrancados el servidor de citas y el de realización.

| Usuario | Contraseña | Resultado esperado |
|---|---|---|
| `medico.demo` | `demo` | Acceso permitido. |
| `administrativo.demo`, `admin.demo`, `paciente.demo` | `demo` | `403` — rol sin permiso. |
| Credenciales incorrectas | — | `401` — acceso rechazado. |

Los registros se guardan en memoria y se pierden al detener el servidor.

---

## Pruebas

Las clases utilizan JUnit Jupiter y nombres descriptivos mediante `@DisplayName`.

### Aplicación Servidor

| Clase de pruebas | Comprobaciones |
|---|---|
| `RealizacionServiceImplTest` | Registro, consulta, estados, datos inválidos y duplicados. |
| `ProveedorRealizacionHttpTest` | Existencia de cita, correspondencia con la solicitud y servidor no disponible. |
| `RealizacionHttpServerTest` | Registro, consulta, listado, permisos y códigos HTTP. |

Las pruebas del proveedor utilizan un servidor HTTP simulado. Las del servidor de realización utilizan un proveedor y una autenticación simulados.

**Resultados de ejecución:** pendientes de incorporar.

<img width="1141" height="300" alt="image" src="https://github.com/user-attachments/assets/39e884d7-b6b3-4954-adeb-350515355c2b" />

#### Cobertura con JaCoCo

Pendiente de consultar el informe del paquete `com.sescam.radiodiagnostico.realizacion` y registrar sus resultados.

El objetivo es alcanzar al menos el **75 % de cobertura de líneas**.

<img width="1392" height="322" alt="image" src="https://github.com/user-attachments/assets/08e6f989-0330-447f-9ae8-a097c5294a83" />

### Aplicación Cliente

| Clase de pruebas | Comprobaciones |
|---|---|
| `ValidacionesRealizacionTest` | Identificadores, fechas y observaciones o incidencias. |
| `RealizacionHttpClientTest` | Peticiones y tratamiento de respuestas HTTP. |
| `RealizacionGUITest` | Construcción de la pantalla, validaciones, operaciones y errores. |

Las pruebas utilizan componentes simulados para comprobar el cliente de forma aislada.

**Resultados de ejecución:** pendientes de incorporar.

<img width="1170" height="312" alt="image" src="https://github.com/user-attachments/assets/1d83f4f3-acc4-4e83-98b1-6dc3fa43ef9a" />

#### Cobertura con JaCoCo

Pendiente de consultar el informe del paquete `com.sescam.radiodiagnostico.cliente.realizacion` y registrar sus resultados.

El objetivo es alcanzar al menos el **75 % de cobertura de líneas**.

<img width="1497" height="336" alt="image" src="https://github.com/user-attachments/assets/a2c5f1c6-909c-4121-a93a-93f1aa7bcc0d" />

### Pruebas de acceso no autorizado

Esta actividad evalúa **RNF-SEG-02** y **RNF-SEG-04** (confidencialidad) y **RNF-SEG-05** (integridad).

Solo el rol `MEDICO` puede acceder a las operaciones de realización.

| Usuario | Rol | Acción | Resultado esperado | Resultado obtenido |
|---|---|---|---|---|
| `medico.demo` | `MEDICO` | Registrar y consultar | Permitido | Pendiente de evidencias. |
| `administrativo.demo` | `ADMINISTRATIVO` | Registrar y consultar | `403` | Pendiente de evidencias. |
| `paciente.demo` | `PACIENTE` | Registrar y consultar | `403` | Pendiente de evidencias. |
| `admin.demo` | `ADMINISTRADOR` | Registrar y consultar | `403` | Pendiente de evidencias. |
| Credenciales incorrectas | — | Registrar y consultar | `401` | Pendiente de evidencias. |

Existen pruebas automatizadas de rechazo para varias combinaciones de rol y operación. Queda completar la evidencia con la autenticación real y comprobar que los rechazos no crean registros.

<img width="690" height="220" alt="image" src="https://github.com/user-attachments/assets/88a2b38d-5eb8-4def-9b49-3df85cfad917" />

[Insertar captura de comprobación manual con un rol no autorizado]

### Revisión independiente

Se ha revisado la PR #67 y comprobado el proveedor contra el servidor real de citas:

- Reconoce una cita existente.
- Rechaza una cita inexistente.
- Reconoce la solicitud correspondiente.
- Rechaza una solicitud que no corresponde a la cita.

En la versión revisada se detectó que una cita cancelada todavía puede registrarse como realizada. Queda pendiente corregir ese comportamiento y añadir una prueba que compruebe el rechazo sin guardar datos.

La revisión parcial de integración no sustituye la ejecución completa de JUnit ni la comprobación manual del flujo desde la pantalla.

---

## Resumen

| Fase | Responsable | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Trío | Pendiente de cierre | Reglas documentadas; revisar el tratamiento de citas canceladas. |
| Análisis | Mateo | Por hacer | Diagramas del servidor y del cliente. |
| Diseño | Mateo | Por hacer | Clases y secuencias de diseño. |
| Implementación del servidor | Tomás | Implementada, en revisión | PR #67. |
| Pruebas del servidor | Tomás | Implementadas | Pendientes de resultados y cobertura. |
| Implementación y pruebas del cliente | Tomás | Implementadas, en revisión | Pendientes de resultados y cobertura. |
| Pruebas de acceso no autorizado | Trío | Pendientes de cierre | Incorporar evidencias y comprobar ausencia de cambios. |
| Revisión e integración | Mateo y Juanma | En curso | Completar las correcciones y la validación. |

⏱️ **Horas previstas — planificación base:** 23 h.  
💰 **Coste previsto — planificación base:** 575 €.  
📅 **Duración prevista — planificación base:** 5 días laborables.  
**Horas reales:** por completar.  
**Duración real:** por completar al cerrar la iteración.

**Seguimiento:** [Issue #16 — Entregar Iteración 7](https://github.com/SheilaCS/ISO2-2026-C201/issues/16).

**Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).