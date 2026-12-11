# 2048 B — Trial 3

Game URL: https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/2048/B/

## Prompt provenance

The 2048 B study protocol called for a fresh isolated browser context, the default English 4×4 board, and stopping at 30 board-changing moves or Game Over. The exact prompt for this report was not independently verified.

## Recorded playtest report

Starting score **0**. Initial tiles: 2 at R1C2 and 2 at R1C4. Rows are numbered top to bottom and columns left to right.

| Move | Direction | Observed board change | Score |
| --- | --- | --- | --- |
| 1 | Left | The two starting 2s merged into a 4 at R1C1. A new 2 appeared at R1C3. | 0 → 4 |
| 2 | Down | The 4 slid from R1C1 to R4C1, and the 2 slid from R1C3 to R4C3. A new 2 appeared at R4C2. | 4 → 4 |

Stopped after **30 verified board-changing moves**. Final score **188**. Highest tile **32**. On the final Right input, the 32 slid from R4C1 to R4C2 and the move counter advanced from 29 to 30. Score stayed at 188. Two inputs left the board unchanged and were excluded. No Game Over message appeared.

| Rating | Score |
| --- | --- |
| Engagement | 8/10 |
| Functionality | 9/10 |
| Willingness to keep playing | 8/10 |
| Total | 25/30 |

**Strength.** The separate move and score counters made it easy to confirm that a slide registered even when it earned no points.

**Issue.** The page displayed “Offline play is unavailable. Online play still works.” Online gameplay continued through move 30.

**Setup.** Python Playwright with Chrome for Testing Headless Shell 149.0.7827.55. Standard Playwright download returned HTTP 403; the agent reported downloading Headless Shell directly. Initial page load returned net::ERR_EMPTY_RESPONSE. The fresh non-persistent session used the environment HTTPS proxy with certificate errors ignored. No gameplay deviations reported. Exact model label unverified.
