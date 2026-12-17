# Modelos por rol

| Rol | Con varios proveedores | Solo Claude Code |
|---|---|---|
| Coordina | Opus | Opus |
| Implementa | Sonnet (workers) | Sonnet (workers) |
| Lee y mapea | el más barato/gratis (Gemini, modelo local, etc.) | Haiku |
| Verifica | el más barato/gratis | Haiku (Sonnet si los tests son complejos) |

## Solo Claude Code

Avisale al dev que el ahorro es menor: viene del nivel de modelo y de la lista cerrada, no de usar gratis en lugar de pago.

## Mezcla de proveedores

Los roles baratos (leer y mapear, verificar) se completan con lo más barato que haya. Si solo uno de los dos puede ir gratis, preguntá al dev cuál prefiere.

## Respaldo

Si un proveedor gratis o barato se queda sin cuota, un bot alterno cubre ese rol (por ejemplo, un verificador de respaldo en Haiku). El coordinador deja anotado quién verificó.

## Al armar la tarjeta

- `--agent` es el agente que corre el bot; `--model` y `--effort`, el modelo y su nivel de razonamiento.
- Usá solo agentes e ids que el dev tenga configurados. Si dudás de un id, preguntá.
- Si un proveedor requiere instalación o cuenta, indicá qué falta; la hace el dev.
