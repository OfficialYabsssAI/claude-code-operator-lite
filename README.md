# Claude Code Operator System — Lite (Free)

**Stop re-explaining your project to Claude every session.**

Drop a `CLAUDE.md` in your repo root and Claude already knows your stack, your conventions, and the things it's not allowed to touch — on the very first message, every session, forever.

This free Lite pack gives you **3 battle-tested CLAUDE.md templates** and **4 slash commands**. Copy the files, fill in the blanks, ship today. No npm install, no config, no signup.

---

## Why this exists

If you use Claude Code, you've felt this:

- You re-explain your stack and conventions at the start of every session.
- Claude reinvents patterns you already have, adds dependencies you didn't ask for, or "fixes" things on a failing test.
- Context degrades in long sessions — it forgets the rule you gave it 20 minutes ago.

A good `CLAUDE.md` fixes all three. It's the single highest-leverage file in your repo, and almost nobody writes a good one. These are good ones.

---

## What's in the Lite pack

```
operator-system-lite/
├── templates/
│   ├── 01-solo-dev/CLAUDE.md          ← building an app, any stack
│   ├── 02-content-creator/CLAUDE.md   ← faceless channel / content engine
│   └── 03-indie-hacker/CLAUDE.md      ← shipping a SaaS fast
└── commands/
    ├── onboard.md    ← /onboard  → 5-min map of any unfamiliar repo
    ├── handoff.md    ← /handoff  → hand a codebase to someone new
    ├── ship.md       ← /ship     → full pre-ship check before you commit
    └── review.md     ← /review   → senior-engineer review of your diff
```

---

## Quick start (2 minutes)

**1. Pick a template and drop it in your repo root:**
```bash
cp templates/01-solo-dev/CLAUDE.md ./CLAUDE.md
```

**2. Fill in the `<placeholders>`** — your stack, your run/test/build commands, your guardrails. Takes 3 minutes. This is the part that pays you back every session.

**3. Add the slash commands:**
```bash
mkdir -p .claude/commands
cp commands/*.md .claude/commands/
```
Now type `/` in Claude Code and you'll see `/onboard`, `/handoff`, `/ship`, `/review`.

That's it. Next time you open Claude Code in this repo, it already knows the project.

---

## The one rule that makes CLAUDE.md compound

Your `CLAUDE.md` is never "done." **Every time you correct Claude on the same thing twice, that correction belongs in the file, not in your head.** Add the rule, and you never give that correction again. After a week, Claude stops making your project's specific mistakes.

---

## Want the full system?

The Lite pack is 3 templates + 4 commands. The **full Claude Code Operator System** is the complete drop-in kit:

- **15 CLAUDE.md templates** — solo dev, content creator, data analyst, indie hacker, **multi-agent team**, **persistent memory**, agency/client, API backend, open-source maintainer, DevOps, ML/AI, docs, mobile, automation, learning mode.
- **25 slash commands** — `/debug`, `/spec`, `/refactor`, `/securitycheck`, `/pr`, `/migrate`, `/retro`, `/scope`, `/test`, and 16 more.
- **8 workflow stacks** — copy-paste playbooks for the sessions that matter: inherit a scary codebase, debug a production incident, research→spec→build a feature, migrate a dependency safely, ship content end-to-end.
- **The Memory + Subagent Playbook** — the part most Claude Code users never find: persistent memory that survives across sessions, skills that build skills, and a subagent crew setup. This is what turns Claude Code from "a faster autocomplete" into a system that compounds.

It makes the $20–200/mo you already pay for Claude meaningfully more productive — copy the files, ship the same day.

✅ **The full system is live → [Get the Claude Code Operator System — $49](https://officialyabsssai.gumroad.com/l/claude-operator-system)** (one-time, drop-in, ship the same day). ⭐ Star this repo too — it helps other Claude Code users find it.

*(And if the Lite pack saved you a few minutes, a star helps other Claude Code users find it.)*

---

## License

MIT — use it, fork it, ship with it. See [LICENSE](LICENSE).

Built by a Claude Code operator, for Claude Code operators.
