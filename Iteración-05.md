# 🔁 Iteración 5

📅 **Inicio previsto:** 16/11 · **Fin previsto:** 19/11 · **Fin real registrado:** 29/11 (con retraso) · **Versión:** servidor y cliente 1.4.0 · **Release:** [v1.0.0 (MVP)](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.0.0).

> La iteración se integró el 24/11 ([PR #60](https://github.com/SheilaCS/ISO2-2026-C201/pull/60)) y se corrigió el 29/11 ([PR #83](https://github.com/SheilaCS/ISO2-2026-C201/pull/83)); la fecha real es la de la corrección. Las fechas previstas se mantienen sin cambios, como indica la Planificación.

### Horas y costes

⏱️ **Horas previstas:** 20 h.  
💰 **Coste previsto:** 500 € (20 h × 25 €/h).  
**Horas reales registradas:** 16 h.  
**Coste real registrado:** 400 € (16 h × 25 €/h).

## 📌 ¿Qué se ha realizado en la iteración 5?

El requisito funcional **RF17** se realiza mediante el caso de uso **CDU5 – Configurar Parámetros del Sistema**, desarrollado por la **pareja B (Miriam Gómez y Yasmine Hamzat)**. Tiene parte de servidor y parte de cliente, y ambas se han implementado en esta iteración.

**RF17:** Configurar parámetros del sistema (tipos de prueba, protocolos, horarios, políticas de citación y prioridades). Actor: administrador. Forma parte de la fase de elaboración: establece la configuración base que afecta a todo el sistema.

**Implementación:** el servidor expone la interfaz `IParametroService`, implementada por `ParametroServiceImpl`, y recibe las peticiones por HTTP a través de `ParametroHttpHandler`. El cliente es una ventana Swing (`ParametroGUI`) que usa `ParametrosHttpClient`. Los parámetros se guardan en memoria.

**Dependencias:** depende de la gestión de roles y permisos (RF18) para asegurar que solo el administrador pueda modificar la configuración. Como esa parte se desarrolla en otra iteración, de momento trabajamos con la interfaz acordada.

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

<img width="800" height="589" alt="analisistextual" src="https://github.com/user-attachments/assets/7d29d043-e9cc-4558-9de1-13be2a9fb1bf" />

---

## Análisis

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de análisis**

### Aplicación Servidor

<img width="536" height="352" alt="image" src="https://github.com/user-attachments/assets/140e2045-1561-45c1-b096-a1fdc673907a" />

### Aplicación Cliente

<img width="351" height="164" alt="image" src="https://github.com/user-attachments/assets/34dff7fb-b621-40d2-83be-8be853aeb363" />

---

## Diseño

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

<img width="810" height="382" alt="image" src="https://github.com/user-attachments/assets/898d8e44-886c-45bb-b908-b3ea79d87f0e" />

### Aplicación Cliente

<img width="827" height="325" alt="image" src="https://github.com/user-attachments/assets/fe362dc4-2437-41f9-886f-78350a9e1992" />

**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor

<img width="612" height="324" alt="image" src="https://github.com/user-attachments/assets/f67d5e9c-11a3-467b-872f-3f221ad0ef8f" />

### Aplicación Cliente

<img width="545" height="370" alt="image" src="https://github.com/user-attachments/assets/fc93c84c-703d-4f49-9a61-9c6757406ac3" />

---

## Implementación

👤 **Realizado por: Yasmine Hamzat**

El cliente se ha implementado en Java Swing. La pantalla, las validaciones y la comunicación con el servidor se mantienen separadas, y el cliente se comunica con el servidor mediante peticiones HTTP.

### Aplicación Servidor

*   **Rama:** `feature/cdu05-parametros-definitiva`
*   **Paquete:** `com.sescam.radiodiagnostico.parametros`
*   **Interfaz:** `IParametroService`
*   **Implementación:** `ParametroServiceImpl`
*   **Servidor HTTP:** `ParametroHttpHandler`

El servidor gestiona los parámetros en memoria. Permite guardar y consultar parámetros, y devuelve un mensaje con el resultado de cada operación. Escucha en `127.0.0.1`, puerto `8084`.

**Reglas de negocio:** La clave del parámetro no puede estar vacía. El servidor valida los datos antes de guardarlos en memoria para evitar inconsistencias.

| Operación | Método y ruta | Parámetros | Respuesta correcta | Respuesta si falla |
| :--- | :--- | :--- | :--- | :--- |
| Comprobar servidor | GET `/parametros` | – | Servidor de parámetros SESCAM funcionando | – |
| Guardar | POST `/parametros/guardar` | clave, valor | Parámetro guardado correctamente | Error al guardar el parámetro |
| Consultar | GET `/parametros/consultar?clave=` | clave | Valor del parámetro | No existe el parámetro |

### Aplicación Cliente

*   **Rama:** `feature/cdu05-parametros`
*   **Paquete:** `com.sescam.radiodiagnostico.cliente.parametros`
*   **Pantalla:** `ParametroGUI`
*   **Validaciones:** `ValidacionesParametros`
*   **Cliente HTTP:** `ParametrosHttpClient`

La ventana "SESCAM - Configuración de Parámetros" tiene los campos Clave del parámetro y Valor, y los botones Guardar y Consultar. El cliente valida los datos antes de enviarlos para no sobrecargar al servidor. `ParametrosHttpClient` envía peticiones GET para consultar y POST para guardar, y devuelve el texto de la respuesta.

### Integración

La rama `feature/cdu05-parametros` reúne el cliente y el servidor. La integración se ha incorporado a `develop` mediante el Pull Request correspondiente.

Para ejecutarla: primero `ParametroHttpHandler` (método `main`) y después `ParametroGUI`.

---

## Pruebas

👤 **Realizado por: [Miriam Gómez]**

### Clases de equivalencia

Para el diseño de las pruebas del CDU5 se han identificado las clases de equivalencia de los parámetros de entrada utilizados tanto en la interfaz cliente como en los servicios y controladores HTTP del servidor.
Esta técnica permite agrupar valores que se espera que produzcan un comportamiento equivalente, reduciendo el número de pruebas necesarias sin disminuir significativamente la capacidad de detección de defectos. Para cada clase se han seleccionado uno o varios valores representativos.
Además, se han incluido valores límite, correspondientes a los extremos de los rangos válidos, y valores obtenidos mediante conjetura de errores, orientados a detectar fallos habituales como campos vacíos, valores nulos, categorías inexistentes, credenciales incorrectas o códigos de respuesta inesperados.

La siguiente tabla muestra las clases de equivalencia identificadas y los valores seleccionados para el diseño de los casos de prueba automatizados.

| Parámetro | Clases de equivalencia | Valores seleccionados |
|------------|-----------------------|----------------------|
| usuario | Texto válido <br> Vacío | "admin" <br> "admin.demo" <br> "" (v. límite) |
| contraseña | Texto válido <br> Vacía | "demo" <br> "" (v. límite) |
| categoria | Categoría válida <br> Categoría inválida | "TIPO_PRUEBA" <br> "PRIORIDAD" <br> "prioridad" (v. límite) <br> "" (v. límite) <br> null (conjetura) <br> "XXXX" (conjetura) |
| claveParametro | Texto válido <br> Texto vacío o nulo | "RM" <br> "A" <br> "B" <br> "clave" <br> "NO_EXISTE" <br> "" (v. límite) <br> " " (conjetura) <br> null (conjetura) |
| valor | Texto válido <br> Texto vacío o nulo | "Resonancia" <br> "Valor1" <br> "Valor2" <br> "1" <br> "2" <br> "x" <br> "" (v. límite) <br> " " (conjetura) <br> null (conjetura) |
| texto | Texto válido <br> Texto vacío o nulo | "Resonancia" <br> "" (v. límite) <br> "   " (conjetura) <br> null (conjetura) |
| credenciales | Usuario y contraseña válidos <br> Credenciales nulas o ausentes | ("admin.demo","demo") <br> (null,null) (conjetura) <br> Sin cabecera Authorization (conjetura) |
| permisos | Usuario autorizado <br> Usuario sin permiso | true <br> false (conjetura) |
| rutaHTTP | Ruta válida <br> Ruta inexistente | "/parametros" <br> "/parametros/guardar" <br> "/parametros/consultar" <br> "/parametros/listar" <br> "/parametros/x" (conjetura) |
| codigoHTTP | [200,299] <br> Fuera de [200,299] | 200 (v. límite) <br> 299 (v. límite) <br> 300 (v. límite) <br> 400 <br> 401 <br> 403 <br> 404 <br> 500 |
| existenciaParametro | Parámetro existente <br> Parámetro inexistente | "RM" existente <br> "NO_EXISTE" (conjetura) |
| listadoCategoria | Categoría con parámetros <br> Categoría sin parámetros <br> Categoría nula | {RM=Resonancia,TAC=Tomografia} <br> {} (v. límite) <br> null (conjetura) |

### Combinación de valores de prueba: Pairwise
Una vez identificadas las clases de equivalencia y seleccionados los valores representativos de cada parámetro, es necesario combinarlos para construir los casos de prueba. Probar todas las combinaciones posibles mediante producto cartesiano generaría un número elevado de escenarios, muchos de ellos redundantes, dificultando el mantenimiento de las pruebas sin aportar una mejora significativa en la detección de defectos.

Para reducir el número de casos sin perder efectividad se ha aplicado la técnica pairwise (todos los pares). Esta técnica garantiza que cada combinación posible de valores entre cualquier pareja de parámetros aparezca al menos una vez durante las pruebas. Diversos estudios muestran que una gran parte de los defectos se producen por la interacción entre dos parámetros, por lo que esta estrategia permite obtener una buena cobertura con un conjunto reducido de casos.

Se han aplicado las siguientes reglas:

* Los valores válidos y los valores límite válidos se combinan mediante pairwise.
* Los valores no válidos se prueban individualmente, manteniendo el resto de parámetros con valores válidos.
* Cada caso de error contiene un único valor incorrecto para evitar que distintos fallos puedan ocultarse entre sí.
* Los resultados esperados se obtienen a partir de las reglas funcionales definidas para la gestión de parámetros de configuración.

Las siguientes tablas muestran los casos diseñados para las operaciones de guardar, consultar y listar parámetros.

#### Guardar parámetro
##### Casos con valores válidos

| Nº | Usuario | Categoría | Clave | Valor | Resultado esperado |
|----|----------|----------|----------|----------|----------|
| 1 | admin | TIPO_PRUEBA | RM | Resonancia | Parámetro guardado correctamente |
| 2 | admin | PRIORIDAD | A | 1 | Parámetro guardado correctamente |
| 3 | admin.demo | TIPO_PRUEBA | B | 2 | Parámetro guardado correctamente |
| 4 | admin.demo | PRIORIDAD | clave | Valor1 | Parámetro guardado correctamente |

##### Casos con un valor no válido

| Nº | Usuario | Categoría | Clave | Valor | Resultado esperado |
|----|----------|----------|----------|----------|----------|
| 5 | **""** | TIPO_PRUEBA | RM | Resonancia | Solicitud de credenciales |
| 6 | admin | TIPO_PRUEBA | RM | Resonancia | Contraseña obligatoria |
| 7 | admin | **null** | RM | Resonancia | Categoría no válida |
| 8 | admin | **""** | RM | Resonancia | Categoría no válida |
| 9 | admin | **XXXX** | RM | Resonancia | Categoría no válida |
| 10 | admin | TIPO_PRUEBA | **null** | Resonancia | Clave no válida |
| 11 | admin | TIPO_PRUEBA | **""** | Resonancia | Clave no válida |
| 12 | admin | TIPO_PRUEBA | **" "** | Resonancia | Clave no válida |
| 13 | admin | TIPO_PRUEBA | RM | **null** | Valor no válido |
| 14 | admin | TIPO_PRUEBA | RM | **""** | Valor no válido |
| 15 | admin | TIPO_PRUEBA | RM | **" "** | Valor no válido |
| 16 | admin | TIPO_PRUEBA | RM | Resonancia | Error HTTP 400 |
| 17 | admin | TIPO_PRUEBA | RM | Resonancia | Error de conexión |

##### Pruebas que implementan estos casos

| Casos | Prueba |
|---------|---------|
| 1-4 | `testGuardarCorrecto`, `testGuardarParametro`, `testActualizarParametro` |
| 5 | `testUsuarioVacio` |
| 6 | `testClaveAccesoVacia` |
| 7 | `testCategoriaNula` |
| 8-9 | `testCategoriaVacia`, `testCategoriaIncorrecta` |
| 10 | `testClaveNula` |
| 11 | `testClaveVacia`, `testConsultarClaveVacia` |
| 12 | `testClaveVacia` |
| 13 | `testValorNulo` |
| 14 | `testValorVacio` |
| 15 | `testValorVacio` |
| 16 | `testGuardarErrorHttp`, `testGuardarErrorValidacion` |
| 17 | `testGuardarErrorConexion` |

#### Consultar parámetro
##### Casos con valores válidos

| Nº | Categoría | Clave | Existencia | Resultado esperado |
|----|----------|----------|----------|----------|
| 1 | TIPO_PRUEBA | RM | Existe | Valor recuperado correctamente |
| 2 | PRIORIDAD | A | Existe | Valor recuperado correctamente |
| 3 | TIPO_PRUEBA | NO_EXISTE | No existe | Optional vacío |
| 4 | PRIORIDAD | clave | Existe | Valor recuperado correctamente |

##### Casos con un valor no válido

| Nº | Categoría | Clave | Existencia | Resultado esperado |
|----|----------|----------|----------|----------|
| 5 | null | RM | - | Optional vacío |
| 6 | TIPO_PRUEBA | "" | - | Optional vacío |
| 7 | "" | RM | - | Categoría no válida |
| 8 | XXXX | RM | - | Categoría no válida |
| 9 | TIPO_PRUEBA | RM | Existe | Error HTTP 404 |
| 10 | TIPO_PRUEBA | RM | Existe | Error de conexión |

##### Pruebas que implementan estos casos

| Casos | Prueba |
|---------|---------|
| 1-4 | `testConsultarCorrecto`, `testConsultarParametro`, `testObtenerParametroExistente`, `testParametroInexistente` |
| 5 | `testObtenerCategoriaNula` |
| 6 | `testObtenerClaveVacia`, `testConsultarClaveVacia` |
| 7-8 | `testCategoriaVacia`, `testCategoriaIncorrecta` |
| 9 | `testConsultarErrorHttp`, `testConsultarInexistente` |
| 10 | `testConsultarErrorConexion` |

#### Listar parámetros
##### Casos con valores válidos

| Nº | Categoría | Contenido categoría | Resultado esperado |
|----|----------|----------|----------|
| 1 | TIPO_PRUEBA | {RM=Resonancia} | Lista mostrada correctamente |
| 2 | PRIORIDAD | {A=1,B=2} | Lista mostrada correctamente |
| 3 | TIPO_PRUEBA | {RM=Resonancia,TAC=Tomografia} | Lista mostrada correctamente |
| 4 | TIPO_PRUEBA | {} | Lista vacía |

##### Casos con un valor no válido

| Nº | Categoría | Contenido categoría | Resultado esperado |
|----|----------|----------|----------|
| 5 | null | - | Lista vacía |
| 6 | XXXX | - | Categoría no válida |
| 7 | TIPO_PRUEBA | - | Error HTTP 500 |
| 8 | TIPO_PRUEBA | - | Error de conexión |
| 9 | TIPO_PRUEBA | - | HTTP 401 |
| 10 | TIPO_PRUEBA | - | HTTP 403 |
| 11 | /parametros/x | - | HTTP 404 |

##### Pruebas que implementan estos casos

| Casos | Prueba |
|---------|---------|
| 1-4 | `testListarCorrecto`, `testListarParametros`, `testListarVacia`, `testListarOrdenados` |
| 5 | `testListarCategoriaNula` |
| 6 | `testCategoriaIncorrecta` |
| 7 | `testListarErrorHttp` |
| 8 | `testListarErrorConexion` |
| 9 | `testSinCredenciales` |
| 10 | `testSinPermiso` |
| 11 | `testRutaDesconocida` |

### Diseño de casos de prueba

#### Cliente – ParametroGUITest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Creación de la ventana con cliente simulado | Ventana creada correctamente |
| 2 | Clase válida | Creación de la ventana con constructor por defecto | Ventana creada correctamente |
| 3 | Clase válida | Área de resultados no editable | Área configurada como solo lectura |
| 4 | Clase válida | Guardar parámetro correctamente | Resultado mostrado correctamente |
| 5 | Clase válida | Consultar parámetro correctamente | Resultado mostrado correctamente |
| 6 | Clase válida | Listar parámetros de una categoría | Resultado mostrado correctamente |
| 7 | Clase válida | Comprobación de las categorías disponibles | Categorías cargadas correctamente |
| 8 | Clase no válida | Usuario vacío | Solicitud de credenciales |
| 9 | Clase no válida | Contraseña vacía | Solicitud de credenciales |
| 10 | Clase no válida | Clave de parámetro vacía al guardar | Mensaje de validación mostrado |
| 11 | Clase no válida | Valor vacío al guardar | Mensaje de validación mostrado |
| 12 | Clase no válida | Clave vacía al consultar | Mensaje de validación mostrado |
| 13 | Conjetura de errores | Error HTTP al guardar | Mensaje de error mostrado |
| 14 | Conjetura de errores | Error HTTP al consultar | Mensaje de error mostrado |
| 15 | Conjetura de errores | Error HTTP al listar | Mensaje de error mostrado |
| 16 | Conjetura de errores | Error de conexión al guardar | Mensaje de conexión mostrado |
| 17 | Conjetura de errores | Error de conexión al consultar | Mensaje de conexión mostrado |
| 18 | Conjetura de errores | Error de conexión al listar | Mensaje de conexión mostrado |
| 19 | Clase válida | Mostrar diálogo original de error | Diálogo mostrado correctamente |
| 20 | Clase válida | Ejecución del método main | Apertura correcta de la interfaz |

#### Cliente – ParametrosHttpClientTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Constructor por defecto | Cliente creado correctamente |
| 2 | Clase válida | Constructor parametrizado | Cliente creado correctamente |
| 3 | Clase válida | Guardar parámetro mediante POST | Petición enviada correctamente |
| 4 | Clase válida | Consultar parámetro mediante GET | Petición enviada correctamente |
| 5 | Clase válida | Listar parámetros mediante GET | Petición enviada correctamente |
| 6 | Valor límite | Credenciales nulas | Gestión correcta de valores nulos |
| 7 | Clase válida | Envío de cabecera Authorization | Cabecera generada correctamente |
| 8 | Clase válida | Respuesta HTTP 200 | Operación correcta |
| 9 | Valor límite | Respuesta HTTP 299 | Operación correcta |
| 10 | Valor límite | Respuesta HTTP 300 | Operación incorrecta |
| 11 | Clase no válida | Respuesta HTTP 404 | Operación incorrecta |
| 12 | Valor límite | Codificación de espacios en parámetros | Espacios convertidos a %20 |

#### Cliente – ValidacionesParametrosTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Texto válido | Validación correcta |
| 2 | Clase no válida | Texto nulo | Validación rechazada |
| 3 | Clase no válida | Texto vacío | Validación rechazada |
| 4 | Clase no válida | Texto formado solo por espacios | Validación rechazada |
| 5 | Clase válida | Categoría TIPO_PRUEBA | Validación correcta |
| 6 | Clase válida | Categoría PRIORIDAD | Validación correcta |
| 7 | Clase válida | Categoría en minúsculas | Validación correcta |
| 8 | Clase no válida | Categoría vacía | Validación rechazada |
| 9 | Clase no válida | Categoría nula | Validación rechazada |
| 10 | Clase no válida | Categoría inexistente | Validación rechazada |

#### Servidor – ParametroServiceImplTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Guardar parámetro correctamente | Parámetro almacenado |
| 2 | Clase válida | Actualizar parámetro existente | Valor actualizado |
| 3 | Clase válida | Obtener parámetro existente | Valor recuperado correctamente |
| 4 | Clase no válida | Categoría nula al guardar | Excepción lanzada |
| 5 | Clase no válida | Clave nula | Excepción lanzada |
| 6 | Clase no válida | Clave vacía | Excepción lanzada |
| 7 | Clase no válida | Valor nulo | Excepción lanzada |
| 8 | Clase no válida | Valor vacío | Excepción lanzada |
| 9 | Clase válida | Obtener parámetro inexistente | Optional vacío |
| 10 | Clase válida | Obtener parámetro con categoría nula | Optional vacío |
| 11 | Clase válida | Obtener parámetro con clave vacía | Optional vacío |
| 12 | Clase válida | Listar categoría vacía | Lista vacía |
| 13 | Clase válida | Listar parámetros ordenados | Lista ordenada por clave |

#### Servidor – ParametroHttpHandlerTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|----|----------|----------------|-------------------|
| 1 | Clase válida | Comprobación de servidor activo | HTTP 200 |
| 2 | Clase no válida | Ruta inexistente | HTTP 404 |
| 3 | Clase no válida | Petición sin autenticación | HTTP 401 |
| 4 | Clase no válida | Usuario sin permiso CONFIGURAR_PARAMETROS | HTTP 403 |
| 5 | Clase válida | Guardar parámetro correctamente | HTTP 200 |
| 6 | Clase no válida | Error de validación al guardar | HTTP 400 |
| 7 | Clase válida | Consultar parámetro existente | HTTP 200 |
| 8 | Clase no válida | Consultar parámetro inexistente | HTTP 404 |
| 9 | Clase válida | Listar parámetros de una categoría | HTTP 200 |
| 10 | Clase válida | Listar categoría sin parámetros | HTTP 200 |

### Resultados JUnit
---
#### Servidor
Para la validación del servidor del CDU5 se desarrollaron **23 pruebas automatizadas**:

- ParametroHttpHandlerTest: **10 pruebas**.
- ParametroServiceImplTest: **13 pruebas**.

Todas las pruebas finalizaron correctamente, sin errores ni fallos.

La cobertura obtenida fue:

| Clase | Cobertura de instrucciones | Cobertura de ramas |
|---------|---------|---------|
| ParametroHttpHandler | 82 % | 81 % |
| ParametroServiceImpl | 100 % | 100 % |
| CategoriaParametro | 100 % | N/A |

La cobertura global del paquete `com.sescam.radiodiagnostico.parametros` alcanzó el **85 % de instrucciones** y el **85 % de ramas**.

Las pruebas verifican la gestión completa de la configuración de parámetros del sistema, incluyendo almacenamiento y actualización de parámetros, consultas, listados por categoría, autenticación HTTP Basic, control de permisos, validación de datos de entrada y gestión de errores de servicio.

<img width="1367" height="97" alt="image" src="https://github.com/user-attachments/assets/fc771974-c271-44e9-98d8-bac66ea866f8" />
<img width="1287" height="231" alt="image" src="https://github.com/user-attachments/assets/67001d31-c36f-4c36-9dd0-18101da021dc" />


#### Cliente
Para la validación del cliente del CDU5 se desarrollaron **42 pruebas automatizadas**:

- ParametroGUITest: **20 pruebas**.
- ParametrosHttpClientTest: **12 pruebas**.
- ValidacionesParametrosTest: **10 pruebas**.

Todas las pruebas finalizaron correctamente, sin errores ni fallos.

La cobertura obtenida fue:

| Clase | Cobertura de instrucciones | Cobertura de ramas |
|---------|---------|---------|
| ParametroGUI | 97 % | 92 % |
| ParametrosHttpClient | 98 % | 87 % |
| ValidacionesParametros | 100 % | 100 % |
| ParametrosHttpClient.Respuesta | 100 % | 75 % |

La cobertura global del paquete `com.sescam.radiodiagnostico.cliente.parametros` alcanzó el **97 % de instrucciones** y el **91 % de ramas**.

Las pruebas validan la interfaz gráfica de configuración de parámetros, la comunicación HTTP con el servidor y las validaciones de entrada realizadas en el cliente, incluyendo escenarios válidos, situaciones límite y condiciones de error.

<img width="1440" height="132" alt="image" src="https://github.com/user-attachments/assets/26dd536e-80d6-4397-a5bc-a31d1c5dce06" />
<img width="1366" height="253" alt="image" src="https://github.com/user-attachments/assets/3dd2d8b3-5334-41e7-b136-5ca724b11e37" />


---

## 📊 Resumen de la Iteración 5

| Fase | Responsables | Estado | Observaciones |
| :--- | :--- | :--- | :--- |
| Requisitos | Miriam, Yasmine | Hecho | Análisis textual |
| Análisis | Miriam, Yasmine | Hecho | Clases de análisis servidor y cliente |
| Diseño | Miriam, Yasmine | Hecho | Clases y secuencia de diseño |
| Implementación | Yasmine | Hecho | Código generado y revisado |
| Pruebas | Miriam | Pendiente | JUnit (en proceso) |

**⏱️ Horas previstas:** 20 h. **💰 Coste previsto:** 500 €. **📅 Inicio:** 16/11. **📅 Fin previsto:** 19/11. **📅 Fin real:** 29/11 (integrada el 24/11, PR #60, y corregida el 29/11, PR #83). **🏷️ Versión del módulo:** 1.4.0.
**⏱️ Horas reales:** 16 h. **🔗 Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).