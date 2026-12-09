# 🔁 Iteración 14

📅 **Inicio previsto:** 03/12 · **Fin previsto:** 09/12 · **Fin real registrado:** 30/11 (con adelanto) · **Versión:** servidor y cliente 1.14.0 · **Release:** [v1.0.0 (MVP, adelantada)](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.0.0).

> La iteración se completó antes de su inicio previsto: el código se integró el 30/11 ([PR #85](https://github.com/SheilaCS/ISO2-2026-C201/pull/85)) y sus pruebas el mismo día ([PR #88](https://github.com/SheilaCS/ISO2-2026-C201/pull/88)). Estaba prevista para una versión posterior, pero se publicó en la v1.0.0 por estar terminada y aprobada. Las fechas previstas se mantienen sin cambios, como indica la Planificación.

### Horas y costes

⏱️ **Horas previstas:** 19 h.  
💰 **Coste previsto:** 475 € (19 h × 25 €/h).  
**Horas reales registradas:** 23 h.  
**Coste real registrado:** 575 € (23 h × 25 €/h).

## 📌 ¿Qué se ha realizado en la iteración 14?

El requisito funcional RF08 se desarrolla mediante el caso de uso CDU14 – Consultar el estado de solicitudes y agendas, correspondiente a la consulta, por parte de los médicos, del estado de las pruebas que han solicitado y de los horarios disponibles en las agendas del Sistema Integral de Radiodiagnóstico e Imagen Médica del SESCAM.

RF08: Consultar el estado de solicitudes y agendas disponibles.

Actor principal: Médico.

Esta iteración forma parte de la fase de Construcción del Proceso Unificado de Desarrollo (PUD) y cierra la versión 1.1.0. Se han implementado tanto la parte de servidor como la parte de cliente.

Implementación: el servidor expone la interfaz `IEstadoSolicitudesService`, implementada por `EstadoSolicitudesServiceImpl`, y recibe las peticiones HTTP mediante `EstadoSolicitudesHttpServer`. Los datos se obtienen a través de la interfaz `IFuentesEstado`, implementada por `FuentesEstadoHttp`, que consulta los servidores de los casos de uso de los que depende el RF08.

El cliente es una ventana Swing (`EstadoSolicitudesGUI`) que valida los datos mediante `ValidacionesEstadoSolicitudes` y se comunica con el servidor utilizando `EstadoSolicitudesHttpClient`.

Las funcionalidades implementadas permiten consultar el estado de una solicitud (pendiente de cita, citada o realizada) y los horarios disponibles de un médico.

Dependencias: según la página [Requisitos y casos de uso](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Requisitos-y-casos-de-uso), el RF08 depende del RF06 (Iteración 2, CDU2), Solicitar prueba diagnóstica, del RF13 (Iteración 3, CDU3), Gestionar citas, y del RF14 (Iteración 6, CDU6), Gestionar agendas. Además, utiliza el RF10 (Iteración 7, CDU7), Registrar la realización, para saber si la prueba se ha realizado; el RF01 (Iteración 1, CDU1), Iniciar sesión, para identificar al médico; y el RF18 (Iteración 10, CDU10), Gestionar roles y permisos, para comprobar su permiso. Todos estos casos de uso están integrados, por lo que no se utilizan mocks, y ninguno de ellos se ha modificado.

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

👤 **Realizado por:** Miriam Gómez y Yasmine Hamzat

### Análisis textual del caso de uso

<img width="448" height="356" alt="image" src="https://github.com/user-attachments/assets/c42621e6-c71c-43c0-815a-78098242ed67" />

---

## Análisis

👤 **Realizado por:** Miriam Gómez y Yasmine Hamzat

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor

<img width="460" height="383" alt="image" src="https://github.com/user-attachments/assets/a0bbe01c-fb72-4fe3-acba-8583a7d3a741" />

#### Aplicación Cliente

<img width="616" height="260" alt="image" src="https://github.com/user-attachments/assets/c896866d-4a35-478f-93cb-25d3ff6fb84a" />


## Diseño

👤 **Realizado por:** Miriam Gómez y Yasmine Hamzat

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor

<img width="761" height="368" alt="image" src="https://github.com/user-attachments/assets/e69cb33d-ad11-4548-b0ef-386bc034604a" />

#### Aplicación Cliente

<img width="759" height="358" alt="image" src="https://github.com/user-attachments/assets/55ebf87d-063d-45c5-b4be-efcda2c28db6" />

### Vista dinámica – Diagrama de secuencia de diseño

#### Aplicación Servidor

<img width="591" height="363" alt="image" src="https://github.com/user-attachments/assets/79fec76f-87b0-4800-b2ee-420f1162c5cf" />

#### Aplicación Cliente

<img width="673" height="353" alt="image" src="https://github.com/user-attachments/assets/02a7a28d-aff5-4190-9365-a41f1cbf7db8" />

## Implementación

👤 **Realizado por:** Yasmine Hamzat

La implementación se ha realizado en Java, utilizando una arquitectura cliente-servidor y comunicación mediante HTTP.

### Aplicación Servidor

- **Rama:** feature/cdu14-estado-solicitudes.
- **Paquete:** `com.sescam.radiodiagnostico.estadosolicitudes`.
- **Interfaz del servicio:** `IEstadoSolicitudesService`.
- **Implementación:** `EstadoSolicitudesServiceImpl`.
- **Servidor HTTP:** `EstadoSolicitudesHttpServer`.
- **Origen de los datos:** `IFuentesEstado`, implementada por `FuentesEstadoHttp`.
- **Datos:** `EstadoSolicitud` (enum), `ResultadoEstado`, `SolicitudConsultada`, `CitaSolicitud` y `RealizacionSolicitud` (records).

El servidor no guarda datos propios: cada consulta se resuelve en directo preguntando a los servidores de solicitudes (CDU2), citas (CDU3), realizaciones (CDU7) y agendas (CDU6).

Para obtener la cita de una solicitud, el servidor lista las citas del paciente de la solicitud y busca la que corresponde a esa solicitud. Así no es necesario modificar el módulo de citas.

Las credenciales del médico se reenvían a los servidores de solicitudes y realizaciones, que también las exigen.

El servidor escucha por defecto en `127.0.0.1`, puerto `8093`, configurable con la propiedad `estadosolicitudes.puerto`.

### Reglas de negocio

- Los identificadores de solicitud y de médico deben ser enteros mayores que 0.
- Solo los usuarios con el permiso `SOLICITAR_PRUEBAS` pueden realizar consultas.
- `PENDIENTE_DE_CITA`: la solicitud no tiene ninguna cita activa.
- `CITADA`: la solicitud tiene una cita activa y no consta su realización.
- `REALIZADA`: consta la realización de la cita.
- Las citas canceladas no cuentan como activas. Si hay varias citas activas, se toma la más reciente.

[Código del servidor HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu14-estado-solicitudes/servidor/src/main/java/com/sescam/radiodiagnostico/estadosolicitudes/EstadoSolicitudesHttpServer.java).

[Código del servicio](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu14-estado-solicitudes/servidor/src/main/java/com/sescam/radiodiagnostico/estadosolicitudes/EstadoSolicitudesServiceImpl.java).

[Código del acceso a los otros servidores](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu14-estado-solicitudes/servidor/src/main/java/com/sescam/radiodiagnostico/estadosolicitudes/FuentesEstadoHttp.java).

### Operaciones HTTP

| Operación | Método y ruta | Parámetros | Resultado esperado |
|---|---|---|---|
| Comprobar servidor | `GET /estado-solicitudes` | — | Servidor funcionando |
| Consultar estado | `GET /estado-solicitudes/solicitud` | `id` | Estado y datos de la solicitud |
| Consultar agenda | `GET /estado-solicitudes/agenda` | `idMedico` | Horarios del médico |

Los identificadores no válidos producen un error 400, las credenciales incorrectas un error 401, los usuarios sin el permiso `SOLICITAR_PRUEBAS` un error 403, las solicitudes inexistentes un error 404 y la caída de alguno de los servidores de los que depende un error 503.

### Aplicación Cliente

- **Paquete:** `com.sescam.radiodiagnostico.cliente.estadosolicitudes`.
- **Pantalla:** `EstadoSolicitudesGUI`.
- **Validaciones:** `ValidacionesEstadoSolicitudes`.
- **Cliente HTTP:** `EstadoSolicitudesHttpClient`.

La ventana "SESCAM - Estado de solicitudes y agendas (CDU14)" dispone de los campos usuario, contraseña, ID de solicitud e ID de médico, y de los botones "Consultar estado" y "Consultar agenda". Los resultados se muestran en el área de texto situada debajo de los botones.

[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu14-estado-solicitudes/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/estadosolicitudes/EstadoSolicitudesGUI.java).

[Código del cliente HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu14-estado-solicitudes/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/estadosolicitudes/EstadoSolicitudesHttpClient.java).

### Integración

El código se desarrolló en la rama `feature/cdu14-estado-solicitudes` y se integró en `develop` mediante la [PR #XX](https://github.com/SheilaCS/ISO2-2026-C201/pull/XX).

**Commit de integración:** [Añadir identificador del commit].

Para ejecutar la aplicación, se inician los servidores de los que depende (`SolicitudHttpHandler`, `GestionCitasHttpServer`, `RealizacionHttpServer` y `GestionAgendasHttpServer`), después `EstadoSolicitudesHttpServer` (puerto 8093) y, por último, `EstadoSolicitudesGUI`.

---

## Pruebas

👤 **Código de pruebas:** Miriam Gómez

Las pruebas unitarias y de integración se han implementado mediante JUnit y se ejecutan con `mvn clean verify`.
### Clases de equivalencia y selección de valores de prueba
Para el diseño de las pruebas del CDU14 se han identificado las clases de equivalencia asociadas a los parámetros utilizados en la consulta del estado de solicitudes y de las agendas médicas. Esta técnica permite agrupar los valores de entrada que previsiblemente producirán el mismo comportamiento del sistema, reduciendo el número de casos de prueba necesarios sin disminuir significativamente la cobertura funcional.

Para cada clase se han seleccionado valores representativos obtenidos a partir de los casos de uso, las validaciones implementadas y los escenarios cubiertos por los test automatizados. Además, se han incluido valores límite y casos de conjetura de errores, especialmente relacionados con identificadores inválidos, credenciales incorrectas, respuestas HTTP de error y situaciones excepcionales derivadas de la comunicación con servicios externos.

Las siguientes tablas muestran las clases de equivalencia identificadas y los valores seleccionados para el diseño de los casos de prueba mediante la técnica de combinación pairwise.

| Parámetro | Clases de equivalencia | Valores seleccionados |
|------------|-----------------------|----------------------|
| usuario | Texto válido <br> Vacío o nulo | "medico" <br> "medico.demo" <br> "" (v. límite) <br> null (conjetura) |
| contraseña | Texto válido <br> Vacía o nula | "demo" <br> "clave" <br> "" (v. límite) <br> null (conjetura) |
| idSolicitud | [1,+∞) <br> (-∞,0] <br> No numérico | 1 <br> 7 <br> 999 <br> 10 <br> 0 (v. límite) <br> -1 (v. límite) <br> "abc" (conjetura) |
| idMedico | [1,+∞) <br> (-∞,0] <br> No numérico | 1 <br> 5 <br> 10 <br> 15 <br> 0 (v. límite) <br> "abc" (conjetura) |
| texto | Texto válido <br> Vacío <br> Solo espacios <br> Nulo | "medico" <br> " demo " <br> "" (v. límite) <br> "    " (conjetura) <br> null (conjetura) |
| credenciales | Válidas <br> Nulas o ausentes | ("medico.demo","demo") <br> ("medico","clave") <br> (null,null) (conjetura) <br> Sin cabecera Authorization (conjetura) |
| Authorization | Basic válida <br> Basic inválida <br> No Basic <br> Ausente | "Basic ..." <br> "Basic ####" (conjetura) <br> "Bearer token" (conjetura) <br> Sin cabecera (conjetura) |
| token decodificado | usuario:clave <br> Formato incorrecto | "medico.demo:demo" <br> "textoSinDosPuntos" (conjetura) |
| permisos | Permitido <br> Denegado | true <br> false (conjetura) |
| rutaHTTP | Ruta válida <br> Ruta inexistente | "/estado-solicitudes" <br> "/estado-solicitudes/solicitud" <br> "/estado-solicitudes/agenda" <br> "/estado-solicitudes/x" (conjetura) |
| codigoHTTP | [200,299] <br> Fuera de [200,299] | 200 (v. límite) <br> 299 (v. límite) <br> 300 (v. límite) <br> 400 <br> 401 <br> 403 <br> 404 <br> 500 <br> 503 |
| estadoSolicitud | Pendiente de cita <br> Citada <br> Realizada | PENDIENTE_DE_CITA <br> CITADA <br> REALIZADA |
| estadoCita | Activa <br> Cancelada | PROGRAMADA <br> CANCELADA <br> cancelada |
| agenda | Agenda existente <br> Agenda inaccesible | "AGENDA" <br> "AGENDA MEDICO" |
| solicitud | Existente <br> Inexistente | ID=1 <br> ID=7 <br> ID=999 |
| realización | Existente <br> Inexistente | COMPLETADA <br> Optional.empty() |
| respuestaServicio | Correcta <br> Mal formada | "Paciente: 10" <br> "Texto incorrecto" |
| formularioHTTP | Correcto <br> Mal formado | "fechaRealizacion=2026-01-01&estado=COMPLETADA" <br> "textoSinIgual" |

### Combinación de los valores de prueba: pairwise

Una vez definidas las clases de equivalencia y seleccionados los valores representativos de cada parámetro, se han combinado mediante la técnica pairwise para reducir el número de casos necesarios manteniendo una cobertura adecuada. Esta técnica garantiza que cada pareja posible de valores entre los distintos parámetros se encuentre representada al menos una vez en el conjunto de pruebas.

Los valores válidos y los valores límite válidos se han combinado utilizando pairwise, mientras que los valores no válidos se han evaluado individualmente para aislar cada posible causa de error. Las siguientes tablas muestran los casos diseñados para la consulta del estado de solicitudes y la consulta de agendas médicas.

#### Consultar estado de solicitud
##### Casos con valores válidos

| Nº | Usuario | ID Solicitud | Estado esperado | Resultado esperado |
|----|----------|----------|----------|----------|
| 1 | medico | 1 | CITADA | Estado recuperado correctamente |
| 2 | medico.demo | 7 | CITADA | Estado recuperado correctamente |
| 3 | medico | 10 | PENDIENTE_DE_CITA | Estado recuperado correctamente |
| 4 | medico.demo | 1 | REALIZADA | Estado recuperado correctamente |

##### Casos con un valor no válido

| Nº | Usuario | ID Solicitud | Resultado esperado |
|----|----------|----------|----------|
| 5 | "" | 1 | Solicitud de credenciales |
| 6 | medico | 0 | ID de solicitud inválido |
| 7 | medico | -1 | ID de solicitud inválido |
| 8 | medico | abc | ID de solicitud inválido |
| 9 | medico | 999 | Solicitud no encontrada |
| 10 | medico | 1 | Error de autenticación |
| 11 | medico | 1 | Usuario sin permiso |
| 12 | medico | 1 | Base64 inválido |
| 13 | medico | 1 | Cabecera sin ':' |
| 14 | medico | 1 | Authorization distinta de Basic |
| 15 | medico | 1 | Error interno (HTTP 500) |
| 16 | medico | 1 | Servicio no disponible (HTTP 503) |

##### Pruebas que implementan estos casos

| Casos | Prueba |
|---------|---------|
| 1-4 | `pendienteDeCita`, `citada`, `realizada`, `consultarEstadoCorrecto`, `consultarEstado` |
| 5 | `consultarEstadoUsuarioVacio` |
| 6-8 | `consultarEstadoIdInvalido`, `consultarEstadoIdNegativo`, `validarIdCero`, `validarIdTexto` |
| 9 | `consultarEstadoInexistente`, `solicitudInexistente` |
| 10 | `sinAutenticacion` |
| 11 | `sinPermiso` |
| 12 | `base64Invalido` |
| 13 | `credencialesSinSeparador` |
| 14 | `autenticacionNoBasic` |
| 15 | `errorInterno` |
| 16 | `servicioNoDisponible` |

#### Consultar agenda médica
##### Casos con valores válidos

| Nº | Usuario | ID Médico | Agenda | Resultado esperado |
|----|----------|----------|----------|----------|
| 1 | medico | 1 | AGENDA | Agenda recuperada correctamente |
| 2 | medico.demo | 5 | AGENDA MEDICO | Agenda recuperada correctamente |
| 3 | medico | 10 | AGENDA | Agenda recuperada correctamente |
| 4 | medico.demo | 15 | AGENDA MEDICO | Agenda recuperada correctamente |

##### Casos con un valor no válido

| Nº | Usuario | ID Médico | Resultado esperado |
|----|----------|----------|----------|
| 5 | "" | 1 | Solicitud de credenciales |
| 6 | medico | 0 | ID de médico inválido |
| 7 | medico | -1 | ID de médico inválido |
| 8 | medico | abc | ID de médico inválido |
| 9 | medico | 1 | Error de autenticación |
| 10 | medico | 1 | Usuario sin permiso |
| 11 | medico | 1 | Base64 inválido |
| 12 | medico | 1 | Cabecera sin ':' |
| 13 | medico | 1 | Authorization distinta de Basic |
| 14 | medico | 1 | Error interno (HTTP 500) |
| 15 | medico | 1 | Servicio no disponible (HTTP 503) |

##### Pruebas que implementan estos casos

| Casos | Prueba |
|---------|---------|
| 1-4 | `consultarAgendaCorrecta`, `consultarAgendaCorrecto`, `consultarAgenda`, `agenda` |
| 5 | `consultarEstadoUsuarioVacio` |
| 6-8 | `agendaInvalida`, `agendaIdCero`, `agendaIdNegativo`, `consultarAgendaIdInvalido`, `validarIdTexto` |
| 9 | `sinAutenticacion` |
| 10 | `sinPermiso` |
| 11 | `base64Invalido` |
| 12 | `credencialesSinSeparador` |
| 13 | `autenticacionNoBasic` |
| 14 | `errorInterno` |
| 15 | `servicioNoDisponible` |

#### Casos de infraestructura y comunicación

| Nº | Elemento | Situación | Resultado esperado |
|----|----------|----------|----------|
| 1 | Servidor | Funcionamiento normal | HTTP 200 |
| 2 | Ruta | Ruta inexistente | HTTP 404 |
| 3 | Solicitud externa | Respuesta válida | Información recuperada |
| 4 | Solicitud externa | Respuesta mal formada | Excepción |
| 5 | Realización | Registro existente | Información recuperada |
| 6 | Realización | Registro inexistente | Optional vacío |
| 7 | Formulario HTTP | Formato válido | Datos interpretados |
| 8 | Formulario HTTP | Formato inválido | Mapa vacío |

##### Pruebas que implementan estos casos

| Casos | Prueba |
|---------|---------|
| 1 | `servidorActivo` |
| 2 | `rutaNoEncontrada` |
| 3 | `consultarSolicitud`, `citasPaciente`, `agenda` |
| 4 | `consultarSolicitudRespuestaInvalida` |
| 5 | `realizacion` |
| 6 | `realizacionNoExiste` |
| 7 | `consultarSolicitudAutorizacionVacia` |
| 8 | `leerFormularioEntradaInvalida` |

### Casos de uso de las pruebas
#### Cliente – EstadoSolicitudesGUITest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Construcción de la ventana | La interfaz se crea correctamente |
| 2 | Clase válida | Área de resultados inicializada | Área no editable |
| 3 | Clase válida | Creación de componentes gráficos | Todos los componentes existen |
| 4 | Clase válida | Mostrar respuesta correcta | Resultado mostrado en pantalla |
| 5 | Clase no válida | Mostrar respuesta de error | Mensaje de error mostrado |
| 6 | Clase no válida | Consulta de estado sin credenciales | Mensaje de validación mostrado |
| 7 | Clase no válida | Consulta de estado con ID inválido | Mensaje de validación mostrado |
| 8 | Clase válida | Consulta de estado correcta | Estado mostrado en pantalla |
| 9 | Clase no válida | Error de servidor al consultar estado | Mensaje de error mostrado |
| 10 | Clase no válida | Consulta de agenda con ID inválido | Mensaje de validación mostrado |
| 11 | Clase válida | Consulta de agenda correcta | Agenda mostrada en pantalla |
| 12 | Clase no válida | Error de servidor al consultar agenda | Mensaje de error mostrado |

#### Cliente – EstadoSolicitudesHttpClientTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Consulta de estado | Petición GET generada correctamente |
| 2 | Clase válida | Consulta de agenda | Petición GET generada correctamente |
| 3 | Clase válida | Constructor por defecto | Cliente creado correctamente |
| 4 | Clase válida | Constructor parametrizado | Cliente creado correctamente |
| 5 | Clase válida | Credenciales nulas | No se produce excepción |
| 6 | Valor límite | Respuesta HTTP 200 | Respuesta considerada correcta |
| 7 | Valor límite | Respuesta HTTP 299 | Respuesta considerada correcta |
| 8 | Valor límite | Respuesta HTTP 300 | Respuesta considerada incorrecta |
| 9 | Clase no válida | Respuesta HTTP 403 | Respuesta considerada incorrecta |
| 10 | Clase válida | Consulta de estado con autenticación | Cabecera Authorization enviada |
| 11 | Clase válida | Consulta de agenda con autenticación | Cabecera Authorization enviada |

#### Cliente – ValidacionesEstadoSolicitudesTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Identificador positivo | Validación correcta |
| 2 | Clase válida | Identificador con espacios | Validación correcta |
| 3 | Valor límite | Identificador cero | Validación incorrecta |
| 4 | Clase no válida | Identificador negativo | Validación incorrecta |
| 5 | Clase no válida | Identificador alfanumérico | Validación incorrecta |
| 6 | Clase no válida | Identificador nulo | Validación incorrecta |
| 7 | Clase válida | Texto válido | Validación correcta |
| 8 | Clase válida | Texto con espacios | Validación correcta |
| 9 | Clase no válida | Texto vacío | Validación incorrecta |
| 10 | Clase no válida | Texto formado solo por espacios | Validación incorrecta |
| 11 | Clase no válida | Texto nulo | Validación incorrecta |

#### Servidor – EstadoSolicitudesHttpServerTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Comprobación del servidor | HTTP 200 |
| 2 | Clase no válida | Ruta inexistente | HTTP 404 |
| 3 | Clase no válida | Solicitud sin autenticación | HTTP 401 |
| 4 | Clase no válida | Usuario sin permiso SOLICITAR_PRUEBAS | HTTP 403 |
| 5 | Clase válida | Consulta de estado existente | HTTP 200 |
| 6 | Clase no válida | Consulta de estado inexistente | HTTP 404 |
| 7 | Clase no válida | ID de solicitud no numérico | HTTP 400 |
| 8 | Clase válida | Consulta de agenda existente | HTTP 200 |
| 9 | Clase no válida | ID de médico no numérico | HTTP 400 |
| 10 | Clase no válida | Cabecera Basic con Base64 inválido | HTTP 401 |
| 11 | Clase no válida | Cabecera Basic sin separador ':' | HTTP 401 |
| 12 | Clase no válida | Cabecera Authorization distinta de Basic | HTTP 401 |
| 13 | Clase no válida | ID de médico igual a cero | HTTP 400 |
| 14 | Clase no válida | ID de solicitud igual a cero | HTTP 400 |
| 15 | Clase no válida | Error interno inesperado | HTTP 500 |
| 16 | Clase no válida | Servicio externo no disponible | HTTP 503 |
| 17 | Clase válida | Creación programática del servidor | Servidor creado correctamente |

#### Servidor – EstadoSolicitudesServiceImplTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase no válida | Constructor con fuentes nulas | Excepción lanzada |
| 2 | Clase no válida | Solicitud inexistente | Optional vacío |
| 3 | Clase válida | Estado PENDIENTE_DE_CITA | Estado calculado correctamente |
| 4 | Clase válida | Estado CITADA | Estado calculado correctamente |
| 5 | Clase válida | Estado REALIZADA | Estado calculado correctamente |
| 6 | Clase no válida | Identificador de solicitud igual a cero | Excepción lanzada |
| 7 | Clase no válida | Identificador de solicitud negativo | Excepción lanzada |
| 8 | Clase válida | Cita cancelada ignorada | Estado pendiente de cita |
| 9 | Clase no válida | Identificador de médico inválido | Excepción lanzada |
| 10 | Clase válida | Consulta de agenda correcta | Agenda recuperada |

#### Servidor – FuentesEstadoHttpTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Constructor por defecto | Objeto creado correctamente |
| 2 | Clase válida | Constructor parametrizado | Objeto creado correctamente |
| 3 | Clase válida | Consulta de solicitud existente | Solicitud recuperada |
| 4 | Clase no válida | Consulta de solicitud inexistente | Optional vacío |
| 5 | Clase no válida | Respuesta de solicitud mal formada | Excepción lanzada |
| 6 | Clase válida | Consulta de citas de paciente | Lista de citas recuperada |
| 7 | Clase válida | Consulta de cita sin solicitud asociada | Lista vacía |
| 8 | Clase válida | Consulta de realización existente | Realización recuperada |
| 9 | Clase no válida | Consulta de realización inexistente | Optional vacío |
| 10 | Clase válida | Consulta de agenda | Agenda recuperada |
| 11 | Clase no válida | Respuesta HTTP 401 | Excepción lanzada |
| 12 | Clase no válida | Respuesta HTTP 403 | Excepción lanzada |
| 13 | Clase no válida | Respuesta HTTP 500 | Excepción lanzada |
| 14 | Clase no válida | Servidor no disponible | Excepción lanzada |
| 15 | Clase válida | Grupo encontrado por expresión regular | Valor recuperado |
| 16 | Clase no válida | Grupo no encontrado por expresión regular | Valor por defecto |
| 17 | Clase no válida | Formulario mal formado | Mapa vacío |

#### Servidor – ResultadoEstadoTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Texto para estado pendiente | Texto generado correctamente |
| 2 | Clase válida | Texto con cita asociada | Información de cita incluida |
| 3 | Clase válida | Texto con realización asociada | Información de realización incluida |

## Resultados de JUnit
### Cliente

| Clase | Cobertura instrucciones | Cobertura ramas |
|---------|------------------------|-----------------|
| EstadoSolicitudesGUI | 91% | 90% |
| EstadoSolicitudesHttpClient | 100% | 100% |
| ValidacionesEstadoSolicitudes | 100% | 100% |
| EstadoSolicitudesHttpClient.Respuesta | 100% | 75% |
| **Total cliente CDU14** | **94%** | **92%** |

<img width="1442" height="200" alt="image" src="https://github.com/user-attachments/assets/a2321808-128a-48a8-bb10-e5b0283dc23f" />
<img width="1416" height="242" alt="image" src="https://github.com/user-attachments/assets/d635197e-3339-466b-ad19-2b0d7575f01f" />

### Servidor

| Clase | Cobertura instrucciones | Cobertura ramas |
|---------|------------------------|-----------------|
| FuentesEstadoHttp | 97% | 100% |
| EstadoSolicitudesHttpServer | 99% | 84% |
| EstadoSolicitudesServiceImpl | 99% | 92% |
| ResultadoEstado | 100% | 100% |
| CitaSolicitud | 100% | 100% |
| EstadoSolicitud | 100% | N/A |
| SolicitudConsultada | 100% | N/A |
| RealizacionSolicitud | 100% | N/A |
| **Total servidor CDU14** | **98%** | **90%** |

<img width="1442" height="235" alt="image" src="https://github.com/user-attachments/assets/9ecb2009-e640-4490-87a0-519d9a8e6186" />
<img width="1382" height="336" alt="image" src="https://github.com/user-attachments/assets/1bf9cb63-4ce0-4ab8-acf0-a33988ddd5f0" />

---

## 📊 Resumen de la Iteración 14

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Miriam y Yasmine | [x] | Análisis textual |
| Análisis | Miriam y Yasmine | [x] | Diagramas de análisis |
| Diseño | Miriam y Yasmine | [x] | Diagramas de diseño y secuencia |
| Implementación | Yasmine | [x] | Cliente y servidor HTTP |
| Pruebas | Miriam | [x] | Pruebas JUnit |

**⏱️ Horas previstas:** 19 h. **💰 Coste previsto:** 475 €. **📅 Inicio:** 03/12. **📅 Fin previsto:** 09/12. **📅 Fin real:** 30/11 (adelantada; código en la PR #85 y pruebas en la PR #88). **🏷️ Versión del módulo:** 1.14.0.
**⏱️ Horas reales:** 23 h. **🔗 Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).
