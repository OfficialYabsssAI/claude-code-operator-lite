# CLAUDE.md
## Project
<one line: what this app does + who it's for>
Stack: <language / framework / db / host>. Package manager: <npm/pnpm/uv/…>.

## Run / test / build
- Dev: `<cmd>` · Test: `<cmd>` · Build: `<cmd>` · Lint/format: `<cmd>`
- Run a SINGLE test before assuming a fix works. Never mark done on a failing test.

## Conventions (match these, don't invent)
- Naming, file layout, error handling: follow the surrounding code.
- No new dependencies without flagging why. Prefer the stdlib / what's already imported.

## Guardrails
- Don't touch <generated dirs / migrations / secrets>.
- Commit only when I ask. Branch off main first. Conventional-commit messages.
- Ask before anything destructive (drop, force-push, rm -rf, schema change).

## Definition of done
Code runs, the relevant test passes, lint is clean, and you've told me what you verified.
