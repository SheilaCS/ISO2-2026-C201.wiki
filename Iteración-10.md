# 🔁 Iteración 10

📅 **Inicio previsto:** 25/11 · **Fin previsto:** 30/11 · **Fin real registrado:** 28/11 (con adelanto) · **Versión:** servidor y cliente 1.9.0 · **Release:** [v1.0.0 (MVP, adelantada)](https://github.com/SheilaCS/ISO2-2026-C201/releases/tag/v1.0.0).

> La iteración se completó dos días antes de su fin previsto: el código se integró el 28/11. Las fechas previstas se mantienen sin cambios, como indica la Planificación. Tras la liberación se completaron las pruebas con casos pairwise y clases de equivalencia en la rama `bugfix/tests-pairwise-cdu10` ([PR #101](https://github.com/SheilaCS/ISO2-2026-C201/pull/101)).

### Horas y costes

⏱️ **Horas previstas:** 23 h.  
💰 **Coste previsto:** 575 € (23 h × 25 €/h).  
📅 **Duración prevista:** 4 días laborables.  
**Horas reales registradas:** 24 h.  
**Coste real registrado:** 600 € (24 h × 25 €/h).  
**Duración real registrada:** 4 días laborables.

## 📌 ¿Qué se ha realizado en la iteración 10?

El requisito funcional RF18 se desarrolla mediante el caso de uso CDU10 – Gestionar roles y permisos, correspondiente a la gestión de los roles de los usuarios y de los permisos de cada rol del Sistema Integral de Radiodiagnóstico e Imagen Médica del SESCAM.

RF18: Gestionar roles y permisos.

Actor principal: Administrador.

Esta iteración forma parte de la fase de Construcción del Proceso Unificado de Desarrollo (PUD). Se han implementado tanto la parte de servidor como la parte de cliente.

Implementación: el servidor expone la interfaz `IRolesService`, implementada por `RolesServiceImpl`, y recibe las peticiones HTTP mediante `GestionRolesHttpServer`. Para guardar los roles y permisos utiliza `RepositorioRoles` y `RepositorioRolesEnMemoria`.

El cliente es una ventana Swing (`GestionRolesGUI`) que valida los datos mediante `ValidacionesRoles` y se comunica con el servidor utilizando `RolesHttpClient`.

Las funcionalidades implementadas permiten listar los usuarios, consultar y cambiar el rol de un usuario, y consultar, conceder y retirar permisos a un rol.

Dependencias: esta iteración depende de la Iteración 1 (RF01, CDU1), Iniciar sesión. Los roles se asignan a usuarios identificados, y el servidor utiliza el servicio de autenticación del CDU1 para comprobar quién realiza cada petición.

---

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#resumen)

---

## Requisitos

👤 **Realizado por:** Tomás Rodríguez Bordallo

### Análisis textual del caso de uso
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/a3ea8478-3fa0-424e-958f-6a0f0bf10558" />

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/3ce2c516-4f0b-47d7-ab99-e47491970a5c" />

## Análisis

👤 **Realizado por:** Tomás Rodríguez Bordallo

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor
<img width="849" height="480" alt="image" src="https://github.com/user-attachments/assets/bac1e44e-4fb0-4dbe-90ce-a392872db016" />

#### Aplicación Cliente
<img width="484" height="567" alt="image" src="https://github.com/user-attachments/assets/d3e6bf02-0c6c-4108-9bd7-15efaad2729f" />

## Diseño

👤 **Realizado por:** Tomás Rodríguez Bordallo

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor
<img width="810" height="371" alt="image" src="https://github.com/user-attachments/assets/b8ba2641-dce7-4526-9809-e8c314696701" />

#### Aplicación Cliente
<img width="1142" height="772" alt="image" src="https://github.com/user-attachments/assets/1aba4ef6-35fe-4c1a-abf4-9db3875cf56f" />

### Vista dinámica – Diagrama de secuencia de diseño

Para cambiar rol:
#### Aplicación Servidor
<img width="100%" alt="cdu10-secuencia-servidor-cambiar-rol" src="https://github.com/user-attachments/assets/005d4917-bac9-4f0b-88fe-5d3391caf4a2" />

#### Aplicación Cliente
<img width="100%" alt="cdu10-secuencia-cliente-cambiar-rol" src="https://github.com/user-attachments/assets/2b3b42b4-e5ea-46d5-907c-aff021570f30" />

## Implementación

👤 **Realizado por:** Juan Manuel Ferrero Martin

La implementación se ha realizado en Java, utilizando una arquitectura cliente-servidor y comunicación mediante HTTP.

### Aplicación Servidor

- **Rama:** feature/cdu10-roles-permisos.
- **Paquete:** `com.sescam.radiodiagnostico.roles`.
- **Interfaz:** `IRolesService`.
- **Implementación:** `RolesServiceImpl`.
- **Servidor HTTP:** `GestionRolesHttpServer`.
- **Interfaz del repositorio:** `RepositorioRoles`.
- **Repositorio en memoria:** `RepositorioRolesEnMemoria`.

El servidor gestiona los roles de los usuarios y los permisos de cada rol.

Permite listar los usuarios, consultar y cambiar el rol de un usuario, y consultar, conceder y retirar permisos a un rol.

El servidor utiliza el servicio de autenticación del CDU1 y solo atiende a los usuarios con el permiso `GESTIONAR_ROLES`.

Los datos se mantienen en memoria, sin necesidad de una base de datos.

El servidor escucha por defecto en `127.0.0.1`, puerto `8091`.

### Reglas de negocio

- Solo se puede consultar o cambiar el rol de usuarios existentes.
- Un administrador no puede cambiar su propio rol.
- El sistema debe conservar al menos un administrador.
- No se puede retirar al rol `ADMINISTRADOR` el permiso `GESTIONAR_ROLES`.
- La comprobación y el cambio se realizan como una sola operación.
- Las operaciones incorrectas deben rechazarse sin modificar los roles ni los permisos.


[Código del servidor HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/servidor/src/main/java/com/sescam/radiodiagnostico/roles/GestionRolesHttpServer.java)

[Código del servicio de roles](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/servidor/src/main/java/com/sescam/radiodiagnostico/roles/RolesServiceImpl.java).

[Código de la interfaz del servicio](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/servidor/src/main/java/com/sescam/radiodiagnostico/roles/IRolesService.java).

[Código de la interfaz del repositorio](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/servidor/src/main/java/com/sescam/radiodiagnostico/roles/RepositorioRoles.java).

[Código del repositorio en memoria](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/servidor/src/main/java/com/sescam/radiodiagnostico/roles/RepositorioRolesEnMemoria.java).


### Operaciones HTTP

| Operación | Método y ruta | Parámetros | Resultado esperado |
|---|---|---|---|
| Listar usuarios | `GET /roles/usuarios` | — | Listado de usuarios |
| Consultar rol | `GET /roles/usuarios` | `usuario` | Rol del usuario |
| Cambiar rol | `PUT /roles/usuarios/{usuario}` | `rol` | Rol cambiado |
| Consultar permisos | `GET /roles/permisos` | `rol` | Permisos del rol |
| Conceder permiso | `POST /roles/permisos/{rol}/{permiso}` | — | Permiso concedido |
| Retirar permiso | `DELETE /roles/permisos/{rol}/{permiso}` | — | Permiso retirado |

El servidor devuelve respuestas HTTP indicando el resultado de cada operación.

Las peticiones con datos incorrectos producen un error 400, las credenciales incorrectas un error 401, los usuarios sin el permiso `GESTIONAR_ROLES` un error 403, los usuarios inexistentes un error 404 y las operaciones que incumplen una regla de negocio un error 409.

### Aplicación Cliente

- **Paquete:** `com.sescam.radiodiagnostico.cliente.roles`.
- **Pantalla:** `GestionRolesGUI`.
- **Validaciones:** `ValidacionesRoles`.
- **Cliente HTTP:** `RolesHttpClient`.

El cliente se ha desarrollado mediante Java Swing.

La ventana "SESCAM - Gestión de roles y permisos" dispone de los siguientes campos:

- Usuario y contraseña del administrador.
- Usuario a gestionar.
- Nuevo rol.
- Rol y permiso.

Las operaciones disponibles son:

1. **Consultar rol:** permite consultar el rol de un usuario.
2. **Cambiar rol:** asigna un nuevo rol a un usuario.
3. **Listar usuarios:** muestra todos los usuarios con su rol.
4. **Ver permisos:** muestra los permisos de un rol.
5. **Conceder permiso:** añade un permiso a un rol.
6. **Retirar permiso:** quita un permiso a un rol.

La interfaz valida los datos antes de enviarlos al servidor.

Los resultados de las operaciones se muestran en el área de texto situada debajo de los botones.

El cliente HTTP se encarga de construir las peticiones y procesar las respuestas recibidas.

[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/roles/GestionRolesGUI.java).

[Código de las validaciones](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/roles/ValidacionesRoles.java).

[Código del cliente HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/roles/RolesHttpClient.java).

### Integración

La Iteración 10 incorpora la funcionalidad de Gestión de roles y permisos, desarrollada tanto en la aplicación cliente como en la aplicación servidor.

El código se desarrolló en la rama `feature/cdu10-roles-permisos` y se integró en `develop` mediante la [PR #79](https://github.com/SheilaCS/ISO2-2026-C201/pull/79).

**Pull Request:** [PR #79](https://github.com/SheilaCS/ISO2-2026-C201/pull/79).

**Commit de integración:** [Añadir identificador del commit].

El módulo de Roles utiliza el servicio de autenticación de la Iteración 1 para identificar al administrador. En esta iteración, el inicio de sesión y los demás servidores siguen utilizando los roles predefinidos; su conexión con la gestión de roles se abordará en una iteración posterior.

Para ejecutar la aplicación, primero se inicia `GestionRolesHttpServer` (método `main`, puerto 8091) y, después, `GestionRolesGUI` para abrir la interfaz gráfica del administrador.

Los enlaces al código permiten consultar las clases implementadas en el repositorio y verificar la correspondencia entre la documentación y la implementación.

---

## Pruebas

👤 **Código de pruebas:** Juan Manuel Ferrero Martin

Las pruebas unitarias y de integración se han implementado mediante JUnit.

Se ejecutan desde la raíz del proyecto con el siguiente comando:

```bash
mvn clean verify
```

### Resultados JUnit

La ejecución de las pruebas de la Iteración 10 ha finalizado correctamente, sin fallos, errores ni pruebas omitidas.

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `RolesServiceImplTest` | 15 | 0 | 0 | 0 |
| `RolesServiceImplPairwiseTest` | 25 | 0 | 0 | 0 |
| `GestionRolesHttpServerTest` | 19 | 0 | 0 | 0 |
| `ValidacionesRolesTest` | 2 | 0 | 0 | 0 |
| `RolesHttpClientTest` | 7 | 0 | 0 | 0 |
| `GestionRolesGUITest` | 9 | 0 | 0 | 0 |
| **TOTAL** | **77** | **0** | **0** | **0** |

### Diseño de casos de prueba

### Clases de equivalencia

**`cambiarRol(administrador, usuario, nuevoRol)`**

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| usuario | Existente (`medico.demo`) · Existente con espacios, valor límite (`"  paciente.demo  "`) | Vacío · Nulo · Inexistente (`nadie.demo`) |
| administrador | `admin.demo` · `administrativo.demo` | El mismo usuario que se modifica |
| nuevoRol | `PACIENTE` · `MEDICO` · `ADMINISTRATIVO` · `ADMINISTRADOR` | Nulo |
| estado | Hay otro administrador | Es el último administrador |

**`concederPermiso` / `retirarPermiso(rol, permiso)`**

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| operación | Conceder · Retirar | — |
| rol | `PACIENTE` · `MEDICO` · `ADMINISTRATIVO` · `ADMINISTRADOR` | Nulo |
| permiso | El rol ya lo tiene · El rol no lo tiene | Nulo · `GESTIONAR_ROLES` del `ADMINISTRADOR` (al retirar) |

### Combinación de los valores de prueba: pairwise

Se combinan por pairwise los valores válidos (16 combinaciones → 8 casos por operación) y cada valor no válido se prueba por separado.

**`cambiarRol`: casos válidos (pairwise)**

| Nº | usuario | administrador | nuevoRol | Resultado esperado |
|---|---|---|---|---|
| CR1 | `medico.demo` | `admin.demo` | PACIENTE | Rol cambiado |
| CR2 | `"  paciente.demo  "` | `administrativo.demo` | PACIENTE | Rol cambiado |
| CR3 | `medico.demo` | `administrativo.demo` | MEDICO | Rol cambiado |
| CR4 | `"  paciente.demo  "` | `admin.demo` | MEDICO | Rol cambiado |
| CR5 | `medico.demo` | `admin.demo` | ADMINISTRATIVO | Rol cambiado |
| CR6 | `"  paciente.demo  "` | `administrativo.demo` | ADMINISTRATIVO | Rol cambiado |
| CR7 | `medico.demo` | `administrativo.demo` | ADMINISTRADOR | Rol cambiado |
| CR8 | `"  paciente.demo  "` | `admin.demo` | ADMINISTRADOR | Rol cambiado |

**`cambiarRol`: un valor no válido cada vez**

| Nº | usuario | administrador | nuevoRol | Resultado esperado |
|---|---|---|---|---|
| CR9 | **`"   "`** | `admin.demo` | MEDICO | Rechazado (datos inválidos) |
| CR10 | **nulo** | `admin.demo` | MEDICO | Rechazado (datos inválidos) |
| CR11 | **`nadie.demo`** | `admin.demo` | MEDICO | Rechazado (usuario no encontrado) |
| CR12 | `medico.demo` | `admin.demo` | **nulo** | Rechazado (datos inválidos) |
| CR13 | `admin.demo` | **`admin.demo`** | MEDICO | Rechazado (no puede cambiar su propio rol) |
| CR14 | `admin.demo` | `medico.demo` | MEDICO, **último administrador** | Rechazado (debe quedar un administrador) |

**Permisos: casos válidos (pairwise)**

| Nº | Operación | Rol | Permiso (¿lo tenía?) | Resultado esperado |
|---|---|---|---|---|
| PE1 | Conceder | PACIENTE | CONSULTAR_HISTORIAL (sí) | Lo sigue teniendo |
| PE2 | Retirar | PACIENTE | GESTIONAR_CITAS (no) | Sigue sin tenerlo |
| PE3 | Conceder | MEDICO | GESTIONAR_AGENDAS (no) | Lo obtiene |
| PE4 | Retirar | MEDICO | REGISTRAR_REALIZACION (sí) | Lo pierde |
| PE5 | Conceder | ADMINISTRATIVO | CONSULTAR_AUDITORIA (no) | Lo obtiene |
| PE6 | Retirar | ADMINISTRATIVO | GESTIONAR_PACIENTES (sí) | Lo pierde |
| PE7 | Conceder | ADMINISTRADOR | CONFIGURAR_PARAMETROS (sí) | Lo sigue teniendo |
| PE8 | Retirar | ADMINISTRADOR | SOLICITAR_PRUEBAS (no) | Sigue sin tenerlo |

**Permisos: un valor no válido cada vez**

| Nº | Operación | Rol | Permiso | Resultado esperado |
|---|---|---|---|---|
| PE9 | Conceder | **nulo** | GESTIONAR_CITAS | Rechazado (datos inválidos) |
| PE10 | Retirar | MEDICO | **nulo** | Rechazado (datos inválidos) |
| PE11 | Retirar | ADMINISTRADOR | **GESTIONAR_ROLES** | Rechazado (operación no permitida) |

**Pruebas que implementan estos casos** (`RolesServiceImplPairwiseTest`)

| Casos | Prueba |
|---|---|
| CR1 a CR8 | `cambiarRolPairwiseValido` (parametrizada, 8 ejecuciones) |
| CR9 a CR12 | `cambiarRolConUnDatoNoValido` (parametrizada, 4 ejecuciones) |
| CR13 | `cambiarRolPropio` |
| CR14 | `cambiarRolUltimoAdministrador` |
| PE1 a PE8 | `permisosPairwiseValido` (parametrizada, 8 ejecuciones) |
| PE9 a PE11 | `permisosConUnDatoNoValido` (parametrizada, 3 ejecuciones) |

Las pruebas se han diseñado utilizando clases de equivalencia, análisis de valores límite y conjetura de errores.

Se comprueban situaciones válidas e incorrectas, incluyendo usuarios inexistentes, datos nulos o vacíos, roles y permisos inexistentes, credenciales incorrectas, accesos sin permiso y errores de conexión.

Las siguientes tablas resumen los escenarios de prueba.

### Servidor — RolesServiceImplTest

| Nº | Técnica | Operación y datos | Resultado esperado |
|---|---|---|---|
| 1 | Clase válida | Consultar el rol de un usuario existente | Rol del usuario |
| 2 | Clase no válida | Consultar un usuario inexistente, vacío o nulo | Rechazado |
| 3 | Clase válida | Cambiar el rol de otro usuario | Rol cambiado |
| 4 | Clase no válida | El administrador cambia su propio rol | Rechazado |
| 5 | Valor límite | El único administrador deja de serlo | Rechazado |
| 6 | Valor límite | Con dos administradores, uno deja de serlo | Aceptado |
| 7 | Clase no válida | Cambiar el rol de un usuario inexistente o sin rol | Rechazado |
| 8 | Clase válida | Conceder un permiso a un rol | Permiso concedido |
| 9 | Clase válida | Retirar un permiso a un rol | Permiso retirado |
| 10 | Clase no válida | Retirar `GESTIONAR_ROLES` al administrador | Rechazado |
| 11 | Dato nulo | Rol o permiso nulos | Rechazado |
| 12 | Clase no válida | Comprobar permiso sin un usuario válido | Sin permiso |
| 13 | Conjetura de errores | Modificar los permisos devueltos | El sistema no cambia |
| 14 | Clase válida | Listar usuarios | Cuatro usuarios con su rol |
| 15 | Valor límite | Rol sin permisos que vuelve a recibir uno | Aceptado |

### Servidor HTTP — GestionRolesHttpServerTest

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Consultar | Clase válida | Consultar un rol y listar usuarios | Listado o rol |
| Cambiar rol | Clase válida | Cambiar el rol de un usuario | Rol cambiado |
| Permisos | Clase válida | Consultar, conceder y retirar permisos | Permisos actualizados |
| Reglas de negocio | Clase no válida | Cambiar su propio rol o retirar `GESTIONAR_ROLES` al administrador | Error 409 |
| Parámetros | Conjetura de errores | Rol o permiso inexistente, datos ausentes, usuario o ruta inexistente | Error 400 o 404 |
| Credenciales | Conjetura de errores | Sin credenciales o credenciales incorrectas | Error 401 |
| Acceso no autorizado | Clase no válida | Médico, paciente y administrativo en las cuatro operaciones (12 casos) | Error 403 sin cambios |
| Permiso concedido | Clase válida | Conceder `GESTIONAR_ROLES` a otro rol | Acceso permitido |

### Cliente — ValidacionesRolesTest

| Nº | Técnica | Dato | Resultado esperado |
|---|---|---|---|
| 1 | Clase válida y no válida | Usuario y contraseña completos, vacíos o nulos | Válido solo si están completos |
| 2 | Clase válida y no válida | Texto obligatorio con contenido, vacío o nulo | Válido solo con contenido |

### Cliente — RolesHttpClientTest

| Grupo | Técnica | Caso | Resultado esperado |
|---|---|---|---|
| Consultar | Clase válida | Consultar un rol y listar usuarios | Petición GET correcta |
| Cambiar rol | Clase válida | Cambiar el rol de un usuario | Petición PUT correcta |
| Permisos | Clase válida | Consultar, conceder y retirar permisos | Peticiones correctas |
| Errores | Clase no válida | Respuestas 401, 403, 404 y 409 | Código y mensaje de error |
| Respuesta | Conjetura de errores | Campos codificados o vacíos | Campos leídos correctamente |
| Comunicación | Conjetura de errores | Error de conexión | Error controlado |
| Constructor | Clase válida | Crear el cliente por defecto | Cliente creado |

### Cliente — GestionRolesGUITest

| Grupo | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| Ventana | Clase válida | Crear la interfaz gráfica | Ventana correcta |
| Datos incorrectos | Clase no válida | Sin credenciales o sin usuario a gestionar | Mensaje de error |
| Cambiar rol | Clase válida | Consultar y cambiar el rol de un usuario | Resultado mostrado |
| Permisos | Clase válida | Listar usuarios y gestionar permisos | Resultado mostrado |
| Rol sin permisos | Valor límite | Ver los permisos de un rol sin permisos | Mensaje indicado |
| Acceso no autorizado | Clase no válida | Usuario sin `GESTIONAR_ROLES` | Error 403 |
| Conexión | Conjetura de errores | Servidor no disponible | Mensaje de error |
| Arranque | Clase válida | Ejecutar método `main` | Interfaz iniciada |

### Cobertura con JaCoCo

#### Aplicación Servidor

| Métrica del paquete `roles` | Resultado |
|---|---:|
| Líneas cubiertas | 210 de 221 |
| Cobertura de líneas | **95,02 %** |
| Cobertura de instrucciones | **96,22 %** |
| Cobertura de ramas | **86,02 %** |

<img width="1150" height="241" alt="Cobertura con JaCoCo del servidor" src="https://github.com/user-attachments/assets/3ff1bfb3-c814-4bf3-9dd4-602ae68e70a9" />

#### Aplicación Cliente

| Métrica del paquete `cliente.roles` | Resultado |
|---|---:|
| Líneas cubiertas | 153 de 156 |
| Cobertura de líneas | **98,08 %** |
| Cobertura de instrucciones | **98,90 %** |
| Cobertura de ramas | **95,65 %** |

<img width="1150" height="221" alt="Cobertura con JaCoCo del cliente" src="https://github.com/user-attachments/assets/7d42f89f-bf34-4142-a7f6-10eeb3154605" />

JaCoCo muestra los porcentajes sin decimales (96 % y 86 % en el servidor; 98 % y 95 % en el cliente); en las tablas se han calculado con decimales a partir de los totales del informe.

### Comprobaciones manuales

Se ha comprobado el funcionamiento de la aplicación mediante la ejecución del servidor y la interfaz gráfica.

Las comprobaciones realizadas incluyen:

1. Arrancar el servidor de Roles.
2. Abrir la interfaz de Gestión de roles y permisos.
3. Listar los usuarios con las credenciales del administrador.
4. Consultar y cambiar el rol de un usuario.
5. Conceder y retirar un permiso a un rol.
6. Comprobar que un usuario sin el permiso `GESTIONAR_ROLES` no puede acceder.

### Construcción y verificación

La aplicación se ha construido y verificado mediante Maven.

La ejecución del comando `mvn clean verify` ha finalizado con `BUILD SUCCESS`.

Los módulos servidor y cliente se han compilado correctamente.


---

## 📊 Resumen de la Iteración 10

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Tomás | Realizado | Análisis textual |
| Análisis | Tomás | Realizado | Diagramas de análisis |
| Diseño | Tomás | Realizado | Diagramas de diseño y secuencia |
| Implementación | Juan Manuel | Implementada | Cliente y servidor HTTP |
| Pruebas | Juan Manuel | Correctas | 77 pruebas JUnit superadas (59 del servidor y 18 del cliente); cobertura de líneas del 95,02 % y del 98,08 % |

**⏱️ Horas previstas:** 23h. **💰 Coste previsto:** 575 €. **📅 Duración prevista:** 4 días laborables.
**⏱️ Horas reales:** 24h. **📅 Duración real:** 4 días laborables. **🔗 Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).

**Seguimiento:** [Issue #19 — Entregar Iteración 10 (RF18)](https://github.com/SheilaCS/ISO2-2026-C201/issues/19).
