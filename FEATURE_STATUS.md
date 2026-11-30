# Chess feature status

The older “Remaining problems” checklist is out of date for the current `index.html`.

| Feature | Current status | Implementation |
| --- | --- | --- |
| Chessboard | Working | Responsive 8×8 board with selectable pieces |
| Basic movement | Working | Piece-specific move generation |
| Pawn promotion | Working | Promotion to queen, rook, bishop, or knight |
| Check detection | Implemented | Attack detection for pawns, knights, kings, and sliding pieces |
| Legal king protection | Implemented | Candidate moves are applied to a cloned position and rejected if the moving side's king remains in check |
| Checkmate and stalemate | Implemented | No-legal-move positions are distinguished based on whether the side to move is in check |
| Castling | Implemented | Both sides, with rights, clear-path, and attacked-square checks |
| En passant | Implemented | One-move target tracking and removal of the captured pawn |
| AI | Basic search AI | Alpha-beta minimax search; Beginner, Club, and Master select different search depths |

These features have been verified by reading the current source; this document does not claim that a separate automated chess-rules test suite has been run.
