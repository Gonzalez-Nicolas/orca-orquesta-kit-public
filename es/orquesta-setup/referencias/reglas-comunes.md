# Reglas comunes

## Spec

```markdown
# <título>
Objetivo: <qué tiene que quedar hecho>
Archivos permitidos (lista cerrada):
- <ruta>
Hecho cuando: <criterio comprobable>
Meta de tokens: <número sin caché, o "sin meta" mientras se mide>
Si necesitás otro archivo, pará y reportá.
Reportá: link del PR y tokens reales ("n/d" si no los tenés, sin estimar).
```

Fases de 3 a 6 items.

## Quién lanza el worker

- Una sola spec en la tarea: el coordinador lanza el worker él mismo y el implementador no participa.
- 2 o más workers en paralelo en la misma fase: ahí entra el implementador, que es opcional y solo existe para eso.

## Sesión nueva siempre

- Cada tarea y cada fix arranca en un worker nuevo.
- Al verificador de respaldo de pago, cada pedido le llega en un chat nuevo: `orca orchestration send --to bot:<respaldo> --type question --chat new ...`.

## Revisión de la spec

Antes de mandar una spec, el verificador la lee contra el `CONTEXT.md` del repo y marca:

- archivos que faltan en la lista cerrada;
- criterio de "listo" ambiguo;
- comandos de verificación que no existen.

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

Excepción sin veredicto, solo con OK del dev: commits directos de `docs/map-*.md` (explorador), `docs/log.md` y `docs/metrics.md` (coordinador).

El PR de `CONTEXT.md`, o de mapas sin OK permanente, sí pasa por el verificador (revisión corta) antes de que lo mergee el coordinador.

Solo en repos donde el dev dio permiso de merge. Si el dev eligió otra autonomía, manda la suya.

## Escalado

- Después de la implementación original hay como máximo 2 fixes, cada uno con worker nuevo y spec mínima.
- Si el segundo fix falla, vuelve al coordinador con el reporte del verificador. Si la spec estaba mal, se reescribe como tarea nueva; si estaba bien, se escala al dev.
- Falta un archivo en la spec → el worker para; el coordinador amplía la lista o redefine la tarea.
- Un bot sin cuota → usa el respaldo; si no hay, se avisa al dev. Para el explorador y el verificador gratis vale la regla de abajo.

### Caída del explorador o del verificador gratis

| Tarea | Qué hacer |
|---|---|
| Chica: fix, script, revisión de spec o de diff | Pasa directo al respaldo de pago, sin preguntar al dev |
| Grande: funcionalidad nueva, código en varios archivos, escribir mapas o leer mucho código | Se consulta al dev |

Cada caso queda en `docs/metrics.md`, con "cobertura por caída de <rol>" en la columna tarea, para medir cuánto cuestan las caídas.

## Items y mensajes

El estado vive en los items (`orca bot item add`, `comment`, `done`; ver `--help` de cada uno). Para que otro bot actúe, mandale `question` o `handoff`: un estado no lo despierta.

## Log por proyecto

Un archivo `docs/log.md` por proyecto, una línea por tarea cerrada: fecha, tarea, quién implementó, veredicto, PR. Lo escribe el coordinador en un commit de docs al cerrar cada fase o cada tarea suelta, incluida la prueba del setup (paso 5).

## Métricas (si están activadas)

`docs/metrics.md`, una fila por tarea y bot:

| fecha | proyecto | tarea | bot | modelo | entrada | escritura caché | lectura caché | salida | meta | cumplió |
|---|---|---|---|---|---|---|---|---|---|---|

Todos los bots reportan sus tokens en cada respuesta, coordinador incluido; el coordinador escribe las filas (una por tarea y bot) en el mismo commit de docs que el log.

Cómo sacarlos: Claude Code guarda el campo `usage` en `~/.claude/projects/<carpeta>/*.jsonl`: `input_tokens` (entrada), `cache_creation_input_tokens` (escritura caché), `cache_read_input_tokens` (lectura caché) y `output_tokens` (salida). Sumá los de la tarea, contando una sola vez cada id de mensaje (puede repetirse en varias líneas). Otros agentes usan su propia estadística, y si no tienen, "n/d".

Solo números reales, sin estimar. Lo que no se sabe va como "n/d". Un script para medirlos es opcional, para cuando lo tengas.

Las metas se miden **sin caché**: entrada + escritura de caché + salida.

Indicador de bucle: una proporción lectura de caché / escritura de caché alta respecto de lo normal del equipo. En sesiones largas y reusadas esa proporción se infla sin que haya bucle.

## CONTEXT.md por repo

Conviene tener uno por repo: la revisión de specs se hace contra él. Máximo 40 líneas: qué es el proyecto, stack, comandos reales de build y test, convenciones y dónde está cada cosa. Lo crea el explorador con su primer mapa (en PR). Se actualiza cuando cambia algo de eso.

## Workers

Apagar plugins es opcional: se le propone al dev. "Pesados" son los que cargan mucho contexto al iniciar cada sesión y suben el costo; el dev decide cuáles. Es config: el coordinador abre un PR con `.claude/settings.json` y lo mergea el dev (así llega a los worktrees nuevos). Avisale que también afecta a las personas que usen Claude Code en ese repo.

```json
{ "enabledPlugins": { "<plugin>@<marketplace>": false } }
```
