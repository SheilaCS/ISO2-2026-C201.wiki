# 📕 Bienvenido/a a nuestra Wiki de Ingeniería del Software II- Grupo C201

## ❓ ¿Qué puedes encontrar?

* **Introducción:** Objetivos y alcance del proyecto.
* **Metodologia:** Fases de nuestro proyecto.
* **Procedimientos:** Llevados a cabo a lo largo del proyecto.

## ℹ️ Índice de la Wiki

1. [Actas de reuniones](Actas-de-Reuniones)
2. [Auditorías](Auditorías)
3. [Autoevaluación y experiencia](Autoevaluación-y-experiencia)
4. [Decisiones](Decisiones)
5. [Equipos y roles](Equipo-y-roles)
6. [Evaluación de calidad](Evaluación-de-Calidad)
7. [Gestión de calidad](Gestión-de-calidad)
8. [Gestión de configuración](Gestión-de-configuración)
9. [Informes de pruebas](Informes-de-Pruebas)
10. [Inventario](Inventario)
11. [Liberaciones](Liberaciones)
12. [Manual de usuario](Manual-de-usuario)
13. [Organización del proyecto](Organización-del-proyecto)
14. [Parte Testing: trabajo 2](Parte-Testing)
15. [Planificación](Planificación)
16. [Requisitos y casos de uso](Requisitos-y-casos-de-uso)

## 🎯 Objetivos
* Analizar y documentar los requisitos del sistema.
* Diseñar una arquitectura modular y mantenible.
* Planificar el desarrollo mediante el Proceso Unificado de Desarrollo (PUD).
* Gestionar la configuración, las versiones y la integración del software.
* Definir y aplicar controles de calidad.
* Realizar pruebas y documentar el mantenimiento del producto.


## 📖 Descripción
El proyecto consiste en el análisis, diseño, desarrollo y verificación de un sistema integral de gestión de pruebas radiológicas e imagen médica. La aplicación permitirá gestionar pacientes, solicitudes de pruebas diagnósticas, citas, agendas, informes, recursos y usuarios.

## 👤 Composición del equipo

* Sheila Calzado Salcedo: Coordinadora

* Celia Barba García: Secretaria

* Miriam Gómez Palomares: Experta en Git

* Yasmine Hamzat Adrou-Bakkali: Experta en Maven 

* Juan Manuel Ferrero Martin: Experto en Maven

* Mateo Bretaño Villamor: Experto en Git

* Tomás Rodriguez Bordallo: Experto en Git


## 💻 Tecnologías usadas

| Tecnología | Versión/Modelo |
|---|---|
| Visual Paradigm | 18.0 |
| Chat GPT |  GPT-5.5 Instant |
| Claude | Sonnet 5.5 |
| Copilot | 157.0.4341.60 | 
| VS Code| 1.147.0 |

## 🏛️ Arquitectura

El sistema se organiza en tres módulos Maven (`comun`, `servidor` y `cliente`). El cliente solo se comunica con el servidor por HTTP. El diagrama de componentes está en [Organización del proyecto](Organización-del-proyecto).

## 📊 Diagrama de casos de uso
### Diagrama del servidor
<img width="957" height="519" alt="Captura de pantalla 2026-11-16 a las 17 13 35" src="https://github.com/user-attachments/assets/5ab8e77f-358a-45f8-b077-59cc3727c478" />

### Diagrama del cliente

<img width="945" height="626" alt="Captura de pantalla 2026-11-16 a las 17 15 18" src="https://github.com/user-attachments/assets/8e5c71c0-748e-4bff-a4e4-c07300c49065" />

#### 📈 Diagrama de Gantt
> Diagrama de Gantt a día 2 de diciembre, después de incorporar la primera release.

```mermaid
gantt
    title Plan inicial (barras) y fecha real de integración (rombos grises) de cada iteración
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    todayMarker off
    section Inicio
    It0 · Plan y estructura Maven (previsto) :it0, 2026-11-02, 2026-11-06
    It0 integrada :done, milestone, it0r, 2026-11-06, 0d
    section Elaboración
    It1 · CDU1 Iniciar sesión (previsto) :it1, 2026-11-09, 2026-11-12
    It1 integrada :done, milestone, it1r, 2026-11-06, 0d
    It2 · CDU2 Solicitar prueba (previsto) :it2, 2026-11-09, 2026-11-13
    It2 integrada :done, milestone, it2r, 2026-11-28, 0d
    It3 · CDU3 Gestionar citas (previsto) :it3, 2026-11-09, 2026-11-13
    It3 integrada :done, milestone, it3r, 2026-11-19, 0d
    section Construcción
    It4 · CDU4 Pacientes (previsto) :it4, 2026-11-13, 2026-11-18
    It4 integrada :done, milestone, it4r, 2026-11-24, 0d
    It5 · CDU5 Parámetros (previsto) :it5, 2026-11-16, 2026-11-19
    It5 integrada :done, milestone, it5r, 2026-11-29, 0d
    It6 · CDU6 Agendas (previsto) :it6, 2026-11-16, 2026-11-20
    It6 integrada :done, milestone, it6r, 2026-11-19, 0d
    It7 · CDU7 Realización (previsto) :it7, 2026-11-19, 2026-11-24
    It7 integrada :done, milestone, it7r, 2026-11-25, 0d
    It8 · CDU8 Informes e imágenes (previsto) :it8, 2026-11-20, 2026-11-26
    It8 integrada :done, milestone, it8r, 2026-11-29, 0d
    It9 · CDU9 Mis citas (previsto) :it9, 2026-11-23, 2026-11-25
    It9 integrada :done, milestone, it9r, 2026-11-21, 0d
    It10 · CDU10 Roles y permisos (previsto) :it10, 2026-11-25, 2026-11-30
    It10 integrada :done, milestone, it10r, 2026-11-28, 0d
    It11 · CDU11 Auditoría (previsto) :it11, 2026-11-27, 2026-12-02
    It11 integrada :done, milestone, it11r, 2026-11-28, 0d
    It12 · CDU12 Historial (previsto) :it12, 2026-11-26, 2026-11-30
    It12 integrada :done, milestone, it12r, 2026-11-25, 0d
    It13 · CDU13 Notificaciones (previsto) :it13, 2026-12-01, 2026-12-04
    It13 integrada :done, milestone, it13r, 2026-11-30, 0d
    It14 · CDU14 Estado de solicitudes (previsto) :it14, 2026-12-03, 2026-12-09
    It14 integrada :done, milestone, it14r, 2026-11-30, 0d
    It15 · CDU15 Listas de espera (previsto) :it15, 2026-12-01, 2026-12-07
    It15 integrada :done, milestone, it15r, 2026-11-26, 0d
    It16 · CDU16 Seguimientos (previsto) :it16, 2026-12-07, 2026-12-11
    It16 integrada :done, milestone, it16r, 2026-12-01, 0d
    It17 · CDU17 Seguimiento (paciente) (previsto) :it17, 2026-12-10, 2026-12-11
    It17 integrada :done, milestone, it17r, 2026-12-05, 0d
    It18 · CDU18 Incidencias y encuestas (previsto) :it18, 2026-12-09, 2026-12-11
    It18 integrada :done, milestone, it18r, 2026-11-26, 0d
    It19 · CDU19 Estadísticas médico (previsto) :it19, 2026-12-14, 2026-12-17
    It19 integrada :done, milestone, it19r, 2026-12-04, 0d
    It20 · CDU20 Informes operativos (previsto) :it20, 2026-12-14, 2026-12-17
    It20 integrada :done, milestone, it20r, 2026-12-05, 0d
    It21 · CDU21 Estadísticas globales (previsto) :it21, 2026-12-14, 2026-12-17
    It21 integrada :done, milestone, it21r, 2026-12-07, 0d
    It22 · CDU22 Integraciones (previsto) :it22, 2026-12-05, 2026-12-09
    It22 integrada :done, milestone, it22r, 2026-12-08, 0d
    section Transición
    Final · Integración y manual (previsto) :fin, 2026-12-10, 2026-12-14
    Final integrada :done, milestone, finr, 2026-12-11, 0d
    section Hitos
    Release v1.0.0 (MVP) :milestone, v100, 2026-11-30, 0d
    Release v1.1.0 :milestone, v110, 2026-12-11, 0d
    Entrega del trabajo :milestone, ent, 2026-12-15, 0d
    section Bugfix de pruebas pairwise
    It3 +5 pruebas :crit, hf3, 2026-12-01, 1d
    It6 +6 pruebas :crit, hf6, 2026-12-01, 1d
    It9 +4 pruebas :crit, hf9, 2026-12-01, 1d
    It15 +4 pruebas :crit, hf15, 2026-12-01, 1d
    It18 +9 pruebas :crit, hf18, 2026-12-01, 1d
    It10 +25 pruebas :crit, hf10, 2026-12-02, 1d
    It16 +13 pruebas :crit, hf16, 2026-12-02, 1d
```
**Leyenda:** las barras azules son el plan inicial de cada iteración; los rombos grises, el "Fin real" de la tabla anterior; las barras rojas, las pruebas pairwise y de clases de equivalencia añadidas en las ramas de bugfix (01/12 y 02/12). Las barras de la It22 y de la transición muestran las fechas revisadas el 09/12.

> Diagrama de Gantt a 11 de diciembre de 2026, tras publicar la v1.1.0. El detalle está en [Planificación](Planificación).

## 📚 Trabajo teórico
* **Trabajo Teórico I**: [Consultar PDF](https://github.com/SheilaCS/ISO2-2026-C201/blob/9fdb41957c5644563251d2371e4f9ff68f4e0aee/ISOFT2-26%E2%80%9327-ET.01-C201.pdf)
* **Trabajo Teórico II**: [Consultar Parte de Testing](Parte-Testing)

## 🚦 Estado actual
* **Estado**: los 22 casos de uso están integrados y la versión v1.1.0 se publicó el 11 de diciembre de 2026 ([Liberaciones](Liberaciones)).
* **Próximo hito**: entrega del proyecto, 15 de diciembre.


