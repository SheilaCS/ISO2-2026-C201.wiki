# 🔁 Iteración 18

📅 **Inicio previsto:** 09/12 · **Fin previsto:** 11/12 · **Fin real registrado:** 26/11 (con adelanto) · **Versión:** servidor y cliente 1.17.0 (publicada con los módulos en 1.14.0) · **Release:** [v1.0.0 (MVP, adelantada)](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.0.0).

> La iteración se completó antes de su inicio previsto: el código se integró el 26/11 ([PR #78](https://github.com/SheilaCS/ISO2-2026-C201/pull/78)). Estaba prevista para una versión posterior, pero se publicó en la v1.0.0 por estar terminada y aprobada. Las fechas previstas se mantienen sin cambios, como indica la Planificación. Tras la liberación se completaron las pruebas con casos pairwise y clases de equivalencia ([PR #99](https://github.com/SheilaCS/ISO2-2026-C201/pull/99)).

### Horas y costes

⏱️ **Horas previstas:** 18 h de esfuerzo total (9 h por persona; 3 días a 3 h/día).  
💰 **Coste previsto:** 450 € (18 h × 25 €/h).  
📅 **Duración prevista:** 3 días.  
**Horas reales registradas:** 4,5 h.  
**Coste real registrado:** 112,50 € (4,5 h × 25 €/h).  
**Duración real registrada:** 2 días.

## 📌 ¿Qué se ha realizado en la iteración 18?

El requisito funcional RF05 se realiza mediante el caso de uso **CDU18 – Comunicar incidencias y responder encuestas de satisfacción**, desarrollado por la pareja C (Sheila Calzado y Celia Barba). Tiene parte de servidor y parte de cliente, y ambas se han implementado en esta iteración.

RF05: Comunicar incidencias y responder encuestas de satisfacción. Actor: paciente. Forma parte de la fase de Construcción y permite que el paciente comunique una incidencia asociada a una de sus citas y valore, mediante una encuesta, una prueba diagnóstica ya realizada.

Implementación: el servidor expone la interfaz `IGestionEncuestasService`, implementada por `GestionEncuestasServiceImpl`, y recibe las peticiones por HTTP a través de `GestionEncuestasHttpServer`. El cliente es una ventana Swing (`GestionEncuestasGUI`) que utiliza `EncuestasHttpClient` para comunicarse con el servidor y `ValidacionesEncuestas` para validar los datos introducidos.

Dependencias: necesita Mis citas (RF02, CDU9) y el registro de realización de pruebas (RF10, CDU7), y de forma indirecta la gestión de citas (RF13, CDU3). Para obtener estos datos se dispone de la interfaz `IEncuestasProveedor` y su implementación `ProveedorEncuestasHttp`.

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#-resumen-de-la-iteración-18)


## Requisitos

👤 **Realizado por:** Sheila y Celia.

### Análisis textual del caso de uso

<img width="714" height="501" alt="Captura de pantalla 2026-11-30 a las 13 25 58" src="https://github.com/user-attachments/assets/a110f72b-0377-49e4-8570-ca1cd682cf06" />







## Análisis

👤 **Realizado por:** Sheila y Celia.

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor


<img width="715" height="356" alt="Captura de pantalla 2026-11-30 a las 13 53 23" src="https://github.com/user-attachments/assets/835d5d47-8ff4-4782-9a99-9e908a2b3177" />






#### Aplicación Cliente

<img width="441" height="265" alt="Captura de pantalla 2026-11-30 a las 13 35 56" src="https://github.com/user-attachments/assets/650526aa-a75a-452d-a4cc-337de9f9ee0b" />







## Diseño

👤 **Realizado por:** Sheila y Celia.

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor

<img width="1215" height="527" alt="Captura de pantalla 2026-11-30 a las 13 49 24" src="https://github.com/user-attachments/assets/58e5a81c-b90e-4827-bb90-ea849fd18159" />







#### Aplicación Cliente
<img width="565" height="431" alt="Captura de pantalla 2026-11-30 a las 13 57 01" src="https://github.com/user-attachments/assets/c5beb83d-6029-4256-86e9-7506deafcc47" />








### Vista dinámica – Diagrama de secuencia de diseño

#### Aplicación Servidor


<img width="955" height="613" alt="Captura de pantalla 2026-11-30 a las 14 53 30" src="https://github.com/user-attachments/assets/4aea1cca-992f-4184-9d69-62979dcbde25" />






#### Aplicación Cliente

<img width="973" height="505" alt="Captura de pantalla 2026-11-30 a las 14 21 04" src="https://github.com/user-attachments/assets/4f9efb7c-8e8b-4518-88b9-9d65fe49b282" />







---

## Implementación

👤 **Realizado por:** Sheila y Celia.

El cliente se ha implementado en Java Swing. La pantalla, las validaciones y la comunicación con el servidor se mantienen separadas, y el cliente se comunica con el servidor mediante peticiones HTTP.

### Aplicación Servidor

- **Rama:** feature/cdu18-encuestas.
- **Paquete:** `com.sescam.radiodiagnostico.encuestas`.
- **Interfaz:** `IGestionEncuestasService`.
- **Implementación:** `GestionEncuestasServiceImpl`.
- **Servidor HTTP:** `GestionEncuestasHttpServer` (puerto 8090).
- **Interfaz de proveedor de datos:** `IEncuestasProveedor`.
- **Proveedor HTTP:** `ProveedorEncuestasHttp`.
- **Clases de datos:** `IncidenciaPaciente` y `EncuestaSatisfaccion`.

El servidor gestiona la comunicación de incidencias y las encuestas de satisfacción. La lógica de negocio se mantiene separada de la comunicación HTTP y del mecanismo utilizado para consultar los datos de otros casos de uso. Los registros se almacenan en memoria.

La clase `GestionEncuestasServiceImpl` contiene la lógica del servicio. La interfaz `IEncuestasProveedor` permite comprobar la pertenencia de la cita al paciente y si la prueba se ha realizado sin acoplar el servicio a otros módulos; su implementación `ProveedorEncuestasHttp` consulta mediante HTTP al servidor de Mis citas (puerto 8082) y al de realización de pruebas (puerto 8086).

#### Clases auxiliares

| Clase | Descripción |
|---|---|
| `IncidenciaPaciente` | Representa una incidencia comunicada por un paciente. |
| `EncuestaSatisfaccion` | Representa una encuesta de satisfacción respondida. |
| `ProveedorEncuestasHttp` | Obtiene los datos de citas y realización de pruebas mediante HTTP. |

#### Reglas de negocio

- El ID de cita debe ser un entero mayor que 0.
- La cita debe pertenecer al paciente autenticado.
- La descripción de la incidencia es obligatoria y no puede superar los 500 caracteres.
- Solo se permite responder a una encuesta cuando la prueba se ha realizado.
- La puntuación debe estar comprendida entre 1 y 5.
- El comentario de la encuesta es opcional y no puede superar los 500 caracteres.
- Solo se permite una encuesta de satisfacción por cita.

#### Control de acceso

Se reutiliza el servicio de autenticación del CDU1 con HTTP Basic. Las operaciones se restringen al rol `PACIENTE`: credenciales incorrectas devuelven 401 y un usuario que no es paciente, o un paciente no vinculado, devuelve 403.

[Código del servicio de encuestas](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/servidor/src/main/java/com/sescam/radiodiagnostico/encuestas/GestionEncuestasServiceImpl.java).

[Código del servidor HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/servidor/src/main/java/com/sescam/radiodiagnostico/encuestas/GestionEncuestasHttpServer.java).

[Código de la interfaz del servicio](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/servidor/src/main/java/com/sescam/radiodiagnostico/encuestas/IGestionEncuestasService.java).

#### Operaciones HTTP


| Operación | Método y ruta | Respuesta correcta | Respuesta si falla |
|---|---|---|---|
| Comunicar incidencia | POST `/encuestas/incidencia` | 200 con mensaje de confirmación | 400 datos incorrectos, 401 credenciales, 403 sin permiso, 413 petición grande, 415 sin formulario, 503 servicio dependiente no disponible |
| Responder encuesta | POST `/encuestas/responder` | 200 con mensaje de confirmación | Los mismos códigos; 400 si la prueba no se ha realizado o ya existe una encuesta |
| Ruta o método incorrecto | Otra ruta / otro método | — | 404 ruta no encontrada, 405 método no permitido |

### Aplicación Cliente

- **Rama:** feature/cdu18-encuestas.
- **Paquete:** `com.sescam.radiodiagnostico.cliente.encuestas`.
- **Pantalla:** `GestionEncuestasGUI`.
- **Validaciones:** `ValidacionesEncuestas`.
- **Cliente HTTP:** `EncuestasHttpClient`.

La aplicación cliente proporciona una ventana con los campos `Usuario`, `Clave`, `ID de cita`, `Descripción de incidencia`, `Puntuación` y `Comentario opcional`, y dos botones: `Comunicar incidencia` y `Enviar encuesta`.

La clase `ValidacionesEncuestas` comprueba los datos antes de realizar la petición. La clase `EncuestasHttpClient` gestiona la comunicación HTTP, separada de la interfaz gráfica. Las operaciones se ejecutan con `SwingWorker` para no bloquear la ventana, y el campo de contraseña se limpia después de cada operación.








[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/encuestas/GestionEncuestasGUI.java).

[Código de las validaciones](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/encuestas/ValidacionesEncuestas.java).

[Código del cliente HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/encuestas/EncuestasHttpClient.java).

### Integración

La implementación del cliente y del servidor se encuentra integrada en la rama `develop` del repositorio.

- **Rama de desarrollo:** feature/cdu18-encuestas.
- **Pull Request:** 78.
- **Commit de referencia:** `df48ffa`.

Antes de la integración se comprobó manualmente el funcionamiento contra los servidores reales de citas, Mis citas y realización de pruebas, registrando correctamente una incidencia y una encuesta de satisfacción.

Para ejecutar la aplicación, se inician primero los servidores de citas, Mis citas y realización de pruebas, después `GestionEncuestasHttpServer` y por último `GestionEncuestasGUI`, mediante sus correspondientes métodos `main`.

**Limitación conocida:** las incidencias y las encuestas se almacenan en memoria, por lo que se pierden al reiniciar el servidor.

---

## Pruebas

👤 **Código de pruebas:** Sheila y Celia.

Las pruebas unitarias se realizan mediante JUnit y se ejecutan desde la raíz del proyecto mediante:

```bash
mvn clean verify
```

Los resultados de la ejecución se recogen en la siguiente tabla:

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `GestionEncuestasServiceImplTest` | 29 | 0 | 0 | 0 |
| `GestionEncuestasHttpServerTest` | 19 | 0 | 0 | 0 |
| `ProveedorEncuestasHttpTest` | 9 | 0 | 0 | 0 |
| `ValidacionesEncuestasTest` | 24 | 0 | 0 | 0 |
| `EncuestasHttpClientTest` | 6 | 0 | 0 | 0 |
| `GestionEncuestasGUITest` | 10 | 0 | 0 | 0 |
| **Total** | **97** | **0** | **0** | **0** |


### Clases de equivalencia y valores límite

Para elegir los valores de prueba se divide el **dominio de entrada** de cada parámetro en conjuntos disjuntos, llamados **clases de equivalencia**, y se asume que el programa se comporta igual para cualquier valor de la misma clase. Cada clase viene condicionada por las reglas de negocio del caso de uso. También se incluye `this`, el estado del sistema, cuando influye en el resultado aunque no sea un parámetro.

Después se seleccionan los **valores límite** de cada clase, con la variante ligera: el valor que está en el extremo de la clase y el valor adyacente de la clase vecina (por ejemplo, 0 y 1 para un identificador que debe ser mayor que 0). Por último se añaden valores por **conjetura de errores**, es decir, valores con los que se intuye que el sistema podría fallar (textos vacíos, formatos incorrectos, caracteres extraños, etc.).

En las tablas, *(v. límite)* indica un valor límite y *(conjetura)* un valor propuesto por conjetura de errores; los demás valores representan su clase.

| Parámetro | Clases de equivalencia | Valores seleccionados |
|---|---|---|
| `idCita` | (−∞, 0]<br>[1, +∞) | -4<br>0 *(v. límite)*<br>1 *(v. límite)*<br>30<br>"abc" *(conjetura)*<br>"1.5" *(conjetura)*<br>"" *(conjetura)* |
| `descripcion` (incidencia) | Vacía o en blanco<br>Longitud [1, 500]<br>Longitud [501, +∞) | "" *(v. límite)*<br>"   " *(conjetura)*<br>"a" *(v. límite)*<br>Descripción de 100 caracteres<br>500 caracteres *(v. límite)*<br>501 caracteres *(v. límite)* |
| `puntuacion` | (−∞, 0]<br>[1, 5]<br>[6, +∞) | -1<br>0 *(v. límite)*<br>1 *(v. límite)*<br>3<br>5 *(v. límite)*<br>6 *(v. límite)*<br>"abc" *(conjetura)* |
| `comentario` (opcional) | Vacío o nulo<br>Longitud [1, 500]<br>Longitud [501, +∞) | `null` *(conjetura)*<br>""<br>"Muy buena atención"<br>500 caracteres *(v. límite)*<br>501 caracteres *(v. límite)* |
| `this` (cita y prueba) | Cita del paciente autenticado<br>Cita de otro paciente<br>Prueba realizada<br>Prueba sin realizar | Cita propia<br>Cita ajena<br>Prueba realizada<br>Prueba sin realizar |
| `this` (encuestas ya enviadas) | Cita sin encuesta<br>Cita con encuesta | Primera encuesta de la cita<br>Segunda encuesta de la misma cita |


### Combinación de los valores de prueba: pairwise

Una vez elegidos los valores de cada parámetro, hay que combinarlos en casos de prueba. Probar todas las combinaciones (producto cartesiano) es inviable porque crece muy deprisa, y el criterio *each use* (cada valor en al menos un caso) es muy débil, porque nunca prueba valores de distintos parámetros juntos. Hemos elegido **pairwise (todos los pares)**: los casos se construyen de modo que cada par de valores de dos parámetros cualesquiera aparece al menos una vez. La mayoría de los fallos que dependen de la combinación de datos se deben a la interacción de solo dos parámetros, de modo que se detectan con un conjunto de casos mucho más pequeño. Así se busca el equilibrio entre mantenibilidad y capacidad de detección (*minimax*).

Aplicamos dos reglas:

- Se combinan por pairwise únicamente los valores **válidos**, incluidos los valores límite válidos.
- Cada valor **no válido** se prueba **por separado**, con el resto de valores válidos, para que un error no enmascare a otro (si hay dos datos incorrectos, el sistema solo informa del primero que comprueba).

Para la operación `responderEncuesta`, el producto cartesiano de todos los valores sería de **240 casos**; con este criterio bastan **16 casos** (9 pairwise y 7 de error). Los resultados esperados se derivan de las reglas de negocio del caso de uso.

**Casos con valores válidos (pairwise)**

| Nº | idCita | Puntuación | Comentario | Cita y prueba | Resultado esperado |
|---|---|---|---|---|---|
| 1 | 1 | 1 | null | Propia, realizada, sin encuesta | Encuesta registrada |
| 2 | 30 | 3 | "" | Propia, realizada, sin encuesta | Encuesta registrada |
| 3 | 1 | 5 | 500 car. | Propia, realizada, sin encuesta | Encuesta registrada |
| 4 | 30 | 1 | 500 car. | Propia, realizada, sin encuesta | Encuesta registrada |
| 5 | 30 | 5 | null | Propia, realizada, sin encuesta | Encuesta registrada |
| 6 | 1 | 1 | "" | Propia, realizada, sin encuesta | Encuesta registrada |
| 7 | 1 | 3 | null | Propia, realizada, sin encuesta | Encuesta registrada |
| 8 | 1 | 3 | 500 car. | Propia, realizada, sin encuesta | Encuesta registrada |
| 9 | 1 | 5 | "" | Propia, realizada, sin encuesta | Encuesta registrada |

**Casos con un valor no válido (se prueba uno cada vez)**

| Nº | idCita | Puntuación | Comentario | Cita y prueba | Resultado esperado |
|---|---|---|---|---|---|
| 10 | **0** | 3 | "" | Propia, realizada, sin encuesta | Rechazada (ID no válido) |
| 11 | 1 | **0** | "" | Propia, realizada, sin encuesta | Rechazada (puntuación) |
| 12 | 1 | **6** | "" | Propia, realizada, sin encuesta | Rechazada (puntuación) |
| 13 | 1 | 3 | **501 car.** | Propia, realizada, sin encuesta | Rechazada (comentario demasiado largo) |
| 14 | 1 | 3 | "" | **Cita de otro paciente** | Rechazada (la cita no pertenece al paciente) |
| 15 | 1 | 3 | "" | **Propia, prueba sin realizar** | Rechazada (prueba sin realizar) |
| 16 | 1 | 3 | "" | **Propia, realizada, con encuesta** | Rechazada (ya existe una encuesta) |

**Pruebas que implementan estos casos** (`GestionEncuestasServiceImplTest`)

| Casos | Prueba |
|---|---|
| 1 a 9 | `encuestaPairwiseValida` (parametrizada, 9 ejecuciones) |
| 10 | `encuesta4` |
| 11 | `encuesta5` |
| 12 | `encuesta6` |
| 13 | `encuesta7` |
| 14 | `encuesta8` |
| 15 | `encuesta9` |
| 16 | `duplicada` |

### Diseño de casos de prueba

Los casos de prueba se diseñan utilizando clases de equivalencia, valores límite y conjetura de errores. Se comprueban las reglas de negocio, las validaciones, la comunicación HTTP y las restricciones de acceso.

#### Servidor — `GestionEncuestasServiceImplTest`

| Nº | Técnica | Operación y datos | Resultado esperado |
|---|---|---|---|
| 1 | Clase válida | Incidencia con cita propia y descripción correcta | Incidencia registrada |
| 2 | Clase no válida | ID de cita negativo | Rechazada |
| 3 | Valor límite | ID de cita igual a 0 | Rechazada |
| 4 | Valor límite | ID de cita igual a 1 | Válida si la cita es del paciente |
| 5 | Clase no válida | Cita de otro paciente | Rechazada |
| 6 | Clase no válida | Descripción vacía | Rechazada |
| 7 | Valor límite | Descripción de 500 caracteres | Válida |
| 8 | Valor límite | Descripción de 501 caracteres | Rechazada |
| 9 | Clase válida | Encuesta con prueba realizada y puntuación 1 a 5 | Encuesta registrada |
| 10 | Clase no válida | Encuesta con prueba sin realizar | Rechazada |
| 11 | Valor límite | Puntuación 0 y 6 | Rechazada |
| 12 | Valor límite | Puntuación 1 y 5 | Válida |
| 13 | Valor límite | Comentario de 500 y 501 caracteres | Válido / rechazado |
| 14 | Clase no válida | Segunda encuesta de la misma cita | Rechazada |
| 15 | Conjetura de errores | Fallo del proveedor de datos | Error gestionado |
| 16 | Pairwise | Responder la encuesta con las 9 combinaciones válidas de la tabla | Encuesta registrada |

#### Servidor HTTP — `GestionEncuestasHttpServerTest`

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Operaciones | Clase válida | Incidencia y encuesta con datos correctos | 200 |
| Datos | Clase no válida | Datos incorrectos o ausentes | 400 |
| Autenticación | Clase no válida | Credenciales incorrectas | 401 |
| Autorización | Clase no válida | Usuario que no es paciente | 403 |
| Rutas y métodos | Conjetura de errores | Ruta o método incorrecto | 404 / 405 |
| Formato | Conjetura de errores | Sin formulario o cuerpo demasiado grande | 415 / 413 |
| Dependencias | Conjetura de errores | Servicio dependiente no disponible | 503 |

#### Servidor — `ProveedorEncuestasHttpTest`

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Citas | Clase válida | Cita del paciente | Pertenencia confirmada |
| Realización | Clase válida | Prueba realizada y sin realizar | Estado obtenido |
| Datos incorrectos | Clase no válida | Cita inexistente | Resultado negativo |
| Comunicación | Conjetura de errores | Servidor dependiente caído o respuesta incorrecta | Error gestionado |

#### Cliente — `ValidacionesEncuestasTest`

| Nº | Técnica | Dato | Resultado esperado |
|---|---|---|---|
| 1 | Clase válida | ID de cita numérico positivo | Válido |
| 2 | Valor límite | ID igual a 1 / igual a 0 | Válido / rechazado |
| 3 | Clase no válida | ID negativo, decimal o no numérico | Rechazado |
| 4 | Conjetura de errores | ID vacío o `null` | Rechazado sin excepción |
| 5 | Clase no válida | Descripción vacía | Rechazada |
| 6 | Valor límite | Descripción de 500 / 501 caracteres | Válida / rechazada |
| 7 | Valor límite | Puntuación 1 y 5 / 0 y 6 | Válida / rechazada |
| 8 | Clase no válida | Puntuación no numérica | Rechazada |
| 9 | Valor límite | Comentario de 500 / 501 caracteres | Válido / rechazado |

#### Cliente — `EncuestasHttpClientTest`

| Grupo | Técnica | Caso | Resultado esperado |
|---|---|---|---|
| Incidencia y encuesta | Clase válida | Datos correctos | Petición HTTP correcta |
| Respuesta | Clase válida | Servidor devuelve confirmación | Mensaje interpretado |
| Autorización | Clase no válida | 401 o 403 | Error gestionado |
| Comunicación | Conjetura de errores | Fallo de conexión | Error gestionado |

#### Cliente — `GestionEncuestasGUITest`

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Ventana | Clase válida | Creación de la interfaz | Ventana correcta |
| Incidencia y encuesta | Clase válida | Datos correctos | Mensaje de confirmación |
| Datos incorrectos | Clase no válida | Campos inválidos | Mensaje de error sin consultar al servidor |
| Comunicación | Conjetura de errores | Error de conexión | Mensaje de error |
| Seguridad | Clase válida | Tras cada operación | Campo de contraseña limpio |

### Resultados JUnit


<img width="632" height="208" alt="Captura de pantalla 2026-11-30 a las 21 46 33" src="https://github.com/user-attachments/assets/78757303-aff7-4025-aae6-eee9427701c9" />






### Construcción y verificación

La construcción y verificación del proyecto se realiza mediante Maven y la integración continua de GitHub Actions.


## 📊 Resumen de la Iteración 18

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Sheila, Celia | Hecho | Análisis textual |
| Análisis | Sheila, Celia | Hecho | Clases de análisis servidor y cliente |
| Diseño | Sheila, Celia | Hecho | Clases y secuencia de diseño |
| Implementación | Sheila, Celia | Hecho | Código generado e integrado en develop (PR 78) |
| Pruebas | Sheila, Celia | Hecho | 88 pruebas JUnit (48 servidor, 40 cliente) |

⏱️ **Horas previstas:** 18 h de esfuerzo total (9 h por persona; 3 días a 3 h/día). 💰 **Coste previsto:** 450 €. 🗓️ **Duración prevista:** 3 días. **Horas reales:** 4,5 h. **Duración real:** 2 días. Planificación completa: [Planificación](Planificación).