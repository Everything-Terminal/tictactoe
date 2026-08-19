# 🎮 tictactoe

A terminal Tic-Tac-Toe built in C, playable entirely over stdin/stdout with
a full ANSI-colored board, numbered cell hints, and a highlighted win line
when the game ends.

No external libraries beyond the standard C headers, just raw `printf`
escape codes driving the terminal.

## ✨ Features

- Two-player local play, `X` and `O` alternating turns
- Board input accepts either a single cell number (`1`-`9`) or `row col`
  (e.g. `2 3`), whichever's faster to type
- Empty cells display their number as a placement hint, colored X's and O's
  once played
- Win detection across all 8 lines (rows, columns, both diagonals), with
  the winning three cells highlighted on the final board
- Draw detection when the board fills with no winner
- Input validation with inline error messages for out-of-range numbers,
  malformed input, and already-taken cells
- "Play again?" loop between rounds, screen clears between turns and games

## 🚀 Build & Run

```bash
gcc -std=c11 -Wall -Wextra -o tictactoe tictactoe.c
./tictactoe
```

## 🕹️ How to Play

- Run the binary, press Enter at the start screen
- Players alternate turns as `X` and `O`, `X` goes first
- On your turn, either type a cell number `1`-`9` (top-left to bottom-right)
  or `row col` like `2 3`, then press Enter
- Taken cells and out-of-range input are rejected with a message, no
  progress lost
- First to line up three in a row, column, or diagonal wins; board fills
  with no winner, it's a draw
- After each round you're asked to play again — `y` for another round,
  anything else exits

## 📝 Design Notes

`board[3][3]` is the single source of truth; everything else — winner
highlighting, draw checks, cell rendering — reads from it rather than
tracking separate state.

Input is parsed with `sscanf(input, "%d %d", &a, &b)` and branched on how
many numbers actually came back: one number maps `1`-`9` to a `(row, col)`
pair via `(a-1)/3` and `(a-1)%3`, two numbers are taken as `row col`
directly. Anything else falls through to an error message that's stored
and printed on the next redraw rather than interrupting the input loop.

`checkWin()` walks a fixed table of the 8 possible winning lines and, on a
match, copies that line's coordinates into the caller's `win[3]` array.
`printCell()` checks each cell against that array so the winning line can
be highlighted in the final board render without any extra state
threading through the rest of the game loop.

`clearScreen()` wraps the `\033[2J\033[H` escape sequence used before every
redraw, keeping the board pinned in place turn after turn instead of
scrolling.
