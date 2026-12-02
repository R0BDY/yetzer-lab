<contexto>
Estás construyendo Chamaeleo Mechanica, un estudio anatómico interactivo en Three.js de un camaleón mecánico, entregado como un solo `index.html` autocontenido.

Empiezas sin nada más que este mensaje: sin código previo, sin imágenes de referencia y sin otros archivos. Un modelo anterior ya construyó esta pieza una vez, a partir de la primera versión de este brief. No puedes ver esa construcción, así que lo que midió, lo que funcionó en ella y en qué se quedó corta está escrito en este brief. Tu trabajo es construirla de nuevo desde cero y hacerla claramente mejor.

El resultado se juzga igual que la primera construcción, y frente a ella, por tres cosas: el checklist de aceptación de la sección 3, cómo se ve la pieza en una grabación de pantalla de cinco segundos y si los mecanismos son fieles a cómo funciona de verdad un camaleón. Por eso el oficio visual y la verificación real importan más que lo rápido que termines.

Después de la primera construcción se añadieron a este brief cinco tipos de texto, y cada uno lleva su etiqueta. El texto sin etiqueta es el brief original.

- "Corregido tras la primera construcción" marca una corrección que la primera construcción demostró. Síguela.
- "Nuevo en esta versión" marca un requisito añadido para definir qué significa mejor. Síguelo.
- "Primera construcción" marca un dato sobre esa construcción: lo que midió o cómo se hizo. Cuando describe una convención, como los presets de cámara, respétala para que las dos construcciones se puedan comparar.
- "Observado" marca algo que se vio en las imágenes de la primera construcción o en fotografías del animal real. Úsalo para juzgar tus propias imágenes. No anula ningún número de este brief.
- "Sugerido" marca un consejo que puedes ignorar.

Las secciones A a H del checklist y las tomas de evidencia 1 a 12 son, palabra por palabra, las del brief de la primera construcción, de modo que las dos construcciones puedan compararse punto por punto. La sección I y las tomas 13 a 16 son nuevas.

Esto pretende ser una pieza de exhibición. Ve mucho más allá de una implementación básica: construye cada mecanismo y cada interacción que describe la especificación, y pon un esfuerzo real en cómo se ve y cómo se mueve.
</contexto>

<como_nos_comunicamos>
Escríbeme en español (preguntas, notas de avance, el informe final). El código, los comentarios, el texto de la interfaz y las etiquetas dentro de la escena van en inglés.
</como_nos_comunicamos>

<decisiones_abiertas>
La primera construcción dejó tres decisiones abiertas, y me corresponde a mí tomarlas. Cada una tiene un valor predeterminado, que es lo que este brief ya dice. Pregúntame por las tres una sola vez, en tu primer mensaje, y empieza a trabajar sin esperar. Si respondo después, aplica la respuesta en ese momento. En el informe final, di qué valores predeterminados usaste.

1. ¿En qué máquina se juzgan los cuadros por segundo? Valor predeterminado: lo que dice A3, "la GPU de una laptop". Mide en la GPU real que tengas y nómbrala. Evidencia: la primera construcción se midió en gráficos integrados Intel UHD (Comet Lake) a 1920×1080 y alcanzó de 17 a 19 fps a calidad completa y alrededor de 29 fps después de su regulador de calidad. A3 pide 55.
2. ¿Puede el regulador de calidad bajar de pixel ratio 1? Valor predeterminado: no. Se detiene en 1, como dice 2.3. Evidencia: esa prueba ya corrió con pixel ratio del dispositivo 1, así que los dos pasos de pixel ratio del regulador no tenían nada que bajar. Forzada a pixel ratio 0.5, una cuarta parte de los píxeles, la página alcanzó 60 fps. No se midió nada entre 1 y 0.5.
3. ¿Mantener la postura de 2.5, o bajar al animal? Valor predeterminado: mantenerla, con la parte superior de la rama 0.33 por debajo de la línea de la columna, ±10%. Evidencia: al construirse con 0.33, el vientre de la primera construcción quedó 0.176 SVL por encima de la rama, un poco más de tres diámetros de rama, y sus patas se leían como zancos. (SVL, de la punta del hocico a la cloaca, es la unidad de 2.5.) En tres fotografías de machos en reposo (sección 7) el vientre queda cerca de la rama, con las patas plegadas. No se encontró ninguna fotografía de un macho caminando, así que las fotografías no lo resuelven. Con el valor predeterminado, la forma de las patas tiene que curar los zancos por sí sola (I2).
</decisiones_abiertas>

<entorno>
- Si tienes un sistema de archivos y un shell (por ejemplo Claude Code), trabaja en el directorio actual y crea `index.html` en su raíz.
- Si estás en un entorno tipo chat sin acceso a mi carpeta, el entregable es el propio archivo `index.html`: lo descargaré y lo abriré localmente en Chrome. Además, previsualízalo o publícalo solo si ahí carga sin cambios.
- Si tu entorno no puede acceder al CDN, instala la misma versión de Three.js desde npm y prueba contra esa copia local, pero conserva las URL fijadas del CDN en el archivo entregado.
- Este brief no viene acompañado de imágenes de referencia. La sección 2.5 da todos los números en palabras, y la sección 7 describe lo que muestran las fotografías del animal real, con enlaces a ellas. Si tu entorno puede abrir páginas web, mira esas fotografías antes de modelar cualquier cosa. Descarga un archivo solo después de que yo diga que sí. Si llego a adjuntar imágenes o a ponerlas en `refs/`, míralas primero.
- Si este brief es un archivo en el espacio de trabajo, es la fuente de verdad: vuelve a leer la sección pertinente al inicio de cada hito. Si lo recibiste solo como mensaje de chat y tienes un sistema de archivos, primero guárdalo tal cual como `BRIEF.md`.
- Mantén las herramientas temporales (scripts de captura y de medición, sus dependencias, su salida de trabajo) en una sola carpeta, ya sea ignorada por git dentro del proyecto o la carpeta temporal que te dé tu entorno, y nunca escribas en ningún otro lugar del disco. Las evidencias de la sección 5 no son temporales.
- Nuevo en esta versión: si la carpeta de trabajo ya contiene un `index.html`, un `PROGRESS.md` o un `checks.json` de otra construcción, no los adoptes ni los sobrescribas. Avísame y trabaja en una subcarpeta nueva y vacía.
</entorno>

<especificacion>

## 2. Especificación

### 2.1 Qué es esto

Chamaeleo Mechanica es un estudio anatómico interactivo en Three.js de un camaleón mecánico. No es un robot con forma de lagarto. Cada estructura biológica de un camaleón real se traduce en un mecanismo funcional, y las tres habilidades emblemáticas del animal (el cambio de color fotónico, los ojos de torreta independientes, la lengua balística) se reconstruyen cada una como una máquina que de verdad funciona en pantalla.

Materiales: porcelana marfil, titanio pulido y cepillado, oro rosa, latón, esmalte negro, cristal de zafiro ahumado, vidrio fotónico ultradelgado grabado al ácido, vidrio ámbar.

Atmósfera: un instrumento científico perdido de un museo imposible. Paciente, preciso, inquietante, capaz de una violencia repentina en un solo cuadro. Debe sentirse como una colaboración entre un museo de historia natural, un relojero suizo, un laboratorio de fotónica y un fabricante de instrumentos científicos de lujo. Primera reacción: "Es hermoso." Segunda reacción: "Espera… así es como funciona de verdad un camaleón." Cualquier tramo de cinco segundos de grabación de pantalla, desde cualquier ángulo, debería merecer publicarse.

### 2.2 Prioridades

Cuando el tiempo, el rendimiento o la complejidad obliguen a sacrificar algo, protege lo siguiente, en este orden:

1. Se lee como un camaleón: silueta, proporciones, postura, piel en todo el animal.
2. Corre limpio: sin errores ni advertencias en la consola, con una tasa fluida de cuadros por segundo.
3. Los tres mecanismos emblemáticos funcionan y son veraces: piel fotónica, ojos de torreta, lengua balística.
4. Los cinco modos funcionan de principio a fin.
5. Detalle a escala macro.

Recorta desde abajo. Nunca entregues un esbozo sin terminar: si algo no está terminado, déjalo fuera de la escena y del HUD y enlístalo en el informe.

### 2.3 Entregable y restricciones técnicas

- Un solo `index.html` autocontenido (CSS en línea y un solo `<script type="module">` en línea). Debe funcionar al abrirse directamente desde disco y al servirse con un servidor estático. Corregido tras la primera construcción: el archivo puede generarse a partir de archivos fuente separados mediante un pequeño script de construcción, siempre que el archivo entregado sea autocontenido y que los archivos fuente y el script permanezcan en el repositorio.
- Three.js r187 mediante un import map, fijado exactamente:
  `"three": "https://cdn.jsdelivr.net/npm/three@0.187.0/build/three.module.js"` y `"three/addons/": "https://cdn.jsdelivr.net/npm/three@0.187.0/examples/jsm/"`.
- Ninguna otra biblioteca. Sin modelos, texturas, fuentes tipográficas ni archivos HDR externos. Toda la geometría es procedural y todas las texturas se generan en canvas.
- `WebGLRenderer` (WebGL 2), no WebGPU, de modo que los addons de posprocesamiento de abajo se apliquen tal cual.
- Usa la API de esta versión exacta, no la de tu memoria. Ejemplo: en r187 `iridescenceThicknessRange` está obsoleto en favor de `iridescenceThicknessMinimum` e `iridescenceThicknessMaximum`, y una advertencia de obsolescencia cuenta como advertencia de consola. Cuando tengas dudas, lee la documentación o el código fuente de r187. Corregido tras la primera construcción: otras dos API escriben una advertencia de consola en esta versión. `THREE.Clock` advierte que está obsoleto, así que usa `THREE.Timer`. `PCFSoftShadowMap` advierte que fue eliminado, así que usa `PCFShadowMap` con un radio de sombra.
- `MeshPhysicalMaterial` para toda superficie visible del animal.
- Presupuesto de rendimiento: objetivo de 60 fps a 1920×1080 en una laptop moderna. Pixel ratio limitado a 2. Como máximo 300 draw calls y 1.5 millones de triángulos en modo Museum. Las piezas repetidas se instancian (escamas, dientes de engranaje, remaches, segmentos de costilla, perforaciones, fuelles). Transmisión en un máximo de 6 mallas protagonistas (elementos de lente, vidrio ámbar). Sin asignar geometría ni objetos dentro del bucle de cuadros. Si el tiempo promedio por cuadro se mantiene por encima de 20 ms durante 2 s, baja la calidad por pasos (oclusión ambiental apagada, luego pixel ratio 1.5, luego 1) en lugar de perder cuadros. Corregido tras la primera construcción: después de pixel ratio 1, un cuarto paso reemplaza el vidrio transmisivo por un vidrio transparente simple equivalente. En una pantalla que ya está en pixel ratio 1, los dos pasos de pixel ratio no hacen nada, así que el regulador no es un plan para una GPU lenta (consulta las decisiones abiertas 1 y 2). Nuevo en esta versión: cuando la URL lleva algún parámetro de 2.15, el regulador espera 10 s después de la línea `READY` antes de dar su primer paso, y todas las tomas de evidencia se hacen dentro de esos 10 s, de modo que las tomas siempre muestran la calidad completa. Una página abierta sin parámetros no se retrasa.
- Primera construcción, medida en gráficos integrados Intel UHD a 1920×1080 y con pixel ratio del dispositivo 1: de 17 a 19 fps a calidad completa, alrededor de 29 fps una vez que el regulador apagó la oclusión ambiental y cambió el vidrio, y 60 fps al forzarla a pixel ratio 0.5. El tiempo de script fue de 5.6 ms por cuadro, así que su límite era el fill rate, no los draw calls ni el script. La prepasada de transmisión fue su función más cara: dibuja otra vez la escena opaca, y dejar fuera de ella los conjuntos instanciados quitó alrededor de 1.2 millones de triángulos por cuadro. Además solo muestra objetos opacos a través del vidrio, así que una pieza con transmisión colocada detrás de otra no se ve. Nuevo en esta versión: trata el fill rate como un dato de diseño desde M0. Mide el estudio vacío con una primera versión de la cadena de post-proceso antes de construir cualquier otra cosa, haz que cada pasada a pantalla completa justifique su lugar y decide cómo se dibuja el vidrio antes de construir los ojos y el corazón.
- Nuevo en esta versión, cómo se miden los cuadros por segundo: abre el modo Museum a 1920×1080, espera a que el regulador se haya asentado y luego promedia durante al menos 10 s. Informa la cifra a calidad completa, la cifra asentada y los pasos del regulador que estaban activos. A3 se juzga con la cifra asentada. Primera construcción: tomó seis muestras de 2 s cada una, empezando 2 s después de la carga, de modo que abarcaron los pasos del regulador: la primera dio la cifra a calidad completa y la última la cifra asentada.
- Totalmente responsivo, diseñado primero para 1920×1080. Maneja el cambio de tamaño, se pausa cuando la pestaña está oculta y muestra un mensaje legible si WebGL 2 no está disponible.
- Un estado de carga mínimo y elegante mientras corre la construcción procedural.
- Un favicon SVG en línea como URI de datos, para que un servidor estático nunca registre un 404.

### 2.4 Renderizado e iluminación

- Un estudio de fotografía de museo. Fondo de ciclorama sin costuras en un gris cálido oscuro y neutro (no negro puro, no azul). Una luz principal suave y rasante que se mueve lentamente, de modo que los brillos recorran el metal, el vidrio y la porcelana y la iridiscencia respire. Una luz de relleno suave, una luz de contorno, y sombras de contacto suaves sobre la rama y el fondo.
- La iluminación basada en imagen es necesaria para que el metal y el vidrio se lean. Construye un pequeño entorno de estudio procedural (paneles tipo softbox) y conviértelo con `PMREMGenerator`.
- Post-proceso, contenido: `RenderPass`, oclusión ambiental sutil (`GTAOPass`), bloom solo en componentes emisivos, `OutputPass`, luego SMAA o FXAA, más una viñeta extremadamente tenue. Sin aberración cromática, sin grano de película, sin destellos de lente. El bloom debe ser verdaderamente selectivo: el corazón de ámbar tiene bloom, y los brillos especulares del metal y de las escamas no. La cadena se puede armar a mano en lugar de pasar por `EffectComposer` cuando eso ahorre pasadas a pantalla completa, siempre que las pasadas sean las que aquí se nombran. Primera construcción: bastó con oclusión ambiental calculada solo desde la profundidad y a media resolución, el bloom se hizo selectivo renderizando la capa emisiva en su propia máscara con prueba de profundidad, y `NeutralToneMapping` mantuvo la porcelana de color marfil.
- Mapeo de tonos y exposición elegidos para que la porcelana se lea como marfil, ni gris ni quemada.
- Carácter de los materiales: porcelana con una sutil capa de barniz transparente. Esmalte negro profundo y brillante. Oro rosa y latón para articulaciones, varillajes, resortes y piezas de precisión. Titanio cepillado para la estructura portante. Zafiro ahumado para la óptica. Vidrio ámbar para el corazón. Biseles diminutos, aristas maquinadas, cabezas de tornillo, cojinetes de rubí, juntas, marcas de medición grabadas.
- No es steampunk. Nada de engranajes al azar: cada engranaje pertenece a un tren de engranajes con nombre, con un motriz y una carga, los engranajes que engranan giran en sentidos opuestos, y las velocidades siguen el número de dientes.

### 2.5 Anatomía: proporciones y silueta

Especie de referencia: el camaleón pantera (Furcifer pardalis). Los números de abajo son la verdad de referencia numérica en vista lateral. La sección 7 describe lo que las fotografías muestran de la superficie, la postura y el color. Si te proporciono imágenes de referencia (adjuntas al mensaje o en `refs/`), estúdialas antes de modelar.

Unidad: SVL (de la punta del hocico a la cloaca) = 1.00. Primera construcción: este brief no fija ningún tamaño real, y sus self-tests trataron una milésima de SVL como un milímetro. La estación `s` recorre el cuerpo desde la punta del hocico (0) hasta la cloaca (1). Son valores de partida, ±10%, que hay que afinar a ojo contra las fotografías de la sección 7:

| Estación s | Qué | Alto (del lomo al vientre) | Ancho |
|---|---|---|---|
| 0.00 | punta del hocico, roma | 0.05 | 0.04 |
| 0.16 | centro del ojo | 0.20 | 0.13 (0.19 de extremo a extremo de las torretas) |
| 0.27 | ápice del casco, una cuña baja 0.08 por encima de la ceja | 0.30 | 0.11 |
| 0.34 | nuca (sin cuello delgado: la cabeza se funde con los hombros) | 0.24 | 0.11 |
| 0.60 | punto de alto máximo del tronco | 0.36 | 0.15 |
| 0.92 | pelvis | 0.20 | 0.10 |
| 1.00 | cloaca y base de la cola | 0.14 | 0.08 |

La línea de la columna es la línea horizontal de referencia de la vista lateral, más o menos a la altura de la línea de la boca. Es una referencia de dibujo, no la columna de titanio de 2.10. Lectura de la primera construcción, que sigue el contorno de la sección 6: en el punto más profundo del tronco, el lomo queda 0.206 por encima de la línea de la columna y el vientre 0.154 por debajo.

- Tronco: comprimido lateralmente como una hoja (alrededor de 2.4 : 1), lomo arqueado con su cima en s ≈ 0.58, vientre suavemente convexo.
- Cabeza: 0.30 de largo. Torretas oculares de 0.10 de diámetro, que sobresalen 0.03 más allá de la mejilla. La línea de la boca va desde la punta del hocico hacia atrás hasta debajo del ojo. Una pequeña cresta gular bajo el mentón. Nuevo en esta versión: la cresta gular es una fila baja de conos pequeños en la línea media bajo el mentón, ninguno más alto que los dientes de la cresta dorsal. Las "púas colgando de la mandíbula" de la lista de abajo son puntas largas en el borde de la mandíbula, y siguen prohibidas.
- Cola: 1.35 de largo medida a lo largo de su curva, es decir, más larga que el cuerpo. Es la continuación del cuerpo, no un añadido. Sale de la pelvis alineada con el lomo, con 0.14 de alto en su base (alrededor de 0.38 del alto máximo del tronco), y se adelgaza suavemente hasta 0.012 en la punta. Pose de reposo: el primer ~36% es un arco amplio de entrada que se dirige hacia atrás y hacia abajo. El resto es una espiral plana en el plano sagital, de aproximadamente 0.28 de ancho, que cuelga al lado de la rama y por debajo de ella, con cada vuelta anidada dentro de la anterior y una separación de alrededor del 20% del grosor local. Corregido tras la primera construcción: una espiral que estuviera exactamente en el plano sagital atravesaría la rama. La primera construcción giró el plano de la espiral 17° alrededor de la base de la cola y colgó la espiral del lado que se ve desde `cam=side`. Haz lo mismo.
- Patas: cuatro, esbeltas pero no delgadas como alambre. Segmentos superior e inferior de ≈ 0.19 cada uno, con ≈ 0.05 de grosor arriba que se adelgaza hasta 0.03. Hombros en s ≈ 0.40 y caderas en s ≈ 0.90, en la parte baja del flanco. Las patas se mantienen bajo el cuerpo, con los codos apuntando hacia atrás y las rodillas hacia adelante.
- Pies: dos haces de dedos opuestos que abrazan la rama como tenazas. Los pies delanteros tienen 3 dedos internos y 2 externos, y los traseros 2 internos y 3 externos. Cada dedo termina en una pequeña garra.
- Cresta dorsal: una hilera baja y aserrada, con dientes de ≈ 0.015 de alto en los hombros que se van achicando hacia la cola.
- Percha: una rama delgada, de 0.055 de diámetro, con su parte superior 0.33 por debajo de la línea de la columna, sobre un discreto soporte de latón. Se extiende al menos 1.8 por delante del hocico (espacio para el ataque) y 0.3 por detrás de los pies traseros (espacio para que la cola se enrolle). Consulta la decisión abierta 3.

Formas conocidas en que este brief sale mal, vistas en intentos anteriores a la primera construcción. Evítalas todas: un cuerpo con forma de huevo o de cúpula; una cola delgada y corta pegada en la parte baja de la grupa; un casco del tamaño de una vela o una cabeza con forma de pico; escamas como cuentas o esferas; piel solo en el torso; patas de alambre con garras de pájaro paradas sobre la rama en lugar de agarrarla; espinas dorsales sobredimensionadas; púas colgando de la mandíbula; escamas que brillan con luz propia.

Observado en la primera construcción, que marcó como aprobados todos los puntos de las secciones B a H y aun así mostró todo esto. Evita esto también: torretas oculares que son domos pálidos y desnudos con un punto oscuro y se leen como ojos saltones de juguete; patas que son tubos rectos unidos por bolas y se leen como zancos; pies que son pequeños clips de metal y se reducen a perillas en la silueta; una cabeza lisa, sin rebordes y sin cresta gular visible; escamas que lo cubren casi todo como lentejuelas, de modo que la porcelana, el titanio y el latón apenas aparecen; ventanas de corte que son rectángulos con bordes irregulares, como calcomanías; un corazón que es un resplandor naranja, rectangular y plano, como una ventana iluminada; placas de escama que a distancia macro se convierten en formas planas, de pocos polígonos y casi negras; un rojo que es solo salmón; manchones de Stress que parecen color faltante, y juntas de respiración abiertas que parecen correas doradas; una percha que es un simple cilindro sobre varillas delgadas; un fondo que se parte en pared y piso en la línea de la rama; luz pareja y plana sobre el animal; una vista de despiece en la que el tronco sigue siendo una sola masa cerrada. Estos se califican a través de la sección I. B5 cubre solo la lista de arriba.

Compuerta de silueta: `?silhouette=1` renderiza al animal y la rama en negro plano sobre blanco, en vista lateral. Antes de añadir cualquier detalle, comprueba que a 200 px de ancho sea inconfundiblemente un camaleón y que se cumplan los puntos anteriores sobre la cola, las patas y la cabeza. Itera hasta que así sea. Nuevo en esta versión: "200 px de ancho" significa la captura de 1600×900 reducida a 200 px de ancho. `silhouette=1` usa la cámara lateral salvo que `cam` diga otra cosa.

### 2.6 Construcción: un solo esqueleto paramétrico, cinco capas

Genera todo a partir de una sola definición paramétrica: una curva axial desde el hocico hasta la punta de la cola, más el perfil de alto y ancho de arriba. Coloca cada pieza muestreando esa definición. Esto mantiene las capas alineadas y hace coherente la vista de despiece. Posa la cola a partir de ángulos de articulación por segmento: calcula la espiral de reposo una sola vez y luego anima con un factor de espiral (0 recta, 1 reposo) y un objetivo de enrollado, nunca reajustando los segmentos a una espiral dibujada a mano. La sección 6 describe la arquitectura que mantuvo a la primera construcción dentro de su presupuesto.

Capas, de adentro hacia afuera:

1. Esqueleto (titanio): armazón del cráneo, vértebras, costillas, huesos de las patas, segmentos de la cola.
2. Órganos: lanzador de la lengua (garganta), oscilador ámbar (pecho), pulmones de fuelle (flancos), trenes de transmisión.
3. Actuación: microfuelles y seguidores de leva bajo la piel, y un colector capilar de latón a lo largo de la columna.
4. Cascarón portante: placas portantes de porcelana (cascarón del cráneo, casco, placas del flanco traslapadas sobre rieles deslizantes), malla flexible en el cuello y el saco gular, manguitos en las patas, anillos en los segmentos de la cola.
5. Piel fotónica: placas de escama montadas sobre el cascarón portante.

Corregido tras la primera construcción: leída al pie de la letra, la capa 3 quedaría escondida dentro del cascarón portante opaco, y ni el desvanecido de escamas de 2.12 ni las lecturas de 2.7 podrían mostrarla. Lectura de la primera construcción, que cumplió C4 y C5: los actuadores de zona, sus capilares y el colector van sobre la cara exterior del cascarón portante, justo debajo de las placas de escama, de modo que al desvanecer las escamas quedan a la vista. Cada actuador de zona se ve además a través de una pequeña ventana en la capa de escamas, rodeada por un collar de placas y cerrada por una placa agrandada que se desliza a un lado cuando la cámara se acerca lo suficiente para leer el indicador.

Cobertura de piel: las escamas cubren cabeza, cuello, tronco, patas y cola, al menos el 70% de la superficie visible en el modo Museum. Deliberadamente desnudos: la cresta del casco y los bordes de la mandíbula, las articulaciones y los nudillos, las pilas de lentes, las garras, las ventanas de corte y los huecos que se abren entre las placas del flanco al respirar. Corregido tras la primera construcción: el cascarón del párpado de 2.8 no está en esta lista, así que lleva escamas como el resto de la cabeza, y la porcelana desnuda solo corresponde al borde de su abertura. Debe leerse como una criatura con piel y con revelaciones mecánicas, no como un esqueleto con chaqueta. Corregido tras la primera construcción: los tornillos, los indicadores y las etiquetas se montan sobre el portante desnudo. Colocados entre las escamas, abrieron agujeros en el conjunto de escamas. Primera construcción: la cobertura se midió como la proporción de los píxeles visibles del animal que son píxeles de escama, en la vista actual, y fue de 78 a 80%. Observado: con esa cobertura sus materiales de instrumento casi desaparecieron. Nuevo en esta versión: este brief fija un piso para la cobertura y ningún techo, así que quédate cerca del piso y deja que I4 decida.

Placas de escama: hexágonos redondeados, delgados y ligeramente abombados (grosor de como máximo el 10% del diámetro), colocados en mosaico con un ligero traslape y orientados según la superficie. Alrededor de 0.014 de ancho en los flancos y 0.007 en cabeza, patas y cola. Entre 8,000 y 16,000 instancias en total. Primera construcción: 15,707 placas de 12 triángulos cada una se mantuvieron dentro del presupuesto de triángulos. Su abombado era del 1.8% del ancho, modelado en el shader de fragmentos, y a distancia macro se leían como octágonos planos con bordes brillantes.

### 2.7 Piel fotónica: el motor de color (pieza central)

Mecanismo real: los camaleones cambian de color ajustando el espaciado de las redes de nanocristales de guanina en las células de su piel (una red muy compacta refleja azul verdoso, una red expandida refleja amarillo, naranja y rojo), y se oscurecen con una capa de pigmento aparte (melanóforos). Traduce ambas cosas.

- Canal de color: cada escama lleva una pila de película delgada. Su matiz proviene únicamente de la interferencia de película delgada con base física (`iridescence`), con el espesor de película por escama, en nanómetros, como parámetro animado. El color base es un solo gris neutro para todas las escamas, el emisivo es cero, y nunca se escribe un matiz en un color.
- Canal de obturador: un "obturador de melanóforos" bajo cada placa, de 0 a 1, que solo escala la reflectancia neutra y la intensidad de la interferencia. Se necesita para Stress y para las muestras oscuras. Nunca puede añadir matiz. Lectura de la primera construcción: 0 es abierto y 1 es cerrado. Una escama pálida, como las de la franja lateral y las manchas de Stress, tiene el obturador abierto, interferencia débil y una reflexión más rugosa y de banda ancha, de modo que las zonas pálidas son escamas pálidas y nunca escamas que faltan.
- Punto de partida verificado para r187 (consérvalo o mejóralo): `metalness: 1`, un color base neutro con alrededor de 30% de reflectancia lineal, `roughness` ≈ 0.2, `iridescence: 1`, `iridescenceIOR: 2.0`. Con estos valores una película de 220 nm se lee azul, de 240 a 250 verde azulado, 260 verde, 280 amarillo, 290 naranja y de 300 a 310 rojo. Fuera de 220 a 310 nm el ciclo se repite pasando por magenta y violeta, así que mantén cada estado de ánimo dentro de ese único orden. Una base brillante como espejo deslava el color, y una base dieléctrica simple lo deja demasiado tenue. Corregido tras la primera construcción: los matices son los indicados, pero con la base de 30% el extremo rojo es pálido. La primera construcción obtuvo esta tabla leyéndola de vuelta desde su propio shader, como espesor de película en nm, luego matiz a incidencia normal, luego matiz con la vista a 60°: 200 nm, 299°, 12°; 210 nm, 251°, 338°; 220 nm, 210°, 306°; 230 nm, 196°, 263°; 240 nm, 181°, 217°; 250 nm, 166°, 203°; 260 nm, 133°, 189°; 270 nm, 83°, 174°; 280 nm, 59°, 159°; 290 nm, 40°, 117°; 300 nm, 19°, 77°; 310 nm, 354°, 57°; 320 nm, 334°, 43°. En su tarjeta de calibración, las muestras de 300 y 310 nm se veían salmón y rosa, y su Display se leía cobre y azul. Mide tu propia tira antes de prometer los rojos saturados de Display, y elige cada estado de ánimo y cada muestra a partir de tu tabla medida.
- El espesor por instancia no viene integrado: `MeshPhysicalMaterial` lee el espesor de un uniform. Un patrón que funciona en r187:

  ```js
  material.onBeforeCompile = (sh) => {
    sh.vertexShader = sh.vertexShader
      .replace('#include <common>', '#include <common>\nattribute float aFilm; varying float vFilm;')
      .replace('#include <begin_vertex>', '#include <begin_vertex>\nvFilm = aFilm;');
    sh.fragmentShader = sh.fragmentShader
      .replace('#include <common>', '#include <common>\nvarying float vFilm;')
      .replace('#include <lights_physical_fragment>',
        THREE.ShaderChunk.lights_physical_fragment.replace(
          'material.iridescenceThickness = iridescenceThicknessMaximum;',
          'material.iridescenceThickness = vFilm;'));
  };
  ```

  Flujo de datos recomendado: atributos estáticos por instancia (id de zona, fase dentro de la zona, variación aleatoria) más un pequeño arreglo de estado por zona (espesor, obturador) que se actualiza en cada cuadro y se lee en el shader. Así, una onda de color cuesta alrededor de cien escrituras de uniforms, no dieciséis mil escrituras de atributos.
- Calibración: `?calib=1` muestra una tira de placas que recorre paso a paso el rango de trabajo. Construye tu tabla de espesor a color a partir de la salida real del shader, y su inversa para Camouflage. Primera construcción: su tarjeta avanzaba de 200 a 320 nm en pasos de 10 nm, en cuatro filas de valor de obturador (0, 0.40, 0.80 y 0.95), con el espesor y el tono medido impresos bajo cada placa. Leyó la tarjeta a incidencia normal para la tabla, y otra vez promediada sobre todas las orientaciones para el color de cuerpo entero que Camouflage invierte. Sus estados de ánimo se mantuvieron entre 226 y 297 nm.
- Los ángulos rasantes deben desplazar visiblemente el matiz hacia el azul cuando la cámara orbita. Esto se desprende de la física. No lo falsees ni lo suprimas.
- Zonas: en cada lado, al menos 24 en el tronco (por ejemplo 12 bandas axiales × 2 filas), más al menos 4 en la cabeza, 8 en la cola y 2 por pata. Cada zona tiene un actuador, un microfuelle y seguidor de leva cuya extensión fija el espaciado de la red. El espesor mostrado sigue al actuador con retraso (constante de tiempo ≈ 0.4 s, con ligera variación entre zonas). El color nunca se fija directamente.
- Ondas: un cambio de estado de ánimo empieza en la cabeza y viaja hasta la punta de la cola a alrededor de 0.8 SVL por segundo. Las patas siguen a su punto de unión con un retraso adicional, y los flancos izquierdo y derecho van ligeramente desfasados. Nunca es un tinte global.
- Patrón: barras verticales estilo pantera a lo largo del tronco, una franja lateral pálida a medio flanco, y manchas en cabeza y patas. Todo ello se produce con desplazamientos por zona y por escama en espesor y obturador (el patrón es un mapa de fase), con una intensidad que depende del estado de ánimo.
- Estados:
  - Calm: verdes fríos y verdes azulados, deriva lenta.
  - Camouflage: se aproxima a la muestra de fondo seleccionada. Ofrece seis muestras dentro de la gama alcanzable. El fondo toma el color de la muestra. Primera construcción: los cafés y los rojos no eran alcanzables como colores de cuerpo entero dentro de su rango de trabajo de 226 a 297 nm, así que sus seis muestras fueron verdes, verde azulado, ocre y azul.
  - Display / Courtship: naranjas, rojos y azules saturados, con bandeado marcado y ondas más rápidas.
  - Stress: oscuro, desaturado, de alto contraste (obturadores casi cerrados, franja y manchones pálidos), con una respiración más amplia y más rápida. Observado en la primera construcción: los manchones pálidos se leían como color faltante y no como patrón.
- Lecturas: el actuador de cada zona lleva una etiqueta grabada al ácido con el espaciado de la red en vivo, en nanómetros, legible a distancia macro y que coincide con el valor del shader. Usa etiquetas de textura de canvas, actualizadas como máximo 10 veces por segundo y solo para las zonas cercanas a la cámara.

### 2.8 Cabeza

**Conjuntos ópticos de torreta.** Dos torretas cónicas independientes, cada una sobre su propio cardán de dos ejes (guiñada ±90°, cabeceo ±45°). Cada una tiene un cascarón del párpado cónico, de porcelana y titanio, con una diminuta abertura central; una lente exterior de zafiro ahumado, que es el elemento de enfoque, igual que la córnea real; detrás de ella una lente negativa, como en el ojo real del camaleón; un diafragma de iris en miniatura; anillos de enfoque concéntricos de latón; y elementos reflectantes internos. Los ojos exploran de forma independiente: cada uno hace sus propias sacadas rápidas y sus pausas, nunca en sincronía. Al detectar una presa, ambos giran rápido hacia ella y convergen, y los anillos de enfoque rotan para medir la distancia por enfoque. Muestra la distancia medida en la escala grabada de un anillo. Los reflejos internos se desplazan con el paralaje de la cámara porque la pila de lentes es geometría real apilada. Los ojos nunca brillan como LEDs. Corregido tras la primera construcción: el cascarón del párpado lleva escamas (consulta 2.6). Al dejarlo desnudo, se leía como un domo pálido con un punto. Primera construcción: con la transmisión activada, la lente negativa no se podía ver a través de la córnea, porque la pasada de transmisión solo muestra objetos opacos a través del vidrio. Nuevo en esta versión: dibuja la pila de lentes de modo que cada elemento pueda verse desde afuera.

**Casco y carcasa craneal.** Un casco delgado de porcelana sobre una celosía de titanio. Unas ventanas de corte estrechas revelan el tren de transmisión del cardán de los ojos (microengranajes, cojinetes de rubí, varillajes) y el montaje del lanzador de la lengua. En el armazón interno van grabadas diminutas marcas de referencia anatómica.

**Mandíbula.** Con bisagra de precisión, con un fino borde aserrado (microaserrado, nada que cuelgue), labios de esmalte negro, y un pequeño saco gular articulado que se infla unos cuantos milímetros.

### 2.9 Lanzador balístico de la lengua (el mecanismo emblemático)

Mecanismo real: la lengua se dispara con energía elástica almacenada, no con potencia muscular directa. El músculo acelerador carga lentamente unas vainas elásticas alrededor de una varilla hioidea ahusada. La liberación lanza la lengua hasta aproximadamente dos largos de cuerpo en unas cuantas centésimas de segundo, y un músculo retractor la recoge.

Piezas:

- una varilla hioidea de titanio (el proceso entogloso), ahusada en la punta, que atraviesa la garganta
- manguitos telescópicos anidados, de alambre de resorte de oro rosa y titanio, alrededor de la varilla (el almacén elástico)
- un trinquete de carga al que una leva da cuerda y que los comprime (el acelerador)
- un fiador y un pestillo de precisión que retienen la energía almacenada
- un varillaje del disparador articulado, enclavado con el sistema de convergencia de los ojos
- un carrete de retracción, un cable y un volante de inercia en miniatura (el retractor)
- una punta en bulbo pegajosa, de vidrio grabado al ácido, con una almohadilla adhesiva microlaminar

El comportamiento es una máquina de estados estricta. Las duraciones están en tiempo del animal, y cada fase tiene su propia curva temporal no sinusoidal:

| Fase | Tiempo del animal | Qué debe verse | Curva |
|---|---|---|---|
| LOAD | 1.6 s | la leva da cuerda, la uña del trinquete avanza diente por diente, los manguitos se comprimen | escalonada, como un trinquete |
| AIM | 0.5 s | las torretas convergen, los anillos enfocan, la mandíbula se abre, el hioides se desliza hacia adelante, el pestillo se arma | asentamiento con amortiguamiento crítico |
| FIRE | 0.06 s | el fiador se libera, los manguitos se descargan y se deslizan fuera del tramo ahusado, la lengua se extiende de 1.3 a 1.6 SVL hasta la presa | arranque explosivo, velocidad máxima en el primer tercio |
| STRIKE | 0.015 s | la almohadilla se aplana y forma una copa sobre la presa, y una ondulación de retroceso recorre la lengua hacia atrás | impacto, sobreamortiguado |
| RETRACT | 0.7 s | el carrete y el volante de inercia recogen, la lengua regresa con la presa, los manguitos se reasientan, la mandíbula se cierra | arranque rápido, final lento |

Todo el movimiento de la escena se deriva de un solo reloj de simulación (`simTime += dt × timeScale`). La cámara, el amortiguamiento de la órbita y el HUD corren en tiempo real. Por lo tanto, a velocidad 1/200 FIRE dura alrededor de 12 s en pantalla, y cada subevento puede inspeccionarse. La lengua es geometría preasignada gobernada por el reloj. El lanzador no puede disparar a menos que ambos ojos hayan fijado el blanco y la presa esté dentro del alcance. Corregido tras la primera construcción: congelar el reloj lo congela todo, de modo que la misma URL siempre da el mismo cuadro, y una fijación solo es verdadera cuando la geometría lo dice. En la primera construcción una animación siguió corriendo mientras `t` estaba congelado, y la bandera de fijación de los ojos llegó a activarse una vez mientras las torretas no estaban sobre el blanco, hasta que ambas cosas se corrigieron. Primera construcción: alrededor de las cinco fases cronometradas añadió dos estados sin duración fija, APPROACH antes de LOAD y SWALLOW después de RETRACT. Las torretas detectan al grillo y lo siguen desde APPROACH, y convergen y se bloquean durante AIM.

### 2.10 Mecánica del cuerpo

- Columna: una cadena de vértebras de titanio con articulaciones de rótula. Costillas de titanio delgadas y curvas que se flexionan y se abren. Finos cables de tensión a lo largo de la columna que se acortan y se alargan visiblemente en las flexiones. Una cresta dorsal de pequeñas espinas de porcelana, cada una sobre una bisagra diminuta.
- Respiración: placas de porcelana del flanco traslapadas sobre rieles deslizantes, con pulmones de fuelle de acordeón adentro. En ciclos lentos y amplios (≈ 5 s) las placas se separan ligeramente, unas membranas de latón asoman brevemente en las separaciones, el saco gular y los flancos se inflan juntos, y la raíz de la cola se desplaza. Bajo Stress el ciclo es más amplio y más rápido (≈ 2 s). El cuerpo también puede aplanarse lateralmente para captar luz.
- Balanceo y marcha: un vaivén como de hoja, con ritmo irregular, no una onda senoidal. Los pies apoyados permanecen fijos en la rama mientras el cuerpo se mueve (cinemática inversa, sin deslizamiento). Cada 12 a 20 s una pata da un paso deliberado. Solo se mueve una pata a la vez, y las otras tres permanecen bloqueadas.
- Agarre: bloqueo por tendón. Al contacto, la tensión del tendón cierra ambos haces de dedos alrededor de la rama, y la uña de un trinquete mantiene el agarre sin esfuerzo continuo. Para soltar, primero se levanta la uña del trinquete y luego se abren los dedos. Esto puede inspeccionarse en cámara lenta.
- Cola: segmentos de titanio ahusados, cada uno con su propio cable de tensión. Un resorte espiral de fuerza constante (como una cinta métrica de acero), enrollado en su interior, la enrosca de forma natural. Un trinquete de latón y una palanca de liberación le permiten mantener un agarre. Periódicamente la cola se desenrosca, se enrolla al menos 1¼ vueltas alrededor de la rama sin intersecarla, toma peso (los cables se tensan y el cuerpo se asienta ligeramente), y luego se suelta y vuelve a enroscarse. Actúa como una quinta pata.

### 2.11 Corazón: el oscilador térmico ámbar

Los camaleones son ectotermos, y su color y su temperatura corporal están estrechamente ligados. Por eso el corazón es un regulador térmico lento, no una bomba rápida. En el pecho, visibles a través de estrechas ventanas de corte en panal: cámaras de vidrio ámbar translúcido, válvulas de oro en miniatura, pistones lentos de movimiento alternativo, láminas bimetálicas de termostato que se curvan visiblemente con la temperatura, y capilares de latón que se unen al colector de la piel. Late con un ritmo de dos tiempos: lento en reposo (≈ 0.4 Hz), más rápido en Hunt y Display (≈ 1 Hz), y lo más rápido bajo Stress. Su luz es cálida, profunda y sutil, nunca neón, y el metal cercano capta tenues reflejos ámbar.

### 2.12 Modos de interacción

Las teclas 1 a 5 cambian de modo. Las transiciones duran alrededor de 1.2 s y nunca dan saltos bruscos. Primera construcción: las transiciones de modo, la cantidad de despiece, el desvanecido de escamas y el efecto fantasma de Anatomy corren en tiempo real, como la cámara, así que se completan a cualquier escala de tiempo.

1. **Museum** (predeterminado). El animal está posado en la percha, se balancea y explora con ambos ojos de forma independiente. La piel deriva en ondas suaves, la luz principal se mueve lentamente, y la cámara apenas deriva cuando el usuario está inactivo.
2. **Anatomy.** Pasar el cursor resalta y un clic selecciona (un clic, no un arrastre). El componente seleccionado permanece sólido, el resto se vuelve ligeramente transparente sin artefactos de ordenamiento, y una etiqueta muestra su nombre anatómico, su nombre mecánico, su función en una sola oración y su clase de propósito (consulta 2.13). Al menos 30 componentes son seleccionables individualmente. Un solo registro de componentes gobierna la selección, las etiquetas y la vista de despiece. Primera construcción: tenía unos 90 componentes seleccionables. Un clic selecciona un componente, el nombre de un sistema selecciona el sistema entero, y `select=` acepta cualquiera de los dos tipos de id.
3. **Exploded.** Los diez sistemas se separan suavemente a lo largo de ejes diseñados y siguen siendo reconocibles como un camaleón: ojos de torreta; casco y cráneo; lanzador de la lengua; columna y costillas; piel fotónica; capa de actuadores y colector; oscilador del corazón; placas del flanco y fuelles; patas y agarres; mecanismo de la cola. El movimiento es escalonado, suavizado y reversible, y un deslizador fija la cantidad. Nada de explosión caótica: debe verse como una visualización de ingeniería de alto nivel. Observado en la primera construcción: el tronco se quedó como una sola masa cerrada, y la columna, las costillas y la capa de actuación eran difíciles de encontrar (consulta I9).
4. **Hunt: ataque en cámara lenta.** Un grillo mecánico de porcelana y latón camina por la rama. Las torretas lo detectan, giran rápido hacia él y convergen. La lengua carga, apunta, dispara, impacta y se retrae con la presa, y el ciclo puede repetirse. Un indicador de fase muestra la fase actual. La órbita sigue libre mientras el movimiento continúa, y una cámara de seguimiento opcional (F) viaja junto a la punta de la lengua.
5. **Chromatic.** La piel es el tema. Botones de estado de ánimo y muestras de fondo impulsan ondas de color por todo el cuerpo. Un interruptor desvanece las escamas hasta volverlas transparentes para revelar la capa de actuadores y colector trabajando debajo.

### 2.13 Microdetalle

A distancia normal el animal se ve elegante y simple. A medida que la cámara se acerca (hasta 0.08 SVL de la superficie), el detalle va apareciendo gradualmente según la distancia: tornillos microscópicos, marcas de serie grabadas, diminutos cojinetes de rubí, cables de tensión, dientes de engranaje, lecturas del espaciado de la red en nanómetros, bisagras de escama, canales de lubricación, mecanismos de resorte, etiquetas anatómicas grabadas al ácido.

Nada es decoración al azar. Cada componente visible debe hacer una de cinco cosas, y su entrada en el registro dice cuál: transmitir fuerza; controlar movimiento; proteger otro mecanismo; medir algo; corresponder a la anatomía real del camaleón. Elimina cualquier cosa que no pueda declarar una de ellas.

### 2.14 Controles y HUD

- Órbita con amortiguamiento, zoom hasta distancia macro, clic para seleccionar. La cámara no puede bajar del piso ni meterse dentro del animal.
- Teclas: 1 a 5 cambian de modo. H oculta todo el HUD para grabar limpio. La barra espaciadora pausa la simulación. La tecla de punto avanza 1 ms de tiempo del animal. F activa o desactiva la cámara de seguimiento. Esc deselecciona.
- Siempre hay disponible un deslizador de escala de tiempo: logarítmico, desde tiempo real hasta 1/200, con lectura numérica.
- El HUD es mínimo y discreto: título, selector de modo, escala de tiempo, los pocos controles del modo actual, una línea de ayuda. Solo la pila de fuentes del sistema.

### 2.15 Test hooks

Las verificaciones automatizadas en navegador pueden leer el DOM y la consola, pero quizá no puedan ejecutar scripts dentro de la página, así que expón el estado de esta manera:

- Parámetros de URL: `mode` (`museum`, `anatomy`, `exploded`, `hunt`, `chromatic`), `mood` (`calm`, `camouflage`, `display`, `stress`), `swatch` (1 a 6), `timescale`, `t` (congela el ataque en curso en este tiempo del animal, en segundos, contado desde el inicio de LOAD), `cam` (`side`, `front`, `top`, `threequarter`, `macro-eye`, `macro-skin`, `macro-tongue`, y `macro-foot`, que es nuevo en esta versión), `explode` (0 a 1), `select` (un id de componente), `hud=0`, `silhouette=1`, `calib=1`, `debug=1`, `selftest=1`. Primera construcción: `t` solo actúa en Hunt. Reinicia el disparo y evalúa toda la escena exactamente en ese tiempo del animal, así que el cuadro es repetible. Las imágenes fijas sin `t` se toman un tiempo fijo después de la carga y son parecidas, no idénticas, de una corrida a otra. `timescale` acepta un factor (0.005) o un divisor (200), y ambos significan 1/200. `mood` y `swatch` funcionan en cualquier modo. Si se dan sin `mode`, `select` abre Anatomy, `explode` abre Exploded, y `mood` o `swatch` abren Chromatic; `swatch` por sí solo también pone el estado de ánimo en Camouflage. Un parámetro `cam` bloquea la cámara, así que la deriva en reposo nunca mueve una toma de evidencia. Nuevo en esta versión: añadir parámetros de URL para pruebas está permitido y no cuenta como añadir una función.
- Los ids de componente van en kebab-case. Los diez sistemas de 2.12 usan exactamente estos ids: `turret-eyes`, `casque-skull`, `tongue-launcher`, `spine-ribs`, `photonic-skin`, `actuator-layer`, `heart-oscillator`, `flank-bellows`, `limbs-grips`, `tail-mechanism`.
- Presets de cámara de la primera construcción. Respétalos, para que las tomas se puedan comparar. Sus coordenadas: una unidad es un SVL, el animal mira hacia +X, su lomo apunta hacia +Y, su lado derecho apunta hacia +Z, la estación s está en x = 0.5 − s, y la línea de la columna es y = 0. El campo de visión vertical es de 30°. `side` mira a lo largo de −Z hacia el punto (−0.16, −0.12, 0), desde la distancia a la que una caja de 1.62 de ancho y 0.86 de alto cabe justa en el cuadro, así que muestra el lado derecho con el hocico apuntando a la derecha. En Hunt, `side` mira hacia (0.64, −0.15, 0) y encuadra una caja de 3.08 de ancho y 0.86 de alto. `front` mira a lo largo de −X hacia (0.2, −0.08, 0) y encuadra una caja de 0.66 por 0.66. `top` mira directo hacia abajo a (−0.16, −0.1, 0.02) y encuadra una caja de 1.6 por 0.62. `threequarter` mira hacia (−0.1, −0.12, 0) desde la dirección (0.5, 0.16, 0.85), un 5% más lejos de lo que necesita una caja de 1.6 por 0.95. `macro-eye` se coloca en (0.43, 0.085, 0.285) y mira hacia (0.338, 0.05, 0.075). `macro-skin` se coloca en (−0.03, 0.045, 0.255) y mira hacia (−0.095, 0, 0.07). `macro-tongue` sigue a la maza de la lengua dondequiera que la haya puesto el disparo. En vuelo se coloca justo delante de la maza y a su derecha y mira hacia atrás a lo largo del disparo, con la maza en primer plano y la boca abierta y las torretas detrás. En STRIKE se coloca junto a la almohadilla sobre la presa. En lo demás encuadra la maza en los labios. Sin `cam`, cada modo abre con su propio encuadre, una vista de tres cuartos desplazada para no quedar tapada por el HUD, y `calib=1` encuadra la tarjeta de calibración.
- Nuevo en esta versión: cada preset de cámara encuadra a su sujeto en todos los modos, incluso con un `t` congelado. `cam=macro-foot` encuadra un pie delantero agarrando la rama, lo bastante cerca para contar sus dedos.
- `debug=1` muestra una lectura en el DOM: fps promedio, draw calls, triángulos, número de instancias, tiempo de simulación, fase de la lengua y proporciones medidas (largo de la cola / SVL, alto de la base de la cola / alto máximo, ancho de la espiral, cobertura de piel en porcentaje). Primera construcción: la lectura mostraba además la relación de profundidad a ancho a medio tronco, medida en la estación 0.60, y el nivel del regulador.
- Al cargar, registra una línea: `READY {"three":"0.187.0","drawCalls":0,"triangles":0,"instances":0}` con los números reales.
- `selftest=1` ejecuta aserciones dentro de la página sobre la lógica pura y registra `SELFTEST {"passed":0,"failed":0,"failures":[]}` con los resultados reales. Cubre al menos: proporciones dentro de la tolerancia de 2.5; adelgazamiento de la cola monótono y espiral de reposo libre de autointersección; orden y duraciones de las fases de 2.9; tiempos de llegada de la onda crecientes de la cabeza a la cola; tabla de espesores monótona en matiz a lo largo del rango de trabajo; relaciones de engranajes consistentes dentro de cada tren; pies que alcanzan la rama dentro del largo de la pata; cada malla seleccionable mapeada a una entrada del registro con una clase de propósito; emisivo en cero en el material de las escamas. Corregido tras la primera construcción: las aserciones miden geometría y tiempos leídos de vuelta desde el esqueleto (ángulos, distancias, holguras, tiempos de llegada), nunca una bandera de estado. Donde B2 da un rango, manda el rango; en lo demás manda el ±10% de 2.5.

## 3. Checklist de aceptación

Esta lista define "terminado". También es la tabla de puntuación que se usa para comparar construcciones.

**A. Corre limpio**

- A1. Abre desde disco y desde un servidor estático con cero errores de consola y cero advertencias de consola.
- A2. `selftest=1` reporta `"failed":0` con al menos 12 aserciones.
- A3. El modo Museum promedia al menos 55 fps a 1920×1080 en la GPU de una laptop. Reporta el número medido. Si tu navegador de prueba renderiza por software, dilo y no bajes la calidad para perseguir el número.
- A4. Como máximo 300 draw calls, y sin asignaciones dentro del bucle de cuadros.
- A5. Se redimensiona limpiamente hasta 390×844 en vertical sin desbordamiento horizontal, y H oculta todos los elementos del HUD.

**B. Se lee como un camaleón**

- B1. La compuerta de silueta se pasa a 200 px de ancho.
- B2. Proporciones medidas en la lectura de depuración: largo de la cola / SVL de al menos 1.2; alto de la base de la cola / alto máximo entre 0.33 y 0.45; ancho de la espiral entre 0.22 y 0.32; alto respecto al ancho a medio tronco de al menos 2 : 1.
- B3. La cobertura de piel es de al menos el 70%, con escamas en cabeza, patas y cola. Las escamas son placas, no cuentas.
- B4. Los pies abrazan la rama, y los pies apoyados no se deslizan mientras el cuerpo se balancea.
- B5. No está presente ninguno de los modos de falla conocidos que se listan en 2.5.

**C. Piel fotónica**

- C1. El matiz de las escamas proviene solo del espesor de película: color base neutro, emisivo en cero, sin bloom en las escamas, y la tira de calibración va de azul a rojo con el espesor.
- C2. Orbitar la cámara desplaza visiblemente el matiz de las escamas en ángulos rasantes.
- C3. Los cuatro estados de ánimo se distinguen claramente, y un cambio de estado de ánimo viaja visiblemente de la cabeza a la cola (un cuadro tomado a media transición muestra el frente ya cambiado y la cola todavía no).
- C4. Las etiquetas en nanómetros son legibles a distancia macro y coinciden con los valores del shader.
- C5. El interruptor de desvanecimiento de escamas revela los actuadores y el colector moviéndose al compás del color.

**D. Ojos**

- D1. Las dos torretas se mueven de forma independiente en modo Museum y convergen sobre la presa en modo Hunt, y los anillos de enfoque giran mientras miden la distancia.
- D2. Los elementos internos de la lente muestran paralaje cuando la cámara se mueve, y nada en el ojo es emisivo.

**E. Lengua**

- E1. Las fases ocurren en orden con las duraciones especificadas en tiempo real, y el lanzador no puede disparar sin fijación de los ojos.
- E2. A velocidad 1/200 FIRE dura alrededor de 12 s, y la liberación del fiador, la descarga de los manguitos, la extensión, el aplanamiento de la almohadilla y la retracción con el carrete son visibles, cada uno.
- E3. La lengua alcanza al grillo, la almohadilla se aplana sobre él, la lengua regresa con la presa, y el ciclo se repite.

**F. Cuerpo**

- F1. La respiración mueve juntos las placas del flanco, el saco gular y la raíz de la cola, y la respiración en Stress es visiblemente más amplia y más rápida.
- F2. Solo una pata da un paso a la vez, y la liberación que empieza por la uña del trinquete es visible en cámara lenta.
- F3. La cola se desenrosca, se enrolla en la rama sin intersecarla, toma peso y vuelve a enroscarse.
- F4. El corazón ámbar es visible a través de sus ventanas, late más rápido en Hunt y Display, y es la única fuente de bloom.

**G. Modos y HUD**

- G1. Las teclas 1 a 5 cambian de modo con transiciones suaves, y el deslizador de escala de tiempo funciona en todos los modos.
- G2. Anatomy: al menos 30 componentes son seleccionables, cada uno con nombre anatómico, nombre mecánico, función y clase de propósito.
- G3. Exploded: los diez sistemas se separan a lo largo de ejes diseñados, siguen siendo reconocibles y se vuelven a ensamblar.
- G4. La cámara de seguimiento y la órbita libre funcionan ambas durante un ataque.

**H. Oficio**

- H1. A distancia macro se pueden encontrar al menos 8 de los 10 tipos de detalle de 2.13.
- H2. Cada engranaje pertenece a un tren que funciona, y nada visible carece de un propósito en el registro.
- H3. La iluminación se lee como fotografía de museo: porcelana marfil, brillos controlados, sin áreas quemadas, posprocesamiento contenido.

**I. Mejor que la primera construcción** (nuevo en esta versión)

- I1. Ojos: en `?cam=side&hud=0` y `?cam=macro-eye&hud=0` cada torreta se lee como un cono de piel con escamas y una pequeña abertura. Ningún domo desnudo.
- I2. Patas y pies: en `?silhouette=1&cam=side` cada pie se ve como una masa por encima y por debajo de la rama, al menos tan ancha como la pata que lo sostiene, y no como un bulto pequeño encima de la rama. En `?cam=macro-foot&hud=0` se ven los dos haces de dedos de un pie abrazando la rama desde lados opuestos, con los conteos de dedos de 2.5. Las patas tienen forma y se afinan; no son tubos uniformes unidos por bolas.
- I3. Cabeza: en `?cam=side&hud=0` la cabeza muestra rebordes que van del hocico al casco, y una cresta gular.
- I4. Instrumento: en `?cam=side&hud=0` y `?cam=threequarter&hud=0` la porcelana, el titanio, y el latón o el oro rosa son visibles cada uno en el animal, y cada ventana de corte tiene un marco maquinado.
- I5. Corazón: en `?cam=side&hud=0` y `?mode=anatomy&select=heart-oscillator` el corazón se lee como vidrio ámbar con profundidad, y sus cámaras, válvulas y pistones se pueden distinguir entre sí. No es un panel plano iluminado.
- I6. Macro: en `?cam=macro-skin&debug=1` las placas de escama se leen abombadas y conservan su color.
- I7. Color: en `?mode=chromatic&mood=display&cam=side&hud=0` el rojo se lee como rojo, o el informe muestra la medición de calibración que prueba que no puede lograrse dentro de las reglas de 2.7. En `?mode=chromatic&mood=stress&cam=side&hud=0` el animal se lee oscuro con un patrón pálido, no como un animal al que le falta color.
- I8. Escena: en `?cam=side&hud=0` el fondo no se parte en pared y piso a la altura de la rama, y la percha y su soporte se ven diseñados. En `?cam=threequarter&hud=0` el animal tiene un lado iluminado y un lado en sombra.
- I9. Exploded: en `?mode=exploded&explode=1&cam=threequarter` cada uno de los diez sistemas se ve por separado, incluidos la columna, las costillas y la capa de actuación. Donde los sistemas lleven etiqueta, ninguna etiqueta tapa la pieza que nombra.
- I10. Los huecos que dejó la primera construcción están cerrados: las bisagras de las escamas existen como piezas registradas, la lente negativa se puede ver a través de la córnea en `?cam=macro-eye&hud=0`, y cinco segundos de cada modo se han mirado como una hoja de cuadros (sección 5).

## 4. Hitos

Trabaja en este orden. Cada hito tiene una compuerta. Verifica la compuerta en un navegador real antes de empezar el siguiente. Nuevo en esta versión: anota fps, draw calls y triángulos en `PROGRESS.md` en cada compuerta, en la misma GPU, para que un hito que cueste demasiado se corrija antes de que empiece el siguiente. Si el estudio vacío en M0 ya está por debajo de 60 fps en tu GPU, dilo en ese momento. Donde una compuerta nombre algo que construye un hito posterior, comprueba la parte que ya existe, con un sustituto si hace falta (un balanceo de prueba para B4 en M1, una primera versión de la cadena de post-proceso en M0), y vuelve a comprobar el ítem cuando llegue lo real.

| # | Hito | Compuerta |
|---|---|---|
| M0 | Andamiaje: página, renderer, entorno de estudio, fondo, rama, estado de carga, test hooks (`debug`, `cam`, la línea `READY`) | A1, y los cuadros por segundo del estudio vacío con una primera versión de la cadena de post-proceso de 2.4 |
| M1 | Esqueleto y silueta: cuerpo paramétrico, masas de la cabeza, patas con cinemática inversa sobre la rama, espiral de reposo de la cola, materiales planos | B1, B2, B4, e I1 a I3 como formas planas. No continúes hasta que pasen |
| M2 | Piel y motor de color: cascarón portante, escamas en todo el animal, material de película delgada, calibración, zonas, estados de ánimo, ondas | B3, C1, C2, C3, I4, I6, I7 |
| M3 | Vida: ojos, respiración, balanceo y pasos, agarre, comportamiento de la cola, corazón | D1, D2, F1 a F4, I5 |
| M4 | Hunt: grillo, piezas del lanzador, máquina de estados, escala de tiempo, cámara de seguimiento | E1, E2, E3 |
| M5 | Modos: registro de componentes, Anatomy, Exploded, Chromatic, HUD | G1 a G4, C4, C5, I9 |
| M6 | Oficio: detalle macro, posprocesamiento, iluminación, rendimiento | H1, H2, H3, A3, A4, A5, I8, I10 |
| M7 | Repaso completo de la sección 3, luego el informe | todos los puntos |

## 5. Conjunto de evidencias

Captura estas vistas a 1600×900 como evidencia final. Son las mismas para cada construcción, de modo que los resultados puedan compararse lado a lado.

1. `?silhouette=1&cam=side`
2. `?cam=side&hud=0`
3. `?cam=threequarter&hud=0`
4. `?cam=macro-skin&debug=1`
5. `?calib=1`
6. `?mode=chromatic&mood=display&cam=side&hud=0`
7. `?mode=chromatic&mood=stress&cam=side&hud=0`
8. `?mode=hunt&t=2.13&cam=macro-tongue&hud=0` (a medio FIRE)
9. `?mode=hunt&t=2.167&cam=side&hud=0` (STRIKE)
10. `?mode=exploded&explode=1&cam=threequarter`
11. `?mode=anatomy&select=tongue-launcher`
12. `?selftest=1&debug=1`

Nuevo en esta versión:

13. `?cam=macro-eye&hud=0`
14. `?cam=macro-foot&hud=0`
15. `?cam=front&hud=0`
16. Una hoja de 30 cuadros, seis por segundo durante cinco segundos del modo Museum en tiempo real, dispuesta en 6 columnas y 5 filas, tomada desde `?cam=threequarter&hud=0`

Guarda las 16 como PNG en una carpeta llamada `evidence`, numeradas y con el nombre de la vista. Nombres de la primera construcción para las tomas 1 a 12, que se conservan: `01_silhouette_side`, `02_side`, `03_threequarter`, `04_macro_skin_debug`, `05_calib`, `06_chromatic_display`, `07_chromatic_stress`, `08_hunt_fire`, `09_hunt_strike`, `10_exploded`, `11_anatomy_tongue`, `12_selftest_debug`. Espera la línea `READY` y luego deja que la escena se asiente antes de cada captura. Primera construcción: esperó de 2.5 a 6.5 s, lo más largo para las dos tomas de estado de ánimo.

Para I10, haz el mismo tipo de hoja para los otros cuatro modos mientras trabajas. En Hunt, baja la escala de tiempo hasta que FIRE abarque al menos tres cuadros. Conserva las hojas que cite tu informe.

Corregido tras la primera construcción, sobre la toma 8: en t = 2.13 s la lengua va en vuelo, y eso es lo que muestra esta toma. FIRE empieza en t = 2.100 s. La descarga de los manguitos en la boca ocurre justo al inicio de FIRE (en la primera construcción solo fue visible alrededor de t = 2.106 a 2.111 s) y se verifica bajo E2 a velocidad 1/200, no con esta toma.

## 6. La primera construcción

No puedes verla. Esta sección dice qué midió y qué funcionó en ella. La segunda lista de 2.5 dice en qué falló.

**Medido**

- Un solo `index.html` de 649 KB, generado a partir de módulos fuente por un script de construcción.
- De los 31 puntos de las secciones A a H, marcó 30 como aprobados. El que falló fue A3. Tuvo 58 self-tests sin ninguno fallido, y una consola limpia desde disco y desde un servidor estático en los cinco modos.
- Modo Museum: 147 draw calls, 1,452,959 triángulos y 20,392 instancias, de las cuales 15,707 son escamas. Son los totales del renderer para un cuadro, con todas las pasadas incluidas; la pasada de color principal por sí sola fue de 127 draw calls. Cobertura de piel de 78 a 80%.
- Los otros modos costaron más que Museum, el único modo para el que este brief fija presupuesto: una corrida registró 1,642,139 triángulos en Exploded a separación completa y 2,309,895 en Anatomy con un sistema seleccionado.
- Proporciones: cola de 1.350 SVL, base de la cola 0.389 del alto máximo, ancho de la espiral 0.245, alto respecto al ancho 2.40 : 1.
- Sus puntos visuales los calificó el modelo que la construyó, a partir de sus propias capturas de pantalla, y los calificó con demasiada benevolencia. Revisó el movimiento con cuadros sueltos y pruebas numéricas, nunca como metraje continuo.

**Lo que funcionó.** Conserva el enfoque a menos que tengas una razón medida para no hacerlo.

- Un solo esqueleto de unos cuantos cientos de huesos gobierna todo mediante skinning en GPU. Las piezas rígidas se fusionan en una sola malla con skinning por cada material. Las piezas repetidas se instancian por hardware y reciben el skinning en el shader de vértices a partir de la misma textura de huesos. Los cables son tubos instanciados cuyos dos extremos viajan sobre dos huesos. Por eso 20,000 instancias cuestan 147 draw calls.
- Un módulo por mecanismo, con un paso de construcción y una actualización por cuadro que recibe el tiempo de simulación. Los módulos se hablan entre sí solo a través de un único objeto de estado compartido. Un único registro alimenta la selección, las etiquetas y la vista de despiece, y cada pieza nombra su entrada del registro al crearse, de modo que el registro existe desde M1 aunque los modos que lo usan lleguen en M5. Estos contratos se escribieron en `PROGRESS.md` antes del primer módulo.
- Color: matiz solo a partir del espesor de película por escama, 92 zonas cuyo estado lee el shader desde una textura pequeña, y una tabla de calibración medida a partir de la salida del shader, con su inversa para Camouflage.
- Lengua: un solo reloj de simulación, duraciones de fase exactas, un `t` congelado que siempre da el mismo cuadro, y una lengua mecánica gruesa (eje en espiral, manguitos telescópicos, maza de vidrio). La vista macro del ataque fue la imagen más fuerte de la construcción.
- Cola: 48 segmentos, una espiral de reposo calculada a partir de un perfil de curvatura, con el plano de la espiral girado 17° alrededor de la base de la cola para que cuelgue al lado de la rama, y un enrollado de 3.1 vueltas cuya holgura respecto a la rama se probó en cada cuadro.
- Comprobación: un script que abre cada URL de evidencia en el Chrome instalado, sobre la GPU real, espera la línea `READY`, deja que la escena se asiente y guarda la captura de pantalla. Para A4, un perfilador de heap por muestreo que atribuye las asignaciones a los sitios de llamada, porque el crecimiento total del heap por sí solo era engañoso.
- Contorno: el contorno en vista lateral de abajo pasó la compuerta de silueta. Cada par es la estación s y luego la altura relativa a la línea de la columna, para el lomo y el vientre, o el ancho completo. Úsalo como punto de partida y afínalo contra la sección 7.

```text
back   (0, 0.055) (0.04, 0.072) (0.08, 0.095) (0.12, 0.118) (0.16, 0.140) (0.20, 0.166) (0.24, 0.199) (0.27, 0.216) (0.295, 0.196) (0.32, 0.166) (0.345, 0.153) (0.38, 0.160) (0.45, 0.180) (0.52, 0.198) (0.58, 0.206) (0.62, 0.205) (0.68, 0.192) (0.76, 0.165) (0.84, 0.128) (0.92, 0.092) (1.0, 0.062)
belly  (0, 0.005) (0.04, -0.008) (0.08, -0.024) (0.12, -0.042) (0.16, -0.060) (0.20, -0.072) (0.24, -0.080) (0.27, -0.084) (0.30, -0.087) (0.34, -0.089) (0.38, -0.097) (0.45, -0.120) (0.52, -0.141) (0.60, -0.154) (0.68, -0.152) (0.76, -0.140) (0.84, -0.125) (0.92, -0.108) (1.0, -0.078)
width  (0, 0.040) (0.04, 0.062) (0.08, 0.090) (0.12, 0.114) (0.16, 0.130) (0.21, 0.123) (0.27, 0.110) (0.34, 0.110) (0.40, 0.124) (0.45, 0.135) (0.52, 0.145) (0.60, 0.150) (0.68, 0.147) (0.76, 0.135) (0.84, 0.118) (0.92, 0.100) (1.0, 0.080)
```

## 7. Lo que muestran las fotografías del animal real

Este brief no trae fotografías. El modelo que hizo la primera construcción escribió estas notas después, a partir de seis fotografías de Wikimedia Commons. Son observaciones para juzgar tus propias imágenes. No pasan por encima de ningún número de este brief, aunque 2.5 te deja afinar a ojo sus valores de partida dentro de ±10%.

Las fotografías. Cada página se abrió y su licencia se leyó el 2026-11-27.

- P1. Macho de Nosy Be, de perfil sobre una rama. Charles J. Sharp, CC BY-SA 4.0. https://commons.wikimedia.org/wiki/File:Panther_chameleon_(Furcifer_pardalis)_male_Nosy_Be.jpg
- P2. Macho de Montagne d'Ambre, de perfil, tendido a lo largo de una rama gruesa, con la cola extendida. Charles J. Sharp, CC BY-SA 4.0. https://commons.wikimedia.org/wiki/File:Panther_chameleon_(Furcifer_pardalis)_male_Montagne_d%E2%80%99Ambre.jpg
- P3. Macho de Montagne d'Ambre sobre una rama delgada, con el cuerpo enroscado y la cola en espiral plana. Charles J. Sharp, CC BY-SA 4.0. https://commons.wikimedia.org/wiki/File:Panther_chameleon_(Furcifer_pardalis)_male_Montagne_d%E2%80%99Ambre_2.jpg
- P4. Cabeza de perfil, con parte de un pie delantero. Andrzej Kosiński, CC BY-SA 3.0. https://commons.wikimedia.org/wiki/File:Furcifer_pardalis_(head).jpg
- P5. Torreta ocular, muy de cerca. Su página no nombra la especie. Umberto Salvagnin, CC BY 2.0. https://commons.wikimedia.org/wiki/File:Chameleon%27s_eye.jpg
- P6. Cabeza de frente en rojo, naranja y verde. DrPrattDatta, CC BY-SA 4.0. https://commons.wikimedia.org/wiki/File:Panther_Chameleon.jpg

No se encontró ninguna fotografía de un macho caminando, del animal completo en vista frontal de tres cuartos, de coloración oscura o de estrés, del animal completo de frente, ni de la lengua extendida.

Si puedes abrir páginas web, mira de P1 a P6 antes de M1. No descargues nada sin mi sí. Son solo referencias: nada de ellas entra en `index.html`.

Lo que muestran:

1. Ojo (P4, P3, P5). En P4 y P3 la torreta es un cono cubierto de escamas pequeñas y redondeadas, con una abertura pequeña. P5 es la vista más cercana: escamas dispuestas en anillos aproximados y un anillo de escamas de color contrastante alrededor de la abertura. A ojo, en P5 la abertura mide cerca de un cuarto del ancho de la torreta. La especie de P5 no está confirmada, así que úsala para la textura, no como prueba.
2. Pies (P1, P3). Cada pie son dos haces de dedos opuestos que abrazan la rama por ambos lados, como una pinza. En P3 un pie muestra tres garras por encima de la rama y dos por debajo, y otro muestra dos por encima y tres por debajo. Los haces están cubiertos por las mismas escamas que la pata, y en P1 el haz del lado cercano cuelga más abajo que la parte inferior de la rama.
3. Postura (P1, P2, P3). En las tres el vientre queda cerca de la rama y las patas están plegadas. Las tres son poses de reposo. Sin una fotografía de un macho caminando, informan la decisión abierta 3 sin resolverla.
4. Cabeza (P4, P6, P1). Una cresta de escamas agrandadas va desde el hocico, pasando sobre cada ojo, hasta el casco, y el hocico termina en una pequeña cresta saliente. Bajo el mentón cuelga una fila de espinas cónicas pequeñas, la cresta gular, que continúa a lo largo del vientre. El labio lleva una franja pálida.
5. Piel (P1, P5). Las escamas son gránulos convexos y redondeados de tamaños mezclados, puestos uno junto a otro, con algunos más grandes repartidos entre los pequeños. Este brief pide placas delgadas solapadas y descarta las cuentas. Esa es su decisión de diseño, así que esto es contexto, no una instrucción.
6. Color (P1, P2, P6). Barras verticales oscuras y una franja pálida a lo largo del medio del flanco en P1 y P2. En P6, el rojo del animal es un rojo ladrillo saturado y naranja. El color depende de la localidad: P1 es de Nosy Be, P2 y P3 de Montagne d'Ambre.
7. Cola (P2, P3, P1). Extendida y afinándose de manera uniforme en P2. Una espiral plana y anidada de dos a tres vueltas junto a la rama en P3. Colgando, con la punta enroscada alrededor de la rama, en P1.

</especificacion>

<protocolo_de_trabajo>
**Verifica en un navegador real.** Una página 3D que pasa sus pruebas de lógica todavía puede renderizar una imagen en blanco o incorrecta, así que las capturas de pantalla son parte del trabajo. Después de cada hito, sirve la carpeta (por ejemplo `python3 -m http.server 4173`), carga la página con los parámetros de URL de 2.15, lee la consola, toma capturas de pantalla y míralas tú mismo contra los números de 2.5, las notas de la sección 7 y la compuerta de ese hito. Usa las herramientas de navegador que tengas: un navegador conectado, Playwright, o Chrome headless desde el shell (las banderas de WebGL por software como `--use-angle=swiftshader --enable-unsafe-swiftshader` bastan para las capturas de pantalla). Los cuadros por segundo se miden en una GPU real, nunca por software. Si de verdad no puedes ejecutar un navegador, dilo claramente y marca los puntos visuales como no verificados en lugar de aprobados.

**Empieza por lo que el ojo ve primero.** Nuevo en esta versión. La primera construcción gastó la mayor parte de su esfuerzo en mecanismos que son correctos y están medio escondidos. La prioridad 1 es que se lea como un camaleón, y el resultado se juzga con cinco segundos de grabación de pantalla. Resuelve I1, I2 e I3 en M1, antes de cualquier detalle.

**Busca las fallas que las pruebas no ven.** Nuevo en esta versión. En la primera construcción cada una de estas ocurrió mientras los self-tests pasaban: una pieza construida en el espacio equivocado y por eso invisible (el grillo); una bandera de estado activada mientras las piezas no estaban en esa posición (el bloqueo de los ojos); una abertura que se quedó cerrada porque el cascarón no seguía al hueso (la boca); normales invertidas en superficies de revolución; piezas de detalle que abrían agujeros en el conjunto de escamas; juntas pálidas donde las placas se solapan; un mecanismo demasiado delgado o demasiado escondido para leerse (la lengua, la uña del trinquete del agarre); una animación que seguía corriendo con el tiempo congelado; un preset de cámara que no encuadraba a su sujeto (la vista lateral en Hunt, que dejaba fuera a la presa). Revisa cada captura de pantalla buscándolas.

**No seas el único juez de tus propias imágenes.** Sugerido. La primera construcción calificó sus propias capturas y fue demasiado benévola. En cada compuerta, si tu entorno te lo permite, dale las capturas y las notas de la sección 7, y nada más, a un segundo revisor sin ningún otro contexto, pídele las tres cosas más débiles y corrígelas antes del siguiente hito.

**Míralo moverse.** Nuevo en esta versión. Para cada modo, captura cinco segundos como hoja de cuadros y mírala antes de dar el modo por terminado.

**Reparte el trabajo solo cuando existan los contratos.** Sugerido. Si usas agentes en paralelo, arráncalos después de que pase M1: un archivo de módulo por mecanismo y un integrador que sea dueño del núcleo compartido (renderer, rig, registro, reloj), del script de build y de las compuertas. Así se hizo la primera construcción.

**Trata los self-tests como verificaciones, no como la meta.** `?selftest=1` es la suite de pruebas de este proyecto. Cuando una aserción falle, corrige la causa. No borres ni relajes una aserción para hacerla pasar, porque eso ocultaría un defecto real.

**Lleva el estado en disco.** Mantén `PROGRESS.md` (estado de los hitos, decisiones tomadas, arquitectura y contratos de los módulos, fps en cada compuerta, huecos conocidos) y `checks.json` (una entrada por cada id del checklist con `not_started`, `failing` o `passing`, más la evidencia). Nuevo en esta versión: `unverified` es un cuarto estado, para un ítem que no pudiste comprobar en un navegador. `PROGRESS.md`, `checks.json` y los mensajes de commit son archivos del proyecto, y van en inglés. Si hay git, haz commit en la compuerta de cada hito. Si tu contexto se compacta o retomas en una sesión nueva, empieza por leer este brief, `PROGRESS.md` y `checks.json`, y luego carga la página una vez antes de cambiar nada.

**Mantente dentro de la especificación.** Construye todo lo que pide, por completo. Donde guarde silencio, elige la opción más simple que sirva a las prioridades de 2.2 y anota la decisión en `PROGRESS.md`. No añadas funciones que no pide.

**Sigue hasta que esté terminado.** No te detengas a pedir aprobación del plan ni entre hitos, y no termines un turno con una lista del trabajo restante o con una oferta de continuar: haz la siguiente parte. Supera los obstáculos ordinarios (un error, un tiempo de espera agotado, una herramienta que falla) diagnosticándolos y probando otra ruta. Detente solo ante un bloqueo real que me necesite, como un permiso que no puedas obtener o una contradicción en este brief.

**Limpia.** Antes del informe final, elimina los scripts temporales y los archivos temporales. Conserva las 16 evidencias, cualquier otra captura que cite tu informe, las fuentes y el script de build.
</protocolo_de_trabajo>

<definicion_de_terminado>
Habrás terminado cuando todo esto sea cierto:

1. Cada punto del checklist de aceptación de la sección 3 está verificado en un navegador, o aparece en el informe como no hecho, con la razón.
2. `index.html?selftest=1` registra `SELFTEST` con `"failed":0`.
3. La consola muestra cero errores y cero advertencias al cargar y en los cinco modos.
4. Los 16 elementos de evidencia de la sección 5 existen, y ya miraste cada uno.
5. A 390×844 no hay desbordamiento horizontal, y H oculta el HUD.
</definicion_de_terminado>

<informe_final>
Termina con un informe en español, escrito para alguien que no presenció la ejecución. Empieza por el resultado. Luego da una tabla de cada punto del checklist con aprobado, fallido o no verificado y su evidencia, las decisiones que tomaste donde la especificación guardaba silencio, las desviaciones y su porqué, los huecos conocidos, y cómo abrir la página. Añade una segunda tabla para la sección I, con la vista de evidencia de cada punto y si se cumple. Di cuáles de las tres decisiones abiertas respondí y qué valores predeterminados usaste.
</informe_final>
