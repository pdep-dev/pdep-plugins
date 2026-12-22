# PDEP for Codex

[PDEP](https://pdep.dev) makes AI development plan-first. Codex analyses and plans a change, a person approves it,
and PDEP's guard lets Codex edit only the files the approved plan names. CI then checks that the change kept to the
plan.

## Install

The plugin runs the `pdep` program, version 0.19.0 or later, from your PATH. It does not carry or download it.
Install it first:

```
irm https://pdep.dev/install.ps1 | iex          # Windows
curl -fsSL https://pdep.dev/install.sh | sh     # macOS, Linux
```

Then add this marketplace and install the plugin:

1. `codex plugin marketplace add pdep-dev/pdep-plugins`
2. In Codex, open `/plugins` and install **PDEP**. Start a new session.
3. Trust the plugin's hook with `/hooks`. Codex skips a plugin's hooks until you trust them.
4. Run `pdep init` in each repository you want PDEP to govern.

Updates: `codex plugin marketplace upgrade pdep`.

## What it runs

| Part | Command | When |
|---|---|---|
| Guard | `pdep hook check --agent codex` | Before Codex applies a patch. In a repository without `.pdep` it allows every edit. |
| Tools | `pdep mcp` | The MCP server with PDEP's task tools: start a task, submit the analysis and plan, request an approval. |
| Skill | `skills/pdep` | Tells Codex how to work in a repository that uses PDEP. |

The plugin runs nothing else and fetches nothing. Prompt rules are not checked in Codex yet.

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

Details: [pdep.dev/privacy](https://pdep.dev/privacy).

## Licence

MIT, for the files of this plugin. The `pdep` program has its own terms.
