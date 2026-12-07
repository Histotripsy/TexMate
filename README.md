# latex-chess

A chess engine that plays while LaTeX compiles, with cute TikZ pieces.

```latex
\usepackage{chess-engine}
...
\ChessNewGame                 % or \ChessFEN{<placement>}{w|b}
\ChessMove{e2e4}              % a human move, checked for legality
\ChessEngineMove              % the engine replies (depth 3; [n] or \ChessSetDepth{n})
\ChessEngineMoves{10}         % ten engine moves in a row
\ChessBoard[7mm]              % draw the position
\ChessStatus \ChessLog \ChessLastInfo \ChessLastMove
```

Build:

```
tectonic -X compile --keep-intermediates main.tex
```

`--keep-intermediates` keeps `main.chesscache`, so a recompile replays
cached moves instead of searching again. With pdflatex or lualatex the cache
file stays on disk by itself.

## Files

| File | What it holds |
|---|---|
| `chess-core.tex` | The engine, in TeX primitives over a block of count registers |
| `chess-engine.sty` | LaTeX interface: FEN, moves, cache, board drawing, reporting |
| `chess-pieces.tex` | The TikZ pieces and board colours |
| `main.tex` | Demo: self-play, a mate in one, a human move with an engine reply |
| `test-perft.tex`, `test-lists.tex` | Move-generator and make/unmake checks |

## Engine

- 10x12 mailbox board plus piece lists, so move generation walks only the
  side's own pieces.
- Iterative-deepening negamax with alpha-beta. The previous iteration's best
  root move is searched first.
- Captures are searched first, most valuable victim / least valuable attacker.
- A capture-only quiescence search settles exchanges before scoring.
- Evaluation is material plus the piece-square tables of the Simplified
  Evaluation Function (Michniewski), updated incrementally on make and unmake.
- A move that captures the king scores as mate, so illegal moves lose by
  themselves inside the search. Root moves are checked for full legality.

## Checks

`test-perft.tex` reproduces the standard perft counts: 20 / 400 / 8,902
from the start position, 14 for the endgame test position, and 191 at depth 2
for the same position. The promotion test gives 15 and 210, the published
counts without under-promotions. `test-lists.tex` searches tactical
positions at depth 4 and checks that the board, evaluation and piece lists are
restored exactly. It also confirms that the engine finds Scholar's mate and
plays Bxa6 in Kiwipete.

## Not implemented

Castling, en passant, under-promotion, and draws by repetition or the
fifty-move rule. A mate found deep in the search can also be a stalemate,
because stalemate is only told apart from mate at the root.

## Speed

About 3,000 to 5,000 nodes per second in XeTeX. Depth 3 takes well under a
second per move from a typical middlegame position, and depth 4 a few seconds.
