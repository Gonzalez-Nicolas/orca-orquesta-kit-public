# Equipo de referencia

Ejemplo de un equipo armado con el diseño por defecto, con roles genéricos.

| Bot | Rol | Modelo | Entrega |
|---|---|---|---|
| Coordinador | coordina | Opus | specs, decisiones, merge |
| Explorador | lee y mapea | el más barato o gratis | `docs/map-<tema>.md` |
| Implementador (opcional) | lanza workers en paralelo | Sonnet (workers) | PR |
| Verificador | verifica | el más barato o gratis | veredicto |

## Recorrido de una tarea

1. El dev le pide un cambio al coordinador, que lo anota como item.
2. El explorador entrega un mapa de 60 líneas como máximo.
3. El coordinador escribe la spec con lista cerrada y meta de tokens.
4. El verificador revisa la spec contra `CONTEXT.md` y el coordinador lanza un worker, que abre el PR (el implementador entra solo con 2+ workers en paralelo).
5. El verificador responde `APROBADO CON NOTAS`.
6. El coordinador mergea según las reglas y registra la tarea en el log.

## Números de la retro

| Medida | Antes | Con lista cerrada |
|---|---|---|
| Tokens por fase | ~50k | ~10k |

Son aproximados y reportados por los propios bots, no medidos de forma independiente. El resultado en tu equipo depende de los modelos, los repos y el tamaño de las tareas.
