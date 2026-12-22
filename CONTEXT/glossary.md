# Glossary

- **omp Role.** A markdown file in `omp/agent/` installed to `~/.omp/agent/agents`. Invocation Roles (`grill`, `issues`, `ship`, `snapshot`, `goals`) autoload the skill of the same name from vraj-ai/skills. Worker Roles do not spawn.
- **ship.** vskills delivery skill v5.2.0. Starts the change, sizes it by risk, verifies it, opens a ready-to-review PR, and hands that PR to `/land`.
- **land.** vskills readiness skill v2.1.0. Re-establishes PR state, requires current independent review, and merges only with explicit authority. Self-merge stays off.
- **OpenCode Go.** Provider id `opencode-go` on profiles in `opencode/agent/` and `prime-agent/agents/`. The operating stack runs the Herdr Claude Code and pi arms on this provider.
- **Frontier models.** Current operating models for ambitious end-to-end work and authorized swarms: Opus 5.6, Sonnet 5.6, Gemini 4 Neon, DeepSeek V4.1 Flash 1214, SWE 2.1, and Grok 4.7.
- **Herdr (session host).** The fan-out the captain uses to run Claude Code and pi. This repo does not ship that CLI.
- **Herdr (Pi extension).** `pi/extensions/subagents`. Read-only subagents inside one Pi session. Not the session host.
- **Prime Agent.** The `@`-mention harness under `prime-agent/`, installed to `~/.prime/agent`.
- **Pi.** The terminal agent configured by `pi/` and installed to `~/.pi/agent`.
- **pstack.** Cursor plugin. `/poteto-mode` is the inner engineering loop for complex work. `/setup-pstack` writes `~/.cursor/rules/pstack-models.mdc`.
- **t3-pstack.** The same loop inside T3 Code, invoked as `/t3-pstack:<name>` or `$t3-pstack:<name>`. It is not installed by this repo.
- **verify-agentic-harness-setup.** The project-local skill that proves sync, capture, the pi mirror, and a Pi install dry-run.
