# 🔁 Iteración 1

## 📌 ¿Qué se ha realizado en la iteración 1?

El requisito funcional **RF01** se realiza mediante el caso de uso **Iniciar sesión**, asignado al trío formado por Juan Manuel Ferrero, Mateo Bretaño y Tomás Rodríguez.

**RF01:** iniciar sesión mediante SSO corporativo.  
**Actores:** paciente, médico, personal administrativo y administrador.

Forma parte de la fase de elaboración y establece la base de identificación de los usuarios.

**Dependencias:** la integración real con el SSO depende de RF20. Inicialmente utilizamos autenticación simulada y roles predefinidos.

Actualmente está implementada la parte cliente con un servicio simulado. La iteración continúa en desarrollo.

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#-resumen-de-la-iteración-1)

## Requisitos

👤 **Responsables:** Juan Manuel, Mateo y Tomás.

### Análisis textual del caso de uso

| Elemento | Descripción |
|---|---|
| Caso de uso | CU01 — Iniciar sesión. |
| Requisito | RF01. |
| Actores | Todos los tipos de usuario. |
| Objetivo | Identificar al usuario y obtener su rol. |
| Precondición | El usuario no tiene una sesión iniciada en la pantalla. |
| Flujo principal | Introducir credenciales, solicitar autenticación y recibir la sesión si el acceso es correcto. |
| Alternativas | Campos vacíos o credenciales rechazadas. |
| Resultado correcto | El cliente conserva el identificador y el rol recibidos. |
| Alcance inicial | Autenticación simulada; integración real con SSO pendiente. |

Esta especificación debe revisarse conjuntamente antes de cerrar la iteración.

## Análisis

👤 **Responsables:** pendientes de concretar en el reparto del equipo.

Vista estática — Diagrama de clases de análisis.

### Aplicación Servidor

Responsable de comprobar la identidad y determinar el usuario y su rol.

**Pendiente:** completar el análisis e incorporar el diagrama correspondiente.

### Aplicación Cliente

Recoge las credenciales, solicita la autenticación y presenta el resultado.

Se identifican la pantalla de acceso, el servicio de autenticación y los datos de sesión.

**Pendiente:** revisar el análisis e incorporar el diagrama correspondiente.

## Diseño

👤 **Responsables:** pendientes de concretar en el reparto del equipo.

Vista estática — Diagrama de clases de diseño.

### Aplicación Servidor

**Pendiente:** documentar el diseño del servidor y su integración con el cliente.

### Aplicación Cliente

| Elemento | Responsabilidad |
|---|---|
| `LoginGUI` | Mostrar el formulario, validar campos y presentar el resultado. |
| `ServicioAutenticacion` | Definir la operación utilizada por la pantalla. |
| `ServicioAutenticacionSimulado` | Simular la autenticación mientras se prepara la integración. |
| `SesionUsuario` | Conservar el identificador y el rol. |

**Pendiente:** incorporar el diagrama de clases revisado.

### Contrato de autenticación

La interfaz actual del cliente es:

```java
SesionUsuario iniciarSesion(String usuario, char[] clave);
```

- **Entrada:** usuario y contraseña.
- **Acceso correcto:** devuelve una sesión con identificador y rol.
- **Acceso rechazado:** devuelve `null`.

Este contrato sirve como base para coordinar ambas partes. Falta concretar el mecanismo de comunicación con el servidor y completar el tratamiento de entradas inválidas y fallos técnicos.

### Vista dinámica — Diagrama de secuencia de diseño

Flujo previsto:

1. El usuario introduce sus credenciales.
2. La pantalla comprueba que los campos están completos.
3. El cliente solicita la autenticación.
4. El servicio devuelve una sesión o rechaza el acceso.
5. La pantalla muestra el resultado y conserva la sesión si corresponde.

**Pendiente:** incorporar el diagrama de secuencia revisado.

## Implementación

👤 **Realizado por:** Mateo Bretaño — parte cliente.

Se ha implementado el cliente en Java Swing con apoyo de IA. No se ha generado mediante ingeniería directa de Visual Paradigm.

### Aplicación Servidor

**Pendiente:** incorporar la implementación y enlazar su rama y pull request.

### Aplicación Cliente

- **Rama:** `feature/CU01-cliente`.
- **Paquete:** `com.sescam.radiodiagnostico.cliente.autenticacion`.
- **Pull request:** [#34](https://github.com/SheilaCS/ISO2-2026-C201/pull/34).

Funcionalidades implementadas:

- Formulario de usuario y contraseña.
- Validación de campos vacíos.
- Mensajes de acceso correcto e incorrecto.
- Conservación del identificador y rol.
- Separación entre pantalla y servicio mediante una interfaz.

La implementación actual utiliza un servicio simulado:

| Usuario de demostración | Contraseña | Rol |
|---|---|---|
| `medico.demo` | `demo` | `MEDICO` |

Los datos son ficticios. Todavía no existe conexión con la aplicación servidor ni con el SSO corporativo.

## Pruebas

👤 **Preparación y ejecución inicial:** Mateo Bretaño.  
👤 **Revisión y verificación independiente:** pendiente de un compañero.

Las pruebas actuales comprueban el cliente y su simulación, no la integración cliente-servidor.

### Pruebas manuales

| Caso | Resultado esperado |
|---|---|
| Campos vacíos | Solicita completar usuario y contraseña. |
| Credenciales incorrectas | Muestra un mensaje de acceso rechazado. |
| Credenciales de demostración | Muestra acceso correcto con identificador y rol. |

### Pruebas unitarias con JUnit

Clase: `ServicioAutenticacionSimuladoTest`.

| Prueba | Resultado |
|---|---|
| Credenciales correctas | Devuelve la sesión y el rol esperados. |
| Contraseña incorrecta | Devuelve `null`. |
| Usuario desconocido | Devuelve `null`. |

**Resultado local:** 3 pruebas ejecutadas, 0 fallos, 0 errores y 0 omitidas.

Construcción ejecutada desde el POM padre:

```bash
mvn clean verify
```

**Resultado:** `BUILD SUCCESS`.

**Pendiente:** incorporar las evidencias de ejecución, realizar la verificación independiente y probar la integración con el servidor.

## 📊 Resumen de la Iteración 1

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Juan Manuel, Mateo y Tomás | En revisión | Especificación inicial del inicio de sesión. |
| Análisis | Por concretar | Pendiente | Completar y revisar los diagramas de análisis. |
| Diseño | Por concretar | Parcial | Interfaz local del cliente definida; integración y diagramas pendientes. |
| Implementación | Mateo: cliente; servidor por documentar | Parcial | Cliente con autenticación simulada y PR abierta. |
| Pruebas | Mateo: ejecución inicial; revisor por asignar | Parcial | Tres JUnit superadas; verificación independiente e integración pendientes. |

⏱️ **Horas previstas:** consultar la planificación.  
💰 **Coste previsto:** consultar la planificación.  
📅 **Duración prevista:** consultar la planificación.  
**Horas reales:** registrar el tiempo dedicado por cada integrante.  
**Duración real:** completar al cerrar la iteración.

### 🔗 Seguimiento

- [Issue #9 — Entregar Iteración 1 (RF01)](https://github.com/SheilaCS/ISO2-2026-C201/issues/9).
- [Rama del cliente](https://github.com/SheilaCS/ISO2-2026-C201/tree/feature/CU01-cliente).
- [Pull request #34](https://github.com/SheilaCS/ISO2-2026-C201/pull/34).
- [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).

> La iteración no se considera terminada hasta completar la revisión, la integración y las pruebas del caso de uso.