# Increment 1: portability, binding discovery and behavioral harness

Status: **Ready** (not started). Depends only on base commit
`72c9eb4cddb975bcf53fb8531b410bad42a4a63e` and the settled baseline in
[00-copilot-support.md](00-copilot-support.md#operator-decisions) (macOS-only
verification, opt-in `copilot` with `standingEngines` kept as
`["claude", "codex"]`); requires none of the Increment 2 operator decisions and
does not depend on
[Plan 005: user participant defaults](../005-user-participant-defaults/PLAN.md).

Outcome enabled: repository binding classifies
[Copilot instruction and customization paths](00-copilot-support.md#verified-copilot-facts)
as instructions, maintained workflow guidance accurately reflects Copilot as a
host or worker engine under the existing companion and optional-effort launch
rules, [docs/installation.md](../../installation.md) discloses the interim
no-install boundary and Claude-hook hazard, and `node tests/skills/run.mjs`
accepts an opt-in `--engine copilot` adapter that gives later increments their
behavioral proof tool.

## Objective and observable behavior

1. **Copilot instruction and customization discovery in binding:**
   `bind-agent-workflow` classifies
   [Copilot instruction and customization paths](00-copilot-support.md#verified-copilot-facts)
   under `.github/` as `instructions`, preserving precedence for existing
   instruction rules while unmatched `.github/**` paths such as
   `.github/workflows/` remain `verification`.
2. **Engine-neutral workflow documentation:** Maintained workflow and peer
   documents no longer imply a closed three-engine set where Copilot already
   works through existing configuration, optional-effort launch checks and
   unmapped-host companion rules.
3. **Opt-in Copilot adapter in `tests/skills/`:** `tests/skills/run.mjs` accepts
   `--engine copilot`, launches `copilot` headlessly with pinned model and
   optional reasoning effort, isolates fixture runs from personal configuration
   and records the isolation actually in effect, normalizes JSONL traces for
   deterministic inspection, and leaves standing certification bars for `claude` and `codex`
   unchanged.

## Contract

### Binding discovery

- Extend `CANDIDATES` in [tools/lib/bind.mjs](../../../tools/lib/bind.mjs) under
  `instructions` for the
  [Copilot instruction and customization paths](00-copilot-support.md#verified-copilot-facts),
  placed **after** the existing instruction rules (`AGENTS.md`, `CLAUDE.md`,
  `GEMINI.md`) and **before** `['verification', /^\.github\/.+/]` because
  `discoverCandidates` uses first-match-wins:
  - `.github/copilot-instructions.md`
  - `.github/instructions/**` (covering `.github/instructions/**/*.instructions.md`)
  - `.github/copilot/**`, `.github/skills/**`, `.github/agents/**` and
    `.github/hooks/**`
- Treat `verification` as the fallback for `.github/**` paths that match no
  earlier rule (for example `.github/workflows/**` files other than a nested
  `AGENTS.md`, `CLAUDE.md` or `GEMINI.md`). Preserve existing candidate
  ordering, category names, manifest version (`1`) and ignore/exclusion rules.
- Update [workflow/BINDING.md](../../../workflow/BINDING.md) so the adoption
  non-mutation guarantee names `.github/copilot-instructions.md` alongside
  `AGENTS.md`, `CLAUDE.md` and `GEMINI.md`.

### Workflow and peer portability

- Preserve the delivered `72c9eb4` contracts in
  [tools/lib/config.mjs](../../../tools/lib/config.mjs),
  [workflow/ORCA.md](../../../workflow/ORCA.md#launch-settings) and
  [skills/peer-review/SKILL.md](../../../skills/peer-review/SKILL.md): arbitrary
  `agent` strings, optional `effort` (`null` launches without `--effort` and
  refuses configured efforts for models with `efforts: []`, including
  `effortsKnown: false`), and asking the operator when an unmapped host engine
  such as `copilot` has no explicit or configured companion choice.
- Update wording in [skills/peer-review/SKILL.md](../../../skills/peer-review/SKILL.md),
  [workflow/ORCA.md](../../../workflow/ORCA.md) and
  [workflow/REVIEW.md](../../../workflow/REVIEW.md) only where prose implies a
  closed engine list or omits `copilot` from host/worker examples, describing
  Copilot strictly as a host or worker engine under existing rules. Defer adding
  Copilot to [README.md](../../../README.md)'s installed-engines opening until
  Increment 2 provides a supported installation route. Add an interim notice in
  [docs/installation.md](../../installation.md) stating that Copilot has no
  supported installation route yet and that installing the current payload loads
  Claude Code's manifest and hooks. Leave bundled
  [defaults.yaml](../../../defaults.yaml) profiles and assignments unchanged.
- Do not add a Copilot plugin manifest, marketplace catalog or installer
  descriptor in this increment; those belong to Increment 2 after operator
  decisions 1–3 in [00-copilot-support.md](00-copilot-support.md#operator-decisions).
- Regenerate `plugins/peer` with `node tools/generate-plugin.mjs` so packaged
  copies of updated tools and documents stay byte-identical to authoring
  sources.

### Behavioral skill suite adapter (`tests/skills/`)

- Register a `copilot` engine adapter in
  [tests/skills/lib/engines.mjs](../../../tests/skills/lib/engines.mjs) (isolated
  in its own module under
  [code-placement](../../qualities/code-placement.md) and
  [object-design](../../qualities/object-design.md) rules) while keeping
  [tests/skills/lib/run.mjs](../../../tests/skills/lib/run.mjs) and
  [tests/skills/lib/inspect.mjs](../../../tests/skills/lib/inspect.mjs) driven by
  the registered engine set.
- **Settings validation and attestation:**
  - **Adapter-versus-CLI validation split:** the adapter validates `MODEL_ID`
    syntax, Copilot's documented `--reasoning-effort` vocabulary, and
    `effortlessModels` offline; Copilot CLI rejects unknown model IDs and
    per-model unsupported efforts at launch. Inherited refusal and
    mismatched/absent attestation rules in
    [tests/skills/lib/engines.mjs](../../../tests/skills/lib/engines.mjs),
    [tests/skills/lib/attempt.mjs](../../../tests/skills/lib/attempt.mjs) and
    [tests/skills/README.md](../../../tests/skills/README.md#verbosity-and-attestation)
    apply unchanged (an attested model mismatch classifies as
    `transport-failure`; unattested effort or verbosity remains `null`).
  - `model`: require a full Copilot model identifier under `MODEL_ID`, rejecting
    drifting aliases such as `auto` (profiles and runs use Copilot's catalog
    IDs, for example `claude-sonnet-5.5` or `gpt-6.1-terra`).
  - `effort`: optional (`effortOptional: true`, resolving omitted effort to
    `null` / `engine-default` so effortless Copilot models run without
    `--reasoning-effort`). When supplied, validate against Copilot's documented
    `--reasoning-effort` levels (`none`, `minimal`, `low`, `medium`, `high`,
    `xhigh`, `max`) and refuse efforts for any model declared in
    `effortlessModels`.
  - `verbosity`: omit by default (`engine-default`); reject `--verbosity` with
    an unsupported-setting diagnostic unless Copilot documents a verbosity
    option verified during implementation.
  - `sessionInstruction`: `copilot` receives no Codex session instruction
    (`applied: false` with an explicit reason).
- **Launch arguments and isolation:**
  - Invoke `copilot` in non-interactive mode with `-p <prompt>` (or stdin if
    live probes confirm equivalence), `--output-format json`, `--model <id>`,
    optional `--reasoning-effort <level>` (omitted when `effort` is `null`),
    `--no-auto-update`, `--no-ask-user`, `--no-custom-instructions`,
    `--disable-builtin-mcps`, `--disallow-temp-dir`, `--sync-session=off` (so
    synthetic prompts never sync to the operator's account history),
    `--add-dir <sourceRoot>` and explicit `--allow-tool` / `--deny-tool` rules
    (denying nested engine CLIs, out-of-scope mutations and commands that dump
    the environment; deny rules override allow rules).
  - **Environment seam.** The Copilot adapter declares the child environment
    its launch needs, such as a redirected `COPILOT_HOME`,
    `COPILOT_PLUGIN_DIR_ONLY=true` and hook disablement such as
    `disableAllHooks`. The shared attempt boundary in
    [tests/skills/lib/attempt.mjs](../../../tests/skills/lib/attempt.mjs)
    applies that environment to the subprocess on every attempt, including
    transport retries. Adapters currently return only argv, working directory
    and prompt placement, so this seam is part of the increment.
  - **Session state.** Each attempt keeps Copilot session state inside an
    attempt-owned `COPILOT_HOME`. If a verified fallback cannot redirect
    `COPILOT_HOME`, the fallback states where session state lands and which
    harness component removes it after the attempt.
  - **Credentials.** When `COPILOT_GITHUB_TOKEN`, `GH_TOKEN` or `GITHUB_TOKEN`
    is present, the launch names each present variable in `--secret-env-vars`,
    which removes it from shell and MCP server environments. Copilot masks
    those values only in some output, so the environment-dumping deny rules
    stay in force, and retained live traces are checked for a sentinel secret
    value set for the run before they are promoted into review records.
  - **Trusted configuration from `--add-dir`.** `--add-dir` also loads the
    added directory's `.github/skills/` and `.github/agents/` as trusted
    configuration. A run must not load a source tree's `.github/skills/` or
    `.github/agents/` as configuration without recording that it did; whether
    to narrow the granted paths or refuse or flag such source trees is an
    implementation choice.
  - **Truthful record.** `command.json` records the isolation in effect, not an
    assumed default: whether `COPILOT_HOME` was redirected,
    `COPILOT_PLUGIN_DIR_ONLY`, hook disablement, whether and which fallback
    applied, and the names, never the values, of credential variables passed
    or protected. It currently hard-codes `homeRedirected: false` for every
    engine.
  - **Certification and diagnostic runs.** An attempt can support a behavioral
    claim only when alternate personal skills, hooks and MCP inputs are
    isolated or neutralized and session state stays inside the attempt
    boundary. An attempt with unresolved interference or ambient session-state
    placement is diagnostic-only: retained and reported, but not evidence for
    skill behavior.
  - Preserve fixture materialization in
    [tests/skills/lib/materialize.mjs](../../../tests/skills/lib/materialize.mjs),
    which links candidate skills into `.agents/skills/<name>` (a project skill
    scope Copilot reads natively) and excludes `.agents/` in fixture Git
    metadata.
- **Trace normalization and read evidence:**
  - Preserve raw `trace.jsonl` verbatim and parse `--output-format json` JSONL
    through
    [tests/skills/lib/trace-lines.mjs](../../../tests/skills/lib/trace-lines.mjs)
    into the shared normalized event model (`init`, `tool`, `command`,
    `file_change`, `message`, `result`, `error`, `denial`), extracting final
    reply text, tool inputs/outputs needed by `inspect.mjs`, and effective model
    and effort attestation where reported (`null` / unattested otherwise).
    Ignore compatible additive fields and events. Tie supported decoding to the
    observed Copilot CLI version documented in
    [tests/skills/README.md](../../../tests/skills/README.md).
  - Withhold behavioral credit at the Copilot adapter boundary (for example by
    returning no final reply, which
    [tests/skills/lib/attempt.mjs](../../../tests/skills/lib/attempt.mjs)
    classifies as `transport-failure`) when terminal framing is missing, tool
    calls and results cannot be correlated, or malformed, truncated or
    unsupported JSONL compromises required evidence, without altering existing
    engines' runner or inspector contracts.
  - Match read-completeness classification to what Copilot's trace actually
    emits (raw content vs metadata summary) and require candidate-resolved
    provenance for automatic Copilot candidate-body credit, extending the
    existing Antigravity path-resolution rule
    ([tests/skills/README.md](../../../tests/skills/README.md)) to Copilot read
    events including raw tool output and shell output matching the skill
    signature. Record candidate coverage as unverified when provenance cannot be
    established so partial, bounded, failed, foreign, escaping or unresolved
    reads never earn full-body credit, while preserving existing engines'
    contracts.
- **Preserved baselines:**
  - Keep `standingEngines` in
    [tests/skills/defaults.json](../../../tests/skills/defaults.json) as
    `["claude", "codex"]`; `copilot` stays opt-in via `--engine copilot`.
  - Preserve all existing `claude`, `codex` and `antigravity` adapter, runner
    and inspector contracts.

## Acceptance and verification intent

Representative scenarios below will be finalized into exact named tests and
checks during implementation; execution receipts and live trial traces belong in
review evidence. Wording edits to shared skill and workflow instructions must be
established as behavior-preserving for Claude, Codex and Antigravity by
inspection, and any edit altering selection, companion or effort behavior
requires representative [AW-SK-EV4](../../qualities/skill-evidence.md#aw-sk-ev4)
proof on each affected consuming engine.

| Scenario | Verification intent |
| --- | --- |
| Binding classifies Copilot instruction and customization paths (`.github/copilot-instructions.md`, `.github/instructions/**/*.instructions.md`, `.github/copilot/`, `.github/skills/`, `.github/agents/` and `.github/hooks/`) and nested instruction files under `.github/` (for example `.github/workflows/AGENTS.md`) as `instructions`, while unmatched `.github/**` paths such as `.github/workflows/` workflow files remain `verification` and ignored files stay excluded | Offline unit tests in `tools/test/bind-inspect.test.mjs` alongside existing `tools/test/bind-*.test.mjs` suites. |
| Copilot settings validation accepts full Copilot model IDs with omitted or valid `--reasoning-effort`, rejects `auto` and malformed aliases, refuses `effortlessModels` efforts and `--verbosity`, withholds Codex session instructions, and handles launch-time rejection or mismatched/absent attestation for a plausible unknown model ID and an unsupported effort on an effort-capable model | Offline unit tests in `tests/skills/test/engines.test.mjs` and fake-engine tests in `tests/skills/test/run.test.mjs`. |
| Copilot launch argv and JSONL trace normalization map tools, commands, file edits, final reply, denials, errors, compatible additive fields, non-object JSON lines and model/effort attestation deterministically; a valid JSONL prefix followed by malformed or truncated lines withholds behavioral credit; and a same-name foreign copy with matching skill output does not earn candidate-body credit | Offline unit and fake-engine tests in `tests/skills/test/engines.test.mjs`, `tests/skills/test/run.test.mjs` and read-evidence tests without altering `claude`, `codex` or `antigravity` baselines. |
| Copilot argv includes `--sync-session=off` and names each present GitHub token variable in `--secret-env-vars`; with a sentinel token value set, neither argv nor `command.json` contains it | Offline unit tests in `tests/skills/test/engines.test.mjs` and fake-engine tests in `tests/skills/test/run.test.mjs`. |
| The attempt boundary applies the adapter's child environment on first attempts and retries, and `command.json` records redirected `COPILOT_HOME`, `COPILOT_PLUGIN_DIR_ONLY`, hook disablement, fallback status and credential variable names only | Offline fake-spawn test asserting the child environment and `command.json`, without altering other engines' recorded fields. |
| Live Copilot harness run confirms real `--output-format json` parsing, `.agents/skills/` discovery, read inspection, isolation status and absence of the sentinel secret from retained traces under [AW-SK-EV4](../../qualities/skill-evidence.md#aw-sk-ev4) | Supervised live run of `node tests/skills/run.mjs run --suite <suite> --engine copilot --model <id> [--effort <level>] --replicates 1 --case <case> --source-tree <tree> --run-dir <external dir>` retained outside the checkout. |
| Live Copilot skill activation and companion/optional-effort boundaries hold without guessing | Supervised disposable-workspace Copilot trials covering: (a) natural-language binding request activating `bind-agent-workflow` without naming it, paired with a neutral neighboring request that does not activate it; and (b) unmapped `copilot` host asking the operator before peer dispatch and honoring `effort: null` on a catalog-effortless model. |
| Generated payload and offline repository gates stay synchronized | `node tools/generate-plugin.mjs --check`, `node tools/verify.mjs` (0 errors, 0 warnings) and `node devops/scripts/evidence.mjs capture` on the staged candidate. |

## Material uncertainties

### Start-blocking

None.

### Land-blocking

Resolve each item with focused live Copilot CLI probes during implementation,
record what was learned in this document and
[tests/skills/README.md](../../../tests/skills/README.md), and retain the raw
evidence outside the checkout before review and landing:

1. **JSONL trace schema and attestation:** exact event types, tool-call and
   tool-result payload shapes emitted by `copilot -p ... --output-format json`,
   and whether effective `model` and `reasoning-effort` appear in the stream.
2. **Headless permissions and workspace skill trust:** exact `--allow-tool`,
   `--deny-tool`, `--add-dir` and `--trust-folder` flags needed for reading
   `.agents/skills/` and materialized source files and running shell commands in
   `-p` mode without interactive prompts, including whether `.agents/skills/`
   loads without `--trust-folder`. `--add-dir` also loads the added
   directory's `.github/skills/` and `.github/agents/` as trusted
   configuration; establish how the harness grants source reads without
   loading a source tree's configuration unrecorded.
3. **Authentication under `COPILOT_HOME` isolation:** whether redirecting
   `COPILOT_HOME` to an attempt-owned directory preserves GitHub
   authentication. If not, establish the minimum recipe that still neutralizes
   personal skills, hooks and MCP inputs and confines session state (for
   example a token variable protected by `--secret-env-vars`,
   `COPILOT_PLUGIN_DIR_ONLY=true` and hook disablement). Until such a recipe is
   verified, live Copilot runs are diagnostic-only and this item stays open.
4. **Read-evidence completeness:** whether Copilot's JSONL tool results emit
   full file contents or truncated/metadata summaries, so `inspect.mjs` applies
   the matching strict completeness and candidate-provenance checks.
5. **Model and effort CLI admission behavior:** how Copilot CLI behaves when
   launched with a plausible unknown model ID, an unsupported
   `--reasoning-effort` on an effort-capable model, or `--reasoning-effort` on a
   model whose Orca catalog reports `effortsKnown: false` (loud refusal vs
   silent fallback), and whether specific models need `effortlessModels` guards
   in the adapter.

## Exit criteria

1. `tools/lib/bind.mjs`, `workflow/BINDING.md`, affected workflow/peer docs,
   `docs/installation.md` (interim notice), `tests/skills/` Copilot adapter,
   `tests/skills/README.md` and generated `plugins/peer` are updated and
   synchronized.
2. Offline unit and fake-engine tests cover every deterministic criterion above,
   and `node tools/verify.mjs` passes with zero errors, warnings or house-lint
   findings.
3. Supervised live Copilot trials that meet the certification isolation
   conditions above retain traces, exact `copilot` CLI version, candidate
   source identity, recorded isolation and observed limits for the harness
   run, skill activation and neutral exclusion, and unmapped-host /
   optional-effort boundaries.
4. This document's **Acceptance and verification intent** is finalized into
   **Acceptance and verification criteria** mapped to named checks, its
   land-blocking uncertainties are updated with observed findings, and
   [00-copilot-support.md](00-copilot-support.md) is updated in the same landing
   commit.

Proposed landing commit subject:
`feat(copilot): add binding discovery, workflow portability and test harness adapter`
