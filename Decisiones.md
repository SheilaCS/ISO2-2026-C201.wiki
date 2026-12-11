# 🧭 Decisiones del proyecto

Esta página resume las decisiones de requisitos, análisis, diseño, arquitectura, pruebas y gestión de la configuración que hemos tomado a lo largo del proyecto. El detalle completo de cada decisión, con su justificación y su trazabilidad, está en el registro de decisiones del repositorio:

> 📄 **Registro completo:** [DECISIONS.md](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/DECISIONS.md)

Cada decisión se acuerda en las reuniones del equipo, se registra en `DECISIONS.md` mediante una pull request revisada y, cuando afecta a la planificación o a una versión, se recoge también en el [acta](Actas-de-Reuniones) correspondiente.

---

## ℹ️ Índice

1. [Decisiones generales](#-decisiones-generales)
2. [Servidores, puertos y control de acceso](#-servidores-puertos-y-control-de-acceso)
3. [Decisiones por iteración](#-decisiones-por-iteración)
4. [Correcciones de iteraciones](#-correcciones-de-iteraciones)
5. [Gestión de la configuración y liberaciones](#-gestión-de-la-configuración-y-liberaciones)
6. [Limitaciones conocidas](#-limitaciones-conocidas)
7. [Enlace al registro completo](#-enlace-al-registro-completo)

---

## 🏗️ Decisiones generales

### Estructura del proyecto

**Decisión:** utilizar un único repositorio con un proyecto **Maven multimódulo**: un POM padre y tres módulos, `comun` (las clases que comparten el cliente y el servidor), `servidor` y `cliente` (D-001). Cada caso de uso se implementa en un paquete con su nombre, tanto en el servidor como en el cliente (por ejemplo, `com.sescam.radiodiagnostico.citas`).

El módulo `comun` se añadió el 09/12/2026, tras la revisión de la profesora (PR #128). Desde entonces el cliente ya no depende del servidor, salvo en el ámbito de pruebas.

**Justificación:** el enunciado exige una arquitectura cliente-servidor y Maven multimódulo. Un paquete por caso de uso permite que los tres grupos trabajen en paralelo sin interferir.

### Arquitectura cliente-servidor

**Decisión:** cada caso de uso tiene su propio servidor HTTP, basado en `com.sun.net.httpserver`, que escucha en `127.0.0.1` en un puerto propio configurable mediante una propiedad (`citas.puerto`, `solicitudes.puerto`, etc.). El cliente es una aplicación **Java Swing** que se comunica con el servidor mediante `java.net.http.HttpClient`, con formularios codificados en UTF-8. El cliente solo conoce al servidor a través de HTTP; lo que comparten (por ejemplo, `Rol`, `Sesion` y `Permiso`) está en el módulo `comun`.

**Justificación:** seguir la arquitectura cliente-servidor del proyecto sin añadir dependencias externas, y poder probar cada parte por separado con un servidor o un cliente simulado.

### Estructura de cada caso de uso

**Decisión:** todos los casos de uso siguen la misma estructura:

| Capa | Servidor | Cliente |
|---|---|---|
| Contrato | Interfaz `I...Service` | — |
| Lógica de negocio | `...ServiceImpl` | `Validaciones...` |
| Comunicación | `...HttpServer` o `...HttpHandler` | `...HttpClient` |
| Presentación | — | `...GUI` (Swing) |

Las dependencias se reciben por el **constructor**, de modo que en las pruebas se pueden sustituir por dobles. Las pantallas tienen un constructor que recibe el cliente HTTP, y `mostrarError(String)` es `protected` para poder probarlas.

**Justificación:** separar responsabilidades, programar contra interfaces y mantener una pauta común que facilita la revisión entre grupos. Es el principio del enunciado: "el ingeniero diseña las interfaces; la IA implementa los contratos".

### Almacenamiento

**Decisión:** los datos se guardan **en memoria** (mapas y listas), sin base de datos. Cuando un caso de uso lo necesita, el almacenamiento se separa en un repositorio con su interfaz (por ejemplo, `RepositorioPacientes` y `RepositorioPacientesEnMemoria`).

**Justificación:** mantener el alcance del proyecto en esta fase. Al acceder a través de interfaces, el almacenamiento se podrá sustituir por uno persistente sin cambiar la lógica de negocio.

### Integración entre casos de uso

**Decisión:** un caso de uso **no accede directamente a la lógica de otro**. Cuando necesita sus datos, utiliza una interfaz "proveedor" cuya implementación consulta por HTTP el servidor del otro caso de uso (por ejemplo, `ProveedorCitasHttp`, `ProveedorHistorialRealizacion` o `FuentesEstadoHttp`). Si un servidor del que depende no está disponible, responde 503.

Cuando es imprescindible ampliar otro módulo, se hace de forma compatible: se añaden métodos nuevos (métodos `default` en la interfaz) sin cambiar los existentes, como en la ampliación del módulo de citas en el CDU9.

**Justificación:** reducir el acoplamiento, cumplir el criterio de integración por interfaz del plan de calidad y el requisito RNF-MAN-07 (añadir casos de uso sin modificar los existentes), y poder probar cada servicio con un proveedor simulado.

### Seguridad y control de acceso

**Decisión:**

- **Autenticación:** se utiliza un servicio de autenticación de demostración (CDU1) con cuatro usuarios y roles predefinidos (`PACIENTE`, `MEDICO`, `ADMINISTRATIVO` y `ADMINISTRADOR`), a la espera de la integración con el SSO corporativo (RF20). Los servidores reciben las credenciales mediante **HTTP Basic**. Desde el 09/12/2026, la pantalla de inicio de sesión consulta al servidor de autenticación por HTTP (puerto 8101).
- **Autorización:** desde la Iteración 10, los servidores comprueban un **permiso** del CDU10 (por ejemplo, `SOLICITAR_PRUEBAS` o `CONSULTAR_AUDITORIA`) en lugar de un rol fijo, para que el control de acceso sea configurable.
- **Datos del usuario:** el usuario de cada operación es siempre el **usuario autenticado**, nunca un dato enviado por el cliente.
- **Respuestas:** se devuelven códigos HTTP coherentes: 400 (datos incorrectos), 401 (credenciales inválidas), 403 (sin permiso), 404 (no existe), 409 (regla de negocio incumplida) y 503 (dependencia no disponible).
- **Contraseñas:** se limpian de memoria tras utilizarlas.
- **Cuenta de servicio:** cuando un servidor llama a otro (por ejemplo, la lista de espera al servidor de citas), lo hace con una cuenta de servicio. Por defecto es `administrativo.demo` y se puede cambiar con las propiedades `servicio.usuario` y `servicio.clave`.
- **Mis citas:** el paciente solo accede a las citas del paciente vinculado a su usuario (`historial.vinculos`; por defecto, `paciente.demo` → paciente 1). Si pide otro, el servidor responde 403.

**Justificación:** garantizar la confidencialidad y la integridad de los datos clínicos (RNF-SEG-02, RNF-SEG-04 y RNF-SEG-05). Un cliente manipulado no debe poder saltarse las restricciones, por lo que el control real reside siempre en el servidor.

### Pruebas

**Decisión:**

- **Organización:** las pruebas se escriben con **JUnit Jupiter** en `src/test/java`, en el mismo paquete que la clase probada, con `@DisplayName` en español y la estructura preparar, ejecutar y comprobar.
- **Diseño:** los casos se diseñan con **clases de equivalencia, valores límite y conjetura de errores**. En las operaciones principales de varias iteraciones, los valores válidos se combinan además con **pairwise**, y cada valor no válido se prueba por separado. La tabla de casos de cada iteración está en su página de la wiki.
- **Servidores y clientes:** los servidores HTTP se prueban arrancándolos en un puerto libre con peticiones reales, y los clientes y las pantallas con servidores o clientes simulados.
- **Acceso no autorizado:** los casos de uso con datos clínicos incluyen pruebas de acceso no autorizado por rol.
- **Cobertura:** se mide con **JaCoCo**, con un umbral mínimo del 75 %.
- **Integración continua:** **GitHub Actions** ejecuta `mvn clean verify` en cada pull request. Las pruebas de las pantallas se ejecutan con `xvfb-run`.
- **Independencia:** quien implementa una parte no la prueba.

**Justificación:** cumplir el plan de calidad y asegurar que cada caso de uso se verifica de forma independiente.

### Uso de la inteligencia artificial

**Decisión:** utilizar agentes de IA como apoyo en la implementación, la redacción de documentación y la obtención de diagramas, **siempre con revisión humana**. Todo el código generado se revisa, se ejecuta y se prueba antes de integrarlo, y en cada pull request se indica qué ha hecho la IA y qué ha revisado el equipo.

**Justificación:** la planificación estima una reducción del 30 % en el esfuerzo de implementación, pero la responsabilidad del resultado es del equipo. El uso de Copilot en la estructura inicial queda registrado en D-001.

### Diagramas

**Decisión:** realizar los diagramas en **Visual Paradigm**. Las clases de diseño se obtienen mediante **ingeniería inversa** del código. En las iteraciones corregidas, los diagramas se generan en PlantUML y se importan en Visual Paradigm.

**Justificación:** mantener la correspondencia entre los diagramas y el código implementado.

---

## 🔌 Servidores, puertos y control de acceso

Estado de cada servidor en `develop`:

| CDU | Caso de uso | Puerto | Control de acceso |
|---|---|---|---|
| CDU1 | Iniciar sesión | 8101 | Servicio de autenticación utilizado por el resto de servidores. `LoginGUI` lo consulta por HTTP (`POST /autenticacion/login`, HTTP Basic) |
| CDU2 | Solicitar prueba diagnóstica | 8083 | Permiso `SOLICITAR_PRUEBAS` |
| CDU3 | Gestionar citas | 8080 | Rol `ADMINISTRATIVO` (acceso completo). `MEDICO` solo consulta |
| CDU4 | Gestión de pacientes | 8092 | Rol `ADMINISTRATIVO` |
| CDU5 | Configurar parámetros | 8084 | Guardar: permiso `CONFIGURAR_PARAMETROS`. Consultar: cualquier usuario autenticado |
| CDU6 | Gestionar agendas | 8081 | Rol `ADMINISTRATIVO` (acceso completo). `MEDICO` solo consulta |
| CDU7 | Registrar realización e incidencias | 8086 | Rol `MEDICO` |
| CDU8 | Informes e imágenes | 8085 | Permiso `REGISTRAR_REALIZACION` |
| CDU9 | Gestionar mis citas | 8082 | Rol `PACIENTE`, solo sobre su propio paciente vinculado. `MEDICO` solo consulta |
| CDU10 | Roles y permisos | 8091 | Permiso `GESTIONAR_ROLES` |
| CDU11 | Auditoría | 8087 | Consultar: permiso `CONSULTAR_AUDITORIA`. Registrar: cualquier usuario autenticado |
| CDU12 | Historial de pruebas | 8088 | `MEDICO`, o `PACIENTE` solo para su propio historial |
| CDU13 | Notificaciones y recordatorios | 8094 | Según el rol del usuario autenticado (`PACIENTE` o `MEDICO`) |
| CDU14 | Estado de solicitudes y agendas | 8093 | Permiso `SOLICITAR_PRUEBAS` |
| CDU15 | Listas de espera y huecos | 8089 | Rol `ADMINISTRATIVO` |
| CDU16 | Prescribir seguimientos periódicos | 8095 | Permiso `SOLICITAR_PRUEBAS` |
| CDU17 | Consultar seguimiento (paciente) | 8096 | Permiso `CONSULTAR_HISTORIAL`, solo sobre los seguimientos del paciente vinculado |
| CDU18 | Incidencias y encuestas | 8090 | Rol `PACIENTE`, solo sobre sus propias citas |
| CDU19 | Estadísticas del médico | 8098 | Permiso `SOLICITAR_PRUEBAS` |
| CDU20 | Informes operativos | 8097 | Permiso `GESTIONAR_AGENDAS` |
| CDU21 | Estadísticas globales | 8099 | Rol `ADMINISTRADOR` |
| CDU22 | Configurar integraciones | 8100 | Rol `ADMINISTRADOR` y permiso `CONFIGURAR_PARAMETROS` |

Los puertos se cambiaron durante el proyecto para evitar conflictos: el de pacientes pasó de 8084 a 8087 (PR #66) y después a 8092 (PR #80), porque coincidía primero con parámetros y después con auditoría. El de estadísticas del médico (CDU19) se integró con el 8096, que ya usaba el CDU17, y pasó al 8098. El siguiente puerto libre es el 8102.

---

## 📋 Decisiones por iteración

| It. | Caso de uso | Requisito | Decisiones principales |
|---|---|---|---|
| 1 | CDU1 · Iniciar sesión | RF01 | Autenticación de demostración con cuatro roles predefinidos. Respuesta `Optional<Sesion>`. Limpieza de contraseñas. Eliminación del simulador del cliente. Desde el 09/12/2026, el inicio de sesión se hace por HTTP (puerto 8101). |
| 2 | CDU2 · Solicitar prueba diagnóstica | RF06 | Solicitud con indicación clínica, justificación y prioridad (`URGENTE`, `PREFERENTE`, `ORDINARIO`), guardada en memoria. Médico autenticado y permiso `SOLICITAR_PRUEBAS`. |
| 3 | CDU3 · Gestionar citas | RF13 | Sin dos citas `PROGRAMADA` en la misma fecha y hora. Una cita cancelada libera su horario. Fechas posteriores al momento actual. Validación en cliente y servidor. |
| 4 | CDU4 · Gestión de pacientes | RF12 | CIP único e inmutable. Baja lógica definitiva. UUID como identificador. Operaciones reservadas al rol `ADMINISTRATIVO`. |
| 5 | CDU5 · Configurar parámetros | RF17 | Parámetros agrupados en cinco categorías (tipos de prueba, protocolos, horarios, políticas de citación y prioridades). Permiso `CONFIGURAR_PARAMETROS` para modificar. |
| 6 | CDU6 · Gestionar agendas | RF14 | Sin horarios solapados para un mismo médico. El médico se identifica con un número. |
| 7 | CDU7 · Registrar realización e incidencias | RF10 | Estado `REALIZADA` o `REALIZADA_CON_INCIDENCIA`. Comprobación de la cita en el servidor de citas. Reservado al rol `MEDICO`. |
| 8 | CDU8 · Informes e imágenes | RF09 | Informe de una prueba realizada a un paciente, firmado por el médico autenticado. Imágenes como referencias (DICOM) a la espera del RF20. |
| 9 | CDU9 · Gestionar mis citas | RF02 | Acceso a las citas mediante `ICitasPacienteProveedor`. Ampliación compatible del módulo de citas. |
| 10 | CDU10 · Roles y permisos | RF18 | Permisos configurables (enum `Permiso`). Siempre debe quedar al menos un administrador con `GESTIONAR_ROLES`. |
| 11 | CDU11 · Auditoría | RF19 | Registro de la fecha, el usuario, el rol, la acción y los detalles. Consulta con el permiso `CONSULTAR_AUDITORIA`. También se registran los accesos denegados. |
| 12 | CDU12 · Historial de pruebas | RF04 | Consulta en directo a realizaciones y citas, sin datos propios. Cuenta de servicio para el servidor de realizaciones. El paciente solo ve su historial. |
| 13 | CDU13 · Notificaciones y recordatorios | RF03 | Consulta los servidores existentes sin duplicar sus datos (`IntegracionNotificaciones`). Notificaciones según el rol del usuario. |
| 14 | CDU14 · Estado de solicitudes y agendas | RF08 | Estado `PENDIENTE_DE_CITA`, `CITADA` o `REALIZADA`, calculado consultando solicitudes, citas y realizaciones sin modificarlos. |
| 15 | CDU15 · Listas de espera y huecos | RF15 | Acceso a los datos mediante tres interfaces. Asignación real de citas y huecos simulados en memoria. Reservado al rol `ADMINISTRATIVO`. |
| 16 | CDU16 · Prescribir seguimientos periódicos | RF07 | Una solicitud en el CDU2 por cada revisión, creada mediante `IGeneradorSolicitudes`. Si el CDU2 falla, el seguimiento se guarda y las revisiones quedan pendientes de generar. Permiso `SOLICITAR_PRUEBAS`. |
| 17 | CDU17 · Consultar seguimiento (paciente) | RF22 | Consulta en directo al CDU16 con una cuenta de servicio. El paciente se obtiene del usuario autenticado y solo ve sus seguimientos. Permiso `CONSULTAR_HISTORIAL`. |
| 18 | CDU18 · Incidencias y encuestas | RF05 | Una encuesta por cita, solo de pruebas realizadas, con puntuación de 1 a 5. El paciente solo opera sobre sus citas. |
| 19 | CDU19 · Estadísticas del médico | RF11 | Recursos, tiempos y adherencia de las solicitudes del médico autenticado. Nueva operación `GET /solicitudes/mias` en el CDU2. Permiso `SOLICITAR_PRUEBAS`. |
| 20 | CDU20 · Informes operativos | RF16 | Ocupación de agendas, tiempos de espera y cancelaciones, consultando citas, agendas y lista de espera sin modificarlos. Permiso `GESTIONAR_AGENDAS`. |
| 21 | CDU21 · Estadísticas globales | RF21 | Informe global en cinco apartados, sin almacenamiento propio ni datos clínicos. Solo rol `ADMINISTRADOR`. Amplía las iteraciones 2, 7, 15, 19 y 20 con consultas de lectura. |
| 22 | CDU22 · Configurar integraciones | RF20 | Configuración y comprobación HTTP de `SSO`, `HCE`, `ADMISION` y `RIS_PACS`. Rol `ADMINISTRADOR` y permiso `CONFIGURAR_PARAMETROS`. No implementa autenticación corporativa ni intercambios funcionales. |

---

## 🔧 Correcciones de iteraciones

Durante la revisión del proyecto frente al enunciado y a la página [Requisitos y casos de uso](Requisitos-y-casos-de-uso) se detectaron errores en cuatro iteraciones, que se corrigieron antes de la liberación de la v1.0.0:

| It. | Problema detectado | Corrección | PR |
|---|---|---|---|
| 2 | La solicitud no tenía indicación clínica ni justificación, no se guardaba y aceptaba un paciente vacío. | Se añaden los datos que exige el RF06, se guardan las solicitudes y se controla el acceso con el CDU1 y el CDU10. | #57 → #82 |
| 5 | Cualquier usuario podía cambiar la configuración y el servidor respondía "guardado" aunque no guardara nada. | Parámetros por categorías del RF17, errores HTTP reales y permiso `CONFIGURAR_PARAMETROS`. | #60 → #83 |
| 8 | Implementaba informes de mantenimiento de equipos, que no corresponden a ningún requisito, con roles inexistentes enviados por el cliente. | Se rehace como RF09: informes e imágenes de pacientes creados por el médico. | #61 → #84, #87 |
| 11 | Se había asociado al RF18 y duplicaba la gestión de roles y permisos con reglas propias. El rol lo enviaba el cliente. | Se asocia al RF19 (auditoría) y utiliza los roles y permisos del CDU10. | #72 → #81 |

**Justificación:** cada caso de uso debe implementar el requisito que le corresponde, con su actor y sus dependencias, y el control de acceso no puede depender de datos enviados por el cliente.

---

### Correcciones posteriores a la v1.0.0

Con la v1.0.0 ya liberada se corrigieron estos puntos:

| Problema detectado | Corrección | PR |
|---|---|---|
| Citas (CDU3), agendas (CDU6) y Mis citas (CDU9) no comprobaban la sesión (hallazgos H-01 y H-02). | Autenticación HTTP Basic y control por rol en los tres servidores, cuenta de servicio entre servidores y campos de usuario y contraseña en las tres pantallas. | #120 |
| La lista de espera (CDU15) arrancaba siempre vacía. | Datos de demostración opcionales con `-Dlistaespera.demo=true`; las solicitudes nuevas se ven junto a ellos. | #119 |
| El servidor de notificaciones (CDU13) dependía de una clase concreta, sin interfaz. | Se añade `INotificacionesService` y la clase pasa a llamarse `NotificacionesServiceImpl`, sin cambiar la lógica. | #118 |
| El cliente dependía del módulo `servidor` y `LoginGUI` llamaba al servicio de autenticación dentro del mismo proceso (revisión de la profesora, 09/12/2026). | Nuevo módulo `comun` con las clases compartidas e inicio de sesión por HTTP (`AutenticacionHttpHandler`, puerto 8101, y `ServicioAutenticacionHttp`). | #128 |

**Justificación:** el control de acceso real reside en el servidor, la demostración necesita datos de ejemplo sin perder los que se añadan después, y el cliente solo debe conocer al servidor a través de HTTP. El detalle consta en `DECISIONS.md`.

## 🏷️ Gestión de la configuración y liberaciones

**Decisión:**

- **Ramas:** se sigue **Git Flow**: `main` y `develop` protegidas, ramas `feature/cduXX-nombre` para cada caso de uso, `bugfix/...` para corregir lo que ya está en `develop`, `docs/...` para la documentación, `release/X.Y.Z` para preparar las entregas y `hotfix/...` solo para corregir una versión ya publicada, creada desde `main`. Los cambios se hacen en ramas con estos nombres, no en las ramas `patch` que crea la web de GitHub. Todo cambio se integra mediante una **pull request revisada** por alguien que no lo ha desarrollado, y no se fusiona si la construcción falla.
- **Versiones:** se sigue **Semantic Versioning**. El **POM padre** es la versión del producto y solo cambia en las liberaciones. Los módulos `servidor` y `cliente` (y `comun`, desde su creación) empiezan en `1.0.0` con el primer caso de uso y **suben una versión menor por cada caso de uso integrado**, según el plan de versiones del trabajo teórico (apartado 4.5.3 y Tabla 32). Durante el desarrollo se usa el sufijo `-SNAPSHOT`.
- **Liberación v1.0.0:** se publicó el **30/11/2026** mediante la rama `release/1.0.0`, la PR #92 a `main` y la etiqueta `v1.0.0`, con el POM padre en `1.0.0` y los módulos en `1.14.0`. Salió con 4 días de retraso sobre la fecha prevista (26/11) por las actividades del plan de calidad.
- **Casos de uso adelantados:** los CDU10 a CDU15 y el CDU18, previstos para las versiones 1.1.0 y 1.2.0, ya estaban terminados y aprobados, por lo que se incluyeron en la v1.0.0, que contiene 16 casos de uso.
- **Línea base v0.1.0:** no se etiquetó, porque la iteración 0 no produce software liberable.
- **Versión de Java:** se mantiene **Java 17**, que es la que usan el POM y la integración continua, aunque el plan de calidad mencionaba Java 21.
- **Siguiente versión:** tras la liberación, `develop` trabaja en `1.1.0-SNAPSHOT` (POM padre) y `1.15.0-SNAPSHOT` (módulos).
- **Liberación v1.1.0:** se publicó el **11/12/2026**, mediante la rama `release/1.1.0`, la PR #141, con los CDU16, CDU17 y CDU19 a CDU22 y el módulo `comun`. Se prepara en la rama `release/1.1.0`, con el POM padre en `1.1.0` y los módulos `comun`, `servidor` y `cliente` en `1.21.0`, se integra en `main` mediante pull request y se publica con la etiqueta `v1.1.0` y una GitHub Release con los tres archivos `.jar`. Después se fusiona `main` en `develop`.
- **Siguiente versión:** develop trabaja en 1.1.1-SNAPSHOT (POM padre) y 1.21.1-SNAPSHOT (módulos)

El detalle está en las páginas [Gestión de configuración](Gestión-de-configuración), [Liberaciones](Liberaciones) y [Planificación](Planificación).

---

## ⚠️ Limitaciones conocidas

| Limitación | Motivo | Se abordará en |
|---|---|---|
| Los datos se pierden al reiniciar los servidores. | No se utiliza base de datos en esta fase. | Versión posterior |
| Los servidores de citas (CDU3), agendas (CDU6) y Mis citas (CDU9) comprueban el rol, no los permisos configurables del CDU10. Las llamadas entre servidores usan una cuenta de servicio con credenciales por defecto en el código. | Se priorizó cerrar el acceso sin sesión antes de la entrega. | Versión posterior, con el CDU10 y el SSO (RF20) |
| Cada servidor utiliza su propia copia en memoria de los roles y permisos. Los cambios hechos en la pantalla del CDU10 no se reflejan en los demás. | Conectar todos los servidores con la gestión de roles afectaría a todos los casos de uso integrados. | Versión posterior |
| No se comprueba que los pacientes, las pruebas y los tipos de prueba existan en sus módulos de origen. | Conectar los servidores entre sí afectaría a casos de uso ya integrados. | Versión posterior |
| Las listas de espera (CDU15) utilizan solicitudes pendientes y huecos simulados en memoria, con datos de demostración opcionales (`-Dlistaespera.demo=true`). | Los módulos de origen no exponían esos datos cuando se desarrolló. | Sustituyendo el proveedor simulado |

---

## 🔗 Enlace al registro completo

Todas las decisiones, con su contexto, su justificación y los enlaces a los issues, las pull requests y las páginas de cada iteración, están en el registro de decisiones del repositorio:

> 📄 **[DECISIONS.md](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/DECISIONS.md)**

La aprobación y la integración de cada cambio se acreditan mediante el historial de su pull request.