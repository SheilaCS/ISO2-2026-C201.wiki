# 🔁 Iteración 17

📅 **Inicio previsto:** 10/12 · **Fin previsto:** 11/12 · **Fin real registrado:** 05/12 (con adelanto) · **Versión:** servidor y cliente 1.16.0 · **Release:** [v1.1.0](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.1.0).

> La iteración se completó antes de su inicio previsto: el código se integró el 04/12 ([PR #104](https://github.com/SheilaCS/ISO2-2026-C201/pull/104)) y las pruebas el 05/12 ([PR #114](https://github.com/SheilaCS/ISO2-2026-C201/pull/114)). Las fechas previstas se mantienen sin cambios, como indica la Planificación.

### Horas y costes

⏱️ **Horas previstas:** 12 h.  
💰 **Coste previsto:** 300 € (12 h × 25 €/h).  
**Horas reales registradas:** 10 h.  
**Coste real registrado:** 250 € (10 h × 25 €/h).

## 📌 ¿Qué se ha realizado en la iteración 17?

El requisito funcional RF22 se realiza mediante el caso de uso CDU17 – Consultar seguimiento (paciente), desarrollado por la pareja B (Miriam Gómez y Yasmine Hamzat). Tiene parte de servidor y parte de cliente, y ambas se han implementado en esta iteración.

RF22: Consultar información sobre pruebas de seguimiento y revisiones periódicas. Actor: paciente. Forma parte de la fase de Construcción y permite al paciente consultar los seguimientos que le ha prescrito su médico: qué prueba se repite, con qué periodicidad, cuándo es su próxima revisión y si cada revisión tiene ya su solicitud registrada.

Implementación: el servidor expone la interfaz `ISeguimientoPacienteService`, implementada por `SeguimientoPacienteServiceImpl`, y recibe las peticiones por HTTP a través de `ConsultaSeguimientoHttpServer`. El cliente es una ventana Swing (`SeguimientoPacienteGUI`) que utiliza `SeguimientoPacienteHttpClient`. El servidor no guarda datos propios: consulta en directo el servidor de seguimientos.

Dependencias: según la página [Requisitos y casos de uso](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Requisitos-y-casos-de-uso), el RF22 depende del RF07 (Iteración 16, CDU16), Prescribir seguimientos: solo existe información si se ha prescrito un seguimiento. Los seguimientos se obtienen mediante la interfaz `ISeguimientosProveedor`, implementada por `ProveedorSeguimientosHttp`, que se comunica con el servidor del CDU16 sin modificarlo. El paciente se identifica con el inicio de sesión (RF01, CDU1), su acceso se controla con el permiso `CONSULTAR_HISTORIAL` (RF18, CDU10) y su número de paciente se obtiene del vínculo usuario-paciente del CDU12.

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

<img width="749" height="375" alt="image" src="https://github.com/user-attachments/assets/6fb5fa4c-35a4-477d-a80a-ca584ae35d64" />

## Análisis

👤 **Realizado por:** Miriam Gómez y Yasmine Hamzat

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor

<img width="769" height="264" alt="image" src="https://github.com/user-attachments/assets/e04e1662-c84e-46e1-9874-2a2b46228a15" />

#### Aplicación Cliente

<img width="437" height="170" alt="image" src="https://github.com/user-attachments/assets/76d56b9a-f0f5-49b2-a798-b248c5fa3122" />

## Diseño

👤 **Realizado por:** Miriam Gómez y Yasmine Hamzat

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor

<img width="780" height="373" alt="image" src="https://github.com/user-attachments/assets/186c7c1c-0353-4a66-be97-f33fb845baa9" />

#### Aplicación Cliente

<img width="816" height="315" alt="image" src="https://github.com/user-attachments/assets/e8a5f420-ee33-413d-8311-6b5e78491d36" />

### Vista dinámica – Diagrama de secuencia de diseño

#### Aplicación Servidor

<img width="563" height="290" alt="image" src="https://github.com/user-attachments/assets/ac691d84-f718-491f-be7a-ac6557ea362b" />

#### Aplicación Cliente

<img width="436" height="247" alt="image" src="https://github.com/user-attachments/assets/105749db-e687-4b7a-a883-4eb48d1f69f0" />

## Implementación

👤 **Realizado por:** Yasmine Hamzat

La implementación se ha realizado en Java, utilizando una arquitectura cliente-servidor y comunicación mediante HTTP.

### Aplicación Servidor

- **Rama:** feature/cdu17-seguimiento-paciente.
- **Paquete:** `com.sescam.radiodiagnostico.seguimientopaciente`.
- **Interfaz del servicio:** `ISeguimientoPacienteService`.
- **Implementación:** `SeguimientoPacienteServiceImpl`.
- **Servidor HTTP:** `ConsultaSeguimientoHttpServer`.
- **Origen de los datos:** `ISeguimientosProveedor`, implementada por `ProveedorSeguimientosHttp` (servidor real) y `ProveedorSeguimientosEnMemoria` (pruebas).
- **Datos:** `SeguimientoPaciente` y `RevisionPaciente` (records).
- **Errores:** `SeguimientoPacienteException`, con los códigos `DATOS_INVALIDOS`, `SIN_PACIENTE`, `NO_ENCONTRADO` y `SERVICIO_NO_DISPONIBLE`.

El servidor no guarda datos propios: cada consulta se resuelve en directo preguntando al servidor de seguimientos del CDU16 (`GET /seguimientos?paciente=N`).

Como el servidor del CDU16 solo admite usuarios con el permiso `SOLICITAR_PRUEBAS`, se consulta con una cuenta de servicio, configurable con `seguimientopaciente.servicio.usuario` y `seguimientopaciente.servicio.clave`, igual que hace el CDU12 con el servidor de realizaciones.

El número de paciente se obtiene del usuario autenticado mediante el vínculo usuario-paciente del CDU12 (`historial.vinculos`; por defecto, `paciente.demo` → paciente 1). El cliente nunca envía el identificador del paciente.

El servidor escucha por defecto en `127.0.0.1`, puerto `8096`, configurable con la propiedad `seguimientopaciente.puerto`.

### Reglas de negocio

- El usuario debe estar vinculado a un paciente.
- Solo se muestran los seguimientos del paciente vinculado. Un seguimiento de otro paciente se trata como inexistente.
- Un seguimiento está `ACTIVO` mientras su última revisión no haya pasado, y `FINALIZADO` después.
- La próxima revisión es la primera cuya fecha prevista es hoy o posterior.
- Cada revisión se muestra como "fecha pasada", "solicitud registrada" o "solicitud pendiente de registrar".

[Código del servidor HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu17-seguimiento-paciente/servidor/src/main/java/com/sescam/radiodiagnostico/seguimientopaciente/ConsultaSeguimientoHttpServer.java).

[Código del servicio](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu17-seguimiento-paciente/servidor/src/main/java/com/sescam/radiodiagnostico/seguimientopaciente/SeguimientoPacienteServiceImpl.java).

[Código del acceso al CDU16](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu17-seguimiento-paciente/servidor/src/main/java/com/sescam/radiodiagnostico/seguimientopaciente/ProveedorSeguimientosHttp.java).

### Operaciones HTTP

| Operación | Método y ruta | Parámetros | Resultado esperado |
|---|---|---|---|
| Comprobar servidor | `GET /seguimiento-paciente` | — | Servidor funcionando |
| Consultar mis seguimientos | `GET /seguimiento-paciente/mis-seguimientos` | — | Seguimientos del paciente |
| Consultar un seguimiento | `GET /seguimiento-paciente/seguimiento` | `id` | Datos del seguimiento |

Los identificadores no válidos producen un error 400, las credenciales incorrectas un error 401, la falta del permiso `CONSULTAR_HISTORIAL` o de un paciente vinculado un error 403, los seguimientos inexistentes o de otro paciente un error 404 y la caída del servidor de seguimientos un error 503.

### Aplicación Cliente

- **Paquete:** `com.sescam.radiodiagnostico.cliente.seguimientopaciente`.
- **Pantalla:** `SeguimientoPacienteGUI`.
- **Validaciones:** `ValidacionesSeguimientoPaciente`.
- **Cliente HTTP:** `SeguimientoPacienteHttpClient`.

La ventana "SESCAM - Mis seguimientos y revisiones (CDU17)" dispone de los campos usuario, contraseña e ID de seguimiento (opcional), y de los botones "Ver mis seguimientos" y "Ver seguimiento". Los resultados se muestran en el área de texto situada debajo de los botones.

[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu17-seguimiento-paciente/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/seguimientopaciente/SeguimientoPacienteGUI.java).

[Código del cliente HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu17-seguimiento-paciente/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/seguimientopaciente/SeguimientoPacienteHttpClient.java).

### Versión del módulo

Los módulos `servidor` y `cliente` pasan a `1.16.0-SNAPSHOT`, la versión asignada al CDU17 en el plan de versiones de los módulos (trabajo teórico 1, Tabla 32). El POM padre no cambia hasta la siguiente liberación.

### Integración

El código se desarrolló en la rama `feature/cdu17-seguimiento-paciente` y se integró en `develop` mediante la [PR #104](https://github.com/SheilaCS/ISO2-2026-C201/pull/104).

**Commit de integración:** [Añadir identificador del commit].

Para ejecutar la aplicación, se inician el servidor de solicitudes (`SolicitudHttpHandler`) y el de seguimientos (`GestionSeguimientosHttpServer`), después `ConsultaSeguimientoHttpServer` (puerto 8096) y, por último, `SeguimientoPacienteGUI`.

---

## Pruebas

👤 **Código de pruebas:** Miriam Gómez

Las pruebas unitarias y de integración se han implementado mediante JUnit y se ejecutan con `mvn clean verify`.

### Clases de equivalencia

Para el diseño de las pruebas del CDU17 se han identificado las clases de equivalencia de los parámetros de entrada utilizados en la consulta de seguimientos y revisiones de pacientes. Esta técnica permite agrupar los posibles valores de entrada en conjuntos que se espera que produzcan un comportamiento similar, reduciendo el número de casos necesarios para obtener una cobertura adecuada.

Para cada clase se han seleccionado uno o varios valores representativos. Además, se han considerado valores límite, ya que los errores suelen aparecer en los extremos de los rangos válidos, y valores de conjetura de errores obtenidos a partir de situaciones que habitualmente provocan fallos, como identificadores no numéricos, credenciales ausentes, tokens mal formados, pacientes sin vinculación o respuestas incorrectas del servidor.

| Parámetro | Clases de equivalencia | Valores seleccionados |
|------------|-----------------------|----------------------|
| usuario | Texto válido<br>Vacío<br>Nulo | "paciente"<br>"paciente.demo"<br>"" (v. límite)<br>null (conjetura) |
| contraseña | Texto válido<br>Vacía | "demo"<br>"" (v. límite) |
| idSeguimiento | (-∞,0]<br>[1,+∞) | -1 (v. límite)<br>0 (v. límite)<br>1 (v. límite)<br>7<br>10<br>"abc" (conjetura) |
| idPaciente | (-∞,0]<br>[1,+∞) | -1 (v. límite)<br>0 (v. límite)<br>1 (v. límite)<br>10<br>20<br>999 |
| credenciales | Válidas<br>Nulas o ausentes | ("paciente.demo","demo")<br>(null,null) (conjetura)<br>Sin cabecera Authorization (conjetura) |
| Authorization | Basic válida<br>Basic inválida<br>Formato no Basic<br>Ausente | "Basic ..."<br>"Basic ####" (conjetura)<br>"Bearer token" (conjetura)<br>Sin cabecera (conjetura) |
| token decodificado | usuario:clave<br>Formato incorrecto | "paciente.demo:demo"<br>"textoSinDosPuntos" (conjetura) |
| permisos | Permitido<br>Denegado | true<br>false (conjetura) |
| autenticación | Correcta<br>Incorrecta | Sesión válida<br>Optional.empty() |
| vinculoPaciente | Existe<br>No existe<br>No numérico<br>Cero | "1"<br>Optional.empty()<br>"abc" (conjetura)<br>"0" (v. límite) |
| existenciaSeguimiento | Existe<br>No existe | ID=1<br>ID=7<br>ID=999 |
| listaSeguimientos | Con elementos<br>Vacía | [seguimiento]<br>[] |
| codigoHTTP | [200,299]<br>Fuera de [200,299] | 200 (v. límite)<br>299 (v. límite)<br>300 (v. límite)<br>400<br>401<br>403<br>404<br>500<br>503 |
| rutaHTTP | Ruta válida<br>Ruta inexistente | "/seguimiento-paciente"<br>"/seguimiento-paciente/mis-seguimientos"<br>"/seguimiento-paciente/seguimiento?id=1"<br>"/seguimiento-paciente/x" |
| periodicidad | Válida<br>No reconocida | "cada 1 mes"<br>"cada 6 meses"<br>"desconocida" |
| fechaRevision | Futura<br>Actual<br>Pasada<br>Inválida | +30 días<br>hoy<br>-1 día<br>"fecha_mal" |
| solicitudRevision | Registrada<br>Pendiente | 25<br>null |
| seguimientoActivo | Activo<br>Finalizado | true<br>false |

### Combinación de valores de prueba: pairwise
Las siguientes tablas muestran los casos diseñados para las operaciones de consulta de seguimientos, consulta de un seguimiento concreto y validación de entradas. Los valores se han seleccionado a partir de las clases de equivalencia identificadas anteriormente y se han combinado aplicando la técnica pairwise para maximizar la cobertura con el menor número de casos.

#### Consultar mis seguimientos
##### Casos con valores válidos

| Nº | Usuario | Contraseña | Vinculación paciente | Seguimientos | Resultado esperado |
|----|----------|----------|----------|----------|----------|
| 1 | paciente | demo | ID=1 | Lista con elementos | Seguimientos recuperados |
| 2 | paciente.demo | demo | ID=1 | Lista vacía | Lista vacía |
| 3 | paciente | demo | ID=10 | Lista con elementos | Seguimientos recuperados |
| 4 | paciente.demo | demo | ID=20 | Lista vacía | Lista vacía |

##### Casos con un valor no válido

| Nº | Usuario | Contraseña | Vinculación paciente | Seguimientos | Resultado esperado |
|----|----------|----------|----------|----------|----------|
| 5 | "" | demo | ID=1 | Lista con elementos | Credenciales obligatorias |
| 6 | paciente | "" | ID=1 | Lista con elementos | Credenciales obligatorias |
| 7 | null | null | ID=1 | Lista con elementos | Credenciales obligatorias |
| 8 | paciente | demo | Optional.empty() | - | SIN_PACIENTE |
| 9 | paciente | demo | "abc" | - | SIN_PACIENTE |
| 10 | paciente | demo | "0" | - | SIN_PACIENTE |
| 11 | paciente | demo | ID=1 | Error proveedor | SERVICIO_NO_DISPONIBLE |
| 12 | paciente | demo | ID=1 | RuntimeException | Error interno |

##### Pruebas que implementan estos casos

| Casos | Prueba |
|---------|---------|
| 1-4 | `misSeguimientosCorrecto`, `misSeguimientosVacio`, `filtraSeguimientosOtroPaciente`, `ordenaSeguimientos` |
| 5 | `usuarioVacio` |
| 6 | `claveVacia` |
| 7 | `credencialesNulas` |
| 8 | `pacienteSinVinculo` |
| 9 | `pacienteNoNumerico` |
| 10 | `pacienteCero` |
| 11 | `servicioNoDisponible` |
| 12 | `errorInterno` |

#### Consultar seguimiento
##### Casos con valores válidos

| Nº | Usuario | ID Seguimiento | Existencia | Resultado esperado |
|----|----------|----------|----------|----------|
| 1 | paciente | 1 | Existe | Seguimiento recuperado |
| 2 | paciente.demo | 7 | Existe | Seguimiento recuperado |
| 3 | paciente | 10 | Existe | Seguimiento recuperado |
| 4 | paciente.demo | 1 | Existe | Seguimiento mostrado |

##### Casos con un valor no válido

| Nº | Usuario | ID Seguimiento | Existencia | Resultado esperado |
|----|----------|----------|----------|----------|
| 5 | paciente | 0 | - | DATOS_INVALIDOS |
| 6 | paciente | -1 | - | DATOS_INVALIDOS |
| 7 | paciente | abc | - | ID inválido |
| 8 | paciente | "" | - | ID inválido |
| 9 | paciente | 999 | No existe | NO_ENCONTRADO |
| 10 | paciente | 1 | Error proveedor | SERVICIO_NO_DISPONIBLE |

##### Pruebas que implementan estos casos

| Casos | Prueba |
|---------|---------|
| 1-4 | `seguimientoExistente`, `seguimientoCorrecto`, `seguimiento`, `seguimientoExistenteIdMinimo` |
| 5 | `seguimientoIdCero` |
| 6 | `seguimientoIdNegativo` |
| 7 | `seguimientoIdInvalido` |
| 8 | `seguimientoIdVacio` |
| 9 | `seguimientoNoExiste` |
| 10 | `servicioNoDisponible` |

#### Autenticación HTTP
##### Casos con valores válidos

| Nº | Authorization | Token | Permiso | Resultado esperado |
|----|----------|----------|----------|----------|
| 1 | Basic válida | paciente.demo:demo | Permitido | HTTP 200 |
| 2 | Basic válida | paciente.demo:demo | Permitido | Seguimiento recuperado |

##### Casos con un valor no válido

| Nº | Authorization | Token | Permiso | Resultado esperado |
|----|----------|----------|----------|----------|
| 3 | Ausente | - | - | HTTP 401 |
| 4 | Basic #### | - | - | HTTP 401 |
| 5 | Basic válida | textoSinDosPuntos | - | HTTP 401 |
| 6 | Bearer token | - | - | HTTP 401 |
| 7 | Basic válida | paciente.demo:demo | Denegado | HTTP 403 |
| 8 | Basic válida | paciente.demo:demo | Autenticación incorrecta | HTTP 401 |

##### Pruebas que implementan estos casos

| Casos | Prueba |
|---------|---------|
| 1-2 | `misSeguimientos`, `seguimiento` |
| 3 | `sinAutenticacion` |
| 4 | `base64Invalido` |
| 5 | `credencialesSinSeparador` |
| 6 | `authorizationNoBasic` |
| 7 | `sinPermiso` |
| 8 | `autenticacionIncorrecta` |

#### Validación de identificadores
##### Casos pairwise

| Nº | Valor ID | Tipo entrada | Resultado esperado |
|----|----------|----------|----------|
| 1 | 1 | Positivo | true |
| 2 | 10 | Positivo con espacios | true |
| 3 | 0 | Límite inferior | false |
| 4 | -1 | Negativo | false |
| 5 | abc | No numérico | false |
| 6 | "" | Vacío | false |
| 7 | null | Nulo | false |

##### Pruebas que implementan estos casos

| Casos | Prueba |
|---------|---------|
| 1 | `validarIdPositivo` |
| 2 | `validarIdConEspacios` |
| 3 | `validarIdCero` |
| 4 | `validarIdNegativo` |
| 5 | `validarIdTexto` |
| 6 | `validarIdVacio` |
| 7 | `validarIdNull` |

### Diseño de casos de prueba

#### Cliente – SeguimientoPacienteGUITest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Construcción de la ventana | La interfaz se crea correctamente |
| 2 | Clase válida | Constructor por defecto | La interfaz se crea correctamente |
| 3 | Clase válida | Área de resultados inicializada | Área no editable |
| 4 | Clase válida | Creación de componentes gráficos | Todos los componentes existen |
| 5 | Clase válida | Mostrar respuesta correcta | Resultado mostrado en pantalla |
| 6 | Clase no válida | Mostrar respuesta de error | Mensaje de error mostrado |
| 7 | Clase no válida | Usuario vacío | Mensaje de credenciales obligatorias |
| 8 | Clase no válida | Contraseña vacía | Mensaje de credenciales obligatorias |
| 9 | Clase válida | Consultar mis seguimientos correctamente | Lista mostrada |
| 10 | Clase no válida | Error de comunicación al consultar seguimientos | Mensaje de error mostrado |
| 11 | Clase no válida | ID de seguimiento no numérico | Mensaje de validación mostrado |
| 12 | Valor límite | ID de seguimiento cero | Mensaje de validación mostrado |
| 13 | Clase no válida | ID de seguimiento negativo | Mensaje de validación mostrado |
| 14 | Valor límite | ID de seguimiento vacío | Mensaje de validación mostrado |
| 15 | Clase válida | Consultar seguimiento correctamente | Seguimiento mostrado |
| 16 | Clase no válida | Error de comunicación al consultar seguimiento | Mensaje de error mostrado |
| 17 | Clase válida | Ejecución del método main | Aplicación iniciada correctamente |

#### Cliente – SeguimientoPacienteHttpClientTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Consultar mis seguimientos | Petición GET correcta |
| 2 | Clase válida | Consultar seguimiento | Petición GET correcta |
| 3 | Clase válida | Constructor por defecto | Cliente creado correctamente |
| 4 | Clase válida | Constructor parametrizado | Cliente creado correctamente |
| 5 | Valor límite | Credenciales nulas | Gestión correcta |
| 6 | Conjetura de errores | Usuario con espacios | Operación correcta |
| 7 | Clase válida | Consulta con credenciales | Cabecera Authorization enviada |
| 8 | Clase válida | Consulta de seguimiento con credenciales | Cabecera Authorization enviada |
| 9 | Valor límite | Respuesta HTTP 200 | Operación correcta |
| 10 | Valor límite | Respuesta HTTP 299 | Operación correcta |
| 11 | Valor límite | Respuesta HTTP 300 | Operación incorrecta |
| 12 | Clase no válida | Respuesta HTTP 403 | Operación incorrecta |

#### Cliente – ValidacionesSeguimientoPacienteTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | ID positivo | true |
| 2 | Clase válida | ID positivo con espacios | true |
| 3 | Valor límite | ID cero | false |
| 4 | Clase no válida | ID negativo | false |
| 5 | Clase no válida | ID no numérico | false |
| 6 | Valor límite | ID vacío | false |
| 7 | Clase no válida | ID nulo | false |
| 8 | Clase válida | Texto válido | true |
| 9 | Clase válida | Texto con espacios | true |
| 10 | Clase no válida | Texto vacío | false |
| 11 | Clase no válida | Texto formado solo por espacios | false |
| 12 | Clase no válida | Texto nulo | false |

#### Servidor – ConsultaSeguimientoHttpServerTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Comprobar funcionamiento del servidor | HTTP 200 |
| 2 | Clase no válida | Ruta inexistente | HTTP 404 |
| 3 | Clase no válida | Petición sin autenticación | HTTP 401 |
| 4 | Clase no válida | Autenticación incorrecta | HTTP 401 |
| 5 | Clase no válida | Usuario sin permiso | HTTP 403 |
| 6 | Clase válida | Consultar mis seguimientos | HTTP 200 |
| 7 | Clase válida | Consultar seguimiento | HTTP 200 |
| 8 | Clase no válida | ID de seguimiento no numérico | HTTP 400 |
| 9 | Clase no válida | ID de seguimiento ausente | HTTP 400 |
| 10 | Clase no válida | Cabecera Basic con Base64 inválido | HTTP 401 |
| 11 | Clase no válida | Credenciales sin separador ':' | HTTP 401 |
| 12 | Clase no válida | Cabecera Authorization con esquema distinto de Basic | HTTP 401 |
| 13 | Clase no válida | Datos inválidos en el servicio | HTTP 400 |
| 14 | Clase no válida | Paciente sin vinculación | HTTP 403 |
| 15 | Clase no válida | Seguimiento no encontrado | HTTP 404 |
| 16 | Clase no válida | Servicio no disponible | HTTP 503 |
| 17 | Clase no válida | Error interno del servidor | HTTP 500 |
| 18 | Clase válida | Creación programática del servidor | Servidor creado |
| 19 | Clase no válida | Método HTTP incorrecto | HTTP 404 |
| 20 | Clase válida | Ejecución del método main | Servidor iniciado correctamente |
| 21 | Clase válida | Formatear seguimiento activo | Texto generado correctamente |
| 22 | Clase válida | Formatear lista vacía | Mensaje de ausencia de seguimientos |
| 23 | Valor límite | Formatear periodicidad singular | Texto generado correctamente |
| 24 | Clase válida | Formatear periodicidad plural | Texto generado correctamente |
| 25 | Clase válida | Próxima revisión disponible | Información mostrada |
| 26 | Clase válida | Seguimiento sin próxima revisión | Información mostrada |
| 27 | Clase válida | Revisión con fecha pasada | Información mostrada |
| 28 | Clase válida | Solicitud registrada | Información mostrada |
| 29 | Clase válida | Solicitud pendiente | Información mostrada |

#### Servidor – SeguimientoPacienteServiceImplTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase no válida | Constructor con proveedor nulo | IllegalArgumentException |
| 2 | Clase no válida | Constructor con vínculo nulo | IllegalArgumentException |
| 3 | Clase no válida | Paciente sin vínculo | SIN_PACIENTE |
| 4 | Clase no válida | ID de paciente no numérico | SIN_PACIENTE |
| 5 | Valor límite | ID de paciente cero | SIN_PACIENTE |
| 6 | Clase válida | Paciente sin seguimientos | Lista vacía |
| 7 | Clase válida | Recuperación de seguimientos | Lista recuperada |
| 8 | Clase válida | Filtrado de seguimientos por paciente | Lista filtrada |
| 9 | Clase válida | Ordenación de seguimientos | Lista ordenada |
| 10 | Clase no válida | Servicio de seguimiento no disponible | SERVICIO_NO_DISPONIBLE |
| 11 | Clase válida | Consulta de seguimiento existente | Seguimiento recuperado |
| 12 | Valor límite | Consulta de seguimiento con ID mínimo válido | Seguimiento recuperado |
| 13 | Clase no válida | Consulta de seguimiento inexistente | NO_ENCONTRADO |
| 14 | Valor límite | Consulta de seguimiento con ID cero | DATOS_INVALIDOS |
| 15 | Clase no válida | Consulta de seguimiento con ID negativo | DATOS_INVALIDOS |

#### Servidor – ProveedorSeguimientosEnMemoriaTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Lista inicialmente vacía | Lista vacía |
| 2 | Clase válida | Añadir seguimiento | Seguimiento almacenado |
| 3 | Clase válida | Filtrar por paciente | Seguimientos correctos |
| 4 | Clase válida | Paciente sin seguimientos | Lista vacía |

#### Servidor – ProveedorSeguimientosHttpTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Constructor por defecto | Objeto creado |
| 2 | Clase válida | Constructor parametrizado | Objeto creado |
| 3 | Clase válida | Recuperar seguimientos correctamente | Lista recuperada |
| 4 | Clase válida | Lectura de texto vacío | Lista vacía |
| 5 | Clase válida | Lectura de un seguimiento | Seguimiento recuperado |
| 6 | Clase válida | Lectura de varios seguimientos | Seguimientos recuperados |
| 7 | Clase válida | Revisión con solicitud registrada | Solicitud registrada |
| 8 | Clase válida | Revisión pendiente | Solicitud no registrada |
| 9 | Clase no válida | Fecha inválida | IllegalStateException |
| 10 | Clase no válida | Periodicidad desconocida | Periodicidad 0 |
| 11 | Clase no válida | Respuesta HTTP 404 | IllegalStateException |
| 12 | Clase no válida | Respuesta HTTP 500 | IllegalStateException |
| 13 | Clase no válida | Servidor no disponible | IllegalStateException |
| 14 | Clase válida | Revisión registrada | true |
| 15 | Clase válida | Revisión no registrada | false |

#### Servidor – SeguimientoPacienteTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Seguimiento activo | true |
| 2 | Clase válida | Seguimiento finalizado | false |
| 3 | Clase no válida | Seguimiento sin revisiones | false |
| 4 | Valor límite | Revisión prevista para hoy | true |
| 5 | Clase válida | Próxima revisión disponible | Optional presente |
| 6 | Clase válida | Sin próxima revisión | Optional vacío |
| 7 | Valor límite | Próxima revisión hoy | Optional presente |
| 8 | Clase válida | Lista de revisiones inmutable | UnsupportedOperationException |

#### Servidor – RevisionPacienteTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Solicitud registrada | true |
| 2 | Clase válida | Solicitud no registrada | false |

#### Servidor – SeguimientoPacienteExceptionTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | DATOS_INVALIDOS | Código recuperado correctamente |
| 2 | Clase válida | SIN_PACIENTE | Código recuperado correctamente |
| 3 | Clase válida | NO_ENCONTRADO | Código recuperado correctamente |
| 4 | Clase válida | SERVICIO_NO_DISPONIBLE | Código recuperado correctamente |

### Resultados de las pruebas (JUnit)

#### Cliente
Se ejecutaron un total de 41 pruebas unitarias sobre las clases del cliente, obteniéndose 0 fallos, 0 errores y 0 pruebas omitidas. Los resultados verifican el correcto funcionamiento de la interfaz de consulta de seguimiento de pacientes, la comunicación con los servicios HTTP y la validación de los datos introducidos por el usuario.

Clase de prueba | Tests ejecutados
-- | --
SeguimientoPacienteGUITest | 17
SeguimientoPacienteHttpClientTest | 12
ValidacionesSeguimientoPacienteTest | 12
Total | 41

<img width="1440" height="197" alt="image" src="https://github.com/user-attachments/assets/2c5de0f3-e284-4fa8-a215-409d89e86440" />
<img width="1440" height="242" alt="image" src="https://github.com/user-attachments/assets/984ce7ae-4fb8-4cad-8593-4ee8461fa7f6" />

#### Servidor
Se ejecutaron un total de 77 pruebas unitarias sobre las clases del servidor, obteniéndose 0 fallos, 0 errores y 0 pruebas omitidas. Los resultados confirman el correcto funcionamiento de la lógica de negocio relacionada con el seguimiento de pacientes, así como de los servicios HTTP encargados de proporcionar dicha información.

Clase de prueba | Tests ejecutados
-- | --
ConsultaSeguimientoHttpServerTest | 29
ProveedorSeguimientosEnMemoriaTest | 4
ProveedorSeguimientosHttpTest | 15
RevisionPacienteTest | 2
SeguimientoPacienteExceptionTest | 4
SeguimientoPacienteServiceImplTest | 15
SeguimientoPacienteTest | 8
Total | 77

<img width="1438" height="450" alt="image" src="https://github.com/user-attachments/assets/221ef690-f8e2-4769-b81e-c40b4faadb01" />
<img width="1447" height="381" alt="image" src="https://github.com/user-attachments/assets/9021a4ea-10fb-4275-88ca-6da8869936a5" />

---

## 📊 Resumen de la Iteración 17

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Miriam y Yasmine | [X] | Análisis textual |
| Análisis | Miriam y Yasmine | [x] | Diagramas de análisis |
| Diseño | Miriam y Yasmine | [x] | Diagramas de diseño y secuencia |
| Implementación | Yasmine | [X] | Cliente y servidor HTTP |
| Pruebas | Miriam | [X] | Pruebas JUnit y de acceso no autorizado |

**⏱️ Horas previstas:** 12 h. **💰 Coste previsto:** 300 €. **📅 Inicio:** 10/12. **📅 Fin previsto:** 11/12. **📅 Fin real:** 05/12 (adelantada; código integrado el 04/12, PR #104, y pruebas el 05/12, PR #114). **🏷️ Versión del módulo:** 1.16.0.
**⏱️ Horas reales:** 10 h. **🔗 Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).
