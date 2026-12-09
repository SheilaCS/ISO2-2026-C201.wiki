# 🔁 Iteración 1

📅 **Inicio previsto:** 09/11 · **Fin previsto:** 12/11 · **Fin real registrado:** 06/11 (con adelanto) · **Versión:** servidor y cliente 1.0.0 · **Release:** [v1.0.0 (MVP)](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.0.0).

> La implementación inicial se integró el 06/11 mediante la [PR #35](https://github.com/SheilaCS/ISO2-2026-C201/pull/35), antes del inicio previsto. Las fechas de la planificación base se mantienen sin cambios. Posteriormente se ampliaron las pruebas del adaptador y de la pantalla mediante las PR [#40](https://github.com/SheilaCS/ISO2-2026-C201/pull/40) y [#50](https://github.com/SheilaCS/ISO2-2026-C201/pull/50). Las cuatro combinaciones parametrizadas de autenticación se incorporaron mediante la [PR #107](https://github.com/SheilaCS/ISO2-2026-C201/pull/107).

### Horas y costes

⏱️ **Horas previstas:** 25 h.  
💰 **Coste previsto:** 625 € (25 h × 25 €/h).  
📅 **Duración prevista:** 4 días laborables.  
**Horas reales registradas de la iteración inicial:** 15 h entre los tres integrantes.  
**Coste real registrado:** 375 € (15 h × 25 €/h).  
**Duración real registrada:** 6 días.

El esfuerzo de las ampliaciones posteriores se contabiliza por separado.

Planificación completa: [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).

## 📌 ¿Qué se ha realizado en la iteración 1?

El requisito funcional RF01 se realiza mediante el caso de uso **CDU1 – Iniciar sesión**, desarrollado por el trío formado por Juan Manuel Ferrero, Mateo Bretaño y Tomás Rodríguez. Tiene parte de servidor y parte de cliente, ambas implementadas en esta iteración.

RF01: iniciar sesión mediante SSO corporativo. Actores: paciente, médico, personal administrativo y administrador. Forma parte de la fase de Elaboración y permite identificar al usuario y obtener su rol.

Implementación: el servidor expone la interfaz `IAutenticacionService`, implementada por `AutenticacionServiceImpl`. El cliente es una ventana Swing (`LoginGUI`) que utiliza el adaptador `ServicioAutenticacionServidor`. En la v1.0.0 la comunicación se realizaba mediante llamadas Java locales dentro del mismo proceso; desde la v1.1.0 el cliente se comunica con el servidor por HTTP (ver la nota de "Cambio posterior a la v1.0.0").

Dependencias: la integración con el SSO real corresponde a RF20. En esta primera implementación utilizamos usuarios de demostración y cuatro roles predefinidos.

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#-resumen-de-la-iteración-1)

## Requisitos

👤 **Realizado por:** Juan Manuel, Mateo y Tomás.

### Análisis textual del caso de uso

<img width="1854" height="666" alt="Análisis textual del caso de uso" src="https://github.com/user-attachments/assets/d45c9c99-67c0-4651-bd9e-4b8b465986d2" />

## Análisis

👤 **Realizado por:** Tomás, con revisión de Juan Manuel y Mateo.

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor

<img width="632" height="158" alt="Clases de análisis del servidor" src="https://github.com/user-attachments/assets/0eb20c76-a946-4fef-b125-03c1600fe3c6" />

#### Aplicación Cliente

<img width="631" height="377" alt="Clases de análisis del cliente" src="https://github.com/user-attachments/assets/761230f4-8268-4693-80a6-8a87887bf8ee" />

## Diseño

👤 **Realizado por:** Tomás, Juan Manuel y Mateo.

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor

<img width="1175" height="485" alt="Clases de diseño del servidor" src="https://github.com/user-attachments/assets/fd39f0a5-d42e-44ee-bed8-93fccdd96fa9" />

#### Aplicación Cliente

<img width="2048" height="768" alt="Clases de diseño del cliente" src="https://github.com/user-attachments/assets/c798aca3-f75e-413a-8963-74181776c477" />

### Vista dinámica – Diagrama de secuencia de diseño

Los diagramas representan la validación de los datos, la aceptación o el rechazo del acceso y la limpieza de la contraseña.

Los hemos obtenido mediante ingeniería inversa en Visual Paradigm a partir de una copia simplificada del código para representar las alternativas. El código del proyecto conserva los bloques `try/finally` para realizar la limpieza también cuando se producen excepciones.

#### Aplicación Servidor

<img width="1372" height="778" alt="Secuencia de diseño del servidor" src="https://github.com/user-attachments/assets/8349cdc8-d1e7-48b5-b219-080963621fe4" />

#### Aplicación Cliente

<img width="1432" height="787" alt="Secuencia de diseño del cliente" src="https://github.com/user-attachments/assets/c6918e67-3a59-4001-80d7-da81300edd90" />

---

## Implementación

👤 **Realizado por:** Juan Manuel, servidor; Mateo, cliente.

El cliente se ha implementado en Java Swing. La pantalla y la comprobación de credenciales se mantienen separadas mediante interfaces y un adaptador.

### Aplicación Servidor

- **Rama:** `feature/CU01-servidor`.
- **Paquete:** `com.sescam.radiodiagnostico.autenticacion`.
- **Interfaz:** `IAutenticacionService`.
- **Implementación:** `AutenticacionServiceImpl`.
- **Clases de datos:** `Sesion` y `Rol`.

El servicio comprueba las credenciales de demostración. Si son correctas, devuelve un `Optional<Sesion>` con el identificador y el rol. Si las credenciales son incorrectas o alguno de los datos es nulo, devuelve `Optional.empty()`.

#### Clases auxiliares

| Clase | Descripción |
|---|---|
| `Sesion` | Contiene el identificador y el rol del usuario autenticado. |
| `Rol` | Define los roles `PACIENTE`, `MEDICO`, `ADMINISTRATIVO` y `ADMINISTRADOR`. |

#### Reglas de negocio

- El usuario debe coincidir con uno de los usuarios de demostración.
- La contraseña debe coincidir exactamente con `demo`.
- La comprobación distingue mayúsculas y minúsculas.
- El servicio exige coincidencia exacta del usuario, incluidos los espacios.
- Los datos nulos o las credenciales incorrectas no generan una sesión.
- Cada usuario obtiene únicamente su rol correspondiente.
- El servicio no modifica el array de contraseña recibido.

#### Control de acceso

El CDU1 identifica al usuario y devuelve su rol. Los permisos para realizar operaciones concretas se comprueban en los casos de uso correspondientes.

El servicio devuelve una sesión cuando acepta las credenciales y `Optional.empty()` cuando las rechaza. En esta iteración la autenticación no utilizaba HTTP; se añadió después (ver "Cambio posterior a la v1.0.0").

[Código del servicio de autenticación](https://github.com/SheilaCS/ISO2-2026-C201/blob/4266049cfa11bae5b27b51d451cacb8066ca510a/servidor/src/main/java/com/sescam/radiodiagnostico/autenticacion/AutenticacionServiceImpl.java).

### Aplicación Cliente

- **Rama:** `feature/CU01-cliente`.
- **Paquete:** `com.sescam.radiodiagnostico.cliente.autenticacion`.
- **Pantalla:** `LoginGUI`.
- **Interfaz:** `ServicioAutenticacion`.
- **Adaptador:** `ServicioAutenticacionServidor`.
- **Clase de datos:** `SesionUsuario`.

La pantalla permite introducir el usuario y la contraseña y solicitar el inicio de sesión.

Antes de llamar al servicio, comprueba los campos vacíos y elimina los espacios alrededor del usuario. Si el acceso es correcto, guarda la sesión y muestra el identificador y el rol. Si se rechaza, muestra el mensaje «Usuario o contraseña incorrectos.».

El adaptador convierte la sesión del servidor en `SesionUsuario`, o devuelve `null` cuando el acceso se rechaza.

Al finalizar el intento, la pantalla limpia el array utilizado y vacía el campo de contraseña.

[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/4266049cfa11bae5b27b51d451cacb8066ca510a/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/autenticacion/LoginGUI.java).

[Código del adaptador](https://github.com/SheilaCS/ISO2-2026-C201/blob/4266049cfa11bae5b27b51d451cacb8066ca510a/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/autenticacion/ServicioAutenticacionServidor.java).

### Integración

La implementación inicial del cliente y del servidor se encuentra integrada en `develop`.

- **Rama de integración:** `feature/CU01-integracion`.
- **Pull Request inicial:** [#35](https://github.com/SheilaCS/ISO2-2026-C201/pull/35).
- **Commit de referencia:** `4266049`.

Los enlaces anteriores apuntan al commit de la integración inicial para conservar la referencia del código.

La ampliación de las pruebas pairwise también está integrada en `develop` mediante la [PR #107](https://github.com/SheilaCS/ISO2-2026-C201/pull/107).

| Usuario | Contraseña | Rol |
|---|---|---|
| `paciente.demo` | `demo` | `PACIENTE` |
| `medico.demo` | `demo` | `MEDICO` |
| `administrativo.demo` | `demo` | `ADMINISTRATIVO` |
| `admin.demo` | `demo` | `ADMINISTRADOR` |

Para abrir la aplicación se ejecuta el método `main` de `LoginGUI`. El adaptador llama al servicio de autenticación dentro del mismo proceso.

**Limitación conocida:** utilizamos usuarios de demostración. La conexión con el SSO corporativo queda fuera de esta implementación.

---

## Pruebas

👤 **Código de pruebas:** Juan Manuel y Mateo.

Las pruebas se realizan mediante JUnit. La construcción y verificación completa del proyecto se ejecuta desde la raíz mediante:

```bash
mvn clean verify
```

### Clases de equivalencia y valores de prueba

Hemos dividido las entradas según el comportamiento del servicio de autenticación. Distinguimos los cuatro usuarios válidos porque producen roles diferentes.

| Parámetro | Clases de equivalencia | Valores seleccionados |
|---|---|---|
| `usuario` | Válido: paciente | `paciente.demo` |
| `usuario` | Válido: médico | `medico.demo` |
| `usuario` | Válido: administrativo | `administrativo.demo` |
| `usuario` | Válido: administrador | `admin.demo` |
| `usuario` | No reconocido | `desconocido` |
| `usuario` | Vacío | `""` |
| `usuario` | Nulo | `null` |
| `contraseña` | Correcta | `demo` |
| `contraseña` | Incorrecta | `mal` |
| `contraseña` | Vacía | `char[0]` |
| `contraseña` | Nula | `null` |

Por conjetura de errores también hemos seleccionado:

| Entrada | Valor seleccionado | Comprobación |
|---|---|---|
| Usuario | `MEDICO.DEMO` | El servicio distingue mayúsculas y minúsculas |
| Usuario | `" medico.demo"` | El servicio exige coincidencia exacta |
| Usuario en la pantalla | `"  medico.demo  "` | La pantalla elimina los espacios alrededor |
| Contraseña | `DEMO` | La contraseña distingue mayúsculas y minúsculas |
| Contraseña | `dem` | Se rechaza una contraseña incompleta |
| Contraseña | `demo1` | Se rechaza una contraseña con un carácter añadido |

Las claves `dem` y `demo1` son alteraciones de la contraseña esperada. No representan límites de longitud, ya que el servicio comprueba una contraseña fija y no establece una política general de longitud mínima o máxima.

### Combinación de los valores de prueba: pairwise

Aplicamos dos reglas:

- Combinamos las clases válidas del usuario y de la contraseña.
- Probamos cada entrada no válida por separado, manteniendo válida la otra entrada para que un error no oculte otro.

Tenemos cuatro usuarios válidos y una única contraseña válida. Al haber dos factores, cubrir todos los pares supone ejecutar el producto completo: **4 × 1 = 4 combinaciones**. En este caso pairwise no reduce el número de casos.

**Casos con valores válidos**

| Nº | Usuario | Contraseña | Resultado esperado |
|---|---|---|---|
| 1 | `paciente.demo` | `demo` | Sesión con rol `PACIENTE` |
| 2 | `medico.demo` | `demo` | Sesión con rol `MEDICO` |
| 3 | `administrativo.demo` | `demo` | Sesión con rol `ADMINISTRATIVO` |
| 4 | `admin.demo` | `demo` | Sesión con rol `ADMINISTRADOR` |

**Casos con una entrada no válida**

| Nº | Usuario | Contraseña | Resultado esperado |
|---|---|---|---|
| 5 | `medico.demo` | `mal` | Acceso rechazado |
| 6 | `medico.demo` | `dem` | Acceso rechazado |
| 7 | `medico.demo` | `demo1` | Acceso rechazado |
| 8 | `medico.demo` | Vacía | Acceso rechazado |
| 9 | `medico.demo` | `DEMO` | Acceso rechazado |
| 10 | `desconocido` | `demo` | Acceso rechazado |
| 11 | `MEDICO.DEMO` | `demo` | Acceso rechazado |
| 12 | `" medico.demo"` | `demo` | Acceso rechazado |
| 13 | Vacío | `demo` | Acceso rechazado |
| 14 | Nulo | `demo` | Acceso rechazado sin excepción |
| 15 | `medico.demo` | Nula | Acceso rechazado sin excepción |

**Pruebas que implementan estos casos**

| Casos | Clase y prueba |
|---|---|
| 1 a 4 | `AutenticacionServiceImplPairwiseTest.combinacionesValidas`, parametrizada con 4 ejecuciones |
| 5 | `AutenticacionServiceImplTest.claveIncorrectaSeRechaza` |
| 6 | `AutenticacionServiceImplTest.claveConUnCaracterMenosSeRechaza` |
| 7 | `AutenticacionServiceImplTest.claveConUnCaracterMasSeRechaza` |
| 8 | `AutenticacionServiceImplTest.claveVaciaSeRechaza` |
| 9 | `AutenticacionServiceImplTest.claveEnMayusculasSeRechaza` |
| 10 | `AutenticacionServiceImplTest.usuarioDesconocidoSeRechaza` |
| 11 | `AutenticacionServiceImplTest.usuarioEnMayusculasSeRechaza` |
| 12 | `AutenticacionServiceImplTest.usuarioConEspacioSeRechaza` |
| 13 | `AutenticacionServiceImplTest.usuarioVacioSeRechaza` |
| 14 | `AutenticacionServiceImplTest.usuarioNuloSeRechaza` |
| 15 | `AutenticacionServiceImplTest.claveNulaSeRechaza` |

Las cuatro combinaciones válidas ya se comprobaban en las pruebas iniciales. Hemos añadido la clase parametrizada para relacionar directamente cada combinación de la tabla con su ejecución.

La ampliación se ha realizado en `bugfix/tests-pairwise-cdu01`, sin modificar el código de producción, y se ha integrado mediante la [PR #107](https://github.com/SheilaCS/ISO2-2026-C201/pull/107).


### Cambio posterior a la v1.0.0: inicio de sesión por HTTP

Tras la revisión de la profesora (09/12/2026), el cliente dejó de usar clases internas del servidor. `LoginGUI` ya no importa `AutenticacionServiceImpl`: usa `ServicioAutenticacionHttp`, que llama a `POST /autenticacion/login` en el puerto 8101 con HTTP Basic. El servidor responde 200 con el identificador y el rol, o 401 si las credenciales son incorrectas.

- **Servidor:** nueva clase `AutenticacionHttpHandler`, que reutiliza `AutenticacionBasic` y `AutenticacionServiceImpl`.
- **Cliente:** nueva clase `ServicioAutenticacionHttp`, que implementa `ServicioAutenticacion`.
- **Módulo `comun`:** `Rol`, `Sesion` e `IAutenticacionService` pasan a este módulo, con el mismo paquete.
- **Pruebas:** `AutenticacionHttpHandlerTest` (7 pruebas) y `ServicioAutenticacionHttpTest` (5 pruebas). `ServicioAutenticacionServidorTest` se mantiene.
- **Versión:** v1.1.0. Rama `bugfix/modulo-comun`, [PR #128](https://github.com/SheilaCS/ISO2-2026-C201/pull/128).

### Diseño de casos de prueba

Comprobamos la aceptación y el rechazo de credenciales, la asignación del rol, la conversión de sesiones y el comportamiento de la pantalla.

#### Servidor — `AutenticacionServiceImplTest`

| Nº | Técnica | Caso | Resultado esperado |
|---|---|---|---|
| 1 | Clase válida | Médico con contraseña correcta | Sesión con rol `MEDICO` |
| 2 | Clases válidas | Paciente, administrativo y administrador | Cada usuario obtiene su rol |
| 3 | Clase no válida | Contraseña incorrecta | Acceso rechazado |
| 4 | Conjetura de errores | Contraseña con un carácter menos o más | Acceso rechazado |
| 5 | Clase no válida | Contraseña vacía o nula | Acceso rechazado sin excepción |
| 6 | Conjetura de errores | Contraseña en mayúsculas | Acceso rechazado |
| 7 | Clase no válida | Usuario desconocido | Acceso rechazado |
| 8 | Conjetura de errores | Usuario en mayúsculas o con espacios | Acceso rechazado |
| 9 | Clase no válida | Usuario vacío o nulo | Acceso rechazado sin excepción |
| 10 | Comprobación adicional | Array de contraseña recibido | No se modifica |

#### Servidor — `AutenticacionServiceImplPairwiseTest`

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Combinaciones válidas | Pairwise | Los cuatro usuarios con `demo` | Sesión con identificador y rol correctos |
| Contraseña recibida | Comprobación adicional | Array utilizado en cada combinación | No se modifica |

#### Cliente — `ServicioAutenticacionServidorTest`

Utilizamos una implementación falsa del servicio para comprobar el adaptador.

| Nº | Técnica | Caso | Resultado esperado |
|---|---|---|---|
| A1 | Clase válida | El servicio devuelve una sesión de médico | Conversión correcta a `SesionUsuario` |
| A2 | Clases válidas | El servicio devuelve los cuatro roles | Cada rol llega con su nombre |
| A3 | Clase no válida | El servicio rechaza el acceso | El adaptador devuelve `null` |
| A4 | Comprobación adicional | Se envían usuario y contraseña | El servicio recibe los mismos datos |

#### Cliente — `LoginGUITest`

Utilizamos un servicio de autenticación falso para comprobar la interfaz.

| Nº | Técnica | Caso | Resultado esperado |
|---|---|---|---|
| L1 | Clase válida | `medico.demo` / `demo` | Mensaje de acceso correcto con identificador y rol |
| L2 | Clase no válida | `medico.demo` / `mal` | Mensaje de credenciales incorrectas |
| L3 | Clase no válida | Usuario vacío | Aviso sin llamar al servicio |
| L4 | Clase no válida | Contraseña vacía | Aviso sin llamar al servicio |
| L5 | Conjetura de errores | Usuario con espacios alrededor | Se eliminan antes de autenticar |
| L6 | Comprobación adicional | Finaliza el intento | Campo de contraseña vacío |
| L7 | Comprobación de interfaz | Título de la ventana | «SESCAM - Inicio de sesión» |
| L8 | Comprobación de interfaz | Ejecución de `main` | Pantalla visible |

### Resultados JUnit

#### Aplicación Servidor

Hemos ejecutado las dos clases mediante:

```bash
mvn -pl servidor "-Dtest=AutenticacionServiceImplTest,AutenticacionServiceImplPairwiseTest" test
```

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `AutenticacionServiceImplTest` | 14 | 0 | 0 | 0 |
| `AutenticacionServiceImplPairwiseTest` | 4 | 0 | 0 | 0 |
| **Total servidor** | **18** | **0** | **0** | **0** |

<img width="802" height="170" alt="Captura de pantalla 2026-12-04 193736" src="https://github.com/user-attachments/assets/5887ca95-2c5d-4e57-9cf8-5bd49179a124" />

#### Aplicación Cliente

La ejecución documentada del cliente contiene estos resultados:

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `ServicioAutenticacionServidorTest` | 4 | 0 | 0 | 0 |
| `LoginGUITest` | 8 | 0 | 0 | 0 |
| **Total cliente** | **12** | **0** | **0** | **0** |

<img width="1034" height="199" alt="Resultados del cliente" src="https://github.com/user-attachments/assets/080d4ce2-5824-4242-82f0-5ba8f1536df2" />

El conjunto del CDU1 contiene **30 ejecuciones de prueba: 18 del servidor y 12 del cliente**. Las pruebas del cliente no se han modificado en la ampliación pairwise.

### Pruebas de acceso no autorizado

Estas comprobaciones contribuyen a evaluar **RNF-SEG-02** y **RNF-SEG-04**.

| Intento | Resultado esperado | Resultado obtenido |
|---|---|---|
| Usuario válido con contraseña incorrecta | Acceso rechazado | Rechazado |
| Contraseña incompleta, con un carácter añadido o en mayúsculas | Acceso rechazado | Rechazado |
| Usuario desconocido, en mayúsculas o con espacios | Acceso rechazado por el servicio | Rechazado |
| Usuario o contraseña vacíos o nulos | Acceso rechazado sin excepción | Rechazado |
| Cada usuario con su contraseña correcta | Sesión con su propio rol | Rol correcto |

**Prueba automatizada:**

<img width="924" height="166" alt="Pruebas de acceso no autorizado" src="https://github.com/user-attachments/assets/3393a66d-740f-47e6-942a-71b799532303" />

**Comprobación de rechazo en la pantalla:**

Al introducir `medico.demo` con una contraseña incorrecta, la pantalla muestra «Usuario o contraseña incorrectos.» y no se crea una nueva sesión.

<img width="494" height="217" alt="Rechazo de credenciales incorrectas" src="https://github.com/user-attachments/assets/986cbb8f-0991-4ebb-b848-26f98e8a17c5" />

### Cobertura con JaCoCo

Los informes de la implementación inicial recogen un **100 % de cobertura de líneas y ramas** del código de autenticación del servidor y del cliente.

El detalle y las capturas están en [Informes de Pruebas](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Informes-de-Pruebas).

Los casos se han seleccionado según las clases de equivalencia y los resultados esperados. La cobertura se utiliza como comprobación complementaria.

### Construcción y verificación

La construcción y verificación del proyecto se realiza mediante Maven y GitHub Actions.

La [ejecución asociada a la integración de las pruebas de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/actions/runs/44925390464) terminó correctamente.

#### Revisión e integración

| PR | Contenido | Revisión o integración |
|---|---|---|
| [#37](https://github.com/SheilaCS/ISO2-2026-C201/pull/37) | Revisión de pruebas y eliminación del simulador | Revisada por Juan Manuel |
| [#40](https://github.com/SheilaCS/ISO2-2026-C201/pull/40) | Ampliación de casos de prueba | Revisada por Mateo |
| [#50](https://github.com/SheilaCS/ISO2-2026-C201/pull/50) | Pruebas de la pantalla | Revisada por Sheila |
| [#107](https://github.com/SheilaCS/ISO2-2026-C201/pull/107) | Cuatro ejecuciones parametrizadas de autenticación | Integrada en `develop` |

La ampliación pairwise está integrada mediante la PR #107. Las 18 pruebas del servidor han terminado sin fallos, errores ni omisiones.

### Uso de IA

Hemos utilizado IA como apoyo para preparar la prueba parametrizada y redactar la documentación. Mateo ha incorporado la clase y ha ejecutado las pruebas del servidor para comprobar el resultado.

## 📊 Resumen de la Iteración 1

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Juan Manuel, Mateo y Tomás | Hecho | Análisis textual |
| Análisis | Tomás, con revisión conjunta | Hecho | Clases de análisis del servidor y del cliente |
| Diseño | Tomás, Juan Manuel y Mateo | Hecho | Clases y secuencias de diseño |
| Implementación | Juan Manuel y Mateo | Hecho | Cliente y servidor integrados mediante PR #35 |
| Pruebas | Juan Manuel y Mateo | Hecho | 30 ejecuciones: 18 del servidor y 12 del cliente |
| Ampliación pairwise | Mateo | Hecho | Cuatro ejecuciones adicionales; integrada mediante PR #107 |
| Acceso no autorizado | Juan Manuel y Mateo | Hecho | Rechazo de credenciales incorrectas y comprobación de roles |

⏱️ **Horas previstas:** 25 h.  
💰 **Coste previsto:** 625 € (25 h × 25 €/h).  
📅 **Duración prevista:** 4 días laborables.  
**Horas reales registradas de la iteración inicial:** 15 h entre los tres integrantes.  
**Coste real registrado:** 375 € (15 h × 25 €/h).  
**Duración real registrada:** 6 días.

El tiempo dedicado a las correcciones posteriores se contabiliza por separado.

**Seguimiento:** [Issue #9](https://github.com/SheilaCS/ISO2-2026-C201/issues/9).

**Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).