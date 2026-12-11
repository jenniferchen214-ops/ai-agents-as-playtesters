# AI Agents as Playtesters

UCLA bonus project by Jennifer Chen. Four browser games were compared in original and modified builds with six human participants and 40 completed AI trials.

## Submission files

| Requirement | Repository files |
| --- | --- |
| Game source | [Complete source archive](AI_Agents_as_Playtesters.zip), organized into `play/<game>/A/` and `play/<game>/B/`. [Source differences](Game_Modifications.patch) shows the actual lines changed. |
| AI agent evidence | [Trial index](study/ai/LOG_INDEX.md), [prompt protocol and examples](study/ai/PROMPTS.md), and [trial logs](study/ai/logs/). This study used tool-enabled agents. The repository submission uses the conversation-log option. |
| Human scores | [Anonymized Excel](study/Human_Playtest_Scores_Anonymized.xlsx) and [machine-readable CSV](study/human_scores.csv). |
| AI scores | [Trial-level CSV](study/ai/scores.csv). Each of the eight game/version groups has five completed trials. |

## Game versions

| Game | Original | Modified | Design change |
| --- | --- | --- | --- |
| water-sort | [A](https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/water-sort/A/) | [B](https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/water-sort/B/) | Highlight the selected tube with a yellow outline. |
| gem-match | [B](https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/gem-match/B/) | [A](https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/gem-match/A/) | Increase the move budget from 20 to 30. |
| 2048 | [A](https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/2048/A/) | [B](https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/2048/B/) | Explain the single-merge rule and add a worked example. |
| retroban | [B](https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/retroban/B/#collection=Novoban;level=1) | [A](https://jenniferchen214-ops.github.io/ai-agents-as-playtesters/play/retroban/A/#collection=Novoban;level=1) | Increase contrast in the default theme. |

The full archive includes runtime assets and upstream source and license notes. The source differences file is for inspection. Use the complete archive to run the builds.

## Setup and reproduction

1. Unzip `AI_Agents_as_Playtesters.zip` and open the enclosed `AI_Agents_as_Playtesters` directory in a terminal. Start a local server with `python3 -m http.server 8765 --bind 127.0.0.1`. Open `http://127.0.0.1:8765/` in a desktop browser. The hosted links above point to the equivalent study builds. The archive also includes the planned human order and participant instructions.
2. For the human A/B protocol, recruit six eligible players and ask each to play both builds of every game. Randomize three A-first and three B-first per game. Record actual first/second position after play. The published data retains differences between planned and actual order, and leaves unrecorded counts blank. Keep names and university IDs outside public data.
3. For AI, open an independent session for each game and version. Use the [prompt instructions](study/ai/PROMPTS.md), a tool-enabled assistant and a fresh browser context. Check the initial game state and stop at the game-specific rule. Record all three integer ratings, gameplay evidence, and setup deviations. The [trial index](study/ai/LOG_INDEX.md) links model and tool metadata and available prompts/replies. Some exact model labels and transcripts could not be recovered.
4. To reproduce the descriptive statistics, use the published files rather than the empty templates inside the archive. Copy the published `study/human_scores.csv`, `study/ai/scores.csv`, and the entire `study/ai/logs/` folder into the matching paths in the extracted project. The script checks the existence of log files referenced by the scores. Save a JSON version key with `{"water-sort":"B","gem-match":"A","2048":"B","retroban":"A"}`, then run `python3 analyze.py /path/to/version-key.json` from the extracted project directory. Each total is the sum of engagement, functionality and willingness to continue. Average by evaluator group, game and version. Use only completed AI trials. The analysis script will flag missing optional human notes and any recorded order deviations.

The protocol and results preserve observed data. Historical logs sometimes contain report summaries rather than full exports, and actual browser setup and model labels vary between trials.
