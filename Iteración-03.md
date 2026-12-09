# 🔁 Iteración 3 

📅 **Inicio previsto:** 09/11 · **Fin previsto:** 13/11 · **Fin real registrado:** 19/11 (con retraso) · **Versión:** servidor y cliente 1.2.0 · **Release:** [v1.0.0 (MVP)](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.0.0).

> La iteración se completó seis días después de su fin previsto: el código se integró el 19/11 ([PR #32](https://github.com/SheilaCS/ISO2-2026-C201/pull/32) y [PR #45](https://github.com/SheilaCS/ISO2-2026-C201/pull/45)). Las fechas previstas se mantienen sin cambios, como indica la Planificación. Tras la liberación se completaron las pruebas con casos pairwise y clases de equivalencia ([PR #99](https://github.com/SheilaCS/ISO2-2026-C201/pull/99)).

### Horas y costes

⏱️ **Horas previstas:** 25 h (requisitos 2, análisis 4, diseño 5, implementación 9, pruebas 5).  
💰 **Coste previsto:** 625 € (25 h × 25 €/h).  
📅 **Duración prevista:** 5 días laborables (9–13 nov).  
**Horas reales registradas:** 12 h (aproximadamente).  
**Coste real registrado:** 300 € (12 h × 25 €/h).  
**Duración real registrada:** 4 días laborables (3–6 nov).
## 📌 ¿Qué se ha realizado en la iteración 3?

El requisito funcional **RF13** se realiza mediante el caso de uso **CDU3 – Gestionar citas**, desarrollado por la **pareja C** (Sheila Calzado y Celia Barba). Tiene parte de servidor y parte de cliente, y ambas se han implementado en esta iteración.

**RF13:** Gestionar citas (asignar, reprogramar, cancelar) a partir de las solicitudes médicas. Actor: personal administrativo. Forma parte de la fase de Elaboración: convierte las solicitudes de prueba en citas reales y fija el flujo de citación del sistema.

**Implementación:** el servidor expone la interfaz `IGestionCitasService`, implementada por `GestionCitasServiceImpl`, y recibe las peticiones por HTTP a través de `GestionCitasHttpServer`. El cliente es una ventana Swing (`GestionCitasGUI`) que usa `CitasHttpClient`. Las citas se guardan en memoria.

**Dependencias:** necesita solicitudes (RF06, CDU2), pacientes (RF12, CDU4) y agendas (RF14, CDU6), que se desarrollan en otras iteraciones. Por eso, de momento, la solicitud y el paciente se reciben como identificadores sin comprobar que existan, y el horario ocupado se detecta comparando con otras citas. Cuando esas iteraciones estén integradas se sustituirá por sus interfaces.

## ℹ️ Índice
1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#resumen-de-la-iteración-3)

* * *

## Requisitos
**👤 Realizado por:** Sheila y Celia

### Análisis textual del caso de uso

<img width="674" height="441" alt="Captura de pantalla 2026-11-04 a las 17 32 41" src="https://github.com/user-attachments/assets/d8979105-266d-4dd1-bab7-4769a222a141" />

* * *

## Análisis
**👤 Realizado por:** Sheila y Celia

### Vista estática – Diagrama de clases de análisis
#### Aplicación Servidor
<img width="952" height="125" alt="Captura de pantalla 2026-11-04 a las 22 47 08" src="https://github.com/user-attachments/assets/878cb390-0ed6-4e5d-95e4-51958bf177b4" />


#### Aplicación Cliente
<img width="954" height="102" alt="Captura de pantalla 2026-11-04 a las 22 47 31" src="https://github.com/user-attachments/assets/4ea6a349-cfb1-4b91-9c1e-cd3887263698" />



* * *

## Diseño
**👤 Realizado por:** Sheila y Celia

### Vista estática – Diagrama de clases de diseño
#### Aplicación Servidor
<img width="969" height="429" alt="Captura de pantalla 2026-11-04 a las 22 46 47" src="https://github.com/user-attachments/assets/ce9c9de5-e966-4915-97a1-a5cd993de3b4" />

#### Aplicación Cliente
<img width="604" height="649" alt="Captura de pantalla 2026-11-04 a las 22 45 52" src="https://github.com/user-attachments/assets/cdbb067b-0e69-4a5d-81db-c49b064bf955" />



### Vista dinámica – Diagrama de secuencia de diseño
#### Aplicación Servidor
<img width="962" height="340" alt="Captura de pantalla 2026-11-04 a las 22 48 05" src="https://github.com/user-attachments/assets/dd8cc2b4-7642-4004-b4ac-2d48eea47f84" />


#### Aplicación Cliente
<img width="954" height="502" alt="Captura de pantalla 2026-11-04 a las 22 48 29" src="https://github.com/user-attachments/assets/dc0bf000-4bbe-4a74-9601-1cd0645eff60" />



* * *

## Implementación

👤 **Realizado por:** Celia.

El cliente se ha implementado en Java Swing. La pantalla, las validaciones y la comunicación con el servidor se mantienen separadas, y el cliente se comunica con el servidor mediante peticiones HTTP.

### Aplicación Servidor

- **Rama:** `feature/cdu03-cliente-citas`.
- **Paquete:** `com.sescam.radiodiagnostico.citas`.
- **Interfaz:** `IGestionCitasService`.
- **Implementación:** `GestionCitasServiceImpl`.
- **Servidor HTTP:** `GestionCitasHttpServer`.

El servidor gestiona las citas en memoria. Permite asignar, reprogramar, cancelar y consultar citas, y devuelve un mensaje con el resultado de cada operación. Escucha en `127.0.0.1`, puerto 8080 (configurable con la propiedad `citas.puerto`).

Reglas de negocio: los IDs deben ser enteros mayores que 0, la fecha y la hora deben ser válidas y futuras, y no puede haber dos citas `PROGRAMADA` en el mismo horario. Una cita cancelada libera su horario y ya no puede reprogramarse ni cancelarse de nuevo.

[Código del servicio de citas](https://github.com/SheilaCS/ISO2-2026-C201/blob/0d8c4ea/servidor/src/main/java/com/sescam/radiodiagnostico/citas/GestionCitasServiceImpl.java).

[Código del servidor HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/0d8c4ea/servidor/src/main/java/com/sescam/radiodiagnostico/citas/GestionCitasHttpServer.java).

| Operación | Método y ruta | Parámetros | Respuesta correcta | Respuesta si falla |
|---|---|---|---|---|
| Comprobar servidor | `GET /citas` | – | Servidor de citas SESCAM funcionando | – |
| Asignar | `POST /citas/asignar` | `solicitud`, `paciente`, `fecha`, `hora` | Cita asignada correctamente | No se ha podido asignar la cita |
| Reprogramar | `POST /citas/reprogramar` | `id`, `fecha`, `hora` | Cita reprogramada correctamente | No se ha podido reprogramar la cita |
| Cancelar | `POST /citas/cancelar` | `id` | Cita cancelada correctamente | No se ha podido cancelar la cita |
| Consultar | `GET /citas/consultar?id=` | `id` | Datos de la cita | No existe una cita con ese ID. |

Los errores HTTP son 404 (ruta o método no permitido), 400 (datos incorrectos) y 500 (error interno).

**Actualización (PR #120):** el servidor exige ahora autenticación HTTP Basic con el servicio del CDU1. El rol `ADMINISTRATIVO` tiene acceso completo y `MEDICO` solo puede consultar (`GET`). Cualquier otro rol recibe 403, y las credenciales ausentes o incorrectas, 401. Las llamadas de otros servidores a este usan una cuenta de servicio.

### Aplicación Cliente

- **Rama:** `feature/cdu03-cliente-citas`.
- **Paquete:** `com.sescam.radiodiagnostico.cliente.citas`.
- **Pantalla:** `GestionCitasGUI`.
- **Validaciones:** `ValidacionesCitas`.
- **Cliente HTTP:** `CitasHttpClient`.

La ventana "SESCAM - Gestion de Citas" tiene los campos ID de cita, ID de solicitud, ID de paciente, fecha y hora, los botones **Asignar cita**, **Reprogramar**, **Cancelar** y **Consultar**, y una tabla con las citas gestionadas. El cliente valida los datos antes de enviarlos y pide confirmación para cancelar. `CitasHttpClient` envía GET para consultar y POST para el resto, y devuelve el texto de la respuesta. Tras la PR #120 la ventana incluye además los campos **Usuario** y **Contraseña**, que se envían con cada operación.

[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/0d8c4ea/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/citas/GestionCitasGUI.java).

[Código de las validaciones](https://github.com/SheilaCS/ISO2-2026-C201/blob/0d8c4ea/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/citas/ValidacionesCitas.java).

[Código del cliente HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/0d8c4ea/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/citas/CitasHttpClient.java).

### Integración

La rama `feature/cdu03-cliente-citas` reúne el cliente y el servidor. La integración se ha incorporado a `develop` mediante las PR [#32](https://github.com/SheilaCS/ISO2-2026-C201/pull/32) y [#45](https://github.com/SheilaCS/ISO2-2026-C201/pull/45), con el commit `0d8c4ea`.

Los enlaces al código apuntan a ese commit para conservar la trazabilidad de la versión revisada.

Para ejecutarla: primero `GestionCitasHttpServer` (método `main`) y después `GestionCitasGUI`.

## Pruebas

👤 **Código de pruebas:** Sheila.

Las pruebas JUnit se han ejecutado desde la raíz del proyecto mediante:

```bash
mvn clean verify
```

La ejecución confirma estos resultados:

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `GestionCitasServiceTest` | 25 | 0 | 0 | 0 |
| `GestionCitasHttpServerTest` | 29 | 0 | 0 | 0 |
| `ValidacionesCitasTest` | 30 | 0 | 0 | 0 |
| `CitasHttpClientTest` | 6 | 0 | 0 | 0 |
| `GestionCitasGUITest` | 30 | 0 | 0 | 0 |
| **Total** | **122** | **0** | **0** | **0** |


### Clases de equivalencia y valores límite

Para elegir los valores de prueba se divide el **dominio de entrada** de cada parámetro en conjuntos disjuntos, llamados **clases de equivalencia**, y se asume que el programa se comporta igual para cualquier valor de la misma clase. Cada clase viene condicionada por las reglas de negocio del caso de uso. También se incluye `this`, el estado del sistema, cuando influye en el resultado aunque no sea un parámetro.

Después se seleccionan los **valores límite** de cada clase, con la variante ligera: el valor que está en el extremo de la clase y el valor adyacente de la clase vecina (por ejemplo, 0 y 1 para un identificador que debe ser mayor que 0). Por último se añaden valores por **conjetura de errores**, es decir, valores con los que se intuye que el sistema podría fallar (textos vacíos, formatos incorrectos, caracteres extraños, etc.).

En las tablas, *(v. límite)* indica un valor límite y *(conjetura)* un valor propuesto por conjetura de errores; los demás valores representan su clase.

| Parámetro | Clases de equivalencia | Valores seleccionados |
|---|---|---|
| `idSolicitud` | (−∞, 0]<br>[1, +∞) | -5<br>0 *(v. límite)*<br>1 *(v. límite)*<br>25<br>"abc" *(conjetura)*<br>"1.5" *(conjetura)*<br>"" *(conjetura)* |
| `idPaciente` | (−∞, 0]<br>[1, +∞) | -5<br>0 *(v. límite)*<br>1 *(v. límite)*<br>25<br>"abc" *(conjetura)*<br>"" *(conjetura)* |
| `fecha` y `hora` | Instante anterior o igual al actual (−∞, ahora]<br>Instante posterior (ahora, +∞) | Ayer a las 10:00<br>Ahora menos 1 minuto *(v. límite)*<br>Ahora más 1 minuto *(v. límite)*<br>Mañana a las 10:00<br>"2026-02-30" *(conjetura)*<br>"01/12/2026" *(conjetura)*<br>Hora "24:00" *(conjetura)*<br>Fecha o hora vacías *(conjetura)* |
| `this` (citas ya programadas) | Horario sin ninguna cita `PROGRAMADA`<br>Horario con otra cita `PROGRAMADA` | Horario libre<br>Horario ocupado por otra cita<br>Horario liberado por una cita cancelada *(conjetura)* |
| `idCita` y estado de la cita (reprogramar, cancelar) | Cita existente `PROGRAMADA` o `CONFIRMADA`<br>Cita `CANCELADA`<br>Cita inexistente | Cita programada<br>Cita cancelada<br>`idCita` 999 (no existe)<br>`idCita` 0 *(v. límite)*<br>Reprogramar al mismo horario *(conjetura)* |

### Combinación de los valores de prueba: pairwise

Una vez elegidos los valores de cada parámetro, hay que combinarlos en casos de prueba. Probar todas las combinaciones (producto cartesiano) es inviable porque crece muy deprisa, y el criterio *each use* (cada valor en al menos un caso) es muy débil, porque nunca prueba valores de distintos parámetros juntos. Hemos elegido **pairwise (todos los pares)**: los casos se construyen de modo que cada par de valores de dos parámetros cualesquiera aparece al menos una vez. La mayoría de los fallos que dependen de la combinación de datos se deben a la interacción de solo dos parámetros, de modo que se detectan con un conjunto de casos mucho más pequeño. Así se busca el equilibrio entre mantenibilidad y capacidad de detección (*minimax*).

Aplicamos dos reglas:

- Se combinan por pairwise únicamente los valores **válidos**, incluidos los valores límite válidos.
- Cada valor **no válido** se prueba **por separado**, con el resto de valores válidos, para que un error no enmascare a otro (si hay dos datos incorrectos, el sistema solo informa del primero que comprueba).

Para la operación `asignarCita`, el producto cartesiano de todos los valores sería de **72 casos**; con este criterio bastan **9 casos** (4 pairwise y 5 de error). Los resultados esperados se derivan de las reglas de negocio del caso de uso.

**Casos con valores válidos (pairwise)**

| Nº | idSolicitud | idPaciente | Fecha y hora | Horario | Resultado esperado |
|---|---|---|---|---|---|
| 1 | 25 | 15 | Mañana 10:00 | Libre | Cita asignada |
| 2 | 1 | 1 | Mañana 10:00 | Libre | Cita asignada |
| 3 | 1 | 15 | Ahora + 1 min | Libre | Cita asignada |
| 4 | 25 | 1 | Ahora + 1 min | Libre | Cita asignada |

**Casos con un valor no válido (se prueba uno cada vez)**

| Nº | idSolicitud | idPaciente | Fecha y hora | Horario | Resultado esperado |
|---|---|---|---|---|---|
| 5 | **0** | 1 | Mañana 10:00 | Libre | Rechazada (ID no válido) |
| 6 | 1 | **0** | Mañana 10:00 | Libre | Rechazada (ID no válido) |
| 7 | 1 | 1 | **"01/12/2026"** | Libre | Rechazada (formato) |
| 8 | 1 | 1 | **Ahora − 1 min** | Libre | Rechazada (no futura) |
| 9 | 1 | 1 | Mañana 10:00 | **Ocupado** | Rechazada (horario ocupado) |


**Pruebas que implementan estos casos** (`GestionCitasServiceTest`)

| Casos | Prueba |
|---|---|
| 1 a 4 | `testAsignarCitaPairwiseValida` (parametrizada, 4 ejecuciones) |
| 5 | `testSolicitudCero` |
| 6 | `testPacienteCero` |
| 7 | `testAsignarFechaIncorrecta` |
| 8 | `testAsignarUnMinutoEnElPasado` |
| 9 | `testHorarioOcupado` |

### Diseño de casos de prueba

Casos diseñados con clases de equivalencia, valores límite y conjetura de errores. Corresponden a las pruebas implementadas; los casos pairwise se relacionan con ellas en la tabla anterior. 

**Servidor — `GestionCitasServiceTest`**

| Nº | Técnica | Operación y datos | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Asignar: solicitud 1, paciente 1, fecha futura, 10:00 | Cita asignada |
| 2 | Clase no válida (paciente) | Asignar con paciente negativo | Rechazada |
| 3 | Valor límite (paciente) | Asignar con paciente 0 | Rechazada |
| 4 | Valor límite (solicitud) | Asignar con solicitud 0 | Rechazada |
| 5 | Clase no válida (solicitud) | Asignar con solicitud negativa | Rechazada |
| 6 | Conjetura de errores | Asignar en un horario ya ocupado | Rechazada |
| 7 | Clase no válida (fecha) | Asignar con fecha pasada | Rechazada |
| 8 | Clase no válida (fecha) | Asignar con fecha de formato incorrecto | Rechazada |
| 9 | Clase no válida (hora) | Asignar con hora de formato incorrecto | Rechazada |
| 10 | Clase válida | Asignar dos citas en horas diferentes | Ambas asignadas |
| 11 | Conjetura de errores | Asignar en el horario de una cita cancelada | Cita asignada |
| 12 | Clase válida | Reprogramar una cita a un horario libre futuro | Reprogramada |
| 13 | Clase no válida | Reprogramar una cita inexistente | Rechazada |
| 14 | Clase no válida | Reprogramar una cita cancelada | Rechazada |
| 15 | Clase no válida (fecha) | Reprogramar a una fecha pasada | Rechazada |
| 16 | Clase no válida (fecha) | Reprogramar con fecha incorrecta | Rechazada |
| 17 | Clase no válida (hora) | Reprogramar con hora incorrecta | Rechazada |
| 18 | Conjetura de errores | Reprogramar a un horario ocupado por otra cita | Rechazada |
| 19 | Valor límite | Reprogramar al mismo horario de la propia cita | Reprogramada |
| 20 | Clase válida | Reprogramar a otro horario libre | Reprogramada |
| 21 | Conjetura de errores | Reprogramar al horario de una cita cancelada | Reprogramada |
| 22 | Clase válida | Cancelar una cita existente | Cancelada |
| 23 | Conjetura de errores | Cancelar dos veces la misma cita | Segunda cancelación rechazada |
| 24 | Clase no válida | Cancelar una cita inexistente | Rechazada |
| 25 | Clase no válida | Consultar una cita inexistente | "No existe una cita con ese ID." |
| 26 | Valor límite (fecha y hora) | Asignar una cita un minuto en el pasado | Rechazada |
| 27 | Pairwise | Asignar con las 4 combinaciones válidas de la tabla | Cita asignada |
**Servidor HTTP — `GestionCitasHttpServerTest`** 

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Comprobación | Clase válida | Servidor activo y cabecera de respuesta | Mensaje de servidor funcionando |
| Asignar | Clase válida / no válida | Correcto; paciente incorrecto; datos no numéricos; horario ocupado | Cita asignada, o mensaje de rechazo |
| Consultar | Clase válida / no válida | Cita existente; inexistente; ID incorrecto; sin parámetros; parámetros vacíos | Datos de la cita, o error |
| Reprogramar | Clase válida / no válida | Correcto; inexistente; datos incorrectos | Reprogramada, o rechazo |
| Cancelar | Clase válida / no válida | Correcto; inexistente; datos incorrectos | Cancelada, o rechazo |
| Rutas y métodos | Conjetura de errores | Ruta inexistente; GET en asignar, reprogramar y cancelar; POST en consultar y en la ruta principal | Error HTTP |
| Parámetros | Conjetura de errores | Sin signo igual; vacíos; caracteres codificados | Lectura correcta o rechazo |
| Errores internos | Conjetura de errores | Servicio simulado que falla | Error HTTP 500 |
| Arranque | Clase válida | Constructor y método `main` | Servidor creado e iniciado |

**Cliente — `ValidacionesCitasTest`**

| Nº | Técnica | Dato | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | ID `5` | Válido |
| 2 | Valor límite | ID `1` (el menor válido) | Válido |
| 3 | Valor límite | ID `2147483647` | Válido |
| 4 | Clase no válida | ID negativo | Rechazado |
| 5 | Valor límite | ID `0` | Rechazado |
| 6 | Clase no válida | ID no numérico | Rechazado |
| 7 | Clase no válida | ID decimal | Rechazado |
| 8 | Valor límite | ID `2147483648` | Rechazado |
| 9 | Conjetura de errores | ID con espacios | Válido |
| 10 | Conjetura de errores | ID vacío o solo espacios | Rechazado |
| 11 | Dato nulo | ID `null` | Rechazado sin excepción |
| 12 | Clase válida | Fecha y hora futuras | Válidas |
| 13 | Conjetura de errores | Fecha y hora con espacios | Válidas |
| 14 | Clase no válida | Fecha pasada o fecha y hora pasadas | Rechazadas |
| 15 | Clase no válida | Fecha incorrecta o fecha imposible | Rechazadas |
| 16 | Clase no válida | Hora incorrecta o hora negativa | Rechazadas |
| 17 | Valor límite | Cita un instante después de la hora actual | Válida |
| 18 | Valor límite | Cita un instante antes de la hora actual | Rechazada |
| 19 | Dato nulo / vacío | Fecha u hora nulas o vacías | Rechazadas sin excepción |
| 20 | Clase válida | Constructor de la clase | Objeto creado |

**Cliente — `CitasHttpClientTest`**

| Nº | Técnica | Caso | Resultado esperado |
|---:|---|---|---|
| A1 | Clase válida | Consultar una cita | Petición GET con la ruta y el ID correctos |
| A2 | Clase válida | Asignar una cita | Petición POST con los datos enviados |
| A3 | Clase válida | Reprogramar una cita | Petición POST con los datos enviados |
| A4 | Clase válida | Cancelar una cita | Petición POST con el ID enviado |
| A5 | Conjetura de errores | Enviar caracteres especiales | Se codifican correctamente |
| A6 | Clase válida | Constructor principal | Cliente creado |

**Cliente — `GestionCitasGUITest`** 

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Ventana | Clase válida | Creación, cuatro botones y tabla no editable | Ventana correcta |
| Tabla | Clase válida / no válida | Añadir una cita; actualizar una existente; respuesta incompleta o sin separador; copiar ID al seleccionar; deseleccionar; dos citas | Tabla actualizada, o respuesta ignorada |
| Datos incorrectos | Clase no válida | Solicitud, paciente, fecha pasada, ID incorrecto al reprogramar, cancelar o consultar, y fecha incorrecta | Mensaje de error sin llamar al servidor |
| Asignar | Clase válida / no válida | Asignación correcta y fallo del servidor | Cita en la tabla, o mensaje de error |
| Reprogramar | Clase válida / no válida | Correcta y fallo del servidor | Tabla actualizada, o sin cambios |
| Cancelar | Conjetura de errores | Respuesta NO; respuesta SÍ; fallo del servidor | No cancela; cancela; tabla sin cambios |
| Consultar | Clase válida / no válida | Cita existente, inexistente y error de conexión | Datos, aviso o mensaje de conexión |
| Arranque | Clase válida | Constructor normal y método `main` | Ventana iniciada |

### Resultados JUnit 

Pruebas superadas, sin fallos, errores ni omisiones.

<img width="451" height="256" alt="Captura de pantalla 2026-11-20 a las 9 57 33" src="https://github.com/user-attachments/assets/9d5732b0-9a7e-4177-bed8-62bc7cb903e4" />


### Comprobaciones manuales

El equipo ha descrito comprobaciones con los dos servidores y la ventana: asignar, consultar, reprogramar y cancelar citas con datos válidos e inválidos (horario ocupado, fecha pasada, IDs incorrectos y citas inexistentes). Tras la PR #120 se repitió la comprobación con `administrativo.demo` / `demo`, y se comprobó que sin credenciales o con un rol sin permiso la operación se rechaza.


### Construcción y verificación

_[La ejecución de GitHub Actions del commit integrado finalizó correctamente la semana del 16 de noviembre mediante `mvn -B verify`.]_

**Revisión independiente:** queda pendiente registrar quién revisó cada parte y la fecha, conforme al plan del equipo.

* * *

## 📊 Resumen de la Iteración 3

| Fase | Responsables | Estado | Observaciones |
|------|--------------|--------|---------------|
| Requisitos | Sheila, Celia | Hecho | Análisis textual |
| Análisis |Sheila, Celia | Hecho | Clases de análisis servidor y cliente |
| Diseño | Sheila, Celia  | Hecho | Clases y secuencia de diseño |
| Implementación | Sheila, Celia  | Hecho | Código generado y revisado |
| Pruebas | Sheila, Celia  | Hecho | JUnit |

**⏱️ Horas previstas:** 25 h (requisitos 2, análisis 4, diseño 5, implementación 9, pruebas 5)
**💰 Coste previsto:** 625 €
**📅 Duración prevista:** 5 días laborables (9–13 nov)
**Horas reales:** 12 horas aproximadamente
**Duración real:** 4 días laborales (3-6 nov)

Planificación completa: [[Planificación]]