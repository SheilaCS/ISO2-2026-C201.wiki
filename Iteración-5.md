## RF17 Configurar parámetros del sistema 

## 📌 ¿Qué se ha realizado en la iteración 5?

El requisito funcional RF17 se realiza mediante el caso de uso **Configurar Parámetros**, desarrollado por la pareja B (Miriam Gómez y Yasmine Hamzat). Tiene parte de **servidor** y parte de **cliente**, ambas implementadas en esta iteración del proyecto.

**RF17:** 

**Dependencias:**  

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


---

## Implementación

👤 **Realizado por: [Yasmine Hamzat]**

**Código generado**
*   Servidor: rama "feature/cdu05_parametros"


*   Cliente: rama `feature/cdu05_parametros'


---

## Pruebas

👤 **Realizado por: [Miriam Gómez]**

Quien implementa una parte no la prueba. Se han diseñado los casos de prueba utilizando las técnicas explicadas en clase (clases de equivalencia y valores límite) y se han implementado con JUnit 5.

### Aplicación Servidor
Los tests validan las operaciones básicas del servicio (guardar y obtener parámetros), el comportamiento cuando una clave no existe, la actualización de valores ya existentes y el tratamiento correcto de datos nulos.

<img width="1062" height="363" alt="image" src="https://github.com/user-attachments/assets/f4292e77-d8dc-4f86-813d-9657e7979df0" />


### Aplicación Cliente
En la parte del cliente, los tests verifican que la ventana ParametroGUI se crea correctamente, tiene el título esperado y las dimensiones configuradas (400x300 píxeles). Además, se asegura la creación y destrucción correcta de la interfaz gráfica antes y después de cada prueba.

<img width="1068" height="496" alt="image" src="https://github.com/user-attachments/assets/7461734f-a4d0-48c5-85b7-6567b8d81ad7" />


---