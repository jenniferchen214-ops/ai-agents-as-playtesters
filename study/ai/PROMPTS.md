# AI playtest prompts

The archived base prompt and documented examples below support reproduction. Use the linked trial folder when a prompt is paired to a specific response. Some trial logs have a final-report summary and an unverified or missing original instruction.

## Archived study prompt template

```text
You are an independent browser game playtester. Open this game in a fresh browser session and play it yourself using the browser tool.

Game: [GAME]
Play link: [PLAY_URL]
Stop rule: [STOP_RULE]

Use English and default settings. Play one attempt. Avoid reset, level switching, autoplay, solutions, other versions, external guides, source files, and earlier conversations. Use visible page interaction. Record briefly what actions you took and what changed in the board, counters, or game messages. If the game or browser tool prevents you from reaching the stop rule, report the blocker and partial progress without ratings.

When you reach the stop rule, give three whole-number ratings from 1 to 10. Engagement: 1 = disengaged, 10 = fully engaged. Functionality: 1 = controls and interface got in the way, 10 = controls and interface worked very well. Willingness to continue playing: 1 = would stop here, 10 = would definitely keep playing.

Return the three scores, one short functionality pro and con grounded in play, the number of valid moves or steps, the stop reason, any protocol deviation, and the browser/tool and exact model label if you can verify it. If a model label is unavailable, state that so the coordinator can capture it from the chat settings.
```

## Game-specific substitutions
| Game | A and B play links | Stopping rule |
| --- | --- | --- |
| water-sort | [A](https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/water-sort/A/), [B](https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/water-sort/B/) | Stop when Level 1 clears or after 25 verified legal pours, whichever occurs first. |
| gem-match | [A](https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/gem-match/A/), [B](https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/gem-match/B/) | Stop when the board runs out of moves, or after verifying that no adjacent swap can make a legal match. Record the displayed move budget and remaining moves. |
| 2048 | [A](https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/2048/A/), [B](https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/2048/B/) | Use the default 4×4 board. Stop after 30 board-changing moves or when Game Over is displayed, whichever comes first. |
| retroban | [A](https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/retroban/A/#collection=Novoban;level=1), [B](https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/retroban/B/#collection=Novoban;level=1) | Use Novoban Level 1. Stop when it is solved or after 40 verified player-position changes, whichever comes first. |

## Setup used for browser-controlled play
Use the terminal Playwright setup or an interactive browser tool that can open an isolated session. With Python Playwright, launch Chrome/Chromium, call `browser.new_context(locale="en-US")`, create a page and verify the game on screen before the first input. Use default game settings. When recording a rerun, save the exact input and output, model and browser versions if known, and deviations. Rate engagement, functionality and willingness to continue separately on the 1–10 scale.
## Examples from the recorded materials
- [Water Sort A Trial 1](logs/water-sort-A-T01/attempts.md) includes a prompt and response for the failed and completed attempts.
- [Gem Match A Trial 1](logs/gem-match-A-T01/attempts.md) includes a prompt and response.
- [Retroban B Trial 5 raw exchange](retroban-B-T05-original-exchange.txt) preserves the supplied instruction and response text. It reports `xiaomi/mimo-v2.6-pro` and Python Playwright 1.66.0. The instruction names ChatGPT Work, while the response supplies the runtime model.
