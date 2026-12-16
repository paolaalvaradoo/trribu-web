# TRRIBÚ · Paquete para la agencia · Anuncio de fundadora (Pao) V3

Qué hay que hacer: sobre el video que entrega Pao (ya pasado por CapCut, **sin recortar**), poner subtítulos, sobreimpresiones, ID, tarjetas finales y música, siguiendo el guion de textos. Exportar para Meta Ads (feed, reels, historias) en 1080×1920.

## 1. Logo

**El logo oficial es el grueso** (`logo/TRRIBU_logo_*.svg` y `.png`): letras pesadas con las dos R entrelazadas y el acento de la Ú recortado. Es el que Pao confirmó el 16 dic 2026 y el que aparece en la sobreimpresión y en las tarjetas finales del video. Viene en tinta (#191813), blanco, crema (#FBF9F5), acento (#BB7B73) y vino (#7A2230). Vector SVG más PNG a 2000 px (tinta y blanco).

En `logo/version-web-fina/` va la versión fina que usa hoy la web en cabecera y pie. **No usarla en el video.** Las piezas gráficas entregadas antes de esta fecha llevaban la fina; las de `graficos/` ya están actualizadas con el grueso.

Siempre se escribe **TRRIBÚ**, con tilde y en mayúsculas. Nunca «Tribu», «Tribú» ni «Trribu».

## 2. Gráficos ya diseñados (`graficos/`)

Listos para superponer, en 1080 px de ancho, fondo transparente:

| Archivo | Qué es | Cuándo | Dónde |
|---|---|---|---|
| 01_titular | «¿Tu pelo también *está cambiando*?» | Durante el gancho (0–6.3 s) | Borde superior a 300 px |
| 02_id | Pastilla «Pao · CREADORA DE TRRIBÚ» | 6.5–13.4 s | Abajo-izquierda, base a 1190 px |
| 03_sobreimpresion 40·50·60 | Números grandes | Cuando dice «40, de 50, de 60» (26.8–29.8 s) | Borde superior a 300 px |
| 04_sobreimpresion TRRIBÚ | Logo + «Para el pelo que está cambiando.» | «Por eso creé TRRIBÚ» (34.0–36.6 s) | Borde superior a 300 px |
| 05 y 06 tarjetas finales | Fondo tinta, 1080×1920 | Después de la voz | Fundido de 0.4 s desde el video; 2.4 s la primera, 2.5 s la segunda, fundido de 0.5 s entre ellas |
| tarjetas-finales.mp4 | Las dos tarjetas ya montadas, 4.9 s | Igual | Se puede pegar directo |

Los tiempos son del archivo limpio V3 de 36.6 s. Si Pao entrega otro corte, los tiempos exactos están en `TRRIBU_Pao_Guion_de_Textos_en_Pantalla_V1_20261216.md` y en el documento de la V3.

## 3. Subtítulos

- Fuente **Jost Medium** (en `fuentes/`), **72 px** sobre lienzo de 1920 de alto.
- Máximo **2 líneas** y **22 caracteres por línea**. El público tiene 40+ y ve el celular sin lentes.
- Blanco sobre **banda oscura translúcida** (negro al 45 %, 14 px de margen alrededor del texto). Centrados, base a **430 px del borde inferior**. Pao lo revisó el 16 dic: sin banda, el texto se perdía sobre el vestido y la piel.
- Una o dos palabras clave por frase en **dorado claro #F2D9A6** (ver guion). No usar el acento #BB7B73 en subtítulos: sobre el video no se lee.
- Cambian con la frase hablada, nunca más rápido que cada 1.2 s.
- Sin subtítulos automáticos de CapCut o similares: usar el texto del guion tal cual, con tildes y signos de apertura.

## 4. Paleta y tipografías

| Uso | Valor |
|---|---|
| Tinta (fondos oscuros, texto) | #191813 |
| Crema (tarjetas claras) | #FBF9F5 |
| Acento rosa | #BB7B73 |
| Acento oscuro (texto sobre crema) | #8E524B |
| Acento suave | #E3C6C1 |
| Titulares y frases con alma | Playfair Display (Italic para énfasis) |
| Subtítulos, etiquetas, números | Jost Medium |
| Texto corrido | Hanken Grotesk |

Todas las fuentes están en `fuentes/` (Google Fonts, licencia libre).

## 5. Música

En `musica/` va una **cama instrumental original creada para TRRIBÚ** (cálida, ligera, 96 bpm, 48 s, sin letra, sin derechos de terceros). Se puede usar tal cual.

Si la agencia prefiere una pista de su biblioteca licenciada, el brief es: instrumental cálido y luminoso, piano o guitarra suave con algo de textura, 90–100 bpm, sin voces, sin golpes fuertes, que no compita con una voz femenina hablada.

Mezcla:
- Música **10 dB por debajo de la voz** mientras habla, con ducking suave (baja 6–8 dB al entrar la voz, vuelve en medio segundo).
- Sube 3 dB en las tarjetas finales. Entra con fundido de 1 s, sale con fundido de 1.4 s al final.
- Voz: quitar ruido de fondo, de-esser suave, compresión ligera. Nada de reverb.
- **Sonoridad final −14 LUFS integrados, pico real −1.5 dBTP.** Es el estándar de Meta e Instagram; más alto lo comprimen y suena peor.

## 6. Exportación

- 1080×1920, 30 fps, H.264 perfil High, 12–16 Mbps, AAC 192 kbps estéreo 48 kHz, MP4 con *faststart*.
- Zonas seguras: nada importante en los 250 px superiores ni en los 350 px inferiores (ahí Meta pone perfil, botón y texto).
- Entregar también una versión **sin tarjetas finales** por si se usa en historias con sticker de seguir.

## 7. Lo que no va

- Filtros de belleza que cambien forma de cara u ojos.
- Música con letra o canciones de tendencia de Instagram (licencia no válida en anuncios).
- Frases sobre crecimiento, caída, folículo, keratina o porcentajes. TRRIBÚ no hace esas afirmaciones.
- Mostrar producto. Es prelanzamiento.
