# dev-toolbox

A small collection of Linux desktop utilities for refining AI prompts and polishing text. The tools use Bash or Python and connect to the desktop through X11 utilities.

## Utilities

| Utility | What it does | Start here |
| --- | --- | --- |
| **Prompt Helper** | Opens an editable dialog, refines the text through the GapGPT API, then copies and pastes the result. | [`prompt_helper/README.md`](prompt_helper/README.md) |
| **Translator** | Translates Persian or mixed text into polished academic English, or improves English text. The launcher reads clipboard text; the Python script also accepts an argument, piped input, or the X11 primary selection. | [`translator/README.md`](translator/README.md) |

## Run a utility

Run commands from the repository root:

```bash
bash prompt_helper/prompt_helper.sh
bash translator/run_translator.sh
```

Both utilities use the GapGPT API. Set `GAPGPT_API_KEY` or save a local key in the location described by the utility's README. Keep local API key files private and out of version control.

The desktop flows are designed for Linux with an X11 session. See each utility's README for required packages, clipboard and paste behavior, and setup details.

## Setup notes

- **Prompt Helper** needs Zenity, Python 3 with `requests`, `xclip`, and `xdotool`. The refiner reads `GAPGPT_API_KEY` first, then `prompt_helper/.gapgpt_key`.
- **Translator** needs Python 3 with `requests`, `xclip`, and `notify-send` for the launcher flow. It reads `GAPGPT_API_KEY` first, then `translator/.api_translator`.

Both launchers currently refer to Python scripts through absolute paths under `/home/amir/Documents/dev-toolbox`; update those paths if the repository is installed elsewhere.

## Repository layout

```text
prompt_helper/   Zenity prompt refiner and its guide
translator/      Text translator and its guide
LICENSE          Licensing terms
AGENTS.md        Repository development guidance
STATE.md         Current repository status
```

There is no build system or automated test suite. See [`AGENTS.md`](AGENTS.md) for syntax checks and development guidance.
