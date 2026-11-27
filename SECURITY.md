# Security

This file describes the security-relevant behavior of `dsh-codex-subagent`.
It is a small local plugin: it spawns the `codex` CLI you already have, so its
trust model is "the operator trusts the local Codex installation and the tasks
they delegate to it".

## Supported versions

Security fixes land on the latest minor line. At the time of writing that is
`0.2.x`.

## Credentials

- The wrapper resolves a credential in this order: an existing
  `DEEPSEEK_API_KEY` in the environment, a copied `CODEX_HOME/auth.json` (a
  `codex login`), or the DeepSeek key in `~/.pi/agent/auth.json`.
- The key is exported to the child environment only. It is never printed, never
  written to the profile config, and the tests assert that error paths do not
  echo it.
- When `~/.codex/auth.json` exists it is copied into the private
  `CODEX_HOME` (`<sessionDir>/home`, directory mode `700`) and the copy is
  mode `600`. The user's `~/.codex` is never written to.
- `~/.pi/agent/auth.json` is read only to retrieve the DeepSeek key; it is never
  modified.

## Trust boundary

- `command`, `logDir`, `sessionDir`, `args`, `model`, and `thinking` are profile
  administrator configuration and are trusted. Only tool arguments (`prompt`,
  `cwd`, `label`, `session`) come from the model and are untrusted.
- The plugin's own logs, session state, and temporary brief are written by the
  host process outside the child sandbox. They are plugin bookkeeping, not
  writes caused by the child executing a command.

## Processes and sandbox

- One local `codex` process per delegation; the plugin itself makes no network
  requests (its only network-adjacent code is the Codex child it spawns).
- The effective child sandbox is `min(configured sandbox, parent session mode)`,
  where the parent mode comes from DSH's `sandboxPolicy.resolve({ session })`.
  The service is required: a missing service, a thrown `resolve`, an unknown
  mode, or a non-absolute/missing `workspaceRoot` fails the delegation before a
  child session or process is created.
- A `workspace-write` parent also restricts the child `cwd`: after `realpath`,
  it must equal or sit inside the parent's `workspaceRoot` or one of its
  `additionalWritableRoots` (symlinks are resolved before the check). A
  `read-only` or `danger-full-access` parent does not restrict the directory.
  These rules bound **write permission and writable directories only**; a
  `read-only` parent still lets the child read anything the host can read.
- `dangerouslyBypass: true` is only effective when the parent session is
  `danger-full-access`; otherwise it is ignored and a warning is logged. When
  effective, it adds `--dangerously-bypass-approvals-and-sandbox` and is
  documented as dangerous.
- Every child run, including a continuation, passes
  `-c approval_policy="never"`, so an `approval_policy` in the user's
  `~/.codex/config.toml` cannot make the child request escalation.
- A continuation stores the sandbox actually used and never widens it: the
  effective mode is the historical minimum of the configured mode, the current
  parent mode, and the recorded mode. `cwd` is revalidated against the current
  parent scope on every continuation and cannot be changed from the recorded
  thread directory.
- In `workspace-write`, the wrapper passes
  `-c sandbox_workspace_write.writable_roots=[]`, overriding any additional
  writable roots configured in `~/.codex/config.toml`. Codex's own sandbox still
  allows writes under `/tmp` and `$TMPDIR`; environment variables, bind mounts,
  and hard links are outside this plugin's protection.
- The Codex child inherits the environment of the DSH host process, exactly as
  `codex` would inherit its parent's environment when run from a terminal.
  If your environment carries credentials you do not want a delegated task to
  see, unset them before starting DSH or run DSH with a scrubbed environment.
  (The official Codex subagent scrubs credential-shaped variables instead; this
  plugin intentionally keeps the native environment so `config.toml` providers
  that read `*_API_KEY` variables keep working.)

## Filesystem

- The plugin's own writes stay under `$HOME/.dsh` (`codex-logs/`,
  `codex-sessions/`, `codex-delegations.log`). The delegated Codex process may
  also write in its validated working directory (which may itself sit inside an
  allowed additional writable root), or in Codex's temporary locations (`/tmp`,
  `$TMPDIR`) when its sandbox mode permits.
- The plugin's bookkeeping writes — logs, the `sessionDir`/private `CODEX_HOME`,
  and the temporary brief — are made by the plugin process and still happen when
  the parent session is `read-only`. They are not writes caused by the child
  executing a command, so the parent sandbox policy does not suppress them.
- `~/.codex`, `~/.pi`, and `~/.dsh/bin` are read-only to the plugin.
- Task briefs go to a temporary directory removed at the end of the run.
- Logs and the delegation record contain the task text, the answer, and command
  output; treat `$HOME/.dsh/codex-logs` as potentially sensitive and use
  `scripts/cleanup.mjs` to remove old files. Old Codex threads under
  `$HOME/.dsh/codex-sessions` are never deleted automatically.

## Supply chain

- No runtime dependencies: `package.json` has no `dependencies`, and every
  module is a `node:` built-in.
- No install or lifecycle scripts (`preinstall`, `install`, `postinstall`,
  `prepare` are absent), so installing the package does not execute code beyond
  unpacking it.
- CI runs syntax checks and the unit tests on Node 22 and 24; `node --test test/`
  never calls a model or the network. `test/real-codex.mjs` is opt-in, spends
  model calls, and cleans up its temporary directory.

## Reporting

Please report a vulnerability through the repository's **Security → Report a
vulnerability** (GitHub private security advisory) rather than a public issue.
Include the affected version and a minimal reproduction.
