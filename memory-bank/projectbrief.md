# TrackFlow — Project Brief

## Descripción del Negocio

TrackFlow es una empresa de **entrega de última milla y gestión de almacenes** fundada en 2009 en Los Ángeles, Estados Unidos. Opera en dos mercados — Estados Unidos y España — con almacenes en Los Ángeles y Zaragoza. Cuenta con aproximadamente 130 empleados y genera alrededor de 9 millones de euros de facturación anual.

TrackFlow resuelve el problema logístico de las marcas de e-commerce: ellas fabrican y venden productos, TrackFlow los almacena, prepara, empaqueta, envía a través de una red de transportistas y gestiona las devoluciones. Para las marcas clientes, toda la operación logística es un problema que TrackFlow resuelve de principio a fin.

## Problema que Resuelve

Las marcas de e-commerce no tienen infraestructura logística propia para gestionar almacenamiento, preparación de pedidos, envío y devoluciones a escala. TrackFlow actúa como su socio logístico integral, permitiéndoles centrarse en su negocio principal mientras TrackFlow se encarga de la cadena de suministro de última milla.

## Objetivos del Proyecto

TrackFlow ha creado una unidad interna llamada **TrackFlow Tech** con el mandato de construir los sistemas, integraciones y automatizaciones inteligentes que permitan a la empresa funcionar como una organización logística moderna.

### Objetivos estratégicos

1. **Unificar la operativa logística** entre los dos países (EE.UU. y España) con una visión común de inventario, pedidos y transportistas.
2. **Automatizar procesos clave** que hoy se hacen manualmente: asignación de transportistas, aprobación de devoluciones, atención al cliente, informes ejecutivos.
3. **Centralizar la telemetría y monitorización** para que el equipo de tecnología tenga visibilidad en tiempo real del estado de todos los sistemas.
4. **Construir una plataforma de datos** que alimente dashboards operativos y ejecutivos con información actualizada, no con informes manuales del domingo por la noche.

## Organización de la Empresa

| Departamento                      | Responsable        | Equipo                             | Problema Principal                                                |
| --------------------------------- | ------------------ | ---------------------------------- | ----------------------------------------------------------------- |
| Operaciones de Almacén            | Ana Whitfield      | ~70 operarios + 2 jefes de almacén | Dos WMS distintos sin visibilidad global de inventario            |
| Última Milla y Transportistas     | Carlos Vega        | 6 coordinadores logísticos         | Asignación y seguimiento manual con 8 transportistas              |
| Logística Inversa                 | Sofía Ramos        | 5 personas                         | Devoluciones (18-25% del volumen) revisadas una a una manualmente |
| Experiencia del Cliente           | Valentina Cruz     | 15 agentes                         | 80% de consultas repetitivas, sin sistema de tickets              |
| Comercial y Relación con Clientes | Miguel Torres      | 4 AM + 4 BD                        | Sin CRM, informes a clientes manuales                             |
| Personas                          | Rafael Sanz        | 3 personas                         | Onboarding sin estructura, dos marcos laborales distintos         |
| Tecnología                        | Andrés Kim         | 7 personas                         | Arquitectura heredada, sin telemetría, despliegues lentos         |
| Dirección Ejecutiva               | Thomas Harry (CEO) | —                                  | Informes manuales con datos de 2 días de antigüedad               |

## Capa de Aplicación — Dónde Vive el Código

| Ruta               | Propósito                                                                                                                                                                                           |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `./uis/website`    | Sitio web corporativo público de TrackFlow. Marca, copy y casos de éxito alineados con el briefing.                                                                                                |
| `./uis/backoffice` | Aplicación interna de TrackFlow (dashboard de operaciones, gestión de almacén, transportistas, devoluciones, RR.HH., etc.). Layout propio, separado del sitio público.                             |
| `./services/`      | APIs y servicios backend. Incluye la API unificada de inventario, motor de selección de transportistas, pipeline de datos, etc. Se recomienda una API FastAPI centralizada con routers por dominio. |
| `./agents/`        | Agentes de IA de producto (atención al cliente, RR.HH., comercial, etc.).                                                                                                                          |
| `./skills/`        | Capacidades reutilizables para los agentes de producto.                                                                                                                                             |
| `./mcps/`          | Servidores MCP para conectar los agentes de IA con sistemas y datos de TrackFlow.                                                                                                                    |
| `./data/`          | Datos crudos, pipelines ETL, datasets procesados y conjuntos de evaluación.                                                                                                                        |
| `./packages/`      | Librerías compartidas (tipos TypeScript, SDKs, componentes UI reutilizables).                                                                                                                       |
| `./shared/`        | Recursos compartidos no-código (esquemas, assets estáticos, plantillas).                                                                                                                            |
| `./workflows/`     | Automatización y orquestación (n8n) para procesos cross-departamento.                                                                                                                              |
| `./scripts/`       | Scripts auxiliares (setup, seed data, lint, migraciones puntuales).                                                                                                                                |
| `./internal/`      | Herramientas internas para el equipo de tecnología (CLIs, evaluadores de prompts).                                                                                                                  |
| `./infra/`         | Infraestructura (Dockerfiles, Terraform, configs CI/CD).                                                                                                                                           |
| `./docs/`          | Documentación transversal (ADR, diagramas de arquitectura, convenciones globales).                                                                                                                 |
| `./.agents/`       | Configuración del agente de código (reglas en `.agents/rules/` y skills en `.agents/skills/`).                                                                                                      |
