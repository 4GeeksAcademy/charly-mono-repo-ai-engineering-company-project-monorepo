# TrackFlow — Progress

## Estado Actual del Desarrollo

### Hito Actual: Infraestructura de Agentes (Monorepo AI Setup)

- ✅ Briefing de empresa copiado en `BRIEFING.md`
- ✅ Banco de memoria creado (`memory-bank/`) con contexto de negocio y técnico
- ✅ `AGENTS.md` definido con flujo de trabajo de 4+ pasos antes de cada commit
- ✅ Regla de desarrollo documentada en `.agents/rules/`
- ✅ Skill de agente implementada en `.agents/skills/`
- ✅ Estructura de carpetas de aplicación mapeada (sin crear las apps aún)

### Próximos Pasos Previstos

1. **Hito Web** — Construir el sitio web corporativo público en `./uis/website`
2. **Hito Programming** — Construir la API FastAPI centralizada en `./services/`
3. **Hito Backend** — Implementar la API de inventario unificada y endpoints de dominio
4. **Hito Telemetría** — Centralizar logging y monitorización
5. **Hito RAG** — Implementar base de conocimiento semántica para atención al cliente
6. **Hito Agents** — Construir agentes: atención al cliente, RR.HH., comercial
7. **Hito Workflows** — Automatizar procesos cross-departamento con n8n
8. **Hito Tiempo Real** — Dashboards en tiempo real y alertas

## Decisiones Pendientes

- [ ] Framework concreto de frontend (Next.js u otro) para website y backoffice
- [ ] Framework de agentes (LangChain, LangGraph u otro)
- [ ] Proveedor de base de datos vectorial para RAG
- [ ] Estrategia de CI/CD para acelerar despliegues
- [ ] Estrategia multilingüe (español primero o inglés primero)

## Registro de Decisiones de Arquitectura

| Fecha      | Decisión                                 | Contexto                                                              |
| ---------- | ---------------------------------------- | --------------------------------------------------------------------- |
| 2026-12-20 | API FastAPI centralizada en `services/`  | Evitar microservicios prematuros; un solo API con routers por dominio |
| 2026-12-20 | Banco de memoria en `memory-bank/`       | Contexto persistente para el agente; se actualiza con cada hito       |
| 2026-12-20 | `.agents/` separado de `agents/` y `skills/` | Configuración del agente de código ≠ código de producto; `.agents/skills/` = skills del agente de desarrollo, `skills/` = capacidades de agentes de producto |
| 2026-12-20 | Tabla completa de 15 carpetas del monorepo | Se documentaron todas las carpetas (uis/, services/, agents/, skills/, mcps/, data/, packages/, shared/, workflows/, scripts/, internal/, infra/, docs/, .agents/) en AGENTS.md, layer-placement.md, projectbrief.md y techContext.md |
