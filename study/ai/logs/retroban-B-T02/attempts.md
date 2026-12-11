# Retroban B — Trial 2

Game URL: https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/retroban/B/#collection=Novoban;level=1

## Prompt provenance

The study protocol required a fresh isolated browser session, Novoban Level 1, and stopping at a solve or 40 verified player-position changes. The exact prompt for this pasted report was not independently verified.

## Recorded playtest report

The starting counter showed **0**. Rows and columns are numbered from 1 at the top left.

| Move | Key | Player position | Crate movement |
| --- | --- | --- | --- |
| 1 | Up | R6C5 → R5C5 | None |
| 2 | Up | R5C5 → R4C5 | None |

On move 7, Down moved the player from R2C3 to R3C3 and pushed the crate to R4C3, an ordinary floor square.

**Stop.** Novoban Level 1 remained unsolved. The counter displayed 40, both green goals were empty, and no completion message appeared. Stopped at the **40-move cap**.

| Rating | Score |
| --- | --- |
| Engagement | 8/10 |
| Functionality of controls, instructions, and feedback | 7/10 |
| Willingness to keep playing | 8/10 |
| **Total** | **23/30** |

**Strength.** The orange crates and green goals were easy to distinguish while planning pushes.

**Issue.** The dark gray move counter had low contrast against the charcoal background.

**Setup and interaction.** Python Playwright drove Chrome for Testing Headless Shell 151.0.7922.34 in a fresh non-persistent en-US context. The first proxy load returned net::ERR_CERT_AUTHORITY_INVALID. The retry worked after Chrome was configured to trust the environment proxy certificates. Certificate verification stayed enabled. Arrow-key inputs were verified against screenshots of the rendered board. No gameplay deviations were reported. The exact model label was unavailable.
