# dev-toolbox

A small collection of Linux desktop helpers for building coding prompts and polishing text. The tools work from Bash or Python and connect to the desktop through X11 utilities.

## Utilities

| Utility | What it does | Start here |
| --- | --- | --- |
| **Prompt Picker** | Discovers project roots through `FILEPATH.md` and builds prompts from its built-in and project-registered file or section sources. It includes coding, maintenance, Git, backup, and restore prompts, plus locally saved custom prompts and per-user overrides for built-in templates. Copies the prompt to the clipboard and can paste it into the previously active window. | [`prompt_picker/README.md`](prompt_picker/README.md) |
| **Prompt Helper** | Opens an editable dialog, refines the text through the GapGPT API, then copies and pastes the result. | [`prompt_helper/README.md`](prompt_helper/README.md) |
| **Translator** | Translates Persian or mixed text into polished academic English, or improves English text. The launcher reads clipboard text; the Python script also accepts an argument, piped input, or the X11 primary selection. | [`translator/README.md`](translator/README.md) |

## Start a utility

Run commands from the repository root:

```bash
bash prompt_picker/prompt_picker.sh
bash prompt_helper/prompt_helper.sh
bash translator/run_translator.sh
```

Prompt Picker discovers inventories in its launch directory, the active window’s accessible process tree, and its script directory. When it finds multiple inventories, choose one in a window that can be minimized and restored; see its guide for controls, discovery limits, and shortcut details.

After project-root selection, the picker’s **Select File or Action** menu offers the inventory entries and **Prompts**, with no separate top-level **Git Prompts** entry. When a root is selected, **Manage Sources…** opens its project source manager. Inside **Prompts**, built-in categories appear in order: **1. Git**, **2. AGENTS.md**, **3. FILEPATH.md**, **4. STATE.md**, **5. AGENT_REPORT.md**, **6. TASK_PLAN.md**, **7. Markdown**, **8. C++**, **9. CFD**, **10. File Operations**, and **11. Theory Guide Sections**. The **Git** category contains the existing Git prompts, and **Add Prompt** is also available. Canceling a submenu returns to **Prompts** without generating a prompt. File-targeted actions let you select multiple complete files or indexed sections from any registered source that allows the requested role. Generated prompts identify the selected files and section ranges; Sync also lists read-only reference entities separately from its edit targets. Before copying or pasting, the **Prompt action** menu offers **Generate prompt**. Prompt rows provide **[Edit]** and **[Delete]**: custom edits persist, built-in edits save a per-user override, custom deletion removes that saved prompt after confirmation, and built-in deletion hides it until restored.

**Add Prompt** saves a named prompt under an existing or new category. Custom prompts can collect targets and read-only references from registered project sources, including inventory files and indexed section tables. Saved prompts and built-in overrides live under `${XDG_CONFIG_HOME:-$HOME/.config}/prompt-picker/`.

The selected project's optional `.prompt_sources.json` can register inventories or Markdown section tables. **Manage Sources…** adds, edits, and removes entries in that selected root; the built-in `FILEPATH.md` source is protected. When both legacy Theory Guide files are present, the picker imports that source into the manifest on first load. The imported entry can be edited or removed, and a root-local migration marker prevents it from returning after removal. The version 1 manifest uses root-relative source paths and is loaded only after a project has been selected through `FILEPATH.md`, so it never discovers a project root. See the Prompt Picker guide for the schema and validation rules.

The C++ and CFD entries are prompt templates for whichever project is selected in the picker. This repository contains the desktop utilities and picker tests; it does not contain the C++20 CFD library, a `CMakeLists.txt`, or C++ `include/`, `src/`, or `examples/` trees.

The desktop flows are designed for Linux with an X11 session. See each utility's README for its required packages, clipboard and paste behavior, and setup details.

## Prompt editing

The inline **[Edit]** control on a prompt row is the only way to change a saved prompt definition or body. It can change a custom prompt's name, category, target and reference settings, and body while preserving other saved prompts. Editing a built-in saves a per-user override keyed by its built-in ID; the picker displays and executes the override, including after a category move, while leaving the base template unchanged. **Reset to Default** fills in the built-in values and removes the override only when saved. Cancel leaves the saved definition unchanged. **[Delete]** asks for confirmation by prompt name. Confirming removes only the selected custom record; confirming a built-in hides its stable ID while preserving both the base definition and any override. Use **Prompts → Restore Hidden Prompts** to restore a hidden built-in, including its edited name and settings. Cancel leaves storage unchanged. Prompt definitions and overrides are stored in custom-prompts.tsv and builtin-overrides.tsv; hidden built-in IDs are stored in builtin-hidden.txt under the configuration directory.

## Setup notes

- **Prompt Picker** needs Bash 4+, Python 3 with PyGObject and GTK 3, and a clipboard tool (`xclip` or `xsel`). `xdotool` enables active-window detection and automatic paste. `xprop` and `notify-send` are optional. Saved prompt management also uses `base64`, `flock`, `mktemp`, and `mv`.
- **Prompt Helper** needs Zenity, Python 3 with `requests`, `xclip`, and `xdotool`. Set `GAPGPT_API_KEY` or save the key in `prompt_helper/.gapgpt_key`.
- **Translator** needs Python 3 with `requests`, `xclip`, and `notify-send` for the launcher flow. Set `GAPGPT_API_KEY` or save the key in `translator/.api_translator`.

Keep API key files private and out of version control. Both Prompt Helper and Translator currently refer to Python scripts through absolute paths under `/home/amir/Documents/dev-toolbox`; update those paths if the repository is installed elsewhere.

## Project inventory

[`FILEPATH.md`](FILEPATH.md) is the pipe-separated `TYPE | LABEL | PATH` inventory that qualifies this repository as a Prompt Picker project root and populates its built-in file source. Keep its paths accurate and update it whenever project files are added, removed, moved, renamed, or change type. Optional `.prompt_sources.json` files can add sources inside an already-selected root; they do not affect root discovery.

## Repository layout

```text
prompt_picker/   GTK prompt picker and its guide
prompt_helper/   Zenity prompt refiner and its guide
translator/      Text translator and its guide
tests/           Focused picker tests
FILEPATH.md      Project file inventory
AGENTS.md        Repository instructions
STATE.md         Current repository status
```

There is no build system. Run the focused picker tests with `python3 -m unittest discover -s tests`; for repository guidance and Bash syntax-check commands, see [`AGENTS.md`](AGENTS.md).
