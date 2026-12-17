---
name: leapterm-jobs
description: Use when running, observing or cancelling LeapTerm sandboxed jobs and persistent shell commands, especially after a timeout or disconnection.
---

# Execute and observe real jobs

Confirm the project, configured programs, sandbox and network policy before a
launch. Prefer structured argv with `run_process`; use `run_shell` when shell
syntax is needed. Do not bypass an unavailable sandbox or silently choose a
local execution target. Respect the user's authorization for destructive work.

A launch returns a durable job ID, not successful execution. Use `observe_jobs`,
`job_tail` and `wait_for_job_terminal` to inspect actual state, exit code and
output. Follow stdout/stderr offsets until truncation clears. A process stopped
by output_limit, timeout, revocation or interruption did not pass a test suite.
If a tool returns a pending operation, resolve it with `read_operation` first.

To cancel, call `stop_job` for the intended job and observe its terminal state.
"Cancellation requested" is not "terminated". Keep the same request ID when
reconciling an uncertain cancellation, and do not send arbitrary OS PIDs.
Cancellation is independently serviceable from waits, but network outage is not
an instant-stop guarantee. Revocation and finite execution leases still apply.

`open_session_shell` and `session_shell_exec` preserve shell variables, functions
and directory between completed commands. `session_shell_status` reports when
the shell is idle. Close it with `close_session_shell` when finished and verify
closure. The local project shell is not an interactive stdin/PTY API: do not
launch a REPL and claim you can feed it with another shell command while busy.
Cancelling a persistent shell command closes that shell. SSH-bound sessions
retain their explicit remote binding and never fall back to local execution.

For runtime_busy or runtime_reloading with execution_state=not_started, report
that this intent was not executed. Only after resolving that original outcome
may a new request represent a separately authorized retry. Unknown effects are
never retried under new identities.
