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

<img width="658" height="107" alt="image" src="https://github.com/user-attachments/assets/d1a54736-4d09-4349-ac87-42209bf079aa" />

### Aplicación Cliente

<img width="416" height="104" alt="image" src="https://github.com/user-attachments/assets/fd192e69-f085-40ac-9e65-0ef5b7d6f73d" />

---

## Diseño

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

<img width="779" height="335" alt="image" src="https://github.com/user-attachments/assets/e9bad532-6713-4b24-9eb2-432d9a781a88" />

### Aplicación Cliente

<img width="492" height="203" alt="image" src="https://github.com/user-attachments/assets/c3196155-1350-4c01-80bb-508d4fd8f672" />

**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor

<img width="722" height="344" alt="image" src="https://github.com/user-attachments/assets/0194ea3f-2f93-4ab0-9737-5b43546cb1db" />

### Aplicación Cliente

<img width="709" height="291" alt="image" src="https://github.com/user-attachments/assets/804124f9-16d9-4640-b2a1-9e92c0dd1f42" />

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

👤 **Realizado por: [Miriam Gómez]** 

### Cliente

Las pruebas desarrolladas para el módulo cliente permiten alcanzar el **100% de cobertura de instrucciones, líneas y ramas**.
La batería de pruebas valida todos los componentes funcionales del CDU11:

- Interfaz gráfica (`SeguridadGUI`).
- Comunicación HTTP (`SeguridadHttpClient`).
- Validaciones y comprobaciones de seguridad.
- Gestión de errores de conexión.
- Construcción y envío de peticiones HTTP.
- Procesamiento de respuestas del servidor.
- Funcionamiento de constructores y método `main`.

Se han ejecutado escenarios de funcionamiento correcto, situaciones de error y casos límite, verificando tanto el comportamiento esperado como la gestión de incidencias. Como resultado, toda la funcionalidad implementada en el cliente ha sido ejercitada mediante pruebas automatizadas, obteniéndose cobertura completa.

<img width="1251" height="192" alt="image" src="https://github.com/user-attachments/assets/61fc8522-562e-4e48-a4c9-db195a1ceb37" />

### Servidor
Las pruebas desarrolladas para el módulo servidor alcanzan una cobertura muy elevada, verificando completamente la lógica de negocio y el procesamiento de peticiones HTTP asociados al CDU11.

Las pruebas realizadas cubren:

- Verificación de permisos según usuario, rol y acción solicitada.
- Casos de acceso permitido y acceso denegado.
- Gestión de auditorías de seguridad.
- Consulta de registros de auditoría.
- Procesamiento de peticiones HTTP GET y POST.
- Gestión de respuestas HTTP 200, 403 y 404.
- Control de acceso a la consulta de logs.
- Procesamiento y validación de parámetros recibidos desde el cliente.

La única parte que permanece sin cubrir corresponde al método `main()` de `SeguridadHttpHandler`, encargado exclusivamente de la creación, configuración y puesta en marcha del servidor HTTP.
Dado que este método únicamente realiza tareas de inicialización de infraestructura y no contiene lógica funcional propia del caso de uso, se ha priorizado la validación de los componentes responsables del comportamiento real del sistema (`handle()`, `SeguridadServiceImpl` y el procesamiento de peticiones). Por este motivo, la ausencia de cobertura en dichas líneas no implica que exista funcionalidad sin comprobar.
En consecuencia, puede considerarse que la funcionalidad implementada en el servidor ha sido validada de forma completa y satisfactoria mediante pruebas automatizadas.

<img width="1267" height="191" alt="image" src="https://github.com/user-attachments/assets/612d92d3-ce31-4772-89f4-ca4cf3ae0e74" />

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