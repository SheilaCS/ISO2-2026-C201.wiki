## 🎯 Criterios de calidad

Tras analizar el proyecto, hemos seleccionado las características de calidad de la norma **ISO 25010** más adecuadas a un sistema sanitario que maneja datos clínicos, tiene cuatro tipos de usuario y debe integrarse con otros sistemas hospitalarios. Para cada una indicamos su justificación, las subcaracterísticas que priorizamos, los requisitos funcionales con los que se relaciona y cómo la controlaremos.

| Característica | Subcaracterísticas priorizadas | Requisitos relacionados |
|----------------|-------------------------------|-------------------------|
| 🛡️ Seguridad | Confidencialidad, Integridad, Autenticidad, Contabilidad | RF01, RF18, RF19 |
| 🔌 Compatibilidad | Interoperabilidad | RF01, RF09, RF20 |
| ⚒️ Mantenibilidad | Modularidad, Reusabilidad, Testabilidad | Todos (arquitectura) |

### 🛡️ Seguridad

**Justificación:** es la característica más crítica del proyecto, ya que el sistema gestiona historiales clínicos e imágenes médicas de pacientes, datos especialmente protegidos. Un fallo aquí tendría consecuencias legales y sobre la privacidad de las personas.

**Subcaracterísticas priorizadas (ISO 25010):**
- **Confidencialidad:** cada usuario accede solo a los datos que le corresponden (el paciente a los suyos, el médico a los de sus pacientes).
- **Integridad:** los informes, imágenes y citas no pueden modificarse sin autorización.
- **Autenticidad:** la identidad de cada usuario se verifica mediante SSO corporativo.
- **Contabilidad:** toda acción sobre datos clínicos queda registrada y es atribuible a un usuario.

Como referencia complementaria, el enfoque coincide con la tríada CID de ISO 27001; la disponibilidad la tratamos dentro de la fiabilidad.

**Requisitos relacionados:** RF01 (SSO), RF18 (roles y permisos), RF19 (auditoría).

**Cómo la controlaremos:**
- Control de acceso basado en roles en todos los módulos.
- Registro de auditoría de accesos a datos clínicos.
- Pruebas de acceso no autorizado (un rol intentando acciones de otro).
- Revisión de seguridad en las pull requests de los módulos que manejan datos clínicos.

### 🔌 Compatibilidad (interoperabilidad)

**Justificación:** el enunciado exige que la aplicación se integre de forma fácil y progresiva con SSO, HCE, sistema de admisión y RIS/PACS mediante los estándares DICOM, HL7 y FHIR. Además, el sistema es cliente-servidor y debe admitir distintos clientes (escritorio, móvil y web).

**Subcaracterística priorizada:** **Interoperabilidad**, es decir, intercambiar información con otros sistemas y poder usarla.

**Requisitos relacionados:** RF01 (SSO), RF09 (informes e imágenes), RF20 (configuración de integraciones).

**Cómo la controlaremos:**
- Programación orientada a interfaces: cada integración externa se define como una interfaz, con implementaciones simuladas (*mocks*) mientras no exista el sistema real.
- Uso de estándares (DICOM, HL7, FHIR) en los contratos de intercambio.
- Pruebas de integración en la iteración N.

### ⚒️ Mantenibilidad

**Justificación:** desarrollamos de forma iterativa e incremental, con un módulo Maven por caso de uso. Para que los módulos evolucionen de forma independiente necesitamos bajo acoplamiento y alta cohesión (principios SOLID).

**Subcaracterísticas priorizadas:**
- **Modularidad:** un cambio en un módulo impacta lo mínimo en los demás.
- **Reusabilidad:** los componentes comunes (por ejemplo, autenticación) se reutilizan entre módulos.
- **Testabilidad:** cada módulo puede probarse de forma aislada.

**Cómo la controlaremos:**
- Estructura multimódulo en Maven, con comunicación entre módulos solo a través de interfaces.
- Git Flow y revisión de código mediante pull requests.
- Pruebas unitarias por módulo y criterios de aceptación (*definition of done*) en cada issue.