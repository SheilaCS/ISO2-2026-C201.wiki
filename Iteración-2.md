🔁 **Iteración 2**

📌 **¿Qué se ha realizado en la iteración 2?**
El requisito funcional RF06 se realiza mediante el caso de uso Solicitar Prueba Diagnóstica, desarrollado por la pareja B (Miriam Gómez y Yasmine Hamzat). Tiene parte de servidor y parte de cliente.

**RF06:** Solicitar/prescribir pruebas diagnósticas con indicación clínica y prioridad. Actor: Médico. Forma parte de la fase de elaboración: define el punto de entrada de las pruebas al sistema.

ℹ️ **Índice**
*   Requisitos
*   Análisis
*   Diseño
*   Implementación
*   Pruebas
*   Resumen

---

### Requisitos
👤 **Realizado por: Miriam Gómez y Yasmine Hamzat**

**Análisis textual del caso de uso:**
*   El médico accede al sistema e introduce los datos del paciente.
*   Selecciona el tipo de prueba y el nivel de prioridad.
*   El sistema valida y registra la solicitud en el servicio de solicitudes.

---

### Análisis
👤 **Realizado por: Miriam Gómez y Yasmine Hamzat**

**Vista estática – Diagrama de clases de análisis**

---

### Diseño
👤 **Realizado por: Miriam Gómez y Yasmine Hamzat**

**Vista estática – Diagrama de clases de diseño**

---

### Implementación
👤 **Realizado por: Miriam Gómez (servidor) y Yasmine Hamzat (cliente)**

Se generó el código a partir de los diagramas y se revisó antes de integrarlo.

**Código generado**
*   Servidor: rama `feature/cdu02-solicitudes-iteracion2`, paquete `cdu02_solicitudes`
*   Cliente: rama `feature/cdu02-solicitudes-iteracion2`, paquete `cliente.cdu02_solicitudes`


---

### Pruebas
👤 **Realizado por: [Yasmine Hamzat]**

Pruebas unitarias con JUnit para validar la lógica de solicitudes.

---

### 📊 Resumen de la Iteración 2
| Fase | Responsables | Estado | Observaciones |
| :--- | :--- | :--- | :--- |
| Requisitos | [Miriam, Yasmine] | [x] | Análisis textual |
| Análisis | [Miriam, Yasmine] | [x] | Clases de análisis servidor y cliente |
| Diseño | [Miriam, Yasmine] | [x] | Clases y secuencia de diseño |
| Implementación | [Miriam, Yasmine] | [x] | Código generado y revisado |
| Pruebas | [Yasmine] | [x] | JUnit (BUILD SUCCESS) |

⏱️ **Horas previstas:** 20 h (requisitos 2, análisis 3, diseño 4, implementación 6, pruebas 5)
💰 **Coste previsto:** 500 €
📅 **Duración prevista:** 4 días laborables