# 🔁 Iteración 1

## 📅 Seguimiento de la iteración

| Dato | Valor |
|---|---|
| Caso de uso | CDU1 — Iniciar sesión |
| Requisito | RF01 |
| Inicio previsto | 09/11/2026 |
| Fin previsto | 12/11/2026 |
| Inicio real | No registrado; pendiente de confirmar con el equipo |
| Fin real de integración inicial | 06/11/2026 |
| Versión de los módulos asociada en Planificación | Servidor y cliente 1.0.0 |
| Release | v1.0.0 (MVP), publicada el 30/11/2026 |
| Corrección posterior de pruebas | Rama `hotfix/tests-pairwise-cdu01` |

Las fechas previstas se conservan. El fin real corresponde a la integración inicial del caso de uso; las ampliaciones y correcciones posteriores se registran por separado y no modifican retroactivamente la release publicada.

## 📌 ¿Qué se ha realizado en la iteración 1?

El requisito funcional **RF01** se realiza mediante el caso de uso **CDU1 — Iniciar sesión**, desarrollado por Juan Manuel Ferrero, Mateo Bretaño y Tomás Rodríguez.

**RF01:** iniciar sesión mediante SSO corporativo. Actores: paciente, médico, personal administrativo y administrador.

Forma parte de la fase de **Elaboración** y establece la identificación del usuario y la obtención de su rol.

**Implementación:** el servidor expone `IAutenticacionService`, implementada por `AutenticacionServiceImpl`. El cliente utiliza una ventana Swing (`LoginGUI`) y el adaptador `ServicioAutenticacionServidor`. La comunicación se realiza mediante llamadas Java locales dentro del mismo proceso.

**Dependencias y alcance:** la integración real con el SSO corresponde a RF20. En esta iteración se utilizan usuarios ficticios y cuatro roles predefinidos; no se ha implementado el SSO corporativo real.

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#resumen-de-la-iteración-1)
7. [Horas y costes](#horas-y-costes)

---

## Requisitos

👤 **Responsables:** Juan Manuel, Mateo y Tomás.

### Especificación del caso de uso

- **Identificador:** CDU1.
- **Requisito asociado:** RF01.
- **Actores:** paciente, médico, personal administrativo y administrador.
- **Objetivo:** identificar al usuario y obtener su rol para establecer una sesión.
- **Precondición:** pantalla disponible y servicio de autenticación de demostración accesible.
- **Flujo principal:** el usuario introduce sus credenciales; la pantalla valida los campos; el servicio comprueba las credenciales y devuelve una sesión; el cliente la guarda y muestra el identificador y el rol.
- **Alternativas:** si faltan datos, se muestra un aviso sin llamar al servicio; si las credenciales son incorrectas o el usuario es desconocido, se rechaza el acceso; si el servidor recibe datos nulos, devuelve `Optional.empty()`.
- **Postcondición de éxito:** el cliente dispone de una sesión con identificador y rol.
- **Postcondición de rechazo:** el intento no crea una nueva sesión.
- **Tratamiento de la contraseña:** el cliente limpia el array utilizado y vacía el campo de contraseña al finalizar el intento.

### Análisis textual del caso de uso

<img width="1854" height="666" alt="Análisis textual del caso de uso" src="https://github.com/user-attachments/assets/d45c9c99-67c0-4651-bd9e-4b8b465986d2" />

---

## Análisis

👤 **Responsables de los diagramas:** Tomás, Mateo y Juan Manuel.

### Vista estática — Diagramas de clases de análisis

#### Aplicación Servidor

<img width="632" height="158" alt="Clases de análisis del servidor" src="https://github.com/user-attachments/assets/0eb20c76-a946-4fef-b125-03c1600fe3c6" />

#### Aplicación Cliente

<img width="631" height="377" alt="Clases de análisis del cliente" src="https://github.com/user-attachments/assets/761230f4-8268-4693-80a6-8a87887bf8ee" />

---

## Diseño

👤 **Responsables:** Tomás, Juan Manuel y Mateo.  
👥 **Revisión de correspondencia con el código:** Juan Manuel y Mateo.

### Vista estática — Diagramas de clases de diseño

#### Aplicación Servidor

<img width="1175" height="485" alt="Clases de diseño del servidor" src="https://github.com/user-attachments/assets/fd39f0a5-d42e-44ee-bed8-93fccdd96fa9" />

#### Aplicación Cliente

<img width="2048" height="768" alt="Clases de diseño del cliente" src="https://github.com/user-attachments/assets/c798aca3-f75e-413a-8963-74181776c477" />

### Vista dinámica — Diagramas de secuencia de diseño

Los diagramas representan la validación de datos, la aceptación o el rechazo del acceso y la limpieza de la contraseña.

Se obtuvieron mediante ingeniería inversa en Visual Paradigm a partir de una copia simplificada del código para representar las alternativas. El código del proyecto conserva los bloques `try/finally`, que garantizan la limpieza también cuando se producen excepciones.

#### Aplicación Servidor

El servicio recibe usuario y contraseña. Si alguno es nulo, devuelve `Optional.empty()`. En caso contrario, consulta el rol y comprueba las credenciales de demostración.

Si son correctas, crea una sesión con identificador y rol. Si son incorrectas, devuelve `Optional.empty()`. Finalmente, limpia el array de contraseña esperado.

<img width="1372" height="778" alt="Secuencia de diseño del servidor" src="https://github.com/user-attachments/assets/8349cdc8-d1e7-48b5-b219-080963621fe4" />

#### Aplicación Cliente

La pantalla comprueba que los campos estén completos. Si falta alguno, muestra un aviso sin solicitar la autenticación.

Si están completos, llama a `ServicioAutenticacion`. Si el acceso se rechaza, muestra un error. Si se acepta, guarda la sesión y muestra el identificador y el rol.

Finalmente, limpia el array de contraseña y vacía el campo de la pantalla.

<img width="1432" height="787" alt="Secuencia de diseño del cliente" src="https://github.com/user-attachments/assets/c6918e67-3a59-4001-80d7-da81300edd90" />

---

## Implementación

👤 **Realizado por:** Mateo (cliente) y Juan Manuel (servidor).

### Aplicación Servidor

- **Rama inicial:** `feature/CU01-servidor`.
- **Paquete:** `com.sescam.radiodiagnostico.autenticacion`.
- **Interfaz:** `IAutenticacionService`.
- **Implementación:** `AutenticacionServiceImpl`.

El servidor comprueba las credenciales ficticias y devuelve `Optional<Sesion>` cuando el acceso es correcto. Ante un rechazo, devuelve `Optional.empty()`.

[Código del servicio en la versión inicial integrada](https://github.com/SheilaCS/ISO2-2026-C201/blob/4266049cfa11bae5b27b51d451cacb8066ca510a/servidor/src/main/java/com/sescam/radiodiagnostico/autenticacion/AutenticacionServiceImpl.java).

### Aplicación Cliente

- **Rama inicial:** `feature/CU01-cliente`.
- **Paquete:** `com.sescam.radiodiagnostico.cliente.autenticacion`.
- **Pantalla:** `LoginGUI`.
- **Interfaz:** `ServicioAutenticacion`.
- **Adaptador:** `ServicioAutenticacionServidor`.

El cliente valida los campos vacíos, solicita la autenticación y muestra el resultado.

El adaptador convierte `Sesion` en `SesionUsuario`, o devuelve `null` si el acceso se rechaza. El rol del servidor, de tipo `Rol`, se convierte a `String` mediante `name()`.

[Código de la pantalla en la versión inicial integrada](https://github.com/SheilaCS/ISO2-2026-C201/blob/4266049cfa11bae5b27b51d451cacb8066ca510a/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/autenticacion/LoginGUI.java).

[Código del adaptador en la versión inicial integrada](https://github.com/SheilaCS/ISO2-2026-C201/blob/4266049cfa11bae5b27b51d451cacb8066ca510a/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/autenticacion/ServicioAutenticacionServidor.java).

### Integración

La rama `feature/CU01-integracion` reunió ambas partes y se incorporó a `develop` mediante la [PR #35](https://github.com/SheilaCS/ISO2-2026-C201/pull/35), con el commit `4266049`.

Los enlaces anteriores conservan la referencia histórica a esa integración.

| Usuario | Contraseña | Rol |
|---|---|---|
| `paciente.demo` | `demo` | `PACIENTE` |
| `medico.demo` | `demo` | `MEDICO` |
| `administrativo.demo` | `demo` | `ADMINISTRATIVO` |
| `admin.demo` | `demo` | `ADMINISTRADOR` |

Se eliminaron `ServicioAutenticacionSimulado` y sus tres pruebas porque la pantalla pasó a utilizar el adaptador `ServicioAutenticacionServidor`.

---

## Pruebas

👤 **Código de pruebas:** Juan Manuel y Mateo.  
👤 **Corrección de trazabilidad pairwise:** Mateo.

Las pruebas utilizan JUnit, `@DisplayName` en español y comprobaciones de comportamiento. Los casos del adaptador y de la pantalla utilizan servicios falsos para aislar sus responsabilidades.

### Clases de equivalencia del servidor

| Entrada | Clase | Valores representativos | Resultado esperado |
|---|---|---|---|
| Usuario | Válido: paciente | `paciente.demo` | Sesión PACIENTE con clave correcta |
| Usuario | Válido: médico | `medico.demo` | Sesión MEDICO con clave correcta |
| Usuario | Válido: administrativo | `administrativo.demo` | Sesión ADMINISTRATIVO con clave correcta |
| Usuario | Válido: administrador | `admin.demo` | Sesión ADMINISTRADOR con clave correcta |
| Usuario | No reconocido | `desconocido`, `MEDICO.DEMO`, `" medico.demo"` | Acceso rechazado |
| Usuario | Vacío | `""` | Acceso rechazado |
| Usuario | Nulo | `null` | Acceso rechazado sin excepción |
| Contraseña | Válida | `demo` | Sesión si el usuario es válido |
| Contraseña | Incorrecta | `mal`, `dem`, `demo1`, `DEMO` | Acceso rechazado |
| Contraseña | Vacía | `char[0]` | Acceso rechazado |
| Contraseña | Nula | `null` | Acceso rechazado sin excepción |

Los cuatro usuarios válidos se distinguen porque producen roles diferentes.

El servidor exige coincidencia exacta. La pantalla elimina los espacios exteriores del usuario antes de llamar al servicio; por eso un usuario con espacios puede aceptarse desde la pantalla y rechazarse si se envía directamente al servidor.

Las claves `dem` y `demo1` son alteraciones de la contraseña esperada. No representan una regla general de longitud mínima o máxima.

### Combinaciones pairwise

Los factores seleccionados para las combinaciones válidas son:

- **Usuario:** paciente, médico, administrativo y administrador.
- **Contraseña válida:** `demo`.

Con dos factores, cubrir todos los pares equivale al producto completo: **4 × 1 = 4 combinaciones**. Pairwise no reduce casos en este modelo.

| Caso | Usuario | Contraseña | Resultado esperado | Prueba automatizada |
|---|---|---|---|---|
| PW1 | `paciente.demo` | `demo` | Sesión PACIENTE | `combinacionesValidas`, ejecución 1 |
| PW2 | `medico.demo` | `demo` | Sesión MEDICO | `combinacionesValidas`, ejecución 2 |
| PW3 | `administrativo.demo` | `demo` | Sesión ADMINISTRATIVO | `combinacionesValidas`, ejecución 3 |
| PW4 | `admin.demo` | `demo` | Sesión ADMINISTRADOR | `combinacionesValidas`, ejecución 4 |

Estos casos se ejecutan mediante `@ParameterizedTest` y `@CsvSource` en `AutenticacionServiceImplPairwiseTest`.

Comprueban que se crea la sesión, que contiene el identificador y rol correctos y que la contraseña recibida no se modifica.

### Clases no válidas: pruebas independientes

Cada entrada no válida se prueba manteniendo válida la otra para evitar que un error oculte otro.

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

**Resultado esperado en todos los casos:** `Optional.empty()`.

Los tres métodos restantes de la clase original comprueban el acceso correcto del médico, la asignación de los demás roles y que el servicio no modifica la contraseña recibida.

### Cliente — Adaptador

Las pruebas de `ServicioAutenticacionServidorTest` usan un servidor falso.

| Caso | Comprobación | Resultado esperado |
|---|---|---|
| A1 | Conversión de una sesión de médico | Identificador y rol conservados |
| A2 | Conversión de los cuatro roles | El rol llega con su nombre |
| A3 | Rechazo del servidor | El adaptador devuelve `null` |
| A4 | Delegación de credenciales | El servidor recibe los mismos datos |

### Cliente — Pantalla

Las pruebas de `LoginGUITest` utilizan un servicio de autenticación falso.

| Caso | Dato o situación | Resultado esperado |
|---|---|---|
| L1 | Credenciales correctas | Muestra identificador y rol |
| L2 | Contraseña incorrecta | Muestra rechazo |
| L3 | Usuario vacío | Pide completar campos y no llama al servicio |
| L4 | Contraseña vacía | Pide completar campos y no llama al servicio |
| L5 | Usuario con espacios exteriores | Elimina los espacios antes de autenticar |
| L6 | Finalización del intento | Vacía el campo de contraseña |
| L7 | Construcción de la ventana | Título correcto |
| L8 | Método `main` | Abre la pantalla |

### Corrección posterior: pairwise explícito

**Fecha:** 04/12/2026.  
**Rama:** `hotfix/tests-pairwise-cdu01`.

Las combinaciones válidas ya se comprobaban repartidas en las pruebas anteriores. La corrección añade cuatro ejecuciones parametrizadas para hacer explícita su correspondencia con la matriz pairwise.

No modifica el código de producción ni introduce nuevas reglas de autenticación.

La corrección debe registrarse también en `DECISIONS.md` y enlazarse a su PR cuando se cree. La aprobación y la integración se completarán mediante revisión independiente.

### Resultados del servidor tras la corrección

La ejecución aislada comunicada tras añadir la clase pairwise finalizó correctamente:

| Clase | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `AutenticacionServiceImplTest` | 14 | 0 | 0 | 0 |
| `AutenticacionServiceImplPairwiseTest` | 4 | 0 | 0 | 0 |
| **Total servidor** | **18** | **0** | **0** | **0** |

Comando utilizado:

```bash
mvn -pl servidor "-Dtest=AutenticacionServiceImplTest,AutenticacionServiceImplPairwiseTest" test
```

<img width="882" height="197" alt="image" src="https://github.com/user-attachments/assets/ce99edeb-019b-4fa3-81c7-bbdb12eeee87" />
### Evidencias anteriores a la corrección

La ejecución documentada del 22/11/2026 contenía 26 pruebas: 14 del servidor y 12 del cliente.

**Servidor: 14 pruebas originales. Esta captura no incluye las cuatro ejecuciones pairwise añadidas posteriormente.**

<img width="940" height="149" alt="Resultado histórico del servidor: 14 pruebas, anterior a la corrección pairwise" src="https://github.com/user-attachments/assets/33d756d9-3cdd-4d60-8432-49d19ff3334a" />

**Cliente: 12 pruebas, sin cambios en esta corrección.**

| Clase | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `ServicioAutenticacionServidorTest` | 4 | 0 | 0 | 0 |
| `LoginGUITest` | 8 | 0 | 0 | 0 |
| **Total cliente** | **12** | **0** | **0** | **0** |

<img width="1034" height="199" alt="Resultado histórico del cliente: 12 pruebas superadas" src="https://github.com/user-attachments/assets/080d4ce2-5824-4242-82f0-5ba8f1536df2" />

Tras añadir los cuatro casos, el inventario del CDU1 pasa de **26 a 30 ejecuciones**. El resultado actual del conjunto deberá acreditarse ejecutando nuevamente servidor y cliente.

### Pruebas de acceso no autorizado

Esta actividad evalúa **RNF-SEG-02** y **RNF-SEG-04**.

El CDU1 identifica al usuario y asigna su rol. El control de las operaciones reservadas a cada rol se prueba en los casos de uso correspondientes, como [CDU4 — Gestión de pacientes](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Iteraci%C3%B3n-04).

| Intento | Resultado esperado | Evidencia automatizada |
|---|---|---|
| Usuario válido con clave incorrecta | Acceso rechazado | Pruebas de contraseña incorrecta y sus variantes |
| Usuario no reconocido | Acceso rechazado | Pruebas de usuario desconocido, mayúsculas y espacios |
| Usuario o clave vacíos o nulos | Acceso rechazado sin excepción | Pruebas de entradas vacías y nulas |
| Cada usuario válido con `demo` | Sesión con su propio rol | PW1–PW4 y pruebas originales |

<img width="924" height="166" alt="Pruebas originales de acceso no autorizado" src="https://github.com/user-attachments/assets/3393a66d-740f-47e6-942a-71b799532303" />

**Comprobación manual documentada:** `medico.demo` con una contraseña incorrecta obtiene el mensaje «Usuario o contraseña incorrectos.» y no se crea una nueva sesión.

<img width="494" height="217" alt="Comprobación manual de acceso no autorizado" src="https://github.com/user-attachments/assets/986cbb8f-0991-4ebb-b848-26f98e8a17c5" />

### Construcción y revisión independiente

La [ejecución de GitHub Actions tras integrar la PR #50](https://github.com/SheilaCS/ISO2-2026-C201/actions/runs/44925390464) finalizó correctamente el 21/11/2026 mediante `mvn -B verify`. Es una evidencia histórica y no incluye la corrección pairwise actual.

| PR | Contenido | Revisión | Fecha |
|---|---|---|---|
| [#37](https://github.com/SheilaCS/ISO2-2026-C201/pull/37) | Tests y eliminación del simulador | Juan Manuel | 15/11/2026 |
| [#40](https://github.com/SheilaCS/ISO2-2026-C201/pull/40) | Ampliación de pruebas | Mateo | 15/11/2026 |
| [#50](https://github.com/SheilaCS/ISO2-2026-C201/pull/50) | Pruebas de la pantalla | Sheila | 21/11/2026 |
| Corrección pairwise | Cuatro ejecuciones parametrizadas y documentación | Pendiente de PR y revisión independiente | En curso |

### Cobertura

Los informes anteriores documentan un **100 % de cobertura de líneas y ramas** del código de autenticación del servidor y del cliente.

Las capturas están en [Informes de Pruebas](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Informes-de-Pruebas).

La corrección pairwise se justifica por el diseño y la trazabilidad de las combinaciones, no por aumentar la cobertura. Los porcentajes de la nueva ejecución deberán confirmarse con el informe actualizado de JaCoCo.



## Resumen de la Iteración 1

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Juan Manuel, Mateo y Tomás | Documentados | Especificación y análisis textual |
| Análisis | Tomás; revisión de Juan Manuel y Mateo | Incorporado | Diagramas del servidor y del cliente |
| Diseño | Tomás, Juan Manuel y Mateo | Incorporado | Clases y secuencias |
| Implementación | Juan Manuel y Mateo | Integrada | Autenticación de demostración; SSO real fuera del alcance |
| Pruebas originales | Juan Manuel y Mateo | Superadas según evidencias históricas | 26 ejecuciones |
| Corrección pairwise | Mateo | Ejecutada localmente en servidor | 4 ejecuciones nuevas; total servidor 18 |
| Documentación de la corrección | Mateo | En curso | Wiki, DECISIONS y PR |
| Revisión de la corrección | Otro integrante | Pendiente | Aprobar antes del merge |

---

## Horas y costes

⏱️ **Horas previstas de la planificación base:** 25 h.  
💰 **Coste previsto:** 625 € (25 h × 25 €/h).  
📅 **Duración prevista:** 4 días laborables.

**Horas reales registradas de la iteración:** 15 h entre los tres integrantes.  
**Coste real registrado:** 375 € (15 h × 25 €/h).  
**Duración real declarada:** 6 días; pendiente de vincular a las fechas efectivas de trabajo.

El esfuerzo registrado fue 10 horas inferior al previsto, con una diferencia de coste de 250 €.

El código inicial se integró el 06/11/2026 y las primeras pruebas aportadas se ejecutaron el 08/11/2026, antes del inicio previsto del 09/11/2026. Las ampliaciones posteriores se identifican mediante sus PR.

El tiempo de la corrección pairwise del 04/12/2026 se registrará por separado; no se ha añadido una estimación como si fueran horas reales.

**Pendientes de la corrección:** incorporar captura actualizada, registrar DECISIONS, ejecutar la verificación completa y completar la PR con revisión independiente.

**Seguimiento:** [Issue #9 — Iteración 1](https://github.com/SheilaCS/ISO2-2026-C201/issues/9).

**Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).