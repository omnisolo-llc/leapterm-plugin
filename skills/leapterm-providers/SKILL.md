---
name: leapterm-providers
description: Use when an LeapTerm browser, language, desktop, SSH or plugin provider is unavailable or needs explicit session recovery.
---

# Recover a provider, not an uncertain invocation

Read `provider_catalog` for installed tool schemas and the providers health list.
A configured provider is not necessarily healthy. An optional startup failure
must not be confused with a missing project or failed file access. The owner
installs providers and controls executable, arguments, environment and grants;
never choose an arbitrary executable through a model argument.

Provider calls require separate host:tools consent. A project working directory
is not an operating-system sandbox: trusted host providers can access the host
as the agent's user. Do not infer a security boundary from an allowlist or skill.

After a provider timeout, use `read_operation` on the original operation. Keep an
unknown outcome unknown. Do not repeat the call using another request ID. Before
restarting, explain that previous browser/provider session handles will be
invalidated and ensure restarting is within the user's authorization.

Use `restart_provider` with the exact project, provider ID, current generation
from the health list, and a request ID for this separate recovery operation.
Reconcile the same restart request after an uncertain response. A stale generation
requires fresh inspection; never guess it or bypass the guard. A failed restart
can leave the provider unavailable and does not authorize an effect replay.

After successful restart, inspect `runtime_status` until the required capability
is advertised, and re-read `provider_catalog` for current schemas. Start new
provider sessions rather than reusing old handles. A fresh authorized operation
may now run. The earlier failed invocation is not automatically repeated.
