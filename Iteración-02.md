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

### Diseño de casos de prueba

Casos diseñados utilizando clases de equivalencia, valores límite y conjetura de errores. No se prueban getters ni setters, sino el comportamiento funcional del sistema.

**Servidor — `SolicitudServiceImplTest`**

| Nº | Técnica | Operación y datos | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Tipo de prueba válido y prioridad URGENTE | Solicitud aceptada |
| 2 | Clase válida | Tipo de prueba válido y prioridad PREFERENTE | Solicitud aceptada |
| 3 | Clase válida | Tipo de prueba válido y prioridad ORDINARIO | Solicitud aceptada |
| 4 | Conjetura de errores | Prioridad en minúsculas | Solicitud aceptada |
| 5 | Conjetura de errores | Prioridad con espacios | Solicitud aceptada |
| 6 | Clase no válida | Tipo de prueba nulo | Solicitud rechazada |
| 7 | Clase no válida | Tipo de prueba vacío | Solicitud rechazada |
| 8 | Clase no válida | Tipo de prueba con solo espacios | Solicitud rechazada |
| 9 | Clase no válida | Prioridad nula | Solicitud rechazada |
| 10 | Clase no válida | Prioridad vacía | Solicitud rechazada |
| 11 | Clase no válida | Prioridad con solo espacios | Solicitud rechazada |
| 12 | Clase no válida | Prioridad no permitida | Solicitud rechazada |
| 13 | Clase no válida | Prioridad desconocida | Solicitud rechazada |
| 14 | Conjetura de errores | ID de paciente nulo | Solicitud aceptada |
| 15 | Conjetura de errores | ID de paciente vacío | Solicitud aceptada |

**Servidor HTTP — `SolicitudHttpHandlerTest`**

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Crear | Clase válida | Solicitud con datos correctos | HTTP 200 |
| Crear | Clase no válida | Prioridad inválida | Mensaje de error |
| Consultar | Clase válida | Consulta correcta | HTTP 200 |
| Rutas | Conjetura de errores | Ruta inexistente | HTTP 404 |
| Parámetros | Conjetura de errores | Parámetros vacíos | Error de validación |

**Cliente — `ValidacionesSolicitudesTest`**

| Nº | Técnica | Dato | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | ID positivo | Válido |
| 2 | Conjetura de errores | ID con espacios | Válido |
| 3 | Valor límite | ID igual a 0 | Rechazado |
| 4 | Clase no válida | ID negativo | Rechazado |
| 5 | Clase no válida | ID vacío | Rechazado |
| 6 | Clase no válida | ID no numérico | Rechazado |
| 7 | Dato nulo | ID nulo | Rechazado |
| 8 | Clase válida | Texto correcto | Válido |
| 9 | Clase válida | Texto con espacios alrededor | Válido |
| 10 | Clase no válida | Texto vacío | Rechazado |
| 11 | Clase no válida | Texto con solo espacios | Rechazado |
| 12 | Dato nulo | Texto nulo | Rechazado |
| 13 | Clase válida | Prioridad URGENTE | Válida |
| 14 | Clase válida | Prioridad PREFERENTE | Válida |
| 15 | Clase válida | Prioridad ORDINARIO | Válida |
| 16 | Conjetura de errores | Prioridad en minúsculas | Válida |
| 17 | Conjetura de errores | Prioridad con espacios | Válida |
| 18 | Clase no válida | Prioridad vacía | Rechazada |
| 19 | Clase no válida | Prioridad con espacios únicamente | Rechazada |
| 20 | Clase no válida | Prioridad inválida | Rechazada |
| 21 | Dato nulo | Prioridad nula | Rechazada |
| 22 | Clase no válida | Prioridad no permitida | Rechazada |

**Cliente — `SolicitudHttpClientTest`**

| Nº | Técnica | Caso | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Crear solicitud | Petición POST correcta |
| 2 | Clase válida | Consultar solicitud | Petición GET correcta |
| 3 | Conjetura de errores | Tipo de prueba con espacios | Parámetros codificados correctamente |
| 4 | Conjetura de errores | Caracteres especiales y UTF-8 | Parámetros codificados correctamente |
| 5 | Clase válida | Constructor principal | Cliente creado correctamente |

**Cliente — `SolicitudGUITest`**

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Ventana | Clase válida | Creación de ventana y componentes | Ventana correcta |
| Componentes | Clase válida | Área de resultados no editable | Configuración correcta |
| Crear | Clase válida | Solicitud correcta | Resultado mostrado |
| Crear | Clase no válida | ID de paciente inválido | Mensaje de error |
| Crear | Clase no válida | Tipo de prueba vacío | Mensaje de error |
| Crear | Clase no válida | Prioridad inválida | Mensaje de error |
| Consultar | Clase válida | Consulta correcta | Resultado mostrado |
| Consultar | Clase no válida | ID de solicitud inválido | Mensaje de error |
| Comunicación | Conjetura de errores | Error de conexión al crear | Mensaje de conexión |
| Comunicación | Conjetura de errores | Error de conexión al consultar | Mensaje de conexión |
| Datos | Conjetura de errores | Campos con espacios | Datos normalizados correctamente |
| Validaciones | Clase no válida | Prioridad ORDINARIO | Tratada correctamente |
| Interfaz | Clase válida | Conservación de resultados tras error | Funcionamiento correcto |
| Arranque | Clase válida | Método `main` | Ventana iniciada |
| Errores | Clase válida | Visualización del diálogo de error | Diálogo mostrado |

La tabla agrupa varios tests relacionados bajo el mismo escenario funcional. En total se ejecutaron 17 pruebas automatizadas para SolicitudGUITest, todas superadas correctamente.

## Resultados JUnit.

### Servidor

Se ejecutaron satisfactoriamente las siguientes clases de prueba:

- SolicitudHttpHandlerTest (5 pruebas)
- SolicitudServiceImplTest (15 pruebas)

Total de pruebas ejecutadas en el servidor: 20 pruebas.

<img width="1363" height="90" alt="image" src="https://github.com/user-attachments/assets/0081ef40-3ef7-4b58-902e-a882934d8bf9" />


### Cliente

Se ejecutaron satisfactoriamente las siguientes clases de prueba:

- SolicitudGUITest (17 pruebas)
- SolicitudHttpClientTest (5 pruebas)
- ValidacionesSolicitudesTest (22 pruebas)

Total de pruebas ejecutadas en el cliente: 44 pruebas.

<img width="1437" height="152" alt="image" src="https://github.com/user-attachments/assets/419bcc4d-b00b-4e00-8983-57e29e091b12" />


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