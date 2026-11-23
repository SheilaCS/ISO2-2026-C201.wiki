# 📦 Inventario de elementos de configuración

> Inventario de la línea base. Se actualiza al cerrar cada iteración y antes de cada auditoría de configuración. Estado a **23/11/2026**, rama `develop`.

## 🎯 Qué recoge

Cada elemento de configuración (CI) lleva un identificador, su ubicación, la iteración que lo produjo y su versión. La auditoría física comprueba que esta lista coincide con lo que hay en el repositorio.

## 🗂️ Estructura del repositorio

| ID | Elemento | Ubicación | Versión actual | Versión a liberar (v1.0.0) |
|---|---|---|---|---|
| CI-01 | POM padre | `pom.xml` | 0.1.0-SNAPSHOT | - |
| CI-02 | Módulo servidor | `servidor/` | 1.0.0 | 1.8.0 |
| CI-03 | Módulo cliente | `cliente/` | 1.0.0 | 1.8.0 |
| CI-04 | Integración continua | `.github/workflows/maven.yml` | – | – |
| CI-05 | Plantilla de issues de casos de uso | `.github/ISSUE_TEMPLATE/caso-de-uso.md` | – | – |
| CI-06 | Registro de decisiones | `DECISIONS.md` | – | – |
| CI-07 | Documentación de requisitos y casos de uso | `docs/wiki/requisitos-y-cu.md` | – | – |
| CI-08 | Diagrama de casos de uso | `docs/diagramas/casos-de-uso.puml` | – | – |
| CI-09 | Documento de trabajo teórico | `ISOFT2-26‑27-ET.01-C201.pdf` | – | – |
| CI-10 | Instrucciones del proyecto | `README.md` | – | – |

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

## 🧪 Pruebas

Las pruebas están en `src/test/java` de cada módulo, en el mismo paquete que la clase probada.

| ID | Elemento | Ubicación | Herramienta |
|---|---|---|---|
| CI-25 | Pruebas del servidor | `servidor/src/test/java/` | JUnit Jupiter 6.1.3, Surefire 3.5.6 |
| CI-26 | Pruebas del cliente | `cliente/src/test/java/` | JUnit Jupiter, ejecución con `xvfb-run` en integración continua |
| CI-27 | Informes de cobertura | `*/target/site/jacoco/` (no versionado) | JaCoCo, mínimo 75 % |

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

## 🔖 Etiquetas y ramas

| Elemento | Estado actual | Previsto |
|---|---|---|
| `develop` | Rama de integración | Se mantiene |
| `main` | Rama de versiones estables | Recibe `release/1.0.0` el 30/11 |
| `v1.0.0` | No creada | Se crea tras la autorización del CCB |
| `release/1.0.0` | No creada | Se crea desde `develop` |

## ✍️ Registro de actualizaciones

| Fecha | Cambio | Responsable |
|---|---|---|
| 23/11/2026 | Primera versión del inventario sobre `develop`  | Sheila C. |