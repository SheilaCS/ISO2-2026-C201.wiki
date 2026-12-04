# 🔁 Iteración 1

## 📌 ¿Qué se ha realizado en la iteración 1?

El requisito funcional RF01 se realiza mediante el caso de uso **CDU1 – Iniciar sesión**, desarrollado por el trío formado por Juan Manuel Ferrero, Mateo Bretaño y Tomás Rodríguez. Tiene parte de servidor y parte de cliente, ambas implementadas en esta iteración.

RF01: iniciar sesión mediante SSO corporativo. Actores: paciente, médico, personal administrativo y administrador. Forma parte de la fase de Elaboración y permite identificar al usuario y obtener su rol.

Implementación: el servidor expone la interfaz `IAutenticacionService`, implementada por `AutenticacionServiceImpl`. El cliente es una ventana Swing (`LoginGUI`) que utiliza el adaptador `ServicioAutenticacionServidor`. La comunicación se realiza mediante llamadas Java locales dentro del mismo proceso.

Dependencias: la integración con el SSO real corresponde a RF20. En esta primera implementación utilizamos usuarios de demostración y cuatro roles predefinidos.

| Dato | Planificación y seguimiento |
|---|---|
| Caso de uso | CDU1 – Iniciar sesión |
| Inicio previsto | 09/11/2026 |
| Fin previsto | 12/11/2026 |
| Inicio real | Pendiente de concretar |
| Integración inicial | 06/11/2026 |
| Fin real | Pendiente de concretar |
| Versión de los módulos asociada en la planificación | Servidor 1.0.0 y cliente 1.0.0 |
| Release | v1.0.0 – MVP |

La implementación inicial se integró antes del inicio previsto. Conservamos las fechas previstas y recogemos las reales por separado.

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

El servidor comprueba las credenciales de demostración. Si son correctas, devuelve un `Optional<Sesion>` con el identificador y el rol. Si las credenciales son incorrectas o alguno de los datos es nulo, devuelve `Optional.empty()`.

#### Clases auxiliares

| Clase | Descripción |
|---|---|
| `Sesion` | Contiene el identificador y el rol del usuario autenticado. |
| `Rol` | Define los roles `PACIENTE`, `MEDICO`, `ADMINISTRATIVO` y `ADMINISTRADOR`. |

#### Reglas de negocio

- El usuario debe coincidir con uno de los usuarios de demostración.
- La contraseña debe coincidir exactamente con `demo`.
- La comprobación distingue mayúsculas y minúsculas.
- El servicio no elimina los espacios del usuario.
- Los datos nulos o las credenciales incorrectas no generan una sesión.
- Cada usuario obtiene únicamente su rol correspondiente.
- El servicio no modifica el array de contraseña recibido.

#### Control de acceso

El CDU1 identifica al usuario y devuelve su rol. La autorización para realizar operaciones concretas se comprueba en los casos de uso correspondientes.

En esta implementación no hay un servidor HTTP de autenticación ni respuestas 401 o 403. El resultado se comunica mediante una sesión o un `Optional.empty()`.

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

El adaptador convierte la sesión del servidor en `SesionUsuario`, o devuelve `null` si el servicio rechaza el acceso.

Al finalizar el intento, la pantalla limpia el array utilizado y vacía el campo de contraseña.

[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/4266049cfa11bae5b27b51d451cacb8066ca510a/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/autenticacion/LoginGUI.java).

[Código del adaptador](https://github.com/SheilaCS/ISO2-2026-C201/blob/4266049cfa11bae5b27b51d451cacb8066ca510a/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/autenticacion/ServicioAutenticacionServidor.java).

### Integración

La implementación inicial del cliente y del servidor se encuentra integrada en `develop`.

- **Rama de integración:** `feature/CU01-integracion`.
- **Pull Request:** [#35](https://github.com/SheilaCS/ISO2-2026-C201/pull/35).
- **Commit de referencia:** `4266049`.

Los enlaces anteriores apuntan al commit de la integración inicial para conservar la referencia del código.

| Usuario | Contraseña | Rol |
|---|---|---|
| `paciente.demo` | `demo` | `PACIENTE` |
| `medico.demo` | `demo` | `MEDICO` |
| `administrativo.demo` | `demo` | `ADMINISTRATIVO` |
| `admin.demo` | `demo` | `ADMINISTRADOR` |

Para abrir la aplicación se ejecuta el método `main` de `LoginGUI`. No es necesario iniciar un proceso de servidor independiente, ya que el adaptador llama al servicio de autenticación dentro del mismo proceso.

**Limitación conocida:** la autenticación utiliza usuarios de demostración. La conexión con el SSO corporativo queda fuera de esta implementación.

---

## Pruebas

👤 **Código de pruebas:** Juan Manuel y Mateo.

Las pruebas se realizan mediante JUnit. La construcción y verificación completa del proyecto se ejecuta desde la raíz mediante:

```bash
mvn clean verify
```

La ejecución inicial documentada contiene estos resultados:

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `AutenticacionServiceImplTest` | 14 | 0 | 0 | 0 |
| `ServicioAutenticacionServidorTest` | 4 | 0 | 0 | 0 |
| `LoginGUITest` | 8 | 0 | 0 | 0 |
| **Total inicial** | **26** | **0** | **0** | **0** |

### Clases de equivalencia y valores de prueba

Hemos dividido las entradas según el comportamiento del servicio de autenticación. Distinguimos los cuatro usuarios válidos porque producen roles diferentes.

También comprobamos datos vacíos, nulos y alteraciones de las credenciales.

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

Las claves `dem` y `demo1` son alteraciones de la contraseña esperada. No representan límites de una política de longitud mínima o máxima, porque esa regla no existe en el servicio de demostración.

### Combinación de los valores de prueba: pairwise

Hemos aplicado estas reglas:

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

Las cuatro combinaciones válidas ya estaban comprobadas en las pruebas iniciales. Hemos añadido la clase parametrizada para relacionar directamente cada combinación de la tabla con su ejecución.

Esta ampliación se ha realizado en `hotfix/tests-pairwise-cdu01`, sin modificar el código de producción.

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

[Insertar captura de las 18 pruebas del servidor]

La siguiente captura corresponde a las 14 pruebas iniciales, antes de añadir la clase parametrizada:

<img width="940" height="149" alt="Resultados iniciales del servidor" src="https://github.com/user-attachments/assets/33d756d9-3cdd-4d60-8432-49d19ff3334a" />

#### Aplicación Cliente

La ejecución documentada del cliente contiene 12 pruebas superadas:

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `ServicioAutenticacionServidorTest` | 4 | 0 | 0 | 0 |
| `LoginGUITest` | 8 | 0 | 0 | 0 |
| **Total cliente** | **12** | **0** | **0** | **0** |

<img width="1034" height="199" alt="Resultados del cliente" src="https://github.com/user-attachments/assets/080d4ce2-5824-4242-82f0-5ba8f1536df2" />

Con la ampliación, el conjunto del CDU1 contiene **30 ejecuciones de prueba: 18 del servidor y 12 del cliente**. La evidencia del cliente corresponde a su ejecución anterior; sus pruebas no se han modificado.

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

| PR | Contenido | Revisada por |
|---|---|---|
| [#37](https://github.com/SheilaCS/ISO2-2026-C201/pull/37) | Revisión de pruebas y eliminación del simulador | Juan Manuel |
| [#40](https://github.com/SheilaCS/ISO2-2026-C201/pull/40) | Ampliación de casos de prueba | Mateo |
| [#50](https://github.com/SheilaCS/ISO2-2026-C201/pull/50) | Pruebas de la pantalla | Sheila |

La ampliación pairwise está comprobada en local y queda pendiente de revisión e integración mediante PR.

### Uso de IA

Hemos utilizado IA como apoyo para preparar la prueba parametrizada y redactar la documentación. Mateo ha incorporado la clase y ha ejecutado las pruebas del servidor para comprobar el resultado.

## 📊 Resumen de la Iteración 1

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Juan Manuel, Mateo y Tomás | Hecho | Análisis textual del caso de uso |
| Análisis | Tomás, con revisión conjunta | Hecho | Clases de análisis del servidor y del cliente |
| Diseño | Tomás, Juan Manuel y Mateo | Hecho | Clases y secuencias de diseño |
| Implementación | Juan Manuel y Mateo | Hecho | Cliente y servidor integrados en develop mediante PR #35 |
| Pruebas iniciales | Juan Manuel y Mateo | Hecho | 26 pruebas JUnit: 14 del servidor y 12 del cliente |
| Ampliación pairwise | Mateo | Probada en local | 4 ejecuciones adicionales; pendiente de revisión e integración |
| Acceso no autorizado | Juan Manuel y Mateo | Hecho | Rechazo de credenciales incorrectas y comprobación de roles |

⏱️ **Horas previstas:** 25 h.  
💰 **Coste previsto:** 625 € (25 h × 25 €/h).  
📅 **Duración prevista:** 4 días laborables.  
**Horas reales registradas de la iteración inicial:** 15 h entre los tres integrantes.  
**Coste real registrado:** 375 € (15 h × 25 €/h).  
**Duración real registrada:** 6 días.

El tiempo dedicado a las correcciones posteriores se contabiliza por separado.

**Pendientes de la ampliación:** incorporar la captura de las 18 pruebas del servidor, registrar la decisión en `DECISIONS.md` y completar la revisión e integración de la PR.

**Seguimiento:** [Issue #9](https://github.com/SheilaCS/ISO2-2026-C201/issues/9).

**Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).