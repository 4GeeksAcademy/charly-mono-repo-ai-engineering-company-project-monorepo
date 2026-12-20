# AGENTS.md — TrackFlow Monorepo

## Propósito

Este documento define **cómo opera cualquier agente de código** (GitHub Copilot, Cursor, Windsurf, Claude Code, etc.) en este repositorio. Todo agente que interactúe con el código debe seguir este protocolo.

---

## 1. Archivos que el agente debe leer al inicio de cada sesión

Antes de escribir o modificar cualquier código, el agente **debe** leer estos archivos en este orden:

1. **`BRIEFING.md`** — Contexto de negocio completo de TrackFlow: empresa, departamentos, problemas, necesidades.
2. **`memory-bank/projectbrief.md`** — Resumen del negocio, objetivos del proyecto y problema que resuelve.
3. **`memory-bank/techContext.md`** — Stack tecnológico, decisiones de arquitectura y restricciones técnicas.
4. **`memory-bank/progress.md`** — Estado actual del desarrollo y próximos pasos previstos.
5. **`AGENTS.md`** — Este documento, para conocer el flujo de trabajo obligatorio.
6. **README.md de la carpeta destino** — Antes de tocar cualquier archivo en una carpeta, leer su `README.md` para entender qué debe ir ahí y qué no.

---

## 2. Flujo obligatorio antes de cada commit

El agente **debe seguir estos 4 pasos en orden** antes de realizar cualquier commit:

### Paso 1: Contextualización

- Leer los archivos del banco de memoria (listados en la sección 1).
- Verificar que el trabajo solicitado está alineado con el negocio, la arquitectura y el estado actual del proyecto.
- Si el trabajo solicitado entra en conflicto con alguna restricción documentada, detenerse y preguntar al desarrollador.

### Paso 2: Revisión de reglas y skills aplicables

- Revisar las reglas en `.agents/rules/` para identificar si alguna se aplica al trabajo actual (por alcance: siempre activa, por patrón de archivo, o explícitamente solicitada).
- Si existe una skill relevante para la tarea, revisar sus criterios de aceptación antes de comenzar.
- Si la tarea implica crear una skill, asegurarse de que cumpla con los requisitos de objetivo único, inputs documentados y criterios verificables.

### Paso 3: Implementación y validación

- Implementar los cambios siguiendo las convenciones del repositorio.
- Verificar que el código se ubica en la carpeta correcta según la tabla de capas del README.md raíz y los README de cada carpeta.
- **No crear carpetas de aplicación paralelas**: el código de producto va según la tabla de estructura del repositorio (sección 4). No inventar árboles alternativos.
- Si la implementación requiere cambios en el banco de memoria (nuevas decisiones de arquitectura, restricciones, cambios de alcance), actualizar los archivos relevantes en `memory-bank/`.

### Paso 4: Entrega (Pull Request)

- Crear una rama con el nombre apropiado siguiendo la convención `feature/<nombre-descripcion>`.
- Hacer commit de los cambios con un mensaje descriptivo.
- Abrir una Pull Request hacia `main`.
- Incluir en la descripción de la PR un resumen de los cambios y un enlace al archivo relevante (AGENTS.md, regla o skill según corresponda).
- Si el desarrollador lo solicita, ejecutar el flujo de entrega antes del commit final.

---

## 3. Archivos y carpetas que el agente NO debe modificar sin confirmación explícita

| Ruta                                         | Motivo                                                                                                                                                         |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `BRIEFING.md`                                | Documento fundacional. Solo se modifica si el briefing de la empresa cambia oficialmente.                                                                      |
| `CONTEXT.md`                                 | Contexto original de la plantilla. No modificar sin instrucción explícita.                                                                                     |
| `memory-bank/`                               | El banco de memoria se actualiza **solo** cuando hay nuevas decisiones de arquitectura, cambios de alcance o hitos completados. No se edita sin justificación. |
| `.agents/rules/`                             | Las reglas de desarrollo se añaden o modifican solo cuando cambian las convenciones del proyecto.                                                              |
| `.agents/skills/`                            | Las skills se actualizan cuando se identifican nuevas tareas recurrentes o cambian las existentes.                                                             |
| `docker-compose.yml` (raíz)                  | Orquestación global del stack. No modificar sin entender el impacto en todos los servicios.                                                                    |
| `package.json` / `package-lock.json` en raíz | Dependencias globales del monorepo. No modificar sin justificación.                                                                                            |
| `docs/`                                      | Documentación transversal (ADR, diagramas, convenciones). No modificar decisiones documentadas sin consultar al equipo.                                        |

**Regla general**: si un archivo contiene documentación de contexto, reglas o configuración global, preguntar antes de modificarlo.

---

## 4. Convenciones del repositorio

### Nombrado de ramas

- `feature/<descripcion>` — Nuevas funcionalidades
- `fix/<descripcion>` — Correcciones
- `docs/<descripcion>` — Documentación

### Estructura de aplicación (no crear árboles paralelos)

| Lo que se construye                           | Va en                   |
| --------------------------------------------- | ----------------------- |
| Sitio web público                             | `./uis/website/`        |
| App interna / backoffice                      | `./uis/backoffice/`     |
| APIs y servicios backend                      | `./services/`           |
| Agentes de producto                           | `./agents/`             |
| Capacidades reutilizables de agentes de prod. | `./skills/`             |
| Skills para el agente de código               | `./.agents/skills/`     |
| Reglas para el agente de código               | `./.agents/rules/`      |
| Datos crudos, pipelines, datasets, eval       | `./data/`               |
| Paquetes compartidos (SDKs, tipos, librerías) | `./packages/`           |
| Recursos sueltos compartidos (esquemas, docs) | `./shared/`             |
| Infraestructura y deploy (Docker, K8s, CI)    | `./infra/`              |
| Servidores MCP para agentes                   | `./mcps/`               |
| Automatización / orquestación (n8n)           | `./workflows/`          |
| Scripts auxiliares (setup, seed, lint)        | `./scripts/`            |
| Herramientas internas para desarrolladores    | `./internal/`           |
| Documentación transversal (ADR, diagramas)    | `./docs/`               |

### Skills de agente (`.agents/skills/`)

Cada skill debe:

- Tener un **objetivo único y claramente definido**
- Documentar sus **inputs** (qué necesita para ejecutarse)
- Tener **criterios de aceptación explícitos y verificables**
- Albergarse en una subcarpeta con un `SKILL.md` descriptivo
