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
![Clases de análisis servidor](imagen)
#### Aplicación Cliente
![Clases de análisis cliente](imagen)

* * *

## Diseño
**👤 Realizado por:** [p6 y p7]

### Vista estática – Diagrama de clases de diseño
#### Aplicación Servidor
![Clases de diseño servidor](imagen)
#### Aplicación Cliente
![Clases de diseño cliente](imagen)

### Vista dinámica – Diagrama de secuencia de diseño
#### Aplicación Servidor
![Secuencia servidor](imagen)
#### Aplicación Cliente
![Secuencia cliente](imagen)

* * *

## Implementación
**👤 Realizado por:** [p6 (servidor) y p7 (cliente)]

Se generó el código a partir de los diagramas con ingeniería directa de Visual Paradigm y/o con agente de IA, y lo revisó una persona antes de integrarlo.

### Código generado
- Servidor: rama [`feature/cdu03-citas`](enlace), módulo `cdu03-citas`
- Cliente: rama [`feature/cdu03-citas-cliente`](enlace), paquete `cliente.citas`

![Captura del código](imagen)

* * *

## Pruebas
**👤 Realizado por:** [p7 (servidor) y p6 (cliente)]

Quien implementa una parte no la prueba. Pruebas unitarias con JUnit.

#### Aplicación Servidor
![Resultado JUnit servidor](imagen)
#### Aplicación Cliente
![Resultado JUnit cliente](imagen)

* * *

## 📊 Resumen de la Iteración 3

| Fase | Responsables | Estado | Observaciones |
|------|--------------|--------|---------------|
| Requisitos | [p6, p7] | [ ] | Análisis textual |
| Análisis | [p6, p7] | [ ] | Clases de análisis servidor y cliente |
| Diseño | [p6, p7] | [ ] | Clases y secuencia de diseño |
| Implementación | [p6 / p7] | [ ] | Código generado y revisado |
| Pruebas | [p7 / p6] | [ ] | JUnit |

**⏱️ Horas previstas:** 25 h (requisitos 2, análisis 4, diseño 5, implementación 9, pruebas 5)
**💰 Coste previsto:** 625 €
**📅 Duración prevista:** 5 días laborables (9–13 nov)
**Horas reales:** [rellenar al terminar]

Planificación completa: [[Planificación]]