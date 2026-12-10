# 2048 A — Trial 1

## Prompt provenance

The 2048 A study protocol used a fresh isolated browser context, an English 4×4 board and a stopping rule of 30 board-changing moves or Game Over. The exact prompt for this pasted report was not independently verified.

## Recorded playtest report

The agent reported 30 verified board-changing moves on the default English 4×4 board. Starting score 0. Starting tiles: 2 at R1C1 and 2 at R1C2.

| Move | Arrow key | Observed result | Score |
| --- | --- | --- | --- |
| 1 | Left | The two starting 2s merged into a 4 at R1C1. A new 2 appeared at R2C3. | 0 → 4 |
| 2 | Up | The 2 at R2C3 slid to R1C3. The 4 stayed at R1C1, and a new 2 appeared at R1C2. | 4 → 4 |

Final score **188**. Highest tile **32**. The on-screen counter read Moves 30. The highest tile was 32 at R3C4. The agent compared settled boards and stopped at move 30. No Game Over message appeared.

| Rating | Reported score |
| --- | --- |
| Engagement | 8/10 |
| Functionality | 8/10 |
| Willingness to keep playing | 8/10 |
| Total | 24/30 |

**Strength.** The separate score and move counters made it easy to confirm a successful slide even when the score stayed the same, as on move 2.

**Issue.** At the initial 1280×720 viewport, the lower part of the board and the instructions were below the fold.

**Setup.** I used Chromium 158.0.8127.0 with Python Playwright in a fresh, non-persistent context. The standard Playwright Chromium download returned HTTP 403, so I used a packaged Chromium executable and the environment’s proxy. No gameplay protocol deviations. The exact model label was unavailable for verification.
