# 🔁 Iteración 1

## 📌 ¿Qué se ha realizado en la iteración 1?

El requisito funcional **RF01** se realiza mediante el caso de uso **CDU1 – Iniciar sesión**, desarrollado por Juan Manuel Ferrero, Mateo Bretaño y Tomás Rodríguez. Juan Manuel y Mateo se encargan del código y Tomás de los diagramas.

**RF01:** iniciar sesión mediante SSO corporativo. Actores: paciente, médico, personal administrativo y administrador. Forma parte de la fase de Elaboración y establece la identificación del usuario y la obtención de su rol.

**Implementación:** el servidor expone `IAutenticacionService`, implementada por `AutenticacionServiceImpl`. El cliente utiliza una ventana Swing (`LoginGUI`) y el adaptador `ServicioAutenticacionServidor`. La comunicación se realiza mediante llamadas Java locales dentro del mismo proceso.

**Dependencias:** la integración real con el SSO corresponde a RF20. En esta iteración se utilizan usuarios ficticios y cuatro roles predefinidos.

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
- **Flujo principal:** el usuario introduce sus credenciales; la pantalla valida los campos; el servicio comprueba las credenciales y devuelve una sesión; el cliente la guarda y muestra el identificador y el rol.
- **Alternativas:** si faltan datos, se muestra un aviso sin llamar al servicio; si las credenciales son incorrectas o el usuario es desconocido, se muestra un rechazo; si el servidor recibe datos nulos, devuelve `Optional.empty()`.
- **Postcondición de éxito:** el cliente dispone de una sesión con identificador y rol.
- **Postcondición de rechazo:** el intento no crea una nueva sesión.
- **Tratamiento de la contraseña:** el cliente limpia el array utilizado y vacía el campo de contraseña al finalizar el intento.

### Análisis textual del caso de uso

<img width="1854" height="666" alt="Análisis textual del caso de uso" src="https://github.com/user-attachments/assets/d45c9c99-67c0-4651-bd9e-4b8b465986d2" />

## Análisis

👤 **Responsable de los diagramas:** Tomás, Mateo y Juan Manuel.  

### Vista estática – Diagramas de clases de análisis

#### Aplicación Servidor

<img width="632" height="158" alt="Clases de análisis del servidor" src="https://github.com/user-attachments/assets/0eb20c76-a946-4fef-b125-03c1600fe3c6" />

#### Aplicación Cliente

<img width="631" height="377" alt="Clases de análisis del cliente" src="https://github.com/user-attachments/assets/761230f4-8268-4693-80a6-8a87887bf8ee" />

## Diseño

👤 **Responsables:** Tomás, Juan Manuel y Mateo.  
👥 **Revisión de correspondencia con el código:** Juan Manuel y Mateo.

### Vista estática – Diagramas de clases de diseño

#### Aplicación Servidor

<img width="1175" height="485" alt="Clases de diseño del servidor" src="https://github.com/user-attachments/assets/fd39f0a5-d42e-44ee-bed8-93fccdd96fa9" />

#### Aplicación Cliente

<img width="2048" height="768" alt="image" src="https://github.com/user-attachments/assets/c798aca3-f75e-413a-8963-74181776c477" />

### Vista dinámica – Diagramas de secuencia de diseño

Los diagramas representan la validación de los datos, la aceptación o el rechazo del acceso y la limpieza de la contraseña.

Se han obtenido mediante ingeniería inversa en Visual Paradigm a partir de una copia simplificada del código para representar explícitamente las alternativas. El código del proyecto conserva los bloques `try/finally`, que garantizan la limpieza también cuando se producen excepciones.

#### Aplicación Servidor

El servicio recibe el usuario y la contraseña. Si alguno es nulo, devuelve `Optional.empty()`. En caso contrario, consulta el rol y comprueba las credenciales de demostración.

Si las credenciales son correctas, crea una sesión con el identificador y el rol. Si son incorrectas, devuelve `Optional.empty()`. Tras comprobar las credenciales, limpia el array de contraseña esperado.

<img width="1372" height="778" alt="Secuencia de diseño del servidor" src="https://github.com/user-attachments/assets/8349cdc8-d1e7-48b5-b219-080963621fe4" />

#### Aplicación Cliente

La pantalla obtiene el usuario y la contraseña y comprueba que los campos estén completos. Si falta alguno, muestra un aviso sin solicitar la autenticación.

Cuando están completos, llama al servicio mediante `ServicioAutenticacion`. Si el acceso se rechaza, muestra un error. Si se acepta, guarda la sesión y muestra el identificador y el rol.

Finalmente, limpia el array de contraseña y vacía el campo de la pantalla.

<img width="1432" height="787" alt="Secuencia de diseño del cliente" src="https://github.com/user-attachments/assets/c6918e67-3a59-4001-80d7-da81300edd90" />

## Implementación

👤 **Realizado por:** Mateo (cliente) y Juan Manuel (servidor).

El cliente se ha implementado en Java Swing. La pantalla y la comprobación de credenciales se mantienen separadas mediante interfaces y un adaptador.

### Aplicación Servidor

- **Rama:** `feature/CU01-servidor`.
- **Paquete:** `com.sescam.radiodiagnostico.autenticacion`.
- **Interfaz:** `IAutenticacionService`.
- **Implementación:** `AutenticacionServiceImpl`.

El servidor comprueba las credenciales ficticias y devuelve un `Optional<Sesion>` con el identificador y el rol cuando el acceso es correcto. Si rechaza el acceso, devuelve `Optional.empty()`.

[Código del servicio de autenticación](https://github.com/SheilaCS/ISO2-2026-C201/blob/4266049cfa11bae5b27b51d451cacb8066ca510a/servidor/src/main/java/com/sescam/radiodiagnostico/autenticacion/AutenticacionServiceImpl.java).

### Aplicación Cliente

- **Rama:** `feature/CU01-cliente`.
- **Paquete:** `com.sescam.radiodiagnostico.cliente.autenticacion`.
- **Pantalla:** `LoginGUI`.
- **Interfaz:** `ServicioAutenticacion`.
- **Adaptador:** `ServicioAutenticacionServidor`.

El cliente valida los campos vacíos, solicita la autenticación y muestra el resultado. El adaptador convierte la sesión del servidor en `SesionUsuario`, o devuelve `null` si el acceso se rechaza.

[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/4266049cfa11bae5b27b51d451cacb8066ca510a/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/autenticacion/LoginGUI.java).

[Código del adaptador](https://github.com/SheilaCS/ISO2-2026-C201/blob/4266049cfa11bae5b27b51d451cacb8066ca510a/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/autenticacion/ServicioAutenticacionServidor.java).

### Integración

La rama `feature/CU01-integracion` reúne ambas partes. La integración se ha incorporado a `develop` mediante la PR [#35](https://github.com/SheilaCS/ISO2-2026-C201/pull/35), con el commit `4266049`.

Los enlaces al código apuntan a ese commit para conservar la trazabilidad de la versión revisada.

| Usuario | Contraseña | Rol |
|---|---|---|
| `paciente.demo` | `demo` | `PACIENTE` |
| `medico.demo` | `demo` | `MEDICO` |
| `administrativo.demo` | `demo` | `ADMINISTRATIVO` |
| `admin.demo` | `demo` | `ADMINISTRADOR` |

## Pruebas

👤 **Código de pruebas:** Juan Manuel y Mateo.

Las pruebas JUnit se han ejecutado desde la raíz del proyecto mediante:

```bash
mvn clean verify
```

La ejecución del 22 de noviembre de 2026 confirma estos resultados:

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `AutenticacionServiceImplTest` | 14 | 0 | 0 | 0 |
| `ServicioAutenticacionServidorTest` | 4 | 0 | 0 | 0 |
| `LoginGUITest` | 8 | 0 | 0 | 0 |
| **Total** | **26** | **0** | **0** | **0** |

### Diseño de casos de prueba

Casos diseñados con clases de equivalencia, valores límite y conjetura de errores ([PR #40](https://github.com/SheilaCS/ISO2-2026-C201/pull/40)).

**Servidor — `AutenticacionServiceImplTest`**

| Nº | Técnica | Usuario | Clave | Resultado esperado |
|---:|---|---|---|---|
| 1 | Clase válida | `medico.demo` | `demo` | Sesión con rol `MEDICO` |
| 2 | Clase válida | `paciente.demo`, `administrativo.demo`, `admin.demo` | `demo` | Sesión con su rol |
| 3 | Clase no válida (clave) | `medico.demo` | `mal` | Acceso rechazado |
| 4 | Valor límite (clave) | `medico.demo` | `dem` | Acceso rechazado |
| 5 | Valor límite (clave) | `medico.demo` | `demo1` | Acceso rechazado |
| 6 | Valor límite (clave) | `medico.demo` | vacía | Acceso rechazado |
| 7 | Conjetura de errores | `medico.demo` | `DEMO` | Acceso rechazado |
| 8 | Clase no válida (usuario) | `desconocido` | `demo` | Acceso rechazado |
| 9 | Conjetura de errores | `MEDICO.DEMO` | `demo` | Acceso rechazado |
| 10 | Conjetura de errores | ` medico.demo` (espacio delante) | `demo` | Acceso rechazado |
| 11 | Valor límite (usuario) | vacío | `demo` | Acceso rechazado |
| 12 | Dato nulo | `null` | `demo` | Rechazado sin excepción |
| 13 | Dato nulo | `medico.demo` | `null` | Rechazado sin excepción |
| 14 | Conjetura de errores | `medico.demo` | `demo` | La clave recibida no se modifica |

**Cliente — `ServicioAutenticacionServidorTest`** (con un servidor falso)

| Nº | Técnica | Caso | Resultado esperado |
|---:|---|---|---|
| A1 | Clase válida | El servidor devuelve sesión de médico | `SesionUsuario` con `medico.demo` y `MEDICO` |
| A2 | Clase válida | El servidor devuelve cada uno de los 4 roles | El rol llega con su nombre |
| A3 | Clase no válida | El servidor rechaza el acceso | Devuelve `null` |
| A4 | Conjetura de errores | Se envían usuario y clave | El servidor recibe los mismos datos |

**Cliente — `LoginGUITest`** (con un servicio de autenticación falso, [PR #50](https://github.com/SheilaCS/ISO2-2026-C201/pull/50))

| Nº | Técnica | Caso | Resultado esperado |
|---:|---|---|---|
| L1 | Clase válida | `medico.demo` / `demo` | "Acceso correcto: medico.demo (MEDICO)" |
| L2 | Clase no válida (clave) | `medico.demo` / `mal` | "Usuario o contraseña incorrectos." |
| L3 | Valor límite (usuario) | Usuario vacío | Pide rellenar los campos y no llama al servicio |
| L4 | Valor límite (clave) | Clave vacía | Pide rellenar los campos y no llama al servicio |
| L5 | Conjetura de errores | `  medico.demo  ` (espacios alrededor) | Se ignoran los espacios y accede |
| L6 | Conjetura de errores | Tras pulsar el botón | El campo de contraseña queda vacío |
| L7 | Clase válida | Título de la ventana | "SESCAM - Inicio de sesión" |
| L8 | Clase válida | Método `main` | Abre la pantalla visible |

Todas las pruebas usan `@DisplayName` en español y siguen la estructura preparar, ejecutar y comprobar, agrupando comprobaciones relacionadas con `assertAll`.

Se han eliminado `ServicioAutenticacionSimulado` y su clase de pruebas, con tres tests, porque la pantalla ya utiliza el adaptador `ServicioAutenticacionServidor`.

### Clases de equivalencia

La autenticación recibe dos entradas: usuario y contraseña. Las clases se definen según el comportamiento del servicio de demostración.

| Entrada | Clase | Valores representativos | Resultado esperado |
|---|---|---|---|
| Usuario | Válido: paciente | `paciente.demo` | Sesión con rol PACIENTE, si la clave es correcta |
| Usuario | Válido: médico | `medico.demo` | Sesión con rol MEDICO, si la clave es correcta |
| Usuario | Válido: administrativo | `administrativo.demo` | Sesión con rol ADMINISTRATIVO, si la clave es correcta |
| Usuario | Válido: administrador | `admin.demo` | Sesión con rol ADMINISTRADOR, si la clave es correcta |
| Usuario | No válido: no reconocido | `desconocido`, `MEDICO.DEMO`, `" medico.demo"` | Acceso rechazado |
| Usuario | No válido: vacío | `""` | Acceso rechazado |
| Usuario | No válido: nulo | `null` | Acceso rechazado sin excepción |
| Contraseña | Válida | `demo` | Sesión, si el usuario es válido |
| Contraseña | No válida: distinta de la esperada | `mal`, `dem`, `demo1`, `DEMO` | Acceso rechazado |
| Contraseña | No válida: vacía | `char[0]` | Acceso rechazado |
| Contraseña | No válida: nula | `null` | Acceso rechazado sin excepción |

Los cuatro usuarios válidos se distinguen porque producen roles diferentes. Los valores con mayúsculas o espacios se prueban como variantes de usuario no reconocido: el servidor exige coincidencia exacta.

Las claves `dem` y `demo1` comprueban alteraciones de la contraseña esperada; no representan una regla general de longitud mínima o máxima.

### Combinaciones pairwise

Se combinan los cuatro usuarios válidos con la única contraseña válida del servicio de demostración.

Al existir solo dos entradas, cubrir todos los pares equivale a ejecutar el producto completo: **4 usuarios × 1 contraseña = 4 casos**. En este caso pairwise no reduce el número de combinaciones.

| Caso | Usuario | Contraseña | Resultado esperado | Prueba |
|---|---|---|---|---|
| PW1 | `paciente.demo` | `demo` | Sesión PACIENTE | `combinacionesValidas`, ejecución 1 |
| PW2 | `medico.demo` | `demo` | Sesión MEDICO | `combinacionesValidas`, ejecución 2 |
| PW3 | `administrativo.demo` | `demo` | Sesión ADMINISTRATIVO | `combinacionesValidas`, ejecución 3 |
| PW4 | `admin.demo` | `demo` | Sesión ADMINISTRADOR | `combinacionesValidas`, ejecución 4 |

Estos casos se ejecutan mediante `@ParameterizedTest` y `@CsvSource` en `AutenticacionServiceImplPairwiseTest`. Comprueban el identificador, el rol y que la contraseña recibida no se modifica.

### Pruebas de clases no válidas

Cada entrada no válida se prueba manteniendo válida la otra, para evitar que un error oculte otro.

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

**Resultado esperado en todos los casos:** sesión ausente (`Optional.empty()`).

### Corrección del diseño de pruebas

Las combinaciones válidas ya se comprobaban repartidas en las pruebas anteriores. Se han añadido cuatro ejecuciones parametrizadas para hacer explícita su correspondencia con la matriz pairwise.

La corrección se realiza en la rama `hotfix/tests-pairwise-cdu01`. No modifica el código de producción.

### Resultados actualizados del servidor

| Clase | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `AutenticacionServiceImplTest` | 14 | 0 | 0 | 0 |
| `AutenticacionServiceImplPairwiseTest` | 4 | 0 | 0 | 0 |
| **Total servidor** | **18** | **0** | **0** | **0** |

[Insertar captura de la ejecución actualizada del servidor]

### Resultados JUnit — Servidor

14 pruebas superadas, sin fallos, errores ni omisiones.

<img width="940" height="149" alt="image" src="https://github.com/user-attachments/assets/33d756d9-3cdd-4d60-8432-49d19ff3334a" />

### Resultados JUnit — Cliente

12 pruebas superadas (8 de `LoginGUITest` y 4 de `ServicioAutenticacionServidorTest`), sin fallos, errores ni omisiones.

<img width="1034" height="199" alt="image" src="https://github.com/user-attachments/assets/080d4ce2-5824-4242-82f0-5ba8f1536df2" />

La validación se ha realizado mediante `mvn clean verify`. Los cambios están recogidos en las PR [#40](https://github.com/SheilaCS/ISO2-2026-C201/pull/40) y [#50](https://github.com/SheilaCS/ISO2-2026-C201/pull/50).

### Comprobaciones manuales

El equipo ha descrito comprobaciones de los cuatro usuarios y sus roles, una contraseña incorrecta, un usuario desconocido y los campos vacíos.

Las capturas anteriores acreditan las pruebas automatizadas, no las comprobaciones manuales de la pantalla.

### Pruebas de acceso no autorizado

Esta actividad evalúa **RNF-SEG-02** y **RNF-SEG-04** (confidencialidad).

El CDU1 asigna el rol a cada usuario, por lo que se comprueba que nadie obtiene una sesión ni un rol que no le corresponde. El control de las acciones reservadas a cada rol se prueba en los casos de uso que las implementan, como el [CDU4](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Iteraci%C3%B3n-4#pruebas-de-acceso-no-autorizado).

| Intento | Resultado esperado | Resultado obtenido |
|---|---|---|
| Usuario válido con clave incorrecta, incompleta, con un carácter de más o en mayúsculas | Acceso rechazado | ✅ Rechazado |
| Usuario desconocido, en mayúsculas o con espacios | Acceso rechazado | ✅ Rechazado |
| Usuario o clave vacíos o nulos | Acceso rechazado, sin excepción | ✅ Rechazado |
| Cada usuario de prueba con su clave | Sesión solo con su propio rol | ✅ Rol correcto |

**Prueba unitaria:** `AutenticacionServiceImplTest` comprueba los intentos de acceso no válidos (pruebas 3 a 13) y que cada usuario obtiene únicamente su propio rol (prueba 2).

<img width="924" height="166" alt="Prueba unitaria de acceso no autorizado" src="https://github.com/user-attachments/assets/3393a66d-740f-47e6-942a-71b799532303" />

**Comprobación manual:** en la pantalla de inicio de sesión, el usuario `medico.demo` con una contraseña incorrecta obtiene el mensaje "Usuario o contraseña incorrectos." y no se crea la sesión.

<img width="494" height="217" alt="Comprobación manual de acceso no autorizado" src="https://github.com/user-attachments/assets/986cbb8f-0991-4ebb-b848-26f98e8a17c5" />

### Construcción y verificación

La [ejecución de GitHub Actions tras integrar la PR #50](https://github.com/SheilaCS/ISO2-2026-C201/actions/runs/44925390464) finalizó correctamente el 21 de noviembre de 2026 mediante `mvn -B verify`.

**Revisión independiente:**

| PR | Contenido | Revisada y aprobada por | Fecha |
|---|---|---|---|
| [#37](https://github.com/SheilaCS/ISO2-2026-C201/pull/37) | Revisión de tests y eliminación del simulador | Juan Manuel | 15/11/2026 |
| [#40](https://github.com/SheilaCS/ISO2-2026-C201/pull/40) | Ampliación de pruebas (clases de equivalencia y valores límite) | Mateo | 15/11/2026 |
| [#50](https://github.com/SheilaCS/ISO2-2026-C201/pull/50) | Pruebas de la pantalla de inicio de sesión | Sheila | 21/11/2026 |

### Cobertura

El código del CU01 tiene un 100 % de cobertura de líneas y ramas en el servidor y en el cliente. El detalle y las capturas de JaCoCo están en [Informes de Pruebas](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Informes-de-Pruebas).

## Resumen de la Iteración 1

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Juan Manuel, Mateo y Tomás | Documentado | Especificación y análisis textual del caso de uso. |
| Análisis | Tomás; revisión de Juan Manuel y Mateo | Incorporado | Clases de análisis del servidor y del cliente. |
| Diseño | Tomás, Juan Manuel y Mateo | Incorporado | Clases y secuencias del servidor y del cliente. |
| Implementación | Juan Manuel y Mateo | Integrado | Cliente y servidor de demostración incorporados a develop. |
| Pruebas | Juan Manuel y Mateo | Automatizadas superadas | 26 pruebas correctas; 100 % de cobertura del CU01; revisión independiente registrada. |
| Pruebas de acceso no autorizado | Juan Manuel | Realizadas | Intentos con credenciales no válidas rechazados y rol correcto para cada usuario. RNF-SEG-02 y RNF-SEG-04. |

## Horas y costes

⏱️ **Horas previstas (planificación base):** 25 horas.  
💰 **Coste previsto:** 625 € (25 h × 25 €/h).  
📅 **Duración prevista (planificación base):** 4 días laborables.  
**Horas reales:** 15 horas en total entre los tres integrantes.  
**Coste real de personal:** 375 € (15 h × 25 €/h).  
**Duración real:** 6 días.

El esfuerzo real fue 10 horas inferior al previsto, con una diferencia de coste de 250 €. La duración y el esfuerzo se contabilizan por separado.

El código se integró el 6 de noviembre y las pruebas aportadas se ejecutaron el 8 de noviembre, antes del inicio previsto del 9 de noviembre. Este adelanto debe reflejarse en el seguimiento del calendario.

**Pendientes de cierre:** ninguno.

**Seguimiento:** [Issue #9](https://github.com/SheilaCS/ISO2-2026-C201/issues/9).

**Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).