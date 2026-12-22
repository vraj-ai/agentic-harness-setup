# AGENTS.md

Machine harness for this account. Skills live in [vraj-ai/skills](https://github.com/vraj-ai/skills). This repo versions omp Roles, OpenCode profiles, the Prime Agent `@`-mention harness, and the Pi tree. Why the stack is shaped this way: `CONTEXT/architecture.md`.

Current frontier models take ambitious, end-to-end autonomous work and authorized swarms: Opus 5.6, Sonnet 5.6, Gemini 4 Neon, DeepSeek V4.1 Flash 1214, SWE 2.1, and Grok 4.7. They run across Claude, Google AI Pro, OpenCode Go, Devin Pro, and xAI. Give the outcome, the constraints, and the verification bar. Keep coupled work with one owner. A swarm needs explicit authorization, disjoint assignments, and a lead who checks the combined result.

Self-merge is off (fleet ADR 0003). Open a ready-to-review PR. Never open a draft. Do not merge it. Do not force-push `main`. No secrets.

## Verify, every time

Before a PR, run the verify skill and paste its proof into the PR body:

```bash
.cursor/skills/verify-agentic-harness-setup/verify.sh all
```

Proof is written to `artifacts/verify-agentic-harness-setup/`. That directory is gitignored. Cleanup deletes the disposable home and mirror, not the proof.

A change that skips this step is not done. `/maintain-verification-skill` keeps the feature map honest after the surfaces change.

## Delivery

Start delivery with `/ship` (v5.2.0). Size by the behavior at risk:

| Size | When | What to do |
|---|---|---|
| Small | Obvious, low-risk fix | Build directly |
| Medium | One verifiable unit with a clear design | Trace affected callers and build inline |
| Feature | Unresolved design, several units, or material risk to contracts, permissions, data, concurrency, or providers | Resolve the decision (`/how`, `/why`, `/architect`, `/grill` as needed). Use `/poteto-mode` for complex work. Keep coupled changes together. |

Prove the result with this repo's `verify-*` skill after the last edit. Hand the open PR to `/land` (v2.1.0) for readiness. `/land` merges only with explicit authority. Without that grant, report readiness and who must act.

Product questions only: `/grill`. Queue agreed work without building: `/issues`. Stop before done: `/snapshot`. Resume: `/resume-work`. `/goals` is the omp Role for an autonomous plan.

omp invocation Roles in `omp/agent/` autoload the skill of the same name: `grill`, `issues`, `ship`, `snapshot`, `goals`. Worker Roles (`researcher`, `builder`, `reviewer`, `adversary`, `small-task`) never spawn. This tree does not yet ship a `land` Role; load `/land` from vraj-ai/skills.

pstack does not file issues. `issues` does. When a `verify-*` feature exists, name it in the issue's Verification field.

Do not run two copies of the same pstack skill names. Cursor's pstack plugin and T3's t3-pstack both define `poteto-mode`. Pick the host you are in.

## Commands

```bash
./scripts/sync.sh          # repo -> live installs (uses $HOME)
./scripts/capture.sh       # skills or live installs -> this repo (writes the repo)
./scripts/mirror-check.sh  # pi/ vs a vraj-ai/pi clone; read-only
./scripts/mirror-sync.sh   # copy pi/ into that clone; never commits
```

Pi itself installs with `pi/install.sh` into `~/.pi/agent` (or `--agent-dir`). `sync.sh` does not install `pi/`.

Verification must use a disposable `HOME`. `capture.sh` writes into the tree that contains the script. The verify skill does both of those for you.
