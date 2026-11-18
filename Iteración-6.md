# 🔁 Iteración 6

## 📌 ¿Qué se ha realizado en la iteración 6?

El requisito funcional **RF13** se realiza mediante el caso de uso **CDU3 – Gestionar citas**, desarrollado por la **pareja C** (Sheila Calzado y Celia Barba). Tiene parte de servidor y parte de cliente, y ambas se han implementado en esta iteración.

**RF13:** Gestionar citas (asignar, reprogramar, cancelar) a partir de las solicitudes médicas. Actor: personal administrativo. Forma parte de la fase de Elaboración: convierte las solicitudes de prueba en citas reales y fija el flujo de citación del sistema.

**Implementación:** el servidor expone la interfaz `IGestionCitasService`, implementada por `GestionCitasServiceImpl`, y recibe las peticiones por HTTP a través de `GestionCitasHttpServer`. El cliente es una ventana Swing (`GestionCitasGUI`) que usa `CitasHttpClient`. Las citas se guardan en memoria.

**Dependencias:** necesita solicitudes (RF06, CDU2), pacientes (RF12, CDU4) y agendas (RF14, CDU6), que se desarrollan en otras iteraciones. Por eso, de momento, la solicitud y el paciente se reciben como identificadores sin comprobar que existan, y el horario ocupado se detecta comparando con otras citas. Cuando esas iteraciones estén integradas se sustituirá por sus interfaces.

## ℹ️ Índice
1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#resumen-de-la-iteración-3)

* * *

## Requisitos
**👤 Realizado por:** Sheila y Celia

### Análisis textual del caso de uso

<img width="670" height="491" alt="Captura de pantalla 2026-11-18 a las 18 14 10" src="https://github.com/user-attachments/assets/b05334e8-7f5c-46d2-9843-5e4672b78c65" />


* * *

## Análisis
**👤 Realizado por:** Sheila y Celia

### Vista estática – Diagrama de clases de análisis
#### Aplicación Servidor
<img width="638" height="228" alt="Captura de pantalla 2026-11-18 a las 18 39 05" src="https://github.com/user-attachments/assets/33d875a3-018e-4f03-be75-6c39f26fa0c1" />


#### Aplicación Cliente

<img width="474" height="106" alt="Captura de pantalla 2026-11-18 a las 18 35 20" src="https://github.com/user-attachments/assets/bb23073e-81a2-4b5e-b168-a903e95d31f8" />



* * *

## Diseño
**👤 Realizado por:** Sheila y Celia

### Vista estática – Diagrama de clases de diseño
#### Aplicación Servidor
<img width="971" height="492" alt="Captura de pantalla 2026-11-18 a las 18 24 51" src="https://github.com/user-attachments/assets/667558c0-e713-4781-99bc-a6fad7488c30" />


#### Aplicación Cliente
<img width="1067" height="677" alt="Captura de pantalla 2026-11-18 a las 18 19 26" src="https://github.com/user-attachments/assets/7def155d-3f79-403f-89cb-e574e2217785" />




### Vista dinámica – Diagrama de secuencia de diseño
Para crear horarios:

#### Aplicación Servidor
<img width="998" height="490" alt="Captura de pantalla 2026-11-18 a las 19 12 07" src="https://github.com/user-attachments/assets/11f62d8e-1a1b-407b-acda-ee5c024f6ead" />



#### Aplicación Cliente
<img width="979" height="624" alt="Captura de pantalla 2026-11-18 a las 18 56 58" src="https://github.com/user-attachments/assets/1fca6613-3888-45f0-84fe-4045ccc5be70" />


* * *

## Implementación
**👤 Realizado por:** Sheila y Celia 


#### Aplicación Servidor


#### Aplicación Cliente



* * *

## Pruebas
**👤 Realizado por:** Sheila y Celia

Quien implementa una parte no la prueba. Pruebas unitarias con JUnit.



* * *

## 📊 Resumen de la Iteración 3

| Fase | Responsables | Estado | Observaciones |
|------|--------------|--------|---------------|
| Requisitos | Sheila, Celia | Hecho | Análisis textual |
| Análisis |Sheila, Celia | Hecho | Clases de análisis servidor y cliente |
| Diseño | Sheila, Celia  | Hecho | Clases y secuencia de diseño |
| Implementación | Sheila, Celia  | Hecho | Código generado y revisado |
| Pruebas | Sheila, Celia  | Hecho | JUnit |

** ⏱️ Horas previstas: 23 h (requisitos 2, análisis 3, diseño 5, implementación 8, pruebas 5)
** 💰 Coste previsto: 575 €
** 📅 Duración prevista: 5 días laborables (16–20 nov)
** Horas reales: 
** Duración real: 
** Planificación completa: [[Planificación]]