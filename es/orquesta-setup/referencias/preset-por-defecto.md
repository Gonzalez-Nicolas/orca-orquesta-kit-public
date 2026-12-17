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
| Contexto | `CONTEXT.md` por repo, máximo 40 líneas |
| Registro | log por proyecto y `docs/metrics.md` activados |
| Workers | plugins pesados apagados |

El merge lo hace el coordinador y solo en repos donde el dev dio ese permiso.

## Qué se pregunta igual

Proveedores y modelos, estilo de nombres y repos.
