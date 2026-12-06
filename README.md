# Chapas 3D 🏁

Juego de chapas en 3D con three.js: **arrastras el ratón, aparece una flecha con la fuerza y
la dirección del tiro, y sueltas**. Mete la chapa en el agujero del final de una **pista larga
nueva en cada partida**, mientras suena una **música ambiental relajante** de fondo.

![vista](https://img.shields.io/badge/three.js-r160-blue)

## Controles

| Acción | Resultado |
| --- | --- |
| Pulsar y arrastrar | Apunta: la flecha crece y pasa de verde a rojo según la fuerza |
| Soltar | Dispara la chapa en la dirección arrastrada |
| Botón **♪** | Silencia o vuelve a poner la música (se recuerda entre partidas) |
| Botón **Pista nueva** | Pista aleatoria nueva, chapa al inicio y contador a 0 |

* Cada partida tiene un **trazado distinto**: rectas y curvas amplias generadas al azar, con
  unos 50 unidades de largo. Se descartan los trazados que se pisan o que tienen curvas
  demasiado cerradas, así que siempre es jugable.
* La pista es **el doble de ancha** (6,4 unidades) y va **cerrada por muros y tapas**: la chapa
  no se puede salir del recorrido ni con rebotes ni con bandazos. Además hay una red de
  seguridad que la recoloca dentro si la física se pasa de frenada.
* Repartidos por el recorrido hay **resaltes** (montículos de asfalto elevado): la chapa **sube
  por la elevación**, pega un **salto** al coronarla, se lleva un **pequeño acelerón** en la
  dirección en la que iba y un bandazo hacia un lado, y se oye un grito de alegría **"¡iuhuuu!"**
  (voz del sistema o sintetizada, ver abajo). Mientras vuela pasa por encima de los demás
  resaltes. El HUD lleva la cuenta (**Resaltes**) y sale en la tarjeta de victoria.
* La cámara sigue a la chapa y se orienta con la pista, así que **arrastrar hacia arriba
  en pantalla siempre es "hacia delante"** por la pista.
* Los rebotes en las paredes frenan la chapa (restitución 0,55) y la pista tiene rozamiento:
  no se llega a la meta en un solo tiro.
* La música es **generada en el navegador con WebAudio** (no hay mp3): pads cálidos, bajo y
  notas de kalimba con reverb, a 64 BPM. Arranca con el primer clic o arrastre, porque los
  navegadores no dejan sonar audio sin un gesto del usuario.
* El récord de tiros y el estado de la música se guardan en `localStorage`.

## Demo online

El juego está publicado con **GitHub Pages**, sin build ni servidor:

**<https://chuchivic.github.io/juego-chapas-3d/>**

* Repositorio: <https://github.com/chuchivic/juego-chapas-3d>
* Se publica solo en cada `git push` a `main` (detalles y alternativas en [DEPLOY.md](DEPLOY.md)).
* El récord y el ajuste de música van en `localStorage`, que es **por origen**: lo que juegues en
  `file://` o en `localhost` no aparece en la versión online (y al revés).

## Cómo abrirlo

**Doble clic en `index.html`** y listo. El juego va entero dentro del HTML (el JavaScript está
en un `<script type="module">` inline), así que funciona con `file://` sin servidor ni instalar
nada. Solo necesita internet, porque three.js se descarga del CDN.

La única dependencia externa es `three` r160, resuelta con el `importmap` de `index.html`
(`https://unpkg.com/three@0.160.0/build/three.module.js`). No hay build ni `npm install`.

Si además quieres probarlo desde el móvil (misma wifi), puedes servirlo por HTTP:

```powershell
python -m http.server 8080     # si tienes Python
npx serve -l 8080              # si tienes Node
```

Y abrir <http://localhost:8080/>.

## Estructura

```
index.html        Página completa: HUD, importmap y TODO el juego en un <script> inline
styles.css        HUD, barra de fuerza y pantalla de victoria
```

Dentro del `<script>` de `index.html`:

| Bloque | Qué hace |
| --- | --- |
| `CFG` | Ajustes: ancho, rozamiento, velocidad máxima, rebote, radio del agujero… |
| `ribbonGeometry` / `wallGeometry` | Generan la pista y las paredes a partir de la spline |
| `pathControlPoints()` / `randomControlPoints()` | Trazado: tramos rectos y arcos enlazados, al azar |
| `analyzePath()` | Mide largo, radio mínimo y separación entre tramos (valida el trazado) |
| `buildTrack()` / `newTrack()` | Construyen la pista, la meta y las luces; `newTrack()` cambia de pista |
| `createChapa()` / `createArrow()` | Modelos 3D de la chapa y de la flecha de apuntado |
| `pointerToWorld()` | Convierte el ratón a coordenadas del plano de juego |
| `resolveWalls()` | Colisiones con paredes laterales y tapas de los extremos |
| `buildPotholes()` / `resolvePotholes()` | Resaltes: montículos repartidos por el recorrido y el salto que dan a la chapa |
| `terrainLiftAt()` | Altura del terreno (resaltes) en un punto: la chapa sube por encima de ellos |
| `AudioKit` / `Voice` | Efectos del tiro, música y el grito "¡iuhuuu!" (voz del sistema o sintetizada) |
| `containChapa()` | Red de seguridad: devuelve la chapa al recorrido en cada frame |
| `stepPhysics()` | Rozamiento + integración con subpasos de 1/240 s |
| `checkHole()` / `updateSink()` | Detección de la meta y animación de caída |
| `Music` | Música ambiental: `CHORDS`, `BASSES` y `MELODY` con un planificador por delante |

## Trucos de ajuste

Casi todo se toca en `CFG`, al principio del `<script>` de `index.html`:

* `friction` alto → tiros más cortos, más difícil.
* `maxSpeed` alto → tiros más potentes (más fácil llegar lejos, menos preciso).
* `holeRadius` → agujero más o menos generoso.
* `restitution` → menos rebote = más control, más rebote = más caos.

Para la pista, en `randomControlPoints()` y en `RULES` (dentro de `buildTrack()`):

* `target` → largo objetivo del trazado antes de la recta final.
* `pick(9, 15)` → radio de las curvas (más pequeño = curvas más cerradas).
* `pick(20, 44)` → ángulo de las curvas en grados.
* `RULES.minGap` → separación mínima entre tramos (subirlo si quieres pistas más abiertas).

Y para los resaltes, también en `CFG`:

* `potholeSpacing` / `potholeCap` → cada cuánto aparece uno y cuántos como máximo.
* `potholeHeight` → altura de los montículos (más alto = se nota más la elevación).
* `hopSpeed` / `hopGravity` → altura y duración del salto (más `hopSpeed` = salto más alto).
* `potholeBoost` / `potholeBoostCap` → cuánto acelera el resalte y hasta qué velocidad tope.
* `potholeKick` → fuerza del bandazo lateral que la desvía.
* `cheerGain` → volumen del grito sintetizado (0 = mudo).

### El grito "¡iuhuuu!"

Al coronar un resalte salta una voz de alegría. Hay dos maneras de que suene:

1. **Voz del sistema** (`speechSynthesis`, la del navegador): dice literalmente "¡Iuhuuu!" con
   `pitch` 1.9 (agudo, gritando). Se usa si hay alguna voz en castellano instalada; si no hay
   ninguna, se ignora.
2. **Voz sintetizada** (`AudioKit.cheer()`): un "¡iuhuuu!" de dibujos animados generado con
   WebAudio — dos dientes de sierra con vibrato que pasan por tres filtros de formantes (la boca
   va de /i/ a /u/). No necesita ningún fichero de audio y suena siempre.

Si quieres silenciar la voz del sistema y quedarte solo con la sintetizada, pon `Voice.enabled =
false` justo después de su definición. Y para quitar también la sintetizada, deja `cheerGain: 0`.

Para la música, en `Music`:

* `bpm` → tempo (más bajo = más tranquilo).
* `level` → volumen de la música (0-1).
* `CHORDS`, `BASSES`, `MELODY` → armonía y melodía; `MELODY[i] = [[tiempo_en_pulsos, nota], …]`
  con notas MIDI (60 = Do central).
