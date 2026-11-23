# 🔁 Iteración 7

## 📌 ¿Qué se ha realizado en la iteración 7?

El requisito funcional **RF10** se realiza mediante el **CDU7 — Registrar la realización de la prueba**, correspondiente al registro de la realización de una prueba diagnóstica y de sus incidencias por parte del médico.

Forma parte de la fase de **Construcción** y está asignado al trío formado por Juan Manuel Ferrero, Mateo Bretaño y Tomás Rodríguez.

Iteración en curso. Los apartados se irán completando a medida que se realicen.

**Dependencias:** RF01 para la autenticación, RF06 (solicitud de la prueba) y RF13 (cita de la prueba), ya que la realización se registra sobre una prueba solicitada y citada.

## ℹ️ Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)
6. [Resumen](#resumen)

---

## Requisitos

Propuesta de requisitos y reglas de negocio: por hacer.

### Análisis textual gráfico del caso de uso

Por hacer.

---

## Análisis

**Vista estática – Diagrama de clases de análisis**

### Aplicación Servidor

Por hacer.

### Aplicación Cliente

Por hacer.

---

## Diseño

**Vista estática – Diagrama de clases de diseño**

### Aplicación Servidor

Por hacer.

### Aplicación Cliente

Por hacer.

---

**Vista dinámica – Diagrama de secuencia de diseño**

### Aplicación Servidor

Por hacer.

### Aplicación Cliente

Por hacer.

---

## Implementación

### Aplicación Servidor

Por hacer.

### Aplicación Cliente

Por hacer.

### Integración

Por hacer.

---

## Pruebas

### Aplicación Servidor

Por hacer.

#### Cobertura con JaCoCo

Por hacer.

### Aplicación Cliente

Por hacer.

#### Cobertura con JaCoCo

Por hacer.

### Pruebas de acceso no autorizado

Esta actividad evalúa **RNF-SEG-02** y **RNF-SEG-04** (confidencialidad) y, en las acciones de modificación, **RNF-SEG-05** (integridad).

Solo el rol `MEDICO` puede registrar la realización de una prueba. Los demás roles deben ser rechazados.

| Usuario | Rol | Acción | Resultado esperado | Resultado obtenido |
|---|---|---|---|---|
| `medico.demo` | `MEDICO` | Registrar la realización | Permitido | Por hacer |
| `administrativo.demo` | `ADMINISTRATIVO` | Registrar la realización | `403` — rechazado | Por hacer |
| `paciente.demo` | `PACIENTE` | Registrar la realización | `403` — rechazado | Por hacer |
| `admin.demo` | `ADMINISTRADOR` | Registrar la realización | `403` — rechazado | Por hacer |
| Credenciales incorrectas | — | Registrar la realización | `401` — rechazado | Por hacer |

**Prueba unitaria:** por hacer (captura del test que comprueba los rechazos).

**Comprobación manual:** por hacer (captura de la pantalla con un rol no autorizado).

### Revisión independiente

Por hacer.

---

## Resumen

| Fase | Responsable | Estado | Observaciones |
|---|---|---|---|
| Requisitos | Trío | Por hacer | Requisitos, reglas de negocio y análisis textual. |
| Análisis | Según reparto | Por hacer | Diagramas del servidor y del cliente. |
| Diseño | Según reparto | Por hacer | Clases y secuencias. |
| Implementación del servidor | Según reparto | Por hacer | — |
| Pruebas del servidor | Según reparto | Por hacer | — |
| Implementación y pruebas del cliente | Según reparto | Por hacer | — |
| Pruebas de acceso no autorizado | Según reparto | Por hacer | RNF-SEG-02, RNF-SEG-04 y RNF-SEG-05. |
| Revisión e integración | Otro integrante | Por hacer | Aprobación y checks correctos antes del merge. |

⏱️ **Horas previstas — planificación base:** XX h.  
💰 **Coste previsto — planificación base:** XX €.  
📅 **Duración prevista — planificación base:** XX días laborables.  
**Horas reales:** por completar.  
**Duración real:** por completar al cerrar la iteración.

**Seguimiento:** [Issue #16 — Entregar Iteración 7](https://github.com/SheilaCS/ISO2-2026-C201/issues/16).

**Planificación completa:** [Planificación](https://github.com/SheilaCS/ISO2-2026-C201/wiki/Planificaci%C3%B3n).