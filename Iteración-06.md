# 🔁 Iteración 6

📅 **Inicio previsto:** 16/11 · **Fin previsto:** 20/11 · **Fin real registrado:** 19/11 (con adelanto) · **Versión:** servidor y cliente 1.5.0 · **Release:** [v1.0.0 (MVP)](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.0.0).

> La iteración se completó un día antes de su fin previsto: el código se integró el 19/11 ([PR #46](https://github.com/SheilaCS/ISO2-2026-C201/pull/46)). Las fechas previstas se mantienen sin cambios, como indica la Planificación. Tras la liberación se completaron las pruebas con casos pairwise y clases de equivalencia ([PR #99](https://github.com/SheilaCS/ISO2-2026-C201/pull/99)).

### Horas y costes

⏱️ **Horas previstas:** 23 h (requisitos 2, análisis 3, diseño 5, implementación 8, pruebas 5).  
💰 **Coste previsto:** 575 € (23 h × 25 €/h).  
📅 **Duración prevista:** 5 días laborables (16–20 nov).  
**Horas reales registradas:** 16 h (aproximadamente).  
**Coste real registrado:** 400 € (16 h × 25 €/h).  
**Duración real registrada:** 3 días.

## 📌 ¿Qué se ha realizado en la iteración 6?
El requisito funcional RF14 se realiza mediante el caso de uso CDU6 – Gestionar agendas, desarrollado por la pareja C (Sheila Calzado y Celia Barba). Tiene parte de servidor y parte de cliente, y ambas se han implementado en esta iteración.

RF14: Gestionar las agendas de los médicos (crear, consultar, modificar y eliminar horarios). Actor: personal administrativo. Forma parte de la fase de Construcción: define los horarios en los que cada médico puede atender y da soporte a la gestión de citas.

Implementación: el servidor expone la interfaz `IGestionAgendasService`, implementada por `GestionAgendasServiceImpl`, y recibe las peticiones por HTTP a través de `GestionAgendasHttpServer`. El cliente es una ventana Swing (`GestionAgendasGUI`) que valida los datos con `ValidacionesAgendas` y se comunica con el servidor mediante `AgendasHttpClient`. Los horarios se guardan en memoria. Un horario solo se acepta si la fecha no es anterior a la actual, la hora de inicio es anterior a la de fin y no se solapa con otro horario del mismo médico.

Dependencias: da soporte a la gestión de citas (RF13, CDU3), que se integrará con las agendas en iteraciones posteriores. Por eso, de momento, el médico se recibe como un identificador sin comprobar que exista en el sistema. Cuando esas iteraciones estén integradas se sustituirá por sus interfaces.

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

<img width="670" height="491" alt="Captura de pantalla 2026-11-18 a las 18 14 10" src="https://github.com/user-attachments/assets/b05334e8-7f5c-46d2-9843-5e4672b78c65" />


* * *

## Análisis
**👤 Realizado por:** Sheila y Celia

### Vista estática – Diagrama de clases de análisis
#### Aplicación Servidor
<img width="638" height="228" alt="Captura de pantalla 2026-11-18 a las 18 39 05" src="https://github.com/user-attachments/assets/33d875a3-018e-4f03-be75-6c39f26fa0c1" />


#### Aplicación Cliente

<img width="474" height="106" alt="Captura de pantalla 2026-11-18 a las 18 35 20" src="https://github.com/user-attachments/assets/bb23073e-81a2-4b5e-b168-a903e95d31f8" />



* * *

## Diseño
**👤 Realizado por:** Sheila y Celia

### Vista estática – Diagrama de clases de diseño
#### Aplicación Servidor
<img width="971" height="492" alt="Captura de pantalla 2026-11-18 a las 18 24 51" src="https://github.com/user-attachments/assets/667558c0-e713-4781-99bc-a6fad7488c30" />


#### Aplicación Cliente
<img width="1067" height="677" alt="Captura de pantalla 2026-11-18 a las 18 19 26" src="https://github.com/user-attachments/assets/7def155d-3f79-403f-89cb-e574e2217785" />




### Vista dinámica – Diagrama de secuencia de diseño
Para crear horarios:

#### Aplicación Servidor
<img width="998" height="490" alt="Captura de pantalla 2026-11-18 a las 19 12 07" src="https://github.com/user-attachments/assets/11f62d8e-1a1b-407b-acda-ee5c024f6ead" />



#### Aplicación Cliente
<img width="979" height="624" alt="Captura de pantalla 2026-11-18 a las 18 56 58" src="https://github.com/user-attachments/assets/1fca6613-3888-45f0-84fe-4045ccc5be70" />


* * *

## Implementación

👤 **Realizado por:** Celia.

El cliente se ha implementado en Java Swing. La pantalla, las validaciones y la comunicación con el servidor se mantienen separadas, y el cliente se comunica con el servidor mediante peticiones HTTP.

### Aplicación Servidor

- **Rama:** `feature/cdu06-agendas`.
- **Paquete:** `com.sescam.radiodiagnostico.agendas`.
- **Interfaz:** `IGestionAgendasService`.
- **Implementación:** `GestionAgendasServiceImpl`.
- **Servidor HTTP:** `GestionAgendasHttpServer`.

El servidor gestiona en memoria los horarios disponibles de cada médico. Permite crear, consultar, modificar y eliminar horarios. Escucha en `127.0.0.1`, puerto 8081 (configurable con la propiedad `agendas.puerto`).

Reglas de negocio: el ID de médico debe ser un entero mayor que 0, la fecha no puede ser anterior a hoy (el día actual es válido), la hora de inicio debe ser anterior a la de fin, y un médico no puede tener dos horarios solapados el mismo día. Los horarios consecutivos sí se permiten, y dos médicos pueden coincidir en el mismo horario. Al modificar, el horario no choca consigo mismo, y si la modificación falla se conserva el horario original.

[Código del servicio de agendas](https://github.com/SheilaCS/ISO2-2026-C201/blob/832c7f2/servidor/src/main/java/com/sescam/radiodiagnostico/agendas/GestionAgendasServiceImpl.java).

[Código del servidor HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/832c7f2/servidor/src/main/java/com/sescam/radiodiagnostico/agendas/GestionAgendasHttpServer.java).

| Operación | Método y ruta | Parámetros | Respuesta correcta | Respuesta si falla |
|---|---|---|---|---|
| Crear | `POST /agendas/crear` | `idMedico`, `fecha`, `inicio`, `fin` | Horario creado correctamente | No se pudo crear el horario |
| Consultar | `GET /agendas/consultar` | `idMedico` | Lista de horarios del médico | No hay horarios para este médico |
| Modificar | `POST /agendas/modificar` | `idHorario`, `fecha`, `inicio`, `fin` | Horario modificado correctamente | No se pudo modificar el horario |
| Eliminar | `POST /agendas/eliminar` | `idHorario` | Horario eliminado correctamente | No se pudo eliminar el horario |

Los errores HTTP son 405 (método no permitido) y 400 (datos incorrectos, con el mensaje «Datos incorrectos»). 
**Actualización (PR #120):** el servidor exige ahora autenticación HTTP Basic con el servicio del CDU1. El rol `ADMINISTRATIVO` tiene acceso completo y `MEDICO` solo puede consultar (`GET`). Cualquier otro rol recibe 403, y las credenciales ausentes o incorrectas, 401. Las llamadas de otros servidores a este usan una cuenta de servicio.

### Aplicación Cliente

- **Rama:** `feature/cdu06-agendas`.
- **Paquete:** `com.sescam.radiodiagnostico.cliente.agendas`.
- **Pantalla:** `GestionAgendasGUI`.
- **Validaciones:** `ValidacionesAgendas`.
- **Cliente HTTP:** `AgendasHttpClient`.

La ventana "SESCAM - Gestion de agendas" tiene los campos ID médico, ID horario, fecha (AAAA-MM-DD), hora de inicio y hora de fin (HH:MM), los botones **Crear horario**, **Consultar agenda**, **Modificar horario** y **Eliminar horario**, y un área de resultados que no se puede editar. El cliente valida los datos antes de enviarlos y muestra un mensaje de error si no se puede conectar con el servidor. `AgendasHttpClient` envía GET para consultar y POST para el resto, y devuelve el texto de la respuesta.

Tras la PR #120 la ventana incluye además los campos **Usuario** y **Contraseña**, que se envían con cada operación.

[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/832c7f2/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/agendas/GestionAgendasGUI.java).

[Código de las validaciones](https://github.com/SheilaCS/ISO2-2026-C201/blob/832c7f2/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/agendas/ValidacionesAgendas.java).

[Código del cliente HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/832c7f2/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/agendas/AgendasHttpClient.java).

### Integración

La rama `feature/cdu06-agendas` reúne el cliente y el servidor. La integración se ha incorporado a `develop` mediante la PR [#46](https://github.com/SheilaCS/ISO2-2026-C201/pull/46), con el commit `832c7f2`.

Los enlaces al código apuntan a ese commit para conservar la trazabilidad de la versión revisada.

Para ejecutarla: primero `GestionAgendasHttpServer` (método `main`) y después `GestionAgendasGUI`.

## Pruebas

👤 **Código de pruebas:** Sheila.

Las pruebas JUnit se han ejecutado desde la raíz del proyecto mediante:

```bash
mvn clean verify
```

La ejecución confirma estos resultados:

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `GestionAgendasServiceTest` | 45 | 0 | 0 | 0 |
| `GestionAgendasHttpServerTest` | 25 | 0 | 0 | 0 |
| `ValidacionesAgendasTest` | 31 | 0 | 0 | 0 |
| `AgendasHttpClientTest` | 6 | 0 | 0 | 0 |
| `GestionAgendasGUITest` | 21 | 0 | 0 | 0 |
| **Total** | **128** | **0** | **0** | **0** |


### Clases de equivalencia y valores límite

Para elegir los valores de prueba se divide el **dominio de entrada** de cada parámetro en conjuntos disjuntos, llamados **clases de equivalencia**, y se asume que el programa se comporta igual para cualquier valor de la misma clase. Cada clase viene condicionada por las reglas de negocio del caso de uso. También se incluye `this`, el estado del sistema, cuando influye en el resultado aunque no sea un parámetro.

Después se seleccionan los **valores límite** de cada clase, con la variante ligera: el valor que está en el extremo de la clase y el valor adyacente de la clase vecina (por ejemplo, 0 y 1 para un identificador que debe ser mayor que 0). Por último se añaden valores por **conjetura de errores**, es decir, valores con los que se intuye que el sistema podría fallar (textos vacíos, formatos incorrectos, caracteres extraños, etc.).

En las tablas, *(v. límite)* indica un valor límite y *(conjetura)* un valor propuesto por conjetura de errores; los demás valores representan su clase.


| Parámetro | Clases de equivalencia | Valores seleccionados |
|---|---|---|
| `idMedico` | (−∞, 0]<br>[1, +∞) | -3<br>0 *(v. límite)*<br>1 *(v. límite)*<br>7<br>"abc" *(conjetura)*<br>"" *(conjetura)* |
| `fecha` | Fechas anteriores a hoy (−∞, hoy)<br>Hoy y posteriores [hoy, +∞) | Hace una semana<br>Ayer *(v. límite)*<br>Hoy *(v. límite)*<br>Dentro de un mes<br>"2026-02-30" *(conjetura)*<br>"2026/12/01" *(conjetura)*<br>"" *(conjetura)* |
| `horaInicio` y `horaFin` | Formato HH:MM entre 00:00 y 23:59<br>Formato o rango incorrecto | "08:30"<br>"00:00" *(v. límite)*<br>"23:59" *(v. límite)*<br>"24:00" *(v. límite)*<br>"12:60" *(conjetura)*<br>"8:30" *(conjetura)*<br>"abc" *(conjetura)* |
| Rango horario | Inicio anterior al fin<br>Inicio igual o posterior al fin | 08:00-12:00<br>08:00-08:01 *(v. límite)*<br>08:00-08:00 *(v. límite)*<br>12:00-08:00 |
| `this` (horarios ya creados del médico) | Sin solapamiento<br>Con solapamiento | Horario en otra franja<br>08:00-09:00 y 09:00-10:00, contiguos *(v. límite)*<br>08:00-09:00 y 08:59-10:00, solapan un minuto *(v. límite)*<br>Mismo horario para otro médico *(conjetura)* |


### Combinación de los valores de prueba: pairwise

Una vez elegidos los valores de cada parámetro, hay que combinarlos en casos de prueba. Probar todas las combinaciones (producto cartesiano) es inviable porque crece muy deprisa, y el criterio *each use* (cada valor en al menos un caso) es muy débil, porque nunca prueba valores de distintos parámetros juntos. Hemos elegido **pairwise (todos los pares)**: los casos se construyen de modo que cada par de valores de dos parámetros cualesquiera aparece al menos una vez. La mayoría de los fallos que dependen de la combinación de datos se deben a la interacción de solo dos parámetros, de modo que se detectan con un conjunto de casos mucho más pequeño. Así se busca el equilibrio entre mantenibilidad y capacidad de detección (*minimax*).

Aplicamos dos reglas:

- Se combinan por pairwise únicamente los valores **válidos**, incluidos los valores límite válidos.
- Cada valor **no válido** se prueba **por separado**, con el resto de valores válidos, para que un error no enmascare a otro (si hay dos datos incorrectos, el sistema solo informa del primero que comprueba).

Para la operación `crearHorario`, el producto cartesiano de todos los valores sería de **108 casos**; con este criterio bastan **10 casos** (5 pairwise y 5 de error). Los resultados esperados se derivan de las reglas de negocio del caso de uso.

**Casos con valores válidos (pairwise)**

| Nº | idMedico | Fecha | Rango | Horario previo | Resultado esperado |
|---|---|---|---|---|---|
| 1 | 1 | Mañana | 08:00-08:01 | Contiguo | Horario creado |
| 2 | 7 | Hoy | 08:00-09:00 | Contiguo | Horario creado |
| 3 | 7 | Mañana | 08:00-08:01 | Ninguno | Horario creado |
| 4 | 1 | Hoy | 08:00-08:01 | Ninguno | Horario creado |
| 5 | 1 | Mañana | 08:00-09:00 | Ninguno | Horario creado |

**Casos con un valor no válido (se prueba uno cada vez)**

| Nº | idMedico | Fecha | Rango | Horario previo | Resultado esperado |
|---|---|---|---|---|---|
| 6 | **0** | Mañana | 08:00-09:00 | Ninguno | Rechazado (ID no válido) |
| 7 | 1 | **Ayer** | 08:00-09:00 | Ninguno | Rechazado (fecha pasada) |
| 8 | 1 | Mañana | **08:00-08:00** | Ninguno | Rechazado (inicio igual al fin) |
| 9 | 1 | Mañana | **09:00-08:00** | Ninguno | Rechazado (inicio posterior al fin) |
| 10 | 1 | Mañana | 08:00-09:00 | **Solapado 1 min** | Rechazado (se solapa) |


**Pruebas que implementan estos casos** (`GestionAgendasServiceTest`)

| Casos | Prueba |
|---|---|
| 1 a 5 | `testCrearHorarioPairwiseValido` (parametrizada, 5 ejecuciones) |
| 6 | `testIdMedicoCero` |
| 7 | `testFechaPasada` |
| 8 | `testHorasIguales` |
| 9 | `testHoraFinalAnterior` |
| 10 | `testHorarioSolapadoUnMinuto` |

### Diseño de casos de prueba

Casos diseñados con clases de equivalencia, valores límite y conjetura de errores.

**Servidor — `GestionAgendasServiceTest`**

| Nº | Técnica | Operación y datos | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Crear: médico 1, fecha futura, 09:00–10:00 | Horario creado |
| 2 | Clase no válida (médico) | Crear con médico negativo | Rechazado |
| 3 | Valor límite (médico) | Crear con médico 0 | Rechazado |
| 4 | Valor límite (médico) | Crear con médico 1 (el menor válido) | Horario creado |
| 5 | Clase no válida (fecha) | Crear con fecha pasada | Rechazado |
| 6 | Valor límite (fecha) | Crear con la fecha de hoy | Horario creado |
| 7 | Dato nulo | Crear con fecha nula | Rechazado sin excepción |
| 8 | Dato nulo | Crear con hora inicial nula | Rechazado sin excepción |
| 9 | Dato nulo | Crear con hora final nula | Rechazado sin excepción |
| 10 | Valor límite (horas) | Crear con hora inicial igual a la final | Rechazado |
| 11 | Clase no válida (horas) | Crear con horas invertidas | Rechazado |
| 12 | Conjetura de errores | Crear un horario solapado con otro del mismo médico y día | Rechazado |
| 13 | Valor límite | Crear un horario que empieza cuando acaba otro | Horario creado |
| 14 | Valor límite | Crear un horario que acaba cuando empieza otro | Horario creado |
| 15 | Clase válida | Dos médicos con el mismo horario | Ambos creados |
| 16 | Clase válida | Mismo médico y mismo horario en fechas distintas | Ambos creados |
| 17 | Clase válida | Horario anterior a otro sin solapamiento | Horario creado |
| 18 | Clase válida | Consultar una agenda con horarios | Lista de horarios |
| 19 | Clase válida | Consultar una agenda vacía | "No hay horarios para este médico" |
| 20 | Clase no válida | Consultar con ID de médico negativo | "ID de médico no válido" |
| 21 | Valor límite | Consultar con ID de médico 0 | "ID de médico no válido" |
| 22 | Conjetura de errores | Consultar con horarios de varios médicos | Solo los del médico indicado |
| 23 | Clase válida | Modificar un horario a una fecha y horas válidas | Modificado |
| 24 | Clase no válida | Modificar un horario inexistente | Rechazado |
| 25 | Dato nulo | Modificar con fecha nula | Rechazado |
| 26 | Dato nulo | Modificar con hora inicial nula | Rechazado |
| 27 | Dato nulo | Modificar con hora final nula | Rechazado |
| 28 | Clase no válida | Modificar con fecha pasada | Rechazado |
| 29 | Valor límite | Modificar con horas iguales | Rechazado |
| 30 | Clase no válida | Modificar con horas invertidas | Rechazado |
| 31 | Conjetura de errores | Modificar a un horario que se solapa con otro | Rechazado |
| 32 | Valor límite | Modificar conservando su propio intervalo | Modificado (no choca consigo mismo) |
| 33 | Clase válida | Modificar horarios de distintos médicos | Modificados |
| 34 | Clase válida | Modificar horarios en distintas fechas | Modificados |
| 35 | Valor límite | Modificar sin solapamiento con el horario posterior | Modificado |
| 36 | Valor límite | Modificar sin solapamiento con el horario anterior | Modificado |
| 37 | Conjetura de errores | Modificación fallida y consulta posterior | Se conserva el horario original |
| 38 | Clase válida | Eliminar un horario existente | Eliminado |
| 39 | Clase no válida | Eliminar un horario inexistente | Rechazado |
| 40 | Valor límite | Crear un horario que se solapa un solo minuto con otro | Rechazado |
| 41 | Pairwise | Crear con las 5 combinaciones válidas de la tabla | Horario creado |
**Servidor HTTP — `GestionAgendasHttpServerTest`** 

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Crear | Clase válida / no válida | Correcto; ID de médico incorrecto; datos incorrectos | Horario creado, o rechazo |
| Consultar | Clase válida / no válida | Agenda con horarios; agenda vacía; ID de médico incorrecto; datos incorrectos; sin parámetros; parámetros vacíos | Lista de horarios, aviso o error |
| Modificar | Clase válida / no válida | Correcto; horario inexistente; datos incorrectos | Modificado, o rechazo |
| Eliminar | Clase válida / no válida | Correcto; horario inexistente; datos incorrectos | Eliminado, o rechazo |
| Métodos HTTP | Conjetura de errores | GET en crear, modificar y eliminar; POST en consultar | Error 405 |
| Parámetros | Conjetura de errores | POST sin parámetros; sin signo igual; caracteres codificados en la URL | Rechazo o lectura correcta |
| Respuesta | Clase válida | Cabecera HTTP de la respuesta | Cabecera correcta |
| Arranque | Clase válida | Constructor del servidor y método `main` | Servidor creado e iniciado |

**Cliente — `ValidacionesAgendasTest`**

| Nº | Técnica | Dato | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | ID positivo | Válido |
| 2 | Conjetura de errores | ID con espacios | Válido |
| 3 | Valor límite | ID `0` | Rechazado |
| 4 | Clase no válida | ID negativo | Rechazado |
| 5 | Clase no válida | ID con letras | Rechazado |
| 6 | Conjetura de errores | ID vacío | Rechazado |
| 7 | Valor límite | ID mayor que el máximo entero | Rechazado |
| 8 | Dato nulo | ID `null` | Rechazado sin excepción |
| 9 | Clase válida | Fecha futura | Válida |
| 10 | Valor límite | Fecha de hoy | Válida |
| 11 | Clase no válida | Fecha pasada | Rechazada |
| 12 | Clase no válida | Fecha con formato incorrecto o imposible | Rechazada |
| 13 | Dato nulo / vacío | Fecha nula o vacía | Rechazada sin excepción |
| 14 | Clase válida | Hora correcta (HH:MM) | Válida |
| 15 | Clase no válida | Hora con formato incorrecto, con letras o fuera de rango | Rechazada |
| 16 | Dato nulo / vacío | Hora nula o vacía | Rechazada sin excepción |
| 17 | Valor límite | Horas límite del día | Aceptadas o rechazadas según el rango |
| 18 | Clase válida | Rango horario con inicio anterior al fin | Válido |
| 19 | Valor límite | Rango con horas iguales | Rechazado |
| 20 | Clase no válida | Rango invertido | Rechazado |
| 21 | Clase no válida | Hora inicial o final incorrecta | Rechazado |
| 22 | Dato nulo | Hora inicial, hora final o ambas nulas | Rechazado sin excepción |
| 23 | Clase válida | Constructor de la clase | Objeto creado |

**Cliente — `AgendasHttpClientTest`** 

| Nº | Técnica | Caso | Resultado esperado |
|---:|---|---|---|
| A1 | Clase válida | Crear un horario | Petición POST con los datos enviados |
| A2 | Clase válida | Consultar la agenda de un médico | Petición GET con el ID correcto |
| A3 | Clase válida | Modificar un horario | Petición POST con los datos enviados |
| A4 | Clase válida | Eliminar un horario | Petición POST con el ID enviado |
| A5 | Conjetura de errores | Enviar caracteres especiales | Se codifican correctamente |
| A6 | Clase válida | Constructor principal | Cliente creado |

**Cliente — `GestionAgendasGUITest`** 

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Ventana | Clase válida | Creación con cliente simulado y con constructor normal; área de resultados no editable | Ventana correcta |
| Operaciones | Clase válida | Crear, consultar, modificar y eliminar correctamente | Resultado en el área de resultados |
| Datos incorrectos | Clase no válida | ID incorrecto al crear, consultar, modificar y eliminar; fecha pasada al crear; fecha incorrecta al modificar; horas invertidas al crear; horas incorrectas al modificar | Mensaje de error sin llamar al servidor |
| Conexión | Conjetura de errores | Error de conexión al crear, consultar, modificar y eliminar | Mensaje de error de conexión |
| Mensajes | Clase válida | Mostrar y cerrar el mensaje de error | Diálogo mostrado y cerrado |
| Arranque | Clase válida | Método `main` de la ventana | Ventana iniciada |


### Resultados JUnit 

Pruebas superadas, sin fallos, errores ni omisiones.

<img width="579" height="170" alt="Captura de pantalla 2026-11-20 a las 10 10 52" src="https://github.com/user-attachments/assets/37f59701-f224-4587-a1b5-7f3256acac30" />




### Comprobaciones manuales

El equipo ha descrito comprobaciones con los dos servidores y la ventana: crear, consultar, modificar y eliminar horarios con datos válidos e inválidos (solapamientos, fecha pasada, horas invertidas, IDs incorrectos y horarios inexistentes).
Tras la PR #120 se repitió la comprobación con `administrativo.demo` / `demo`, y se comprobó que sin credenciales o con un rol sin permiso la operación se rechaza.


### Construcción y verificación

_[La ejecución de GitHub Actions del commit integrado finalizó correctamente la semana del 20 de noviembre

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

**⏱️ Horas previstas:** 23 h (requisitos 2, análisis 3, diseño 5, implementación 8, pruebas 5)
**💰 Coste previsto:** 575 €
**📅 Duración prevista:** 5 días laborables (16–20 nov)
**Horas reales:** 16 horas (aproximadamente)
**Duración real:** 3 días
**Planificación completa:** [[Planificación]]