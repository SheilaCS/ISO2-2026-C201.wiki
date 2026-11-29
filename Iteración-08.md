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
| 1 | Clase válida | Construcción de la ventana | Ventana creada |
| 2 | Clase válida | Área de resultados no editable | Campo configurado correctamente |
| 3 | Clase válida | Existencia de componentes gráficos | Componentes disponibles |
| 4 | Clase válida | Ejecución del método main | Apertura de la interfaz |
| 5 | Clase no válida | Credenciales vacías | Error controlado |
| 6 | Clase no válida | ID de paciente inválido | Error controlado |
| 7 | Clase no válida | ID de prueba inválido | Error controlado |
| 8 | Clase no válida | Contenido del informe vacío | Error controlado |
| 9 | Clase no válida | Referencias de imágenes inválidas | Error controlado |
| 10 | Clase válida | Mostrar respuesta correcta | Resultado mostrado |
| 11 | Clase no válida | Mostrar respuesta de error | Error mostrado |
| 12 | Clase no válida | Error de conexión al consultar informe | Error controlado |
| 13 | Clase no válida | Error de conexión al consultar informes del paciente | Error controlado |
| 14 | Clase válida | Creación correcta de informe | Operación ejecutada |
| 15 | Clase válida | Consulta correcta de informe | Operación ejecutada |
| 16 | Clase válida | Consulta correcta de informes del paciente | Operación ejecutada |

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

| Clase | Cobertura de instrucciones | Cobertura de ramas |
|---------|---------|---------|
| InformeGUI | 95 % | 90 % |
| InformesHttpClient | 100 % | 100 % |
| ValidacionesInformes | 100 % | 100 % |

- InformeGUITest: 16 pruebas
- InformesHttpClientTest: 11 pruebas
- ValidacionesInformesTest: 12 pruebas

**Total cliente: 39 pruebas**

<img width="1408" height="135" alt="image" src="https://github.com/user-attachments/assets/26171144-ed98-4bd7-a16c-bbc180d73d78" />
<img width="1333" height="226" alt="image" src="https://github.com/user-attachments/assets/b9084f16-9d3f-4c7e-a5aa-5b6c2ffc6b9b" />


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

⏱️ **Horas previstas:** 18h  
💰 **Coste previsto:** 450 € 
📅 **Duración prevista:** 5 días laborables (16–20 nov) 
**Horas reales:** 48
**Duración real:** 48

Planificación completa: [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n)