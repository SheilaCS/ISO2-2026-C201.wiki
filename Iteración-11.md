# 🔁 Iteración 11

## 📌 ¿Qué se ha realizado en la iteración 11?

El requisito funcional RF18 se realiza mediante el caso de uso **Gestionar la Calidad y la Seguridad**, desarrollado por la pareja B (Miriam Gómez y Yasmine Hamzat). Tiene parte de servidor y parte de cliente, ambas implementadas en esta iteración del proyecto.

**RF18:** Gestionar la calidad y la seguridad del sistema (control de acceso, trazabilidad y auditoría). Actor: administrador. Forma parte de la fase de elaboración: asegura la integridad de los datos y el cumplimiento de las políticas de seguridad del sistema.

**Dependencias:** depende de la autenticación de usuarios (RF01) y de la gestión de roles (RF18). Entendemos por roles los distintos tipos de usuarios (paciente, médico, administrativo y administrador). Estos requisitos funcionales de los que dependemos se desarrollan en otras iteraciones del proyecto, por lo que en esta iteración se trabaja contra las interfaces acordadas y componentes simulados (mocks) hasta que estén disponibles.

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

*(Aquí subes tu captura del análisis del servidor con los círculos `<<control>>` y `<<entity>>`)*

### Aplicación Cliente

*(Aquí subes tu captura del análisis del cliente con los círculos `<<boundary>>` y `<<control>>`)*

---

## Diseño

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

*(Aquí subes tu captura del diseño del servidor con las cajas)*

### Aplicación Cliente

*(Aquí subes tu captura del diseño del cliente con las cajas)*

**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor

*(Aquí subes tu captura de la secuencia del servidor)*

### Aplicación Cliente

*(Aquí subes tu captura de la secuencia del cliente)*

---

## Implementación

👤 **Realizado por: [Yasmine Hamzat]**

El cliente se ha implementado en Java Swing. La pantalla, las validaciones y la comunicación con el servidor se mantienen separadas, y el cliente se comunica con el servidor mediante peticiones HTTP.

### Aplicación Servidor

*   **Rama:** `feature/cdu11-calidad-seguridad`
*   **Paquete:** `com.sescam.radiodiagnostico.seguridad`
*   **Interfaz:** `ISeguridadService`
*   **Implementación:** `SeguridadServiceImpl`
*   **Servidor HTTP:** `SeguridadHttpHandler`

El servidor gestiona las peticiones de seguridad en memoria. Permite verificar permisos y consultar los logs de auditoría. Escucha en `127.0.0.1`, puerto `8087` (para evitar conflictos con otros módulos).

**Reglas de negocio y seguridad:** 
* **Seguridad (Control de acceso):** Solo los usuarios con rol `ADMINISTRADOR` pueden realizar acciones críticas como `GESTIONAR_USUARIOS`. El sistema deniega el acceso (HTTP 403) si el rol no es el adecuado.
* **Calidad (Auditoría):** Todas las peticiones (concedidas o denegadas) se registran en un log con la fecha y hora exacta, el usuario y la acción realizada, garantizando la trazabilidad.
* **Consultar Logs:** Solo el rol `ADMINISTRADOR` puede visualizar los logs del sistema.

| Operación | Método y ruta | Parámetros | Respuesta correcta | Respuesta si falla |
| :--- | :--- | :--- | :--- | :--- |
| Comprobar servidor | GET `/seguridad` | – | Servidor de seguridad SESCAM funcionando | – |
| Verificar permiso | POST `/seguridad/verificar` | usuario, rol, accion | Permiso concedido | Acceso denegado: No tiene permisos suficientes |
| Consultar logs | GET `/seguridad/logs?rol=` | rol | Lista de logs | Acceso denegado: Se requiere rol ADMINISTRADOR |

### Aplicación Cliente

*   **Rama:** `feature/cdu11-calidad-seguridad`
*   **Paquete:** `com.sescam.radiodiagnostico.cliente.seguridad`
*   **Pantalla:** `SeguridadGUI`
*   **Cliente HTTP:** `SeguridadHttpClient`

La ventana "SESCAM - Gestión de Seguridad y Calidad" tiene los campos Usuario, Rol y Acción, junto con los botones Verificar Permiso y Ver Logs. El cliente envía las peticiones al servidor y muestra los resultados de las validaciones y la auditoría en el área de texto.

### Integración

La rama `feature/cdu11-calidad-seguridad` reúne el cliente y el servidor. La integración se incorporará a `develop` mediante el Pull Request correspondiente.

Para ejecutarla: primero `SeguridadHttpHandler` (método `main`) y después `SeguridadGUI`.

---

## Pruebas

👤 **Realizado por: [Miriam Gómez]** *(Pendiente de completar)*

---

## 📊 Resumen de la Iteración 11

| Fase | Responsables | Estado | Observaciones |
| :--- | :--- | :--- | :--- |
| Requisitos | [Miriam, Yasmine] | [x] | Análisis textual |
| Análisis | [Miriam, Yasmine] | [x] | Clases de análisis servidor y cliente |
| Diseño | [Miriam, Yasmine] | [x] | Clases y secuencia de diseño |
| Implementación | [Yasmine] | [x] | Código generado y revisado |
| Pruebas | [Miriam] | [x] | JUnit |

⏱️ **Horas previstas:** 18h  
💰 **Coste previsto:** 450 € 
📅 **Duración prevista:** 5 días laborables 
**Horas reales:** [Poner las horas reales]
**Duración real:** [Poner los días reales]

Planificación completa: [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n)