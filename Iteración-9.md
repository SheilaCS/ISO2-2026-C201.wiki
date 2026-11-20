<html>
<body>
<!--StartFragment--><h1><span>🔁 Iteración 9</span></h1><h2><span>📌 ¿Qué se ha realizado en la iteración 9?</span></h2><p><span>El requisito funcional </span><strong><span>RF02</span></strong><span> se desarrolla mediante el caso de uso </span><strong><span>CDU9 – Gestionar mis citas</span></strong><span>, correspondiente a la consulta y gestión de las citas programadas de los pacientes del Sistema Integral de Radiodiagnóstico e Imagen Médica del SESCAM.</span></p><p><strong><span>RF02:</span></strong><span> Consultar y gestionar citas programadas (confirmar, solicitar cambio y cancelar).</span></p><p><strong><span>Actor principal:</span></strong><span> Paciente.</span></p><p><span>Esta iteración forma parte de la fase de </span><strong><span>Construcción</span></strong><span> del Proceso Unificado de Desarrollo (PUD). Se han implementado tanto la parte de servidor como la parte de cliente, permitiendo que los pacientes gestionen sus citas mediante una aplicación de escritorio.</span></p><p><strong><span>Implementación:</span></strong><span> el servidor expone la interfaz </span><code><span>IGestionMisCitasService</span></code><span>, implementada por </span><code><span>GestionMisCitasServiceImpl</span></code><span>, y recibe las peticiones HTTP mediante </span><code><span>GestionMisCitasHttpServer</span></code><span>. Para acceder a las citas existentes utiliza </span><code><span>ICitasPacienteProveedor</span></code><span> y </span><code><span>ProveedorCitasHttp</span></code><span>.</span></p><p><span>El cliente dispone de una interfaz gráfica desarrollada en Java Swing (</span><code><span>GestionMisCitasGUI</span></code><span>), que valida los datos mediante </span><code><span>ValidacionesMisCitas</span></code><span> y se comunica con el servidor a través de </span><code><span>MisCitasHttpClient</span></code><span>.</span></p><p><span>Las funcionalidades implementadas permiten consultar las citas de un paciente, confirmar una cita, solicitar un cambio indicando el motivo y cancelar una cita existente.</span></p><p><strong><span>Dependencias:</span></strong><span> esta iteración se relaciona con la </span><strong><span>Iteración 3 (RF13 – Gestión de Citas)</span></strong><span>, ya que las citas son asignadas inicialmente por el personal administrativo. El módulo de Mis Citas accede a ellas mediante un proveedor HTTP, manteniendo separada la lógica de ambos componentes.</span></p><div><hr></div><h2><span>ℹ️ Índice</span></h2><ol start="1"><li><p><a href="#requisitos"><span>Requisitos</span></a></p></li><li><p><a href="#análisis"><span>Análisis</span></a></p></li><li><p><a href="#diseño"><span>Diseño</span></a></p></li><li><p><a href="#implementación"><span>Implementación</span></a></p></li><li><p><a href="#pruebas"><span>Pruebas</span></a></p></li><li><p><a href="#resumen"><span>Resumen</span></a></p></li></ol><div><hr></div><h2><span>Requisitos</span></h2><p><strong><span>👤 Realizado por:</span></strong><span> [Indicar responsables]</span></p><h3><span>Análisis textual del caso de uso</span></h3><p><span>El paciente puede consultar y gestionar sus citas programadas en el Servicio de Radiodiagnóstico e Imagen Médica del SESCAM.</span></p><p><span>Cada cita dispone de un identificador y está asociada a un paciente, una fecha, una hora y un estado.</span></p><p><span>El paciente puede consultar las citas que tiene asignadas, confirmar su asistencia, solicitar un cambio indicando el motivo correspondiente o cancelar una cita.</span></p><p><span>Para realizar estas operaciones, el sistema comprueba que los identificadores proporcionados sean válidos, que la cita pertenezca al paciente y que la operación esté permitida según su estado actual.</span></p><p><span>En las solicitudes de cambio, el paciente debe introducir un motivo no vacío, con una longitud máxima de 200 caracteres.</span></p><p><span>Las citas se gestionan de forma centralizada a través del módulo de Gestión de Citas, evitando duplicar la información en diferentes componentes.</span></p><p><strong><span>[INSERTAR IMAGEN DEL ANÁLISIS TEXTUAL DE VISUAL PARADIGM]</span></strong></p><div><hr></div><h2><span>Análisis</span></h2><p><strong><span>👤 Realizado por:</span></strong><span> [Indicar responsables]</span></p><h3><span>Vista estática – Diagrama de clases de análisis</span></h3><h4><span>Aplicación Servidor</span></h4><p><span>El análisis identifica los componentes responsables de recibir las solicitudes del paciente, procesar las operaciones y acceder a la información de las citas.</span></p><p><span>Los elementos principales son el servidor HTTP, el servicio de gestión de mis citas y el proveedor de citas.</span></p><p><strong><span>[INSERTAR DIAGRAMA DE CLASES DE ANÁLISIS DEL SERVIDOR]</span></strong></p><h4><span>Aplicación Cliente</span></h4><p><span>El análisis identifica la interfaz mediante la que interactúa el paciente, el componente encargado de validar los datos y el responsable de comunicarse con el servidor.</span></p><p><strong><span>[INSERTAR DIAGRAMA DE CLASES DE ANÁLISIS DEL CLIENTE]</span></strong></p><div><hr></div><h2><span>Diseño</span></h2><p><strong><span>👤 Realizado por:</span></strong><span> [Indicar responsables]</span></p><h3><span>Vista estática – Diagrama de clases de diseño</span></h3><h4><span>Aplicación Servidor</span></h4><p><span>El diseño del servidor se organiza en los siguientes componentes:</span></p><ul><li><p><code><span>IGestionMisCitasService</span></code><span>: define las operaciones disponibles para gestionar las citas.</span></p></li><li><p><code><span>GestionMisCitasServiceImpl</span></code><span>: implementa la lógica del caso de uso.</span></p></li><li><p><code><span>GestionMisCitasHttpServer</span></code><span>: recibe y procesa las peticiones HTTP.</span></p></li><li><p><code><span>ICitasPacienteProveedor</span></code><span>: define el contrato de acceso a las citas.</span></p></li><li><p><code><span>ProveedorCitasHttp</span></code><span>: permite comunicarse con el módulo de Gestión de Citas mediante HTTP.</span></p></li></ul><p><span>Esta separación favorece el bajo acoplamiento entre componentes y permite probar la lógica del servicio mediante proveedores simulados.</span></p><p><strong><span>[INSERTAR DIAGRAMA DE CLASES DE DISEÑO DEL SERVIDOR]</span></strong></p><h4><span>Aplicación Cliente</span></h4><p><span>El cliente se organiza en tres clases principales:</span></p><ul><li><p><code><span>GestionMisCitasGUI</span></code><span>: contiene la interfaz gráfica del paciente.</span></p></li><li><p><code><span>ValidacionesMisCitas</span></code><span>: comprueba la validez de los datos introducidos.</span></p></li><li><p><code><span>MisCitasHttpClient</span></code><span>: realiza las peticiones HTTP y devuelve las respuestas recibidas.</span></p></li></ul><p><span>La separación entre interfaz, validaciones y comunicación facilita el mantenimiento y las pruebas independientes.</span></p><p><strong><span>[INSERTAR DIAGRAMA DE CLASES DE DISEÑO DEL CLIENTE]</span></strong></p><h3><span>Vista dinámica – Diagrama de secuencia de diseño</span></h3><p><span>Se representa la interacción entre los componentes durante la ejecución de las operaciones.</span></p><h4><span>Aplicación Servidor</span></h4><p><span>El servidor recibe una petición HTTP, comprueba el método y los parámetros y delega la operación en el servicio correspondiente.</span></p><p><span>El servicio utiliza el proveedor de citas para consultar o modificar la información y devuelve el resultado al servidor HTTP, que genera la respuesta.</span></p><p><strong><span>[INSERTAR DIAGRAMA DE SECUENCIA DEL SERVIDOR]</span></strong></p><h4><span>Aplicación Cliente</span></h4><p><span>El paciente introduce los datos y selecciona una operación en la interfaz gráfica.</span></p><p><span>La aplicación comprueba los datos mediante </span><code><span>ValidacionesMisCitas</span></code><span>. Si son correctos, </span><code><span>MisCitasHttpClient</span></code><span> realiza la petición al servidor y devuelve la respuesta a la interfaz.</span></p><p><span>Si los datos son incorrectos o se produce un error de conexión, se muestra el mensaje correspondiente al usuario.</span></p><p><strong><span>[INSERTAR DIAGRAMA DE SECUENCIA DEL CLIENTE]</span></strong></p><div><hr></div><h2><span>Implementación</span></h2><p><strong><span>👤 Realizado por:</span></strong><span> [Indicar responsables]</span></p><p><span>La implementación se ha realizado en Java, utilizando una arquitectura cliente-servidor y comunicación HTTP.</span></p><h3><span>Aplicación Servidor</span></h3><ul><li><p><strong><span>Rama:</span></strong><span> </span><code><span>feature/cdu09-miscitas</span></code><span>.</span></p></li><li><p><strong><span>Paquete:</span></strong><span> </span><code><span>com.sescam.radiodiagnostico.miscitas</span></code><span>.</span></p></li><li><p><strong><span>Interfaz:</span></strong><span> </span><code><span>IGestionMisCitasService</span></code><span>.</span></p></li><li><p><strong><span>Implementación:</span></strong><span> </span><code><span>GestionMisCitasServiceImpl</span></code><span>.</span></p></li><li><p><strong><span>Servidor HTTP:</span></strong><span> </span><code><span>GestionMisCitasHttpServer</span></code><span>.</span></p></li><li><p><strong><span>Interfaz proveedora:</span></strong><span> </span><code><span>ICitasPacienteProveedor</span></code><span>.</span></p></li><li><p><strong><span>Proveedor HTTP:</span></strong><span> </span><code><span>ProveedorCitasHttp</span></code><span>.</span></p></li></ul><p><span>El servidor permite consultar, confirmar, solicitar cambios y cancelar citas de los pacientes.</span></p><p><span>Para acceder a las citas utiliza el servidor de Gestión de Citas. De esta manera, la información permanece centralizada y no es necesario duplicar los datos.</span></p><p><span>El servidor de Mis Citas utiliza por defecto el puerto </span><code><span>8082</span></code><span>, mientras que el servidor de Gestión de Citas utiliza el puerto </span><code><span>8080</span></code><span>.</span></p><h3><span>Reglas de negocio</span></h3><ul><li><p><span>El ID del paciente debe ser un entero positivo.</span></p></li><li><p><span>El ID de la cita debe ser un entero positivo.</span></p></li><li><p><span>La cita debe pertenecer al paciente indicado.</span></p></li><li><p><span>Las operaciones deben ser compatibles con el estado actual de la cita.</span></p></li><li><p><span>El motivo de cambio es obligatorio y debe contener como máximo 200 caracteres.</span></p></li><li><p><span>Las operaciones incorrectas deben rechazarse sin modificar indebidamente las citas existentes.</span></p></li></ul><p><strong><span>[AÑADIR ENLACE AL CÓDIGO DEL SERVICIO]</span></strong></p><p><strong><span>[AÑADIR ENLACE AL CÓDIGO DEL SERVIDOR HTTP]</span></strong></p><h3><span>Operaciones HTTP</span></h3>
Operación | Método y ruta | Parámetros
-- | -- | --
Consultar | GET /miscitas/consultar | idPaciente
Confirmar | POST /miscitas/confirmar | idCita, idPaciente
Solicitar cambio | POST /miscitas/cambio | idCita, idPaciente, motivo
Cancelar | POST /miscitas/cancelar | idCita, idPaciente

<!--EndFragment-->
</body>
</html># 🔁 Iteración 9

## 📌 ¿Qué se ha realizado en la iteración 9?

El requisito funcional **RF02** se desarrolla mediante el caso de uso **CDU9 – Gestionar mis citas**, correspondiente a la consulta y gestión de las citas programadas de los pacientes del Sistema Integral de Radiodiagnóstico e Imagen Médica del SESCAM.

**RF02:** Consultar y gestionar citas programadas (confirmar, solicitar cambio y cancelar).

**Actor principal:** Paciente.

Esta iteración forma parte de la fase de **Construcción** del Proceso Unificado de Desarrollo (PUD). Se han implementado tanto la parte de servidor como la parte de cliente, permitiendo que los pacientes gestionen sus citas mediante una aplicación de escritorio.

**Implementación:** el servidor expone la interfaz `IGestionMisCitasService`, implementada por `GestionMisCitasServiceImpl`, y recibe las peticiones HTTP mediante `GestionMisCitasHttpServer`. Para acceder a las citas existentes utiliza `ICitasPacienteProveedor` y `ProveedorCitasHttp`.

El cliente dispone de una interfaz gráfica desarrollada en Java Swing (`GestionMisCitasGUI`), que valida los datos mediante `ValidacionesMisCitas` y se comunica con el servidor a través de `MisCitasHttpClient`.

Las funcionalidades implementadas permiten consultar las citas de un paciente, confirmar una cita, solicitar un cambio indicando el motivo y cancelar una cita existente.

**Dependencias:** esta iteración se relaciona con la **Iteración 3 (RF13 – Gestión de Citas)**, ya que las citas son asignadas inicialmente por el personal administrativo. El módulo de Mis Citas accede a ellas mediante un proveedor HTTP, manteniendo separada la lógica de ambos componentes.

---

## ℹ️ Índice

1. [[Requisitos](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Iteraci%C3%B3n-9/_edit#requisitos)](#requisitos)
2. [[Análisis](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Iteraci%C3%B3n-9/_edit#an%C3%A1lisis)](#análisis)
3. [[Diseño](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Iteraci%C3%B3n-9/_edit#dise%C3%B1o)](#diseño)
4. [[Implementación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Iteraci%C3%B3n-9/_edit#implementaci%C3%B3n)](#implementación)
5. [[Pruebas](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Iteraci%C3%B3n-9/_edit#pruebas)](#pruebas)
6. [[Resumen](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Iteraci%C3%B3n-9/_edit#resumen)](#resumen)

---

## Requisitos

**👤 Realizado por:** [Indicar responsables]

### Análisis textual del caso de uso

El paciente puede consultar y gestionar sus citas programadas en el Servicio de Radiodiagnóstico e Imagen Médica del SESCAM.

Cada cita dispone de un identificador y está asociada a un paciente, una fecha, una hora y un estado.

El paciente puede consultar las citas que tiene asignadas, confirmar su asistencia, solicitar un cambio indicando el motivo correspondiente o cancelar una cita.

Para realizar estas operaciones, el sistema comprueba que los identificadores proporcionados sean válidos, que la cita pertenezca al paciente y que la operación esté permitida según su estado actual.

En las solicitudes de cambio, el paciente debe introducir un motivo no vacío, con una longitud máxima de 200 caracteres.

Las citas se gestionan de forma centralizada a través del módulo de Gestión de Citas, evitando duplicar la información en diferentes componentes.

**[INSERTAR IMAGEN DEL ANÁLISIS TEXTUAL DE VISUAL PARADIGM]**

---

## Análisis

**👤 Realizado por:** [Indicar responsables]

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor

El análisis identifica los componentes responsables de recibir las solicitudes del paciente, procesar las operaciones y acceder a la información de las citas.

Los elementos principales son el servidor HTTP, el servicio de gestión de mis citas y el proveedor de citas.

**[INSERTAR DIAGRAMA DE CLASES DE ANÁLISIS DEL SERVIDOR]**

#### Aplicación Cliente

El análisis identifica la interfaz mediante la que interactúa el paciente, el componente encargado de validar los datos y el responsable de comunicarse con el servidor.

**[INSERTAR DIAGRAMA DE CLASES DE ANÁLISIS DEL CLIENTE]**

---

## Diseño

**👤 Realizado por:** [Indicar responsables]

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor

El diseño del servidor se organiza en los siguientes componentes:

- `IGestionMisCitasService`: define las operaciones disponibles para gestionar las citas.
- `GestionMisCitasServiceImpl`: implementa la lógica del caso de uso.
- `GestionMisCitasHttpServer`: recibe y procesa las peticiones HTTP.
- `ICitasPacienteProveedor`: define el contrato de acceso a las citas.
- `ProveedorCitasHttp`: permite comunicarse con el módulo de Gestión de Citas mediante HTTP.

Esta separación favorece el bajo acoplamiento entre componentes y permite probar la lógica del servicio mediante proveedores simulados.

**[INSERTAR DIAGRAMA DE CLASES DE DISEÑO DEL SERVIDOR]**

#### Aplicación Cliente

El cliente se organiza en tres clases principales:

- `GestionMisCitasGUI`: contiene la interfaz gráfica del paciente.
- `ValidacionesMisCitas`: comprueba la validez de los datos introducidos.
- `MisCitasHttpClient`: realiza las peticiones HTTP y devuelve las respuestas recibidas.

La separación entre interfaz, validaciones y comunicación facilita el mantenimiento y las pruebas independientes.

**[INSERTAR DIAGRAMA DE CLASES DE DISEÑO DEL CLIENTE]**

### Vista dinámica – Diagrama de secuencia de diseño

Se representa la interacción entre los componentes durante la ejecución de las operaciones.

#### Aplicación Servidor

El servidor recibe una petición HTTP, comprueba el método y los parámetros y delega la operación en el servicio correspondiente.

El servicio utiliza el proveedor de citas para consultar o modificar la información y devuelve el resultado al servidor HTTP, que genera la respuesta.

**[INSERTAR DIAGRAMA DE SECUENCIA DEL SERVIDOR]**

#### Aplicación Cliente

El paciente introduce los datos y selecciona una operación en la interfaz gráfica.

La aplicación comprueba los datos mediante `ValidacionesMisCitas`. Si son correctos, `MisCitasHttpClient` realiza la petición al servidor y devuelve la respuesta a la interfaz.

Si los datos son incorrectos o se produce un error de conexión, se muestra el mensaje correspondiente al usuario.

**[INSERTAR DIAGRAMA DE SECUENCIA DEL CLIENTE]**

---

## Implementación

**👤 Realizado por:** [Indicar responsables]

La implementación se ha realizado en Java, utilizando una arquitectura cliente-servidor y comunicación HTTP.

### Aplicación Servidor

- **Rama:** `feature/cdu09-miscitas`.
- **Paquete:** `com.sescam.radiodiagnostico.miscitas`.
- **Interfaz:** `IGestionMisCitasService`.
- **Implementación:** `GestionMisCitasServiceImpl`.
- **Servidor HTTP:** `GestionMisCitasHttpServer`.
- **Interfaz proveedora:** `ICitasPacienteProveedor`.
- **Proveedor HTTP:** `ProveedorCitasHttp`.

El servidor permite consultar, confirmar, solicitar cambios y cancelar citas de los pacientes.

Para acceder a las citas utiliza el servidor de Gestión de Citas. De esta manera, la información permanece centralizada y no es necesario duplicar los datos.

El servidor de Mis Citas utiliza por defecto el puerto `8082`, mientras que el servidor de Gestión de Citas utiliza el puerto `8080`.

### Reglas de negocio

- El ID del paciente debe ser un entero positivo.
- El ID de la cita debe ser un entero positivo.
- La cita debe pertenecer al paciente indicado.
- Las operaciones deben ser compatibles con el estado actual de la cita.
- El motivo de cambio es obligatorio y debe contener como máximo 200 caracteres.
- Las operaciones incorrectas deben rechazarse sin modificar indebidamente las citas existentes.

**[AÑADIR ENLACE AL CÓDIGO DEL SERVICIO]**

**[AÑADIR ENLACE AL CÓDIGO DEL SERVIDOR HTTP]**

### Operaciones HTTP

| Operación | Método y ruta | Parámetros |
|---|---|---|
| Consultar | `GET /miscitas/consultar` | `idPaciente` |
| Confirmar | `POST /miscitas/confirmar` | `idCita`, `idPaciente` |
| Solicitar cambio | `POST /miscitas/cambio` | `idCita`, `idPaciente`, `motivo` |
| Cancelar | `POST /miscitas/cancelar` | `idCita`, `idPaciente` |

El servidor devuelve una respuesta HTTP que informa del resultado de la operación.

Las solicitudes con datos incorrectos pueden producir un error 400, mientras que los métodos HTTP no permitidos producen un error 405.

### Aplicación Cliente

- **Paquete:** `com.sescam.radiodiagnostico.cliente.miscitas`.
- **Pantalla:** `GestionMisCitasGUI`.
- **Validaciones:** `ValidacionesMisCitas`.
- **Cliente HTTP:** `MisCitasHttpClient`.

El cliente se ha implementado mediante Java Swing y proporciona una interfaz gráfica sencilla para los pacientes.

La ventana **SESCAM - Gestión de mis citas** contiene los siguientes campos:

- ID del paciente.
- ID de la cita.
- Motivo del cambio.

Dispone de cuatro botones:

- **Consultar mis citas:** muestra las citas del paciente.
- **Confirmar cita:** registra la confirmación de una cita.
- **Solicitar cambio:** permite solicitar una modificación indicando el motivo.
- **Cancelar cita:** permite cancelar una cita existente.

La aplicación valida los datos antes de enviarlos al servidor y muestra los resultados en un área de texto.

**[AÑADIR ENLACE AL CÓDIGO DE LA PANTALLA]**

**[AÑADIR ENLACE AL CÓDIGO DE VALIDACIONES]**

**[AÑADIR ENLACE AL CLIENTE HTTP]**

### Integración

La rama `feature/cdu09-miscitas` contiene la implementación del caso de uso correspondiente a la Iteración 9.

**Pull Request:** [Añadir número y enlace].

**Commit integrado:** [Añadir identificador].

**Rama de destino:** `develop` (verificar integración).

Para ejecutar la aplicación deben iniciarse los siguientes componentes:

1. `GestionCitasHttpServer` — puerto 8080.
2. `GestionMisCitasHttpServer` — puerto 8082.
3. `GestionMisCitasGUI` — interfaz gráfica del cliente.

Una vez iniciados, el paciente puede consultar y gestionar las citas almacenadas en el servidor.

---

## Pruebas

**👤 Código de pruebas:** [Indicar responsables]

Las pruebas unitarias y de integración se han implementado mediante JUnit.

Se ejecutan desde la raíz del proyecto con el siguiente comando:

`mvn clean verify`

### Resultados JUnit

La ejecución de las pruebas correspondientes a la Iteración 9 ha finalizado correctamente, sin fallos, errores ni pruebas omitidas.

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `GestionMisCitasServiceTest` | 27 | 0 | 0 | 0 |
| `GestionMisCitasHttpServerTest` | 42 | 0 | 0 | 0 |
| `ProveedorCitasHttpTest` | 23 | 0 | 0 | 0 |
| `ValidacionesMisCitasTest` | 25 | 0 | 0 | 0 |
| `MisCitasHttpClientTest` | 12 | 0 | 0 | 0 |
| `GestionMisCitasGUITest` | 35 | 0 | 0 | 0 |
| **Total** | **164** | **0** | **0** | **0** |

### Diseño de casos de prueba

Las pruebas se han diseñado utilizando clases de equivalencia, análisis de valores límite y conjetura de errores.

Se comprueban tanto las operaciones válidas como las situaciones incorrectas, incluyendo identificadores inválidos, datos vacíos, motivos incorrectos y errores de comunicación.

#### Servidor — GestionMisCitasServiceTest

| Nº | Técnica | Caso de prueba | Resultado esperado |
|---|---|---|---|
| 1 | Clase válida | Consultar citas de un paciente con citas | Se devuelve su listado |
| 2 | Clase válida | Consultar paciente sin citas | Resultado vacío |
| 3 | Clase no válida | Consultar paciente con ID negativo | Rechazado |
| 4 | Valor límite | Consultar paciente con ID 0 | Rechazado |
| 5 | Clase válida | Confirmar una cita propia | Confirmación correcta |
| 6 | Clase no válida | Confirmar una cita inexistente | Rechazado |
| 7 | Clase no válida | Confirmar una cita de otro paciente | Rechazado |
| 8 | Clase válida | Solicitar cambio con motivo válido | Solicitud registrada |
| 9 | Clase no válida | Solicitar cambio sin motivo | Rechazado |
| 10 | Valor límite | Motivo de 200 caracteres | Aceptado |
| 11 | Valor límite | Motivo de más de 200 caracteres | Rechazado |
| 12 | Clase válida | Cancelar cita propia | Cancelación correcta |
| 13 | Clase no válida | Cancelar cita inexistente | Rechazado |
| 14 | Clase no válida | Cancelar cita de otro paciente | Rechazado |

Esta tabla resume los escenarios representativos del diseño. Los 27 métodos de prueba deben comprobarse en el código para documentar su correspondencia exacta.

#### Servidor HTTP — GestionMisCitasHttpServerTest

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Consultar | Clases válidas y no válidas | Paciente correcto e identificadores incorrectos | Respuesta o error |
| Confirmar | Clases válidas y no válidas | Cita válida, inexistente o ajena | Confirmación o rechazo |
| Cambio | Valores límite | Motivo válido, vacío o demasiado largo | Aceptación o rechazo |
| Cancelar | Clases válidas y no válidas | Cita válida e identificadores incorrectos | Cancelación o rechazo |
| Métodos HTTP | Conjetura de errores | Uso de métodos no permitidos | Error HTTP 405 |
| Parámetros | Conjetura de errores | Parámetros ausentes o incorrectos | Error controlado |

#### Proveedor — ProveedorCitasHttpTest

| Grupo | Técnica | Caso | Resultado esperado |
|---|---|---|---|
| Consulta | Clase válida | Consultar citas mediante HTTP | Respuesta recibida |
| Confirmación | Clase válida | Confirmar cita | Petición procesada |
| Cambio | Clase válida | Solicitar modificación | Petición procesada |
| Cancelación | Clase válida | Cancelar cita | Petición procesada |
| Comunicación | Conjetura de errores | Error de conexión con servidor | Error controlado |

#### Cliente — ValidacionesMisCitasTest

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

#### Cliente HTTP — MisCitasHttpClientTest

| Grupo | Técnica | Caso | Resultado esperado |
|---|---|---|---|
| Consultar | Clase válida | Consultar citas de paciente | Petición HTTP correcta |
| Confirmar | Clase válida | Confirmar cita | Petición enviada |
| Cambio | Clase válida | Solicitar cambio con motivo | Petición enviada |
| Cancelar | Clase válida | Cancelar cita | Petición enviada |
| Comunicación | Conjetura de errores | Servidor no disponible | Error controlado |

#### Cliente GUI — GestionMisCitasGUITest

| Grupo | Técnica | Caso | Resultado esperado |
|---|---|---|---|
| Ventana | Clase válida | Crear interfaz gráfica | Ventana creada |
| Consultar | Clase válida | Consultar citas | Resultado mostrado |
| Confirmar | Clase válida | Confirmar