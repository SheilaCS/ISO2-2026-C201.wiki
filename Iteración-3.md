# 🔁 Iteración 3 

## 📌 ¿Qué se ha realizado en la iteración 3?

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

<img width="674" height="441" alt="Captura de pantalla 2026-11-04 a las 17 32 41" src="https://github.com/user-attachments/assets/d8979105-266d-4dd1-bab7-4769a222a141" />

* * *

## Análisis
**👤 Realizado por:** Sheila y Celia

### Vista estática – Diagrama de clases de análisis
#### Aplicación Servidor
<img width="952" height="125" alt="Captura de pantalla 2026-11-04 a las 22 47 08" src="https://github.com/user-attachments/assets/878cb390-0ed6-4e5d-95e4-51958bf177b4" />


#### Aplicación Cliente
<img width="954" height="102" alt="Captura de pantalla 2026-11-04 a las 22 47 31" src="https://github.com/user-attachments/assets/4ea6a349-cfb1-4b91-9c1e-cd3887263698" />



* * *

## Diseño
**👤 Realizado por:** Sheila y Celia

### Vista estática – Diagrama de clases de diseño
#### Aplicación Servidor
<img width="969" height="429" alt="Captura de pantalla 2026-11-04 a las 22 46 47" src="https://github.com/user-attachments/assets/ce9c9de5-e966-4915-97a1-a5cd993de3b4" />

#### Aplicación Cliente
<img width="604" height="649" alt="Captura de pantalla 2026-11-04 a las 22 45 52" src="https://github.com/user-attachments/assets/cdbb067b-0e69-4a5d-81db-c49b064bf955" />



### Vista dinámica – Diagrama de secuencia de diseño
#### Aplicación Servidor
<img width="962" height="340" alt="Captura de pantalla 2026-11-04 a las 22 48 05" src="https://github.com/user-attachments/assets/dd8cc2b4-7642-4004-b4ac-2d48eea47f84" />


#### Aplicación Cliente
<img width="954" height="502" alt="Captura de pantalla 2026-11-04 a las 22 48 29" src="https://github.com/user-attachments/assets/dc0bf000-4bbe-4a74-9601-1cd0645eff60" />
 Cliente


* * *

## Implementación
**👤 Realizado por:** Sheila y Celia 

Se generó el código a partir de los diagramas con ingeniería directa de Visual Paradigm.
#### Aplicación Servidor
<img width="200" height="233" alt="Captura de pantalla 2026-11-04 a las 22 50 12" src="https://github.com/user-attachments/assets/925fe510-d872-423b-a5c3-dd7064ea13e5" />

#### Aplicación Cliente
<img width="191" height="267" alt="Captura de pantalla 2026-11-04 a las 22 49 40" src="https://github.com/user-attachments/assets/a1a6aa85-d879-4989-9acf-52691e75d3cb" />


* * *

## Pruebas
**👤 Realizado por:** Sheila y Celia

Quien implementa una parte no la prueba. Pruebas unitarias con JUnit.

<img width="185" height="163" alt="Captura de pantalla 2026-11-04 a las 22 51 38" src="https://github.com/user-attachments/assets/0fea158f-024e-45c0-b0b0-e0d5bea2e02f" />

* * *

## 📊 Resumen de la Iteración 3

| Fase | Responsables | Estado | Observaciones |
|------|--------------|--------|---------------|
| Requisitos | Sheila, Celia | Hecho | Análisis textual |
| Análisis |Sheila, Celia | Hecho | Clases de análisis servidor y cliente |
| Diseño | Sheila, Celia  | Hecho | Clases y secuencia de diseño |
| Implementación | Sheila, Celia  | Hecho | Código generado y revisado |
| Pruebas | Sheila, Celia  | Hecho | JUnit |

**⏱️ Horas previstas:** 25 h (requisitos 2, análisis 4, diseño 5, implementación 9, pruebas 5)
**💰 Coste previsto:** 625 €
**📅 Duración prevista:** 5 días laborables (9–13 nov)
**Horas reales:** 12 horas aproximadamente
**Duración real:** 4 días laborales (3-6 nov)

Planificación completa: [[Planificación]]