# ✅ Evaluación de Calidad 

> **Evaluación de calidad de la versión 1.0.0 (MVP).** El informe completo, con los indicadores, la evaluación por iteración, el registro de hallazgos de seguridad y los requisitos no funcionales, está en el documento [Evaluación de calidad v1.0.0 (PDF)](https://github.com/SheilaCS/ISO2-2026-C201/blob/5de832bc98442a68cf267f7b071d745643f7b7a6/Plantilla_Trabajo_Evaluacio%CC%81n_de_Calidad_ISOii_v2_0.pdf)

## 📊 Indicadores de seguimiento

Para evaluar el cumplimiento de los objetivos de calidad definidos para el proyecto se utilizaron los siguientes indicadores:

| Indicador | Qué mide | Valor objetivo | Evidencia |
|------------|-----------|----------------|-----------|
| Pruebas unitarias ejecutadas y aprobadas por caso de uso | Cobertura funcional de las pruebas | 100 % de las pruebas en verde en cada iteración | Informe de JUnit y salida de `mvn clean verify` |
| Pull requests fusionadas sin revisión | Cumplimiento de la revisión obligatoria | 0 | Historial de pull requests en GitHub |
| Casos de uso con `mvn clean verify` en verde | Estado de la construcción | 100 % en cada integración en `develop` | GitHub Actions y salida de `mvn clean verify` |
| Pruebas de acceso no autorizado ejecutadas por iteración clínica | Cumplimiento de la confidencialidad | Al menos una por iteración con datos clínicos | Página de la iteración en la wiki |
| Hallazgos de seguridad detectados y corregidos por iteración | Eficacia de la revisión de seguridad | Todos los hallazgos corregidos antes de cerrar la versión | Historial de pull requests y actas |
| Integraciones externas definidas como interfaz | Cumplimiento de la interoperabilidad | 100 % de las integraciones externas | Revisión de las interfaces en el repositorio |
| Casos de uso con pruebas unitarias | Cumplimiento de la testabilidad | 100 % de los casos de uso | Estructura del proyecto y `mvn clean verify` |

Estos indicadores no pretenden ser una métrica exhaustiva de la calidad del producto, sino una herramienta de seguimiento que permita detectar desviaciones y corregirlas durante el desarrollo.

Al tratarse de un proyecto académico, la evaluación se apoya en una combinación de pruebas automatizadas, revisiones manuales y comprobaciones documentadas.

### 🎯 Actividades de evaluación

La evaluación de los requisitos no funcionales se apoyó en distintas actividades realizadas durante el desarrollo:

- Pruebas unitarias.
- Revisión por pull request.
- Pruebas de acceso no autorizado.
- Revisión en la reunión semanal. 
- Pruebas de integración del flujo clínico completo
- Pruebas de acceso no autorizado con la matriz rol × acción.
- Revisión de auditoría. 
- Revisión de mantenibilidad. 
- Revisión de compatibilidad.

## ✅ Relación entre evaluación y requisitos no funcionales

Con el objetivo de garantizar la trazabilidad entre los requisitos no funcionales y las actividades de evaluación realizadas, cada requisito se ha asociado con al menos un mecanismo de comprobación.

### 🛡️ Requisitos de seguridad

| RNF | Actividad de evaluación | Momento |
|------|-------------------------|----------|
| RNF-SEG-01 | Pruebas de acceso no autorizado y pruebas de integración | Iteraciones con CDU1 y evaluación final |
| RNF-SEG-02 | Pruebas de acceso no autorizado y matriz rol × acción | Iteraciones con datos clínicos y evaluación final |
| RNF-SEG-03 | Revisión de auditoría | Evaluación final |
| RNF-SEG-04 | Pruebas de acceso no autorizado y matriz rol × acción | Iteraciones con datos clínicos y evaluación final |
| RNF-SEG-05 | Pruebas de acceso no autorizado (de modificación) y revisión por Pull Request | Iteraciones con datos clínicos, cada Pull Request sobre casos de uso clínicos y evaluación final |
| RNF-SEG-06 | Revisión de auditoría | Evaluación final |


### 🔎 Registro de hallazgos de seguridad

Hallazgos detectados en la versión 1.0.0 (MVP). Se aceptaron inicialmente como limitaciones del MVP y se han corregido después, antes de la entrega. Constan en la sección «Seguridad» de DECISIONS.md y en el apartado 1.5 del [informe de evaluación de calidad (PDF)](https://github.com/SheilaCS/ISO2-2026-C201/blob/5de832bc98442a68cf267f7b071d745643f7b7a6/Plantilla_Trabajo_Evaluacio%CC%81n_de_Calidad_ISOii_v2_0.pdf).

| Nº | Hallazgo | Detectado | Riesgo | Resolución | Estado |
|---|---|---|---|---|---|
| H-01 | En Mis citas (CDU9) el servidor recibía el ID del paciente en la petición, sin sesión | 23/11 | Confidencialidad (RNF-SEG-02 y 04) | Corregido en la PR #119. El servidor de Mis citas exige autenticación. El paciente solo accede a las citas del paciente vinculado a su usuario (403 en caso contrario). El médico solo puede consultar y el resto de roles queda excluido. `mvn clean verify` en verde. Detalle en la sección «Corrección de la revisión» de `DECISIONS.md` | Corregido en `hotfix/autenticacion-servidores` (#PR #120)|
| H-02 | Citas, agendas, solicitudes y parámetros no comprobaban sesión ni rol | 23/11 | Control de acceso (RNF-SEG-01 y 02) | Solicitudes y parámetros ya comprobaban sesión y rol. La PR #119 añade la misma comprobación a citas y agendas: el administrativo tiene acceso completo, el médico solo lectura y los demás roles reciben 403. Los servidores que se llaman entre sí usan una cuenta de servicio. `mvn clean verify` en verde. Detalle en `DECISIONS.md` | Corregido en `hotfix/autenticacion-servidores` (#PR #120) |

### 🔗 Requisitos de comunicación e interoperabilidad

| RNF | Actividad de evaluación | Momento |
|------|-------------------------|----------|
| RNF-COM-01 a RNF-COM-05 | Revisión de interfaces y pruebas de integración | Cada Pull Request sobre CDU1, CDU8 y CDU22 y evaluación final |
| RNF-COM-06 | Revisión de interfaces y revisión de compatibilidad | Pull Request de CDU8 y CDU22 y evaluación final |

### 🧩 Requisitos de mantenibilidad

| RNF | Actividad de evaluación | Momento |
|------|-------------------------|----------|
| RNF-MAN-01 | Revisión de mantenibilidad y `mvn clean verify` | Cada iteración y evaluación final |
| RNF-MAN-02 | Revisión por Pull Request | Cada cambio |
| RNF-MAN-03 | `mvn clean verify` y revisión por Pull Request | Cada Pull Request e integración |
| RNF-MAN-04 | Pruebas unitarias y `mvn clean verify` | Cada iteración |
| RNF-MAN-05 | Revisión por Pull Request y revisión en reunión semanal | Cada cambio y cada semana |
| RNF-MAN-06 | Revisión de mantenibilidad | Evaluación final |
| RNF-MAN-07 | Pruebas de integración | Evaluación final |

## 📝 Conclusiones

Todos los requisitos no funcionales definidos cuentan con al menos una actividad de evaluación asociada.

La evaluación no se realizó únicamente al final del proyecto, sino que se distribuyó a lo largo de las distintas iteraciones mediante revisiones de código, pruebas automatizadas, ejecución periódica de `mvn clean verify`, pruebas de integración y revisiones por Pull Request.

La combinación de estas actividades permitió realizar un seguimiento continuo de la calidad del proyecto, garantizando la trazabilidad entre los objetivos de calidad definidos, los requisitos no funcionales identificados y las evidencias obtenidas durante la evaluación.