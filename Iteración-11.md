# 🔁 Iteración 11

📅 **Inicio previsto:** 27/11 · **Fin previsto:** 02/12 · **Fin real registrado:** 28/11 (con adelanto) · **Versión:** servidor y cliente 1.11.0 · **Release:** [v1.0.0 (MVP, adelantada)](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.0.0).

> La iteración se integró el 26/11 ([PR #72](https://github.com/SheilaCS/ISO2-2026-C201/pull/72)) y se corrigió el 28/11 ([PR #81](https://github.com/SheilaCS/ISO2-2026-C201/pull/81)), antes de su fin previsto. Las fechas previstas se mantienen sin cambios, como indica la Planificación.

### Horas y costes

⏱️ **Horas previstas:** 16 h.  
💰 **Coste previsto:** 400 € (16 h × 25 €/h).  
**Horas reales registradas:** 24 h.  
**Coste real registrado:** 600 € (24 h × 25 €/h).

## 📌 ¿Qué se ha realizado en la iteración 11?

El requisito funcional RF19 se desarrolla mediante el caso de uso CDU11 – Auditoría de actividades y accesos, correspondiente al registro y la consulta de las acciones que realizan los usuarios del Sistema Integral de Radiodiagnóstico e Imagen Médica del SESCAM.

RF19: Auditoría de actividades y accesos a datos clínicos.

Actor principal: Administrador.

Esta iteración forma parte de la fase de Construcción del Proceso Unificado de Desarrollo (PUD). Se han implementado tanto la parte de servidor como la parte de cliente.

Implementación: el servidor expone la interfaz `ISeguridadService`, implementada por `SeguridadServiceImpl`, y recibe las peticiones HTTP mediante `SeguridadHttpHandler`. Para conocer el rol de cada usuario y sus permisos utiliza `IRolesService`, del CDU10.

El cliente es una ventana Swing (`SeguridadGUI`) que valida los datos y se comunica con el servidor utilizando `SeguridadHttpClient`.

Las funcionalidades implementadas permiten registrar las acciones de los usuarios y consultar la auditoría del sistema.

Dependencias: esta iteración depende de la Iteración 1 (RF01, CDU1), Iniciar sesión, y de la Iteración 10 (RF18, CDU10), Gestionar roles y permisos. El servidor utiliza el servicio de autenticación del CDU1 para comprobar quién realiza cada petición, y el servicio de roles del CDU10 para obtener su rol y comprobar si tiene el permiso `CONSULTAR_AUDITORIA`.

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

<img width="842" height="348" alt="image" src="https://github.com/user-attachments/assets/09bfbe95-cc80-4064-830d-abe62664f3a7" />

---

## Análisis

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de análisis**

### Aplicación Servidor

<img width="799" height="320" alt="image" src="https://github.com/user-attachments/assets/de3ff4dc-3144-4bf8-b3e9-18594a49e535" />

### Aplicación Cliente

<img width="362" height="171" alt="image" src="https://github.com/user-attachments/assets/c4003360-fb41-476f-8453-49a06d202938" />

---

## Diseño

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

<img width="710" height="401" alt="image" src="https://github.com/user-attachments/assets/1b601a20-db60-45ba-a878-41ea1e778d23" />

### Aplicación Cliente

<img width="482" height="396" alt="image" src="https://github.com/user-attachments/assets/3197915a-ed0f-40f4-864a-956315dae510" />

**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor

<img width="745" height="377" alt="image" src="https://github.com/user-attachments/assets/72b0bbe8-d339-46da-94f6-6f0407abaf44" />

### Aplicación Cliente

<img width="719" height="367" alt="image" src="https://github.com/user-attachments/assets/838178c4-d084-4377-9e64-c9cdb9285d1f" />

---

## Implementación

👤 **Realizado por: [Yasmine Hamzat]**

La implementación se ha realizado en Java, utilizando una arquitectura cliente-servidor y comunicación mediante HTTP.

### Aplicación Servidor

- **Rama:** feature/cdu11-calidad-seguridad.
- **Paquete:** `com.sescam.radiodiagnostico.seguridad`.
- **Interfaz:** `ISeguridadService`.
- **Implementación:** `SeguridadServiceImpl`.
- **Servidor HTTP:** `SeguridadHttpHandler`.
- **Servicio de roles utilizado (CDU10):** `IRolesService`.

El servidor registra las acciones de los usuarios y permite consultar la auditoría.

Cada registro incluye la fecha y hora, el usuario, su rol, la acción realizada y los detalles.

El servidor utiliza el servicio de autenticación del CDU1 para identificar al usuario, y el servicio de roles del CDU10 para obtener su rol y comprobar el permiso `CONSULTAR_AUDITORIA`.

Los datos se mantienen en memoria, sin necesidad de una base de datos.

El servidor escucha por defecto en `127.0.0.1`, puerto `8087`.

### Reglas de negocio

- Todas las peticiones, salvo la comprobación del servidor, requieren usuario y contraseña.
- El usuario de cada registro es siempre el usuario autenticado, nunca un dato enviado por el cliente.
- El rol de cada registro se obtiene del servicio de roles del CDU10.
- Solo los usuarios con el permiso `CONSULTAR_AUDITORIA` pueden consultar la auditoría.
- Las consultas a la auditoría, tanto permitidas como denegadas, también quedan registradas.
- No se puede registrar una acción vacía.

[Código del servidor HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu11-calidad-seguridad/servidor/src/main/java/com/sescam/radiodiagnostico/seguridad/SeguridadHttpHandler.java).

[Código del servicio de auditoría](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu11-calidad-seguridad/servidor/src/main/java/com/sescam/radiodiagnostico/seguridad/SeguridadServiceImpl.java).

[Código de la interfaz del servicio](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu11-calidad-seguridad/servidor/src/main/java/com/sescam/radiodiagnostico/seguridad/ISeguridadService.java).

### Operaciones HTTP

| Operación | Método y ruta | Parámetros | Resultado esperado |
|---|---|---|---|
| Comprobar servidor | `GET /seguridad` | — | Servidor de auditoría funcionando |
| Registrar acción | `POST /seguridad/registrar` | `accion`, `detalles` | Acción registrada |
| Consultar auditoría | `GET /seguridad/logs` | — | Registros de auditoría |

El servidor devuelve respuestas HTTP indicando el resultado de cada operación.

Las peticiones sin acción producen un error 400, las credenciales incorrectas un error 401, los usuarios sin el permiso `CONSULTAR_AUDITORIA` un error 403 y las rutas inexistentes un error 404.

### Aplicación Cliente

- **Paquete:** `com.sescam.radiodiagnostico.cliente.seguridad`.
- **Pantalla:** `SeguridadGUI`.
- **Cliente HTTP:** `SeguridadHttpClient`.

El cliente se ha desarrollado mediante Java Swing.

La ventana "SESCAM - Auditoría de actividades y accesos (CDU11)" dispone de los siguientes campos:

- Usuario y contraseña.
- Acción a registrar.
- Detalles.

Las operaciones disponibles son:

1. **Registrar acción:** registra en la auditoría una acción del usuario autenticado.
2. **Ver auditoría:** muestra todos los registros de auditoría.

La interfaz valida los datos antes de enviarlos al servidor.

Los resultados de las operaciones se muestran en el área de texto situada debajo de los botones.

El cliente HTTP se encarga de construir las peticiones y procesar las respuestas recibidas.

[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu11-calidad-seguridad/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/seguridad/SeguridadGUI.java).

[Código del cliente HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/feature/cdu11-calidad-seguridad/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/seguridad/SeguridadHttpClient.java).

### Integración

La Iteración 11 incorpora la funcionalidad de Auditoría de actividades y accesos, desarrollada tanto en la aplicación cliente como en la aplicación servidor.

El código se desarrolló en la rama `feature/cdu11-calidad-seguridad` y se integró en `develop` mediante la [PR #XX](https://github.com/SheilaCS/ISO2-2026-C201/pull/XX).

El módulo de Auditoría utiliza el servicio de autenticación de la Iteración 1 para identificar al usuario y el servicio de roles de la Iteración 10 para obtener su rol y comprobar sus permisos. En esta iteración, el servidor de auditoría utiliza su propia copia en memoria de los roles y permisos; los cambios realizados desde la pantalla de Gestión de roles no se reflejan en él hasta que se aborde la conexión entre servidores en una iteración posterior.

Para ejecutar la aplicación, primero se inicia `SeguridadHttpHandler` (método `main`, puerto 8087) y, después, `SeguridadGUI` para abrir la interfaz gráfica.

Los enlaces al código permiten consultar las clases implementadas en el repositorio y verificar la correspondencia entre la documentación y la implementación.

---

## Pruebas

👤 **Realizado por: [Miriam Gómez]** 

### Clases de equivalencia

Para el diseño de las pruebas del CDU11 se han identificado las clases de equivalencia asociadas a los parámetros utilizados en las operaciones de auditoría y registro de actividad del sistema. Esta técnica permite agrupar valores de entrada que previsiblemente producirán el mismo comportamiento, reduciendo el número de casos necesarios para validar la funcionalidad sin disminuir significativamente la cobertura de pruebas.
Para cada clase se han seleccionado valores representativos que permiten verificar el comportamiento esperado del sistema. Además, se han considerado valores límite, especialmente en los casos de credenciales, códigos de respuesta HTTP y registros vacíos, así como valores de conjetura de errores, orientados a detectar fallos habituales relacionados con usuarios inexistentes, acciones vacías, autenticación incorrecta o cabeceras HTTP mal formadas.

Las siguientes tablas muestran las clases de equivalencia identificadas para cada parámetro y los valores seleccionados que posteriormente se utilizarán para construir los casos de prueba mediante la técnica de combinación pairwise.

| Parámetro | Clases de equivalencia | Valores seleccionados |
|------------|-----------------------|----------------------|
| usuario | Texto válido <br> Vacío o nulo | "admin" <br> "admin.demo" <br> "usuario" <br> "desconocido" <br> "" (v. límite) <br> " " (conjetura) <br> null (conjetura) |
| contraseña | Texto válido <br> Vacía o nula | "demo" <br> "" (v. límite) <br> null (conjetura) |
| accion | Texto válido <br> Vacía o nula | "LOGIN" <br> "" (v. límite) <br> null (conjetura) |
| detalles | Texto válido <br> Nulo | "correcto" <br> "ok" <br> null (v. límite) |
| credenciales | Válidas <br> Con espacios <br> Nulas o ausentes | ("admin.demo","demo") <br> (" admin.demo ","demo") (v. límite) <br> (null,null) (conjetura) <br> Sin cabecera Authorization (conjetura) |
| Authorization | Basic válida <br> Basic inválida <br> Ausente | "Basic ..." <br> "Basic ####" (conjetura) <br> Sin cabecera (conjetura) |
| token decodificado | usuario:clave <br> Formato incorrecto | "admin.demo:demo" <br> "textoSinDosPuntos" (conjetura) |
| permisos | Permitido <br> Denegado | true <br> false (conjetura) |
| rutaHTTP | Ruta válida <br> Ruta inexistente | "/seguridad" <br> "/seguridad/registrar" <br> "/seguridad/logs" <br> "/seguridad/ruta" (conjetura) |
| codigoHTTP | [200,299] <br> Fuera de [200,299] | 200 (v. límite) <br> 299 (v. límite) <br> 300 (v. límite) <br> 400 <br> 401 <br> 403 <br> 404 <br> 500 |
| registrosAuditoria | Sin registros <br> Con registros | [] (v. límite) <br> ["LOG 1"] |
| rolUsuario | Rol conocido <br> Rol desconocido | ADMINISTRADOR <br> DESCONOCIDO |
| consultaAuditoria | Permitida <br> Denegada | usuario="admin" <br> usuario="usuario" <br> usuario="" <br> usuario=" " <br> usuario=null |

### Combinación de valores de prueba: pairwise
Las siguientes tablas muestran los casos diseñados para las operaciones de registro de acciones de auditoría y consulta de registros de actividad, aplicando la técnica pairwise sobre los valores válidos y evaluando de forma independiente los escenarios de error.

#### Registrar acción
##### Casos con valores válidos

| Nº | Usuario | Acción | Detalles | Resultado esperado |
|----|----------|----------|----------|----------|
| 1 | admin | LOGIN | correcto | Acción registrada correctamente |
| 2 | admin.demo | LOGIN | ok | Acción registrada correctamente |
| 3 | desconocido | LOGIN | correcto | Acción registrada correctamente |
| 4 | admin | LOGIN | null | Acción registrada correctamente |

##### Casos de valores no válidos

| Nº | Usuario | Acción | Detalles | Resultado esperado |
|----|----------|----------|----------|----------|
| 5 | null | LOGIN | ok | Registro rechazado |
| 6 | "" | LOGIN | ok | Registro rechazado |
| 7 | " " | LOGIN | ok | Registro rechazado |
| 8 | admin | null | ok | Registro rechazado |
| 9 | admin | "" | ok | Registro rechazado |
| 10 | admin | " " | ok | Registro rechazado |
| 11 | admin | LOGIN | ok | Error de conexión |
| 12 | admin | LOGIN | ok | Error interno del servicio |
| 13 | admin | LOGIN | ok | HTTP 400 |

##### Pruebas que implementan estos casos

| Casos | Prueba |
|---------|---------|
| 1-4 | `registrarCorrectamente`, `testRegistrarCorrectamente`, `registrarAccion` |
| 5 | `usuarioNull` |
| 6-7 | `usuarioVacio` |
| 8 | `accionNull` |
| 9-10 | `accionVacia`, `accionEspacios` |
| 11 | `errorConexionRegistrar` |
| 12 | `testErrorInterno` |
| 13 | `testRegistrarSinAccion` |

#### Consultar auditoría
##### Casos con valores válidos

| Nº | Usuario | Permiso CONSULTAR_AUDITORIA | Registros | Resultado esperado |
|----|----------|----------|----------|----------|
| 1 | admin | Sí | LOG 1 | Logs recuperados correctamente |
| 2 | admin | Sí | Vacío | Mensaje informativo |
| 3 | admin.demo | Sí | LOG 1 | Logs recuperados correctamente |
| 4 | admin | Sí | Varios registros | Logs recuperados correctamente |

##### Casos con valores no válidos

| Nº | Usuario | Permiso CONSULTAR_AUDITORIA | Registros | Resultado esperado |
|----|----------|----------|----------|----------|
| 5 | null | No | - | Acceso denegado |
| 6 | "" | No | - | Acceso denegado |
| 7 | " " | No | - | Acceso denegado |
| 8 | usuario | No | - | Acceso denegado |
| 9 | Sin autenticación | - | - | HTTP 401 |
| 10 | Credenciales incorrectas | - | - | HTTP 401 |
| 11 | Base64 inválido | - | - | HTTP 401 |
| 12 | Sin separador ":" | - | - | HTTP 401 |
| 13 | Usuario autenticado sin permiso | No | - | HTTP 403 |
| 14 | Error interno del servicio | - | - | HTTP 500 |

##### Pruebas que implementan estos casos

| Casos | Prueba |
|---------|---------|
| 1-4 | `puedeConsultar`, `testConsultarLogsPermitido`, `logsConContenido`, `consultarLogsVacios` |
| 5 | `usuarioNullConsultar` |
| 6-7 | `usuarioVacioConsultar` |
| 8 | `noPuedeConsultar` |
| 9 | `testSinAutenticacion` |
| 10 | `testAutenticacionIncorrecta` |
| 11 | `cabeceraBase64Invalida` |
| 12 | `credencialesSinSeparador` |
| 13 | `testConsultarLogsDenegado` |
| 14 | `testErrorInterno` |

#### Casos de infraestructura HTTP

| Nº | Ruta | Autenticación | Resultado esperado |
|----|----------|----------|----------|
| 1 | /seguridad | No requerida | HTTP 200 |
| 2 | /seguridad/registrar | Correcta | HTTP 200 |
| 3 | /seguridad/logs | Correcta | HTTP 200 |
| 4 | /seguridad/ruta | Correcta | HTTP 404 |

##### Pruebas que implementan estos casos

| Casos | Prueba |
|---------|---------|
| 1 | `testServidorActivo` |
| 2 | `testRegistrarCorrectamente` |
| 3 | `testConsultarLogsPermitido` |
| 4 | `testRutaNoEncontrada` |

### Diseño de casos de prueba

**Cliente – SeguridadGUITest**

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Creación de la ventana | Ventana creada correctamente |
| 2 | Clase válida | Área de resultados no editable | Área configurada como solo lectura |
| 3 | Clase válida | Existencia de los componentes gráficos | Todos los componentes disponibles |
| 4 | Clase válida | Ejecución del método main | Apertura correcta de la interfaz |
| 5 | Clase de equivalencia | Usuario vacío | Se mantiene el contenido esperado |
| 6 | Conjetura de errores | Usuario y contraseña vacíos | Mensaje solicitando credenciales |
| 7 | Conjetura de errores | Acción vacía | Mensaje solicitando acción |
| 8 | Conjetura de errores | Error de conexión al registrar acción | Mensaje de error mostrado |
| 9 | Conjetura de errores | Error de conexión al consultar logs | Mensaje de error mostrado |
| 10 | Clase válida | Mostrar respuesta correcta | Mensaje mostrado correctamente |
| 11 | Clase válida | Mostrar respuesta de error | Mensaje de error mostrado |
| 12 | Clase válida | Consulta correcta de logs | Resultado mostrado |
| 13 | Clase válida | Registro correcto de acción | Resultado mostrado |
| 14 | Valor límite | Contraseña vacía | Solicitud de credenciales |

**Cliente – SeguridadHttpClientTest**

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Registrar acción | Petición POST correcta |
| 2 | Clase válida | Obtener logs | Petición GET correcta |
| 3 | Valor límite | Credenciales con espacios | Credenciales normalizadas |
| 4 | Valor límite | Credenciales nulas | Gestión correcta de valores nulos |
| 5 | Clase válida | Constructor por defecto | Cliente creado |
| 6 | Clase válida | Constructor parametrizado | Cliente creado |
| 7 | Valor límite | Respuesta 200 | Operación correcta |
| 8 | Valor límite | Respuesta 299 | Operación correcta |
| 9 | Valor límite | Respuesta 300 | Operación incorrecta |
| 10 | Clase no válida | Respuesta 403 | Operación incorrecta |
| 11 | Conjetura de errores | Registro de acción con parámetros nulos | Petición generada correctamente |

**Servidor – SeguridadServiceImplTest**

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Conjetura de errores | Constructor con servicio de roles nulo | Excepción lanzada |
| 2 | Clase válida | Registro correcto de auditoría | Registro almacenado |
| 3 | Clase no válida | Usuario nulo | Registro rechazado |
| 4 | Clase no válida | Usuario vacío | Registro rechazado |
| 5 | Clase no válida | Acción nula | Registro rechazado |
| 6 | Clase no válida | Acción vacía | Registro rechazado |
| 7 | Valor límite | Detalles nulos | Registro almacenado |
| 8 | Clase válida | Usuario sin rol conocido | Rol registrado como DESCONOCIDO |
| 9 | Clase válida | Usuario con rol conocido | Rol registrado correctamente |
| 10 | Clase válida | Usuario con permiso CONSULTAR_AUDITORIA | Acceso permitido |
| 11 | Clase no válida | Usuario sin permiso CONSULTAR_AUDITORIA | Acceso denegado |
| 12 | Clase no válida | Usuario nulo al consultar auditoría | Acceso denegado |
| 13 | Clase no válida | Usuario vacío al consultar auditoría | Acceso denegado |
| 14 | Valor límite | Consulta de logs vacíos | Lista vacía |
| 15 | Clase válida | Consulta de logs con registros | Registros recuperados |
| 16 | Conjetura de errores | Modificación de lista devuelta | Excepción de inmutabilidad |

**Servidor – SeguridadHttpHandlerTest**

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Comprobación de servidor activo | HTTP 200 |
| 2 | Clase no válida | Ruta inexistente | HTTP 404 |
| 3 | Clase no válida | Petición sin autenticación | HTTP 401 |
| 4 | Clase no válida | Credenciales incorrectas | HTTP 401 |
| 5 | Clase no válida | Cabecera Basic mal formada | HTTP 401 |
| 6 | Clase no válida | Credenciales sin separador ":" | HTTP 401 |
| 7 | Clase válida | Registro correcto de acción | HTTP 200 |
| 8 | Clase no válida | Registro sin acción válida | HTTP 400 |
| 9 | Clase válida | Consulta de auditoría autorizada | HTTP 200 |
| 10 | Clase válida | Consulta de auditoría sin registros | HTTP 200 con mensaje informativo |
| 11 | Clase no válida | Consulta sin permiso CONSULTAR_AUDITORIA | HTTP 403 |
| 12 | Clase no válida | Error interno del servicio | HTTP 500 |
| 13 | Clase válida | Creación programática del servidor | Servidor creado correctamente |
| 14 | Clase válida | Procesamiento de parámetros HTTP | Parámetros interpretados correctamente |

### Resultados de las pruebas (JUnit).

### Cliente
Para la validación del cliente del CDU11 se desarrollaron 25 pruebas automatizadas:

- SeguridadGUITest: 14 pruebas.
- SeguridadHttpClientTest: 11 pruebas.

Todas las pruebas finalizaron correctamente, sin errores ni fallos.

La cobertura obtenida fue:

| Clase | Cobertura de instrucciones |
|---------|---------|
| SeguridadGUI | 97 % |
| SeguridadHttpClient | 100 % |

La cobertura media del paquete cliente.seguridad supera el 98 %, validando tanto el comportamiento de la interfaz gráfica como la comunicación HTTP con el servidor de auditoría.

<img width="1412" height="87" alt="image" src="https://github.com/user-attachments/assets/def2eb88-0d0c-4c39-9357-81c8a438a8c8" />
<img width="1347" height="136" alt="image" src="https://github.com/user-attachments/assets/24132820-bfbf-489b-ab56-e263923234bd" />


### Servidor
Para la validación del servidor del CDU11 se desarrollaron 30 pruebas automatizadas:

- SeguridadHttpHandlerTest: 14 pruebas.
- SeguridadServiceImplTest: 16 pruebas.

Todas las pruebas finalizaron correctamente, sin errores ni fallos.

La cobertura obtenida fue:

| Clase | Cobertura de instrucciones | Cobertura de ramas |
|---------|---------|---------|
| SeguridadServiceImpl | 97 % | 93 % |
| SeguridadHttpHandler | 100 % | 87 % |

La cobertura global del paquete com.sescam.radiodiagnostico.seguridad alcanzó el 99 % de instrucciones y el 89 % de ramas.

Las pruebas verifican tanto la lógica de auditoría como el control de acceso basado en permisos, la autenticación HTTP Basic, el procesamiento de peticiones HTTP, la gestión de errores y la consulta protegida de registros de auditoría.

<img width="1356" height="110" alt="image" src="https://github.com/user-attachments/assets/b8c60a40-eaa0-4eaa-8fa8-e74b6b633b9b" />
<img width="1262" height="202" alt="image" src="https://github.com/user-attachments/assets/1bc4ac2d-05ec-472a-bd13-8412d5bf315b" />

---

## 📊 Resumen de la Iteración 11

| Fase | Responsables | Estado | Observaciones |
| :--- | :--- | :--- | :--- |
| Requisitos | [Miriam, Yasmine] | [x] | Análisis textual |
| Análisis | [Miriam, Yasmine] | [x] | Clases de análisis servidor y cliente |
| Diseño | [Miriam, Yasmine] | [x] | Clases y secuencia de diseño |
| Implementación | [Yasmine] | [x] | Código generado y revisado |
| Pruebas | [Miriam] | [x] | JUnit |

**⏱️ Horas previstas:** 16 h. **💰 Coste previsto:** 400 €. **📅 Inicio:** 27/11. **📅 Fin previsto:** 02/12. **📅 Fin real:** 28/11 (integrada el 26/11, PR #72, y corregida el 28/11, PR #81). **🏷️ Versión del módulo:** 1.11.0.
**⏱️ Horas reales:** 24 h. **🔗 Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).