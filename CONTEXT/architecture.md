# Architecture

Decisions for this harness. Status lives in git, PRs, and GitHub issues. There is no `progress.md`.

## What this repo is

It versions the machine overlay. Portable workflow skills stay in [vraj-ai/skills](https://github.com/vraj-ai/skills) (`harness/omp`, `harness/opencode`, and the `grill` / `issues` / `ship` / `land` / `snapshot` / `goals` skills). This repo deploys Role files, OpenCode agents, Prime Agent extensions, and the Pi tree.

| Tree | Live install | Deployed by |
|---|---|---|
| `omp/agent/` | `~/.omp/agent/agents` (`$OMP_AGENTS_DIR`) | `scripts/sync.sh` |
| `opencode/` | `~/.config/opencode` (`$OPENCODE_CONFIG_DIR`) | `scripts/sync.sh` |
| `prime-agent/` | `~/.prime/agent` | `scripts/sync.sh` |
| `pi/` | `~/.pi/agent` | `pi/install.sh`, not `sync.sh` |

When `~/Work/skills/harness` exists, `sync.sh` also copies omp and OpenCode templates there, and `capture.sh` prefers that tree over the live config dirs. `scripts/mirror-check.sh` and `scripts/mirror-sync.sh` compare or copy `pi/` against a local clone of `github.com/vraj-ai/pi`. The mirror scripts never commit or push.

`pi/` is the Pi agent configuration formerly published as `vraj-ai/Pi-Setup`. `prime-agent/` is the older `@`-mention harness. They install to different directories.

## Current stack

Recorded from the captain's operating setup. This repo does not install Herdr, Devin, Cursor, Claude, Google AI Pro, OpenCode Go, or T3. It only has to stay readable by all of them.

Current frontier models take ambitious, end-to-end autonomous tasks and authorized swarms:

| Model | Host |
|---|---|
| Opus 5.6, Sonnet 5.6 | Claude |
| Gemini 4 Neon | Google AI Pro |
| DeepSeek V4.1 Flash 1214 | OpenCode Go |
| SWE 2.1 | Devin Pro |
| Grok 4.7 | xAI, and OpenCode Go when that lane is selected |

1. **Herdr fan-out.** Herdr fans work out to two coding arms: Claude Code, and pi. Both arms run on OpenCode Go.
2. **Devin Pro.** Whole tickets go to Devin with this repo's `AGENTS.md` and `.cursor/skills/verify-agentic-harness-setup/` in the brief. SWE 2.1 is the Devin Pro model for that lane. No Devin pstack plugin is recorded here.
3. **Cursor cloud agents.** pstack's home runtime. They read `AGENTS.md`, run the verify skill, and open a ready-to-review PR. They do not merge.
4. **T3 Code with t3-pstack.** T3 is the daily-driver host. t3-pstack installs into the Claude Code and Codex homes T3 uses. Inside T3 the commands are `/t3-pstack:<name>` (Claude Code) and `$t3-pstack:<name>` (Codex). Setup writes `~/.config/t3-pstack/models.md`. Install, from the t3-pstack README as recorded in the pstack migration notes: `npx -y github:chhoumann/t3-pstack install`, then `doctor`, then `/t3-pstack:setup-pstack` in a T3 thread.
5. **pstack plugin.** Installed in Cursor. Run `/setup-pstack` once per machine. It writes `~/.cursor/rules/pstack-models.mdc` and applies on the next chat. `/poteto-mode` is the inner loop for complex work inside `/ship`. `/create-verification-skill` is how this repo got `.cursor/skills/verify-agentic-harness-setup/`.
6. **Google AI Pro and xAI.** Gemini 4 Neon and Grok 4.7 are operating models on those hosts. This repo does not install those CLIs.

Checked-in profiles still pin the last captured slugs (`opencode/` and the matching `prime-agent/agents/` copies). Those pins are snapshot facts, not a claim that they are the current frontier defaults:

| Profile | Model |
|---|---|
| `contributor`, `council-glm` | `opencode-go/glm-5.2` |
| `council-grok`, `council-adversary` | `opencode-go/grok-4.5` |

Other checked-in council profiles use OpenRouter or `openai/gpt-5.6-sol`. `council-gemini` still names Gemini 3.6 Flash. `council-deepseek` still names DeepSeek V4 Flash. `pi/settings.example.json` still defaults to provider `openai-codex`, model `gpt-5.6-sol`. Those files were not rewritten here, because no replacement provider slugs were specified for this snapshot.

Inside Pi, the extension at `pi/extensions/subagents` is also named Herdr. It is a different surface: a read-only subagent fleet (`pi`, `claude`, `codex`, `agy`, `omp`, `grok`), max 4 concurrent, no human takeover. `claude` is Claude Code via the Claude Agent SDK. The outer Herdr fan-out above is the session host; this extension is the fleet inside a Pi session.

## Authority

Fleet ADR 0003 stays off. Agents open one ready-to-review PR and stop. Never open a draft. Evidence for a change is the verify-skill log at the PR's head, plus an independent review verdict when `/ship` required one.

## Inner loop and outer skills

pstack never touches the tracker. Delivery starts with `/ship` v5.2.0 (see `AGENTS.md`). `/grill` is for product questions. `/issues` queues agreed work. `/snapshot` saves unfinished work. `/land` v2.1.0 checks PR readiness and merges only with explicit authority. For complex work, poteto-mode's Feature or Bug-fix playbook runs inside `ship`, and `interrogate` is the independent review when no PR bot is configured.

## Removed

`claude-code/agents/debugger-pi-agent.md` targeted a Pi workflow rail (`/planner` → `/coder` → `/debugger` → `/reviewer`), test paths under `extensions/workflow/`, and a GitHub Project item. `pi/README.md` states that rail is gone: no `/flow`, no `/mode`, no `workflow` tool. `sync.sh` never installed `claude-code/`. The file was removed so an agent would not follow those paths.
