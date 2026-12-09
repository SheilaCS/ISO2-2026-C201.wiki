# ⚙️ Gestión de configuración

## 🎯 Objetivo

Mantener la coherencia entre requisitos, diseño, código, pruebas y documentación. Controlamos los cambios para conocer qué contiene cada versión y poder reconstruir las entregas.

## 📁 Alcance y elementos de configuración

El proyecto utiliza Maven con un POM padre y tres módulos (`comun`, `servidor` y `cliente`):

```text
radiodiagnostico/
├── pom.xml
├── comun/
│   └── pom.xml
├── servidor/
│   └── pom.xml
└── cliente/
    └── pom.xml
```

Controlamos los siguientes elementos:

- **Requisitos y planificación:** casos de uso, estimaciones, calendario y planes.
- **Análisis y diseño:** arquitectura, interfaces y modelos de Visual Paradigm.
- **Implementación:** código del servidor, cliente y componentes simulados.
- **Construcción:** archivos POM, dependencias y configuración.
- **Pruebas y calidad:** pruebas, resultados e informes.
- **Gestión y entregas:** actas, cambios, ejecutables, manuales y notas de versión.

Cada elemento tiene una identificación, un responsable y una versión. En los hitos establecemos **líneas base revisadas y aprobadas**, que conservamos sin sobrescribir.

> 🔒 No subimos credenciales, datos clínicos reales ni archivos temporales. El código generado mediante IA requiere revisión humana.

## 👥 Organización y responsabilidades

El equipo se organiza en un trío y dos parejas.

| Responsable | Función |
|---|---|
| Coordinación | Coordinar recursos, calendario y cambios en la planificación. |
| Configuración | Mantener el plan, el inventario y los registros. |
| CCB | Evaluar cambios y autorizar líneas base y liberaciones. |
| Desarrollo | Implementar y actualizar los productos afectados. |
| Revisión y pruebas | Comprobar el trabajo y registrar resultados. |
| Construcción y liberación | Generar paquetes y publicar las entregas aprobadas. |
| Auditoría | Verificar la correspondencia entre productos y registros. |

El **Consejo de Control de Configuración —CCB—** tiene un representante de cada grupo. Nadie aprueba por sí solo sus propios cambios, y quien implementa una parte no la prueba.

## 🌿 Estrategia de ramificación

Utilizamos **Git Flow**, con `main` y `develop` protegidas. Los cambios se incorporan mediante pull requests revisadas.

| Rama | Uso |
|---|---|
| `main` | Versiones entregables con su etiqueta. |
| `develop` | Integración del trabajo terminado. |
| `feature/...` | Desarrollo de funcionalidades. |
| `release/...` | Preparación de una entrega. |
| `bugfix/...` | Corrección de un defecto o ampliación de pruebas sobre código ya integrado. Sale de `develop` y vuelve a `develop`. |
| `hotfix/...` | Corrección urgente de una versión publicada. Sale de `main` y vuelve a `main`. |

Antes de integrar, actualizamos la rama, resolvemos conflictos y comprobamos la construcción.

## 🔄 Peticiones de cambio

Registramos los cambios en **GitHub Issues** y seguimos su estado en el tablero.

Cada petición indica su motivo, elementos afectados y versión de origen. Analizamos beneficios, esfuerzo, coste, dependencias, calendario y riesgos.

El CCB decide si se **aprueba, rechaza o aplaza**. Los cambios aprobados tienen responsable, prioridad, versión prevista y criterios de aceptación.

```text
Registrar → Evaluar → Aprobar → Implementar → Verificar → Integrar y cerrar
```

El cierre exige revisión, pruebas y documentación actualizada. Mantenemos enlazados el issue, los commits y la pull request.

## 🏷️ Gestión de versiones

Seguimos **Semantic Versioning: MAJOR.MINOR.PATCH**.

- **MAJOR:** cambios que rompen la compatibilidad.
- **MINOR:** nuevas funcionalidades compatibles.
- **PATCH:** correcciones compatibles.

El producto y los módulos tienen versiones propias. Durante el desarrollo usamos `-SNAPSHOT`; las versiones publicadas quedan identificadas por etiquetas inmutables.

| Versión | Contenido |
|---|---|
| `v1.0.0` | MVP: casos de uso 1 a 15 y 18 (publicada el 30/11/2026). |
| `v1.1.0` | Casos de uso 16, 17 y 19 a 22 (publicada el 11/12/2026). |

## 🧪 Construcción del sistema

Desde la carpeta del POM padre ejecutamos:

```bash
mvn clean verify
```

Maven compila, ejecuta las pruebas y empaqueta los módulos. **GitHub Actions** comprueba automáticamente las pull requests y las integraciones.

> ✅ No fusionamos una pull request si la construcción falla o falta la revisión.

Conservamos los informes y asociamos los paquetes generados a sus versiones.

## 📦 Liberaciones

Preparamos cada entrega en una rama `release/...`. Antes de publicarla comprobamos:

- Funcionalidades previstas integradas.
- Construcción y pruebas correctas.
- Trazabilidad actualizada.
- Auditoría realizada.
- Autorización del CCB.

La coordinadora crea la etiqueta y el responsable de liberación publica los paquetes y las notas de versión. Incluimos ejecutables, configuración de ejemplo, recursos necesarios e instrucciones de instalación.

> 🏷️ Una versión publicada no se modifica: las correcciones generan una nueva versión.

## 📊 Seguimiento

La wiki, las actas, los issues y el tablero relacionan las decisiones con las tareas y los resultados.

En las reuniones semanales revisamos el avance, las horas, las incidencias y las desviaciones. El responsable de configuración prepara informes de estado.

Las auditorías comprueban las funcionalidades verificadas y la correspondencia entre inventario, versiones, etiquetas y paquetes.

El plan se revisa al finalizar cada fase o cuando cambia la organización o la forma de trabajar. Las modificaciones se registran, se aprueban y se comunican al equipo.

La rama `bugfix/modulo-comun` (desde `develop`) crea el módulo `comun` y separa el cliente del servidor (ver [[Decisiones]]).