# Florisuga Mechanica: prompt de relevo (continuar y mejorar)

Fecha: 2026-12-08 · Escrito por Claude Opus 5.5.

El proyecto empezó con un brief que pedía construir, en un solo `index.html` con Three.js, un estudio anatómico interactivo de un colibrí mecánico en el que cada mecanismo del animal real funciona como una máquina; esta carpeta contiene la tercera construcción, hecha desde cero a partir de ese brief.

Lee completos el código y los documentos de esta carpeta antes de cambiar nada. Todo lo que necesitas está aquí; no hay nada fuera de la carpeta.

---

## 0. Propósito

Florisuga Mechanica es una pieza de exhibición interactiva: un colibrí nuquiblanco (*Florisuga mellivora*, macho adulto) reconstruido como un instrumento científico de porcelana, titanio, oro rosa, latón y vidrio, en el que el color de las plumas sale de interferencia en película delgada, la lengua bombea néctar 15 veces por segundo y el ala se despliega y bate a 28 Hz para despegar de la percha. Se abre en el navegador, sin instalar nada, y tiene cinco modos (Museo, Anatomía, Despiece, Vuelo, Iridiscencia), un árbol de piezas para ver cada componente por separado, fondos de color y música. Es para la persona que la encargó y para quien la vea en su sitio público: tiene que ser bonita en cualquier grabación de cinco segundos y, a la vez, fiel a cómo funciona un colibrí de verdad. El brief también la plantea como una comparación entre agentes de programación, juzgada por su lista de aceptación, por cómo se ve y por la fidelidad de los mecanismos.

## 1. Dónde está cada pieza

Todas las rutas son relativas a esta carpeta. No es un repositorio git (no hay `.git`), aunque `.gitignore` está preparado por si se crea uno.

| Ruta | Qué es |
|---|---|
| `LEEME.md` | Portada de la carpeta en español: qué trae el brief v3 y cómo se arrancó la construcción («Lee BRIEF.md y constrúyelo»). |
| `BRIEF.md` | **Fuente de verdad**, en inglés. Especificación completa (sección 2), lista de aceptación A1–H3 (sección 3), hitos M0–M7 (sección 4), las 27 capturas de evidencia (sección 5) y el protocolo de trabajo. Incluye lo que midieron las dos construcciones anteriores. |
| `BRIEF_ES.md` | Traducción línea por línea de `BRIEF.md`, para leer en español. Si cambias uno, cambia el otro. |
| `refs/` | 10 imágenes de referencia: `proportion_sheet.png` y `wing_sheet.png` (verdad numérica), `photo_jacobin_hover.png`, `photo_violetear_plumage.png`, `takeoff_1.png`…`takeoff_6.png`. |
| `musica_elegida/` | Las 6 pistas originales en WAV (unos 204 MB): una por modo y una de reserva. Fuera de git. |
| `audio/` | Las 5 pistas convertidas a MP3 160 kbps (`museum`, `anatomy`, `exploded`, `flight`, `iridescence`). Es lo único que `index.html` carga además de sí mismo. |
| `index.html` | **El entregable**: un archivo autocontenido (unos 309 KB) con CSS y un único `<script type="module">`. Three.js 0.187.0 por import map desde jsDelivr. Lo genera `build.mjs`; no lo edites a mano. |
| `build.mjs` | `node build.mjs` concatena `src/NN_*.js` en orden alfabético dentro de `src/shell.html` (marcador `/*__SCRIPT__*/`) y escribe `index.html`. Hoy produce 19 módulos y el resultado es idéntico byte a byte al `index.html` entregado (comprobado el 2026-12-08). |
| `src/shell.html` | HTML, CSS del HUD, pantalla de carga, aviso sin WebGL 2, favicon SVG en data URI e import map. |
| `src/01_util.js` | Imports de Three.js, utilidades, ruido determinista, lectura de **todos** los parámetros de URL (`PARAMS`) y el estado compartido `S`. |
| `src/02_anatomy.js` | La única definición paramétrica: perfil del cuerpo por estación `s`, cabeza, proporciones en BU. Marco del ave = espacio bind = pose posada (+x pico, +y arriba, +z derecha). |
| `src/03_render.js` | Renderer WebGL2, sala de estudio redonda, fondos, luces, cadena de post (GTAO, bloom solo del corazón, tone mapping, FXAA). |
| `src/04_materials.js` | Materiales en caché por tipo y variante; el material fotónico de película delgada (color solo por grosor y ángulo, emisivo 0). |
| `src/05_registry.js` | El árbol de piezas: 10 sistemas, 7 grupos, 96 hojas, cada una con nombre anatómico, mecánico, función, clase de propósito y dirección de despiece. |
| `src/06_skeleton.js` | Huesos (bind y pose), `obj.matrix = pose · bind⁻¹`, lado izquierdo por espejo conjugado, trenes de engranajes (`GEAR_TRAINS`). |
| `src/07_wing.js` | Planta del ala, plegado por ángulos reales, cinemática del aleteo de la sección 2.9 del brief. |
| `src/08_body.js` | Cáscara portadora y 6 336 placas de contorno instanciadas; placas del cuello de dos huesos. Las bandas de profundidad están en la cabecera. |
| `src/09_head.js` | Pico, ojos de lentes apiladas, cráneo, bomba de néctar, etiquetas en canvas. |
| `src/10_wings.js` | Plumas de vuelo, coberteras y cola; instanciado con muestras de exposición. |
| `src/11_organs.js` | Motor de vuelo, esqueleto, corazón, sacos aéreos, capa eréctil, buche, patas, cables de cola. |
| `src/12_scenery.js` | Base, percha, flor mecánica y colocación del ave. |
| `src/13_sim.js` | Un solo reloj, comandos con sello de tiempo y comportamiento en forma cerrada (sin `Math.random`). |
| `src/14_pose.js` | Parámetros → huesos → piezas (`computeP` → `applyPose`); número de muestras del ala (24, o 16 con el regulador en nivel 3). |
| `src/15_view.js` | Cámara y presets, selección y velo, despiece, puertas de silueta, cobertura y calibración. |
| `src/16_hud.js` | HUD, modos, lista de piezas, tarjeta, etiquetas, música (`HTMLAudioElement` con fundido por `volume`), botón «⌂ museo». |
| `src/16_i18n.js` | Textos del HUD en español (por defecto) e inglés; botón ES/EN, recordado en `localStorage` (`fm-lang`) y forzable con `?lang=en`. |
| `src/17_selftest.js` | Las 60 aserciones de `?selftest=1` y las medidas en vivo del readout de debug. |
| `src/18_main.js` | Carga, precompilación de shaders, entrada, bucle, regulador de calidad (`stepQuality`), readout de debug, tira de calibración. |
| `PROGRESS.md` | Estado de hitos, arquitectura y contratos de módulos, bandas de profundidad, decisiones, huecos conocidos, ajustes del 2026-12-06. |
| `checks.json` | Un registro por punto de la lista de aceptación (`passing` / `not_started`) con su evidencia. |
| `INFORME.md` | Informe final de la tercera construcción, en español: tabla A1–H3, decisiones, huecos y cómo medir A3. |
| `evidence/01_…27_*.png` | Las 27 capturas de evidencia de la sección 5 del brief, a 1600×900. |
| `evidence/review/` | 49 capturas de revisión numeradas en el orden en que se tomaron, con `INDEX.md` (una línea por captura). |
| `.gitignore` | Deja fuera los WAV, `scratch/`, `node_modules/` y los PNG de `evidence/review/`. |

### Cómo empezar

1. Lee, en este orden: este documento, `BRIEF.md` completo (o `BRIEF_ES.md`), `PROGRESS.md`, `checks.json`, `INFORME.md` y `evidence/review/INDEX.md`. Después lee `src/` entero; los contratos de cada módulo están en su cabecera y en `PROGRESS.md`.
2. Abre el resultado: doble clic en `index.html` (Chrome) o sirve la carpeta con `python -m http.server 4173` y abre `http://localhost:4173`. La primera vez necesita internet para descargar Three.js 0.187.0 de jsDelivr.
3. Teclas: 1–5 modos, P lista de piezas, X oculta la pieza seleccionada, A muestra todo, B cambia el fondo, M música, F cámara que sigue al ala en Vuelo, H oculta el HUD, Espacio pausa, punto avanza 1 ms, Esc deselecciona, Inicio vuelve a Museo.
4. Prueba: abre `index.html?selftest=1&debug=1` y espera a que la consola escriba `SELFTEST {"passed":60,"failed":0,...}`. Con `?tree=1` escribe el árbol; con `?debug=1` aparece el readout (fps, draw calls, triángulos, proporciones, cobertura, música, id de build).
5. Antes de cambiar código, carga la página una vez y confirma que el id de build del readout es el mismo que obtienes tras `node build.mjs` sin cambios.

## 2. Ya acordado con la persona (no lo reabras)

- **`BRIEF.md` manda.** Donde este documento o `PROGRESS.md` digan otra cosa, la excepción está escrita aquí abajo.
- **Postura:** la del brief. Cuerpo a 28° posado y 45° en vuelo estacionario, medidos como define la sección 2.5.
- **Interfaz en español por defecto**, con botón ES/EN. Esto contradice al brief (que pide la interfaz en inglés) y es a propósito. El árbol de piezas, los nombres de fase, el readout de debug, las líneas de consola y las etiquetas grabadas en la escena siguen en inglés, porque el autotest y el readout las leen.
- **Botón «⌂ museo»** (y tecla Inicio): vuelve a Museo con la cámara inicial, sin selección, sin piezas ocultas y sin despiece.
- **Música sin reproducción automática:** suena solo al pulsar el botón de sonido o M. El botón es visible («♪ activar música») y parpadea suave hasta el primer uso, y hay un aviso al abrir.
- **Regulador de calidad con mínimo de pixel ratio 1** (desde el 2026-12-06). El brief permite bajar a 0.75, pero a 0.75 la pieza se veía borrosa en la pantalla de la persona. Orden actual en `src/18_main.js`: AO fuera → pixel ratio 1.5 → vidrio simple y muestras del ala de 24 a 16 → pixel ratio 1. No vuelvas a añadir 0.75.
- **Las pistas por modo** son las de la tabla 2.17 del brief; la de reserva no se usa salvo que la persona lo pida.
- **Comunicación en español** con la persona (preguntas, notas, informe). Código y comentarios en inglés.

## 3. Decisiones que siguen siendo de la persona

- **Qué hacer si la GPU integrada no llega a los fps de A3.** El brief prohíbe bajar la calidad para perseguir el número y el mínimo de pixel ratio 1 ya está fijado; cualquier recorte visible (menos placas, sin AO en macro, menos muestras del ala por defecto) se le propone a la persona con las medidas delante, no se decide solo.
- **Cambiar alguna pista de música** o usar la de reserva. Nadie ha escuchado las pistas junto a la pieza.
- **Traducir más cosas al español** (nombres del árbol, tarjeta, etiquetas grabadas). Hoy no se hace porque el autotest y el readout dependen del inglés.
- **Cualquier desviación del brief** o función nueva que el brief no pida.
- **Publicar** la pieza o la carpeta, y dónde.

## 4. Línea base: qué funciona hoy

Lo que dice la construcción (en `INFORME.md`, `PROGRESS.md` y `checks.json`, con capturas en `evidence/`), medido en Chrome headless con WebGL por software (SwiftShader) a 1600×900:

- **Lista de aceptación:** 35 de 36 puntos en `passing`. Solo A3 (fps en la GPU de referencia) está en `not_started`.
- **Autotest:** 60 aserciones, 0 fallos.
- **Cobertura de plumas (B3):** máximo 0.41 % sin cubrir en las 18 vistas (límite 0.5 %); la peor es el cuello girado 60° visto de frente (0.40–0.43 % según la pasada). Tabla completa en `PROGRESS.md`.
- **Draw calls (A4):** 203–283 por cuadro según el modo, contando todas las pasadas (límite 300). 121 programas de shader, todos antes del primer cuadro, ninguno nuevo después.
- **Geometría:** 6 336 placas de contorno, 96 hojas en el árbol, 23 grupos de plumaje.
- **Responsivo (A5):** sin desbordamiento a 390×844 y H oculta todo el HUD.

Lo que verifiqué yo el 2026-12-08 sobre el `index.html` de la carpeta (Chrome headless con SwiftShader a 1600×900; como la red del entorno no alcanzaba jsDelivr, serví Three.js 0.187.0 instalado de npm interceptando esas URLs, sin tocar el archivo):

- `node build.mjs` reproduce `index.html` idéntico byte a byte. Id de build: `237f367`.
- `READY {"three":"0.187.0","drawCalls":185,"triangles":725228,"instances":7196}` al cargar.
- `TREE`: 10 sistemas, 7 grupos, 96 hojas.
- `SELFTEST {"passed":60,"failed":0,"failures":[]}`.
- Readout en Museo: proporciones pico 0.340 BU, ala 1.300 BU (mano 0.86), L/cuerda 2.76, hoja plegada 0.091 R, cabeza/tronco 0.689, ojo/cabeza 0.217; cobertura 0.14 % en las 4 vistas que mide el readout; `sound off` al cargar y ninguna petición de audio.
- La interfaz carga en español, con el botón «⌂ museo», «♪ activar música» y EN.
- Consola: sin errores. Solo los avisos del controlador de SwiftShader `GPU stall due to ReadPixels` (hasta 4, luego Chrome los silencia), ya documentados como del navegador por software.
- **Hallazgo nuevo:** en Vuelo a tiempo real (`?debug=1&mode=flight&timescale=1`, fase de alimentación) el readout marcó 219 draw calls, **1 989 422 triángulos** y 24 676 instancias, con 24 muestras del ala. El brief pone 1.5 millones de triángulos como límite en Museo; no medí Museo durante una de sus salidas, que usa las mismas muestras.

**Cuadros por segundo: sin medir.** Ningún fps de esta carpeta es una medida: el entorno de construcción y el mío solo tienen render por software (unos 10 fps, que no significan nada). La GPU de referencia es una GPU integrada Intel en una laptop. La persona anotó que una construcción anterior (la v2) dio 23.4 fps en su equipo; ese dato no está registrado en la carpeta y no lo he verificado. El brief recoge lo que midieron las dos construcciones anteriores en una GPU integrada Intel (sección 2.3).

## 5. Trabajo abierto, por prioridad

1. **Medir A3 en la GPU de referencia** (una laptop con GPU integrada Intel), en una ventana de Chrome visible con vsync apagado si se puede, con `?debug=1`, anotando `fps`, `quality` y `pr`:
   - Museo a 1920×1080 (objetivo ≥55 fps a calidad completa).
   - `cam=macro-plumage`, `cam=macro-bill` y `cam=macro-wing` (≥30 fps con el regulador asentado).
   - `?mode=anatomy&select=heart` (≥45 fps).
   Si no llega, mide qué cuesta cada pasada (AO, transmisión, placas iridiscentes, muestras del ala, velo) y lleva las opciones a la persona (sección 3). Escribe los números en `PROGRESS.md` y `checks.json`.
2. **Triángulos durante el vuelo:** casi 2 millones con 24 muestras del ala. Comprueba la cifra en Museo durante una salida y, si pasa de 1.5 millones, redúcela sin que se note (por ejemplo, menos triángulos por muestra del ala, o placas fuera de las muestras) y vuelve a medir.
3. **Volver a capturar la evidencia.** Las 27 capturas de `evidence/` y las de `evidence/review/` son anteriores a los ajustes del 2026-12-06 (interfaz en español, botón museo, botón de música, regulador): por fechas de archivo, `index.html` es unas 7.5 h posterior a la última captura. Repite las 27 en una sola pasada desde el archivo final, como pide el brief.
4. **Poner al día los documentos**, que tienen restos de antes del 2026-12-06: `PROGRESS.md` todavía describe el regulador bajando a 0.75 en su sección «Regulador de calidad» (corregido más abajo, en «Ajustes»), y habla de 18 módulos y unos 282 KB; hoy son 19 módulos (se añadió `16_i18n.js`) y unos 309 KB. `INFORME.md` dice 285 KB.
5. **Confirmar A1 con GPU real:** que los avisos `GPU stall due to ReadPixels` no aparecen fuera de SwiftShader, en los 5 modos y con sonido.
6. **Ganar margen de cobertura** en el cuello girado 60° visto de frente (0.41 % contra un límite de 0.5 %).
7. **Hacer más visible la `spreader-plate`** de la cola, que en la vista 3/4 queda casi de canto.

## 6. Lo que ya se probó y qué pasó

Las lecciones de la primera y la segunda construcción están escritas dentro de `BRIEF.md` (notas «In the first build» / «In the second build»): léelas como medidas. Lo que aprendió esta tercera construcción, según `PROGRESS.md`, `INFORME.md` y `evidence/review/INDEX.md`:

- **Huecos en el cuello girado.** Placas de un solo hueso dejaban carcasa a la vista (review/001–006). Funcionó: cada placa nace en su hueso y apunta a su punta deformada por el hueso siguiente, placas del cuello más largas y una segunda capa más profunda entre s 0.27 y 0.42. **No funcionó:** placas curvadas en el cuello (abrían huecos al girar); allí son planas y en el resto del cuerpo curvadas (camber 0.07).
- **Fondo negro detrás del ave** en algunas vistas con un fondo plano abierto (review/004). Se cambió por una sala redonda, así el color está detrás en las 18 vistas.
- **Draw calls por encima del límite:** el despiece llegó a 817 y la anatomía con selección a 488. Bajaron a 283 con tres cambios: velo en una sola pasada con stencil (sin prepasada de profundidad), máscara del bloom por profundidad (antes se redibujaba la escena en negro) y AO solo con el plumaje cerrado. GTAO y la máscara ya no rehacen el mapa de sombras. Lección: cuenta los draw calls de todas las pasadas del cuadro.
- **Shaders compilados tarde:** 42 programas (velo, sombras, máscara del bloom) se compilaban al seleccionar o abrir el despiece. Se precompilan contra su render target en `precompile()`. Cuenta programas con un gancho en `linkProgram` después del primer cuadro.
- **Vista vacía tras el autotest o el readout de debug:** las medidas fuera de pantalla movían la cámara y su estado de seguimiento (review/009, 011, 036). Ahora restauran ambos exactamente. Toda puerta o prueba fuera de pantalla debe hacerlo.
- **El readout mostraba los draw calls de las vistas de prueba** en vez de los del propio cuadro; corregido.
- **Capturas de hojas sueltas a 640×360** salieron demasiado pequeñas para revisar (review/038); se repitieron a 1280×720.
- **Una pasada de evidencia completa se descartó** (review/041–044) porque se hizo antes de las últimas correcciones; la definitiva es review/045–049.
- **Pixel ratio 0.75** como último paso del regulador: se veía borroso en la pantalla de la persona; se quitó (mínimo 1).
- **Las capturas 8 y 9** salieron bien con los `t` exactos del brief (0.005 y 0.0622); no hizo falta moverlos.

## 7. Método: cómo verificar

- **Compila** con `node build.mjs` tras cada cambio en `src/`; nunca edites `index.html` a mano.
- **Sirve** la carpeta (`python -m http.server 4173`) y prueba también abriendo el archivo desde disco: A1 y la música (G9) se comprueban de las dos formas.
- **Autotest:** `?selftest=1` debe dar `"failed":0`. Si una aserción falla, arregla la causa; no la borres ni la aflojes. Las aserciones miden geometría, huesos y píxeles, nunca una bandera.
- **Puertas visuales:** `?silhouette=1` (silueta a 200 px), `?coverage=1` con las 18 vistas de la sección 2.6 (lado, otro lado, frente, espalda, arriba, abajo × calm, alarm con `look=60`, vuelo `t=1.0`), `?calib=1` (tira de calibración y tabla medida en consola), `?tree=1`, `?debug=1`. Hay dos parámetros internos sin documentar en el brief, `covdbg` y `covdbg2`, que pintan cada hoja de un color en la puerta de cobertura.
- **Capturas:** Chrome headless con `--use-angle=swiftshader --enable-unsafe-swiftshader` sirve para capturas, no para fps. Si el entorno no alcanza jsDelivr, instala `three@0.187.0` de npm y sirve esos archivos interceptando las URLs del CDN en el navegador de pruebas; el archivo entregado conserva las URLs del CDN. Pausa la simulación antes de encuadrar un primer plano.
- **Mira cada captura** buscando los fallos que los tests no ven (lista en el protocolo de trabajo del brief) y visita cada hoja del árbol sola y en su sitio antes de dar un hito por terminado.
- **Guarda toda captura que mires** en `evidence/review/`, siguiendo la numeración (la próxima es `050_…`), con una línea en `INDEX.md`.
- **Los fps** solo valen medidos en la GPU de referencia, en ventana visible, con vsync apagado; di siempre en qué GPU (de forma genérica) y a qué nivel del regulador.
- **Registra** cada cambio de estado en `checks.json` y cada decisión en `PROGRESS.md`. Mantén las herramientas de prueba en `scratch/` (ignorada) y bórralas al entregar.

## 8. Qué entregar

- `index.html` regenerado con `node build.mjs`, junto con `src/` y `build.mjs` al día. Sin librerías nuevas; Three.js 0.187.0 fijado por import map.
- `checks.json` con A3 medido (o explicado) y cualquier punto que cambie.
- `PROGRESS.md` e `INFORME.md` al día: números medidos, decisiones nuevas, huecos que queden, y sin las cifras viejas del punto 4 de la sección 5.
- Las 27 capturas de `evidence/` repetidas en una sola pasada desde el archivo final, y las capturas de revisión nuevas en `evidence/review/` con su índice.
- Un informe final en español para alguien que no vio el trabajo: primero el resultado, luego la tabla A1–H3 con pasa / falla / sin verificar y su evidencia, los fps medidos con el nivel del regulador y la GPU descrita de forma genérica, decisiones, desviaciones y huecos.
- Nada de esto puede contener rutas absolutas del equipo de la persona, datos personales ni claves.
