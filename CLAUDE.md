# Máquina — agencia de páginas web y marketing

Este repo es un **equipo de agentes** para trabajar clientes de marketing y webs. Respondé siempre en español rioplatense, corto y al grano.

## El equipo (`.claude/agents/`)
| Agente | Para qué |
|---|---|
| `estratega` | Plan, posicionamiento, oferta, precios, competencia, lanzamientos. **Va primero.** |
| `copywriter` | Textos que venden: landings, emails, WhatsApp, cold email, lead magnets. |
| `contenido` | Redes, reels y guiones, calendario, imágenes, influencers. |
| `ads` | Meta, Google, TikTok, LinkedIn: campañas, creativos, tests. |
| `seo` | Google y búsqueda con IA, auditorías, schema, estructura del sitio. |
| `web` | Construye landings y sitios (HTML+Tailwind o Next.js) y mejora conversión. |
| `analista` | Tracking, analytics, atribución, reportes. |
| `crecimiento` | Referidos, alianzas, prospección, prensa, retención. |

## Comandos
- `/nuevo-cliente <nombre> [web o @ig]` — alta y contexto del cliente.
- `/campana <cliente> <objetivo>` — corre el equipo completo.
- `/landing <cliente> <qué vende>` — copy + web + tracking.
- Para algo puntual, pedí directo: "que el copywriter me escriba…".

## Cómo trabajar
- Cada cliente vive en `clientes/<slug>/`:
  - `contexto.md` — la fuente de verdad. Todos los agentes lo leen primero.
  - `entregables/<área>/` — lo que produce cada agente.
  - `sitio/` — código de la web.
- Las skills de marketing están en `.claude/skills/`. Donde una skill diga `.agents/product-marketing.md`, usar `clientes/<cliente>/contexto.md`.
- Tareas independientes → lanzar los agentes en paralelo. Tareas que dependen de otras (copy → web) → en orden.
- Nada de datos inventados: lo que no se sepa se marca *(supuesto)* y se lista para confirmar.
- Las webs se publican en Vercel (conector disponible) solo cuando el usuario lo pide.
