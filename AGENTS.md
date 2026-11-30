# Repository Guidelines

## Project Structure & Module Organization

This repository contains two standalone Linux desktop utilities. `prompt_helper/prompt_helper.sh` opens a Zenity prompt and uses `prompt_helper/refine_prompt.py` to refine it through the GapGPT API. `translator/run_translator.sh` reads clipboard text and launches `translator/translator.py`; the Python script also accepts an argument, piped input, or an X11 primary selection. Setup and usage notes are in each utility's README. `README.md` gives the project overview, `STATE.md` records current status and open documentation questions, and `LICENSE` contains licensing terms. Local API key files are runtime configuration and must remain private and out of version control.

## Build, Test, and Development Commands

There is no build system or automated test suite.

Run the prompt helper with `bash prompt_helper/prompt_helper.sh`. It needs Zenity, Python 3 with the `requests` package, `xclip`, and `xdotool`. The refiner reads `GAPGPT_API_KEY` first; if it is unset or empty, it reads `prompt_helper/.gapgpt_key`. Check its Bash syntax with `bash -n prompt_helper/prompt_helper.sh`.

Run the translator with `bash translator/run_translator.sh`. The launcher reads text from the X11 clipboard and passes it to the Python script, which sends the polished result to standard output, copies it to the clipboard, and shows desktop notifications. The launcher needs Python 3, `xclip`, and `notify-send`; the Python script needs `requests` and `xclip` for its primary-selection fallback and clipboard output. Piped text and a command-line argument are also supported when running `translator/translator.py` directly. The script reads `GAPGPT_API_KEY` first, then `translator/.api_translator`. Check its launcher syntax with `bash -n translator/run_translator.sh`.

## Coding Style & Naming Conventions

Keep shell code compatible with Bash 4+, use four spaces for indentation, quote expansions, and prefer small functions with descriptive `snake_case` names. Keep Python code compatible with the Python 3 version available on supported Linux desktops. Preserve existing checks and fallback behavior for desktop utilities where present.

## Keeping README Files Current

For every project change, review the root `README.md` and the README for each utility touched by the change. Keep documentation accurate in the same change as the code or project structure it describes: update affected overviews, behavior, setup, dependencies, configuration, run instructions, and workflows. When a README changes, check related links and examples against the current files and commands.

## Commit & Pull Request Guidelines

Git history contains multiple commits, with many messages using a `type(scope): summary` form; no formal commit convention is enforced. Use a short imperative summary (for example, `Improve clipboard fallback`). Pull requests should explain the user-visible change and list checks performed. Link related issues when applicable.

## Keeping This Guide Current

For every project change, check `AGENTS.md` and `STATE.md` as part of the same work. Update this guide whenever the project structure, build or verification commands, dependencies, coding conventions, or contribution workflows change. Keep it accurate for the current repository.
