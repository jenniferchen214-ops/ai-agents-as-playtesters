# Retroban A — Trial 3

Game URL: https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/retroban/A/#collection=Novoban;level=1

## Prompt provenance

The study protocol specified a fresh isolated browser and stopping at a solve or 40 player-position changes. The exact prompt for this pasted report was not independently verified.

## Recorded playtest report

**Setup.** Retroban A, Novoban Level 1, verified in the title bar and URL fragment. Starting count 0. English UI, default settings. The agent used Chrome for Testing Headless Shell 149.0.7827.55 and Python Playwright in a fresh context with locale en-US and no saved storage.

Starting board (7×8, 1-indexed): player R6C5, crates R3C3 and R6C3, goals R2C5 and R3C5, and walls framing three corridors.

| Move | Key | Player position | Observed result |
| --- | --- | --- | --- |
| 1 | Up | R6C5 → R5C5 | No crate moved. |
| 2 | Up | R5C5 → R4C5 | No crate moved. |
| 7 | Down | R2C3 → R3C3 | The crate moved from R3C3 to R4C3, off-goal. |

**Result.** All 40 inputs changed the player position, with 0 blocked inputs. The title bar showed Novoban, Level 1 and Moves 40. No completion dialog appeared. Both goals remained empty, and the crates were at R4C5 and R6C4. The agent reported finding a 60-move optimum by exhaustive search of the visible board. This search result was not independently verified.

| Rating | Score |
| --- | --- |
| Engagement | 6/10 |
| Functionality | 8/10 |
| Willingness to keep playing | 6/10 |
| **Total** | **20/30** |

**Strength.** Every input registered exactly once. The live collection, level, and move display plus the undo, reset, next, and help controls made state verification reliable.

**Issue.** The first level offered no move-par or difficulty hint to set expectations. The agent reported a steep first-level difficulty based on its 60-move search result.

**Environment and method.** Python Playwright keyboard presses with rendered tile and screenshot verification after each input. The bundled Chromium segfaulted and the /opt copies were non-executable. The agent reported making the workspace headless-shell build executable and launching it with executable_path in a fresh isolated context. It clicked the start splash once and planned moves by exhaustive search of the visible board. Runtime model label: xiaomi/mimo-v2.6-pro.

The pasted report references report.md, start.png and stop-at-move-40.png in playtest-retroban-A-2026-12-11/. Those files were not attached to the pasted report.
