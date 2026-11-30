# Chess feature status

| Feature | Status | Notes |
| --- | --- | --- |
| Legal moves, check and checkmate | Implemented | Move filtering prevents leaving the moving side's king in check; checkmate and stalemate are distinguished. |
| Castling and en passant | Implemented | Rights and one-move en-passant targets are tracked. |
| Draw rules | Implemented | Threefold repetition, the 50-move rule, and common insufficient-material positions are detected. |
| Pawn promotion | Implemented | Accessible in-game dialog offers queen, rook, bishop, or knight. |
| AI | Iterative deepening | Searches depths 1 through the selected limit; captures, promotions, castling, and prior-iteration best move are ordered first. The opponent profiles are heuristic styles, not replicas of real players. |
| Move history | Implemented | Lists both players' moves in coordinate notation, including captures, castling, promotion, and check. |
| Keyboard access | Implemented | Arrow keys move focus through board squares; Enter/Space activates native square buttons. Squares have descriptive labels and legal-destination/check announcements. |

