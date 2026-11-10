# 🔁 Iteración 2

## 📌 ¿Qué se ha realizado en la iteración 2?

El requisito funcional RF06 se realiza mediante el caso de uso **Solicitar Prueba Diagnóstica**, desarrollado por la pareja B (Miriam Gómez y Yasmine Hamzat). Tiene parte de **servidor** y parte de **cliente**, ambas implementadas en esta iteración del proyecto.

**RF06:** Solicitar/prescribir pruebas diagnósticas con indicación clínica y prioridad. Actor: médico. Forma parte de la fase de elaboración: define el punto de entrada de las pruebas al sistema.

**Dependencias:** depende de la gestión de pacientes (RF12) y de la configuración de parámetros del sistema (RF17). Entendemos por parámetros los tipos de pruebas que hay dentro del catálogo, los protocolos, horarios, etc. Estos requisitos funcionales de los que dependemos se desarrollarán en otras iteraciones del proyecto. 

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#resumen)

---

## Requisitos

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Análisis textual del caso de uso**

<img width="1600" height="637" alt="image" src="https://github.com/user-attachments/assets/30f25f0e-17f8-4ffd-bf81-a1bf17a47836" />

---

## Análisis

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de análisis**

### Aplicación Servidor

<img width="508" height="429" alt="image" src="https://github.com/user-attachments/assets/6e8c1f41-3ce9-49ca-9b9a-16d38afef905" />

### Aplicación Cliente
<img width="538" height="205" alt="image" src="https://github.com/user-attachments/assets/ea4cc5c9-19ca-4e89-b474-14c4b3b5fe13" />


---

## Diseño

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

<img width="1473" height="577" alt="image" src="https://github.com/user-attachments/assets/c244c46b-6a28-47fa-ac51-0da51cfd6b10" />

### Aplicación Cliente

<img width="976" height="493" alt="image" src="https://github.com/user-attachments/assets/bc12b5a7-7580-4032-b3a8-2ca5e816eb55" />

**Vista dinámica – Diagrama de secuencia de diseño**

<img width="1189" height="718" alt="image" src="https://github.com/user-attachments/assets/de684d07-b73e-440b-bd4d-b8ab1025e25f" />

---

## Implementación

👤 **Realizado por: [Miriam Gómez (servidor) y Yasmine Hamzat (cliente)]**

Se generó el código a partir de los diagramas con ingeniería directa de Visual Paradigm.

**Código generado**
*   Servidor: rama `feature/cdu02-solicitudes-iteracion2`, paquete `cdu02_solicitudes`

<img width="305" height="463" alt="image" src="https://github.com/user-attachments/assets/5895b428-c649-407a-af43-d80bf943e2ef" />

*   Cliente: rama `feature/cdu02-solicitudes-iteracion2`, paquete `cliente.cdu02_solicitudes`

<img width="353" height="600" alt="image" src="https://github.com/user-attachments/assets/51d7ebd1-4a03-48bb-aa71-e6b53ead1cf8" />

---

## Pruebas

👤 **Realizado por: [Yasmine Hamzat]**

Quien implementa una parte no la prueba. Se han diseñado los casos de prueba utilizando las técnicas explicadas en clase (clases de equivalencia y valores límite) y se han implementado con JUnit 5.

### Aplicación Servidor
Se han implementado *5 pruebas unitarias* para validar la lógica de negocio. El resultado ha sido exitoso (Tests run: 5, Failures: 0).

<img width="1120" height="313" alt="image" src="https://github.com/user-attachments/assets/c3b6a899-ef10-463e-b98b-448ec6b9d482" />

### Aplicación Cliente
Se han implementado *2 pruebas unitarias* para validar la interfaz gráfica (título y tamaño de la ventana). El resultado ha sido exitoso (Tests run: 2, Failures: 0).

<img width="1117" height="291" alt="image" src="https://github.com/user-attachments/assets/a18d085c-8801-40c8-88ae-7eecceb72a35" />

---

## 📊 Resumen de la Iteración 2

| Fase | Responsables | Estado | Observaciones |
| :--- | :--- | :--- | :--- |
| Requisitos | [Miriam, Yasmine] | [x] | Análisis textual |
| Análisis | [Miriam, Yasmine] | [x] | Clases de análisis servidor y cliente |
| Diseño | [Miriam, Yasmine] | [x] | Clases y secuencia de diseño |
| Implementación | [Miriam, Yasmine] | [x] | Código generado y revisado |
| Pruebas | [Yasmine] | [x] | JUnit |

⏱️ **Horas previstas:** 25 h (requisitos 2, análisis 4, diseño 5, implementación 9, pruebas 5) 
💰 **Coste previsto:** 625 € 
📅 **Duración prevista:** 5 días laborables (9–13 nov) 
**Horas reales:** [rellenar al terminar] 
**Duración real:** [rellenar al terminar]

Planificación completa: [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n)