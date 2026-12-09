
# 🔁 Iteración 9

📅 **Inicio previsto:** 23/11 · **Fin previsto:** 25/11 · **Fin real registrado:** 21/11 (con adelanto) · **Versión:** servidor y cliente 1.7.0 · **Release:** [v1.0.0 (MVP)](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.0.0).

> La iteración se completó antes de su inicio previsto: el código se integró el 21/11 ([PR #52](https://github.com/SheilaCS/ISO2-2026-C201/pull/52)). Las fechas previstas se mantienen sin cambios, como indica la Planificación. Tras la liberación se completaron las pruebas con casos pairwise y clases de equivalencia ([PR #99](https://github.com/SheilaCS/ISO2-2026-C201/pull/99)).

### Horas y costes

⏱️ **Horas previstas:** 18 h.  
💰 **Coste previsto:** 450 € (18 h × 25 €/h).  
📅 **Duración prevista:** 3 días laborables.  
**Horas reales registradas:** 48 h.  
**Coste real registrado:** 1.200 € (48 h × 25 €/h).

## 📌 ¿Qué se ha realizado en la iteración 9?

El requisito funcional RF02 se desarrolla mediante el caso de uso CDU9 – Gestionar mis citas, correspondiente a la consulta y gestión de las citas programadas de los pacientes del Sistema Integral de Radiodiagnóstico e Imagen Médica del SESCAM.

RF02: Consultar y gestionar citas programadas (confirmar, solicitar cambio y cancelar).

Actor principal: Paciente.

Esta iteración forma parte de la fase de Construcción del Proceso Unificado de Desarrollo (PUD). Se han implementado tanto la parte de servidor como la parte de cliente.

Implementación: el servidor expone la interfaz `IGestionMisCitasService`, implementada por `GestionMisCitasServiceImpl`, y recibe las peticiones HTTP mediante `GestionMisCitasHttpServer`. Para acceder a las citas existentes utiliza `ICitasPacienteProveedor` y `ProveedorCitasHttp`.

El cliente es una ventana Swing (`GestionMisCitasGUI`) que valida los datos mediante `ValidacionesMisCitas` y se comunica con el servidor utilizando `MisCitasHttpClient`.

Las funcionalidades implementadas permiten consultar las citas de un paciente, confirmar una cita, solicitar un cambio indicando el motivo y cancelar una cita.

Dependencias: esta iteración depende de la Iteración 3 (RF13, CDU3), Gestión de Citas. El personal administrativo asigna las citas y el paciente puede consultarlas y gestionarlas posteriormente.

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

👤 **Realizado por:** Sheila y Celia

### Análisis textual del caso de uso

<img width="686" height="596" alt="image" src="https://github.com/user-attachments/assets/c3b0298e-aeab-468f-a2cd-5334113095fc" />

## Análisis

👤 **Realizado por:** Sheila y Celia

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor
<img width="826" height="135" alt="image" src="https://github.com/user-attachments/assets/71e0e83f-808d-4a6b-a4f9-c1f2c51f5d21" />





#### Aplicación Cliente
<img width="461" height="131" alt="image" src="https://github.com/user-attachments/assets/137f847e-3c41-4f33-b30c-af729dd17d7e" />




## Diseño

👤 **Realizado por:** [Sheila y Celia]

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor
<img width="773" height="500" alt="image" src="https://github.com/user-attachments/assets/9cd15d47-e58d-4449-b1e8-9c668d6e8691" />


#### Aplicación Cliente
<img width="521" height="395" alt="image" src="https://github.com/user-attachments/assets/a8f02c8f-6213-49c8-9755-0c8aaac5cd3b" />


### Vista dinámica – Diagrama de secuencia de diseño

Para confirmar cita:
#### Aplicación Servidor

<img width="749" height="300" alt="image" src="https://github.com/user-attachments/assets/6bbc77cf-28b1-4bcf-ad5c-04874a3e7c49" />



#### Aplicación Cliente
<img width="914" height="545" alt="image" src="https://github.com/user-attachments/assets/b96e3c67-7554-44fc-8029-9d234b6b9185" />




## Implementación

👤 **Realizado por:** Sheila

La implementación se ha realizado en Java, utilizando una arquitectura cliente-servidor y comunicación mediante HTTP.

### Aplicación Servidor

- **Rama:** feature/cdu09-miscitas.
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


[Código del servidor HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/3ea08c31eda76d711d9d0c38f6a2c7b7ba76fac0/servidor/src/main/java/com/sescam/radiodiagnostico/miscitas/GestionMisCitasHttpServer.java)

[Código del servicio de Mis Citas](https://github.com/SheilaCS/ISO2-2026-C201/blob/3ea08c31eda76d711d9d0c38f6a2c7b7ba76fac0/servidor/src/main/java/com/sescam/radiodiagnostico/miscitas/GestionMisCitasServiceImpl.java).

[Código de la interfaz del proveedor](https://github.com/SheilaCS/ISO2-2026-C201/blob/3ea08c31eda76d711d9d0c38f6a2c7b7ba76fac0/servidor/src/main/java/com/sescam/radiodiagnostico/miscitas/ICitasPacienteProveedor.java).

[Código de la interfaz del servicio](https://github.com/SheilaCS/ISO2-2026-C201/blob/3ea08c31eda76d711d9d0c38f6a2c7b7ba76fac0/servidor/src/main/java/com/sescam/radiodiagnostico/miscitas/IGestionMisCitasService.java).

[Código del proveedor HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/3ea08c31eda76d711d9d0c38f6a2c7b7ba76fac0/servidor/src/main/java/com/sescam/radiodiagnostico/miscitas/ProveedorCitasHttp.java).


### Operaciones HTTP

| Operación | Método y ruta | Parámetros | Resultado esperado |
|---|---|---|---|
| Consultar | `GET /miscitas/consultar` | `idPaciente` | Listado de citas |
| Confirmar | `POST /miscitas/confirmar` | `idCita`, `idPaciente` | Cita confirmada |
| Solicitar cambio | `POST /miscitas/cambio` | `idCita`, `idPaciente`, `motivo` | Cambio solicitado |
| Cancelar | `POST /miscitas/cancelar` | `idCita`, `idPaciente` | Cita cancelada |

El servidor devuelve respuestas HTTP indicando el resultado de cada operación. Todas las operaciones requieren la cabecera `Authorization` (HTTP Basic). El `idPaciente` debe coincidir con el paciente vinculado al usuario autenticado.

Las peticiones con datos incorrectos pueden producir un error 400, mientras que las peticiones que utilizan un método HTTP no permitido producen un error 405.
**Actualización (PR #120):** el servidor exige ahora autenticación HTTP Basic con el servicio del CDU1, y el identificador del paciente ya no se acepta sin comprobar. El rol `PACIENTE` solo puede operar sobre el paciente vinculado a su usuario (`historial.vinculos`; por defecto, `paciente.demo` → paciente 1) y recibe 403 si pide otro o si su usuario no tiene paciente asociado. El rol `MEDICO` solo puede consultar (`GET /miscitas/consultar`). Cualquier otro rol recibe 403, y las credenciales ausentes o incorrectas, 401. Si falta el `idPaciente` o no es numérico, la respuesta es 400.

### Aplicación Cliente

- **Paquete:** `com.sescam.radiodiagnostico.cliente.miscitas`.
- **Pantalla:** `GestionMisCitasGUI`.
- **Validaciones:** `ValidacionesMisCitas`.
- **Cliente HTTP:** `MisCitasHttpClient`.

El cliente se ha desarrollado mediante Java Swing.

La ventana "SESCAM - Gestión de mis citas" dispone de los siguientes campos:

- Usuario y contraseña (añadidos en la PR #120).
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

### Aplicación Cliente

[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/3ea08c31eda76d711d9d0c38f6a2c7b7ba76fac0/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/miscitas/GestionMisCitasGUI.java).

[Código de las validaciones](https://github.com/SheilaCS/ISO2-2026-C201/blob/3ea08c31eda76d711d9d0c38f6a2c7b7ba76fac0/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/miscitas/ValidacionesMisCitas.java).

[Código del cliente HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/3ea08c31eda76d711d9d0c38f6a2c7b7ba76fac0/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/miscitas/MisCitasHttpClient.java).
### Integración

La Iteración 9 incorpora las funcionalidades de Gestión de Mis Citas, tanto en el cliente como en el servidor.

La comunicación entre los componentes se realiza mediante HTTP.

La aplicación necesita ejecutar los siguientes componentes:

1. `GestionCitasHttpServer`, puerto 8080.
2. `GestionMisCitasHttpServer`, puerto 8082.
3. `GestionMisCitasGUI`, interfaz gráfica del paciente.


### Integración

La Iteración 9 incorpora la funcionalidad de Gestión de Mis Citas, desarrollada tanto en la aplicación cliente como en la aplicación servidor.

El código se desarrolló en la rama `feature/cdu09-miscitas` y se integró en `develop` mediante la [PR #52](https://github.com/SheilaCS/ISO2-2026-C201/pull/52).

**Pull Request:** [Añadir número y enlace de la PR].

**Commit de integración:** [Añadir identificador del commit].

El módulo de Mis Citas se comunica mediante HTTP con el módulo de Gestión de Citas de la Iteración 3. Esta integración permite que los pacientes consulten y gestionen las citas creadas previamente por el personal administrativo.

Para ejecutar la aplicación, primero se inicia `GestionCitasHttpServer` (método `main`, puerto 8080), después `GestionMisCitasHttpServer` (método `main`, puerto 8082) y, finalmente, `GestionMisCitasGUI` para abrir la interfaz gráfica del paciente.

Los enlaces al código permiten consultar las clases implementadas en el repositorio y verificar la correspondencia entre la documentación y la implementación.



---

## Pruebas

👤 **Código de pruebas:** Sheila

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
| `GestionCitasPacienteServiceTest` | 58 | 0 | 0 | 0 |
| **TOTAL** | **222** | **0** | **0** | **0** |


### Clases de equivalencia y valores límite

Para elegir los valores de prueba se divide el **dominio de entrada** de cada parámetro en conjuntos disjuntos, llamados **clases de equivalencia**, y se asume que el programa se comporta igual para cualquier valor de la misma clase. Cada clase viene condicionada por las reglas de negocio del caso de uso. También se incluye `this`, el estado del sistema, cuando influye en el resultado aunque no sea un parámetro.

Después se seleccionan los **valores límite** de cada clase, con la variante ligera: el valor que está en el extremo de la clase y el valor adyacente de la clase vecina (por ejemplo, 0 y 1 para un identificador que debe ser mayor que 0). Por último se añaden valores por **conjetura de errores**, es decir, valores con los que se intuye que el sistema podría fallar (textos vacíos, formatos incorrectos, caracteres extraños, etc.).

En las tablas, *(v. límite)* indica un valor límite y *(conjetura)* un valor propuesto por conjetura de errores; los demás valores representan su clase.

| Parámetro | Clases de equivalencia | Valores seleccionados |
|---|---|---|
| `idPaciente` | (−∞, 0]<br>[1, +∞) | -2<br>0 *(v. límite)*<br>1 *(v. límite)*<br>15<br>"abc" *(conjetura)* |
| `idCita` | (−∞, 0]<br>[1, +∞) | -2<br>0 *(v. límite)*<br>1 *(v. límite)*<br>40<br>"" *(conjetura)* |
| `motivo` (solicitar cambio) | Longitud 0 (vacío)<br>Longitud [1, 200]<br>Longitud [201, +∞) | "" *(v. límite)*<br>"a" *(v. límite)*<br>Motivo de 100 caracteres<br>Motivo de 200 caracteres *(v. límite)*<br>Motivo de 201 caracteres *(v. límite)*<br>"   " (solo espacios) *(conjetura)*<br>`null` *(conjetura)* |
| `this` (estado de la cita) | `PROGRAMADA`<br>`CONFIRMADA`<br>`CAMBIO_SOLICITADO`<br>`CANCELADA`<br>Cita ya pasada | Cita programada: confirmar y cambiar son válidos<br>Cita confirmada: confirmar se rechaza<br>Cita con cambio solicitado: confirmar y cambiar se rechazan<br>Cita cancelada: se rechaza<br>Cita de hace una hora *(v. límite)* |
| Pertenencia de la cita | La cita es del paciente<br>La cita es de otro paciente o no existe | Cita propia<br>Cita de otro paciente<br>Cita inexistente |


### Combinación de los valores de prueba: pairwise

Una vez elegidos los valores de cada parámetro, hay que combinarlos en casos de prueba. Probar todas las combinaciones (producto cartesiano) es inviable porque crece muy deprisa, y el criterio *each use* (cada valor en al menos un caso) es muy débil, porque nunca prueba valores de distintos parámetros juntos. Hemos elegido **pairwise (todos los pares)**: los casos se construyen de modo que cada par de valores de dos parámetros cualesquiera aparece al menos una vez. La mayoría de los fallos que dependen de la combinación de datos se deben a la interacción de solo dos parámetros, de modo que se detectan con un conjunto de casos mucho más pequeño. Así se busca el equilibrio entre mantenibilidad y capacidad de detección (*minimax*).

Aplicamos dos reglas:

- Se combinan por pairwise únicamente los valores **válidos**, incluidos los valores límite válidos.
- Cada valor **no válido** se prueba **por separado**, con el resto de valores válidos, para que un error no enmascare a otro (si hay dos datos incorrectos, el sistema solo informa del primero que comprueba).

Para la operación `solicitarCambioCita`, el producto cartesiano de todos los valores sería de **120 casos**; con este criterio bastan **13 casos** (4 pairwise y 9 de error). Los resultados esperados se derivan de las reglas de negocio del caso de uso.

**Casos con valores válidos (pairwise)**

| Nº | idCita | idPaciente | Motivo | Cita | Resultado esperado |
|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 car. | Programada | Cambio registrado |
| 2 | 1 | 1 | 200 car. | Confirmada | Cambio registrado |
| 3 | 1 | 1 | 1 car. | Confirmada | Cambio registrado |
| 4 | 1 | 1 | 200 car. | Programada | Cambio registrado |

 **Casos con un valor no válido (se prueba uno cada vez)**

| Nº | idCita | idPaciente | Motivo | Cita | Resultado esperado |
|---|---|---|---|---|---|
| 5 | **0** | 1 | 1 car. | Programada | Rechazada (ID no válido) |
| 6 | 1 | **0** | 1 car. | Programada | Rechazada (ID no válido) |
| 7 | 1 | 1 | **null** | Programada | Rechazada (motivo obligatorio) |
| 8 | 1 | 1 | **""** | Programada | Rechazada (motivo obligatorio) |
| 9 | 1 | 1 | **201 car.** | Programada | Rechazada (motivo demasiado largo) |
| 10 | 1 | 1 | 1 car. | **Con cambio solicitado** | Rechazada (ya hay un cambio solicitado) |
| 11 | 1 | 1 | 1 car. | **Cancelada** | Rechazada (cita cancelada) |
| 12 | 1 | 1 | 1 car. | **Ya pasada** | Rechazada (cita ya pasada) |
| 13 | 1 | 1 | 1 car. | **De otro paciente** | Rechazada (no pertenece al paciente) |

**Pruebas que implementan estos casos**

| Casos | Prueba |
|---|---|
| 1 a 4 | `testSolicitarCambioPairwiseValido` (`GestionCitasPacienteServiceTest`, parametrizada, 4 ejecuciones) |
| 5 y 6 | `testSolicitarCambioIdsNoValidos` (`GestionMisCitasServiceTest`) |
| 7 y 8 | `testSolicitarCambioSinMotivo` (`GestionMisCitasServiceTest` y `GestionCitasPacienteServiceTest`) |
| 9 | `testSolicitarCambioMotivoDemasiadoLargo` |
| 10 | `testSolicitarCambioDosVeces` |
| 11 | `testSolicitarCambioCitaCancelada` |
| 12 | `testSolicitarCambioCitaPasada` |
| 13 | `testSolicitarCambioCitaDeOtroPaciente` |


### Diseño de casos de prueba

Casos diseñados con clases de equivalencia, valores límite y conjetura de errores. Corresponden a las pruebas implementadas; los casos pairwise se relacionan con ellas en la tabla anterior. 

Se comprueban situaciones válidas e incorrectas, incluyendo identificadores negativos, datos nulos, motivos vacíos, límites de longitud y errores de conexión.

Las siguientes tablas resumen escenarios de prueba representativos. Para documentar los 222 casos individualmente, se deben completar y contrastar con los métodos JUnit del repositorio.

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


### Resultados JUnit

La ejecución de las pruebas correspondientes a la Iteración 9 ha finalizado correctamente.

Se han superado 164 pruebas automatizadas, sin fallos, errores ni pruebas omitidas.

<img width="546" height="102" alt="image" src="https://github.com/user-attachments/assets/1ea0dd85-e6cb-466d-a340-34186494c955" />


### Comprobaciones manuales

Se ha comprobado el funcionamiento de la aplicación mediante la ejecución de los servidores y las interfaces gráficas. Tras la PR #120 se repitió la comprobación con `paciente.demo` / `demo` y el ID de paciente 1. Con otro ID de paciente, el servidor responde 403, y sin credenciales, 401.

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



---

## 📊 Resumen de la Iteración 9

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Sheila,Celia | Pendiente de documentar | Análisis textual |
| Análisis | Sheila,Celia | Pendiente de documentar | Diagramas de análisis |
| Diseño | Sheila,Celia | Pendiente de documentar | Diagramas de diseño y secuencia |
| Implementación | Sheila,Celia | Implementada | Cliente y servidor HTTP |
| Pruebas | Sheila,Celia | Correctas | 164 pruebas JUnit superadas |

**⏱️ Horas previstas:** 18h. **💰 Coste previsto:** 450 €. **📅 Duración prevista:** 3 días laborables.
**⏱️ Horas reales:** 48.**📅 Duración real:** 48**🔗 Planificación completa:**[Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).
