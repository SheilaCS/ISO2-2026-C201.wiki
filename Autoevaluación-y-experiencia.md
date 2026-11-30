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

---
## 📋 Evaluación grupal
