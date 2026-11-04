# 🔁 Iteración 3 

## 📌 ¿Qué se ha realizado en la iteración 3?

El requisito funcional **RF13** se realiza mediante el casi de uso **Gestionar citas**, desarrollado por la **pareja C** (Sheila Calzado y Celia Barba). Tiene parte de **servidor** y parte de **cliente**. 

**RF13:** Gestionar citas (asignar, reprogramar, cancelar) a partir de las solicitudes médicas. Actor: personal administrativo. 
Forma parte de la fase de elaboración: convierte las solicitudes de prueba en citas reales y fija el flujo de la citación del sistema. 
**Dependencias:** necesita solicitudes (RF06, CDU2), pacientes (RF12, CDU4) y agendas (RF14, CDU6), que se desarrollan en otras iteraciones. Por eso trabaja contra interfaces acordadas y componentes simulados (*mocks*): `ServicioSolicitudes`, `ServicioPacientes` y `ServicioAgendas`. Esta iteración publica la interfaz `ServicioCitas`.


## ℹ️ Índice
1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#resumen-de-la-iteración-3)

* * *

## Requisitos
**👤 Realizado por:** [Sheila y Celia]

### Análisis textual del caso de uso

<img width="674" height="441" alt="Captura de pantalla 2026-11-04 a las 17 32 41" src="https://github.com/user-attachments/assets/d8979105-266d-4dd1-bab7-4769a222a141" />

* * *

## Análisis
**👤 Realizado por:** [Sheila y Celia]

### Vista estática – Diagrama de clases de análisis
#### Aplicación Servidor

<img width="421" height="403" alt="Captura de pantalla 2026-11-04 a las 18 04 34" src="https://github.com/user-attachments/assets/06b9b496-3afc-4bb3-ab95-73c738165197" />

#### Aplicación Cliente
<img width="320" height="241" alt="Captura de pantalla 2026-11-04 a las 18 05 20" src="https://github.com/user-attachments/assets/e8e483de-d428-4ae9-a12d-43523636d33d" />

* * *

## Diseño
**👤 Realizado por:** [Sheila y Celia]

### Vista estática – Diagrama de clases de diseño
#### Aplicación Servidor


#### Aplicación Cliente



### Vista dinámica – Diagrama de secuencia de diseño
#### Aplicación Servidor



#### Aplicación Cliente

* * *

## Implementación
**👤 Realizado por:** [p6 (servidor) y p7 (cliente)]

Se generó el código a partir de los diagramas con ingeniería directa de Visual Paradigm y/o con agente de IA, y lo revisó una persona antes de integrarlo.

### Código generado
- Servidor: rama [`feature/cdu03-citas`](enlace), módulo `cdu03-citas`
- Cliente: rama [`feature/cdu03-citas-cliente`](enlace), paquete `cliente.citas`



* * *

## Pruebas
**👤 Realizado por:** [p7 (servidor) y p6 (cliente)]

Quien implementa una parte no la prueba. Pruebas unitarias con JUnit.

#### Aplicación Servidor


#### Aplicación Cliente



* * *

## 📊 Resumen de la Iteración 3

| Fase | Responsables | Estado | Observaciones |
|------|--------------|--------|---------------|
| Requisitos | [Sheila, Celia] | [ ] | Análisis textual |
| Análisis |[Sheila, Celia] [ ] | Clases de análisis servidor y cliente |
| Diseño | [Sheila, Celia]  | [ ] | Clases y secuencia de diseño |
| Implementación | [Sheila, Celia]  | [ ] | Código generado y revisado |
| Pruebas | [Sheila, Celia]  | [ ] | JUnit |

**⏱️ Horas previstas:** 25 h (requisitos 2, análisis 4, diseño 5, implementación 9, pruebas 5)
**💰 Coste previsto:** 625 €
**📅 Duración prevista:** 5 días laborables (9–13 nov)
**Horas reales:** [rellenar al terminar]
**Duración real:** 4 días laborales (3-6 nov)

Planificación completa: [[Planificación]]