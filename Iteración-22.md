# 🔁 Iteración 22

## 📌 ¿Qué se ha realizado en la iteración 22?

El requisito funcional RF20 se aborda mediante el caso de uso **CDU22 – Configurar integraciones**, asignado al trío formado por Juan Manuel Ferrero, Mateo Bretaño y Tomás Rodríguez. La implementación y las pruebas recogidas en esta página las ha realizado Mateo.

RF20: configurar integraciones con SSO, HCE, admisión y RIS/PACS. Actor: administrador. Forma parte de la fase de Construcción.

Hemos implementado la configuración de los cuatro sistemas, su consulta y modificación, la activación y desactivación de las configuraciones y una comprobación de disponibilidad HTTP.

El servidor expone `IIntegracionesService`, implementada por `IntegracionesServiceImpl`, y atiende las peticiones mediante `IntegracionesHttpServer`. El cliente es una ventana Swing (`IntegracionesGUI`) que utiliza `IntegracionesHttpClient`.

Dependencias: reutilizamos la autenticación del CDU1, la gestión de roles y permisos del CDU10 y el servicio de auditoría del CDU11.

**Alcance implementado:** configuración de endpoints y comprobación de su respuesta HTTP. No se implementa el intercambio funcional con los sistemas corporativos ni se sustituye la autenticación local por SSO. El trabajo teórico también contempla esta sustitución en CDU22, por lo que queda pendiente conciliar ese punto con el alcance acordado antes de declarar RF20 completamente cerrado.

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

<img width="1697" height="692" alt="image" src="https://github.com/user-attachments/assets/56d4790b-122c-4a21-ab0d-2ae62fc0b591" />

## Análisis

👤 **Responsable:** Mateo.

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor

<img width="850" height="336" alt="image" src="https://github.com/user-attachments/assets/fe5636e5-aad7-4cd1-832a-04ae4c8de1bd" />

#### Aplicación Cliente

<img width="555" height="167" alt="image" src="https://github.com/user-attachments/assets/181c071f-0cf5-4da7-abad-22c453939019" />

## Diseño

👤 **Responsable:** Mateo.

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor

<img width="1262" height="577" alt="image" src="https://github.com/user-attachments/assets/a92236d6-6df3-48fb-a581-493d28cdb9de" />

#### Aplicación Cliente

<img width="1441" height="702" alt="image" src="https://github.com/user-attachments/assets/1d64297d-5eaa-4b9b-9eb2-1108cbd7ae43" />

### Vista dinámica – Diagrama de secuencia de diseño

#### Aplicación Servidor

<img width="966" height="731" alt="image" src="https://github.com/user-attachments/assets/6c5f4a12-ac2f-44c0-9582-2519ae8fd11f" />

#### Aplicación Cliente

<img width="1052" height="762" alt="image" src="https://github.com/user-attachments/assets/f9c1ccdc-db43-48d8-a9bf-a66963d24c05" />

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

Tras la revisión de la PR #109, hemos añadido `IIntegracionesService` y renombrado la implementación a `IntegracionesServiceImpl`. El servidor depende de la interfaz, siguiendo la estructura del resto de módulos. Este cambio no modifica las reglas de negocio.

#### Clases auxiliares

| Clase | Descripción |
|---|---|
| `SistemaExterno` | Identifica SSO, HCE, ADMISION y RIS_PACS. |
| `ConfiguracionIntegracion` | Representa una configuración inmutable y valida sus datos. |
| `ComprobadorConexionHttp` | Realiza una petición HEAD al endpoint configurado. |
| `ComprobadorConexionHttp.Resultado` | Recoge disponibilidad, código HTTP y mensaje. |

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

- **PR de la implementación inicial:** [#109](https://github.com/SheilaCS/ISO2-2026-C201/pull/109).
- **PR de corrección de la interfaz:** [Insertar enlace de la nueva PR].

La revisión de la implementación inicial ha dado lugar a la separación entre `IIntegracionesService` e `IntegracionesServiceImpl`. Los tests se han adaptado y la verificación completa vuelve a terminar correctamente.

La aprobación y la integración de cada cambio se acreditan mediante el historial de sus PR.

Para ejecutar la aplicación se inicia primero el método `main` de `IntegracionesHttpServer` y después el de `IntegracionesGUI`.

El usuario de demostración autorizado es `admin.demo`, con contraseña `demo`.

**Limitaciones conocidas:**

- Las configuraciones y la auditoría se almacenan en memoria y se pierden al reiniciar.
- Los datos no se comparten automáticamente con los demás procesos.
- Activar una configuración no activa una integración funcional en otros módulos.
- La autenticación sigue utilizando el servicio local del CDU1.
- No se han implementado operaciones corporativas SSO, HCE, admisión, DICOM, HL7 o FHIR.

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

Estos casos verifican el almacenamiento de configuraciones; no establecen conexiones con servicios externos.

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

<img width="1210" height="342" alt="image" src="https://github.com/user-attachments/assets/7700061b-0c78-441c-9eb5-1b00c7b354e3" />

#### Aplicación Cliente

<img width="1095" height="291" alt="image" src="https://github.com/user-attachments/assets/b750abae-23a4-43bc-ad6a-93fff4f2c62e" />

### Cobertura con JaCoCo

Las siguientes cifras corresponden a las capturas obtenidas antes de separar la interfaz y renombrar la implementación.

#### Aplicación Servidor

| Métrica | Resultado |
|---|---:|
| Líneas cubiertas | 234/260 |
| Cobertura de líneas | 90 % |
| Cobertura de ramas | 90 % |

<img width="1431" height="377" alt="image" src="https://github.com/user-attachments/assets/b96bdbc3-b56f-42bb-84af-35cab2475e0a" />

#### Aplicación Cliente

| Métrica | Resultado |
|---|---:|
| Líneas cubiertas | 329/373 |
| Cobertura de líneas | 88,2 % |
| Cobertura de ramas | 78 % |

<img width="1552" height="350" alt="image" src="https://github.com/user-attachments/assets/3444c888-8cea-4638-8c67-fe3f48571f6b" />

La verificación completa posterior al cambio de interfaz ha terminado correctamente. Las cifras de cobertura se actualizarán junto con sus capturas cuando se incorpore el informe de esa ejecución.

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

<img width="427" height="271" alt="image" src="https://github.com/user-attachments/assets/6817fcab-61fc-47f9-a26f-d1cab4ad2ae8" />

### Construcción y verificación

La construcción completa se ha comprobado mediante `mvn clean verify`, con resultado `BUILD SUCCESS`.

La verificación se ha repetido después de adaptar el servidor y los tests a `IIntegracionesService` e `IntegracionesServiceImpl`.

<img width="757" height="267" alt="image" src="https://github.com/user-attachments/assets/c12d874c-b2af-40f9-b73f-6ec13f2b87ce" />

### Revisión independiente

La implementación inicial se ha revisado en la PR #109. A partir de esa revisión hemos separado el contrato del servicio y su implementación.

El estado de revisión, los checks y la integración de la corrección se consultan en su correspondiente PR.

### Uso de IA

Hemos utilizado IA como apoyo para generar las clases, los tests y la documentación.

Mateo ha incorporado el código y las correcciones, ejecutado las pruebas de servidor y cliente y comprobado la construcción completa y los informes JaCoCo.

---

## 📊 Resumen de la Iteración 22

| Fase | Responsable | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Mateo | Documentado para el alcance implementado | Configuración y disponibilidad HTTP |
| Análisis | Mateo | Pendiente | Diagramas del servidor y del cliente |
| Diseño | Mateo | Pendiente | Clases y secuencias |
| Implementación de configuración | Mateo | Hecho | Servidor HTTP y cliente Swing |
| Separación de interfaz e implementación | Mateo | Hecho y verificado en local | Corrección derivada de la revisión |
| Pruebas | Mateo | Hecho | 134 ejecuciones: 80 servidor y 54 cliente |
| Acceso no autorizado | Mateo | Hecho | Credenciales, roles y permisos |
| Integración de la corrección | Según PR | Por confirmar | Consultar historial y checks |
| Alcance completo de RF20 | Equipo | Pendiente de concretar | Conciliar la configuración implementada con la previsión de SSO del trabajo teórico |

⏱️ **Horas previstas — planificación base:** 29 h.  
💰 **Coste previsto:** 725 € (29 h × 25 €/h).  
📅 **Duración prevista:** 5 días laborables.  
**Horas reales:** por registrar.  
**Coste real:** por calcular a partir de las horas registradas.  
**Duración real:** por registrar al cerrar la iteración.

**Inicio real:** por registrar.  
**Fin real:** pendiente de cierre.  
**Versión de los módulos:** por confirmar según el orden de integración.  
**Release prevista en la planificación base:** v1.2.0.

Planificación completa: [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).