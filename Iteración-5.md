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

<img width="50%" height="179" alt="image" src="https://github.com/user-attachments/assets/d79c5fee-bb12-4a7e-9148-dd7f929ecead" />

### Aplicación Cliente

<img width="50%" height="182" alt="image" src="https://github.com/user-attachments/assets/7a7b971a-e6de-4d3e-a5e1-36d9eb6a07a3" />

---

## Diseño

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

<img width="80%" height="365" alt="image" src="https://github.com/user-attachments/assets/728148cd-6e78-4af1-8540-db12b1704fd4" />

### Aplicación Cliente

<img width="80%" height="325" alt="image" src="https://github.com/user-attachments/assets/5707ecb1-1871-4400-8f9d-21d4f4bd8b48" />

**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor

<img width="410" height="385" alt="image" src="https://github.com/user-attachments/assets/67fce971-f276-4a58-a3e8-ce23fb92f631" />

### Aplicación Cliente

<img width="512" height="250" alt="image" src="https://github.com/user-attachments/assets/f4567690-18a5-471c-a7d7-903ccd76fc6e" />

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

👤 **Realizado por: [Miriam Gómez]** *(Pendiente de completar)*

---

## 📊 Resumen de la Iteración 5

| Fase | Responsables | Estado | Observaciones |
| :--- | :--- | :--- | :--- |
| Requisitos | Miriam, Yasmine | Hecho | Análisis textual |
| Análisis | Miriam, Yasmine | Hecho | Clases de análisis servidor y cliente |
| Diseño | Miriam, Yasmine | Hecho | Clases y secuencia de diseño |
| Implementación | Yasmine | Hecho | Código generado y revisado |
| Pruebas | Miriam | Pendiente | JUnit (en proceso) |

⏱️ **Horas previstas:** 23 h (requisitos 2, análisis 3, diseño 5, implementación 8, pruebas 5) 
💰 **Coste previsto:** 575 € 
📅 **Duración prevista:** 5 días laborables (16–20 nov)
**Horas reales:** 16 horas (aproximadamente)
**Duración real:** 3 días

Planificación completa: [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n)