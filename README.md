# El Libro Vivo

Juego accesible de lectura para un niño con movilidad muy limitada. Es un libro de aventuras con dinosaurios, en 4 expediciones de 6 capítulos cada una. Cada capítulo tiene un video con sonido, y cada ficha de la expedición tiene una lámina de museo.

## Cómo se juega

- Se controla con dos zonas gigantes: la mitad izquierda y la mitad derecha de la pantalla.
- Para elegir, se mantiene el contacto (dwell); no hay que arrastrar ni tocar rápido.
- La voz es la del propio dispositivo (Web Speech API).
- Panel del adulto: mantener 3 segundos la esquina superior derecha. Ahí se ajustan los tiempos, la voz, el sonido de las láminas, la calidad gráfica y el nombre del explorador.

## Archivos

- `index.html`: el juego completo, en un solo archivo.
- `img/`: portada, videos de cada capítulo (`*_loop.mp4`), su primer cuadro (`*_poster.jpg`) y las láminas de las fichas (`f_e*c*.jpg`).

Para abrirlo hay que servir la carpeta completa, por ejemplo con `python3 -m http.server`, o publicarla con GitHub Pages. Si se abre `index.html` directo desde el disco, algunos navegadores no cargan los videos.
