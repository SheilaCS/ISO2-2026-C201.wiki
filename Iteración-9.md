
# 🔁 Iteración 9

## 📌 ¿Qué se ha realizado en la iteración 9?

El requisito funcional RF02 se desarrolla mediante el caso de uso **CDU9 – Gestionar mis citas**, correspondiente a la consulta y gestión de las citas programadas de los pacientes del Sistema Integral de Radiodiagnóstico e Imagen Médica del SESCAM.

RF02: Consultar y gestionar citas programadas (confirmar, solicitar cambio y cancelar).

**Actor principal:** Paciente.

Esta iteración forma parte de la fase de Construcción del Proceso Unificado de Desarrollo (PUD). Se han implementado tanto la parte de servidor como la parte de cliente.

**Implementación:** el servidor expone la interfaz `IGestionMisCitasService`, implementada por `GestionMisCitasServiceImpl`, y recibe las peticiones HTTP mediante `GestionMisCitasHttpServer`. Para acceder a las citas existentes utiliza `ICitasPacienteProveedor` y `ProveedorCitasHttp`.

El cliente es una ventana Swing (`GestionMisCitasGUI`) que valida los datos mediante `ValidacionesMisCitas` y se comunica con el servidor utilizando `MisCitasHttpClient`.

Las funcionalidades implementadas permiten consultar las citas de un paciente, confirmar una cita, solicitar un cambio indicando el motivo y cancelar una cita.

**Dependencias:** esta iteración depende de la Iteración 3 (RF13, CDU3), Gestión de Citas. El personal administrativo asigna las citas y el paciente puede consultarlas y gestionarlas posteriormente.

---

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#resumen)

---

## Requisitos

👤 **Realizado por:** [Indicar responsables]

### Análisis textual del caso de uso

El paciente puede consultar y gestionar sus citas programadas en el Servicio de Radiodiagnóstico e Imagen Médica del SESCAM.

Cada cita tiene un identificador y está asociada a un paciente, una fecha, una hora y un estado.

El paciente puede consultar sus citas, confirmar su asistencia, solicitar un cambio indicando el motivo o cancelar una cita.

Para realizar estas operaciones, el sistema comprueba que los identificadores sean válidos, que la cita pertenezca al paciente y que su estado permita realizar la operación solicitada.

El motivo de una solicitud de cambio es obligatorio y no puede superar los 200 caracteres.

Las citas son creadas previamente por el personal administrativo mediante el módulo de Gestión de Citas.

**Análisis textual realizado en Visual Paradigm:**

[INSERTAR CAPTURA DEL ANÁLISIS TEXTUAL]

---

## Análisis

👤 **Realizado por:** [Indicar responsables]

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor

El análisis identifica los componentes que reciben las peticiones del paciente, gestionan las operaciones y acceden a las citas almacenadas.

[INSERTAR DIAGRAMA DE CLASES DE ANÁLISIS DEL SERVIDOR]

#### Aplicación Cliente

El cliente está formado por la interfaz de usuario, las validaciones y el componente responsable de comunicarse con el servidor.

[INSERTAR DIAGRAMA DE CLASES DE ANÁLISIS DEL CLIENTE]

---

## Diseño

👤 **Realizado por:** [Indicar responsables]

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor

El diseño del servidor está organizado mediante interfaces y clases de implementación que permiten separar las responsabilidades.

Las clases principales son:

- `IGestionMisCitasService`
- `GestionMisCitasServiceImpl`
- `GestionMisCitasHttpServer`
- `ICitasPacienteProveedor`
- `ProveedorCitasHttp`

La interfaz `IGestionMisCitasService` establece el contrato de las operaciones que pueden realizar los pacientes.

`GestionMisCitasServiceImpl` implementa la lógica de gestión de citas.

`GestionMisCitasHttpServer` recibe las peticiones HTTP y devuelve las respuestas.

`ICitasPacienteProveedor` define las operaciones necesarias para acceder a las citas existentes.

`ProveedorCitasHttp` permite la comunicación con el servidor de Gestión de Citas mediante HTTP.

[INSERTAR DIAGRAMA DE CLASES DE DISEÑO DEL SERVIDOR]

#### Aplicación Cliente

Las principales clases del cliente son:

- `GestionMisCitasGUI`
- `ValidacionesMisCitas`
- `MisCitasHttpClient`

`GestionMisCitasGUI` contiene la interfaz gráfica desarrollada en Java Swing.

`ValidacionesMisCitas` comprueba los datos introducidos antes de enviarlos.

`MisCitasHttpClient` realiza las peticiones HTTP al servidor y devuelve las respuestas a la interfaz.

[INSERTAR DIAGRAMA DE CLASES DE DISEÑO DEL CLIENTE]

### Vista dinámica – Diagrama de secuencia de diseño

#### Aplicación Servidor

El servidor recibe una petición HTTP y comprueba que el método y los parámetros sean correctos.

A continuación, solicita al servicio la operación correspondiente. El servicio utiliza el proveedor de citas para acceder a los datos necesarios y devuelve el resultado.

Finalmente, el servidor genera la respuesta HTTP.

[INSERTAR DIAGRAMA DE SECUENCIA DEL SERVIDOR]

#### Aplicación Cliente

El paciente introduce los datos y selecciona una operación desde la interfaz gráfica.

La aplicación valida los datos mediante `ValidacionesMisCitas`.

Si los datos son correctos, `MisCitasHttpClient` envía la petición al servidor.

El servidor procesa la operación y devuelve una respuesta que se muestra en la interfaz.

Si los datos no son válidos o se produce un error de conexión, se muestra el mensaje correspondiente.

[INSERTAR DIAGRAMA DE SECUENCIA DEL CLIENTE]

---

## Implementación

👤 **Realizado por:** [Indicar responsables]

La implementación se ha realizado en Java, utilizando una arquitectura cliente-servidor y comunicación mediante HTTP.

### Aplicación Servidor

- **Rama:** [Añadir rama real de la Iteración 9].
- **Paquete:** `com.sescam.radiodiagnostico.miscitas`.
- **Interfaz:** `IGestionMisCitasService`.
- **Implementación:** `GestionMisCitasServiceImpl`.
- **Servidor HTTP:** `GestionMisCitasHttpServer`.
- **Interfaz proveedora:** `ICitasPacienteProveedor`.
- **Proveedor HTTP:** `ProveedorCitasHttp`.

El servidor gestiona las operaciones que puede realizar un paciente sobre sus citas.

Permite consultar las citas programadas, confirmar una cita, solicitar un cambio y cancelar una cita existente.

El servidor utiliza el proveedor HTTP para comunicarse con el módulo de Gestión de Citas.

Los datos se mantienen en memoria, sin necesidad de una base de datos.

El servidor escucha por defecto en `127.0.0.1`, puerto `8082`.

Para funcionar junto al módulo de Gestión de Citas, necesita que este último se encuentre disponible en el puerto `8080`.

### Reglas de negocio

- El ID del paciente debe ser un entero positivo.
- El ID de la cita debe ser un entero positivo.
- Una cita solo puede gestionarse por el paciente al que pertenece.
- Las operaciones deben respetar el estado actual de la cita.
- El motivo de cambio no puede estar vacío.
- La longitud máxima del motivo es de 200 caracteres.
- Las operaciones incorrectas deben rechazarse sin modificar indebidamente las citas.

**Código del servicio:** [AÑADIR ENLACE]

**Código del servidor HTTP:** [AÑADIR ENLACE]

**Código del proveedor HTTP:** [AÑADIR ENLACE]

### Operaciones HTTP

| Operación | Método y ruta | Parámetros | Resultado esperado |
|---|---|---|---|
| Consultar | `GET /miscitas/consultar` | `idPaciente` | Listado de citas |
| Confirmar | `POST /miscitas/confirmar` | `idCita`, `idPaciente` | Cita confirmada |
| Solicitar cambio | `POST /miscitas/cambio` | `idCita`, `idPaciente`, `motivo` | Cambio solicitado |
| Cancelar | `POST /miscitas/cancelar` | `idCita`, `idPaciente` | Cita cancelada |

El servidor devuelve respuestas HTTP indicando el resultado de cada operación.

Las peticiones con datos incorrectos pueden producir un error 400, mientras que las peticiones que utilizan un método HTTP no permitido producen un error 405.

### Aplicación Cliente

- **Paquete:** `com.sescam.radiodiagnostico.cliente.miscitas`.
- **Pantalla:** `GestionMisCitasGUI`.
- **Validaciones:** `ValidacionesMisCitas`.
- **Cliente HTTP:** `MisCitasHttpClient`.

El cliente se ha desarrollado mediante Java Swing.

La ventana "SESCAM - Gestión de mis citas" dispone de los siguientes campos:

- ID paciente.
- ID cita.
- Motivo del cambio.

Las operaciones disponibles son:

1. **Consultar mis citas:** permite consultar las citas correspondientes al paciente.
2. **Confirmar cita:** permite confirmar una cita programada.
3. **Solicitar cambio:** registra una solicitud de modificación con su motivo.
4. **Cancelar cita:** permite cancelar una cita existente.

La interfaz valida los datos antes de enviarlos al servidor.

Los resultados de las operaciones se muestran en el área de texto situada debajo de los botones.

El cliente HTTP se encarga de construir las peticiones y procesar las respuestas recibidas.

**Código de la pantalla:** [AÑADIR ENLACE]

**Código de validaciones:** [AÑADIR ENLACE]

**Código del cliente HTTP:** [AÑADIR ENLACE]

### Integración

La Iteración 9 incorpora las funcionalidades de Gestión de Mis Citas, tanto en el cliente como en el servidor.

La comunicación entre los componentes se realiza mediante HTTP.

La aplicación necesita ejecutar los siguientes componentes:

1. `GestionCitasHttpServer`, puerto 8080.
2. `GestionMisCitasHttpServer`, puerto 8082.
3. `GestionMisCitasGUI`, interfaz gráfica del paciente.

La integración permite que el paciente consulte y gestione citas creadas previamente desde el cliente administrativo.

**Pull Request:** [AÑADIR ENLACE Y NÚMERO]

**Commit de integración:** [AÑADIR COMMIT]

**Rama de destino:** `develop` (comprobar integración).

---

## Pruebas

👤 **Código de pruebas:** [Indicar responsables]

Las pruebas unitarias y de integración se han implementado mediante JUnit.

Se ejecutan desde la raíz del proyecto con el siguiente comando:

```bash
mvn clean verify
```

### Resultados JUnit

La ejecución de las pruebas de la Iteración 9 ha finalizado correctamente, sin fallos, errores ni pruebas omitidas.

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `GestionMisCitasServiceTest` | 27 | 0 | 0 | 0 |
| `GestionMisCitasHttpServerTest` | 42 | 0 | 0 | 0 |
| `ProveedorCitasHttpTest` | 23 | 0 | 0 | 0 |
| `ValidacionesMisCitasTest` | 25 | 0 | 0 | 0 |
| `MisCitasHttpClientTest` | 12 | 0 | 0 | 0 |
| `GestionMisCitasGUITest` | 35 | 0 | 0 | 0 |
| **TOTAL** | **164** | **0** | **0** | **0** |

### Diseño de casos de prueba

Las pruebas se han diseñado utilizando clases de equivalencia, análisis de valores límite y conjetura de errores.

Se comprueban situaciones válidas e incorrectas, incluyendo identificadores negativos, datos nulos, motivos vacíos, límites de longitud y errores de conexión.

Las siguientes tablas resumen escenarios de prueba representativos. Para documentar los 164 casos individualmente, se deben completar y contrastar con los métodos JUnit del repositorio.

### Servidor — GestionMisCitasServiceTest

| Nº | Técnica | Operación y datos | Resultado esperado |
|---|---|---|---|
| 1 | Clase válida | Consultar citas de paciente con citas | Listado de citas |
| 2 | Clase válida | Consultar citas de paciente sin citas | Listado vacío |
| 3 | Clase no válida | Consultar paciente con ID negativo | Rechazado |
| 4 | Valor límite | Consultar paciente con ID 0 | Rechazado |
| 5 | Clase válida | Confirmar una cita programada del paciente | Confirmada |
| 6 | Clase no válida | Confirmar cita inexistente | Rechazado |
| 7 | Clase no válida | Confirmar cita de otro paciente | Rechazado |
| 8 | Clase válida | Solicitar cambio con motivo válido | Solicitud registrada |
| 9 | Clase no válida | Solicitar cambio sin motivo | Rechazado |
| 10 | Valor límite | Motivo de 200 caracteres | Aceptado |
| 11 | Valor límite | Motivo de más de 200 caracteres | Rechazado |
| 12 | Clase válida | Cancelar cita propia | Cancelada |
| 13 | Clase no válida | Cancelar cita inexistente | Rechazado |
| 14 | Clase no válida | Cancelar cita de otro paciente | Rechazado |

### Servidor HTTP — GestionMisCitasHttpServerTest

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Consultar | Clase válida y no válida | Paciente correcto, inexistente o ID incorrecto | Listado o error |
| Confirmar | Clase válida y no válida | Cita correcta, inexistente o ajena | Confirmación o rechazo |
| Solicitar cambio | Valores límite | Motivo válido, vacío o demasiado largo | Aceptación o rechazo |
| Cancelar | Clase válida y no válida | Cita propia, inexistente o ajena | Cancelación o rechazo |
| Métodos HTTP | Conjetura de errores | Método no permitido | Error 405 |
| Parámetros | Conjetura de errores | Parámetros ausentes o incorrectos | Error controlado |
| Respuesta | Clase válida | Comprobar respuesta HTTP | Respuesta correcta |
| Arranque | Clase válida | Iniciar servidor HTTP | Servidor iniciado |

### Servidor — ProveedorCitasHttpTest

| Grupo | Técnica | Caso | Resultado esperado |
|---|---|---|---|
| Consultar | Clase válida | Consultar citas mediante HTTP | Respuesta recibida |
| Confirmar | Clase válida | Confirmar cita mediante proveedor | Petición procesada |
| Cambio | Clase válida | Solicitar cambio | Petición procesada |
| Cancelar | Clase válida | Cancelar cita | Petición procesada |
| Comunicación | Conjetura de errores | Servidor no disponible | Error controlado |

### Cliente — ValidacionesMisCitasTest

| Nº | Técnica | Dato | Resultado esperado |
|---|---|---|---|
| 1 | Clase válida | ID positivo | Válido |
| 2 | Valor límite | ID 1 | Válido |
| 3 | Valor límite | ID 0 | Rechazado |
| 4 | Clase no válida | ID negativo | Rechazado |
| 5 | Clase no válida | ID con letras | Rechazado |
| 6 | Clase no válida | ID vacío | Rechazado |
| 7 | Dato nulo | ID nulo | Rechazado |
| 8 | Clase válida | Motivo con texto | Válido |
| 9 | Clase no válida | Motivo vacío | Rechazado |
| 10 | Valor límite | Motivo de 200 caracteres | Válido |
| 11 | Valor límite | Motivo de 201 caracteres | Rechazado |
| 12 | Dato nulo | Motivo nulo | Rechazado |

### Cliente — MisCitasHttpClientTest

| Grupo | Técnica | Caso | Resultado esperado |
|---|---|---|---|
| Consultar | Clase válida | Consultar citas de un paciente | Petición GET correcta |
| Confirmar | Clase válida | Confirmar cita | Petición POST correcta |
| Cambio | Clase válida | Solicitar cambio con motivo | Petición POST correcta |
| Cancelar | Clase válida | Cancelar cita | Petición POST correcta |
| Comunicación | Conjetura de errores | Error de conexión | Error controlado |

### Cliente — GestionMisCitasGUITest

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Ventana | Clase válida | Crear la interfaz gráfica | Ventana correcta |
| Consultar | Clase válida | Consultar citas | Resultado mostrado |
| Confirmar | Clase válida | Confirmar una cita | Resultado mostrado |
| Cambio | Clase válida | Solicitar cambio | Resultado mostrado |
| Cancelar | Clase válida | Cancelar cita | Resultado mostrado |
| Datos incorrectos | Clase no válida | ID incorrecto o vacío | Mensaje de error |
| Motivo | Valor límite | Motivo demasiado largo | Rechazado |
| Conexión | Conjetura de errores | Servidor no disponible | Mensaje de error |
| Arranque | Clase válida | Ejecutar método `main` | Interfaz iniciada |

### Resultados JaCoCo

Se ha utilizado JaCoCo para comprobar la cobertura del código de la Iteración 9.

Los informes de los paquetes correspondientes a Gestión de Mis Citas muestran los siguientes resultados:

| Módulo | Instrucciones | Ramas |
|---|---:|---:|
| Servidor — Mis Citas | 100 % | 100 % |
| Cliente — Mis Citas | 100 % | 100 % |

Los porcentajes corresponden a los paquetes de Mis Citas y no a la totalidad del proyecto.

**Cobertura del servidor:**

[INSERTAR CAPTURA DE JACOCO DEL SERVIDOR]

**Cobertura del cliente:**

[INSERTAR CAPTURA DE JACOCO DEL CLIENTE]

### Resultados JUnit

La ejecución de las pruebas correspondientes a la Iteración 9 ha finalizado correctamente.

Se han superado 164 pruebas automatizadas, sin fallos, errores ni pruebas omitidas.

[INSERTAR CAPTURA DE LOS RESULTADOS JUNIT]

### Comprobaciones manuales

Se ha comprobado el funcionamiento de la aplicación mediante la ejecución de los servidores y las interfaces gráficas.

Las comprobaciones realizadas incluyen:

1. Arrancar el servidor de Gestión de Citas.
2. Arrancar el servidor de Mis Citas.
3. Crear una cita desde la interfaz administrativa.
4. Abrir la interfaz de Mis Citas.
5. Consultar las citas de un paciente.
6. Comprobar que la cita creada aparece correctamente.

También se deben registrar las comprobaciones de confirmación, solicitud de cambio y cancelación, junto con sus resultados.

### Construcción y verificación

La aplicación se ha construido y verificado mediante Maven.

La ejecución del comando `mvn clean verify` ha finalizado con `BUILD SUCCESS`.

Los módulos servidor y cliente se han compilado correctamente.

El proyecto completo ha superado 519 pruebas automatizadas, de las cuales 164 corresponden a la Iteración 9.

**Revisión independiente:** [Indicar responsable y fecha].

---

## 📊 Resumen de la Iteración 9

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | [Indicar] | Pendiente de documentar | Análisis textual |
| Análisis | [Indicar] | Pendiente de documentar | Diagramas de análisis |
| Diseño | [Indicar] | Pendiente de documentar | Diagramas de diseño y secuencia |
| Implementación | [Indicar] | Implementada | Cliente y servidor HTTP |
| Pruebas | [Indicar] | Correctas | 164 pruebas JUnit superadas |

**⏱️ Horas previstas:** [Consultar planificación].

**💰 Coste previsto:** [Consultar planificación].

**📅 Duración prevista:** [Consultar planificación].

**⏱️ Horas reales:** [Indicar horas registradas].

**📅 Duración real:** [Indicar fechas].

**🔗 Planificación completa:** [AÑADIR ENLACE].

**🔗 Pull Request:** [AÑADIR ENLACE].

**🔗 Commit de integración:** [AÑADIR COMMIT].
