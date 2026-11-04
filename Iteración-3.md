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
**👤 Realizado por:** Sheila y Celia

### Análisis textual del caso de uso

<img width="674" height="441" alt="Captura de pantalla 2026-11-04 a las 17 32 41" src="https://github.com/user-attachments/assets/d8979105-266d-4dd1-bab7-4769a222a141" />

* * *

## Análisis
**👤 Realizado por:** Sheila y Celia

### Vista estática – Diagrama de clases de análisis
#### Aplicación Servidor
[Diagrama RF13 servidor (al reves) Análisis.pdf](https://github.com/user-attachments/files/34394906/Diagrama.RF13.servidor.al.reves.Analisis.pdf)



#### Aplicación Cliente
[Diagrama RF13 Cliente Análisis.pdf](https://github.com/user-attachments/files/34394913/Diagrama.RF13.Cliente.Analisis.pdf)


* * *

## Diseño
**👤 Realizado por:** Sheila y Celia

### Vista estática – Diagrama de clases de diseño
#### Aplicación Servidor
[CDU3- Diseño- Servidor.pdf](https://github.com/user-attachments/files/34394926/CDU3-.Diseno-.Servidor.pdf)


#### Aplicación Cliente
[CDU3 - Diseño- Cliente.pdf](https://github.com/user-attachments/files/34394927/CDU3.-.Diseno-.Cliente.pdf)



### Vista dinámica – Diagrama de secuencia de diseño
#### Aplicación Servidor
[RF13AsignarCitaServerESTESIDEFINITIVO.pdf](https://github.com/user-attachments/files/34394929/RF13AsignarCitaServerESTESIDEFINITIVO.pdf)



#### Aplicación Cliente
[RF13AsignarCitaClientESTESIDEFINITIVO.pdf](https://github.com/user-attachments/files/34394934/RF13AsignarCitaClientESTESIDEFINITIVO.pdf)

* * *

## Implementación
**👤 Realizado por:** Sheila y Celia 

Se generó el código a partir de los diagramas con ingeniería directa de Visual Paradigm.
### Código generado




* * *

## Pruebas
**👤 Realizado por:** Sheila y Celia

Quien implementa una parte no la prueba. Pruebas unitarias con JUnit.

#### Aplicación Servidor


#### Aplicación Cliente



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