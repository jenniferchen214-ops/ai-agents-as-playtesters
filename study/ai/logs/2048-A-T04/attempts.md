# 2048 A — Trial 4

## Prompt provenance

The study protocol used a fresh isolated browser context, the default English 4×4 board and a stopping rule of 30 board-changing moves or Game Over. The exact prompt for this pasted report was not independently verified.

## Recorded playtest report

Starting score 0. Initial tiles: 2 at R2C2 and 2 at R4C2. The agent reported 30 verified board-changing moves on the default English 4×4 board.

| Move | Arrow key | Observed result | Score |
| --- | --- | --- | --- |
| 1 | Down | The two 2s merged into a 4 at row 4, column 2. A new 2 appeared at row 1, column 1. | 0 → 4 |
| 2 | Left | The 4 slid to row 4, column 1. The 2 at row 1, column 1 stayed in place. A new 2 appeared at row 4, column 4. | 4 → 4 |

Final score **188**. Highest tile **32**. The on-screen counter confirmed Moves 30. The agent compared the settled board after inputs and stopped at the 30th board-changing move. No Game Over message appeared.

| Rating | Reported score |
| --- | --- |
| Engagement | 8/10 |
| Functionality | 9/10 |
| Willingness to keep playing | 8/10 |
| Total | 25/30 |

**Strength.** The visible move counter confirmed progress even when the score stayed flat, as it did on move 2.

**Issue.** None observed.

**Setup.** Chromium Headless Shell 151.0.7922.34 with Python Playwright in a fresh, non-persistent browser context. The browser used the session’s network proxy to load the game. No gameplay protocol deviations. Exact model label was not verifiable.
