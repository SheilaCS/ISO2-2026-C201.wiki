# 🔁 Iteración 7

📅 **Inicio previsto:** 19/11 · **Fin previsto:** 24/11 · **Fin real registrado:** 25/11 (con retraso) · **Versión:** servidor y cliente 1.6.0 · **Release:** [v1.0.0 (MVP)](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.0.0).

> La iteración se completó un día después de su fin previsto: el código se integró el 25/11 ([PR #67](https://github.com/SheilaCS/ISO2-2026-C201/pull/67)). Las fechas previstas se mantienen sin cambios, como indica la Planificación.

### Horas y costes

⏱️ **Horas previstas:** 20 h.  
💰 **Coste previsto:** 500 € (20 h × 25 €/h).  
📅 **Duración prevista:** 5 días laborables.  
**Horas reales registradas:** 24 h.  
**Coste real registrado:** 600 € (24 h × 25 €/h).  
**Duración real registrada:** 5 días laborables.

## 📌 ¿Qué se ha realizado en la iteración 7?

El requisito funcional **RF10** se realiza mediante el **CDU7 — Registrar la realización de la prueba e incidencias**, por parte del médico.

Forma parte de la fase de **Construcción** y está asignado al trío formado por Juan Manuel Ferrero, Mateo Bretaño y Tomás Rodríguez.

Se han realizado los diagramas de análisis y diseño, la implementación del servidor y del cliente y las pruebas automatizadas. El código se recoge en la [PR #67](https://github.com/SheilaCS/ISO2-2026-C201/pull/67).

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

- Solo el rol `MEDICO` puede registrar y consultar realizaciones.
- Cada realización contiene un UUID, los identificadores de cita y solicitud, la fecha, las observaciones, la incidencia y el estado.
- Los identificadores de cita y solicitud deben ser positivos.
- La cita debe existir y corresponder a la solicitud indicada.
- La cita no puede estar cancelada.
- La fecha es obligatoria y no puede ser futura.
- Debe indicarse al menos una observación o una incidencia.
- Solo se permite una realización por cita.
- Sin incidencia, el estado es `REALIZADA`; con incidencia, `REALIZADA_CON_INCIDENCIA`.
- Se permite consultar por cita y listar las realizaciones registradas.
- El almacenamiento es en memoria.

**Observación de revisión:** resuelta el 10/12/2026. El servidor rechaza con `409` el registro sobre una cita cancelada y no guarda ningún dato ([PR #137](https://github.com/SheilaCS/ISO2-2026-C201/pull/137)).

### Análisis textual gráfico del caso de uso

<img width="1841" height="682" alt="Análisis textual del CDU7" src="https://github.com/user-attachments/assets/4de2c848-b3a5-42b5-b701-c8f527c80b83" />

---

## Análisis

👤 **Realizado por:** Mateo Bretaño.

**Vista estática – Diagrama de clases de análisis**

### Aplicación Servidor

<img width="1012" height="547" alt="Clases de análisis del servidor" src="https://github.com/user-attachments/assets/b6d66a44-8781-43cc-a7fb-425ffee88439" />

### Aplicación Cliente

<img width="592" height="387" alt="Clases de análisis del cliente" src="https://github.com/user-attachments/assets/cb5925ae-167b-440d-8483-2c69747603ba" />

---

## Diseño

👤 **Realizado por:** Mateo Bretaño.

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

<img width="1560" height="600" alt="Clases de diseño del servidor" src="https://github.com/user-attachments/assets/5fc1cf9d-ea15-41cd-b932-9c98b264d3e7" />

### Aplicación Cliente

<img width="1196" height="767" alt="Clases de diseño del cliente" src="https://github.com/user-attachments/assets/8f59cdff-45bb-4e07-a9e5-5013a050e7fb" />

---

**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor

El diagrama representa el flujo correcto del registro. El servidor autentica la petición y comprueba el rol `MEDICO`.

El servicio valida los datos, consulta la existencia de la cita y comprueba su correspondencia con la solicitud. Si no existe otra realización para esa cita, genera el UUID, guarda el registro en memoria y responde con `201`.

<img width="972" height="792" alt="Secuencia de diseño del servidor" src="https://github.com/user-attachments/assets/03638115-f4be-4606-98f9-d05602066c76" />

### Aplicación Cliente

El médico introduce las credenciales y los datos. La pantalla valida los identificadores, la fecha y la presencia de observaciones o incidencias.

Si son correctos, envía la petición HTTP mediante `SwingWorker`. Cuando el servidor acepta el registro, carga los datos en la tabla y muestra la confirmación.

<img width="972" height="770" alt="Secuencia de diseño del cliente" src="https://github.com/user-attachments/assets/f7b7b62f-204a-4abe-9a7d-b646e4ef4cbb" />

---

## Implementación

### Aplicación Servidor

👤 **Código aportado por:** Tomás Rodríguez.

- **Paquete:** `com.sescam.radiodiagnostico.realizacion`.
- **Pull request:** [PR #67](https://github.com/SheilaCS/ISO2-2026-C201/pull/67).

| Clase o interfaz | Función |
|---|---|
| `RealizacionPrueba` | Datos inmutables de la realización, mediante un record de Java. |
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

👤 **Pruebas aportadas por:** Tomás Rodríguez.  
👤 **Ejecución y documentación de resultados:** Mateo Bretaño.

Se utiliza JUnit Jupiter con nombres descriptivos mediante `@DisplayName`.

### Clases de equivalencia y valores límite

| Campo o condición | Clase válida y valores seleccionados | Clase o condición no válida |
|---|---|---|
| Identificador de cita | Entero positivo de una cita existente. Se utiliza `10` en la matriz. | Identificador menor o igual que cero o cita inexistente. |
| Identificador de solicitud | Entero positivo de la solicitud correspondiente. Se utiliza `5` en la matriz. | Identificador menor o igual que cero o solicitud que no corresponde a la cita. |
| Fecha de realización | Hoy, último día válido, y ayer, como fecha anterior. | Fecha nula o futura. Mañana es el primer día no válido. |
| Observaciones | Texto presente (`" Prueba completada "`) o cadena vacía (`""`) si hay incidencia. | Observaciones e incidencia vacías a la vez. |
| Incidencia | Texto presente (`" Paciente con molestias "`) o cadena vacía (`""`) si hay observaciones. | Incidencia y observaciones vacías a la vez. |
| Registro previo | Cita sin una realización registrada. | Cita con una realización ya registrada. |

El caso en el que ambos textos están vacíos se comprueba por separado en `RealizacionServiceImplTest`.

### Combinación de valores válidos mediante pairwise

Los factores combinados son la fecha, la presencia de observaciones y la presencia de incidencia. Se mantienen fijos los identificadores y cada caso parte de un servicio sin registros. Los cinco casos cubren todos los pares permitidos por la regla que exige al menos uno de los dos textos.

| Caso | Fecha | Observaciones | Incidencia | Estado esperado |
|---|---|---|---|---|
| R1 | Hoy | Presentes | Vacía | `REALIZADA` |
| R2 | Hoy | Vacías | Presente | `REALIZADA_CON_INCIDENCIA` |
| R3 | Hoy | Presentes | Presente | `REALIZADA_CON_INCIDENCIA` |
| R4 | Ayer | Presentes | Vacía | `REALIZADA` |
| R5 | Ayer | Vacías | Presente | `REALIZADA_CON_INCIDENCIA` |

Cada caso comprueba que se genera un UUID, se conservan los identificadores y la fecha, se recortan los espacios exteriores de los textos y se asigna el estado esperado. También se comprueba que el mismo registro puede recuperarse mediante la consulta por cita y el listado de realizaciones.

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `RealizacionServiceImplPairwiseTest` | 5 | 0 | 0 | 0 |

Las tablas y capturas de servidor y cliente que siguen corresponden a la ejecución original de la iteración.

### Aplicación Servidor

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `ProveedorRealizacionHttpTest` | 2 | 0 | 0 | 0 |
| `RealizacionHttpServerTest` | 9 | 0 | 0 | 0 |
| `RealizacionServiceImplTest` | 3 | 0 | 0 | 0 |
| **Total** | **14** | **0** | **0** | **0** |

Las pruebas verifican el registro, la consulta, los estados, los datos inválidos, los duplicados, la correspondencia entre cita y solicitud y los códigos HTTP.

El proveedor se prueba con un servidor HTTP simulado. Las pruebas del servidor de realización utilizan un proveedor y una autenticación simulados.

<img width="1141" height="300" alt="Resultados JUnit del servidor: 14 pruebas superadas" src="https://github.com/user-attachments/assets/39e884d7-b6b3-4954-adeb-350515355c2b" />

#### Cobertura con JaCoCo

| Métrica del paquete del servidor | Resultado |
|---|---:|
| Líneas cubiertas | 181 de 204 |
| **Cobertura de líneas** | **88,73 %** |
| Cobertura de instrucciones | 89 % |
| Cobertura de ramas | 79 % |

Se supera el mínimo del **75 % de cobertura de líneas** en el paquete `com.sescam.radiodiagnostico.realizacion`.

<img width="1392" height="322" alt="Cobertura JaCoCo del servidor de realización" src="https://github.com/user-attachments/assets/08e6f989-0330-447f-9ae8-a097c5294a83" />

### Aplicación Cliente

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `RealizacionGUITest` | 3 | 0 | 0 | 0 |
| `RealizacionHttpClientTest` | 2 | 0 | 0 | 0 |
| `ValidacionesRealizacionTest` | 1 | 0 | 0 | 0 |
| **Total** | **6** | **0** | **0** | **0** |

Las pruebas comprueban identificadores, fechas, observaciones e incidencias, peticiones HTTP, respuestas de error y comportamiento de la pantalla.

Se utilizan componentes simulados para comprobar el cliente de forma aislada.

<img width="1170" height="312" alt="Resultados JUnit del cliente: 6 pruebas superadas" src="https://github.com/user-attachments/assets/1d83f4f3-acc4-4e83-98b1-6dc3fa43ef9a" />

#### Cobertura con JaCoCo

| Métrica del paquete del cliente | Resultado |
|---|---:|
| Líneas cubiertas | 177 de 192 |
| **Cobertura de líneas** | **92,19 %** |
| Cobertura de instrucciones | 91 % |
| Cobertura de ramas | 90 % |

Se supera el mínimo del **75 % de cobertura de líneas** en el paquete `com.sescam.radiodiagnostico.cliente.realizacion`.

<img width="1497" height="336" alt="Cobertura JaCoCo del cliente de realización" src="https://github.com/user-attachments/assets/a2c5f1c6-909c-4121-a93a-93f1aa7bcc0d" />

Los porcentajes anteriores corresponden a los paquetes de realización, no al proyecto completo.

### Pruebas de acceso no autorizado

Esta actividad evalúa **RNF-SEG-02** y **RNF-SEG-04** (confidencialidad) y **RNF-SEG-05** (integridad).

Solo el rol `MEDICO` puede acceder a las operaciones de realización.

El método `rechazaAccesoNoAutorizadoPorRolYOperacion` comprueba los siguientes casos con autenticación simulada:

| Método | Usuario | Resultado esperado | Resultado obtenido |
|---|---|---|---|
| GET | Sin credenciales | `401` | ✅ `401` |
| POST | Sin credenciales | `401` | ✅ `401` |
| GET | `invalido` | `401` | ✅ `401` |
| GET | `paciente.demo` | `403` | ✅ `403` |
| POST | `paciente.demo` | `403` | ✅ `403` |
| GET | `administrativo.demo` | `403` | ✅ `403` |
| POST | `admin.demo` | `403` | ✅ `403` |

**Resultado: 7 casos de rechazo superados.** Están incluidos en las 14 pruebas del servidor y no se contabilizan de nuevo.

El flujo permitido para el médico se comprueba mediante `flujoCompletoMedico`.

Estas pruebas verifican el control de acceso con autenticación simulada; no acreditan una comprobación de las contraseñas reales.

<img width="690" height="220" alt="Siete casos automáticos de acceso no autorizado superados" src="https://github.com/user-attachments/assets/88a2b38d-5eb8-4def-9b49-3df85cfad917" />

### Revisión independiente

Se ha revisado la PR #67 y comprobado el proveedor contra el servidor real de citas:

- Reconoce una cita existente.
- Rechaza una cita inexistente.
- Reconoce la solicitud correspondiente.
- Rechaza una solicitud que no corresponde a la cita.

### Corrección posterior (10/12/2026)

En la revisión quedó pendiente comprobar el rechazo de las citas canceladas. Se corrigió en la [PR #137](https://github.com/SheilaCS/ISO2-2026-C201/pull/137):

- El proveedor consulta el estado de la cita en el servidor de citas y detecta si está `CANCELADA`.
- El servicio rechaza el registro sobre una cita cancelada, el servidor responde `409` y no se guarda ningún dato.
- La pantalla del cliente tiene método `main` y se puede abrir directamente.

Se añadieron las pruebas `rechazaCitaCanceladaSinGuardarDatos` en `RealizacionServiceImplTest` y `mainAbreLaPantalla` en `RealizacionGUITest`. También se ampliaron `ProveedorRealizacionHttpTest` con una cita cancelada y el caso de servidor caído. Las tablas de pruebas de arriba corresponden a la ejecución original y no incluyen estas pruebas.

---

## Resumen

| Fase | Responsable | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Trío | Documentados | Reglas y análisis textual incluidos. |
| Análisis | Mateo | Realizado | Diagramas del servidor y del cliente. |
| Diseño | Mateo | Realizado | Clases y secuencias de diseño. |
| Implementación del servidor y del cliente | Tomás | Realizada | Código aportado en la PR #67. |
| Pruebas del servidor | Tomás; ejecución de Mateo | Superadas | 14 pruebas; cobertura de líneas del 88,73 %. |
| Pruebas del cliente | Tomás; ejecución de Mateo | Superadas | 6 pruebas; cobertura de líneas del 92,19 %. |
| Pruebas automáticas de acceso | Tomás; ejecución de Mateo | Superadas | 7 casos de rechazo incluidos en las pruebas del servidor. |
| Ampliación pairwise | Juan Manuel | Superada | 5 combinaciones válidas de fecha, observaciones e incidencia. |
| Revisión | Mateo y Juanma | Realizada | Rechazo de citas canceladas corregido en la PR #137 (10/12/2026). |

⏱️ **Horas previstas — planificación base:** 20 h.  
💰 **Coste previsto — planificación base:** 500 € (20 h × 25 €/h).  
📅 **Duración prevista — planificación base:** 5 días laborables.  
⏱️ **Horas reales:** 24 h.  
📅 **Duración real:** 5 días laborables.

**Seguimiento:** [Issue #16 — Entregar Iteración 7](https://github.com/SheilaCS/ISO2-2026-C201/issues/16).

**Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).