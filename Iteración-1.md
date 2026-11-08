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

👤 **Responsables:** Juan Manuel, Mateo y Tomás.

### Análisis textual del caso de uso

<img width="1854" height="666" alt="image" src="https://github.com/user-attachments/assets/d45c9c99-67c0-4651-bd9e-4b8b465986d2" />

## Análisis

👤 **Responsable de los diagramas:** Tomás.  
👥 **Revisión conjunta:** Juan Manuel y Mateo.

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor

<img width="632" height="158" alt="image" src="https://github.com/user-attachments/assets/0eb20c76-a946-4fef-b125-03c1600fe3c6" />

#### Aplicación Cliente

<img width="631" height="377" alt="image" src="https://github.com/user-attachments/assets/761230f4-8268-4693-80a6-8a87887bf8ee" />

## Diseño

👤 **Responsable de los diagramas:** Tomás, Juan Manuel y Mateo.  
👥 **Revisión de correspondencia con el código:** Juan Manuel y Mateo.

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor

<img width="1175" height="485" alt="image" src="https://github.com/user-attachments/assets/fd39f0a5-d42e-44ee-bed8-93fccdd96fa9" />

#### Aplicación Cliente

<img width="1548" height="580" alt="image" src="https://github.com/user-attachments/assets/e788e339-8402-461d-865a-96ee7484eaed" />

### Vista dinámica – Diagramas de secuencia de diseño

Los diagramas representan el flujo de inicio de sesión del servidor y del cliente, incluyendo la validación de los datos, la aceptación o el rechazo del acceso y la limpieza de la contraseña.

Se han obtenido mediante ingeniería inversa en Visual Paradigm a partir de una copia simplificada del código para representar de forma explícita las alternativas. El código del proyecto conserva los bloques `try/finally`, que garantizan la limpieza también cuando se producen excepciones.

#### Aplicación Servidor

El servicio recibe el usuario y la contraseña. Si alguno es nulo, devuelve `Optional.empty()`. En caso contrario, consulta el rol y comprueba las credenciales de demostración.

Si las credenciales son correctas, crea una sesión con el identificador y el rol del usuario. Si son incorrectas, devuelve `Optional.empty()`. Antes de finalizar la comprobación, limpia el array de contraseña esperado.

<img width="1372" height="778" alt="Captura de pantalla 2026-11-08 165637" src="https://github.com/user-attachments/assets/8349cdc8-d1e7-48b5-b219-080963621fe4" />

#### Aplicación Cliente

La pantalla obtiene el usuario y la contraseña y comprueba que ambos campos estén completos. Si falta alguno, muestra un aviso sin solicitar la autenticación.

Cuando los campos están completos, llama al servicio de autenticación mediante la interfaz `ServicioAutenticacion`. Si el servicio rechaza el acceso, muestra un mensaje de error. Si lo acepta, guarda la sesión y muestra el identificador y el rol del usuario.

Finalmente, limpia el array de contraseña y vacía el campo de contraseña de la pantalla.

<img width="1432" height="787" alt="Captura de pantalla 2026-11-08 165939" src="https://github.com/user-attachments/assets/c6918e67-3a59-4001-80d7-da81300edd90" />
## Implementación

👤 **Realizado por:** Mateo (cliente) y Juan Manuel (servidor).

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

👤 **Código de pruebas:** Juan Manuel y Mateo.  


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

<img width="1168" height="322" alt="Captura de pantalla 2026-11-08 172202" src="https://github.com/user-attachments/assets/29c7de10-6b11-40d6-8b70-99811479b7c6" />
<img width="1132" height="366" alt="Captura de pantalla 2026-11-08 172118" src="https://github.com/user-attachments/assets/493cb2bd-1889-43ff-aff5-4df0123a3b7b" />

La verificación independiente de las partes debe quedar registrada conforme al reparto y al plan del equipo.

## 📊 Resumen de la Iteración 1

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Juan Manuel, Mateo y Tomás | En revisión | Completar y revisar el análisis textual. |
| Análisis | Tomás | Pendiente de incorporar | Clases de análisis de servidor y cliente. |
| Diseño | Tomás; revisión de Juan Manuel y Mateo | Pendiente de incorporar | Clases y secuencias de diseño. |
| Implementación | Juan Manuel y Mateo | Hecho | Cliente y servidor de demostración integrados en develop. |
| Pruebas | Juan Manuel y Mateo | Ejecutadas | 10 JUnit y ocho casos manuales correctos; completar evidencias y verificación independiente. |

⏱️ **Horas previstas:** consultar la planificación.  
💰 **Coste previsto:** consultar la planificación.  
📅 **Duración prevista:** consultar la planificación.  
**Horas reales:** completar con el registro del equipo.  
**Duración real:** completar al cerrar la iteración.

**Seguimiento:** [Issue #9](https://github.com/SheilaCS/ISO2-2026-C201/issues/9).

**Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).