# Diseño por defecto

Para probar la propuesta sin decidir nada más. Los modelos salen de `modelos-por-rol.md`.

## Equipo

3 bots: coordinador (el manager), explorador y verificador. El implementador es opcional, solo para fases con workers en paralelo; con una sola spec el coordinador lanza el worker. Si el explorador o el verificador son gratis, conviene un respaldo de pago.

## Forma de trabajo

| Tema | Valor |
|---|---|
| Tamaño de fase | 3 a 6 items |
| Mapas | `docs/map-<tema>.md`, máximo 60 líneas, fechados |
| Specs | objetivo, archivos permitidos, meta de tokens y "si necesitás otro archivo, pará y reportá" |
| Veredicto | APROBADO / APROBADO CON NOTAS / RECHAZADO con archivo:línea |
| Sesiones | cada tarea y cada fix en un worker nuevo |
| Revisión de spec | el verificador la lee contra `CONTEXT.md` antes de mandarla |
| Escalado | máximo 2 fixes; si el segundo falla, spec mal → tarea nueva, spec bien → al dev |
| Merge docs/config | con APROBADO |
| Merge código | con APROBADO + build + tests |
| Repo sin tests | preguntar al dev |
| Contexto | `CONTEXT.md` por repo, máximo 40 líneas; lo crea el explorador con su primer mapa |
| Registro | log por proyecto y `docs/metrics.md` activados |
| Workers | Sonnet; apagar plugins pesados es opcional |

El merge lo hace el coordinador y solo en repos donde el dev dio ese permiso.

## Meta de tokens

El coordinador la fija en cada spec, **sin caché** (entrada + escritura de caché + salida):

- Una meta por tipo de tarea, tomada de la mediana real de tu equipo en `docs/metrics.md`, no de un multiplicador general.
- Más un piso fijo por arranque de sesión: lo que cuesta empezar, aunque la tarea sea mínima.
- Sin mediana propia, las primeras 3 a 5 tareas se miden sin meta para obtenerla.

Indicador de bucle: lectura de caché / escritura de caché alta respecto de lo normal del equipo. En sesiones largas y reusadas esa proporción se infla sin que haya bucle.

"Leer y entender" va antes al explorador; no entra en la meta del worker.

## Qué se pregunta igual

Proveedores y modelos, estilo de nombres, repos y permisos. Los valores de merge y métricas se muestran en la tabla resumen y el dev puede cambiarlos ahí.
