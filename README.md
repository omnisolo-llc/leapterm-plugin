# LeapTerm MCP Plugin

Connect AI coding assistants and agent runtimes to explicitly authorized projects on your enrolled LeapTerm devices through `https://api.leapterm.com/v1/mcp`.

This public repository contains only endpoint metadata, brand assets, marketplace manifests, and workflow skills—no credentials, tokens, or bundled binaries. Authentication uses standard OAuth 2.0 with PKCE and Dynamic Client Registration through LeapTerm.

## Prerequisites

1. A LeapTerm account with an enrolled `leap-agent` running `project-runtime` on your target machine.
2. Explicitly authorized project roots and local permissions configured by the device owner.
3. Complete OAuth sign-in and project consent when prompted by your MCP client.

## Installation

### Claude Code

Add this repository as a marketplace and install the plugin:

```bash
claude plugin marketplace add omnisolo-llc/leapterm-plugin
claude plugin install leapterm@leapterm
```

Or load a local clone directly:

```bash
claude --plugin-dir ./leapterm-plugin
```

### Codex CLI

Add this repository as a plugin marketplace or configure the remote Streamable HTTP MCP server:

```toml
[mcp_servers.leapterm]
url = "https://api.leapterm.com/v1/mcp"
```

### Compatible Agent Plugin CLIs

Install directly from this GitHub repository URL:

```bash
https://github.com/omnisolo-llc/leapterm-plugin
```

### Generic Streamable HTTP MCP Clients

Point any OAuth-capable Streamable HTTP MCP client to:

- **Endpoint:** `https://api.leapterm.com/v1/mcp`
- **OAuth discovery:** `/.well-known/oauth-protected-resource/v1/mcp` and `/.well-known/oauth-authorization-server`

## Included Workflow Skills

- `leapterm-diagnose`
- `leapterm-files`
- `leapterm-jobs`
- `leapterm-providers`
- `leapterm-target`

## Security & Revocation

- Never paste passwords, passkeys, MFA codes, or session tokens into chat.
- Access is scoped to the exact devices, projects, and permissions granted during OAuth consent.
- Revoke assistant connections or devices at any time from your LeapTerm account settings.

## Links

- Website: https://leapterm.com
- Documentation & Support: https://docs.leapterm.com/
- Privacy Policy: https://leapterm.com/privacy/
