## Iteración 1
### Módulo servidor

La cobertura del paquete `com.sescam.radiodiagnostico.autenticacion`, que contiene el servicio de inicio de sesión (`AutenticacionServiceImpl`, `Rol` y `Sesion`), es del 100 % de instrucciones, del 100 % de líneas (16/16) y del 100 % de ramas (8/8).

Las 14 pruebas de `AutenticacionServiceImplTest` recorren credenciales correctas, claves y usuarios no válidos, valores límite, datos nulos y la conservación de la clave recibida.

<img width="1083" height="205" alt="image" src="https://github.com/user-attachments/assets/03aaa463-2825-4bd2-80cc-7a106bc24363" />

### Módulo cliente

La cobertura del paquete `com.sescam.radiodiagnostico.cliente.autenticacion`, que incluye la pantalla `LoginGUI` y el adaptador `ServicioAutenticacionServidor`, es del 100 % de instrucciones, del 100 % de líneas (55/55) y del 100 % de ramas (6/6).

`LoginGUI` pasó del 0 % al 100 % con las 8 pruebas de `LoginGUITest` ([PR #50](https://github.com/SheilaCS/ISO2-2026-C201/pull/50)), que usan un servicio de autenticación falso.

<img width="1180" height="205" alt="image" src="https://github.com/user-attachments/assets/febb2869-811a-4374-ac7b-6c3c419bdc88" />

## Iteración 2
### Módulo Cliente.

Se ha alcanzado una cobertura muy elevada, con un 98% de instrucciones ejecutadas y un 93% de cobertura de ramas, lo que indica que prácticamente toda la lógica implementada ha sido validada mediante pruebas automatizadas. Las clases SolicitudGUI, ValidacionesSolicitudes, SolicitudHttpClient y SolicitudHttpClient.Respuesta presentan coberturas individuales superiores al 94% en la mayoría de los casos, quedando únicamente algunas ramas excepcionales o situaciones poco frecuentes sin ejecutar. Estos resultados reflejan una alta fiabilidad del código cliente y una validación exhaustiva de los principales casos de uso relacionados con la creación, validación y envío de solicitudes.

<img width="1362" height="232" alt="image" src="https://github.com/user-attachments/assets/e3b56dc9-5451-471d-adb8-e02768b1c651" />

### Módulo Servidor.

Se ha conseguido una cobertura global del 88% tanto en instrucciones como en ramas, lo que supone una cobertura elevada para los servicios de negocio y procesamiento de peticiones HTTP. Las clases SolicitudServiceImpl, SolicitudHttpHandler, Solicitud y Prioridad han sido ampliamente verificadas mediante pruebas unitarias y de integración. Destaca especialmente la cobertura completa de las clases de dominio Solicitud y Prioridad (100%), mientras que la mayor parte de las líneas no cubiertas se concentran en rutas excepcionales y escenarios menos frecuentes del manejador HTTP. En conjunto, los resultados demuestran que la funcionalidad principal del servidor ha sido validada correctamente y que el comportamiento esperado del sistema queda garantizado por las pruebas implementadas.

<img width="1300" height="252" alt="image" src="https://github.com/user-attachments/assets/509518c7-b4d1-48b6-b1ff-f316e8d0866b" />

## Iteración 3
### Módulo servidor

<img width="1098" height="200" alt="Captura de pantalla 2026-11-23 a las 19 28 02" src="https://github.com/user-attachments/assets/9e77ac65-62ae-48a1-a8f5-36cd848d1580" />

### Módulo cliente
<img width="1184" height="233" alt="Captura de pantalla 2026-11-23 a las 19 26 35" src="https://github.com/user-attachments/assets/6dbdca48-aaa8-45ad-bcbb-1caaa9695bde" />

## Iteración 4

### Módulo servidor
Se ha alcanzado un 97 % de cobertura de instrucciones y un 100 % de cobertura de ramas en el paquete `com.sescam.radiodiagnostico.pacientes`. Las 61 pruebas de `PacientesServiceImplTest` y `GestionPacientesHttpServerTest` comprueban el alta, la consulta, la modificación y la baja de pacientes, el rechazo de CIP duplicados, de datos obligatorios incorrectos y de operaciones sobre pacientes inactivos, los errores de cada operación HTTP y el rechazo de credenciales inválidas y de roles no autorizados.

<img width="100%" alt="Cobertura JaCoCo del servidor de pacientes" src="https://github.com/user-attachments/assets/8594118e-54ed-4fb5-b63e-496b678321b3" />

### Módulo cliente
La cobertura del paquete `com.sescam.radiodiagnostico.cliente.pacientes` es del 97 % de instrucciones y del 83,55 % de ramas. Las 21 pruebas de `ValidacionesPacientesTest`, `PacientesHttpClientTest` y `GestionPacientesGUITest` comprueban las validaciones de la pantalla, las peticiones al servidor con sus respuestas de error y el funcionamiento de la ventana, incluida la carga de pacientes en la tabla.

<img width="100%" alt="Cobertura JaCoCo del cliente de pacientes" src="https://github.com/user-attachments/assets/c9b98036-5552-41fc-a4fb-52b1df0c2231" />

## Iteración 5
### Módulo del servidor
Se ha obtenido una cobertura global del 85% de instrucciones y 85% de ramas, garantizando una validación adecuada de la lógica de negocio y del tratamiento de peticiones relacionadas con la gestión de parámetros. Las clases ParametroServiceImpl y CategoriaParametro presentan una cobertura completa del 100% de instrucciones, mientras que ParametroHttpHandler alcanza un 82% de cobertura de instrucciones y un 81% de cobertura de ramas, concentrando la mayor parte de los casos no cubiertos debido a rutas excepcionales y situaciones menos frecuentes. En conjunto, los resultados demuestran que la funcionalidad principal del módulo ha sido verificada satisfactoriamente mediante pruebas automatizadas, proporcionando un nivel de confianza elevado en el correcto funcionamiento del sistema.

<img width="1303" height="227" alt="image" src="https://github.com/user-attachments/assets/00eb7098-0dc2-4a98-bf75-d650fe44b9a0" />

### Módulo Cliente.
Se ha alcanzado una cobertura global del 97% de instrucciones ejecutadas y un 91% de cobertura de ramas, lo que evidencia una validación muy completa de la funcionalidad implementada. Las clases ParametroGUI, ParametrosHttpClient, ValidacionesParametros y ParametrosHttpClient.Respuesta presentan coberturas elevadas, destacando especialmente ValidacionesParametros, que alcanza el 100% tanto en instrucciones como en ramas. Los resultados indican que los principales flujos de gestión, validación y comunicación con el servidor han sido comprobados mediante pruebas automatizadas, quedando únicamente algunos escenarios excepcionales sin cubrir.

<img width="1376" height="245" alt="image" src="https://github.com/user-attachments/assets/b013fc20-513c-402d-a789-b0f9472b069d" />

# Iteración 6

## Módulo servidor
<img width="1149" height="170" alt="Captura de pantalla 2026-11-23 a las 19 30 01" src="https://github.com/user-attachments/assets/c2d6423c-c2f7-4b90-a8d6-2ebfa416064b" />

## Módulo cliente
<img width="1052" height="173" alt="Captura de pantalla 2026-11-23 a las 19 31 20" src="https://github.com/user-attachments/assets/92c8a655-3a70-455e-8eec-9b3e12bf1d57" />

# Iteración 7

## Módulo servidor
La cobertura del paquete `com.sescam.radiodiagnostico.realizacion` es del 89 % de instrucciones y del 79 % de ramas. Las 14 pruebas de `RealizacionServiceImplTest`, `RealizacionHttpServerTest` y `ProveedorRealizacionHttpTest` comprueban el registro de la realización de una prueba, con y sin incidencia, el rechazo de datos incorrectos, de citas inexistentes y de registros duplicados, la consulta al servidor de citas y las respuestas del servidor HTTP, incluido el acceso sin sesión (401) o con un rol distinto de médico (403).

<img width="100%" alt="Cobertura JaCoCo del servidor de realización" src="https://github.com/user-attachments/assets/08e6f989-0330-447f-9ae8-a097c5294a83" />

## Módulo cliente
La cobertura del paquete `com.sescam.radiodiagnostico.cliente.realizacion` es del 91 % de instrucciones y del 90 % de ramas. Las 6 pruebas de `ValidacionesRealizacionTest`, `RealizacionHttpClientTest` y `RealizacionGUITest` comprueban las validaciones de la pantalla, las peticiones HTTP y el comportamiento de la ventana.

<img width="100%" alt="Cobertura JaCoCo del cliente de realización" src="https://github.com/user-attachments/assets/a2c5f1c6-909c-4121-a93a-93f1aa7bcc0d" />

# Iteración 8
## Módulo Servidor
Se ha alcanzado un 94% de cobertura de instrucciones y un 87% de cobertura de ramas. La clase InformeServiceImpl destaca por presentar una cobertura prácticamente completa, con un 99% de instrucciones y un 95% de ramas cubiertas, lo que evidencia una validación muy intensa de la lógica de negocio. Además, la entidad Informe alcanza una cobertura del 100%, asegurando que su comportamiento ha sido completamente verificado mediante pruebas automatizadas. Los resultados obtenidos ponen de manifiesto que la funcionalidad principal del servidor ha sido probada de forma rigurosa, proporcionando una elevada confianza en la estabilidad, fiabilidad y correcto funcionamiento del sistema de generación y gestión de informes.

<img width="1285" height="205" alt="image" src="https://github.com/user-attachments/assets/5fc2ef9d-a138-4980-968b-1c1097b443fc" />

## Módulo Cliente
Se ha alcanzado un 95% de cobertura de instrucciones y un 97% de cobertura de ramas, lo que demuestra que prácticamente toda la funcionalidad implementada ha sido validada mediante pruebas automatizadas. Destacan especialmente las clases InformesHttpClient y ValidacionesInformes, que alcanzan una cobertura del 100% tanto en instrucciones como en ramas, garantizando una verificación completa de los procesos de comunicación y validación. Asimismo, InformeGUI presenta una cobertura muy elevada, contribuyendo a asegurar el correcto funcionamiento de la interfaz de usuario. En conjunto, estos resultados reflejan un alto nivel de calidad y una verificación muy exhaustiva de los principales casos de uso del módulo cliente.

<img width="1386" height="291" alt="image" src="https://github.com/user-attachments/assets/cd3702ad-c5f9-4d1b-9f1a-609559b1803e" />

# Iteración 9

## Módulo servidor

La cobertura del paquete `com.sescam.radiodiagnostico.miscitas`, que contiene la lógica de consulta y gestión de citas de los pacientes, es del 100 % de instrucciones y del 100 % de ramas.

Todas las líneas, métodos y clases del paquete están cubiertos por las pruebas automatizadas: 154 líneas, 25 métodos y 3 clases, sin elementos pendientes de cubrir.

<img width="940" height="197" alt="Captura de pantalla 2026-12-07 a las 23 58 29" src="https://github.com/user-attachments/assets/a2538f0f-d0e2-4618-8ae6-caa9251e18b6" />

---

## Módulo cliente

La cobertura del paquete `com.sescam.radiodiagnostico.cliente.miscitas`, que incluye la interfaz gráfica, las validaciones y la comunicación HTTP, es del 100 % de instrucciones y del 100 % de ramas.

Todas las líneas, métodos y clases del paquete están cubiertos por las pruebas automatizadas: 138 líneas, 26 métodos y 3 clases, sin elementos pendientes de cubrir.

<img width="941" height="202" alt="Captura de pantalla 2026-12-07 a las 23 55 59" src="https://github.com/user-attachments/assets/d63414b5-f29d-4db6-bde4-46a2ba8c0a10" />

# Iteración 10

## Módulo servidor
Se ha alcanzado un 96 % de cobertura de instrucciones (38 de 1.004 sin cubrir) y un 86 % de cobertura de ramas (13 de 93 sin cubrir) en el paquete `com.sescam.radiodiagnostico.roles`. Las 59 pruebas de `RolesServiceImplTest`, `RolesServiceImplPairwiseTest` y `GestionRolesHttpServerTest` recorren las clases de equivalencia de usuarios, roles y permisos, las combinaciones pairwise de cada operación, las reglas que protegen al administrador (no cambiar su propio rol, conservar al menos un administrador y no perder `GESTIONAR_ROLES`) y el acceso no autorizado de los roles paciente, médico y administrativo.

<img width="1150" height="241" alt="jacoco-it10-servidor-roles" src="https://github.com/user-attachments/assets/3ff1bfb3-c814-4bf3-9dd4-602ae68e70a9" />


## Módulo cliente
Se ha alcanzado un 98 % de cobertura de instrucciones (9 de 820 sin cubrir) y un 95 % de cobertura de ramas (2 de 46 sin cubrir) en el paquete `com.sescam.radiodiagnostico.cliente.roles`. Las 18 pruebas de `ValidacionesRolesTest`, `RolesHttpClientTest` y `GestionRolesGUITest` comprueban las validaciones de la pantalla, las peticiones HTTP con sus errores (401, 403, 404 y 409) y el comportamiento de la ventana, incluido el servidor no disponible.

<img width="1150" height="221" alt="jacoco-it10-cliente-roles" src="https://github.com/user-attachments/assets/7d42f89f-bf34-4142-a7f6-10eeb3154605" />


# Iteración 11
## Módulo Servidor
Se ha alcanzado un 99% de cobertura de instrucciones y un 89% de cobertura de ramas. La clase SeguridadHttpHandler consigue una cobertura completa del 100% de instrucciones, mientras que SeguridadServiceImpl alcanza un destacado 97% de cobertura de instrucciones y un 93% de cobertura de ramas, evidenciando una validación muy completa de la lógica de negocio asociada a la gestión de la seguridad. Los resultados obtenidos demuestran que los mecanismos principales de procesamiento de peticiones, validación y gestión de información han sido sometidos a un proceso de pruebas muy riguroso. En consecuencia, el módulo ofrece un elevado grado de fiabilidad y confianza en su comportamiento dentro del sistema de radiodiagnóstico.

<img width="1291" height="192" alt="image" src="https://github.com/user-attachments/assets/fcef0af8-9fed-40b3-9208-c184daaf5350" />

## Módulo Cliente
Se ha alcanzado un 98% de cobertura de instrucciones y un 95% de cobertura de ramas, lo que refleja una validación extremadamente completa de la funcionalidad implementada. Destacan especialmente las clases SeguridadHttpClient y SeguridadGUI, que presentan niveles de cobertura muy elevados, alcanzando incluso el 100% de cobertura de ramas en los principales flujos evaluados. Estos resultados ponen de manifiesto que los procesos relacionados con la comunicación con el servidor y la gestión de la seguridad desde la interfaz cliente han sido comprobados de forma exhaustiva. En conjunto, el módulo presenta un excelente nivel de calidad y una elevada garantía de correcto funcionamiento gracias a la amplia batería de pruebas automatizadas desarrollada.Se ha alcanzado un 98% de cobertura de instrucciones y un 95% de cobertura de ramas, lo que refleja una validación extremadamente completa de la funcionalidad implementada. Destacan especialmente las clases SeguridadHttpClient y SeguridadGUI, que presentan niveles de cobertura muy elevados, alcanzando incluso el 100% de cobertura de ramas en los principales flujos evaluados. Estos resultados ponen de manifiesto que los procesos relacionados con la comunicación con el servidor y la gestión de la seguridad desde la interfaz cliente han sido comprobados de forma exhaustiva. En conjunto, el módulo presenta un excelente nivel de calidad y una elevada garantía de correcto funcionamiento gracias a la amplia batería de pruebas automatizadas desarrollada.

<img width="1381" height="236" alt="image" src="https://github.com/user-attachments/assets/3f871dd0-f0bb-45c6-ad61-67e341457959" />

# Iteración 12

## Módulo servidor

<img width="943" height="328" alt="Captura de pantalla 2026-12-07 a las 23 58 47" src="https://github.com/user-attachments/assets/e579d9a2-3611-4cba-b0a6-ec572bd556bd" />

## Módulo cliente

<img width="936" height="226" alt="Captura de pantalla 2026-12-07 a las 23 57 05" src="https://github.com/user-attachments/assets/1676bbc9-6eb6-48ac-9d31-3f6441b4f75a" />

# Iteración 13

## Módulo servidor
Se ha alcanzado un 94 % de cobertura de instrucciones y un 89,08 % de cobertura de ramas en el paquete `com.sescam.radiodiagnostico.notificaciones`. Las 29 pruebas de `NotificacionesServiceTest`, `NotificacionesHttpServerTest` e `IntegracionNotificacionesTest` comprueban la generación de avisos de cita, recordatorio, preparación e informe a partir de los demás servidores, la consulta y el marcado como leído de los avisos propios, el comportamiento ante un fallo de origen (503) y el rechazo de credenciales incorrectas y de roles no destinatarios.

<img width="100%" alt="Cobertura JaCoCo del servidor de notificaciones" src="https://github.com/user-attachments/assets/105d61d1-d4c5-4252-803d-82315b5e41de" />

## Módulo cliente
Se ha alcanzado un 96 % de cobertura de instrucciones y un 95,24 % de cobertura de ramas en el paquete `com.sescam.radiodiagnostico.cliente.notificaciones`. Las 17 pruebas de `NotificacionesHttpClientTest` y `NotificacionesGUITest` comprueban la consulta y el marcado de avisos con autenticación, el tratamiento de respuestas vacías o mal formadas y el funcionamiento de la pantalla.

<img width="100%" alt="Cobertura JaCoCo del cliente de notificaciones" src="https://github.com/user-attachments/assets/2dc4616e-bea1-4eac-b048-50ed77018540" />

# Iteración 14
## Módulo Servidor
Se ha conseguido una cobertura global del 98% de instrucciones y un 90% de cobertura de ramas, valores que evidencian una validación muy amplia de la funcionalidad implementada. Destacan especialmente las clases ResultadoEstado, CitaSolicitud, EstadoSolicitud y SolicitudConsultada, que alcanzan una cobertura completa del 100%, así como EstadoSolicitudesHttpServer y EstadoSolicitudesServiceImpl, que presentan niveles de cobertura excepcionalmente altos. Además, FuentesEstadoHttp logra un 97% de cobertura de instrucciones y un 100% de cobertura de ramas, verificando completamente todos los caminos de ejecución evaluables. En conjunto, los resultados obtenidos demuestran que el módulo ha sido sometido a un proceso de pruebas exhaustivo, proporcionando una elevada confianza en la estabilidad, fiabilidad y correcto funcionamiento de los servicios relacionados con la consulta y gestión de estados de solicitudes.

<img width="1335" height="337" alt="image" src="https://github.com/user-attachments/assets/e560098f-a17d-40da-9c61-512cf8aebbec" />

## Módulo Cliente
Se ha alcanzado una cobertura global del 94% de instrucciones y un 92% de cobertura de ramas, lo que demuestra que la gran mayoría de la funcionalidad implementada ha sido verificada mediante pruebas automatizadas. Las clases EstadoSolicitudesHttpClient y ValidacionesEstadoSolicitudes alcanzan el 100% de cobertura tanto en instrucciones como en ramas, garantizando una validación completa de los procesos de comunicación y validación de datos. Asimismo, EstadoSolicitudesGUI presenta una cobertura muy elevada, asegurando que los principales flujos de interacción con el usuario han sido comprobados satisfactoriamente. Estos resultados reflejan un alto nivel de calidad y robustez en el desarrollo del módulo cliente.

<img width="1462" height="237" alt="image" src="https://github.com/user-attachments/assets/c5eb0f34-6e69-4ae8-b877-f38a55fe5245" />

# Iteración 15

## Módulo servidor

<img width="943" height="298" alt="Captura de pantalla 2026-12-07 a las 23 59 04" src="https://github.com/user-attachments/assets/77474d91-221b-4b81-814f-d0efc05bdfef" />

## Módulo cliente

<img width="939" height="281" alt="Captura de pantalla 2026-12-07 a las 23 58 00" src="https://github.com/user-attachments/assets/8657e920-8e32-4cc0-819b-f7c7a6461d1b" />

# Iteración 16

## Módulo servidor
Se ha alcanzado un 97 % de cobertura de instrucciones (32 de 1.471 sin cubrir), un 94 % de cobertura de ramas (7 de 122 sin cubrir) y un 97 % de cobertura de líneas (295 de 304) en el paquete `com.sescam.radiodiagnostico.seguimientos`. La lógica de negocio (`SeguimientosServiceImpl`, `Seguimiento`, `Revision` y `RepositorioSeguimientosEnMemoria`) alcanza el 100 %. Las 121 pruebas combinan clases de equivalencia probadas de una en una, valores límite, pairwise (matrices L9 y L4), acceso no autorizado y una prueba de extremo a extremo con el servidor real de solicitudes del CDU2.

<img width="100%" alt="Cobertura JaCoCo del servidor de seguimientos" src="https://github.com/user-attachments/assets/194d4fed-648e-45cd-bd75-53622fb1e159" />

## Módulo cliente
Se ha alcanzado un 99 % de cobertura de instrucciones (9 de 906 sin cubrir) y un 94 % de cobertura de ramas (3 de 56 sin cubrir) en el paquete `com.sescam.radiodiagnostico.cliente.seguimientos`. Las 37 pruebas de `ValidacionesSeguimientosTest`, `SeguimientosHttpClientTest` y `GestionSeguimientosGUITest` comprueban las validaciones con sus valores límite, la codificación de los datos enviados, los errores 400, 401, 403, 404 y 409, el servidor no disponible y la pantalla contra el servidor real.

<img width="1150" height="241" alt="jacoco-it16-cliente-seguimientos" src="https://github.com/user-attachments/assets/9e79a10c-cf38-4806-91bd-ed6e621d32f4" />

# Iteración 17
## Módulo Servidor
Se ha conseguido una cobertura global del 99% de instrucciones y un 97% de cobertura de ramas, situándose entre los módulos con mejores resultados de cobertura de todo el sistema. La mayoría de las clases alcanzan valores cercanos o iguales al 100%, destacando especialmente ConsultaSeguimientoHttpServer, ProveedorSeguimientosHttp.Borrador, SeguimientoPaciente, ProveedorSeguimientosEnMemoria, RevisionPaciente y las clases de excepciones asociadas, todas ellas con una cobertura prácticamente completa. Además, ProveedorSeguimientosHttp alcanza el 100% de cobertura de ramas, mientras que SeguimientoPacienteServiceImpl presenta un excelente 99% de cobertura de instrucciones. Estos resultados demuestran que la lógica de negocio, los servicios de consulta y los distintos componentes del módulo han sido sometidos a una validación muy rigurosa mediante pruebas automatizadas, proporcionando una elevada confianza en la estabilidad, mantenibilidad y correcto funcionamiento del sistema de seguimiento de pacientes.

<img width="1435" height="372" alt="image" src="https://github.com/user-attachments/assets/ef3afc0e-a4ae-4df9-beda-7a35c533a7f9" />

## Módulo Cliente
Se ha alcanzado un 97% de cobertura de instrucciones y un 95% de cobertura de ramas, lo que evidencia una validación extremadamente completa de la funcionalidad implementada. Destacan especialmente las clases SeguimientoPacienteHttpClient y ValidacionesSeguimientoPaciente, que alcanzan el 100% de cobertura tanto en instrucciones como en ramas, garantizando que los procesos de comunicación con el servidor y validación de datos han sido comprobados exhaustivamente. Asimismo, SeguimientoPacienteGUI presenta una cobertura muy elevada, incluyendo el 100% de cobertura de ramas, lo que demuestra que los principales flujos de interacción disponibles para el usuario han sido correctamente verificados. En conjunto, estos resultados reflejan un alto nivel de calidad, robustez y fiabilidad en el desarrollo del módulo cliente.

<img width="1427" height="227" alt="image" src="https://github.com/user-attachments/assets/1f7522fa-c78b-4a54-87f1-56c372a6c386" />

# Iteración 18

## Módulo servidor
La cobertura del paquete `com.sescam.radiodiagnostico.encuestas`, que contiene la gestión de incidencias y encuestas de satisfacción, es del 97 % de instrucciones y del 100 % de ramas (0 de 76 sin cubrir). Quedan sin cubrir 4 líneas de 128 y 1 método de 19.

El único elemento sin cubrir es el método `main()` de `GestionEncuestasHttpServer`, que solo crea el servidor con el puerto configurado, lo arranca y escribe un mensaje. La lógica del caso de uso (`GestionEncuestasServiceImpl`, `ProveedorEncuestasHttp` y los controladores de las peticiones HTTP) está cubierta al 100 %.

<img width="996" height="250" alt="Captura de pantalla 2026-12-07 a las 23 50 08" src="https://github.com/user-attachments/assets/3e754177-678e-4582-9640-13a10b43215e" />

## Módulo cliente
La cobertura del paquete `com.sescam.radiodiagnostico.cliente.encuestas`, que incluye la pantalla `GestionEncuestasGUI`, el cliente HTTP `EncuestasHttpClient` y las validaciones `ValidacionesEncuestas`, es del 100 % de instrucciones (0 de 575 sin cubrir) y del 100 % de ramas (0 de 32). Todas las líneas (77) y todos los métodos del paquete están cubiertos por las pruebas automatizadas.

<img width="992" height="221" alt="Captura de pantalla 2026-12-07 a las 23 48 13" src="https://github.com/user-attachments/assets/c8929674-a4fe-492b-901c-8a4bf28ebbbe" />

# Iteración 19

## Módulo servidor
Se ha alcanzado un 96,7 % de cobertura de instrucciones y un 92,62 % de cobertura de ramas en el paquete `com.sescam.radiodiagnostico.estadisticas`. Las 46 pruebas de `EstadisticasServiceImplTest`, `FuentesEstadisticasHttpTest` y `EstadisticasHttpServerTest` comprueban el cálculo de las estadísticas del médico por periodo, las combinaciones pairwise de las fechas, la consulta de los servidores de solicitudes, citas y realizaciones, y el acceso no autorizado.

<img width="100%" alt="Cobertura JaCoCo del servidor de estadísticas" src="https://github.com/user-attachments/assets/525fe877-8a24-483b-b9af-dead5388bbc6" />

## Módulo cliente
Se ha alcanzado un 92,4 % de cobertura de instrucciones y un 95,65 % de cobertura de ramas en el paquete `com.sescam.radiodiagnostico.cliente.estadisticas`. Las 37 pruebas de `ValidacionesEstadisticasTest`, `EstadisticasHttpClientTest` y `EstadisticasGUITest` comprueban la validación de las fechas del periodo, las peticiones HTTP con sus errores y el funcionamiento de la pantalla.

<img width="100%" alt="Cobertura JaCoCo del cliente de estadísticas" src="https://github.com/user-attachments/assets/6416f627-5797-4624-bce5-d392e3bb4fe1" />

# Iteración 20
## Módulo Servidor
Se ha alcanzado una cobertura global del 89% de instrucciones y un 80% de cobertura de ramas. Aunque estos porcentajes son ligeramente inferiores a los obtenidos en otros módulos del proyecto, el análisis detallado permite comprobar que la mayoría de las clases de dominio y de lógica de negocio presentan una cobertura excelente, alcanzando en muchos casos el 100% de instrucciones y ramas cubiertas, como ocurre con InformeEsperas, InformeOcupacion, PeriodoInforme, InformeCancelaciones, HorarioAgenda, CitaOperativa y OcupacionMedico.

La principal causa de la reducción de la cobertura global se concentra en la clase InformesOperativosHttpServer, responsable de gestionar las peticiones HTTP externas. En particular, el método handle(HttpExchange) presenta un porcentaje de cobertura inferior debido a la existencia de numerosos caminos de ejecución asociados a escenarios excepcionales, validaciones de parámetros, errores de autenticación, peticiones mal formadas y respuestas ante condiciones poco frecuentes. Muchos de estos casos requieren la simulación detallada de intercambios HTTP complejos, lo que incrementa notablemente el esfuerzo necesario para cubrir todas las combinaciones posibles.

A pesar de ello, la lógica principal de generación de informes ha sido validada con éxito, como demuestra la elevada cobertura obtenida por InformesOperativosServiceImpl (97% de instrucciones) y por las distintas clases que representan los informes operativos. Por tanto, la menor cobertura observada no responde a una falta de pruebas sobre la funcionalidad principal del sistema, sino a la dificultad inherente de cubrir exhaustivamente todos los escenarios excepcionales y rutas alternativas presentes en la capa de comunicación HTTP. En consecuencia, los resultados obtenidos siguen proporcionando un elevado nivel de confianza en la estabilidad y correcto funcionamiento del módulo.

<img width="1357" height="422" alt="image" src="https://github.com/user-attachments/assets/c0499e87-63e4-486b-a06c-6e2233324480" />

## Módulo Cliente
Se ha alcanzado una cobertura global del 90% de instrucciones y un 95% de cobertura de ramas, lo que indica que los principales flujos funcionales han sido validados de manera exhaustiva mediante pruebas automatizadas. Destacan especialmente las clases InformesOperativosHttpClient y ValidacionesInformesOperativos, que consiguen una cobertura del 100% tanto en instrucciones como en ramas, garantizando una verificación completa de las operaciones de comunicación y validación de datos. Además, la clase InformesOperativosGUI presenta una cobertura elevada, asegurando que los casos de uso más relevantes disponibles para el usuario han sido correctamente comprobados. En conjunto, los resultados reflejan una elevada calidad del módulo cliente y una gran confianza en su correcto funcionamiento.

<img width="1436" height="251" alt="image" src="https://github.com/user-attachments/assets/992c1ca1-c497-4e28-86a4-4d00ff978e0c" />

# Iteración 21

## Módulo servidor
La cobertura del paquete `com.sescam.radiodiagnostico.estadisticasglobales` es del 100 % de instrucciones (0 de 1.112 sin cubrir) y del 98 % de ramas (1 de 88 sin cubrir). Las 297 líneas del paquete están cubiertas.

`FuentesEstadisticasGlobalesHttp`, `EstadisticasGlobalesServiceImpl` y `ReporteGlobal` alcanzan el 100 % de instrucciones y de ramas. `EstadisticasGlobalesHttpServer` tiene el 100 % de instrucciones y el 96 % de ramas, y la rama restante corresponde a una combinación defensiva de la comunicación HTTP que no forma parte de ningún flujo funcional del caso de uso. El 98 % supera con holgura el mínimo del 75 % exigido por el proyecto.

<img width="993" height="282" alt="Captura de pantalla 2026-12-07 a las 23 49 34" src="https://github.com/user-attachments/assets/72fae9e4-4c9e-4c78-8437-a242bba88e40" />

## Módulo cliente

La cobertura del paquete `com.sescam.radiodiagnostico.cliente.estadisticasglobales`, que incluye la pantalla `EstadisticasGlobalesGUI`, el cliente HTTP y las validaciones, es del 95 % de instrucciones (32 de 702 sin cubrir) y del 100 % de ramas (0 de 22). Se cubren 154 de las 166 líneas.

`EstadisticasGlobalesHttpClient` alcanza el 100 %. `EstadisticasGlobalesGUI` tiene el 96 % de instrucciones y `ValidacionesEstadisticasGlobales` el 93 %, ambos con el 100 % de ramas, de modo que todas las decisiones de la lógica han sido ejercitadas por las pruebas. Las líneas sin cubrir pertenecen sobre todo a código de arranque y de presentación de la interfaz: el método `main()` y el cuadro de diálogo de error (`JOptionPane`), que no se abre en las pruebas para que no bloquee la integración continua, además del constructor por defecto de la clase de validaciones, que solo contiene métodos estáticos. Los mensajes de error se comprueban en las pruebas a través del estado de la pantalla.

<img width="990" height="230" alt="Captura de pantalla 2026-12-07 a las 23 48 40" src="https://github.com/user-attachments/assets/ad3054f5-b417-400b-bd97-24eb9038d806" />

# Iteración 22

## Módulo servidor
Se ha alcanzado un 90 % de cobertura de líneas (234 de 260) y un 90,1 % de cobertura de ramas (100 de 111) en el paquete `com.sescam.radiodiagnostico.integraciones`. Las 80 pruebas de `IntegracionesServiceTest`, `ComprobadorConexionHttpTest` e `IntegracionesHttpServerTest` comprueban la configuración de las integraciones con los sistemas externos, incluidas las combinaciones pairwise y los límites del puerto, su activación y desactivación, la comprobación de disponibilidad, el registro de los cambios en la auditoría y el rechazo de credenciales y roles no autorizados.

<img width="100%" alt="Cobertura JaCoCo del servidor de integraciones" src="https://github.com/user-attachments/assets/b96bdbc3-b56f-42bb-84af-35cab2475e0a" />

## Módulo cliente
La cobertura del paquete `com.sescam.radiodiagnostico.cliente.integraciones` es del 88,2 % de líneas (329 de 373) y del 78,2 % de ramas (136 de 174). Las 54 pruebas de `IntegracionesHttpClientTest` e `IntegracionesGUITest` comprueban el listado, la consulta, el guardado y el cambio de estado de las integraciones, la comprobación de disponibilidad, la consulta de la auditoría, la traducción de los errores HTTP y el funcionamiento de la pantalla de configuración.

<img width="100%" alt="Cobertura JaCoCo del cliente de integraciones" src="https://github.com/user-attachments/assets/3444c888-8cea-4638-8c67-fe3f48571f6b" />
