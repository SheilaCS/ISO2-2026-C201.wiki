# 🔁 Iteración 10

## 📌 ¿Qué se ha realizado en la iteración 10?

El requisito funcional RF18 se desarrolla mediante el caso de uso CDU10 – Gestionar roles y permisos, que permite al administrador del Sistema Integral de Radiodiagnóstico e Imagen Médica del SESCAM decidir qué rol tiene cada usuario y qué acciones puede realizar cada rol.

RF18: Gestionar roles y permisos.

Actor principal: Administrador.

Esta iteración forma parte de la fase de Construcción del Proceso Unificado de Desarrollo (PUD) y es la primera de la versión 1.1.0. Se han implementado tanto la parte de servidor como la parte de cliente.

Implementación: el servidor expone la interfaz `IRolesService`, implementada por `RolesServiceImpl`, y recibe las peticiones HTTP mediante `GestionRolesHttpServer`. Los datos se guardan a través de `RepositorioRoles` y `RepositorioRolesEnMemoria`, y las acciones del sistema se representan con el enumerado `Permiso`. Se reutiliza el enumerado `Rol` y el servicio de autenticación del CDU1.

El cliente es una ventana Swing (`GestionRolesGUI`) que valida los datos mediante `ValidacionesRoles` y se comunica con el servidor utilizando `RolesHttpClient`.

Las funcionalidades implementadas permiten listar los usuarios, consultar y cambiar el rol de un usuario, y consultar, conceder y retirar permisos a un rol.

Dependencias: esta iteración depende de la Iteración 1 (RF01, CDU1), Iniciar sesión, porque los roles se asignan a usuarios identificados. A su vez, RF17, RF19 y RF20 dependen de RF18. Hasta esta iteración el sistema usaba cuatro roles predefinidos (paciente, médico, administrativo y administrador).

---

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#-resumen-de-la-iteración-10)

> 📐 **Diagramas:** todos los diagramas se han escrito en PlantUML. El código de cada uno está debajo de su imagen y puede abrirse en [PlantText](https://www.planttext.com), en el plugin de PlantUML de Visual Studio Code o importarse en Visual Paradigm.

---

## Requisitos

👤 **Realizado por:** [completar]

### Diagrama de casos de uso



<!-- Sustituir la línea siguiente por la imagen: arrastra cdu10-casos-de-uso.png al editor de la wiki -->
![cdu10-casos-de-uso](PEGAR_AQUI_cdu10-casos-de-uso.png)

<details>
<summary>Código PlantUML (<code>cdu10-casos-de-uso.puml</code>)</summary>

```plantuml
@startuml cdu10-casos-de-uso
title CDU10 - Gestionar roles y permisos (RF18)
left to right direction
skinparam packageStyle rectangle
skinparam shadowing false

actor "Administrador" as Admin
actor "SSO / Autenticación\n(CDU1)" as Auth <<sistema>>

rectangle "Sistema de Radiodiagnóstico - Gestión de roles y permisos" {
  usecase "Gestionar roles y permisos\n(CDU10 - RF18)" as UC10
  usecase "Listar usuarios" as UC_L
  usecase "Consultar rol de un usuario" as UC_C
  usecase "Cambiar rol de un usuario" as UC_R
  usecase "Consultar permisos de un rol" as UC_P
  usecase "Conceder permiso a un rol" as UC_G
  usecase "Retirar permiso a un rol" as UC_X
  usecase "Comprobar permiso\nGESTIONAR_ROLES" as UC_A
}

Admin --> UC10
UC_L .u.> UC10 : <<extend>>
UC_C .u.> UC10 : <<extend>>
UC_R .u.> UC10 : <<extend>>
UC_P .u.> UC10 : <<extend>>
UC_G .u.> UC10 : <<extend>>
UC_X .u.> UC10 : <<extend>>
UC10 ..> UC_A : <<include>>
UC_A --> Auth
@enduml
```

</details>

### Análisis textual del caso de uso

| Campo | Descripción |
|---|---|
| **Caso de uso** | CDU10 – Gestionar roles y permisos |
| **Requisito** | RF18 |
| **Actor principal** | Administrador |
| **Actor secundario** | Servicio de autenticación (CDU1) |
| **Precondiciones** | El administrador tiene una cuenta válida y su rol tiene el permiso `GESTIONAR_ROLES`. El servidor de roles está en marcha (puerto 8091). |
| **Postcondiciones** | El rol del usuario o los permisos del rol quedan actualizados. Si la operación se rechaza, los roles y permisos no cambian. |

**Flujo principal (cambiar el rol de un usuario):**

1. El administrador abre la pantalla "SESCAM - Gestión de roles y permisos".
2. El administrador introduce su usuario y su contraseña.
3. El administrador indica el usuario que quiere gestionar y elige el nuevo rol.
4. El administrador pulsa "Cambiar rol".
5. El sistema comprueba que los campos obligatorios están completos.
6. El sistema autentica al administrador y comprueba que tiene el permiso `GESTIONAR_ROLES`.
7. El sistema comprueba las reglas de negocio y guarda el nuevo rol.
8. El sistema muestra el mensaje "Rol de *usuario* cambiado a *rol*".

**Flujos alternativos de consulta y permisos:**

- **A1. Consultar rol:** en el paso 4 el administrador pulsa "Consultar rol" y el sistema muestra el rol actual del usuario.
- **A2. Listar usuarios:** el administrador pulsa "Listar usuarios" y el sistema muestra todos los usuarios con su rol.
- **A3. Ver permisos:** el administrador elige un rol, pulsa "Ver permisos" y el sistema muestra sus permisos (o indica que no tiene ninguno).
- **A4. Conceder permiso:** el administrador elige un rol y un permiso, pulsa "Conceder permiso" y el sistema muestra los permisos actualizados.
- **A5. Retirar permiso:** el administrador elige un rol y un permiso, pulsa "Retirar permiso" y el sistema muestra los permisos actualizados.

**Flujos de error:**

| Nº | Situación | Respuesta del sistema |
|---|---|---|
| E1 | Falta el usuario o la contraseña del administrador | "Debes introducir usuario y contraseña." (no se envía la petición) |
| E2 | Falta el usuario a gestionar | "Debes indicar el usuario que quieres gestionar." (no se envía la petición) |
| E3 | Credenciales incorrectas | Error 401 |
| E4 | El usuario autenticado no tiene `GESTIONAR_ROLES` | Error 403 |
| E5 | Rol, permiso o formulario incorrectos | Error 400 |
| E6 | El usuario a gestionar no existe | Error 404 |
| E7 | El administrador intenta cambiar su propio rol | Error 409 |
| E8 | Se intenta dejar el sistema sin administradores | Error 409 |
| E9 | Se intenta retirar `GESTIONAR_ROLES` al rol `ADMINISTRADOR` | Error 409 |
| E10 | El servidor no está disponible | "No se puede conectar con el servidor de roles (puerto 8091)." |

---

## Análisis

👤 **Realizado por:** [completar]

### Vista estática – Diagrama de clases de análisis

#### Aplicación Servidor

<!-- Sustituir la línea siguiente por la imagen: arrastra cdu10-analisis-servidor.png al editor de la wiki -->
![cdu10-analisis-servidor](PEGAR_AQUI_cdu10-analisis-servidor.png)

<details>
<summary>Código PlantUML (<code>cdu10-analisis-servidor.puml</code>)</summary>

```plantuml
@startuml cdu10-analisis-servidor
title CDU10 - Diagrama de clases de análisis (Servidor)
skinparam shadowing false
hide empty members

class GestionRolesHttpServer <<boundary>>
class RolesService <<control>>
class AutenticacionService <<control>> {
  (CDU1)
}
class RepositorioRoles <<entity>>
class Usuario <<entity>> {
  identificador
}
class Rol <<entity>> {
  PACIENTE
  MEDICO
  ADMINISTRATIVO
  ADMINISTRADOR
}
class Permiso <<entity>>

GestionRolesHttpServer --> AutenticacionService : autentica
GestionRolesHttpServer --> RolesService : delega
RolesService --> RepositorioRoles : consulta / guarda
RepositorioRoles "1" o-- "*" Usuario
Usuario "*" --> "1" Rol : tiene
Rol "*" --> "*" Permiso : concede
@enduml
```

</details>

#### Aplicación Cliente

<!-- Sustituir la línea siguiente por la imagen: arrastra cdu10-analisis-cliente.png al editor de la wiki -->
![cdu10-analisis-cliente](PEGAR_AQUI_cdu10-analisis-cliente.png)

<details>
<summary>Código PlantUML (<code>cdu10-analisis-cliente.puml</code>)</summary>

```plantuml
@startuml cdu10-analisis-cliente
title CDU10 - Diagrama de clases de análisis (Cliente)
skinparam shadowing false
allowmixing
hide empty members

actor Administrador
class GestionRolesGUI <<boundary>>
class ValidacionesRoles <<control>>
class RolesHttpClient <<control>>
class "Servidor de roles\n(puerto 8091)" as Servidor <<boundary>>

Administrador -- GestionRolesGUI
GestionRolesGUI --> ValidacionesRoles : valida datos
GestionRolesGUI --> RolesHttpClient : solicita operación
RolesHttpClient ..> Servidor : HTTP
@enduml
```

</details>

---

## Diseño

👤 **Realizado por:** [completar]

### Vista estática – Diagrama de clases de diseño

#### Aplicación Servidor

<!-- Sustituir la línea siguiente por la imagen: arrastra cdu10-diseno-clases-servidor.png al editor de la wiki -->
![cdu10-diseno-clases-servidor](PEGAR_AQUI_cdu10-diseno-clases-servidor.png)

<details>
<summary>Código PlantUML (<code>cdu10-diseno-clases-servidor.puml</code>)</summary>

```plantuml
@startuml cdu10-diseno-clases-servidor
title CDU10 - Diagrama de clases de diseño (Servidor)
skinparam shadowing false
skinparam classAttributeIconSize 0
hide empty members

package "com.sescam.radiodiagnostico.autenticacion (CDU1)" {
  interface IAutenticacionService {
    + iniciarSesion(usuario : String, clave : char[]) : Optional<Sesion>
  }
  class AutenticacionServiceImpl
  class Sesion <<record>> {
    + identificador : String
    + rol : Rol
  }
  enum Rol {
    PACIENTE
    MEDICO
    ADMINISTRATIVO
    ADMINISTRADOR
  }
}

package "com.sescam.radiodiagnostico.roles" {
  class GestionRolesHttpServer {
    - {static} USUARIOS : String = "/roles/usuarios"
    - {static} PERMISOS : String = "/roles/permisos"
    + {static} crearServidor(puerto : int) : HttpServer
    + {static} crearServidor(puerto : int, servicio : IRolesService, autenticacion : IAutenticacionService) : HttpServer
    - {static} atender(peticion : HttpExchange, servicio : IRolesService, administrador : String) : void
    - {static} autenticar(peticion : HttpExchange, autenticacion : IAutenticacionService) : Optional<Sesion>
    - {static} leerFormulario(peticion : HttpExchange) : Map<String,String>
    - {static} responder(peticion : HttpExchange, codigo : int, datos : Map<String,String>) : void
    + {static} main(args : String[]) : void
  }

  interface IRolesService {
    + consultarRol(usuario : String) : Rol
    + listarUsuarios() : Map<String,Rol>
    + cambiarRol(administrador : String, usuario : String, nuevoRol : Rol) : Rol
    + consultarPermisos(rol : Rol) : Set<Permiso>
    + concederPermiso(rol : Rol, permiso : Permiso) : Set<Permiso>
    + retirarPermiso(rol : Rol, permiso : Permiso) : Set<Permiso>
    + tienePermiso(usuario : String, permiso : Permiso) : boolean
  }

  class RolesServiceImpl {
    - repositorio : RepositorioRoles
    + RolesServiceImpl(repositorio : RepositorioRoles)
    - contarAdministradores() : long
    - validarUsuario(usuario : String) : String
    - validarRol(rol : Rol) : void
    - validarPermiso(permiso : Permiso) : void
  }

  interface RepositorioRoles {
    + buscarRol(usuario : String) : Optional<Rol>
    + guardarRol(usuario : String, rol : Rol) : void
    + listarUsuarios() : Map<String,Rol>
    + buscarPermisos(rol : Rol) : Set<Permiso>
    + guardarPermisos(rol : Rol, permisos : Set<Permiso>) : void
  }

  class RepositorioRolesEnMemoria {
    - usuarios : Map<String,Rol>
    - permisos : Map<Rol,Set<Permiso>>
  }

  enum Permiso {
    GESTIONAR_ROLES
    GESTIONAR_PACIENTES
    GESTIONAR_CITAS
    GESTIONAR_AGENDAS
    SOLICITAR_PRUEBAS
    REGISTRAR_REALIZACION
    CONSULTAR_HISTORIAL
    CONSULTAR_MIS_CITAS
    CONFIGURAR_PARAMETROS
    CONSULTAR_AUDITORIA
  }

  class RolesException {
    - codigo : Codigo
    + RolesException(codigo : Codigo, mensaje : String)
    + getCodigo() : Codigo
  }

  enum "RolesException.Codigo" as Codigo {
    DATOS_INVALIDOS
    USUARIO_NO_ENCONTRADO
    OPERACION_NO_PERMITIDA
  }
}

class RuntimeException

IAutenticacionService <|.. AutenticacionServiceImpl
IRolesService <|.. RolesServiceImpl
RepositorioRoles <|.. RepositorioRolesEnMemoria
RuntimeException <|-- RolesException
RolesException +-- Codigo

GestionRolesHttpServer ..> IRolesService : usa
GestionRolesHttpServer ..> IAutenticacionService : autentica (HTTP Basic)
GestionRolesHttpServer ..> Sesion
GestionRolesHttpServer ..> RolesException : traduce a 400/404/409
RolesServiceImpl --> "1" RepositorioRoles : repositorio
RolesServiceImpl ..> RolesException : lanza
RepositorioRolesEnMemoria ..> Rol
RepositorioRolesEnMemoria ..> Permiso
IRolesService ..> Rol
IRolesService ..> Permiso
Sesion --> Rol
@enduml
```

</details>

#### Aplicación Cliente

<!-- Sustituir la línea siguiente por la imagen: arrastra cdu10-diseno-clases-cliente.png al editor de la wiki -->
![cdu10-diseno-clases-cliente](PEGAR_AQUI_cdu10-diseno-clases-cliente.png)

<details>
<summary>Código PlantUML (<code>cdu10-diseno-clases-cliente.puml</code>)</summary>

```plantuml
@startuml cdu10-diseno-clases-cliente
title CDU10 - Diagrama de clases de diseño (Cliente)
skinparam shadowing false
skinparam classAttributeIconSize 0
hide empty members

package "com.sescam.radiodiagnostico.cliente.roles" {
  class GestionRolesGUI {
    - cliente : RolesHttpClient
    - campoUsuario : JTextField
    - campoClave : JPasswordField
    - campoUsuarioGestionado : JTextField
    - rolUsuario : JComboBox<Rol>
    - rolPermisos : JComboBox<Rol>
    - permiso : JComboBox<Permiso>
    - resultado : JTextArea
    + GestionRolesGUI()
    ~ GestionRolesGUI(cliente : RolesHttpClient)
    - consultarRol() : void
    - cambiarRol() : void
    - listarUsuarios() : void
    - verPermisos() : void
    - concederPermiso() : void
    - retirarPermiso() : void
    - comprobarUsuarioGestionado() : boolean
    - ejecutar(operacion : Operacion, mensaje : Function<Map<String,String>,String>) : void
    + {static} main(args : String[]) : void
  }

  interface "GestionRolesGUI.Operacion" as Operacion <<functional>> {
    + ejecutar() : Respuesta
  }

  class RolesHttpClient {
    - urlBase : String
    - http : HttpClient
    - usuario : String
    - clave : String
    + RolesHttpClient()
    + RolesHttpClient(urlBase : String)
    + setCredenciales(usuario : String, clave : String) : void
    + listarUsuarios() : Respuesta
    + consultarRol(usuarioGestionado : String) : Respuesta
    + cambiarRol(usuarioGestionado : String, rol : String) : Respuesta
    + consultarPermisos(rol : String) : Respuesta
    + concederPermiso(rol : String, permiso : String) : Respuesta
    + retirarPermiso(rol : String, permiso : String) : Respuesta
    - enviar(metodo : String, ruta : String, cuerpo : String) : Respuesta
    ~ {static} leerCampos(cuerpo : String) : Map<String,String>
    - {static} codificar(texto : String) : String
  }

  class "RolesHttpClient.Respuesta" as Respuesta <<record>> {
    + codigo : int
    + datos : Map<String,String>
    + correcta() : boolean
    + error() : String
  }

  class ValidacionesRoles <<utility>> {
    + {static} credencialesCompletas(usuario : String, clave : char[]) : boolean
    + {static} textoObligatorio(texto : String) : boolean
  }
}

package "Servidor (enumerados compartidos)" {
  enum Rol
  enum Permiso
}

class JFrame

JFrame <|-- GestionRolesGUI
GestionRolesGUI +-- Operacion
RolesHttpClient +-- Respuesta
GestionRolesGUI --> "1" RolesHttpClient : cliente
GestionRolesGUI ..> ValidacionesRoles : valida
GestionRolesGUI ..> Operacion
GestionRolesGUI ..> Respuesta
GestionRolesGUI ..> Rol
GestionRolesGUI ..> Permiso
RolesHttpClient ..> Respuesta : crea
@enduml
```

</details>

### Vista dinámica – Diagrama de secuencia de diseño

Para cambiar el rol de un usuario (operación que reúne todas las reglas de negocio):

#### Aplicación Servidor

<!-- Sustituir la línea siguiente por la imagen: arrastra cdu10-secuencia-servidor-cambiar-rol.png al editor de la wiki -->
![cdu10-secuencia-servidor-cambiar-rol](PEGAR_AQUI_cdu10-secuencia-servidor-cambiar-rol.png)

<details>
<summary>Código PlantUML (<code>cdu10-secuencia-servidor-cambiar-rol.puml</code>)</summary>

```plantuml
@startuml cdu10-secuencia-servidor-cambiar-rol
title CDU10 - Diagrama de secuencia de diseño (Servidor): cambiar rol
skinparam shadowing false
autonumber

participant "RolesHttpClient" as C
participant ":GestionRolesHttpServer" as S
participant ":IAutenticacionService" as A
participant ":RolesServiceImpl" as R
participant ":RepositorioRolesEnMemoria" as P

C -> S : PUT /roles/usuarios/{usuario}\nAuthorization: Basic ...\nrol=NUEVO_ROL
activate S
S -> S : autenticar(peticion, autenticacion)
S -> A : iniciarSesion(usuario, clave)
activate A
A --> S : Optional<Sesion>
deactivate A

alt credenciales ausentes o incorrectas
  S --> C : 401 Unauthorized\nerror=Credenciales incorrectas.
else sesión válida
  S -> R : tienePermiso(identificador, GESTIONAR_ROLES)
  activate R
  R -> P : buscarRol(identificador)
  R -> P : buscarPermisos(rol)
  R --> S : boolean
  deactivate R

  alt sin permiso GESTIONAR_ROLES
    S --> C : 403 Forbidden\nerror=Acceso reservado a la gestión de roles.
  else con permiso
    S -> S : atender(peticion, servicio, administrador)
    S -> S : leerFormulario(peticion)\nleerRol(rol)
    alt formulario o rol incorrectos
      S --> C : 400 Bad Request
    else datos correctos
      S -> R : cambiarRol(administrador, usuario, nuevoRol)
      activate R
      R -> R : validarUsuario(usuario)\nvalidarRol(nuevoRol)
      alt usuario == administrador
        R --> S : RolesException(OPERACION_NO_PERMITIDA)
        S --> C : 409 Conflict\nerror=Un administrador no puede cambiar su propio rol.
      else otro usuario
        group synchronized (repositorio)
          R -> P : buscarRol(usuario)
          P --> R : Optional<Rol>
          alt usuario inexistente
            R --> S : RolesException(USUARIO_NO_ENCONTRADO)
            S --> C : 404 Not Found
          else es el último ADMINISTRADOR y deja de serlo
            R -> R : contarAdministradores() == 1
            R --> S : RolesException(OPERACION_NO_PERMITIDA)
            S --> C : 409 Conflict\nerror=El sistema debe tener al menos un administrador.
          else cambio permitido
            R -> P : guardarRol(usuario, nuevoRol)
            R --> S : nuevoRol
            deactivate R
            S -> S : responder(200, usuario, rol)
            S --> C : 200 OK\nusuario=...&rol=NUEVO_ROL
          end
        end
      end
    end
  end
end
deactivate S
@enduml
```

</details>

#### Aplicación Cliente

<!-- Sustituir la línea siguiente por la imagen: arrastra cdu10-secuencia-cliente-cambiar-rol.png al editor de la wiki -->
![cdu10-secuencia-cliente-cambiar-rol](PEGAR_AQUI_cdu10-secuencia-cliente-cambiar-rol.png)

<details>
<summary>Código PlantUML (<code>cdu10-secuencia-cliente-cambiar-rol.puml</code>)</summary>

```plantuml
@startuml cdu10-secuencia-cliente-cambiar-rol
title CDU10 - Diagrama de secuencia de diseño (Cliente): cambiar rol
skinparam shadowing false
autonumber

actor Administrador as U
participant ":GestionRolesGUI" as G
participant "ValidacionesRoles" as V
participant ":RolesHttpClient" as H
participant ":GestionRolesHttpServer" as S

U -> G : introduce usuario, contraseña,\nusuario a gestionar y nuevo rol
U -> G : pulsa "Cambiar rol"
activate G
G -> V : textoObligatorio(usuarioGestionado)
V --> G : boolean

alt usuario a gestionar vacío
  G -> G : resultado.setText("Debes indicar el usuario que quieres gestionar.")
else usuario indicado
  G -> G : ejecutar(operacion, mensaje)
  G -> V : credencialesCompletas(usuario, clave)
  V --> G : boolean
  alt credenciales incompletas
    G -> G : resultado.setText("Debes introducir usuario y contraseña.")
  else credenciales completas
    G -> H : setCredenciales(usuario, clave)
    G -> H : cambiarRol(usuarioGestionado, rol)
    activate H
    H -> H : enviar("PUT", "/usuarios/{usuario}", "rol=...")
    H -> S : PUT /roles/usuarios/{usuario}\nAuthorization: Basic ...
    activate S
    S --> H : código HTTP + campos
    deactivate S
    H -> H : leerCampos(cuerpo)
    H --> G : Respuesta(codigo, datos)
    deactivate H
    alt respuesta.correcta()
      G -> G : resultado.setText("Rol de X cambiado a Y.")
    else error 400/401/403/404/409
      G -> G : resultado.setText("Error " + codigo + ": " + error)
    end
  end
  note over G : Si el servidor no responde (IOException):\n"No se puede conectar con el servidor de roles (puerto 8091)."\nAl terminar se borra la contraseña de memoria (Arrays.fill).
end
G --> U : muestra el resultado
deactivate G
@enduml
```

</details>

---

## Implementación

👤 **Realizado por:** Juan Manuel Ferrero

La implementación se ha realizado en Java, utilizando una arquitectura cliente-servidor y comunicación mediante HTTP.

### Aplicación Servidor

- **Rama:** `feature/cdu10-roles-permisos`.
- **Paquete:** `com.sescam.radiodiagnostico.roles`.
- **Interfaz:** `IRolesService`.
- **Implementación:** `RolesServiceImpl`.
- **Servidor HTTP:** `GestionRolesHttpServer`.
- **Interfaz de almacenamiento:** `RepositorioRoles`.
- **Almacenamiento en memoria:** `RepositorioRolesEnMemoria`.
- **Permisos:** enumerado `Permiso`.
- **Errores controlados:** `RolesException` (códigos `DATOS_INVALIDOS`, `USUARIO_NO_ENCONTRADO` y `OPERACION_NO_PERMITIDA`).
- **Reutilizado del CDU1:** `Rol`, `Sesion`, `IAutenticacionService` y `AutenticacionServiceImpl`.

El servidor gestiona los roles de los usuarios y los permisos de cada rol.

Los datos se mantienen en memoria, sin necesidad de una base de datos. El repositorio empieza con los cuatro usuarios de demostración (`paciente.demo`, `medico.demo`, `administrativo.demo` y `admin.demo`) y con los permisos que el sistema ya aplica:

| Rol | Permisos iniciales |
|---|---|
| `PACIENTE` | `CONSULTAR_MIS_CITAS`, `CONSULTAR_HISTORIAL` |
| `MEDICO` | `SOLICITAR_PRUEBAS`, `REGISTRAR_REALIZACION`, `CONSULTAR_HISTORIAL` |
| `ADMINISTRATIVO` | `GESTIONAR_PACIENTES`, `GESTIONAR_CITAS`, `GESTIONAR_AGENDAS` |
| `ADMINISTRADOR` | `GESTIONAR_ROLES`, `CONFIGURAR_PARAMETROS`, `CONSULTAR_AUDITORIA` |

El servidor escucha en `127.0.0.1`, puerto `8091` (se puede cambiar con `-Droles.puerto`). Se eligió este puerto porque del 8080 al 8090 ya los usan otros módulos.

El servidor autentica cada petición con HTTP Basic mediante el servicio del CDU1 y solo atiende a los usuarios cuyo rol tiene el permiso `GESTIONAR_ROLES`. Se comprueba el permiso y no un rol fijo, para que el propio CDU10 sea configurable.

### Reglas de negocio

- Solo se puede consultar o cambiar el rol de usuarios existentes.
- El usuario, el rol y el permiso son obligatorios.
- Un administrador no puede cambiar su propio rol.
- El sistema debe conservar al menos un administrador.
- No se puede retirar al rol `ADMINISTRADOR` el permiso `GESTIONAR_ROLES`.
- La comprobación y el cambio se realizan como una sola operación (bloque `synchronized`), para que dos peticiones simultáneas no dejen el sistema sin administradores.
- Los permisos devueltos son una copia: modificarlos no cambia el sistema.
- Las operaciones rechazadas no modifican los roles ni los permisos.

[Código del servidor HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/servidor/src/main/java/com/sescam/radiodiagnostico/roles/GestionRolesHttpServer.java).

[Código de la interfaz del servicio](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/servidor/src/main/java/com/sescam/radiodiagnostico/roles/IRolesService.java).

[Código del servicio de roles](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/servidor/src/main/java/com/sescam/radiodiagnostico/roles/RolesServiceImpl.java).

[Código de la interfaz del repositorio](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/servidor/src/main/java/com/sescam/radiodiagnostico/roles/RepositorioRoles.java).

[Código del repositorio en memoria](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/servidor/src/main/java/com/sescam/radiodiagnostico/roles/RepositorioRolesEnMemoria.java).

[Código del enumerado de permisos](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/servidor/src/main/java/com/sescam/radiodiagnostico/roles/Permiso.java).

[Código de la excepción](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/servidor/src/main/java/com/sescam/radiodiagnostico/roles/RolesException.java).

### Operaciones HTTP

Todas las rutas requieren la cabecera `Authorization: Basic` de un usuario con el permiso `GESTIONAR_ROLES`. Las respuestas se envían como formulario codificado en UTF-8.

| Operación | Método y ruta | Parámetros | Resultado esperado |
|---|---|---|---|
| Listar usuarios | `GET /roles/usuarios` | — | Usuarios con su rol |
| Consultar rol | `GET /roles/usuarios?usuario=...` | `usuario` | `usuario` y `rol` |
| Cambiar rol | `PUT /roles/usuarios/{usuario}` | `rol` (formulario) | `usuario` y nuevo `rol` |
| Consultar permisos | `GET /roles/permisos?rol=...` | `rol` | `rol` y lista de `permisos` |
| Conceder permiso | `POST /roles/permisos/{rol}/{permiso}` | — | Permisos actualizados |
| Retirar permiso | `DELETE /roles/permisos/{rol}/{permiso}` | — | Permisos actualizados |

| Código | Cuándo se produce |
|---|---|
| 200 | Operación correcta |
| 400 | Datos incorrectos o incompletos (rol o permiso inexistente, falta un campo, formulario mal formado) |
| 401 | Sin credenciales o credenciales incorrectas (incluye la cabecera `WWW-Authenticate`) |
| 403 | El usuario no tiene el permiso `GESTIONAR_ROLES` |
| 404 | Usuario inexistente, o ruta o método no encontrados |
| 409 | Se incumple una regla de negocio |
| 500 | Error interno del servidor |

### Aplicación Cliente

- **Paquete:** `com.sescam.radiodiagnostico.cliente.roles`.
- **Pantalla:** `GestionRolesGUI`.
- **Validaciones:** `ValidacionesRoles`.
- **Cliente HTTP:** `RolesHttpClient` (con el registro `Respuesta`, que guarda el código HTTP y los campos recibidos).

El cliente se ha desarrollado mediante Java Swing.

La ventana "SESCAM - Gestión de roles y permisos" se divide en tres zonas:

- **Administrador:** usuario y contraseña.
- **Rol de un usuario:** usuario a gestionar y nuevo rol (desplegable).
- **Permisos de un rol:** rol y permiso (desplegables).

Las operaciones disponibles son:

1. **Consultar rol:** muestra el rol actual del usuario indicado.
2. **Cambiar rol:** asigna el rol elegido al usuario indicado.
3. **Listar usuarios:** muestra todos los usuarios con su rol.
4. **Ver permisos:** muestra los permisos del rol elegido.
5. **Conceder permiso:** añade el permiso elegido al rol.
6. **Retirar permiso:** quita el permiso elegido al rol.

La interfaz valida los datos antes de enviarlos al servidor, aunque el servidor repite todas las comprobaciones.

Los resultados y los errores (con su código HTTP) se muestran en el área de texto de la parte inferior. Tras cada operación, la contraseña se borra de memoria.

[Código de la pantalla](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/roles/GestionRolesGUI.java).

[Código de las validaciones](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/roles/ValidacionesRoles.java).

[Código del cliente HTTP](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/cliente/src/main/java/com/sescam/radiodiagnostico/cliente/roles/RolesHttpClient.java).

### Integración

La Iteración 10 incorpora la funcionalidad de Gestión de roles y permisos, desarrollada tanto en la aplicación cliente como en la aplicación servidor.

El código se desarrolló en la rama `feature/cdu10-roles-permisos` y se integra en `develop` mediante una pull request.

**Pull Request:** [Añadir número y enlace de la PR].

**Commit de integración:** [Añadir identificador del commit].

**Commits de la rama:**

| Commit | Descripción |
|---|---|
| `9add48c` | feat(RF18): añade el servicio de roles y permisos con sus pruebas |
| `43ad351` | feat(RF18): añade el servidor HTTP de roles y permisos con control de acceso |
| `255ea0b` | feat(RF18): añade el cliente de roles y permisos con sus pruebas |
| `55815f8` | docs(RF18): registra las decisiones de la iteración 10 |

El servidor de roles utiliza el servicio de autenticación del CDU1 para identificar al administrador. No necesita que esté en marcha ningún otro servidor.

**Alcance:** en esta iteración, el inicio de sesión y los demás servidores siguen utilizando los roles predefinidos. Su conexión con la gestión de roles se abordará en una iteración posterior, porque modificar el CDU1 y el control de acceso del resto de servidores afectaría a todos los casos de uso ya integrados.

Para ejecutar la aplicación, primero se inicia `GestionRolesHttpServer` (método `main`, puerto 8091) y después `GestionRolesGUI` para abrir la interfaz gráfica del administrador. Para probarla se puede usar el usuario de demostración `admin.demo`.

---

## Pruebas

👤 **Código de pruebas:** [completar]

Las pruebas unitarias y de integración se han implementado mediante JUnit 5, con `@DisplayName` en español y la estructura preparar, ejecutar y comprobar. Las pruebas del servidor HTTP y del cliente arrancan el servidor real en un puerto libre.

Se ejecutan desde la raíz del proyecto con el siguiente comando:

```bash
mvn clean verify
```

### Resultados JUnit

| Clase de pruebas | Pruebas | Fallos | Errores | Omitidas |
|---|---:|---:|---:|---:|
| `RolesServiceImplTest` | 15 | 0 | 0 | 0 |
| `GestionRolesHttpServerTest` | 19 | 0 | 0 | 0 |
| `ValidacionesRolesTest` | 2 | 0 | 0 | 0 |
| `RolesHttpClientTest` | 7 | 0 | 0 | 0 |
| `GestionRolesGUITest` | 9 | 0 | 0 | 0 |
| **TOTAL** | **52** | **0** | **0** | **0** |

El servidor tiene 34 pruebas (15 del servicio y 19 del servidor HTTP, de las cuales 12 son la prueba parametrizada de acceso no autorizado) y el cliente tiene 18.

<!-- Sustituir por la captura de la ejecución de mvn clean verify -->
![Resultados JUnit](PEGAR_AQUI_CAPTURA_JUNIT.png)

### Diseño de casos de prueba

Las pruebas se han diseñado utilizando clases de equivalencia, análisis de valores límite y conjetura de errores.

Se comprueban situaciones válidas e incorrectas, incluyendo usuarios inexistentes, datos nulos o vacíos, roles y permisos inventados, credenciales incorrectas, accesos sin permiso, las reglas que protegen al administrador y errores de conexión.

### Servidor — RolesServiceImplTest

[Código de las pruebas](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/servidor/src/test/java/com/sescam/radiodiagnostico/roles/RolesServiceImplTest.java).

| Nº | Técnica | Operación y datos | Resultado esperado |
|---|---|---|---|
| R1 | Clase válida | Consultar el rol de `medico.demo`, también con espacios alrededor | `MEDICO` |
| R2 | Clase no válida / dato nulo | Consultar un usuario inexistente, vacío o nulo | `USUARIO_NO_ENCONTRADO` o `DATOS_INVALIDOS` |
| R3 | Clase válida | El administrador cambia `medico.demo` a `ADMINISTRATIVO` | Rol cambiado y conservado |
| R4 | Clase no válida | El administrador cambia su propio rol | `OPERACION_NO_PERMITIDA` |
| R5 | Valor límite | El único administrador deja de serlo | `OPERACION_NO_PERMITIDA` |
| R6 | Valor límite | Con dos administradores, uno deja de serlo | Aceptado |
| R7 | Clase no válida / dato nulo | Cambiar el rol de un usuario inexistente o sin rol | `USUARIO_NO_ENCONTRADO` o `DATOS_INVALIDOS` |
| R8 | Clase válida | Conceder `GESTIONAR_CITAS` a `MEDICO` | El médico obtiene el permiso |
| R9 | Clase válida | Retirar `GESTIONAR_PACIENTES` a `ADMINISTRATIVO` | El administrativo pierde el permiso |
| R10 | Clase no válida | Retirar `GESTIONAR_ROLES` a `ADMINISTRADOR` | Rechazado y el permiso se mantiene |
| R11 | Dato nulo | Rol o permiso nulos al consultar, conceder o retirar | Rechazado |
| R12 | Clase no válida / dato nulo | `tienePermiso` con usuario nulo, vacío o inexistente, o permiso nulo | `false` |
| R13 | Conjetura de errores | Modificar el conjunto de permisos devuelto | El sistema no cambia |
| R14 | Clase válida | Listar usuarios | 4 usuarios de demostración con su rol |
| R15 | Valor límite | Retirar todos los permisos de un rol y volver a conceder uno | Conjunto vacío y después un permiso |

### Servidor HTTP — GestionRolesHttpServerTest

[Código de las pruebas](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/servidor/src/test/java/com/sescam/radiodiagnostico/roles/GestionRolesHttpServerTest.java).

| Nº | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| H1 | Clase válida | El administrador consulta un rol y la lista de usuarios | 200 con los datos |
| H2 | Clase válida | El administrador cambia un rol y lo vuelve a consultar | 200 y cambio conservado |
| H3 | Clase válida | El administrador consulta, concede y retira permisos | 200 con los permisos actualizados |
| H4 | Clase no válida | Cambiar su propio rol y retirar `GESTIONAR_ROLES` al administrador | 409 y los datos no cambian |
| H5 | Clase no válida / conjetura de errores | Rol o permiso inventados, falta `rol`, parámetro mal formado, sin formulario, usuario inexistente y ruta desconocida | 400 o 404 |
| H6 | Conjetura de errores | Sin cabecera, contraseña incorrecta, esquema `Bearer`, Base64 incorrecto y sin separador `:` | 401 con `WWW-Authenticate` |
| H7 (×12) | Clase no válida | `MEDICO`, `PACIENTE` y `ADMINISTRATIVO` intentan las cuatro operaciones (listar, cambiar rol, conceder y retirar) | 403 y los roles y permisos no cambian |
| H8 | Clase válida | Se concede `GESTIONAR_ROLES` a `MEDICO` y el médico vuelve a entrar | Antes 403, después 200 |

### Cliente — ValidacionesRolesTest

[Código de las pruebas](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/cliente/src/test/java/com/sescam/radiodiagnostico/cliente/roles/ValidacionesRolesTest.java).

| Nº | Técnica | Dato | Resultado esperado |
|---|---|---|---|
| V1 | Clase válida / no válida / dato nulo | Usuario y contraseña completos; usuario vacío o nulo; contraseña vacía o nula | Solo es válido el primer caso |
| V2 | Clase válida / no válida / dato nulo | Texto con contenido, solo espacios o nulo | Solo es válido el primer caso |

### Cliente — RolesHttpClientTest

[Código de las pruebas](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/cliente/src/test/java/com/sescam/radiodiagnostico/cliente/roles/RolesHttpClientTest.java).

| Nº | Técnica | Caso | Resultado esperado |
|---|---|---|---|
| C1 | Clase válida | Consultar un rol y listar usuarios | Respuesta correcta |
| C2 | Clase válida | Cambiar el rol de un usuario | Respuesta correcta |
| C3 | Clase válida | Consultar, conceder y retirar permisos | Respuesta correcta |
| C4 | Clase no válida | Usuario inexistente, cambio de su propio rol, usuario sin permiso y sin credenciales | 404, 409, 403 y 401 con el mensaje del servidor |
| C5 | Conjetura de errores | Campos con `&` y tildes codificados, cuerpo vacío, nulo o sin `=` | Campos decodificados correctamente o mapa vacío |
| C6 | Conjetura de errores | Servidor detenido | `IOException` |
| C7 | Clase válida | Constructor por defecto | Se crea sin conectarse |

### Cliente — GestionRolesGUITest

[Código de las pruebas](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/cliente/src/test/java/com/sescam/radiodiagnostico/cliente/roles/GestionRolesGUITest.java).

| Nº | Técnica | Casos | Resultado esperado |
|---|---|---|---|
| P1 | Clase válida | Crear la ventana | Título y mensaje inicial correctos |
| P2 | Clase no válida | Operar sin credenciales | "Debes introducir usuario y contraseña." |
| P3 | Clase no válida | Operar sin usuario a gestionar | "Debes indicar el usuario que quieres gestionar." |
| P4 | Clase válida | Consultar y cambiar el rol de un usuario | Resultado mostrado |
| P5 | Clase válida | Listar usuarios, ver, conceder y retirar permisos | Resultado mostrado |
| P6 | Valor límite | Ver los permisos de un rol que se ha quedado sin ninguno | "El rol ... no tiene permisos." |
| P7 | Clase no válida | Operar con un usuario sin `GESTIONAR_ROLES` | "Error 403: ..." |
| P8 | Conjetura de errores | Servidor no disponible | Mensaje de error de conexión |
| P9 | Clase válida | Ejecutar el método `main` | Pantalla abierta |

### Comprobaciones manuales

Se ha comprobado el funcionamiento de la aplicación mediante la ejecución del servidor y de la interfaz gráfica.

| Nº | Comprobación | Resultado |
|---|---|---|
| 1 | Arrancar `GestionRolesHttpServer` | [completar] |
| 2 | Abrir `GestionRolesGUI` | [completar] |
| 3 | Listar usuarios con `admin.demo` | [completar] |
| 4 | Cambiar el rol de `medico.demo` y consultarlo | [completar] |
| 5 | Conceder y retirar un permiso a un rol | [completar] |
| 6 | Intentar cambiar el propio rol del administrador | [completar] |
| 7 | Entrar con `medico.demo` y comprobar el error 403 | [completar] |
| 8 | Cerrar el servidor y comprobar el mensaje de conexión | [completar] |

### Construcción y verificación

La aplicación se construye y verifica mediante Maven con el comando `mvn clean verify`.

[Completar con el resultado de la ejecución (`BUILD SUCCESS`), el número total de pruebas del proyecto y la cobertura de JaCoCo de los paquetes `roles` y `cliente.roles`.]

---

## 📊 Resumen de la Iteración 10

| Fase | Responsables | Estado | Observaciones |
|---|---|---|---|
| Requisitos | [completar] | Documentado | Diagrama de casos de uso y análisis textual |
| Análisis | [completar] | Documentado | Diagramas de clases de análisis (PlantUML) |
| Diseño | [completar] | Documentado | Diagramas de clases y de secuencia de diseño (PlantUML) |
| Implementación | Juan Manuel | Implementada | Cliente y servidor HTTP en `feature/cdu10-roles-permisos` |
| Pruebas | [completar] | Correctas | 52 pruebas JUnit (34 servidor, 18 cliente) |

⏱️ **Horas previstas — planificación base:** 23 h.  
💰 **Coste previsto — planificación base:** 575 €.  
📅 **Duración prevista — planificación base:** 4 días laborables (del 25 al 30 de noviembre).

⏱️ **Horas reales:** [completar].  
📅 **Duración real:** [completar].

**Seguimiento:** [Issue #19 — Entregar Iteración 10 (RF18)](https://github.com/SheilaCS/ISO2-2026-C201/issues/19).

**Decisiones:** [DECISIONS.md — Iteración 10](https://github.com/SheilaCS/ISO2-2026-C201/blob/55815f8cfe9cee82a2fc04542c74aaf5c4881e24/DECISIONS.md#iteración-10--cdu10-gestionar-roles-y-permisos-rf18).

**Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).
