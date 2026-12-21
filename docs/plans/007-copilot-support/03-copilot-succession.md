# Increment 3: Copilot succession

Status: **Ready**. Builds on the delivered
[Plan 007, Increment 2](02-native-plugin-catalog-and-linked-installer.md)
package and installer and keeps the
[operator decisions](00-copilot-support.md#operator-decisions) in force:
macOS-only verification, opt-in Copilot behavioral tests with
`standingEngines` unchanged, shared skill links by default and the
`COPILOT_HOME` rules Increment 2 delivered. This document supplies no
execution release.

## Outcome

An operator can enable `successor` in a GitHub Copilot CLI root session,
observe its turn and compaction limits, and hand the task to a fresh Copilot
session through Orca when a limit is reached. The successor receives the
original instructions, including corrections and stop boundaries that
predate compaction. Session-scoped reminders reach the session from either the
native plugin or the linked workflow installation. Claude Code, Codex and
Antigravity succession, and Increment 2's hook isolation for every engine,
stay unchanged.

The increment extends the existing observer, instruction capture, hook
handler, installer and transfer protocol with a `copilot` engine. It adds no
new record format, store, transfer phase or cache unless implementation shows
one is necessary.

## What retained sessions establish

Copilot CLI `1.0.117` sessions from Increments 1 and 2 were single-prompt
`copilot -p` runs with witness hooks. Their logs and hook inputs establish:

- **Log location and records.** Each session writes
  `$COPILOT_HOME/session-state/<session-id>/events.jsonl` (`~/.copilot` when
  `COPILOT_HOME` is unset). Every record is a JSON object with `type`, `id`,
  `parentId`, `timestamp` and `data`. Each log observed so far begins with one
  `session.start` whose `data` names the `sessionId`, a schema `version` of
  `1`, the `producer` `copilot-agent` and the `copilotVersion`.
- **Prompts and model steps.** A submitted prompt is a `user.message`. Its
  `data.content` holds the text as typed; `data.transformedContent` holds the
  text Copilot sent to the model, which differed in every observed message
  (for example, a prepended current date and time). Each message also carries
  `messageId`, `interactionId` and `delivery`, which was `"idle"` in every
  observation. An `assistant.turn_start` marks a model step: one prompt with a
  tool loop produced up to ten of them. The `parentAgentTaskId` field appeared
  on every root prompt with a distinct value, so it does not identify a
  subagent.
- **Non-operator records.** The system prompt (`system.message`), loaded
  custom instructions (`instruction.update`), invoked skill bodies
  (`skill.invoked`), tool activity and hook runs (`hook.start` with the hook's
  input, `hook.end` with its success) are all written to the same log.
- **Hooks.** A user hook file in `$COPILOT_HOME/hooks/` with
  `{"version": 1, "hooks": {...}}` and entries of type `command` that run a
  `bash` string fired on `sessionStart`, `userPromptSubmitted`, `agentStop` and
  `sessionEnd`. Their inputs all carried `sessionId`, `timestamp` and `cwd`.
  `sessionStart` added `source` (`"new"`) and `initialPrompt`;
  `userPromptSubmitted` added `prompt`; `agentStop` added `transcriptPath`
  (the session's `events.jsonl`), `stopReason` and `stop_hook_active`.
  One run recorded `userPromptSubmitted` before `sessionStart`, so handlers
  cannot rely on delivery order across events.

No retained session shows compaction, resume, input sent while a turn runs,
subagent or custom-agent execution, more than one prompt in a session, the
`COPILOT_AGENT_SESSION_ID` variable the overview reports from Copilot's help,
or Copilot acting on any hook output. The contract below therefore states
the required behavior for those cases and leaves their exact record shapes to
the live proof listed under [uncertainties](#uncertainties). Until that proof
exists, an implementation treats an unobserved shape as unrecognized and
fails closed as described below; it never infers an event name or field.

## Contract

### Session source and root identity

- Add a `copilot` adapter to the
  [session observer](../../../tools/lib/succession.mjs) and its
  [locator](../../../tools/succession.mjs). Resolve the log under the same
  home the session uses: `COPILOT_HOME` when it is an absolute path, otherwise
  `~/.copilot`. An empty, padded or relative `COPILOT_HOME` is refused, as the
  installer refuses it, never redirected to the default.
- Establish the session from `COPILOT_AGENT_SESSION_ID` when the session's
  commands receive it, from an explicit `--session`, or through the existing
  marker procedure. A log is the root's own only when its directory name, every
  `session.start` `sessionId` in it and the requested identity agree. The
  `transcriptPath` in an `agentStop` input corroborates the path; it does not
  replace that check. Never choose a log by recency.
- Read a log whose `session.start` declares schema `version` 1 from
  `copilot-agent`, whatever its `copilotVersion`, and report the producer
  version with each observation. Ignore record types the adapter does not use.
  Refuse a log with no `session.start`, an unknown schema version or producer,
  or contradictory session identities; an unrecognizable log is an error, not
  an empty count.
- Count only the root session. Another session directory, a subagent's or
  custom agent's activity and a forked or copied session never contribute to
  the root's counts or instruction evidence, whichever way Copilot records
  them. If live proof shows child activity inside the root's log, the adapter
  excludes it by the identifiers Copilot actually records; until then a
  record that cannot be attributed to the root is not counted.

### Counting turns and compactions

- Count one turn per root `user.message` submitted as a new prompt,
  identified by `messageId` (falling back to the record `id`). Model steps,
  tool calls, hook runs, system and instruction records, and replayed or
  repeated lines add no turn. A compaction request is not a turn.
- Input sent while a turn is running, a queued prompt or another way of
  steering the current turn contributes its original text but adds no turn,
  as for the other engines. Its representation is unobserved. Until it is
  established, a `user.message` whose `delivery` value or other marker the
  adapter does not recognize leaves new turns unverified: the observation
  reports `turns.verified: false` with the reason, keeps the last established
  turn count, and still records compactions and instruction text. An
  established count at the limit still makes succession due; an unverified
  observation supplies no new due evidence.
- Count each completed compaction once, by the identity of the record that
  shows it completed. A failed or cancelled compaction, the request itself and
  a replay add none. Checkpoint files or a summary counter in session metadata
  do not count on their own; they may corroborate a completed compaction only
  after live proof shows how they correspond to it.
- A resumed session keeps its counts. A fresh successor gets its own counts and
  source boundary while its predecessors' history is retained. A truncated
  already-established log remains a lower bound, and the existing deduplication
  and monotonic counts apply.

### Original instructions and provenance

- Add a `copilot` adapter to
  [instruction capture](../../../tools/lib/successor-instructions.mjs) using
  the existing version 1 source record: task boundary and rationale, ordered
  entries with their source lines and record identities, content digests,
  source-prefix integrity and limitations.
- Capture each root `user.message` `data.content`, in log order, including
  steering, corrections and amendments within the task boundary. Record its
  `id`, `parentId`, `messageId` and `interactionId` as provenance. Never use
  `transformedContent`: Copilot's additions are not operator input.
- Exclude system prompts, loaded custom instructions, skill bodies, tool
  results, hook inputs and outputs, injected reminders and compaction
  summaries. The `initialPrompt` and `prompt` fields of hook input are copies,
  not a source. A user-channel message still needs the existing authority
  reconciliation; its channel does not establish who wrote it.
- Content that is not a string, an attachment without text and any marker
  showing that text was shortened or replaced become indexed source
  limitations. Capture never fills them from `transformedContent`, a summary
  or another record.

### Ambiguous, incomplete or changing logs

- Copilot appends to the log while the session runs. A partial final record
  is refused without changing counts or the committed capture; re-observe or
  retry capture against a settled snapshot, and report a persistent failure.
  A malformed record elsewhere, a changed or shortened prefix of captured
  bytes and an identity conflict refuse and leave the last committed capture
  intact.
- If live proof finds records that rewind, branch or replace earlier
  conversation history, treat them like Codex rollbacks: preserve the text,
  report a limitation that requires reconciliation and never let file order
  make an abandoned permission effective.
- Unrecognized ambiguity that affects instructions is a source limitation
  handled through `reconcile-source` or a transfer amendment, under the
  existing [successor mechanics](../../../skills/successor/references/mechanics.md).

### Compaction and reminders

- Decode Copilot hook input in the
  [hook adapter](../../../tools/lib/successor-hook-events.mjs) and deliver
  reminders through the existing `hook` command in
  [tools/successor.mjs](../../../tools/successor.mjs). Prefer Copilot's own
  events, whose inputs are observed: `sessionStart` restores context when a
  session starts, `userPromptSubmitted` restores context before the
  prompt is handled, and `agentStop` requests at most one continuation when
  succession is due, guarded by `stop_hook_active`. Copilot also runs hooks
  registered under Claude Code event names with Claude Code's field names;
  either registration satisfies this contract if live proof shows it delivers
  the reminder.
- The output that makes Copilot add context or continue after `agentStop` is
  unobserved. Live proof must show a reminder reaching the model before
  landing. If no supported output delivers it on the tested CLI version,
  implementation stops and returns the reminder outcome to the operator; it
  does not relabel explicit checks as automatic reminders.
- Hooks look up the chain by the exact engine and session pointer. Unregistered,
  disabled and completed chains, other sessions and any subagent event produce
  no reminder or continuation. A hook may run before Copilot records the prompt
  or a finished compaction, so a not-due reminder asks for an explicit
  `observe` before task work. Counts come only from the log; a hook never
  increments them, transfers ownership, edits task files or changes the UI.
- After compaction, the next prompt's reminder restores the chain location and
  observed counts. Whether Copilot fires `sessionStart` on resume, and with what
  `source`, is confirmed live; the first resumed prompt's reminder is required
  either way, and an idle resumed session needs none.

### Plugin and linked hook ownership

- **Native plugin.** Keep `.github/plugin/plugin.json`'s explicit
  `"hooks": "./hooks/copilot.json"` declaration so Copilot never falls back to
  Antigravity's root `hooks.json` or `.claude-plugin/plugin.json`. Replace the
  empty `hooks/copilot.json` with Peer's three-event Copilot successor hook
  definition (`sessionStart`, `userPromptSubmitted` and `agentStop`, or the
  verified equivalent under [Compaction and reminders](#compaction-and-reminders)),
  running the installed `tools/successor.mjs hook --engine copilot` through
  the plugin-root variable Copilot supplies (`COPILOT_PLUGIN_ROOT`, confirmed
  live). Update [payload generation](../../../tools/lib/plugin-payload.mjs)
  and [package validation](../../../tools/lib/plugin-package.mjs) to require
  that exact active Copilot hook contract while keeping Claude Code, Codex and
  Antigravity manifests, hooks, catalogs and release checks unchanged.
  [Binding identity](../../../tools/lib/bind.mjs) already covers
  `hooks/copilot.json`.
- **Linked installation.** Enable `hasSupportHooks: true` and `hookScope` on
  the `copilot` descriptor in
  [installer descriptors](../../../tools/lib/install-engines.mjs) and remove
  its unsupported-hook note. Because Copilot reads one JSON file per owner
  from `$COPILOT_HOME/hooks/` (`~/.copilot/hooks/` when `COPILOT_HOME` is
  unset), manage one dedicated installer-owned file there (for example
  `peer-successor.json`) through
  [installer support](../../../tools/lib/install-support.mjs). Keep its
  ownership receipt, `.peer-skills-and-workflows-successor-hooks.json`, in
  `$COPILOT_HOME/` outside `hooks/`, because Copilot loads hook definitions
  from the JSON files in that directory. Add `copilot`
  to `hook-config` in [tools/successor.mjs](../../../tools/successor.mjs) for
  manual setup when neither installation mode supplies hooks.

### Install and removal safety

- Own only the dedicated Peer hook file in `$COPILOT_HOME/hooks/`. Never edit
  or remove unrelated user hook files or Orca's hook file. Use atomic writes
  with before-state checks and locking. Reuse a pre-existing exact match
  without adopting ownership; refuse and preserve a foreign, modified,
  duplicate or malformed Peer hook file or receipt for operator review.
- `link workflow` installs or repairs the owned hook file and receipt only
  when this checkout's `successor` link is in place; `writing`-only operations
  touch no hooks or receipts. `unlink workflow` removes only the
  installer-owned Copilot hook file and receipt while leaving writing links
  and unrelated hook files intact.
- Preserve Increment 2's home resolution and guards: refuse an empty,
  space-padded, relative or unqualified Windows `COPILOT_HOME` before
  mutation; keep the shared-directory unlink refusal across detected engines
  sharing `~/.agents/skills`; keep the absolute-`COPILOT_HOME` provider
  warning rules (no shared-link warning for a separate absolute home, with
  explicit `~/.copilot` still noted as untested natively); and add an existing
  Copilot hook ownership receipt as an auto-detection signal matching the
  other hook-bearing engines.
- Document plugin-plus-linked hook overlap in
  [docs/installation.md](../../installation.md) and how to verify which source
  delivered a reminder without modifying either installation automatically.

### Orca handoff

- Reuse the existing [transfer protocol](../../../skills/successor/SKILL.md#transfer-ownership)
  and [coordinator transfer rules](../../../skills/successor/references/coordinator.md)
  without adding new transfer phases.
- Launch one fresh Copilot successor through Orca (`--agent copilot`) with a
  Copilot catalog model ID and catalog-valid `(model, effort)` under
  [launch settings](../../../workflow/ORCA.md#launch-settings), omitting
  `--effort` when `effort` is `null`.
- Verify fresh session identity, fresh counts, the frozen instruction-source
  digest in `confirmation.md`, yield before acceptance, committed retirement
  before task work, and visible `STARTING`, `RETIRED` and `CURRENT` titles on
  the actual Orca surface. For an owned coordinator Run, keep the same Run,
  bind with `run-use` after yield and recover pending deliveries under the
  consuming-check contract.

### Failure and recovery

- Preserve post-freeze transfer amendments (`amend-transfer` and `reconfirm`)
  and stalled-handoff recovery (`cancel-transfer`, `resume-cancelled` and
  `finish-transfer`) under [recovery](../../../skills/successor/references/recovery.md),
  including exact nonce, participant and operator-decision gates.
- Fail closed on corrupt state or counts, missing or contradictory session
  identity, unreadable or malformed logs, and abandoned `.lock` files without
  resetting counts or recreating state. A failed observation, hook call or
  installer step leaves the last committed state, capture and unrelated
  settings untouched.

### Retention and disclosure

- Keep chain state, counts, handoffs and immutable instruction captures at the
  existing chain root (owned Run `control/successor/`, ignored
  `.peer-skills-and-workflows/successions/<chain-id>/`, or
  `<machine base>/successions/<chain-id>/`), never in disposable scratch.
  Session pointers under `<machine base>/successions/sessions/` carry no
  continuation or instruction text.
- Retain only captured root `user.message` `data.content` and provenance;
  never copy whole `events.jsonl` files, `transformedContent`, system prompts,
  reasoning, tool output, credentials or unrelated transcripts into handoffs
  or records.
- Disclose in [successor mechanics](../../../skills/successor/references/mechanics.md)
  and [docs/installation.md](../../installation.md) that observation reads
  Copilot-owned logs read-only, that `transformedContent` additions are
  excluded, and the exact verified CLI version, routes and unverified
  surfaces.

## Acceptance and verification intent

Run the [repository verification suite](../../development.md#verify)
(`node tools/verify.mjs`) on the staged candidate. Representative acceptance
scenarios span deterministic offline tests and disposable macOS native
Copilot sessions; exact test names and proof receipts are finalized during
implementation.

| Boundary | Deterministic offline intent | Disposable macOS native intent |
| --- | --- | --- |
| Root identity and counting | Locate `$COPILOT_HOME/session-state/<id>/events.jsonl` via env, `--session` and marker; refuse invalid `COPILOT_HOME`, missing/contradictory identity, unknown schema version and non-root logs; count one turn per root `user.message` across multi-step `assistant.turn_start` loops and replay; count completed compactions once; degrade turns to unverified on unrecognized `delivery` while preserving established counts and compactions. | Multi-prompt root session with a tool loop, mid-turn steering (if supported), a subagent/custom agent, compaction and resume; confirm root-only counts, deduplication on replay and fresh counts for a successor. |
| Original instructions and changing logs | Capture `user.message` `data.content` in order excluding `transformedContent`, system, instruction, skill, tool and hook records; refuse partial final fragments, malformed JSON and changed/truncated prefixes without losing the last committed capture; surface non-text, truncated or rollback/branch records as indexed limitations requiring reconciliation. | Capture a prompt, a later correction and a compaction boundary in a real session; verify exact original text, excluded `transformedContent` additions and frozen digest continuity across transfer. |
| Hook decoding and reminders | Decode Copilot hook inputs (`sessionStart`, `userPromptSubmitted`, `agentStop`); stay quiet for unregistered, disabled, completed and subagent sessions; emit observe-recheck guidance when not due; request at most one due stop continuation guarded by `stop_hook_active`; verify `hook-config --engine copilot`. | Separate plugin (`hooks/copilot.json`) and linked (`$COPILOT_HOME/hooks/`) setups with auto-update disabled: quiet unregistered session, attributed model-visible reminder on registered prompt/resume, one due stop continuation and overlap check when both sources are active. |
| Plugin, installer and other engines | Validate active `hooks/copilot.json` in `plugin-payload.mjs` and `plugin-package.mjs` with drift mutations; verify linked installer ownership, receipt creation, pre-existing reuse, foreign/modified refusal, unrelated and Orca hook-file preservation, `unlink workflow` cleanup, `COPILOT_HOME` refusals and shared `~/.agents/skills` unlink guard; confirm Claude, Codex and Antigravity manifests, hooks and release checks stay unchanged. | Verify loaded Copilot hooks in native plugin and linked modes alongside an unrelated user/Orca hook file; verify `bind.mjs inspect` identity reflects the updated payload. |
| Orca handoff and recovery | Exercise yield, fresh identity, frozen digest confirmation, `amend-transfer`/`reconfirm`, unaccepted-transfer hold and stalled-transfer recovery controls for `copilot`. | Disposable ordinary Orca handoff launched with `--agent copilot` and catalog-valid `(model, effort)` (including `effort: null` when required): verify fresh session, original-text continuity, committed owner and visible `STARTING`, `RETIRED` and `CURRENT` titles. If coordinator transfer paths change, also verify same-Run continuity. |

**Proof boundaries and [AW-SK-EV4](../../qualities/skill-evidence.md#aw-sk-ev4).**
The [Increment 1 behavioral harness](../../../tests/skills/README.md) isolates
personal installs and disables hooks (`disableAllHooks: true`), so it cannot
establish native hook loading, reminder delivery or Orca handoff. Those
claims require disposable native Copilot sessions with auto-update disabled,
disposable `COPILOT_HOME` (and disposable `HOME` whenever marketplace clones
are touched), synthetic instructions and recorded CLI, Orca and Node versions
plus candidate tree identity. The controlled
[successor scenarios](../../../tests/skills/scenarios/successor.md) exercise
Claude and Codex; keep shared edits to `skills/successor/` behavior-preserving
for Claude, Codex and Antigravity, or collect `AW-SK-EV4` proof on every
engine whose effective skill behavior changes.

## Compatibility

- **Verified target:** GitHub Copilot CLI on macOS at the version tested
  during implementation (building on `1.0.117`), in both native Git-backed
  plugin and linked `$COPILOT_HOME/hooks/` modes.
- **Preserved baselines:** Claude Code, Codex and Antigravity succession,
  manifests, catalogs, hooks and archive release checks remain unchanged;
  `standingEngines` in `tests/skills/defaults.json` remains
  `["claude", "codex"]`. Updating `plugins/peer` alters the bytes of the next
  release archive: leave published pins and the versioned release process
  untouched, and expect Codex users to review hook trust again after the
  payload changes.
- **Unverified and excluded:** Native Linux and Windows Copilot succession,
  Copilot in VS Code and other IDEs, the Copilot coding agent on GitHub.com,
  the Copilot App and unobserved CLI schema versions.

## Uncertainties

### Start-blocking

None. Existing [operator decisions](00-copilot-support.md#operator-decisions)
settle the macOS-only opt-in baseline, Git-backed plugin layout and
`COPILOT_HOME` rules. The linked hook ownership model follows from Copilot's
one-file-per-owner `hooks/` directory and the existing installer contract.
Executing the
live native Copilot sessions below requires a separate operator execution,
session-budget and authentication release when implementation begins.

### Live proof needed before landing

1. **Compaction events:** the exact `events.jsonl` record (and identity) that
   marks a completed compaction versus a request or failure, and how it relates
   to `checkpoints/` or session metadata.
2. **Mid-turn steering and queued input:** the `user.message` `delivery`
   values or distinct record types Copilot emits when input arrives during a
   running turn.
3. **Subagent and custom-agent boundaries:** whether Copilot writes subagent
   activity into separate `session-state/<id>/` directories or inline in the
   root `events.jsonl`, what identifiers distinguish it, and how hook inputs
   identify subagent events.
4. **Session resume:** whether resumed sessions retain their `sessionId` and
   `events.jsonl` cleanly, whether `sessionStart` fires on resume and with
   what `source`, and whether `userPromptSubmitted` precedes prompt flush.
5. **Environment identity:** whether shell commands in a live Copilot session
   receive `COPILOT_AGENT_SESSION_ID`, or whether `--session` and marker
   location are the primary path.
6. **Hook output and plugin root:** the exact stdout JSON schema Copilot CLI
   honors to inject model-visible context on `sessionStart` /
   `userPromptSubmitted` and to continue once on `agentStop` (under native or
   Claude-compatible event names), whether `COPILOT_PLUGIN_ROOT` expands in
   `hooks/copilot.json`, and whether `$COPILOT_HOME/hooks/` requires extra
   trust or approval.
7. **Rewind, fork or branch markers:** whether Copilot writes records that
   rewind, branch or replace earlier turns in `events.jsonl`.

## Exit criteria

1. The `copilot` observer, instruction capture, hook handler, plugin
   `hooks/copilot.json`, linked installer support and regenerated
   `plugins/peer` payload work as one increment and pass
   `node tools/generate-plugin.mjs --check` and `node tools/verify.mjs`.
2. [Successor mechanics](../../../skills/successor/references/mechanics.md),
   [skills/successor/SKILL.md](../../../skills/successor/SKILL.md) and
   [docs/installation.md](../../installation.md) document the delivered
   Copilot setup, hook overlap checks, failure behavior, read-only log
   disclosure and verified limits.
3. Finalize **Acceptance and verification intent** into criteria mapped to
   named deterministic tests and retained macOS native proof receipts,
   completing every required proof before landing.
4. Assess the accumulated
   [whole-plan acceptance outcomes](00-copilot-support.md#whole-plan-acceptance)
   and cross-increment interactions, and update
   [00-copilot-support.md](00-copilot-support.md) and this document together
   in the landing commit before marking Plan 007 complete. No version bump or
   release publication belongs to this increment.

Proposed landing subject — `feat(copilot): support context succession`
