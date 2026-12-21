# Sudoku Solver

A small web app that solves a 9x9 Sudoku in the browser with recursive backtracking. Plain JavaScript, HTML and CSS, no dependencies.

**Live demo:** https://yugandhargutti1409-rgb.github.io/Sudoku_Solver/

## How it works

1. You type the given numbers into the grid and press **Solve Puzzle**.
2. The grid is read into a 9x9 array, with empty cells stored as 0.
3. `solveSudokuHelper` finds the next empty cell and tries the numbers 1 to 9.
4. `isValidMove` checks each number against its row, its column and its 3x3 block.
5. If a number fits, the solver recurses to the next empty cell. If no number fits, it resets the cell to 0 and goes back one step (backtracking).
6. When every cell is filled, the solved values are written back to the grid one by one, with a short delay so you can watch them appear. If no solution exists, the page shows an alert.

```mermaid
flowchart TD
    A[Read grid] --> B{Empty cell left?}
    B -- no --> F[Show solution]
    B -- yes --> C[Try the next number from 1 to 9]
    C --> D{Fits row, column and 3x3 block?}
    D -- yes --> E[Place it and solve the rest]
    D -- no --> C
    E -- dead end --> G[Reset the cell and backtrack]
    G --> C
    E -- solved --> F
```

## Run it locally

Clone the repository and open `index.html` in a browser. No build step or server is needed.

```bash
git clone https://github.com/yugandhargutti1409-rgb/Sudoku_Solver.git
```

## Files

| File | Purpose |
|---|---|
| `index.html` | Page layout and the Solve button |
| `index.js` | Grid creation, input reading, backtracking solver, animation |
| `style.css` | Grid styling and the colours for given and solved cells |
| `.github/workflows/static.yml` | Deploys the site to GitHub Pages on every push to `main` |

## Limitations

- The given numbers are not checked against each other before solving. A puzzle with conflicting givens is only reported as unsolvable after the search ends.
- Plain backtracking tries numbers in order, so very hard puzzles can take noticeably longer than easy ones.
- There are no automated tests yet.
