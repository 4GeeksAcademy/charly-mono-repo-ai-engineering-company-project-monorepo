# Skill: memory-bank-update

**Objetivo único:** Actualizar el banco de memoria (`memory-bank/`) del monorepo para reflejar nuevas decisiones de arquitectura, cambios de alcance, hitos completados o restricciones identificadas durante una sesión de trabajo.

## Cuándo usarla

El agente debe invocar (o el desarrollador puede solicitar) esta skill cuando:

- Se completa un hito del proyecto.
- Se toma una decisión de arquitectura.
- Se identifica una nueva restricción técnica o de negocio.
- Cambia el alcance de un departamento o funcionalidad.
- Se crea o modifica una regla o skill en `.agents/`.
- Al finalizar cualquier sesión que haya producido cambios significativos en el proyecto.

## Inputs

| Input            | Tipo          | Descripción                                                                         | Obligatorio                    |
| ---------------- | ------------- | ----------------------------------------------------------------------------------- | ------------------------------ |
| `decision_type`  | string        | Tipo de cambio: `architecture`, `milestone`, `constraint`, `scope`, `rule`, `skill` | Sí                             |
| `description`    | string        | Descripción detallada de la decisión o cambio ocurrido                              | Sí                             |
| `affected_files` | array[string] | Lista de archivos creados o modificados como resultado de la decisión               | Sí                             |
| `rationale`      | string        | Justificación de la decisión o cambio (por qué se tomó esta decisión y no otra)     | Sí                             |
| `session_date`   | string        | Fecha de la sesión en formato ISO 8601 (YYYY-MM-DD)                                 | No (por defecto: fecha actual) |

## Proceso

1. **Leer** el archivo `memory-bank/progress.md` actual para conocer el estado previo.
2. **Clasificar** el tipo de cambio según `decision_type`:
   - `architecture`: Añadir entrada al registro de decisiones de arquitectura en `progress.md`.
   - `milestone`: Actualizar el estado actual y los próximos pasos en `progress.md`.
   - `constraint`: Actualizar `techContext.md` si es técnica, o `projectbrief.md` si es de negocio.
   - `scope`: Actualizar `projectbrief.md` con los cambios de alcance.
   - `rule` o `skill`: Actualizar `progress.md` y, si es relevante, `AGENTS.md`.
3. **Actualizar** los archivos del banco de memoria que correspondan.
4. **Verificar** que el banco de memoria resultante refleje tanto el contexto de negocio como el técnico.
5. Una skill **nunca debe eliminar** información existente del banco de memoria a menos que el desarrollador lo indique explícitamente. Siempre añade o modifica.

## Output

El banco de memoria actualizado con la nueva información. El agente debe informar al desarrollador de qué archivos se modificaron y por qué.

## Criterios de Aceptación (verificables)

1. **CA-01 — Consistencia de negocio y técnico.** El banco de memoria actualizado debe contener información tanto de negocio (`projectbrief.md`) como técnica (`techContext.md`). No es válida una actualización que solo toque uno de los dos aspectos.

2. **CA-02 — Trazabilidad.** El cambio debe quedar registrado en `memory-bank/progress.md` con la fecha, el tipo de decisión y una descripción. Cualquier persona (o agente) que lea el banco debe poder entender qué cambió y cuándo.

3. **CA-03 — No destrucción.** La skill no debe eliminar entradas previas del registro de decisiones ni datos existentes. La información histórica se conserva; solo se añaden o modifican entradas.

4. **CA-04 — Archivos afectados documentados.** La actualización debe listar los archivos que se crearon o modificaron como resultado de la decisión, para que otro agente o desarrollador pueda localizar rápidamente el código relacionado.

5. **CA-05 — Lectura previa.** El agente debe leer el banco de memoria antes de modificarlo. Si no lo hace, la skill no se considera ejecutada correctamente.

## Ejemplo de uso

```markdown
## Decisión de Arquitectura — 2026-12-20

**Tipo:** architecture
**Descripción:** Se decide usar FastAPI como framework centralizado en services/ en lugar de microservicios.
**Archivos afectados:** services/README.md, memory-bank/techContext.md
**Justificación:** El equipo es pequeño (7 personas) y la fragmentación prematura ralentizaría el desarrollo. Una API monolítica con routers por dominio es más mantenible al inicio.
```
