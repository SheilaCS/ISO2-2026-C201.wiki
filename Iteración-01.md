# 🔁 Iteración 1

## 📌 ¿Qué se ha realizado en la iteración 1?

En esta iteración hemos desarrollado el **CDU1 — Iniciar sesión**, asociado al requisito funcional **RF01**. Es una de las primeras iteraciones del proyecto y forma parte de la fase de **Elaboración**.

Hemos trabajado Juan Manuel Ferrero, Mateo Bretaño y Tomás Rodríguez. Juan Manuel se ha encargado del servidor, Mateo del cliente y Tomás de los diagramas, con revisión conjunta.

**RF01:** iniciar sesión mediante SSO corporativo. Los actores son el paciente, el médico, el personal administrativo y el administrador.

En esta primera implementación hemos utilizado usuarios de demostración con cuatro roles predefinidos. La integración con el SSO real corresponde a RF20.

| Dato | Seguimiento |
|---|---|
| Caso de uso | CDU1 — Iniciar sesión |
| Requisito | RF01 |
| Inicio previsto | 09/11/2026 |
| Fin previsto | 12/11/2026 |
| Inicio real | Pendiente de concretar en el seguimiento |
| Integración inicial | 06/11/2026 |
| Fin real de la iteración | Pendiente de concretar en el seguimiento |
| Versión de los módulos asociada en la planificación | Servidor 1.0.0 y cliente 1.0.0 |
| Release que incluye la funcionalidad | v1.0.0 — MVP |

El código se integró antes del inicio previsto. Conservamos las fechas previstas y recogemos las reales por separado.

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#resumen-de-la-iteración-1)
7. [Horas y costes](#horas-y-costes)

## Requisitos

👤 **Responsables:** Juan Manuel, Mateo y Tomás.

### Especificación del caso de uso

- **Identificador:** CDU1.
- **Requisito asociado:** RF01.
- **Actores:** paciente, médico, personal administrativo y administrador.
- **Objetivo:** identificar al usuario y obtener su rol para establecer una sesión.
- **Precondición:** la pantalla de inicio de sesión está disponible y el servicio de autenticación de demostración está accesible.
- **Flujo principal:** el usuario introduce sus credenciales, la pantalla valida los campos y el servicio comprueba los datos. Si son correctos, devuelve una sesión que el cliente guarda y muestra junto con el identificador y el rol.
- **Alternativas:** si faltan datos, la pantalla muestra un aviso sin llamar al servicio. Si las credenciales son incorrectas o el usuario es desconocido, se rechaza el acceso. Si el servicio recibe datos nulos, devuelve `Optional.empty()`.
- **Postcondición de éxito:** el cliente dispone de una sesión con identificador y rol.
- **Postcondición de rechazo:** el intento no crea una nueva sesión.
- **Tratamiento de la contraseña:** el cliente limpia el array utilizado y vacía el campo de contraseña al finalizar el intento.

### Análisis textual del caso de uso

<img width="1854" height="666" alt="Análisis textual del caso de uso" src="https://github.com/user-attachments/assets/d45c9c99-67c0-4651-bd9e-4b8b465986d2" />

## Análisis

👤 **Diagramas:** Tomás, con revisión de Juan Manuel y Mateo.

### Vista estática — Diagramas de clases de análisis

#### Aplicación Servidor

<img width="632" height="158" alt="Clases de análisis del servidor" src="https://github.com/user-attachments/assets/0eb20c76-a946-4fef-b125-03c1600fe3c6" />

#### Aplicación Cliente

<img width="631" height="377" alt="Clases de análisis del cliente" src="https://github.com/user-attachments/assets/761230f4-8268-4693-80a6-8a87887bf8ee" />

## Diseño

👤 **Responsables:** Tomás, Juan Manuel y Mateo.

### Vista estática — Diagramas de clases de diseño

#### Aplicación Servidor

<img width="1175" height="485" alt="Clases de diseño del servidor" src="https://github.com/user-attachments/assets/fd39f0a5-d42e-44ee-bed8-93fccdd96fa9" />

#### Aplicación Cliente

<img width="2048" height="768" alt="Clases de diseño del cliente" src="https://github.com/user-attachments/assets/c798aca3-f75e-413a-8963-74181776c477" />

### Vista dinámica — Diagramas de secuencia de diseño

Los diagramas representan la validación de los datos, la aceptación o el rechazo del acceso y la limpieza de la contraseña.

Los hemos obtenido mediante ingeniería inversa en Visual Paradigm a partir de una copia simplificada del código para representar las alternativas. El código del proyecto conserva los bloques `try/finally`, que permiten realizar la limpieza también cuando se producen excepciones.

#### Aplicación Servidor

El servicio recibe el usuario y la contraseña. Si alguno es nulo, devuelve `Optional.empty()`. En caso contrario, consulta el rol y comprueba las credenciales de demostración.

Si son correctas, crea una sesión con el identificador y el rol. Si son incorrectas, devuelve `Optional.empty()`. Al terminar la comprobación, limpia el array de contraseña esperado.

<img width="1372" height="778" alt="Secuencia de diseño del servidor" src="https://github.com/user-attachments/assets/8349cdc8-d1e7-48b5-b219-080963621fe4" />

#### Aplicación Cliente

La pantalla obtiene el usuario y la contraseña y comprueba que los campos estén completos. Si falta alguno, muestra un aviso sin solicitar la autenticación.

Cuando están completos, llama al servicio mediante `ServicioAutenticacion`. Si el acceso se rechaza, muestra un error. Si se acepta, guarda la sesión y muestra el identificador y el rol.

Finalmente, limpia el array de contraseña y vacía el campo de la pantalla.

<img width="1432" height="787" alt="Secuencia de diseño del cliente" src="https://github.com/user-attachments/assets/c6918e67-3a59-4001-80d7-da81300edd90" />

## Implementación

👤 **Responsables:** Juan Manuel, servidor; Mateo, cliente.

Hemos separado la pantalla de la comprobación de credenciales mediante interfaces y un adaptador. La comunicación entre ambas partes se realiza mediante llamadas Java locales dentro del mismo proceso.

### Aplicación Servidor

- **Rama:** `feature/CU01-servidor`.
- **Paquete:** `com.sescam.radiodiagnostico.autenticacion`.
- **Interfaz:** `IAutenticacionService`.
- **Implementación:** `AutenticacionServiceImpl`.

El servicio comprueba las credenciales de demostración y devuelve un `Optional<Sesion>` con el identificador y el rol cuando el acceso es correcto. Si rechaza el acceso, devuelve `Optional.empty()`.

[Código del servicio de autenticación](https://github.com/SheilaCS/ISO2-2026-C201/blob/4266049cfa11bae5b27b51d451cacb8066ca510a/servidor/src/main/java/com/sescam/radiodiagnostico/autenticacion/AutenticacionServiceImpl.java).

### Aplicación Cliente

- **Rama:** `feature/CU01-cliente`.
- **Paquete:** `com.sescam.radiodiagnostico.cliente.autenticacion`.
- **Pantalla:** `LoginGUI`.
- **Interfaz:** `ServicioAutenticacion`.
- **Adaptador:** `ServicioAutenticacionServidor`.

Hemos implementado la pantalla con Java Swing. Comprueba los campos vacíos, solicita la autenticación y muestra el resultado.

El adaptador convierte la sesión del servidor en `SesionUsuario`, o devuelve `null` cuando el acceso se rechaza.

[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/4266049cfa11bae5b27b51d451cacb8066ca510a/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/autenticacion/LoginGUI.java).

[Código del adaptador](https://github.com/SheilaCS/ISO2-2026-C201/blob/4266049cfa11bae5b27b51d451cacb8066ca510a/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/autenticacion/ServicioAutenticacionServidor.java).

### Integración

Hemos reunido ambas partes en `feature/CU01-integracion` y las hemos incorporado a `develop` mediante la PR [#35](https://github.com/SheilaCS/ISO2-2026-C201/pull/35), con el commit `4266049`.

Los enlaces anteriores apuntan a ese commit para conservar la referencia de la implementación inicial.

| Usuario | Contraseña | Rol |
|---|---|---|
| `paciente.demo` | `demo` | `PACIENTE` |
| `medico.demo` | `demo` | `MEDICO` |
| `administrativo.demo` | `demo` | `ADMINISTRATIVO` |
| `admin.demo` | `demo` | `ADMINISTRADOR` |

## Pruebas

👤 **Responsables:** Juan Manuel y Mateo.

Hemos organizado las pruebas a partir de las clases de equivalencia de las entradas. Comprobamos las combinaciones válidas y probamos cada entrada incorrecta manteniendo válida la otra.

### Clases de equivalencia

| Entrada | Clase | Valores representativos | Resultado esperado |
|---|---|---|---|
| Usuario | Válido: paciente | `paciente.demo` | Sesión con rol `PACIENTE`, con clave correcta |
| Usuario | Válido: médico | `medico.demo` | Sesión con rol `MEDICO`, con clave correcta |
| Usuario | Válido: administrativo | `administrativo.demo` | Sesión con rol `ADMINISTRATIVO`, con clave correcta |
| Usuario | Válido: administrador | `admin.demo` | Sesión con rol `ADMINISTRADOR`, con clave correcta |
| Usuario | No reconocido | `desconocido`, `MEDICO.DEMO`, `" medico.demo"` | Acceso rechazado |
| Usuario | Vacío | `""` | Acceso rechazado |
| Usuario | Nulo | `null` | Acceso rechazado sin excepción |
| Contraseña | Correcta | `demo` | Sesión, con usuario válido |
| Contraseña | Incorrecta | `mal`, `dem`, `demo1`, `DEMO` | Acceso rechazado |
| Contraseña | Vacía | `char[0]` | Acceso rechazado |
| Contraseña | Nula | `null` | Acceso rechazado sin excepción |

Distinguimos los cuatro usuarios válidos porque cada uno obtiene un rol diferente.

El servidor exige que el usuario coincida exactamente, incluyendo mayúsculas y espacios. La pantalla elimina los espacios alrededor del usuario antes de enviarlo al servicio.

Las contraseñas `dem` y `demo1` comprueban alteraciones de la clave esperada. No representan una política de longitud mínima o máxima.

### Combinaciones pairwise

Hemos combinado los cuatro usuarios válidos con la contraseña correcta.

Los factores son el usuario y la contraseña. Para las clases válidas seleccionadas, cubrir todos los pares supone ejecutar **4 usuarios × 1 contraseña = 4 combinaciones**. En este caso no hay reducción respecto al producto completo.

| Caso | Usuario | Contraseña | Resultado esperado | Prueba |
|---|---|---|---|---|
| PW1 | `paciente.demo` | `demo` | Sesión `PACIENTE` | `combinacionesValidas`, ejecución 1 |
| PW2 | `medico.demo` | `demo` | Sesión `MEDICO` | `combinacionesValidas`, ejecución 2 |
| PW3 | `administrativo.demo` | `demo` | Sesión `ADMINISTRATIVO` | `combinacionesValidas`, ejecución 3 |
| PW4 | `admin.demo` | `demo` | Sesión `ADMINISTRADOR` | `combinacionesValidas`, ejecución 4 |

Estas combinaciones se ejecutan en `AutenticacionServiceImplPairwiseTest` mediante `@ParameterizedTest` y `@CsvSource`.

En cada ejecución comprobamos que se obtiene una sesión, que el identificador y el rol son correctos y que el servicio no modifica la contraseña recibida.

### Pruebas de entradas no válidas

Cada caso mantiene válida la otra entrada. Todos deben devolver `Optional.empty()`.

| Caso | Usuario | Contraseña | Método de `AutenticacionServiceImplTest` |
|---|---|---|---|
| NV1 | `medico.demo` | `mal` | `claveIncorrectaSeRechaza` |
| NV2 | `medico.demo` | `dem` | `claveConUnCaracterMenosSeRechaza` |
| NV3 | `medico.demo` | `demo1` | `claveConUnCaracterMasSeRechaza` |
| NV4 | `medico.demo` | Vacía | `claveVaciaSeRechaza` |
| NV5 | `medico.demo` | `DEMO` | `claveEnMayusculasSeRechaza` |
| NV6 | `desconocido` | `demo` | `usuarioDesconocidoSeRechaza` |
| NV7 | `MEDICO.DEMO` | `demo` | `usuarioEnMayusculasSeRechaza` |
| NV8 | `" medico.demo"` | `demo` | `usuarioConEspacioSeRechaza` |
| NV9 | Vacío | `demo` | `usuarioVacioSeRechaza` |
| NV10 | Nulo | `demo` | `usuarioNuloSeRechaza` |
| NV11 | `medico.demo` | Nula | `claveNulaSeRechaza` |

Además, `AutenticacionServiceImplTest` comprueba el acceso de los usuarios válidos, sus roles y que la contraseña recibida no se modifica.

### Pruebas del adaptador del cliente

En `ServicioAutenticacionServidorTest` utilizamos una implementación falsa del servicio para comprobar la conversión de resultados.

| Caso | Situación | Resultado esperado |
|---|---|---|
| A1 | El servicio devuelve una sesión de médico | `SesionUsuario` con identificador y rol correctos |
| A2 | El servicio devuelve cada uno de los cuatro roles | El rol se convierte a su nombre |
| A3 | El servicio rechaza el acceso | El adaptador devuelve `null` |
| A4 | El cliente envía usuario y contraseña | El servicio recibe los mismos datos |

### Pruebas de la pantalla

En `LoginGUITest` utilizamos un servicio de autenticación falso para comprobar el comportamiento de la interfaz.

| Caso | Entrada o situación | Resultado esperado |
|---|---|---|
| L1 | `medico.demo` / `demo` | Muestra el acceso correcto con identificador y rol |
| L2 | `medico.demo` / `mal` | Muestra «Usuario o contraseña incorrectos.» |
| L3 | Usuario vacío | Pide completar los campos y no llama al servicio |
| L4 | Contraseña vacía | Pide completar los campos y no llama al servicio |
| L5 | Usuario con espacios alrededor | Elimina los espacios antes de autenticar |
| L6 | Finaliza el intento de acceso | Vacía el campo de contraseña |
| L7 | Se crea la ventana | El título es «SESCAM - Inicio de sesión» |
| L8 | Se ejecuta `main` | La pantalla queda visible |

Las pruebas siguen la estructura preparar, ejecutar y comprobar. Utilizamos `@DisplayName` en español y `assertAll` para agrupar comprobaciones relacionadas.

### Ampliación del diseño de pruebas

Las combinaciones válidas ya estaban comprobadas en las pruebas iniciales. Hemos añadido cuatro ejecuciones parametrizadas para que cada fila de la tabla pairwise tenga una correspondencia directa con una prueba.

Hemos realizado esta ampliación en `hotfix/tests-pairwise-cdu01`, sin modificar el código de producción.

### Resultados del servidor

Hemos ejecutado las dos clases mediante:

```bash
mvn -pl servidor "-Dtest=AutenticacionServiceImplTest,AutenticacionServiceImplPairwiseTest" test
```

| Clase | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `AutenticacionServiceImplTest` | 14 | 0 | 0 | 0 |
| `AutenticacionServiceImplPairwiseTest` | 4 | 0 | 0 | 0 |
| **Total servidor** | **18** | **0** | **0** | **0** |

<img width="802" height="170" alt="image" src="https://github.com/user-attachments/assets/95bf52b7-f501-479e-9096-b47a8676a708" />


La siguiente captura corresponde a las 14 pruebas del servidor anteriores a la ampliación:

<img width="940" height="149" alt="Resultados iniciales de las pruebas del servidor" src="https://github.com/user-attachments/assets/33d756d9-3cdd-4d60-8432-49d19ff3334a" />

### Resultados del cliente

La ejecución documentada del cliente contiene estos resultados:

| Clase | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `ServicioAutenticacionServidorTest` | 4 | 0 | 0 | 0 |
| `LoginGUITest` | 8 | 0 | 0 | 0 |
| **Total cliente** | **12** | **0** | **0** | **0** |

<img width="1034" height="199" alt="Resultados de las pruebas del cliente" src="https://github.com/user-attachments/assets/080d4ce2-5824-4242-82f0-5ba8f1536df2" />

Con la ampliación, el CDU1 dispone de **30 ejecuciones de prueba: 18 del servidor y 12 del cliente**. La captura del cliente corresponde a su ejecución anterior, ya que no hemos modificado sus pruebas.

### Pruebas de acceso no autorizado

Hemos comprobado los intentos de acceso incorrectos y la asignación del rol correspondiente a cada usuario. Estas comprobaciones contribuyen a evaluar **RNF-SEG-02** y **RNF-SEG-04**.

| Intento | Resultado esperado | Resultado obtenido |
|---|---|---|
| Usuario válido con contraseña incorrecta | Acceso rechazado | Rechazado |
| Contraseña incompleta, con un carácter de más o en mayúsculas | Acceso rechazado | Rechazado |
| Usuario desconocido o con diferencias en mayúsculas o espacios | Acceso rechazado por el servicio | Rechazado |
| Usuario o contraseña vacíos o nulos | Acceso rechazado sin excepción | Rechazado |
| Cada usuario de demostración con su contraseña | Sesión con su propio rol | Rol correcto |

El CDU1 identifica al usuario y devuelve su rol. Los permisos para realizar acciones concretas se comprueban en los casos de uso correspondientes.

**Evidencia de las pruebas automatizadas:**

<img width="924" height="166" alt="Pruebas de acceso no autorizado" src="https://github.com/user-attachments/assets/3393a66d-740f-47e6-942a-71b799532303" />

**Comprobación de rechazo en la pantalla:**

Con `medico.demo` y una contraseña incorrecta se muestra «Usuario o contraseña incorrectos.» y no se crea una nueva sesión.

<img width="494" height="217" alt="Rechazo de credenciales incorrectas en la pantalla" src="https://github.com/user-attachments/assets/986cbb8f-0991-4ebb-b848-26f98e8a17c5" />

### Construcción y revisión

La construcción inicial se ha comprobado mediante:

```bash
mvn clean verify
```

La [ejecución de GitHub Actions asociada a la integración de las pruebas de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/actions/runs/44925390464) terminó correctamente.

| PR | Contenido | Revisión |
|---|---|---|
| [#37](https://github.com/SheilaCS/ISO2-2026-C201/pull/37) | Revisión de pruebas y eliminación del simulador | Juan Manuel |
| [#40](https://github.com/SheilaCS/ISO2-2026-C201/pull/40) | Ampliación de casos de prueba | Mateo |
| [#50](https://github.com/SheilaCS/ISO2-2026-C201/pull/50) | Pruebas de la pantalla de inicio de sesión | Sheila |

La revisión e integración de la ampliación pairwise quedan pendientes de su PR.

### Cobertura con JaCoCo

Los informes de la implementación inicial recogen un **100 % de cobertura de líneas y ramas** del código de autenticación del servidor y del cliente.

Las capturas están en [Informes de Pruebas](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Informes-de-Pruebas).

La selección de los casos se basa en las entradas y los resultados esperados. La cobertura complementa estas comprobaciones.

### Uso de IA

Hemos utilizado IA como apoyo para redactar la documentación y preparar la prueba parametrizada. Mateo ha incorporado la clase y ha ejecutado las pruebas del servidor para comprobar su resultado.

## Resumen de la Iteración 1

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Juan Manuel, Mateo y Tomás | Realizado | Especificación y análisis textual |
| Análisis | Tomás, con revisión conjunta | Realizado | Clases de análisis del servidor y del cliente |
| Diseño | Tomás, Juan Manuel y Mateo | Realizado | Clases y secuencias |
| Implementación del servidor | Juan Manuel | Integrado | Servicio de autenticación de demostración |
| Implementación del cliente | Mateo | Integrado | Pantalla Swing y adaptador |
| Pruebas iniciales | Juan Manuel y Mateo | Superadas | 14 pruebas del servidor y 12 del cliente |
| Ampliación pairwise | Mateo | Probada en local | 4 ejecuciones parametrizadas; 18 pruebas del servidor superadas |
| Acceso no autorizado | Juan Manuel y Mateo | Comprobado | Rechazo de credenciales incorrectas y asignación del rol correcto |
| Revisión de la ampliación | Otro integrante | Pendiente | Revisión e integración mediante PR |

## Horas y costes

⏱️ **Horas previstas:** 25 horas.  
💰 **Coste previsto:** 625 € (25 h × 25 €/h).  
📅 **Duración prevista:** 4 días laborables.  
**Horas reales registradas de la iteración inicial:** 15 horas entre los tres integrantes.  
**Coste real de personal registrado:** 375 € (15 h × 25 €/h).  
**Duración real registrada:** 6 días.

El esfuerzo registrado fue 10 horas inferior al previsto, con una diferencia de coste de 250 €. Las horas representan el esfuerzo del equipo; los días representan la duración de la iteración.

El tiempo dedicado a las correcciones posteriores se contabiliza por separado.

**Pendientes de documentación y cierre de la ampliación:**

- Incorporar la captura de las 18 pruebas del servidor.
- Registrar el cambio en `DECISIONS.md`.
- Completar la revisión y la integración de la PR.
- Concretar el inicio y el fin reales en el seguimiento del calendario.

**Seguimiento:** [Issue #9](https://github.com/SheilaCS/ISO2-2026-C201/issues/9).

**Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).