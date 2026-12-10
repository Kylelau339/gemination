# Security Policy

## Supported versions

Only the latest release on `main` is supported with security fixes. Please
reproduce issues against the newest code before reporting.

## Reporting a vulnerability

**Do not open a public GitHub issue for security vulnerabilities.**

Instead, use GitHub's private vulnerability reporting:

1. Go to the repository's **Security** tab.
2. Choose **Report a vulnerability** and fill in the advisory form.

Please include:

- Affected component (e.g. OAuth flow, path jail, tunnel handling, browser
  profile isolation) and version/commit.
- Reproduction steps and expected vs. actual behavior.
- Impact assessment, if you have one.

We will acknowledge receipt, investigate, and coordinate a fix and disclosure
timeline with you. Please do not test against systems you do not own, and do
not access other users' data.

## Scope notes

Gemination runs locally and mediates between Gemini Web / MCP clients and an
authorized workspace. Reports are especially valuable for:

- Path-jail or symlink escapes outside approved workspace roots.
- OAuth 2.1 flow issues (state, PKCE, redirect handling, token storage).
- Secret Shield bypasses that leak credentials in tool output or audit logs.
- Dedicated browser-profile isolation problems (ownership, permissions, or
  location checks).
- Tunnel / proxy header handling that could weaken the loopback Studio
  boundary.

The command guardrails (`checkCommandSafety`) are an accidental-damage
guardrail, not an OS container sandbox; please use `--read-only` /
`--no-shell` on untrusted repositories, as documented in
[docs/architecture.md](docs/architecture.md).
