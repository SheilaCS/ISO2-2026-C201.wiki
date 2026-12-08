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


# Iteración 12

## Módulo servidor

<img width="943" height="328" alt="Captura de pantalla 2026-12-07 a las 23 58 47" src="https://github.com/user-attachments/assets/e579d9a2-3611-4cba-b0a6-ec572bd556bd" />


## Módulo cliente

<img width="936" height="226" alt="Captura de pantalla 2026-12-07 a las 23 57 05" src="https://github.com/user-attachments/assets/1676bbc9-6eb6-48ac-9d31-3f6441b4f75a" />


# Iteración 15

## Módulo servidor

<img width="943" height="298" alt="Captura de pantalla 2026-12-07 a las 23 59 04" src="https://github.com/user-attachments/assets/77474d91-221b-4b81-814f-d0efc05bdfef" />



## Módulo cliente

<img width="939" height="281" alt="Captura de pantalla 2026-12-07 a las 23 58 00" src="https://github.com/user-attachments/assets/8657e920-8e32-4cc0-819b-f7c7a6461d1b" />


# Iteración 18

## Módulo servidor
La cobertura del paquete `com.sescam.radiodiagnostico.encuestas`, que contiene la gestión de incidencias y encuestas de satisfacción, es del 97 % de instrucciones y del 100 % de ramas (0 de 76 sin cubrir). Quedan sin cubrir 4 líneas de 128 y 1 método de 19.

El único elemento sin cubrir es el método `main()` de `GestionEncuestasHttpServer`, que solo crea el servidor con el puerto configurado, lo arranca y escribe un mensaje. La lógica del caso de uso (`GestionEncuestasServiceImpl`, `ProveedorEncuestasHttp` y los controladores de las peticiones HTTP) está cubierta al 100 %.

<img width="996" height="250" alt="Captura de pantalla 2026-12-07 a las 23 50 08" src="https://github.com/user-attachments/assets/3e754177-678e-4582-9640-13a10b43215e" />

## Módulo cliente
La cobertura del paquete `com.sescam.radiodiagnostico.cliente.encuestas`, que incluye la pantalla `GestionEncuestasGUI`, el cliente HTTP `EncuestasHttpClient` y las validaciones `ValidacionesEncuestas`, es del 100 % de instrucciones (0 de 575 sin cubrir) y del 100 % de ramas (0 de 32). Todas las líneas (77) y todos los métodos del paquete están cubiertos por las pruebas automatizadas.

<img width="992" height="221" alt="Captura de pantalla 2026-12-07 a las 23 48 13" src="https://github.com/user-attachments/assets/c8929674-a4fe-492b-901c-8a4bf28ebbbe" />

# Iteración 21

## Módulo servidor
La cobertura del paquete `com.sescam.radiodiagnostico.estadisticasglobales` es del 100 % de instrucciones (0 de 1.112 sin cubrir) y del 98 % de ramas (1 de 88 sin cubrir). Las 297 líneas del paquete están cubiertas.

`FuentesEstadisticasGlobalesHttp`, `EstadisticasGlobalesServiceImpl` y `ReporteGlobal` alcanzan el 100 % de instrucciones y de ramas. `EstadisticasGlobalesHttpServer` tiene el 100 % de instrucciones y el 96 % de ramas, y la rama restante corresponde a una combinación defensiva de la comunicación HTTP que no forma parte de ningún flujo funcional del caso de uso. El 98 % supera con holgura el mínimo del 75 % exigido por el proyecto.

<img width="993" height="282" alt="Captura de pantalla 2026-12-07 a las 23 49 34" src="https://github.com/user-attachments/assets/72fae9e4-4c9e-4c78-8437-a242bba88e40" />


## Módulo cliente

La cobertura del paquete `com.sescam.radiodiagnostico.cliente.estadisticasglobales`, que incluye la pantalla `EstadisticasGlobalesGUI`, el cliente HTTP y las validaciones, es del 95 % de instrucciones (32 de 702 sin cubrir) y del 100 % de ramas (0 de 22). Se cubren 154 de las 166 líneas.

`EstadisticasGlobalesHttpClient` alcanza el 100 %. `EstadisticasGlobalesGUI` tiene el 96 % de instrucciones y `ValidacionesEstadisticasGlobales` el 93 %, ambos con el 100 % de ramas, de modo que todas las decisiones de la lógica han sido ejercitadas por las pruebas. Las líneas sin cubrir pertenecen sobre todo a código de arranque y de presentación de la interfaz: el método `main()` y el cuadro de diálogo de error (`JOptionPane`), que no se abre en las pruebas para que no bloquee la integración continua, además del constructor por defecto de la clase de validaciones, que solo contiene métodos estáticos. Los mensajes de error se comprueban en las pruebas a través del estado de la pantalla.

<img width="990" height="230" alt="Captura de pantalla 2026-12-07 a las 23 48 40" src="https://github.com/user-attachments/assets/ad3054f5-b417-400b-bd97-24eb9038d806" />
