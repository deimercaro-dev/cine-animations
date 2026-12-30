---
name: cine-codebase-qa
description: >
  Use when continuing, delegating, reviewing or starting any task in the CINE
  ANIMATIONS project (React/Vite/TMDB/GSAP). Covers the verification commands,
  the pitfalls that broke the app before and how to hand work to another agent.
  Triggers on terms like "CINE", "cine", "TMDB", "delegar", "film SPA", or any
  task inside this repo.
---

# CINE ANIMATIONS — Codebase & QA Reference

Read [`AGENTS.md`](../../../AGENTS.md) first. It has the stack, the folder map,
the design tokens, the environment variables and the commit rules.

## 1. Verification gate (ALWAYS, at the end)

Run these from the repo root. All three must pass:

- `npm run lint` → **0 errors**
- `npm test`
- `npm run build`

If a screen changed, also run `npm run test:e2e`. Reference any changed code
with `path/to/file:line`.

## 2. Pitfalls (things that broke before)

- **Do not** add fixed background layers that cover sections.
- **Do not** bring back the custom cursor or background video iframes. They were
  removed on purpose.
- `MovieFrames` is delicate. Preserve how it moves and pauses.
- Some components from the previous interface are still in `src/components/` but
  no route uses them. Check the imports before editing one.
- The home carousel needs 10 or more films. With only the demo films it does not
  appear.
- The TMDB token is private. Never move it to a `VITE_` variable.
- Never commit `.env` files or log `import.meta.env` values.

## 3. Onboarding another agent

1. Give ONE specific, bounded task.
2. State the expected verification.
3. Tell them to read `AGENTS.md` and this skill first.
4. Ask them to report changed files with `file:line`.
