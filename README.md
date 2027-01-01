# Prompt Lab

[![License: MIT](https://img.shields.io/github/license/tuancookiez-hub/hermes-prompt-lab)](LICENSE) [![Python](https://img.shields.io/github/languages/top/tuancookiez-hub/hermes-prompt-lab)](https://www.python.org/) [![Hermes plugin](https://img.shields.io/badge/Hermes-plugin-blueviolet)](https://hermesagent.com/docs/user-guide/features/plugin-catalog) [![Last commit](https://img.shields.io/github/last-commit/tuancookiez-hub/hermes-prompt-lab)](https://github.com/tuancookiez-hub/hermes-prompt-lab/commits/main)

Rewrites a normal request as a clearer prompt for an AI agent, in a voice you choose.

![Typing a request, pressing the sparkle, then switching the voice in Settings and rewriting again](assets/demo.gif)

The recording is from 0.3.0, so its voice list shows `friendly` and `expert`, which 0.5.0 replaced with `clarify` and `verify`.

## Install

```bash
hermes plugins install https://github.com/tuancookiez-hub/hermes-prompt-lab
hermes plugins enable prompt-lab
```

Then turn on its Desktop part in Hermes Desktop under Capabilities > Plugins. Desktop asks before running any plugin's Desktop code.

## Use

In Hermes Desktop, type your request and press the sparkle button beside Send, or use `Ctrl+Alt+E` (`Cmd+Alt+E` on macOS). The rewrite replaces your draft so you can read and edit it before sending. Undo puts back what you typed. Press the button again while it runs to cancel. Your draft is never overwritten if you change it or switch chats during a rewrite.

In any other Hermes chat, use the command:

```text
/promptlab fix the csv export it drops the last row and dont change the api
```

## Pick a voice

Open Settings > Plugins > prompt-lab and choose a **Voice**. The command palette entry **Prompt Lab: choose voice** opens that page directly. The next rewrite uses it, with no restart. Each profile keeps its own choice.

![Prompt Lab's settings page with the Voice dropdown and the Custom voice field](assets/settings.png)

| Voice | What you get |
|---|---|
| `structured` (default) | Goal, Context, Steps, Constraints and Done when headings |
| `concise` | One short, direct paragraph |
| `detailed` | A full brief with requirements and edge cases |
| `clarify` | The request, then the questions the agent should ask you before it starts, instead of guessing |
| `verify` | The request, then the proof the agent must show before it calls the work done |
| `custom` | Your own words from **Custom voice** |

A setting saved as `friendly` or `expert`, which 0.5.0 removed, rewrites as `structured`.

The same request in four voices, from real runs on `tencent/hy4`:

**structured**

```text
Goal: Fix the CSV export so it does not drop the last row without changing the API.

Context:
- The CSV export currently drops the last row.
- The API must remain unchanged.

Steps:
1. Locate the CSV export logic and identify why the last row is dropped.
2. Fix the export behavior so the last row is included.
3. Verify the API remains unchanged.

Done when:
- CSV export includes the last row.
- The API is unchanged.
```

**clarify**

```text
Fix the CSV export so it does not drop the last row, and do not change the API.

Before you start, ask me:
- Which CSV export is meant?
- Should the existing API behavior stay exactly as it is?
```

**verify**

```text
Fix the CSV export so it no longer drops the last row, and do not change the API.

Prove it:
- Reproduce the missing last row before the fix.
- Show a test that fails before the change and passes after.
- Show the CSV export output includes the last row.
- Show the API remains unchanged.
```

**custom**, with *Write like a product manager briefing an engineer, and end with one line saying what done looks like.*

```text
Fix the CSV export so it no longer drops the last row, and don’t change the API.

Done looks like: the CSV export includes the last row and the API remains unchanged.
```

Every voice keeps the language of your request, your names and details, and any `@file` references or `/commands`. It adds no features you didn't ask for. Requests under three words are left unchanged, and so is a draft already written with these headings when the voice is `structured`. The button leaves slash commands alone and never sends anything for you.

## Model

A rewrite in an open chat uses that chat's model. In a new chat, and for `/promptlab`, it runs on the `prompt_lab` auxiliary task, which uses your main model by default with reasoning off, because long reasoning made short rewrites time out on `tencent/hy4`. Change that under `auxiliary.prompt_lab` in `config.yaml`.

## What it does on your machine

- **Model calls:** each rewrite is one extra call to your configured model, billed by your provider.
- **Data sent to that model:** only your request and the voice instructions. No files are read.
- **No sessions or tools:** the button makes one stateless `llm.oneshot` call. It creates no session, runs no tools and writes nothing to a chat. In an open chat it uses that chat's model.
- **Local storage:** your voice choice is saved in `config.yaml` under `plugins.entries.prompt-lab.settings`. Rewrites made with the `/promptlab` command are logged in Hermes plugin storage; button rewrites are not stored.
- **Not used:** background work, telemetry, shell commands, and network calls of its own.

## Results so far

There is no evidence yet that these rewrites improve agent results. An earlier design was tested in a small pilot and showed no gain; see `bench/results/20261106-234337/PILOT-NOTES.md`. That benchmark is on hold and has not tested this rewriter.

## Development

Python tests, from the `tests` folder:

```bash
python -m pytest -q
```

Desktop button tests, from the repo root:

```bash
node --test tests/desktop.test.mjs
```

`bench/` is dev-only and Hermes never loads it.

## Support

<a href="https://ko-fi.com/tuandev"><img src="https://raw.githubusercontent.com/tuancookiez-hub/.github/main/assets/kofi.png" width="640" alt="Buy me a coffee: scan the code or click to open ko-fi.com/tuandev"></a>
