# Propuesta de requisitos y diseño — Iteración 4

**CDU4 — Gestión de pacientes (RF12)**  
**Estado:** propuesta para revisión del grupo.

El enunciado establece el alta, modificación y baja de pacientes por parte del personal administrativo. Los detalles siguientes son decisiones propuestas para concretar su implementación, siguiendo la arquitectura del trabajo teórico.

## 1. Datos del paciente

| Campo | Regla |
|---|---|
| Identificador interno | Generado por el servidor, único e inmutable. |
| CIP | Obligatorio, único e inmutable. Se guarda como texto para conservar ceros iniciales. |
| Nombre | Obligatorio. |
| Apellidos | Obligatorios. |
| Fecha de nacimiento | Obligatoria; no puede ser posterior al día actual. |
| Activo | Lo gestiona el servidor. Un paciente nuevo comienza activo. |

No incluiremos datos de contacto ni información clínica en esta iteración. Solo utilizaremos datos ficticios.

El CIP identifica al paciente; el identificador interno se utiliza para las operaciones del servicio.

## 2. Reglas y validaciones

### Reglas comunes

- El servidor valida siempre los datos, aunque el cliente también los compruebe.
- Se eliminan los espacios exteriores de CIP, nombre y apellidos.
- El CIP se normaliza a mayúsculas antes de comprobar duplicados y guardarlo.
- No se admiten campos obligatorios nulos, vacíos o compuestos solo por espacios.
- Nombre y apellidos admiten tildes, espacios, guiones y apóstrofos; no se restringen únicamente a letras.
- La fecha se intercambia con formato `AAAA-MM-DD`.
- Una operación rechazada no modifica los datos.

### Alta

- El servidor genera el identificador y establece `activo = true`.
- Se rechaza un CIP ya registrado, aunque pertenezca a un paciente inactivo.
- Registrar un paciente no crea una cuenta de acceso.

### Consulta de apoyo

- Se permite localizar un paciente por CIP.
- Se muestran sus datos y su estado, incluso si está inactivo.
- Si no existe, se informa de ello.

Esta consulta sirve de apoyo al alta, modificación y baja; no constituye un nuevo caso de uso.

### Modificación

- El paciente debe existir y estar activo.
- Se pueden modificar nombre, apellidos y fecha de nacimiento.
- No se pueden modificar el identificador, el CIP ni el estado.
- Se valida el conjunto de datos antes de guardar los cambios.

### Baja

- La baja es lógica: establece `activo = false`.
- Los datos se conservan para mantener las referencias desde otros casos de uso.
- Se rechaza la baja de un paciente inexistente o ya inactivo.
- No se eliminan ni modifican citas, pruebas o informes.
- La reactivación queda fuera del alcance de esta iteración.

## 3. Organización técnica

Se mantienen los módulos Maven `servidor` y `cliente`.

### Servidor

Paquete base: `com.sescam.radiodiagnostico.pacientes`.

- `modelo`: datos del paciente.
- `servicio`: interfaz y reglas de negocio.
- `repositorio`: interfaz de almacenamiento e implementación en memoria.
- `http`: recepción de peticiones y conversión de resultados a respuestas HTTP.

### Cliente

Paquete base: `com.sescam.radiodiagnostico.cliente.pacientes`.

- `vista`: pantalla Swing.
- `servicio`: contrato utilizado por la pantalla.
- `http`: implementación que llama al servidor.
- `modelo`: datos intercambiados con la pantalla.

Las pruebas estarán en `src/test/java`, reproduciendo el paquete de la clase probada.

Se reutilizarán las convenciones y herramientas HTTP existentes en el proyecto. No se añadirá una base de datos ni un framework nuevo para esta iteración.

## 4. Contrato del servicio

El servicio ofrecerá estas operaciones:

- `altaPaciente(datos)`: devuelve el paciente creado.
- `consultarPorCip(cip)`: devuelve el paciente o indica que no existe.
- `modificarPaciente(id, datos)`: devuelve el paciente actualizado.
- `bajaPaciente(id)`: deja al paciente inactivo.

El alta recibe CIP, nombre, apellidos y fecha de nacimiento.

La modificación recibe únicamente nombre, apellidos y fecha de nacimiento.

Las respuestas no deben permitir modificar directamente los objetos guardados en el repositorio.

## 5. Comunicación HTTP

Se propone intercambiar JSON con estas operaciones:

| Método y ruta | Operación | Respuesta correcta |
|---|---|---|
| `POST /pacientes` | Alta | `201 Created`, con el paciente creado. |
| `GET /pacientes?cip=...` | Consulta por CIP | `200 OK`, con el paciente. |
| `PUT /pacientes/{id}` | Modificación de los datos editables | `200 OK`, con el paciente actualizado. |
| `DELETE /pacientes/{id}` | Baja lógica | `204 No Content`. |

### Errores controlados

| Situación | Respuesta |
|---|---|
| Datos o formato de petición inválidos | `400 Bad Request` |
| Usuario no autenticado | `401 Unauthorized` |
| Rol sin permiso | `403 Forbidden` |
| Paciente inexistente | `404 Not Found` |
| CIP duplicado o paciente inactivo para la operación solicitada | `409 Conflict` |
| Error inesperado del servidor | `500 Internal Server Error` |

Los errores devolverán un código identificable y un mensaje comprensible. No se enviarán trazas internas al cliente.

El cliente mostrará los errores de negocio y de conexión sin indicar que una operación rechazada ha tenido éxito.

## 6. Identidad y permisos

- Todas las operaciones de esta iteración quedan reservadas al rol `ADMINISTRATIVO`.
- El servidor comprueba el permiso antes de consultar o modificar pacientes.
- La identidad debe proceder de una sesión validada por el servidor.
- No se acepta como autorización un rol escrito libremente en la petición ni basta con ocultar botones.

Como CU01 utiliza actualmente llamadas locales, acordaremos con sus responsables cómo exponer la autenticación por HTTP y obtener una referencia de sesión validable por el servidor.

Ese cambio se registrará como dependencia y petición de cambio. Mientras se desarrolla, las pruebas aisladas podrán usar una interfaz de validación de sesión con una implementación falsa. La integración no se considerará completada usando únicamente esa simulación.

## 7. Criterios de aceptación

| ID | Caso | Resultado esperado |
|---|---|---|
| CA01 | Alta con datos válidos y CIP nuevo | Se crea un paciente activo con identificador generado por el servidor. |
| CA02 | Alta con CIP registrado, incluso inactivo | Se rechaza sin crear otro paciente. |
| CA03 | Campo obligatorio vacío o fecha futura | Se rechaza sin guardar datos. |
| CA04 | Consulta de CIP existente | Se muestran los datos y el estado. |
| CA05 | Consulta de CIP inexistente | Se informa de que no existe. |
| CA06 | Modificación válida de un paciente activo | Cambian solo nombre, apellidos y fecha de nacimiento. |
| CA07 | Modificación inválida | Se conservan todos los datos anteriores. |
| CA08 | Modificación de paciente inexistente o inactivo | Se rechaza la operación. |
| CA09 | Baja de paciente activo | Queda inactivo y conserva sus datos. |
| CA10 | Baja de paciente inexistente o ya inactivo | Se rechaza la operación. |
| CA11 | Petición sin sesión válida o con otro rol | Se rechaza en el servidor sin consultar ni modificar pacientes. |
| CA12 | Fallo de comunicación | La pantalla informa del problema y no muestra un éxito falso. |

## 8. Pruebas propuestas

Elegiremos casos representativos, evitando tests separados para getters y setters sencillos:

- Alta válida y comprobación del estado inicial.
- CIP duplicado, incluyendo diferencias de mayúsculas y espacios exteriores.
- Datos obligatorios vacíos y fecha futura.
- Fecha de nacimiento igual al día actual como caso límite válido.
- Consulta de paciente existente e inexistente.
- Modificación válida y conservación de identificador y CIP.
- Modificación inválida sin cambios parciales.
- Baja lógica y rechazo de operaciones posteriores no permitidas.
- Acceso sin autenticar y con un rol no autorizado.
- Tratamiento de respuestas y fallos de conexión en el cliente.

Se utilizarán JUnit Jupiter, `@DisplayName` en español y la estructura preparar, ejecutar y comprobar. Quien implemente una parte no escribirá sus pruebas.

## 9. Aprobación y cierre

Esta propuesta debe revisarse entre los integrantes antes de implementar.

Las decisiones aceptadas se registrarán en el issue de CDU4 y en `DECISIONS.md`. Después se elaborarán los diagramas de análisis y diseño.

El cierre requiere cliente y servidor integrados, criterios de aceptación comprobados, `mvn clean verify` correcto, revisión de la pull request y documentación y horas actualizadas.