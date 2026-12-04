Un jueguecillo para pasar el rato...

# Frikibomber

Juego tipo Bomberman en 3D, jugable en AR, con caras personalizables a partir de fotos.
Cada archivo HTML lleva su CSS y JS embebidos; Three.js se carga desde CDN.

- `juego.html` — el juego.
- `editor.html` — editor de niveles (pendiente).

## Probar en local

```
python -m http.server 8765
```

Abre <http://localhost:8765/juego.html>. Para jugar en el móvil (y para la AR) hace falta servirlo por HTTPS.

Controles: joystick táctil + botón 💣, o WASD/flechas + espacio en PC.

## Estado

1. ✅ Datos: formato de nivel, IndexedDB, exportar/importar `.zip`
2. ✅ Motor 3D: tablero, bombas, explosiones en cadena, movimiento, controles
3. ✅ Items y power-ups, llave y puerta de salida (skins por imagen o `.glb`)
4. ✅ Enemigos configurables (vagabundo, perseguidor, bombardero)
5. ✅ Caras desde foto o cámara (quitar fondo con MediaPipe + encuadre)
6. ✅ AR: WebXR sobre superficies (Android) e imagen marcador con MindAR (iPhone y resto)
7. ⬜ Editor de niveles
8. ⬜ Nivel de prueba final y pulido
