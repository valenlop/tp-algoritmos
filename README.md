# Sandtrix

Juego inspirado en Tetris en el que las piezas, al apoyarse, se comportan como arena. Desarrollado en C con SDL2 para la materia de Algoritmos (UBA).

![Captura del juego](vista_juego.png)

## Cómo se juega

Las piezas caen y se deshacen en granos de color. Cuando una franja de un mismo color conecta la pared izquierda con la derecha, se elimina y suma puntos según la cantidad de granos. La velocidad de caída aumenta con el tiempo y la partida termina cuando la arena llega arriba.

En pantalla se ven la próxima pieza, el tiempo, la cantidad de eliminaciones (*clears*) y el puntaje.

## Controles

| Tecla | Acción |
|---|---|
| ← / → | Mover la pieza |
| ↑ | Rotar |
| ↓ | Acelerar la caída |

## Compilación y ejecución

Requiere `gcc`, `make` y SDL2. En Ubuntu o Debian:

```bash
sudo apt install build-essential libsdl2-dev
git clone https://github.com/valenlop/tp-algoritmos.git
cd tp-algoritmos
make
./sandtrix
```

El juego se debe ejecutar desde la carpeta del repositorio, porque carga `fondo.ppm` y `sprites.bin` desde ahí.

## Estructura

| Archivos | Contenido |
|---|---|
| `main.c` | Bucle principal, eventos y dibujo en pantalla |
| `juego.c` | Estado de la partida: puntaje, tiempo y piezas |
| `tablero.c` | Colisiones, simulación de arena y eliminación de franjas |
| `pieza.c` | Creación, movimiento y rotación de piezas |
| `imagen.c`, `color.c` | Manejo de imágenes y colores |
| `sprite.c`, `sprites.c` | Carga y búsqueda de sprites |
