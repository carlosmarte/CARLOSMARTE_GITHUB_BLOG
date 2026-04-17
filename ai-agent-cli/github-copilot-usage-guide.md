# GitHub Copilot CLI Usage Guide

GitHub Copilot recently underwent a major architecture shift: the older GitHub CLI extension (`gh copilot`) was deprecated in late 2025 in favor of a standalone, agentic **GitHub Copilot CLI**. Rather than just suggesting shell commands, the new CLI acts as a full terminal-based AI agent capable of reading your local workspace, running tests, and writing code.

This guide covers getting started with the modern Copilot CLI, the full command-line argument surface, security and permission models, extensibility via MCP/ACP, and the configuration directory architecture.

---

## Part 1: Getting Started

### 1. Installation & Authentication

Because it is a standalone tool, the easiest way to install it across platforms is via npm (though Homebrew and WinGet are also supported):

```bash
# Install the CLI globally
npm install -g @github/copilot

# Authenticate with your GitHub account
copilot login
```

For GitHub Enterprise Server deployments, `copilot login` accepts a `--host HOST` argument to authenticate against custom endpoints rather than the default `https://github.com`.

### 2. Launching the CLI

You can jump straight into the interactive conversational interface by simply running:

```bash
copilot
```

> **Note:** The first time you ask it to interact with your code, it will prompt you to grant it read/write access to your current working directory.

### 3. Core Slash Commands (Inside the CLI)

Once inside the interactive `copilot` prompt, you control the context and behavior of the agent using slash commands. These provide deterministic actions without needing to rely on natural language.

| Command | Function |
| ------- | -------- |
| `/help` | Displays all available commands and their descriptions. |
| `/cwd` or `/cd` | Confirms or changes the current working directory Copilot is scoped to. |
| `/add-dir PATH` | Grants Copilot access to scan specific directories (vital for navigating large codebases without exposing sensitive files). |
| `/clear` or `/new` | Wipes the current session's conversation history. Use this frequently to prevent "context bleed" when switching between tasks. |
| `/model` | Allows you to switch the underlying AI model on the fly. |
| `/session` | Displays usage metrics about your current CLI session. |
| `/agent` | Selects a custom Copilot agent (if you have specialized `.agent.md` configurations set up for your team). |
| `/context` | Visualizes the current token window — shows token usage and which local files/parameters are loaded into LLM memory. |
| `/compact` | Summarizes conversation history to reduce token consumption during prolonged sessions. |
| `/rename` | Alters the internal metadata identifier of the current session. |
| `/exit` or `/quit` | Safely ends the session. |

### 4. Context & `@` References

You don't need to copy and paste code into the terminal. You can point Copilot directly at your files using `@` references.

**Examples:**

- **Code Review:** `Review @src/server.js for potential security vulnerabilities and suggest improvements.`
- **Debugging:** `Why is the database connection failing in @config/db.config.js?`
- **Test Generation:** `Generate unit tests for all the utility functions in @utils/`

### 5. Agentic Workflows & Delegation

Because the new CLI is agentic, you can ask it to perform multi-step tasks. It can read the necessary files, propose a plan, and execute it.

If you are working on a well-defined issue, you can use the `/delegate` command to push the work to the Copilot Cloud agent:

```
/delegate Fix issue #42 by updating the validation logic in the user schema.
```

This preserves your current session context, creates a new branch, opens a draft Pull Request, and makes the requested changes in the background while you continue working in the terminal.

Other advanced session commands include:

- `/fleet` — provisions multiple autonomous subagents in the background to execute independent segments of a complex task concurrently.
- `/research TOPIC` — bypasses standard local coding tools and uses web fetching + GitHub search to conduct multi-source investigative research.
- `/lsp` — manages Language Server Protocol servers feeding semantic code analysis into Copilot.
- `/ide` — bridges the active CLI session with a local IDE.
- `/remote` — activates session persistence in the cloud for remote control from GitHub.com or GitHub Mobile.
- `/experimental [on|off|show]` — toggles bleeding-edge feature flags.

**Plan Mode:** Activated via `Shift+Tab`, this forces the LLM to halt immediate execution and generate a deterministic, multi-step implementation plan, questioning the developer to resolve ambiguities before committing to code changes.

### 6. Standard Terminal Commands

If you need to manage the CLI tool itself from your standard shell prompt (outside of the interactive mode), you can use these base commands:

| Command | Function |
| ------- | -------- |
| `copilot init` | Initializes Copilot custom instructions for the current repository. |
| `copilot update` | Downloads and installs the latest version of the CLI. |
| `copilot version` | Outputs semantic versioning data and checks parity with the upstream release. |
| `copilot logout` | Purges locally stored credentials. |
| `copilot help [topic]` | Exposes internal documentation. Supported topics: `config`, `commands`, `environment`, `logging`, `permissions`, `providers`. |
| `copilot mcp` | Manages Model Context Protocol (MCP) server configurations to connect Copilot to external services like databases or internal documentation APIs. |
| `copilot plugin` | Entry point for the internal package manager (install/remove/update plugins). |

---

## Part 2: The Legacy `gh copilot` Extension (Deprecated)

For context, the legacy `gh copilot` extension operated strictly as an advisory layer within the standard GitHub CLI. It provided suggestions and explanations but lacked agency to autonomously execute commands or interact with the filesystem.

### Suggest and Explain Directives

| Command | Functionality |
| ------- | ------------- |
| `gh copilot suggest` | Translates natural language into executable terminal commands. Requires manual execution by the developer. |
| `gh copilot explain` | Converts a raw terminal command into a natural language breakdown. |

The `suggest` directive accepted a `-t` / `--target` flag to constrain the output domain:

- `-t shell` — restricts suggestions to standard POSIX/PowerShell commands.
- `-t git` — restricts output to Git version control commands (useful for rebasing, reflog operations).
- `-t gh` — focuses suggestions on GitHub CLI operations (PRs, secrets, Actions).

For debugging, prefixing with `GH_DEBUG=api` would expose raw HTTP request payloads and LLM JSON responses.

> **Migration note:** The `gh copilot` extension was deprecated in late 2025. All new workflows should use the standalone `copilot` CLI.

---

## Part 3: Programmatic / Headless Execution

The standalone CLI was engineered for deep CI/CD integration. In headless mode it ingests a prompt, executes autonomously, emits deterministic output, and terminates.

| Flag | Mechanism |
| ---- | --------- |
| `-p PROMPT` / `--prompt=PROMPT` | Foundational argument for programmatic execution. Bypasses the interactive interface. |
| `-s` / `--silent` | Suppresses UI decorations and progress rendering — stdout emits only the final response, safe for Unix pipes. |
| `--no-ask-user` | Disables the clarification interruption loop. Forces the agent to resolve ambiguities from available context or fail safely. |
| `--agent=AGENT` | Routes execution to a pre-configured custom agent with constrained tools and domain knowledge. |
| `--model=MODEL` | Pins execution to a specific LLM (e.g., `--model=gpt-5.3-codex`) for reproducible reasoning paths. |
| `--share=PATH` | Serializes the session state into a Markdown document (defaults to `./copilot-session-<ID>.md`). |
| `--share-gist` | Encrypts and pushes the session transcript to GitHub as a secret Gist upon completion. |
| `--secret-env-vars=VAR` | Redacts values of specified environment variables from all output streams, error logs, and transcripts. Applies to `GITHUB_TOKEN` and `COPILOT_GITHUB_TOKEN` by default. |

---

## Part 4: Security Model & Granular Permissions

The standalone CLI provides a granular Access Control List (ACL) via command-line arguments to sandbox agent capabilities.

### Global Overrides (Use With Extreme Caution)

These should be confined to ephemeral, isolated sandbox containers:

- `--allow-all` (alias: `--yolo`) — synchronously deactivates all safety mechanisms.
- `--allow-all-paths` — disables filesystem boundary verification.
- `--allow-all-tools` — authorizes execution of any internal capability or MCP tool without prompts.
- `--allow-all-urls` — disables the network filter layer, permitting any outbound HTTP connection.

### Granular Filters

Permissions are evaluated using the pattern `Kind(argument)`.

| Argument | Syntax & Capability |
| -------- | ------------------- |
| `--allow-tool=TOOL` | Explicit authorization for a specific tool. Supports comma-separated lists. |
| `--allow-url=URL` | Whitelists domains/endpoints. Supports wildcards (`url(https://*.github.com)`) and localhost (`url(http://localhost:3000)`). |
| `--deny-tool=TOOL` | Blacklists a tool. Has highest precedence — overrides `--allow-all`. |
| `--add-dir=DIRECTORY` | Injects a directory into the allowed-paths matrix. |

### Capability Kinds

| Kind | Scope |
| ---- | ----- |
| `shell` | OS command execution. Example: `shell(git:*)` permits all Git ops; `shell(npm test)` locks to that exact command. |
| `write` | Filesystem modification. Example: `write(.github/copilot-instructions.md)` restricts writes to that single file. |
| `read` | Filesystem ingestion. Prevents scanning of sensitive directories. |
| `memory` | Whether the agent can commit inferred facts to its cross-session memory bank. |
| `MCP-SERVER` | Access to external MCP capabilities. Example: `github(create_issue)` permits issue creation only, blocking destructive operations. |

**Precedence:** Explicit blocks are evaluated *before* explicit allowances. This ensures automated workflows remain deterministic against prompt injection attacks.

---

## Part 5: Environment Variables

In enterprise environments, global behavior is orchestrated via system-level environment variables.

| Variable | Impact |
| -------- | ------ |
| `COPILOT_ALLOW_ALL` | When `true`, equivalent to `--allow-all`. |
| `COPILOT_MODEL` | Default LLM string for the runtime. |
| `COPILOT_HOME` | Overrides the default `~/.copilot` directory path. |
| `COPILOT_CACHE_HOME` | Overrides the OS-level cache directory. |
| `COPILOT_GITHUB_TOKEN` | Primary authentication token (highest precedence). |
| `GH_TOKEN` / `GITHUB_TOKEN` | Secondary/tertiary authentication fallbacks. |

### Telemetry & OpenTelemetry

- `OTEL_SERVICE_NAME` — routes CLI execution metrics into OpenTelemetry-compatible backends.
- `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true` — captures full semantic content of prompts and LLM responses (critical for compliance and auditing).

### Feature Flags

`COPILOT_CLI_ENABLED_FEATURE_FLAGS` is a comma-separated gate for experimental capabilities:

- `BACKGROUND_SESSIONS` — permits agents to persist async operations detached from the terminal.
- `MULTI_TURN_AGENTS` — enhances memory management across phases of long-running tasks.
- `COMPUTER_USE`, `PERSISTED_PERMISSIONS`, `SESSION_STORE` — expand agent control over local system interfaces and cross-restart state caching.

---

## Part 6: LLM Selection Precedence

The CLI uses a deterministic five-tier hierarchy (highest → lowest priority) to resolve which model handles the current execution:

1. **Custom Agent Definition** — model in the agent's YAML frontmatter wins.
2. **Command-Line Option** — `--model` flag.
3. **Environment Variable** — `COPILOT_MODEL`.
4. **Configuration File** — `model` key in `~/.copilot/config.json`.
5. **CLI Default** — hardcoded fallback tied to the installed binary version.

---

## Part 7: Configuration Directory Architecture

The CLI stores persistent state in `~/.copilot` (or `$HOME/.copilot`).

### `config.json` (JSONC format)

| Key | Type | Description |
| --- | ---- | ----------- |
| `model` / `chatModel` | `string` | Core LLM identifier. |
| `effortLevel` | `string` | Inference compute ceiling: `low`, `medium`, `high`, `xhigh`. Impacts token budget for chain-of-thought. |
| `provider` | `string` | Upstream API provider. Defaults to `"copilot"`. |
| `allowSuggestedTools` | `boolean` | Whether to execute internally suggested tools without prompting. Default `false`. |
| `autoUpdate` | `boolean` | Background update polling. Default `true`. |
| `stream` | `boolean` | Toggles chunked transfer of LLM responses. Default `true`. |
| `respectGitignore` | `boolean` | Forces filesystem traversal to respect `.gitignore`. Default `true`. |
| `includeCoAuthoredBy` | `boolean` | Appends `Co-authored-by` trailer to agent-generated commits. Default `true`. |
| `logLevel` | `string` | Telemetry verbosity: `none`, `error`, `warning`, `info`, `debug`, `all`, `default`. |
| `disableAllHooks` | `boolean` | Global kill-switch for all hooks. Default `false`. |

### Other Files & Directories

- `mcp-config.json` — registry of local and remote MCP servers.
- `permissions-config.json` — auto-generated ledger of tool/directory authorization decisions per project root.
- `agents/` and `skills/` — user-level `.agent.md` and `SKILL.md` definitions. Repo-level definitions in `.github/agents/` shadow these on conflict.
- `session-state/` — temporal context (including `events.jsonl`), checkpoints, and workspace deltas. Powers `--resume` and `--continue`.
- `session-store.db` — SQLite database for high-speed cross-session semantic indexing.
- `installed-plugins/` — local payload cache for plugins fetched from marketplaces.

---

## Part 8: Extensibility — ACP, MCP, and Plugins

### Agent Client Protocol (ACP)

ACP enables low-latency bidirectional communication between external clients (IDEs, orchestrators, custom dashboards) and the Copilot agent.

| Flag | Purpose |
| ---- | ------- |
| `--acp` | Initializes the ACP server listener. |
| `--stdio` | Communication over stdin/stdout using NDJSON. Default mode — optimal for IDE integrations that spawn the CLI as a sub-process. |
| `--port` | Binds the ACP server to a TCP port (e.g., `copilot --acp --port 3000`). Essential for distributed cloud architectures running Copilot as a microservice. |

ACP integration uses persistent NDJSON streams, `requestPermission` endpoints for tool access, and `agent_message_chunk` updates within `sessionUpdate` loop handlers.

### Model Context Protocol (MCP)

Where ACP governs how clients talk to Copilot, MCP governs how Copilot talks to external tools and data sources — JIRA, Google Calendar, internal databases, etc. The CLI ingests each MCP server's JSON tool schemas at startup, enabling the LLM to autonomously decide when to invoke external calls during reasoning.

### Plugin Package Management

Plugins bundle skills, agents, hooks, and MCP references into a single distributable unit.

| Command | Mechanism |
| ------- | --------- |
| `copilot plugin install SPECIFICATION` | Fetches and unpacks a plugin. Specification supports marketplace items (`plugin@marketplace`), GitHub repos (`OWNER/REPO`), subdirectories (`OWNER/REPO:PATH/TO/PLUGIN`), Git URLs, or local paths. |
| `copilot plugin uninstall NAME` | Removes the plugin while preserving `config.json` consistency. |
| `copilot plugin list` | Lists installed plugins. |
| `copilot plugin update NAME` | Polls upstream for the newest delta. |
| `copilot plugin marketplace add SPECIFICATION` | Registers a remote or local marketplace. |
| `copilot plugin marketplace list` | Lists registered marketplaces. |
| `copilot plugin marketplace browse NAME` | Inspects plugins within a specific marketplace. |

### `plugin.json` Manifest

Plugins are defined by a root-level `plugin.json`:

- **Required:** `name` (kebab-case, max 64 chars).
- **Metadata:** `description`, `author`, `version`, `repository`, `license`, `keywords`.
- **Component overrides:** `agents`, `skills`, `hooks`, `mcpServers`, `lspServers` — each lets the plugin override default directory conventions, telling the agent exactly where to locate assets.

---

## Summary

The modern GitHub Copilot CLI is a full agentic partner — not a suggestion box. Its strength comes from three layers working together:

1. **Interactive session control** — slash commands for deterministic state management.
2. **Programmatic execution** — headless automation with strict output sanitization and permission sandboxing for CI/CD.
3. **Open protocol extensibility** — ACP for inbound client control, MCP for outbound tool access, and plugins for packaging it all up.

Start with `copilot login` and `copilot init` in a repo, lean on `@` references instead of pasting code, use `/clear` liberally to avoid context bleed, and reach for `--allow-tool` / `--deny-tool` before ever considering `--allow-all`.
