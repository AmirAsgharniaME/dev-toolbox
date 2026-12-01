# Project State

Layout: this file is organized around repository purpose, implemented utilities, project rules, verification, Git state, and open questions. Keep these sections stable; update facts in place and put historical updates only in the dated change log.

## Project Purpose and Scope

- This repository contains one standalone Linux desktop utility: Translator.
- There is no build system, example tree, separate asset tree, or automated test suite.
- The root `README.md` summarizes the utility; its setup and behavior are documented in its directory.

## Repository Structure

- `translator/` contains the Bash launcher, Python text polisher, and README.
- `AGENTS.md` contains repository workflow, documentation, style, and verification rules.
- The API key file is local runtime configuration and is not tracked: `translator/.api_translator`.

## Utility Behavior and Constraints

- Translator sends text to the GapGPT chat completions API, then prints and copies the polished result. Its Python entry point accepts an argument, piped standard input, or X11 primary selection; its launcher reads the clipboard and invokes the script through an absolute path.
- Translator uses model `gpt-4o-mini-2024-07-18` with a 20-second request timeout. This is an implementation default, not a project-wide API guarantee.
- Desktop flows target Linux/X11. Required programs and fallback behavior are documented in `AGENTS.md` and the utility READMEs.

## Governing Project Rules

- Follow `AGENTS.md`: keep shell compatible with Bash 4+, quote expansions, use four-space indentation, and prefer small descriptive `snake_case` functions. Keep Python compatible with supported desktop Python 3 versions.
- For project changes, review the root README and the README for each touched utility; keep documentation accurate alongside code or structure changes.
- Keep API keys private and out of version control. The API client prefers `GAPGPT_API_KEY` over its local key file.
- Git history uses mostly Conventional Commit-shaped messages, while `AGENTS.md` asks for a short imperative summary; no binding commit convention is established in the repository.

## Current Git State

- Use `git status` and `git log` for the current branch, working tree, and history; these change independently of this document.

## Verification and Known Limitations

- There is no automated test suite. Use the Bash syntax checks in `AGENTS.md` after changing launchers.
- The translator launcher contains an absolute path rooted at `/home/amir/Documents/dev-toolbox`; relocation requires updating that path.
- Interactive clipboard, window-focus, paste, and notification behavior depends on the documented desktop utilities and an X11 session.

## Open Questions

- `translator/README.md` describes selecting text and replacing the selection, but `translator/run_translator.sh` reads the clipboard and does not itself capture or replace a selection. Confirm whether the README or launcher behavior should be corrected.

## Change Log

- 2026-11-15: Created this repository-grounded status reference and recorded utility behavior, governing workflow rules, verified Git baseline, and documentation questions.
- 2026-11-29: Updated repository guidance and status to reflect the two remaining desktop utilities.
- 2026-12-01: Removed Prompt Helper after verifying its files were present in the standalone `prompt-refiner` repository.
