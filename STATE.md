# Project State

Layout: this file is organized around repository purpose, implemented utilities, project rules, verification, Git state, and open questions. Keep these sections stable; update facts in place and put historical updates only in the dated change log.

## Project Purpose and Scope

- This repository contains two standalone Linux desktop utilities: Prompt Helper and Translator.
- There is no build system, example tree, separate asset tree, or automated test suite.
- The root `README.md` summarizes the utilities; utility-specific setup and behavior are documented in each utility directory.

## Repository Structure

- `prompt_helper/` contains the Zenity launcher, Python prompt refiner, and README.
- `translator/` contains the Bash launcher, Python text polisher, and README.
- `AGENTS.md` contains repository workflow, documentation, style, and verification rules.
- API key files are local runtime configuration and are not tracked: `prompt_helper/.gapgpt_key` and `translator/.api_translator`.

## Utility Behavior and Constraints

- Prompt Helper gathers editable text in Zenity, sends it to the GapGPT chat completions API, and copies/pastes the returned prompt. It uses `GAPGPT_API_KEY` before its local key file and currently invokes its Python script through an absolute path.
- Translator sends text to the GapGPT chat completions API, then prints and copies the polished result. Its Python entry point accepts an argument, piped standard input, or X11 primary selection; its launcher reads the clipboard and invokes the script through an absolute path.
- Prompt Helper and Translator use model `gpt-4o-mini-2024-07-18`; their request timeouts are 30 and 20 seconds respectively. These are implementation defaults, not project-wide API guarantees.
- Desktop flows target Linux/X11. Required programs and fallback behavior are documented in `AGENTS.md` and the utility READMEs.

## Governing Project Rules

- Follow `AGENTS.md`: keep shell compatible with Bash 4+, quote expansions, use four-space indentation, and prefer small descriptive `snake_case` functions. Keep Python compatible with supported desktop Python 3 versions.
- For project changes, review the root README and the README for each touched utility; keep documentation accurate alongside code or structure changes.
- Keep API keys private and out of version control. Both API clients prefer `GAPGPT_API_KEY` over their local key file.
- Git history uses mostly Conventional Commit-shaped messages, while `AGENTS.md` asks for a short imperative summary; no binding commit convention is established in the repository.

## Current Git State

- Use `git status` and `git log` for the current branch, working tree, and history; these change independently of this document.

## Verification and Known Limitations

- There is no automated test suite. Use the Bash syntax checks in `AGENTS.md` after changing launchers.
- Prompt Helper and Translator contain absolute paths rooted at `/home/amir/Documents/dev-toolbox`; relocation requires updating those paths.
- Interactive clipboard, window-focus, paste, and notification behavior depends on the documented desktop utilities and an X11 session.

## Open Questions

- `translator/README.md` describes selecting text and replacing the selection, but `translator/run_translator.sh` reads the clipboard and does not itself capture or replace a selection. Confirm whether the README or launcher behavior should be corrected.

## Change Log

- 2026-11-15: Created this repository-grounded status reference and recorded utility behavior, governing workflow rules, verified Git baseline, and documentation questions.
- 2026-11-29: Updated repository guidance and status to reflect the two remaining desktop utilities.
