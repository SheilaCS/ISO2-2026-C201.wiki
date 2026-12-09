# 🧩 Organización del proyecto

Esta página explica cómo nos organizamos como equipo. Los plazos, horas y costes están en [[Planificación]].

## 👥 Equipo y roles

| Miembro | Rol | Grupo |
|---------|-----|-------|
| Sheila | Coordinadora | C |
| Celia | Secretario | C |
| Yasmine | Experta en Maven | B |
| Mateo | Experto en Git | Trío |
| Tomás | Experto en Git | Trío |
| Miriam | Experta en Git | B |
| Juan Manuel | Experto en Maven | Trío |

- **Coordinadora:** organiza el trabajo, mantiene el tablero y las tareas, y convoca las reuniones.
- **Secretario:** levanta las actas y mantiene `DECISIONS.md`.
- **Experto en Maven:** mantiene el `pom.xml` padre y la estructura multimódulo.
- **Experto en Git:** vela por Git Flow, las ramas y las pull requests.

La responsabilidad final del proyecto es de todo el equipo.

## 🖇️ Cómo repartimos el trabajo

Somos siete personas, así que un único caso de uso no da trabajo para todos. Nos dividimos en **tres grupos** (un trío y dos parejas) y cada grupo desarrolla a la vez un caso de uso distinto. El reparto es **por casos de uso**, no por capas ni por áreas: cada grupo hace su caso de uso completo, con su parte de servidor y de cliente.

| Grupo | Integrantes | Casos de uso (CDU) |
|-------|-------------|--------------------|
| Trío | (3 nombres) | 1, 4, 7, 10, 13, 16, 19, 22 |
| Pareja B | (2 nombres) | 2, 5, 8, 11, 14, 17, 20 |
| Pareja C | (2 nombres) | 3, 6, 9, 12, 15, 18, 21 |

Reglas de reparto:
- Cada grupo sigue siempre el mismo patrón de casos de uso.
- Las personas **rotan** entre los puestos de los grupos, para que todos participen en todas las partes del sistema.
- Dentro de un grupo, requisitos, análisis y diseño se reparten entre todos.
- **Quien implementa una parte del sistema no la prueba.** En las parejas, cada persona implementa una parte y prueba la otra. En el trío, una persona implementa el servidor, otra el cliente y las pruebas las hacen quienes no han implementado esa parte.
- Los casos de uso se numeran por prioridad (CDU1 a CDU22) y el CDU n se realiza en la iteración n.

## 🏛️ Arquitectura y trabajo en paralelo

El sistema es cliente-servidor y es un proyecto Maven multimódulo con **tres módulos**:

| Módulo | Contenido | Depende de |
|--------|-----------|------------|
| `comun` | Tipos compartidos: `Rol`, `Sesion`, `Permiso`, `Prioridad` e `IAutenticacionService` | Nada |
| `servidor` | Lógica de cada caso de uso y servidores HTTP | `comun` |
| `cliente` | Pantallas (Swing) y clientes HTTP | `comun` |

El cliente **no usa clases del servidor**: solo comparte con él el módulo `comun` y le habla únicamente por HTTP. La dependencia del cliente hacia `servidor` existe solo para las pruebas, que arrancan servidores de prueba.

```mermaid
flowchart LR
    subgraph CLI["cliente"]
        GUI["Pantallas Swing"]
        HC["Clientes HTTP"]
    end
    subgraph COM["comun"]
        T["Rol, Sesion, Permiso,<br/>Prioridad, IAutenticacionService"]
    end
    subgraph SRV["servidor"]
        HS["Servidores HTTP<br/>(puertos 8080 a 8101)"]
        L["Lógica de los casos de uso"]
    end
    GUI --> HC
    HC -- "HTTP" --> HS
    HS --> L
    CLI -. "usa" .-> COM
    SRV -. "usa" .-> COM
```

El inicio de sesión (CDU1) también va por HTTP: `LoginGUI` llama a `POST /autenticacion/login` en el puerto 8101, y el servidor comprueba las credenciales con HTTP Basic.

Para que los grupos no se bloqueen entre sí, lo que aún no existe se sustituye por componentes simulados (*mocks*) hasta que se entrega la implementación real. La integración real se hace en orden.

## 🤖 Uso de la inteligencia artificial

- **Lo hace el equipo:** requisitos, planificación, diseño, decisiones de arquitectura y diseño de pruebas.
- **Lo hacen los agentes de IA:** implementación del diseño y de los casos de prueba.
- Todo el código generado lo revisa una persona antes de integrarse.
- Cada miembro usa su modelo en plan gratuito (ChatGPT, Claude o Gemini).

## 📈 Flujo de trabajo

1. Toda decisión se toma en una reunión y se recoge en su **acta** ([[Actas de Reuniones]]).
2. Cada compromiso del acta se convierte en un **issue**, con el identificador del caso de uso en el título, asignado a una persona.
3. El issue se sigue en el **tablero Kanban** (Backlog, En curso, En revisión, Hecho).
4. La persona responsable trabaja en una rama `feature/cduXX-nombre` creada desde `develop`.
5. Al terminar abre una **pull request** a `develop`, que revisa otra persona. No se hacen commits directos en `main`.
6. Al cerrar una versión se etiqueta en el repositorio.

Más detalle en [[Gestión de configuración]].

## 🔤 Convenciones de nombres

- Módulos Maven: `comun`, `servidor` y `cliente`. Cada caso de uso es un paquete dentro de ellos (por ejemplo, `solicitudes`).
- Ramas: `feature/cduXX-nombre`.
- Issues: el título empieza por el identificador del caso de uso.
- Commits: indican el módulo afectado.

## 📊 Casos de uso, requisitos y módulos
<img width="888" height="584" alt="Captura de pantalla 2026-11-04 a las 15 33 03" src="https://github.com/user-attachments/assets/15c36287-2feb-408f-b2ce-017770cfde8e" />



| CDU | RF | Caso de uso | Grupo | Módulo |
|-----|----|-------------|-------|--------|
| 1 | RF01 | Iniciar sesión (SSO) | Trío | cdu01-autenticacion |
| 2 | RF06 | Solicitar prueba diagnóstica | B | cdu02-solicitudes |
| 3 | RF13 | Gestionar citas | C | cdu03-citas |
| 4 | RF12 | Gestión de pacientes | Trío | cdu04-pacientes |
| 5 | RF17 | Configurar parámetros | B | cdu05-parametros |
| 6 | RF14 | Gestionar agendas | C | cdu06-agendas |
| 7 | RF10 | Registrar realización e incidencias | Trío | cdu07-realizacion |
| 8 | RF09 | Informes e imágenes | B | cdu08-informes |
| 9 | RF02 | Gestionar mis citas | C | cdu09-mis-citas |
| 10 | RF18 | Roles y permisos | Trío | cdu10-roles |
| 11 | RF19 | Auditoría | B | cdu11-auditoria |
| 12 | RF04 | Historial de pruebas | C | cdu12-historial |
| 13 | RF03 | Notificaciones y recordatorios | Trío | cdu13-notificaciones |
| 14 | RF08 | Estado de solicitudes y agendas | B | cdu14-estado-solicitudes |
| 15 | RF15 | Listas de espera y huecos | C | cdu15-listas-espera |
| 16 | RF07 | Prescribir seguimientos | Trío | cdu16-seguimientos |
| 17 | RF22 | Consultar seguimiento (paciente) | B | cdu17-seguimiento-paciente |
| 18 | RF05 | Incidencias y encuestas | C | cdu18-encuestas |
| 19 | RF11 | Estadísticas del médico | Trío | cdu19-estadisticas-medico |
| 20 | RF16 | Informes operativos | B | cdu20-informes-operativos |
| 21 | RF21 | Estadísticas globales | C | cdu21-estadisticas-globales |
| 22 | RF20 | Configurar integraciones | Trío | cdu22-integraciones |

Las fechas y versiones de cada iteración están en [[Planificación]].