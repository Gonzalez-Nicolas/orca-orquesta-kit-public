# Métricas

Una fila por tarea y bot. Solo números reales; "n/d" si no se sabe.

| fecha | proyecto | tarea | bot | modelo | entrada | escritura caché | lectura caché | salida | meta | cumplió |
|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-17 | orca-orquesta-kit | F1 es | worker implementador | sonnet-5-5 | 12 | 56974 | 319580 | 13054 | 45k | n/d: la meta no definía qué tokens cuenta |
| 2026-12-17 | orca-orquesta-kit | F1 es | implementador | sonnet-5-5 | 40 | 176060 | 1222790 | 9989 | - | - (incluye otro trabajo) |
| 2026-12-17 | orca-orquesta-kit | F1 es | verificador | sonnet-5-5 | 6 | 63711 | 131284 | 4203 | - | - |
| 2026-12-17 | orca-orquesta-kit | F2 en | worker implementador | sonnet-5-5 | 14 | 49574 | 345118 | 12214 | 30k | n/d: la meta no definía qué tokens cuenta |
| 2026-12-17 | orca-orquesta-kit | F2 en | implementador | sonnet-5-5 | 18 | 55701 | 521508 | 6021 | - | - |
| 2026-12-17 | orca-orquesta-kit | F2 en | verificador | sonnet-5-5 | 8 | 37799 | 376335 | 2839 | - | - |
| 2026-12-17 | orca-orquesta-kit | F3 cierre | worker implementador | sonnet-5-5 | 14 | 35470 | 305625 | 4810 | 8k | n/d: la meta no definía qué tokens cuenta |
| 2026-12-17 | orca-orquesta-kit | F4 | worker implementador | sonnet-5-5 | 16 | 70296 | 482229 | 17116 | 30k | n/d: la meta no definía qué tokens cuenta |
| 2026-12-17 | orca-orquesta-kit | F4 | implementador | sonnet-5-5 | 36 | 68090 | 1028940 | 7724 | - | - |
| 2026-12-17 | orca-orquesta-kit | F4 | verificador | sonnet-5-5 | 22 | 164463 | 953258 | 12291 | - | - (incluye subagente) |
| 2026-12-17 | orca-orquesta-kit | F5 | worker implementador | sonnet-5-5 | 20 | 78719 | 694636 | 17744 | 25k | n/d: la meta no definía qué tokens cuenta |
| 2026-12-17 | orca-orquesta-kit | F5 | implementador | sonnet-5-5 | 20 | 46443 | 663951 | 5340 | - | - |
| 2026-12-17 | orca-orquesta-kit | F5 | verificador | sonnet-5-5 | 10 | 32484 | 979987 | 3309 | - | - |
| 2026-12-17 | orca-orquesta-kit | Simulacros 1 y 2 | probador | sonnet-5-5 | n/d | n/d | n/d | n/d | 40k | n/d |
| 2026-12-17 | orca-orquesta-kit | Cierre (métricas) | implementador | sonnet-5-5 | 6 | 2526 | 234780 | 1358 | - | - (parcial, medido al pasar la tarea) |
| 2026-12-17 | orca-orquesta-kit | todo | coordinador | opus | n/d | n/d | n/d | n/d | - | sin script |
| 2026-12-17 | kit | F6 flujo v2 | worker | claude-sonnet-5-5 | 18 | 86154 | 620699 | 19552 | 100k | no cumplida: 105724 sin caché (medido antes del PR) |
| 2026-12-17 | kit | F6 fix 1 | worker | claude-sonnet-5-5 | 12 | 41019 | 286523 | 4543 | 60k | cumplida: 45574 sin caché (medido antes del commit) |
| 2026-12-17 | kit | F6b huecos de plantillas | worker | claude-sonnet-5-5 | 10 | 33316 | 199703 | 2838 | 35k | no cumplida: 36164 sin caché (medido antes del commit) |
| 2026-12-17 | kit | F6b fix 1 | worker | claude-sonnet-5-5 | 6 | 28942 | 107612 | 1621 | 30k | no cumplida: 30569 sin caché (medido antes del commit) |
| 2026-12-17 | kit | F6b fix 2 | worker | claude-sonnet-5-5 | 8 | 28629 | 150022 | 1692 | 30k | no cumplida: 30329 sin caché (medido antes del commit) |
