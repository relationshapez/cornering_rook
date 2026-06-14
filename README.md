# Relationshapez: Cornering Rook

This project is a single-file HTML activity for exploring **Cornering the Rook**, a two-player strategy game played on an `N` by `N` grid.

The game is designed for small screens and uses the GW blue and buff color scheme.

## Files

- `index.html` — the complete interactive game
- `README.md` — this documentation

## Remote URL

When published, the activity will be available at:

<https://relationshapez.github.io/cornering_rook/>

## Game board and coordinates

The board has coordinates with `(0,0)` in the **lower-left corner**.

- The `x` coordinate increases to the right.
- The `y` coordinate increases upward.
- Moving **down** on the screen decreases `y`.
- The square `(0,0)` is the winning square.

The rook is shown on the board with a rook symbol. After each valid move, the part of the board that can no longer be reached is shown in a muted color. The board stays the same size throughout the game.

## How to play

1. Open the **Settings** tab.
2. Choose the board size and game options.
3. Press **Start**.
4. Play on the **Game** tab.
5. Players take turns moving the rook.
6. A player wins by moving the rook to `(0,0)`.

If **Random start** is turned off, then Player 1 begins by placing the rook on the board. That placement is treated as Player 1's first move.

If **Random start** is turned on, the rook is placed automatically and Player 1 makes the first move.

The text in the upper-right corner of the Game tab shows whose turn it is. Once a player wins, the player text is hidden and the message **You Win!** is displayed.

## Valid moves

The rook always moves toward the lower-left corner.

### Standard rook

When **Slow rook** is off, the rook may move:

- any number of squares left, or
- any number of squares down.

The rook cannot move right, move up, move diagonally, or stay in the same square.

### Slow rook

When **Slow rook** is on, the rook may move only one square at a time:

- one square left, or
- one square down.

## Invalid moves

When an invalid move is attempted, the selected square is briefly highlighted and the message **Invalid Move** is displayed. The highlight and message then disappear automatically.

## Game controls

### Undo

The **Undo** button returns the game to the previous move. Pressing it repeatedly goes back one move at a time, all the way to the starting state.

### Reset

The **Reset** button returns the game to the starting state for the current game.

### Start / Stop

The **Start** button begins a game using the current settings.

While a game is running, the settings are locked and the button changes to **Stop**. Pressing **Stop** makes the board inactive, unlocks the settings, and changes the button back to **Start**.

## Settings

### N

`N` is the side length of the board. The board has `N` rows and `N` columns.

The app allows values from `2` through `15` so that the board remains usable on small screens.

### Random size

When **Random size** is selected, the app fills in `N` with a random whole number and makes the `N` input inactive.

The current version chooses a random size from `4` through `10`.

### Random start

When **Random start** is selected, the rook is placed at a random starting position on either:

- the top row of the board, or
- the right-most column of the board.

When **Slow rook** is off, the app avoids the top-left and bottom-right corners because those positions would give a trivial one-move win.

When **Random start** is not selected, Player 1 places the rook.

### Slow rook

When **Slow rook** is selected, the rook can move only one square at a time, either left or down.

When it is not selected, the rook can move any number of squares left or any number of squares down.

### Count paths

**Count paths** is active only when **Slow rook** is active.

When selected, the app displays the number of slow-rook paths from the rook's current position `(x,y)` to the winning square `(0,0)`:

```text
C(x + y, x)
```

This is the binomial coefficient

```text
binom{x + y}{x}
```

The board also displays path counts in the squares. The winning square `(0,0)` starts with `1`, and the values form Pascal's triangle outward from the lower-left corner.

### Show moves

When **Show moves** is selected, the board highlights the squares that are valid moves from the current rook position.

If Player 1 is placing the rook, all board squares are valid placements.

### Show safe spots

When **Show safe spots** is selected, safe spots are marked with a small diamond.

A safe spot is a square a player wants to move to because it leaves the next player at a disadvantage.

#### Slow rook safe spots

For the slow-rook game, a square `(x,y)` is marked safe when:

```text
x + y is even
```

This creates an alternating pattern based on distance from the winning square.

#### Standard rook safe spots

For the standard rook game, the strategy is the same as Nim with two piles. A square `(x,y)` is marked safe when the Nim-sum of the two coordinates is zero:

```text
x xor y = 0
```

On a square board, this marks the diagonal squares where `x = y`.

## Teaching notes

Cornering the Rook gives students a visual way to compare two related games:

- the slow-rook version, where path counts form Pascal's triangle, and
- the standard rook version, where the winning strategy matches two-pile Nim.

The muted region after each move helps students see that every move reduces the active part of the board.

## License

Copyright (c) 2026 Alan Miller.

This project is released under the **MIT License**.

See the [`LICENSE`](LICENSE) file for the full license text.
