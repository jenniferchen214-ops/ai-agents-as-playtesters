# Retroban A — Trial 5

Game URL: https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/retroban/A/#collection=Novoban;level=1

## Prompt provenance

The study protocol required a fresh isolated browser session and stopping when Novoban Level 1 was solved or after 40 verified position changes. The exact prompt for this pasted report was not independently verified.

## Recorded playtest report

The title bar and URL fragment identified Novoban, Level 1. Default game settings, English UI, and starting move counter 0. The 7×8 rendered board showed the player at R6C5, crates at R3C3 and R6C3, and goals at R2C5 and R3C5. Coordinates are 1-indexed.

| Move | Key | Player position | Observed crate movement |
| --- | --- | --- | --- |
| 1 | Down | R6C5 → R7C5 | None |
| 2 | Up | R7C5 → R6C5 | None |
| 9 | Down | R2C3 → R3C3 | Crate at R3C3 moved to R4C3, a floor square. |

Pushes were also verified on moves 12, 13, 20, 21, 24, 28, 29, 30 and 40. No crate reached a goal in this run.

**Result.** All 40 inputs changed the player's position. The final header showed Novoban, Level 1 and Moves 40. Both goals were empty and there was no level-complete dialog. The player ended at R4C3 and the crates at R4C4 and R6C4. The agent reported a 60-move optimum from exhaustive search of the visible board, with 62 moves for its planned line. Neither estimate was independently verified.

| Rating | Score |
| --- | --- |
| Engagement | 6/10 |
| Functionality | 8/10 |
| Willingness to keep playing | 6/10 |
| **Total** | **20/30** |

**Strength.** All arrow presses registered exactly once, and the move counter tracked walks and pushes alongside the collection and level display.

**Issue reported.** The agent noted no move-par or on-goal progress feedback. No crate reached a goal during its 40 moves, so on-goal feedback was not directly tested in this run.

**Environment.** Chrome for Testing Headless Shell 149.0.7827.55 and Python Playwright sync API in a fresh non-persistent en-US context with no saved profile or storage. The bundled Chromium crashed and the /opt copies were not executable, so the agent used the workspace headless shell as executable_path. It clicked the start splash once. It planned a distinct move sequence from the visible board via exhaustive search and verified the rendered tiles after each keypress. Runtime model label: xiaomi/mimo-v2.6-pro.

The pasted report referenced playtest-retroban-A-run2-2026-12-11/ (report.md, start.png, stop-at-move-40.png). The report text was supplied; the referenced files were not attached.
