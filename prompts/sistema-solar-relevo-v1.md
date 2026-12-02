# Simulador 3D del Sistema Solar en la Vía Láctea: prompt de relevo (continuar y mejorar)

Versión 1, del 2 de diciembre de 2026. Es el prompt para la IA que siga este proyecto. Léelo completo antes
de tocar nada.

## 0. Propósito: una demostración en cinco paradas

Este archivo, sistema_solar_galactico.html, es una sola demostración del movimiento cósmico en cinco
paradas, en este orden:

1. «La Tierra en movimiento»
2. «Cómo se ve desde la Luna» (es «Earth from Moon», unida dentro de este archivo)
3. «Cómo gira el Sistema Solar»
4. «Cómo se mueve el Sol»
5. «Cómo se mueve la galaxia»

En cada parada la demostración se detiene y se queda ahí hasta que yo decido seguir. El paso de una a
otra es un zoom out. Una secuencia que yo describo es la estructura: cada paso es una parada completa e
interactiva, no una introducción que avanza sola.

Hoy son ocho pasos: 1, 2, 3, 4.1 «El Sol viaja», 4.2 «La burbuja del Sol», 4.3 «La frontera del Sol»,
5.1 «La galaxia gira» y 5.2 «La galaxia viaja».

Cada vez que informes, di qué paradas tocaste y cuáles siguen sin tocar.

## 1. Dónde está cada pieza

- **Esta carpeta**: el proyecto vivo, con su propio
  repositorio git (rama feat/simulador-galactico).
  - sistema_solar_galactico.html: todo el simulador, un solo archivo (unas 11,000 líneas).
  - CLAUDE.md: las reglas permanentes. Mandan en todas las fases.
  - DECISIONES.md: las 138 decisiones tomadas hasta hoy y la lista de cifras marcadas `// VERIFICAR`.
  - tests/: smoke.mjs (la prueba completa), luna.mjs (las 24 comprobaciones de «Earth from Moon» sobre
    este archivo), fps-luna.mjs (FPS de la parada 2 contra el archivo suelto) y captura.mjs.
  - tests/capturas/: las capturas de la última corrida; tests/capturas/luna/salidas/, la salida real
    de las pruebas.
  - La etiqueta de git parada-2-aprobada guarda la parada 2 tal como la aprobé, antes de arreglar el paso
    a la Luna.
- **forja** (pregúntame dónde está):
  - «Simulador 3D del Sistema Solar en la Vía Láctea\Prompt maestro v2 …docx»: la especificación original
    del simulador. Manda donde DECISIONES.md no diga otra cosa.
  - SPEC.md\: el proyecto de «Earth from Moon», con su propio repositorio. Su earth_from_moon.html quedó
    congelado como referencia: no lo edites. Su PROMPT_RELEVO_v2.md trae las decisiones abiertas de la
    parada 2.
- **Ylab y Yetzer lab no son lo mismo.** Ylab es el sitio: no lo toques, ni su
  repositorio ni sus ramas. forja vive dentro, y SPEC.md tiene su propio repositorio. Yetzer lab es donde guardo los prompts finales: este proyecto vive ahí, no en forja. No
  lo muevas.

## Cómo empezar

1. Lee CLAUDE.md, el prompt maestro y DECISIONES.md. Trata DECISIONES.md como afirmaciones de la IA
   anterior: compruébalas contra el código antes de apoyarte en ellas.
2. Instala las herramientas de prueba: `npm install` (playwright-core, puppeteer-core y Three.js 0.187,
   solo para probar; la página carga Three.js de jsDelivr).
3. Corre la línea base (sección 4) y compárala con la de abajo antes de cambiar nada.
4. Antes de escribir código, preséntame un plan y espera mi visto bueno. Empieza por las decisiones que
   cambian qué significa «terminado».

Para abrir la demostración: doble clic en sistema_solar_galactico.html (Chrome o Edge; necesita internet
para Three.js). Sin parámetros abre en la parada 1; `?parada=N` abre en otra.

## 2. Ya acordado conmigo (no lo reabras)

1. Las cinco paradas de la sección 0, cada una se queda hasta que yo sigo, y el paso es un zoom out.
2. Escala real por defecto en todas las paradas («Todas las paradas»). La vista agrandada es opcional,
   con el interruptor «Escala real», y siempre se declara.
3. Todo en Three.js 0.187, con importmap y `import()` dentro de un `try` («Sí, todo a 0.187»).
4. La parada 2 es «Earth from Moon» en la misma página, con su propio lienzo y compartiendo Three.js
   («Sí, así»): las teclas 1 a 5 son las paradas en toda la demostración; los modos de cámara de la Luna se
   eligen con sus botones; el `?t=` de la dirección es el de la Luna y el del simulador es `?tsim=`; «Escala
   real» encendida es su modo científico y apagada, el cinematográfico.
5. El paso a la parada 2 va con la Tierra siempre a la vista y el fundido pasa por negro, desde la parada 1
   y desde la 3 (decisiones 130 a 136).
6. Cada planeta gira con la inclinación real de su eje, y Venus y Urano, al revés (decisiones 137 y 138).
   La Tierra va inclinada 23.44° también de cerca. La estación de cada eje es la de mediados de diciembre de
   2026, la fecha con que abre la parada 2.
7. Las notas que van a forja se guardan como versión nueva (PROMPT_RELEVO_v2.md), sin sobrescribir la
   anterior.

## 3. Decisiones que siguen siendo mías

No elijas por mí: tráeme cada una con su costo medido.

- Las decisiones a–e de «Earth from Moon» y las cinco que su IA anterior nunca me confirmó: están en
  forja\SPEC.md\PROMPT_RELEVO_v2.md, secciones 1 y 3, y hoy aplican a la parada 2 de este archivo. La más
  visible: a 1280×720 y 1 día/s la parada 2 da 29.9 FPS, bajo los 30 de su SPEC (decisión b).
- Las cifras marcadas `// VERIFICAR` (lista al final de DECISIONES.md). Las estaciones de los planetas son
  aproximadas.
- Al «Viajar a» un planeta desde la parada 3, la cámara llega desde arriba del plano de las órbitas y lo ve
  desde su polo: Júpiter y Saturno muestran sus bandas como círculos. Es fiel, pero menos familiar. Girar la
  escena al visitar un planeta, como en las paradas 1 y 2, lo mostraría de perfil; no lo he aprobado.

## 4. Línea base

Commit 8cceba5 o posterior, Chrome y Edge sin ventana, Intel UHD integrada, con la GPU libre:

- `node tests/smoke.mjs`: 116 de 116, con el autodiagnóstico en 58 de 58. `--estatico` corre solo las
  revisiones estáticas.
- `node tests/luna.mjs`: 24 de 24 en Chrome; `node tests/luna.mjs --navegador=edge --sin-capturas`: 22 de 22.
- Memoria por fotograma en la parada 2 (12a): unos 1.3 KB el código propio.
- FPS de la parada 2, con `node tests/fps-luna.mjs <ruta a forja\SPEC.md\earth_from_moon.html>`:
  a 1280×720, unos 57 a 1×, 42 a 10 000× y 30 a 1 día/s; a 1920×1080, 57, 32 y 24.

Una mejora es un cambio medido contra estas cifras en las mismas condiciones.

## 5. Trabajo abierto

1. Fase 6 del prompt maestro: audio (hoy el botón está desactivado), teclado, pantallas angostas,
   degradación automática y README.md. «Acerca de y fuentes» ya existe.
2. Fase 7: la auditoría de la sección 14 y el reporte final de la sección 15.
3. Celular: hoy no está adaptado. La interfaz se probó de 1024×600 para arriba, la parada 2 se maneja con
   teclado y el táctil no está verificado, y la parada 2 es pesada para un teléfono. Para abrirla en otro
   equipo habría que publicarla.
4. Sin verificar: una GPU dedicada, Firefox, Safari y pantallas táctiles.
5. Detalles conocidos: al arrancar el vuelo de la parada 1 a la 2, el punto de la Luna salta a su posición
   de la parada 2 (decisión 132); el ritmo al que giran los planetas sobre sí mismos es ilustrativo y el
   panel lo declara.

## 6. Lo que ya se aprendió y qué pasó

- La unión de «Earth from Moon» prefija sus ids con `luna-`. Un id que ya trae el prefijo no debe pasar
  por `$()`: así se rompió el plegado de la telemetría (decisión 123).
- En un vuelo con la escena girando, el destino de la cámara tiene que girar con ella, y el plano cercano
  se calcula después de mover la cámara, o la Tierra sale del encuadre o se recorta (decisión 136).
- Un fundido que cuenta tiempo por cuadro tiene que empezar a contar cuando el elemento ya se muestra: a 1
  FPS, la Luna no aparecía (decisión 135).
- OrbitControls 0.187 captura el puntero: apaga los controles antes de lanzar punteros sintéticos.
- Venus y Urano giran al revés: su polo norte de la IAU es el opuesto al de la regla de la mano derecha.

## 7. En este equipo

- Windows, con Chrome y Edge; Firefox no está instalado.
- La GPU integrada se comparte con otras sesiones que lanzan su propio Chrome sin ventana. Antes de medir
  FPS, comprueba que esté libre. No cierres ningún proceso chrome o node sin seguir antes su cadena de
  procesos padre hasta un comando tuyo.
- Lanza las corridas largas en segundo plano, una sola a la vez. Si detienes una tarea de fondo, revisa que
  no siga viva la shell de adentro.
- Un commit por fase, con la línea de coautoría que indique tu entorno.

## 8. Qué entregar

- Al principio y sin adornos: las decisiones que tomaste por mí y lo que quedó parcial o sin verificar.
- La salida real de las pruebas desde el commit final, y una tabla de antes y después contra la línea base.
- Qué paradas tocaste, y cómo queda la demostración de principio a fin.
