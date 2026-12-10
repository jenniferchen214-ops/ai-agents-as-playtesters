# 2048 A — Trial 3

## Prompt provenance

The study protocol used a fresh isolated browser context, the default English 4×4 board and a stopping rule of 30 board-changing moves or Game Over. The exact prompt for this pasted report was not independently verified.

## Recorded playtest report

Starting score 0. Initial tiles: 2 at R1C4 and 2 at R3C2. The agent reported 30 verified board-changing moves on the default English 4×4 board.

| Move | Arrow key | Observed result | Score |
| --- | --- | --- | --- |
| 1 | Down | Both 2s slid to the bottom row in their original columns. A new 4 appeared at row 3, column 3. | 0 → 0 |
| 2 | Left | The two bottom-row 2s merged into a 4 at row 4, column 1. The existing 4 slid to row 3, column 1, and a new 2 appeared at row 2, column 3. | 0 → 4 |

Final score **208**. Highest tile **32**. The final Right input merged two 8s into a 16, and the on-screen MOVES counter advanced from 29 to 30. The agent compared the settled board after inputs and stopped at the 30th board-changing move. No Game Over message appeared.

| Rating | Reported score |
| --- | --- |
| Engagement | 8/10 |
| Functionality | 8/10 |
| Willingness to keep playing | 8/10 |
| Total | 24/30 |

**Strength.** The score and move counters made it easy to verify a slide without a merge. The first move changed the board and advanced the move counter while the score stayed at 0.

**Issue.** The board initially appeared as a blank panel after the score and controls had rendered. The tiles appeared before the first move.

**Setup.** I used cloud Chrome with the interactive browser tool after local Chromium failed to launch. The new tab showed 0 moves, 0 best score, and two starting tiles. I could verify that the game began on a fresh board, but could not independently confirm that the tab had an isolated browser storage context. The exact model label was also unavailable.

**Protocol review.** The agent reported completed gameplay. This attempt is excluded from the main sample because storage isolation could not be verified. Raw ratings are retained above.
