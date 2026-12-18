# Mecánica del equipo

## ¿Orquestador o un agente con subagentes?

No siempre hace falta un equipo. La otra opción es abrir una sola sesión con un agente capaz de crear sus propios subagentes, como Claude Code. Para la mayoría de las tareas puntuales conviene empezar por ahí, porque orquestar tiene un costo fijo: cada bot y cada worker abre su propia sesión, lee su contexto y se envía mensajes con los demás.

| Si miras... | Usa un agente con subagentes cuando... | Usa el orquestador cuando... |
|---|---|---|
| El tamaño | Es una tarea pequeña o aislada: un arreglo, un texto, un script | Es un proyecto de varias fases, con muchas tareas parecidas |
| La duración | Todo se resuelve en una sesión | El trabajo dura días y el avance tiene que quedar guardado fuera del chat |
| Los modelos | Tienes un solo proveedor o una sola cuota | Tienes modelos gratis o baratos que pueden leer y revisar |
| La claridad | Todavía estás explorando qué quieres | Puedes describir cada tarea con instrucciones precisas y cerradas |
| La revisión | Puedes revisar tú cada cambio | Quieres que revise un bot distinto del que escribió el código |

- Si redactar las instrucciones de una tarea y revisar el resultado cuesta más que hacer el cambio, no orquestes.
- Si los bots que leen y revisan también usan modelos de pago, se pierde buena parte del ahorro. Lo mismo ocurre cuando a los gratuitos se les acaba la cuota.
- Puedes combinar las dos formas: orquestar el proyecto y resolver los cambios mínimos en una sola sesión.
- Son recomendaciones de uso, no el resultado de una comparación medida. Si quieres decidir con datos, haz la misma tarea de las dos formas y suma los tokens de todas las sesiones, incluidas las del coordinador y el verificador.

## Lo fijo (no se toca)

1. Hay que **coordinar, leer y mapear, implementar y verificar**; ningún paso se saltea y un bot puede cubrir varios. Implementan los workers: el bot implementador es opcional, solo para fases con workers en paralelo.
2. Lo caro solo escribe y decide; lo barato lee y verifica.
3. Quien implementa recibe una lista cerrada de archivos y una meta de tokens; si necesita otro archivo, frena y avisa.
4. El estado vive en los items de Orca y los bots se hablan por mensajes directos, sin polling.
5. Los permisos por repo se dan al inicio.

## Lo configurable

Cantidad de bots, nombres, modelo y effort de cada uno, juntar roles en un bot, bots de respaldo, métricas sí o no, autonomía del coordinador para mergear y cuándo se molesta al dev.

## Roles por función y costo

| Rol | Qué hace | Costo del modelo |
|---|---|---|
| Coordina | Habla con el dev, escribe specs, decide y mergea | Alto |
| Lee y mapea | Explora el repo y escribe mapas cortos | Bajo |
| Implementa | Workers que cambian código según la spec. El bot implementador (opcional) los lanza cuando hay 2+ en paralelo | Medio |
| Verifica | Revisa el cambio y da un veredicto | Bajo (medio si falla o aprueba mal dos veces) |

## Ciclo de una tarea

1. **Coordina:** recibe el pedido y lo anota como item.
2. **Lee y mapea:** escribe `docs/map-<tema>.md`.
3. **Coordina:** escribe la spec a partir del mapa.
4. **Verifica:** revisa la spec contra `CONTEXT.md` antes de que se mande.
5. **Implementa:** si la tarea es una sola spec, el coordinador lanza el worker; si hay 2 o más en paralelo en la fase, lo hace el implementador. Cada worker cambia solo los archivos permitidos y abre el PR.
6. **Verifica:** APROBADO, APROBADO CON NOTAS o RECHAZADO con archivo:línea. Máximo 2 fixes, cada uno con worker nuevo.
7. **Coordina:** mergea o deja el PR listo según las reglas, y cierra el item.

Cada tarea y cada fix arranca en un worker nuevo.

## Cómo se hablan

- Con mensajes directos de Orca:

```sh
orca orchestration send --to bot:<nombre> --type handoff --subject '<asunto>' --body '<texto>'
orca orchestration send --to bot:<nombre> --type question --subject '<asunto>' --body '<pregunta>'
orca orchestration reply --id <msg> --body '<respuesta>'
```

- `handoff`: el otro bot se hace cargo. `question`: te responde.
- La respuesta despierta al que preguntó. No hace falta revisar en bucle.
- Cambiar el estado de un item o mandar un `status` **no despierta a nadie**.
- El texto libre va entre comillas simples. Para textos largos o con apóstrofos, usá `--body-file <ruta>` en lugar de `--body`.

## Cuándo se molesta al dev

Por defecto:

- para aceptar bots y dar permisos;
- ante una decisión de producto o una acción difícil de deshacer;
- si el segundo fix falla y la spec estaba bien;
- si hay que mergear código en un repo sin tests;
- si algo está bloqueado y el equipo no puede resolverlo.

El resto queda escrito en los items.

## Corridas programadas sin modelo

En lugar del look-around del coordinador (apagalo con `orca bot look-around set --bot <coordinador> --off`), un script de shell corre programado y solo despierta al coordinador si hay algo nuevo. No gasta tokens cuando no hay novedades. El kit describe el script; no lo trae hecho.

**Qué revisa**

| Fuente | Comando | Es novedad |
|---|---|---|
| Items abiertos del coordinador | `orca bot item list --bot <coordinador> --json` y `orca bot item show <n> --json` por item | Eventos de otros (ver el actor de cada evento) posteriores al último evento del coordinador |
| PRs abiertos de los repos configurados en el script | `gh pr list --json number,headRefOid,author` | PR nuevo, o con head distinto al último avisado |
| Handoffs no leídos | `orca orchestration inbox --full --json` | Mensajes de tipo handoff con `read` en 0 y `to_handle` del coordinador |

El veredicto del verificador va por mensaje, no como review de GitHub.

**Cuándo avisa**

- Si hay novedades, manda un único handoff con la lista; si no, termina sin despertar a nadie:

```sh
orca orchestration send --to bot:<coordinador> --type handoff --subject '<asunto>' --body-file <lista>
```

- Avisa solo novedades: guarda en un archivo lo último avisado.
- No avisa items en Needs you ni en Waiting.
- Agrupa los PRs de Dependabot en una línea por repo.

**Cómo se programa y se apaga**

1. Antes de programarlo, probá que `orca orchestration send` funciona desde una tarea programada.
2. Linux o macOS: una línea en `crontab -e`, por ejemplo `*/30 * * * * <ruta del script>`. Para apagarlo, borrá o comentá la línea.
3. Windows: una tarea en el Programador de tareas que ejecute el script con un shell (por ejemplo, el bash de Git). Para apagarlo, deshabilitá o borrá la tarea.

Programarlo cambia la máquina y la config del coordinador: se hace con el OK del dev.

## Dato de la retro

Con lista cerrada de archivos, el consumo por fase bajó de unos **50k a 10k tokens**. Es un número aproximado, reportado por los bots, no una garantía.
