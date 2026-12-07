# Chess AI with Minimax Search: Move Analysis and Visualization

This is a chess-playing agent built on the **minimax** game-tree search algorithm. It measures how expensive the search is by counting nodes and timing each move, and it renders the board after every move so you can follow the game.

## What it does

- **Picks moves with minimax search** to a configurable depth, alternating between a maximizing and a minimizing player.
- **Scores positions with a material-based static evaluation**: pawn 10, knight 30, bishop 30, rook 50, queen 90, king 900.
- **Profiles the search**: it records how many nodes were explored at each depth and how long each move took.
- **Plays computer against computer** and draws the board as an SVG after every move.

## Search cost

Minimax explores every legal line, so the tree grows exponentially with depth. These are measured results at depth 3 from the opening position:

| Depth level | Nodes explored |
|---|---|
| 0 | 20 |
| 1 | 400 |
| 2 | 8,902 |
| 3 | 197,281 |

**Time per move:** about 29–70 seconds at depth 3. That roughly 20–35× growth per extra level is why practical engines add **alpha-beta pruning**.

## How to run

Open `chess_game(min_max).ipynb` in Jupyter or Google Colab, then run the cells in order. Dependencies:

```bash
pip install chess
```

```python
board = chess.Board()
move, nodes_per_depth = best_move_using_minmax(board, depth=3, is_max_player=True)

game_between_two_computer(depth=3)   # watch two minimax agents play
```

## Possible improvements

- Alpha-beta pruning, to cut the number of nodes searched
- Move ordering (captures and checks first), to make pruning more effective
- Piece-square tables, to reward good piece placement as well as material
- Iterative deepening with a time limit

## Tech stack

Python · python-chess · Jupyter · SVG rendering
