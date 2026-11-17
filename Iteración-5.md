## RF17 Configurar parámetros del sistema 

## 📌 ¿Qué se ha realizado en la iteración 5?

El requisito funcional RF17 se realiza mediante el caso de uso **Configurar Parámetros del Sistema**, desarrollado por la pareja B (Miriam Gómez y Yasmine Hamzat). Tiene parte de servidor y parte de cliente, ambas implementadas en esta iteración del proyecto.

**RF17:** Configurar parámetros del sistema (tipos de prueba, protocolos, horarios, políticas de citación y prioridades). Actor: administrador. Forma parte de la fase de elaboración: establece la configuración base que afecta a todo el sistema y a otras funcionalidades.

**Dependencias:** depende de la gestión de roles y permisos (RF18) para asegurar que solo el administrador pueda modificar la configuración. Entendemos por roles los distintos tipos de usuarios (paciente, médico, administrativo y administrador). Este requisito funcional del que dependemos se desarrollará en otra iteración del proyecto, por lo que en esta iteración se trabaja contra la interfaz acordada y un componente simulado (*mock*) hasta que esté disponible.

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

<img width="800" height="589" alt="analisistextual" src="https://github.com/user-attachments/assets/7d29d043-e9cc-4558-9de1-13be2a9fb1bf" />

---

## Análisis

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de análisis**

### Aplicación Servidor

<img width="520" height="530" alt="Vista estática – Diagrama de clases de análisis SERVIDOR" src="https://github.com/user-attachments/assets/c8f3dd02-43f1-4fe3-a713-83285ddada94" />

### Aplicación Cliente

<img width="584" height="178" alt="Vista estática – Diagrama de clases de análisis CLIENTE" src="https://github.com/user-attachments/assets/6b4f4dbd-7a56-444f-be02-e80c5d12c1d4" />

---

## Diseño

👤 **Realizado por: [Miriam Gómez y Yasmine Hamzat]**

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor
<img width="900" height="150" alt="Vista estática – Diagrama de clases de diseño S" src="https://github.com/user-attachments/assets/aab1d1f1-3585-4bff-ade8-efe5aa09d631" />


### Aplicación Cliente

<img width="900" height="250" alt="Vista estática – Diagrama de clases de diseño C" src="https://github.com/user-attachments/assets/01d6a25c-ba95-4cf6-8569-c97d402b8a4c" />

**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor

<img width="600" height="484" alt="Vista dinámica – Diagrama de secuencia de diseño S" src="https://github.com/user-attachments/assets/348e6dc6-a284-4ce7-9b4b-2b2d6ecbfbaf" />

### Aplicación Cliente

<img width="800" height="380" alt="Vista dinámica – Diagrama de secuencia de diseño C" src="https://github.com/user-attachments/assets/693b18bd-9e9a-427a-9106-148c34f3c3ca" />

---

## Implementación

👤 **Realizado por: [Yasmine Hamzat]**

**Código generado**
*   Servidor: rama "feature/cdu05_parametros"
<img width="220" height="149" alt="image" src="https://github.com/user-attachments/assets/cc350c03-843b-4a66-ba8a-2935dd5d33fe" />


*   Cliente: rama `feature/cdu05_parametros'
<img width="256" height="134" alt="image" src="https://github.com/user-attachments/assets/660da6fd-d670-4854-8823-d4d2e0f187f9" />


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