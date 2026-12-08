# TexMate

A chess engine that plays while LaTeX compiles, with cute TikZ pieces.

```latex
\usepackage{chess-engine}
...
\ChessNewGame                 % or \ChessFEN{<placement>}{w|b}[KQkq][e3]
\ChessMove{e4}                % a human move, checked for legality
\ChessMove{Nf3}               % standard notation: exd5, Nbd2, O-O, e8=N, Qxf7#
\ChessMove{e7e5}              % or the long form: e1g1, e7e8n (letter defaults to q)
\ChessEngineMove              % the engine replies (depth 4; [n] or \ChessSetDepth{n})
\ChessEngineMoves{10}         % ten engine moves in a row
\ChessBoard[7mm]              % draw the position
\ChessStatus \ChessLog \ChessLastInfo \ChessLastMove
\ChessNotation{long}          % show moves as e2e4 rather than e4 (default: short)
```

Moves are shown in standard notation, with the disambiguating file or rank,
`x` for captures, `=Q` for promotions, and `+` or `#` after checks and mates.
Input may be either form; check signs, `!` and `?` are ignored, and `0-0`
is read as `O-O`.

`\ChessFEN` takes the piece placement and the side to move. The optional
castling rights (`KQkq`, any subset, or `-`) default to every right whose king
and rook stand on their original squares. The optional en passant square
defaults to `-`.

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
| `chess-engine.sty` | LaTeX interface: FEN, moves, game state, cache, board drawing, reporting |
| `chess-pieces.tex` | The TikZ pieces and board colours |
| `main.tex` | Demo: self-play, a mate in one, a human move with an engine reply, special moves |
| `test-perft.tex`, `test-deep.tex` | Move-generator counts against the published perft values |
| `test-lists.tex` | Make/unmake restores board, evaluation, hash, phase and piece lists |
| `test-rules.tex` | Castling, en passant, promotion and every draw through the LaTeX interface |
| `test-san.tex` | Standard notation: disambiguation, captures, promotions, checks, input forms |
| `test-endgame.tex` | The engine mates with king and queen, and with king and rook |
| `test-bench.tex` | Best move, score and nodes for six positions |

## Rules

All of them: castling (rights, empty squares, no attacked square on the king's
path), en passant, promotion to any piece, checkmate, and draws by stalemate,
threefold repetition, the fifty-move rule and insufficient material.

Inside the search, repetitions and the fifty-move rule score as draws, and a
side with no legal move is told apart as mated or stalemated at every depth.

## Engine

- 10x12 mailbox board plus piece lists, so move generation walks only the
  side's own pieces.
- Iterative-deepening negamax with alpha-beta, stopped early once a mate is
  found.
- A 4,096-entry transposition table, cleared before every engine move so that
  a move depends only on the game.
- Move order: the stored best move, then captures by most valuable victim /
  least valuable attacker (promotions by the piece they make), then two killer
  moves per ply.
- Principal variation search: after the first move, each move is tested with
  a null window and searched in full only if it beats alpha.
- Null-move pruning (not in check, not with few pieces left) and late-move
  reductions for quiet moves, re-searched in full when they beat alpha.
- Near the horizon, a node whose static score is far above beta returns at
  once (reverse futility), and at the last ply quiet moves that give no check
  are skipped when the static score is far below alpha (futility).
- A side in check is searched a ply deeper, including at the first ply past
  the horizon, so mates at the end of the line are seen.
- A capture-only quiescence search settles exchanges before scoring.
- Evaluation is material plus the piece-square tables of the Simplified
  Evaluation Function (Michniewski), updated incrementally on make and unmake.
  The king's middlegame and endgame tables are blended by the material left,
  and in a won endgame the losing king is driven to the edge.
- Positions are hashed (Zobrist keys from a Park-Miller generator) for the
  transposition table and repetition detection.
- A move that captures the king scores as mate, so illegal moves lose by
  themselves inside the search. Root moves are checked for full legality.

## Checks

`test-perft.tex` and `test-deep.tex` reproduce the published perft counts:

| Position | Depth 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Start | 20 | 400 | 8,902 | |
| Kiwipete | 48 | 2,039 | 97,862 | |
| Position 3 | 14 | 191 | 2,812 | 43,238 |
| Position 4 | 6 | 264 | 9,467 | |
| Position 5 | 44 | 1,486 | 62,379 | |
| Promotions (`n1n5/PPPk4/...`) | 24 | 496 | | |

`test-lists.tex` searches tactical positions at depth 4 and checks that the
board, evaluation, hash, game phase and piece lists are restored exactly. It also confirms that
the engine finds Scholar's mate and plays Bxa6 in Kiwipete. `test-rules.tex`
plays castling both ways, en passant, under-promotion and each kind of draw,
and checks that the engine promotes and finds an under-promotion fork.
`test-endgame.tex` has the engine play both sides of king and queen, king and
rook, and king and pawn against a lone king: it mates in 8 and 13 moves and
promotes the pawn. `test-bench.tex` reports best move, score and nodes for six
positions.

## Speed

The default depth is 4, about 1 s per move in a typical middlegame. The six
benchmark positions take 16 s at depth 4 (53 s for the first version without
the transposition table, killers and pruning) and 27 s at depth 5. The whole
demo (23 engine moves) builds in about 26 s with an empty cache at depth 4,
or 47 s with `\ChessSetDepth{5}`, and under 4 s cached.

## License

MIT. See [LICENSE](LICENSE).
