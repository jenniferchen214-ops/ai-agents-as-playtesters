# Retroban B — Trial 1

Game URL: https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/retroban/B/#collection=Novoban;level=1

## Prompt provenance

The study protocol required a fresh isolated browser session, Novoban Level 1, and stopping at a solve or 40 verified player-position changes. The exact prompt for this pasted report was not independently verified.

## Recorded playtest report

The starting counter showed **0**. Rows and columns are numbered from 1 at the top left.

| Move | Key | Player position | Crate movement |
| --- | --- | --- | --- |
| 1 | Up | R6C5 → R5C5 | None |
| 2 | Up | R5C5 → R4C5 | None |

On move 7, Down pushed the crate from R3C3 to R4C3, an ordinary floor square.

**Stop.** Novoban Level 1 was unsolved after 40 verified moves. The header still showed Level 1, the counter was 40, and both green goals were empty. Stopped at the **40-move cap**.

| Rating | Score |
| --- | --- |
| Engagement | 8/10 |
| Functionality of controls, instructions, and feedback | 8/10 |
| Willingness to keep playing | 8/10 |
| **Total** | **24/30** |

**Strength.** The white player, orange crates, and green goals were easy to distinguish after each move.

**Issue.** The gray move counter was dim against the dark background.

**Setup and interaction.** Python Playwright drove Chrome for Testing Headless Shell 151.0.7922.34 in a fresh non-persistent en-US context. Direct navigation returned net::ERR_EMPTY_RESPONSE. The configured HTTPS proxy worked after the environment-supplied CA was used in a temporary trust store. Certificate verification stayed enabled. Arrow-key inputs were verified against screenshots of the rendered board. No gameplay deviations were reported. The exact model label was unavailable.
