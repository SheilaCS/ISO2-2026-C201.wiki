# 🔁 Iteración 19

📅 **Inicio previsto:** 14/12 · **Fin previsto:** 17/12 · **Fin real registrado:** 04/12 (con adelanto) · **Versión:** servidor y cliente 1.18.0 · **Release:** [v1.1.0](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.1.0).

> La iteración se completó antes de su inicio previsto: el código se integró el 04/12 ([PR #103](https://github.com/SheilaCS/ISO2-2026-C201/pull/103)). Las fechas previstas se mantienen sin cambios, como indica la Planificación.

### Horas y costes

⏱️ **Horas previstas:** 23 h.  
💰 **Coste previsto:** 575 € (23 h × 25 €/h).  
📅 **Duración prevista:** 4 días laborables.  
**Horas reales registradas:** 22 h.  
**Coste real registrado:** 550 € (22 h × 25 €/h).  
**Duración real registrada:** 2 días laborables (3 y 4 de diciembre).

## 📌 ¿Qué se ha realizado en la iteración 19?

El requisito funcional **RF11** se realiza mediante el **CDU19 — Estadísticas del médico**, que permite al médico consultar las estadísticas de las pruebas que ha solicitado: los recursos utilizados, los tiempos de espera y la adherencia de los pacientes.

**RF11:** Consultar estadísticas de solicitudes (tiempos, recursos, adherencia).

**Actor principal:** médico.

Forma parte de la fase de **Construcción** del Proceso Unificado de Desarrollo (PUD) y está asignado al trío formado por Juan Manuel Ferrero, Mateo Bretaño y Tomás Rodríguez. Se han implementado la parte de servidor y la de cliente.

**Implementación:** el servidor expone la interfaz `IEstadisticasService`, implementada por `EstadisticasServiceImpl`, y recibe las peticiones HTTP mediante `EstadisticasHttpServer`. Para obtener los datos utiliza `IFuentesEstadisticas` y su implementación `FuentesEstadisticasHttp`, que consulta los servidores de solicitudes, citas y realización sin modificarlos. El cliente es una ventana Swing (`EstadisticasGUI`) que valida los datos con `ValidacionesEstadisticas` y se comunica con el servidor mediante `EstadisticasHttpClient`.

**Dependencias:** RF06 (CDU2, solicitudes), RF13 (CDU3, citas) y RF10 (CDU7, realización), además de RF01 (autenticación) y RF18 (roles y permisos). Para esta iteración se amplió el CDU2 con la operación `GET /solicitudes/mias`. A su vez, el RF21 (CDU21, estadísticas globales) depende de esta iteración.

---

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#resumen)

---

## Requisitos

- Solo puede consultar las estadísticas un usuario con el permiso `SOLICITAR_PRUEBAS` del CDU10 (por defecto, el médico).
- Cada médico ve **solo las estadísticas de sus propias solicitudes**: el médico se obtiene del inicio de sesión, nunca de la petición.
- Se puede limitar el periodo con una fecha inicial y una final (formato AAAA-MM-DD). Las dos son opcionales e incluyen el propio día. La fecha inicial no puede ser posterior a la final.
- **Recursos:** total de solicitudes y número de solicitudes por tipo de prueba y por prioridad.
- **Tiempos:** media de días desde la solicitud hasta su primera cita no cancelada, y hasta su realización.
- **Adherencia:** porcentaje de pruebas realizadas sobre las solicitudes citadas, número de citas canceladas y número de pruebas realizadas con incidencia.
- Las citas y realizaciones de solicitudes de otros médicos no se cuentan.
- Si no hay datos para una media o para la adherencia, se muestra «sin datos».
- Los datos se leen de los otros módulos sin modificarlos. Si alguno no está disponible, se informa del error.

### Análisis textual del caso de uso

<img width="925" height="426" alt="CU19 analisis textual" src="https://github.com/user-attachments/assets/8a7713c9-65e4-4b4f-9c67-8f1cc667433e" />

---

## Análisis

**Vista estática – Diagrama de clases de análisis**

### Aplicación Servidor

<img width="870" height="545" alt="clases de analisis del servidor" src="https://github.com/user-attachments/assets/bfb19a49-4d79-4d70-9de9-a936b3006789" />

### Aplicación Cliente

<img width="416" height="315" alt="clases de analisis del cliente" src="https://github.com/user-attachments/assets/bf3df1de-b241-4e12-a4f3-e3abdb94bf66" />

---

## Diseño

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

<img width="2906" height="1236" alt="clase de diseño servidor" src="https://github.com/user-attachments/assets/e3b75401-8c1e-4ddd-ae7a-84415ca6a24f" />

### Aplicación Cliente

<img width="1098" height="500" alt="clase de diseño cliente" src="https://github.com/user-attachments/assets/af108da5-8f52-4dda-8714-97e6305221d5" />

---

**Vista dinámica – Diagrama de secuencia de diseño**

Los diagramas de secuencia se han obtenido mediante ingeniería inversa en Visual Paradigm a partir de una copia simplificada del código. En ellos no se dibujan las respuestas `400` y `503`, que se producen cuando se lanza una excepción.

### Aplicación Servidor

El servidor autentica la petición y comprueba que el usuario tenga el permiso `SOLICITAR_PRUEBAS`. Después lee las fechas del periodo y llama a `EstadisticasServiceImpl`, que pide a `FuentesEstadisticasHttp` las solicitudes del médico, las citas de sus pacientes y las realizaciones, calcula las estadísticas y las devuelve como texto. Responde `401` sin credenciales válidas, `403` sin el permiso, `400` con fechas incorrectas y `503` si un servidor de origen no está disponible.

<img width="1656" height="1317" alt="CDU19 Seq servidor" src="https://github.com/user-attachments/assets/1f9cc52b-58aa-4a20-aeb4-0792d0bfed98" />

### Aplicación Cliente

El médico introduce sus credenciales y, si quiere, el periodo, y pulsa «Consultar». La pantalla valida los datos con `ValidacionesEstadisticas`; si son correctos, consulta el servidor mediante `EstadisticasHttpClient` y muestra las estadísticas o el error recibido.

<img width="1218" height="1422" alt="CDU19 Seq cliente" src="https://github.com/user-attachments/assets/1fe12f26-cd46-4784-910c-aa02012abf07" />

---

## Implementación

### Aplicación Servidor

👤 **Realizado por:** Juan Manuel Ferrero.

- **Rama:** `feature/cdu19-estadisticas-medico`.
- **Paquete:** `com.sescam.radiodiagnostico.estadisticas`.
- **Pull request:** [PR #103](https://github.com/SheilaCS/ISO2-2026-C201/pull/103).

| Clase | Función |
|---|---|
| `SolicitudMedico` | Solicitud del médico: ID, paciente, tipo de prueba, prioridad y fecha (CDU2). |
| `CitaMedico` | Cita de una solicitud: fecha y estado; indica si está cancelada (CDU3). |
| `RealizacionMedico` | Realización de una prueba: fecha y estado; indica si tuvo incidencia (CDU7). |
| `IFuentesEstadisticas` | Contrato para obtener los datos de los otros módulos. |
| `FuentesEstadisticasHttp` | Consulta por HTTP los servidores de solicitudes, citas y realización. |
| `EstadisticasMedico` | Resultado: recursos, tiempos y adherencia, y su texto para el cliente. |
| `IEstadisticasService` | Contrato del servicio de estadísticas. |
| `EstadisticasServiceImpl` | Filtra por periodo y calcula las estadísticas. |
| `EstadisticasHttpServer` | Comunicación HTTP, autenticación y control de acceso. |

| Operación | Petición |
|---|---|
| Comprobar que el servidor funciona | `GET /estadisticas` |
| Consultar mis estadísticas | `GET /estadisticas/medico[?desde=AAAA-MM-DD&hasta=AAAA-MM-DD]` |

El servidor escucha en el puerto **8098** (propiedad `estadisticas.puerto`). Utiliza autenticación HTTP Basic con el servicio del CDU1 y el permiso `SOLICITAR_PRUEBAS` del CDU10. Responde `400` ante fechas incorrectas o un periodo invertido, `401` ante credenciales incorrectas, `403` sin el permiso, `503` si un servidor de origen no está disponible y `500` ante un error interno, sin mostrar sus detalles. No admite ningún parámetro para pedir las estadísticas de otro médico.

| Dato | Servidor de origen | Operación |
|---|---|---|
| Solicitudes del médico | Solicitudes (CDU2, 8083) | `GET /solicitudes/mias` (credenciales del médico) |
| Citas | Citas (CDU3, 8080) | `GET /citas/paciente?paciente=` y `GET /citas/consultar?id=` |
| Realizaciones | Realización (CDU7, 8086) | `GET /realizaciones` (credenciales del médico) |

#### Ampliación del CDU2

El CDU2 solo permitía consultar una solicitud por su ID. Se añadió la operación `GET /solicitudes/mias` y el método `listarPorMedico` de `ISolicitudService`, que devuelven las solicitudes del médico autenticado. Las operaciones existentes no cambian. La decisión está registrada en `DECISIONS.md`, secciones «Iteración 2» e «Iteración 19».

### Aplicación Cliente

👤 **Realizado por:** Juan Manuel Ferrero.

- **Paquete:** `com.sescam.radiodiagnostico.cliente.estadisticas`.

| Clase | Función |
|---|---|
| `EstadisticasHttpClient` | Envía la petición con las credenciales y solo las fechas que no están vacías. |
| `ValidacionesEstadisticas` | Comprueba las credenciales, el formato de las fechas y que el periodo no esté invertido. |
| `EstadisticasGUI` | Pantalla con usuario, contraseña, «Desde», «Hasta», el botón «Consultar» y el resultado. |

### Integración

El cliente y el servidor se integraron en `develop` mediante la [PR #103](https://github.com/SheilaCS/ISO2-2026-C201/pull/103) (commit de integración [`ef21e2a`](https://github.com/SheilaCS/ISO2-2026-C201/commit/ef21e2ad7e873153a34cc9c68db22f2fad818b8d)).

Para ejecutarla: arrancar los servidores de solicitudes (8083), citas (8080) y realización (8086), después `EstadisticasHttpServer` (método `main`, puerto 8098) y por último `EstadisticasGUI`.

---

## Pruebas

### Diseño de casos de prueba

Las pruebas se han diseñado con clases de equivalencia, análisis de valores límite, pairwise y conjetura de errores. Cada clase no válida se prueba por separado, para que un error no oculte a otro. Las combinaciones de clases válidas se prueban con pairwise.

### Clases de equivalencia — Consultar estadísticas

Fecha de referencia de las pruebas del servicio: D = 1 de diciembre de 2026.

| Dato | Clases válidas | Clases no válidas | Valores de prueba | Pruebas |
|---|---|---|---|---|
| Usuario | CV1: médico con el permiso `SOLICITAR_PRUEBAS` | CNV1: sin credenciales o credenciales incorrectas (401)<br>CNV2: sin el permiso: paciente, administrativo y administrador (403) | `medico.demo`<br>Sin cabecera, `Bearer`, Base64 no válido, sin `:`, clave incorrecta<br>`paciente.demo`, `administrativo.demo`, `admin.demo` | H2, H8, H9, SH3, SH4 |
| Fecha inicial («desde») | CV2: vacía (sin límite)<br>CV3: fecha AAAA-MM-DD que existe | CNV3: otro formato<br>CNV4: fecha que no existe | `""`, `null`, `"   "`<br>`2026-12-01`, `2028-02-29`<br>`01/12/2026`, `abc`, `2026-1-5`<br>`2026-13-01`, `2026-02-29` | PE1-PE9, H3, H4, V2, V3 |
| Fecha final («hasta») | CV4: vacía (sin límite)<br>CV5: fecha AAAA-MM-DD que existe | CNV5: otro formato o fecha que no existe | `""`<br>`2026-12-10`<br>`2026-13-01`, `31/12/2026` | PE1-PE9, H4, G4 |
| Periodo | CV6: «desde» anterior o igual a «hasta» | CNV6: «desde» posterior a «hasta» | `2026-12-01` a `2026-12-10`, `2026-12-10` a `2026-12-10`<br>`2026-12-10` a `2026-12-01` | E3, E4, H5, PV1-PV8, G5 |
| Solicitudes del médico | CV7: con solicitudes<br>CV8: sin solicitudes | — | 3 solicitudes<br>0 solicitudes | E1, E5, SM1, SM2 |
| Datos de origen | CV9: de las solicitudes del médico<br>CV10: de otros médicos (no cuentan) | — | Solicitudes 1, 2 y 3<br>Solicitud 99 | E1, E2 |
| Servidores de origen | CV11: disponibles | CNV7: apagado, con error o rechazan al usuario<br>CNV8: respuesta mal formada | Respuesta 200<br>Servidor parado, 401, 403, 500<br>Sin paciente, fecha imposible, realización sin solicitud | E6, F3, F6-F9, H6 |

### Pairwise — Periodo (servidor)

Se combinan los dos parámetros del periodo con tres valores válidos cada uno. Con dos parámetros, pairwise equivale a todas las combinaciones: 9 casos. Se prueba en `EstadisticasServiceImplTest`, casos PE1 a PE9. El periodo invertido (CNV6) se prueba por separado en E4.

Datos de ejemplo: S1 del día D, S2 del día D+1 y S3 del día D+10.

| Caso | Desde | Hasta | Solicitudes esperadas |
|---:|---|---|---:|
| PE1 | sin límite (CV2) | sin límite (CV4) | 3 |
| PE2 | sin límite (CV2) | D+1 (CV5) | 2 |
| PE3 | sin límite (CV2) | D+10 (CV5) | 3 |
| PE4 | D (CV3) | sin límite (CV4) | 3 |
| PE5 | D (CV3) | D+1 (CV5) | 2 |
| PE6 | D (CV3) | D+10 (CV5) | 3 |
| PE7 | D+1 (CV3) | sin límite (CV4) | 2 |
| PE8 | D+1 (CV3) | D+1 (CV5) | 1 |
| PE9 | D+1 (CV3) | D+10 (CV5) | 2 |

### Pairwise — Periodo (cliente)

Se prueba en `ValidacionesEstadisticasTest`, casos PV1 a PV8. Los casos PV1 a PV5 combinan clases válidas y PV6 a PV8 prueban una clase no válida cada uno.

| Caso | Desde | Hasta | ¿Válido? |
|---:|---|---|---|
| PV1 | vacía (CV2) | vacía (CV4) | Sí |
| PV2 | vacía (CV2) | `2026-12-10` (CV5) | Sí |
| PV3 | `2026-12-01` (CV3) | vacía (CV4) | Sí |
| PV4 | `2026-12-01` (CV3) | `2026-12-10` (CV5) | Sí |
| PV5 | `2026-12-10` (CV3) | `2026-12-10` (CV5), valor límite | Sí |
| PV6 | `2026-12-10` | `2026-12-01` (CNV6) | No |
| PV7 | `01/12/2026` (CNV3) | `2026-12-10` | No |
| PV8 | `2026-12-01` | `abc` (CNV5) | No |

### Resultado esperado con los datos de ejemplo (E1)

| Estadística | Cálculo | Resultado |
|---|---|---|
| Solicitudes | S1, S2, S3 | 3 (RM = 2, TAC = 1; URGENTE = 2, PREFERENTE = 1) |
| Con cita | S1, S2 y S3 | 3 |
| Realizadas | S1 y S3 (S3 con incidencia) | 2 |
| Citas canceladas | la de S2 (la de la solicitud 99 no cuenta) | 1 |
| Media hasta la cita | (2 + 4 + 1) / 3 | 2,3 días |
| Media hasta la realización | (4 + 2) / 2 | 3,0 días |
| Adherencia | 2 / 3 | 66,7 % |

### Aplicación Servidor

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `EstadisticasServiceImplTest` | 16 | 0 | 0 | 0 |
| `FuentesEstadisticasHttpTest` | 11 | 0 | 0 | 0 |
| `EstadisticasHttpServerTest` | 19 | 0 | 0 | 0 |
| **Total CDU19** | **46** | **0** | **0** | **0** |
| `SolicitudServiceImplTest` (nuevas del CDU2) | 2 | 0 | 0 | 0 |
| `SolicitudHttpHandlerTest` (nuevas del CDU2) | 4 | 0 | 0 | 0 |

| ID | Prueba | Qué comprueba |
|---|---|---|
| E1 | `calcularSinPeriodo` | Recursos, tiempos y adherencia con los datos de ejemplo |
| E2 | `ignoraDatosAjenos` | Las citas y realizaciones de otros médicos no cuentan |
| PE1-PE9 | `periodoValido` | Pairwise del periodo |
| E3 | `periodoDeUnDia` | Valor límite: «desde» igual a «hasta» |
| E4 | `periodoInvertido` | «Desde» posterior a «hasta»: se rechaza sin consultar nada |
| E5 | `sinSolicitudes` | Ceros y «sin datos»; no se consultan las realizaciones |
| E6 | `fuenteNoDisponible` | El error de un servidor de origen se propaga |
| E7 | `texto` | Formato del texto: orden y un decimal |
| F1 | `solicitudesDelMedico` | Lee las solicitudes y reenvía las credenciales |
| F2 | `sinSolicitudes` | Respuesta vacía → lista vacía |
| F3 | `solicitudMalFormada` (2) | Sin paciente o con fecha imposible → error |
| F4 | `citasDePaciente` | Lee las citas y descarta las que ya no existen |
| F5 | `realizaciones` | Lee las realizaciones y reenvía las credenciales |
| F6 | `realizacionMalFormada` | Realización sin solicitud → error |
| F7 | `origenRechaza` (2) | El origen responde 401 o 403 |
| F8 | `origenConError` | El origen responde 500 |
| F9 | `origenApagado` | El origen está apagado |
| H1 | `servidorActivo` | `GET /estadisticas` responde 200 |
| H2 | `medicoConsulta` | El médico obtiene sus estadísticas; se reenvían sus credenciales |
| H3 | `periodo` | Las fechas llegan al servicio; una fecha vacía es sin límite |
| H4 | `fechaIncorrecta` (3) | Formato incorrecto → 400 sin calcular |
| H5 | `periodoInvertido` | Periodo invertido → 400 |
| H6 | `origenNoDisponible` | Servidor de origen caído → 503 |
| H7 | `errorInterno` | Error interno → 500 sin mostrar detalles |
| H8 | `sinCredenciales` (5) | Credenciales no válidas → 401 sin calcular |
| H9 | `rolSinPermiso` (3) | Paciente, administrativo y administrador → 403 sin calcular |
| H10 | `rutaDesconocida` | Ruta o método desconocido → 404 |
| H11 | `crearServidor` | Se puede crear el servidor real |
| SM1 | `testListarPorMedico` | El CDU2 lista solo las solicitudes del médico, ordenadas |
| SM2 | `testListarPorMedicoVacio` | Médico sin solicitudes, vacío o nulo → lista vacía |
| SH1 | `testListarMias` | `GET /solicitudes/mias` usa el médico de la sesión |
| SH2 | `testListarMiasVacio` | Médico sin solicitudes → respuesta vacía |
| SH3 | `testListarMiasSinPermiso` | Sin permiso → 403 |
| SH4 | `testListarMiasSinCredenciales` | Sin credenciales → 401 |

<img width="975" height="224" alt="Pruebas JUnit del servidor" src="https://github.com/user-attachments/assets/372230ce-bd3e-4dcb-b20b-7aca0b9eeaa4" />

#### Cobertura con JaCoCo

| Métrica del paquete `estadisticas` | Resultado |
|---|---:|
| Líneas cubiertas | 263 de 274 |
| Cobertura de líneas | **95,99 %** |
| Cobertura de instrucciones | **96,7 %** |
| Cobertura de ramas | **92,62 %** |

JaCoCo muestra los porcentajes sin decimales (96 % de instrucciones y 92 % de ramas); en la tabla se han calculado con decimales a partir de los totales del informe.

<img width="1122" height="235" alt="Cobertura con JaCoCo del servidor" src="https://github.com/user-attachments/assets/525fe877-8a24-483b-b9af-dead5388bbc6" />

### Aplicación Cliente

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `ValidacionesEstadisticasTest` | 20 | 0 | 0 | 0 |
| `EstadisticasHttpClientTest` | 8 | 0 | 0 | 0 |
| `EstadisticasGUITest` | 9 | 0 | 0 | 0 |
| **Total** | **37** | **0** | **0** | **0** |

| ID | Prueba | Qué comprueba |
|---|---|---|
| V1 | `validarTexto` | Usuario y contraseña no vacíos |
| V2 | `fechaValida` (6) | Fecha vacía o AAAA-MM-DD válida, incluido el 29 de febrero bisiesto |
| V3 | `fechaNoValida` (5) | Otro formato o fecha que no existe |
| PV1-PV8 | `periodo` | Pairwise del periodo |
| C1 | `consultaCorrecta` | Envía las credenciales y devuelve el texto |
| C2 | `periodo` (4) | Solo envía las fechas que no están vacías |
| C3 | `sinCredenciales` | Sin usuario no envía `Authorization` |
| C4 | `respuestaDeError` | Devuelve el código de error (403) |
| C5 | `servidorApagado` | Servidor apagado → `IOException` |
| G1 | `pantalla` | Título y resultado no editable |
| G2 | `consultaCorrecta` | Muestra las estadísticas |
| G3 | `sinCredenciales` (3) | Avisa y no consulta |
| G4 | `fechaIncorrecta` | Avisa y no consulta |
| G5 | `periodoInvertido` | Avisa y no consulta |
| G6 | `accesoDenegado` | Muestra «Error 403: …» |
| G7 | `servidorApagado` | Avisa de que no se puede conectar |

<img width="952" height="226" alt="Pruebas JUnit del cliente" src="https://github.com/user-attachments/assets/585f8985-00ea-44e2-a0de-5fdb89732a3c" />

#### Cobertura con JaCoCo

| Métrica del paquete `cliente.estadisticas` | Resultado |
|---|---:|
| Líneas cubiertas | 99 de 110 |
| Cobertura de líneas | **90,00 %** |
| Cobertura de instrucciones | **92,4 %** |
| Cobertura de ramas | **95,65 %** |

JaCoCo muestra los porcentajes sin decimales (92 % de instrucciones y 95 % de ramas); en la tabla se han calculado con decimales a partir de los totales del informe.

<img width="1141" height="219" alt="Cobertura de JaCoCo del cliente" src="https://github.com/user-attachments/assets/6416f627-5797-4624-bce5-d392e3bb4fe1" />

### Pruebas de acceso no autorizado

Esta actividad evalúa **RNF-SEG-02** y **RNF-SEG-04** (confidencialidad): cada médico solo ve sus propias estadísticas y ningún otro rol puede consultarlas.

| Usuario | Rol | Acción | Resultado esperado | Resultado obtenido |
|---|---|---|---|---|
| `medico.demo` | `MEDICO` | Consultar sus estadísticas | Permitido | ✅ `200` |
| `medico.demo` | `MEDICO` | Ver las estadísticas de otro médico | No existe la operación | ✅ Siempre se usa el médico de la sesión |
| `paciente.demo` | `PACIENTE` | Consultar estadísticas | `403` | ✅ `403`, sin calcular nada |
| `administrativo.demo` | `ADMINISTRATIVO` | Consultar estadísticas | `403` | ✅ `403`, sin calcular nada |
| `admin.demo` | `ADMINISTRADOR` | Consultar estadísticas | `403` | ✅ `403`, sin calcular nada |
| Credenciales incorrectas o ausentes | — | Consultar estadísticas | `401` | ✅ `401` |

**Prueba unitaria:** `EstadisticasHttpServerTest`: «Sin credenciales válidas devuelve 401 sin calcular nada» (5 casos) y «Los roles que no son médico reciben 403 sin calcular nada» (3 casos). También `SolicitudHttpHandlerTest` para la nueva operación del CDU2 (SH3 y SH4).

<img width="955" height="154" alt="Pruebas de acceso no autorizado" src="https://github.com/user-attachments/assets/358bb377-713a-47eb-9d3c-f3daaf73e25b" />

**Comprobación manual:** desde la pantalla, con el usuario `paciente.demo`, «Consultar» muestra el error 403 de acceso denegado.

<img width="602" height="508" alt="Error 403: acceso denegado" src="https://github.com/user-attachments/assets/166ab3a3-2825-4081-a38e-36db1409109a" />

### Comprobación manual del funcionamiento

Con los servidores de solicitudes, citas, realización y estadísticas arrancados, se crearon solicitudes con `medico.demo` y se asignó una cita. Al pulsar «Consultar», la pantalla muestra las estadísticas.

<img width="602" height="509" alt="Comprobacion manual del funcionamiento" src="https://github.com/user-attachments/assets/fa74b08d-8ac8-4c1b-b123-97c3ea9e64b7" />

También se comprobó la validación del periodo: con «Desde» `2026-12-10` y «Hasta» `2026-12-01`, la pantalla avisa de que la fecha «desde» no puede ser posterior a «hasta» y no consulta al servidor (CNV6, caso PV6).

<img width="601" height="509" alt="Comprobacion manual del funcionamiento 2" src="https://github.com/user-attachments/assets/01810842-a088-4512-9abc-77d8211555d2" />


### Construcción y verificación

`mvn clean verify`: **BUILD SUCCESS**, 1768 pruebas (1053 del servidor y 715 del cliente), sin fallos.

### Revisión independiente

- [PR #103](https://github.com/SheilaCS/ISO2-2026-C201/pull/103): revisada por el equipo, que pidió renombrar `EstadisticasGUITest`, deshacer el reformateo del CDU2 y anotar la ampliación en la Iteración 2 de `DECISIONS.md`. Corregido y aprobada por Mateo antes del merge.

---

## Resumen

| Fase | Responsable | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Juan Manuel | Realizado | Reglas y análisis textual. |
| Análisis | Juan Manuel | Realizado | Clases de análisis del servidor y del cliente. |
| Diseño | Juan Manuel | Realizado | Clases y secuencias de diseño. |
| Implementación del servidor | Juan Manuel | Realizada | Incluye la ampliación del CDU2. Integrada mediante la PR #103. |
| Pruebas del servidor | Juan Manuel | Superadas | 46 pruebas (+6 del CDU2); cobertura de líneas del 95,99 %. |
| Implementación y pruebas del cliente | Juan Manuel | Realizada | 37 pruebas; cobertura de líneas del 90,00 %. |
| Pruebas de acceso no autorizado | Juan Manuel | Realizadas | RNF-SEG-02 y RNF-SEG-04. |
| Revisión e integración | Mateo | Realizada | PR #103 aprobada con checks correctos. |

**⏱️ Horas previstas:** 23 h. **💰 Coste previsto:** 575 €. **📅 Duración prevista:** 4 días laborables.  
**⏱️ Horas reales:** 22 h. **📅 Duración real:** 2 días laborables (3 y 4 de diciembre).

**Seguimiento:** [Issue #28 — Entregar Iteración 19 (RF11)](https://github.com/SheilaCS/ISO2-2026-C201/issues/28).

**Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).
