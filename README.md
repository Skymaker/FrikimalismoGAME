Un jueguecillo para pasar el rato...

# Frikibomber

Juego tipo Bomberman en 3D, jugable en AR, con caras personalizables a partir de fotos.
Cada archivo HTML lleva su CSS y JS embebidos; Three.js se carga desde CDN.

- `juego.html` — el juego.
- `editor.html` — editor de niveles: mapa 2D, vista previa 3D, reglas, aspecto (imágenes y modelos `.glb`) y gestor de assets.
- `modelos/` — todos los modelos 3D (`.glb`) para retocarlos en Blender: personaje, bomba, llama, muro, bloque, objeto, llave y salida. Ver [modelos/LEEME.md](modelos/LEEME.md).

## Probar en local

```
python -m http.server 8765
```

Abre <http://localhost:8765/juego.html> (o `editor.html`).
También está publicado en <https://skymaker.github.io/FrikimalismoGAME/juego.html>. Para jugar en el móvil (y para la AR en Android) hace falta servirlo por HTTPS.

El juego se pone a pantalla completa con el primer toque (se puede desactivar en el menú o en la pausa) y no deja ampliar con dos dedos.
En iPhone el navegador no permite la pantalla completa: hay que usar «Compartir → Añadir a pantalla de inicio» (`manifest.webmanifest`).

Controles: joystick táctil + botón de bomba, o WASD/flechas + espacio en PC (Esc pausa). En el menú está «Cómo jugar».

## Estado

Todas las fases están hechas:


1. Datos: formato de nivel, IndexedDB, exportar/importar `.zip`
2. Motor 3D: tablero, bombas, explosiones en cadena, movimiento, controles
3. Items y power-ups, llave y puerta de salida (skins por imagen o `.glb`)
4. Enemigos configurables (vagabundo, perseguidor, bombardero)
5. Caras desde foto o cámara (quitar fondo con MediaPipe + encuadre)
6. AR: WebXR sobre superficies (solo Android compatible)
7. Editor de niveles
8. Nivel de prueba diseñado a mano y pulido: presentación con el objetivo, récords por nivel, resumen al acabar, sonido sí/no y pantalla «Cómo jugar»

## Mejoras

- Al morir se pierden todas las mejoras (bombas, alcance, velocidad, patada y atravesar). Cada nivel puede desactivarlo en Reglas.
- Opción «Mejoras: aleatorias en cada partida» en el menú y en la pausa: reparte las mismas mejoras del nivel en bloques al azar cada vez que se juega.

## Realidad aumentada

Solo en móviles Android compatibles (Chrome con ARCore), con WebXR: el tablero se coloca sobre el suelo o una mesa.
En el resto de dispositivos (iPhone incluido) el botón de AR no aparece y se juega en 3D normal.

## Salida

La salida es un anillo tipo Stargate (`modelos/salida.glb`, modelo propio de 19 KB). Gira despacio sobre sí misma; si está
entre dos muros arriba y abajo empieza girada 45°. Cerrada, el anillo está vacío y las luces apagadas; al abrirse, sale del
centro un remolino de olas azules. Con una imagen propia del nivel, la imagen gira dentro del anillo; un `.glb` propio
sustituye al anillo.

## Llave

La llave es un ZPM propio (`modelos/llave.glb`, 20 KB, sin texturas) con los colores de una vidriera: ámbar, verde y
rojo con líneas de plomo y la tapa en flor. Flota, gira y brilla con un halo ámbar que late, para que destaque entre los
bloques. Bloqueada (mientras quedan enemigos) se ve semitransparente y sin brillo.

## Enemigos

Los enemigos no saben dónde están las bombas: solo se apartan de las que ven. Ven una bomba si está en su campo de visión
(120°, hacia donde miran), a menos de 10 casillas y sin muros ni bloques en medio; también las suyas y aquellas con las que
se topan. Una vez vista, la recuerdan hasta que explota. Las llamas sí las evitan siempre.

## Personajes

- Cara en **tarjeta** (sobre los hombros) o **recortada** (sin marco, con borde de pegatina, grande y delante del cuerpo).
- Trajes del jugador: básico, superhéroe (capa y emblema) y locutor (micrófono y chapa FM).
- Enemigos y objetos con guiños a Frikimalismo FM: Opinólogo, Spoiler y Troll; MX Dollars (al cogerlos sale un aviso fugaz «MX Dollars» en grande).
- Se elige en la pantalla «Personajes» del juego; cada nivel puede fijar los suyos desde el editor (Aspecto y Reglas).
- «Cargar caras desde un .zip» (en «Personajes») añade de golpe todas las imágenes de un .zip:
  - Cada `.png` (también `.jpg` o `.webp`) es una cara, en la raíz o en carpetas; se ignoran otros archivos, `__MACOSX` y ocultos.
  - Lo ideal: cuadradas, unos 432 × 432 px (lo que genera el juego) y con fondo transparente. Más de 1024 px se reducen.
  - Nombre: el que lleva dentro una cara exportada desde el editor o, si no, el del archivo (`Ana_Lopez.png` → «Cara · Ana Lopez»).
  - No se duplican las que ya estaban (mismo nombre y tamaño). Hasta 200 imágenes por .zip.

## Editor

- **Pintar**: terreno (suelo, muro, bloque), jugador, enemigos, objetos y salida. Clic derecho o la goma borran.
  Lo que se pone sobre un bloque queda escondido hasta que se rompe.
- **Mapa**: tamaño (5–41), patrón clásico, bloques al azar, esconder objetos bajo bloques.
- **Reglas**: objetivo, tiempo, vidas, bombas, alcance, velocidad… y ajustes por tipo de enemigo.
- **Aspecto** y **Assets**: caras, colores y texturas o modelos `.glb` propios del nivel.
- **Caras sueltas**: en Assets, cada cara se descarga sola como PNG (con su nombre guardado dentro) y «Importar caras» las añade en otro navegador o dispositivo; aparecen en «Personajes» del juego. Un PNG cualquiera también vale como cara.
- **Probar** guarda el nivel y lo abre en `juego.html?level=<id>`. Deshacer/rehacer con Ctrl+Z / Ctrl+Y y guardar con Ctrl+S.
- La vista 3D es `juego.html?preview=1` dentro de un iframe (mismo motor que el juego).
- Los iconos son SVG propios (sin emojis), definidos en el objeto `ICONS` de la capa de datos.
- La capa de datos (formato de nivel, IndexedDB, `.zip`) está copiada en los dos archivos: si cambia, hay que mantenerlas iguales.
