# Prompt Picker

`prompt_picker.sh` is a Bash utility with a GTK 3 window that builds AI prompts from a selected project's registered file and section sources, copies the result to the clipboard, and can paste it into the window that was active when the script started. Its **Prompts** menu contains project-maintenance and Git prompts, along with locally saved custom prompts and per-user overrides for built-in prompts.

## Requirements

- Bash 4 or later
- Python 3 with PyGObject and GTK 3 (on Debian/Ubuntu: `python3-gi` and `gir1.2-gtk-3.0`)
- `xdotool` for detecting and restoring the previously active window and sending the paste shortcut
- One clipboard utility: `xclip` (preferred) or `xsel`
- `xprop` to identify the active window's application for paste shortcut selection; if unavailable, the script tries `xdotool getwindowclassname`
- `notify-send` for error notifications; notifications are optional
- `base64`, `flock`, `mktemp`, and `mv` for saved prompts and built-in prompt overrides

The script is intended for a Linux desktop session with X11 tools available. If `xdotool` cannot identify the active window, it can still show menus and copy prompts, but automatic paste is unavailable.

## Setup and launch

From this directory, make the script executable and launch it:

```bash
chmod +x prompt_picker.sh
./prompt_picker.sh
```

You can also run it with `bash prompt_picker.sh`. A desktop shortcut can launch the same script; the existing Cinnamon Super+F binding needs no change. If multiple inventories are found, choose the project in the picker before continuing.

## Project file list

The picker checks its launch directory, the working directory of the active X11 window's process and every accessible descendant, and the directory containing the script. GNOME Terminal normally uses a shared server, so this can include projects from multiple open terminal sessions. It cannot determine which of those sessions is focused, and sessions outside the active window's process tree may not be discovered. A directory qualifies as a project root only when it contains `FILEPATH.md` directly; parent directories are not searched. Other files, including `.prompt_sources.json` and `Theory_Guide_Sections.md`, never discover or qualify roots.

Resolved `FILEPATH.md` paths are deduplicated. When multiple inventories are found, the picker shows the parent directory name and full inventory path; select one to use throughout that invocation. One inventory is selected automatically. Canceling the selection exits without generating a prompt. When none is found, the no-file menu offers **Prompts**, which contains the Git and project prompts. The optional source manifest is loaded only from the root selected through `FILEPATH.md`.

The file list uses pipe separated records:

```text
TYPE | LABEL | PATH
```

For example:

```text
MD | Readme | README.md
SH | Prompt Picker | prompt_picker/prompt_picker.sh
```

Blank lines and lines beginning with `#`, `-`, or `=` are ignored. Entries with three non-empty fields become selectable files. A line with just one field is treated as a raw menu entry. Paths are used in the generated prompt as written; keep them accurate relative to the project.

Choose **Prompts → 3. FILEPATH.md → Create/Update** to copy a prompt for creating or updating the selected project's root `FILEPATH.md` inventory. If no inventory is found, the picker still offers **Prompts**, including this inventory prompt and the Git category.

## Project source catalog

The selected root always provides the protected built-in `FILEPATH.md` source. When both `Theory_Guide_Sections.md` and `Theory_Guide.md` exist beside the selected inventory, the first catalog load imports the legacy **Theory Guide Sections** source into that root's `.prompt_sources.json`. The imported entry retains the stable ID used by older saved prompt settings and can be edited or removed in **Manage Sources…**. An equivalent existing section source is not duplicated. A root-local `.prompt_sources.theory-guide-v1-migrated` marker records completion, so a removed source is not recreated on later runs. If the manifest is malformed, migration reports a diagnostic and leaves it unchanged. To register another inventory or section table, choose **Manage Sources…** in the root **Select File or Action** window. This control appears only after an inventory root is selected. Valid manifest entries can be added, edited, or removed by their stable ID; the built-in FILEPATH source remains protected.

The manager reads and writes `.prompt_sources.json` in the selected root. Its version 1 format has a top-level `sources` array. Each entry has a stable `id`, root-relative `path`, `displayName`, `parser`, and `allowedRoles`. Supported parsers are `filepath_inventory`, which uses the same pipe-separated inventory and raw-row behavior as the built-in source, and `markdown_section_table`, which reads a table with `Section Title` and `Level` columns and requires a root-relative `contentPath`.

For example, a manifest can register another inventory and a section table:

```json
{
  "version": 1,
  "sources": [
    {
      "id": "frontend-files",
      "path": "frontend/FILEPATH.md",
      "displayName": "Frontend files",
      "parser": {"type": "filepath_inventory", "options": {}},
      "allowedRoles": ["target", "reference"]
    },
    {
      "id": "handbook-sections",
      "path": "docs/Sections.md",
      "displayName": "Handbook sections",
      "parser": {
        "type": "markdown_section_table",
        "options": {"contentPath": "docs/Handbook.md"}
      },
      "allowedRoles": ["reference"]
    }
  ]
}
```

The section table's linked titles must point to the configured content path and an anchor, such as `[Overview](docs/Handbook.md#overview)`, and its rows must include a heading level from `H1` through `H6`. Every configured path must be a non-empty root-relative path to a file inside the selected root. IDs must be unique and cannot use the protected `builtin.filepath` ID. Unsupported versions, malformed entries, unsupported parsers, duplicate IDs, and paths outside the root produce diagnostics; invalid sources are not offered for selection, and the manager does not silently replace a malformed manifest. A source is offered only for the roles in its `allowedRoles` list (`target`, `reference`, or both).

## Using the picker

The picker uses one decorated, movable window. Drag its title bar to move it, minimize it with the title-bar button, and restore it from the Cinnamon panel. Clicking outside leaves it open. Use the visible X, **Cancel**, or Escape to close the workflow without generating a prompt.

Use Up and Down to change the highlighted item and type to filter. In a multi-file group, press Enter or double-click (or click **Toggle file**) to toggle the highlighted file. Checked files show `✓`; the count and a compact filename list remain visible while filtering. Click **Done** to commit the group. Plain Enter never commits a multi-file group. Left and **Back** return one stage; Right and **Forward** advance ordinary single-choice stages. Earlier choices are restored where possible, and changing an earlier choice clears dependent later stages. To move the filter cursor, use Ctrl+B and Ctrl+F, Home and End, or the mouse; plain Left and Right navigate stages. After prompt assembly, the **Prompt action** menu offers **Generate prompt**, which proceeds to printing, copying, and attempted pasting. To change a saved prompt, use the inline **[Edit]** control on its row to persist changes to a custom prompt or save a built-in override.

The selected-files panel sits beside the file list, updates immediately when a row is toggled, and remains scoped to the current group. Each multi-file stage opens with the file list focused and its first visible row highlighted. Enter toggles only when the file list has focus; Enter in the filter field does nothing to the selection. On the last visible (including filtered) file row, press the keyboard Right Arrow to focus the visible **Done** control, then press Enter to commit; Right on another row does not advance. Left from Done returns to the file list without changing selections. Use Tab or Shift+Tab to reach **Done** as an alternative. Ctrl+Enter also commits when the file list has focus; it does not commit while editing the filter.

After project-root selection, the **Select File or Action** menu offers **Prompts** alongside the root inventory; there is no separate **Git Prompts** entry. **Manage Sources…** opens the selected root's source manager. Inventory rows use the shared multi-file controls: toggle rows to show checkmarks and update the selected-files panel, then move to the last visible row, press Right to focus **Done**, and press Enter to commit. The **Prompt action** menu then offers the generated description for confirmation and generation. **Prompts** is the single-choice action in the root menu. Each inventory entry includes its label and path; raw entries are included as written. Descriptions are joined by `And`, for example: ``Selected files: Prompt Picker file in the path: `prompt_picker/prompt_picker.sh`.`` Actions inside Prompts generate prompts for selected source items. Its built-in categories appear in this order:

- **1. Git** contains **Commit Changes (CFD)**, **Commit Changes**, **Push Commits**, **Remove**, **Rename**, **Move**, **Create New Branch**, **Switch Branch**, **Delete Current Branch**, and **Delete Branch**.
- **2. AGENTS.md** opens a submenu with **Update**.
- **3. FILEPATH.md** opens a submenu with **Create/Update**.
- **4. STATE.md** opens a submenu with **Create** and **Update**.
- **5. AGENT_REPORT.md** opens a **Create** action; **6. TASK_PLAN.md** opens **Create** and **Execute Next Phase**.
- **7. Markdown** contains **Fix** and **Scientific Edit**.
- **8. C++** contains compiler fixes, refactoring, rewriting, and the class and function performance pipelines.
- **9. CFD** contains logic/implementation fixes and the project performance pipeline.
- **10. File Operations** contains **Sync**, **Backup File**, and **Restore Files**.
- **11. Theory Guide Sections** contains **Create** and **Update**.

The C++ and CFD actions are reusable prompt templates for the selected target project. `dev-toolbox` itself contains no C++20 CFD library, CMake configuration, or C++ source, header, or example tree; select files from a separate project when using those prompts.

Canceling an item submenu or pressing Left returns to **Prompts** without generating a prompt. Selecting an action that needs file paths continues to the appropriate file-selection flow.

The **Prompts** menu also includes **Add Prompt**. Choose an existing category or create one, then enter a name and prompt body. A custom prompt can optionally collect editable targets and read-only references. When a project root is selected, the prompt can use the built-in or registered sources whose items allow each role. `Both` includes all available registered source types; the source chooser presents the eligible sources and their selectable items. Custom prompts are available under their category on later runs.

Each prompt entry has **Edit** and **Delete** row controls. **Edit** opens a dialog for changing its name, category, target and reference settings, and body. Saving a built-in prompt creates a user-local override; **Reset to Default** appears for an overridden built-in and removes that override when saved. **Delete** asks for confirmation using the prompt's current name. Confirming a custom prompt removes only its saved record. Confirming a built-in hides its stable ID from the prompt and category menus while preserving the base definition and any saved override. **Prompts → Restore Hidden Prompts** lists hidden built-ins by their current name and category; restoring one makes its existing override active again. Canceling the confirmation leaves storage unchanged. Custom prompt definitions, built-in overrides, and hidden built-in IDs are stored under `${XDG_CONFIG_HOME:-$HOME/.config}/prompt-picker/` in `custom-prompts.tsv`, `builtin-overrides.tsv`, and `builtin-hidden.txt`. Set `XDG_CONFIG_HOME` to change the configuration location. After a confirmed change, the affected menu refreshes immediately; empty custom categories disappear.

After choosing a file-targeted **Prompts** action, use the source chooser to select eligible registered inventories or section tables. The migrated **Theory Guide Sections** source is available while its manifest entry exists; the initial migration requires both `Theory_Guide_Sections.md` and `Theory_Guide.md` beside the selected inventory. Other section-table sources use their configured index and content paths in `.prompt_sources.json`. Each source selection returns to the chooser; choose **Done** to finish after adding at least one target. Repeated item selections are de-duplicated. Section selection includes one or more indexed headings without first selecting a file. Generated prompts identify complete file targets and, for sections, their source, heading, level, content file, index row, and anchor. They direct the assistant to inspect the selected heading range, ending before the next heading of the same or higher level, and to leave unrelated sections alone. Invalid source-table entries are reported and omitted from selectable items.

The **C++** submenu contains **The 3-Stage C++ Performance Pipeline for Class** and **The 3-Stage C++ Performance Pipeline for Function**. The **CFD** submenu contains **ApexFVM: The 5-Stage C++ Performance Pipeline for Project**. Each asks you to select one or more target files, then choose a pipeline stage.

The **STATE.md → Create** option generates a prompt to rewrite `STATE.md` as a fact-based, project-specific status reference, with a stable section structure, open questions for unverifiable details, and a dated change log.
The **Create AGENT_REPORT.md** option generates a prompt for a fresh architectural report using a fixed five-section structure, without modifying C++ source files.
The **Create TASK_PLAN.md** option generates a prompt to overwrite `TASK_PLAN.md` with a self-contained, atomic execution checklist derived from `AGENT_REPORT.md`, without modifying C++ source files.
The **TASK_PLAN.md → Execute Next Phase** option generates a prompt to execute only the first unchecked step in `TASK_PLAN.md`, verify it using that step's command, and update the checklist and execution log.
The **STATE.md → Update** option generates a prompt to update `STATE.md` incrementally from the last change-log entry, using Git history and repository evidence while preserving the existing section structure.
The **Theory Guide Sections → Create** option generates a prompt to parse the project's root `Theory_Guide.md` and create `Theory_Guide_Sections.md` with a three-column table: section title linked to its guide anchor, heading level, and last-updated date. **Theory Guide Sections → Update** backs up the index, checks Git changes to `Theory_Guide.md`, and applies targeted table updates while preserving untouched rows and timestamps.
The **Fix**, **Scientific Edit**, **Fix Compiler / Syntax Issues**, **Fix Logic / CFD Implementation**, **Refactor**, **Rewrite from Scratch**, **Backup File**, and **Restore Files** actions collect targets before generating a prompt. **Sync** collects edit targets first, then read-only reference entities separately. Its prompt lists targets before references, directs edits only to the targets, and forbids modifying references. A file selected in both groups remains a target and is also read-only as a reference. The picker shows the group name and its position and summarizes selections before final confirmation. Groups require at least one selection and have no maximum. If no file list is available, the manual path entry flow remains. Canceling a group produces no prompt.
The **Markdown → Fix** prompt applies the formatting rules in `Markdown_Rules.md` to the selected targets. **Markdown → Scientific Edit** directs technical and scientific writing edits under those rules, requests backups before editing, and flags unsupported claims and inconsistencies while preserving math and document structure. Both prompts distinguish complete files from selected guide ranges.
**File Operations → Backup File** requests an exact `.bak` copy beside each selected complete file, overwriting an existing backup with that name. Selected guide ranges also request a backup of the whole `Theory_Guide.md`. **File Operations → Restore Files** requests a complete restore for each selected file and a range-only restore from `Theory_Guide.md.bak` for selected guide sections. If the guide is also selected as a complete file, its complete restore covers those sections. Both actions leave backups or targets unchanged as appropriate and request confirmation.

The **Prompts → 1. Git** category creates commit, push, branch, and file-operation prompts. It generates prompt text; it does not execute Git commands itself. File remove, rename, and move actions collect paths and generate a prompt for an AI assistant.

## Persistent prompt editing

The inline **[Edit]** control on a prompt row is the only way to change a prompt definition or body; edits persist for later runs. A custom edit replaces the matching saved record and keeps the other custom prompts intact. Saving a built-in edit creates or replaces an override keyed by the built-in prompt ID. Its name, category, target and reference settings, and body take precedence in the menu and when the prompt runs, even if the override is moved to another category. The base template in the shell script remains unchanged. **Reset to Default** restores the base values in the editor and removes the override only after **Save**; canceling leaves the stored override unchanged. After saving, the menu is rebuilt from the saved data so its displayed rows and edit indexes stay aligned.

The inline **[Delete]** control acts on the clicked row by stable prompt ID, independently of row selection. Canceling its named confirmation makes no storage or menu change. Confirmed custom deletion removes exactly one matching record and preserves sibling prompts. Confirmed built-in deletion adds its ID to `builtin-hidden.txt`; it leaves `builtin-overrides.tsv` and the base definition unchanged, so an edited built-in does not return under its default name. Restore a hidden built-in from **Prompts → Restore Hidden Prompts**. The menu is rebuilt after deletion or restoration, stale IDs are rejected, and deleting the last custom prompt removes its now-empty category.

## Tests

Run `python3 -m unittest discover -s tests` from the repository root for the non-GUI tests. To also run the X11 integration tests on a Cinnamon desktop, use `PICKER_GUI_TESTS=1 python3 -m unittest discover -s tests`. The GUI tests open and focus picker windows and send keyboard events; they also require `xdotool` and, for the close test, `wmctrl`.

## Clipboard and paste behavior

The generated prompt is printed to standard output and copied to the clipboard. The script captures the active window before opening its window, then attempts to reactivate it and paste the prompt. It uses `Ctrl+V` for common editors and browsers, and `Shift+Insert` for terminals and other applications by default.

Set `PROMPT_PICKER_PASTE_KEY` to override the paste shortcut for the active window, for example:

```bash
PROMPT_PICKER_PASTE_KEY=ctrl+v ./prompt_picker.sh
```

Automatic paste is skipped if the required clipboard selection is unavailable. In that case, the prompt remains printed and copied when clipboard access succeeded, so it can be pasted manually.
