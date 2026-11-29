<!-- project-context -->
# AGENTS.md — Perfil de GitHub de miguelbalcazarr

## Contexto del proyecto

- Arquitectura        → contexto/arquitectura.md
- Convenciones        → contexto/convenciones.md
- Decisiones          → contexto/decisiones.md
- Glosario            → contexto/glosario.md
- Flujo de trabajo    → contexto/flujo-de-trabajo.md
- Estado del proyecto → contexto/estado-proyecto.md
- Fuentes             → contexto/fuentes.md (originales en fuentes/, fuera de git)

Antes de empezar cualquier tarea, leer flujo-de-trabajo.md y estado-proyecto.md. El resto, solo cuando la tarea lo necesite.

## Comportamiento operativo

Al cerrar una unidad de trabajo (según el checklist de flujo-de-trabajo.md), no en cada respuesta:

1. Identificar qué cambió (decisión, patrón, avance de estado, trampa nueva, regla modificada).
2. Actualizar el archivo de contexto/ correspondiente según la tabla en flujo-de-trabajo.md.
3. Reportar una línea de estado de contexto:

   Si hubo actualización:  "Contexto: [archivo] — [qué se agregó]"
   Si no hubo nada:        "Contexto: sin cambios en esta unidad"

No pasar cambios de una unidad a la siguiente: se registran al cerrarla.

## Fuentes externas

- El repositorio es público. Nunca versionar fuentes/ ni salidas/.
- No copiar texto de las fuentes en contexto/ ni en el README: redactar con palabras propias.
- Nunca nombrar clientes; solo el sector (ver convenciones.md).
