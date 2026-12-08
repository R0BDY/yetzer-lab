# Movimiento cósmico en cinco paradas: prompt de relevo (continuar y mejorar)

8 de diciembre de 2026 · Construido con Claude Opus 5.5.

El proyecto empezó con un pedido sencillo: una demostración web 3D, en un solo archivo HTML, que mostrara cómo nos
movemos en el cosmos en cinco paradas, de la Tierra a la galaxia, a escala real y que se viera bien en la computadora
y en el teléfono.

Lee completos el código y los documentos de esta carpeta antes de escribir. Este documento te dice dónde está todo,
qué ya se acordó, qué funciona hoy y qué falta; no sustituye al prompt maestro ni al SPEC de la parada 2, que siguen
mandando.

## 0. Propósito

`sistema_solar_galactico.html` es una demostración interactiva, en español de México, para público general y
estudiantes: cinco paradas que se recorren con un zoom out, «La Tierra en movimiento», «Cómo se ve desde la Luna»,
«Cómo gira el Sistema Solar», «Cómo se mueve el Sol» y «Cómo se mueve la galaxia», en ocho pasos (las paradas 4 y 5
tienen tres y dos momentos). Cada parada se queda quieta hasta que la persona decide seguir. Abre a escala real; lo
agrandado es opcional y se declara con cifras. Se usa en laptop, proyectada y en teléfono, con textos breves y palabras
llanas. Es un solo archivo HTML con Three.js 0.187.0 desde jsDelivr y nada más externo, salvo las canciones de la
persona en `musica/`.

## 1. Dónde está cada pieza

| Ruta | Para qué sirve |
| --- | --- |
| `EMPEZAR_AQUI.md` | La guía original del encargo (5 de diciembre de 2026): qué hay en la carpeta y qué cambió frente a una primera versión. No se modifica |
| `1 - Simulador del Sistema Solar en la Vía Láctea/PROMPT_MAESTRO_v3.md` | El encargo principal: reglas, datos con fuente (sección 3), cada parada, pasos entre paradas (4.3), computadora y teléfono (14), rendimiento (15), fases (16), verificación (17), lo aprobado (18) y lo abierto (19). No se modifica |
| `2 - Earth from Moon (parada 2)/SPEC_v2.md` | La especificación de la parada 2: astronomía, terreno lunar, Tierra, luz, cámara, comprobaciones y sus decisiones abiertas (sección 16). Manda en todo lo que toca a la parada 2. No se modifica |
| `CLAUDE.md` | Copia de la sección 2 del prompt maestro: las reglas permanentes |
| `DECISIONES.md` | Las 44 decisiones tomadas hasta hoy, numeradas, con su porqué; lo que aprobó la persona; el soporte del teléfono; notas de Three.js 0.187; las cifras `// VERIFICAR`. Se agrega al final; lo reemplazado se tacha, no se borra |
| `sistema_solar_galactico.html` | La demostración. Bloques con encabezado: ESTILOS, ERRORES VISIBLES, CONFIG, DATA, PROCEDURAL, ENGINE, VIEWS, SYSTEMS, HUD, DEBUG, BUCLE y ARRANQUE. API de depuración `window.SIM` |
| `musica/` | Las nueve canciones en MP3 (160 kbps, −20 LUFS) y `bucles.json` con sus puntos de bucle. Las usa la página; están en git |
| `musica_elegida/` | Los WAV originales (≈ 430 MB), fuera de git. No se modifican |
| `tools/convertir_musica.py` | WAV → MP3: recorte de silencio a −45 dBFS, `loudnorm` en dos pasadas, MP3 de 160 kbps a 48 kHz |
| `tools/contornos.mjs` y `tools/contornos.json` | Genera los contornos continentales embebidos (Natural Earth 1:110m vía `world-atlas`, dominio público) |
| `tools/servidor_red.py` | Servidor para abrir la página en un teléfono por la red local (puerto 8080). Por omisión entrega la página del último commit; `--trabajo` entrega el archivo de la carpeta; `--musica` añade las canciones |
| `tests/comun.mjs` | Utilidades de las pruebas: lanza Chrome o Edge instalados con `playwright-core`, sirve Three.js desde `node_modules` si no hay CDN, mide la disposición |
| `tests/estaticas.mjs` | Revisiones estáticas (sección 17 C) |
| `tests/smoke.mjs` | Autodiagnóstico, `file://` y http, recorrido con clics y toques, disposición en 8 tamaños, calidad, pérdida de contexto, sin red, vigía |
| `tests/pasos.mjs` | Los pasos entre paradas medidos cuadro a cuadro (sección 4.3); `--telefono` los repite en teléfono emulado |
| `tests/sistema.mjs` | El Sistema Solar a fondo: etiquetas, «Viajar a», Plano / Helicoidal, estelas visibles, presupuesto por paso |
| `tests/capturas_pasos.mjs` | Capturas de los ocho pasos en las dos escalas, en computadora y teléfono |
| `tests/mutantes.mjs` | 36 versiones rotas a propósito; cada una debe hacer fallar la prueba indicada |
| `tests/png.mjs` | Decodificador PNG mínimo para medir píxeles en las capturas |
| `tests/capturas/fase0`, `fase1`, `fase2` | Capturas y la salida real de las últimas corridas (`salida-*.txt`) |
| `package.json` | Dependencias de desarrollo (`playwright-core`, `three` 0.187.0, `world-atlas`, `topojson-client`) y los comandos de prueba |

No hay todavía `README.md` (llega en la fase 6) ni `tests/luna.mjs` (fase 3). Hubo una primera versión de esta
demostración fuera de esta carpeta; no la necesitas.

### Cómo empezar

1. Lee, en este orden: `CLAUDE.md`, `EMPEZAR_AQUI.md`, el prompt maestro v3 completo, el SPEC v2 completo y
   `DECISIONES.md`. Después recorre el HTML por bloques.
2. Corre `git status` y `git log --oneline`. **Todo el trabajo de la fase 2 está sin commit:** el último commit (7 de
   diciembre) guarda un HTML de 167,174 bytes y el de la carpeta mide 223,526; tampoco están en git las decisiones 32
   a 44, `tests/png.mjs`, los cambios de `tests/sistema.mjs` y `tests/mutantes.mjs`, ni `tests/capturas/fase2/`.
3. `npm install` (no descarga navegadores: usa el Chrome y el Edge instalados; sus rutas de Windows están fijas en
   `tests/comun.mjs`, ajústalas si tu equipo es otro).
4. Abre la página: doble clic en `sistema_solar_galactico.html` (necesita internet para Three.js) o servida por http.
   Parámetros útiles: `?parada=N&momento=M`, `?escala=agrandada`, `?calidad=alto|medio|bajo`, `?debug=1` (FPS, draw
   calls, memoria), `?autotest=1`, `?forzar=sin-float-lineal`. En la consola: `SIM.setView(0..7)`,
   `SIM.irAParada(n, m)`, `SIM.getState()`, `SIM.runSelfTest()`.
5. En un teléfono: `python tools/servidor_red.py --trabajo` y abre en el teléfono la dirección que imprime (misma red
   Wi-Fi). Sin `--trabajo` entrega el último commit, que hoy no tiene la fase 2. Cualquiera en esa red puede abrir la
   página mientras corre: apágalo al terminar. Publicar en internet es otra cosa y necesita permiso (sección 3).
6. Prueba: `npm run estaticas`, `npm run smoke`, `npm run smoke:edge`, `npm run pasos`,
   `node tests/sistema.mjs` (y `--navegador=edge`), `npm run capturas`, `npm run mutantes`. `npm test` corre
   estáticas, smoke y pasos en computadora.

## 2. Ya acordado conmigo (no lo reabras)

Además de la sección 18 del prompt maestro y la 16 del SPEC (sus «ya acordadas»), quedó acordado:

- Se trabaja en esta carpeta, con git local desde el primer día.
- **Un solo renderer:** la parada 2 es su propia escena y su propio pase de dibujo, no un segundo lienzo.
- Tamaño mínimo de pantalla: 360 × 640 en vertical. El teléfono de referencia es un teléfono Android de gama alta.
- Se aprobaron las recomendaciones de los grupos B y C del plan inicial. Las del grupo B que aún no se construyen se
  vuelven a mostrar al llegar a su fase, antes de construirlas. (El plan no está en esta carpeta: lo que de él se
  aplicó está en `DECISIONES.md`.)
- Visto bueno del estilo y del recorrido en el teléfono, en el alto de la fase 1.
- Sentido de giro: las ocho órbitas van en sentido antihorario vistas desde el norte; Venus y Urano giran al revés
  sobre su eje, y eso se ve al visitarlos con flechas de giro alrededor de su ecuador.
- La parada 1 empieza con la Tierra grande (a 4 radios) y con continentes que se distinguen bien.
- La Tierra de las paradas 1, 2 y 3 lleva los continentes reales, con una textura de 2048 × 1024 (excepción aprobada
  al tope de 1,024 px).
- La barra central de la galaxia es un elipsoide girado 30° respecto a la línea Sol–centro, no un rectángulo.
- Para abrirla en el teléfono, el servidor de `tools/servidor_red.py` en la computadora de la persona, por la red
  local (sin tocar el firewall).
- «Viajar a» llega a cada planeta de perfil, con la escena girada, mirando desde 35° sobre el plano de las órbitas.
- El Sol con más color: remolinos de rojo oscuro a amarillo, filamentos y corona naranja, como ilustración inspirada
  en imágenes con filtros; no es su color a simple vista.
- Cinturón de asteroides entre 2.0 y 3.2 UA con Ceres, Vesta, Palas e Higía.
- Cada nota o prompt que se guarda es una versión nueva; nunca se sobrescribe la anterior.

## 3. Decisiones que siguen siendo mías

Tráemelas con su costo (FPS, memoria, trabajo, lo que se ve) antes de construir. No elijas por mí.

- **Licencia de las canciones**: si permite publicarlas. Sin esa respuesta no se publica nada con música.
- **Publicar en internet** (hosting estático u otro): nada se publica sin mi permiso.
- **Canción principal o alternativa** en las paradas 1, 2, 4 y 5.
- **Metas de FPS del teléfono** y qué reduce cada nivel de calidad (medio y bajo), sobre todo en la parada 2.
- **Parada 2** (SPEC, sección 16): a) criterio de memoria por fotograma; b) 30 FPS frente a sombras lejanas
  deterministas; c) a qué escala valen las pendientes de 2–8°; d) suelo con el Sol bajo y suelo lejano a ~65 %;
  e) encuadre con la Tierra cerca del cenit; cómo caminar con el dedo; si `h(x, z)` es la misma en todos los niveles.
- Las elecciones de la IA anterior y de la redacción de los prompts que nunca confirmé (sección 19 del maestro y 16 del
  SPEC), cuando lleguen a su fase.
- Cualquier cambio de versión de Three.js.
- Cualquier cosa difícil de revertir o que cambie lo que veo.

## 4. Línea base: qué funciona hoy

Estado por fase (sección 16 del maestro):

| Fase | Estado |
| --- | --- |
| 0. Esqueleto | Hecha y con commit |
| 1. Recorrido completo | Hecha y con commit; alto aprobado |
| 2. Sistema Solar a fondo | Construida y probada (decisiones 31 a 44), **sin commit** y sin reporte de cierre |
| 3. Parada 2 según su SPEC | Sin empezar: hoy es la versión básica (cielo negro, suelo gris liso, Tierra con continentes, sin terreno) |
| 4. El Sol (4.2 y 4.3) | Sin empezar: forma de la heliopausa y del choque terminal (`fronteras()`), sin viento solar, espiral, fichas ni Voyager |
| 5. La galaxia (5.1 y 5.2) | Sin empezar: escena básica con barra a 30°; sin brazos detallados ni flechas de velocidad |
| 6. Sistemas | Sin empezar: Música, volumen y plasma están deshabilitados con su aviso visible; falta `README.md` |
| 7. Auditoría y entrega | Sin empezar |

**Pruebas, última corrida guardada (7 de diciembre, 12:13 a 12:23):**

- `tests/capturas/fase0/salida-chrome.txt`: 92 comprobaciones, todas PASA. Incluye el autodiagnóstico (23 líneas: Three.js
  REVISION 187, WebGL 2, contador 5 s → 1,100 km, 60 s → 13,200, 15 min → 198,000, 1 h → 792,000; geometrías 54 → 54 y
  texturas 5 → 5 tras 20 cambios de parada; sentido de giro; punto subsolar Tierra −23.3°, Marte 14.5°, Saturno −8.4°,
  Urano 78.8°, Neptuno −18.5°; estelas de 19.90 s a 30, 60 y 144 cuadros por segundo; error estela–órbita 1.34e-6;
  cinturón de 2.01 a 3.2 UA con 1,500 puntos; plano cercano 3.93e-5 de cerca y 0.1 exacto lejos), disposición sin
  encimarse en 360×640, 390×844, 844×390, 1024×768 táctil, 1366×768, 1920×1080 y 3840×2160, botones de al menos
  44 × 44 px y letra de al menos 14 px en el teléfono, descenso de calidad alto → medio → bajo, pérdida de contexto,
  aviso sin red y vigía.
- `salida-edge.txt`: 86 comprobaciones, todas PASA; no tiene las 6 del vigía con Three.js lento y del arranque
  retenido.
- `tests/capturas/fase1/salida-pasos-chrome.txt` y `-edge.txt`: 63 PASA cada una; `salida-pasos-telefono-chrome.txt`:
  63 PASA. En cada vuelo hacia la Tierra, 0 cuadros con la Tierra fuera de vista (de 186 a 205 por vuelo); producto de
  opacidades máximo 0.000 al entrar y salir de la parada 2; a 1 cuadro por segundo todo paso termina; el tiempo corre
  tras 1 → 2 → 5. Sin la corrida de pasos en teléfono con Edge.
- `tests/capturas/fase2/salida-sistema-chrome.txt` y `-edge.txt`: 45 PASA cada una. Júpiter encuadrado a 196 px de
  radio y seguido sin moverse del centro; flechas de giro antihorarias en Júpiter y la Tierra, horarias en Venus;
  estelas del paso 4.1 visibles (7,420 píxeles cambian al ocultarlas; 12,385 en agrandada); cada paso dentro de 60
  llamadas de dibujo y 16 texturas en 1366×768, 360×640, 844×390 y 1024×768, en las dos escalas.

**Lo que esas corridas no cubren:**

- El HTML se volvió a editar a las 13:14 del 7 de diciembre, después de la última corrida guardada. `tests/mutantes.mjs`
  ya tiene un mutante para un autodiagnóstico («Viajar a» mira cada planeta desde su polo norte) que no aparece en la
  salida guardada. No sé si hoy todo pasa: vuelve a correrlo.
- No hay salida guardada de `npm run mutantes`: no está verificado que los 36 mutantes se detecten hoy.

**Medidas de tiempo:** generar la Tierra tarda ≈ 0.8 s en la computadora de desarrollo; la página queda lista en
1.0–1.1 s abriendo en la parada 1 y en 0.2–0.5 s en la 5.

**FPS: no medidos.** Ni en la computadora con la gráfica libre ni en el teléfono. Las metas del teléfono no se han
fijado. Tampoco se midió la memoria de JavaScript durante 2 minutos, ni se probó en Firefox, Safari, iPhone, GPU
dedicada o un monitor 4K real (el 4K se probó solo como tamaño de ventana). En el teléfono de referencia la página
abrió servida por la red local y se aprobó su aspecto; lo que muestra `?debug=1` en ese teléfono (WebGL 2,
`OES_texture_float_linear`, tamaño máximo de textura) no quedó anotado.

## 5. Trabajo abierto, por prioridad

1. **Cerrar la fase 2.** Corre todas las pruebas (estáticas, smoke en Chrome y Edge, pasos en computadora y teléfono,
   sistema en Chrome y Edge, capturas y mutantes), mira las capturas, corrige lo que falle, haz el commit
   «fase 2: …» y repórtame en cinco líneas qué hiciste, qué verificaste y qué decidiste.
2. **Fase 3, la parada 2 según su SPEC.** Antes de código: el plan en lenguaje llano con las decisiones abiertas del
   SPEC (sección 16) y sus costos medidos, y espera mi visto bueno. Primero el arnés (`window.EFM`, `tests/luna.mjs`,
   una captura no negra en computadora y teléfono emulado), luego las ocho subfases. Alto: la pruebo en la computadora
   y en mi teléfono.
3. **Fase 4:** burbuja (viento solar, flujo interestelar, espiral de Parker) y frontera (corte, cinco regiones
   seleccionables con ficha, Voyager), secciones 9 y 10 del maestro.
4. **Fase 5:** galaxia (20,000 estrellas, brazos rezagados, órbita con vaivén, enjambre vecinal, vista cenital y de
   perfil) y Grupo Local (flechas de velocidad, marcos, fondo lejano), secciones 11 y 12.
5. **Fase 6:** música (bucles con fundido cruzado, cambio de canción por parada, volumen, comportamiento sin la carpeta),
   sonido del plasma, teclado completo, «Acerca de y fuentes», ajuste fino de los niveles y `README.md`.
6. **Fase 7:** toda la sección 17, capturas de los ocho pasos en computadora y teléfono, prueba en mi teléfono,
   publicación solo si la apruebo y el reporte final.
7. **Cifras `// VERIFICAR`** que siguen sin fuente: la inclinación de 60° del plano de los planetas respecto a la
   dirección del viaje, los diámetros de Andrómeda, el Triángulo y las Nubes de Magallanes, las estaciones Ls de
   diciembre de 2026 y las latitudes del viento solar (20° y 35°, aún no usadas). Busca la fuente; si la encuentras,
   quita la marca y anótalo en `DECISIONES.md`.
8. **Medir FPS** en la computadora con la gráfica libre y dejarme los pasos para medir en mi teléfono con `?debug=1`.

## 6. Lo que ya se probó y qué pasó

Funcionó (y está en `DECISIONES.md`):

- Vuelos con la distancia interpolada en escala logarítmica, dirección por el arco más corto y punto mirado que se
  acerca en proporción a la distancia que falta: la Tierra nunca sale del cuadro, tampoco en teléfono vertical.
- Pasos entre escenas: 0.6 s a negro y 0.6 s desde negro; hacia y desde la parada 2, vuelo al encuadre de paso, 0.4 s a negro
  y 0.4 s de aparición. Solo se dibuja una escena por cuadro, así que nunca hay dos encimadas.
- Cada tramo de un paso empieza a contar en su primer cuadro visible y avanza como mucho 0.25 s por cuadro.
- Estelas como cintas de dos caras con mezcla aditiva, reconstruidas desde la fórmula en cualquier salto de tiempo.
- Continentes de Natural Earth simplificados a 19,996 bytes (93 anillos, 3,518 puntos), relleno par-impar.
- Generar la primera escena después de pintar la interfaz con «Generando…», para que el teléfono no se vea congelado.
- Calidad que baja sola con menos de 40 FPS durante 3 s, con 2 s de gracia, y que nunca sube sola.
- Servidor en Python para el teléfono: en esa red, Python ya tenía permiso de entrada y Node.js no.

No funcionó o hubo que corregir:

- Los límites de OrbitControls del paso anterior recortaban la cámara y llegaron a meterla en el Sol: ahora se fijan
  antes de colocarla.
- El plano cercano calculado antes de mover la cámara iba un cuadro atrás y recortó la Tierra; con una tolerancia del
  1 % se quedaba en 0.0998 en lugar de 0.1.
- Con los cinco nombres de parada la barra no cabía junto al contador en una tableta de 1,024 px: las paradas 3 a 5
  muestran solo su número salvo la activa.
- El panel de controles crecía con el control de la escena y se encimaba con el contador: ahora se limita al borde
  inferior del contador.
- El encuadre del paso 4.1 mirado desde atrás hacía que las hélices corrieran hacia la cámara y casi no se vieran; con
  una sola cara las cintas desaparecían. En el teléfono vertical la Tierra quedaba fuera del cuadro al salir del 4.1.
- Visitar los planetas desde 12° sobre el plano hacía que la Tierra, inclinada 23.44°, pareciera girar en sentido
  horario: se subió a 35°.
- La barra de la galaxia como franja recta alineada con el Sol: no se parece a la real.
- El Sol con granulación y oscurecimiento del limbo se veía «muy esférico» y sin color.
- El vigía de 15 s avisaba en falso con la pestaña en segundo plano; navegar antes de que existiera la primera escena
  daba error.
- Lecciones de la primera versión, ya escritas en los prompts: construir la parada 2 aparte y unirla después costó
  horas; trabajar en una carpeta temporal; rutas muy largas que impidieron a git en Windows reempaquetar; un id
  prefijado dos veces rompió el plegado de un panel; una prueba de memoria que pasaba sin medir nada.

## 7. Método: cómo verificar

- Nada se da por bueno sin ejecutarlo. Corre lo que toca a tu cambio en Chrome y en Edge, en computadora y con la
  emulación de teléfono (`isMobile`, `hasTouch`) a 360×640, 390×844 y 844×390, y tableta táctil a 1024×768.
- Cada comprobación nueva se corre una vez contra una versión rota (añádela a `tests/mutantes.mjs`) y tiene que
  fallar; si no falla, no mide lo que dice.
- Guarda la salida real de cada corrida en `tests/capturas/<fase>/salida-*.txt` y las capturas junto a ella. Abre las
  capturas como imagen: la escena debe verse y la interfaz no debe taparla.
- Los FPS solo valen con la gráfica libre: comprueba que ningún otro proceso la use y no cierres procesos que no
  lanzaste. Un Chrome sin ventana no da los FPS reales del equipo ni del teléfono; para comparar dos versiones, mídelas
  en el mismo minuto. Las corridas largas van en segundo plano, una a la vez, y cierra el navegador en un `finally`.
- Si el entorno no alcanza el CDN, las pruebas sirven Three.js desde `node_modules`; el HTML entregado sigue apuntando
  a jsDelivr.
- Después de cada subfase grande, una revisión con contexto limpio: dale a otro agente el SPEC o el prompt, el código y
  lo acordado, no tus conclusiones.
- Si algo no lo pudiste medir, dilo con esas palabras.

## 8. Qué entregar

- Por cada fase: el código, las pruebas nuevas con su mutante, la salida real de las corridas y las capturas en
  `tests/capturas/<fase>/`, las decisiones nuevas al final de `DECISIONES.md`, un commit «fase N: …» y un reporte de
  cinco líneas que diga qué paradas tocaste y cuáles siguen sin tocar.
- En los altos (fases 3 y 7): espera mi visto bueno en la computadora y en mi teléfono.
- Al final (fase 7): `README.md`, el reporte final de la sección 20 del maestro (decisiones tomadas por mí y lo no
  verificado al principio; tabla de criterios con PASA, FALLA o NO VERIFICADO; cifras `// VERIFICAR`; cómo abrirla y
  probarla) y un prompt de relevo nuevo como versión siguiente de este, sin sobrescribirlo.
- No modifiques `EMPEZAR_AQUI.md`, los dos prompts ni `musica_elegida/`. No publiques nada sin mi permiso.
