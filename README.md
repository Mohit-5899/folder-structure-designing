# Folder Structure Designing

A Codex skill for turning a real workflow into a folder structure that people and AI assistants can navigate across sessions. It can propose a layout, audit an existing workspace, plan a migration or create a starter workspace when requested.

## Try it

Install the [design-workspace skill](skills/design-workspace/SKILL.md) by running the following from the repository root. The copy skips an existing installation.


    root="${CODEX_HOME:-$HOME/.codex}/skills"
    mkdir -p "$root"
    if [ ! -e "$root/design-workspace" ]; then
        cp -R skills/design-workspace "$root/"
    fi

Start a fresh Codex chat and describe a task you often repeat.

> $design-workspace I run a repair shop. Customers can own multiple machines and machines can change owners. Design a layout that lets a technician resume the most recent repair by serial number. Show me the tree and a sample handoff note before creating any files.

See [worked examples](skills/design-workspace/references/examples.md) for other ways to organize shared records and project decisions.
