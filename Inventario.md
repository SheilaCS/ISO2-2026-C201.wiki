# 📦 Inventario de elementos de configuración

> Inventario de la línea base. Se actualiza al cerrar cada iteración y antes de cada auditoría de configuración. Estado a **23/11/2026**, rama `develop`.
>
> **Actualización a 30/11/2026**, con la versión **v1.0.0** liberada. Las tablas de cada apartado conservan el estado del 23/11; las altas y cambios posteriores figuran en los bloques «Altas y cambios a 30/11/2026».
>
> **Actualización a 11/12/2026**, con la versión **v1.1.0** liberada. Las altas y cambios posteriores al 30/11 figuran en los bloques «Altas y cambios a 11/12/2026».

## 🎯 Qué recoge

Cada elemento de configuración (CI) lleva un identificador, su ubicación, la iteración que lo produjo y su versión. La auditoría física comprueba que esta lista coincide con lo que hay en el repositorio.

## 🗂️ Estructura del repositorio

| ID | Elemento | Ubicación | Versión actual | Versión a liberar (v1.0.0) |
|---|---|---|---|---|
| CI-01 | POM padre | `pom.xml` | 0.1.0-SNAPSHOT | - |
| CI-02 | Módulo servidor | `servidor/` | 1.0.0 | 1.14.0 |
| CI-03 | Módulo cliente | `cliente/` | 1.0.0 | 1.14.0 |
| CI-04 | Integración continua | `.github/workflows/maven.yml` | – | – |
| CI-05 | Plantilla de issues de casos de uso | `.github/ISSUE_TEMPLATE/caso-de-uso.md` | – | – |
| CI-06 | Registro de decisiones | `DECISIONS.md` | – | – |
| CI-07 | Documentación de requisitos y casos de uso | `docs/wiki/requisitos-y-cu.md` | – | – |
| CI-08 | Diagrama de casos de uso | `docs/diagramas/casos-de-uso.puml` | – | – |
| CI-09 | Documento de trabajo teórico | `ISOFT2-26‑27-ET.01-C201.pdf` | – | – |
| CI-10 | Instrucciones del proyecto | `README.md` | – | – |

### Altas y cambios a 30/11/2026

| ID | Elemento | Ubicación | Cambio | Versión a 30/11/2026 |
|---|---|---|---|---|
| CI-01 | POM padre | `pom.xml` | Versión liberada | 1.0.0 |
| CI-02 | Módulo servidor | `servidor/` | Versión liberada | 1.14.0 |
| CI-03 | Módulo cliente | `cliente/` | Versión liberada | 1.14.0 |
| CI-38 | Evaluación de calidad (PDF) | `Plantilla_Trabajo_Evaluación_de_Calidad_ISOii_v2_0.pdf` | Alta | – |
| CI-39 | Auditoría de configuración v1.0.0 (PDF) | `Plantilla_Trabajo_Auditoría_ISOii_v2_0-2.pdf` | Alta | – |

> Tras la liberación, `develop` pasa a `1.1.0-SNAPSHOT` (módulos `1.15.0-SNAPSHOT`) mediante la rama `chore/siguiente-version-snapshot`.

### Altas y cambios a 11/12/2026

| ID | Elemento | Ubicación | Cambio | Versión a 11/12/2026 |
|---|---|---|---|---|
| CI-01 | POM padre | `pom.xml` | Versión liberada | 1.1.0 |
| CI-02 | Módulo servidor | `servidor/` | Versión liberada | 1.21.0 |
| CI-03 | Módulo cliente | `cliente/` | Versión liberada | 1.21.0 |
| CI-58 | Módulo común (`Rol`, `Sesion`, `IAutenticacionService`, `Permiso` y `Prioridad`) | `comun/` | Alta | 1.21.0 |
| CI-59 | Guía de trabajo | `Plan.md` | Alta | – |
| CI-60 | Manual de usuario (PDF) | `Manual_de_usuario.pdf` | Alta | – |
| CI-61 | Diagrama de componentes (cliente, común y servidor) | Wiki, página [[Organización del proyecto]] | Alta | – |

> El cliente se comunica con el servidor solo por HTTP. Ambos dependen del módulo `comun` y el cliente conserva la dependencia del servidor únicamente en ámbito de pruebas.

## 🧩 Paquetes del servidor

Ubicación común: `servidor/src/main/java/com/sescam/radiodiagnostico/`.

| ID | Paquete | Caso de uso | Iteración | Estado |
|---|---|---|---|---|
| CI-11 | `autenticacion` | CDU1 Inicio de sesión (RF01) | 1 | Integrado |
| CI-12 | `solicitudes` | CDU2 Solicitar prueba diagnóstica (RF06) | 2 | Integrado |
| CI-13 | `citas` | CDU3 Gestionar citas (RF13) | 3 | Integrado |
| CI-14 | `pacientes` | CDU4 Gestión de pacientes (RF12) | 4 | Servidor integrado |
| CI-15 | `parametros` | CDU5 Configurar parámetros (RF17) | 5 | Integrado |
| CI-16 | `agendas` | CDU6 Gestionar agendas (RF14) | 6 | Integrado |
| CI-17 | `miscitas` | CDU9 Gestionar mis citas (RF02) | 9 | Integrado |

### Altas y cambios a 30/11/2026

| ID | Paquete | Caso de uso | Iteración | Estado |
|---|---|---|---|---|
| CI-14 | `pacientes` | CDU4 Gestión de pacientes (RF12) | 4 | Integrado (cambio: cliente integrado en la PR #53) |
| CI-40 | `realizacion` | CDU7 Registrar realización e incidencias (RF10) | 7 | Integrado |
| CI-41 | `informes` | CDU8 Crear y consultar informes e imágenes (RF09) | 8 | Integrado |
| CI-42 | `roles` | CDU10 Gestionar roles y permisos (RF18) | 10 | Integrado |
| CI-43 | `seguridad` | CDU11 Auditoría de actividades y accesos (RF19) | 11 | Integrado |
| CI-44 | `historial` | CDU12 Historial de pruebas (RF04) | 12 | Integrado |
| CI-45 | `notificaciones` | CDU13 Notificaciones y recordatorios (RF03) | 13 | Integrado |
| CI-46 | `estadosolicitudes` | CDU14 Consultar el estado de solicitudes y agendas (RF08) | 14 | Integrado |
| CI-47 | `listasespera` | CDU15 Listas de espera y huecos (RF15) | 15 | Integrado |
| CI-48 | `encuestas` | CDU18 Comunicar incidencias y responder encuestas (RF05) | 18 | Integrado |

### Altas y cambios a 11/12/2026

| ID | Paquete | Caso de uso | Iteración | Estado |
|---|---|---|---|---|
| CI-11 | `autenticacion` | CDU1 Inicio de sesión (RF01) | 1 | Integrado (cambio: servidor HTTP de inicio de sesión en el puerto 8101 y tipos compartidos movidos a `comun`, PR #128) |
| CI-62 | `seguimientos` | CDU16 Prescribir seguimientos (RF07) | 16 | Integrado |
| CI-63 | `seguimientopaciente` | CDU17 Consultar seguimiento (paciente) (RF22) | 17 | Integrado |
| CI-64 | `estadisticas` | CDU19 Estadísticas del médico (RF11) | 19 | Integrado |
| CI-65 | `informesoperativos` | CDU20 Informes operativos (RF16) | 20 | Integrado |
| CI-66 | `estadisticasglobales` | CDU21 Estadísticas globales (RF21) | 21 | Integrado |
| CI-67 | `integraciones` | CDU22 Configurar integraciones (RF20) | 22 | Integrado |

## 🖥️ Paquetes del cliente

Ubicación común: `cliente/src/main/java/com/sescam/radiodiagnostico/cliente/`.

| ID | Paquete | Caso de uso | Iteración | Estado |
|---|---|---|---|---|
| CI-18 | `autenticacion` | CDU1 | 1 | Integrado |
| CI-19 | `solicitudes` | CDU2 | 2 | Integrado |
| CI-20 | `citas` | CDU3 | 3 | Integrado |
| CI-21 | `parametros` | CDU5 | 5 | Integrado |
| CI-22 | `agendas` | CDU6 | 6 | Integrado |
| CI-23 | `miscitas` | CDU9 | 9 | Integrado |
| CI-24 | `pacientes` | CDU4 | 4 | Pendiente de integrar |

### Altas y cambios a 30/11/2026

| ID | Paquete | Caso de uso | Iteración | Estado |
|---|---|---|---|---|
| CI-24 | `pacientes` | CDU4 | 4 | Integrado (cambio: PR #53) |
| CI-49 | `realizacion` | CDU7 | 7 | Integrado |
| CI-50 | `informes` | CDU8 | 8 | Integrado |
| CI-51 | `roles` | CDU10 | 10 | Integrado |
| CI-52 | `seguridad` | CDU11 | 11 | Integrado |
| CI-53 | `historial` | CDU12 | 12 | Integrado |
| CI-54 | `notificaciones` | CDU13 | 13 | Integrado |
| CI-55 | `estadosolicitudes` | CDU14 | 14 | Integrado |
| CI-56 | `listaespera` | CDU15 | 15 | Integrado |
| CI-57 | `encuestas` | CDU18 | 18 | Integrado |

### Altas y cambios a 11/12/2026

| ID | Paquete | Caso de uso | Iteración | Estado |
|---|---|---|---|---|
| CI-18 | `autenticacion` | CDU1 | 1 | Integrado (cambio: `ServicioAutenticacionHttp` sustituye al servicio local y el cliente deja de usar clases del servidor, PR #128) |
| CI-68 | `seguimientos` | CDU16 | 16 | Integrado |
| CI-69 | `seguimientopaciente` | CDU17 | 17 | Integrado |
| CI-70 | `estadisticas` | CDU19 | 19 | Integrado |
| CI-71 | `informesoperativos` | CDU20 | 20 | Integrado |
| CI-72 | `estadisticasglobales` | CDU21 | 21 | Integrado |
| CI-73 | `integraciones` | CDU22 | 22 | Integrado |

## 🧪 Pruebas

Las pruebas están en `src/test/java` de cada módulo, en el mismo paquete que la clase probada.

| ID | Elemento | Ubicación | Herramienta |
|---|---|---|---|
| CI-25 | Pruebas del servidor | `servidor/src/test/java/` | JUnit Jupiter 6.1.3, Surefire 3.5.6 |
| CI-26 | Pruebas del cliente | `cliente/src/test/java/` | JUnit Jupiter, ejecución con `xvfb-run` en integración continua |
| CI-27 | Informes de cobertura | `*/target/site/jacoco/` (no versionado) | JaCoCo, mínimo 75 % |

### Altas y cambios a 30/11/2026

Resultado de `mvn clean verify` sobre `release/1.0.0`:

| ID | Elemento | Pruebas | Fallos | Errores | Omitidas | Cobertura (instrucciones / ramas) |
|---|---|---:|---:|---:|---:|---|
| CI-25 | Pruebas del servidor | 827 | 0 | 0 | 0 | 97 % / 93 % |
| CI-26 | Pruebas del cliente | 641 | 0 | 0 | 0 | 98 % / 94 % |

### Altas y cambios a 11/12/2026

Resultado de `mvn clean verify` sobre `release/1.1.0`:

| ID | Elemento | Pruebas | Fallos | Errores | Omitidas | Cobertura (instrucciones / ramas) |
|---|---|---:|---:|---:|---:|---|
| CI-25 | Pruebas del servidor | 1438 | 0 | 0 | 0 | 95 % / 91 % |
| CI-26 | Pruebas del cliente | 958 | 0 | 0 | 0 | 97 % / 92 % |

> El módulo `comun` solo contiene tipos compartidos y no tiene pruebas propias: se prueba a través del servidor y del cliente.

## 📚 Documentación en la wiki

| ID | Página | Contenido |
|---|---|---|
| CI-28 | Home, Organización del proyecto, Equipo y roles | Información general del proyecto |
| CI-29 | Planificación y Actas de reuniones | Calendario y acuerdos |
| CI-30 | Requisitos y casos de uso | Requisitos funcionales y casos de uso |
| CI-31 | Gestión de configuración | Plan de configuración, versiones y ramas |
| CI-32 | Gestión de calidad y Evaluación de calidad | Plan de calidad y su evaluación |
| CI-33 | Auditoría v1.0.0 | Auditoría de la línea base |
| CI-34 | Informes de pruebas | Resultados y cobertura |
| CI-35 | Decisiones | Resumen de decisiones del proyecto |
| CI-36 | Iteraciones 1 a 6, 8 y 9 | Documentación de cada iteración |
| CI-37 | Liberaciones | Versiones publicadas |

### Altas y cambios a 30/11/2026

| ID | Página | Contenido |
|---|---|---|
| CI-36 | Iteraciones 7 y 10 a 15 y 18 | Documentación de cada iteración (alta de las iteraciones 7, 10, 11, 12, 13, 14, 15 y 18) |
| CI-37 | Liberaciones | Versión v1.0.0 (MVP) liberada el 30/11/2026 |
| CI-29 | Planificación y Actas de reuniones | Tabla de planificación con inicio, fin y versión por iteración; acta del 30/11/2026 |

### Altas y cambios a 11/12/2026

| ID | Página | Contenido |
|---|---|---|
| CI-36 | Iteraciones 16, 17 y 19 a 22 | Documentación de cada iteración (alta de las iteraciones 16, 17, 19, 20, 21 y 22) |
| CI-37 | Liberaciones | Versión v1.1.0 liberada el 11/12/2026 |
| CI-29 | Planificación y Actas de reuniones | Plan revisado hasta la entrega, horas previstas y reales por iteración |
| CI-34 | Informes de pruebas | Cobertura de las iteraciones 18 y 21 |
| CI-75 | Manual de usuario | Manual de usuario del sistema |
| CI-76 | Autoevaluación y experiencia | Diario de proyecto, autoevaluaciones y opinión sobre la asignatura |

## 🔖 Etiquetas y ramas

| Elemento | Estado actual | Previsto |
|---|---|---|
| `develop` | Rama de integración | Se mantiene |
| `main` | Rama de versiones estables | Recibe `release/1.0.0` el 30/11 |
| `v1.0.0` | No creada | Se crea tras la autorización del CCB |
| `release/1.0.0` | No creada | Se crea desde `develop` |

### Altas y cambios a 30/11/2026

| Elemento | Estado a 30/11/2026 | Detalle |
|---|---|---|
| `main` | Con la versión 1.0.0 | Recibió `release/1.0.0` mediante la PR #92 (commit `0bd3421`) |
| `v1.0.0` | Creada el 30/11/2026 | Etiqueta anotada sobre el commit de fusión de la PR #92 |
| `release/1.0.0` | Creada y fusionada | Creada desde `develop` y fusionada en `main` mediante la PR #92 |
| Release de GitHub v1.0.0 | Publicada el 30/11/2026 | Paquetes `servidor-1.14.0.jar` y `cliente-1.14.0.jar` |
| `main` en `develop` | Fusionado el 30/11/2026 | PR #95 |
| `chore/siguiente-version-snapshot` | Abierta | `develop` pasa a `1.1.0-SNAPSHOT` (módulos `1.15.0-SNAPSHOT`) |

### Altas y cambios a 11/12/2026

| Elemento | Estado a 11/12/2026 | Detalle |
|---|---|---|
| `main` | Con la versión 1.1.0 | Recibió `release/1.1.0` |
| `v1.1.0` | Creada el 11/12/2026 | Etiqueta anotada sobre el commit de fusión de la release |
| `release/1.1.0` | Creada y fusionada | Creada desde `develop` y fusionada en `main` |
| Release de GitHub v1.1.0 | Publicada el 11/12/2026 | Paquetes `servidor-1.21.0.jar` y `cliente-1.21.0.jar`, con notas de la versión |
| `main` en `develop` | Fusionado el 11/12/2026 | Vuelta de `main` a `develop` tras la liberación |
| Ramas `bugfix/*` | Renombradas el 07/12/2026 | Nueve ramas que salían de `develop` y se llamaban `hotfix/*` |
| `bugfix/modulo-comun` | Fusionada en `develop` | PR #128: módulo `comun` e inicio de sesión por HTTP |

## ✍️ Registro de actualizaciones

| Fecha | Cambio | Responsable |
|---|---|---|
| 23/11/2026 | Primera versión del inventario sobre `develop`  | Sheila C. |
| 30/11/2026 | Actualización tras la liberación de la v1.0.0: nuevos paquetes de servidor y cliente (CDU4 a CDU18 integrados), versiones de los POM, pruebas, etiqueta, release y ramas | Sheila C. |
| 11/12/2026 | Actualización tras la liberación de la v1.1.0: paquetes de servidor y cliente de los CDU16, 17 y 19 a 22, módulo común e inicio de sesión por HTTP (PR #128), versiones de los POM, pruebas, etiqueta, release y ramas | Sheila C. |