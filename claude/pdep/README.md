# PDEP for Claude Code

[PDEP](https://pdep.dev) makes AI development plan-first. Claude analyses and plans a change, a person approves it,
and PDEP's guard lets Claude edit only the files the approved plan names. CI then checks that the change kept to the
plan.

This plugin works in Claude Code: the terminal, VS Code, the Claude desktop app's Code tab, and Cowork sessions on
your computer. It does nothing in plain chat, which runs no hooks.

## Before you install

The plugin runs the `pdep` program, version 0.19.0 or later, from your PATH. It does not carry or download it.
Install it first:

```
irm https://pdep.dev/install.ps1 | iex          # Windows
curl -fsSL https://pdep.dev/install.sh | sh     # macOS, Linux
```

Then run `pdep init` in each repository you want PDEP to govern. It creates the `.pdep` folder that holds tasks and
policies.

## What it runs

| Part | Command | When |
|---|---|---|
| Guard | `pdep hook check --agent claude` | Before Claude edits a file. In a repository without `.pdep` it allows every edit. |
| Prompt rules | `pdep hook prompt --agent claude` | Before a prompt is sent. Stops prompts that break your organisation's rules, for example ones that contain a secret. |
| Session check | `pdep hook session --agent claude` | When a session starts. Says, in one line, if `pdep` is missing or too old. |
| Tools | `pdep mcp` | The MCP server with PDEP's task tools: start a task, submit the analysis and plan, request an approval. |
| Skill | `skills/pdep` | Tells Claude how to work in a repository that uses PDEP. |

The plugin runs nothing else and fetches nothing.

## What leaves your computer

The plugin itself sends nothing. `pdep` talks to `api.pdep.dev` only when you are signed in:

- to sign in, and to fetch your organisation's rules and policies;
- to request and receive approvals. A request carries the task's title, the plan (its steps, file paths and
  verification commands), the changed files' paths, the repository's name and address, and your computer's name. The
  people who approve it see them;
- to add values from a database or a file to a prompt rule: salted hashes of them, never the values themselves.

Your prompts, the task's documents and your code changes are sent only if you or your organisation turn on keeping
task content on pdep.dev, which is off by default. They then go along with approval requests, after `pdep` has masked
what your prompt rules find.

Prompt rules are checked on your computer. Details: [pdep.dev/privacy](https://pdep.dev/privacy).

## Licence

MIT, for the files of this plugin. The `pdep` program has its own terms.
