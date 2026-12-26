# agentic-harness-setup

Versioned machine harness for the coding agents on this account. It snapshots
the **omp Roles**, **OpenCode** profiles, and the **Prime Agent** `@`-mention
harness, plus the **Pi** tree (`pi/`, formerly `vraj-ai/Pi-Setup`). Sync scripts
keep live installs aligned with [vraj-ai/skills](https://github.com/vraj-ai/skills).

Current version: **0.5.1** (see [`VERSION`](VERSION)).

Skills stay portable. This repo is the machine overlay. Workflow skills live in
`vraj-ai/skills`. Agents start at [`AGENTS.md`](AGENTS.md). The operating stack
and the decisions behind it are in [`CONTEXT/architecture.md`](CONTEXT/architecture.md).

Current frontier models take ambitious, end-to-end autonomous work and
authorized swarms: Opus 5.6, Sonnet 5.6, Gemini 4 Neon, DeepSeek V4.1 Flash
1214, SWE 2.1, and Grok 4.7, across Claude, Google AI Pro, OpenCode Go, Devin
Pro, and xAI.

Self-merge is off (fleet ADR 0003). Open a ready-to-review PR. Never open a
draft.

## Layout

```
agentic-harness-setup/
├── VERSION
├── AGENTS.md
├── CONTEXT/                 # why: architecture and glossary. No progress file.
├── README.md
├── omp/agent/               # Invocation + Worker Role templates
├── opencode/                # OpenCode agents + slash commands
│   ├── agent/
│   └── command/
├── prime-agent/             # Prime Agent @-mention harness -> ~/.prime/agent
│   ├── extensions/subagent/
│   ├── agents/
│   └── prompts/
├── pi/                      # Pi config -> ~/.pi/agent via pi/install.sh
└── scripts/
    ├── sync.sh              # repo -> live installs
    ├── capture.sh           # skills/live -> repo
    ├── mirror-check.sh      # drift vs a vraj-ai/pi clone (read-only)
    └── mirror-sync.sh       # copy pi/ into that clone; never commits
```

`.cursor/skills/verify-agentic-harness-setup/` is the verification skill. It is
not copied by `sync.sh`.

## omp Roles

Copied from `vraj-ai/skills` `harness/omp/agent/`. Model and effort are unset;
assign those in omp.

**Invocation** (autoload the skill of the same name): `grill`, `issues`, `ship`,
`snapshot`, `goals`.

**Workers** (never spawn): `researcher`, `builder`, `reviewer`, `adversary`,
`small-task`.

Install live:

```bash
./scripts/sync.sh
```

That writes `omp/agent/` into `~/.omp/agent/agents/` (or `$OMP_AGENTS_DIR`).
Reload the omp Agents tab (Ctrl+R). `/setup-vskills` in the skills repo does
the same after it asks which harness you are on.

## OpenCode

Profiles live here under `opencode/`, matching `vraj-ai/skills`
`harness/opencode/`. `sync.sh` installs them to `~/.config/opencode/` (or
`$OPENCODE_CONFIG_DIR`).

Included: `goals`, `council`, contributor, cost-aware Gemini/DeepSeek, council
members, adversary, `/goal`.

Checked-in profiles still pin the last captured slugs. Profiles that pin
OpenCode Go: `contributor` and `council-glm` (`opencode-go/glm-5.2`),
`council-grok` and `council-adversary` (`opencode-go/grok-4.5`). The other
council profiles pin OpenRouter or `openai/gpt-5.6-sol`. `goals` and `council`
do not pin a model. Those pins are the files in this snapshot. The operating
stack's current frontier models are named above and in
[`CONTEXT/architecture.md`](CONTEXT/architecture.md).

## Keep it up to date

The skills repo is the template source for omp Roles and OpenCode profiles.
This repo versions the snapshot and deploys it.

The [Fleet Drive instruction](fleet-drive.md) is opt-in. Fleet's host installer
adds it to the shared agent settings with `--agents`. Ordinary sync leaves those
settings alone.

The [Fleet Desk instruction](fleet-desk.md) is a separate opt-in for project
updates. Install Fleet's project client and map the approved folders on each
machine first. Check that `~/Work/FleetDesk/project status` returns the intended
project inside a registered checkout and nothing outside. Back up the agent
instructions, then add the paragraph once to the shared file each client reads.
Keep existing links intact. Remove only that paragraph to opt out.

- **Repo → live** (after clone or bump):

  ```bash
  ./scripts/sync.sh
  ```

  Copies:

  - `opencode/` → `~/.config/opencode` (and `~/Work/skills/harness/opencode` if that clone exists)
  - `omp/agent/` → `~/.omp/agent/agents` (and `~/Work/skills/harness/omp/agent` if present)
  - `prime-agent/extensions/subagent` → `~/.prime/agent/extensions/subagent`
  - `prime-agent/agents` → `~/.prime/agent/agents`
  - `prime-agent/prompts` → `~/.prime/agent/prompts`

  It does not install `pi/`. Restart omp, OpenCode, or Prime Agent (`/reload`).

- **Skills or live → repo** (before you commit):

  ```bash
  ./scripts/capture.sh
  ```

  Prefers `~/Work/skills/harness/` when it exists, else the live config dirs.
  This writes into the repo that contains the script.

- **Pi mirror** (`github.com/vraj-ai/pi`):

  ```bash
  ./scripts/mirror-check.sh --mirror <clone>
  ./scripts/mirror-sync.sh --mirror <clone>    # copies files; does not commit or push
  ```

### Versioning

Bump `VERSION` when agents, Roles, or scripts change. SemVer: MAJOR breaking,
MINOR features, PATCH fixes.

## Prime Agent `@`-mention subagents

Installed via `~/.prime/agent/extensions/subagent`:

- Type `@` for an autocomplete picker of `~/.prime/agent/agents/*.md`.
- `@name <task>` delegates to that agent.
- `@a @b <task>` runs several in parallel.

See `prime-agent/extensions/subagent/README.md`.

Delivery starts with `/ship` (v5.2.0). `/grill` settles product questions.
`/issues` queues agreed work. `/snapshot` saves unfinished work. `/land`
(v2.1.0) drives the open PR to merge-ready and merges only with explicit
authority. Inside `ship`, complex work uses pstack poteto-mode. omp autoloads
`grill`, `issues`, `ship`, `snapshot`, and `goals`. Load `/land` from
vraj-ai/skills.

## Current stack

Frontier models on this account take end-to-end autonomous tasks and authorized
swarms: Opus 5.6 and Sonnet 5.6 on Claude, Gemini 4 Neon on Google AI Pro,
DeepSeek V4.1 Flash 1214 on OpenCode Go, SWE 2.1 on Devin Pro, and Grok 4.7 on
xAI. Herdr still fans work out to Claude Code and pi. Cursor cloud agents and
T3 Code with t3-pstack remain in the stack. pstack is set up in Cursor with
`/setup-pstack`. Details, including what this repo does not install, are in
[`CONTEXT/architecture.md`](CONTEXT/architecture.md).

## Pi

`pi/` installs into `~/.pi/agent` with `pi/install.sh`. See `pi/README.md` and
`pi/SETUP.md`. Its in-session Herdr extension (`pi/extensions/subagents`) is a
read-only subagent fleet. That is separate from the Herdr session fan-out above.
`pi/settings.example.json` still defaults to `openai-codex` / `gpt-5.6-sol`.

## Verify

```bash
.cursor/skills/verify-agentic-harness-setup/verify.sh all
```

The run uses a disposable `HOME` and a temporary mirror. It does not write to
the real home directory or commit the pi mirror.

## Notes

- No secrets. Keys stay in local auth stores.
- Do not treat `smol` / `task` / `advisor` as worker identities. Those are omp
  model aliases. Spawn the named Worker Roles instead.

### Fleet agent guidance

After installing the Desk instruction, append [Fleet practices](fleet-practices.md) once to the shared agent instructions. Keep existing provider rules and client symlinks intact. Install the [private preview skill](skills/private-preview/SKILL.md) in the shared skills directory and link it into clients that use separate skill folders. These opt-in files are independent of the general sync. To roll back, remove only the block between the fleet-practices start and end markers, including the markers. Preserve later edits outside that block. Compare the skill with the installed version before removing only the unchanged links and files created for this install.
