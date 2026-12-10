# Onboarding Antigravity CLI alongside Claude Code

Antigravity CLI (`agy`) can share the same three-repo identity model and secrets rail as Claude Code by mapping workspace rules, on-demand skills, and MCP servers into Antigravity's native discovery paths.

## Mapping Claude Code parity to Antigravity

| Surface | Claude Code path | Antigravity path | Notes |
|---|---|---|---|
| Workspace rules | `CLAUDE.md` | `GEMINI.md` or `AGENTS.md`, plus `.agents/rules/*.md` | Antigravity caps each rule file at 24,000 bytes and allocates a 20,000-token rules budget. |
| Skills | `~/.claude/skills/<name>/SKILL.md` | `.agents/skills/<name>/SKILL.md` or `~/.gemini/config/` | Skills use progressive disclosure so only name and description load upfront. |
| MCP servers | `~/.claude.json` (`claude mcp add`) | `~/.gemini/config/mcp_config.json` | Supports `command` + `args` + `env` (stdio) and `url` (Streamable HTTP). |
| Git and GitHub | `gh` CLI (macOS keyring) | `gh` CLI (outside terminal sandbox) | Networked `gh` and `git push` calls request sandbox bypass on first use. |
| Browser automation | Chrome / Playwright | `/browser` subagent via Chrome DevTools MCP | Requires Chrome remote debugging at `chrome://inspect/#remote-debugging`. |

## Rule budget and adapter pattern

Antigravity loads `GEMINI.md` and `AGENTS.md` automatically from the current working directory up to the repository root, whereas it does not auto-load `CLAUDE.md`. When a repository already keeps an authoritative `CLAUDE.md` near or above the 24,000-byte per-file limit, place a concise `GEMINI.md` alongside it that carries the core non-negotiables and points to `CLAUDE.md` for project-specific workflows instead of duplicating bulky text.

## Wiring shared MCP servers without committing secrets

Machine-local MCP endpoints belong in `~/.gemini/config/mcp_config.json` with `0600` permissions when any server includes a local environment secret. Streamable HTTP servers (such as a local `launchd` `workspace-mcp` instance on `http://127.0.0.1:8000/mcp` or hosted Supabase, PostHog, and Circumpolar endpoints) share one URL across both Claude Code and Antigravity without storing tokens in `mcp_config.json`.

Example `mcp_config.json` template (invented placeholder values for illustration):

```json
{
  "mcpServers": {
    "google_workspace_rh": {
      "url": "http://127.0.0.1:8000/mcp"
    },
    "supabase": {
      "url": "https://mcp.supabase.com/mcp?project_ref=example_ref&read_only=true&features=database,docs"
    },
    "stripe": {
      "command": "npx",
      "args": ["-y", "@stripe/mcp"],
      "env": {
        "STRIPE_SECRET_KEY": "<from local secrets rail, never committed>"
      }
    }
  }
}
```

## Verification checklist (three-bucket report)

After applying configuration on a machine, start a fresh `agy` session and verify by observable effect rather than exit code:

1. **Verified**: Rules appear in session context, `gh auth status` returns the expected account, and MCP tools from `~/.gemini/config/mcp_config.json` appear in the fresh session toolset.
2. **Installed but unverified**: Any OAuth-gated remote MCP server (such as Supabase or PostHog) whose browser consent flow has not been completed in Antigravity yet.
3. **Skipped**: Any server whose secret is absent from the local secrets rail, naming the missing key and tracking issue.
