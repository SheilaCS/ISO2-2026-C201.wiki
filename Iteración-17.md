# 🔁 Iteración 17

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


---

## 📊 Resumen de la Iteración 17

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Miriam y Yasmine | Realizado | Análisis textual |
| Análisis | Miriam y Yasmine | [Pendiente] | Diagramas de análisis |
| Diseño | Miriam y Yasmine | [Pendiente] | Diagramas de diseño y secuencia |
| Implementación | Yasmine | Implementada | Cliente y servidor HTTP |
| Pruebas | Miriam | [Pendiente] | Pruebas JUnit y de acceso no autorizado |

**⏱️ Horas previstas:** 12 h. **💰 Coste previsto:** 300 €. **📅 Inicio:** 10/12. **📅 Fin previsto:** 11/12. **📅 Fin real:** [dd/mm] (adelantada; implementada el 03/12). **🏷️ Versión del módulo:** 1.16.0.
**⏱️ Horas reales:** [X] h. **🔗 Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).
