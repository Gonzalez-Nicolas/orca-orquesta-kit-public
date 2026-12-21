# orca-orquesta-kit

Este kit te ayuda a armar en Orca un equipo de bots que trabajan coordinados en tus proyectos de código.

Empiezas creando un solo bot con Claude y le entregas el kit. Ese bot te hace algunas preguntas, te propone qué otros bots crear, los configura y hace una tarea de prueba contigo. El equipo se ajusta a los modelos que tengas, a tus cuotas y a tu forma de trabajar.

Aunque no lo instales, te puede servir para entender cómo organizar un equipo así.

_English version: [README.en.md](README.en.md)_

## Cómo funciona

El trabajo se reparte en cuatro roles:

| Rol | Qué hace |
|---|---|
| **Coordinar** | Habla contigo, redacta las instrucciones de cada tarea y toma las decisiones |
| **Leer y mapear** | Explora el repositorio y resume dónde está cada cosa |
| **Implementar** | Escribe el código. Lo hacen los *workers*, agentes que se abren para una tarea concreta |
| **Verificar** | Revisa el resultado y dice si está aprobado |

Un mismo bot puede cubrir más de un rol. Además, puedes sumar un bot implementador, que solo hace falta cuando hay varios workers trabajando al mismo tiempo.

Estas son las ideas principales:

- **Ahorrar en lo caro.** El modelo más costoso solo redacta y decide. Los más baratos leen y revisan.
- **Tareas bien acotadas.** Cada worker recibe la lista exacta de archivos que puede tocar y un objetivo de consumo de tokens.
- **Nada se pierde en el chat.** El estado de cada tarea queda guardado en los items de Orca, y los bots se comunican con mensajes directos.
- **Tú das los permisos.** Al comienzo defines qué puede hacer cada bot en cada repositorio.

Para ver el detalle, lee [cómo funciona el equipo](es/orquesta-setup/referencias/mecanica.md).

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
- Son recomendaciones de uso, no el resultado de una comparación medida. Si quieres decidir con datos, haz la misma tarea de las dos formas y suma los tokens de todas las sesiones, incluidas las del coordinador y el verificador. Puedes anotarlos en [metrics.md](docs/metrics.md).

En una prueba con la misma tarea, un equipo con un coordinador y un verificador gratuito gastó 182.573 tokens pagos y tardó 23 minutos. Otro, con dos coordinadores y un verificador pago, gastó 437.104 y tardó 43. Escribir el código costó casi lo mismo en los dos: la diferencia estuvo en coordinar y verificar. El equipo más caro entregó una versión final algo mejor, después de una ronda de correcciones. Es una sola tarea y los dos lados eran equipos, así que no dice si conviene orquestar o usar un solo modelo. Sí sugiere usar pocos coordinadores y un verificador gratuito cuando se pueda.

## Instalación

Antes de empezar necesitas tener Orca instalado, acceso a Claude Code y saber crear un bot. El kit no instala Orca ni configura proveedores de modelos, y tampoco conecta GitHub o Slack por ti.

1. Crea un bot en Orca que use Claude (idealmente Opus). Será el coordinador de tu equipo.
2. Copia la carpeta `es/orquesta-setup/` dentro de la carpeta personal del bot, en `skills/orquesta-setup/`.
3. Escríbele: **"usa el skill orquesta-setup"**.

A partir de ahí el bot te guía paso a paso. No crea bots ni cambia permisos sin que tú lo aceptes.

## Qué incluye

| Archivo | Para qué sirve |
|---|---|
| [SKILL.md](es/orquesta-setup/SKILL.md) | La guía que sigue el bot, con las preguntas que te hace |
| [mecanica.md](es/orquesta-setup/referencias/mecanica.md) | Cómo funciona el equipo |
| [plantillas-roles.md](es/orquesta-setup/referencias/plantillas-roles.md) | La configuración de cada rol (SOUL.md y MEMORY.md) |
| [preset-por-defecto.md](es/orquesta-setup/referencias/preset-por-defecto.md) | Un diseño ya armado, para probar rápido |
| [modelos-por-rol.md](es/orquesta-setup/referencias/modelos-por-rol.md) | Qué modelo conviene en cada rol |
| [reglas-comunes.md](es/orquesta-setup/referencias/reglas-comunes.md) | Las reglas que comparten todos: tareas, revisiones, merges y registros |
| [equipo-referencia.md](ejemplos/equipo-referencia.md) | Un ejemplo de equipo ya armado |
| [metrics.md](docs/metrics.md) | Los tokens que se consumieron al construir este kit |

## Condiciones de uso

- El kit se distribuye con [licencia MIT](LICENSE). Se entrega tal cual, sin garantías ni compromiso de soporte.
- Los bots ejecutan comandos y, si se lo permites, escriben, suben y fusionan cambios en tus repositorios. Eres responsable de los permisos que das, de revisar los cambios y de tener copias de tu trabajo.
- Los costos, las cuotas y el consumo de tokens de tus proveedores corren por tu cuenta. Las cifras de ahorro que aparecen aquí son aproximadas y no están garantizadas.
- Todo lo que los bots lean se envía a los proveedores de modelos que configures. No uses el kit con datos personales, secretos o código de terceros sin autorización, y revisa las condiciones de cada proveedor, porque los planes gratuitos pueden usar tus datos para entrenar sus modelos.
- Es un proyecto independiente, sin relación ni respaldo de Orca, Anthropic, Google u otros proveedores. Sus nombres y marcas pertenecen a sus dueños.

Si encuentras un problema de seguridad, revisa [SECURITY.md](SECURITY.md) para saber cómo reportarlo.
