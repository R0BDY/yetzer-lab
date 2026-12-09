# PAC-PLANETS: prompt de relevo (continuar y mejorar)

**Fecha:** 8 de diciembre de 2026.

**Modelo que lo construyó:** el juego base, versión 1.0.0, llegó a esta carpeta ya construido y nada en la carpeta dice con qué modelo se hizo. La etapa que recoge este documento (integrarlo en un sitio web, corregirlo para teléfonos, medirlo y escribir este relevo) la hizo Claude Fable 5.2, de Anthropic.

Este proyecto empezó cuando traje un juego ya terminado, PAC-PLANETS 1.0.0, y pedí una sola cosa: integrarlo, listo para jugar, en la sección de juegos de mi sitio web estático.

## 0. Propósito

PAC-PLANETS es un juego de arcade en 3D para navegador. Un laberinto envuelve seis planetas pequeños y esféricos; quien juega lo recorre comiendo bolitas, esquiva o aturde a los enemigos con hasta ocho poderes y, cuando lleva el 80 % de las bolitas, sale por un portal o se queda a cumplir tres misiones que valen estrellas. No usa archivos de arte ni de audio: formas, texturas, sonidos y música se generan por código. Está hecho para quien visita mi sitio web y quiere jugar un rato sin instalar nada ni crear una cuenta, con teclado en una computadora o con el dedo en un teléfono, dentro de una página del sitio o en una pestaña aparte. Tu encargo es continuarlo y mejorarlo sin romper lo que hoy funciona ni lo que la página que lo muestra espera de él.

## 1. Dónde está cada pieza

Todas las rutas son relativas a esta carpeta.

| Ruta | Para qué sirve |
| --- | --- |
| `README.md` | Descripción del juego, controles, arquitectura, decisiones técnicas y lista de comprobaciones. Está en inglés, con un inicio rápido en español. |
| `PAC-PLANETS-standalone.html` | El juego completo en un solo archivo. Es la copia que se publica. |
| `dist-single/index.html` | Lo que escribe `npm run build:single`. Hoy es idéntico, byte a byte, al archivo anterior. |
| `index.html` | Página de entrada para desarrollo: el lienzo `#game`, el contenedor `#ui` y la carga de `src/main.ts`. |
| `package.json`, `package-lock.json` | Dependencias y comandos (`dev`, `build`, `build:single`, `preview`, `typecheck`, `test`, `test:browser`). |
| `tsconfig.json`, `vite.config.ts` | Configuración de TypeScript y de Vite. El modo `single` de Vite es el que produce el archivo único. |
| `src/main.ts` | Arranque. Deja el motor del juego en `window.__pac`. |
| `src/core/` | `GameEngine.ts` (dibujo, bucle de paso fijo, pausa, bajada automática de calidad gráfica), `Input.ts` (teclado, mando y táctil), `math.ts`, `types.ts`. |
| `src/world/` | Generación del laberinto esférico, navegación, mecánica y aspecto de cada planeta. |
| `src/entities/` | Jugador, enemigos y sus modelos. |
| `src/systems/` | Partida, cámara, poderes, objetos, choques, eventos especiales, progreso guardado (`ProgressionSystem.ts`), sonido y partículas. |
| `src/ui/UIManager.ts` | Menús, indicadores en pantalla, avisos y controles táctiles. |
| `src/style.css` | Todos los estilos. Las reglas para pantallas pequeñas están al final. |
| `tests/headless.test.ts`, `tests/harness.ts` | Pruebas por simulación, sin navegador (`npm test`). |
| `tests/browser.mjs` | Prueba en un navegador real, con capturas (`npm run test:browser`). Necesita Playwright, que no está instalado. Nunca se ejecutó en esta etapa. |
| `node_modules/` | Dependencias ya instaladas. Se regenera con `npm ci`. |
| `.gitignore` | Deja fuera `node_modules`, `dist`, `dist-single`, `tests/shots` y `*.log`. |
| `pac-planets-relevo-v1.md` | Este documento. |

El código de `src/` suma 9788 líneas de TypeScript y 1632 de CSS.

**No está en esta carpeta:**

- Historial de versiones. La carpeta no es un repositorio de git.
- El sitio web que muestra el juego.
- El banco de medición de tamaños de teléfono que se usó en esta etapa. La sección 7 explica cómo rehacerlo.
- Un archivo con los avisos de licencia de las bibliotecas de terceros.
- El encargo original con el que se construyó el juego.

### Cómo se usa el juego fuera de esta carpeta

No puedes ver el sitio, pero lo que cambies aquí llega allá. Esto es lo que la página que muestra el juego espera de él:

- **Un solo archivo.** La página carga una copia de `PAC-PLANETS-standalone.html` dentro de un marco (`<iframe>`) servido desde el mismo sitio. También ofrece abrir ese archivo en una pestaña aparte.
- **Sin red.** El 8 de diciembre se buscó dentro del archivo. No hay direcciones externas: solo aparecen dos identificadores de espacio de nombres de XML, que no se descargan. Tampoco hay llamadas a `XMLHttpRequest`, `WebSocket`, `sendBeacon` ni `EventSource`. Hay una sola llamada a `fetch`: la que Vite añade para precargar módulos enlazados, y el archivo no trae ningún enlace de ese tipo. En `src/` no hay ninguna llamada de red. Esta comprobación fue por búsqueda en los archivos, no vigilando el tráfico con el juego en marcha.
- **El marco es la pantalla del juego.** Las reglas `@media` de `src/style.css` se evalúan contra el tamaño del marco, no contra el del teléfono.
- **Tamaños del marco**, medidos el 14 de noviembre de 2026 con tamaños de teléfono emulados: 346×714 px en un teléfono vertical de 375×812; 755×278 px en uno apaisado de 812×375; 755×238 px en uno apaisado de 812×320 (el sitio no deja que el marco baje de unos 240 px de alto); hasta unos 1040×720 px en escritorio. En pestaña aparte ocupa toda la ventana.
- **Pausa.** La página llama a `window.__pac.pause()` cuando el marco pierde el foco. `src/main.ts` presenta `__pac` como una ayuda para depurar, pero el sitio depende de él. Si lo renombras o lo quitas, la pausa del sitio deja de funcionar sin mostrar ningún error. `pause()` no hace nada si no hay una partida en curso.
- **Carga.** El juego no tiene pantalla de carga. El sitio muestra su propio aviso mientras el marco termina de cargar.
- **Una sola copia a la vez.** Si quien juega abre la pestaña aparte, el sitio cierra la copia incrustada. Lo hace porque dos copias abiertas se pisan el progreso (sección 5).
- **Guardado.** El progreso vive en el navegador de quien juega, en `localStorage`, con la clave `pac-planets-save-v1`. Quien ya jugó en el sitio tiene su progreso bajo esa clave.
- **Teclado.** Mientras se juega con las flechas, la página del sitio no se desplaza (medido el 14 de noviembre).
- **Licencias.** Junto a la copia publicada hay un archivo de avisos de terceros para three.js 0.187.0 y Vite 8.3.8. Ese archivo no está en esta carpeta, y el archivo del juego no contiene ningún aviso de licencia (sección 5).

### Cómo empezar

1. **Lee antes de escribir.** Primero `README.md` completo. Después `src/main.ts`, `src/core/GameEngine.ts`, `src/ui/UIManager.ts`, el final de `src/style.css` (desde `@media (max-width: 640px)`) y `tests/headless.test.ts` con `tests/harness.ts`.
2. **Haz una copia de respaldo.** La carpeta no tiene historial de versiones. Antes de editar un archivo, guarda una copia de `src/`, `tests/` y `PAC-PLANETS-standalone.html`, o pídeme permiso para iniciar git aquí (sección 3).
3. **Comprueba que partes de lo mismo que este documento:**

   ```bash
   npm ci                 # solo si falta node_modules/
   npm run typecheck      # debe terminar sin errores
   npm test               # debe terminar con «✔ all headless checks passed»
   ```

   La huella SHA-256 de `PAC-PLANETS-standalone.html` debe ser `9abc3e404662227e407e8401e16c24911661852b506c85900fb21bd32bf50c13`. Si no coincide, alguien cambió el archivo después de este documento: averigua qué cambió antes de seguir.
4. **Abre el juego.** Sirve esta carpeta con un servidor de archivos local y abre `PAC-PLANETS-standalone.html`. En esta etapa se hizo con `python -m http.server 8160 --bind 127.0.0.1` desde esta carpeta, y la dirección fue `http://127.0.0.1:8160/PAC-PLANETS-standalone.html`. El README dice que también se abre con doble clic; eso no se comprobó en esta etapa.
5. **Juega el primer planeta.** Según el README: flechas o `W A S D` para moverte, `Espacio` para el impulso, `E` y `Q` para los poderes, la tecla `C` para cambiar de cámara, `Esc` o `P` para pausar, `R` para reiniciar. En esta etapa solo se comprobaron las flechas y `Esc`. En la consola del navegador, `window.__pac` da acceso al motor.
6. **Para trabajar en el código:** `npm run dev` (según el README queda en el puerto 5173; no se comprobó en esta etapa). Para generar el archivo único: `npm run build:single`, que escribe `dist-single/index.html`; después copia ese archivo sobre `PAC-PLANETS-standalone.html`.

## 2. Ya acordado conmigo (no lo reabras)

- **Formato.** El juego se entrega como un solo archivo HTML que funciona sin servidor propio y sin pedir nada a la red. Mi sitio es estático: no hay servidor donde ejecutar nada.
- **Dónde se juega.** Incrustado en un marco dentro de la sección de juegos de mi sitio, con la opción de abrirlo en una pestaña aparte.
- **Las dos correcciones para teléfonos de esta etapa.** Las aprobé y están publicadas (detalle en la sección 6). No las deshagas ni las simplifiques sin volver a medir con el método de la sección 7.
- **Lo publicado sale de aquí.** La copia publicada es `PAC-PLANETS-standalone.html`, generada con `npm run build:single`. No se edita a mano.
- **Publicar lo decido yo, cada vez.** Nada se sube ni se cambia en público sin mi «sí» explícito para ese cambio. Un permiso anterior no vale para el siguiente.
- **Primero me enseñas, luego corriges.** Se avanza por partes: me muestras qué encontraste y qué propones, y corriges cuando digo que sí.

## 3. Decisiones que siguen siendo mías

- **Nombre e identidad del juego.** Los planetas esféricos, las seis mecánicas, los ocho poderes, los eventos especiales y la progresión son propios de este juego. Pero también toma rasgos de un juego de arcade clásico que no es mío: parte del nombre, la palabra «ghosts» para los enemigos, las «power pellets», el icono de disco amarillo con una cuña recortada (en la pestaña del navegador y en el marcador de vidas) y la cadena de puntos 200, 400, 800, 1600. El propio `README.md` lo describe como «Pac-Man's chase loop» sobre mundos «Mario-Galaxy-style». Si se renombra, si se rediseña el personaje y qué se cambia de esos rasgos lo decido yo. Mientras no lo decida, hay una regla: no añadas nada que lo acerque más a ese juego ni a ningún otro que ya exista (personajes, laberintos, sonidos, música, tipografía, imágenes). Toda mejora va hacia una identidad propia.
- **Cuándo se publica y qué versión sustituye a la publicada.**
- **La clave y el formato del guardado.** Cambiar `pac-planets-save-v1` o la forma de los datos borra o invalida el progreso de quien ya jugó.
- **El idioma de la interfaz.** Hoy todo el texto del juego está en inglés (`index.html` declara `lang="en"` y los textos están en `src/ui/UIManager.ts`). Si se traduce y cómo se elige el idioma lo decido yo.
- **Todo lo que salga del archivo único.** Dependencias nuevas, peticiones a la red, analítica, tablas de puntuación en línea, anuncios, archivos de arte o de audio. Hoy no hay nada de eso.
- **Las reglas que nota quien juega.** Dificultad, puntuación, duración de las partidas, planetas, poderes y enemigos nuevos. Propónmelo antes de hacerlo.
- **Iniciar git en esta carpeta** y dónde se guardaría ese historial.
- **La licencia del juego y el texto de créditos.**
- **Qué hacer con los restos visuales que se dejaron** en marcos angostos y bajos (sección 5, punto 9): arreglarlos o aceptarlos.

## 4. Línea base: qué funciona hoy

Cada dato lleva su origen. **Medido**: se ejecutó y se anotó el resultado, con su fecha. **Leído en el código**: se comprobó leyendo los archivos, sin ejecutarlo. **Según el README**: lo afirma `README.md` y no se comprobó en esta etapa.

### Resumen

| Qué | Estado | De dónde sale |
| --- | --- | --- |
| Tipos de TypeScript | Pasa | Medido el 8 de diciembre con `npm run typecheck` |
| Pruebas por simulación | Pasan todas | Medido el 8 de diciembre con `npm test` |
| El archivo jugable corresponde al código | Sí | Medido: misma huella que `dist-single/index.html` (8 de diciembre) y reconstrucción idéntica (14 de noviembre) |
| Arranca en el navegador | Sí | Medido el 8 de diciembre, servido en local, menú y primer planeta |
| Se juega con teclado | Sí, primer planeta | Medido el 14 de noviembre dentro del sitio |
| Controles táctiles en marcos de tamaño de teléfono | 0 fallos en 28 casos | Medido el 14 de noviembre con tamaños emulados, sin un dedo real |
| Paneles Settings y How to play en pantallas angostas | Sin desborde ni controles cortados | Medido el 14 de noviembre |
| Cuadros por segundo | Sin línea base válida | Ver «Cuadros por segundo» |
| Teléfono real, sonido, mando, otros navegadores, `npm run test:browser` | Sin comprobar | Ver «Lo que no se midió» |

### Pruebas por simulación (medido el 8 de diciembre de 2026)

`npm run typecheck` terminó sin errores. `npm test` terminó bien en unos 6 segundos con la línea «✔ all headless checks passed» y no modificó ningún archivo de la carpeta.

| Planeta | Nodos | Pasajes | Mecánica (como la imprime la prueba) | Partida del bot | Puntos | Estrellas |
| --- | --- | --- | --- | --- | --- | --- |
| Neon Genesis | 216 | 293 | `lanes=8` | 58 s | 14120 | 2 |
| Jungle Ruins | 216 | 292 | `secret=6` | 59 s | 14760 | 1 |
| Frozen Orbit | 294 | 402 | `ice=65` | 82 s | 24950 | 3 |
| Inferno Core | 294 | 402 | `lava=38` | 81 s | 18020 | 2 |
| Quantum Void | 294 | 405 | `portals=4` | 82 s | 18620 | 2 |
| The Machine | 384 | 534 | `rotors=12` | 110 s | 28780 | 2 |

Qué más comprueba esa ejecución:

- **Laberintos.** Los seis planetas más 40 semillas de cada uno: 246 laberintos. En cada laberinto, 20 estados al azar de sus partes móviles siguen conectados (los números 40 y 20 están leídos en `tests/headless.test.ts`).
- **Navegación.** Un recorrido cubre todos los nodos de cada planeta (216 de 216, 294 de 294, 384 de 384), con un paso máximo de 0.072.
- **Cámara.** 18000 cuadros pasando por polos y costuras, 0 volteos.
- **Partidas completas.** Un bot termina los seis planetas. Los tiempos de la tabla son tiempo de juego simulado. El bot es invulnerable y usa el mismo camino de entrada que una persona, así que esto prueba que cada planeta se puede terminar y que nada se atasca; no prueba que la dificultad sea justa. En todas las partidas aparecieron los siete estados de los enemigos, el peor rato quieto de un enemigo fue de 0.5 a 0.8 s y la coincidencia entre la dirección pedida y el movimiento en pantalla fue de 0.991 a 0.994.
- **Portal y misiones.** El portal se abre al 80 % de las bolitas (leído en `src/world/biomes.ts`: `quota: 0.8` en los seis planetas). Cada planeta tiene tres misiones y cada misión cumplida vale una estrella: la salida de la prueba muestra tres marcas de misión por planeta y tantas estrellas como misiones cumplidas.
- **Perder.** Con el jugador quieto, la partida termina a los 78 s y 5 muertes en Casual, a los 38 s y 3 muertes en Arcade, y a los 20 s y 2 muertes en Expert.
- **Progreso.** Después del primer planeta: 2 planetas abiertos, poderes `dash`, `magnet`, `shield` y `shock`, y 4550 de polvo estelar.
- **Poderes, jefe y eventos.** Las fases de poderes y de eventos especiales pasan. El jefe (Titan Ghost) lanza su ataque especial, queda aturdido, recibe 3 golpes y es derrotado.

### El archivo jugable (medido el 8 de diciembre de 2026)

- `PAC-PLANETS-standalone.html` pesa 810277 bytes (213680 comprimido con gzip).
- Su huella SHA-256 es `9abc3e404662227e407e8401e16c24911661852b506c85900fb21bd32bf50c13`, la misma que la de `dist-single/index.html`.
- Es también la misma que la de la copia guardada en la rama publicada del repositorio del sitio. No se descargó el archivo desde la dirección pública para compararlo.
- Herramientas con las que se construyó y probó: Node 24.18.0, npm 11.16.0, three 0.187.0, Vite 8.3.8, vite-plugin-singlefile 2.3.4, TypeScript 5.9.3 y tsx 4.23.15.
- El 14 de noviembre, reconstruir el código sin cambios dio el mismo archivo byte a byte, dos veces. Cuando solo cambió el CSS, la parte de JavaScript del archivo no cambió.

### Cuadros por segundo (observado el 8 de diciembre de 2026; no vale como línea base)

La medición se hizo con el panel del navegador de pruebas fuera de la vista, y el navegador pudo limitar el ritmo. Tómala como una observación, no como referencia.

- Condiciones: archivo único servido en local; ventana de 1024×768 con escala de píxeles 1.25 (lienzo de 1280×960); una computadora con gráfica integrada y aceleración por hardware activa; un navegador basado en Chromium.
- Menú, con el planeta de muestra girando: 27.3 cuadros por segundo durante 6 s; el peor cuadro tardó 66.7 ms.
- Primer planeta, en juego y sin tocar nada: 25.3 cuadros por segundo durante 12 s; el peor cuadro tardó 116.8 ms. La estimación del propio juego (`window.__pac.fps`) marcaba entre 29 y 30.
- Durante esa medición el juego bajó solo la calidad gráfica de «high» a «medium». El 14 de noviembre, dentro del sitio y en el mismo equipo, llegó a bajarla a «low».
- Cómo decide el juego (leído en `src/core/GameEngine.ts`): si en una ventana de 5 segundos de juego más del 80 % del tiempo se va en cuadros más lentos que 45 por segundo, baja un nivel de calidad, guarda el ajuste y avisa con «Graphics quality lowered to … for a smoother frame rate».

### Tamaños de teléfono (medido el 14 de noviembre de 2026; no se repitió el 8 de diciembre)

El archivo medido tiene la misma huella que el de hoy. Se midió cargando el juego en marcos de cada tamaño y leyendo posiciones en la página, con los controles táctiles forzados. No se usó un teléfono ni un dedo.

- **Matriz de 28 casos** (14 tamaños para los indicadores de juego, 7 tamaños para cada uno de los paneles Settings y How to play; la lista está en la sección 7). La versión 1.0.0 fallaba en 9 de 28. La versión actual falla en 0 de 28.
- **Botones táctiles.** Miden 96, 70 y 70 px. En marcos de hasta 300 px de alto se reducen a 67, 49 y 49 px.
- **Estabilidad de Settings en 12 anchos.** Al cambiar la dificultad (Casual, Arcade, Expert) o al tocar Reset (el botón pasa a «Really erase?»), ningún control salta de línea. Al tocar un interruptor, el panel conserva su posición: 657→657, 424→424, 88→88, 35→35, 392→392. En la versión 1.0.0 volvía arriba: 314→0, 508→0, 392→0.
- **Escritorio.** A 1280×720, 900×600 y 641×700 las medidas son idénticas a las de la versión 1.0.0.
- **Dentro del sitio publicado**, con tamaños de teléfono emulados. Apaisado de 812×320 (marco de 755×238): Pausa y Cámara responden en 5 de 5 puntos, los botones táctiles se ven y responden, el aviso se ve entero. Vertical de 375×812 (marco de 346×714): Settings sin desborde y sin controles cortados, la posición se conserva (218→218), How to play en una sola columna de 272 px.
- **Teclado dentro del sitio.** Las flechas mueven al personaje (en la prueba: 14 bolitas y 1210 puntos), la página no se desplaza (158→158) y `Esc` pausa.

### Lo que no se midió

- Cuadros por segundo con la ventana a la vista, en un equipo modesto y en un teléfono.
- Un teléfono real con un dedo: dirigir deslizando, los botones táctiles, girar la pantalla.
- El sonido y la música. Nadie los ha escuchado en esta etapa y las pruebas no los cubren.
- El mando. El README describe su uso; no se probó.
- Firefox y Safari. Solo se usó un navegador basado en Chromium.
- `npm run test:browser`. Nunca se ejecutó: Playwright no está instalado.
- Los planetas 2 a 6 jugados por una persona. A mano solo se jugó el primero; los demás los jugó el bot.
- `npm run dev`, `npm run build`, `npm run preview` y abrir el archivo con doble clic. En esta etapa se usaron `npm ci`, `npm run typecheck`, `npm test` y `npm run build:single`.

## 5. Trabajo abierto, por prioridad

### Prioridad 1: medir lo que falta, antes de cambiar nada

1. **Cuadros por segundo de verdad.** Mide con la ventana a la vista y en primer plano: el menú, el primer planeta y The Machine (el más grande: 384 nodos), en tamaño de escritorio y en los tamaños de marco de teléfono. Anota las condiciones como en la sección 4. Hecho cuando hay una tabla con esos números y me propones un objetivo para que yo lo decida.
2. **Un teléfono real.** No se ha probado ninguno. Si no puedes tocar un teléfono, prepárame una lista corta y exacta de qué probar y qué mirar (dirigir deslizando, los tres botones táctiles, Pausa y Cámara, girar la pantalla, el sonido después del primer toque, Settings y How to play) y yo te devuelvo lo que vi.
3. **Lo que nunca se probó:** el sonido, el mando, Firefox y Safari. Di qué pudiste probar y qué no.

### Prioridad 2: red de seguridad

4. **Traer el banco de tamaños a esta carpeta.** El que se usó vivía en una carpeta temporal y ya no está. Rehazlo con la receta de la sección 7 y déjalo como prueba repetible dentro de `tests/`. Hecho cuando da 0 fallos en los 28 casos con el archivo actual.
5. **Ejecutar por primera vez `npm run test:browser`.** Requiere instalar Playwright y un Chrome: es una dependencia nueva, así que pídeme permiso antes. Esa prueba usa `window.__pac` y guarda capturas en `tests/shots/`, una carpeta que todavía no existe.
6. **Historial de versiones.** Sin él no hay forma de comparar ni de volver atrás. Decido yo si se inicia (sección 3).

### Prioridad 3: defectos conocidos, con la causa localizada

7. **Dos copias abiertas se pisan el progreso.** Leído en `src/systems/ProgressionSystem.ts`: el guardado se lee una sola vez, al arrancar; `save()` reescribe el bloque completo; nadie escucha el evento `storage`. Se demostró ejecutando la clase real dos veces sobre un mismo almacenamiento simulado: la copia que guarda al final borra lo que ganó la otra. El sitio lo esquiva cerrando la copia incrustada; la causa sigue en el código. Hecho cuando una prueba nueva en `tests/` lo reproduce y luego pasa, sin cambiar la clave ni el formato del guardado.
8. **El juego no se pausa solo al perder el foco.** Leído en `src/core/GameEngine.ts`: solo pausa cuando la página deja de ser visible (`visibilitychange`). En `src/core/Input.ts`, perder el foco solo suelta las teclas. Dentro del sitio lo compensa la página. En pestaña aparte, cambiar de ventana sin ocultar la pestaña dejaría la partida corriendo: esto se deduce del código y no se reprodujo. Hecho cuando se pausa en ese caso y la llamada del sitio a `window.__pac.pause()` sigue funcionando igual.
9. **Restos en marcos angostos y bajos** (hasta 640 px de ancho y unos 240 px de alto; medidos a 625×240 y 526×240). El aviso de ayuda tapa durante unos segundos el cuadro de progreso (`.hud-mid`), y la tercera casilla de poder (`.slots .slot`) queda cortada; esa casilla ya estaba cortada en la versión 1.0.0. Se dejaron así. Qué hacer con ellos lo decido yo (sección 3).
10. **No hay pantalla de carga.** Leído en `PAC-PLANETS-standalone.html`: todo el JavaScript va dentro de `<head>` (de la línea 9 a la 4972) y el `<body>` empieza después, así que el navegador no tiene nada del juego que pintar hasta que ha bajado casi todo el archivo. El efecto en una conexión lenta no se midió dentro del juego; el sitio lo cubre con su propio aviso. Hecho cuando, con la red limitada, se ve algo propio del juego antes de que termine de bajar, y el resultado sigue siendo un solo archivo.

### Prioridad 4: pulido

11. **Barras de desplazamiento.** En la revisión se vieron claras sobre los paneles oscuros. Leído en `src/style.css`: no hay `color-scheme`, `scrollbar-color` ni `::-webkit-scrollbar`.
12. **Avisos de licencia dentro de esta carpeta.** El archivo jugable no contiene ninguno: el 8 de diciembre se buscaron en él las palabras «license» y «copyright» y no aparecen. Los textos originales están en `node_modules/three/LICENSE` y `node_modules/vite/LICENSE.md`. Hecho cuando la carpeta trae un archivo de avisos que pueda acompañar a `PAC-PLANETS-standalone.html` donde se copie.
13. **Decir en el código que `window.__pac.pause()` es un contrato.** Hoy el comentario de `src/main.ts` lo presenta solo como ayuda para depurar y pruebas, y `README.md` no lo menciona.

### Prioridad 5: depende de decisiones mías

14. **Identidad propia** (sección 3): nombre, personaje, vocabulario, icono y cadena de puntos.
15. **Interfaz en español** (sección 3).

## 6. Lo que ya se probó y qué pasó

### Lo que funcionó

**Problema 1: en marcos apaisados y bajos no se podía pausar.** En marcos de 238 a 240 px de alto, la caja de los botones táctiles (`.tbtns`, de 190×190 px) llegaba hasta los botones Pausa y Cámara y se quedaba con sus toques: respondían en 2 de 5 puntos. Además, el aviso de ayuda (`.toast`), que con controles táctiles sube 206 px, quedaba en parte por encima del borde superior. Arreglo, al final de `src/style.css`: hasta 330 px de alto el aviso vuelve a bajar (`@media (max-height: 330px)`), y hasta 300 px de alto la caja de botones se reduce al 70 % desde su esquina inferior derecha (`@media (max-height: 300px)`), con lo que su zona de toque se reduce con ella. Las dos reglas tienen que ir después de la regla general `.hud.touching .toast`. Resultado: Pausa y Cámara responden en 5 de 5 puntos.

**Problema 2: en pantallas angostas los paneles se salían.** Entre 290 y 375 px de ancho, Settings se desbordaba entre 106 y 190 px hacia un lado y dejaba cortadas 1 o 2 de las 3 opciones de una fila; en How to play, la columna de explicaciones medía 59 px. Arreglo, dentro de `@media (max-width: 640px)` en `src/style.css`: las filas `.set` pueden partirse en dos líneas, el selector `.seg` también, y la lista `.keys` pasa a una sola columna. Resultado: sin desborde y sin controles cortados.

**Problema 3: Settings volvía arriba al tocar una opción.** Ya pasaba en la versión 1.0.0. Cada toque en una opción redibuja el panel entero, y el panel nuevo aparecía arriba del todo. Arreglo en `src/ui/UIManager.ts`: `renderScreen(name, keepScroll)` guarda la posición del `.panel` antes de redibujar y la repone después; `show()` la llama con `false` para que una pantalla recién abierta empiece arriba.

**Construcción reproducible.** Reconstruir sin cambios da el mismo archivo. Sirve para saber si un archivo publicado corresponde al código: se reconstruye y se comparan las huellas.

### Lo que no funcionó

- **Quitar los toques a la caja de botones** (`pointer-events: none` en `.tbtns` y `auto` en cada botón). Se propuso en una revisión y se descartó: los toques en el hueco de la caja caerían en la zona de deslizamiento (`.swipe`) y, en pantallas angostas, sustituirían el punto de origen del dedo que dirige (`touchOrigin`, en `bindTouch` de `src/ui/UIManager.ts`). Esto se dedujo leyendo el código; no se reprodujo en un dispositivo.
- **Solo dejar que las filas de Settings se partieran** (`flex-wrap: wrap` y nada más). Entre 420 y 640 px de ancho los controles saltaban de línea al cambiar de opción, por ejemplo al cambiar la dificultad o cuando Reset pasa a «Really erase?». Se corrigió dando a la etiqueta una base flexible (`.set > div:first-child { flex: 1 1 100px; }`) y un ancho mínimo al botón de borrar (`.set .btn.danger { min-width: 150px; }`).
- **Medir cuadros por segundo con el panel del navegador oculto.** Los números salen bajos y no se sabe si es el juego o el navegador. Por eso no hay línea base.
- **Usar capturas de pantalla para saber cuándo aparece algo.** Las capturas tardaban de 10 a 15 segundos y mostraban un estado posterior. Para tiempos se pasó a anotar el estado de la página con su marca de tiempo.
- **Editar sin copia de respaldo.** Se editó `src/ui/UIManager.ts` antes de guardar una copia y, como no hay historial, hubo que reconstruir el original deshaciendo los cambios y comprobando su tamaño.

## 7. Método: cómo verificar

**Regla general.** Cada cosa que afirmes lleva su comprobación y su fecha. Lo que no puedas comprobar, dilo. Mide la versión base y la versión nueva con el mismo procedimiento: ningún caso que antes pasaba puede fallar después.

1. **Antes y después de cada cambio:** `npm run typecheck` y `npm test`. Los números de la sección 4 son la referencia. Si cambias reglas del juego, los puntos y los tiempos del bot cambiarán: explícalo.
2. **Construye y compara.** `npm run build:single`, copia `dist-single/index.html` sobre `PAC-PLANETS-standalone.html` y anota la huella SHA-256 nueva y el tamaño. Comprueba que el archivo sigue sin direcciones externas.
3. **Banco de tamaños.** Una página anfitriona crea un marco (`<iframe>`) del ancho y alto exactos, carga en él el archivo del juego, espera a que exista `window.__pac`, mide dentro del marco y, al terminar, llama a `__pac.stop()`, borra la clave `pac-planets-save-v1` y quita el marco. Sirve las dos versiones desde el mismo servidor local para que la página pueda leer dentro del marco.

   Tamaños para los indicadores de juego (14): 770×238, 770×279, 625×240, 526×240, 812×300, 812×301, 812×320, 568×320, 844×340, 812×375, 345×560, 290×470, 375×812, 1280×720.

   Tamaños para los paneles (7): 345×560, 290×470, 375×812, 600×800, 640×700, 641×700, 1280×720.

   Tamaños para la estabilidad de Settings (12): 290×470, 345×560, 375×812, 400×800, 420×800, 450×800, 500×800, 560×700, 600×800, 625×240, 640×700, 641×700.

   Los tamaños rodean a propósito los cortes del CSS: 300 y 301 de alto, 320 y 340 alrededor de 330, 640 y 641 de ancho.

   Preparación de los indicadores de juego, dentro del marco:

   ```js
   const pac = window.__pac;
   pac.ui.setTouch(true);                                  // fuerza los controles táctiles
   pac.progression.data.loadout.secondary = 'shield';      // con un segundo poder aparece el tercer botón: el caso más exigente
   pac.startLevel(0);                                      // primer planeta
   // espera 1.2 s
   pac.ui.toast('Swipe to steer  ·  tap the bolt to dash', 60);   // deja un aviso largo a la vista
   ```

   «Se puede tocar» significa que, en 5 puntos del botón, el elemento que recibe el toque es el propio botón:

   ```js
   const tappable = (b) => {
     const r = b.getBoundingClientRect();
     const pts = [[0.5, 0.5], [0.2, 0.2], [0.8, 0.2], [0.2, 0.8], [0.8, 0.8]];
     let ok = 0;
     for (const [fx, fy] of pts) {
       const x = r.left + r.width * fx;
       const y = r.top + r.height * fy;
       if (x < 0 || y < 0 || x >= innerWidth || y >= innerHeight) continue;
       const e = document.elementFromPoint(x, y);
       if (e && (e === b || b.contains(e))) ok++;
     }
     return ok + '/5';
   };
   ```

   Un caso de indicadores falla si ocurre cualquiera de estas cosas: Pausa o Cámara (`.hud-right .hud-btn`) no dan 5 de 5; un botón táctil (`.tbtn`) queda fuera del marco o no da 5 de 5; un botón táctil pisa a Pausa o a Cámara; el aviso (`.toast`) no cabe entero en el marco o pisa un botón táctil. Se anotan aparte, sin contarlos como fallo, el aviso sobre el cuadro de progreso (`.hud-mid`) y las casillas de poder cortadas (`.slots .slot`).

   Paneles: ábrelos con `pac.ui.show('settings')` y `pac.ui.show('help')`. El panel es `.screen[data-screen="settings"] .panel` (o `"help"`). Falla si `panel.scrollWidth - panel.clientWidth` es mayor que 0; en Settings, si algún botón o campo dentro de `.ctl` se sale de la caja interior del panel; en How to play, si alguna celda de `.keys` mide menos de 150 px o sobresale por la derecha.

   Estabilidad de Settings: pulsa `[data-action="diff:casual"]`, `[data-action="diff:arcade"]` y `[data-action="diff:expert"]` y comprueba que el control `.ctl` de la fila queda en el mismo sitio (al lado de la etiqueta o debajo) en los tres casos. Pulsa una sola vez `[data-action="reset"]`, que solo arma la confirmación, y comprueba lo mismo antes y después; no lo confirmes. Para la posición: baja el panel hasta el final, pulsa `[data-action="toggle:shake"]`, vuelve a buscar el panel (es un elemento nuevo) y compara su `scrollTop`.
4. **Juega de verdad.** Con teclado: las flechas mueven al personaje, la página que lo contiene no se desplaza y `Esc` pausa. Con tamaños de teléfono: repite lo anterior con los controles táctiles. Di qué planetas jugaste tú y cuáles solo el bot.
5. **Cuadros por segundo.** Ventana a la vista y en primer plano. Cuenta las llamadas a `requestAnimationFrame` durante al menos 10 segundos en el menú y 30 jugando, y anota la mayor separación entre dos cuadros. Anota también el tamaño de la ventana y del lienzo, la escala de píxeles, la calidad gráfica al empezar y al terminar (`window.__pac.progression.settings.quality`) y si salió el aviso «Graphics quality lowered…». `window.__pac.fps` es una estimación suavizada del propio juego: sirve de segunda opinión.
6. **Capturas de evidencia.** Úsalas para el aspecto: un antes y un después del mismo tamaño cuando el cambio se ve. Para posiciones, tamaños y tiempos, entrega los datos medidos. Guarda las capturas en `tests/shots/`: la carpeta todavía no existe y `.gitignore` ya la excluye.
7. **Limpia.** Borra de tu navegador de pruebas la clave `pac-planets-save-v1` al terminar, para que la siguiente medición empiece sin progreso.

## 8. Qué entregar

1. **El cambio.** La lista de archivos que tocaste y, por cada cambio, qué problema resuelve.
2. **El archivo jugable.** `PAC-PLANETS-standalone.html` regenerado, con su huella SHA-256 nueva y su tamaño.
3. **La evidencia.** La salida de `npm run typecheck` y de `npm test`; la tabla del banco de tamaños con la versión base y la nueva; la medición de cuadros por segundo con sus condiciones; capturas del antes y el después cuando el cambio se ve.
4. **Lo que no pudiste comprobar**, dicho con claridad.
5. **Un resumen para mí en español sencillo:** qué cambia para quien juega, qué riesgo tiene publicarlo y qué necesitas que yo decida.
6. **Este documento actualizado**, con la fecha nueva, la línea base nueva y lo que quedó abierto.

Reglas de la entrega:

- No publiques nada ni cambies nada fuera de esta carpeta. Publicar es mío.
- Pregúntame antes de instalar dependencias nuevas, de iniciar git o de tocar la clave o el formato del guardado.
- Si lo que escribes se va a publicar, como este documento: solo rutas relativas a esta carpeta, ningún dato personal, ninguna clave, y solo lo que hayas comprobado.
