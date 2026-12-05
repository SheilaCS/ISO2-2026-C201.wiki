# 🔁 Iteración 20

## 📌 ¿Qué se ha realizado en la iteración 20?

El requisito funcional RF16 se realiza mediante el caso de uso CDU20 – Generar informes operativos, desarrollado por la pareja B (Miriam Gómez y Yasmine Hamzat). Tiene parte de servidor y parte de cliente, y ambas se han implementado en esta iteración.

RF16: Generar informes operativos (ocupación, esperas, cancelaciones). Actor: personal administrativo. Forma parte de la fase de Construcción y permite al personal administrativo obtener, para un periodo, la ocupación de las agendas de los médicos, los tiempos de espera de las solicitudes que todavía no tienen cita y las cancelaciones de las citas.

Implementación: el servidor expone la interfaz `IInformesOperativosService`, implementada por `InformesOperativosServiceImpl`, y recibe las peticiones por HTTP a través de `InformesOperativosHttpServer`. El cliente es una ventana Swing (`InformesOperativosGUI`) que utiliza `InformesOperativosHttpClient`. El servidor no guarda datos propios: cada informe se calcula en directo con los datos de otros servidores.

Dependencias: según la página [Requisitos y casos de uso](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Requisitos-y-casos-de-uso), el RF16 depende del RF13 (Iteración 3, CDU3), Gestionar citas, del RF14 (Iteración 6, CDU6), Gestionar agendas, y del RF15 (Iteración 15, CDU15), Listas de espera y huecos. Los tres ya están integrados. Los datos se obtienen mediante la interfaz `IFuentesOperativas`, implementada por `FuentesOperativasHttp`, que se comunica con esos servidores sin modificarlos. El administrativo se identifica con el inicio de sesión (RF01, CDU1) y su acceso se controla con el permiso `GESTIONAR_AGENDAS` (RF18, CDU10). A su vez, la Iteración 21 (RF21, CDU21), Estadísticas globales, depende de esta iteración.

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

<img width="1198" height="477" alt="image" src="https://github.com/user-attachments/assets/9c22f269-444c-4619-905c-8a55beaf250b" />

## Análisis

👤 **Realizado por:** Miriam Gómez y Yasmine Hamzat

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor

<img width="657" height="533" alt="image" src="https://github.com/user-attachments/assets/b603701c-1255-4c33-a655-1dbbc754dedb" />

#### Aplicación Cliente

<img width="523" height="223" alt="image" src="https://github.com/user-attachments/assets/5de2d53c-b748-4527-b32f-bb3d6d28ae27" />

## Diseño

👤 **Realizado por:** Miriam Gómez y Yasmine Hamzat

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor

<img width="1089" height="519" alt="image" src="https://github.com/user-attachments/assets/e4fbbb40-316d-4417-ad24-b92f8befe372" />

#### Aplicación Cliente

<img width="1009" height="399" alt="image" src="https://github.com/user-attachments/assets/42267ddb-8e06-4e2c-a87b-5c64815de64e" />

### Vista dinámica – Diagrama de secuencia de diseño

#### Aplicación Servidor

<img width="631" height="332" alt="image" src="https://github.com/user-attachments/assets/4b175ea6-ccd8-4017-958a-cfc6cd0e2d11" />

#### Aplicación Cliente

<img width="893" height="412" alt="image" src="https://github.com/user-attachments/assets/b1dba764-772f-47a2-976b-4d23ef977fdf" />

## Implementación

👤 **Realizado por:** Yasmine Hamzat

La implementación se ha realizado en Java, utilizando una arquitectura cliente-servidor y comunicación mediante HTTP.

### Aplicación Servidor

- **Rama:** feature/cdu20-informes-operativos.
- **Paquete:** `com.sescam.radiodiagnostico.informesoperativos`.
- **Interfaz del servicio:** `IInformesOperativosService`.
- **Implementación:** `InformesOperativosServiceImpl`.
- **Servidor HTTP:** `InformesOperativosHttpServer`.
- **Origen de los datos:** `IFuentesOperativas`, implementada por `FuentesOperativasHttp`.
- **Datos:** `PeriodoInforme`, `HorarioAgenda`, `CitaOperativa` y `SolicitudPendiente` (records).
- **Informes:** `InformeOcupacion` (con un `OcupacionMedico` por médico), `InformeEsperas` e `InformeCancelaciones` (records).

El servidor no guarda datos propios: cada informe se calcula en directo con los datos de los servidores de citas (CDU3), agendas (CDU6) y listas de espera (CDU15).

Como el servidor de citas no ofrece un listado completo, las citas se consultan una a una (`GET /citas/consultar?id=1`, `2`, `3`…) hasta encontrar la primera que no existe. Esto es posible porque el CDU3 asigna los identificadores de forma consecutiva y nunca borra las citas canceladas.

Las credenciales del administrativo se reenvían al servidor de listas de espera, que también las exige.

El servidor escucha por defecto en `127.0.0.1`, puerto `8097`, configurable con la propiedad `informesoperativos.puerto`.

### Reglas de negocio

- **Ocupación de agendas:** un horario de la agenda está ocupado si tiene al menos una cita no cancelada cuya fecha y hora caen dentro de él. Se muestra, por médico y en total, cuántos horarios están ocupados, cuántos libres y el porcentaje.
- **Tiempos de espera:** la espera de una solicitud son los días transcurridos desde que se solicitó hasta hoy. Se muestra el número de solicitudes por prioridad, la espera media y la máxima.
- **Cancelaciones:** de las citas del periodo, se muestran las canceladas, su porcentaje y las que tienen un cambio solicitado por el paciente.
- Las fechas tienen el formato AAAA-MM-DD, la final no puede ser anterior a la inicial y el periodo no puede superar 366 días.
- El informe de ocupación admite entre 1 y 20 médicos, separados por comas.

[Código del servidor HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu20-informes-operativos/servidor/src/main/java/com/sescam/radiodiagnostico/informesoperativos/InformesOperativosHttpServer.java).

[Código del servicio](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu20-informes-operativos/servidor/src/main/java/com/sescam/radiodiagnostico/informesoperativos/InformesOperativosServiceImpl.java).

[Código del acceso a los CDU3, CDU6 y CDU15](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu20-informes-operativos/servidor/src/main/java/com/sescam/radiodiagnostico/informesoperativos/FuentesOperativasHttp.java).

### Operaciones HTTP

| Operación | Método y ruta | Parámetros | Resultado esperado |
|---|---|---|---|
| Comprobar servidor | `GET /informes-operativos` | — | Servidor funcionando |
| Ocupación de agendas | `GET /informes-operativos/ocupacion` | `desde`, `hasta`, `medicos` | Horarios ocupados y libres por médico |
| Tiempos de espera | `GET /informes-operativos/esperas` | — | Solicitudes sin cita, espera media y máxima |
| Cancelaciones | `GET /informes-operativos/cancelaciones` | `desde`, `hasta` | Citas canceladas y cambios solicitados |
| Informe completo | `GET /informes-operativos/completo` | `desde`, `hasta`, `medicos` | Los tres informes |

Los datos no válidos producen un error 400, las credenciales incorrectas un error 401, la falta del permiso `GESTIONAR_AGENDAS` un error 403 y la caída de alguno de los servidores de citas, agendas o listas de espera un error 503.

### Aplicación Cliente

- **Paquete:** `com.sescam.radiodiagnostico.cliente.informesoperativos`.
- **Pantalla:** `InformesOperativosGUI`.
- **Validaciones:** `ValidacionesInformesOperativos`.
- **Cliente HTTP:** `InformesOperativosHttpClient`.

La ventana "SESCAM - Informes operativos (CDU20)" dispone de los campos usuario, contraseña, desde, hasta e ID de médicos (separados por comas), y de los botones "Ocupación de agendas", "Tiempos de espera", "Cancelaciones" e "Informe completo". Los resultados se muestran en el área de texto situada debajo de los botones.

[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu20-informes-operativos/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/informesoperativos/InformesOperativosGUI.java).

[Código del cliente HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu20-informes-operativos/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/informesoperativos/InformesOperativosHttpClient.java).

### Versión del módulo

Los módulos `servidor` y `cliente` pasan a `1.19.0-SNAPSHOT`, la versión asignada al CDU20 en el plan de versiones de los módulos (trabajo teórico 1, Tabla 32). El POM padre no cambia hasta la siguiente liberación.

### Integración

El código se desarrolló en la rama `feature/cdu20-informes-operativos` y se integró en `develop` mediante la [PR #XX](https://github.com/SheilaCS/ISO2-2026-C201/pull/XX).

**Commit de integración:** [Añadir identificador del commit].

Para ejecutar la aplicación, se inician el servidor de citas (`GestionCitasHttpServer`), el de agendas (`GestionAgendasHttpServer`) y el de listas de espera (`GestionListaEsperaHttpServer`), después `InformesOperativosHttpServer` (puerto 8097) y, por último, `InformesOperativosGUI`.

---

## Pruebas

👤 **Código de pruebas:** Miriam Gómez

Las pruebas unitarias y de integración se han implementado mediante JUnit y se ejecutan con `mvn clean verify`.

### Clases de equivalencia
Para el diseño de las pruebas del CDU20 se han identificado las clases de equivalencia de los parámetros de entrada utilizados tanto en la interfaz cliente como en los servicios de generación de informes operativos y en los servicios HTTP asociados.

Esta técnica permite agrupar valores que se espera que produzcan un comportamiento equivalente, reduciendo el número de casos necesarios sin disminuir significativamente la capacidad de detección de defectos.

Además de las clases válidas e inválidas, se han incluido valores límite y valores obtenidos mediante conjetura de errores para detectar fallos habituales relacionados con fechas incorrectas, listas de médicos inválidas, credenciales ausentes, errores de comunicación y respuestas HTTP inesperadas.

La siguiente tabla resume las clases de equivalencia identificadas.

Parámetro | Clases de equivalencia | Valores seleccionados
-- | -- | --
usuario | Usuario válido  Usuario vacío o nulo | "admin"  "administrativo.demo"  "" (v. límite)  null (conjetura)
contraseña | Contraseña válida  Contraseña vacía o nula | "demo"  "" (v. límite)  null (conjetura)
credenciales | Credenciales válidas  Credenciales inválidas  Credenciales ausentes | ("admin","demo")  ("admin.demo","mal") (conjetura)  (null,null) (conjetura)  Sin cabecera Authorization (conjetura)
fecha | Fecha válida  Fecha inválida | "2026-01-01"  "2026-12-31"  "01/01/2026" (conjetura)  "hola" (conjetura)  null (conjetura)
periodo | Periodo válido  Fecha inicial igual a final  Fecha final anterior a inicial  Periodo superior a un año | "2026-01-01" / "2026-12-31"  "2026-01-01" / "2026-01-01" (v. límite)  "2026-12-31" / "2026-01-01" (v. límite)  "2026-01-01" / "2027-01-01" (v. límite)  "2026-01-01" / "2028-01-01"
medicos | Lista válida  Lista inválida | "1"  "1,2,3"  20 médicos (v. límite)  21 médicos (v. límite)  "0" (v. límite)  "-1" (conjetura)  "abc" (conjetura)  "" (v. límite)  null (conjetura)
tipoInforme | Tipo válido  Ruta inexistente | "ocupacion"  "esperas"  "cancelaciones"  "completo"  "inventado" (conjetura)
estadoCita | Activa  Cancelada  Cambio solicitado  Estado desconocido | "CONFIRMADA"  "CANCELADA"  "CAMBIO_SOLICITADO"  "XXXX" (conjetura)
autorizacion | Cabecera válida  Cabecera ausente | "Basic usuario:clave"  Sin cabecera Authorization (conjetura)
permisos | Usuario autorizado  Usuario sin permiso | true  false (conjetura)
codigoHTTP | [200,299]  Fuera de [200,299] | 200 (v. límite)  299 (v. límite)  300 (v. límite)  401  403  404  500
disponibilidadServidor | Servicio disponible  Servicio no disponible | Servidor activo  IOException (conjetura)  IllegalStateException (conjetura)
listaEspera | Con solicitudes  Sin solicitudes | {Solicitud}  {} (v. límite)
ocupacionMedico | Horarios disponibles  Sin horarios | (10,5)  (20,10)  (0,0) (v. límite)

---

## 📊 Resumen de la Iteración 20

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Miriam y Yasmine | [x] | Análisis textual |
| Análisis | Miriam y Yasmine | [x] | Diagramas de análisis |
| Diseño | Miriam y Yasmine | [x] | Diagramas de diseño y secuencia |
| Implementación | Yasmine | [x] | Cliente y servidor HTTP |
| Pruebas | Miriam | [Pendiente] | Pruebas JUnit y de acceso no autorizado |

**⏱️ Horas previstas:** 21 h. **💰 Coste previsto:** 525 €. **📅 Inicio:** 14/12. **📅 Fin previsto:** 17/12. **📅 Fin real:** [dd/mm] (adelantada; implementada el 05/12). **🏷️ Versión del módulo:** 1.19.0.
**⏱️ Horas reales:** [X] h. **🔗 Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).
