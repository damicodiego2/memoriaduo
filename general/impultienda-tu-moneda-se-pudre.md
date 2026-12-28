# "Tu moneda se pudre": landing y tienda en Impultienda (2026-12-17)

## Producto y landing
- Producto de Diego. El artefacto original es claude.ai/artifact/GgwCXynYgmEFvtZvZLueNo (se abre en el Chrome del usuario; el conector de Claude Docs no lo lee). Diego pidió una página nueva "la que mejor creas" para subir a Netlify y pasarla a cualquiera.
- Entregado: C:\Users\ADMIN\Desktop\Tu moneda se pudre\index.html (HTML único, sin dependencias, mobile-first, probado en Chrome headless a 390 px sin desborde). Se edita en el bloque CONFIG del script: precioActual, precioAnterior, checkoutUrl (vacío al entregarlo).
- Supuestos míos, sin confirmar: guía/ebook digital para Argentina sobre cuidar ahorros de la inflación; 5 módulos inventados; precio; garantía 7 días; bonus plantilla + checklist. Sin testimonios inventados, sin cuenta regresiva falsa, sin promesas de ganancia.

## Tienda en Impultienda
- Tienda creada: tu-moneda-se-pudre.impultienda.ar (plan Free, cuenta del usuario en Chrome). Sin publicar ni activar pagos por mi parte. El dominio daba "no hay ninguna tienda" (tienda sin publicar o dominio sin activar).
- Landing cargada en Diseño de tienda > Contenido (editor HTML completo). Fuente: C:\Users\ADMIN\Desktop\Tu moneda se pudre\impultienda-contenido.html (botones a /checkout).
- Producto cargado en Diseño de ebooks > Principal: precio US$6, original US$12; moneda de la tienda en Dólares (Configuración > Pagos). "Link de descarga externa" = https://extraordinary-queijadas-ff43e8.netlify.app (sitio Netlify, reclamado, público desde 2026-12-17). No se usó "Generar con IA".
- Impul Pay (operado por Whop) elegido pero SIN activar: falta que Diego tilde los términos de Whop y haga la verificación de identidad en impultienda.ar/dashboard/tu-moneda-se-pudre/impulpay, y después lo prenda en Configuración > Pagos. Impul Pay no cobra en Argentina (ahí va MercadoPago).

## Pendiente
- Medio de pago, email de soporte, contenido real del producto, precio final, testimonios reales.
- Confirmar que el link de entrega sea el correcto: hoy es la landing de venta, no un producto aparte.

## CORRECCIÓN 2026-12-28 (confirmado por el usuario)
- "Tu moneda se pudre" es un JUEGO PAGO (el 28/12 el usuario aclaró que NO es gratis; nunca escribir "gratis"; falta el precio): cosechás fruta, la fruta es tu plata y se pudre; la podrida contagia al resto; se gasta o se hace mermelada. NO es una guía de ahorro: la landing (index.html, Netlify e Impultienda) describe una guía inventada y hay que rehacerla antes de pautar. Falta el enlace del juego.
- Comerciales en ElevenLabs (cuenta creator): el primero en el flow XApPqcEB5ybOwMgBwnid (3:4); 4 ángulos nuevos 9:16 en el flow Haibud1HLLhVyg7cBkv8 (humor, desafío, curiosidad, error). Receta: voz eleven_v4 argentina + retrato gpt-image-2.5-sunburst 9:16 + heygen-avatar6-turbo; unos 2.100 créditos por video de 13 s. Copias en C:\Users\ADMIN\Desktop\Tu moneda se pudre\Videos.
- 28/12: a los 5 videos se les cortó el final "¡Jugalo gratis!" con ffmpeg (sin gastar créditos); los buenos están en Videos\ y los originales en Videos\originales (dicen gratis, no usar). En ElevenLabs siguen las versiones con gratis. Página nueva para Impultienda: impultienda-juego.html (botones a /checkout), CARGADA el 28/12 y visible en https://tu-moneda-se-pudre.impultienda.ar (reemplazó a la guía; respaldo en respaldo-impultienda-guia-2026-12-28.html). Falta: el producto en Diseño de ebooks sigue con título de guía, US$6 y entrega a la página de Netlify; no activar cobros hasta tener el enlace del juego y el precio. EL JUEGO EXISTE Y FUNCIONA: https://claude.ai/artifact/GgwCXynYgmEFvtZvZLueNo (visto 28/12 en el Chrome del usuario). Antes se usó el enlace cortado, sin el "No" final, y por eso daba 'no encontrada'.
- 28/12 (tarde): página nueva con video de partida real en C:\Users\ADMIN\Desktop\Tu moneda se pudre\Pagina nueva: noche.html (estilo casino: oscuro y dorado, sin apuestas) y clara.html; ver-*.html para mirarlas en la PC; juego.mp4 (21 s, 0,7 MB). SIN subir a la tienda. Para subir: video en Diseño de tienda > Recursos (máx. 20 MB), cambiar "juego.mp4" por esa URL y pegar el HTML en Contenido.
- El juego exportado (Juego\original-exportado.html) funciona fuera de Claude (probado 28/12). El usuario quiere entregarlo en página propia y que no se comparta a otro dispositivo: hace falta servidor con código por comprador; NO está hecho. El pie del juego todavía dice "Prototipo v0.3".
