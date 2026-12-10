# 2048 A — Trial 2

## Prompt provenance

The study protocol used a fresh isolated browser context, the default English 4×4 board and a stopping rule of 30 board-changing moves or Game Over. The exact prompt for this pasted report was not independently verified.

## Recorded playtest report

Starting score 0. Initial tiles: 2 at R1C3 and 2 at R2C2. The agent reported 30 verified board-changing moves on the default English 4×4 board.

| Move | Arrow key | Observed result | Score |
| --- | --- | --- | --- |
| 1 | Left | Both starting tiles slid to column 1 in their respective rows. A new 2 appeared at row 3, column 4. | 0 → 0 |
| 2 | Down | The two 2s in column 1 merged into a 4 at row 4, column 1. The 2 in column 4 slid to row 4. A new 2 appeared at row 3, column 3. | 0 → 4 |

Final score **192**. Highest tile **32**. The counter read Moves 30 and Score 192, with the 32 tile at R4C1. The agent compared the settled board after inputs and stopped at the 30th board-changing move. No Game Over message appeared.

| Rating | Reported score |
| --- | --- |
| Engagement | 8/10 |
| Functionality | 9/10 |
| Willingness to keep playing | 8/10 |
| Total | 25/30 |

**Strength.** The separate move counter made it easy to confirm a successful slide even when the score stayed at zero.

**Issue.** At the initial 1280×720 viewport, the bottom half of the board and the instructions below it were off-screen.

**Setup.** Chrome Headless Shell 151.0.7922.34, controlled with Python Playwright in a fresh, non-persistent en-US context. The system Chromium launcher could not find /usr/lib/chromium/chromium, and python -m playwright install chromium returned HTTP 403. I used an available Chrome Headless Shell executable and configured the session proxy after the first navigation returned net::ERR_EMPTY_RESPONSE. I enlarged the viewport after move 30 to verify the full board on screen. Gameplay followed the requested protocol. The exact model label was unavailable for verification.
