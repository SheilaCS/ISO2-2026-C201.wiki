# 📘 Manual de usuario

> Versión completa en PDF (con todas las pantallas y los datos de entrada): [Manual de usuario (PDF)](https://github.com/SheilaCS/ISO2-2026-C201/blob/develop/manual-usuario.pdf). El código fuente del documento está en [`manual-usuario`](https://github.com/SheilaCS/ISO2-2026-C201/tree/develop/manual-usuario).

Esta página resume cómo arrancar el sistema, con qué usuarios entrar y qué datos introducir para probarlo. El sistema es cliente-servidor: cada caso de uso tiene un **servidor HTTP** y una **pantalla** Swing. Los datos se guardan en memoria y **se pierden al parar un servidor**.

## ℹ️ Índice

1. [Requisitos y arranque](#-requisitos-y-arranque)
2. [Usuarios, roles y cómo iniciar sesión](#-usuarios-roles-y-cómo-iniciar-sesión)
3. [Servidores y puertos](#-servidores-y-puertos)
4. [Datos de demostración de la lista de espera](#-datos-de-demostración-de-la-lista-de-espera)
5. [Recorrido guiado de prueba](#-recorrido-guiado-de-prueba)
6. [Pantallas y datos de entrada](#-pantallas-y-datos-de-entrada)
7. [Problemas frecuentes](#-problemas-frecuentes)

## 🚀 Requisitos y arranque

Se necesita Java 17 y Maven. Desde la raíz del repositorio:

```
mvn clean verify
```

Arrancar un servidor (ejemplo: citas):

```
java -cp servidor/target/classes:comun/target/classes \
  com.sescam.radiodiagnostico.citas.GestionCitasHttpServer
```

Arrancar una pantalla (ejemplo: citas). En Windows el separador del classpath es `;`:

```
java -cp cliente/target/classes:comun/target/classes \
  com.sescam.radiodiagnostico.cliente.citas.GestionCitasGUI
```

El puerto de cada servidor se puede cambiar con una propiedad, por ejemplo `-Dcitas.puerto=9080`.

Para usar la ventana de inicio de sesión (CDU1) hay que arrancar antes su servidor:

```
java -cp servidor/target/classes:comun/target/classes \
  com.sescam.radiodiagnostico.autenticacion.AutenticacionHttpHandler
```

```
java -cp cliente/target/classes:comun/target/classes \
  com.sescam.radiodiagnostico.cliente.autenticacion.LoginGUI
```

## 👥 Usuarios, roles y cómo iniciar sesión

### Cómo iniciar sesión

El sistema no tiene un inicio de sesión global: **cada pantalla tiene sus propios campos Usuario y Contraseña**, que se envían al servidor con cada operación. Para entrar hay que escribir en esos dos campos uno de los pares de la tabla y pulsar el botón de la operación que se quiera hacer.

Los usuarios y la contraseña no se crean ni se piden en ningún sitio: están predefinidos en el servicio de autenticación de demostración del proyecto (CDU1). Se escriben tal cual, en minúsculas y sin espacios.

| Campo Usuario | Campo Contraseña | Rol | Qué puede hacer |
|---|---|---|---|
| `paciente.demo` | `demo` | Paciente | Mis citas (solo las suyas), su historial, notificaciones, encuestas e incidencias, sus seguimientos |
| `medico.demo` | `demo` | Médico | Solicitar pruebas, registrar realizaciones, informes, historial, estadísticas y estado de solicitudes. En citas y agendas solo consulta |
| `administrativo.demo` | `demo` | Administrativo | Pacientes, citas, agendas, lista de espera e informes operativos |
| `admin.demo` | `demo` | Administrador | Roles y permisos, parámetros, auditoría e integraciones |

Con otro usuario, otra contraseña o con mayúsculas, el servidor responde **401**. Si el usuario es válido pero su rol no tiene permiso para esa pantalla, responde **403**.

La ventana *SESCAM - Inicio de sesión* (CDU1) envía las credenciales por HTTP al servidor de autenticación (puerto 8101, que se puede cambiar con `-Dautenticacion.puerto`) y sirve para comprobarlas: con datos correctos muestra «Acceso correcto: medico.demo (MEDICO)» y con datos incorrectos, «Usuario o contraseña incorrectos.». Si el servidor no está arrancado, también muestra este último mensaje. No abre las demás pantallas: para usarlas se escriben las mismas credenciales en sus propios campos.

### Control de acceso de citas, agendas y Mis citas

Los servidores de **citas (CDU3)**, **agendas (CDU6)** y **Mis citas (CDU9)** exigen autenticación ([PR #120](https://github.com/SheilaCS/ISO2-2026-C201/pull/120)):

- Citas y agendas: el administrativo tiene acceso completo, el médico solo consulta y el resto de roles recibe 403.
- Mis citas: el paciente solo opera sobre el paciente vinculado a su usuario (para `paciente.demo`, el paciente **1**). Con otro ID recibe 403.
- Las credenciales ausentes o incorrectas devuelven 401.

## 🔌 Servidores y puertos

| CDU | Caso de uso | Puerto |
|---|---|---|
| CDU1 | Inicio de sesión | 8101 |
| CDU2 | Solicitud de pruebas | 8083 |
| CDU3 | Gestión de citas | 8080 |
| CDU4 | Gestión de pacientes | 8092 |
| CDU5 | Parámetros | 8084 |
| CDU6 | Gestión de agendas | 8081 |
| CDU7 | Realización de pruebas | 8086 |
| CDU8 | Informes e imágenes | 8085 |
| CDU9 | Mis citas | 8082 |
| CDU10 | Roles y permisos | 8091 |
| CDU11 | Auditoría | 8087 |
| CDU12 | Historial de pruebas | 8088 |
| CDU13 | Notificaciones | 8094 |
| CDU14 | Estado de solicitudes y agendas | 8093 |
| CDU15 | Lista de espera y huecos | 8089 |
| CDU16 | Seguimientos periódicos | 8095 |
| CDU17 | Seguimiento del paciente | 8096 |
| CDU18 | Incidencias y encuestas | 8090 |
| CDU19 | Estadísticas del médico | 8098 |
| CDU20 | Informes operativos | 8097 |
| CDU22 | Integraciones | 8100 |

Algunos servidores consultan a otros: lista de espera y realización necesitan citas (8080); historial necesita citas y realización (8086); estado de solicitudes necesita citas, agendas, solicitudes y realización; informes operativos necesita citas, agendas y lista de espera; estadísticas necesita citas, solicitudes y realización; seguimientos necesita solicitudes; encuestas necesita Mis citas y realización. Las llamadas entre servidores usan una cuenta de servicio (por defecto `administrativo.demo`, configurable con `-Dservicio.usuario` y `-Dservicio.clave`).

## 🧪 Datos de demostración de la lista de espera

La lista de espera arranca vacía. Para cargar datos de ejemplo ([PR #119](https://github.com/SheilaCS/ISO2-2026-C201/pull/119)):

```
java -Dlistaespera.demo=true -cp servidor/target/classes:comun/target/classes \
  com.sescam.radiodiagnostico.listasespera.GestionListaEsperaHttpServer
```

Se cargan cuatro solicitudes y cuatro huecos. Las que se añadan después se muestran junto a ellas.

| Solicitud | Paciente | Prueba | Prioridad |
|---|---|---|---|
| 101 | 1 | Radiografía de tórax | ORDINARIO |
| 102 | 2 | Ecografía abdominal | PREFERENTE |
| 103 | 3 | Resonancia de rodilla | URGENTE |
| 104 | 4 | TAC craneal | URGENTE |

| Médico | Fecha | Horario |
|---|---|---|
| 1 | hoy + 1 día | 09:00–09:30 |
| 1 | hoy + 1 día | 09:30–10:00 |
| 2 | hoy + 2 días | 11:00–11:30 |
| 2 | hoy + 3 días | 12:00–12:30 |

## 🧭 Recorrido guiado de prueba

Usa solo los servidores 8080, 8081, 8082 y 8089. Las fechas deben ser futuras (por ejemplo, mañana).

1. Arranca citas, agendas, Mis citas y lista de espera (con `-Dlistaespera.demo=true`).
2. **Agendas** (`administrativo.demo` / `demo`): ID médico `1`, ID horario `1`, fecha de mañana, inicio `09:00`, fin `09:30`. *Crear horario* y después *Consultar agenda*.
3. **Citas** (`administrativo.demo` / `demo`): ID de solicitud `1`, ID de paciente `1`, fecha de mañana, hora `10:00`. *Asignar cita*. Después *Consultar* con el ID `1` (la primera cita asignada).
4. **Mis citas** (`paciente.demo` / `demo`): ID paciente `1`, *Consultar mis citas* muestra la cita. Con el ID paciente `2` el servidor responde 403.
5. **Lista de espera** (`administrativo.demo` / `demo`): *Actualizar lista* muestra las cuatro solicitudes y *Consultar huecos* los cuatro huecos. *Proponer asignación* sugiere uno y *Asignar hueco* crea la cita.
6. Control de acceso: en *Citas* entra con `paciente.demo` (403) y con una contraseña incorrecta (401).

## 🖥️ Pantallas y datos de entrada

Todas las pantallas tienen los campos **Usuario** y **Contraseña**.

| CDU | Pantalla | Usuario | Campos | Botones |
|---|---|---|---|---|
| CDU1 | Inicio de sesión | cualquiera de la tabla (requiere el servidor 8101) | Usuario, contraseña | Iniciar sesión |
| CDU2 | Solicitud de pruebas | `medico.demo` | ID paciente, tipo de prueba, indicación clínica, justificación, prioridad (`ORDINARIO`, `PREFERENTE`, `URGENTE`), ID solicitud | Crear Solicitud, Consultar Solicitud |
| CDU3 | Gestión de citas | `administrativo.demo` | ID de cita, ID de solicitud, ID de paciente, fecha (AAAA-MM-DD, futura), hora (HH:MM) | Asignar cita, Reprogramar, Cancelar, Consultar |
| CDU4 | Gestión de pacientes | `administrativo.demo` | ID interno, CIP (obligatorio, único, inmutable), nombre, apellidos, fecha de nacimiento | Alta paciente, Consultar por CIP, Modificar, Dar de baja, Nuevo/Limpiar |
| CDU5 | Parámetros | `admin.demo` (guardar) | Categoría, clave, valor | Guardar, Consultar, Listar categoría |
| CDU6 | Gestión de agendas | `administrativo.demo` | ID médico, ID horario, fecha, hora inicio y hora fin | Crear horario, Consultar agenda, Modificar horario, Eliminar horario |
| CDU7 | Realización de pruebas | `medico.demo` | ID cita, ID solicitud, fecha de realización, observaciones, incidencia (opcional) | Registrar realización, Consultar por cita, Listar todas |
| CDU8 | Informes e imágenes | `medico.demo` | ID paciente, ID prueba realizada, tipo de prueba, informe, imágenes (separadas por comas), ID informe | Crear Informe, Consultar Informe, Informes del Paciente |
| CDU9 | Mis citas | `paciente.demo` | ID paciente (el 1), ID cita, motivo del cambio | Consultar mis citas, Confirmar cita, Solicitar cambio, Cancelar cita |
| CDU10 | Roles y permisos | `admin.demo` | Usuario, nuevo rol, rol y permiso | Consultar rol, Cambiar rol, Listar usuarios, Ver permisos, Conceder permiso, Retirar permiso |
| CDU11 | Auditoría | `admin.demo` (consultar) | Acción a registrar, detalles | Registrar acción, Ver auditoría |
| CDU12 | Historial de pruebas | `medico.demo` o `paciente.demo` (el suyo) | ID paciente | Consultar historial |
| CDU13 | Notificaciones | `paciente.demo` o `medico.demo` | — | Actualizar, Marcar como leída |
| CDU14 | Estado de solicitudes y agendas | `medico.demo` | ID solicitud, ID médico | Consultar estado, Consultar agenda |
| CDU15 | Lista de espera y huecos | `administrativo.demo` | Nueva prioridad, fecha (opcional) | Actualizar lista, Cambiar prioridad, Retirar de la lista, Consultar huecos, Proponer asignación, Asignar hueco |
| CDU16 | Seguimientos periódicos | `medico.demo` | ID paciente, tipo de prueba, indicación clínica, prioridad, primera revisión, meses entre revisiones, número de revisiones, ID seguimiento | — |
| CDU17 | Mis seguimientos | `paciente.demo` | ID seguimiento (opcional) | Ver mis seguimientos, Ver seguimiento |
| CDU18 | Incidencias y encuestas | `paciente.demo` | ID de cita (suya), descripción de incidencia, puntuación (1–5), comentario | Comunicar incidencia, Enviar encuesta |
| CDU19 | Estadísticas del médico | `medico.demo` | Desde y hasta (opcionales) | Consultar |
| CDU20 | Informes operativos | `administrativo.demo` | Desde, hasta, ID médicos (separados por comas) | Ocupación de agendas, Tiempos de espera, Cancelaciones, Informe completo |
| CDU22 | Integraciones | `admin.demo` | Sistema (`HCE`, `ADMISION`), dirección HTTP/HTTPS, activa, estado | Listar, Consultar, Guardar, Aplicar estado, Comprobar disponibilidad, Ver auditoría, Limpiar |

## 🛠️ Problemas frecuentes

| Síntoma | Causa y solución |
|---|---|
| Error de conexión o servidor no disponible | El servidor de esa pantalla no está arrancado o usa otro puerto. Arráncalo o revisa la propiedad `*.puerto` |
| 401 | Usuario o contraseña incorrectos. Todas las contraseñas son `demo` |
| En el inicio de sesión sale «Usuario o contraseña incorrectos.» con datos correctos | El servidor de autenticación (8101) no está arrancado. Arráncalo |
| 403 en citas o agendas | El rol no es administrativo (o médico para consultar). Entra con `administrativo.demo` |
| 403 en Mis citas | El ID de paciente no es el vinculado al usuario. Con `paciente.demo` usa el 1 |
| La lista de espera está vacía | Se arrancó sin `-Dlistaespera.demo=true` o se reinició el servidor |
| 503 o dependencia no disponible | Falta arrancar un servidor del que depende el caso de uso |
| Fecha rechazada | Las citas exigen fecha y hora futuras (AAAA-MM-DD y HH:MM) |