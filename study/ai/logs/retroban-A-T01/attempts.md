# Retroban A — Trial 1

Game URL: https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/retroban/A/#collection=Novoban;level=1

## Prompt provenance

The study protocol called for Novoban Level 1 in a fresh isolated browser session, with a stopping rule of solving the level or completing 40 player-position changes. The exact prompt for this pasted report was not independently verified.

## Recorded playtest report

**Trial complete.** Retroban / Sokoban, Version A, ended at **40 verified moves**. Novoban Level 1 remained unsolved. The final screen still showed Level 1, the move counter read **40**, and both goal squares were empty.

The starting counter was **0**. Rows are numbered from top to bottom and columns from left to right, beginning at the board’s bounding rectangle.

| Move | Arrow key | Player position | Observed result |
| ---- | --------- | --------------- | --------------- |
| 1 | Up | R6C5 → R5C5 | Player moved one square. Neither crate moved. |
| 2 | Up | R5C5 → R4C5 | Player moved one square. Neither crate moved. |
| 7 | Down | R2C3 → R3C3 | Player pushed a crate from R3C3 to R4C3, a regular floor square. |

| Rating | Score |
| ------ | ----- |
| Engagement | 7/10 |
| Functionality of controls, instructions, and feedback | 8/10 |
| Willingness to keep playing | 8/10 |
| **Total** | **23/30** |

**Strength.** The white player, orange crates, and green goals were easy to distinguish, so I could verify each move from the board. **Issue.** The move counter was dark gray against a nearly black background, which made it harder to read than the tiles.

**Setup and method.** I used Chrome for Testing Headless Shell 151.0.7922.34 with Python Playwright 1.62.0 in a fresh, non-persistent en-US context with default game settings. The installed Chromium executable was missing and Playwright’s download returned HTTP 403, so I downloaded the headless shell directly from Google. I used a local route search on a transcription of the visible board to plan the moves, then sent arrow keys through the game interface in batches that checked the settled screenshot after each input before sending the next key. The exact model label was unavailable.
