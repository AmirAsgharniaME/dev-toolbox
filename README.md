# dev-toolbox

A Linux desktop utility for polishing text. It uses Bash and Python and connects to the desktop through X11 utilities.

## Utilities

| Utility | What it does | Start here |
| --- | --- | --- |
| **Translator** | Translates Persian or mixed text into polished academic English, or improves English text. The launcher reads clipboard text; the Python script also accepts an argument, piped input, or the X11 primary selection. | [`translator/README.md`](translator/README.md) |

## Run a utility

Run commands from the repository root:

```bash
bash translator/run_translator.sh
```

The translator uses the GapGPT API. Set `GAPGPT_API_KEY` or save a local key as `translator/.api_translator`. Keep local API key files private and out of version control.

The desktop flow is designed for Linux with an X11 session. See the utility's README for required packages, clipboard behavior, and setup details.

## Setup notes

- **Translator** needs Python 3 with `requests`, `xclip`, and `notify-send` for the launcher flow. It reads `GAPGPT_API_KEY` first, then `translator/.api_translator`.

The translator launcher currently refers to its Python script through an absolute path under `/home/amir/Documents/dev-toolbox`; update that path if the repository is installed elsewhere.

## Repository layout

```text
translator/      Text translator and its guide
LICENSE          Licensing terms
AGENTS.md        Repository development guidance
STATE.md         Current repository status
```

There is no build system or automated test suite. See [`AGENTS.md`](AGENTS.md) for syntax checks and development guidance.
