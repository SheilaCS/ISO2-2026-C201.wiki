# 🔁 Iteración 6

## 📌 ¿Qué se ha realizado en la iteración 6?
El requisito funcional RF14 se realiza mediante el caso de uso CDU6 – Gestionar agendas, desarrollado por la pareja C (Sheila Calzado y Celia Barba). Tiene parte de servidor y parte de cliente, y ambas se han implementado en esta iteración.

RF14: Gestionar las agendas de los médicos (crear, consultar, modificar y eliminar horarios). Actor: personal administrativo. Forma parte de la fase de Construcción: define los horarios en los que cada médico puede atender y da soporte a la gestión de citas.

Implementación: el servidor expone la interfaz `IGestionAgendasService`, implementada por `GestionAgendasServiceImpl`, y recibe las peticiones por HTTP a través de `GestionAgendasHttpServer`. El cliente es una ventana Swing (`GestionAgendasGUI`) que valida los datos con `ValidacionesAgendas` y se comunica con el servidor mediante `AgendasHttpClient`. Los horarios se guardan en memoria. Un horario solo se acepta si la fecha no es anterior a la actual, la hora de inicio es anterior a la de fin y no se solapa con otro horario del mismo médico.

Dependencias: da soporte a la gestión de citas (RF13, CDU3), que se integrará con las agendas en iteraciones posteriores. Por eso, de momento, el médico se recibe como un identificador sin comprobar que exista en el sistema. Cuando esas iteraciones estén integradas se sustituirá por sus interfaces.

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

**⏱️ Horas previstas:** 23 h (requisitos 2, análisis 3, diseño 5, implementación 8, pruebas 5)
**💰 Coste previsto:** 575 €
**📅 Duración prevista:** 5 días laborables (16–20 nov)
**Horas reales:** 16 horas (aproximadamente)
**Duración real:** 3 días
**Planificación completa:** [[Planificación]]