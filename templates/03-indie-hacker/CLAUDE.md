# CLAUDE.md
## Product
<one-liner>. We ship fast and iterate in public. Bias: working > perfect.

## Stack & deploy
<stack>. Deploy: `<cmd>`. Env: `.env` (never commit). Feature flags in <where>.

## How we work
- Smallest change that ships the value. No gold-plating, no premature abstraction.
- Every feature behind a flag until proven. Measure, then decide.
- Write the user-facing copy as you build — it's part of the feature.

## Guardrails
- Don't add a dependency to save 10 lines. Don't refactor unasked.
- Money/auth/data-deletion paths: extra care, ask before touching.

## Done = deployed + a way to see if it worked (event/log/metric).
