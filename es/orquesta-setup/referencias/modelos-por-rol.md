# Modelos por rol

| Rol | Con varios proveedores | Solo Claude Code |
|---|---|---|
| Coordina | Opus | Opus |
| Implementa | Sonnet (bot y workers) | Sonnet (bot y workers) |
| Lee y mapea | el más barato/gratis (Gemini, modelo local, etc.) | Haiku |
| Verifica | el más barato/gratis | Haiku |

El verificador pasa a un modelo superior (Sonnet) si falla o aprueba mal dos veces.

## Effort por rol

| Rol | Effort |
|---|---|
| Coordina | high |
| Implementa (bot y workers) | medium |
| Lee y mapea | low |
| Verifica | medium |

En Claude los valores son `low`, `medium`, `high`, `xhigh` y `max`. Otros agentes pueden usar otros: confirmalo en la tarjeta.

No todos los modelos soportan effort (por ejemplo, Haiku anterior a 5.5); si no lo soporta, se omite.

## Solo Claude Code

Avisale al dev que el ahorro es menor: viene del nivel de modelo y de la lista cerrada, no de usar gratis en lugar de pago.

## Mezcla de proveedores

Los roles baratos (leer y mapear, verificar) se completan con lo más barato que haya. Si solo uno de los dos puede ir gratis, preguntá al dev cuál prefiere.

## Respaldo

Si un proveedor gratis o barato se queda sin cuota, un bot alterno cubre ese rol (por ejemplo, un verificador de respaldo en Haiku). El coordinador deja anotado quién verificó.

## Al armar la tarjeta

- `--agent` es el agente que corre el bot; `--model` y `--effort`, el modelo y su nivel de razonamiento.
- `--effort` requiere `--model`: sin id confirmado se omiten los dos (en la tarjeta y en `worker-start`) y el effort queda "por defecto del agente"; con id, van los dos si el modelo soporta effort.
- Usá solo agentes e ids que el dev tenga configurados. Confirmá cada id con el dev o dejá que lo elija en la tarjeta, y anotá el que quedó.
- Si un proveedor requiere instalación o cuenta, indicá qué falta; la hace el dev.
