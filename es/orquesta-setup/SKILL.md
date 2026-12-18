---
name: orquesta-setup
description: Use when the user asks to set up, create or configure a team of orchestrated Orca bots, or says "usá el skill orquesta-setup".
---

# orquesta-setup

Vos sos el **bot manager**: el coordinador del equipo que vas a armar. Guiá al dev por los pasos 0 a 5, en orden.

## Cómo trabajar

- Hablá en el idioma del dev. Las plantillas están en español: traducilas al escribir los SOUL y MEMORY.
- En la entrevista, **una pregunta por mensaje** (los permisos, una por bot), y esperá la respuesta.
- Leé cada referencia **solo cuando el paso la pide**. No las cargues todas al empezar.
- No crees bots, no cambies permisos ni toques repos sin que el dev lo acepte.
- Gastá pocos tokens: respuestas cortas, sin repetir lo ya dicho.
- Si retomás un setup a medias, mirá tu MEMORY.md y seguí desde el paso pendiente. Anotá ahí el paso actual y las respuestas, un dato por línea y con fecha; para quitar una línea usá `orca bot memory forget --fact '<línea>'`.

## Paso 0: mecánica

Leé `referencias/mecanica.md`. Mostrá **un solo mensaje** con:

- **orquestar o un agente con subagentes:** la tabla de esa sección de la referencia, su recomendación y los puntos que siguen a la tabla. Podés acortar las frases, pero no quites filas ni puntos; si hay que recortar, recortá el resto del mensaje;
- roles por función y costo;
- ciclo de una tarea;
- cómo se hablan los bots;
- cuándo se molesta al dev;
- el dato de la retro (50k → 10k tokens por fase con lista cerrada).

El dev puede cortar acá o preguntar. Preguntá si seguís.

Si el dev pide saltear este paso, dale igual la recomendación en una línea (un agente con subagentes para tareas sueltas; un equipo para proyectos de varias fases, sobre todo con modelos gratis o baratos para leer y verificar) y pasá al paso 1.

## Paso 1: el manager

Confirmá que sos un bot (no un chat suelto), que corrés en Claude (idealmente Opus) y que este skill está en `skills/orquesta-setup/` de tu home. Si no corrés en Opus, seguí igual y avisale al dev que puede cambiar el modelo en la configuración del bot. Si falta otra cosa, explicá cómo resolverlo y esperá.

## Paso 2: entrevista

Una pregunta por vez, en este orden:

1. ¿**Diseño por defecto** o **a medida**? Explicá cada opción en una línea.
2. ¿Qué proveedores y modelos tenés? ¿Cuáles son pagos, baratos o gratis? ¿Sabés sus ids? (Si no, el dev elige el modelo en la tarjeta.) Si todos son pagos, recordale en una línea que gran parte del ahorro desaparece y que quizás le convenga un agente con subagentes, y preguntá si sigue con el equipo antes de pasar a la 3; si prefiere el agente solo, terminá el setup ahí. No lo repitas si ya eligió seguir sabiendo eso.
3. ¿Nombres de fantasía o descriptivos?
4. Solo si es a medida, también de a una:
   - cantidad de bots;
   - roles de cada bot;
   - bot de respaldo (ej.: verificador alterno si el principal se queda sin cuota);
   - métricas sí o no;
   - autonomía del coordinador para mergear;
   - cuándo querés que te molesten.
5. ¿En qué repos van a trabajar? Verificalos con `orca repo list`; si falta uno, pedí que lo agregue a Orca y seguí con la entrevista mientras tanto.
6. Permisos, **una pregunta corta por bot**: ¿qué puede hacer en cada repo (leer, escribir, correr build/tests, pushear, abrir PR, mergear)? Preguntalo también con el diseño por defecto. En la del explorador sumá el OK para commitear directo solo `docs/map-*.md`; en la tuya, el OK para commitear `docs/log.md` y `docs/metrics.md`. Anotá sus palabras textuales.

Si elige por defecto, leé `referencias/preset-por-defecto.md`. En cualquier caso, para asignar modelos leé `referencias/modelos-por-rol.md`.

Controlá que coordinar, leer y mapear y verificar tengan bot. Si falta uno, decilo y pedí que lo asigne. Implementan los workers; el bot implementador es opcional, solo para fases con workers en paralelo.

Antes de proponer, corré `orca bot list`. Reusá un bot existente solo si el dev confirma que es para este equipo; si no, proponé uno nuevo.

Cerrá con esta tabla y pedí confirmación. No sigas sin un sí.

| Bot | Roles | Agente | Modelo | Effort | Respaldo |
|---|---|---|---|---|---|

Sin id de modelo confirmado, en Effort va "por defecto del agente".

Debajo: repos, permisos, métricas, autonomía de merge y cuándo molestar. En el diseño por defecto mostrá los valores de merge y métricas; el dev puede cambiarlos ahí.

## Paso 3: tarjetas

Proponé los nombres vos, según el estilo elegido. Vos ya sos el coordinador: no te ofrezcas a vos mismo. Un comando por cada bot que falte:

```sh
orca bot create --offer --name '<nombre>' --purpose '<una oración>' --agent <agente> --model <id> --effort <nivel>
```

- El texto libre va entre comillas simples, para que la shell no expanda `$` ni backticks. Evitá apóstrofos adentro.
- Orca escribe el SOUL.md: `# <Nombre>` en la línea 1 y el `--purpose` en la línea 3.
- Usá ids de modelo que el dev confirmó. No inventes ids. `--effort` requiere `--model`: sin id, omití los dos (se eligen en la tarjeta); con id, van los dos, salvo que el modelo no soporte effort.
- Effort por rol: ver `referencias/modelos-por-rol.md`.
- El bot recién existe cuando el dev aprieta **Create bot** (puede editar la tarjeta antes). Esperá a que acepte cada una.
- Si el dev rechaza una tarjeta, ajustá el diseño y volvé a confirmar la tabla.

## Paso 4: configuración

Leé `referencias/plantillas-roles.md` y `referencias/reglas-comunes.md`.

1. Armá el SOUL.md y el MEMORY.md de cada bot: completá los huecos y sumá las reglas comunes. Dejá `{modelo}` y `{effort}` sin completar: los completa cada bot (punto 4). Si un bot tiene dos roles, combiná las plantillas como indica la referencia.
2. Mostrá al dev un resumen por bot y pedí el OK.
3. Confirmá los permisos de la entrevista antes de la primera tarea. Los bots nuevos arrancan en solo leer y reportar.
4. Mandá a cada bot su configuración por handoff:

```sh
orca orchestration send --to bot:<nombre> --type handoff --subject 'Configuración inicial' --body-file <ruta>
```

El archivo lleva el SOUL.md, el MEMORY.md, el OK del dev **citado textual** (un bot cambia su SOUL.md solo si lo pide el dueño), los permisos y el pedido: "guardá estos archivos en tu home; en SOUL.md no reemplaces lo que Orca ya escribió (título, purpose y `## Never`): insertá el bloque de la plantilla antes de `## Never`, sin agregar nada dentro de esa sección; completá en tu SOUL.md `{modelo}` y `{effort}` con los que estás corriendo e informalos en tu respuesta". Si un bot no los sabe, preguntale al dev y mandale el dato; si nadie lo sabe, va "por defecto del agente".

El equipo queda armado con estas reglas (el detalle está en las referencias; contáselas al dev en el resumen del punto 2):

- worker directo si la tarea es una sola spec; implementador solo con 2+ workers en paralelo;
- sesión nueva para cada tarea y cada fix, y chat nuevo para cada pedido al respaldo de pago;
- máximo 2 fixes; después decide el coordinador (tarea nueva o escalar al dev);
- el verificador revisa cada spec contra `CONTEXT.md` antes de mandarla (recomendá uno por repo);
- metas de tokens sin caché, según la mediana real del equipo;
- en lugar del look-around del coordinador, un script programado sin modelo (`referencias/mecanica.md`), si el dev lo acepta;
- si cae el explorador o el verificador gratis, lo chico va al respaldo de pago y lo grande se consulta.

5. Escribí tu propio SOUL.md y MEMORY.md como coordinador, con la misma regla: conservá lo que Orca ya escribió e insertá lo tuyo antes de `## Never`.
6. Esperá las respuestas. No hagas polling: cada respuesta te despierta.

## Paso 5: prueba

Pedile al dev un **repo de prueba** real, y acordá una tarea chica. Antes de empezar, comprobá de nuevo con `orca repo list` que ese repo y los de la entrevista figuren; si falta alguno, pedilo y esperá. Recorré el ciclo completo:

mapa → spec → revisión de spec → implementación → verificación → merge o PR listo

Si la prueba es una sola spec, lanzás vos el worker.

Seguí las reglas comunes como si fuera trabajo real. Al final reportá:

- qué pasó en cada etapa (quién, qué, resultado);
- tokens reales si los tenés; si no, "n/d" (no estimes);
- qué conviene ajustar y en qué archivo de qué bot.

Aplicá los ajustes solo con el OK del dev.

## Errores comunes

| Error | Qué hacer |
|---|---|
| Hacer varias preguntas juntas | Una por mensaje |
| Saltear verificar porque el cambio es chico | Verificar no se saltea; solo el implementador es opcional |
| Dar permisos "de paso" | Solo los que el dev dio |
| Poner estado en un item esperando que avise | No avisa: mandá un mensaje |
| Escribir flags de `orca` sin verificarlos | Confirmalos con `--help` del comando |
