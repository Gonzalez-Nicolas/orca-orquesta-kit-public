# Diseño por defecto

Para probar la propuesta sin decidir nada más. Los modelos salen de `modelos-por-rol.md`.

## Equipo

4 bots, uno por rol: coordinador (el manager), explorador, implementador y verificador. El implementador lanza workers.

## Forma de trabajo

| Tema | Valor |
|---|---|
| Tamaño de fase | 3 a 6 items |
| Mapas | `docs/map-<tema>.md`, máximo 60 líneas, fechados |
| Specs | objetivo, archivos permitidos, meta de tokens y "si necesitás otro archivo, pará y reportá" |
| Veredicto | APROBADO / APROBADO CON NOTAS / RECHAZADO con archivo:línea |
| Escalado | dos rechazos de la misma tarea → al dev |
| Merge docs/config | con APROBADO |
| Merge código | con APROBADO + build + tests |
| Repo sin tests | preguntar al dev |
| Contexto | `CONTEXT.md` por repo, máximo 40 líneas; lo crea el lector con su primer mapa |
| Registro | log por proyecto y `docs/metrics.md` activados |
| Workers | Sonnet; apagar plugins pesados es opcional |

El merge lo hace el coordinador y solo en repos donde el dev dio ese permiso.

## Meta de tokens

El coordinador la fija en cada spec, según el tamaño de la tarea:

| Tarea | Meta |
|---|---|
| Chica y acotada | hasta 15k |
| Mediana | más de 15k, hasta 40k |

"Leer y entender" va antes al lector; no entra en la meta del implementador. Si la tarea pide más de 40k, partila.

## Qué se pregunta igual

Proveedores y modelos, estilo de nombres, repos y permisos. Los valores de merge y métricas se muestran en la tabla resumen y el dev puede cambiarlos ahí.
