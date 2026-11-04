# 3. Planificación del Proyecto

Una vez presentados los requisitos, los casos de uso y las dependencias que existen entre ellos, el siguiente paso es decidir cómo, cuándo y con qué recursos se va a construir el sistema.Esta sección recoge esa planificación. Antes de llegar a las tablas de horas, costes y fechas, explicamos los supuestos de los que partimos y las decisiones de organización que hemos tomado, porque de ellas dependen todos los cálculos posteriores.

## 3.1. Punto de partida y supuestos de la planificación

El objetivo de la planificación es determinar el **coste, calendario, fecha de finalización y versiones del proyecto**. Las estimaciones son aproximadas y podrán revisarse durante el desarrollo.

El equipo está formado por **7 personas**, sin especialidades fijas, con una dedicación de **15 horas semanales (3 horas diarias)** y un coste teórico de **25 €/hora**. Todos pueden participar en las distintas disciplinas, pero quien implementa una parte del sistema no la prueba.

Se utilizará **inteligencia artificial** como apoyo, con revisión humana, estimando una reducción del **30 % en el esfuerzo de implementación**. Además, se establece una **reserva de contingencia del 20 %** (118 horas y unos 2.960 €), no incluida en el presupuesto.

Los costes corresponden únicamente a recursos humanos, ya que las herramientas y modelos de IA utilizados son gratuitos o cuentan con licencias académicas.

Se establecen dos iteraciones especiales:

- **Iteración 0 (inicio):** del 2 al 6 de noviembre, con un coste de 1.000 €.
- **Iteración final (transición):** 4 días, 80 horas de esfuerzo y un coste de 2.000 €.

Las iteraciones de distintos grupos pueden realizarse **en paralelo**, pero las de un mismo grupo no. La construcción puede comenzar el mismo día que finaliza la elaboración. No se trabaja los fines de semana ni los festivos del 8 y 25 de diciembre y 1 de enero.

Las **iteraciones 1 a 22 comienzan el 9 de noviembre de 2026**.

### 3.2.1. Alcance de la primera versión (MVP)

Aunque se han planificado **22 casos de uso**, no todos estarán terminados antes de la entrega del **15 de diciembre**. Por ello, se establece una primera versión denominada **Producto Mínimo Viable (MVP)**, que permite completar el flujo clínico principal: iniciar sesión, solicitar una prueba, asignar una cita, realizarla y consultar los resultados.

El proyecto se divide en **tres versiones**:

- **🚀 Versión 1.0.0 (MVP) – 26 de noviembre:** incluye 9 casos de uso: inicio de sesión (RF01), gestión de pacientes (RF12), configuración de parámetros (RF17), gestión de agendas (RF14), solicitud de pruebas (RF06), gestión de citas (RF13), realización de pruebas (RF10), informes e imágenes (RF09) y gestión de citas del paciente (RF02).

- **⚙️ Versión 1.1.0 – 9 de diciembre:** incorpora roles y permisos (RF18), auditoría (RF19), historial de pruebas (RF04), notificaciones (RF03), consulta del estado de solicitudes (RF08) y listas de espera (RF15).

- **📊 Versión 1.2.0 – 24 de diciembre:** añade seguimientos periódicos (RF07 y RF22), incidencias y encuestas (RF05), estadísticas e informes (RF11, RF16 y RF21) y configuración de integraciones (RF20).

Aunque la **seguridad es una prioridad**, la gestión de roles y permisos y la auditoría no se incluyen en el MVP. Como solución temporal, se utilizan **cuatro roles predefinidos** (paciente, médico, administrativo y administrador), incorporando estas funcionalidades al inicio de la segunda versión.

Si el equipo dispone de más tiempo del previsto, **RF18 y RF19 serán los primeros casos de uso en añadirse al MVP**.