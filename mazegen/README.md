<div align="center">

# mazegen

**Generador de laberintos perfectos como librería de Python**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)

</div>

> *Módulo extraído del proyecto [A-Maze-ing](https://github.com/pmelo-cl/A_Maze_Ing), creado como parte del currículo de 42 por pmelo-cl y vhedo-ga.*

## Descripción

`mazegen` es el módulo de generación de laberintos de A-Maze-ing, empaquetado para poder instalarse y reutilizarse en otros proyectos. Genera laberintos perfectos con *Recursive Backtracking*, calcula el camino más corto con BFS y exporta la estructura en hexadecimal.

## Instalación

```bash
python3 -m pip install -e .
```

## Uso

```python
from mazegen import MazeGenerator

gen = MazeGenerator(width=20, height=15, seed=42)
maze = gen.generate(entry=(1, 1), exit_=(20, 15))

path = gen.shortest_path(entry=(1, 1), exit_=(20, 15))
print(f"Camino: {path}, pasos: {len(path)}")

structure = gen.get_maze_structure()
cell = structure[5][10]                      # fila 5, columna 10
print(f"Paredes: N={cell.n} S={cell.s} E={cell.e} W={cell.w}")

hex_matrix = gen.to_hex_matrix()             # codificación hexadecimal
```

## API

| Método | Descripción |
|:--|:--|
| `MazeGenerator(width, height, seed=None)` | Crea el generador |
| `generate(entry, exit_)` | Genera el laberinto |
| `shortest_path(entry, exit_)` | Camino más corto (BFS) como cadena de `N`/`S`/`E`/`W` |
| `get_maze_structure()` | Matriz de celdas con sus paredes |
| `to_hex_matrix()` | Exportación hexadecimal |

**Autoría:** pmelo-cl y vhedo-ga · [Volver a A-Maze-ing](../README.md)
