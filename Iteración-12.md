# 🔁 Iteración 12

📅 **Inicio previsto:** 26/11 · **Fin previsto:** 30/11 · **Fin real registrado:** 25/11 (con adelanto) · **Versión:** servidor y cliente 1.10.0 · **Release:** [v1.0.0 (MVP, adelantada)](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.0.0).

> La iteración se completó antes de su inicio previsto: el código se integró el 25/11 ([PR #70](https://github.com/SheilaCS/ISO2-2026-C201/pull/70)). Estaba prevista para una versión posterior, pero se publicó en la v1.0.0 por estar terminada y aprobada. Las fechas previstas se mantienen sin cambios, como indica la Planificación. Tras la liberación se completaron las pruebas con casos pairwise y clases de equivalencia ([PR #99](https://github.com/SheilaCS/ISO2-2026-C201/pull/99)).

### Horas y costes

⏱️ **Horas previstas:** 18 h (requisitos 2, análisis 2, diseño 4, implementación 6, pruebas 4).  
💰 **Coste previsto:** 450 € (18 h × 25 €/h).  
📅 **Duración prevista:** 3 días laborables.  
**Horas reales registradas:** 24 h.  
**Coste real registrado:** 600 € (24 h × 25 €/h).

## 📌 ¿Qué se ha realizado en la iteración 12?

El requisito funcional RF04 se realiza mediante el caso de uso **CDU12 – Consultar historial de pruebas, desarrollado por la pareja C (Sheila Calzado y Celia Barba). Tiene parte de servidor y parte de cliente, y ambas se han implementado en esta iteración.

RF04: Consultar el historial de pruebas realizadas. Actores: paciente y médico. Forma parte de la fase de Construcción y permite consultar las pruebas diagnósticas realizadas anteriormente por un paciente, teniendo en cuenta los permisos de acceso correspondientes.

Implementación: el servidor expone la interfaz `IHistorialService`, implementada por `HistorialServiceImpl`, y recibe las peticiones por HTTP a través de `GestionHistorialHttpServer`. El cliente es una ventana Swing (`GestionHistorialGUI`) que utiliza `HistorialHttpClient` para comunicarse con el servidor y `ValidacionesHistorial` para validar los datos introducidos.

Dependencias: necesita la gestión de pacientes (RF12, CDU4) y el registro de realización de pruebas (RF10, CDU7). Para obtener las pruebas realizadas se dispone de la interfaz `IHistorialPruebasProveedor` y sus implementaciones. El acceso al historial se apoya en la interfaz `IVinculoPaciente`, que permite desacoplar la comprobación del vínculo con el paciente.

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#-resumen-de-la-iteración-12)


## Requisitos

👤 **Realizado por:** Sheila y Celia.

### Análisis textual del caso de uso

El paciente consulta su historial de pruebas realizadas y el médico consulta el historial de pruebas realizadas de los pacientes a los que tiene acceso autorizado.

<img width="552" height="400" alt="image" src="https://github.com/user-attachments/assets/d429b201-764e-4720-8fed-24271f03f763" />


## Análisis

👤 **Realizado por:** Sheila y Celia.

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor

<img width="467" height="425" alt="image" src="https://github.com/user-attachments/assets/861eb6d9-5eb8-4717-82dc-96500bd120fe" />

#### Aplicación Cliente

<img width="350" height="250" alt="image" src="https://github.com/user-attachments/assets/09274e58-b4a5-4e62-9f84-3befb25031ad" />


## Diseño

👤 **Realizado por:** Sheila y Celia.

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor
<img width="895" height="437" alt="image" src="https://github.com/user-attachments/assets/231c998c-8c1e-4c66-9ef0-dbb0e68012c3" />

#### Aplicación Cliente

<img width="711" height="527" alt="image" src="https://github.com/user-attachments/assets/e79c6d9e-ba24-47a2-815f-6600244dfa30" />


### Vista dinámica – Diagrama de secuencia de diseño

#### Aplicación Servidor
<img width="728" height="715" alt="image" src="https://github.com/user-attachments/assets/59191291-8f46-4d6e-985d-b519ac5854d1" />



#### Aplicación Cliente
<img width="1091" height="704" alt="image" src="https://github.com/user-attachments/assets/4056bdea-4063-4287-a0da-0916acdff7d3" />


---

## Implementación

👤 **Realizado por:**Sheila.

El cliente se ha implementado en Java Swing. La pantalla, las validaciones y la comunicación con el servidor se mantienen separadas, y el cliente se comunica con el servidor mediante peticiones HTTP.

### Aplicación Servidor

- **Rama:** feature/cdu12-historial.
- **Paquete:** `com.sescam.radiodiagnostico.historial`.
- **Interfaz:** `IHistorialService`.
- **Implementación:** `HistorialServiceImpl`.
- **Servidor HTTP:** `GestionHistorialHttpServer`.
- **Interfaz de proveedor de pruebas:** `IHistorialPruebasProveedor`.
- **Proveedor en memoria:** `ProveedorHistorialEnMemoria`.
- **Proveedor de realización:** `ProveedorHistorialRealizacion`.
- **Interfaz de vínculo con el paciente:** `IVinculoPaciente`.
- **Implementación del vínculo:** `VinculoPacienteEnMemoria`.

El servidor gestiona las consultas del historial de pruebas realizadas. La lógica de negocio se mantiene separada de la comunicación HTTP y del mecanismo utilizado para obtener las pruebas de los pacientes.

La clase `HistorialServiceImpl` contiene la lógica del servicio de historial. La interfaz `IHistorialPruebasProveedor` permite obtener las pruebas realizadas sin acoplar directamente el servicio a una implementación concreta.

La interfaz `IVinculoPaciente` permite abstraer la comprobación de la relación entre el usuario y el paciente cuyo historial se solicita.

#### Clases auxiliares

| Clase | Descripción |
|---|---|
| `PruebaRealizada` | Representa una prueba realizada. |
| `ResultadoHistorial` | Representa el resultado de una consulta del historial. |
| `RegistroConsultas` | Gestiona el registro de consultas realizadas. |
| `ProveedorHistorialEnMemoria` | Proporciona datos de pruebas almacenados en memoria. |
| `ProveedorHistorialRealizacion` | Proporciona datos procedentes del módulo de realización de pruebas. |
| `VinculoPacienteEnMemoria` | Gestiona los vínculos con pacientes en memoria. |

#### Reglas de negocio

Los identificadores utilizados en las consultas deben ser válidos. El paciente debe poder consultar su propio historial y el médico debe disponer de autorización para consultar el historial del paciente solicitado.

La consulta debe recuperar las pruebas realizadas correspondientes al paciente y gestionar adecuadamente los casos en los que no existan pruebas o no se permita el acceso.

[Código del servicio de historial](https://github.com/SheilaCS/ISO2-2026-C201/blob/b6cf026aa4124f9a47818cfceae114ed7a6c1154/servidor/src/main/java/com/sescam/radiodiagnostico/historial/HistorialServiceImpl.java).

[Código del servidor HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/b6cf026aa4124f9a47818cfceae114ed7a6c1154/servidor/src/main/java/com/sescam/radiodiagnostico/historial/GestionHistorialHttpServer.java).

[Código de la interfaz del servicio](https://github.com/SheilaCS/ISO2-2026-C201/blob/b6cf026aa4124f9a47818cfceae114ed7a6c1154/servidor/src/main/java/com/sescam/radiodiagnostico/historial/IHistorialService.java).

#### Operaciones HTTP

| Operación | Método y ruta | Parámetros | Respuesta correcta | Respuesta si falla |
|---|---|---|---|---|
| Consultar historial | `GET /historial` | `paciente` (único parámetro) | Pruebas realizadas del paciente | 400 datos incorrectos, 401 credenciales, 403 sin permiso, 404 ruta, 405 método, 503 origen no disponible, 500 error interno |

Escucha en `127.0.0.1`, puerto `8088` (configurable con la propiedad `historial.puerto`). Usa autenticación HTTP Basic.
### Aplicación Cliente

- **Rama:** feature/cdu12-historial.
- **Paquete:** `com.sescam.radiodiagnostico.cliente.historial`.
- **Pantalla:** `GestionHistorialGUI`.
- **Validaciones:** `ValidacionesHistorial`.
- **Cliente HTTP:** `HistorialHttpClient`.
- **Clase de datos:** `PruebaHistorial`.
- **Clase de respuesta:** `RespuestaHistorial`.

La aplicación cliente proporciona una interfaz gráfica para consultar el historial de pruebas realizadas.

La clase `GestionHistorialGUI` permite al usuario introducir los datos necesarios para realizar la consulta y visualizar el resultado recibido del servidor.

La clase `ValidacionesHistorial` se encarga de comprobar los datos introducidos antes de realizar la petición.

La clase `HistorialHttpClient` gestiona la comunicación HTTP con el servidor, manteniendo esta responsabilidad separada de la interfaz gráfica.

Las clases `PruebaHistorial` y `RespuestaHistorial` representan los datos de las pruebas y el resultado de la consulta, respectivamente.

[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/b6cf026aa4124f9a47818cfceae114ed7a6c1154/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/historial/GestionHistorialGUI.java).

[Código de las validaciones](https://github.com/SheilaCS/ISO2-2026-C201/blob/b6cf026aa4124f9a47818cfceae114ed7a6c1154/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/historial/ValidacionesHistorial.java).

[Código del cliente HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/b6cf026aa4124f9a47818cfceae114ed7a6c1154/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/historial/HistorialHttpClient.java).



### Integración

La implementación del cliente y del servidor se encuentra integrada en la rama `develop` del repositorio.

- **Rama de desarrollo:** feature/cdu12-historial.
- **Pull Request:** 71.
- **Commit de referencia:** `8a5ae64`.

Los enlaces al código apuntan al commit de referencia para conservar la trazabilidad de la versión consultada.

Para ejecutar la aplicación, se inicia primero `GestionHistorialHttpServer` y posteriormente `GestionHistorialGUI`, mediante sus correspondientes métodos `main`.

---

## Pruebas

👤 **Código de pruebas:** Sheila.

Las pruebas unitarias se realizan mediante JUnit y se ejecutan desde la raíz del proyecto mediante:

```bash
mvn clean verify
```

Los resultados de la ejecución se recogen en la siguiente tabla:

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `HistorialServiceImplTest` | 21 | 0 | 0 | 0 |
| `GestionHistorialHttpServerTest` | 29 | 0 | 0 | 0 |
| `ProveedorHistorialRealizacionTest` | 11 | 0 | 0 | 0 |
| `VinculoPacienteEnMemoriaTest` | 24 | 0 | 0 | 0 |
| `ValidacionesHistorialTest` | 27 | 0 | 0 | 0 |
| `HistorialHttpClientTest` | 18 | 0 | 0 | 0 |
| `GestionHistorialGUITest` | 18 | 0 | 0 | 0 |
| **Total** | **148** | **0** | **0** | **0** |


### Clases de equivalencia y valores límite

Para elegir los valores de prueba se divide el **dominio de entrada** de cada parámetro en conjuntos disjuntos, llamados **clases de equivalencia**, y se asume que el programa se comporta igual para cualquier valor de la misma clase. Cada clase viene condicionada por las reglas de negocio del caso de uso. También se incluye `this`, el estado del sistema, cuando influye en el resultado aunque no sea un parámetro.

Después se seleccionan los **valores límite** de cada clase, con la variante ligera: el valor que está en el extremo de la clase y el valor adyacente de la clase vecina (por ejemplo, 0 y 1 para un identificador que debe ser mayor que 0). Por último se añaden valores por **conjetura de errores**, es decir, valores con los que se intuye que el sistema podría fallar (textos vacíos, formatos incorrectos, caracteres extraños, etc.).

En las tablas, *(v. límite)* indica un valor límite y *(conjetura)* un valor propuesto por conjetura de errores; los demás valores representan su clase.


| Parámetro | Clases de equivalencia | Valores seleccionados |
|---|---|---|
| `usuario` | Texto no vacío<br>Vacío | "paciente1"<br>"a" *(v. límite)*<br>"" *(v. límite)*<br>"   " *(conjetura)* |
| `clave` | Longitud ≥ 1<br>Longitud 0 | "clave123"<br>"x" *(v. límite)*<br>"" *(v. límite)*<br>`null` *(conjetura)* |
| `idPaciente` (cliente: longitud) | Longitud 0<br>Longitud [1, 50]<br>Longitud [51, +∞) | "" *(v. límite)*<br>"a" *(v. límite)*<br>"pac-01"<br>50 caracteres *(v. límite)*<br>51 caracteres *(v. límite)* |
| `idPaciente` (cliente: caracteres) | Letras, números, `.`, `-` y `_`<br>Cualquier otro carácter | "Pac_01.a-2"<br>"pac 1" (espacio) *(conjetura)*<br>"pac@1" *(conjetura)*<br>"../x" *(conjetura)*<br>`null` *(conjetura)* |
| `idPaciente` (servidor) | Texto no vacío<br>Vacío o solo espacios | "pac-01"<br>"" *(v. límite)*<br>"   " *(conjetura)*<br>`null` *(conjetura)* |
| Rol y sesión (servidor) | `PACIENTE`<br>`MEDICO`<br>Otro rol<br>Sin sesión | Paciente<br>Médico<br>Administrativo (se rechaza como prohibido)<br>Sesión nula *(conjetura)* |
| `this` (acceso al historial) | Paciente con paciente asociado que consulta el suyo<br>Paciente que consulta el de otro<br>Paciente sin paciente asociado<br>Médico (consulta cualquier paciente)<br>Servicio de pruebas no disponible | Su propio ID<br>ID distinto al suyo<br>Usuario paciente sin vínculo *(conjetura)*<br>Médico consulta un paciente<br>Fallo del proveedor *(conjetura)* |



### Combinación de los valores de prueba: pairwise

Una vez elegidos los valores de cada parámetro, hay que combinarlos en casos de prueba. Probar todas las combinaciones (producto cartesiano) es inviable porque crece muy deprisa, y el criterio *each use* (cada valor en al menos un caso) es muy débil, porque nunca prueba valores de distintos parámetros juntos. Hemos elegido **pairwise (todos los pares)**: los casos se construyen de modo que cada par de valores de dos parámetros cualesquiera aparece al menos una vez. La mayoría de los fallos que dependen de la combinación de datos se deben a la interacción de solo dos parámetros, de modo que se detectan con un conjunto de casos mucho más pequeño. Así se busca el equilibrio entre mantenibilidad y capacidad de detección (*minimax*).

Aplicamos dos reglas:

- Se combinan por pairwise únicamente los valores **válidos**, incluidos los valores límite válidos.
- Cada valor **no válido** se prueba **por separado**, con el resto de valores válidos, para que un error no enmascare a otro (si hay dos datos incorrectos, el sistema solo informa del primero que comprueba).

Para la operación `consultarHistorial`, el producto cartesiano de todos los valores sería de **48 casos**; con este criterio bastan **9 casos** (3 pairwise y 6 de error). Los resultados esperados se derivan de las reglas de negocio del caso de uso.

En esta operación existe una restricción: un paciente no puede consultar el historial de otro. Esa combinación (Paciente con el ID de otro paciente) no se incluye entre los casos válidos y se prueba como caso de error.

**Casos con valores válidos (pairwise)**

| Nº | Sesión | idPaciente | Paciente asociado | Servicio de pruebas | Resultado esperado |
|---|---|---|---|---|---|
| 1 | Paciente | pac-01 (el suyo) | Sí | Disponible | CORRECTO |
| 2 | Médico | pac-02 (otro) | Sí | Disponible | CORRECTO |
| 3 | Médico | pac-01 (el suyo) | Sí | Disponible | CORRECTO |

**Casos con un valor no válido (se prueba uno cada vez)**

| Nº | Sesión | idPaciente | Paciente asociado | Servicio de pruebas | Resultado esperado |
|---|---|---|---|---|---|
| 4 | **Sin sesión** | pac-01 (el suyo) | Sí | Disponible | NO_AUTENTICADO |
| 5 | **Administrativo** | pac-01 (el suyo) | Sí | Disponible | PROHIBIDO (rol) |
| 6 | Médico | **""** | Sí | Disponible | DATOS_INVALIDOS |
| 7 | Paciente | **pac-02 (otro)** | Sí | Disponible | PROHIBIDO (historial de otro paciente) |
| 8 | Paciente | pac-01 (el suyo) | **No** | Disponible | PROHIBIDO (sin paciente asociado) |
| 9 | Médico | pac-01 (el suyo) | Sí | **No disponible** | NO_DISPONIBLE |


**Pruebas que implementan estos casos** (`HistorialServiceImplTest`)

| Casos | Prueba |
|---|---|
| 1 | `pacienteConsultaSuHistorial` |
| 2 | `medicoConsultaCualquierPaciente` |
| 3 | `medicoNoNecesitaVinculo` |
| 4 | `sinSesionSeRechaza` |
| 5 | `rolesSinPermisoSonRechazados` |
| 6 | `identificadorIncorrecto` (nulo, vacío y en blanco) |
| 7 | `pacienteNoConsultaHistorialAjeno` |
| 8 | `pacienteSinVinculo` |
| 9 | `origenNoDisponible` |


### Diseño de casos de prueba
Casos diseñados con clases de equivalencia, valores límite y conjetura de errores. Corresponden a las pruebas implementadas; los casos pairwise se relacionan con ellas en la tabla anterior.

#### Servidor — `HistorialServiceImplTest`

| Nº | Técnica | Operación y datos | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Paciente consulta su historial | CORRECTO, de la prueba más reciente a la más antigua |
| 2 | Clase válida | Médico consulta el historial de cualquier paciente | CORRECTO |
| 3 | Clase no válida | Paciente consulta el historial de otro paciente | PROHIBIDO |
| 4 | Valor límite | Paciente vinculado al número 1 pide "1", "2", "01", "10", "0" o su nombre de usuario | CORRECTO solo con "1"; PROHIBIDO en el resto (6 ejecuciones) |
| 5 | Conjetura de errores | Identificador con espacios alrededor (" 1 ") | CORRECTO |
| 6 | Conjetura de errores | Paciente sin paciente asociado | PROHIBIDO y consulta registrada |
| 7 | Clase válida | Médico consulta sin necesitar vínculo | CORRECTO |
| 8 | Clase no válida | Rol administrativo o administrador | PROHIBIDO (2 ejecuciones) |
| 9 | Conjetura de errores | Sin sesión | NO_AUTENTICADO |
| 10 | Dato nulo / vacío | Identificador nulo, vacío o en blanco | DATOS_INVALIDOS (3 ejecuciones) |
| 11 | Clase válida | Paciente sin pruebas realizadas | CORRECTO con historial vacío |
| 12 | Conjetura de errores | Origen de pruebas no disponible | NO_DISPONIBLE |
| 13 | Clase válida | Consultas aceptadas y rechazadas | Todas quedan anotadas en el registro |
#### Servidor HTTP — `GestionHistorialHttpServerTest`

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Comprobación | Clase válida | Servidor activo | Mensaje de servidor funcionando |
| Consulta | Clase válida | Petición con datos correctos | Historial obtenido |
| Consulta | Clase no válida | Identificadores incorrectos | Petición rechazada |
| Autorización | Clase no válida | Usuario sin autorización | Acceso denegado |
| Parámetros | Conjetura de errores | Parámetros ausentes o vacíos | Error gestionado |
| Rutas y métodos | Conjetura de errores | Ruta o método HTTP incorrecto | Error HTTP |
| Errores internos | Conjetura de errores | Fallo del servicio | Error gestionado |
| Arranque | Clase válida | Creación e inicio del servidor | Servidor iniciado |

#### Servidor — `ProveedorHistorialRealizacionTest`

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Obtención de pruebas | Clase válida | Paciente con pruebas realizadas | Pruebas recuperadas |
| Historial vacío | Clase válida | Paciente sin pruebas | Lista vacía |
| Datos incorrectos | Clase no válida | Datos no válidos recibidos | Error gestionado |
| Comunicación | Conjetura de errores | Fallo de conexión con el proveedor | Error gestionado |
| Respuesta | Conjetura de errores | Respuesta incorrecta del proveedor | Error gestionado |

#### Servidor — `VinculoPacienteEnMemoriaTest`

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Vínculo existente | Clase válida | Usuario vinculado con el paciente | Acceso autorizado |
| Vínculo inexistente | Clase no válida | Usuario no vinculado con el paciente | Acceso rechazado |
| Identificadores | Valor límite | Identificador igual a 0 | Dato no válido |
| Identificadores | Clase no válida | Identificadores negativos | Datos no válidos |
| Varios vínculos | Clase válida | Usuario vinculado con varios pacientes | Vínculos reconocidos |

#### Cliente — `ValidacionesHistorialTest`

| Nº | Técnica | Dato | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Usuario con contenido ("medico.demo", "a") | Válido |
| 2 | Clase no válida | Usuario nulo, vacío o en blanco | Rechazado |
| 3 | Clase válida | Contraseña con contenido | Válida |
| 4 | Clase no válida | Contraseña nula o vacía | Rechazada |
| 5 | Clase válida | ID con letras, números, `.`, `-` y `_` ("paciente.demo", "P-1", "a_b") | Válido |
| 6 | Valor límite | ID de 1 y de 50 caracteres | Válido |
| 7 | Valor límite | ID de 51 caracteres | Rechazado |
| 8 | Conjetura de errores | ID con espacios laterales | Válido (se recortan) |
| 9 | Clase no válida | ID con espacios interiores o símbolos ("a b", "a;b", "a&b", "<x>", "ñandú") | Rechazado |
| 10 | Dato nulo / vacío | ID nulo, vacío o en blanco | Rechazado |

#### Cliente — `HistorialHttpClientTest`

| Grupo | Técnica | Caso | Resultado esperado |
|---|---|---|---|
| Consulta | Clase válida | Consultar historial con datos correctos | Petición HTTP correcta |
| Respuesta | Clase válida | Servidor devuelve pruebas realizadas | Datos interpretados correctamente |
| Historial vacío | Clase válida | Servidor devuelve un historial vacío | Respuesta vacía gestionada |
| Autorización | Clase no válida | Servidor deniega el acceso | Error de autorización gestionado |
| Comunicación | Conjetura de errores | Fallo de conexión | Error gestionado |
| Respuesta incorrecta | Conjetura de errores | Datos inesperados del servidor | Error gestionado |
| Constructor | Clase válida | Creación del cliente HTTP | Cliente creado |

#### Cliente — `GestionHistorialGUITest`

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Ventana | Clase válida | Creación de la interfaz gráfica | Ventana correcta |
| Consulta | Clase válida | Introducción de datos correctos | Historial mostrado |
| Datos incorrectos | Clase no válida | Identificadores incorrectos | Mensaje de error sin consultar al servidor |
| Historial vacío | Clase válida | Consulta sin pruebas realizadas | Historial vacío o aviso |
| Tabla | Clase válida | Consulta con varias pruebas | Datos mostrados correctamente |
| Autorización | Clase no válida | Consulta sin permisos | Mensaje de acceso denegado |
| Comunicación | Conjetura de errores | Error de conexión con el servidor | Mensaje de error |
| Arranque | Clase válida | Constructor y método `main` | Ventana iniciada |

### Resultados JUnit
<img width="566" height="134" alt="image" src="https://github.com/user-attachments/assets/84580968-ab98-45d4-9c23-7f6020bdce84" />


### Construcción y verificación

La construcción y verificación del proyecto se realiza mediante Maven y la integración continua de GitHub Actions.


## 📊 Resumen de la Iteración 12

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Sheila, Celia | Hecho | Análisis textual |
| Análisis | Sheila, Celia | Hecho | Clases de análisis servidor y cliente |
| Diseño | Sheila, Celia | Hecho| Clases y secuencia de diseño |
| Implementación | Sheila, Celia | Hecho | Código generado e integrado en develop |
| Pruebas | Sheila, Celia | Hecho | Pruebas JUnit |

⏱️ **Horas previstas:** 18 h (requisitos 2, análisis 2, diseño 4, implementación 6, pruebas 4).💰 **Coste previsto:** 450 €.🗓️ **Duración prevista:** 3 días laborables.**Horas reales:** 24h .**Duración real:** 24h.Planificación completa: [Planificación](Planificación).