# 🔁 Iteración 20

📅 **Inicio previsto:** 14/12 · **Fin previsto:** 17/12 · **Fin real registrado:** 05/12 (con adelanto) · **Versión:** servidor y cliente 1.19.0 · **Release:** [v1.1.0](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.1.0).

> La iteración se completó antes de su inicio previsto: el código y las pruebas se integraron el 05/12 ([PR #113](https://github.com/SheilaCS/ISO2-2026-C201/pull/113)). Las fechas previstas se mantienen sin cambios, como indica la Planificación.

### Horas y costes

⏱️ **Horas previstas:** 21 h.  
💰 **Coste previsto:** 525 € (21 h × 25 €/h).  
**Horas reales registradas:** 17 h.  
**Coste real registrado:** 425 € (17 h × 25 €/h).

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
usuario | Usuario válido <br> Usuario vacío o nulo | "admin" <br>  "administrativo.demo" <br> "" (v. límite) <br>  null (conjetura)
contraseña | Contraseña válida <br> Contraseña vacía o nula | "demo" <br> "" (v. límite) <br> null (conjetura)
credenciales | Credenciales válidas <br> Credenciales inválidas <br> Credenciales ausentes | ("admin","demo") <br> ("admin.demo","mal") (conjetura)  <br> (null,null) (conjetura) <br> Sin cabecera Authorization (conjetura)
fecha | Fecha válida <br> Fecha inválida | "2026-01-01" <br> "2026-12-31" <br> "01/01/2026" (conjetura) <br> "hola" (conjetura)  <br> null (conjetura)
periodo | Periodo válido <br> Fecha inicial igual a final <br> Fecha final anterior a inicial <br> Periodo superior a un año | "2026-01-01" / "2026-12-31" <br> "2026-01-01" / "2026-01-01" (v. límite) <br> "2026-12-31" / "2026-01-01" (v. límite) <br> "2026-01-01" / "2027-01-01" (v. límite) <br> "2026-01-01" / "2028-01-01"
medicos | Lista válida <br> Lista inválida | "1" <br> "1,2,3" <br> 20 médicos (v. límite) <br> 21 médicos (v. límite) <br> "0" (v. límite) <br> "-1" (conjetura) <br> "abc" (conjetura) <br> "" (v. límite) <br> null (conjetura)
tipoInforme | Tipo válido <br> Ruta inexistente | "ocupacion" <br> "esperas" <br> "cancelaciones" <br> "completo" <br> "inventado" (conjetura)
estadoCita | Activa <br> Cancelada <br> Cambio solicitado <br> Estado desconocido | "CONFIRMADA" <br> "CANCELADA" <br>  "CAMBIO_SOLICITADO" <br> "XXXX" (conjetura)
autorizacion | Cabecera válida <br> Cabecera ausente | "Basic usuario:clave" <br> Sin cabecera Authorization (conjetura)
permisos | Usuario autorizado <br> Usuario sin permiso | true <br> false (conjetura)
codigoHTTP | [200,299] <br> Fuera de [200,299] | 200 (v. límite) <br> 299 (v. límite) <br> 300 (v. límite) <br> 401 <br> 403 <br> 404 <br> 500
disponibilidadServidor | Servicio disponible <br> Servicio no disponible | Servidor activo <br> IOException (conjetura) <br> IllegalStateException (conjetura)
listaEspera | Con solicitudes <br> Sin solicitudes | {Solicitud} <br> {} (v. límite)
ocupacionMedico | Horarios disponibles <br> Sin horarios | (10,5) <br> (20,10) <br> (0,0) (v. límite)

### Combinación de valores de prueba: Pairwise
Una vez identificadas las clases de equivalencia y seleccionados los valores representativos de cada parámetro, es necesario combinarlos para construir los casos de prueba. Probar todas las combinaciones posibles mediante producto cartesiano generaría un número elevado de escenarios, muchos de ellos redundantes, dificultando el mantenimiento de las pruebas sin aportar una mejora significativa en la detección de defectos.
Para reducir el número de casos sin perder efectividad se ha aplicado la técnica pairwise (todos los pares). Esta técnica garantiza que cada combinación posible de valores entre cualquier pareja de parámetros aparezca al menos una vez durante las pruebas.

Se han aplicado las siguientes reglas:

* Los valores válidos y los valores límite válidos se combinan mediante pairwise.
* Los valores no válidos se prueban individualmente, manteniendo el resto de parámetros con valores válidos.
* Cada caso de error contiene un único valor incorrecto para evitar que distintos fallos puedan ocultarse entre sí.

Los resultados esperados se obtienen a partir de las reglas funcionales definidas para la generación de informes operativos.

#### Generar informe de ocupación
##### Casos con valores válidos

Nº | Usuario | Periodo | Médicos | Resultado esperado
-- | -- | -- | -- | --
1 | admin | 2026-01-01 / 2026-12-31 | 1 | Informe generado correctamente
2 | administrativo.demo | 2026-01-01 / 2026-12-31 | 1,2,3 | Informe generado correctamente
3 | admin | 2026-01-01 / 2027-01-01 | 20 médicos | Informe generado correctamente
4 | administrativo.demo | 2026-01-01 / 2026-01-01 | 1 | Informe generado correctamente

##### Casos con un valor no válido

Nº | Usuario | Periodo | Médicos | Resultado esperado
-- | -- | -- | -- | --
5 | "" | Válido | 1 | Solicitud de credenciales
6 | admin | Válido | "" | Lista de médicos no válida
7 | admin | Válido | null | Lista de médicos no válida
8 | admin | Válido | abc | Lista de médicos no válida
9 | admin | Válido | 0 | Lista de médicos no válida
10 | admin | Válido | -1 | Lista de médicos no válida
11 | admin | Válido | 21 médicos | Lista de médicos no válida
12 | admin | Fecha final anterior | 1 | Periodo no válido
13 | admin | Superior a un año | 1 | Periodo no válido
14 | admin | Fecha inválida | 1 | Periodo no válido
15 | admin | Válido | 1 | HTTP 401
16 | admin | Válido | 1 | HTTP 403
17 | admin | Válido | 1 | HTTP 500
18 | admin | Válido | 1 | Error de conexión

#### Generar informe de cancelaciones
##### Casos con valores válidos

Nº | Usuario | Periodo | Resultado esperado
-- | -- | -- | --
1 | administrativo.demo | 2026-01-01 / 2026-12-31 | Informe generado correctamente
2 | admin | 2026-01-01 / 2027-01-01 | Informe generado correctamente
3 | administrativo.demo | 2026-01-01 / 2026-01-01 | Informe generado correctamente

##### Casos con un valor no válido

Nº | Usuario | Periodo | Resultado esperado
-- | -- | -- | --
4 | "" | Periodo válido | Solicitud de credenciales
5 | administrativo.demo | Fecha final anterior | Periodo no válido
6 | administrativo.demo | Periodo superior a un año | Periodo no válido
7 | administrativo.demo | Fecha inválida | Periodo no válido
8 | administrativo.demo | Periodo válido | HTTP 500
9 | administrativo.demo | Periodo válido | Error de conexión

#### Generar informe de esperas
##### Casos con valores válidos

Nº | Credenciales | Lista de espera | Resultado esperado
-- | -- | -- | --
1 | Válidas | Con solicitudes | Informe generado correctamente
2 | Válidas | Vacía | Informe generado correctamente

##### Casos con un valor no válido

Nº | Credenciales | Resultado esperado
-- | -- | --
3 | Ausentes | HTTP 401
4 | Incorrectas | HTTP 401
5 | Usuario sin permiso | HTTP 403
6 | Error interno del servicio | HTTP 500
7 | Servicio externo no disponible | Error de conexión

### Diseño de casos de prueba
#### Cliente – InformesOperativosGUITest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Creación de la interfaz mediante constructor | Ventana creada correctamente |
| 2 | Clase válida | Creación mediante constructor por defecto | Interfaz creada correctamente |
| 3 | Clase válida | Existencia del área de resultados | Componente inicializado |
| 4 | Clase no válida | Preparación de credenciales sin datos | Error de validación |
| 5 | Clase válida | Mostrar respuesta HTTP 200 | Resultado mostrado |
| 6 | Clase no válida | Mostrar respuesta HTTP 404 | Error mostrado |
| 7 | Clase no válida | Periodo inválido (validación) | Validación rechazada |
| 8 | Clase no válida | Médicos inválidos (texto) | Validación rechazada |
| 9 | Clase no válida | Error de servidor durante consulta | Error mostrado |
| 10 | Clase válida | Ejecución del método main | Aplicación iniciada |
| 11 | Clase no válida | Credenciales vacías | Excepción lanzada |
| 12 | Clase no válida | Médico inválido con texto | Validación rechazada |
| 13 | Clase no válida | Médico igual a cero | Validación rechazada |
| 14 | Clase no válida | Error de conexión durante consulta de esperas | Error mostrado |
| 15 | Clase no válida | Periodo inválido mostrado al usuario | Error mostrado |
| 16 | Clase no válida | Validación de periodo inválido | Validación rechazada |
| 17 | Clase no válida | Ejecución con credenciales vacías | Excepción lanzada |
| 18 | Clase no válida | Validación de texto nulo | Validación rechazada |
| 19 | Clase no válida | Validación de texto vacío | Validación rechazada |
| 20 | Clase válida | Validación de texto correcto | Validación correcta |
| 21 | Clase válida | Ejecución correcta de informe de ocupación | Resultado mostrado |
| 22 | Clase no válida | Ejecución con periodo incorrecto | Error mostrado |
| 23 | Clase no válida | Ejecución con médicos inválidos | Error mostrado |
| 24 | Clase válida | Visualización real de diálogo de error | Diálogo mostrado |
| 25 | Clase no válida | Error de conexión durante ejecución de ocupación | Error mostrado |
| 26 | Clase válida | Mostrar respuesta HTTP 299 | Resultado mostrado |

#### Cliente – InformesOperativosHttpClientTest
| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Constructor por defecto | Cliente creado correctamente |
| 2 | Clase válida | Constructor parametrizado | Cliente creado correctamente |
| 3 | Clase válida | Solicitud de ocupación | Petición enviada correctamente |
| 4 | Clase válida | Solicitud de esperas | Petición enviada correctamente |
| 5 | Clase válida | Solicitud de cancelaciones | Petición enviada correctamente |
| 6 | Clase válida | Solicitud de informe completo | Petición enviada correctamente |
| 7 | Valor límite | Credenciales nulas | Gestión correcta |
| 8 | Valor límite | Credenciales con espacios | Gestión correcta |
| 9 | Clase válida | Envío de cabecera Authorization | Cabecera generada correctamente |
| 10 | Clase válida | Solicitud sin autorización | No se envía cabecera |
| 11 | Valor límite | Respuesta HTTP 200 | Operación correcta |
| 12 | Valor límite | Respuesta HTTP 299 | Operación correcta |
| 13 | Valor límite | Respuesta HTTP 300 | Operación incorrecta |
| 14 | Clase no válida | Respuesta HTTP 403 | Operación incorrecta |
| 15 | Clase no válida | Respuesta HTTP 400 | Operación incorrecta |
| 16 | Valor límite | Codificación de parámetros con espacios | Texto codificado correctamente |
| 17 | Valor límite | Codificación de valor nulo | Cadena vacía generada |

#### Cliente – ValidacionesInformesOperativosTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Texto correcto ("admin") | Validación correcta |
| 2 | Clase no válida | Texto vacío | Validación rechazada |
| 3 | Clase no válida | Texto compuesto solo por espacios | Validación rechazada |
| 4 | Clase no válida | Texto nulo | Validación rechazada |
| 5 | Clase válida | Fecha válida (2026-01-01) | Validación correcta |
| 6 | Clase no válida | Fecha con formato incorrecto (01/01/2026) | Validación rechazada |
| 7 | Clase no válida | Fecha nula | Validación rechazada |
| 8 | Clase válida | Periodo válido | Validación correcta |
| 9 | Clase no válida | Fecha final anterior a la inicial | Validación rechazada |
| 10 | Clase no válida | Periodo superior a un año | Validación rechazada |
| 11 | Clase válida | Lista válida de médicos (1,2,3) | Validación correcta |
| 12 | Clase no válida | Médico con identificador cero | Validación rechazada |
| 13 | Clase no válida | Médico con identificador negativo | Validación rechazada |
| 14 | Clase no válida | Médico con texto | Validación rechazada |
| 15 | Clase no válida | Lista de médicos vacía | Validación rechazada |
| 16 | Clase no válida | Texto nulo (caso adicional) | Validación rechazada |
| 17 | Clase no válida | Texto vacío (caso adicional) | Validación rechazada |
| 18 | Clase no válida | Fecha nula (caso adicional) | Validación rechazada |
| 19 | Clase no válida | Fecha con texto arbitrario | Validación rechazada |
| 20 | Clase no válida | Periodo superior al máximo permitido (caso adicional) | Validación rechazada |
| 21 | Clase no válida | Más médicos de los permitidos | Validación rechazada |
| 22 | Clase no válida | Médicos con texto (caso adicional) | Validación rechazada |
| 23 | Clase no válida | Médico cero (caso adicional) | Validación rechazada |
| 24 | Clase no válida | Médico negativo (caso adicional) | Validación rechazada |
| 25 | Clase no válida | Lista de médicos nula | Validación rechazada |
| 26 | Clase no válida | Fecha inicial inválida en periodo | Validación rechazada |
| 27 | Clase no válida | Fecha final inválida en periodo | Validación rechazada |
| 28 | Clase no válida | Fecha con texto al validar fecha | Validación rechazada |
| 29 | Clase válida | Número máximo permitido de médicos | Validación correcta |
| 30 | Clase válida | Periodo de un único día | Validación correcta |
| 31 | Clase válida | Periodo exactamente de un año | Validación correcta |

#### Servidor – InformesOperativosServiceImplTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Generación de informe de ocupación | Informe generado correctamente |
| 2 | Clase no válida | Periodo nulo | Excepción lanzada |
| 3 | Clase no válida | Lista de médicos nula | Excepción lanzada |
| 4 | Clase no válida | Médico negativo | Excepción lanzada |
| 5 | Clase válida | Generación de informe de esperas | Informe generado correctamente |
| 6 | Clase válida | Generación de informe de cancelaciones | Informe generado correctamente |
| 7 | Clase no válida | Periodo nulo en cancelaciones | Excepción lanzada |

#### Servidor – InformesOperativosHttpServerTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Acceso al endpoint principal del servidor | Respuesta HTTP 200 |
| 2 | Clase no válida | Acceso a ruta inexistente | Respuesta HTTP 404 |
| 3 | Clase no válida | Solicitud sin credenciales | Respuesta HTTP 401 |
| 4 | Clase no válida | Credenciales incorrectas | Respuesta HTTP 401 |
| 5 | Clase no válida | Usuario sin permisos suficientes | Respuesta HTTP 403 |
| 6 | Clase válida | Solicitud de informe de esperas | Respuesta HTTP 200 |
| 7 | Clase válida | Solicitud de informe de ocupación | Respuesta HTTP 200 |
| 8 | Clase válida | Solicitud de informe de cancelaciones | Respuesta HTTP 200 |
| 9 | Clase válida | Solicitud de informe completo | Respuesta HTTP 200 |
| 10 | Clase no válida | Solicitud con periodo inválido | Respuesta HTTP 400 |
| 11 | Clase válida | Conversión correcta de lista de médicos | Lista convertida correctamente |
| 12 | Clase no válida | Conversión de lista vacía de médicos | Excepción lanzada |
| 13 | Clase no válida | Conversión de lista de médicos con texto | Excepción lanzada |
| 14 | Clase válida | Creación explícita del servidor | Servidor creado correctamente |
| 15 | Clase válida | Creación mediante configuración por defecto | Servidor iniciado correctamente |
| 16 | Clases válidas/no válidas | Parseo de query nula, vacía, válida y sin valor | Procesamiento correcto de parámetros |

#### Servidor – FuentesOperativasHttpTest
| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Recuperación de horarios | Horarios recuperados correctamente |
| 2 | Clase válida | Recuperación de citas | Citas recuperadas correctamente |
| 3 | Clase válida | Recuperación de lista de espera | Solicitudes recuperadas correctamente |
| 4 | Clase no válida | Servidor de agendas no disponible | Excepción lanzada |
| 5 | Clase no válida | Servidor de citas no disponible | Excepción lanzada |
| 6 | Clase no válida | Servidor de lista de espera no disponible | Excepción lanzada |
| 7 | Clase no válida | Respuesta HTTP 401 de servidor remoto | Excepción lanzada |
| 8 | Clase no válida | Respuesta HTTP 500 de servidor remoto | Excepción lanzada |
| 9 | Conjetura de errores | Formato de respuesta incorrecto | Excepción lanzada |

#### Servidor – PeriodoInformeTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Creación de periodo válido | Objeto creado correctamente |
| 2 | Clase no válida | Fecha inicial nula | Excepción lanzada |
| 3 | Clase no válida | Fecha final nula | Excepción lanzada |
| 4 | Clase no válida | Fecha final anterior a la inicial | Excepción lanzada |
| 5 | Clase no válida | Periodo superior al límite permitido | Excepción lanzada |
| 6 | Clase válida | Comprobación de fecha contenida en el periodo | Resultado verdadero |
| 7 | Clase no válida | Comprobación de fecha fuera del periodo | Resultado falso |
| 8 | Clase no válida | Conversión desde fecha con formato inválido | Excepción lanzada |
| 9 | Clase no válida | Lectura de fecha nula o vacía | Excepción lanzada |
| 10 | Clases válidas/no válidas | Cobertura completa de contiene(): fecha nula, fuera de rango y dentro de rango | Resultados correctos en todos los casos |

#### Servidor – CitaOperativaTest
| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Estado CANCELADA | cancelada() devuelve true |
| 2 | Clase válida | Estado CAMBIO_SOLICITADO | cambioSolicitado() devuelve true |
| 3 | Clase válida | Estado CONFIRMADA | activa() devuelve true |
| 4 | Clase válida | Estado CANCELADA | activa() devuelve false |
| 5 | Conjetura de errores | Estado desconocido | Comportamiento definido por la implementación |

#### Servidor – HorarioAgendaTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Hora incluida en horario | true |
| 2 | Clase no válida | Fecha distinta | false |
| 3 | Valor límite | Hora anterior al inicio | false |
| 4 | Valor límite | Hora igual al final | false |

#### Servidor – InformeOcupacionTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Cálculo de horarios totales | Resultado correcto |
| 2 | Clase válida | Cálculo de ocupados totales | Resultado correcto |
| 3 | Clase válida | Porcentaje de ocupación | Resultado correcto |
| 4 | Valor límite | Sin horarios disponibles | 0% |
| 5 | Clase válida | Generación de texto del informe | Texto generado correctamente |
| 6 | Clase válida | Formato de porcentaje | Formato correcto |

#### Servidor – InformeEsperasTest
| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Total de solicitudes | Valor correcto |
| 2 | Clase válida | Días de espera | Valor correcto |
| 3 | Valor límite | Espera negativa | Resultado 0 |
| 4 | Clase válida | Media de espera | Valor correcto |
| 5 | Clase válida | Máximo tiempo de espera | Valor correcto |
| 6 | Clase válida | Agrupación por prioridad | Resultado correcto |
| 7 | Clase válida | Generación del texto del informe | Texto generado correctamente |

#### Servidor – InformeCancelacionesTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Total de citas | Valor correcto |
| 2 | Clase válida | Total canceladas | Valor correcto |
| 3 | Clase válida | Total cambios solicitados | Valor correcto |
| 4 | Clase válida | Porcentaje canceladas | Valor correcto |
| 5 | Valor límite | Sin citas | Porcentaje 0 |
| 6 | Clase válida | Generación del texto del informe | Texto generado correctamente |

#### Servidor – OcupacionMedicoTest
| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Cálculo de huecos libres | Resultado correcto |
| 2 | Clase válida | Cálculo del porcentaje de ocupación | Resultado correcto |
| 3 | Valor límite | Sin horarios disponibles | Porcentaje 0 |

#### Servidor – SolicitudPendienteTest
| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Creación de solicitud pendiente | Datos almacenados correctamente |

### Resultados de las pruebas (JUnit)
#### Cliente
Se ejecutaron un total de 74 pruebas unitarias sobre las clases del cliente, obteniéndose 0 fallos, 0 errores y 0 pruebas omitidas. Los resultados confirman el correcto funcionamiento de la interfaz gráfica, las comunicaciones HTTP con el servidor y las validaciones de entrada implementadas en el sistema.

Clase de prueba | Tests ejecutados
-- | --
InformesOperativosGUITest | 26
InformesOperativosHttpClientTest | 17
ValidacionesInformesOperativosTest | 31
Total | 74


<img width="1443" height="197" alt="image" src="https://github.com/user-attachments/assets/5e33fa31-afa8-4705-aaf6-42db72167762" />
<img width="1437" height="247" alt="image" src="https://github.com/user-attachments/assets/870c216e-fe65-4d37-b6cd-5caadedb3247" />

#### Servidor
Se ejecutaron un total de 74 pruebas unitarias sobre las clases del servidor, obteniéndose 0 fallos, 0 errores y 0 pruebas omitidas. Los resultados muestran que la lógica de negocio, la generación de informes operativos y los servicios HTTP funcionan correctamente para los escenarios previstos.

Clase de prueba | Tests ejecutados
-- | --
CitaOperativaTest | 5
FuentesOperativasHttpTest | 9
HorarioAgendaTest | 4
InformeCancelacionesTest | 6
InformeEsperasTest | 7
InformeOcupacionTest | 6
InformesOperativosHttpServerTest | 16
InformesOperativosServiceImplTest | 7
OcupacionMedicoTest | 3
PeriodoInformeTest | 10
SolicitudPendienteTest | 1
Total | 74

<img width="1435" height="530" alt="image" src="https://github.com/user-attachments/assets/859a71bd-8212-4983-aed6-c73ffa901ffa" />
<img width="1381" height="412" alt="image" src="https://github.com/user-attachments/assets/cca84b48-6191-471d-8281-c9e3f38f384d" />

---

## 📊 Resumen de la Iteración 20

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Miriam y Yasmine | [x] | Análisis textual |
| Análisis | Miriam y Yasmine | [x] | Diagramas de análisis |
| Diseño | Miriam y Yasmine | [x] | Diagramas de diseño y secuencia |
| Implementación | Yasmine | [x] | Cliente y servidor HTTP |
| Pruebas | Miriam | [x] | Pruebas JUnit y de acceso no autorizado |

**⏱️ Horas previstas:** 21 h. **💰 Coste previsto:** 525 €. **📅 Inicio:** 14/12. **📅 Fin previsto:** 17/12. **📅 Fin real:** 05/12 (adelantada; código y pruebas integrados el 05/12, PR #113). **🏷️ Versión del módulo:** 1.19.0.
**⏱️ Horas reales:** 17 h. **🔗 Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).
