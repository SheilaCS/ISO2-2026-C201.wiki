# 🔁 Iteración 1

## 📌 ¿Qué se ha realizado en la iteración 1?

El requisito funcional **RF01** se realiza mediante el caso de uso **CDU1 – Iniciar sesión**, desarrollado por el trío formado por Juan Manuel Ferrero, Mateo Bretaño y Tomás Rodríguez. Juanma y Mateo se encargan del código y Tomás de los diagramas.

**RF01:** iniciar sesión mediante SSO corporativo. Actores: paciente, médico, personal administrativo y administrador. Forma parte de la fase de Elaboración y establece la identificación del usuario y la obtención de su rol.

**Implementación:** el servidor expone `IAutenticacionService`, implementada por `AutenticacionServiceImpl`. El cliente utiliza una ventana Swing (`LoginGUI`) y el adaptador `ServicioAutenticacionServidor`. La comunicación se realiza mediante llamadas Java locales, dentro del mismo proceso, sin HTTP.

**Dependencias:** la integración real con el SSO corresponde a RF20. Por ello, inicialmente utilizamos usuarios ficticios y cuatro roles predefinidos. El cliente ya está conectado al servicio de autenticación de demostración del módulo servidor.

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#-resumen-de-la-iteración-1)

## Requisitos

👤 **Responsables:** Juanma, Mateo y Tomás.

### Análisis textual del caso de uso

[Insertar tabla o captura de la especificación del CDU1: actores, precondiciones, flujo principal, alternativas y resultado.]

## Análisis

👤 **Responsable de los diagramas:** Tomás.  
👥 **Revisión conjunta:** Juanma y Mateo.

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor

[Insertar diagrama de clases de análisis del servidor.]

#### Aplicación Cliente

[Insertar diagrama de clases de análisis del cliente.]

## Diseño

👤 **Responsable de los diagramas:** Tomás.  
👥 **Revisión de correspondencia con el código:** Juanma y Mateo.

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor

<img width="1499" height="653" alt="image" src="https://github.com/user-attachments/assets/29104057-cba6-49cb-8fe4-c7a41087267c" />

#### Aplicación Cliente

[Insertar diagrama con LoginGUI, ServicioAutenticacion, ServicioAutenticacionServidor, ServicioAutenticacionSimulado y SesionUsuario.]

### Vista dinámica – Diagrama de secuencia de diseño

#### Aplicación Servidor

[Insertar secuencia de comprobación de credenciales y devolución de sesión o rechazo.]

#### Aplicación Cliente

[Insertar secuencia desde el botón de inicio de sesión, pasando por el adaptador, hasta mostrar la respuesta.]

## Implementación

👤 **Realizado por:** Mateo (cliente) y Juanma (servidor).

El cliente se ha implementado en Java Swing. Ambas partes se han conectado mediante un adaptador, manteniendo separadas la pantalla y la comprobación de credenciales.

### Aplicación Servidor

- **Rama:** `feature/CU01-servidor`.
- **Paquete:** `com.sescam.radiodiagnostico.autenticacion`.
- **Servicio:** `AutenticacionServiceImpl`.

El servidor comprueba las credenciales ficticias y devuelve una sesión con el identificador y el rol. Si rechaza el acceso, devuelve `Optional.empty()`.

[Insertar captura del código del servicio de autenticación del servidor.]

### Aplicación Cliente

- **Rama:** `feature/CU01-cliente`.
- **Paquete:** `com.sescam.radiodiagnostico.cliente.autenticacion`.
- **Pantalla:** `LoginGUI`.
- **Adaptador:** `ServicioAutenticacionServidor`.

El cliente valida los campos vacíos, solicita la autenticación y muestra el resultado. El adaptador convierte la sesión del servidor en `SesionUsuario`, o devuelve `null` si el acceso se rechaza.

[Insertar captura del código del cliente y del adaptador.]

[Insertar captura de la pantalla con acceso correcto.]

### Integración

La rama `feature/CU01-integracion` reúne ambas partes. Las modificaciones se han incorporado a `develop` mediante las PR [#34](https://github.com/SheilaCS/ISO2-2026-C201/pull/34) y [#35](https://github.com/SheilaCS/ISO2-2026-C201/pull/35).

Los usuarios de demostración son:

| Usuario | Contraseña | Rol |
|---|---|---|
| `paciente.demo` | `demo` | `PACIENTE` |
| `medico.demo` | `demo` | `MEDICO` |
| `administrativo.demo` | `demo` | `ADMINISTRATIVO` |
| `admin.demo` | `demo` | `ADMINISTRADOR` |

## Pruebas

👤 **Código de pruebas:** Juanma y Mateo.  
👤 **Comprobación manual de la integración:** Mateo.

Se han ejecutado pruebas unitarias con JUnit y pruebas manuales de la pantalla conectada al servicio del servidor.

| Clase de pruebas | Número |
|---|---:|
| `AutenticacionServiceImplTest` | 5 |
| `ServicioAutenticacionServidorTest` | 2 |
| `ServicioAutenticacionSimuladoTest` | 3 |
| **Total** | **10** |

**Resultado:** 10 pruebas ejecutadas, sin fallos, errores ni pruebas omitidas.

Las pruebas del adaptador utilizan un servidor falso. La conexión con el servicio de demostración se ha comprobado manualmente desde la pantalla.

Se han probado correctamente los cuatro usuarios y sus roles, una contraseña incorrecta, un usuario desconocido y los campos de usuario y contraseña vacíos.

[Insertar capturas de los resultados JUnit del servidor y del cliente.]

[Insertar captura de BUILD SUCCESS.]

[Insertar captura de la pantalla mostrando un acceso rechazado.]

La verificación independiente de las partes debe quedar registrada conforme al reparto y al plan del equipo.

## 📊 Resumen de la Iteración 1

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Juanma, Mateo y Tomás | En revisión | Completar y revisar el análisis textual. |
| Análisis | Tomás | Pendiente de incorporar | Clases de análisis de servidor y cliente. |
| Diseño | Tomás; revisión de Juanma y Mateo | Pendiente de incorporar | Clases y secuencias de diseño. |
| Implementación | Juanma y Mateo | Hecho | Cliente y servidor de demostración integrados en develop. |
| Pruebas | Juanma y Mateo | Ejecutadas | 10 JUnit y ocho casos manuales correctos; completar evidencias y verificación independiente. |

⏱️ **Horas previstas:** consultar la planificación.  
💰 **Coste previsto:** consultar la planificación.  
📅 **Duración prevista:** consultar la planificación.  
**Horas reales:** completar con el registro del equipo.  
**Duración real:** completar al cerrar la iteración.

**Seguimiento:** [Issue #9](https://github.com/SheilaCS/ISO2-2026-C201/issues/9).

**Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).