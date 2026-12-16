# Folder Structure Designing

A Codex skill for turning a real workflow into a folder structure that people and AI assistants can navigate across sessions. It can propose a layout, audit an existing workspace, plan a migration or create a starter workspace when requested.

## Explore two automation examples

| Workflow | Problem | Where the context lives |
|---|---|---|
| [Instagram campaign management](skills/design-workspace/references/instagram.md) | The client changes the music after a Reel is queued. Which version can run? | Client → campaign → post → approved revision |
| [WhatsApp customer support](skills/design-workspace/references/whatsapp.md) | A delivery ticket is closed while a damage claim remains open. What should the next shift say? | Shared procedures in Git, live case history in the help desk |

Each walkthrough includes a prompt to copy, the questions behind the folder choices, a proposed tree, sample file contents and a fresh-chat test. The examples use fictional data and describe workspace design. They do not connect to live accounts.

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
