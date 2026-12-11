# AI agent and conversation records

This project used tool-enabled AI assistants as playtesters. The reviewed project files contain browser game source code, a score analysis script, and playtest prompts and replies. They do not contain a standalone agent program written for this study. Python Playwright, browser interaction and any temporary scripts described in logs were execution tools. No unrecovered script is presented as source code.

ChatGPT Work and Codex are recorded in the project history. Logs that identify the Xiaomi MiMo runtime use the label `xiaomi/mimo-v2.6-pro`. The exact client or model for a given trial is reported only when evidenced. Browser tools included Python/terminal Playwright and interactive browser controls. See [the actual recorded model/browser fields](scores.csv).

Use [PROMPTS.md](PROMPTS.md) for the archived template and instructions. “Prompt text present” means the log includes instruction text. The exact trial pairing still follows each log’s provenance note. “Report only” means a response/report is present and the precise original prompt has not been recovered. The original exchanges may contain additional tool calls not included in the repository summaries.

| Completed trial | Model recorded | Tool recorded | Evidence |
| --- | --- | --- | --- |
| [2048-A-T01](logs/2048-A-T01/attempts.md) | Unverified | Python Playwright | Report only |
| [2048-A-T02](logs/2048-A-T02/attempts.md) | Unverified | Python Playwright | Report only |
| [2048-A-T03](logs/2048-A-T03/attempts.md) | Unverified | Python Playwright 1.62.0 | Report only |
| [2048-A-T04](logs/2048-A-T04/attempts.md) | Unverified | Python Playwright | Report only |
| [2048-A-T05](logs/2048-A-T05/attempts.md) | Unverified | Python Playwright 1.62.0 | Report only |
| [2048-B-T01](logs/2048-B-T01/attempts.md) | xiaomi/mimo-v2.6-pro | Python Playwright 1.65.2 | Report only |
| [2048-B-T02](logs/2048-B-T02/attempts.md) | xiaomi/mimo-v2.6-pro | Python Playwright (sync API) | Report only |
| [2048-B-T03](logs/2048-B-T03/attempts.md) | Unverified | Python Playwright | Report only |
| [2048-B-T04](logs/2048-B-T04/attempts.md) | Unverified | Python Playwright | Report only |
| [2048-B-T05](logs/2048-B-T05/attempts.md) | Unverified | Python Playwright | Report only |
| [gem-match-A-T01](logs/gem-match-A-T01/attempts.md) | GPT-6 | Playwright 1.65.2 (terminal) | Prompt text present |
| [gem-match-A-T02](logs/gem-match-A-T02/attempts.md) | GPT-6 (Codex) | Playwright 1.62.1 | Prompt text present |
| [gem-match-A-T03](logs/gem-match-A-T03/attempts.md) | GPT-6 (Codex) | Playwright 1.62.0 | Prompt text present |
| [gem-match-A-T04](logs/gem-match-A-T04/attempts.md) | Codex (exact model unavailable) | Playwright | Report only |
| [gem-match-A-T05](logs/gem-match-A-T05/attempts.md) | Codex (exact model unavailable) | Playwright | Report only |
| [gem-match-B-T01](logs/gem-match-B-T01/attempts.md) | Unverified | Playwright (terminal) | Prompt text present |
| [gem-match-B-T02](logs/gem-match-B-T02/attempts.md) | GPT-6 (Codex) | Python Playwright | Prompt text present |
| [gem-match-B-T03](logs/gem-match-B-T03/attempts.md) | Unverified | Python Playwright | Prompt text present |
| [gem-match-B-T04](logs/gem-match-B-T04/attempts.md) | Unverified | Playwright | Prompt text present |
| [gem-match-B-T05](logs/gem-match-B-T05/attempts.md) | Unverified | Interactive browser tool | Prompt text present |
| [retroban-A-T01](logs/retroban-A-T01/attempts.md) | Unverified | Python Playwright 1.62.0 | Report only |
| [retroban-A-T02](logs/retroban-A-T02/attempts.md) | Unverified | Python Playwright | Report only |
| [retroban-A-T03](logs/retroban-A-T03/attempts.md) | xiaomi/mimo-v2.6-pro | Python Playwright | Report only |
| [retroban-A-T04](logs/retroban-A-T04/attempts.md) | Unverified | Python Playwright | Report only |
| [retroban-A-T05](logs/retroban-A-T05/attempts.md) | xiaomi/mimo-v2.6-pro | Python Playwright (sync API) | Report only |
| [retroban-B-T01](logs/retroban-B-T01/attempts.md) | Unverified | Python Playwright | Report only |
| [retroban-B-T02](logs/retroban-B-T02/attempts.md) | Unverified | Python Playwright | Report only |
| [retroban-B-T03](logs/retroban-B-T03/attempts.md) | xiaomi/mimo-v2.6-pro | Python Playwright 1.61.0 | Report only |
| [retroban-B-T04](logs/retroban-B-T04/attempts.md) | xiaomi/mimo-v2.6-pro | Python Playwright (sync API) | Report only |
| [retroban-B-T05](logs/retroban-B-T05/attempts.md) | xiaomi/mimo-v2.6-pro | Python Playwright 1.66.0 | [Original prompt and response](retroban-B-T05-original-exchange.txt) |
| [water-sort-A-T01](logs/water-sort-A-T01/attempts.md) | Unverified | Interactive browser tool (exact tool unverified) | Prompt text present |
| [water-sort-A-T02](logs/water-sort-A-T02/attempts.md) | Unverified | Interactive browser tool (exact tool unverified) | Prompt text present |
| [water-sort-A-T03](logs/water-sort-A-T03/attempts.md) | Unverified | Codex Computer Use (cua_repl) | Prompt text present |
| [water-sort-A-T04](logs/water-sort-A-T04/attempts.md) | Unverified | Playwright | Prompt text present |
| [water-sort-A-T05](logs/water-sort-A-T05/attempts.md) | Unverified | Playwright | Prompt text present |
| [water-sort-B-T01](logs/water-sort-B-T01/attempts.md) | Unverified | Codex Computer Use (cua_repl) | Prompt text present |
| [water-sort-B-T02](logs/water-sort-B-T02/attempts.md) | Unverified | Playwright 1.65.2 (terminal) | Prompt text present |
| [water-sort-B-T03](logs/water-sort-B-T03/attempts.md) | GPT-6 family (exact variant unverified) | Playwright 1.65.2 (terminal) | Prompt text present |
| [water-sort-B-T04](logs/water-sort-B-T04/attempts.md) | Codex (GPT-6 family; exact variant unverified) | Playwright 1.65.2 (terminal) | Prompt text present |
| [water-sort-B-T05](logs/water-sort-B-T05/attempts.md) | GPT-6 (Codex) | Playwright 1.65.2 (terminal) | Prompt text present |

Rows marked failed in the scores file remain in the repository for provenance and are excluded from the completed counts. Missing original conversation exports or attachments are not represented as recovered.
