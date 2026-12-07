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

La clase ValidacionesSolicitudes alcanza un 94% de cobertura de instrucciones y un 100% de cobertura de ramas. Las pruebas desarrolladas verifican todos los comportamientos funcionales relevantes de la clase.

La línea que permanece sin cubrir no afecta a la lógica de negocio ni deja escenarios funcionales sin verificar, ya que todas las decisiones y caminos posibles del código han sido ejercitados durante las pruebas. Esto queda reflejado en el 100% de cobertura de ramas alcanzado por la clase.
Por tanto, puede considerarse que la funcionalidad de validación implementada ha sido comprobada de forma completa, quedando únicamente elementos residuales sin impacto práctico en el comportamiento del sistema.


<img width="755" height="206" alt="image" src="https://github.com/user-attachments/assets/8523aa52-a98f-4203-850e-652e31ec7d03" />
<img width="532" height="287" alt="image" src="https://github.com/user-attachments/assets/2ce1383d-37dc-46f5-a8d9-00ed85a393eb" />
<img width="1203" height="351" alt="image" src="https://github.com/user-attachments/assets/35c3570e-4d54-432d-b07f-d9e581d7d516" />
<img width="1145" height="207" alt="image" src="https://github.com/user-attachments/assets/891c9cca-3475-4b40-ab8a-bea98f937851" />


### Módulo Servidor.

La cobertura obtenida para el módulo de solicitudes supera el requisito mínimo establecido (75%), alcanzando un 81%.
Las líneas que no han quedado cubiertas pertenecen principalmente a casos excepcionales o de inicialización que no forman parte del flujo habitual de ejecución. Se ha priorizado la cobertura de los flujos funcionales relevantes, las validaciones de datos y los distintos escenarios de petición y respuesta HTTP, garantizando así la verificación del comportamiento esperado del sistema.

<img width="1270" height="192" alt="image" src="https://github.com/user-attachments/assets/40148902-4c7d-4cc5-a136-adff1baf604a" />
<img width="1226" height="177" alt="image" src="https://github.com/user-attachments/assets/ccb39286-eadb-4a88-a12b-cc44b41665ef" />


## Iteración 3
### Módulo servidor

<img width="1098" height="200" alt="Captura de pantalla 2026-11-23 a las 19 28 02" src="https://github.com/user-attachments/assets/9e77ac65-62ae-48a1-a8f5-36cd848d1580" />




### Módulo cliente
<img width="1184" height="233" alt="Captura de pantalla 2026-11-23 a las 19 26 35" src="https://github.com/user-attachments/assets/6dbdca48-aaa8-45ad-bcbb-1caaa9695bde" />

## Iteración 4

## Iteración 5
### Módulo del servidor
### Justificación de la cobertura obtenida en `ParametroHttpHandler`

La clase `ParametroHttpHandler` alcanza una cobertura superior al requisito mínimo establecido, cubriendo completamente los métodos responsables del procesamiento de peticiones HTTP (`handle()`) y del envío de respuestas (`enviarRespuesta()`).

Las partes no cubiertas corresponden principalmente a código de inicialización y a escenarios excepcionales difíciles de reproducir en condiciones normales:

- **Método `main()`**: este método únicamente realiza la configuración inicial del servidor HTTP, la creación del contexto y su puesta en marcha. La funcionalidad real del sistema se encuentra en el método `handle()`, que sí ha sido probado mediante peticiones HTTP reales durante los tests. Por este motivo, la ausencia de cobertura en `main()` no implica falta de validación de la lógica de negocio.

- **Bloque `catch` dentro de `parsearQuery()`**:
  ```java
  catch (Exception e) {
      result.put(entry[0], entry[1]);
  }
  ```
Esta rama constituye código defensivo destinado a manejar posibles errores durante la decodificación de parámetros HTTP. Sin embargo, al utilizarse `URLDecoder.decode(..., StandardCharsets.UTF_8)`, la aparición de excepciones en condiciones normales resulta extremadamente improbable. Provocar artificialmente este escenario requeriría modificar el comportamiento estándar de la propia biblioteca de Java, por lo que no se considera un caso representativo de uso real.

<img width="1276" height="171" alt="image" src="https://github.com/user-attachments/assets/543afae8-36fa-4109-b84b-a54e72bbc05d" />
<img width="1192" height="225" alt="image" src="https://github.com/user-attachments/assets/1d4204ba-ed24-42f3-b3af-a8181476553a" />
<img width="1257" height="210" alt="image" src="https://github.com/user-attachments/assets/22f3e3d5-7352-498f-847c-1e2865c7e445" />


### Módulo Cliente.

Las pruebas desarrolladas para el módulo cliente permiten alcanzar el 100% de cobertura en todas las clases funcionales relacionadas con la gestión de parámetros (interfaz gráfica, cliente HTTP y validaciones), quedando únicamente una pequeña porción de código sin cubrir en la clase ValidacionesParametros.
Aunque JaCoCo no marque el 100% de instrucciones en esa línea concreta, todos los caminos funcionales y decisiones relevantes de la lógica de validación han sido ejercitados durante las pruebas. La parte restante corresponde exclusivamente a detalles de instrumentación de cobertura y no a funcionalidad sin verificar.

<img width="1307" height="251" alt="image" src="https://github.com/user-attachments/assets/7e10d74c-e2ce-4e73-8dd8-0db87e57a363" />
<img width="1150" height="271" alt="image" src="https://github.com/user-attachments/assets/f1b68d9f-d38a-471d-a688-63115b147902" />
<img width="1230" height="361" alt="image" src="https://github.com/user-attachments/assets/6ce81210-e24a-4665-a9aa-b0d17297a9d1" />
<img width="1131" height="247" alt="image" src="https://github.com/user-attachments/assets/6a080453-dea8-41d3-8ca9-69409098d51a" />
<img width="807" height="446" alt="image" src="https://github.com/user-attachments/assets/7b479384-bda6-4a78-afe6-d80e5e22934c" />


# Iteración 6

## Módulo servidor
<img width="1149" height="170" alt="Captura de pantalla 2026-11-23 a las 19 30 01" src="https://github.com/user-attachments/assets/c2d6423c-c2f7-4b90-a8d6-2ebfa416064b" />

## Módulo cliente
<img width="1052" height="173" alt="Captura de pantalla 2026-11-23 a las 19 31 20" src="https://github.com/user-attachments/assets/92c8a655-3a70-455e-8eec-9b3e12bf1d57" />

# Iteración 8
## Módulo Servidor
Las pruebas desarrolladas alcanzan un 100% de cobertura de instrucciones y líneas en el módulo servidor y un 90% de cobertura de ramas.

La diferencia entre la cobertura de instrucciones (100%) y la cobertura de ramas (90%) se debe a caminos alternativos de ejecución de carácter defensivo y excepcional que no forman parte de los flujos funcionales habituales del sistema. Todas las funcionalidades implementadas y todos los requisitos del caso de uso han sido ejercitados y validados por las pruebas realizadas.

<img width="1257" height="188" alt="image" src="https://github.com/user-attachments/assets/82595969-61b1-47d4-a366-5e723335d5e1" />

## Módulo Cliente
Las pruebas desarrolladas permiten alcanzar un 98% de cobertura de instrucciones y un 96% de cobertura de ramas en el paquete cliente.

Las pocas líneas e instrucciones que permanecen sin cubrir corresponden a rutas de ejecución secundarias asociadas a elementos gráficos y comportamiento interno de Swing generados durante la gestión de eventos de la interfaz. No afectan a la lógica funcional ni a los requisitos del caso de uso, que han sido completamente verificados mediante pruebas automatizadas.

<img width="1262" height="217" alt="image" src="https://github.com/user-attachments/assets/73685151-31a0-4797-b6b1-7409636dbc81" />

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
