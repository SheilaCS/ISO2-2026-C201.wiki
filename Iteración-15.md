# 🔁 Iteración 15

## 📌 ¿Qué se ha realizado en la iteración 15?

El requisito funcional RF15 se realiza mediante el caso de uso CDU15 – Gestionar listas de espera, prioridades y huecos, desarrollado por Celia y Sheila la pareja C**. Tiene  parte de servidor y parte de cliente, y ambas se han implementado en esta iteración.

RF15: Gestionar listas de espera, prioridades y huecos disponibles para asignar citas a solicitudes diagnósticas pendientes. Actor: personal administrativo. Forma parte de la fase de Construcción y de la versión 1.1.0 del sistema.

Implementación: el servidor expone la interfaz `IListaEsperaService`, implementada por `ListaEsperaServiceImpl`, y recibe las peticiones HTTP a través de `GestionListaEsperaHttpServer`. El cliente es una ventana Swing (`GestionListaEsperaGUI`) que utiliza `ListaEsperaHttpClient`.

El sistema permite consultar solicitudes pendientes, modificar prioridades, retirar solicitudes, consultar huecos libres, proponer asignaciones y asignar citas.

Dependencias: necesita solicitudes (RF06, CDU2), citas (RF13, CDU3) y agendas (RF14, CDU6). Para mantener el desacoplamiento, utiliza las interfaces `ISolicitudesPendientesProveedor`, `IHuecosProveedor` e `IAsignadorCitas`. Actualmente se dispone de un proveedor en memoria y el asignador de citas del servidor por defecto queda pendiente de conectar con el módulo real.

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#resumen-de-la-iteración-15)

---

## Requisitos

**👤 Realizado por: Celia

### Análisis textual del caso de uso
<img width="441" height="313" alt="image" src="https://github.com/user-attachments/assets/7ce04a79-3c0d-4c9c-9927-c42e5a0caf97" />


## Análisis

**👤 Realizado por: Celia

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor
<img width="421" height="154" alt="image" src="https://github.com/user-attachments/assets/fe1c5a12-e963-45f7-9a6d-2f935b157205" />

#### Aplicación Cliente

<img width="341" height="69" alt="image" src="https://github.com/user-attachments/assets/a1dc594b-ec69-4562-8d9b-ad20da36fa18" />


## Diseño

**👤 Realizado por: Celia

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor
<img width="479" height="292" alt="image" src="https://github.com/user-attachments/assets/dc45d3b9-61c4-4a6e-a63d-cc9a7d42ecfb" />


#### Aplicación Cliente

<img width="480" height="326" alt="image" src="https://github.com/user-attachments/assets/837357c2-4465-4877-b2b0-733d84a57fa3" />

### Vista dinámica – Diagrama de secuencia de diseño

#### Aplicación Servidor
<img width="629" height="557" alt="image" src="https://github.com/user-attachments/assets/f4098527-47cf-4a30-b655-e6eb5265cd7c" />


#### Aplicación Cliente

<img width="588" height="377" alt="image" src="https://github.com/user-attachments/assets/5e60e847-9e0a-4487-a9d4-b0eaae8a79c7" />


## Implementación

**👤 Realizado por:  Sheila
El sistema se ha desarrollado en Java siguiendo una arquitectura cliente-servidor. La lógica de negocio, la comunicación HTTP y la interfaz gráfica se mantienen separadas.

### Aplicación Servidor

- **Rama:** `feature/cdu15-listasespera`.
- **Paquete:** `com.sescam.radiodiagnostico.listasespera`.
- **Interfaz:** `IListaEsperaService`.
- **Implementación:** `ListaEsperaServiceImpl`.
- **Servidor HTTP:** `GestionListaEsperaHttpServer`.
- **Proveedor de datos:** `ProveedorListaEsperaEnMemoria`.

**Clases principales:**

| Clase | Función |
|---|---|
| `IListaEsperaService` | Define las operaciones del servicio |
| `ListaEsperaServiceImpl` | Implementa la lógica de gestión |
| `GestionListaEsperaHttpServer` | Recibe y procesa peticiones HTTP |
| `SolicitudEnEspera` | Representa una solicitud pendiente |
| `Hueco` | Representa un horario disponible |
| `Prioridad` | Define URGENTE, PREFERENTE y ORDINARIO |
| `Propuesta` | Relaciona una solicitud con un hueco |
| `ISolicitudesPendientesProveedor` | Proporciona solicitudes sin cita |
| `IHuecosProveedor` | Proporciona huecos libres |
| `IAsignadorCitas` | Define la integración con citas |
| `ProveedorListaEsperaEnMemoria` | Simula el origen de los datos |

El servidor mantiene en memoria las prioridades modificadas, las solicitudes retiradas o asignadas y los huecos ocupados.

Las solicitudes se ordenan por prioridad: `URGENTE`, `PREFERENTE` y `ORDINARIO`. A igualdad de prioridad, se atiende primero la solicitud más antigua y, posteriormente, el identificador menor.

Los huecos se ordenan por fecha, hora de inicio e identificador del médico.

La propuesta de asignación selecciona la primera solicitud de la lista ordenada y el primer hueco libre disponible.

**Reglas de negocio:** no se puede modificar ni retirar una solicitud inexistente, ni asignar un hueco inexistente u ocupado. Si el servicio de citas rechaza la operación, la solicitud permanece en la lista y el hueco sigue disponible.

El servidor escucha en `127.0.0.1`, puerto **8086** por defecto, configurable mediante la propiedad `listaespera.puerto`.

[Código del servicio de listas de espera]().

[Código del servidor HTTP]().

#### Operaciones HTTP

| Operación | Método y ruta | Parámetros | Respuesta correcta | Respuesta si falla |
|---|---|---|---|---|
| Consultar lista | `GET /listaespera` | – | Solicitudes ordenadas | Error HTTP |
| Consultar huecos | `GET /listaespera/huecos` | `fecha` (opcional) | Huecos disponibles | Error HTTP |
| Proponer asignación | `GET /listaespera/propuesta` | – | Solicitud y hueco propuestos | Respuesta vacía si no hay propuesta |
| Cambiar prioridad | `POST /listaespera/prioridad` | `solicitud`, `prioridad` | Prioridad actualizada | Operación rechazada |
| Retirar solicitud | `POST /listaespera/retirar` | `solicitud` | Solicitud retirada | Operación rechazada |
| Asignar hueco | `POST /listaespera/asignar` | `solicitud`, `medico`, `fecha`, `hora` | Cita asignada | Operación rechazada |

**Códigos HTTP:**

| Código | Significado |
|---|---|
| `200` | Operación correcta |
| `400` | Datos incorrectos o incompletos |
| `401` | Credenciales incorrectas |
| `403` | Usuario sin permisos administrativos |
| `404` | Ruta inexistente |
| `405` | Método HTTP no permitido |
| `409` | Operación rechazada por reglas de negocio |
| `500` | Error interno del servidor |

Todas las operaciones requieren autenticación HTTP Basic y el rol `ADMINISTRATIVO`.

Las solicitudes se devuelven en texto con los campos ID, paciente, tipo de prueba, prioridad y fecha. Los huecos contienen médico, fecha, hora de inicio y hora de fin.

### Aplicación Cliente

- **Rama:** `feature/cdu15-listasespera`.
- **Paquete:** `com.sescam.radiodiagnostico.cliente.listaespera`.
- **Pantalla:** `GestionListaEsperaGUI`.
- **Validaciones:** `ValidacionesListaEspera`.
- **Cliente HTTP:** `ListaEsperaHttpClient`.

**Clases principales:**

| Clase | Función |
|---|---|
| `GestionListaEsperaGUI` | Interfaz gráfica Swing |
| `ListaEsperaHttpClient` | Comunicación HTTP |
| `ValidacionesListaEspera` | Validación de entradas |
| `SolicitudLista` | Representación de una solicitud |
| `HuecoLista` | Representación de un hueco |
| `PropuestaLista` | Representación de una propuesta |
| `RespuestaListaEspera` | Código y contenido de respuesta |

La ventana **"SESCAM - Listas de espera y huecos"** contiene los campos de usuario y contraseña, una tabla de solicitudes y otra de huecos disponibles.

Dispone de los botones **Actualizar lista**, **Cambiar prioridad**, **Retirar de la lista**, **Consultar huecos**, **Proponer asignación** y **Asignar hueco**.

El cliente valida que el usuario y la contraseña estén informados y que la fecha, cuando se indique, tenga un formato válido `AAAA-MM-DD`.

Las tablas no son editables directamente. El usuario selecciona una solicitud y un hueco, y el cliente envía la operación al servidor.

Las respuestas HTTP se procesan mediante `ListaEsperaHttpClient`, que interpreta los resultados y comunica los errores a la interfaz.

[Código de la pantalla]().

[Código de las validaciones]().

[Código del cliente HTTP]().

### Integración

La rama `feature/cdu15-listasespera` reúne el código del cliente y del servidor.

El commit de referencia incluido en el repositorio es `dda2271`, identificado como **"Iteración 15 (CDU15, RF15): listas de espera y huecos"**.

Los enlaces al código apuntan a ese commit para conservar la trazabilidad de la versión revisada.

**Pull request:** ya está incorporada esta iteración a develop.

Para ejecutar la funcionalidad, primero se inicia `GestionListaEsperaHttpServer` y después `GestionListaEsperaGUI`.

**Limitación actual:** el servidor por defecto dispone de datos simulados en memoria, pero la asignación efectiva de citas requiere conectar el adaptador `IAsignadorCitas` al servicio real de citas.

---

## Pruebas

Las pruebas JUnit se han ejecutado desde la raíz del proyecto mediante:

```bash
mvn clean verify
```

### Resultados JUnit

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `HistorialServiceImplTest` | 12 | 0 | 0 | 0 |
| `GestionHistorialHttpServerTest` | 26 | 0 | 0 | 0 |
| `ValidacionesHistorialTest` | 27 | 0 | 0 | 0 |
| `HistorialHttpClientTest` | 18 | 0 | 0 | 0 |
| `GestionHistorialGUITest` | 18 | 0 | 0 | 0 |
| **Total** | **101** | **0** | **0** | **0** |

Todas las pruebas de la iteración se han ejecutado correctamente, sin fallos, errores ni pruebas omitidas. La compilación y verificación del proyecto han finalizado satisfactoriamente (BUILD SUCCESS).

### Diseño de casos de prueba

Se aplican clases de equivalencia, análisis de valores límite y conjetura de errores. Los casos se agrupan por comportamiento; algunas pruebas parametrizadas comprueban varios datos.

### Servidor — `ListaEsperaServiceImplTest`

| Nº | Técnica | Operación y datos | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Convertir `URGENTE`, `PREFERENTE`, `ORDINARIO` | Prioridad correcta |
| 2 | Clase válida | Consultar solicitudes con diferentes prioridades | Ordenadas de mayor a menor prioridad |
| 3 | Clase válida | Solicitudes con igual prioridad y distintas fechas | Primero la más antigua |
| 4 | Conjetura de errores | Consultar lista sin solicitudes | Lista vacía |
| 5 | Clase válida | Cambiar prioridad de una solicitud existente | Prioridad actualizada |
| 6 | Clase válida | Consultar lista después de modificar prioridad | Lista reordenada |
| 7 | Dato nulo | Cambiar prioridad utilizando `null` | Operación rechazada |
| 8 | Clase no válida | Cambiar prioridad de solicitud inexistente | Operación rechazada |
| 9 | Clase válida | Retirar solicitud existente | Solicitud eliminada de la lista |
| 10 | Conjetura de errores | Retirar dos veces la misma solicitud | Segunda operación rechazada |
| 11 | Clase no válida | Retirar solicitud inexistente | Operación rechazada |
| 12 | Clase válida | Consultar huecos de una fecha | Solo huecos de esa fecha |
| 13 | Clase válida | Consultar todos los huecos sin filtro | Ordenados por fecha y hora |
| 14 | Conjetura de errores | Consultar una fecha sin huecos | Lista vacía |
| 15 | Valor de ordenación | Dos huecos con igual fecha y hora | Ordenados por médico |
| 16 | Clase válida | Proponer con solicitudes y huecos disponibles | Propuesta correcta |
| 17 | Conjetura de errores | Proponer sin solicitudes | Sin propuesta |
| 18 | Conjetura de errores | Proponer sin huecos | Sin propuesta |
| 19 | Clase válida | Asignar un hueco libre | Cita creada |
| 20 | Clase válida | Consultar después de asignar | Solicitud retirada y hueco ocupado |
| 21 | Conjetura de errores | Reutilizar hueco ocupado | Operación rechazada |
| 22 | Clase no válida | Asignar hueco inexistente | Operación rechazada |
| 23 | Clase no válida | Asignar solicitud inexistente | Operación rechazada |
| 24 | Dato nulo | Asignar sin fecha | Operación rechazada |
| 25 | Dato nulo | Asignar sin hora | Operación rechazada |
| 26 | Conjetura de errores | El servicio de citas rechaza la asignación | Solicitud y hueco conservados |
| 27 | Conjetura de errores | El servicio de citas no está disponible | Error controlado |

### Servidor HTTP — `GestionListaEsperaHttpServerTest`

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Consultar lista | Clase válida | Solicitudes con diferentes prioridades | HTTP 200 y lista ordenada |
| Consultar huecos | Clase válida | Fecha concreta | Huecos correspondientes |
| Consultar huecos | Clase válida | Sin filtro de fecha | Todos los huecos libres |
| Propuesta | Clase válida | Solicitud y hueco disponibles | Propuesta recibida |
| Propuesta | Conjetura de errores | Sin solicitudes | Respuesta vacía |
| Cambiar prioridad | Clase válida | Solicitud existente y prioridad válida | HTTP 200 y reordenación |
| Retirar | Clase válida | Solicitud existente | HTTP 200 y retirada |
| Asignar | Clase válida | Solicitud y hueco válidos | HTTP 200 y cita asignada |
| Operación rechazada | Clase no válida | El servicio rechaza una operación | HTTP 409 con motivo |
| Dependencias | Conjetura de errores | Módulo de citas no conectado | HTTP 409 |
| Seguridad | Clase no válida | Usuario con rol diferente al administrativo | HTTP 403 sin modificar datos |
| Autenticación | Clase no válida | Sin credenciales o esquema incorrecto | HTTP 401 |
| Parámetros | Valor límite | Cuerpo HTTP mayor que 4096 bytes | HTTP 400 |
| Rutas | Clase no válida | Ruta inexistente | HTTP 404 |
| Errores internos | Conjetura de errores | Fallo inesperado del servicio | HTTP 500 |
| Arranque | Clase válida | Crear servidor por defecto | Servidor creado y operativo |
| Arranque | Clase válida | Ejecutar `main` con puerto configurado | Servidor iniciado |

Se comprueba también la autenticación, la validación de parámetros y el formato de las respuestas.

### Cliente — `ValidacionesListaEsperaTest`

| Nº | Técnica | Dato | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Usuario con texto | Válido |
| 2 | Clase no válida | Usuario vacío | Rechazado |
| 3 | Clase no válida | Usuario con espacios | Rechazado |
| 4 | Dato nulo | Usuario `null` | Rechazado |
| 5 | Clase válida | Contraseña con caracteres | Válida |
| 6 | Dato nulo | Contraseña `null` | Rechazada |
| 7 | Valor límite | Contraseña vacía | Rechazada |
| 8 | Clase válida | Fecha con formato `AAAA-MM-DD` | Válida |
| 9 | Clase válida | Fecha con espacios exteriores | Válida |
| 10 | Clase no válida | Fecha incorrecta | Rechazada |
| 11 | Clase no válida | Fecha imposible | Rechazada |
| 12 | Dato nulo | Fecha `null` | Rechazada |

Los casos descritos agrupan las comprobaciones realizadas por las 19 ejecuciones registradas.

### Cliente — `ListaEsperaHttpClientTest`

| Nº | Técnica | Caso | Resultado esperado |
|---:|---|---|---|
| A1 | Clase válida | Consultar lista | GET a `/listaespera` con autenticación Basic |
| A2 | Clase válida | Consultar huecos con fecha | GET con parámetro `fecha` |
| A3 | Clase válida | Consultar huecos sin fecha | GET sin filtro |
| A4 | Clase válida | Consultar propuesta | GET a `/listaespera/propuesta` |
| A5 | Clase válida | Cambiar prioridad | POST con solicitud y prioridad |
| A6 | Clase válida | Retirar solicitud | POST con identificador |
| A7 | Clase válida | Asignar hueco | POST con solicitud, médico, fecha y hora |
| A8 | Conjetura de errores | Datos con caracteres especiales | Codificación correcta |
| A9 | Clase válida | Recibir respuesta del servidor | Código y cuerpo conservados |
| A10 | Clase válida | Respuesta HTTP 200 | Respuesta correcta |
| A11 | Conjetura de errores | Servidor desconectado | Excepción de entrada/salida |
| A12 | Clase válida | Constructor por defecto | URL correcta |
| A13 | Clase válida | Parsear solicitudes | Objetos `SolicitudLista` |
| A14 | Valor límite | Cuerpo vacío, blanco o nulo | Lista vacía |
| A15 | Clase válida | Parsear huecos | Objetos `HuecoLista` |
| A16 | Clase válida | Parsear propuesta | Objeto `PropuestaLista` |
| A17 | Clase válida | Mensaje correcto | Texto obtenido del cuerpo |
| A18 | Conjetura de errores | Respuesta correcta sin mensaje | Mensaje por defecto |
| A19 | Clase no válida | Respuesta de error | Código HTTP y motivo |

### Cliente — `GestionListaEsperaGUITest`

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Ventana | Clase válida | Constructor normal y constructor con cliente simulado | Ventana correcta |
| Lista | Clase válida | Actualizar lista | Solicitudes mostradas |
| Lista | Valor límite | Una única solicitud | Mensaje en singular |
| Lista | Conjetura de errores | Lista vacía | Tabla sin filas |
| Lista | Clase no válida | Respuesta rechazada | Error mostrado y tabla vacía |
| Autenticación | Clase no válida | HTTP 401 | Mensaje de credenciales incorrectas |
| Formato | Conjetura de errores | Respuesta con formato incorrecto | Error informativo |
| Usuario | Clase no válida | Sin usuario | No se llama al servidor |
| Contraseña | Clase no válida | Sin contraseña | No se llama al servidor |
| Conexión | Conjetura de errores | Servidor desconectado | Error de conexión |
| Huecos | Clase válida | Consultar sin fecha | Todos los huecos |
| Huecos | Clase válida | Consultar con fecha | Filtro enviado correctamente |
| Huecos | Clase no válida | Fecha incorrecta | No se llama al servidor |
| Huecos | Clase no válida | Respuesta rechazada | Error y tabla vacía |
| Prioridad | Clase válida | Cambiar prioridad de la solicitud seleccionada | Solicitud actualizada |
| Prioridad | Clase no válida | Sin solicitud seleccionada | Operación impedida |
| Prioridad | Conjetura de errores | Cambio rechazado | Error mostrado |
| Retirada | Clase válida | Retirar solicitud seleccionada | Lista actualizada |
| Retirada | Clase no válida | Sin selección | No se retira nada |
| Recarga | Conjetura de errores | Fallo al recargar la lista | Mensaje de error |
| Recarga | Conjetura de errores | Fallo al recargar huecos | Mensaje de error |
| Asignación | Clase válida | Solicitud y hueco seleccionados | Asignación y recarga |
| Asignación | Clase no válida | Sin solicitud | Operación impedida |
| Asignación | Clase no válida | Sin hueco | Operación impedida |
| Asignación | Conjetura de errores | Servidor rechaza asignación | Error mostrado |
| Propuesta | Clase válida | Propuesta con datos existentes | Selección de solicitud y hueco |
| Propuesta | Conjetura de errores | Propuesta sin coincidencia | No selecciona filas |
| Propuesta | Conjetura de errores | Hora diferente en el mismo día | No selecciona hueco incorrecto |
| Propuesta | Conjetura de errores | Sin propuesta disponible | Mensaje explicativo |
| Propuesta | Conjetura de errores | Respuesta rechazada | Error mostrado |
| Propuesta | Conjetura de errores | Error al cargar lista | Operación interrumpida |
| Propuesta | Conjetura de errores | Error al cargar huecos | Operación interrumpida |
| Errores | Clase válida | Mostrar diálogo de error | Diálogo generado |
| Arranque | Clase válida | Ejecutar `main` | Ventana iniciada |

### Resultados JUnit

Los informes de Maven incluidos en el ZIP muestran **166 pruebas superadas, sin fallos, errores ni omisiones**.
<img width="857" height="138" alt="image" src="https://github.com/user-attachments/assets/73b3af22-a312-43c1-9f5a-aa3e212167bd" />


### Comprobaciones manuales

Las siguientes operaciones constituyen las comprobaciones manuales previstas para la funcionalidad:

- Consultar la lista de espera con credenciales válidas e inválidas.
- Cambiar la prioridad de solicitudes.
- Retirar solicitudes y actualizar la lista.
- Consultar huecos con y sin filtro de fecha.
- Solicitar propuestas automáticas.
- Asignar un hueco libre cuando el módulo de citas está conectado.
- Comprobar los errores de solicitudes inexistentes, huecos ocupados y servicios no disponibles.



### Construcción y verificación

[La ejecución de GitHub Actions del commit integrado finalizó correctamente la semana del 1 de noviembre mediante mvn -B verify.]



## 📊 Resumen de la Iteración 15

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Sheila y Celia | HECHO | Análisis textual |
| Análisis | Sheila y Celia | HECHO | Clases de análisis servidor y cliente |
| Diseño | Sheila y Celia | HECHO | Clases y secuencia de diseño |
| Implementación | Sheila y Celia | HECHO | Código generado y revisado |
| Pruebas | Sheila y Celia | HECHO | JUnit |

**⏱️ Horas previstas:** 22 h (requisitos 2, análisis 3, diseño 5, implementación 7, pruebas 5).

**💰 Coste previsto:** 550 €.

**📅 Duración prevista:** 5 días laborables (30–4 de diciembre de 2026).

**Horas reales:** 24.

**Duración real:** 4 días laborables (30-4 diciembre) .

**Versión prevista:** 1.1.0.

Planificación completa: [[Planificación]]