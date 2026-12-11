# Retroban A — Trial 2

Game URL: https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/retroban/A/#collection=Novoban;level=1

## Prompt provenance

The study protocol called for Novoban Level 1 in a fresh isolated browser session, with a stopping rule of solving the level or completing 40 player-position changes. The exact prompt for this pasted report was not independently verified.

## Recorded playtest report

**Novoban, Level 1.** The starting move counter showed **0**. The trial ended at **40 verified moves**, with the level unsolved.

| Move | Direction | Observed result |
| ---- | --------- | --------------- |
| 1 | Up | The player stepped one square up from the starting position. Neither crate moved. The counter changed from 0 to 1. |
| 2 | Up | The player stepped one more square up, stopping directly below the lower goal. Neither crate moved. The counter changed from 1 to 2. |
| 7 | Down | The upper crate slid one square down into the horizontal passage, and the player stepped into the crate’s former square. The counter changed from 6 to 7. |

My second downward push, on move 8, wedged the two crates together. A later blocked Up input left the player in place and the counter at 15. I stopped immediately after the 40th position change. The header still showed **Novoban · 40 · 1**, both green goals were uncovered, and no completion message appeared.

| Rating | Score |
| ------ | ----- |
| Engagement | 6/10 |
| Functionality of controls, instructions, and feedback | 7/10 |
| Willingness to keep playing | 6/10 |
| **Total** | **19/30** |

**Strength.** The white player, orange crates, and green goals were easy to distinguish, making pushes easy to verify.

**Issue.** The dark gray move counter was hard to read against the nearly black background.

**Setup.** Chrome for Testing Headless Shell 131.0.6778.33 with Python Playwright, using a fresh non-persistent context, English, and default game settings. The browser used the environment proxy and ignored its certificate error for this context. No gameplay protocol deviations. The exact model label was unavailable for verification.
