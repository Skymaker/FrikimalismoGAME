Un jueguecillo para pasar el rato...

# Frikibomber

Juego tipo Bomberman en 3D, jugable en AR, con caras personalizables a partir de fotos.
Cada archivo HTML lleva su CSS y JS embebidos; Three.js se carga desde CDN.

- `juego.html` — el juego.
- `editor.html` — editor de niveles: mapa 2D, vista previa 3D, reglas, aspecto (imágenes y modelos `.glb`) y gestor de assets.
- `modelos/` — todos los modelos 3D (`.glb`) para retocarlos en Blender: personaje, bomba, llama, muro, bloque, objeto y salida. Ver [modelos/LEEME.md](modelos/LEEME.md).

## Probar en local

```
python -m http.server 8765
```

Abre <http://localhost:8765/juego.html> (o `editor.html`).
También está publicado en <https://skymaker.github.io/FrikimalismoGAME/juego.html>. Para jugar en el móvil (y para la AR) hace falta servirlo por HTTPS.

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
6. AR: WebXR sobre superficies (Android) e imagen marcador con MindAR (iPhone y resto)
7. Editor de niveles
8. Nivel de prueba diseñado a mano y pulido: presentación con el objetivo, récords por nivel, resumen al acabar, sonido sí/no y pantalla «Cómo jugar»

## Mejoras

- Al morir se pierden todas las mejoras (bombas, alcance, velocidad, patada y atravesar). Cada nivel puede desactivarlo en Reglas.
- Opción «Mejoras: aleatorias en cada partida» en el menú y en la pausa: reparte las mismas mejoras del nivel en bloques al azar cada vez que se juega.

## AR con marcador

El marcador es el logo de Frikimalismo FM en blanco y negro, centrado, rodeado de formas negras sueltas (cuadrados, triángulos, aros, cruces, estrellas…), con un marco grueso y una esquina negra que indica cuál es «arriba». Las formas no son decoración: el logo solo tiene pocos puntos reconocibles y sin ellas la cámara del iPhone no llega a encontrarlo.

En iPhone el detector se vuelve a preparar si la cámara cambia de medidas (al girar el móvil), y el fondo ocupa siempre la pantalla entera aunque la barra de Safari se pliegue.
Se ve y se descarga en el juego (AR → «Ver marcador»), en PDF A4 listo para imprimir (18 cm, sin librerías) o en PNG. El marcador va ya compilado en `marcador.mind` (MindAR 1.2.5), así que no hay que esperar a que se prepare. Si se cambia el dibujo de `drawMarker`, hay que volver a generar ese archivo. Solo si no se puede descargar (por ejemplo, abriendo el HTML como archivo local) se compila en el navegador.

## Personajes

- Cara en **tarjeta** (sobre los hombros) o **recortada** (sin marco, con borde de pegatina, grande y delante del cuerpo).
- Trajes del jugador: básico, superhéroe (capa y emblema) y locutor (micrófono y chapa FM).
- Enemigos y objetos con guiños a Frikimalismo FM: Opinólogo, Spoiler y Troll; MX Dollars y Discos de oro.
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
