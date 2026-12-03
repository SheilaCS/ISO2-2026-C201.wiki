# 🔁 Iteración 5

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