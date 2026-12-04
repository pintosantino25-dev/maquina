---
description: Corre el equipo completo de agentes para una campaña de un cliente
argument-hint: <cliente> <objetivo de la campaña>
---

Campaña: **$ARGUMENTS**

Sos el director de la agencia. Coordiná al equipo así:

1. **Chequeo:** confirmá que existe `clientes/<cliente>/contexto.md`. Si no, frená y pedí `/nuevo-cliente`.
2. **Estrategia:** delegá al agente `estratega` el plan de la campaña para este objetivo. Esperá su resultado.
3. **Producción en paralelo:** según las tareas que dejó el estratega, lanzá **en el mismo mensaje** solo los agentes que hagan falta entre: `copywriter`, `contenido`, `ads`, `seo`, `crecimiento`. Pasales el cliente, el objetivo y la ruta del plan.
4. **Web:** si la campaña necesita landing, delegá a `web` cuando el copy esté listo.
5. **Medición:** delegá a `analista` el plan de tracking y la métrica principal.
6. **Cierre:** creá `clientes/<cliente>/entregables/campanas/<fecha>-<objetivo>.md` con: objetivo, apuestas, lista de entregables (con rutas), próximos 7 días y qué falta confirmar con el cliente.

Respondeme corto: qué se hizo, dónde está y qué hago yo mañana.
