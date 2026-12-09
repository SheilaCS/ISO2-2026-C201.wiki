# 🔁 Iteración 8

📅 **Inicio previsto:** 20/11 · **Fin previsto:** 26/11 · **Fin real registrado:** 29/11 (con retraso) · **Versión:** servidor y cliente 1.8.0 · **Release:** [v1.0.0 (MVP)](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.0.0).

> La iteración se integró el 24/11 ([PR #61](https://github.com/SheilaCS/ISO2-2026-C201/pull/61)), se rehízo el 29/11 ([PR #84](https://github.com/SheilaCS/ISO2-2026-C201/pull/84)) y se mejoró su cobertura de pruebas el 30/11 ([PR #87](https://github.com/SheilaCS/ISO2-2026-C201/pull/87)); la fecha real es la de la corrección. Las fechas previstas se mantienen sin cambios, como indica la Planificación.

### Horas y costes

⏱️ **Horas previstas:** 25 h.  
💰 **Coste previsto:** 625 € (25 h × 25 €/h).  
**Horas reales registradas:** 48 h.  
**Coste real registrado:** 1.200 € (48 h × 25 €/h).

## 📌 ¿Qué se ha realizado en la iteración 8?

El requisito funcional RF09 se realiza mediante el caso de uso **Crear y consultar informes e imágenes**, desarrollado por la pareja B (Miriam Gómez y Yasmine Hamzat). Tiene parte de servidor y parte de cliente, ambas implementadas en esta iteración del proyecto.

**RF09:** Crear y consultar informes e imágenes de pacientes. Actor: médico. Forma parte de la fase de elaboración: cierra el flujo clínico de la prueba diagnóstica al generar el resultado documentado.

**Dependencias:** depende de la realización de la prueba (RF10) y de la solicitud de pruebas (RF06). Entendemos por realización el registro de que la prueba se ha llevado a cabo, y por solicitud la petición previa realizada por el médico. Estos requisitos funcionales de los que dependemos se desarrollan en otras iteraciones del proyecto, por lo que en esta iteración se trabaja contra las interfaces acordadas y componentes simulados (mocks) hasta que estén disponibles.

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#resumen)

---

## Requisitos

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Análisis textual del caso de uso**

<img src="https://github.com/user-attachments/assets/99749360-1b9a-454f-906c-b6ea66893e97" width="100%" />

---

## Análisis

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de análisis**

### Aplicación Servidor

<img width="443" height="283" alt="image" src="https://github.com/user-attachments/assets/e2f0dd62-8bc0-4b9d-9fda-84a38c92adfd" />

### Aplicación Cliente

<img width="353" height="167" alt="image" src="https://github.com/user-attachments/assets/90db3c4e-0e1c-45ff-b984-da1d7c3c0664" />

---

## Diseño

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

<img width="829" height="302" alt="image" src="https://github.com/user-attachments/assets/0e7a9de8-46c1-45d4-aa0a-d789672145e5" />

### Aplicación Cliente

<img width="764" height="281" alt="image" src="https://github.com/user-attachments/assets/51a249e9-ba8e-43f7-ab6d-b504063e61a7" />

**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor

<img width="578" height="382" alt="image" src="https://github.com/user-attachments/assets/e4199234-051f-41a7-a9c9-8f074f4c4f25" />

### Aplicación Cliente

<img width="522" height="367" alt="image" src="https://github.com/user-attachments/assets/51f5d714-5eb5-4622-bdf4-dc831b598d5c" />

---

## Implementación

👤 **Realizado por: [Yasmine Hamzat]**

El cliente se ha implementado en Java Swing. La pantalla, las validaciones y la comunicación con el servidor se mantienen separadas, y el cliente se comunica con el servidor mediante peticiones HTTP.

### Aplicación Servidor

*   **Rama:** `feature/cdu08-informes-mantenimiento`
*   **Paquete:** `com.sescam.radiodiagnostico.informes`
*   **Interfaz:** `IInformeService`
*   **Implementación:** `InformeServiceImpl`
*   **Servidor HTTP:** `InformeHttpHandler`

El servidor gestiona los informes en memoria. Permite generar un informe y consultarlo, y devuelve un mensaje con el resultado de cada operación. Escucha en `127.0.0.1`, puerto `8085`.

**Reglas de negocio y seguridad:** 
* El ID del equipo debe ser mayor que 0.
* El tipo de prueba y la descripción no pueden estar vacíos.
* La fecha debe tener un formato válido (AAAA-MM-DD).
* **Seguridad (Control de acceso):** Solo los usuarios con rol `TECNICO` o `ADMIN` pueden generar y consultar informes. El servidor valida el rol recibido en cada petición y deniega el acceso (HTTP 403) si no es correcto.

| Operación | Método y ruta | Parámetros | Respuesta correcta | Respuesta si falla |
| :--- | :--- | :--- | :--- | :--- |
| Comprobar servidor | GET `/informes` | – | Servidor de informes SESCAM funcionando | – |
| Generar | POST `/informes/generar` | idEquipo, fecha, descripcion, rol | Informe generado correctamente | Error: Datos inválidos o acceso denegado |
| Consultar | GET `/informes/consultar?id=` | id, rol | Datos del informe | Error de seguridad o ID inválido |

### Aplicación Cliente

*   **Rama:** `feature/cdu08-informes`
*   **Paquete:** `com.sescam.radiodiagnostico.cliente.informes`
*   **Pantalla:** `InformeGUI`
*   **Validaciones:** `ValidacionesInformes`
*   **Cliente HTTP:** `InformesHttpClient`

La ventana "SESCAM - Informes de Mantenimiento" tiene los campos Rol del usuario, ID Equipo, Fecha, Descripción e ID Informe, junto con los botones Generar Informe y Consultar Informe. El cliente valida los datos antes de enviarlos para no sobrecargar al servidor. `InformesHttpClient` envía peticiones GET para consultar y POST para generar, y devuelve el texto de la respuesta.

### Integración

La rama `feature/cdu08-informes-mantenimiento` reúne el cliente y el servidor. La integración se incorporará a `develop` mediante el Pull Request correspondiente.

Para ejecutarla: primero `InformeHttpHandler` (método `main`) y después `InformeGUI`.

---

## Pruebas

👤 **Realizado por: [Miriam Gómez]**

Para verificar el correcto funcionamiento del módulo de Informes se han desarrollado y ejecutado pruebas unitarias e integración tanto en el cliente como en el servidor.

### Clases de equivalencia

Para el diseño de las pruebas del CDU8 se han identificado las clases de equivalencia de los parámetros de entrada utilizados en la creación y consulta de informes clínicos. Esta técnica permite agrupar los posibles valores de entrada en conjuntos que se espera que produzcan un comportamiento similar, reduciendo el número de casos necesarios para obtener una cobertura adecuada.
Para cada clase se han seleccionado uno o varios valores representativos. Además, se han considerado valores límite, ya que los errores suelen aparecer en los extremos de los rangos válidos, y valores de conjetura de errores, obtenidos a partir de situaciones que habitualmente provocan fallos, como identificadores no numéricos, campos vacíos, valores nulos, referencias de imágenes incorrectas o credenciales inválidas.

Las siguientes tablas muestran las clases de equivalencia identificadas para cada parámetro y los valores seleccionados que posteriormente se utilizarán para construir los casos de prueba mediante la técnica de combinación pairwise.

| Parámetro | Clases de equivalencia | Valores seleccionados |
|------------|-----------------------|----------------------|
| usuario | Texto válido <br> Vacío o nulo | "medico" <br> "med" <br> "medico.demo" <br> "" (v. límite) <br> null (conjetura) |
| contraseña | Texto válido <br> Vacía | "demo" <br> "" (v. límite) |
| idPaciente | (-∞,0] <br> [1,+∞) | -1 (v. límite) <br> 0 (v. límite) <br> 1 (v. límite) <br> 5 <br> 7 <br> 10 <br> "abc" (conjetura) |
| idPrueba | (-∞,0] <br> [1,+∞) | -1 (v. límite) <br> 0 (v. límite) <br> 1 (v. límite) <br> 2 <br> 10 <br> 20 <br> "abc" (conjetura) |
| idInforme | (-∞,0] <br> [1,+∞) | -1 (v. límite) <br> 0 (v. límite) <br> 1 (v. límite) <br> 7 <br> 999 <br> "abc" (conjetura) |
| tipoPrueba | Texto válido <br> Vacío | "RX" <br> "TAC" <br> "" (v. límite) |
| contenido | Texto válido <br> Vacío o nulo | "Informe" <br> "Informe correcto" <br> "Normal" <br> "Texto" <br> "Uno" <br> "Dos" <br> "OK" <br> "" (v. límite) <br> null (conjetura) |
| imagenes | Lista válida <br> Lista vacía <br> Lista inválida | "img1" <br> "img1,img2" <br> "img1,img2,img3" <br> "" (v. límite) <br> null (v. límite) <br> "img1,,img3" (conjetura) <br> "img1,,img2" (conjetura) |
| texto | Texto válido <br> Texto vacío o nulo | "Informe" <br> "" (v. límite) <br> null (conjetura) |
| credenciales | Válidas <br> Nulas o ausentes | ("medico.demo","demo") <br> (null,null) (conjetura) <br> Sin cabecera Authorization (conjetura) |
| Authorization | Basic válida <br> Basic inválida <br> Ausente | "Basic ..." <br> "Basic ####" (conjetura) <br> Sin cabecera (conjetura) |
| token decodificado | usuario:clave <br> Formato incorrecto | "medico.demo:demo" <br> "textoSinDosPuntos" (conjetura) |
| permisos | Permitido <br> Denegado | true <br> false (conjetura) |
| rutaHTTP | Ruta válida <br> Ruta inexistente | "/informes" <br> "/informes/crear" <br> "/informes/consultar" <br> "/informes/paciente" <br> "/informes/x" (conjetura) |
| codigoHTTP | [200,299] <br> Fuera de [200,299] | 200 (v. límite) <br> 201 <br> 299 (v. límite) <br> 300 (v. límite) <br> 400 <br> 401 <br> 403 <br> 404 <br> 500 |
| existenciaInforme | Informe existente <br> Informe inexistente | ID=1 <br> ID=7 <br> ID=999 (conjetura) |
| informesPaciente | Paciente con informes <br> Paciente sin informes | paciente=1 <br> paciente=5 <br> paciente=7 |

### Combinación de valores de prueba: pairwise
Las siguientes tablas muestran los casos diseñados para las operaciones de creación de informes, consulta de informes y consulta de informes de un paciente.

#### Crear informe
##### Casos con valores válidos

| Nº | Usuario | ID Paciente | ID Prueba | Tipo Prueba | Imágenes | Resultado esperado |
|----|----------|----------|----------|----------|----------|----------|
| 1 | medico | 1 | 1 | RX | img1 | Informe creado correctamente |
| 2 | medico | 10 | 20 | TAC | img1,img2 | Informe creado correctamente |
| 3 | medico.demo | 1 | 10 | RX | img1,img2,img3 | Informe creado correctamente |
| 4 | medico.demo | 5 | 1 | TAC | (vacío) | Informe creado correctamente |

##### Casos con un valor no válidos

| Nº | Usuario | ID Paciente | ID Prueba | Tipo Prueba | Imágenes | Resultado esperado |
|----|----------|----------|----------|----------|----------|----------|
| 5 | **null** | 1 | 1 | RX | img1 | Médico obligatorio |
| 6 | medico | **0** | 1 | RX | img1 | ID de paciente inválido |
| 7 | medico | **-1** | 1 | RX | img1 | ID de paciente inválido |
| 8 | medico | **abc** | 1 | RX | img1 | ID de paciente inválido |
| 9 | medico | 1 | **0** | RX | img1 | ID de prueba inválido |
| 10 | medico | 1 | **-1** | RX | img1 | ID de prueba inválido |
| 11 | medico | 1 | **abc** | RX | img1 | ID de prueba inválido |
| 12 | medico | 1 | 1 | **""** | img1 | Tipo de prueba obligatorio |
| 13 | medico | 1 | 1 | RX | img1 | Contenido obligatorio |
| 14 | medico | 1 | 1 | RX | **img1,,img2** | Referencia de imagen inválida |
| 15 | medico | 1 | 1 | RX | img1 | Error interno del servicio |

##### Pruebas que implementan estos caso

| Casos | Prueba |
|---------|---------|
| 1-4 | `crearInformeCorrectamente`, `crearInformeCorrecto`, `crearInforme` |
| 5 | `medicoNull` |
| 6-8 | `idPacienteInvalido`, `validarIdCero`, `validarIdNegativo`, `crearInformePacienteInvalido` |
| 9-11 | `idPruebaCero`, `idPruebaInvalido`, `crearInformePruebaInvalida` |
| 12 | `tipoPruebaVacio`, `crearInformeTipoPruebaVacio` |
| 13 | `contenidoVacio`, `crearInformeContenidoVacio` |
| 14 | `imagenVacia`, `crearInformeImagenesInvalidas` |
| 15 | `crearInformeErrorServidor`, `errorInternoServicio` |

#### Consultar informe
##### Casos con valores válidos

| Nº | Credenciales | ID Informe | Existencia | Resultado esperado |
|----|----|----|----|----|
| 1 | Válidas | 1 | Existe | Informe recuperado |
| 2 | Válidas | 7 | Existe | Informe recuperado |
| 3 | Válidas | 999 | No existe | Informe no encontrado |
| 4 | Válidas | 1 | Existe | Informe mostrado correctamente |

##### Casos con un valor no válidos

| Nº | Credenciales | ID Informe | Existencia | Resultado esperado |
|----|----|----|----|----|
| 5 | Ausentes | 1 | Existe | HTTP 401 |
| 6 | Base64 inválido | 1 | Existe | HTTP 401 |
| 7 | Sin separador ":" | 1 | Existe | HTTP 401 |
| 8 | Válidas | **0** | - | ID inválido |
| 9 | Válidas | **-1** | - | ID inválido |
| 10 | Válidas | **abc** | - | ID inválido |
| 11 | Válidas | 1 | Existe | HTTP 403 |
| 12 | Válidas | 1 | Existe | Error de comunicación |

##### Pruebas que implementan estos casos

| Casos | Prueba |
|---------|---------|
| 1-4 | `consultarInformeExistente`, `consultarInformeCorrecto`, `consultarInforme`, `consultarInexistente` |
| 5 | `sinAutenticacion` |
| 6 | `base64Invalido` |
| 7 | `credencialesSinSeparador` |
| 8-10 | `consultarInformeCero`, `consultarInformeNegativo`, `consultarInformeInvalido`, `consultarIdInvalido` |
| 11 | `sinPermiso` |
| 12 | `consultarInformeErrorServidor` |

#### Consultar informes de paciente
##### Casos con valores válidos

| Nº | Credenciales | ID Paciente | Situación | Resultado esperado |
|----|----|----|----|----|
| 1 | Válidas | 1 | Tiene informes | Lista recuperada |
| 2 | Válidas | 5 | Sin informes | Lista vacía |
| 3 | Válidas | 7 | Sin informes almacenados | Lista vacía |
| 4 | Válidas | 10 | Tiene informes | Lista recuperada |

##### Casos con un valor no válidos

| Nº | Credenciales | ID Paciente | Situación | Resultado esperado |
|----|----|----|----|----|
| 5 | Válidas | **0** | - | ID inválido |
| 6 | Válidas | **-1** | - | ID inválido |
| 7 | Válidas | **abc** | - | ID inválido |
| 8 | Ausentes | 1 | Tiene informes | HTTP 401 |
| 9 | Válidas | 1 | Tiene informes | HTTP 403 |
| 10 | Válidas | 1 | Tiene informes | Error de comunicación |

##### Pruebas que implementan estos casos

| Casos | Prueba |
|---------|---------|
| 1-4 | `consultarInformesPaciente`, `consultarPacienteCorrecto`, `consultarInformesPacienteSinInformes`, `informesPacienteVacios` |
| 5-7 | `validarIdCero`, `validarIdNegativo`, `pacienteInvalido`, `pacienteIdInvalido` |
| 8 | `sinAutenticacion` |
| 9 | `sinPermiso` |
| 10 | `consultarPacienteErrorServidor` |

### Diseño de casos de prueba
#### Servidor – InformeServiceImplTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Crear informe correctamente | Informe creado y almacenado |
| 2 | Clase no válida | Médico nulo | Excepción lanzada |
| 3 | Clase no válida | ID de paciente inválido | Excepción lanzada |
| 4 | Clase no válida | ID de prueba inválido | Excepción lanzada |
| 5 | Clase no válida | Tipo de prueba vacío | Excepción lanzada |
| 6 | Clase no válida | Contenido vacío | Excepción lanzada |
| 7 | Clase no válida | Referencia de imagen vacía | Excepción lanzada |
| 8 | Valor límite | Lista de imágenes vacía | Informe creado correctamente |
| 9 | Clase válida | Consultar informe existente | Informe recuperado |
| 10 | Clase no válida | Consultar informe inexistente | Optional vacío |
| 11 | Clase válida | Consultar informes de un paciente | Lista de informes recuperada |
| 12 | Clase válida | Paciente sin informes | Lista vacía |

#### Servidor – InformeHttpHandlerTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Comprobar funcionamiento del servidor | HTTP 200 |
| 2 | Clase no válida | Ruta inexistente | HTTP 404 |
| 3 | Clase no válida | Petición sin autenticación | HTTP 401 |
| 4 | Clase no válida | Petición sin permiso REGISTRAR_REALIZACION | HTTP 403 |
| 5 | Clase válida | Crear informe correctamente | HTTP 201 |
| 6 | Clase no válida | Consultar informe inexistente | HTTP 404 |
| 7 | Clase válida | Consultar paciente sin informes | HTTP 200 |
| 8 | Clase no válida | ID de informe no numérico | HTTP 400 |
| 9 | Clase no válida | ID de paciente no numérico | HTTP 400 |
| 10 | Clase no válida | Cabecera Basic con Base64 inválido | HTTP 401 |
| 11 | Clase no válida | Cabecera Basic sin separador ':' | HTTP 401 |
| 12 | Clase válida | Formateado de informe | Texto generado correctamente |
| 13 | Clase válida | Creación programática del servidor | Servidor creado |
| 14 | Clase no válida | Error interno del servicio | HTTP 500 |

#### Cliente – InformeGUITest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Construcción de la ventana | La interfaz se crea correctamente |
| 2 | Clase válida | Área de resultados inicializada | Área no editable |
| 3 | Clase válida | Creación de componentes gráficos | Todos los componentes existen |
| 4 | Clase válida | Mostrar respuesta correcta | Resultado mostrado en pantalla |
| 5 | Clase no válida | Mostrar respuesta de error | Mensaje de error mostrado |
| 6 | Clase no válida | Consultar informe con ID inválido | Mensaje de validación mostrado |
| 7 | Clase no válida | Consultar informes de paciente con ID inválido | Mensaje de validación mostrado |
| 8 | Clase no válida | Crear informe sin usuario | Mensaje de credenciales obligatorias |
| 9 | Clase no válida | Crear informe sin contraseña | Mensaje de credenciales obligatorias |
| 10 | Clase no válida | Crear informe con ID de paciente inválido | Mensaje de validación mostrado |
| 11 | Clase no válida | Crear informe con ID de prueba inválido | Mensaje de validación mostrado |
| 12 | Clase no válida | Crear informe con tipo de prueba vacío | Mensaje de validación mostrado |
| 13 | Clase no válida | Crear informe con contenido vacío | Mensaje de validación mostrado |
| 14 | Clase no válida | Crear informe con referencias de imagen inválidas | Mensaje de validación mostrado |
| 15 | Clase válida | Crear informe correctamente | Informe creado y mostrado |
| 16 | Clase no válida | Error de comunicación al crear informe | Mensaje de error mostrado |
| 17 | Clase válida | Consultar informe correctamente | Informe recuperado y mostrado |
| 18 | Clase no válida | Error de comunicación al consultar informe | Mensaje de error mostrado |
| 19 | Clase válida | Consultar informes de paciente correctamente | Listado mostrado |
| 20 | Clase no válida | Error de comunicación al consultar informes de paciente | Mensaje de error mostrado |
| 21 | Clase válida | Validación de imágenes correctas | Validación satisfactoria |
| 22 | Valor límite | Validación de lista de imágenes vacía | Validación satisfactoria |
| 23 | Clase no válida | Validación de imágenes con referencia vacía | Validación incorrecta |
| 24 | Clase no válida | Validación de identificador nulo | Validación incorrecta |

#### Cliente – InformesHttpClientTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Crear informe | Petición POST correcta |
| 2 | Clase válida | Consultar informe | Petición GET correcta |
| 3 | Clase válida | Consultar informes de paciente | Petición GET correcta |
| 4 | Clase válida | Constructor por defecto | Cliente creado correctamente |
| 5 | Clase válida | Constructor parametrizado | Cliente creado correctamente |
| 6 | Valor límite | Credenciales nulas | Gestión correcta |
| 7 | Valor límite | Respuesta HTTP 200 | Operación correcta |
| 8 | Valor límite | Respuesta HTTP 299 | Operación correcta |
| 9 | Valor límite | Respuesta HTTP 300 | Operación incorrecta |
| 10 | Clase no válida | Respuesta HTTP 403 | Operación incorrecta |
| 11 | Conjetura de errores | Parámetros nulos | Petición procesada correctamente |

#### Cliente – ValidacionesInformesTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | ID válido | true |
| 2 | Valor límite | ID cero | false |
| 3 | Clase no válida | ID negativo | false |
| 4 | Clase no válida | ID no numérico | false |
| 5 | Clase no válida | ID nulo | false |
| 6 | Clase válida | Texto válido | true |
| 7 | Clase no válida | Texto vacío | false |
| 8 | Clase no válida | Texto nulo | false |
| 9 | Clase válida | Imágenes vacías | true |
| 10 | Clase válida | Imágenes nulas | true |
| 11 | Clase válida | Lista de imágenes válida | true |
| 12 | Clase no válida | Referencia de imagen vacía | false |

## Resultados en JUnit

### Cliente

| Clase de prueba | Nº pruebas | Cobertura |
|----------------|------------|-----------|
| InformeGUITest | 24 | 93% |
| InformesHttpClientTest | 11 | 100% |
| ValidacionesInformesTest | 12 | 100% |

**Total cliente: 47 pruebas**

<img width="1366" height="257" alt="image" src="https://github.com/user-attachments/assets/ff91439d-ae88-4392-9639-ab84b88381c5" />
<img width="1422" height="131" alt="image" src="https://github.com/user-attachments/assets/c2b15176-f015-4f93-9c5a-874360423b9f" />

### Servidor

| Clase | Cobertura de instrucciones | Cobertura de ramas |
|---------|---------|---------|
| InformeHttpHandler | 92 % | 84 % |
| InformeServiceImpl | 99 % | 95 % |
| Informe | 100 % | N/A |

- InformeHttpHandlerTest: 14 pruebas
- InformeServiceImplTest: 12 pruebas

**Total servidor: 26 pruebas**

<img width="1323" height="113" alt="image" src="https://github.com/user-attachments/assets/aab3a00b-a535-4b92-8d91-ab923a63d99d" />
<img width="1302" height="220" alt="image" src="https://github.com/user-attachments/assets/616618ef-0f50-4860-816f-ab3bfd1ccaf7" />

---

## 📊 Resumen de la Iteración 8

| Fase | Responsables | Estado | Observaciones |
| :--- | :--- | :--- | :--- |
| Requisitos | [Miriam, Yasmine] | [x] | Análisis textual |
| Análisis | [Miriam, Yasmine] | [x] | Clases de análisis servidor y cliente |
| Diseño | [Miriam, Yasmine] | [x] | Clases y secuencia de diseño |
| Implementación | [Yasmine] | [x] | Código generado y revisado |
| Pruebas | [Miriam] | [x] | JUnit |

**⏱️ Horas previstas:** 25 h. **💰 Coste previsto:** 625 €. **📅 Inicio:** 20/11. **📅 Fin previsto:** 26/11. **📅 Fin real:** 29/11 (integrada el 24/11, PR #61, rehecha el 29/11, PR #84, y con la cobertura de pruebas mejorada el 30/11, PR #87). **🏷️ Versión del módulo:** 1.8.0.
**⏱️ Horas reales:** 48 h. **🔗 Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).