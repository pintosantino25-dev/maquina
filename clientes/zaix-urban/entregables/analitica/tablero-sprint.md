# ZAIX.URBAN: Tablero del sprint "Fiestas ZAIX" (Parte A)

**Fecha:** 4 dic 2026 · **Para:** dom 6/12 · **Período que mide:** sáb 5/12/2026 → dom 3/1/2027
**Base:** `entregables/estrategia/sprint-30-dias.md` §7.4 (Parte A). Toma códigos y reglas de `crecimiento/aliados-fiestas.md` §4 y de `copy/pagina-catalogo-y-perfil.md` (mensajes precargados) y `copy/kit-whatsapp-fiestas.md` (`/origen`).
**Planilla lista para importar:** `clientes/zaix-urban/entregables/analitica/planilla/` (5 CSV, ver §4).
**Datos reales cargados hoy:** ninguno. La planilla sale vacía. El único número de partida es el de seguidores (98, perfil público del 1/12/2026).

> **En 1 minuto (para Ian):** cada chat nuevo es una fila en `chats` y cada pedido es una fila en `pedidos`, con su código de origen (el que llega al final del mensaje entre paréntesis, o la respuesta a `/origen`). A las 48 h de publicar un reel, cargás sus números en `reels`. El domingo abrís `revision-semanal`: los 5 números, la regla de corte y el top 2 de reels ya están calculados. Tardás 15 minutos.

---

## 1. Qué medimos

**Métrica principal:** **pedidos confirmados (pagados) por semana**. Meta del sprint: 15 (S1 2 · S2 5 · S3 5 · S4 3).

**Secundarias (5, explican la principal):**

| # | Métrica | Meta al 3/1 | Para qué decisión sirve |
|---|---|---|---|
| 1 | Chats nuevos por semana | ~48 (8 · 15 · 15 · 10) | Si faltan pedidos, ¿faltan chats o falla el cierre? |
| 2 | % de chats que compran (sobre chats cerrados) | ≥ 30% | Recalcular cuántos chats hacen falta (§7). Si es bajo: talle, precio o respuesta lenta. |
| 3 | Pedidos por origen (por apuesta y por código) | Aliados 6 · Reels 5 · WhatsApp 4 | Qué apuesta y qué aliado reciben más tiempo. |
| 4 | Vistas promedio IG por reel (a las 48 h) | ≥ 700 y 1 reel > 1.500 | Qué formato se repite y cuál no (regla de 300). |
| 5 | Aliados activos | 3 | Regla de los 10 días: a quién se le deja de dedicar tiempo. |

Todo lo demás de la planilla (seguidores, fotos de clientes, vales, ingresos, prendas vendidas, tiempo de respuesta) es **apoyo u operación**, no meta a optimizar.

---

## 2. Definiciones (no cambian en todo el sprint)

| Término | Definición | Qué NO cuenta |
|---|---|---|
| **Pedido confirmado** | Pedido **pagado**: transferencia acreditada o pago de Mercado Pago aprobado. Se cuenta **en la semana de la fecha de pago**. Un pago = un pedido, sea 1 remera o el combo de 3. | Reservas sin pago. "Después te transfiero". Un cambio de talle (no es pedido nuevo). Si se devuelve la plata: borrar la fecha de pago y anotarlo en notas. |
| **Chat nuevo** | La **primera consulta de compra** de una persona en el sprint (precio, talle, combo), por WhatsApp o por DM de Instagram o TikTok. Se cuenta en la semana del primer mensaje. Una persona = un chat en todo el sprint. | Proveedores, aliados, amigos que saludan, mensajes siguientes de alguien que ya está en la hoja. Un comprador anterior que vuelve a consultar **sí** cuenta (origen `CLIENTE`). |
| **Chat que compra** | Chat cuya persona tiene un pedido pagado con fecha de pago igual o posterior a la del chat. La planilla lo calcula sola. | |
| **Chat cerrado / pendiente** | Un chat queda **pendiente** sus primeros 7 días. Pasados 7 días sin pago, cuenta como **no**. Si paga después, pasa solo a **sí**. El % que compra se calcula **solo con chats cerrados**: un chat de ayer todavía no fracasó. | |
| **Semana** | S1 = sáb 5 → dom 13/12 (incluye el día 0) · S2 = 14 → 20/12 · S3 = 21 → 27/12 · S4 = 28/12 → 3/1. Antes del 5/12 = `previo`; después del 3/1 = `post`. | |
| **Cliente** | Siempre escrito igual en `pedidos` y `chats`: **nombre + últimos 4 números del celular** (formato: `Nombre 1234`). Las fórmulas cruzan las dos hojas por este texto: un espacio de más rompe el cruce. | Teléfono completo, dirección o DNI: eso queda en el chat de WhatsApp, no en la planilla. |
| **Aliado activo** | Tiene el **cartel puesto** y llegó **al menos 1 chat con su código en los últimos 10 días** (definición de `crecimiento` §4.5). Con menos de 10 días de cartel y sin chats todavía: "en prueba". | |
| **Origen** | **Una sola etiqueta por pedido y por chat**, del listado de §3. | |

---

## 3. Códigos de origen

Viven en la hoja `codigos` (los desplegables de `pedidos` y `chats` salen de ahí). Si se cierra un aliado de reserva, se completa su fila; si aparece otro, se agrega una fila nueva con tipo `aliado` y apuesta `1 aliados`.

| Código | Tipo | Cuándo se usa | Apuesta | `src` de la página | Prefijo del vale |
|---|---|---|---|---|---|
| `BIO` | canal | Instagram: link de la bio, DM, historia, reel o post | 2 reels | `bio` | — |
| `TIKTOK` | canal | TikTok: link de la bio, DM o video | 2 reels | `tiktok` | — |
| `BARBER` | aliado | @sangredebarrio22 | 1 aliados | `barberia` | `CORTE` |
| `FUTBOL` · `GYM` · `TATTOO` | aliado | Aliados nuevos, por tipo de negocio (Ian anota cuál en la columna "negocio") | 1 aliados | `futbol` · `gym` · `tattoo` | `FUTBOL` · `GYM` · `TATTOO` |
| `FUTBOL2` · `GYM2` · `TATTOO2` | aliado | Reserva: solo si se cierran 2 del mismo tipo | 1 aliados | `futbol2` · `gym2` · `tattoo2` | igual al código |
| `URBANO` | aliado | Comodín: otro negocio o espacio del barrio | 1 aliados | `urbano` | `URBANO` |
| `CLIENTE` | canal | Ya había comprado (difusión, seguimiento o vuelve solo) | 3 whatsapp | — | — |
| `RECOMENDADO` | canal | Lo mandó un amigo o un cliente | 3 whatsapp | — | — |
| `WEB` | canal | Llegó por la página **sin** `src` y no contestó `/origen` | sin dato | sin parámetro | — |
| `SIN_DATO` | canal | No trajo código y no contestó `/origen` | sin dato | — | — |

**Cómo se elige el código (en este orden, el primero que aplique):**
1. **El mensaje trae un código al final entre paréntesis** (`(BARBER)`, `(BIO)`…): se anota ese, sin preguntar. Excepción: `(WEB)`, ver paso 3.
2. **Sin código:** se manda `/origen` y se anota la respuesta (1 → `BIO`, 2 → `TIKTOK`, 3 → código del negocio, 4 → `RECOMENDADO`, 5 → `CLIENTE`).
3. **Llegó `(WEB)`:** también se manda `/origen`. Si contesta, se usa su respuesta; si no, queda `WEB`.
4. **No contestó nada:** `SIN_DATO`.

**Por qué el código del mensaje gana aunque la persona sea un cliente anterior:** la apuesta de aliados se mide por el código, y el aliado necesita saber cuántos clientes mandó. Que la persona ya había comprado se ve igual en la columna automática "¿segunda compra?".

**`WEB` y `SIN_DATO` no suman a ninguna apuesta.** Si pasan de 1 por semana, el origen se está perdiendo y la lectura por apuesta deja de servir: hay que usar `/origen` en todos los chats.

**Origen y beneficio son cosas distintas** (`crecimiento` §4.5): alguien que vino por `BIO` puede elegir el corte de la barbería. El origen va en "origen"; el beneficio que eligió va en "beneficio elegido".

---

## 4. La planilla: cómo armarla (20 minutos, una sola vez)

**Archivos** (en `clientes/zaix-urban/entregables/analitica/planilla/`):

| Archivo → hoja | Qué tiene |
|---|---|
| `codigos.csv` → `codigos` | 14 códigos de §3 y 3 filas libres, con las fórmulas por aliado (chats, vales, estado). |
| `pedidos.csv` → `pedidos` | Encabezados + fórmulas automáticas en la fila 2. |
| `chats.csv` → `chats` | Encabezados + fórmulas automáticas en la fila 2. |
| `reels.csv` → `reels` | Encabezados + los 13 reels del sprint en orden de publicación (código y título, sin números) + fórmulas. |
| `revision-semanal.csv` → `revision-semanal` | Tablero del domingo completo, con todas las fórmulas. |

`codigos` es una hoja extra a las 4 pedidas: hace falta para los desplegables de origen, para saber a qué apuesta suma cada código y para la regla del aliado activo.

**Pasos:**
1. Crear una hoja de cálculo nueva en Google Sheets, llamada "ZAIX · Sprint Fiestas". Revisar en **Archivo → Configuración** que la configuración regional sea **Argentina** (las fórmulas usan `;` como separador, como en Argentina).
2. **Archivo → Importar → Subir**, de a un archivo, en este orden: `codigos`, `pedidos`, `chats`, `reels`, `revision-semanal`. En cada uno elegir:
   - Ubicación: **Insertar hojas nuevas**.
   - Tipo de separador: **Coma** (no "detectar automáticamente": las fórmulas tienen `;` y puede confundirse).
   - **Convertir texto en números, fechas y fórmulas: sí.**
3. Revisar que las pestañas se llamen exactamente `codigos`, `pedidos`, `chats`, `reels` y `revision-semanal` (las fórmulas las buscan por ese nombre). Borrar la "Hoja 1" vacía.
4. Si alguna celda muestra `#REF!` porque la hoja a la que apunta todavía no existía al importar: hacer clic en la celda, Enter, y se recalcula. Si la configuración regional no es Argentina y aparece `#ERROR!`, cambiarla (paso 1) antes de tocar nada.
5. **Desplegables** (Datos → Validación de datos):

| Hoja · columna | Regla |
|---|---|
| `pedidos` H (origen) y `chats` C (origen) | Desplegable de un intervalo: `codigos!A2:A` · Rechazar entrada |
| `pedidos` I (reel) y `chats` D (reel o pieza) | Desplegable de un intervalo: `reels!A2:A` · **Mostrar advertencia** (deja escribir `CARRUSEL` o `HISTORIA` si vino por ahí) |
| `pedidos` C (combo) | Lista: Combo Salimos, Combo Regalo, Conjunto Verano, Una para estrenar, Otro |
| `pedidos` J (¿regalo?) | Lista: sí, no |
| `pedidos` M (beneficio elegido) | Lista: CORTE, FUTBOL, GYM, TATTOO, FUTBOL2, GYM2, TATTOO2, URBANO, ninguno |
| `codigos` B (tipo) | Lista: aliado, canal |
| `codigos` D (apuesta) | Lista: 1 aliados, 2 reels, 3 whatsapp, sin dato |
| Todas las columnas de fecha | Es una fecha válida |

6. **Formatos:** columnas de fecha en `dd/mm/aaaa` (`pedidos` A, K, L, O · `chats` A · `reels` C · `codigos` H, J · `revision-semanal` fila 4). En `revision-semanal`, fila 17 (con su meta en G17) y filas 45 a 48 en **porcentaje**. Columnas "(auto)" en gris para no escribir encima. Inmovilizar la fila 1 en todas las hojas.
7. **No escribir nunca en las columnas "(auto)".** Una sola fórmula en la fila 2 llena toda la columna; si se pisa una celda, la columna entera da `#REF!` (se arregla borrando lo que se escribió).
8. Compartir solo con el equipo. La planilla tiene nombres de clientes.

**Prueba antes de usarla (5 min):** cargar un chat y un pedido de prueba con el cliente `Prueba 0000`, origen `BARBER`, fecha de chat y de pago de hoy. Tiene que aparecer: en `chats` "¿compró?" = sí; en `pedidos` semana = la de hoy y apuesta = `1 aliados`; en `revision-semanal` 1 pedido, 1 chat y 1 pedido en Aliados; en `codigos` 1 chat para `BARBER`. Después borrar las dos filas.

---

## 5. Hoja por hoja

### 5.1 `pedidos`: una fila por pedido

Cargar el pedido **cuando se acuerda** (fecha, cliente, combo, origen) y completar "pagó" y "enviado" cuando pasan. El lun 7/12, cargar los pedidos de noviembre que Ian recuerde, con fecha de pago aproximada: son la línea de base (fila 64 de la revisión) y permiten que "¿segunda compra?" reconozca a los clientes anteriores.

| Col. | Encabezado | Qué va | Formato |
|---|---|---|---|
| A | fecha pedido | Día en que se acordó el pedido | fecha |
| B | cliente | `Nombre 1234` (igual que en `chats`) | texto |
| C | combo | Combo Salimos / Combo Regalo / Conjunto Verano / Una para estrenar / Otro | lista |
| D | prendas | Qué prendas y colores (solo ZAIX o lisas) | texto |
| E | unidades | Cantidad de prendas del pedido (para el stock) | número |
| F | talle | Talle o talles | texto |
| G | monto $ | Lo que pagó por las prendas, **sin envío** | número |
| H | origen | Código de §3 | lista |
| I | reel | Reel que lo trajo, si se sabe (`R6`, `F2`…) | lista con advertencia |
| J | ¿regalo? | sí / no | lista |
| K | pagó (fecha) | Fecha de pago. **Vacía = no pagó = no cuenta** | fecha |
| L | enviado (fecha) | Fecha de envío o entrega | fecha |
| M | beneficio elegido | Prefijo del vale elegido (CORTE, GYM…) o `ninguno`. Solo Combo Salimos | lista |
| N | N° de vale | El número del vale entregado (ej. formato `CORTE 03/10`) | texto |
| O | vale canjeado (fecha) | Cuando el aliado responde "usado" | fecha |
| P | notas | Libre (devolución, cambio de talle, 10% por foto) | texto |
| Q | ¿segunda compra? (auto) | `sí` si el mismo cliente tiene un pedido pagado en una fila anterior | auto |
| R | semana (auto) | S1…S4 según la fecha de pago (`previo` / `post` fuera del sprint) | auto |
| S | apuesta (auto) | `1 aliados` / `2 reels` / `3 whatsapp` / `sin dato`; avisa `falta origen` o `código no está en codigos` | auto |

Con las columnas M, N y O la hoja `pedidos` hace también de **lista de vales** que pide `crecimiento` §4.5: no hace falta otra pestaña. "Aliado avisado" se da por hecho al anotar el N° de vale (Ian le escribe al aliado en el mismo momento).

**Ojo con el orden de las filas:** "¿segunda compra?" mira las filas de arriba. Cargar los pedidos en el orden en que pasan.

### 5.2 `chats`: una fila por chat nuevo

El plan pedía "chats nuevos por día y si compró". Se carga **una fila por chat** (unos 10 segundos cada uno, ~50 en el mes) en vez de un conteo diario, porque solo así se puede saber de qué origen vino cada chat y si esa persona compró. El conteo por día sale filtrando la columna A.

| Col. | Encabezado | Qué va |
|---|---|---|
| A | fecha | Día del primer mensaje |
| B | cliente | `Nombre 1234` (igual que en `pedidos`) |
| C | origen | Código de §3 |
| D | reel o pieza | Si dijo qué video o post vio |
| E | minutos hasta responder (opcional) | Solo si Ian quiere medir la meta de < 15 min |
| F | notas | Libre (ej. "preguntó talle y no volvió") |
| G | ¿compró? (auto) | sí / no según `pedidos` |
| H | estado (auto) | sí / no / pendiente (ventana de 7 días, §2) |
| I | semana (auto) | S1…S4 según la fecha del chat |

**Cada pedido tiene que tener su chat.** Si alguien compra en persona o por un mensaje que no se cargó, se agrega la fila del chat igual. La revisión controla esto (fila 57).

### 5.3 `reels`: una fila por reel, cargada a las 48 h

Viene con los 13 reels del sprint en el orden del §5 del plan: R6, R5, R1, R3, R4, R2, F1, F2, R9, R2B (reel 2 en otro barrio), F3, R10, R8. Si se usa F4 (reserva), se agrega abajo. El R7 (drop) queda para enero.

| Col. | Qué va |
|---|---|
| A, B | Código y título (ya cargados) |
| C | Fecha en que se publicó en Instagram (la semana sale de acá) |
| D–G | A las 48 h, de Estadísticas del reel en IG: reproducciones, guardados, compartidos, seguidores |
| H–I | A las 48 h, de Análisis del video en TikTok: visualizaciones y seguidores nuevos |
| J | Notas (audio usado, qué prenda, si fue colab) |
| K | Chats atribuidos (auto): chats con ese código en `chats` D |
| L | Pedidos atribuidos (auto): pedidos pagados con ese código en `pedidos` I |
| M | Semana (auto) |
| N | Alerta (auto): menos de 300 vistas → no repetir el formato · más de 1.500 → repetir con otra prenda |

**La meta de vistas (≥ 700 promedio) se mide solo con Instagram**, porque la base (~465 por post) es de Instagram. TikTok se registra aparte y no se suma.

**Chats y pedidos por reel van a ser pocos:** solo se atribuyen si la persona dice qué video vio. Un reel con 0 chats no significa que no vendió. Por eso el top 2 ordena por chats y, si empatan (lo más común), por vistas.

### 5.4 `codigos`: códigos, aliados y vales

Columnas a mano: código, tipo, qué es, apuesta, `src`, **negocio** (Ian anota qué negocio tiene cada código cuando cierra) y **cartel puesto (fecha)**. El resto es automático por fila: chats del sprint, último chat, chats en los últimos 10 días, pedidos pagados, vales entregados, vales canjeados y **estado del aliado** (activo / en prueba / sin cartel / sin chats en 10 días / inactivo).

**El domingo 3/1, esta hoja es lo que se le pasa a cada aliado:** chats que mandó, pedidos que salieron con su código y vales canjeados (`crecimiento` §4.5).

---

## 6. Revisión del domingo en 15 minutos

**Antes (durante la semana):** chats y pedidos cargados el mismo día; reels cargados a las 48 h.

| Min | Qué hacer | Dónde |
|---|---|---|
| 0–3 | Completar lo que va a mano: seguidores IG al cierre (fila 31), fotos de clientes juntadas (fila 38), aliados activos (fila 37: copiar el número de la columna F). Escribir la semana en la celda B25. | `revision-semanal` |
| 3–5 | Mirar los controles (filas 56–58): tienen que dar 0. Si no, corregir la fila que falla antes de leer nada. | `revision-semanal` |
| 5–10 | Leer los **5 números**: (1) pedidos de la semana y acumulados vs. meta (filas 6–10) · (2) chats nuevos (12) · (3) % que compra (17) · (4) pedidos por origen (20–23 y detalle por código desde la fila 66) · (5) top 2 reels (27–28). | `revision-semanal` |
| 10–12 | Reglas de corte (filas 41–43). El dom 20/12, la fila 41 dice si se activa el plan B. | `revision-semanal` |
| 12–15 | Escribir 3 líneas en la fila de la semana (84–87): **qué pasó** (con números) · **por qué** (o "no sabemos") · **qué hacemos** la semana que viene. Una acción por línea. | `revision-semanal` |

**Las reglas de corte del plan, en la planilla:**

| Regla (sprint §2) | Dónde salta |
|---|---|
| Dom 20/12: menos de 5 pedidos acumulados → plan B | `revision-semanal` fila 41 (antes del 20/12 solo muestra cuántos van) |
| Aliado nuevo sin ningún chat en 10 días → no dedicarle más tiempo (se respetan sus vales) | `codigos` columna O y contador en `revision-semanal` fila 43 |
| Reel con menos de 300 vistas → no se repite el formato. Top 2 de la semana → se repite con otra prenda | `reels` columna N, contador en fila 42 y top 2 en filas 27–28 |

**Ojo con la semana que cierra:** los reels publicados el viernes o el sábado todavía no tienen sus 48 h el domingo; entran en el top 2 de su semana el domingo siguiente. Lo mismo pasa con los chats de los últimos 7 días: quedan "pendientes" y el % de la semana sube o baja cuando se cierran.

---

## 7. Recalcular la meta de chats con la tasa real de S1

El plan supone que **3 de cada 10 chats compran** *(supuesto)* y por eso pide ~50 chats para 15 pedidos. Ese 30% no sale de ningún dato de ZAIX. Cuánto cambia la meta según la tasa:

| Si compra… | Chats para 15 pedidos |
|---|---|
| 1 de cada 10 (10%) | 150 |
| 2 de cada 10 (20%) | 75 |
| 3 de cada 10 (30%, el supuesto) | 50 |
| 4 de cada 10 (40%) | 38 |
| 5 de cada 10 (50%) | 30 |

**Cómo se recalcula** (`revision-semanal` filas 45–54, ya armado):
- **Dom 13/12 · tasa provisoria (fila 46):** compraron ÷ todos los chats de S1. Los chats de esa semana todavía están dentro de sus 7 días, así que se cuentan como "no": es un **piso**, la tasa real puede ser más alta.
- **Dom 20/12 · tasa firme (fila 47):** para entonces todos los chats de S1 ya cerraron. Coincide con la regla de corte: las dos decisiones se toman juntas.
- **Desde el 20/12 (fila 48):** se usa la tasa de todos los chats cerrados del sprint, que tiene más casos.
- **Meta nueva (filas 50–54):** chats que hacen falta = pedidos que faltan para 15 ÷ tasa real (redondeado para arriba), contra los chats que quedan en el plan. La fila 54 dice si alcanza o cuántos faltan.

**Con pocos chats, la tasa salta mucho:** con los 8 chats que pide S1, cada chat mueve la tasa 12,5 puntos. Con menos de 10 chats cerrados, la tasa sirve para ver si estamos cerca de 30% o muy lejos, no para fijar un número exacto. Por eso la meta se recalcula de nuevo cada domingo con todos los chats cerrados.

**Qué hacer con el resultado:**
- **Tasa ≥ 30%:** la meta de chats queda igual o baja. El trabajo es traer chats (aliados, reels, historias con precio).
- **Tasa < 30%:** antes de salir a buscar más chats, mirar en `chats` columna F por qué no compraron (talle, precio, envío, no volvió) y si la respuesta tardó (columna E). Si el cierre falla, más chats no lo arreglan.

---

## 8. Plan de registro (qué se anota, cuándo y dónde)

No hay herramienta de analítica en el sprint: la fuente de verdad es la planilla. La medición de la página (visitas por `src` y clics en WhatsApp) es la Parte B.

| Evento | Cuándo se dispara | Propiedades | Herramienta |
|---|---|---|---|
| `chat_nuevo` | Primera consulta de compra de una persona en el sprint | fecha, cliente, origen, reel o pieza, minutos hasta responder | `chats` (a mano) |
| `pedido_acordado` | El cliente confirma qué quiere | fecha, cliente, combo, prendas, unidades, talle, monto, origen, reel, regalo, beneficio | `pedidos` (a mano) |
| `pedido_confirmado` | Se acredita el pago | fecha de pago → semana, apuesta, segunda compra | `pedidos` K (a mano) + columnas automáticas |
| `pedido_enviado` | Sale o se entrega el pedido | fecha de envío | `pedidos` L (a mano) |
| `vale_entregado` | Ian manda el vale al cliente y avisa al aliado | beneficio, N° de vale | `pedidos` M y N (a mano) |
| `vale_canjeado` | El aliado responde "usado" | fecha | `pedidos` O (a mano) |
| `reel_medido` | 48 h después de publicar | vistas, guardados, compartidos, seguidores (IG y TikTok) | `reels` (a mano, desde las estadísticas de cada app) |
| `aliado_con_cartel` | Se pega el cartelito con QR | fecha | `codigos` H (a mano) |
| `foto_cliente` | Un cliente manda foto con permiso | cantidad por semana | `revision-semanal` fila 38 (a mano) |
| `seguidores_semana` | Cada domingo | seguidores IG | `revision-semanal` fila 31 (a mano) |

---

## 9. Fórmulas para pegar

Ya vienen dentro de los CSV. Están acá por si una se borra o si se arma la planilla a mano. **Se pegan solo en la fila 2** de su columna: el `ARRAYFORMULA` llena toda la columna. Separador `;` (configuración regional Argentina).

### pedidos

`Q2` ¿segunda compra?
```
=ARRAYFORMULA(IF(B2:B="";"";IF(COUNTIFS(B2:B;B2:B;K2:K;"<>";ROW(B2:B);"<"&ROW(B2:B))>0;"sí";"no")))
```
`R2` semana (por fecha de pago)
```
=ARRAYFORMULA(IF(K2:K="";"";IF(K2:K<DATE(2026;12;5);"previo";IF(K2:K>DATE(2027;1;3);"post";IF(K2:K<DATE(2026;12;7);"S1";"S"&(INT((K2:K-DATE(2026;12;7))/7)+1))))))
```
`S2` apuesta
```
=ARRAYFORMULA(IF(B2:B="";"";IF(H2:H="";"falta origen";IFERROR(VLOOKUP(H2:H;codigos!A2:D;4;0);"código no está en codigos"))))
```

### chats

`G2` ¿compró?
```
=ARRAYFORMULA(IF(B2:B="";"";IF(COUNTIFS(pedidos!B2:B;B2:B;pedidos!K2:K;">="&A2:A)>0;"sí";"no")))
```
`H2` estado (ventana de 7 días)
```
=ARRAYFORMULA(IF(B2:B="";"";IF(G2:G="sí";"sí";IF(TODAY()-A2:A>=7;"no";"pendiente"))))
```
`I2` semana (por fecha del chat)
```
=ARRAYFORMULA(IF(A2:A="";"";IF(A2:A<DATE(2026;12;5);"previo";IF(A2:A>DATE(2027;1;3);"post";IF(A2:A<DATE(2026;12;7);"S1";"S"&(INT((A2:A-DATE(2026;12;7))/7)+1))))))
```

### reels

`K2` chats atribuidos
```
=ARRAYFORMULA(IF(A2:A="";;COUNTIF(chats!D2:D;A2:A)))
```
`L2` pedidos atribuidos (pagados)
```
=ARRAYFORMULA(IF(A2:A="";;COUNTIFS(pedidos!I2:I;A2:A;pedidos!K2:K;"<>")))
```
`M2` semana (por fecha de publicación en IG)
```
=ARRAYFORMULA(IF(C2:C="";"";IF(C2:C<DATE(2026;12;5);"previo";IF(C2:C>DATE(2027;1;3);"post";IF(C2:C<DATE(2026;12;7);"S1";"S"&(INT((C2:C-DATE(2026;12;7))/7)+1))))))
```
`N2` alerta
```
=ARRAYFORMULA(IF(D2:D="";"";IF(D2:D<300;"menos de 300: no repetir el formato";IF(D2:D>1500;"más de 1.500: repetir con otra prenda";""))))
```
(En K y L el `;;` deja la celda vacía en lugar de texto vacío: así el top 2 de la revisión puede ordenar por número.)

### codigos (fila 2; copiar hacia abajo hasta la última fila con código)

| Celda | Qué calcula | Fórmula |
|---|---|---|
| `I2` | chats en el sprint | `=IF($A2="";"";COUNTIF(chats!$C$2:$C;$A2))` |
| `J2` | último chat | `=IF(OR($A2="";I2=0);"";MAXIFS(chats!$A$2:$A;chats!$C$2:$C;$A2))` |
| `K2` | chats últimos 10 días | `=IF($A2="";"";COUNTIFS(chats!$C$2:$C;$A2;chats!$A$2:$A;">"&(TODAY()-10)))` |
| `L2` | pedidos pagados en el sprint | `=IF($A2="";"";COUNTIFS(pedidos!$H$2:$H;$A2;pedidos!$R$2:$R;"S*"))` |
| `M2` | vales entregados | `=IF($G2="";"";COUNTIFS(pedidos!$M$2:$M;$G2;pedidos!$N$2:$N;"<>"))` |
| `N2` | vales canjeados | `=IF($G2="";"";COUNTIFS(pedidos!$M$2:$M;$G2;pedidos!$O$2:$O;"<>"))` |

`O2` estado del aliado
```
=IF($B2<>"aliado";"";IF($H2="";"sin cartel";IF(K2>0;"activo";IF(TODAY()-$H2<10;"en prueba (menos de 10 días con cartel)";IF(I2=0;"sin chats en 10 días: no dedicarle más tiempo";"inactivo: sin chats en los últimos 10 días")))))
```

### revision-semanal (celdas clave)

Layout: columna A = número, B–E = S1–S4, F = total del sprint, G = meta, H = cómo se lee. La fila 3 tiene `S1`…`S4` y la fila 4 la fecha de cierre de cada semana; las fórmulas de B se repiten en C, D y E cambiando la letra.

| Celda | Qué | Fórmula |
|---|---|---|
| `B6` | pedidos confirmados S1 | `=COUNTIF(pedidos!$R$2:$R;B$3)` |
| `B8` | acumulado | `=SUM($B6:B6)` |
| `B10` | ¿vamos en meta? | `=IF(TODAY()<B$4;"semana sin cerrar";IF(B8>=B9;"en meta";"faltan "&(B9-B8)))` |
| `B12` | chats nuevos | `=COUNTIF(chats!$I$2:$I;B$3)` |
| `B15` | chats cerrados | `=COUNTIFS(chats!$I$2:$I;B$3;chats!$H$2:$H;"sí")+COUNTIFS(chats!$I$2:$I;B$3;chats!$H$2:$H;"no")` |
| `B16` | chats que compraron | `=COUNTIFS(chats!$I$2:$I;B$3;chats!$H$2:$H;"sí")` |
| `B17` | % que compra | `=IFERROR(B16/B15;"sin chats cerrados")` |
| `B20` | pedidos de aliados | `=COUNTIFS(pedidos!$R$2:$R;B$3;pedidos!$S$2:$S;"1 aliados")` (B21 `"2 reels"`, B22 `"3 whatsapp"`) |
| `B23` | sin dato | `=B6-B20-B21-B22` |
| `B35` | vistas promedio IG | `=IFERROR(AVERAGEIFS(reels!$D$2:$D;reels!$M$2:$M;B$3);"")` |
| `F37` | aliados activos hoy | `=COUNTIF(codigos!$O$2:$O;"activo")` |
| `B57` | pedidos sin chat cargado | `=ARRAYFORMULA(SUMPRODUCT((LEFT(pedidos!$R$2:$R;1)="S")*(COUNTIF(chats!$B$2:$B;pedidos!$B$2:$B)=0)))` |
| `B58` | recuento independiente del total | `=COUNTIFS(pedidos!$K$2:$K;">="&DATE(2026;12;5);pedidos!$K$2:$K;"<="&DATE(2027;1;3))-F6` |

`A27` top 2 reels de la semana elegida en B25
```
=IFERROR(QUERY(reels!A2:N;"select A, B, D, K, L where M = '"&B25&"' and D is not null order by K desc, D desc limit 2";0);"todavía no hay reels con datos de esa semana")
```
`A41` regla de corte del 20/12
```
=IF(TODAY()<DATE(2026;12;20);"Plan B: se decide el dom 20/12. Hoy van "&C8&" pedidos acumulados.";IF(C8<5;"ACTIVAR PLAN B (sprint §2): "&C8&" pedidos al 20/12, menos de 5.";"Sin plan B: "&C8&" pedidos al 20/12."))
```
`B51` chats que hacen falta con la tasa real
```
=IF(AND(ISNUMBER(B48);B48>0);ROUNDUP(B50/B48;0);IF(AND(ISNUMBER(B46);B46>0);ROUNDUP(B50/B46;0);"sin tasa real todavía"))
```
`A66` pedidos pagados por código y semana · `G66` chats nuevos por código y semana
```
=IFERROR(QUERY(pedidos!A2:S;"select H, count(B) where R matches 'S[1-4]' group by H pivot R";0);"todavía no hay pedidos del sprint")
=IFERROR(QUERY(chats!A2:I;"select C, count(B) where I matches 'S[1-4]' group by C pivot I";0);"todavía no hay chats del sprint")
```

---

## 10. Lo que esta planilla no puede decir (para no sobreleer)

- **`BIO` junta todo Instagram** (link de la bio, DM, historia, reel). Separar "vino por un reel" de "vino por la bio" depende de que la persona diga qué video vio. La Parte B suma las visitas a la página por `src`.
- **Pedidos por reel:** solo cuentan los que la persona nombra. Sirven para comparar reels entre sí, no como total de lo que vendieron los reels: ese total es la apuesta 2 (`BIO` + `TIKTOK`).
- **El origen depende de `/origen`.** Si muchos quedan en `SIN_DATO`, la lectura por apuesta no sirve, aunque el total de pedidos sí.
- **Pocos casos.** 15 pedidos y ~50 chats alcanzan para ver diferencias grandes (un aliado que trae 4 contra uno que trae 0), no para comparar dos reels con 1 chat cada uno.
- **Vales canjeados** dependen de que el aliado avise "usado".

---

## 11. Para el resto del equipo

- **`copywriter`:** sumar a `/origen`, después de la opción 1 o 2, "¿Te acordás qué video viste?". Es la única forma de llenar la columna "reel" y que el top 2 no se decida solo por vistas.
- **`web` y analista Parte B:** el código `WEB` ya está en la planilla. La Parte B documenta en este mismo archivo cómo se cruzan las visitas por `src` con los chats que llegan con cada código.
- **`crecimiento`:** la lista de vales de §4.5 queda dentro de `pedidos` (columnas M, N y O); el estado de cada aliado y sus números para el 3/1 salen de `codigos`.

## 12. Pendiente de confirmar con Ian

1. Que pueda cargar cada chat y cada pedido el mismo día (si no, al menos antes del domingo).
2. Pedidos de noviembre, aunque sea aproximados, para la línea de base (sprint §1, confirmación #9).
3. Seguidores de IG el sáb 5/12 (reemplaza el 98 del 1/12 en la fila 30 si cambió).
4. Si quiere medir el tiempo de respuesta (columna opcional de `chats`).
