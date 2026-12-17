# Reglas comunes

## Spec

```markdown
# <título>
Objetivo: <qué tiene que quedar hecho>
Archivos permitidos (lista cerrada):
- <ruta>
Hecho cuando: <criterio comprobable>
Meta de tokens: <número>
Si necesitás otro archivo, pará y reportá.
Reportá: link del PR y tokens reales ("n/d" si no los tenés, sin estimar).
```

Fases de 3 a 6 items.

## Veredicto

Una de tres palabras en la primera línea:

- `APROBADO`
- `APROBADO CON NOTAS` (se puede mergear; las notas quedan registradas)
- `RECHAZADO` (con cada problema en formato `archivo:línea — problema`)

## Merge

| Caso | Condición |
|---|---|
| Docs o config | APROBADO |
| Código | APROBADO + build + tests |
| Repo sin tests | preguntar al dev |

Excepción sin veredicto, solo con OK del dev: commits directos de `docs/map-*.md` (lector), `docs/log.md` y `docs/metrics.md` (coordinador).

Solo en repos donde el dev dio permiso de merge. Si el dev eligió otra autonomía, manda la suya.

## Escalado

- Dos rechazos de la misma tarea → se escala al dev, con ambos veredictos.
- Falta un archivo en la spec → el implementador para; el coordinador amplía la lista o redefine la tarea.
- Un bot sin cuota → usa el respaldo; si no hay, se avisa al dev.

## Items y mensajes

El estado vive en los items (`orca bot item add`, `comment`, `done`; ver `--help` de cada uno). Para que otro bot actúe, mandale `question` o `handoff`: un estado no lo despierta.

## Log por proyecto

Un archivo `docs/log.md` por proyecto, una línea por tarea cerrada: fecha, tarea, quién implementó, veredicto, PR. Lo escribe el coordinador en un commit de docs al cerrar cada fase.

## Métricas (si están activadas)

`docs/metrics.md`, una fila por tarea y bot:

| fecha | proyecto | tarea | bot | modelo | entrada | escritura caché | lectura caché | salida | meta | cumplió |
|---|---|---|---|---|---|---|---|---|---|---|

El implementador y el verificador reportan sus tokens; el coordinador escribe las filas en el mismo commit de docs que el log.

Solo números reales. Lo que no se sabe va como "n/d". Un script para medirlos es opcional, para cuando lo tengas.

## CONTEXT.md por repo

Máximo 40 líneas: qué es el proyecto, cómo se corre y se testea, estructura principal y convenciones. Lo crea el lector con su primer mapa (en PR). Se actualiza cuando cambia algo de eso.

## Workers

Con los plugins pesados apagados: cargan contexto en cada sesión y suben el costo. Se apagan por repo en `.claude/settings.json` (con permiso del dev y commiteado, para que llegue a los worktrees nuevos):

```json
{ "enabledPlugins": { "<plugin>@<marketplace>": false } }
```
