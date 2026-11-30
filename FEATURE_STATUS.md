# Chess feature status

The older “Remaining problems” checklist is out of date for the current `index.html`.

| Feature | Current status | Implementation |
| --- | --- | --- |
| Chessboard | Working | Responsive 8×8 board with selectable pieces |
| Basic movement | Working | Piece-specific move generation |
| Pawn promotion | Working | In-game accessible menu to choose queen, rook, bishop, or knight |
| Check detection | Implemented | Attack detection for pawns, knights, kings, and sliding pieces |
| Legal king protection | Implemented | Candidate moves are applied to a cloned position and rejected if the moving side's king remains in check |
| Checkmate and stalemate | Implemented | No-legal-move positions are distinguished based on whether the side to move is in check |
| Castling | Implemented | Both sides, with rights, clear-path, and attacked-square checks |
| En passant | Implemented | One-move target tracking and removal of the captured pawn |
| Draw rules | Implemented | Threefold repetition, 50-move rule, and insufficient material are detected |
| AI | Basic search AI | Alpha-beta minimax search; Beginner, Club, and Master select different search depths |

The draw rules are adjudicated automatically by the game. This is a practical implementation: repetition keys include the board, side to move, castling rights, and en-passant target; insufficient material covers bare kings, a single minor piece, and bishops confined to one square color. Opponent profiles are heuristic styles, not replicas of real players.
