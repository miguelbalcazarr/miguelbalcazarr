# Arquitectura

## Qué es

Repo: `miguelbalcazarr/miguelbalcazarr` (público). Ver [[decisiones#D01]].


Repositorio para construir el README del perfil público de GitHub de Miguel Balcazar (usuario `miguelbalcazarr`, Lima, Perú). El README es lo primero que ve quien entra al perfil, antes de los repositorios fijados.

Público objetivo: pendiente de definir (reclutadores, clientes o comunidad técnica).

## Herramientas y formato

- Markdown de GitHub (GFM) en `README.md`.
- Elementos dinámicos: badges, tarjetas de estadísticas y/o GitHub Actions que regeneran secciones del README. Cuáles exactamente: pendiente de definir.
- Se valida visualmente en github.com, no en un previsualizador local.

## Mapa de carpetas

| Ruta | Contenido |
|---|---|
| `README.md` | El entregable: lo que se muestra en el perfil |
| `contexto/` | Contexto persistente del proyecto (versionado) |
| `fuentes/` | Export del perfil de LinkedIn (fuera de git) |
| `.github/workflows/` | No existe aún; aquí irían las Actions de los elementos dinámicos |

## Qué NO existe

- No hay nombres de clientes en ningún archivo versionado.
- No hay backend ni sitio web aparte: todo vive en el README.

## Material visible del perfil hoy

Repos fijados: agent-databricks-tutor, databricks-lakehouse, datafactory-lakehouse, databricks-professional-sdp, databricks-mu2, m-m. Foco evidente: ingeniería de datos con Databricks y Azure Data Factory.
