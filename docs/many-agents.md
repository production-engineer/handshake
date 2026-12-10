# Many agents, one setup

Keep one primary agent as home, where your rules, skills, hooks, and memory live, and reach other agents and models from it in four steps of rising cost: a launcher, shared rules, a consult, and a shared interface. Move to the next step only when the one before falls short. Findings are as of 2026-12-10; agent tooling changes monthly, so recheck dated claims before relying on them.

## Why not switch to one agent that runs every model

A multi-model agent puts every model behind one prompt, but it reads none of the configuration your primary agent has built up. Your guardrails (permission rules, a hook that asks before writes to a production app) would have to be rebuilt in its format and kept in sync by hand. The guardrails are the expensive part, so they stay where they already work.

## Step 1: a launcher

One command lists the agents, marks which are installed, and starts the pick in the current folder. It costs nothing to maintain and makes trying another agent a single keystroke.

- A missing agent prints where to get it and is never installed automatically. Each new agent goes through the new-dependency checklist first, because it runs with your full user permissions.
- The setup repo carries the launcher, so every machine gets it from bootstrap.

## Step 2: shared rules

Each agent reads its own rules file. Claude Code reads `CLAUDE.md`; Antigravity CLI and Gemini CLI read `GEMINI.md` or `AGENTS.md` and do not read `CLAUDE.md`. Keep one source of truth and give the other agents a short file that carries the non-negotiables and points to it. [antigravity-onboarding.md](antigravity-onboarding.md) maps rules, skills, and MCP servers between the two.

## Step 3: consult another model from home

The primary agent sends a question to another model through a model gateway and shows both answers side by side. You stay in one window and every guardrail stays in force. Two things to settle before the first call:

- **Who pays.** A gateway bills the account it belongs to. If that account belongs to one company and the question is another company's, record which account the work bills to.
- **What leaves the machine.** The consulted model's provider sees the whole prompt, so the same data rules apply as to any outside service.

## Step 4: a shared interface, only after testing

Hubs that drive many agents from one window exist, most of them built on the Agent Client Protocol (ACP). A hub runs the agents for you, and whether your configuration survives depends on how it starts each one. Before trusting a hub, start a fresh session in it and check by observable effect:

1. A hook that asks for confirmation actually surfaces as a prompt.
2. A user skill loads and runs.
3. A user-level MCP server's tools reach the model.
4. An `@` import inside the rules file is expanded.

As of 2026-12-10 the Claude Code ACP adapter loads user, project, and local settings, but has open gaps: an unpinned install can fall back to a bundled binary that silently drops user settings, `@` imports and symlinked rules files are not loaded, plugin MCP tools do not reach the model, and terminal-only features (status line, keybindings, voice) are gone.

## Try a hub under its own user

A hub runs as you, so it can read every file you can and starts your agents with every tool they have, production write access included. A prompt-injected agent inside it inherits all of that. Run a trial under a separate operating-system user that holds no keys and no production tools, with copies of the rules, skills, and hooks under test and harmless stand-ins for anything that writes to production. Deleting the user undoes the trial.

Before installing a hub, also check:

- **Install path.** Prefer the signed, notarized app over a package-manager install that runs install scripts.
- **Maintainers and release pace.** Daily auto-updates from a single maintainer mean an account takeover reaches you within a day. Pin a version and update by hand during the trial.
- **Local network exposure.** A background server with no password on a local port can be driven by any process on the machine. Set the password before first use.

## Voice

Dictation (speak, and the prompt is typed for you) is not the same as live conversation (speak, and hear the answer). As of 2026-12-10, Claude Code offers dictation only; Hermes Agent and Antigravity CLI offer live conversation. Getting live voice to drive the primary agent with its guardrails intact is tracked in issue #18.
