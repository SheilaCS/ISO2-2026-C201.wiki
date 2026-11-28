# 🔁 Iteración 11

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

### Diseño de casos de prueba

Casos diseñados utilizando clases de equivalencia, valores límite y conjetura de errores. No se prueban getters ni setters, sino el comportamiento funcional del sistema.

**Servidor — `SeguridadServiceImplTest`**

| Nº | Técnica | Operación y datos | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | ADMINISTRADOR + GESTIONAR_USUARIOS | Permiso concedido |
| 2 | Clase no válida | PACIENTE + GESTIONAR_USUARIOS | Permiso denegado |
| 3 | Clase válida | PACIENTE + VER_HISTORIAL | Permiso concedido |
| 4 | Clase válida | MEDICO + CONSULTAR | Permiso concedido |
| 5 | Dato nulo | Usuario nulo | Permiso denegado |
| 6 | Dato nulo | Rol nulo | Permiso denegado |
| 7 | Dato nulo | Acción nula | Permiso denegado |
| 8 | Clase válida | Registrar auditoría correctamente | Registro almacenado |
| 9 | Dato nulo | Registrar auditoría con usuario nulo | Rechazado |
| 10 | Dato nulo | Registrar auditoría con acción nula | Rechazado |
| 11 | Clase válida | Obtener logs vacíos | Mensaje de logs vacíos |
| 12 | Clase válida | Obtener logs con un registro | Registro recuperado |
| 13 | Clase válida | Obtener logs con varios registros | Registros recuperados |

**Servidor HTTP — `SeguridadHttpHandlerTest`**

| Nº | Técnica | Caso | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | ADMINISTRADOR gestionando usuarios | HTTP 200 |
| 2 | Clase no válida | PACIENTE gestionando usuarios | HTTP 403 |
| 3 | Clase válida | PACIENTE consultando historial | HTTP 200 |
| 4 | Clase válida | Consulta de logs con ADMINISTRADOR | HTTP 200 |
| 5 | Clase válida | Consulta de logs vacíos | Mensaje informativo |
| 6 | Clase no válida | Consulta de logs con PACIENTE | HTTP 403 |
| 7 | Clase no válida | Consulta de logs sin rol | HTTP 403 |
| 8 | Conjetura de errores | Ruta inexistente | HTTP 404 |
| 9 | Conjetura de errores | Verificación sin parámetros | HTTP 403 |

**Cliente — `SeguridadHttpClientTest`**

| Nº | Técnica | Caso | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Verificar permiso | Petición POST correcta |
| 2 | Clase válida | Obtener logs | Petición GET correcta |
| 3 | Conjetura de errores | Usuario y acción con espacios | Parámetros codificados correctamente |
| 4 | Conjetura de errores | Caracteres especiales UTF-8 | Parámetros codificados correctamente |
| 5 | Clase válida | Constructor normal | Cliente creado |
| 6 | Clase válida | Constructor parametrizado | Cliente creado |

**Cliente — `SeguridadGUITest`**

| Nº | Técnica | Caso | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Constructor correcto | Ventana creada |
| 2 | Clase válida | Área de resultado no editable | Configuración correcta |
| 3 | Clase válida | Verificación de permiso correcta | Resultado mostrado |
| 4 | Clase válida | Consulta de logs correcta | Resultado mostrado |
| 5 | Conjetura de errores | Error de conexión al verificar permiso | Mensaje de error |
| 6 | Conjetura de errores | Error de conexión al consultar logs | Mensaje de error |
| 7 | Conjetura de errores | Campos con espacios | Datos normalizados correctamente |
| 8 | Clase válida | Método main | Ventana iniciada |
### Resultados de las pruebas (JUnit).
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
<img width="1408" height="90" alt="image" src="https://github.com/user-attachments/assets/eac0fbd8-f5bc-473e-9fb1-e576c486f713" />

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
<img width="1351" height="238" alt="image" src="https://github.com/user-attachments/assets/9f9f507c-33ca-45f9-b3e7-22d076ec53b8" />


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