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
Obtenemos una cobertura del 100%. El informe generado por JaCoCo muestra que todas las líneas y decisiones implementadas en la lógica de validación han sido ejecutadas durante las pruebas unitarias, garantizando una verificación completa del comportamiento esperado de la clase.

<img width="1197" height="207" alt="image" src="https://github.com/user-attachments/assets/70042843-f6fa-4f49-b566-3370b7028d49" />

<img width="772" height="480" alt="image" src="https://github.com/user-attachments/assets/27a0ad45-0594-4708-8e24-f118e409f172" />

### Módulo Cliente.

Durante la ejecución de los tests se obtuvo cobertura completa del constructor de ParametroGUI, pero no del método main().

La causa es que el método utiliza SwingUtilities.invokeLater(), que ejecuta la creación de la ventana de forma asíncrona en el Event Dispatch Thread (EDT) de Swing.
Los tests unitarios ejecutan y finalizan sus comprobaciones antes de que la tarea enviada mediante invokeLater() llegue a ejecutarse. Como consecuencia, JaCoCo detecta que la línea asociada al método main() no ha sido recorrida durante la ejecución de los tests.

Además, el método main() únicamente actúa como punto de entrada de la aplicación, delegando la creación de la interfaz gráfica al EDT. La funcionalidad relevante de la clase se encuentra en el constructor ParametroGUI(), que sí queda completamente cubierta mediante los tests unitarios realizados.
Por este motivo, aunque la lógica de inicialización de la ventana está verificada, la cobertura del método main() puede aparecer sin cubrir en JaCoCo al tratarse de código de lanzamiento de la interfaz gráfica ejecutado de forma asíncrona.

<img width="1071" height="404" alt="image" src="https://github.com/user-attachments/assets/af3df879-971f-48ea-8249-7f6f9dd30ccc" />

# Iteración 6

## Módulo servidor
<img width="1149" height="170" alt="Captura de pantalla 2026-11-23 a las 19 30 01" src="https://github.com/user-attachments/assets/c2d6423c-c2f7-4b90-a8d6-2ebfa416064b" />

## Módulo cliente
<img width="1052" height="173" alt="Captura de pantalla 2026-11-23 a las 19 31 20" src="https://github.com/user-attachments/assets/92c8a655-3a70-455e-8eec-9b3e12bf1d57" />


# Iteración 9

## Módulo servidor

La cobertura del paquete `com.sescam.radiodiagnostico.miscitas`, que contiene la lógica de consulta y gestión de citas de los pacientes, es del 100 % de instrucciones y del 100 % de ramas.

Todas las líneas, métodos y clases del paquete están cubiertos por las pruebas automatizadas: 154 líneas, 25 métodos y 3 clases, sin elementos pendientes de cubrir.

<img src="https://github.com/user-attachments/assets/710b816f-a81c-486e-b6c6-f3fc2f693aa1" alt="Cobertura JaCoCo del servidor - Iteración 9" width="1200">

---

## Módulo cliente

La cobertura del paquete `com.sescam.radiodiagnostico.cliente.miscitas`, que incluye la interfaz gráfica, las validaciones y la comunicación HTTP, es del 100 % de instrucciones y del 100 % de ramas.

Todas las líneas, métodos y clases del paquete están cubiertos por las pruebas automatizadas: 138 líneas, 26 métodos y 3 clases, sin elementos pendientes de cubrir.

<img src="https://github.com/user-attachments/assets/b50ae37f-b4f5-4dde-9e26-83980ce90a8e" alt="Cobertura JaCoCo del cliente - Iteración 9" width="1200">
