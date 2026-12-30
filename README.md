# Notalotl

A retro logic puzzle about where axolotls can't go. Play it at https://bradgaynor.com/Notalotl/

## Rules

- One axolotl in every row, column and color.
- Axolotls never touch, even at the corners.
- Tap once to flag a tile with an X, again to place an axolotl, again to clear it. Drag to flag several.

Grids run from 5×5 to 10×10. Every puzzle has exactly one solution.

## Development

The whole game is `index.html`: no build step and no dependencies. Open it in a browser to play.

Puzzle generation and the hint solver sit between the `LOGIC` and `END` comments. The generator picks a solution, grows color regions around it, then moves tiles between regions until no other solution is left.

## Deploy

GitHub Pages serves the root of `main`, so pushing to `main` deploys.
