# TrackFlow — Tech Context

## Stack Tecnológico

### Backend

- **Lenguaje principal:** Python 3.11+
- **Framework API:** FastAPI (servicio centralizado en `./services/`)
- **Workers asíncronos:** Celery o tareas FastAPI Background (solo cuando sea necesario separar del API principal)
- **Base de datos:** PostgreSQL (principal), conectar con sistemas heredados según se requiera

### Frontend

- **Framework:** React / Next.js para `./uis/website` y `./uis/backoffice`
- **Estilos:** Tailwind CSS o similar
- **Dashboard:** Componentes reutilizables entre website y backoffice

### Datos e IA

- **Librerías de datos:** Pandas, NumPy
- **Agentes de producto:** Framework de agentes (LangChain / LangGraph o similar) en `./agents/`
- **Skills de agentes de producto:** Capacidades reutilizables para los agentes que construye TrackFlow en `./skills/`
- **Skills del agente de código:** Capacidades reutilizables para la herramienta de desarrollo (GitHub Copilot, Cursor, etc.) en `./.agents/skills/`
- **RAG:** Base de conocimiento semántica indexada (vector store)
- **ML:** Modelos para clasificación de estado de productos en devoluciones

### Infraestructura

- **Contenedores:** Docker, docker-compose en raíz
- **Orquestación:** Servicios definidos en `./infra/`
- **Scripts:** Automatizaciones en `./scripts/`
- **Telemetría y logging:** Centralizados para los dos países (EE.UU. y España)

## Decisiones de Arquitectura Tomadas

1. **API centralizada, no microservicios.** Se evita la fragmentación temprana. Un solo proyecto FastAPI con routers por dominio (inventario, transportistas, devoluciones, clientes, etc.). Solo se extrae un worker cuando sea estrictamente necesario.

2. **Monorepo con responsabilidades únicas por carpeta.** Cada carpeta raíz tiene un propósito definido: `uis/` para frontends, `services/` para APIs, `agents/` para agentes, `data/` para datos y pipelines. No crear árboles paralelos.

3. **Banco de memoria como fuente de verdad para el agente.** El agente lee `memory-bank/` al inicio de cada sesión. Este banco se actualiza con cada decisión, cambio de arquitectura o hito completado.

4. **Separación clara entre configuración del agente y código de producto.** `.agents/` contiene reglas y skills para el agente de código. `agents/` y `skills/` contienen código de producto (agentes y capacidades que construye la empresa).

5. **Soporte multilingüe opcional.** Se recomienda empezar con un idioma base (español o inglés) y añadir el segundo cuando la infraestructura lo soporte.

## Restricciones Técnicas

- **Dos países, dos almacenes, dos WMS distintos.** Los Ángeles usa software comercial; Zaragoza usa hoja de cálculo avanzada. La API de inventario unificada debe abstraer ambos.
- **Ocho transportistas** con APIs y portales distintos. El motor de selección y seguimiento unificado debe integrarse con cada uno.
- **ERP heredado** de principios de los 2010. Las integraciones existentes no están documentadas.
- **Proveedores cloud distintos** para cada país. La telemetría debe ser centralizada.
- **El equipo de tecnología (Zaragoza) no tiene visibilidad en tiempo real** de los sistemas en Los Ángeles.
- **Despliegues lentos** (1-2 semanas por funcionalidad). Se busca mejorar con automatización y CI/CD.

## Carpetas de Aplicación

| Carpeta            | Contenido                                                  | Tecnología esperada  |
| ------------------ | ---------------------------------------------------------- | -------------------- |
| `./uis/website`    | Sitio público corporativo                                  | React/Next.js        |
| `./uis/backoffice` | App interna de operaciones                                 | React/Next.js        |
| `./services/`      | API FastAPI centralizada                                   | FastAPI + PostgreSQL |
| `./agents/`        | Agentes de IA de producto                                  | LangChain/LangGraph  |
| `./skills/`        | Capacidades reutilizables para agentes de producto         | Python / prompts     |
| `./mcps/`          | Servidores MCP para conectar IA con sistemas               | Python / TypeScript  |
| `./data/`          | Datos crudos, pipelines ETL, datasets procesados y eval    | Python / SQL         |
| `./packages/`      | Librerías compartidas (tipos, SDKs, componentes)           | TypeScript / Python  |
| `./shared/`        | Recursos compartidos no-código (esquemas, assets)          | JSON / YAML / assets |
| `./workflows/`     | Automatización y orquestación (n8n)                        | n8n / JSON           |
| `./scripts/`       | Scripts auxiliares (setup, seed, lint, migraciones)        | Python / bash        |
| `./internal/`      | Herramientas internas para desarrolladores (CLIs, tests)   | Python / TypeScript  |
| `./infra/`         | Infraestructura (Docker, K8s, Terraform, CI/CD)            | Dockerfile / HCL     |
| `./docs/`          | Documentación transversal (ADR, diagramas, convenciones)   | Markdown / diagrams  |
| `./.agents/`       | Configuración del agente de código (reglas + skills)       | Markdown             |
