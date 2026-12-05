# ZAIX.URBAN · Página catálogo (link de la bio y QR de aliados)

**Código:** `clientes/zaix-urban/sitio/` (`index.html`, `favicon.svg`, `apple-touch-icon.png`, `og.png`, `img/`, `qr/`)
**Copy:** `entregables/copy/pagina-catalogo-y-perfil.md`, usado tal cual y en el orden del §7.5 del sprint.
**Estado:** lista para publicar cuando se completen los datos de abajo. **No está publicada** (Vercel solo con aprobación del usuario).
**Capturas:** `entregables/web/capturas/`

---

## 1. Cómo funciona

- **Una sola pantalla, una sola acción:** todos los botones dicen "Pedila por WhatsApp 📲" y abren `wa.me` con un mensaje precargado. No hay carrito, stock ni pagos.
- **Mensaje = saludo + origen + combo + (CÓDIGO).** El código va siempre al final, entre paréntesis (regla de medición de crecimiento y analista).
- **`?src=` cambia el origen.** Valores y códigos (iguales a `crecimiento/aliados-fiestas.md` §4):

| `?src=` | Código | | `?src=` | Código |
|---|---|---|---|---|
| `bio` | BIO | | `futbol2` | FUTBOL2 |
| `tiktok` | TIKTOK | | `gym2` | GYM2 |
| `barberia` | BARBER | | `tattoo2` | TATTOO2 |
| `futbol` | FUTBOL | | `urbano` | URBANO ("Vengo de un negocio del barrio 🤝" hasta que haya nombre) |
| `gym` | GYM | | sin parámetro o valor desconocido | WEB |
| `tattoo` | TATTOO | | | |

  No distingue mayúsculas (`?src=BIO` también da BIO).
- **Botones** (6): hero (`salimos`), las 4 tarjetas (`salimos`, `regalo`, `verano`, `una`) y el link de talles (`talle`).
- **Los datos sin confirmar no se ven.** Cada dato pendiente tiene `confirmado: false` y la página oculta la línea, como pide el copy. En el HTML no hay ningún texto con `[confirmar]`. La única excepción es la vista previa interna (ver §2).
- **Cambia sola según la fecha** (hora de Buenos Aires), así no hace falta redeploy el 27/12 ni el 1/1:
  - Desde el **22/12** se oculta la fecha de corte de Navidad.
  - Desde el **27/12**: versión Año Nuevo (etiqueta, titular "¿Qué te ponés para el 31? 🥂", bajada y orden Verano → Salimos → Una → Regalo).
  - Desde el **30/12** se oculta la fecha de corte de Año Nuevo.
  - Desde el **1/1/2027**: cartel "Los Combos de Fiestas terminaron el 31/12…" en lugar de la etiqueta. La actualización de enero sigue pendiente para el 3/1.
  - Para probar una fecha: `?fecha=2026-12-27`.

## 2. Qué editar (un solo lugar)

Todo está en el objeto `ZAIX`, en el `<script>` del final de `index.html`. Para cada dato: poner el valor y cambiar `confirmado: false` → `true`.

| Dato | Campo en `ZAIX` | Qué pasa mientras no esté confirmado |
|---|---|---|
| **Número de WhatsApp** | `whatsapp` (con o sin espacios; queda en `549…`) | `wa.me` abre WhatsApp pidiendo elegir contacto. **Bloqueante para publicar.** |
| **Precio Combo Salimos ($45.000)** | `precios.salimos` | Sin precio en el hero ni en la tarjeta. **Bloqueante en la práctica** (ver §5). |
| Precios Regalo, Verano, Una | `precios.regalo/verano/una` | La tarjeta sale sin precio. |
| Cupo de cortes (10) | `barberia.cupo` | Se oculta "Cupo de N cortes." |
| Barrio de la barbería | `barberia.barrio` | Dice solo "Barbería". |
| Acuerdo con la barbería | `barberia.activa` / `barberia.cortesDisponibles` | Si alguno pasa a `false`: titular C ("Tu ropa de verano, armada en un mensaje 📲"), se ocultan las líneas del corte y el bloque Aliados (si no hay otros). |
| Aliados nuevos | `aliados[]` (nombre, beneficio, `confirmado: true`) | Solo aparece la barbería. |
| Línea "o [beneficio de aliados nuevos]" | `beneficioAliadosNuevos` | La tarjeta Salimos dice solo "+ Corte gratis en @sangredebarrio22 💈". |
| Nombre del espacio `urbano` | `urbanoNombre` | "Vengo de un negocio del barrio 🤝". |
| Días y fecha de canje | `canje.dias`, `canje.hasta` | Se oculta "Canje: …". |
| Talles disponibles (S a XL) | `talles.disponibles` | Se oculta la línea. |
| Medidas | `talles.medidas` → `{ S:[pecho,largo], M:[…], L:[…], XL:[…] }` | Sin tabla ni "Medí una remera tuya…". |
| Envío: cómo, costo, días | `envio.como/costo/dias` (los 3) | "El costo te lo pasamos por WhatsApp según tu barrio." |
| Fechas de corte (21/12 y 29/12) | `fechasCorte.navidad/anioNuevo` | Se oculta el bloque "Fechas de corte". |
| Condiciones del cambio de talle | `cambio` | Se oculta el bloque entero (la promesa no sale sin condiciones). |
| Horario | `horario` | Debajo del botón dice solo "Envíos en CABA 🛵". |
| TikTok | `tiktok` | Sin link en el pie. |
| ¿Short de tela fresca? | `shortFresco` | Usa "Remera de tela fresca y liviana + short, para salir con 35°." |
| ¿Entra en el amigo invisible? | `amigoInvisible` | No se muestra la línea. |
| Fotos | `fotos.*` y `fotosClientes` | Placeholder de marca (ver §3). |

**Vista previa interna:** `index.html?preview=1` muestra los valores de trabajo que todavía no están confirmados ($45.000, 10 cortes, S a XL, 21/12 y 29/12…) con borde amarillo y un aviso arriba. Sirve para mostrarle a Ian cómo queda. No mandar ese link a clientes.

**Fuera del objeto (los leen Instagram y WhatsApp sin correr JS):** al confirmar el precio, cambiar en el `<head>` la `description` y el `og:description` por las versiones con precio del copy:
- description: `Remeras ZAIX con precio a la vista. 3 remeras $45.000 + corte gratis en @sangredebarrio22. Envíos en CABA. Pedila por WhatsApp.`
- og:description: `3 remeras $45.000 + corte gratis en la barbería 💈 Envíos en CABA. Pedila por WhatsApp 📲`

Si la URL final no es `https://zaix-urban.vercel.app`, cambiarla en `canonical`, `og:url`, `og:image`, el JSON-LD y `ZAIX.urlBase`, y **regenerar los QR** (§4).

**Un desvío del copy, a propósito:** la bajada dice "con el precio a la vista". Mientras no haya ningún precio confirmado, esa frase sería falsa, así que la página muestra "Remeras ZAIX en algodón premium y envíos en CABA. Elegís el combo, nos escribís y listo." Con el primer precio confirmado vuelve la frase original. Lo mismo para la bajada de Año Nuevo sin la fecha confirmada: queda "Remeras ZAIX y envíos en CABA."

## 3. Fotos pendientes

Por ahora cada tarjeta tiene un placeholder de marca: gradiente negro y rojo, siluetas de línea de las prendas (3×, 2×, remera + short, 1×) y "ZAIX" de fondo. No lleva logos ni fotos de stock.

| Archivo | Qué tiene que mostrar | Dónde se activa |
|---|---|---|
| `sitio/img/combo-salimos.jpg` | Las 3 remeras del combo, puestas (los 3 amigos) o apiladas | `fotos.salimos` |
| `sitio/img/combo-regalo.jpg` | 2 remeras, una en la bolsa cerrada con la tarjeta "Para / De" | `fotos.regalo` |
| `sitio/img/conjunto-verano.jpg` | Remera + short puestos, idealmente al aire libre | `fotos.verano` |
| `sitio/img/una-para-estrenar.jpg` | 1 remera puesta, plano medio | `fotos.una` |
| `sitio/img/clientes/cliente-01.jpg` … `-03.jpg` (mínimo 3) | Clientes con la prenda, **con permiso** | `fotosClientes` (el bloque "Ya la tienen puesta 👑" aparece con 3 o más) |

- **Solo prendas ZAIX (BODYZAIX, CYBERZAIX) o lisas.** Nada con logos ajenos, tampoco en fotos de clientes.
- Formato: vertical **4:5, 1080 × 1350**, JPG calidad ~75, **menos de 200 KB** cada una (pasarlas por squoosh.app). Sale del día de grabación del mar 8/12 (lista de tomas de `contenido`).
- En celular la tarjeta con foto ocupa 4:5. El placeholder usa 4:3 para no ocupar tanto alto mientras no hay foto.
- Pendiente de marca: con el logo ZAIX en PNG/SVG se reemplaza el logotipo de texto del encabezado, el favicon y la imagen para compartir (`og.png`).

## 4. QR de aliados

`sitio/qr/qr-<src>.png` (1200 px, para imprimir) y `.svg`: `barberia`, `futbol`, `gym`, `tattoo`, `futbol2`, `gym2`, `tattoo2`, `urbano`.
- Apuntan a `https://zaix-urban.vercel.app/?src=<src>` (**URL provisoria** de crecimiento §4.1). Si se cambia el número o el mensaje no hay que reimprimirlos, pero **sí hay que regenerarlos si cambia el dominio.**
- Negro sobre blanco, margen de 4 módulos, corrección de errores **Q**. Los 8 se decodificaron bien con un lector automático.
- **Antes de imprimir:** cuando la página esté publicada, escanear cada uno con un Android y un iPhone. Tiene que abrir la página y el botón tiene que traer el código del aliado.
- Regenerar sin agregar dependencias al repo (desde `clientes/zaix-urban/sitio/qr/`):
  ```bash
  for s in barberia futbol gym tattoo futbol2 gym2 tattoo2 urbano; do
    npx -y qrcode@1.5.4 -e Q -w 1200 -m 4 -o qr-$s.png "https://NUEVA-URL/?src=$s"
    npx -y qrcode@1.5.4 -e Q -m 4 -t svg -o qr-$s.svg "https://NUEVA-URL/?src=$s"
  done
  ```

## 5. Medición (para `analista`)

Cada botón lleva:
- `data-wa` · `data-track="whatsapp_click"`
- `data-wa-combo` (`salimos` | `regalo` | `verano` | `una` | `talle`)
- `data-wa-ubicacion` (`hero` | `tarjeta` | `talles`)
- `data-wa-src` y `data-wa-codigo` (se cargan según `?src=`)

Al hacer clic, la página empuja `{ event: 'whatsapp_click', combo, ubicacion, src, codigo }` a `window.dataLayer`. Si está cargado Vercel Web Analytics con eventos personalizados, también llama a `va('event', { name: 'whatsapp_click', … })`. Si no hay eventos personalizados en el plan gratis, la fuente de verdad sigue siendo el código al final del mensaje que le llega a Ian.

## 6. Diseño (provisorio)

Usa el kit visual de `contenido` (`calendario-sprint-dic.md` §5), **provisorio hasta que Ian confirme la marca**: fondo `#0D0D0D`, texto blanco, rojo `#E10600` solo para precios, números y detalles, títulos en **Anton** y texto en **Montserrat** (Google Fonts).
Los botones van en verde WhatsApp `#25D366` con texto negro y no en rojo. Dos motivos: el kit reserva el rojo para el precio, y el verde se reconoce al instante como "esto abre WhatsApp". El rojo como texto chico sobre negro no llega a contraste AA, por eso se usa solo en tamaños grandes o como fondo con texto blanco.

## 7. Verificación (hecha el 5/12, Playwright + Chromium)

- 13 orígenes probados (los 10 `src`, sin parámetro, uno desconocido y en mayúsculas) × 6 botones: cada `wa.me` trae el mensaje exacto del copy, con el código al final.
- Celular 390 × 844 y 360 × 740, escritorio 1440 × 900: no aparece "[confirmar]", corchetes, null ni undefined. $45.000 no se ve. El botón del hero queda sin scrollear (borde inferior en 528 px a 390 de ancho). No hay scroll horizontal ni botones desbordados de 360 a 1920 px.
- Fases: el 27/12 cambia el titular y el orden; el 2/1 aparece el cartel de cierre.
- Una copia con todos los datos confirmados muestra bien precios, cupo, tabla de talles, envíos, fechas, cambio, horario y TikTok, y limpia el número (`54 9 11…` → `wa.me/54911…`).
- Sin errores de JS.
- Ojo: acá Tailwind se probó con el CSS compilado de la misma versión (3.4.17), porque el sandbox no llega a `cdn.tailwindcss.com`. Después de publicar, abrir la URL real en un celular y confirmar que carga con estilos.

Capturas: `celular-390-pliegue.png`, `celular-390-completa.png`, `celular-360-*`, `escritorio-1440-*`, `celular-390-anio-nuevo-pliegue.png`, `celular-390-preview-completa.png`, `celular-390-con-datos-confirmados-completa.png`.

## 8. Cómo publicar (cuando el usuario lo apruebe)

1. Completar el objeto `ZAIX`: **número de WhatsApp y precio del Combo Salimos como mínimo**. Si se confirma el precio, actualizar también la description y el og:description del `<head>`.
2. Abrir `index.html?preview=1` y después `index.html` sin parámetros para revisar.
3. Vercel: proyecto nuevo con la carpeta `clientes/zaix-urban/sitio/` como raíz, sin framework ni build (es estático). Subdominio gratis `zaix-urban.vercel.app` (si está tomado, usar otro y regenerar los QR, §4).
4. En el celular, probar `/?src=bio` y `/?src=barberia`: que cada botón abra WhatsApp con su código.
5. Poner `https://<url>/?src=bio` en la bio de Instagram y escanear los QR con 2 celulares antes de imprimir.
6. Opcional: activar Web Analytics en Vercel (decide `analista`).

## 9. Notas de CRO

- **Lo que más pesa hoy es confirmar los precios.** La primera objeción del público es "no veo el precio". Sin precios confirmados la página funciona igual, pero pierde su argumento principal. Confirmar los $45.000 antes del jue 10/12 es lo más importante para la conversión.
- El hero responde a las 3 preguntas en una pantalla: qué es (combo + corte, la oferta que ya hizo 3x), cuánto cuesta (cuando haya precio) y cómo lo pido (botón verde arriba del pliegue).
- **Ideas para probar después** (con datos de la planilla, no antes):
  1. Una barra fija abajo con "Pedila por WhatsApp 📲" en celular. No se puso porque el copy no define qué combo precarga.
  2. Titular B ("3 remeras + corte gratis…") para el tráfico de QR, que ya conoce la oferta. Mismo `src`, distinto titular.
  3. Con frases reales de clientes, sumar una línea de testimonio debajo del botón del hero.
- Rendimiento: el CDN de Tailwind compila los estilos en el navegador con un script pesado. Para el sprint alcanza. Si la página se queda después de enero, conviene pasar a CSS precompilado (mismo HTML, un `tailwind.css` de unos 20 KB).
