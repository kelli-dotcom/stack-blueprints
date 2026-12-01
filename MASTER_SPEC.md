# Stack Blueprints — Master Spec

This is the master spec for stack-blueprints, the developer stack matrix
repo. It says what this repo must be and what the stack matrix must do.
The seed template it started from lives in repoverse-master; this file is
the stack-blueprints version of it, filled in from the repo's own docs.

## What this repo is

- One repo, one project, one job: pick the lightest developer stack that
  fits, and say the exact file-creation order for the build. A repo that
  does two jobs gets split.
- A kit, public and MIT, and anyone can use it. See `LICENSE`.

## What the kit is

- A 5-tier developer stack matrix — from ultra-light under 5 KB to heavy
  enterprise — with the exact file-creation order for every build, for
  builders who want the lightest stack that fits.
- Who it is for: builders starting a new project who want the lightest
  stack that fits, not the heaviest one they know.
- The matrix: `src/stacks.mjs`. The CLI: `bin/stack-blueprints.mjs`,
  zero dependencies. Run `node bin/stack-blueprints.mjs list`.
- The skill: `skills/stack-selector/SKILL.md` (3,914 bytes). Trigger:
  "Use when starting a new project."
- The spec: `design-spec/STACK_MATRIX_SPEC.md`. The live recommender:
  `preview/index.html`.

## What it does, and what it does NOT do

- Matches project scope and hardware budget to the lightest viable stack
  tier, and gives the file-creation order for that tier.
- It does not build the project. It picks the stack and the order; the
  builder builds.
- It does not add dependencies. The CLI, the matrix, and the preview stay
  100% dependency-free.

## The standard files

This repo carries the standard files from the master: the README, the
agent contract, the license, the ignore list, the env example, the
changelog, the handoff, the mistakes log, the llms map, the contributing
guide, the package file, the manifest, the why, the feather standard, the
security note, the code of conduct, the verify script, the new-repo script,
the start-here spec, the example, the agent-etiquette skill, the repo-audit
skill, the skill-use skill, the likeness-gate skill, the nation model, the
routes map, the smoke test, the pull request template, the issue template,
and the CI workflow. The check is `node tests/smoke.test.mjs`. It must pass.

## The master rules

- Propose first, build only after explicit approval. An information
  request is never build approval. Show the exact wording first, wait for
  the yes, then build.
- One bit at a time. Build one piece, test it, report it, then move on.
- Define first. No layout, no app, no feature is built without a brief
  first: the feature list, the style guide, one job per screen, and the
  states per screen. The brief is approved in exact words before any
  builder is sent.
- Never silently change a brand colour. A fix that would change a colour,
  a token, or a brand value is reported first, and a human decides.
- No private data in public repos. No keys, no passwords, no databases,
  no uploads, no .env files. Ever.
- Product code stays private unless the owner says public.
- Verify before reporting. Never claim a task is complete from the build
  alone. Check it with a direct tool result, a file read, an exit code, or
  a test pass. If it cannot be verified, say so plainly.
- Rule of 2. A failing command, build, or edit gets at most 2 retries
  with the same error. Then halt, report the exact error, and wait.
- Every repo carries ROUTES.md, the map of how the repos work together.
- Every repo records skill use in HANDOFF.md under "Skills used", one
  line per skill per use.
- NATION.md is the motherboard. Every new repo gets a layer and a
  position in it before it is built.

## The budgets (Feather Standard)

- A code file stays under 20 KB.
- A skill stays under 8 KB, plain, zero dependencies. The stack-selector
  skill is 3,914 bytes.
- A theme file stays under 8 KB.
- A kit engine stays under 6 KB.
- A single theme's CSS stays under 400 bytes.
- Contrast: text at 4.5:1 for AA and 7:1 for AAA, muted text at 4.5:1 for
  AA. Measure text against the surface it sits on, and take the worst case.
- Measured Dec 1, 2026: this repo is 114,893 bytes in total. The smoke
  test checks the per-file budgets, not the total.
- Matrix parity: changes to stack tiers in `src/stacks.mjs` stay aligned
  with `design-spec/STACK_MATRIX_SPEC.md` and
  `skills/stack-selector/SKILL.md`.

## A per-project spec

The project spec lives in `design-spec/STACK_MATRIX_SPEC.md`. It holds
the idea in one line and who it is for; what it does and what it does not
do; the feature list in order; the style guide; one job per screen and the
states each screen can be in; the budgets it must meet and the checks that
prove them; what is out of scope, named plainly. The project spec is
approved in exact words before anything is built from it. A spec that is
only a draft is marked draft, and nothing is built from a draft.
`docs/START_HERE.md` is still a blank template.

## Skills

- A skill is one job, written plain, under 8 KB, with zero dependencies.
- Shared skills live in the master, in `skills/`. A new repo from the
  master gets them all. The shared skills are agent-etiquette, repo-audit,
  skill-use, and likeness-gate. This repo carries all four, plus its own
  `stack-selector` skill.
- Per-project skills live in the project repo, in `skills/`, named for the
  job they do. A skill that belongs to one project never goes in the master.
- A skill never names the owner. It says "the owner approves", never a
  person's name. A buyer becomes the owner of their own copy.
- Registry: `stack-selector` is listed in repoverse-master's
  `SKILL_REGISTRY.md` under its own section, trigger "Use when starting a
  new project." — the same words as the skill file.

## Before a launch or a sale

- The repo is audited with the repo-audit skill. The audit measures every
  claim a second time from the raw files. No claim ships without a
  measurement behind it.
- The copy is checked with the owner's likeness gate before it ships.
- The offer is checked with the positioning and empathy skills before it
  is sold.
- Nothing brand-affecting ships unseen. The owner approves the exact
  wording first.
