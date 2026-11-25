# 🔁 Iteración 8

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

<img width="560" height="381" alt="image" src="https://github.com/user-attachments/assets/b4685932-5be1-48cf-94f3-a14e8fab23fd" />

### Aplicación Cliente

<img width="597" height="382" alt="image" src="https://github.com/user-attachments/assets/b165ad3c-fa8a-4dec-a1f8-e25d8f68db3e" />

---

## Diseño

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

<img width="590" height="352" alt="image" src="https://github.com/user-attachments/assets/e0b8749d-db8e-41d7-8d24-3623fd1d3ea7" />

### Aplicación Cliente

<img width="686" height="332" alt="image" src="https://github.com/user-attachments/assets/7080fa5e-be44-4f03-9a53-27ddd5ad5293" />

**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor

<img width="717" height="311" alt="image" src="https://github.com/user-attachments/assets/8542a8e8-50e4-4047-a4ea-0e00948048c5" />

### Aplicación Cliente

<img width="395" height="265" alt="image" src="https://github.com/user-attachments/assets/6408b374-3a75-47a4-9d84-d9b7da87d3e1" />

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

### Diseño de casos de prueba

Casos diseñados utilizando clases de equivalencia, valores límite y conjetura de errores. No se prueban getters, setters ni aspectos puramente visuales de Swing, sino el comportamiento funcional del sistema.

**Servidor — `InformeServiceImplTest`**

| Nº | Técnica | Operación y datos | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Generar informe con rol TECNICO | Informe generado |
| 2 | Clase válida | Generar informe con rol ADMIN | Informe generado |
| 3 | Conjetura de errores | Rol en minúsculas | Informe generado |
| 4 | Conjetura de errores | Rol con espacios | Informe generado |
| 5 | Clase no válida | Rol nulo | Rechazado |
| 6 | Clase no válida | Rol distinto de TECNICO o ADMIN | Rechazado |
| 7 | Valor límite | ID de equipo igual a 0 | Rechazado |
| 8 | Clase no válida | ID de equipo negativo | Rechazado |
| 9 | Dato nulo | Descripción nula | Rechazado |
| 10 | Clase no válida | Descripción vacía | Rechazado |
| 11 | Clase no válida | Descripción formada solo por espacios | Rechazado |
| 12 | Clase no válida | Fecha con formato incorrecto | Rechazado |
| 13 | Clase no válida | Fecha vacía | Rechazado |
| 14 | Clase válida | Consultar informe existente | Informe recuperado |
| 15 | Conjetura de errores | Consultar con rol en minúsculas | Informe recuperado |
| 16 | Clase no válida | Consultar con rol inválido | Error de seguridad |
| 17 | Dato nulo | Consultar con rol nulo | Error de seguridad |
| 18 | Clase no válida | Consultar con ID negativo | Error de validación |
| 19 | Valor límite | Consultar con ID igual a 0 | Error de validación |

**Servidor HTTP — `InformeHttpHandlerTest`**

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Generar | Clase válida | Datos correctos y rol autorizado | HTTP 200 |
| Generar | Clase no válida | Rol no permitido | HTTP 403 |
| Generar | Clase no válida | ID de equipo no numérico | HTTP 403 |
| Consultar | Clase válida | Consulta correcta | HTTP 200 |
| Consultar | Clase no válida | ID de informe inválido | HTTP 403 |
| Consultar | Conjetura de errores | Consulta sin parámetros | HTTP 403 |
| Rutas | Conjetura de errores | Ruta inexistente | HTTP 404 |
| Arranque | Clase válida | Método `main` y creación del servidor | Servidor iniciado |

**Cliente — `ValidacionesInformesTest`**

| Nº | Técnica | Dato | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | ID positivo | Válido |
| 2 | Conjetura de errores | ID con espacios | Válido |
| 3 | Valor límite | ID igual a 0 | Rechazado |
| 4 | Clase no válida | ID negativo | Rechazado |
| 5 | Clase no válida | ID no numérico | Rechazado |
| 6 | Dato nulo | ID nulo | Rechazado |
| 7 | Clase válida | Texto correcto | Válido |
| 8 | Conjetura de errores | Texto con espacios | Válido |
| 9 | Clase no válida | Texto vacío | Rechazado |
| 10 | Dato nulo | Texto nulo | Rechazado |
| 11 | Clase válida | Fecha correcta | Válida |
| 12 | Clase válida | Fecha bisiesta válida | Válida |
| 13 | Clase no válida | Fecha imposible | Rechazada |
| 14 | Clase no válida | Formato incorrecto | Rechazado |
| 15 | Dato nulo | Fecha nula | Rechazada |
| 16 | Clase válida | Rol TECNICO | Permitido |
| 17 | Clase válida | Rol ADMIN | Permitido |
| 18 | Conjetura de errores | Rol con espacios o minúsculas | Permitido |
| 19 | Clase no válida | Rol no autorizado | Rechazado |
| 20 | Dato nulo | Rol nulo | Rechazado |

**Cliente — `InformesHttpClientTest`**

| Nº | Técnica | Caso | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Generar informe | Petición POST correcta |
| 2 | Clase válida | Consultar informe | Petición GET correcta |
| 3 | Conjetura de errores | Descripción con espacios | Parámetros codificados |
| 4 | Conjetura de errores | Caracteres UTF-8 | Codificación correcta |
| 5 | Conjetura de errores | Rol con espacios | URL codificada |
| 6 | Clase válida | Constructor normal | Cliente creado |
| 7 | Clase válida | Constructor parametrizado | Cliente creado |

**Cliente — `InformeGUITest`**

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Ventana | Clase válida | Constructor, tamaño y estado inicial | Ventana correcta |
| Componentes | Clase válida | Área de resultados no editable | Componente configurado |
| Generar | Clase válida | Informe correcto | Resultado mostrado |
| Consultar | Clase válida | Consulta correcta | Resultado mostrado |
| Seguridad | Clase no válida | Rol sin permisos al generar | Mensaje de acceso denegado |
| Seguridad | Clase no válida | Rol sin permisos al consultar | Mensaje de acceso denegado |
| Validaciones | Clase no válida | ID de equipo incorrecto | Mensaje de error |
| Validaciones | Clase no válida | Fecha incorrecta | Mensaje de error |
| Validaciones | Clase no válida | Descripción vacía | Mensaje de error |
| Validaciones | Clase no válida | ID de informe incorrecto | Mensaje de error |
| Comunicación | Conjetura de errores | Error de conexión al generar | Mensaje de conexión |
| Comunicación | Conjetura de errores | Error de conexión al consultar | Mensaje de conexión |
| Datos | Conjetura de errores | Valores con espacios | Datos recortados correctamente |
| Arranque | Clase válida | Método `main` | Ventana iniciada |
| Errores | Clase válida | Visualización de diálogos de error | Diálogo mostrado |


## Resultados en JUnit

### Cliente
Se ejecutaron satisfactoriamente las siguientes clases de prueba:
- InformeGUITest (15 pruebas)
- InformesHttpClientTest (7 pruebas)
- ValidacionesInformesTest (26 pruebas)

Total de pruebas ejecutadas en el cliente: 48 pruebas.

<img width="1412" height="132" alt="image" src="https://github.com/user-attachments/assets/b690572f-f06b-4268-b0f7-d992fc0276df" />

### Servidor
Se ejecutaron satisfactoriamente las siguientes clases de prueba:
- InformeHttpHandlerTest (8 pruebas)
- InformeServiceImplTest (19 pruebas)

Total de pruebas ejecutadas en el servidor: 27 pruebas.

<img width="1317" height="202" alt="image" src="https://github.com/user-attachments/assets/adb923c0-2127-4c8f-85ed-4bc84309e28e" />

Todos los test se han superado con éxito.

<img width="760" height="355" alt="image" src="https://github.com/user-attachments/assets/c753db65-0148-4a5e-b7ff-4faee397da81" />


### Comprobaciones realizadas

La validación del CDU08 se ha realizado principalmente mediante pruebas automatizadas desarrolladas con JUnit y ejecutadas mediante Maven (`mvn test`).

Además de la ejecución automática de los casos de prueba, se revisaron manualmente los resultados obtenidos en los informes JaCoCo para comprobar que:

- Todas las clases del cliente (`InformeGUI`, `InformesHttpClient` y `ValidacionesInformes`) eran ejecutadas durante las pruebas.
- Todas las clases del servidor (`InformeHttpHandler` e `InformeServiceImpl`) eran ejecutadas durante las pruebas.
- Se cubrían tanto escenarios correctos como escenarios de error.
- Se ejercitaban las validaciones de identificadores, fechas, descripciones y roles.
- Se comprobaba el comportamiento ante accesos no autorizados.
- Se verificaba la comunicación cliente-servidor mediante peticiones HTTP simuladas.
- Los métodos principales del módulo quedaban cubiertos y sin errores de ejecución.

La ejecución de los tests finalizó satisfactoriamente, sin fallos ni errores, obteniéndose además una alta cobertura de código mediante JaCoCo.

---

## 📊 Resumen de la Iteración 8

| Fase | Responsables | Estado | Observaciones |
| :--- | :--- | :--- | :--- |
| Requisitos | [Miriam, Yasmine] | [x] | Análisis textual |
| Análisis | [Miriam, Yasmine] | [x] | Clases de análisis servidor y cliente |
| Diseño | [Miriam, Yasmine] | [x] | Clases y secuencia de diseño |
| Implementación | [Yasmine] | [x] | Código generado y revisado |
| Pruebas | [Miriam] | [x] | JUnit |

⏱️ **Horas previstas:** 18h  
💰 **Coste previsto:** 450 € 
📅 **Duración prevista:** 5 días laborables (16–20 nov) 
**Horas reales:** 48
**Duración real:** 48

Planificación completa: [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n)