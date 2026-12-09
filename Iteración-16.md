# 🔁 Iteración 16

📅 **Inicio previsto:** 07/12 · **Fin previsto:** 11/12 · **Fin real registrado:** 01/12 (con adelanto) · **Versión:** servidor y cliente 1.15.0 · **Release:** [v1.1.0](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.1.0).

> La iteración se completó antes de su inicio previsto: el código se integró el 01/12 ([PR #98](https://github.com/SheilaCS/ISO2-2026-C201/pull/98)). Las fechas previstas se mantienen sin cambios, como indica la Planificación. Las pruebas pairwise se añadieron el 02/12 en la rama `bugfix/tests-pairwise-cdu16` ([PR #102](https://github.com/SheilaCS/ISO2-2026-C201/pull/102)).

### Horas y costes

⏱️ **Horas previstas:** 23 h.  
💰 **Coste previsto:** 575 € (23 h × 25 €/h).  
📅 **Duración prevista:** 4 días laborables.  
**Horas reales registradas:** 13 h.  
**Coste real registrado:** 325 € (13 h × 25 €/h).  
**Duración real registrada:** 2 días laborables (1 y 2 de diciembre).

## 📌 ¿Qué se ha realizado en la iteración 16?

El requisito funcional RF07 se desarrolla mediante el caso de uso CDU16 – Prescribir seguimientos periódicos, que permite al médico prescribir pruebas de seguimiento que se repiten cada cierto tiempo, generando automáticamente la necesidad de nuevas citas en el Sistema Integral de Radiodiagnóstico e Imagen Médica del SESCAM.

RF07: Prescribir pruebas de seguimiento periódicas, generando automáticamente la necesidad de nuevas citas.

Actor principal: Médico.

Esta iteración forma parte de la fase de Construcción del Proceso Unificado de Desarrollo (PUD) y pertenece a la versión 1.1.0. Se han implementado tanto la parte de servidor como la parte de cliente.

Implementación: el servidor expone la interfaz `ISeguimientosService`, implementada por `SeguimientosServiceImpl`, y recibe las peticiones HTTP mediante `GestionSeguimientosHttpServer`. Para crear las solicitudes de cada revisión utiliza `IGeneradorSolicitudes` y `GeneradorSolicitudesHttp`, y guarda los seguimientos mediante `RepositorioSeguimientos` y `RepositorioSeguimientosEnMemoria`.

El cliente es una ventana Swing (`GestionSeguimientosGUI`) que valida los datos mediante `ValidacionesSeguimientos` y se comunica con el servidor utilizando `SeguimientosHttpClient`.

Las funcionalidades implementadas permiten prescribir un seguimiento, consultar un seguimiento, consultar los seguimientos de un paciente y generar las solicitudes que hayan quedado pendientes.

Dependencias: esta iteración depende de la Iteración 2 (RF06, CDU2), Solicitar prueba diagnóstica, y de la Iteración 3 (RF13, CDU3), Gestión de Citas. Cada revisión del seguimiento se registra como una solicitud del CDU2, que el personal administrativo cita después con el CDU3. A su vez, la Iteración 17 (RF22, CDU17) depende de esta iteración.

---

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#-resumen-de-la-iteración-16)

---

## Requisitos

👤 **Realizado por:** Tomás Rodríguez Bordallo

### Análisis textual del caso de uso

<img width="1686" height="558" alt="image" src="https://github.com/user-attachments/assets/35c3758c-221e-4522-922a-c3bb15deb5e0" />

## Análisis

👤 **Realizado por:** Tomás Rodríguez Bordallo

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor
<img width="179" height="372" alt="image" src="https://github.com/user-attachments/assets/a4701c33-48aa-4f5f-975d-fb2b60f98b68" />

#### Aplicación Cliente
<img width="245" height="276" alt="image" src="https://github.com/user-attachments/assets/4d5edf04-050d-4b9c-acbc-225edc3a0bdf" />

## Diseño

👤 **Realizado por:** Tomás Rodríguez Bordallo

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor
<img width="748" height="386" alt="image" src="https://github.com/user-attachments/assets/796d3b34-0bb5-45fc-8c99-80a2a7b48365" />

#### Aplicación Cliente
<img width="482" height="397" alt="image" src="https://github.com/user-attachments/assets/7d93507e-1717-4b2e-8810-f2b2d7908e45" />

### Vista dinámica – Diagrama de secuencia de diseño

Para prescribir un seguimiento:
#### Aplicación Servidor
<img width="100%" alt="cdu16-secuencia-servidor-prescribir" src="https://github.com/user-attachments/assets/05006481-47c9-48e8-8dba-217c6cace824" />

#### Aplicación Cliente
<img width="100%" alt="cdu16-secuencia-cliente-prescribir" src="https://github.com/user-attachments/assets/ae1e8daa-c664-4c13-8d51-3504f1b40fc1" />

## Implementación

👤 **Realizado por:** Tomás Rodríguez Bordallo

La implementación se ha realizado en Java, utilizando una arquitectura cliente-servidor y comunicación mediante HTTP.

### Aplicación Servidor

- **Rama:** feature/cdu16-seguimientos.
- **Paquete:** `com.sescam.radiodiagnostico.seguimientos`.
- **Interfaz:** `ISeguimientosService`.
- **Implementación:** `SeguimientosServiceImpl`.
- **Servidor HTTP:** `GestionSeguimientosHttpServer`.
- **Interfaz del generador de solicitudes:** `IGeneradorSolicitudes`.
- **Generador HTTP:** `GeneradorSolicitudesHttp`.
- **Interfaz del repositorio:** `RepositorioSeguimientos`.
- **Repositorio en memoria:** `RepositorioSeguimientosEnMemoria`.
- **Modelo:** `Seguimiento`, `Revision` y `Prescripcion`.
- **Errores controlados:** `SeguimientosException`.

El servidor gestiona los seguimientos periódicos que prescriben los médicos.

Al prescribir un seguimiento, calcula la fecha prevista de cada revisión y crea en el servidor de solicitudes (CDU2) una solicitud por revisión. Esas solicitudes son la necesidad de nuevas citas: el personal administrativo las cita con el CDU3, como cualquier otra solicitud.

Si el servidor de solicitudes no está disponible, el seguimiento se guarda igualmente y las revisiones sin solicitud quedan pendientes. El médico puede generarlas más tarde.

El servidor utiliza el servicio de autenticación del CDU1 y solo atiende a los usuarios con el permiso `SOLICITAR_PRUEBAS` del CDU10.

Los datos se mantienen en memoria, sin necesidad de una base de datos.

El servidor escucha por defecto en `127.0.0.1`, puerto `8095`.

### Reglas de negocio

- El ID de paciente debe ser un entero mayor que 0.
- El tipo de prueba (máximo 100 caracteres) y la indicación clínica (máximo 500) son obligatorios.
- La prioridad debe ser `URGENTE`, `PREFERENTE` u `ORDINARIO`.
- Los meses entre revisiones deben estar entre 1 y 24, y el número de revisiones entre 1 y 12.
- La primera revisión no puede ser anterior a hoy ni posterior a dentro de 365 días.
- Un paciente no puede tener dos seguimientos activos del mismo tipo de prueba.
- Solo el médico que prescribió el seguimiento puede generar sus solicitudes pendientes.
- Las operaciones incorrectas deben rechazarse sin modificar los seguimientos.


[Código del servidor HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/servidor/src/main/java/com/sescam/radiodiagnostico/seguimientos/GestionSeguimientosHttpServer.java).

[Código del servicio de seguimientos](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/servidor/src/main/java/com/sescam/radiodiagnostico/seguimientos/SeguimientosServiceImpl.java).

[Código de la interfaz del servicio](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/servidor/src/main/java/com/sescam/radiodiagnostico/seguimientos/ISeguimientosService.java).

[Código del generador de solicitudes](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/servidor/src/main/java/com/sescam/radiodiagnostico/seguimientos/GeneradorSolicitudesHttp.java).

[Código de la interfaz del generador](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/servidor/src/main/java/com/sescam/radiodiagnostico/seguimientos/IGeneradorSolicitudes.java).

[Código del repositorio en memoria](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/servidor/src/main/java/com/sescam/radiodiagnostico/seguimientos/RepositorioSeguimientosEnMemoria.java).

[Código de la interfaz del repositorio](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/servidor/src/main/java/com/sescam/radiodiagnostico/seguimientos/RepositorioSeguimientos.java).


### Operaciones HTTP

| Operación | Método y ruta | Parámetros | Resultado esperado |
|---|---|---|---|
| Prescribir seguimiento | `POST /seguimientos` | `idPaciente`, `tipoPrueba`, `indicacionClinica`, `prioridad`, `fechaPrimeraRevision`, `mesesEntreRevisiones`, `numeroRevisiones` | Seguimiento prescrito |
| Consultar seguimiento | `GET /seguimientos` | `id` | Seguimiento y sus revisiones |
| Seguimientos de un paciente | `GET /seguimientos` | `paciente` | Listado de seguimientos |
| Generar solicitudes pendientes | `POST /seguimientos/{id}/generar` | — | Solicitudes generadas |

El servidor devuelve respuestas HTTP indicando el resultado de cada operación.

Las peticiones con datos incorrectos producen un error 400, las credenciales incorrectas un error 401, los usuarios sin el permiso `SOLICITAR_PRUEBAS` un error 403, los seguimientos inexistentes un error 404, las operaciones que incumplen una regla de negocio un error 409 y la falta del servidor de solicitudes un error 503.

### Aplicación Cliente

- **Paquete:** `com.sescam.radiodiagnostico.cliente.seguimientos`.
- **Pantalla:** `GestionSeguimientosGUI`.
- **Validaciones:** `ValidacionesSeguimientos`.
- **Cliente HTTP:** `SeguimientosHttpClient`.

El cliente se ha desarrollado mediante Java Swing.

La ventana "SESCAM - Seguimientos periódicos" dispone de los siguientes campos:

- Usuario y contraseña del médico.
- ID paciente.
- Tipo de prueba.
- Indicación clínica.
- Prioridad.
- Primera revisión.
- Meses entre revisiones.
- Número de revisiones.
- ID seguimiento.

Las operaciones disponibles son:

1. **Prescribir seguimiento:** registra el seguimiento y genera las solicitudes de sus revisiones.
2. **Consultar seguimiento:** muestra un seguimiento con sus revisiones.
3. **Generar solicitudes pendientes:** vuelve a intentar crear las solicitudes que quedaron pendientes.
4. **Seguimientos del paciente:** muestra todos los seguimientos de un paciente.

La interfaz valida los datos antes de enviarlos al servidor.

Los resultados de las operaciones se muestran en el área de texto situada debajo de los botones.

El cliente HTTP se encarga de construir las peticiones y procesar las respuestas recibidas.

[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/seguimientos/GestionSeguimientosGUI.java).

[Código de las validaciones](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/seguimientos/ValidacionesSeguimientos.java).

[Código del cliente HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/seguimientos/SeguimientosHttpClient.java).

### Integración

La Iteración 16 incorpora la funcionalidad de Seguimientos periódicos, desarrollada tanto en la aplicación cliente como en la aplicación servidor.

El código se desarrolló en la rama `feature/cdu16-seguimientos` y se integró en `develop` mediante la [PR #98](https://github.com/SheilaCS/ISO2-2026-C201/pull/98).

**Pull Request:** [PR #98](https://github.com/SheilaCS/ISO2-2026-C201/pull/98).

**Commit de integración:** [`2df59b9`](https://github.com/SheilaCS/ISO2-2026-C201/commit/2df59b9c042d51317206f5bc11cae7957c302ce7).

Las pruebas pairwise se añadieron después de la integración en la rama `bugfix/tests-pairwise-cdu16`, que solo añade pruebas y no modifica el código de producción.

**Pull Request de la corrección:** [PR #102](https://github.com/SheilaCS/ISO2-2026-C201/pull/102).

**Commit de integración de la corrección:** [`8263a54`](https://github.com/SheilaCS/ISO2-2026-C201/commit/8263a54).

El módulo de Seguimientos se comunica mediante HTTP con el módulo de Solicitudes de la Iteración 2. Esta integración permite que cada revisión del seguimiento quede registrada como una solicitud pendiente de cita, que el personal administrativo cita con el módulo de Gestión de Citas de la Iteración 3.

Para ejecutar la aplicación, primero se inicia `SolicitudHttpHandler` (método `main`, puerto 8083), después `GestionSeguimientosHttpServer` (método `main`, puerto 8095) y, finalmente, `GestionSeguimientosGUI` para abrir la interfaz gráfica del médico.

Los enlaces al código permiten consultar las clases implementadas en el repositorio y verificar la correspondencia entre la documentación y la implementación.

---

## Pruebas

👤 **Código de pruebas:** Tomás Rodríguez Bordallo

Las pruebas unitarias y de integración se han implementado mediante JUnit.

Se ejecutan desde la raíz del proyecto con el siguiente comando:

```bash
mvn clean verify
```

### Resultados JUnit

La ejecución de las pruebas de la Iteración 16 ha finalizado correctamente, sin fallos, errores ni pruebas omitidas.

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `SeguimientosServiceImplTest` | 57 | 0 | 0 | 0 |
| `SeguimientosServiceImplPairwiseTest` | 13 | 0 | 0 | 0 |
| `RepositorioSeguimientosEnMemoriaTest` | 3 | 0 | 0 | 0 |
| `GeneradorSolicitudesHttpTest` | 12 | 0 | 0 | 0 |
| `GestionSeguimientosHttpServerTest` | 36 | 0 | 0 | 0 |
| `ValidacionesSeguimientosTest` | 21 | 0 | 0 | 0 |
| `SeguimientosHttpClientTest` | 7 | 0 | 0 | 0 |
| `GestionSeguimientosGUITest` | 9 | 0 | 0 | 0 |
| **TOTAL** | **158** | **0** | **0** | **0** |

### Diseño de casos de prueba

Las pruebas se han diseñado utilizando clases de equivalencia, análisis de valores límite, pairwise y conjetura de errores.

Cada clase no válida se prueba por separado, para que un error no oculte a otro. Las combinaciones de clases válidas se prueban con pairwise.

### Clases de equivalencia — Prescribir seguimiento

Fecha de referencia de las pruebas: 1 de diciembre de 2026.

| Dato | Clases válidas | Clases no válidas | Valores de prueba | Pruebas |
|---|---|---|---|---|
| ID paciente | CV1: entero mayor que 0 | CNV1: vacío o nulo<br>CNV2: entero menor o igual que 0<br>CNV3: no es un entero<br>CNV4: fuera del rango de `int` | `5`<br>`null`, `""`, `" "`<br>`0`, `-3`<br>`abc`, `1.5`<br>`99999999999` | S1, S3 |
| Tipo de prueba | CV2: de 1 a 100 caracteres | CNV5: vacío, nulo o solo espacios<br>CNV6: más de 100 caracteres | `TAC de tórax`, 100 caracteres<br>`null`, `""`, `"   "`<br>101 caracteres | S1, S4, S6 |
| Indicación clínica | CV3: de 1 a 500 caracteres | CNV7: vacía, nula o solo espacios<br>CNV8: más de 500 caracteres | `Control de nódulo pulmonar`, 500 caracteres<br>`null`, `""`, `"   "`<br>501 caracteres | S1, S5, S6 |
| Prioridad | CV4: `URGENTE`<br>CV5: `PREFERENTE`<br>CV6: `ORDINARIO`<br>(sin distinguir mayúsculas) | CNV9: vacía o nula<br>CNV10: otro valor | `URGENTE`, `Urgente`, `PREFERENTE`, `ORDINARIO`<br>`null`, `""`<br>`ALTA`, `urgentisimo`, `1` | S2, S7, PS1-PS9 |
| Primera revisión | CV7: entre hoy y dentro de 365 días | CNV11: vacía o nula<br>CNV12: formato o fecha incorrectos<br>CNV13: anterior a hoy<br>CNV14: posterior a dentro de 365 días | `2026-12-01`, `2027-01-15`, `2027-12-01`<br>`null`, `""`<br>`15/01/2027`, `2027-13-01`, `2027-02-30`, `mañana`<br>`2026-11-30`<br>`2027-12-02` | S11, S12, PS1-PS9 |
| Meses entre revisiones | CV8: entero de 1 a 24 | CNV15: vacío o nulo<br>CNV16: menor que 1<br>CNV17: mayor que 24<br>CNV18: no es un entero | `1`, `6`, `24`<br>`null`, `""`<br>`0`, `-1`<br>`25`<br>`seis`, `6.5` | S8, S10, PS1-PS9 |
| Número de revisiones | CV9: entero de 1 a 12 | CNV19: vacío o nulo<br>CNV20: menor que 1<br>CNV21: mayor que 12<br>CNV22: no es un entero | `1`, `4`, `12`<br>`null`, `""`<br>`0`, `-2`<br>`13`<br>`cuatro` | S9, S10, PS1-PS9 |
| Seguimientos del paciente | CV10: sin seguimiento activo de la misma prueba (incluye uno ya terminado) | CNV23: con un seguimiento activo de la misma prueba (sin distinguir mayúsculas ni espacios) | Otro paciente, otra prueba, seguimiento terminado<br>`  tac DE TÓRAX ` | S14, S15, H4 |
| Usuario | CV11: médico con el permiso `SOLICITAR_PRUEBAS` | CNV24: sin credenciales o credenciales incorrectas (401)<br>CNV25: sin el permiso: paciente, administrativo y administrador (403) | `medico.demo`<br>Sin cabecera, clave incorrecta, `Bearer`, Base64 no válido, sin `:`<br>`paciente.demo`, `administrativo.demo`, `admin.demo` | H1, H7, H8 |
| Servidor de solicitudes | CV12: disponible | CNV26: caído o rechaza la solicitud (revisiones pendientes) | Respuesta 201<br>Servidor parado, respuestas 400, 401, 403, 500 y 503 | S1, S16, S17, G3, G5 |

### Clases de equivalencia — Consultar y generar solicitudes pendientes

| Dato | Clases válidas | Clases no válidas | Valores de prueba | Pruebas |
|---|---|---|---|---|
| ID seguimiento | CV13: seguimiento existente | CNV27: entero menor o igual que 0<br>CNV28: no es un entero<br>CNV29: seguimiento inexistente | `1`<br>`0`, `-1`<br>`abc`<br>`99` | S21, H5 |
| ID paciente (listar) | CV14: paciente con seguimientos<br>CV15: paciente sin seguimientos | CNV30: entero menor o igual que 0 | `5`, `8`<br>`0`, `-1` | S22, H2, H5 |
| Médico que genera | CV16: el que prescribió el seguimiento | CNV31: otro médico | `medico.demo`<br>`otro.medico` | S19, GP1-GP4 |
| Revisiones pendientes | CV17: con revisiones pendientes | CNV32: sin revisiones pendientes | 4 pendientes<br>0 pendientes | S18, S19, GP1-GP4 |
| Servidor de solicitudes | CV18: disponible | CNV33: caído o rechaza | — | S18, S20, GP1-GP4, H3 |

### Pairwise — Prescribir seguimiento

Se combinan cuatro parámetros con tres valores de sus clases válidas cada uno (los dos límites y un valor intermedio). La matriz ortogonal L9(3⁴) cubre todos los pares de valores con 9 casos, frente a los 81 de todas las combinaciones. Se prueba en `SeguimientosServiceImplPairwiseTest`, casos PS1 a PS9.

Valores elegidos de cada clase válida:

| Parámetro | Clase | Valores (límite inferior, intermedio, límite superior) |
|---|---|---|
| Prioridad | CV4, CV5, CV6 | `URGENTE`, `PREFERENTE`, `ORDINARIO` (un valor por clase) |
| Primera revisión | CV7 | `2026-12-01` (hoy), `2027-01-15`, `2027-12-01` (hoy + 365) |
| Meses entre revisiones | CV8 | `1`, `6`, `24` |
| Número de revisiones | CV9 | `1`, `4`, `12` |

| Caso | Prioridad | Primera revisión (CV7) | Meses (CV8) | Revisiones (CV9) | Última revisión esperada |
|---:|---|---|---:|---:|---|
| 1 | URGENTE (CV4) | 2026-12-01 | 1 | 1 | 2026-12-01 |
| 2 | URGENTE (CV4) | 2027-01-15 | 6 | 4 | 2028-07-15 |
| 3 | URGENTE (CV4) | 2027-12-01 | 24 | 12 | 2049-12-01 |
| 4 | PREFERENTE (CV5) | 2026-12-01 | 6 | 12 | 2032-06-01 |
| 5 | PREFERENTE (CV5) | 2027-01-15 | 24 | 1 | 2027-01-15 |
| 6 | PREFERENTE (CV5) | 2027-12-01 | 1 | 4 | 2028-03-01 |
| 7 | ORDINARIO (CV6) | 2026-12-01 | 24 | 4 | 2032-12-01 |
| 8 | ORDINARIO (CV6) | 2027-01-15 | 1 | 12 | 2027-12-15 |
| 9 | ORDINARIO (CV6) | 2027-12-01 | 6 | 1 | 2027-12-01 |

El resto de datos toma un valor fijo de su clase válida: ID de paciente (CV1, un paciente distinto en cada caso), tipo de prueba (CV2), indicación clínica (CV3), sin seguimiento activo previo (CV10), médico con permiso (CV11) y servidor de solicitudes disponible (CV12).

En todos los casos se comprueba que el seguimiento se crea con la prioridad, la periodicidad y el número de revisiones indicados, que la primera y la última fecha son las esperadas y que se genera una solicitud por revisión.

### Pairwise — Generar solicitudes pendientes

Se combinan tres parámetros con dos clases cada uno. La matriz ortogonal L4(2³) cubre todos los pares con 4 casos. Se prueba en `SeguimientosServiceImplPairwiseTest`, casos GP1 a GP4. El caso restante (mismo médico, con pendientes y servidor de solicitudes caído) se prueba en `S20`.

| Caso | Médico | Revisiones pendientes | Servidor de solicitudes | Resultado esperado |
|---:|---|---|---|---|
| 1 | El que prescribió (CV16) | Sí (CV17) | Disponible (CV18) | Solicitudes generadas |
| 2 | El que prescribió (CV16) | No (CNV32) | Caído (CNV33) | Rechazado: sin revisiones pendientes |
| 3 | Otro médico (CNV31) | Sí (CV17) | Caído (CNV33) | Rechazado: otro médico |
| 4 | Otro médico (CNV31) | No (CNV32) | Disponible (CV18) | Rechazado: otro médico |

Los casos 2 a 4 combinan dos clases no válidas, así que solo muestran cuál se comprueba primero. Por eso cada clase no válida se prueba además por separado: otro médico (CNV31) y sin revisiones pendientes (CNV32) en `S19`, y servidor de solicitudes caído (CNV33) en `S20`.

### Servidor — SeguimientosServiceImplTest

[Código de las pruebas](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/servidor/src/test/java/com/sescam/radiodiagnostico/seguimientos/SeguimientosServiceImplTest.java).

| Nº | Técnica | Operación y datos | Resultado esperado |
|---|---|---|---|
| S1 | Clase válida | Prescribir TAC cada 6 meses, 4 revisiones | Seguimiento con 4 solicitudes y fechas correctas |
| S2 | Clase válida | Datos con espacios y prioridad `Urgente` | Aceptado sin espacios y prioridad `URGENTE` |
| S3 | Clase no válida | ID de paciente vacío, nulo, 0, negativo, no numérico o fuera de rango (8 casos) | Rechazado |
| S4 | Clase no válida | Tipo de prueba vacío, nulo o con espacios (3 casos) | Rechazado |
| S5 | Clase no válida | Indicación clínica vacía, nula o con espacios (3 casos) | Rechazado |
| S6 | Valor límite | Tipo de 100 y 101 caracteres; indicación de 500 y 501 | Aceptados los máximos, rechazados los superiores |
| S7 | Clase no válida | Prioridad vacía, nula u otro valor (5 casos) | Rechazado |
| S8 | Valor límite | Meses vacíos, 0, 25, -1, no numéricos (7 casos) | Rechazado |
| S9 | Valor límite | Revisiones vacías, 0, 13, -2, no numéricas (6 casos) | Rechazado |
| S10 | Valor límite | Meses 1 y 24; revisiones 1 y 12 | Aceptado |
| S11 | Valor límite | Fecha vacía, formato incorrecto, ayer o hoy + 366 (8 casos) | Rechazado |
| S12 | Valor límite | Primera revisión hoy y hoy + 365 | Aceptado |
| S13 | Conjetura de errores | Revisiones mensuales desde el 31 de enero | 31-ene, 28-feb, 31-mar |
| S14 | Clase no válida | Segundo seguimiento activo de la misma prueba | Rechazado; otro paciente u otra prueba, aceptado |
| S15 | Clase válida | Nuevo seguimiento cuando el anterior ha terminado | Aceptado |
| S16 | Conjetura de errores | Servidor de solicitudes caído desde el principio | Guardado con 4 revisiones pendientes |
| S17 | Conjetura de errores | Servidor de solicitudes caído a mitad | 2 solicitudes creadas y 2 pendientes |
| S18 | Clase válida | Generar pendientes cuando vuelve el servidor | Todas las revisiones con solicitud |
| S19 | Clase no válida | Generar pendientes: otro médico, inexistente, sin médico o sin pendientes | Rechazado |
| S20 | Clase no válida | Generar pendientes con el servidor caído o rechazando | Error del servidor de solicitudes, sin cambios |
| S21 | Clase válida y no válida | Consultar existente, ID 0, -1 e inexistente | Seguimiento o rechazo |
| S22 | Clase válida y no válida | Listar por paciente con seguimientos, sin ellos e ID 0 | Listado, vacío o rechazo |
| S23 | Dato nulo | Prescribir sin médico o sin datos | Rechazado |
| S24 | Conjetura de errores | Modificar las revisiones devueltas | El sistema no cambia |

### Servidor — SeguimientosServiceImplPairwiseTest

[Código de las pruebas](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/servidor/src/test/java/com/sescam/radiodiagnostico/seguimientos/SeguimientosServiceImplPairwiseTest.java).

| Nº | Técnica | Operación y datos | Resultado esperado |
|---|---|---|---|
| PS1-PS9 | Pairwise | Las 9 combinaciones válidas de la prescripción (matriz L9) | Seguimiento correcto en cada caso |
| GP1-GP4 | Pairwise | Las 4 combinaciones de generar solicitudes pendientes (matriz L4) | Generado o rechazado según el caso |

### Servidor — RepositorioSeguimientosEnMemoriaTest

| Nº | Técnica | Operación | Resultado esperado |
|---|---|---|---|
| M1 | Clase válida | Pedir identificadores | 1, 2, 3 |
| M2 | Clase válida | Guardar, sustituir y buscar | Seguimiento actualizado; inexistente vacío |
| M3 | Clase válida | Buscar por paciente | Ordenados por ID; paciente sin seguimientos vacío |

### Servidor — GeneradorSolicitudesHttpTest

| Grupo | Técnica | Caso | Resultado esperado |
|---|---|---|---|
| Crear solicitud | Clase válida | Respuesta 201 del servidor de solicitudes | ID de la solicitud y formulario correcto |
| Autorización | Clase válida | Sin credenciales | No se envía la cabecera |
| Errores | Clase no válida | Respuestas 400, 401, 403, 404, 500 y 503 (6 casos) | Código de error correspondiente |
| Respuesta | Conjetura de errores | Respuesta 201 sin número de solicitud | Servicio no disponible |
| Comunicación | Conjetura de errores | Servidor de solicitudes parado | Servicio no disponible |
| Integración | Clase válida | Servidor real del CDU2 | Solicitudes guardadas y consultables |
| Integración | Clase no válida | Servidor real del CDU2 con un paciente | Operación no permitida |

### Servidor HTTP — GestionSeguimientosHttpServerTest

[Código de las pruebas](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/servidor/src/test/java/com/sescam/radiodiagnostico/seguimientos/GestionSeguimientosHttpServerTest.java).

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Prescribir | Clase válida | Prescribir un seguimiento | 201 y credenciales reenviadas al CDU2 |
| Consultar | Clase válida | Consultar uno, listar un paciente y listar un paciente sin seguimientos | 200 |
| Pendientes | Clase válida y no válida | Servidor de solicitudes caído, recuperado y sin pendientes | 201, 503, 200 y 409 |
| Reglas de negocio | Clase no válida | Seguimiento duplicado | 409 |
| Parámetros y rutas | Conjetura de errores | Datos incorrectos, IDs no válidos, inexistentes, ruta o método desconocidos (11 casos) | 400 o 404 |
| Formulario | Conjetura de errores | Prescribir sin `Content-Type` | 400 |
| Credenciales | Conjetura de errores | Sin cabecera, clave incorrecta, `Bearer`, Base64 no válido y sin `:` (5 casos) | 401 |
| Acceso no autorizado | Clase no válida | Paciente, administrativo y administrador en las 4 operaciones (12 casos) | 403 sin cambios |
| Error interno | Conjetura de errores | El servicio lanza una excepción inesperada | 500 |
| Extremo a extremo | Clase válida | Con el servidor real del CDU2 | Revisiones registradas como solicitudes |
| Arranque | Clase válida | Constructor por defecto | Servidor creado |

### Cliente — ValidacionesSeguimientosTest

| Nº | Técnica | Dato | Resultado esperado |
|---|---|---|---|
| V1 | Clase válida y no válida | Usuario y contraseña completos, vacíos o nulos | Válido solo si están completos |
| V2 | Valor límite | Texto de 100 y 101 caracteres, vacío, con espacios o nulo | Válido solo hasta 100 caracteres |
| V3 | Clase válida | ID `1`, ` 7 ` y `2147483647` | Válido |
| V4 | Clase no válida | ID vacío, nulo, 0, -1, no numérico o fuera de rango (8 casos) | Rechazado |
| V5 | Clase válida | Fecha `2027-01-15` y `2028-02-29` | Válida |
| V6 | Clase no válida | Fecha vacía, nula, con otro formato o inexistente (6 casos) | Rechazada |

### Cliente — SeguimientosHttpClientTest

| Grupo | Técnica | Caso | Resultado esperado |
|---|---|---|---|
| Prescribir | Clase válida | Prescribir un seguimiento | Petición POST correcta |
| Consultar | Clase válida | Consultar uno y listar un paciente | Petición GET correcta |
| Pendientes | Clase válida | Generar pendientes | Petición POST correcta |
| Errores | Clase no válida | Respuestas 400, 401, 403, 404 y 409 | Código y mensaje de error |
| Codificación | Conjetura de errores | Tildes, espacios, `+`, `&`, `%` y `=` | Datos recibidos correctamente |
| Comunicación | Conjetura de errores | Servidor no disponible | Error controlado |
| Constructor | Clase válida | Crear el cliente por defecto | Cliente creado |

### Cliente — GestionSeguimientosGUITest

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Ventana | Clase válida | Crear la interfaz gráfica | Título, mensaje y valores por defecto |
| Credenciales | Clase no válida | Sin usuario ni contraseña | Mensaje de error |
| Prescripción | Clase no válida | ID 0, tipo vacío, indicación de 501 caracteres y fecha con otro formato | Mensaje de cada dato |
| Seguimiento | Clase no válida | ID de seguimiento no numérico o vacío | Mensaje de error |
| Prescribir | Clase válida | Prescribir un seguimiento | Resultado mostrado |
| Consultar | Clase válida | Consultar, listar y generar pendientes | Resultado mostrado |
| Acceso no autorizado | Clase no válida | Usuario sin `SOLICITAR_PRUEBAS` | Error 403 |
| Conexión | Conjetura de errores | Servidor no disponible | Mensaje de error |
| Arranque | Clase válida | Ejecutar método `main` | Interfaz iniciada |


### Resultados JUnit

La ejecución de las pruebas correspondientes a la Iteración 16 ha finalizado correctamente.

Se han superado 158 pruebas automatizadas, sin fallos, errores ni pruebas omitidas.

**Servidor (121 pruebas):**

<img width="886" alt="image" src="https://github.com/user-attachments/assets/de762029-6a17-4004-a4dd-43820381f341" />

**Cliente (37 pruebas):**

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/0b6e685e-6e4d-4d1b-ade9-507db07f05c2" />

**Cobertura (JaCoCo):**

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/194d4fed-648e-45cd-bd75-53622fb1e159" />

### Comprobaciones manuales

Se ha comprobado el funcionamiento de la aplicación mediante la ejecución de los servidores y la interfaz gráfica.

Las comprobaciones realizadas incluyen:

1. Arrancar el servidor de Solicitudes.
2. Arrancar el servidor de Seguimientos.
3. Abrir la interfaz de Seguimientos periódicos.
4. Prescribir un seguimiento con las credenciales del médico.
5. Comprobar que las solicitudes de las revisiones aparecen en el módulo de Solicitudes.
6. Consultar el seguimiento y los seguimientos del paciente.
7. Detener el servidor de Solicitudes, prescribir otro seguimiento y generar después sus solicitudes pendientes.
8. Comprobar que un usuario sin el permiso `SOLICITAR_PRUEBAS` no puede acceder.

### Construcción y verificación

La aplicación se ha construido y verificado mediante Maven.

La ejecución del comando `mvn clean verify` ha finalizado con `BUILD SUCCESS`.

Los módulos servidor y cliente se han compilado correctamente.

La cobertura del paquete `seguimientos` es del 97 % de líneas y del 94 % de ramas.

El proyecto completo ha superado 1654 pruebas automatizadas (976 del servidor y 678 del cliente), de las cuales 158 corresponden a la Iteración 16.

---

## 📊 Resumen de la Iteración 16

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Tomás | Realizado | Análisis textual |
| Análisis | Tomás | Realizado | Diagramas de análisis |
| Diseño | Tomás | Realizado | Diagramas de diseño y secuencia |
| Implementación | Tomás | Implementada | Cliente y servidor HTTP |
| Pruebas | Tomás | Correctas | 158 pruebas JUnit superadas, con clases de equivalencia y pairwise |

**⏱️ Horas previstas:** 23h. **💰 Coste previsto:** 575 €. **📅 Duración prevista:** 4 días laborables.
**⏱️ Horas reales:** 13h. **📅 Duración real:** 2 días laborables (1 y 2 de diciembre). **🔗 Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).

**Seguimiento:** [Issue #25 — Entregar Iteración 16 (RF07)](https://github.com/SheilaCS/ISO2-2026-C201/issues/25).
