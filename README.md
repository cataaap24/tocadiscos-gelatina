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
- Escuchar cinco pistas originales, generadas por código.

## Detalles

- Los discos creados se guardan solo en el navegador (IndexedDB) y aparecen en las dos versiones.
- El scratch, las RPM, la vejez y el volumen no afectan a Spotify, porque su reproductor no entrega el audio.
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
