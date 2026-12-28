# ralvarez-ai

Setup, guardrails and tooling for AI coding agents — the skills registry that feeds them, per-agent configurations, and the shared tooling that keeps sessions predictable and token spend in check.

## Skills registry

- **[ralvaskills](https://github.com/ralvarez-ai/ralvaskills)** — the `rsk` CLI and the published skill catalogue: install, pin and sync AI skills into projects, with an MCP server for agents. Serves the catalogue at `skills.ralva.dev` and is the single source of truth for skills across Claude Code, OpenCode and Antigravity.

## Agent setups

- **[claude](https://github.com/ralvarez-ai/claude)** — notes, measurements and tooling for Claude Code: cost, context, configuration and the guardrails that keep sessions predictable.
- **[opencode](https://github.com/ralvarez-ai/opencode)** — setup and token tooling for OpenCode: RTK, CodeGraph and context-mode, a subagent report rule and an idempotent task install.
- **[antigravity](https://github.com/ralvarez-ai/antigravity)** — setup, guardrails and token tooling for Google Antigravity. Sibling of `claude` and `opencode`.

## Shared tooling

- **[rtk](https://github.com/ralvarez-ai/rtk)** — shared RTK setup for coding agents: pinned binary, global config, `rtk:posthook` pipeline and trusted custom TOML filters consumed by every agent setup above.

Private companions: `qwen4-colab` (self-hosted inference for the agents) and `remote-claude-code` (dedicated routing for agent API traffic).