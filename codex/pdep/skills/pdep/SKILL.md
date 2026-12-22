---
name: pdep
description: How to work in a repository that uses PDEP (it has a .pdep folder) - code changes go through a task whose analysis and plan a person approves, before any file is edited. Use it when asked to change code in such a repository, when an edit is blocked by the PDEP guard, or when a prompt is stopped by PDEP's prompt rules.
---

# Working with PDEP

PDEP (pdep.dev) makes AI development plan-first. A person approves what is changed before it is changed, and CI
checks afterwards that the change kept to the approved plan.

## In a repository with a `.pdep` folder

- **Every code change belongs to a task.** Before editing, call `pdep_start_task` with a short title and the type of
  work. Then follow what each PDEP tool answers: its result names the next step and the tool for it.
- **Approvals come from a person.** When a tool says the task waits for approval, ask the person to approve it in the
  window pdep opens, in PDEP Console, or with `pdep approve <task>` in their terminal. Never approve on their behalf,
  and never write an approval code that you were not given.
- **Edit only what the plan allows.** The guard blocks an edit outside the approved plan or before approval. When it
  does, read the reason, then check the task with `pdep_get_task` or `pdep_get_implementation_authorization`.
  Do not write the file another way, for example through the shell: CI would reject the change.
- **Stay in scope.** Work that the plan does not cover needs the plan changed first, through the tools.

## In a repository without `.pdep`

PDEP does not guard it. Work as usual. If the person wants PDEP there, they run `pdep init` in the repository.

## When PDEP stops a prompt

The person's prompt rules (set in PDEP Console) stopped it before it reached you. The message shows the rule and the
prompt without the value. The person sends it again without the value. A secret can be named as `{{secret:NAME}}`,
which you then read from the environment variable `NAME`.
