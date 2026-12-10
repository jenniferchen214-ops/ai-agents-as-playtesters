# Gem Match A — Trial 4

## Prompt

The related Work-mode prompt is recorded under [Trial 3](../gem-match-A-T03/attempts.md#prompt). The exact prompt for this run was not independently verified.

## Agent response

## Gem Match, Version A

**Trial complete.** The board started at **0 points with 30 moves**. I finished the same board with **1,350 points, 30 verified successful swaps, and 0 moves remaining**.

Rows are numbered from top to bottom and columns from left to right, starting at 1.

| Swap | Positions | Observed result after the board settled |
| ---- | --------- | --------------------------------------- |
| 1 | Row 2, column 4 ↔ row 2, column 5 | Three blue gems cleared horizontally in row 2, columns 2–4. Six cells changed color. Score rose from 0 to 30, and moves dropped from 30 to 29. |
| 2 | Row 2, column 1 ↔ row 2, column 2 | Three purple gems cleared vertically in column 1, rows 1–3. Three cells changed color. Score rose from 30 to 60, and moves dropped from 29 to 28. |

I verified that the board changed and the move counter dropped by exactly one after each swap. I stopped after swap 30, when the settled board showed **0 moves** and displayed **“Out of moves! Press New Board.”**

| Rating | Score |
| ------ | ----- |
| Engagement | 8/10 |
| Functionality of controls, instructions, and feedback | 8/10 |
| Willingness to keep playing | 7/10 |
| **Total** | **23/30** |

**Strength.** Cascades made move selection engaging. One swap cleared an orange row and a green column at once and added 120 points after the board settled.

**Issue.** The game displayed “Nice! Cascades scored points.” after both 30-point single matches and larger clears, so the message gave little detail about what the swap achieved.

**Setup.** I used Playwright with headless Chrome for Testing 131.0.6778.85 in a fresh, isolated context with default game settings. The bundled Chromium executable was missing, so I used Chrome for Testing and loaded the live site through the workspace HTTPS proxy with browser certificate verification disabled. Every swap used two clicks on the rendered board. The assistant was Codex, and the exact model label was unavailable.
