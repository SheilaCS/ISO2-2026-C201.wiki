# 🔁 Iteración 15

📅 **Inicio previsto:** 01/12 · **Fin previsto:** 07/12 · **Fin real registrado:** 26/11 (con adelanto) · **Versión:** servidor y cliente 1.13.0 · **Release:** [v1.0.0 (MVP, adelantada)](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.0.0).

> La iteración se completó antes de su inicio previsto: el código se integró el 26/11 ([PR #74](https://github.com/SheilaCS/ISO2-2026-C201/pull/74)). Estaba prevista para una versión posterior, pero se publicó en la v1.0.0 por estar terminada y aprobada. Las fechas previstas se mantienen sin cambios, como indica la Planificación. Tras la liberación se completaron las pruebas con casos pairwise y clases de equivalencia ([PR #99](https://github.com/SheilaCS/ISO2-2026-C201/pull/99)).

### Horas y costes

⏱️ **Horas previstas:** 22 h (requisitos 2, análisis 3, diseño 5, implementación 7, pruebas 5).  
💰 **Coste previsto:** 550 € (22 h × 25 €/h).  
📅 **Duración prevista:** 5 días laborables.  
**Horas reales registradas:** 23 h.  
**Coste real registrado:** 575 € (23 h × 25 €/h).

## 📌 ¿Qué se ha realizado en la iteración 15?

El requisito funcional RF15 se realiza mediante el caso de uso CDU15 – Gestionar listas de espera y huecos, desarrollado por la pareja C (Sheila Calzado y Celia Barba). Tiene parte de servidor y parte de cliente, y ambas se han implementado en esta iteración.

RF15: Gestionar listas de espera, prioridades y huecos. Actor: personal administrativo. Forma parte de la fase de Construcción y permite gestionar las solicitudes de pruebas diagnósticas pendientes de cita, modificar sus prioridades, consultar los huecos disponibles y asignar citas.

Implementación: el servidor expone la interfaz `IListaEsperaService`, implementada por `ListaEsperaServiceImpl`, y recibe las peticiones por HTTP a través de `GestionListaEsperaHttpServer`. El cliente es una ventana Swing (`GestionListaEsperaGUI`) que utiliza `ListaEsperaHttpClient`. Las solicitudes y los huecos se gestionan en memoria.

Dependencias: necesita solicitudes (RF06, CDU2), citas (RF13, CDU3) y agendas (RF14, CDU6). Las solicitudes pendientes y los huecos disponibles se obtienen mediante las interfaces `ISolicitudesPendientesProveedor` e `IHuecosProveedor`, implementadas por `ProveedorListaEsperaEnMemoria`. La asignación de citas se realiza mediante `AsignadorCitasHttp`, que se comunica con el servidor de citas.

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#-resumen-de-la-iteración-15)

---

## Requisitos

👤 **Realizado por:** Sheila y Celia.

### Análisis textual del caso de uso
<img width="953" height="442" alt="image" src="https://github.com/user-attachments/assets/8880697b-6c2c-4c87-a003-d7d06f54e7b8" />


## Análisis

👤 **Realizado por:** Sheila y Celia.

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor
<img width="558" height="272" alt="image" src="https://github.com/user-attachments/assets/21177a8e-0b7a-4f0a-8943-007d4471af2d" />


#### Aplicación Cliente

<img width="405" height="238" alt="image" src="https://github.com/user-attachments/assets/935a5929-d038-4664-83ab-453379ff8193" />


## Diseño

👤 **Realizado por:** Sheila y Celia.

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor
<img width="773" height="506" alt="image" src="https://github.com/user-attachments/assets/7d8d7d22-532a-4dc9-a3c4-bf394041c83e" />

#### Aplicación Cliente
<img width="645" height="566" alt="image" src="https://github.com/user-attachments/assets/5be4bf95-f4a1-408b-94cd-6257df3641da" />


### Vista dinámica – Diagrama de secuencia de diseño

#### Aplicación Servidor
<img width="946" height="557" alt="image" src="https://github.com/user-attachments/assets/44f2656d-3623-4143-b1bc-04f7c68380aa" />


#### Aplicación Cliente
<img width="621" height="299" alt="image" src="https://github.com/user-attachments/assets/2f7d0714-2db3-4a22-9ade-01fd297d2ba5" />


## Implementación

👤 **Realizado por:** Sheila.

El cliente se ha implementado en Java Swing. La pantalla, las validaciones y la comunicación con el servidor se mantienen separadas, y el cliente se comunica con el servidor mediante peticiones HTTP.

### Aplicación Servidor

- **Rama:** feature/cdu15-listasespera.
- **Paquete:** `com.sescam.radiodiagnostico.listaespera`.
- **Interfaz:** `IListaEsperaService`.
- **Implementación:** `ListaEsperaServiceImpl`.
- **Servidor HTTP:** `GestionListaEsperaHttpServer`.
- **Proveedor de solicitudes:** `ISolicitudesPendientesProveedor`.
- **Proveedor de huecos:** `IHuecosProveedor`.
- **Proveedor en memoria:** `ProveedorListaEsperaEnMemoria`.
- **Interfaz de asignación de citas:** `IAsignadorCitas`.
- **Asignador de citas HTTP:** `AsignadorCitasHttp`.

El servidor permite consultar las solicitudes pendientes, modificar sus prioridades, retirar solicitudes de la lista de espera, consultar los huecos disponibles, obtener propuestas de asignación y asignar citas.

Escucha en `127.0.0.1`, puerto `8089` (configurable mediante la propiedad `listaespera.puerto`).

Las operaciones requieren autenticación HTTP Basic y están restringidas al personal con el rol `ADMINISTRATIVO`.

**Reglas de negocio:**

- Las solicitudes se ordenan por prioridad, fecha de solicitud e identificador.
- Solo se puede modificar la prioridad de una solicitud existente.
- No se puede retirar una solicitud inexistente o previamente retirada.
- Los huecos se ordenan por fecha, hora de inicio e identificador del médico.
- Los huecos disponibles pueden consultarse filtrando por fecha.
- La propuesta de asignación selecciona la primera solicitud de la lista ordenada y el primer hueco disponible.
- No se puede asignar una cita a una solicitud inexistente o previamente retirada.
- No se puede asignar una cita en un hueco inexistente u ocupado.
- Si la asignación se realiza correctamente, la solicitud se retira de la lista de espera y el hueco queda ocupado.
- Si el servidor de citas rechaza la asignación, no se modifica la solicitud ni el hueco.

[Código del servicio de listas de espera](https://github.com/SheilaCS/ISO2-2026-C201/tree/75d4a75ae64059e4bdc8d803049a97d57380d15b/servidor/src/main/java/com/sescam/radiodiagnostico/listasespera).

| Operación | Método y ruta | Parámetros | Respuesta correcta | Respuesta si falla |
|---|---|---|---|---|
| Consultar lista | `GET /listaespera` | — | Lista de solicitudes pendientes | Mensaje de error |
| Consultar huecos | `GET /listaespera/huecos` | `fecha` (opcional) | Huecos disponibles | Datos incorrectos |
| Consultar propuesta | `GET /listaespera/propuesta` | — | Solicitud y hueco propuestos | Mensaje de error |
| Cambiar prioridad | `POST /listaespera/prioridad` | `solicitud`, `prioridad` | Prioridad actualizada | Operación rechazada |
| Retirar solicitud | `POST /listaespera/retirar` | `solicitud` | Solicitud retirada | Operación rechazada |
| Asignar cita | `POST /listaespera/asignar` | `solicitud`, `medico`, `fecha`, `hora` | Cita asignada correctamente | No se ha podido asignar la cita |

Los errores HTTP contemplados son 400 (datos incorrectos), 401 (credenciales incorrectas), 403 (usuario sin permisos), 404 (ruta inexistente), 405 (método no permitido), 409 (operación rechazada) y 500 (error interno).

### Aplicación Cliente

- **Rama:** feature/cdu15-listasespera.
- **Paquete:** `com.sescam.radiodiagnostico.cliente.listaespera`.
- **Pantalla:** `GestionListaEsperaGUI`.
- **Validaciones:** `ValidacionesListaEspera`.
- **Cliente HTTP:** `ListaEsperaHttpClient`.

La ventana permite introducir las credenciales del personal administrativo y consultar las solicitudes pendientes y los huecos disponibles mediante tablas.

El usuario puede consultar la lista de espera, modificar la prioridad de una solicitud, retirar solicitudes, consultar huecos, obtener propuestas de asignación y asignar citas.

El cliente valida los datos introducidos antes de enviarlos al servidor. `ListaEsperaHttpClient` utiliza peticiones GET para las consultas y POST para las operaciones que modifican el estado de la lista de espera.

La dirección del servidor utilizada por defecto es `http://localhost:8089/listaespera`.

[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/75d4a75ae64059e4bdc8d803049a97d57380d15b/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/listaespera/GestionListaEsperaGUI.java).

[Código de las validaciones](https://github.com/SheilaCS/ISO2-2026-C201/blob/75d4a75ae64059e4bdc8d803049a97d57380d15b/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/listaespera/ValidacionesListaEspera.java).

[Código del cliente HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/75d4a75ae64059e4bdc8d803049a97d57380d15b/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/listaespera/ListaEsperaHttpClient.java).

### Integración

La implementación del CDU15 reúne la aplicación cliente y la aplicación servidor.

La integración con el módulo de citas (CDU3) se realiza mediante `AsignadorCitasHttp`, que envía peticiones al servidor de citas, disponible en el puerto `8080`.

Para las solicitudes y los huecos disponibles se utiliza `ProveedorListaEsperaEnMemoria`, que implementa las interfaces correspondientes y permite sustituir posteriormente los datos simulados por los módulos de solicitudes y agendas. 
**Actualización (PR #119):** el proveedor puede cargar datos de demostración al arrancar el servidor con la propiedad `-Dlistaespera.demo=true`. Las solicitudes y los huecos que se añadan después se muestran junto a los de demostración. Sin la propiedad, la lista arranca vacía como antes.

- **Pull request:** 74.
- **Commit de integración:** 74.

Para ejecutarla, primero se inicia `GestionCitasHttpServer`, después `GestionListaEsperaHttpServer` y, por último, `GestionListaEsperaGUI`, mediante sus correspondientes métodos `main`. Para ver la lista con datos de demostración, inicia `GestionListaEsperaHttpServer` con `-Dlistaespera.demo=true`. Las pantallas de citas y lista de espera piden usuario y contraseña (`administrativo.demo` / `demo`).

## Pruebas

👤 **Código de pruebas:** Sheila.

Las pruebas JUnit se ejecutan desde la raíz del proyecto mediante:

~~~bash
mvn clean verify
~~~

Los informes JUnit almacenados en el repositorio recogen los siguientes resultados:

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `ListaEsperaServiceImplTest` | 35 | 0 | 0 | 0 |
| `GestionListaEsperaHttpServerTest` | 51 | 0 | 0 | 0 |
| `AsignadorCitasHttpTest` | 14 | 0 | 0 | 0 |
| `ValidacionesListaEsperaTest` | 19 | 0 | 0 | 0 |
| `ListaEsperaHttpClientTest` | 30 | 0 | 0 | 0 |
| `GestionListaEsperaGUITest` | 35 | 0 | 0 | 0 |
| **Total** | **184** | **0** | **0** | **0** |


### Clases de equivalencia y valores límite

Para elegir los valores de prueba se divide el **dominio de entrada** de cada parámetro en conjuntos disjuntos, llamados **clases de equivalencia**, y se asume que el programa se comporta igual para cualquier valor de la misma clase. Cada clase viene condicionada por las reglas de negocio del caso de uso. También se incluye `this`, el estado del sistema, cuando influye en el resultado aunque no sea un parámetro.

Después se seleccionan los **valores límite** de cada clase, con la variante ligera: el valor que está en el extremo de la clase y el valor adyacente de la clase vecina (por ejemplo, 0 y 1 para un identificador que debe ser mayor que 0). Por último se añaden valores por **conjetura de errores**, es decir, valores con los que se intuye que el sistema podría fallar (textos vacíos, formatos incorrectos, caracteres extraños, etc.).

En las tablas, *(v. límite)* indica un valor límite y *(conjetura)* un valor propuesto por conjetura de errores; los demás valores representan su clase.

| Parámetro | Clases de equivalencia | Valores seleccionados |
|---|---|---|
| `usuario` y `clave` | Texto no vacío<br>Vacío | "medico1" y "clave123"<br>"" *(v. límite)*<br>"   " *(conjetura)*<br>Clave `null` *(conjetura)* |
| `fecha` | Fecha AAAA-MM-DD existente<br>Fecha inexistente o con otro formato | "2026-12-01"<br>"2028-02-29" *(v. límite, bisiesto)*<br>"2027-02-29" *(v. límite)*<br>"2026-12-31" *(v. límite)*<br>"2026-12-32" *(v. límite)*<br>"2026-13-01" *(conjetura)*<br>"01/12/2026" *(conjetura)*<br>"" *(conjetura)* |
| `prioridad` | `URGENTE`<br>`PREFERENTE`<br>`ORDINARIO`<br>Cualquier otro valor | `URGENTE`<br>`PREFERENTE`<br>`ORDINARIO`<br>"urgente" en minúsculas *(conjetura)*<br>"ALTA" *(conjetura)*<br>"" y `null` *(conjetura)* |
| `idSolicitud` | Solicitud existente en la lista<br>Solicitud inexistente | ID existente<br>ID inexistente (999)<br>ID 0 *(v. límite)* |
| `this` (huecos y lista de espera) | Hueco libre<br>Hueco ocupado o inexistente<br>Lista de espera con solicitudes<br>Lista vacía | Hueco libre<br>Hueco ya asignado<br>Lista con varias solicitudes de distinta prioridad<br>Lista vacía *(v. límite)* |
| Datos de asignación (servidor) | `fecha` e `inicio` informados<br>`fecha` o `inicio` nulos | Fecha e inicio correctos<br>`fecha` nula *(conjetura)*<br>`inicio` nulo *(conjetura)* |


### Combinación de los valores de prueba: pairwise

Una vez elegidos los valores de cada parámetro, hay que combinarlos en casos de prueba. Probar todas las combinaciones (producto cartesiano) es inviable porque crece muy deprisa, y el criterio *each use* (cada valor en al menos un caso) es muy débil, porque nunca prueba valores de distintos parámetros juntos. Hemos elegido **pairwise (todos los pares)**: los casos se construyen de modo que cada par de valores de dos parámetros cualesquiera aparece al menos una vez. La mayoría de los fallos que dependen de la combinación de datos se deben a la interacción de solo dos parámetros, de modo que se detectan con un conjunto de casos mucho más pequeño. Así se busca el equilibrio entre mantenibilidad y capacidad de detección (*minimax*).

Aplicamos dos reglas:

- Se combinan por pairwise únicamente los valores **válidos**, incluidos los valores límite válidos.
- Cada valor **no válido** se prueba **por separado**, con el resto de valores válidos, para que un error no enmascare a otro (si hay dos datos incorrectos, el sistema solo informa del primero que comprueba).

Para la operación `asignarHueco`, el producto cartesiano de todos los valores sería de **216 casos**; con este criterio bastan **10 casos** (4 pairwise y 6 de error). Los resultados esperados se derivan de las reglas de negocio del caso de uso.

**Casos con valores válidos (pairwise)**

| Nº | Solicitud | Fecha | Inicio | Médico | Hueco | Servicio de citas | Resultado esperado |
|---|---|---|---|---|---|---|---|
| 1 | Existe | 2028-02-29 | Último hueco | 7 | Libre | Asigna | Cita asignada |
| 2 | Existe | 2026-12-01 | Primer hueco | 7 | Libre | Asigna | Cita asignada |
| 3 | Existe | 2026-12-01 | Último hueco | 1 | Libre | Asigna | Cita asignada |
| 4 | Existe | 2028-02-29 | Primer hueco | 1 | Libre | Asigna | Cita asignada |

**Casos con un valor no válido (se prueba uno cada vez)**

| Nº | Solicitud | Fecha | Inicio | Médico | Hueco | Servicio de citas | Resultado esperado |
|---|---|---|---|---|---|---|---|
| 5 | **No existe** | 2026-12-01 | Primer hueco | 1 | Libre | Asigna | Rechazada (no existe la solicitud) |
| 6 | Existe | **Nula** | Primer hueco | 1 | Libre | Asigna | Rechazada (datos incorrectos) |
| 7 | Existe | 2026-12-01 | **Nulo** | 1 | Libre | Asigna | Rechazada (datos incorrectos) |
| 8 | Existe | 2026-12-01 | Primer hueco | 1 | **Ocupado o inexistente** | Asigna | Rechazada (hueco no disponible) |
| 9 | Existe | 2026-12-01 | Primer hueco | 1 | Libre | **Rechaza** | Rechazada (no se ha podido asignar) |
| 10 | Existe | 2026-12-01 | Primer hueco | 1 | Libre | **No disponible** | Rechazada (servicio de citas no disponible) |

En las pruebas, «primer hueco» corresponde a las 08:00 y «último hueco» a las 19:00.

**Pruebas que implementan estos casos** (`ListaEsperaServiceImplTest`)

| Casos | Prueba |
|---|---|
| 1 a 4 | `asignarHuecoPairwiseValido` (parametrizada, 4 ejecuciones) |
| 5 | `asignarSolicitudInexistente` |
| 6 y 7 | `asignarConDatosNulos` |
| 8 | `huecoOcupado` y `huecoInexistente` |
| 9 | `citasRechazaLaAsignacion` |
| 10 | `citasCaido` |

### Diseño de casos de prueba

Casos diseñados con clases de equivalencia, valores límite y conjetura de errores. Se comprueban los comportamientos del sistema con datos válidos e inválidos.

#### Servidor — `ListaEsperaServiceImplTest`

| Nº | Técnica | Operación y datos | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Consultar solicitudes con diferentes prioridades | Lista ordenada correctamente |
| 2 | Conjetura de errores | Consultar una lista vacía | Lista vacía |
| 3 | Clase válida | Convertir una prioridad válida | Prioridad reconocida |
| 4 | Clase no válida | Convertir una prioridad incorrecta | Prioridad rechazada |
| 5 | Clase válida | Cambiar la prioridad de una solicitud existente | Prioridad actualizada |
| 6 | Clase no válida | Cambiar la prioridad de una solicitud inexistente | Operación rechazada |
| 7 | Dato nulo | Cambiar la prioridad con un valor nulo | Operación rechazada |
| 8 | Clase válida | Retirar una solicitud existente | Solicitud retirada |
| 9 | Clase no válida | Retirar una solicitud inexistente | Operación rechazada |
| 10 | Clase válida | Consultar todos los huecos disponibles | Huecos ordenados |
| 11 | Clase válida | Consultar huecos de una fecha determinada | Huecos filtrados |
| 12 | Conjetura de errores | Consultar una fecha sin huecos | Lista vacía |
| 13 | Conjetura de errores | Consultar huecos con el mismo horario | Huecos ordenados por médico |
| 14 | Clase válida | Obtener una propuesta de asignación | Solicitud y hueco propuestos |
| 15 | Conjetura de errores | Obtener propuesta sin solicitudes | Propuesta vacía |
| 16 | Conjetura de errores | Obtener propuesta sin huecos | Propuesta vacía |
| 17 | Clase válida | Asignar una solicitud a un hueco disponible | Cita asignada |
| 18 | Dato nulo | Asignar con fecha u hora nulas | Operación rechazada |
| 19 | Clase no válida | Asignar una solicitud inexistente | Operación rechazada |
| 20 | Clase no válida | Asignar un hueco inexistente | Operación rechazada |
| 21 | Conjetura de errores | Asignar un hueco ocupado | Operación rechazada |
| 22 | Conjetura de errores | El servidor de citas rechaza la asignación | Datos sin modificar |
| 23 | Conjetura de errores | Servidor de citas no disponible | Operación rechazada |
| 24 | Pairwise | Asignar con las 4 combinaciones válidas de la tabla | Cita asignada |

#### Servidor HTTP — `GestionListaEsperaHttpServerTest`

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Autenticación | Clase válida / no válida | Credenciales correctas, incorrectas o inexistentes | Acceso permitido o HTTP 401 |
| Autorización | Clase no válida | Usuario sin rol administrativo | HTTP 403 |
| Seguridad | Conjetura de errores | Usuario sin permisos intenta modificar datos | Operación rechazada |
| Lista de espera | Clase válida | Consultar solicitudes pendientes | Lista de solicitudes |
| Huecos | Clase válida / no válida | Fecha correcta, incorrecta o sin filtro | Huecos disponibles o error |
| Propuestas | Clase válida / conjetura de errores | Propuesta existente o vacía | Datos de la propuesta |
| Prioridad | Clase válida / no válida | Prioridad correcta, incorrecta o incompleta | Prioridad actualizada o rechazo |
| Retirar | Clase válida / no válida | Solicitud existente o datos incorrectos | Solicitud retirada o rechazo |
| Asignar | Clase válida / no válida | Asignación correcta o parámetros incorrectos | Cita asignada o rechazo |
| Operaciones rechazadas | Conjetura de errores | Servicio que rechaza una operación | HTTP 409 |
| Rutas y métodos | Conjetura de errores | Ruta inexistente o método no permitido | HTTP 404 o 405 |
| Tamaño de petición | Valor límite | Cuerpo de petición demasiado grande | Error HTTP |
| Errores internos | Conjetura de errores | Servicio simulado que falla | HTTP 500 |
| Arranque | Clase válida | Constructor y método `main` | Servidor iniciado |

#### Servidor — `AsignadorCitasHttpTest`

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Constructor | Clase válida | Constructor normal y puerto configurable | Cliente creado |
| Petición HTTP | Clase válida | Enviar solicitud, paciente, fecha y hora | Petición POST correcta |
| Respuesta correcta | Clase válida | Cita asignada correctamente | Devuelve `true` |
| Respuesta rechazada | Clase no válida | Asignación rechazada | Devuelve `false` |
| Respuesta inesperada | Conjetura de errores | Código HTTP inesperado | Excepción controlada |
| Conexión | Conjetura de errores | Servidor de citas no disponible | Excepción controlada |
| Interrupción | Conjetura de errores | Petición HTTP interrumpida | Excepción controlada |

#### Cliente — `ValidacionesListaEsperaTest`

| Nº | Técnica | Dato | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Usuario válido | Válido |
| 2 | Clase no válida | Usuario vacío | Rechazado |
| 3 | Conjetura de errores | Usuario con espacios | Rechazado si está vacío |
| 4 | Dato nulo | Usuario nulo | Rechazado |
| 5 | Clase válida | Contraseña no vacía | Válida |
| 6 | Clase no válida | Contraseña vacía | Rechazada |
| 7 | Dato nulo | Contraseña nula | Rechazada |
| 8 | Clase válida | Fecha con formato correcto | Válida |
| 9 | Conjetura de errores | Fecha válida con espacios | Válida |
| 10 | Clase no válida | Fecha con formato incorrecto | Rechazada |
| 11 | Clase no válida | Fecha inexistente | Rechazada |
| 12 | Dato nulo / vacío | Fecha nula o vacía | Validación correspondiente |

#### Cliente — `ListaEsperaHttpClientTest`

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Constructor | Clase válida | Dirección del servidor por defecto | Cliente creado |
| Consultar lista | Clase válida | Consultar solicitudes pendientes | Petición GET correcta |
| Consultar huecos | Clase válida | Consulta con fecha y sin fecha | Petición GET correcta |
| Consultar propuesta | Clase válida | Obtener propuesta | Petición GET correcta |
| Cambiar prioridad | Clase válida | Enviar solicitud y prioridad | Petición POST correcta |
| Retirar | Clase válida | Enviar identificador de solicitud | Petición POST correcta |
| Asignar | Clase válida | Enviar solicitud y hueco | Petición POST correcta |
| Codificación | Conjetura de errores | Datos con caracteres especiales | Datos codificados |
| Procesamiento de solicitudes | Clase válida | Respuesta con solicitudes | Datos interpretados |
| Procesamiento de huecos | Clase válida | Respuesta con huecos | Datos interpretados |
| Procesamiento de propuestas | Clase válida | Respuesta con propuesta | Datos interpretados |
| Respuestas vacías | Conjetura de errores | Cuerpo de respuesta vacío | Resultado vacío |
| Formato incorrecto | Clase no válida | Respuesta con formato incorrecto | Error detectado |
| Mensajes | Clase válida / no válida | Respuestas correctas e incorrectas | Mensaje correspondiente |
| Conexión | Conjetura de errores | Servidor no disponible | Error de conexión |

#### Cliente — `GestionListaEsperaGUITest`

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Ventana | Clase válida | Creación de la ventana | Ventana correcta |
| Credenciales | Clase no válida | Usuario o contraseña vacíos | Mensaje de error |
| Lista de espera | Clase válida / no válida | Lista con solicitudes, vacía o consulta rechazada | Tabla actualizada o aviso |
| Huecos | Clase válida / no válida | Consulta con fecha, sin fecha o fecha incorrecta | Tabla actualizada o aviso |
| Prioridad | Clase válida / no válida | Cambio correcto, sin selección o rechazado | Prioridad actualizada o aviso |
| Retirar | Clase válida / no válida | Retirada correcta o sin selección | Solicitud retirada o aviso |
| Propuesta | Clase válida / conjetura de errores | Propuesta correcta, vacía o rechazada | Propuesta mostrada o aviso |
| Asignación | Clase válida / no válida | Asignación correcta, sin solicitud o sin hueco | Cita asignada o aviso |
| Actualización | Conjetura de errores | Fallo al recargar solicitudes o huecos | Mensaje de error |
| Formato incorrecto | Clase no válida | Respuesta incorrecta | Error detectado |
| Comunicación | Conjetura de errores | Error de conexión o autenticación | Mensaje de error |
| Arranque | Clase válida | Constructor y método `main` | Ventana iniciada |

### Resultados JUnit

Los informes disponibles en el repositorio recogen 180 pruebas sin fallos, errores ni omisiones. Confirmado con una ejecución de Maven el 1/12/2026.
<img width="559" height="168" alt="image" src="https://github.com/user-attachments/assets/7cf2e550-b386-4a96-8d7d-c13fff557ce8" />


### Comprobaciones manuales

Las comprobaciones manuales propuestas para verificar el funcionamiento de la aplicación son:

- Acceder con las credenciales del personal administrativo.
- Consultar las solicitudes pendientes.
- Modificar la prioridad de una solicitud.
- Retirar una solicitud de la lista de espera.
- Consultar los huecos disponibles.
- Consultar los huecos de una fecha determinada.
- Obtener una propuesta de asignación.
- Asignar una cita y comprobar que desaparecen la solicitud y el hueco correspondientes.
- Comprobar el comportamiento con credenciales incorrectas o usuarios sin permisos.
- Comprobar el comportamiento cuando el servidor de citas no está disponible.

### Construcción y verificación

La construcción y verificación del proyecto se realiza mediante Maven:

~~~bash
mvn clean verify
~~~

La integración continua se comprueba mediante GitHub Actions:

~~~bash
mvn -B verify
~~~

**Revisión independiente:** queda pendiente registrar quién revisó cada parte y la fecha, conforme al plan del equipo.

---

## 📊 Resumen de la Iteración 15

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Sheila, Celia | Hecho | Análisis textual |
| Análisis | Sheila, Celia | Hecho | Clases de análisis servidor y cliente |
| Diseño | Sheila, Celia | Hecho  | Clases y secuencia de diseño |
| Implementación | Sheila, Celia | Hecho | Código generado y revisado |
| Pruebas | Sheila, Celia | Hecho| JUnit y JaCoCo |

⏱️ **Horas previstas:** 22 h (requisitos 2, análisis 3, diseño 5, implementación 7, pruebas 5).💰 **Coste previsto:** 550 €.🗓️ **Duración prevista:** 5 días laborables.**Horas reales:** 23h. **Duración real:** 23h.Planificación completa: [Planificación](Planificación).