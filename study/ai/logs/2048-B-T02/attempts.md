# 2048 B — Trial 2

Game URL: https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/2048/B/

## Prompt provenance

The study protocol specified a fresh isolated browser, an English 4×4 board, and stopping after 30 board-changing moves or at Game Over. The exact prompt was not included with this report.

## Recorded playtest report

## Setup

2048 Version B (Hanazar 2048 v2.8.0). Default 4×4, English. Fresh, non-persistent context via Python Playwright. Starting score 0. Starting tiles: 2 at R1C1 and 2 at R3C1, confirmed via DOM and screenshot OCR. All other cells empty.

| Move | Direction | Observed result | Score |
| --- | --- | --- | --- |
| 1 | Down | The 2s at R1C1 and R3C1 merged into 4 at R4C1. A new 2 appeared at R4C3. DOM and screenshot OCR confirmed score 4 and Moves 1. | 0 → 4 |
| 2 | Right | The 4 at R4C1 slid to R4C3 and the 2 at R4C3 slid to R4C4. No merge. A new 2 appeared at R2C4. DOM and screenshot OCR confirmed score 4 and Moves 2. | 4 → 4 |

## Results

30 board-changing moves in 43 arrow inputs. The 13 inputs that did not change the board were excluded. Final game score **188**. Highest tile **32**. The move counter displayed 30, and the game-message DOM element did not indicate Game Over. The board had empty cells, and the agent reported capturing final screenshot 99_stop.png. Stopped at the 30-move cap.

| Rating | Score |
| --- | --- |
| Engagement | 7/10 |
| Functionality | 9/10 |
| Willingness to keep playing | 7/10 |
| Total | 23/30 |

**Strength.** Responsive arrow keys and reliable score and move counters. The Moves 30 display matched the independent board-change tally.

**Issue.** None observed.

**Environment and deviations.** Headless Chromium 149.0.7827.55 with Python Playwright sync API and keyboard.press(). Runtime model label: xiaomi/mimo-v2.6-pro. The initial launch failed with EACCES for the root-owned browser executable, and the Chromium install attempt timed out after 300 seconds (SIGTERM). The agent reported copying the browser files to a writable location and restoring execute permissions on that copy. An exploratory arrow key was sent in a disposable probe context solely to identify the tile DOM structure. The counted trial opened a separate fresh context. The score was read from .score-container because #score contained no text, and screenshot OCR cross-checked the first two moves.
