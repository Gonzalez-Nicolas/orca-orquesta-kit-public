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
| [metrics.md](docs/metrics.md) | Plantilla para medir tokens |
