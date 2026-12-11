# 2048 B — Trial 4

Game URL: https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/2048/B/

## Prompt provenance

The 2048 B study protocol called for a fresh isolated browser context, the default English 4×4 board, and stopping at 30 board-changing moves or Game Over. The exact prompt for this report was not independently verified.

## Recorded playtest report

Starting score **0**. Initial tiles: 2 at R3C3 and 2 at R4C2. Rows are numbered top to bottom and columns left to right.

| Move | Direction | Observed board change | Score |
| --- | --- | --- | --- |
| 1 | Down | The 2 at R3C3 slid to R4C3. The 2 at R4C2 stayed in place. A new 4 appeared at R3C4. | 0 → 0 |
| 2 | Left | The 4 at R3C4 slid to R3C1. The two 2s at R4C2 and R4C3 merged into a 4 at R4C1. A new 2 appeared at R3C4. | 0 → 4 |

Stopped after **30 verified board-changing moves**. Final score **192**. Highest tile **32**. The final Left move merged two 2s in row 2 and two 4s in row 3. Score rose from 180 to 192. Moves advanced from 29 to 30. No Game Over message appeared.

| Rating | Score |
| --- | --- |
| Engagement | 8/10 |
| Functionality | 9/10 |
| Willingness to keep playing | 8/10 |
| Total | 25/30 |

**Strength.** Separate Score and Moves counters made it easy to confirm that a slide counted even when it earned no points.

**Issue.** The page displayed “Offline play is unavailable. Online play still works.” Online gameplay continued through move 30.

**Setup.** Python Playwright with Chrome for Testing Headless Shell 149.0.7827.55. Initial navigation returned net::ERR_EMPTY_RESPONSE. Retrying through the environment HTTPS proxy succeeded in a fresh non-persistent context with empty initial storage. No gameplay deviations reported. Exact model label unverified.
