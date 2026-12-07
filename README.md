# PACMAN-AI

A Python/Pygame implementation of Pac-Man where mazes are procedurally evolved with a **Genetic Algorithm** and four classic ghosts navigate independently using distinct **AI pathfinding algorithms**.

![Python 3](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python)
![Pygame](https://img.shields.io/badge/Pygame-2.5+-00AA00?style=flat-square)
![Genetic Algorithm](https://img.shields.io/badge/Procedural%20Generation-Genetic%20Algorithm-6E40C9?style=flat-square)

---

## Gameplay Preview

<p align="center">
  <img src="gameplay.gif" alt="PACMAN-AI Gameplay Preview" width="480" />
</p>

---

## AI & Procedural Systems

### 1. Genetic Algorithm Maze Generator (`maze.py`)

Each new game evolves a playable maze layout via a customizable fitness function combining:

- **Wall Score:** Controls corridor openness vs. wall density.
- **Path Score:** Encourages longer, winding routes between corners rather than trivial straight lines.

Default fitness weighting in `maze.py`:

```python
return wall_score * 0.9 + path_score * 0.1
```

- Increase `wall_score` weight (e.g., `0.95`) for wider, faster mazes.
- Increase `path_score` weight (e.g., `0.50`) for longer, trickier corridors.

### 2. Multi-Algorithm Ghost AI (`ghost.py`)

Each ghost runs a separate graph-search strategy to pursue Pac-Man:

| Ghost | Algorithm | Behavior |
| --- | --- | --- |
| **Blinky** | **A\* Search** | Optimal heuristic-guided direct pursuit |
| **Inky** | **Dijkstra's Algorithm** | Uniform-cost shortest-path tracking |
| **Pinky** | **Breadth-First Search (BFS)** | Unweighted shortest-hop exploration |
| **Clyde** | **Greedy Best-First Search** | Fast heuristic chasing (not always optimal) |

---

## Quick Start

### Prerequisites

- Python 3.8+
- `pygame`

### Installation & Run

```bash
git clone https://github.com/im-sami/PACMAN-AI.git
cd PACMAN-AI
pip install -r requirements.txt
python main.py
```

### Controls

- **Arrow Keys:** Move Pac-Man
- **R:** Restart after Game Over or Victory
- **Q** or **Esc:** Quit

---

## Customization & Visualization

Toggle real-time algorithm visualizations directly in `main.py`:

```python
SHOW_GHOST_PATHS = True
SHOW_GENERATIONS = False
```

- **`SHOW_GHOST_PATHS`:** Draws each ghost's live computed path on the maze overlay.
- **`SHOW_GENERATIONS`:** Visualizes the Genetic Algorithm evolving candidate mazes before gameplay begins.

---

## Project Structure

```text
PACMAN-AI/
├── main.py             # Game loop, HUD & visualization toggles
├── pacman.py           # Player movement, collisions & score state
├── ghost.py            # A*, Dijkstra, BFS & Greedy ghost controllers
├── maze.py             # Genetic Algorithm maze generator & fitness scoring
├── utils.py            # Grid helpers & rendering utilities
├── pacman-art/         # Sprite sheets & maze tiles
├── gameplay.gif        # Recorded gameplay preview
├── requirements.txt    # Python dependencies
└── README.md
```

---

## Credits & License

- **Tile Art:** [16 x 16 Tileable Variety Pack by Draconimous](https://draconimous.itch.io/16-x-16-tileable-variety-pack?download)
- **Pac-Man Sprites:** [Pac-Man Game Art by Pixelaholic](https://pixelaholic.itch.io/pac-man-game-art)
- Created for educational exploration of heuristic search and evolutionary procedural generation.
