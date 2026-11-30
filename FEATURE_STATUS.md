# Chess feature status

| Feature | Status | Notes |
| --- | --- | --- |
| Legal moves, check and checkmate | Implemented | Legal move filtering protects the king; the game highlights check and distinguishes checkmate from stalemate. |
| Castling and en passant | Implemented | Castling rights and one-move en-passant targets are tracked. |
| Draw rules | Implemented | Threefold repetition, the 50-move rule, and common insufficient-material positions are detected and announced. |
| Pawn promotion | Implemented | An in-game dialog offers queen, rook, bishop, or knight. |
| AI | Iterative deepening | Searches to the selected depth with captures, promotions, castling, and prior best move ordered first. Profiles are heuristic styles, not player replicas. |
| Move history | Implemented | Both players' moves are shown in coordinate notation. |
| Keyboard access | Implemented | Arrow keys navigate squares; Enter/Space activate native buttons; square labels describe pieces and legal destinations. |

## Rule integration checks

Open `tests.html` in a modern browser to run browser-based integration cases against the actual engine loaded from `index.html`. The cases play legal move sequences for castling, en passant, promotion, check, Fool's Mate, threefold repetition, the 50-move rule, and insufficient material, then verify the resulting board/state and user-facing status. The test page reports results; it must be opened in a browser to execute them.
