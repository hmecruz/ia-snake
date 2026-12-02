# Snake AI Agent

An autonomous agent that plays a multiplayer Snake game using classic search algorithms.

![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12-3776AB?logo=python&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-client-010101?logo=socketdotio&logoColor=white)
![pygame](https://img.shields.io/badge/pygame-viewer-2E7D32)

![The agent late in a full game: length 77, score 98, step 2978](docs/agent-run.png)

<sub>A full 3,000-step game, recorded headless. The snake grew to 77 cells, scored 98 points and never died.</sub>

## About

This agent was built for the Artificial Intelligence course at the University of Aveiro (2024/25). It connects to
the game server over WebSockets and sends one move per step. It finished with the highest score in the course
competition.

## Features

- Three modes, chosen on every step: eating, exploring and surviving.
- A* to reach food, Dijkstra to explore, BFS when cornered.
- A flood-fill check that refuses targets leading into dead ends.
- A map memory that keeps what the snake has seen and ages it over time.
- Search time limits that fit inside the game's 100 ms tick.

## How it works

```mermaid
flowchart TD
    A[Game state from the server] --> B[Update the map memory]
    B --> C{Known food worth taking?}
    C -- yes --> D[Eating: A* to the nearest food]
    C -- no --> E[Exploration: Dijkstra to the oldest areas]
    D --> F{Safe path found?}
    E --> F
    F -- yes --> H[Send the next move]
    F -- no --> G[Survival: BFS for the most free space]
    G --> H
```

| Mode | Used when | Search |
|---|---|---|
| Eating | food is known, or a super food is worth taking | A* to the three nearest foods, with a Manhattan distance that wraps around when walls can be crossed |
| Exploration | no known food is worth taking | Dijkstra toward the cells seen longest ago |
| Survival | neither search finds a safe path | BFS two moves ahead, keeping the move with the most free space |

Safety rules:

- A target is rejected unless a flood fill from it still reaches about 1.8 times the snake's length in free cells
  (1.4 times from length 80).
- Cells next to a guessed enemy head cost 500. They stay usable as a last resort.
- The plan is dropped when the mode changes, the known food changes, an enemy is in sight, or after two moves.

The map memory ages every remembered cell by a factor of 1.12 every 5 steps, and resets the cells in sight to age 1.
Exploration heads for the oldest cells. A* stops after 85 ms and Dijkstra after 80 ms, inside the 100 ms tick.

## Getting started

### Prerequisites

- Python 3.11 or 3.12

### Run

```bash
pip install -r requirements.txt
python3 server.py      # game server on port 8000
python3 viewer.py      # game window
python3 student.py     # the agent
```

### Options

The agent reads its settings from the environment.

| Variable | Default | Meaning |
|---|---|---|
| `SERVER` | `localhost` | game server host |
| `PORT` | `8000` | game server port |
| `NAME` | your user name | the agent's name in the game |

To put several agents in one game:

```bash
python3 server.py --players 2
NAME=agent1 python3 student.py
NAME=agent2 python3 student.py
```

## Project structure

```text
agent/
  grid.py                      map memory and ageing
  safety.py                    flood-fill check
  search/
    eating.py                  A* to food
    exploration_dijkstra.py    Dijkstra exploration
    death_circle.py            survival (BFS)
student.py                     game loop: modes, planning, moves
server.py, game.py, mapa.py    the game server and rules
viewer.py, viewer/             the game window
IA_Snake.pdf                   the assignment
```
