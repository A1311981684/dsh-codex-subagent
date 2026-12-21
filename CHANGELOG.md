# Changelog

All notable changes to this project are documented here. The format follows a
simple version-per-release list; this project is pre-1.0 and versioned by
capability, not by compatibility guarantees.

## 0.2.2

- Restore child-session projection on DSH 0.3.0. DSH 0.3 moved session
  construction from `sessions.prepare(id, ...)` plus
  `sessionPersistence.create` to `ctx.sessionData.create`,
  `sessions.prepare(data, { mode: 'create' })`, `data.flush()`, then
  `enter`/`announce`. The plugin now uses that path when the `sessionData`
  service exists and keeps the legacy path for DSH 0.2.x.
- `inject` is now `['tools', 'sessions']`. `sessionData` and the legacy
  `sessionPersistence` service are read through `serviceOf`, so the plugin can
  load and project on DSH 0.3 even without the legacy service.
- Tests: 89 `node --test` cases, including new-path projection, resume, legacy
  fallback, and cleanup after a failed publication.

## 0.2.1

- Fix a Cordis service-injection regression that made 0.2.0 unusable in a real
  DSH host. `serviceOf` now reads a service through `ctx.get(key)` first and
  only falls back to a guarded `ctx[key]` property read. 0.2.0 touched
  `sandboxPolicy` off the context before `ctx.get`, and Cordis throws when an
  un-injected service property is read (`cannot get property "sandboxPolicy"
  without inject`), so every delegation failed before it started. The `inject`
  list is unchanged, and a missing `sandboxPolicy` still fails closed.

## 0.2.0

**Breaking:** the `codex` tool now keeps every child run inside the parent
session's sandbox scope.

- `cwd` is no longer free-form: with a `workspace-write` parent it must resolve
  (after `realpath`) inside the parent session's workspace root or one of its
  additional writable roots. `read-only` and `danger-full-access` parents do not
  restrict the directory. The physical path is used for validation and
  execution.
- The child sandbox is `min(configured sandbox, parent session mode)`; the
  parent's `sandboxPolicy` service is required and a missing/invalid policy
  fails the delegation before any child session or process exists.
- `dangerouslyBypass` is only effective when the parent session is
  `danger-full-access`; otherwise it is ignored with a warning.
- Every child run, including a continuation, pins
  `-c approval_policy="never"`, overriding a user config that would otherwise
  let Codex request escalation.
- Continuations revalidate the recorded `cwd`, reject a different parent session
  or a different caller-supplied `cwd`, and keep the historical minimum sandbox
  recorded for that child.
- In `workspace-write`, the wrapper passes
  `-c sandbox_workspace_write.writable_roots=[]` to override extra writable roots
  from `~/.codex/config.toml`.
- `config.args` rejects every entry starting with `-` at mount time, because
  options are appended last and could override the validated cwd or sandbox.
- `model` and `thinking` reject values starting with `-` or containing NUL/line
  breaks at mount time, so they cannot be parsed as extra options or split the
  wrapper argv.
- `bin/codex-dev` accepts repeatable `--config key=value` and forwards each as
  `-c key=value` for both a new thread and `exec resume`.

## 0.1.0

First version.

- New DSH bundle `dsh-codex-subagent`: it registers its own `codex` tool and
  turns the local `codex-dev` wrapper into an out-of-process subagent.
- A private `CODEX_HOME` per run (`<sessionDir>/home`, mode 700), seeded with a
  copy of the user's `config.toml` and `auth.json`, so `~/.codex` is never
  written to.
- Codex's `--json` NDJSON event stream is projected into a real DSH child
  session: a `subagent/descriptor` v3 and a parent `subagent/catalog` row, one
  step per Codex turn, `assistant/message` blocks for replies, reasoning and
  command calls, `tool/call` + `tool/result` for every `command_execution`, and
  a `turn/end` with the run's real end state.
- Delegations can be continued: the returned `session` id maps to the Codex
  `thread_id` from `thread.started`, and a later call resumes the same child
  session and the same Codex thread (`codex exec resume`).
- `logMode: "summary"` (default) writes a few-KB log per run; `logMode: "full"`
  lets the wrapper tee the raw event stream.
- `labelPrefix` (default `'codex · '`): every newly projected child session's label
  is prefixed so Codex rows stand out from Pi/Claude Code rows in DSH's subagent
  panel. Set it to `''` to disable the prefix. Existing catalog rows keep their old
  labels, and a continuation keeps the label it was opened with.
- One line per run is appended to the delegation record
  (`$HOME/.dsh/codex-delegations.log`).
- `scripts/cleanup.mjs` prunes old logs by age (`--dry-run` supported) and can
  list — never delete — old Codex thread candidates (`--sessions`).
- Tests: 64 `node --test` cases covering the wrapper, the tool/projection, and
  the cleanup script, plus the opt-in `test/real-codex.mjs` end-to-end check
  that runs the real Codex CLI twice (create + resume).
