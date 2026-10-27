RF, actores, casos de uso y diagramas
# 📑 Requisitos y casos de uso — SESCAM Radiodiagnóstico

> Documentación de la fase de Inicio (Iteración 0, PUD).

## 👤 1. Actores del sistema

### 1.1 Actores humanos

| Actor 👩‍💼👨‍💼| Descripción 📝|
|-------|-------------|
| Paciente | Usuario básico que consulta y gestiona sus citas, notificaciones e informes |
| Médico | Profesional sanitario que prescribe pruebas, gestiona seguimientos y consulta informes |
| Personal Administrativo / Admisión | Gestiona altas, citas, agendas, listas de espera y estadísticas operativas |
| Administrador del Sistema | Configura parámetros, roles, auditoría e integraciones externas |

### 1.2 Actores de tipo sistema

| Actor 💻 | Descripción 📝|
|-------|-------------|
| SSO corporativo | Servicio central de inicio de sesión único |
| Historia Clínica Electrónica (HCE) | Sistema externo con datos clínicos del paciente |
| Sistema de Admisión | Sistema de gestión de pacientes del hospital |
| Plataforma RIS/PACS | Sistema de imágenes médicas (DICOM, HL7, FHIR) |
| Temporizador | Actor de tipo sistema que dispara recordatorios y seguimientos |

## ✅ 2. Requisitos funcionales

| RF ✅| Descripción 📝| Actor 👤|
|----|-------------|-------|
| RF01 | Iniciar sesión mediante SSO corporativo | Todos |
| RF02 | Consultar y gestionar citas programadas (confirmar, cambiar, cancelar) | Paciente |
| RF03 | Recibir notificaciones y recordatorios de citas, preparación e informes | Paciente, Médico |
| RF04 | Consultar el historial de pruebas realizadas | Paciente, Médico |
| RF05 | Comunicar incidencias y responder encuestas de satisfacción | Paciente |
| RF06 | Solicitar/prescribir pruebas diagnósticas con indicación clínica y prioridad (urgente, preferente, ordinario) | Médico |
| RF07 | Prescribir pruebas de seguimiento periódicas, generando automáticamente la necesidad de nuevas citas | Médico |
| RF08 | Consultar el estado de solicitudes y agendas disponibles | Médico |
| RF09 | Crear y consultar informes e imágenes de pacientes | Médico |
| RF10 | Registrar la realización de la prueba e incidencias | Médico |
| RF11 | Consultar estadísticas de solicitudes (tiempos, recursos, adherencia) | Médico |
| RF12 | Alta, modificación y baja de pacientes | Administrativo |
| RF13 | Gestionar citas (asignar, reprogramar, cancelar) a partir de las solicitudes médicas | Administrativo |
| RF14 | Gestionar las agendas de los médicos | Administrativo |
| RF15 | Gestionar listas de espera, prioridades y huecos | Administrativo |
| RF16 | Generar informes operativos (ocupación, esperas, cancelaciones) | Administrativo |
| RF17 | Configurar parámetros del sistema (tipos de prueba, protocolos, horarios) | Administrador |
| RF18 | Gestionar roles y permisos | Administrador |
| RF19 | Auditoría de actividades y accesos a datos clínicos | Administrador |
| RF20 | Configurar integraciones con SSO, HCE, admisión y RIS/PACS | Administrador |
| RF21 | Generar estadísticas globales y reportes de uso | Administrador |
| RF22 | Consultar información sobre pruebas de seguimiento y revisiónes periódicas | Paciente |

>  **Decisión D-005 (a registrar):** las viñetas de "consulta y gestión" se han separado en dos RF (consulta y acción) porque implican casos de uso distintos con distintos permisos.

## 🔗 3. Dependencias entre requisitos
Un requisito depende de otro cuando este necesita datos o funcionalidades que aporta otro. Como seguimos la correspondencia 1 RF : 1 CU : 1 iteración, estas dependencias condicionan el orden de las iteraciones.

### 3.1 Dependencias transversales

| Requisito | Afecta a | Motivo |
|-----------|----------|--------|
| RF01 Inicio de sesión (SSO) | Todos los demás | Identifica al usuario y su rol antes de cualquier acción |
| RF18 Roles y permisos | RF17, RF19, RF20 y control de acceso de todos los RF | Define qué puede hacer cada actor |
| RF19 Auditoría | Todos los RF que acceden a datos clínicos | Registra los accesos (requisito de seguridad) |

### 3.2 Dependencias entre requisitos

| RF | Descripción | Depende de | Motivo |
|----|-------------|------------|--------|
| RF01 | Iniciar sesión (SSO) | RF20 | La integración real con el SSO se configura en RF20; antes se puede simular |
| RF02 | Gestionar mis citas | RF13 | Solo se pueden gestionar citas que ya existan |
| RF03 | Notificaciones y recordatorios | RF13, RF09 | Se notifica sobre citas e informes |
| RF04 | Historial de pruebas | RF10, RF12 | Necesita pacientes y pruebas realizadas registradas |
| RF05 | Incidencias y encuestas | RF02, RF10 | Se refieren a una cita o una prueba realizada |
| RF06 | Solicitar prueba diagnóstica | RF12, RF17 | Necesita un paciente y el catálogo de tipos de prueba |
| RF07 | Prescribir seguimientos | RF06, RF13 | Amplía RF06 y genera necesidad de nuevas citas |
| RF08 | Estado de solicitudes y agendas | RF06, RF13, RF14 | Consulta solicitudes, citas y agendas |
| RF09 | Informes e imágenes | RF06, RF10 | El informe se asocia a una prueba realizada |
| RF10 | Registrar realización e incidencias | RF06, RF13 | Se registra sobre una prueba solicitada y citada |
| RF11 | Estadísticas del médico | RF06, RF10, RF13 | Agrega datos de solicitudes, citas y realización |
| RF12 | Gestión de pacientes | RF01 | Solo personal autenticado y autorizado |
| RF13 | Gestionar citas | RF06, RF12, RF14 | Necesita solicitud, paciente y huecos de agenda |
| RF14 | Gestionar agendas | RF17 | Usa los horarios y recursos configurados |
| RF15 | Listas de espera y huecos | RF06, RF13, RF14 | Gestiona solicitudes sin cita y huecos libres |
| RF16 | Informes operativos | RF13, RF14, RF15 | Agrega ocupación, esperas y cancelaciones |
| RF17 | Configurar parámetros | RF18 | Solo el administrador debe poder modificarlos |
| RF18 | Roles y permisos | RF01 | Los roles se asignan a usuarios identificados |
| RF19 | Auditoría | RF18 | Necesita saber quién y con qué rol accede |
| RF20 | Configurar integraciones | RF18 | Acción restringida al administrador |
| RF21 | Estadísticas globales | RF11, RF16, RF19 | Consolida datos de otros módulos de análisis |
| RF22 | Consultar seguimiento (paciente) | RF07 | Solo existe información si se ha prescrito seguimiento |

### 3.3 Decisiones y suposiciones

- Hasta que se implemente RF18, se asumen roles **predefinidos** (paciente, médico, administrativo, administrador).
- Hasta que se implemente RF20, el SSO se **simula** con un servicio de autenticación local.
- Las dependencias hacia iteraciones posteriores se resuelven con **interfaces y simulaciones (*mocks*)**, siguiendo la programación orientada a interfaces.

## 📊 4. Diagrama general de casos de uso

Ver `docs/diagramas/casos-de-uso.puml`.

## 📋 5. Casos de uso priorizados por fases del PUD

Aplicamos la simplificación del enunciado: **1 RF = 1 CU = 1 iteración**.

| Iteración | Fase PUD | Caso de uso | Prioridad | Justificación |
|-----------|----------|-------------|-----------|---------------|
| It0 | Inicio | Visión, requisitos, planificación (este documento) | — | Fija el alcance |
| It1 | Elaboración | CU01 Iniciar sesión (SSO) | 1 | Establece la arquitectura de seguridad |
| It2 | Elaboración | CU06 Solicitar prueba diagnóstica | 2 | Entidad central del sistema |
| It3 | Elaboración | CU13 Gestionar citas | 3 | Depende de CU06 |
| It4 | Construcción | CU02 Gestionar mis citas (paciente) | 4 | Vista del paciente |
| It5 | Construcción | CU09 Crear y consultar informes | 5 | Entidad clínica clave |
| It6 | Construcción | CU14 Gestionar agendas de médicos | 6 | Soporte a CU13 |
| It7 | Construcción | CU07 Prescribir seguimientos | 7 | Amplía CU06 |
| It8 | Construcción | CU10 Registrar realización e incidencias | 8 | Cierra el flujo clínico |
| It9 | Construcción | CU12 Gestionar pacientes (CRUD) | 9 | Soporte de admisión |
| It10 | Construcción | CU15 Gestionar listas de espera | 10 | Optimiza recursos |
| It11 | Construcción | CU03 Notificaciones y recordatorios | 11 | Experiencia del paciente |
| It12 | Construcción | CU04 Consultar historial | 12 | Consulta de paciente |
| It13 | Construcción | CU17 Configurar parámetros | 13 | Administración |
| It14 | Construcción | CU18 Gestionar roles y permisos | 14 | Administración |
| It15 | Construcción | CU19 Auditoría | 15 | Seguridad |
| It16 | Construcción | CU20 Configurar integraciones | 16 | Arquitectura |
| It17 | Construcción | CU11 Estadísticas del médico | 17 | Análisis |
| It18 | Construcción | CU16 Informes operativos | 18 | Análisis |
| It19 | Construcción | CU21 Estadísticas globales | 19 | Análisis |
| It20 | Construcción | CU05 Encuestas de satisfacción | 20 | Calidad |
| It21 | Construcción | CU08 Consultar estado de solicitudes | 21 | Soporte médico |
| It22 | Construcción | CU22 Consultar seguimiento y revisiónes periódicas (paciente) | 22 | Vista del paciente |
| ItN | Transición | Integración, despliegue, manual | — | Cierre del proyecto |

**Costes por iteración** (según enunciado):
- It0 = 1000 €
- ItN = 2000 €
- It1..It21 = a estimar por el equipo (RADIT).

>  **Trazabilidad:** cada CU tendrá su rama `feature/CUxx-nombre` y su issue correspondiente, según el modelo Git Flow acordado (ver `DECISIONS.md`).


## 🎯 Criterios de calidad

Al realizar un análisis del proyectos, hemos decidido elegir aplicar aquellos criterios de calidad más adecuados en base al contexto médico relacionado con pacientes. 

### 🛡️ Seguridad: 

Es el concepto de calidad más crítico con nuestro contexto ya que debemos manejar datos clínicos e imágenes médicas personales, por lo que debemos asegurar que se cumplan con una serie de normas y procedimientos para salvaguardar el historial clínico de los pacientes.

Nuestros principios a cumplir son **CID** (basándonos en ISO 27001):
* Confidencialidad.
* Integridad.
* Disponibilidad

### ⚒️ Mantenibilidad: 

Debemos buscar el menor acoplamiento posible y garantizar los principios SOLID, apoyándonos en el uso de Maven.

Debemos priorizar:
* Modularidad.
* Reusabilidad.
* Testabilidad.
