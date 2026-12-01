# 📝 Autoevaluación del Proyecto
En esta sección de la wiki de nuestro proyecto recogemos nuestra valoración del trabajo desarrollado a lo largo de la asignatura. El propósito de esta autoevaluación es analizar de forma crítica el proceso seguido, los desafíos que hemos tenido que afrontar y los conocimientos y competencias adquiridos durante su realización.

A través de esta reflexión, evaluamos tanto el desempeño del equipo como la contribución individual de cada integrante, destacando los aspectos que han funcionado correctamente y aquellos que podrían mejorarse en futuros proyectos. Asimismo, esta valoración nos permite medir el impacto que la asignatura ha tenido en nuestra formación y crecimiento como futuros profesionales de la ingeniería del software.

En este espacio encontraréis:
* **Autoevaluación grupal:** análisis y reflexión sobre el desempeño del equipo. A través de esta reflexión, analizamos el grado de cumplimiento de los objetivos planteados, la eficacia de la organización interna, la distribución de tareas y la capacidad del grupo para afrontar los distintos retos surgidos durante el desarrollo del proyecto.

* **Autoevaluación individual:** valoración personal del trabajo realizado. El objetivo es analizar nuestra implicación en las diferentes tareas desarrolladas, el cumplimiento de las responsabilidades asignadas y la manera en la que hemos colaborado con el resto del equipo para alcanzar los objetivos establecidos. Asimismo, esta autoevaluación nos permite identificar los conocimientos y habilidades que hemos adquirido durante el desarrollo del proyecto.

---
## 📋 Evaluación individual

### 👤 Yasmine Hamzat — Pareja B 

#### 🎯 Responsabilidades asumidas

Dentro de la pareja B me he encargado principalmente de la **implementación** del cliente y del servidor de nuestros casos de uso, mientras que Miriam se ha encargado de las **pruebas**, siguiendo la norma del equipo de que quien implementa una parte no la prueba. Los requisitos, el análisis y el diseño los hemos realizado entre las dos.

| Iteración | Caso de uso | Requisito | Mi papel |
|---|---|---|---|
| It2 | CDU2 · Solicitar prueba diagnóstica | RF06 | Implementación y corrección |
| It5 | CDU5 · Configurar parámetros | RF17 | Implementación y corrección |
| It8 | CDU8 · Informes e imágenes | RF09 | Implementación (rehecha) |
| It11 | CDU11 · Auditoría | RF19 | Implementación y corrección |
| It14 | CDU14 · Estado de solicitudes y agendas | RF08 | Implementación completa |

Además, he participado en:

- La documentación de nuestras iteraciones en la wiki y en `DECISIONS.md`.
- Los diagramas de análisis, diseño y secuencia, obtenidos mediante ingeniería inversa del código.
- La tabla de seguimiento de iteraciones y releases de la página de Planificación.

#### ✅ Aspectos positivos

- **Detección y corrección de errores en los requisitos.** Al revisar nuestras iteraciones con el enunciado y la página de requisitos, detectamos que varias no correspondían a su requisito: la Iteración 11 implementaba la gestión de roles y permisos (RF18, que es del CDU10) en lugar de la auditoría (RF19), y la Iteración 8 implementaba informes de mantenimiento de equipos, que no existen en el enunciado, en lugar de los informes e imágenes de pacientes (RF09). También corregí el CDU2, al que le faltaban la indicación clínica y la justificación que exige el RF06, y el CDU5, que no organizaba los parámetros por las categorías del RF17.
- **Seguridad.** En las versiones iniciales, el rol lo enviaba el cliente, de modo que cualquiera podía acceder escribiendo "ADMINISTRADOR". En las correcciones, todos mis servidores identifican al usuario con el servicio de autenticación del CDU1 y comprueban sus permisos con el servicio de roles del CDU10, respondiendo con los códigos HTTP adecuados (400, 401, 403, 404 y 503).
- **Integración sin romper el trabajo de los demás.** En la Iteración 14 diseñé el módulo para que consultara por HTTP los servidores de solicitudes, citas, realizaciones y agendas sin modificar ninguno de ellos, siguiendo la misma pauta que el CDU12 y el requisito RNF-MAN-07.
- **Trazabilidad.** He mantenido enlazados los issues, las pull requests, `DECISIONS.md` y las páginas de la wiki, y he dejado documentadas las limitaciones conocidas de cada iteración.

#### ⚠️ Aspectos a mejorar

- **Revisar los requisitos antes de implementar.** Los errores de las iteraciones 8 y 11 se habrían evitado comprobando desde el principio el número de RF, el actor y las dependencias en la página de requisitos. Corregirlos después supuso rehacer código, pruebas, diagramas y documentación.
- **Documentar al terminar cada iteración.** En algunas páginas quedaron datos incompletos o mal copiados (fechas y duraciones reales), que hubo que revisar más tarde.
- **Control de versiones.** Al principio no subíamos la versión de los módulos con cada caso de uso ni publicábamos las releases en `main`. También debo asegurarme de hacer los commits con la cuenta de la universidad.
- **Planificación.** Varias de mis iteraciones terminaron más tarde de lo previsto, sobre todo por las correcciones, y debería haber avisado antes al equipo para registrarlo en las actas.

#### 🤖 Uso de la inteligencia artificial

He utilizado un agente de IA (Claude) como apoyo para:

- Generar una propuesta del código corregido de cliente y servidor.
- Redactar los textos de `DECISIONS.md` y de la wiki.
- Obtener los diagramas en PlantUML para importarlos en Visual Paradigm.

Todo lo generado lo he revisado y probado antes de subirlo: he ejecutado los servidores y las pantallas, he comprobado los casos de error (credenciales incorrectas, usuarios sin permiso, datos vacíos) y he corregido los diagramas tras importarlos. La IA me ha ahorrado tiempo de implementación, pero también me ha enseñado que no basta con aceptar su propuesta: hay que contrastarla siempre con los requisitos y con el código real del proyecto.

#### 📚 Aprendizajes

- Aplicar el **Proceso Unificado** en la práctica: cada iteración pasa por requisitos, análisis, diseño, implementación y pruebas, y los errores de una fase arrastran a todas las demás.
- Trabajar con **Git Flow**: ramas `feature`, pull requests revisadas, resolución de conflictos y la importancia de mantener actualizada cada rama con `develop`.
- Diseñar con **interfaces** para reducir el acoplamiento entre casos de uso y poder probar cada parte por separado.
- Hacer **ingeniería inversa** del código para obtener diagramas coherentes con la implementación.
- La importancia de la **gestión de la configuración**: versiones, releases y trazabilidad entre requisitos, código, pruebas y documentación.
- Coordinarme con mi compañera y con el resto de grupos, sobre todo cuando un caso de uso depende de otro.

#### 🏁 Valoración global

Valoro positivamente mi participación en el proyecto. Me he implicado en todas las iteraciones de nuestra pareja y he asumido la corrección de los errores cuando los detectamos, aunque reconozco que muchos se habrían evitado con una revisión más cuidadosa de los requisitos al inicio. La experiencia me ha servido para entender que el trabajo no termina cuando el código funciona: tiene que cumplir el requisito, estar probado, documentado y reflejado en Git.

**Calificación que me otorgo:** 8/10.


## 👤 Celia Barba García — Pareja C

### 🎯 Responsabilidades asumidas

Dentro de la pareja C, junto con Sheila Calzado Salcedo, me he encargado de participar en las diferentes disciplinas del desarrollo de nuestros casos de uso: requisitos, análisis, diseño, implementación y pruebas.

Mi trabajo se ha centrado principalmente en la implementación de funcionalidades, la elaboración de pruebas, la generación de informes de cobertura y la documentación de nuestras iteraciones en la wiki. El reparto de las tareas se ha realizado respetando la norma del equipo de que quien implementa una parte del sistema no es la misma persona que realiza sus pruebas.

| Iteración | Caso de uso | Requisito | Mi papel |
|---|---|---|---|
| It3 | CDU3 · Gestionar citas | RF13 | Implementación del cliente y documentación |
| It6 | CDU6 · Gestionar agendas | RF14 | Desarrollo, pruebas y cobertura |
| It9 | CDU9 · Gestionar mis citas | RF02 | Implementación, integración y cobertura |
| It12 | CDU12 · Historial de pruebas | RF04 | Participación en las tareas de la pareja |
| It15 | CDU15 · Listas de espera y huecos | RF15 | Análisis, diagramas y documentación |
| It18 | CDU18 · Incidencias y encuestas | RF05 | Implementación, integración y documentación |
| It21 | CDU21 · Estadísticas globales | RF21 | Análisis, diagramas y documentación|

Además de las tareas asociadas a nuestras iteraciones, he participado en:

- La elaboración y actualización de las páginas de la wiki del proyecto.
- La elaboración de los diagramas de casos de uso, clases de análisis, diseño y secuencia mediante Visual Paradigm.
- La documentación de las decisiones técnicas en el fichero `DECISIONS.md`.
- La elaboración de las actas de las reuniones del equipo.
- La revisión y actualización de la planificación del proyecto.
- La generación de informes de cobertura mediante JaCoCo.
- La gestión de ramas, commits y pull requests mediante Git y GitHub.

En relación con el Plan de Gestión de Configuración, también tengo asignadas las siguientes responsabilidades:

- Suplente de la coordinación del proyecto.
- Miembro del Consejo de Control de Configuración (CCB), encargado de evaluar las peticiones de cambio y participar en la toma de decisiones relacionadas con la configuración del proyecto.

### ✅ Aspectos positivos

- **Compromiso con el proyecto.** He participado activamente en las diferentes tareas asignadas a nuestra pareja, procurando cumplir los objetivos establecidos en cada iteración y colaborando con el resto de los integrantes del equipo.

- **Calidad del software.** He dedicado especial atención a las pruebas unitarias y a los informes de cobertura, consiguiendo alcanzar una cobertura del 100 % en los módulos de cliente y servidor de las iteraciones 6 y 9. Esto me ha permitido comprender mejor la importancia de comprobar tanto los casos de funcionamiento correcto como los posibles casos de error.

- **Integración entre casos de uso.** He trabajado con funcionalidades que dependen de otras iteraciones del proyecto, como la gestión de citas, las agendas y las encuestas. Esto me ha permitido comprender la importancia de definir correctamente las interfaces y mantener una comunicación adecuada entre los diferentes módulos.

- **Documentación y trazabilidad.** He contribuido a la elaboración de la documentación de nuestras iteraciones, incluyendo los diagramas, las decisiones técnicas y los informes de pruebas. He procurado mantener la coherencia entre los requisitos funcionales, el código desarrollado y la documentación de la wiki.

- **Resolución de problemas técnicos.** Durante el desarrollo he adquirido experiencia en la identificación y resolución de errores relacionados con Maven, las dependencias, la comunicación HTTP entre cliente y servidor y la actualización de las ramas del repositorio.

- **Trabajo en equipo.** La colaboración con mi compañera y con el resto del equipo me ha permitido resolver dudas, compartir conocimientos y coordinar el desarrollo de funcionalidades que presentaban dependencias entre sí.

### ⚠️ Aspectos a mejorar

- **Gestión del tiempo.** Considero que debo mejorar la organización del tiempo dedicado a cada disciplina, especialmente cuando coinciden varias tareas de implementación, pruebas y documentación.

- **Revisión inicial de los requisitos.** Debo dedicar más tiempo a comprobar los requisitos funcionales y las dependencias de cada caso de uso antes de comenzar su desarrollo, evitando posibles correcciones posteriores.

- **Documentación durante el desarrollo.** En lugar de completar toda la documentación al finalizar una iteración, considero que sería más adecuado actualizarla progresivamente conforme se realizan las diferentes tareas.

- **Autonomía en el control de versiones.** Aunque he mejorado considerablemente en el uso de Git y GitHub, todavía puedo adquirir mayor soltura en la resolución de conflictos, la gestión de ramas y la integración de cambios.

- **Estimación del esfuerzo.** Debo mejorar la estimación del tiempo necesario para realizar las tareas, teniendo en cuenta las dificultades técnicas que pueden aparecer durante el desarrollo y las dependencias con otros casos de uso.

### 🤖 Uso de la inteligencia artificial

Durante el desarrollo del proyecto he utilizado principalmente Gemini como herramienta de apoyo para realizar las siguientes actividades:

- Generar propuestas de implementación para los módulos de cliente y servidor.
- Identificar y resolver errores de compilación y ejecución.
- Elaborar propuestas de pruebas unitarias y mejorar la cobertura del código.
- Comprender las dependencias entre los diferentes casos de uso.
- Resolver dudas relacionadas con Java, Maven, Git y GitHub.
- Apoyar la elaboración de los diagramas de análisis y diseño.
- Estructurar y redactar la documentación de las iteraciones en la wiki.
- Documentar las decisiones técnicas en el fichero `DECISIONS.md`.

El uso de la inteligencia artificial me ha permitido reducir el tiempo dedicado a determinadas tareas y comprender mejor algunos conceptos técnicos. Sin embargo, también he comprobado que las soluciones propuestas no siempre se ajustan completamente a los requisitos o a la estructura del proyecto, por lo que es necesario revisarlas, adaptarlas y comprobar su funcionamiento.

Considero que la inteligencia artificial ha sido una herramienta complementaria durante el desarrollo, pero que la responsabilidad sobre las decisiones adoptadas, la calidad del código y el cumplimiento de los requisitos sigue correspondiendo a los integrantes del equipo.

### 📚 Aprendizajes

- **Proceso Unificado de Desarrollo (PUD).** He aprendido a aplicar un proceso de desarrollo iterativo e incremental en un proyecto real, comprendiendo la relación entre las disciplinas de requisitos, análisis, diseño, implementación y pruebas.

- **Arquitectura cliente-servidor.** He adquirido experiencia en la separación de responsabilidades entre el cliente y el servidor y en la comunicación entre ambos mediante peticiones HTTP.

- **Gestión de proyectos con Maven.** He aprendido a trabajar con un proyecto multimódulo, gestionar dependencias y ejecutar la compilación y las pruebas de los diferentes componentes.

- **Pruebas y cobertura del código.** He adquirido experiencia en el uso de JUnit y JaCoCo, comprendiendo cómo interpretar los informes de cobertura y detectar aquellas partes del código que necesitan pruebas adicionales.

- **Gestión de configuración y control de versiones.** He aprendido a trabajar siguiendo Git Flow, utilizando ramas `feature`, commits, pull requests y la integración de cambios en `develop`.

- **Modelado UML.** He mejorado mis conocimientos sobre la elaboración de diagramas mediante Visual Paradigm y su relación con el código desarrollado.

- **Trazabilidad del software.** He comprendido la importancia de mantener relacionados los requisitos, los casos de uso, las iteraciones, el código, las pruebas y la documentación.

- **Trabajo colaborativo.** He aprendido a coordinarme con mi compañera y con el resto del equipo, especialmente cuando existen dependencias entre las funcionalidades desarrolladas por diferentes grupos.

### 🏁 Valoración global

Valoro positivamente mi participación en el proyecto, ya que considero que he mantenido una implicación constante en las tareas asignadas a nuestra pareja y he contribuido tanto al desarrollo técnico como a la documentación y al seguimiento del proyecto.

La realización de este trabajo me ha permitido aplicar de manera práctica los conocimientos adquiridos durante la asignatura de Ingeniería del Software II y comprender que el desarrollo de un sistema software no consiste únicamente en implementar funcionalidades, sino también en garantizar su calidad, mantenibilidad, trazabilidad y correcta integración.

Aunque considero que existen aspectos que puedo mejorar, especialmente en la planificación del tiempo y en la autonomía con determinadas herramientas, estoy satisfecha con el trabajo realizado, los conocimientos adquiridos y mi evolución a lo largo del proyecto.

**Calificación que me otorgo:** 8/10.

---
## 📋 Evaluación grupal
