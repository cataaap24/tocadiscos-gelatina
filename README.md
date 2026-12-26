# Gelatina

Dos tocadiscos interactivos que funcionan en el navegador, sin instalar nada.

**Demo:** https://cataaap24.github.io/tocadiscos-gelatina/

| Mesa | Cristal |
| --- | --- |
| ![Tocadiscos sobre una mesa con vinilos](img/mesa.jpg) | ![Tocadiscos de cristal en 3D](img/cristal.jpg) |
| [Abrir](https://cataaap24.github.io/tocadiscos-gelatina/mesa/) | [Abrir](https://cataaap24.github.io/tocadiscos-gelatina/cristal/) |

## Qué se puede hacer

- Poner un disco, mover el brazo a cualquier parte de la canción y hacer scratch.
- Cambiar entre 33 y 45 RPM, y ajustar el volumen y la vejez del sonido.
- Crear discos propios con un archivo de audio o un enlace de Spotify, con color, etiqueta, portada y dedicatoria.
- Pegar un enlace de Spotify y que el título, la portada, el color y el artista se llenen solos.
- Manejar Spotify desde el tocadiscos: el brazo busca en la canción y los botones tocan o paran.
- Ver la letra sincronizada, palabra por palabra. Si se hace scratch hacia atrás, la letra también retrocede.
- Escuchar cinco pistas originales, generadas por código.

## Detalles

- Los discos creados se guardan solo en el navegador (IndexedDB) y aparecen en las dos versiones.
- Spotify suena en su reproductor oficial. Sin sesión iniciada puede dar solo un adelanto. Las RPM, la vejez y el volumen no cambian su sonido, porque no entrega el audio.
- Spotify no da el artista sin clave: se deduce comparando la portada con la búsqueda pública de iTunes.
- La letra viene de [LRCLIB](https://lrclib.net), una base abierta hecha por la comunidad: puede faltar o venir corrida. Los tiempos son por verso; los de cada palabra se calculan según su largo.
- Los MP3 llenan solos título, artista y portada si traen esos datos.
- La escena usa [Three.js](https://threejs.org) 0.170 y el sonido usa la Web Audio API.

## Estructura

```
index.html      portada para elegir versión
mesa/           vinilos con física sobre una mesa
cristal/        portadas en 3D y tocadiscos de cristal
img/            capturas
```

## Correrlo en local

```bash
python3 -m http.server 8000
```

Luego abre http://localhost:8000
