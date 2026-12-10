# 2048 B — Trial 1

Game URL: https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/2048/B/

## Prompt provenance

The study protocol specified a fresh isolated browser, an English 4×4 board, and stopping after 30 board-changing moves or at Game Over. The exact prompt was not included with this report.

## Recorded playtest report

## Setup

2048 Version B (Hanazar 2048 v2.8.0). Default 4×4, English, fresh isolated context with no saved progress. Starting score 0. Starting tiles: 2 at R3C1 and 2 at R1C4, cross-verified with a multimodal reading of a screenshot.

| Move | Direction | Observed result | Score |
| --- | --- | --- | --- |
| 1 | Left | The 2 at R1C4 slid to R1C1. No merge. A new 2 spawned at R4C1. | 0 → 0 |
| 2 | Down | The 2s at R3C1 and R4C1 merged into 4 at R4C1. The 2 at R1C1 slid to R3C1. A new 2 spawned at R4C4. | 0 → 4 |

## Results

30 arrow inputs, all 30 changed the board. Final game score **192**. Highest tile **32**. Stopped at the 30-move cap. DOM showed no visible game-over overlay, and a multimodal reading of the final screenshot matched the DOM for score 192 and visible tiles (4/8/2/32/16/4/4). The screenshot showed no Game Over overlay and a timer of 00:12.

| Rating | Score |
| --- | --- |
| Engagement | 7/10 |
| Functionality | 9/10 |
| Willingness to keep playing | 7/10 |
| Total | 23/30 |

**Strength.** Responsive arrow keys produced immediate board changes, and merge animations, score feedback and concise instructions made the rules easy to follow.

**Issue.** The page showed “Loading game…” for several seconds before the initial tiles appeared.

**Environment and deviations.** Chrome for Testing 149.0.7827.55 (headless shell) with Python Playwright 1.65.2. Runtime model label: xiaomi/mimo-v2.6-pro. The bundled browser lacked execute permission and elevated chmod was unavailable. The agent reported copying the headless shell to the workspace and running it from there. Moves were chosen by a visible-board heuristic that preferred more open cells. DOM inspection was used to read score and tile positions. A click on the game container focused keyboard input. No restart, undo, autoplay, board-size change, source code or guides.
