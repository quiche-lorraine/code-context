# Security policy

## Reporting a vulnerability

Please **do not open a public issue** for a security problem. Report it privately
through GitHub instead: **Security** tab → **Report a vulnerability**
(<https://github.com/quiche-lorraine/code-context/security/advisories/new>).

Include the `code-context` version, the PHP version, the command you ran
(`generate`, `serve`, `init`) and the smallest input that reproduces the issue.

We aim to acknowledge reports within 7 days.

## Scope

`code-context` reads the source of a target project and writes files into it
(`.code-context/`, and `.mcp.json`, `.claude/` or `.cursor/` with `init`). The
`serve` command exposes the generated index to an MCP client over stdio. Issues
of particular interest include:

- reading or writing files outside the target project or the configured output
  directory;
- code execution triggered by analysing an untrusted codebase (the analyser
  parses PHP; it must never run it);
- `init` overwriting user configuration it should leave untouched.

## Supported versions

Only the latest release receives security fixes.
