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

<img width="950" height="716" alt="image" src="https://github.com/user-attachments/assets/99749360-1b9a-454f-906c-b6ea66893e97" />

---

## Análisis

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de análisis**

### Aplicación Servidor

<img width="450" height="524" alt="Análisis Servidor CDU8" src="https://github.com/user-attachments/assets/e89ce56d-e73f-45e8-93fc-160f6187003d" />

### Aplicación Cliente

<img width="480" height="145" alt="Análisis Cliente CDU8" src="https://github.com/user-attachments/assets/750304c3-d36b-43df-aec8-2acde2456cbb" />

---

## Diseño

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

<img width="1100" height="505" alt="Diseño Servidor CDU8" src="https://github.com/user-attachments/assets/7875f9ae-f008-4ce6-aba6-bbb3fe15833a" />

### Aplicación Cliente

<img width="900" height="203" alt="Diseño Cliente CDU8" src="https://github.com/user-attachments/assets/410e1ada-1d21-461d-821b-02d8fe0a3428" />

**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor

<img width="700" height="409" alt="Secuencia Servidor CDU8" src="https://github.com/user-attachments/assets/aa265ec4-dad2-4084-a5f0-396be5519eb3" />

### Aplicación Cliente

<img width="950" height="374" alt="Secuencia Cliente CDU8" src="https://github.com/user-attachments/assets/aea0bf27-00bc-4571-9267-b8e49696a81e" />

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
| Pruebas | [Miriam] | [x] | JUnit |

⏱️ **Horas previstas:** 25 h (requisitos 2, análisis 4, diseño 5, implementación 9, pruebas 5) 
💰 **Coste previsto:** 625 € 
📅 **Duración prevista:** 5 días laborables (16–20 nov) 
**Horas reales:** 16 horas (aproximadamente) 
**Duración real:** 3 días

Planificación completa: [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n)