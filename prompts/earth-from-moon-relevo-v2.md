# Earth from Moon: prompt de relevo v2 (continuar y mejorar)

Versión 2, del 28 de noviembre de 2026: esta parada ya está unida al simulador. La versión 1,
PROMPT_RELEVO.md, se queda como estaba antes de la unión, como registro. Si las dos dicen cosas
distintas, manda esta.

Lee SPEC.md completo. Es la especificación de «Earth from Moon», una aplicación web 3D de un solo
archivo (earth_from_moon.html) que muestra la Tierra vista desde la superficie de la Luna con el
aspecto de las fotos Hasselblad del Apollo. SPEC.md manda; este prompt añade lo que se aprendió al
construirla una vez.

**earth_from_moon.html quedó congelado el 28 de noviembre de 2026.** La versión viva de esta
aplicación es la parada 2 de sistema_solar_galactico.html (sección 0). Ese archivo y tests/check.mjs
se quedan como referencia, tal como estaban en el commit daa77bb, del que se generó la unión: no los
edites. En el simulador, tests/luna.mjs corre las mismas 24 comprobaciones sobre el archivo unido.

## 0. Propósito: es la parada 2 de una demostración de cinco

Earth from Moon no es un proyecto aparte. Es la versión completa de la segunda parada de una sola
demostración, que describí así:

1. «La Tierra en movimiento»
2. «Cómo se ve desde la Luna» (esta aplicación)
3. «Cómo gira el Sistema Solar»
4. «Cómo se mueve el Sol»
5. «Cómo se mueve la galaxia»

En cada parada la demostración se detiene y se queda ahí hasta que yo decido seguir. El paso de una a
otra es un zoom out.

Las cinco paradas viven en sistema_solar_galactico.html (el «simulador»), en otra carpeta y con su
propio repositorio (rama feat/simulador-galactico). Pregúntame dónde está antes de empezar. Desde el
28 de noviembre de 2026 el simulador usa Three.js 0.187 con módulos, igual que esta aplicación, y su
parada 2 es esta aplicación, unida en el mismo archivo (decisión f): su propio lienzo, compartiendo
Three.js, en el bloque crearLuna(). Desde la parada 1, la cámara vuela hasta la Luna con la Tierra
en el centro del encuadre; luego la escena se va a negro y aparece esta vista. Desde la parada 3
también se llega con la Tierra a la vista (DECISIONES.md del simulador, 130 a 136). La versión de
antes de esos arreglos está en la etiqueta parada-2-aprobada.

La IA anterior cometió dos errores que no debes repetir:

- Redujo esa secuencia a una introducción de 27 s que avanzaba sola, delante de un menú de vistas.
  Una secuencia que yo describo es la estructura: cada paso es una parada completa e interactiva.
- Construyó esta aplicación durante horas como «un proyecto aparte», cuando la instrucción era
  «inclúyelo en el proyecto».

Por eso, y porque ya quedó unida (decisión f), las mejoras se hacen en la parada 2 del simulador y
se miden ahí, no en earth_from_moon.html. Cada vez que informes, di qué parada tocaste y cuáles
siguen sin tocar.

## Cómo empezar

- Parte del último commit del simulador (bfe5829 o posterior) y trabaja en su parada 2. Lee también
  PLAN.md, NOTAS.md y PROGRESO.md de esta carpeta y DECISIONES.md del simulador, pero trátalos como
  afirmaciones del autor anterior: compruébalas contra el código antes de apoyarte en ellas. Tu
  trabajo es mejorar lo que hay.
- Si solo está SPEC.md, constrúyelo desde cero y aplica las secciones 1 a 3 de este prompt como
  enmiendas.

En los dos casos, antes de escribir código preséntame el plan que pide la sección 2 del SPEC y espera
mi visto bueno. El plan debe empezar por las decisiones de las secciones 1 y 3, porque cambian qué
significa «terminado». No lo des por terminado hasta que pasen las comprobaciones de la sección 13
en Chrome y en Edge, con la salida real del script y las capturas como evidencia. En el simulador
son `node tests/luna.mjs` y `node tests/luna.mjs --navegador=edge --sin-capturas`, y además
`node tests/smoke.mjs`, que prueba las cinco paradas.

## 1. Decisiones que son mías

El SPEC tiene requisitos que chocan entre sí. No elijas por mí: tráeme cada una con su coste medido.

- **a)** §12 «sin asignaciones de memoria por fotograma». El cero literal no se alcanzó: Three.js
  0.187 asigna unos 6.4 KB por fotograma por dentro, y V8 encajona números por otros 1.2 KB en las
  funciones propias aunque el código no cree ningún objeto. Propón un criterio medible y pídeme la
  cifra.
- **b)** §12 «al menos 30 fps en una gráfica integrada» contra §4.1 y §10 «el estado no depende de
  los FPS». Recalcular las sombras lejanas (P1) cuesta unos 21 ms de GPU en una Intel UHD. Con el
  tiempo a 1 día/s se recalculan en casi cada fotograma y quedan 24 fps a 1080p. Repartir el cálculo
  entre fotogramas daba unos 60 fps, pero la imagen iba hasta 6° por detrás del Sol y cambiaba según
  los FPS y el camino. O encuentras un diseño que cumpla las dos cosas, o me preguntas cuál cede.
- **c)** §6 «pendientes típicas de 2–8°» contra que la Tierra se vea a 4–7° de altura en t0. Con
  26 m de amplitud de relieve a 4 km, el horizonte hacia la Tierra subía a 5° y la tapaba. Con 16 m
  se ve, pero la pendiente mediana es 3.8° a 2 m, 2.8° a 10 m, 1.3° a 200 m y 0.75° a 1 km. Dime a
  qué escala aplico el 2–8°, o propón cómo dar forma al relieve.
- **d)** §13, última frase: el suelo soleado «en el rango de la sección 8» en las capturas Apollo.
  Ese rango (40–60 % sRGB) se define con el Sol a 30°, pero las capturas b y d piden el Sol a 10° y
  a 3–5°, donde una exposición fija no puede cumplirlo. Hoy se comprueba el valor previsto
  (sección 3). Falta decidir si acepto que el suelo lejano del encuadre de la captura a dé ~65 %.
- **e)** §9: Astronauta y Panorámico no pueden encuadrar la Tierra junto al suelo cuando está cerca
  del cenit (Sinus Medii, 83°). Hoy solo sale un aviso.
- **f)** Resuelta el 28 de noviembre de 2026, salvo el último punto. Respondí «Sí, todo a 0.187» y
  aprobé el plan de unión con «Sí, así»: el simulador pasó a Three.js 0.187 y esta aplicación es su
  parada 2, en la misma página, con su propio lienzo y compartiendo Three.js. Con ese plan quedó
  acordado también: las teclas 1 a 5 son las paradas en toda la demostración y los modos de cámara
  se eligen con sus botones; el interruptor «Escala real» del simulador elige el modo científico
  (encendido) o el cinematográfico (apagado); el `?t=` de la dirección es el de esta parada y el del
  simulador pasó a `?tsim=`. Sigue abierto: mover el simulador junto a esta carpeta necesita mi
  permiso.

## 2. Ya acordado conmigo (no lo reabras)

1. Comprobación 6: umbral de 21° en 60 días, informando también contra los 20° del SPEC. Las
   libraciones de 7.9° y 6.7° en fase dan hasta 20.7°.
2. La calibración de exposición a 30° se mide en Sinus Medii, porque en el sitio por defecto el Sol
   no pasa de 23.5°. Con el Sol bajo se comprueba el valor previsto por la misma exposición fija.
3. No se busca una semilla que funcione: se mide el horizonte real y se arranca en el punto de la
   zona de 50 m con la Tierra más despejada. Si queda tapada, sale un aviso.
4. En el modo Horizonte, si no caben el horizonte y la Tierra, manda la Tierra.

## 3. Decisiones de la IA anterior que nunca confirmé

Inclúyelas en el plan para que las apruebe o las cambie:

- La previsión del suelo con el Sol bajo se calcula con el BRDF lunar, no con Lambert como decía el
  acuerdo, y con ±6 puntos de sRGB de tolerancia (a 10°: 22.8 % previsto, 20.0 % medido).
- El umbral de 3 KB por fotograma de la comprobación 12a.
- Espacio alterna el tiempo aunque el foco esté en un botón (Enter lo pulsa), y con el foco en el
  selector de sitio mandan los atajos.
- La barra de direcciones sigue al estado, así que recargar restaura la vista actual en lugar de
  volver a t0.
- Las sombras lejanas usan el Sol redondeado a 0.05°, no el sunDir exacto.

## 4. Línea base

Commit a873dca. Chrome sin ventana, Intel UHD integrada, con la GPU libre:

- node tests/check.mjs: 24 de 24 en Chrome y 22 de 22 en Edge sin capturas
  (--navegador=edge --sin-capturas).
- FPS a 1280×720 / 1920×1080: unos 60 / 60 a 1×; 44 / 31 a 10 000×; 31 / 24 a 1 día/s.
- GPU: 7–10 ms por fotograma a 720p y 11–14 ms a 1080p; 21–23 ms la pasada de sombras lejanas.
- Memoria por fotograma: 1.16 KB el bucle propio (actualizarSombras 0.64 y astroEn 0.17), 6.44 KB
  Three.js y 8.45 KB el montículo en total.
- 1 439 808 triángulos y 11 draw calls con sombras; 1.1–1.3 s por regeneración.

En el simulador unido (commit bfe5829, 28 de noviembre de 2026, mismas condiciones): 24 de 24 en
Chrome y 22 de 22 en Edge; 1.32 KB por fotograma el código propio y 8.53 KB el montículo. FPS a
1280×720 / 1920×1080, medidos junto al archivo suelto ese mismo día: 60 / 56 a 1× (el suelto, 60 /
56), 42 / 31 a 10 000× (44 / 33) y 29 / 24 a 1 día/s (31 / 25). Las salidas están en
tests/capturas/luna/salidas/ del simulador.

Una mejora es un cambio medido contra estas cifras en las mismas condiciones; desde la unión, contra
las del simulador.

## 5. Trabajo abierto, por prioridad

1. Sombras lejanas rápidas y deterministas a la vez (decisión b). Ideas sin probar: interpolar entre
   dos texturas calculadas para el Sol redondeado más grueso; un mapa de horizontes por azimut
   calculado una vez por paisaje; una pirámide de alturas máximas para acortar la marcha. Cualquiera
   vale solo si la comprobación 9 sigue dando píxeles idénticos al llegar, las capturas d y h no
   pierden calidad y se llega a 30 fps a 1 día/s a 1080p.
2. Asignaciones (decisión a): lo que queda está en actualizarSombras y astroEn.
3. Pendientes del relieve (decisión c).
4. P2 que falta: la penumbra que crece con la distancia solo existe en las sombras lejanas; el mapa
   cercano usa un radio fijo. Además, el PCF de la r187 deja un punteado fino en la sombra propia de
   las rocas con el Sol rasante.
5. El BRDF lunar aclara demasiado el suelo lejano visto rasante (~65 % en la captura a).
6. Debilidades del arnés: la 10 lee el horizonte del estado en vez de medirlo en píxeles y solo
   prueba Astronauta y Panorámico en el sitio por defecto; la 4 comprueba «no se dibuja» con una
   bandera; la 7n pasa por la media con un hemisferio en 48.9 %; Edge corre sin capturas.
7. Sin verificar: FPS en una ventana visible y en una GPU dedicada, Firefox, Safari, 4K y pantalla
   completa real.

## 6. Lo que ya se probó y qué pasó

No repitas los intentos fallidos sin un motivo nuevo, y conserva los arreglos.

- Sombras lejanas en 8 franjas con doble búfer: rápidas, pero rompían el determinismo de píxeles.
  Retirado.
- Reescribir actualizarSombras con escalares y escrituras directas: empeoró de 0.65 a 1.1 KB por
  fotograma. Cambiar su caché a Float64Array o quitarle líneas no cambió nada: el residuo no está en
  una línea, sino en que V8 no optimiza del todo las funciones que se llaman una vez por fotograma.
- El perfilador de montículo por muestreo, sin includeObjectsCollectedByMajorGC ni
  includeObjectsCollectedByMinorGC, solo cuenta objetos vivos: informaba 30–70 B por fotograma cuando
  la cifra real era 84 KB. Contrasta siempre con el crecimiento de performance.memory
  (--enable-precise-memory-info).
- Consultar getState() durante el calentamiento hace que V8 optimice de otra forma y baja la medida
  ~1 KB sin que el uso real mejore. El calentamiento son 900 fotogramas reales contados con un
  requestAnimationFrame aparte.
- Medir el horizonte con la función procedural del terreno asignaba 84 KB por fotograma al caminar.
  Se mide sobre las alturas de la malla.
- V8 encajona los números que cruzan llamadas que no integra en línea. Se quitaron pasando las
  coordenadas del ruido por el objeto de salida y escribiendo matrices y vectores directamente en vez
  de con set().
- El material de profundidad único de Three.js, alternando entre la malla y las rocas instanciadas,
  recalculaba el programa en cada fotograma (~7 KB). Las rocas llevan customDepthMaterial.
- gl.finish() no espera a la GPU; los tiempos se miden con EXT_disjoint_timer_query_webgl2.
- Normalizar el BRDF lunar en fase 0 subía la exposición calibrada de 2.40 a 4.42 y quemaba la
  Tierra; se normaliza a 75°.
- Un replace sobre texto que está dentro de un #include sin resolver no hace nada: hay que sustituir
  el #include por el ShaderChunk ya modificado.

## 7. Método

- Cada optimización llega con una comprobación de que no cambia el resultado (la misma huella con y
  sin ella). La 9 compara píxeles en cuanto se llega, sin fotogramas extra para «asentar» nada.
- Cada línea de check.mjs dice qué afirma y qué solo informa. Un umbral que no sale del SPEC se
  rotula como propio. No se afloja una comprobación para que pase.
- Pide una revisión con contexto limpio después de cada fase grande, no solo al final. Dale el SPEC,
  el código y los puntos acordados, no tus conclusiones. La última, con la suite en verde, encontró
  cinco incumplimientos reales.
- Prueba teclado y ratón con eventos reales y con el foco en los paneles, no solo en el lienzo.
- Abre cada captura y mírala antes de describirla.
- Las cifras de la documentación salen de la corrida que se cita. La corrida final se hace desde el
  commit final, con tmp/ vacío.
- Haz un commit por fase, con la línea de coautoría que indique tu entorno.

## 8. En este equipo

- La carpeta del proyecto se llama SPEC.md y tiene su propio repositorio git dentro de otro (Ylab).
  No toques el repositorio padre ni sus ramas.
- Si aparece un CLAUDE.md sobre un simulador del Sistema Solar, es del simulador: la demostración
  completa (sección 0). Desde el 28 de noviembre de 2026 dice Three.js 0.187 con módulos, y sus
  reglas valen también para la parada 2, que vive en ese archivo.
- La GPU integrada se comparte con otras sesiones que lanzan su propio Chrome sin ventana. Antes de
  medir FPS o tiempos de GPU, comprueba que esté libre y espera si no lo está. Compara antes y
  después en el mismo minuto.
- No cierres ningún proceso chrome o node sin seguir antes su cadena de procesos padre hasta un
  comando tuyo.
- Lanza las corridas largas en segundo plano y cierra el navegador en un finally: un comando que
  agota su tiempo deja navegadores huérfanos.
- Firefox no está instalado. Las pruebas usan playwright-core con el Chrome y el Edge del equipo.

## 9. Qué entregar

- El informe de la sección 16 del SPEC, con la salida real del script desde el commit final.
- Una tabla de antes y después contra la línea base, con las condiciones de cada medida.
- Al principio y sin adornos: las decisiones que tomaste por mí y lo que quedó parcial o sin
  verificar.
- Cómo queda esta parada dentro de la demostración de cinco: qué se puede recorrer ya de principio a
  fin, incluido el paso entre la parada 2 y sus vecinas.
