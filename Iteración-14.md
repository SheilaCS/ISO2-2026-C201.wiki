# 🔁 Iteración 14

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


---

## 📊 Resumen de la Iteración 14

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Miriam y Yasmine | Realizado | Análisis textual |
| Análisis | Miriam y Yasmine | [Pendiente] | Diagramas de análisis |
| Diseño | Miriam y Yasmine | [Pendiente] | Diagramas de diseño y secuencia |
| Implementación | Yasmine | Implementada | Cliente y servidor HTTP |
| Pruebas | Miriam | [Pendiente] | Pruebas JUnit |

**⏱️ Horas previstas:** 22 h (requisitos 2, análisis 3, diseño 5, implementación 7, pruebas 5). **💰 Coste previsto:** 550 €. **📅 Duración prevista:** 5 días laborables.
**⏱️ Horas reales:** 23h. **📅 Duración real:** 23h. **🔗 Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).
