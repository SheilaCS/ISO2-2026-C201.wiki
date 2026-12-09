# 🔁 Iteración 4

📅 **Inicio previsto:** 13/11 · **Fin previsto:** 18/11 · **Fin real registrado:** 24/11 (con retraso) · **Versión:** servidor y cliente 1.3.0 · **Release:** [v1.0.0 (MVP)](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.0.0).

> La iteración se completó después de su fin previsto: el servidor se integró el 21/11 ([PR #51](https://github.com/SheilaCS/ISO2-2026-C201/pull/51)), el cliente el 23/11 ([PR #53](https://github.com/SheilaCS/ISO2-2026-C201/pull/53)) y las pruebas de acceso no autorizado el 24/11 ([PR #62](https://github.com/SheilaCS/ISO2-2026-C201/pull/62)). Las fechas previstas se mantienen sin cambios, como indica la Planificación.

### Horas y costes

⏱️ **Horas previstas:** 23 h.  
💰 **Coste previsto:** 575 € (23 h × 25 €/h).  
📅 **Duración prevista:** 4 días laborables.  
**Horas reales registradas:** 12 h.  
**Coste real registrado:** 300 € (12 h × 25 €/h).  
**Duración real registrada:** 3 días laborables.

## 📌 ¿Qué se ha realizado en la iteración 4?

El requisito funcional **RF12** se realiza mediante el **CDU4 — Gestión de pacientes**, correspondiente al alta, modificación y baja de pacientes por parte del personal administrativo / admisión.

Forma parte de la fase de **Construcción** y está asignado al trío formado por Juan Manuel Ferrero, Mateo Bretaño y Tomás Rodríguez.

Se han realizado los requisitos, el análisis y el diseño, el servidor y sus pruebas, y el cliente, integrado con el servidor mediante la PR #53.

**Dependencias:** RF01 para la autenticación. Se utilizan los roles predefinidos mientras no esté disponible la gestión configurable de permisos de RF18.

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#resumen)

---

## Requisitos

La propuesta de requisitos y reglas de negocio ha sido aceptada por el grupo.

- El paciente tiene identificador interno, CIP, nombre, apellidos, fecha de nacimiento y estado activo.
- El servidor genera el identificador y no permite modificarlo.
- El CIP es obligatorio, único e inmutable; se eliminan espacios exteriores y se normaliza a mayúsculas.
- Nombre y apellidos son obligatorios.
- La fecha de nacimiento no puede ser futura.
- El alta crea pacientes activos.
- La modificación conserva el identificador y el CIP.
- La baja es lógica: conserva los datos y marca al paciente como inactivo.
- No se permite reutilizar el CIP ni modificar o dar de baja nuevamente a un paciente inactivo.
- Las operaciones quedan reservadas al rol `ADMINISTRATIVO`.
- Se utilizan datos ficticios y almacenamiento en memoria.

### Análisis textual gráfico del caso de uso

<img width="878" height="600" alt="Análisis textual del caso de uso" src="https://github.com/user-attachments/assets/bf297949-7464-43e9-976d-55904a8b4f02" />

## Análisis

**Vista estática – Diagrama de clases de análisis**

### Aplicación Servidor

<img width="837" height="372" alt="Clases de análisis del servidor" src="https://github.com/user-attachments/assets/04fc95a1-1cad-417e-b5bc-9f5cbb697116" />

### Aplicación Cliente

<img width="396" height="274" alt="Clases de análisis del cliente" src="https://github.com/user-attachments/assets/f9289061-9038-46a9-a704-a849d098a881" />

---

## Diseño

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

<img width="932" height="787" alt="Clases de diseño del servidor" src="https://github.com/user-attachments/assets/9a5e7c85-4e62-40c0-9e4c-0eae25968e18" />

### Aplicación Cliente

<img width="1258" height="523" alt="Clases de diseño del cliente" src="https://github.com/user-attachments/assets/76a73aac-1a6a-4f6c-b6bc-2f1bffffc6cc" />

---
**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor

El diagrama representa el alta de un paciente. El servidor autentica la petición y comprueba el rol: responde `401` si las credenciales son incorrectas y `403` si el usuario no es administrativo.

Si el acceso es válido, el servicio normaliza el CIP y valida el nombre, los apellidos y la fecha de nacimiento. Después busca el CIP en el repositorio: si ya existe, la operación se rechaza con `409`; si no, crea el paciente activo con un identificador UUID, lo guarda y el servidor responde `201` con sus datos.

<img width="1236" height="776" alt="Secuencia de diseño del servidor" src="https://github.com/user-attachments/assets/401eeca9-0a13-4e9f-b857-899480a8c8de" />

### Aplicación Cliente

El diagrama representa el alta de un paciente desde la pantalla. La interfaz valida los campos mediante `ValidacionesPacientes`: si falta alguno o la fecha no es válida, muestra un aviso sin llamar al servidor.

Si los datos son correctos, normaliza el CIP y envía la petición mediante `PacientesHttpClient`. Si el servidor rechaza la operación, muestra el error; si la acepta, extrae los datos de la respuesta, añade el paciente a la tabla y muestra la confirmación.

<img width="940" height="728" alt="Secuencia de diseño del cliente" src="https://github.com/user-attachments/assets/1cd1aa63-2c60-49db-969a-c85a842a5419" />

---

## Implementación

### Aplicación Servidor

👤 **Realizado por:** Mateo Bretaño.

- **Rama:** `feature/cdu04-pacientes`.
- **Paquete:** `com.sescam.radiodiagnostico.pacientes`.
- **Pull request:** [PR #51](https://github.com/SheilaCS/ISO2-2026-C201/pull/51).

Se ha implementado el servidor en Java con apoyo de IA, manteniendo la estructura Maven del proyecto.

| Clase o interfaz | Función |
|---|---|
| `Paciente` | Datos inmutables del paciente. |
| `RepositorioPacientes` | Contrato de almacenamiento y búsqueda. |
| `RepositorioPacientesEnMemoria` | Almacenamiento en memoria. |
| `IPacientesService` | Contrato de las operaciones. |
| `PacientesServiceImpl` | Validaciones y reglas de negocio. |
| `PacienteException` | Errores controlados. |
| `GestionPacientesHttpServer` | Comunicación HTTP y control de acceso. |

El servicio permite registrar pacientes, consultarlos por CIP, modificar sus datos y realizar la baja lógica. Las operaciones rechazadas no guardan cambios parciales.

La comunicación utiliza `HttpServer` de Java y parámetros de formulario codificados en UTF-8, sin bibliotecas externas.

| Operación | Petición |
|---|---|
| Alta | `POST /pacientes` |
| Consulta por CIP | `GET /pacientes?cip=...` |
| Modificación | `PUT /pacientes/{id}` |
| Baja lógica | `DELETE /pacientes/{id}` |

El servidor comprueba las credenciales mediante el servicio de autenticación existente. Devuelve `401` ante credenciales inválidas y `403` cuando el rol no es `ADMINISTRATIVO`.

Se utiliza autenticación HTTP Basic para la demostración local; fuera de ese entorno requiere HTTPS.

### Aplicación Cliente

👤 **Realizado por:** Tomás Rodríguez. Correcciones tras la revisión: Juan Manuel Ferrero y Mateo Bretaño.

- **Rama:** `feature/cdu04-pacientes-cliente`.
- **Paquete:** `com.sescam.radiodiagnostico.cliente.pacientes`.
- **Pull request:** [PR #53](https://github.com/SheilaCS/ISO2-2026-C201/pull/53).

Se ha implementado el cliente en Java Swing. La pantalla, las validaciones y la comunicación con el servidor se mantienen separadas.

| Clase | Función |
|---|---|
| `GestionPacientesGUI` | Pantalla de gestión: credenciales, formulario, tabla de pacientes y botones de alta, consulta, modificación, baja y Nuevo/Limpiar. |
| `PacientesHttpClient` | Comunicación HTTP con el servidor de pacientes mediante autenticación Basic. |
| `ValidacionesPacientes` | Validaciones previas: CIP, campos obligatorios, fecha de nacimiento e identificador UUID. |

La pantalla valida los datos antes de enviarlos y no llama al servidor si falta algún campo o la fecha es futura. Las peticiones se ejecutan en segundo plano mediante `SwingWorker` para no bloquear la ventana.

| Botón | Petición |
|---|---|
| Alta paciente | `POST /pacientes` |
| Consultar por CIP | `GET /pacientes?cip=...` |
| Modificar | `PUT /pacientes/{id}` |
| Dar de baja | `DELETE /pacientes/{id}` |

Las respuestas del servidor se decodifican campo a campo y el paciente se muestra en la tabla. Al seleccionar una fila se cargan sus datos y el CIP queda bloqueado, ya que es inmutable; el botón **Nuevo/Limpiar** vacía el formulario y lo desbloquea. La baja solo se refleja en la tabla si el servidor la acepta.

El cliente se conecta por defecto a `http://localhost:8092/pacientes`.

### Integración

La rama `feature/cdu04-pacientes-cliente` reúne el cliente y el servidor. El servidor se incorporó a `develop` mediante la PR [#51](https://github.com/SheilaCS/ISO2-2026-C201/pull/51) (commit `9fdb419`) y la integración del cliente mediante la PR [#53](https://github.com/SheilaCS/ISO2-2026-C201/pull/53), con el commit `2cb1d91`.

Antes de fusionar, se comprobó el flujo completo contra el servidor real: alta → consulta → modificación → baja lógica, datos con caracteres especiales, rechazo de credenciales incorrectas (`401`) y de roles sin permiso (`403`).

Para ejecutarla: primero `GestionPacientesHttpServer` (método `main`, puerto 8092) y después `GestionPacientesGUI`.
El puerto predeterminado se cambió de 8084 a 8087 en la [PR #66](https://github.com/SheilaCS/ISO2-2026-C201/pull/66), porque coincidía con el del servidor de parámetros, y después a 8092 en la [PR #80](https://github.com/SheilaCS/ISO2-2026-C201/pull/80), porque coincidía con el del servidor de seguridad.

| Usuario | Contraseña | Resultado |
|---|---|---|
| `administrativo.demo` | `demo` | Acceso permitido |
| `admin.demo`, `medico.demo`, `paciente.demo` | `demo` | `403` — acceso reservado a administrativos |
| Credenciales incorrectas | — | `401` — credenciales incorrectas |

Los datos se guardan en memoria, por lo que se pierden al detener el servidor.

---

## Pruebas

### Clases de equivalencia y valores límite

El alta requiere un CIP nuevo. La modificación y la baja requieren un paciente existente y activo. La consulta puede recuperar un paciente activo o inactivo.

| Entrada o estado | Valores válidos seleccionados | Valores o estados rechazados |
|---|---|---|
| CIP de alta | C1: `PAC001`. C2: `" pac001 "`. Ambos se guardan como `PAC001`. | Nulo, en blanco o ya registrado tras normalizarlo. |
| Nombre | N1: `Ana`. N2: `" Ana "`. | Nulo o en blanco. |
| Apellidos | P1: `Ruiz`. P2: `" García & Gil "`. | Nulos o en blanco. |
| Fecha de nacimiento | F1: 12/05/1990. F2: hoy, último día admitido por el servicio. | Nula o futura (mañana como primer día no admitido). |
| Identificador para modificar o dar de baja | UUID de un paciente activo. | Nulo, inexistente o de un paciente inactivo. |

C1 y C2 representan dos formatos de la misma clase válida. N2 y P2 permiten comprobar el recorte de espacios, y P2 también comprueba que las tildes y el carácter `&` se conservan. Los valores inválidos se ejercitan por separado en `PacientesServiceImplTest`.

### Combinación de valores válidos mediante pairwise

El alta cubre los cuatro cruces posibles de cada par de factores con cinco casos de los 16 del producto completo. Cada caso usa un repositorio vacío y comprueba el identificador, los valores normalizados, el estado activo y la persistencia.

| Caso | CIP | Nombre | Apellidos | Fecha |
|---|---|---|---|---|
| A1 | C1 | N1 | P1 | F1 |
| A2 | C1 | N2 | P2 | F2 |
| A3 | C2 | N1 | P2 | F2 |
| A4 | C2 | N2 | P1 | F2 |
| A5 | C2 | N2 | P2 | F1 |

La modificación cubre los cuatro cruces de cada par con cuatro casos de los ocho del producto completo. Cada caso parte de un paciente activo y comprueba los datos actualizados y persistidos, además de conservar el CIP y el UUID originales.

| Caso | Nombre | Apellidos | Fecha |
|---|---|---|---|
| M1 | N1 | P1 | F1 |
| M2 | N1 | P2 | F2 |
| M3 | N2 | P1 | F2 |
| M4 | N2 | P2 | F1 |

Las nueve combinaciones se implementan en `PacientesServiceImplPairwiseTest`. La consulta y la baja se comprueban en `PacientesServiceImplTest`.

La ampliación se ha verificado desde el directorio raíz del proyecto con este comando:



| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `PacientesServiceImplPairwiseTest` | 9 | 0 | 0 | 0 |

Las cifras de las tablas de servidor y cliente que siguen corresponden a la ejecución documentada originalmente.

### Aplicación Servidor

👤 **Realizado por:** Mateo Bretaño.

Se han implementado pruebas con JUnit Jupiter, `@DisplayName` en español y la estructura preparar, ejecutar y comprobar.

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `PacientesServiceImplTest` | 18 | 0 | 0 | 0 |
| `GestionPacientesHttpServerTest` | 34 | 0 | 0 | 0 |
| **Total** | **52** | **0** | **0** | **0** |

Las pruebas del servicio verifican altas, consultas, duplicados, modificaciones, bajas y datos inválidos. Incluyen la fecha actual y una fecha futura como valores límite.

Las pruebas HTTP comprueban las operaciones, la autenticación, los permisos y las respuestas ante peticiones incorrectas y errores internos. Utilizan un puerto libre y detienen el servidor al finalizar cada prueba.



#### Cobertura con JaCoCo

| Métrica del paquete de pacientes | Resultado |
|---|---:|
| Líneas cubiertas | 221 de 228 |
| Cobertura de líneas | **96,93 %** |
| Cobertura de instrucciones | **97 %** |
| Cobertura de ramas | **100 %** |

Se supera el mínimo del **75 % de cobertura de líneas** en el paquete `com.sescam.radiodiagnostico.pacientes`.

<img width="1423" height="355" alt="Cobertura JaCoCo del servidor de pacientes" src="https://github.com/user-attachments/assets/8594118e-54ed-4fb5-b63e-496b678321b3" />

Estos resultados corresponden al servidor de pacientes, no al proyecto completo.


### Aplicación Cliente

👤 **Realizado por:** Tomás Rodríguez. Pruebas adicionales: Juan Manuel Ferrero y Mateo Bretaño.

Se han implementado pruebas con JUnit Jupiter y `@DisplayName` en español. Las pruebas de la pantalla utilizan un cliente HTTP simulado, por lo que no necesitan el servidor.

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `GestionPacientesGUITest` | 9 | 0 | 0 | 0 |
| `PacientesHttpClientTest` | 7 | 0 | 0 | 0 |
| `ValidacionesPacientesTest` | 5 | 0 | 0 | 0 |
| **Total** | **21** | **0** | **0** | **0** |

<img width="951" height="234" alt="Resultados JUnit del cliente de pacientes" src="https://github.com/user-attachments/assets/1ae2728c-663d-4c18-9af4-242b8994c960" />

Las pruebas de validaciones comprueban la normalización del CIP, los campos obligatorios, las fechas de nacimiento (hoy, pasadas, futuras e inválidas) y el formato UUID.

Las pruebas del cliente HTTP comprueban el método y la ruta de cada operación, la cabecera de autenticación, el uso del UUID en la ruta, el puerto 8092 y el formato de los errores `401`, `403` y otros códigos.

Las pruebas de la pantalla comprueban la validación previa de los campos, el flujo completo de alta, consulta, modificación y baja, el rechazo de identificadores no válidos, los errores de red y tres casos detectados en la revisión: la baja rechazada no marca al paciente, los datos con `&` se muestran completos y el botón Nuevo/Limpiar desbloquea el CIP.



#### Cobertura con JaCoCo

| Métrica del paquete de pacientes del cliente | Resultado |
|---|---:|
| Líneas cubiertas | 395 de 410 |
| Cobertura de líneas | **96,34 %** |
| Cobertura de instrucciones | **97 %** |
| Cobertura de ramas | **83,55 %** |

Se supera el mínimo del **75 % de cobertura de líneas** en el paquete `com.sescam.radiodiagnostico.cliente.pacientes`.

<img width="1234" height="245" alt="Cobertura JaCoCo del cliente de pacientes" src="https://github.com/user-attachments/assets/c9b98036-5552-41fc-a4fb-52b1df0c2231" />

Estos resultados corresponden al cliente de pacientes, no al proyecto completo.

### Pruebas de acceso no autorizado

Esta actividad evalúa **RNF-SEG-02** y **RNF-SEG-04** (confidencialidad) y, en las acciones de modificación, **RNF-SEG-05** (integridad).

Solo el rol `ADMINISTRATIVO` puede gestionar pacientes. Se comprueba que los demás roles son rechazados y que los datos no cambian.

| Usuario | Rol | Acción | Resultado esperado | Resultado obtenido |
|---|---|---|---|---|
| `administrativo.demo` | `ADMINISTRATIVO` | Alta, consulta, modificación y baja | Permitido | ✅ Permitido |
| `medico.demo` | `MEDICO` | Alta, consulta, modificación y baja | `403` — rechazado | ✅ `403`, sin cambios |
| `paciente.demo` | `PACIENTE` | Alta, consulta, modificación y baja | `403` — rechazado | ✅ `403`, sin cambios |
| `admin.demo` | `ADMINISTRADOR` | Alta, consulta, modificación y baja | `403` — rechazado | ✅ `403`, sin cambios |
| Credenciales incorrectas | — | Cualquier operación | `401` — rechazado | ✅ `401` |

**Prueba unitaria:** `GestionPacientesHttpServerTest` comprueba los rechazos `401` y `403` en la consulta y, en el alta, la modificación y la baja, que los otros roles reciben `403` y que el paciente no se modifica ([PR #62](https://github.com/SheilaCS/ISO2-2026-C201/pull/62)).

<img width="1118" height="150" alt="Prueba unitaria de acceso no autorizado" src="https://github.com/user-attachments/assets/05f30878-a1b1-4929-a4d2-fc1577e628ba" />

**Comprobación manual:** desde la pantalla, con el usuario `medico.demo`, el alta de un paciente se rechaza con el aviso de acceso denegado.

<img width="881" height="637" alt="Comprobación manual de acceso no autorizado" src="https://github.com/user-attachments/assets/2619b7ec-c892-4afb-b785-95e6fba9e064" />


### Revisión independiente

- **Servidor — [PR #51](https://github.com/SheilaCS/ISO2-2026-C201/pull/51):** revisada y aprobada por Sheila.
- **Cliente — [PR #53](https://github.com/SheilaCS/ISO2-2026-C201/pull/53):** revisada por Juan Manuel, Mateo y Sheila. En la revisión se detectaron y corrigieron la incompatibilidad del identificador (UUID), la carga de pacientes en la tabla, el puerto, la baja marcada pese a un error del servidor, la pérdida de datos con `&` y el bloqueo del CIP tras seleccionar un paciente. Aprobada con los checks correctos antes del merge.

---

## Resumen

| Fase | Responsable | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Trío | Realizado | Requisitos aceptados y análisis textual del caso de uso. |
| Análisis | Juan Manuel | Realizado | Clases de análisis del servidor y del cliente. |
| Diseño | Juan Manuel | Realizado | Clases y secuencias de diseño del servidor y del cliente. |
| Implementación del servidor | Mateo | Realizada | Integrada mediante la PR #51. |
| Pruebas del servidor | Mateo | Superadas | 52 pruebas; cobertura de líneas del 96,93 %. |
| Implementación y pruebas del cliente | Tomás; correcciones de Juan Manuel y Mateo | Realizada | 21 pruebas; cobertura de líneas del 96,34 %. |
| Revisión e integración | Juan Manuel y Mateo | Realizada | PR #51 y PR #53 aprobadas con checks correctos. |
| Pruebas de acceso no autorizado | Juan Manuel | Realizadas | 9 casos automáticos (3 roles × alta, modificación y baja) y comprobación manual. RNF-SEG-02, 04 y 05. |

⏱️ **Horas previstas — planificación base:** 23 h.  
💰 **Coste previsto — planificación base:** 575 €.  
📅 **Duración prevista — planificación base:** 4 días laborables.  
**Horas reales:** 12 h.  
**Duración real:** 3 días laborables.
El esfuerzo real fue 11 horas inferior al previsto, con una diferencia de coste de 275 €. La duración y el esfuerzo se contabilizan por separado.

**Seguimiento:** [Issue #13 — Entregar Iteración 4](https://github.com/SheilaCS/ISO2-2026-C201/issues/13).

**Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).