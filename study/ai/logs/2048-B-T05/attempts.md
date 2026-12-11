# 2048 B — Trial 5

Game URL: https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/2048/B/

## Prompt provenance

The 2048 B study protocol called for a fresh isolated browser context, the default English 4×4 board, and stopping at 30 board-changing moves or Game Over. The exact prompt for this report was not independently verified.

## Recorded playtest report

Starting score **0**. Initial tiles: 2 at R1C1 and 2 at R3C3. Rows are numbered top to bottom and columns left to right.

| Move | Direction | Observed board change | Score |
| --- | --- | --- | --- |
| 1 | Left | The 2 at R3C3 slid to R3C1. The 2 at R1C1 stayed in place. A new 2 appeared at R3C4. | 0 → 0 |
| 2 | Down | The 2s at R1C1 and R3C1 merged into a 4 at R4C1. The 2 at R3C4 slid to R4C4. A new 2 appeared at R3C1. | 0 → 4 |

Stopped after **30 verified board-changing moves**. Final score **192**. Highest tile **32**. The last Right input changed the settled board. Moves 30 and Score 192 were displayed. The 32 was visible at R3C4. No Game Over message appeared.

| Rating | Score |
| --- | --- |
| Engagement | 8/10 |
| Functionality | 9/10 |
| Willingness to keep playing | 8/10 |
| Total | 25/30 |

**Strength.** The move counter advanced on the first slide while the score stayed at 0, giving clear feedback that the input counted.

**Issue.** The page displayed “Offline play is unavailable. Online play still works.” Online gameplay continued through move 30.

**Setup.** Python Playwright with Chrome for Testing Headless Shell 149.0.7827.55. Direct navigation returned net::ERR_EMPTY_RESPONSE. The agent reported a fresh non-persistent context using the environment HTTPS proxy with certificate-error checks disabled. No gameplay deviations reported. Exact model label unverified.
