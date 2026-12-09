# 🔁 Iteración 21

📅 **Inicio previsto:** 14/12 · **Fin previsto:** 17/12 · **Fin real registrado:** 07/12 (con adelanto) · **Versión:** servidor y cliente 1.20.0 · **Release:** [v1.1.0](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.1.0).

> La iteración se completó antes de su inicio previsto: el código se integró el 07/12 ([PR #123](https://github.com/SheilaCS/ISO2-2026-C201/pull/123)). Las fechas previstas se mantienen sin cambios, como indica la Planificación. Se publica en la release [v1.1.0](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.1.0).

### Horas y costes

⏱️ **Horas previstas:** 21 h de esfuerzo total (11 h totales de disciplinas).  
💰 **Coste previsto:** 525 € (21 h × 25 €/h).  
📅 **Duración prevista:** 4 días.  
**Horas reales registradas:** 10 h.  
**Coste real registrado:** 250 € (10 h × 25 €/h).  
**Duración real registrada:** del 04/12 al 07/12.

## 📌 ¿Qué se ha realizado en la iteración 21?

El requisito funcional **RF21** se realiza mediante el **CDU21 — Estadísticas globales**, que permite al administrador generar un informe global de uso del sistema para un periodo: pruebas solicitadas y realizadas, citas, ocupación de las agendas, tiempos de espera y actividad registrada en la auditoría.

**RF21:** Generar estadísticas globales y reportes de uso.

**Actor principal:** administrador.

Forma parte de la fase de **Construcción** del Proceso Unificado de Desarrollo (PUD) y está asignado a la pareja C, formada por Sheila Calzado y Celia Barba. Se han implementado la parte de servidor y la de cliente.

**Implementación:** el servidor expone la interfaz `IEstadisticasGlobalesService`, implementada por `EstadisticasGlobalesServiceImpl`, y recibe las peticiones HTTP mediante `EstadisticasGlobalesHttpServer`. Para obtener los datos utiliza `IFuentesEstadisticasGlobales` y su implementación `FuentesEstadisticasGlobalesHttp`, que consulta por HTTP los servidores de roles, auditoría, estadísticas del médico e informes operativos sin duplicar sus datos. El resultado se representa con el registro `ReporteGlobal`. El cliente es una ventana Swing (`EstadisticasGlobalesGUI`) que se comunica con el servidor mediante `EstadisticasGlobalesHttpClient`.

**Dependencias:** RF11 (CDU19, estadísticas del médico), RF16 (CDU20, informes operativos) y RF19 (CDU11, auditoría), además de RF01 (autenticación) y RF18 (roles y permisos). Para esta iteración se ampliaron los CDU2, CDU7, CDU15, CDU19 y CDU20 con operaciones de consulta global (ver [Ampliación de iteraciones anteriores](#ampliación-de-iteraciones-anteriores)).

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

- Solo puede generar el informe un usuario con el rol **administrador**. La comprobación se hace en el servidor, no en el cliente.
- El usuario debe autenticarse con HTTP Basic (CDU1). Sin credenciales, el servidor responde `401`.
- El periodo se indica con una fecha inicial y una final (formato AAAA-MM-DD). Las dos son obligatorias, incluyen el propio día y la inicial no puede ser posterior a la final.
- **Pruebas:** total de solicitudes, pruebas realizadas y pruebas realizadas con incidencia (CDU19).
- **Citas:** total de citas, citas canceladas, cambios solicitados y porcentaje de cancelaciones (CDU20).
- **Ocupación:** total de horarios, horarios ocupados, porcentaje de ocupación estimado, su alcance y el método de cálculo (CDU20).
- **Esperas:** fecha de consulta, solicitudes pendientes, tiempo medio y máximo de espera (CDU20). Se calculan sobre la fecha de consulta, no sobre el periodo.
- **Auditoría:** actividades registradas en el periodo y accesos denegados (CDU11).
- Los datos se leen de los otros módulos sin modificarlos. Si alguno no está disponible, se informa del error (`503`) y no se genera un informe parcial.

### Análisis textual del caso de uso
<img width="1032" height="458" alt="Captura de pantalla 2026-12-07 a las 9 16 06" src="https://github.com/user-attachments/assets/c38597aa-310e-4a1a-b016-bb8eae36d36e" />


---

## Análisis

👤 **Realizado por:** Sheila y Celia.

**Vista estática – Diagrama de clases de análisis**

### Aplicación Servidor
<img width="870" height="455" alt="Captura de pantalla 2026-12-07 a las 9 43 37" src="https://github.com/user-attachments/assets/98c77c0a-c7e2-45ed-8c3d-724c4020b913" />



### Aplicación Cliente
<img width="523" height="314" alt="Captura de pantalla 2026-12-07 a las 10 09 42" src="https://github.com/user-attachments/assets/a322d625-cd82-4ffd-8021-6615ad55fdae" />


---

## Diseño

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor
<img width="984" height="393" alt="Captura de pantalla 2026-12-07 a las 12 21 52" src="https://github.com/user-attachments/assets/160c5034-39a5-46cb-a5fb-a604f2ca3680" />



### Aplicación Cliente
<img width="864" height="487" alt="Captura de pantalla 2026-12-07 a las 9 51 39" src="https://github.com/user-attachments/assets/6b64ac81-9872-4faa-8ded-629fe96055ce" />


---

**Vista dinámica – Diagrama de secuencia de diseño**

En los diagramas de secuencia solo se dibuja el flujo correcto y las respuestas de error más relevantes.

### Aplicación Servidor

El servidor comprueba la petición `GET /estadisticas-globales/reporte`, lee las fechas del periodo y llama a `EstadisticasGlobalesServiceImpl`. Este comprueba con `FuentesEstadisticasGlobalesHttp` que el usuario es administrador, pide las estadísticas médicas, la ocupación, las cancelaciones, las esperas y la auditoría, calcula las actividades y los accesos denegados del periodo y devuelve un `ReporteGlobal`. El servidor lo convierte en texto y responde `200`.
<img width="983" height="587" alt="Captura de pantalla 2026-12-07 a las 12 22 09" src="https://github.com/user-attachments/assets/a51af3ac-cb51-4fcc-8dfb-e74473aba81f" />



### Aplicación Cliente

El administrador introduce sus credenciales y el periodo y pulsa «Generar informe». La pantalla valida los datos con `ValidacionesEstadisticasGlobales`; si son correctos, consulta el servidor mediante `EstadisticasGlobalesHttpClient` (en segundo plano, para no bloquear la ventana) y muestra el informe o el error recibido.

<img width="1641" height="864" alt="it21 seq client" src="https://github.com/user-attachments/assets/89b50cf1-463d-4b4a-b4b7-b9e9b6c66c9f" />


---

## Implementación

### Aplicación Servidor

👤 **Realizado por:** Celia Barba.

- **Rama:** `feature/cdu21-estadisticas-globales`.
- **Paquete:** `com.sescam.radiodiagnostico.estadisticasglobales`.
- **Pull request:** [PR #123](https://github.com/SheilaCS/ISO2-2026-C201/pull/123).

| Clase | Función |
|---|---|
| `ReporteGlobal` | Resultado del informe: pruebas, citas, ocupación, esperas y auditoría. Calcula el porcentaje de cancelaciones. |
| `IFuentesEstadisticasGlobales` | Contrato para obtener los datos de los otros módulos. Incluye los registros `EstadisticasMedicas`, `Ocupacion`, `Cancelaciones` y `Esperas`. |
| `FuentesEstadisticasGlobalesHttp` | Consulta por HTTP los servidores de roles, auditoría, estadísticas del médico e informes operativos. |
| `IEstadisticasGlobalesService` | Contrato del servicio: `generarReporte(autorizacion, desde, hasta)`. |
| `EstadisticasGlobalesServiceImpl` | Comprueba el acceso y el periodo, reúne los datos y cuenta las actividades y los accesos denegados del periodo. |
| `EstadisticasGlobalesHttpServer` | Comunicación HTTP, autenticación y control de acceso. |

| Operación | Petición |
|---|---|
| Comprobar que el servidor funciona | `GET /estadisticas-globales` |
| Generar el informe | `GET /estadisticas-globales/reporte?desde=AAAA-MM-DD&hasta=AAAA-MM-DD` |

El servidor escucha en el puerto **8099** (propiedad `estadisticasglobales.puerto`) y devuelve el informe en texto UTF-8. Utiliza autenticación HTTP Basic con el servicio del CDU1 y solo permite el rol administrador. Responde `400` ante fechas incorrectas o un periodo invertido, `401` sin credenciales, `403` si el usuario no es administrador, `404` ante una ruta inexistente, `405` ante un método no permitido, `503` si un servidor de origen no está disponible y `500` ante un error interno.

| Dato | Servidor de origen | Operación |
|---|---|---|
| Rol del usuario | Roles (CDU10, 8091) | `GET /roles/usuarios?usuario=` |
| Estadísticas de pruebas | Estadísticas (CDU19, 8098) | `GET /estadisticas/globales` |
| Ocupación, cancelaciones y esperas | Informes operativos (CDU20, 8097) | `GET /informes-operativos/globales/ocupacion`, `/cancelaciones` y `/esperas` |
| Actividad y accesos denegados | Auditoría (CDU11, 8087) | `GET /seguridad/logs` |

#### Ampliación de iteraciones anteriores

Para reunir información global se ampliaron módulos ya integrados, sin cambiar sus operaciones originales. La decisión está registrada en `DECISIONS.md`, sección «Iteración 21».

| Iteración | Ampliación |
|---|---|
| Iteración 2 (CDU2) | Método `listarTodas()` y ruta `GET /solicitudes/globales`. |
| Iteración 7 (CDU7) | Ruta `GET /realizaciones/globales`. |
| Iteración 15 (CDU15) | Consulta de lectura de la lista de espera para el administrador. |
| Iteración 19 (CDU19) | Estadísticas médicas globales: `GET /estadisticas/globales`. |
| Iteración 20 (CDU20) | Rutas `/globales/ocupacion`, `/globales/cancelaciones` y `/globales/esperas`. |

### Aplicación Cliente

👤 **Realizado por:** Celia Barba.

- **Paquete:** `com.sescam.radiodiagnostico.cliente.estadisticasglobales`.

| Clase | Función |
|---|---|
| `EstadisticasGlobalesHttpClient` | Envía la petición con las credenciales (HTTP Basic) y el periodo, y devuelve el código y el texto de la respuesta. |
| `ValidacionesEstadisticasGlobales` | Comprueba que el usuario y la contraseña no estén vacíos, el formato de las fechas y que el periodo no esté invertido. |
| `EstadisticasGlobalesGUI` | Pantalla «SESCAM - Estadísticas globales» con usuario, contraseña, fecha desde y fecha hasta, y los botones «Generar informe» y «Limpiar». |

### Integración

El cliente y el servidor se integran en `develop` mediante la [PR #123](https://github.com/SheilaCS/ISO2-2026-C201/pull/123).

Para ejecutarla: arrancar los servidores de roles (8091), auditoría (8087), solicitudes (8083), citas (8080), agendas (8081), realización (8086), lista de espera (8089), estadísticas (8098) e informes operativos (8097), después `EstadisticasGlobalesHttpServer` (método `main`, puerto 8099) y por último `EstadisticasGlobalesGUI`. Usuario: `admin.demo` / `demo`.

---

## Pruebas

👤 **Código de pruebas:** Celia.

Las pruebas JUnit se han ejecutado desde la raíz del proyecto mediante:

```bash
mvn clean verify
```

La ejecución confirma estos resultados (`mvn clean verify`, 7/12/2026):

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `ReporteGlobalTest` | 6 | 0 | 0 | 0 |
| `EstadisticasGlobalesServiceImplTest` | 21 | 0 | 0 | 0 |
| `EstadisticasGlobalesServiceImplPairwiseTest` | 5 | 0 | 0 | 0 |
| `FuentesEstadisticasGlobalesHttpTest` | 34 | 0 | 0 | 0 |
| `EstadisticasGlobalesHttpServerTest` | 20 | 0 | 0 | 0 |
| `ValidacionesEstadisticasGlobalesTest` | 20 | 0 | 0 | 0 |
| `EstadisticasGlobalesHttpClientTest` | 12 | 0 | 0 | 0 |
| `EstadisticasGlobalesGUITest` | 13 | 0 | 0 | 0 |
| **Total** | **131** | **0** | **0** | **0** |

### Clases de equivalencia y valores límite

Para elegir los valores de prueba se divide el **dominio de entrada** de cada parámetro en conjuntos disjuntos, llamados **clases de equivalencia**, y se asume que el programa se comporta igual para cualquier valor de la misma clase. Cada clase viene condicionada por las reglas de negocio del caso de uso. También se incluye `this`, el estado del sistema, cuando influye en el resultado aunque no sea un parámetro.

Después se seleccionan los **valores límite** de cada clase, con la variante ligera: el valor que está en el extremo de la clase y el valor adyacente de la clase vecina (por ejemplo, el día anterior a la fecha inicial del periodo). Por último se añaden valores por **conjetura de errores**, es decir, valores con los que se intuye que el sistema podría fallar (textos vacíos, formatos incorrectos, caracteres extraños, etc.).

En las tablas, *(v. límite)* indica un valor límite y *(conjetura)* un valor propuesto por conjetura de errores; los demás valores representan su clase.

| Parámetro | Clases de equivalencia | Valores seleccionados |
|---|---|---|
| `autorizacion` (usuario y contraseña) | Credenciales presentes<br>Ausentes, vacías o en blanco | `admin.demo` / `demo`<br>`null` *(conjetura)*<br>`""` *(v. límite)*<br>`"   "` *(conjetura)* |
| Rol del usuario | `ADMINISTRADOR`<br>Otro rol | `admin.demo`<br>`paciente.demo`<br>`medico.demo`<br>`administrativo.demo` |
| `desde` y `hasta` (cada una) | Fecha AAAA-MM-DD que existe<br>Nula o vacía<br>Otro formato o fecha inexistente | `2026-12-01`, `2028-02-29` *(v. límite, bisiesto)*<br>`null`, `""` *(v. límite)*<br>`01/12/2026` *(conjetura)*<br>`2026-02-30` *(conjetura)*<br>`2026-13-01` *(conjetura)* |
| Periodo (`desde`, `hasta`) | `desde` anterior a `hasta`<br>`desde` igual a `hasta`<br>`desde` posterior a `hasta` | `2026-12-01` y `2026-12-10`<br>`2026-12-05` y `2026-12-05` *(v. límite)*<br>`2026-12-10` y `2026-12-01`<br>`2026-12-05` y `2026-12-04` *(v. límite)* |
| `this` (servidores de origen) | Todos disponibles<br>Alguno no disponible o con respuesta incorrecta | Los cinco módulos responden<br>Error de conexión *(conjetura)*<br>Código distinto de `200`<br>Cuerpo con formato incorrecto *(conjetura)* |
| `this` (citas) | Citas registradas<br>Sin citas | 10 citas, 2 canceladas<br>0 citas *(v. límite)*, 1 cita cancelada y total 1 *(v. límite)* |
| `this` (auditoría) | Registros dentro del periodo<br>Registros fuera del periodo<br>Sin registros | Fecha = `desde` *(v. límite)*, fecha = `hasta` *(v. límite)*<br>Día anterior a `desde` *(v. límite)*, día posterior a `hasta` *(v. límite)*<br>Lista vacía; registro con fecha incorrecta *(conjetura)* |
| `this` (accesos denegados) | Registro que acaba en «Acceso DENEGADO»<br>Otro registro | Con y sin la marca de acceso denegado |
| `this` (esperas) | Solicitudes pendientes<br>Sin pendientes | 3 pendientes<br>0 pendientes *(v. límite)* |

### Combinación de los valores de prueba: pairwise

Una vez elegidos los valores de cada parámetro, hay que combinarlos en casos de prueba. Probar todas las combinaciones (producto cartesiano) es inviable porque crece muy deprisa, y el criterio *each use* (cada valor en al menos un caso) es muy débil, porque nunca prueba valores de distintos parámetros juntos. Hemos elegido **pairwise (todos los pares)**: los casos se construyen de modo que cada par de valores de dos parámetros cualesquiera aparece al menos una vez. La mayoría de los fallos que dependen de la combinación de datos se deben a la interacción de solo dos parámetros, de modo que se detectan con un conjunto de casos mucho más pequeño. Así se busca el equilibrio entre mantenibilidad y capacidad de detección (*minimax*).

Aplicamos dos reglas:

- Se combinan por pairwise únicamente los valores **válidos**, incluidos los valores límite válidos.
- Cada valor **no válido** se prueba **por separado**, con el resto de valores válidos, para que un error no enmascare a otro. El servicio comprueba primero las credenciales, después el rol y por último las fechas, y solo informa del primer error que encuentra.

Para la operación `generarReporte`, el producto cartesiano de los cuatro parámetros de estado con dos valores cada uno sería de **16 casos**; con este criterio bastan **5 casos** pairwise, a los que se añaden **8 casos** de entrada no válida (tabla siguiente), que se prueban uno cada vez.

**Casos con valores válidos (pairwise)**

| Nº | Periodo | Citas | Auditoría | Esperas | Resultado esperado |
|---|---|---|---|---|---|
| 1 | Varios días | Con citas | Con registros del periodo | Con pendientes | Informe generado con todos los datos |
| 2 | Varios días | Sin citas | Sin registros | Sin pendientes | Informe generado; porcentaje de cancelaciones 0 |
| 3 | Un solo día *(v. límite)* | Con citas | Sin registros | Sin pendientes | Informe generado; actividades 0 |
| 4 | Un solo día *(v. límite)* | Sin citas | Con registros del periodo | Sin pendientes | Informe generado; actividades y accesos denegados contados |
| 5 | Un solo día *(v. límite)* | Sin citas | Sin registros | Con pendientes | Informe generado con las esperas |

**Casos con un valor no válido (se prueba uno cada vez)**

| Nº | Dato no válido | Resto de datos | Resultado esperado |
|---|---|---|---|
| 6 | **Credenciales `null` o vacías** | Periodo válido, usuario administrador | Rechazada (no autenticado) |
| 7 | **Rol `PACIENTE`** | Credenciales y periodo válidos | Rechazada (no es administrador) |
| 8 | **Rol `MEDICO`** | Credenciales y periodo válidos | Rechazada (no es administrador) |
| 9 | **Rol `ADMINISTRATIVO`** | Credenciales y periodo válidos | Rechazada (no es administrador) |
| 10 | **`desde` nula** | Administrador, `hasta` válida | Rechazada (faltan fechas) |
| 11 | **`hasta` nula** | Administrador, `desde` válida | Rechazada (faltan fechas) |
| 12 | **`desde` > `hasta`** (`2026-12-05` y `2026-12-04`) | Administrador | Rechazada (periodo invertido) |
| 13 | **Fuente de datos no disponible** | Administrador y periodo válido | Rechazada (error de dependencia) |

### Diseño de casos de prueba

Casos diseñados con clases de equivalencia, valores límite y conjetura de errores. Los casos pairwise se relacionan con los numerados en la tabla anterior.

**Servidor — `ReporteGlobalTest`**

| Nº | Técnica | Caso | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Informe con todos los datos | Cada dato se conserva |
| 2 | Clase válida | Citas canceladas 2 de 10 | Porcentaje de cancelaciones 20 % |
| 3 | Valor límite | 0 citas | Porcentaje de cancelaciones 0 % (sin dividir por cero) |
| 4 | Valor límite | Todas las citas canceladas | Porcentaje de cancelaciones 100 % |
| 5 | Conjetura de errores | Informe con todos los valores a cero | Se crea correctamente |

**Servidor — `EstadisticasGlobalesServiceImplPairwiseTest`**

| Nº | Técnica | Caso | Resultado esperado |
|---:|---|---|---|
| 1 | Pairwise | Varios días, con citas, con auditoría del periodo y con pendientes | Informe con todos los datos |
| 2 | Pairwise | Varios días, sin citas, sin auditoría y sin pendientes | Informe generado; cancelaciones 0 % |
| 3 | Pairwise + límite | Un solo día, con citas, sin auditoría ni pendientes | Informe generado; actividades 0 |
| 4 | Pairwise + límite | Un solo día, sin citas, con auditoría y sin pendientes | Actividades y accesos denegados contados |
| 5 | Pairwise + límite | Un solo día, sin citas ni auditoría, con pendientes | Informe con las esperas |

**Servidor — `EstadisticasGlobalesServiceImplTest`**

| Nº | Técnica | Operación y datos | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Generar el informe con datos correctos | Informe generado |
| 2 | Clase no válida | Credenciales nulas | Rechazada |
| 3 | Valor límite | Credenciales vacías | Rechazada |
| 4 | Conjetura de errores | Credenciales en blanco | Rechazada |
| 5 | Clase no válida | Usuario sin permiso | Rechazada; no se consulta ninguna fuente |
| 6 | Clase no válida | Rol paciente, médico o administrativo (tres pruebas) | Rechazada en cada caso |
| 7 | Clase no válida | `desde` nula | Rechazada |
| 8 | Clase no válida | `hasta` nula | Rechazada |
| 9 | Valor límite | `desde` un día posterior a `hasta` | Rechazada |
| 10 | Valor límite | `desde` igual a `hasta` | Informe generado |
| 11 | Valor límite | Registro de auditoría en las fechas `desde` y `hasta` | Se cuentan |
| 12 | Valor límite | Registro el día anterior a `desde` y el posterior a `hasta` | No se cuentan |
| 13 | Clase válida | Registros fuera del periodo y auditoría vacía | No se cuentan; actividades 0 |
| 14 | Clase válida | Registros «Acceso DENEGADO» | Se cuentan como accesos denegados |
| 15 | Conjetura de errores | Registro incompleto o con fecha incorrecta | Rechazada (error de la fuente) |
| 16 | Conjetura de errores | Una fuente falla | Rechazada (error de dependencia) |

**Servidor — `FuentesEstadisticasGlobalesHttpTest`**

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Rol del usuario | Clase válida / no válida | Administrador; otro rol; usuario sin rol; credenciales no válidas | Verdadero o falso; error si no responde |
| Estadísticas médicas | Clase válida / no válida | Respuesta correcta; código de error; cuerpo incorrecto | Datos leídos, o error de dependencia |
| Ocupación | Clase válida / no válida | Respuesta correcta; código de error; cuerpo incorrecto | Datos leídos, o error de dependencia |
| Cancelaciones | Clase válida / no válida | Respuesta correcta; código de error; cuerpo incorrecto | Datos leídos, o error de dependencia |
| Esperas | Clase válida / no válida | Respuesta correcta; código de error; cuerpo incorrecto | Datos leídos, o error de dependencia |
| Auditoría | Clase válida / no válida | Lista con registros; lista vacía; código de error | Registros leídos, lista vacía, o error |
| Cabeceras | Clase válida | Todas las peticiones reenvían las credenciales del administrador | Cabecera `Authorization` enviada |
| Conexión | Conjetura de errores | Servidor de origen no disponible o sin responder | Error de dependencia |

**Servidor HTTP — `EstadisticasGlobalesHttpServerTest`**

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Comprobación | Clase válida | `GET /estadisticas-globales` | Mensaje de servidor funcionando |
| Generar informe | Clase válida | Administrador y periodo válido | `200` con el informe en texto |
| Autenticación | Clase no válida | Sin cabecera `Authorization`; cabecera vacía | `401` y `WWW-Authenticate` |
| Autorización | Clase no válida | Usuario que no es administrador | `403` |
| Fechas | Clase no válida / conjetura | Sin fechas; formato incorrecto; fecha inexistente; periodo invertido | `400` |
| Dependencias | Conjetura de errores | Una fuente no disponible | `503` |
| Rutas y métodos | Conjetura de errores | Ruta inexistente; método distinto de GET | `404` o `405` |
| Errores internos | Conjetura de errores | Servicio simulado que lanza un error inesperado | `500` |
| Formato | Clase válida | Informe con las cuatro secciones y codificación UTF-8 | Texto completo y legible |
| Arranque | Clase válida | Constructor, método `main` y parada del servidor | Servidor creado, iniciado y detenido |

**Cliente — `ValidacionesEstadisticasGlobalesTest`**

| Nº | Técnica | Dato | Resultado esperado |
|---:|---|---|---|
| 1 | Clase válida | Texto `admin.demo` | Válido |
| 2 | Clase no válida | Texto vacío o solo espacios | Rechazado |
| 3 | Dato nulo | Texto `null` | Rechazado sin excepción |
| 4 | Clase válida | Fecha `2026-12-01` | Válida |
| 5 | Valor límite | Fecha `2028-02-29` (bisiesto) | Válida |
| 6 | Clase no válida | Fecha `2026-02-30` | Rechazada |
| 7 | Clase no válida | Fecha `01/12/2026` | Rechazada |
| 8 | Clase no válida | Fecha vacía o nula | Rechazada sin excepción |
| 9 | Clase válida | Periodo con `desde` anterior a `hasta` | Válido |
| 10 | Valor límite | Periodo con `desde` igual a `hasta` | Válido |
| 11 | Valor límite | Periodo con `desde` un día posterior a `hasta` | Rechazado |
| 12 | Conjetura de errores | Periodo con una de las dos fechas no válida | Rechazado |

**Cliente — `EstadisticasGlobalesHttpClientTest`**

| Nº | Técnica | Caso | Resultado esperado |
|---:|---|---|---|
| A1 | Clase válida | Generar el informe | Petición `GET` a `/estadisticas-globales/reporte` con `desde` y `hasta` |
| A2 | Clase válida | Credenciales | Cabecera `Authorization: Basic` con usuario y contraseña codificados |
| A3 | Clase válida | Respuesta `200` | Código y texto del informe |
| A4 | Clase no válida | Respuesta `401`, `403`, `400` o `503` | Código y mensaje del servidor |
| A5 | Conjetura de errores | Usuario o contraseña con caracteres especiales | Se codifican correctamente |
| A6 | Conjetura de errores | Servidor no disponible | Se lanza la excepción de comunicación |
| A7 | Clase válida | Constructor sin parámetros | Cliente creado con la URL por defecto (puerto 8099) |

**Cliente — `EstadisticasGlobalesGUITest`**

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Ventana | Clase válida | Creación, campos y dos botones | Ventana correcta |
| Datos incorrectos | Clase no válida | Usuario o contraseña vacíos; fechas vacías, con formato incorrecto o periodo invertido | Mensaje de error sin llamar al servidor |
| Generar informe | Clase válida | Respuesta `200` | Informe en el área de texto y estado «Informe generado correctamente» |
| Errores del servidor | Clase no válida | Respuesta `401`, `403`, `400` o `503` | Mensaje de error del servidor |
| Conexión | Conjetura de errores | Servidor no disponible | Mensaje «No se ha podido conectar con el servidor» |
| Estado de los botones | Conjetura de errores | Durante la consulta y después de ella | Botones desactivados y reactivados al terminar |
| Limpiar | Clase válida | Pulsar «Limpiar» | Campos y resultado vacíos |
| Contraseña | Conjetura de errores | Tras la consulta | El campo de contraseña se vacía de memoria |
| Arranque | Clase válida | Constructor normal y método `main` | Ventana iniciada |

### Resultados JUnit

Pruebas superadas, sin fallos, errores ni omisiones.

<img width="598" height="184" alt="Captura de pantalla 2026-12-07 a las 23 30 58" src="https://github.com/user-attachments/assets/5e943d7b-02d0-48ee-ac11-36d0be1a1476" />


### Pruebas de acceso no autorizado

Esta actividad evalúa **RNF-SEG-02** y **RNF-SEG-04** (confidencialidad): solo el administrador puede generar el informe global.

| Usuario | Rol | Acción | Esperado | Obtenido |
|---|---|---|---|---|
| `admin.demo` | `ADMINISTRADOR` | Generar el informe | Permitido | `200` |
| `medico.demo` | `MEDICO` | Generar el informe | `403` | `403` |
| `paciente.demo` | `PACIENTE` | Generar el informe | `403` | `403` |
| `administrativo.demo` | `ADMINISTRATIVO` | Generar el informe | `403` | `403` |
| Credenciales ausentes | — | Generar el informe | `401` | `401` |
**Prueba unitaria:** `EstadisticasGlobalesHttpServerTest` y `EstadisticasGlobalesServiceImplTest`.

**Comprobación manual:** desde la pantalla, con el usuario `medico.demo`, «Generar informe» muestra el error 403 de acceso denegado.
<img width="872" height="435" alt="Captura de pantalla 2026-12-07 a las 23 18 17" src="https://github.com/user-attachments/assets/d710d9c6-3166-4620-990a-70cc5eee0800" />


### Comprobaciones manuales

Con los servidores de roles, auditoría, solicitudes, citas, agendas, realización, lista de espera, estadísticas, informes operativos y estadísticas globales arrancados, se genera el informe con `admin.demo` y un periodo válido, y la pantalla muestra las secciones del informe: estadísticas de pruebas, de citas, ocupación de agendas y tiempos de espera actuales, junto con la actividad registrada. También se comprueba el aviso de periodo no válido, sin consultar al servidor.

<img width="871" height="637" alt="Captura de pantalla 2026-12-07 a las 23 27 05" src="https://github.com/user-attachments/assets/61054185-d0fd-4bb8-b1b9-14e0c3ab8bf4" />


### Construcción y verificación

`mvn clean verify` (7/12/2026): **BUILD SUCCESS**. Servidor: 1404 pruebas, sin fallos. Cliente: 952 pruebas, sin fallos. De ellas, 131 son del CDU21. Los controles de cobertura de JaCoCo se cumplen en los dos módulos.

**Revisión independiente:** [PR #123](https://github.com/SheilaCS/ISO2-2026-C201/pull/123), revisada y aprobada por Sheila e integrada en `develop` el 7/12/2026.

---

## Resumen

| Fase | Responsable | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Sheila y Celia | Realizado | Reglas y análisis textual. |
| Análisis | Sheila y Celia | Realizado | Clases de análisis del servidor y del cliente. |
| Diseño | Sheila y Celia | Realizado | Clases y secuencias de diseño. |
| Implementación del servidor | Celia | Realizada | Incluye las ampliaciones de los CDU2, CDU7, CDU15, CDU19 y CDU20. Integrada mediante la PR #123. |
| Pruebas del servidor | Celia | Realizado | 86 pruebas: 6, 21, 5, 34 y 20 por clase. Clases de equivalencia, valores límite y pairwise. |
| Implementación y pruebas del cliente | Celia | Realizado | 45 pruebas: 20, 12 y 13 por clase. |
| Pruebas de acceso no autorizado | Sheila | Realizado | RNF-SEG-02 y RNF-SEG-04. Resultados `200`, `403`, `403`, `403` y `401`. |
| Revisión e integración | Sheila | Realizado | PR #123, integrada el 7/12/2026. |

**⏱️ Horas previstas:** esfuerzo total de 21 horas, terminando en 11 horas totales de disciplinas. **💰 Coste previsto:** 525€. **📅 Duración prevista:** 4 días.  
**⏱️ Horas reales:** 10 horas. **📅 Duración real:** 04.Dic - 7. Dic


**Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).