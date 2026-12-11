# Retroban A — Trial 4

Game URL: https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/retroban/A/#collection=Novoban;level=1

## Prompt provenance

The study protocol specified a fresh isolated browser and stopping at a solve or 40 player-position changes. The exact prompt for this pasted report was not independently verified.

## Recorded playtest report

**Trial complete.** Retroban / Sokoban, Version A, Novoban Level 1 ended **unsolved after 40 verified moves**. The on-screen counter started at **0** and ended at **40**. The board still showed Level 1, with one crate on a goal and the other goal empty.

Rows and columns are numbered from the top-left of the board’s bounding rectangle.

| Move | Key | Player position | Observed result |
| --- | --- | --- | --- |
| 1 | Up | R6C5 → R5C5 | The player moved one square. Neither crate moved. |
| 2 | Up | R5C5 → R4C5 | The player moved one square. Neither crate moved. |
| 19 | Up | R4C5 → R3C5 | The player pushed a crate from R3C5 onto the goal at R2C5. |

| Rating | Score |
| --- | --- |
| Engagement | 7/10 |
| Functionality of controls, instructions, and feedback | 8/10 |
| Willingness to keep playing | 7/10 |
| **Total** | **22/30** |

**Strength.** Green markings remained visible around the crate on the goal, making it easy to confirm the placement.

**Issue.** The game gave no visible feedback when a push stranded the second crate in the bottom-left corner.

**Setup.** Chrome for Testing Headless Shell 151.0.7922.34 with Python Playwright in a fresh, non-persistent en-US context and default settings. The system Chromium executable was missing. The agent used installed Headless Shell with the workspace proxy after net::ERR_EMPTY_RESPONSE. Each move was checked from the rendered board after arrow-key input. Blocked inputs were excluded. Exact model label unverified.
