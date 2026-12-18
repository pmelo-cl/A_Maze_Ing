<div align="center">

# A-Maze-ing

**Generador y visualizador de laberintos perfectos con backtracking recursivo y BFS**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![42 Madrid](https://img.shields.io/badge/42-Madrid-000000?logo=42&logoColor=white) ![Nota 42](https://img.shields.io/badge/Nota-125%2F100-success)

</div>

> *Este proyecto ha sido creado como parte del currículo de 42 por pmelo-cl y vhedo-ga.*

| | |
|:--|:--|
| **Tipo** | Proyecto del Common Core · Milestone 2 |
| **Lenguaje** | Python 3.10+ (`flake8` + `mypy`) |
| **Gráficos** | MiniLibX (ventana interactiva) |
| **Paquete** | `mazegen` (librería reutilizable, ver [`mazegen/`](mazegen)) |
| **Nota** | 125/100 |

## Índice

- [Descripción](#descripción)
- [Instrucciones](#instrucciones)
- [Configuración](#configuración)
- [Controles](#controles)
- [Algoritmos](#algoritmos)
- [Módulo reutilizable](#módulo-reutilizable-mazegen)
- [Formato de salida](#formato-de-salida)
- [Recursos](#recursos)

## Descripción

Generador de laberintos aleatorios en Python. Crea **laberintos perfectos** (un único camino entre entrada y salida y ningún ciclo) mediante *Recursive Backtracking*, calcula el camino más corto con **BFS**, lo exporta en formato hexadecimal y lo muestra en una ventana gráfica interactiva con MiniLibX. En el centro del laberinto se dibuja un patrón **«42»** formado por celdas cerradas.

- Configuración mediante un archivo de texto `KEY=VALUE`.
- Semilla opcional para resultados reproducibles.
- Código de generación empaquetado como librería (`mazegen`).

## Instrucciones

Requisitos: Python 3.10+, `pip` y MiniLibX para la visualización.

```bash
make venv && source venv/bin/activate
make install
make run CONFIG_FILE=config.txt      # o: python3 a_maze_ing.py config.txt
```

| Regla | Acción |
|:--|:--|
| `make install` | Instala las dependencias |
| `make run` | Ejecuta el programa |
| `make debug` | Ejecuta con `pdb` |
| `make lint` / `make lint-strict` | `flake8` + `mypy` (modo normal / estricto) |
| `make clean` | Limpia temporales |
| `make help` | Muestra la ayuda |

## Configuración

```ini
WIDTH=25
HEIGHT=20
ENTRY=1,8
EXIT=25,13
OUTPUT_FILE=maze_output.txt
PERFECT=True
SEED=42
```

| Clave | Obligatoria | Descripción |
|:--|:--:|:--|
| `WIDTH` / `HEIGHT` | sí | Tamaño del laberinto en celdas |
| `ENTRY` / `EXIT` | sí | Coordenadas `x,y` (base 1) de entrada y salida |
| `OUTPUT_FILE` | sí | Archivo de salida |
| `PERFECT` | sí | `True` genera un laberinto perfecto |
| `SEED` | no | Semilla para reproducibilidad |

## Controles

| Tecla | Acción |
|:--:|:--|
| `Enter` | Mostrar / ocultar la solución |
| `C` | Cambiar el color de las paredes (5 opciones) |
| `L` | Cambiar el color del patrón «42» (6 opciones) |
| `↑ ↓ ← →` | Mover el punto de entrada |
| `1` | Generar un laberinto nuevo |
| `ESC` | Salir |

## Algoritmos

**Generación — Recursive Backtracking**

1. Se parte de una cuadrícula con todas las paredes cerradas.
2. Se elige una celda aleatoria y se marca como visitada.
3. Mientras haya vecinos sin visitar, se elige uno al azar, se derriba la pared intermedia y se continúa desde él.
4. Sin vecinos disponibles se retrocede a la celda anterior.
5. El patrón «42» se reserva con celdas cerradas antes de tallar los pasillos.

**Resolución — BFS.** Búsqueda en anchura desde la entrada; al explorar por capas devuelve siempre el camino más corto, expresado como secuencia de `N`, `S`, `E`, `W`.

## Módulo reutilizable (`mazegen`)

```bash
python3 -m pip install -e mazegen/      # o instala el .whl incluido
```

```python
from mazegen import MazeGenerator

gen = MazeGenerator(width=20, height=15, seed=42)
maze = gen.generate(entry=(1, 1), exit_=(20, 15))
path = gen.shortest_path(entry=(1, 1), exit_=(20, 15))
structure = gen.get_maze_structure()      # matriz de celdas con .n .s .e .w
hex_matrix = gen.to_hex_matrix()
```

## Formato de salida

```
913D15539153939553D515513
AAC38396EABAAAC3D453C57AA
...

1,8
25,13
WSSEENNEEEESW
```

Una línea hexadecimal por fila, una línea en blanco, entrada, salida y el camino de solución. Cada dígito codifica las paredes **cerradas**:

| Bit | Valor | Pared |
|:--:|:--:|:--|
| 0 | 1 | Norte |
| 1 | 2 | Este |
| 2 | 4 | Sur |
| 3 | 8 | Oeste |

Ejemplo: `A` = `1010₂` → paredes este y oeste cerradas.

## Recursos

- [Documentación de Python](https://docs.python.org/3/) · [PEP 484](https://peps.python.org/pep-0484/) · [PEP 257](https://peps.python.org/pep-0257/)
- [Guía de MiniLibX](https://harm-smits.github.io/42docs/libs/minilibx)
- [Algoritmos de generación de laberintos](https://en.wikipedia.org/wiki/Maze_generation_algorithm) · [Recursive Backtracking (Jamis Buck)](https://weblog.jamisbuck.org/2010/12/27/maze-generation-recursive-backtracking) · [Breadth-First Search](https://en.wikipedia.org/wiki/Breadth-first_search)

### Uso de IA

Se utilizó IA para: revisión de código y detección de bugs, plantillas iniciales de *docstrings* (revisadas después), ayuda con errores de tipos de `mypy` y sugerencias para optimizar el BFS.

## Autoría

**Pau Meló Climent** ([@pmelo-cl](https://github.com/pmelo-cl)) y **vhedo-ga** ([@vhedo-ga](https://github.com/vhedo-ga)) · [LinkedIn](https://linkedin.com/in/pau-mel%C3%B3-climent-b6b42b254)

Progreso completo del Common Core: [42Cursus](https://github.com/pmelo-cl/42Cursus)

## Licencia

MIT — ver [LICENSE](LICENSE).
