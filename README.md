# orca-orquesta-kit

Kit para armar en Orca un equipo de bots que trabaja orquestado. Le pasás el kit a un bot Claude y ese bot te entrevista, propone los demás bots, los configura y corre una tarea de prueba. Se adapta a tus modelos, tus cuotas y tus preferencias.

También sirve para entender el sistema aunque no lo instales.

_English version: [README.en.md](README.en.md)_

## La mecánica en breve

- **Coordinar**, **leer y mapear**, **implementar** (workers) y **verificar**. Un bot puede cubrir más de uno; el implementador es opcional, solo para fases con workers en paralelo.
- Lo caro solo escribe y decide; lo barato lee y verifica.
- Cada worker recibe una lista cerrada de archivos y una meta de tokens.
- El estado vive en los items de Orca y los bots se hablan por mensajes directos.
- Los permisos por repo se dan al inicio.

Más detalle en [mecanica.md](es/orquesta-setup/referencias/mecanica.md).

## ¿Orquestador o un agente con subagentes?

La alternativa a este equipo es una sola sesión de un agente que lanza sus propios subagentes (por ejemplo, Claude Code). Para la mayoría de las tareas sueltas, empezá por ahí: orquestar suma un costo fijo, porque cada bot y cada worker arranca su sesión, lee su contexto e intercambia mensajes.

| Situación | Un agente con subagentes | Orquestador |
|---|---|---|
| Tamaño | Tarea chica o suelta: un fix, un texto, un script | Proyecto de varias fases, con muchas tareas parecidas |
| Duración | Todo entra en una sesión | Dura días y el estado tiene que quedar fuera del chat |
| Modelos | Un solo proveedor o una sola cuota | Hay modelos gratis o baratos para leer y verificar |
| Claridad | Todavía explorás qué querés | Las tareas se pueden escribir como specs cerradas |
| Revisión | Podés revisar vos cada cambio | Querés que verifique un bot distinto del que escribió |

- Si escribir la spec y verificarla cuesta más que hacer el cambio, no orquestes.
- Si el explorador y el verificador también son pagos, gran parte del ahorro desaparece. Lo mismo si los gratis se quedan sin cuota.
- Se pueden combinar: orquestá el proyecto y resolvé los cambios mínimos en una sola sesión.
- Son recomendaciones de uso, no el resultado de una comparación medida. Para decidir con datos, hacé la misma tarea de las dos formas y sumá los tokens de todas las sesiones, incluidos coordinador y verificador. Podés anotarlos en [metrics.md](docs/metrics.md).

## Instalación en 2 pasos

Requisitos: Orca instalado, Claude Code disponible y saber crear un bot. El kit no instala Orca ni proveedores, y no conecta GitHub ni Slack por vos.

1. Creá a mano un bot manager con agente Claude (idealmente Opus). Va a ser tu coordinador.
2. Copiá la carpeta `es/orquesta-setup/` a `<home del bot>/skills/orquesta-setup/` y pedile: **"usá el skill orquesta-setup"**.

Nada se crea ni cambia permisos sin que lo aceptes.

## Contenido

| Archivo | Para qué |
|---|---|
| [SKILL.md](es/orquesta-setup/SKILL.md) | Recorrido guiado y entrevista |
| [mecanica.md](es/orquesta-setup/referencias/mecanica.md) | Cómo funciona el equipo |
| [plantillas-roles.md](es/orquesta-setup/referencias/plantillas-roles.md) | SOUL.md y MEMORY.md por rol |
| [preset-por-defecto.md](es/orquesta-setup/referencias/preset-por-defecto.md) | Diseño listo para probar |
| [modelos-por-rol.md](es/orquesta-setup/referencias/modelos-por-rol.md) | Qué modelo poner en cada rol |
| [reglas-comunes.md](es/orquesta-setup/referencias/reglas-comunes.md) | Spec, veredicto, merge, escalado, logs |
| [equipo-referencia.md](ejemplos/equipo-referencia.md) | Ejemplo de equipo armado |
| [metrics.md](docs/metrics.md) | Tokens medidos al armar el kit |

## Condiciones de uso

- El kit se ofrece bajo [licencia MIT](LICENSE), "tal cual", sin garantías ni soporte comprometido.
- Los bots ejecutan comandos y, si les das permiso, escriben, pushean y mergean en tus repos. Sos responsable de los permisos que das, de revisar los cambios y de tener copias de tu trabajo.
- Los costos, cuotas y consumo de tokens de tus proveedores corren por tu cuenta. Las cifras de ahorro de este repo son aproximadas y no están garantizadas.
- Lo que los bots lean se envía a los proveedores de modelos que configures. No uses el kit con datos personales, secretos o código de terceros sin autorización, y revisá las condiciones de cada proveedor (los planes gratis pueden usar tus datos para entrenar).
- Proyecto independiente, sin afiliación ni respaldo de Orca, Anthropic, Google u otros proveedores. Sus nombres y marcas son de sus dueños.

Para reportar problemas de seguridad: [SECURITY.md](SECURITY.md).
