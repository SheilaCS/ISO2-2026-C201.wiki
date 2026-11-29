# 🔁 Iteración 2

## 📌 ¿Qué se ha realizado en la iteración 2?

El requisito funcional RF06 se realiza mediante el caso de uso **Solicitar Prueba Diagnóstica**, desarrollado por la pareja B (Miriam Gómez y Yasmine Hamzat). Tiene parte de **servidor** y parte de **cliente**, ambas implementadas en esta iteración del proyecto.

**RF06:** Solicitar/prescribir pruebas diagnósticas con indicación clínica y prioridad. Actor: médico. Forma parte de la fase de elaboración: define el punto de entrada de las pruebas al sistema.

**Dependencias:** depende de la gestión de pacientes (RF12) y de la configuración de parámetros del sistema (RF17). Entendemos por parámetros los tipos de pruebas que hay dentro del catálogo, los protocolos, horarios, etc. Estos requisitos funcionales de los que dependemos se desarrollarán en otras iteraciones del proyecto. 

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

<img width="1600" height="637" alt="image" src="https://github.com/user-attachments/assets/30f25f0e-17f8-4ffd-bf81-a1bf17a47836" />

---

## Análisis

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de análisis**

### Aplicación Servidor

<img width="320" height="353" alt="image" src="https://github.com/user-attachments/assets/f23819f6-ae42-4804-baee-7ed53c1b1f39" />

### Aplicación Cliente

<img width="310" height="164" alt="image" src="https://github.com/user-attachments/assets/7bc0e7be-91c1-4189-8629-e4dd896ebfad" />

---

## Diseño

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

<img width="759" height="376" alt="image" src="https://github.com/user-attachments/assets/8eba70cc-934c-4538-b6da-cebbf489d384" />

### Aplicación Cliente

<img width="827" height="322" alt="image" src="https://github.com/user-attachments/assets/0e9ec37e-14cb-4d95-9c83-4f5f973f6b45" />

**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor

<img width="377" height="246" alt="image" src="https://github.com/user-attachments/assets/b1363375-e649-40fb-8331-b484439fed6f" />


### Aplicación Cliente

<img width="395" height="267" alt="image" src="https://github.com/user-attachments/assets/08d277ec-8c43-44bd-a14b-9f8fe9507bb2" />

---

## Implementación

👤 **Realizado por: Yasmine Hamzat**

El cliente se ha implementado en Java Swing. La pantalla, las validaciones y la comunicación con el servidor se mantienen separadas, y el cliente se comunica con el servidor mediante peticiones HTTP.

### Aplicación Servidor

*   **Rama:** `feature/cdu02-solicitudes`
*   **Paquete:** `com.sescam.radiodiagnostico.solicitudes`
*   **Interfaz:** `ISolicitudService`
*   **Implementación:** `SolicitudServiceImpl`
*   **Servidor HTTP:** `SolicitudHttpHandler`

El servidor gestiona las solicitudes en memoria. Permite crear y consultar solicitudes, y devuelve un mensaje con el resultado de cada operación. Escucha en `127.0.0.1`, puerto `8083`.

**Reglas de negocio:** Los IDs deben ser enteros mayores que 0. El tipo de prueba no puede estar vacío. La prioridad debe ser estrictamente `URGENTE`, `PREFERENTE` u `ORDINARIO` (el sistema convierte automáticamente a mayúsculas para evitar errores).

| Operación | Método y ruta | Parámetros | Respuesta correcta | Respuesta si falla |
| :--- | :--- | :--- | :--- | :--- |
| Comprobar servidor | GET `/solicitudes` | – | Servidor de solicitudes SESCAM funcionando | – |
| Crear | POST `/solicitudes/crear` | idPaciente, tipoPrueba, prioridad | Solicitud creada correctamente | Error en los datos de la solicitud |
| Consultar | GET `/solicitudes/consultar?id=` | id | Datos de la solicitud | No existe una solicitud con ese ID |

### Aplicación Cliente

*   **Rama:** `feature/cdu02-solicitudes`
*   **Paquete:** `com.sescam.radiodiagnostico.cliente.solicitudes`
*   **Pantalla:** `SolicitudGUI`
*   **Validaciones:** `ValidacionesSolicitudes`
*   **Cliente HTTP:** `SolicitudHttpClient`

La ventana "SESCAM - Módulo de Solicitudes" tiene los campos ID Paciente, ID Solicitud, Tipo de Prueba y Prioridad, junto con los botones Crear Solicitud y Consultar Solicitud. El cliente valida los datos antes de enviarlos para no sobrecargar al servidor. `SolicitudHttpClient` envía peticiones GET para consultar y POST para crear, y devuelve el texto de la respuesta.

### Integración

La rama `feature/cdu02-solicitudes` reúne el cliente y el servidor. La integración se ha incorporado a `develop` mediante el Pull Request correspondiente.

Para ejecutarla: primero `SolicitudHttpHandler` (método `main`) y después `SolicitudGUI`.

---

## Pruebas

👤 **Realizado por: [Miriam Gómez]**

# Diseño de casos de prueba

## Cliente – SolicitudGUITest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Creación de la ventana con cliente simulado | Ventana creada correctamente |
| 2 | Clase válida | Creación de la ventana con constructor por defecto | Ventana creada correctamente |
| 3 | Clase válida | Área de resultados no editable | Área configurada como solo lectura |
| 4 | Clase válida | Crear solicitud correctamente | Solicitud enviada y resultado mostrado |
| 5 | Clase válida | Consultar solicitud correctamente | Resultado de la consulta mostrado |
| 6 | Clase válida | Envío correcto de todos los parámetros al cliente | Datos recibidos correctamente |
| 7 | Valor límite | Recorte de espacios en los campos de entrada | Datos enviados sin espacios sobrantes |
| 8 | Clase no válida | Usuario vacío | Mensaje solicitando credenciales |
| 9 | Clase no válida | Contraseña vacía | Mensaje solicitando credenciales |
| 10 | Clase no válida | ID de paciente no válido | Mensaje de validación |
| 11 | Clase no válida | Tipo de prueba vacío | Mensaje de validación |
| 12 | Clase no válida | Indicación clínica vacía | Mensaje de validación |
| 13 | Clase no válida | Justificación vacía | Mensaje de validación |
| 14 | Clase no válida | ID de solicitud no válido | Mensaje de validación |
| 15 | Conjetura de errores | Error HTTP al crear una solicitud | Mensaje de error mostrado |
| 16 | Conjetura de errores | Error HTTP al consultar una solicitud | Mensaje de error mostrado |
| 17 | Conjetura de errores | Error de conexión al crear | Mensaje de conexión mostrado |
| 18 | Conjetura de errores | Error de conexión al consultar | Mensaje de conexión mostrado |
| 19 | Clase válida | Ejecución del método main | Apertura correcta de la interfaz |

## Cliente – SolicitudHttpClientTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Crear solicitud mediante POST | Petición enviada correctamente |
| 2 | Clase válida | Consultar solicitud mediante GET | Petición enviada correctamente |
| 3 | Clase válida | Constructor por defecto | Cliente creado correctamente |
| 4 | Clase válida | Constructor parametrizado | Cliente creado correctamente |
| 5 | Valor límite | Credenciales válidas | Cabecera Authorization generada |
| 6 | Valor límite | Credenciales nulas | Gestión correcta de valores nulos |
| 7 | Clase válida | Respuesta HTTP satisfactoria (2xx) | Operación considerada correcta |

## Cliente – ValidacionesSolicitudesTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | ID positivo | Validación correcta |
| 2 | Clase no válida | ID igual a cero | Validación rechazada |
| 3 | Clase no válida | ID negativo | Validación rechazada |
| 4 | Clase no válida | ID no numérico | Validación rechazada |
| 5 | Clase válida | Texto válido | Validación correcta |
| 6 | Clase no válida | Texto vacío | Validación rechazada |
| 7 | Clase no válida | Texto compuesto solo por espacios | Validación rechazada |
| 8 | Clase válida | Prioridad URGENTE | Validación correcta |
| 9 | Clase válida | Prioridad PREFERENTE | Validación correcta |
| 10 | Clase válida | Prioridad ORDINARIO | Validación correcta |
| 11 | Clase no válida | Prioridad nula | Validación rechazada |
| 12 | Clase no válida | Prioridad vacía | Validación rechazada |
| 13 | Clase no válida | Prioridad no reconocida | Validación rechazada |

## Servidor – SolicitudServiceImplTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Crear solicitud correctamente | Solicitud almacenada correctamente |
| 2 | Clase válida | Generación de identificadores consecutivos | IDs incrementales |
| 3 | Clase válida | Consultar solicitud existente | Solicitud recuperada |
| 4 | Clase no válida | Consultar solicitud inexistente | Optional vacío |
| 5 | Clase no válida | Médico vacío | Excepción lanzada |
| 6 | Clase no válida | ID de paciente no numérico | Excepción lanzada |
| 7 | Clase no válida | ID de paciente menor o igual que cero | Excepción lanzada |
| 8 | Clase no válida | Tipo de prueba vacío | Excepción lanzada |
| 9 | Clase no válida | Indicación clínica vacía | Excepción lanzada |
| 10 | Clase no válida | Justificación vacía | Excepción lanzada |
| 11 | Clase no válida | Prioridad vacía | Excepción lanzada |
| 12 | Clase no válida | Prioridad incorrecta | Excepción lanzada |

## Servidor – SolicitudHttpHandlerTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Comprobación del servidor activo | HTTP 200 |
| 2 | Clase no válida | Ruta inexistente | HTTP 404 |
| 3 | Clase no válida | Petición sin autenticación | HTTP 401 |
| 4 | Clase no válida | Credenciales incorrectas | HTTP 401 |
| 5 | Clase no válida | Cabecera Authorization distinta de Basic | HTTP 401 |
| 6 | Clase no válida | Base64 inválido | HTTP 401 |
| 7 | Clase no válida | Credenciales sin separador ":" | HTTP 401 |
| 8 | Clase no válida | Usuario sin permiso SOLICITAR_PRUEBAS | HTTP 403 |
| 9 | Clase válida | Creación correcta de solicitud | HTTP 201 |
| 10 | Clase no válida | Error de validación al crear solicitud | HTTP 400 |
| 11 | Clase válida | Consulta correcta de solicitud | HTTP 200 |
| 12 | Clase no válida | Consulta de solicitud inexistente | HTTP 404 |
| 13 | Clase no válida | ID de solicitud inválido | HTTP 400 |
| 14 | Clase no válida | Consulta sin parámetro ID | HTTP 400 |
| 15 | Clase no válida | Parámetro HTTP incompleto | HTTP 400 |
| 16 | Conjetura de errores | Error interno del servicio | HTTP 500 |
| 17 | Clase válida | Creación programática del servidor | Servidor creado correctamente |
| 18 | Clase válida | Ejecución del método main | Servidor iniciado correctamente |

# Resultados de las pruebas (JUnit)

## Cliente

Para la validación del cliente del CDU2 se desarrollaron **39 pruebas automatizadas**:

- SolicitudGUITest: **19 pruebas**.
- SolicitudHttpClientTest: **7 pruebas**.
- ValidacionesSolicitudesTest: **13 pruebas**.

Todas las pruebas finalizaron correctamente, sin errores ni fallos.

La cobertura obtenida fue:

| Clase | Cobertura de instrucciones | Cobertura de ramas |
|---------|---------|---------|
| SolicitudGUI | 98 % | 94 % |
| SolicitudHttpClient | 98 % | 87 % |
| ValidacionesSolicitudes | 94 % | 100 % |
| SolicitudHttpClient.Respuesta | 100 % | 75 % |

La cobertura global del paquete `com.sescam.radiodiagnostico.cliente.solicitudes` alcanzó el **98 % de instrucciones** y el **93 % de ramas**.

Las pruebas validan la interfaz gráfica de gestión de solicitudes, la comunicación HTTP con el servidor y la validación de los datos introducidos por el usuario, incluyendo escenarios correctos, situaciones límite y condiciones de error.


<img width="1441" height="145" alt="image" src="https://github.com/user-attachments/assets/691fc894-7480-4040-867d-888fb33f200b" />
<img width="1340" height="231" alt="image" src="https://github.com/user-attachments/assets/b9aadc72-ee8f-40a8-a0cb-bb8d4d499480" />

## Servidor

Para la validación del servidor del CDU2 se desarrollaron **30 pruebas automatizadas**:

- SolicitudHttpHandlerTest: **18 pruebas**.
- SolicitudServiceImplTest: **12 pruebas**.

Todas las pruebas finalizaron correctamente, sin errores ni fallos.

La cobertura obtenida fue:

| Clase | Cobertura de instrucciones | Cobertura de ramas |
|---------|---------|---------|
| SolicitudHttpHandler | 96 % | 97 % |
| SolicitudServiceImpl | 99 % | 83 % |
| Solicitud | 100 % | N/A |
| Prioridad | 100 % | N/A |

La cobertura global del paquete `com.sescam.radiodiagnostico.solicitudes` alcanzó el **97 % de instrucciones** y el **94 % de ramas**.

Las pruebas verifican la gestión completa de solicitudes diagnósticas, incluyendo la validación de datos de entrada, el almacenamiento y consulta de solicitudes, la autenticación HTTP Basic, la autorización mediante permisos, el procesamiento de parámetros HTTP y la gestión de errores tanto funcionales como técnicos.

<img width="1376" height="95" alt="image" src="https://github.com/user-attachments/assets/536a1056-4ec1-49b4-a9ef-db3fa1c49e67" />
<img width="1272" height="257" alt="image" src="https://github.com/user-attachments/assets/e7985c55-ab7e-4784-92ad-5ef6a639a74d" />



---

## 📊 Resumen de la Iteración 2

| Fase | Responsables | Estado | Observaciones |
| :--- | :--- | :--- | :--- |
| Requisitos | [Miriam, Yasmine] | [x] | Análisis textual |
| Análisis | [Miriam, Yasmine] | [x] | Clases de análisis servidor y cliente |
| Diseño | [Miriam, Yasmine] | [x] | Clases y secuencia de diseño |
| Implementación | [Yasmine] | [x] | Código generado y revisado |
| Pruebas | [Miriam] | [x] | JUnit |

⏱️ **Horas previstas:** 25 h (requisitos 2, análisis 4, diseño 5, implementación 9, pruebas 5) 
💰 **Coste previsto:** 625 € 
📅 **Duración prevista:** 5 días laborables (9–13 nov) 
**Horas reales:** 12 horas aproximadamente 
**Duración real:** 4 días laborales (3-6 nov)

Planificación completa: [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n)