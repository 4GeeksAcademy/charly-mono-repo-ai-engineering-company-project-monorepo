# Rule: Layer Placement — Dónde va cada cosa

**Alcance:** Siempre activa (aplica a cualquier tarea que implique crear o modificar archivos de código de producto).

## Propósito

Garantizar que el código de producto se ubique en la carpeta correcta del monorepo, evitando duplicidades, árboles paralelos y errores de estructura que dificulten la navegación y el mantenimiento.

## Regla

Cuando el agente recibe una instrucción para construir o modificar una aplicación, servicio, agente o cualquier componente de producto, **debe**:

1. **Identificar el tipo de componente** según esta clasificación:
   - ¿Tiene interfaz de usuario y es público? → `./uis/website/`
   - ¿Tiene interfaz de usuario y es interno? → `./uis/backoffice/`
   - ¿Expone una API o procesa datos en segundo plano? → `./services/`
   - ¿Un modelo de IA hace el trabajo principal? → `./agents/`
   - ¿Es una capacidad reutilizable para agentes de producto? → `./skills/`
   - ¿Es una skill para el agente de código? → `./.agents/skills/`
   - ¿Es una regla para el agente de código? → `./.agents/rules/`
   - ¿Son datos crudos, pipelines ETL o datasets de evaluación? → `./data/`
   - ¿Es infraestructura, Docker, Terraform o config de despliegue? → `./infra/`
   - ¿Es un servidor MCP que conecta IA con sistemas? → `./mcps/`
   - ¿Es un flujo de automatización (n8n, Make, Zapier)? → `./workflows/`
   - ¿Es un script auxiliar suelto (setup, seed, lint)? → `./scripts/`
   - ¿Es una herramienta interna empaquetada (CLI, tests propios)? → `./internal/`
   - ¿Son tipos compartidos, SDKs o librerías reutilizables? → `./packages/`
   - ¿Son recursos compartidos no-código (esquemas, assets)? → `./shared/`
   - ¿Es documentación transversal (ADR, diagramas, convenciones)? → `./docs/`

2. **Leer el README.md de la carpeta destino** antes de crear cualquier archivo en ella. Cada carpeta tiene un README que documenta qué debe ir ahí y qué no.

3. **No crear carpetas de aplicación en la raíz** del monorepo ni en ubicaciones no previstas. Si no existe la carpeta adecuada, preguntar al desarrollador antes de crearla en una ubicación alternativa.

4. **No mezclar responsabilidades.** Un componente no debe distribuir su código entre varias carpetas de capa. Por ejemplo, el backoffice no debe tener lógica de API en `uis/backoffice/` — las APIs van en `services/`.

## Excepciones

- Los **scripts auxiliares** (one-off, migraciones, utilidades) van en `./scripts/` independientemente de su tecnología.
- Los **tipos compartidos** y SDKs van en `./packages/` y `./shared/`, independientemente de quién los consuma.
- La **documentación transversal** (ADR, diagramas de arquitectura) va en `./docs/`.

## Ejemplos de aplicación correcta

| Tarea                                               | Ubicación correcta     |
| --------------------------------------------------- | ---------------------- |
| Dashboard de operaciones de almacén                 | `./uis/backoffice/`    |
| API de inventario unificada                         | `./services/`          |
| Agente de atención al cliente                       | `./agents/`            |
| Skill de análisis de datos para el agente de código | `./.agents/skills/`    |
| Pipeline de ingesta de pedidos                      | `./data/pipelines/`    |
| Golden dataset para evaluar RAG                     | `./data/eval/`         |
| Servidor MCP para base de datos                     | `./mcps/`              |
| Flujo de aprobación de devoluciones en n8n          | `./workflows/`         |
| Dockerfile y config de servicios                    | `./infra/`             |
| Script de seed de datos de prueba                   | `./scripts/`           |
| CLI interna para migraciones                        | `./internal/`          |
| ADR sobre decisión de base de datos vectorial       | `./docs/`              |
