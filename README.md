# PDEP plugins for Claude Code and Codex

[PDEP](https://pdep.dev) makes AI development plan-first. The agent analyses and plans a change, a person approves
it, and a guard lets the agent edit only the files the approved plan names. CI then checks that the change kept to
the plan.

This repository holds the plugins that connect PDEP to coding agents:

| Folder | Agent | Install |
|---|---|---|
| [`claude/pdep`](claude/pdep) | Claude Code: the terminal, VS Code, the desktop app's Code tab | From Claude's plugin directory, or `claude plugin marketplace add pdep-dev/pdep-plugins` then `claude plugin install pdep@pdep` |
| [`codex/pdep`](codex/pdep) | Codex | `codex plugin marketplace add pdep-dev/pdep-plugins`, then install PDEP from `/plugins` and trust its hook |

Both plugins run the `pdep` program installed on your computer. Install it first:

```
irm https://pdep.dev/install.ps1 | iex          # Windows
curl -fsSL https://pdep.dev/install.sh | sh     # macOS, Linux
```

Each plugin's README says what it runs and what leaves your computer.

## This repository is a mirror

The plugins are developed in PDEP's own repository and copied here with every pdep release, with that release's
version. Pull requests made here cannot be taken over. Questions and reports go to info@pdep.dev.

## Licence

The files in this repository are under the [MIT licence](LICENSE). The `pdep` program they call is not part of this
repository and has its own terms: https://pdep.dev.
