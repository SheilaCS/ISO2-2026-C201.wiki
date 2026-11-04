📋 **Requisitos de la Iteración #2**

<img width="800" height="42" alt="image" src="https://github.com/user-attachments/assets/f9c2d57a-38d8-44d4-96af-7949e0183e5e" />

**Realizado por:** Yasmine Hamzat Adrou-Bakkali

---

### 💻 1. Cliente

**Requisitos funcionales (CDU 8):**
*   Permitir al médico introducir los datos clínicos del paciente para generar un informe.
*   Ofrecer un formulario para registrar si la prueba se ha completado y si ha habido incidencias.

**Requisitos funcionales (CDU 17):**
*   Permitir al paciente visualizar el historial de sus pruebas de seguimiento y revisiones periódicas.

**Diseño de la GUI (Swing):**
Se ha desarrollado una ventana (`InformeGUI`) que permite rellenar los datos y guardarlos. La vista está totalmente desacoplada de la lógica de negocio.

<img width="305" height="277" alt="imag1" src="https://github.com/user-attachments/assets/b4bd2a34-9e39-41ca-8172-e881ff01ef71" />

---

### ⚙️ 2. Servidor

**Interfaces:**
Para garantizar el bajo acoplamiento (Principio SOLID), el cliente se comunica exclusivamente a través de la interfaz `IGestionPruebasService`.

**Diseño de la arquitectura:**
Se ha dividido el servidor en capas para separar responsabilidades:
*   **Dominio:** `GestionPruebasServiceImpl` contiene la lógica de negocio.
*   **Persistencia:** `AgenteBBDD` simula el almacenamiento de los datos en la base de datos.
*   **Entidad:** `Informe` representa el objeto de datos con sus atributos.

---

### 🔬 3. Análisis y Diseño

**A. Fase de Análisis**
Se han identificado las clases conceptuales del sistema y la comunicación entre ellas para el flujo de registro de un informe.

**Diagrama de Clases de Análisis**

<img width="438" height="117" alt="Diagrama de clases de análisis" src="https://github.com/user-attachments/assets/05539382-30dd-4df2-8cdc-eb25206668ff" />

**Diagrama de Comunicación**

<img width="794" height="185" alt="Diagrama de comunicación" src="https://github.com/user-attachments/assets/0883005b-4c37-4f24-80a4-af41b2d22425" />

**B. Fase de Diseño**
Se ha definido la arquitectura en 3 capas (Presentación, Dominio y Persistencia). La vista depende de la interfaz, la implementación de la interfaz, y el dominio utiliza el agente para guardar la entidad.

**Diagrama de Clases de Diseño**

<img width="809" height="362" alt="Diagrama de clases de diseño" src="https://github.com/user-attachments/assets/1eb21c46-c1c8-4c80-b53f-fb0488c7c8fb" />

El siguiente diagrama de secuencia muestra el flujo temporal de mensajes cuando el médico registra un informe. Se detalla la llamada desde la vista hasta la persistencia, y las respuestas de vuelta.

**Diagrama de Secuencia**

<img width="801" height="292" alt="Diagrama de secuencia" src="https://github.com/user-attachments/assets/b8230e3e-38f6-4ac5-9c9e-d2358cdc41ba" />

---

### 🛠️ 4. Implementación

A continuación se muestran las clases clave implementadas en Java (siguiendo el diseño anterior):

**La Interfaz:**

<img width="446" height="269" alt="IGestionPruebasService" src="https://github.com/user-attachments/assets/1e78ad85-2aa2-4cbe-9f57-8ac31cb1557d" />

**El Dominio:**

<img width="527" height="416" alt="GestionPruebasServiceImpl 1" src="https://github.com/user-attachments/assets/e1281eb6-a84b-4c31-835a-2221c3c75138" />
<img width="514" height="416" alt="GestionPruebasServiceImpl 2" src="https://github.com/user-attachments/assets/ff866479-d299-46e7-a27b-8cf28f82427d" />

**La Persistencia:**

<img width="472" height="345" alt="AgenteBBDD" src="https://github.com/user-attachments/assets/f9a3e5f3-ade6-4d43-9368-8bca81f9f95b" />

---

### 🧪 5. Testing

Se han implementado pruebas unitarias con JUnit 5 para asegurar la calidad del código. Se ha verificado que la entidad y la persistencia funcionan correctamente antes de conectarlas con la interfaz. Todas las pruebas se han ejecutado mediante Maven (`mvn clean test`) obteniendo un resultado exitoso.

<img width="446" height="159" alt="Testing" src="https://github.com/user-attachments/assets/47b729f4-1d58-40ef-825d-41a4c2a53f20" />