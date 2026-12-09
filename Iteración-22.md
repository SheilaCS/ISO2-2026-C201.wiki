# 🔁 Iteración 22

📅 **Inicio previsto:** 05/12 · **Fin previsto:** 09/12 · **Fin real:** 08/12 (con adelanto) · **Versión:** servidor y cliente `1.21.0` · **Release:** [v1.1.0](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.1.0), publicada el 11/12/2026.

> El código se integró el 05/12 mediante la [PR #109](https://github.com/SheilaCS/ISO2-2026-C201/pull/109), y la separación entre interfaz e implementación del servicio se incorporó ese mismo día mediante la [PR #111](https://github.com/SheilaCS/ISO2-2026-C201/pull/111). La documentación se completó el 08/12. Las fechas previstas se han ajustado a la entrega del proyecto (15/12/2026): el plan original situaba esta iteración entre el 18/12 y el 24/12. Está incluida en la release [v1.1.0](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.1.0), publicada el 11/12/2026.

### Horas y costes

⏱️ **Horas previstas:** 29 h.  
💰 **Coste previsto:** 725 € (29 h × 25 €/h).  
📅 **Duración prevista:** 5 días laborables.  
**Horas reales registradas:** 16 h.  
**Coste real registrado:** 400 € (16 h × 25 €/h).  
**Duración real registrada:** 5 días laborables.

## 📌 ¿Qué se ha realizado en la iteración 22?

El requisito funcional RF20 se realiza, dentro del alcance definido para esta entrega, mediante el caso de uso **CDU22 – Configurar integraciones**, asignado al trío formado por Juan Manuel Ferrero, Mateo Bretaño y Tomás Rodríguez. La implementación, las pruebas y los diagramas recogidos en esta página los ha realizado Mateo.

RF20: configurar integraciones con SSO, HCE, admisión y RIS/PACS. Actor: administrador. Forma parte de la fase de Construcción.

Hemos implementado la configuración de los cuatro sistemas, su consulta y modificación, la activación y desactivación de las configuraciones y una comprobación de disponibilidad HTTP.

El servidor expone `IIntegracionesService`, implementada por `IntegracionesServiceImpl`, y atiende las peticiones mediante `IntegracionesHttpServer`. El cliente es una ventana Swing (`IntegracionesGUI`) que utiliza `IntegracionesHttpClient`.

Dependencias: reutilizamos las clases de autenticación del CDU1, la gestión de roles y permisos del CDU10 y el servicio de auditoría del CDU11 mediante instancias locales al proceso de integraciones.

**Alcance:** gestión de la configuración de los sistemas externos, con control de acceso, auditoría y comprobación de disponibilidad HTTP. La conexión funcional con proveedores corporativos queda fuera del alcance seleccionado para esta entrega, según la justificación recogida en esta página.

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#-resumen-de-la-iteración-22)

## Requisitos

👤 **Realizado por:** Mateo.

La configuración permite seleccionar un sistema externo, indicar su dirección y establecer si está activo o inactivo.

Las operaciones disponibles son:

- Guardar o sustituir una configuración.
- Consultar la configuración de un sistema.
- Listar las configuraciones guardadas.
- Activar o desactivar una configuración.
- Comprobar la disponibilidad HTTP de un endpoint activo.
- Consultar la auditoría de las operaciones.

### Análisis textual del caso de uso

<img width="1697" height="692" alt="Análisis textual del CDU22" src="https://github.com/user-attachments/assets/56d4790b-122c-4a21-ab0d-2ae62fc0b591" />

## Análisis

👤 **Realizado por:** Mateo.

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor

<img width="850" height="336" alt="Clases de análisis del servidor" src="https://github.com/user-attachments/assets/fe5636e5-aad7-4cd1-832a-04ae4c8de1bd" />

#### Aplicación Cliente

<img width="555" height="167" alt="Clases de análisis del cliente" src="https://github.com/user-attachments/assets/181c071f-0cf5-4da7-abad-22c453939019" />

## Diseño

👤 **Realizado por:** Mateo.

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor

<img width="1262" height="577" alt="Clases de diseño del servidor" src="https://github.com/user-attachments/assets/a92236d6-6df3-48fb-a581-493d28cdb9de" />

#### Aplicación Cliente

<img width="1441" height="702" alt="Clases de diseño del cliente" src="https://github.com/user-attachments/assets/1d64297d-5eaa-4b9b-9eb2-1108cbd7ae43" />

### Vista dinámica – Diagrama de secuencia de diseño

Los diagramas representan el flujo correcto de guardado de una configuración, desde la pantalla hasta el servicio y el registro de auditoría.

#### Aplicación Servidor

<img width="966" height="731" alt="Secuencia de guardado en el servidor" src="https://github.com/user-attachments/assets/6c5f4a12-ac2f-44c0-9582-2519ae8fd11f" />

#### Aplicación Cliente

<img width="1052" height="762" alt="Secuencia de guardado desde el cliente" src="https://github.com/user-attachments/assets/f9c1ccdc-db43-48d8-a9bf-a66963d24c05" />

---

## Implementación

👤 **Realizado por:** Mateo.

Hemos separado el contrato del servicio, la lógica de configuración, la comprobación de disponibilidad, la comunicación HTTP y la presentación.

### Aplicación Servidor

- **Rama de desarrollo:** `feature/cdu22-integraciones`.
- **Paquete:** `com.sescam.radiodiagnostico.integraciones`.
- **Interfaz:** `IIntegracionesService`.
- **Implementación:** `IntegracionesServiceImpl`.
- **Servidor HTTP:** `IntegracionesHttpServer`.
- **Comprobador:** `ComprobadorConexionHttp`.
- **Clases de datos:** `ConfiguracionIntegracion` y `SistemaExterno`.
- **Puerto predeterminado:** 8100, configurable con `integraciones.puerto`.

El servicio guarda una configuración por sistema en un `EnumMap`. Guardar de nuevo un sistema sustituye su configuración anterior.

La configuración se valida antes de modificar los datos. Si la nueva dirección no es válida, se conserva la configuración anterior.

Los métodos del servicio están sincronizados y el listado devuelve una copia inmutable.

Tras la revisión de la implementación inicial, hemos añadido `IIntegracionesService` y renombrado la implementación a `IntegracionesServiceImpl`. El servidor depende de la interfaz, siguiendo la estructura del resto de módulos. Este cambio no modifica las reglas de negocio.

#### Clases auxiliares

| Clase | Descripción |
|---|---|
| `SistemaExterno` | Identifica SSO, HCE, ADMISION y RIS_PACS |
| `ConfiguracionIntegracion` | Representa una configuración inmutable y valida sus datos |
| `ComprobadorConexionHttp` | Realiza una petición HEAD al endpoint configurado |
| `ComprobadorConexionHttp.Resultado` | Recoge disponibilidad, código HTTP y mensaje |

#### Reglas de negocio

- El sistema externo es obligatorio.
- La dirección debe ser absoluta, utilizar HTTP o HTTPS e incluir un servidor válido.
- No se permiten credenciales en la dirección.
- No se permiten parámetros de consulta ni fragmentos.
- El puerto explícito debe estar entre 1 y 65535.
- Se permite omitir el puerto para utilizar el correspondiente al esquema.
- Se eliminan los espacios exteriores de la dirección.
- Cada sistema tiene como máximo una configuración.
- Solo se puede cambiar el estado de un sistema ya configurado.
- Solo se comprueba la disponibilidad de configuraciones activas.

#### Control de acceso

Reutilizamos la autenticación del CDU1 mediante HTTP Basic.

Las operaciones exigen el rol `ADMINISTRADOR` y el permiso `CONFIGURAR_PARAMETROS`. La consulta de auditoría exige además `CONSULTAR_AUDITORIA`.

Las credenciales incorrectas devuelven 401 y la falta de rol o permisos devuelve 403.

Conceder el permiso de configuración a otro rol no le permite administrar integraciones, porque se comprueba también el rol.

El servidor escucha en `127.0.0.1`. Para un despliegue remoto sería necesario proteger el transporte mediante HTTPS.

#### Auditoría

Registramos las operaciones de guardar configuración, cambiar estado y comprobar disponibilidad.

Los registros incluyen el usuario, la acción, el sistema y el estado o resultado de la comprobación. No registramos contraseñas, cabeceras de autorización ni direcciones.

La auditoría se mantiene en la instancia del servidor de integraciones y se consulta mediante su propia ruta HTTP.

#### Operaciones HTTP

| Operación | Método y ruta | Respuesta correcta |
|---|---|---|
| Listar configuraciones | GET `/integraciones` | 200 con las configuraciones |
| Consultar un sistema | GET `/integraciones?sistema=...` | 200 con la configuración |
| Guardar configuración | POST `/integraciones` | 200 con la configuración guardada |
| Cambiar estado | POST `/integraciones/estado` | 200 con el estado actualizado |
| Comprobar disponibilidad | POST `/integraciones/comprobar` | 200 con el resultado |
| Consultar auditoría | GET `/integraciones/auditoria` | 200 con los registros |

| Código de error | Situación |
|---|---|
| 400 | Datos o formulario incorrectos |
| 401 | Credenciales ausentes o incorrectas |
| 403 | Rol o permisos insuficientes |
| 404 | Ruta inexistente o sistema sin configuración |
| 405 | Método no permitido |
| 409 | Operación incompatible con el estado |
| 413 | Cuerpo superior a 16 384 bytes |
| 415 | Formato distinto del formulario requerido |
| 500 | Error interno no previsto |

#### Comprobación de disponibilidad

La comprobación realiza una petición `HEAD`, sin descargar datos ni reenviar las credenciales del administrador.

No se siguen redirecciones. Se establece un tiempo máximo de conexión y petición de cinco segundos.

| Respuesta externa | Interpretación |
|---|---|
| 200–299 | El endpoint responde correctamente a HEAD |
| 401 o 403 | El endpoint responde, pero exige autorización |
| 405 | No admite HEAD; esta comprobación no confirma su disponibilidad |
| Otros códigos | Comprobación no satisfactoria |
| Fallo de comunicación | Resultado controlado con código 0 |

El código 200 de nuestra operación indica que se ha obtenido un resultado de comprobación. La disponibilidad externa se expresa mediante `disponible`, `codigoHttp` y `mensaje`.

Una respuesta correcta a HEAD no demuestra integración funcional ni compatibilidad con protocolos clínicos.

### Aplicación Cliente

- **Paquete:** `com.sescam.radiodiagnostico.cliente.integraciones`.
- **Pantalla:** `IntegracionesGUI`.
- **Cliente HTTP:** `IntegracionesHttpClient`.

La pantalla contiene los campos de usuario, contraseña, sistema, dirección y estado. Incluye una tabla no editable y los botones Listar, Consultar, Guardar, Aplicar estado, Comprobar disponibilidad, Ver auditoría y Limpiar.

Seleccionar una fila rellena el formulario. El botón Limpiar reinicia los campos y la tabla.

Las peticiones se ejecutan mediante `SwingWorker`. Durante la operación se desactivan los controles y se recuperan al finalizar.

La pantalla limpia el array utilizado y vacía el campo de contraseña. El cliente elimina la referencia a la autorización al finalizar la operación.

El tiempo de espera del cliente es de cinco segundos para las operaciones normales y diez para la comprobación externa, dejando margen para recibir la respuesta del servidor.

### Integración y revisión

La implementación y la corrección del servicio están integradas en `develop`.

| Cambio | PR | Estado |
|---|---|---|
| Implementación inicial de configuración y pruebas | [#109](https://github.com/SheilaCS/ISO2-2026-C201/pull/109) | Integrada |
| Separación entre interfaz e implementación del servicio | [#111](https://github.com/SheilaCS/ISO2-2026-C201/pull/111) | Integrada |

La revisión de la implementación inicial dio lugar a la separación entre `IIntegracionesService` e `IntegracionesServiceImpl`. Adaptamos los tests y repetimos la verificación completa.

La corrección se integró mediante el commit [`199b768`](https://github.com/SheilaCS/ISO2-2026-C201/commit/199b768).

Para ejecutar la aplicación se inicia primero el método `main` de `IntegracionesHttpServer` y después el de `IntegracionesGUI`.

El usuario de demostración autorizado es `admin.demo`, con contraseña `demo`.

### Justificación del alcance

Hemos definido el alcance del CDU22 como la gestión de la configuración de los sistemas externos: SSO, HCE, admisión y RIS/PACS.

La implementación permite guardar y consultar sus direcciones, activar o desactivar las configuraciones, controlar los permisos del administrador, registrar las operaciones y comprobar su disponibilidad HTTP.

Consideramos que la conexión con proveedores corporativos reales y la centralización de los servicios entre procesos exceden las necesidades del alcance seleccionado para este proyecto académico. Por ello, mantenemos la autenticación de demostración y los servicios locales de roles y auditoría.

Esta decisión ajusta la previsión inicial de sustituir la autenticación local por SSO. La funcionalidad entregada comprende la configuración y su comprobación HTTP; no incluye el intercambio funcional con los sistemas corporativos.

La justificación y sus consecuencias se incorporarán también al apartado de la iteración 22 de `DECISIONS.md` para mantener la correspondencia entre la implementación, la wiki y las decisiones del proyecto.

### Limitaciones conocidas

- Las configuraciones y la auditoría se almacenan en memoria y se pierden al reiniciar.
- Los datos no se comparten automáticamente con los demás procesos.
- Los cambios realizados en otras instancias de roles no se propagan automáticamente al servidor de integraciones.
- Activar una configuración no activa una integración funcional en otros módulos.
- La autenticación sigue utilizando el servicio local del CDU1.
- No se implementan operaciones corporativas SSO, HCE, admisión, DICOM, HL7 o FHIR.

---

## Pruebas

👤 **Código de pruebas:** Mateo.

Hemos utilizado JUnit y ejecutado la construcción completa desde la raíz mediante:

```bash
mvn clean verify
```

La ejecución ha terminado con `BUILD SUCCESS`, también después de introducir la interfaz y renombrar la implementación.

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `IntegracionesServiceTest` | 32 | 0 | 0 | 0 |
| `IntegracionesHttpServerTest` | 34 | 0 | 0 | 0 |
| `ComprobadorConexionHttpTest` | 14 | 0 | 0 | 0 |
| `IntegracionesHttpClientTest` | 42 | 0 | 0 | 0 |
| `IntegracionesGUITest` | 12 | 0 | 0 | 0 |
| **Total** | **134** | **0** | **0** | **0** |

### Clases de equivalencia y valores límite

Los casos se seleccionan según las reglas de configuración, el estado del servicio y las restricciones de acceso.

Cada dato no válido se prueba manteniendo válidos los demás.

| Parámetro o estado | Clases de equivalencia | Valores seleccionados |
|---|---|---|
| Sistema | Sistemas admitidos; nulo o no reconocido | `SSO`, `HCE`, `ADMISION`, `RIS_PACS`, `null`, `OTRO` |
| Dirección obligatoria | Presente; nula; vacía; en blanco | Dirección válida, `null`, `""`, `"   "` |
| Esquema | HTTP o HTTPS; otro esquema; sin esquema | `http`, `https`, `ftp`, `no-es-una-url` |
| Servidor de la dirección | Válido; ausente o mal formado | `localhost`, `http:///servicio`, `http://local host/servicio` |
| Puerto explícito | [1, 65535]; 0; superior a 65535 | 1 y 65535: límites válidos; 0 y 65536: adyacentes no válidos |
| Componentes de la dirección | Permitidos; credenciales, consulta o fragmento | URL normal, `usuario:clave@`, `?token=secreto`, `#fragmento` |
| Estado | Activo; inactivo | `true`, `false` |
| Configuración existente | Sin configurar; configurada | Consulta y cambio de estado antes y después de guardar |
| Credenciales | Correctas; incorrectas; ausentes o mal formadas | `admin.demo/demo`, clave `mal`, usuario desconocido, sin cabecera, Basic incorrecto |
| Autorización | Administrador con permisos; otro rol; permiso retirado | Usuarios de demostración y retirada de permisos |
| Respuesta externa | Satisfactoria; redirección; autorización; método no admitido; error | 200, 204, 299, 300, 302, 401, 403, 404, 405, 500, 503 |
| Comunicación externa | Disponible; detenida | Servidor local iniciado o detenido |

Por conjetura de errores también se comprueban parámetros repetidos, formularios mal formados, respuestas incoherentes, caracteres UTF-8 y fallos de comunicación.

### Combinación de los valores de prueba: pairwise

Los factores válidos seleccionados son:

- Sistema: cuatro valores.
- Esquema: HTTP y HTTPS.
- Estado: activo e inactivo.

El producto completo contiene **4 × 2 × 2 = 16 combinaciones**. Utilizamos ocho casos que cubren todos los pares entre estos factores.

| Nº | Sistema | Esquema | Activa | Resultado esperado |
|---|---|---|---|---|
| 1 | SSO | HTTP | Sí | Configuración guardada |
| 2 | SSO | HTTPS | No | Configuración guardada |
| 3 | HCE | HTTP | No | Configuración guardada |
| 4 | HCE | HTTPS | Sí | Configuración guardada |
| 5 | ADMISION | HTTP | Sí | Configuración guardada |
| 6 | ADMISION | HTTPS | No | Configuración guardada |
| 7 | RIS_PACS | HTTP | No | Configuración guardada |
| 8 | RIS_PACS | HTTPS | Sí | Configuración guardada |

**Prueba que implementa los casos:** `IntegracionesServiceTest.guardaCombinacionesPairwise`, parametrizada con ocho ejecuciones.

Cada caso comprueba el sistema, la dirección, el estado y la recuperación de la configuración guardada.

Estos casos verifican el almacenamiento de configuraciones. Las conexiones externas se comprueban por separado mediante servidores locales de prueba.

### Diseño de casos de prueba

#### Servidor — `IntegracionesServiceTest`

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Configuraciones válidas | Pairwise | Ocho combinaciones de sistema, esquema y estado | Configuración guardada y recuperada |
| Datos obligatorios | Clases no válidas | Sistema nulo y dirección ausente | Rechazo sin guardar |
| Dirección | Clases no válidas y conjetura | Esquema, servidor o componentes incorrectos | Rechazo sin guardar |
| Puerto | Valores límite | 1, 65535, 0 y 65536 | Aceptación o rechazo según el rango |
| Actualización | Estado del sistema | Sustitución válida o incorrecta | Sustituye o conserva la configuración anterior |
| Estado | Clases válidas y no válidas | Activar, desactivar y cambiar sin configuración | Cambio correcto o rechazo |
| Almacenamiento | Comprobación adicional | Sistemas independientes y listado inmutable | Sin modificaciones indirectas |

#### Servidor — `IntegracionesHttpServerTest`

| Grupo | Casos | Resultado esperado |
|---|---|---|
| Operaciones | Guardar, consultar, listar y cambiar estado | 200 y datos correctos |
| Autenticación | Credenciales incorrectas, ausentes o Basic mal formado | 401 |
| Autorización | Otros roles o permiso retirado | 403 |
| Rutas y métodos | Ruta inexistente o método incorrecto | 404 o 405 |
| Datos | Formularios incorrectos, duplicados o datos ausentes | 400 sin modificar configuraciones |
| Estado | Sistema inexistente o desactivado | 404 o 409 |
| Formato y tamaño | JSON o cuerpo excesivo | 415 o 413 |
| Auditoría | Cambios y consulta con permisos | Registro correcto sin direcciones ni secretos |

#### Servidor — `ComprobadorConexionHttpTest`

| Grupo | Casos | Resultado esperado |
|---|---|---|
| Respuestas HTTP | Códigos satisfactorios y errores | Interpretación del código y disponibilidad |
| Redirecciones | Respuesta 302 | No sigue la redirección |
| Configuración desactivada | Intento de comprobación | Rechazo sin petición externa |
| Comunicación | Endpoint detenido | Fallo controlado |
| Dato obligatorio | Configuración nula | Rechazo |

Los endpoints externos se simulan mediante servidores HTTP locales de prueba.

#### Cliente — `IntegracionesHttpClientTest`

| Grupo | Casos | Resultado esperado |
|---|---|---|
| Operaciones | Listar, consultar, guardar, cambiar estado, comprobar y auditoría | Método, ruta y datos correctos |
| Codificación | Formularios UTF-8 y caracteres especiales | Conservación de los valores |
| Respuestas | Listado vacío y códigos de error | Resultado o mensaje correspondiente |
| Credenciales | Preparación, limpieza y datos incorrectos | Autorización correcta o rechazo antes de enviar |
| Datos obligatorios | Sistema o dirección ausentes | Rechazo antes de enviar |
| Dirección base | Direcciones válidas e incorrectas | Aceptación o rechazo |
| Comunicación | Servidor detenido | Error controlado |

#### Cliente — `IntegracionesGUITest`

| Grupo | Casos | Resultado esperado |
|---|---|---|
| Ventana | Cuatro sistemas y tabla no editable | Interfaz correcta |
| Validaciones | Credenciales vacías o guardar sin dirección | Aviso sin ejecutar la operación |
| Operaciones | Guardar, consultar y cambiar estado | Datos enviados y resultado correcto |
| Comprobación HTTP | Resultado positivo, negativo o incoherente | Mensaje correspondiente |
| Comunicación | Error del cliente | Mensaje de error y controles recuperados |
| Tabla | Respuesta incorrecta, selección y limpieza | Sin filas parciales y formulario actualizado |
| Contraseña | Finalización de la operación | Campo vacío y credenciales limpiadas |

Las pruebas de pantalla utilizan un cliente falso. La interacción con los componentes se realiza en el hilo de eventos de Swing.

### Resultados JUnit

#### Aplicación Servidor

<img width="1210" height="342" alt="Resultados JUnit: 80 pruebas del servidor superadas" src="https://github.com/user-attachments/assets/7700061b-0c78-441c-9eb5-1b00c7b354e3" />

#### Aplicación Cliente

<img width="1095" height="291" alt="Resultados JUnit: 54 pruebas del cliente superadas" src="https://github.com/user-attachments/assets/b750abae-23a4-43bc-ad6a-93fff4f2c62e" />

### Cobertura con JaCoCo

Las capturas corresponden a la implementación actualizada, con el contrato `IIntegracionesService` y la clase `IntegracionesServiceImpl`.

#### Aplicación Servidor

| Métrica | Resultado |
|---|---:|
| Líneas cubiertas | 234/260 |
| Cobertura de líneas | 90 % |
| Ramas cubiertas | 100/111 |
| Cobertura de ramas | 90,1 % |

<img width="1431" height="377" alt="Cobertura JaCoCo del servidor de integraciones" src="https://github.com/user-attachments/assets/b96bdbc3-b56f-42bb-84af-35cab2475e0a" />

#### Aplicación Cliente

| Métrica | Resultado |
|---|---:|
| Líneas cubiertas | 329/373 |
| Cobertura de líneas | 88,2 % |
| Ramas cubiertas | 136/174 |
| Cobertura de ramas | 78,2 % |

<img width="1552" height="350" alt="Cobertura JaCoCo del cliente de integraciones" src="https://github.com/user-attachments/assets/3444c888-8cea-4638-8c67-fe3f48571f6b" />

La cobertura complementa las comprobaciones de las reglas, las clases de equivalencia, los valores límite y las combinaciones pairwise.

### Pruebas de acceso no autorizado

| Usuario o situación | Resultado esperado | Resultado obtenido |
|---|---|---|
| `admin.demo` con credenciales y permisos correctos | Operación permitida | Permitida |
| `paciente.demo` | 403 | Rechazado |
| `medico.demo` | 403 | Rechazado |
| `administrativo.demo` | 403 | Rechazado |
| Contraseña incorrecta o usuario desconocido | 401 | Rechazado |
| Credenciales ausentes o Basic mal formado | 401 | Rechazado |
| Administrador sin `CONFIGURAR_PARAMETROS` | 403 | Rechazado |
| Médico con `CONFIGURAR_PARAMETROS` | 403 por no ser administrador | Rechazado |
| Administrador sin `CONSULTAR_AUDITORIA` al consultar registros | 403 | Rechazado |

Los intentos de modificación rechazados no guardan configuraciones.

La captura muestra los nueve casos parametrizados de rechazo por usuario y operación. Las comprobaciones adicionales de cabeceras y permisos forman parte de `IntegracionesHttpServerTest`.

<img width="427" height="271" alt="Pruebas de rechazo de acceso: respuestas 401 y 403" src="https://github.com/user-attachments/assets/6817fcab-61fc-47f9-a26f-d1cab4ad2ae8" />

### Construcción y verificación

La construcción completa se ha comprobado mediante `mvn clean verify`, con resultado `BUILD SUCCESS`.

La verificación se ha repetido después de adaptar el servidor y los tests a `IIntegracionesService` e `IntegracionesServiceImpl`.

<img width="757" height="267" alt="Construcción y verificación con Maven: BUILD SUCCESS" src="https://github.com/user-attachments/assets/c12d874c-b2af-40f9-b73f-6ec13f2b87ce" />

### Revisión e integración

La implementación inicial se ha revisado en la [PR #109](https://github.com/SheilaCS/ISO2-2026-C201/pull/109). A partir de esa revisión hemos separado el contrato del servicio y su implementación.

La corrección está integrada mediante la [PR #111](https://github.com/SheilaCS/ISO2-2026-C201/pull/111). Ambas PR están fusionadas en `develop`.

### Uso de IA

Hemos utilizado IA para generar propuestas de las clases, los tests y la documentación, y como apoyo en la preparación de los diagramas.

Mateo ha incorporado el código y las correcciones, elaborado los diagramas, ejecutado las pruebas de servidor y cliente y comprobado la construcción completa y los informes JaCoCo.

---

## 📊 Resumen de la Iteración 22

| Fase | Responsable | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Mateo | Hecho | Operaciones y alcance documentados |
| Análisis | Mateo | Hecho | Análisis textual y clases del servidor y del cliente |
| Diseño | Mateo | Hecho | Clases y secuencias de diseño |
| Implementación | Mateo | Hecho | Configuración, servidor HTTP y pantalla Swing |
| Separación de interfaz e implementación | Mateo | Hecho | Corrección integrada mediante PR #111 |
| Pruebas | Mateo | Hecho | 134 ejecuciones: 80 del servidor y 54 del cliente |
| Acceso no autorizado | Mateo | Hecho | Credenciales, roles y permisos |
| Revisión e integración | Equipo | Hecho | PR #109 y PR #111 integradas |
| Delimitación del alcance | Equipo | Definida | Justificación recogida en la wiki y prevista para su incorporación a DECISIONS.md |

### Planificación y seguimiento

**Inicio previsto — planificación base:** 18/12/2026.  
**Fin previsto — planificación base:** 24/12/2026.  
**Integración inicial:** 05/12/2026.  
**Integración de la corrección:** 05/12/2026.  
**Fin de elaboración de esta documentación:** 08/12/2026.  
**Versión actual del servidor:** `1.18.0-SNAPSHOT`.  
**Versión actual del cliente:** `1.18.0-SNAPSHOT`.  
**Versión del POM padre:** `1.1.0-SNAPSHOT`.  
**Release de destino:** v1.1.0, publicada el 11/12/2026.

La planificación revisada incorpora CDU22 a v1.1.0 y adelanta la iteración a las fechas del 05/12 al 09/12, para que el proyecto esté completo antes de la entrega.

### Horas y costes

⏱️ **Horas previstas:** 29 h.  
💰 **Coste previsto:** 725 € (29 h × 25 €/h).  
📅 **Duración prevista:** 5 días laborables.  
**Horas reales:** 16 h.
**Coste real:** 400 € (16 h x 25 €/h).
**Duración real:** 5 días laborables.

Planificación completa: [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).

**Seguimiento:** [Issue #31 — Entregar Iteración 22 (RF20)](https://github.com/SheilaCS/ISO2-2026-C201/issues/31).
