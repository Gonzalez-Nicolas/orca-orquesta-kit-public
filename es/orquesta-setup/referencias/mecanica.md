# Mecánica del equipo

## Lo fijo (no se toca)

1. Los 4 roles existen siempre: **coordinar, leer y mapear, implementar, verificar**. Un bot puede cubrir varios, pero ninguno se saltea.
2. Lo caro solo escribe y decide; lo barato lee y verifica.
3. El implementador recibe una lista cerrada de archivos y una meta de tokens; si necesita otro archivo, frena y avisa.
4. El estado vive en los items de Orca y los bots se hablan por mensajes directos, sin polling.
5. Los permisos por repo se dan al inicio.

## Lo configurable

Cantidad de bots, nombres, modelo y effort de cada uno, juntar roles en un bot, bots de respaldo, métricas sí o no, autonomía del coordinador para mergear y cuándo se molesta al dev.

## Roles por función y costo

| Rol | Qué hace | Costo del modelo |
|---|---|---|
| Coordina | Habla con el dev, escribe specs, decide y mergea | Alto |
| Lee y mapea | Explora el repo y escribe mapas cortos | Bajo |
| Implementa | Lanza workers que cambian código según la spec | Medio |
| Verifica | Revisa el cambio y da un veredicto | Bajo (medio si falla o aprueba mal dos veces) |

## Ciclo de una tarea

1. **Coordina:** recibe el pedido y lo anota como item.
2. **Lee y mapea:** escribe `docs/map-<tema>.md`.
3. **Coordina:** escribe la spec a partir del mapa.
4. **Implementa:** un worker cambia solo los archivos permitidos y abre el PR.
5. **Verifica:** APROBADO, APROBADO CON NOTAS o RECHAZADO con archivo:línea.
6. **Coordina:** mergea o deja el PR listo según las reglas, y cierra el item.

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
- si verificar rechaza dos veces la misma tarea;
- si hay que mergear código en un repo sin tests;
- si algo está bloqueado y el equipo no puede resolverlo.

El resto queda escrito en los items.

## Dato de la retro

Con lista cerrada de archivos, el consumo por fase bajó de unos **50k a 10k tokens**. Es un número aproximado, reportado por los bots, no una garantía.
