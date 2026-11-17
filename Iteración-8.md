# 🔁 Iteración 8

## 📌 ¿Qué se ha realizado en la iteración 8?

El requisito funcional RF09 se realiza mediante el caso de uso **Crear y consultar informes e imágenes**, desarrollado por la pareja B (Miriam Gómez y Yasmine Hamzat). Tiene parte de servidor y parte de cliente, ambas implementadas en esta iteración del proyecto.

**RF09:** Crear y consultar informes e imágenes de pacientes. Actor: médico. Forma parte de la fase de elaboración: cierra el flujo clínico de la prueba diagnóstica al generar el resultado documentado.

**Dependencias:** depende de la realización de la prueba (RF10) y de la solicitud de pruebas (RF06). Entendemos por realización el registro de que la prueba se ha llevado a cabo, y por solicitud la petición previa realizada por el médico. Estos requisitos funcionales de los que dependemos se desarrollan en otras iteraciones del proyecto, por lo que en esta iteración se trabaja contra las interfaces acordadas y componentes simulados (mocks) hasta que estén disponibles.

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

<img width="475" height="358" alt="image" src="https://github.com/user-attachments/assets/99749360-1b9a-454f-906c-b6ea66893e97" />

---

## Análisis

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de análisis**

### Aplicación Servidor


### Aplicación Cliente


---

## Diseño

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor


### Aplicación Cliente


**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor


### Aplicación Cliente

---

## Implementación

👤 **Realizado por: [Yasmine Hamzat]**

Se generó el código a partir de los diagramas con ingeniería directa de Visual Paradigm.

**Código generado**
*   Servidor: rama `feature/informes-iteracion8`, paquete `parametros`

<img width="470" height="430" alt="image" src="https://github.com/user-attachments/assets/e15bc2bc-d702-44d4-9e9b-1ea9a65c9285" />

*   Cliente: rama `feature/informes-iteracion8`, paquete `cliente.parametros`

<img width="524" height="404" alt="image" src="https://github.com/user-attachments/assets/8cef444e-57d5-470c-b33a-fa1f343eef5e" />

---

## Pruebas

👤 **Realizado por: [Miriam Gómez]**

Quien implementa una parte no la prueba. Se han diseñado los casos de prueba utilizando las técnicas explicadas en clase (clases de equivalencia y valores límite) y se han implementado con JUnit 5.

### Aplicación Servidor
Se han implementado *5 pruebas unitarias* para validar la lógica de negocio. El resultado ha sido exitoso (Tests run: 5, Failures: 0).



### Aplicación Cliente
Se han implementado *2 pruebas unitarias* para validar la interfaz gráfica (título y tamaño de la ventana). El resultado ha sido exitoso (Tests run: 2, Failures: 0).



---

## 📊 Resumen de la Iteración 8

| Fase | Responsables | Estado | Observaciones |
| :--- | :--- | :--- | :--- |
| Requisitos | [Miriam, Yasmine] | [x] | Análisis textual |
| Análisis | [Miriam, Yasmine] | [x] | Clases de análisis servidor y cliente |
| Diseño | [Miriam, Yasmine] | [x] | Clases y secuencia de diseño |
| Implementación | [Miriam, Yasmine] | [x] | Código generado y revisado |
| Pruebas | [Yasmine] | [x] | JUnit |

⏱️ **Horas previstas:** 25 h (requisitos 2, análisis 4, diseño 5, implementación 9, pruebas 5) 
💰 **Coste previsto:** 625 € 
📅 **Duración prevista:** 5 días laborables (16–20 nov) 
**Horas reales:** [rellenar al terminar] 
**Duración real:** [rellenar al terminar]

Planificación completa: [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n)