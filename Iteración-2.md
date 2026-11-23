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

<img width="409" height="84" alt="image" src="https://github.com/user-attachments/assets/b4abad57-e252-4b38-a32b-25e6c3211062" />

### Aplicación Cliente
<img width="409" height="86" alt="image" src="https://github.com/user-attachments/assets/3cf09130-0a62-438f-a245-743ff311170d" />


---

## Diseño

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

<img width="606" height="293" alt="image" src="https://github.com/user-attachments/assets/f71b350e-8ee4-43e9-9f49-57b84d0334dc" />

### Aplicación Cliente

<img width="655" height="365" alt="image" src="https://github.com/user-attachments/assets/0d5189e6-509c-4681-a599-8f2fe6f2ddbb" />

**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor



### Aplicación Cliente



---

## Implementación

👤 **Realizado por: [ Yasmine Hamzat ]**

Se generó el código a partir de los diagramas con ingeniería directa de Visual Paradigm.

**Código generado**
*   Servidor: rama `feature/cdu02-solicitudes`, paquete `solicitudes`

<img width="247" height="260" alt="image" src="https://github.com/user-attachments/assets/914112a4-256c-49e9-b091-97df5b6b4e9f" />

*   Cliente: rama `feature/cdu02-solicitudes`, paquete `cliente.solicitudes`

<img width="254" height="263" alt="image" src="https://github.com/user-attachments/assets/a58b2f0b-d54c-449c-b23d-5a5be7a4df81" />

---

## Pruebas

👤 **Realizado por: [Miriam Gómez]**

Quien implementa una parte no la prueba. Se han diseñado los casos de prueba utilizando las técnicas explicadas en clase (clases de equivalencia y valores límite) y se han implementado con JUnit 5.

### Aplicación Servidor
Se han implementado *5 pruebas unitarias* para validar la lógica de negocio. El resultado ha sido exitoso (Tests run: 5, Failures: 0).

<img width="1120" height="313" alt="image" src="https://github.com/user-attachments/assets/d22a5002-d8b2-4024-9bba-a2c3970647dc" />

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
| Implementación | [Yasmine] | [x] | Código generado y revisado |
| Pruebas | [Miriam] | [x] | JUnit |

⏱️ **Horas previstas:** 25 h (requisitos 2, análisis 4, diseño 5, implementación 9, pruebas 5) 
💰 **Coste previsto:** 625 € 
📅 **Duración prevista:** 5 días laborables (9–13 nov) 
**Horas reales:** 12 horas aproximadamente 
**Duración real:** 4 días laborales (3-6 nov)

Planificación completa: [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n)