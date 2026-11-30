![Animated A* Pathfinding banner](./a-star-pathfinding-banner.gif)

﻿# A Star Pathfinding Alrogithm built in Python and Pygame
![image](https://github.com/fallxnstr/astarpathfinding/assets/103467609/a7a3672b-ff84-4d52-8aee-12e864838b43)


# A* Pathfinding Visualizer

Draw a maze on the grid and run A*. The Python and Pygame visualizer shows the cells waiting to be explored, the ones the search has visited, and any route it finds.

[Quick start](#quick-start) · [Controls](#controls) · [How it works](#how-it-works)

## Quick start

Install Python 3, then clone the repository and install Pygame.

```sh
git clone https://github.com/fallxnstr/astarpathfinding.git
cd astarpathfinding
python -m pip install pygame
python main.py
```

If your system uses `python3` to launch Python 3, use that in place of `python` in both commands.

## Controls

| Action | What it does |
| --- | --- |
| Left-click an empty cell | The first click sets the start, the second sets the destination, and each click after that places a barrier. |
| Right-click a cell | Remove its barrier, start marker, or destination marker. |
| **Space** | Run the search after both endpoints are set. |
| **C** | Clear the entire grid. |

## Try it

Put the start and destination on opposite sides of the grid. Draw a wall between them with a gap at one end, then press **Space**. Watch A* work its way toward the destination and find the route through the gap.

```mermaid
flowchart LR
    A["Set start and destination"] --> B["Place barriers"]
    B --> C["Run A*"]
    C --> D{"Destination reached?"}
    D -->|Yes| E["Highlight the route"]
    D -->|No| F["End the search"]
```

*If barriers cut off the destination, the search ends without drawing a route.*

## How it works

[main.py](./main.py) holds the grid, handles input, and runs the search. From each cell, the search can move up, down, left, or right into an unblocked neighbor.

A priority queue orders cells by adding the cost of reaching each cell to an estimate of how far it is from the destination. That estimate is **Manhattan distance**, the number of horizontal and vertical steps between the two cells. Once A* reaches the destination, it follows the recorded parent cells back to the start and draws the route.

A step-through mode would let you see how the queue changes after each move.
