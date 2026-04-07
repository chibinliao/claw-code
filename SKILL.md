# Claw Code — Claude Code Multi-Agent Development Skill

> This file is a skill reference for Claude Code agents developing on the claw-code repository. It covers architecture, crate structure, development workflows, testing, coordination patterns, and multi-agent task decomposition.

---

## Quick Reference

| Item | Value |
|------|-------|
| **Language** | Rust (primary), Python (parity workspace) |
| **Binary name** | `claw` |
| **Workspace root** | `rust/` |
| **Entry crate** | `rusty-claude-cli` |
| **Workspace resolver** | Cargo resolver v2 |
| **Edition** | 2021 |
| **License** | MIT |
| **Unsafe** | Forbidden (workspace-level lint) |
| **Clippy** | Pedantic + all warnings enabled |

---

## 1. Repository Map

```
.                              # Project root
├── CLAUDE.md                  # AI assistant guidance (read first)
├── USAGE.md                   # Canonical CLI usage guide
├── ROADMAP.md                 # 5-phase clawability roadmap
├── PARITY.md                  # Parity status vs upstream TS
├── PHILOSOPHY.md              # Project philosophy
├── .claude.json               # Claude Code config: {"permissions":{"defaultMode":"dontAsk"}}
├── src/                       # Python parity workspace (not the active runtime)
├── tests/                     # Python tests
├── rust/                      # *** ACTIVE RUST WORKSPACE ***
│   ├── Cargo.toml             # Workspace manifest
│   ├── Cargo.lock
│   ├── crates/
│   │   ├── telemetry/         # Identity, headers, event sinks
│   │   ├── plugins/           # Plugin discovery, hooks, registry
│   │   ├── runtime/           # Core engine (session, permissions, MCP, tools, policy)
│   │   ├── api/               # Provider clients (Anthropic, OpenAI-compat), SSE, types
│   │   ├── tools/             # Tool registry, specs, execution dispatcher
│   │   ├── commands/          # Slash-command system
│   │   ├── compat-harness/    # TS parity extraction
│   │   ├── rusty-claude-cli/  # CLI binary (`claw`)
│   │   └── mock-anthropic-service/  # Mock API for testing
│   ├── scripts/
│   │   ├── run_mock_parity_harness.sh
│   │   └── run_mock_parity_diff.py
│   └── mock_parity_scenarios.json
└── .github/workflows/rust-ci.yml
```

---

## 2. Crate Architecture & Dependency Graph

### Dependency Direction (arrows = "depends on")

```
telemetry             ← leaf, no internal deps
    ↑
plugins               ← plugin manifest, hooks, registry
    ↑
runtime               ← core engine: session, permissions, MCP, files, bash, policy
    ↑         ↑
api          tools     ← provider clients; tool registry + execution
    ↑         ↑
commands              ← slash-command specs + handlers
    ↑
compat-harness        ← TS parity extraction
    ↑
rusty-claude-cli      ← binary entry point, TUI, REPL

mock-anthropic-service  ← test infra (depends on api only)
```

### Key Rule: Dependency direction is strict

- `telemetry` has zero internal deps — it can be changed independently
- `plugins` depends only on serde — changes rarely cascade
- `runtime` is the largest crate and most changes happen here
- `api` depends on `runtime` and `telemetry` — API type changes cascade upward
- `tools` depends on `api`, `runtime`, `plugins` — tool changes are contained
- `commands` depends on `plugins` and `runtime`
- `rusty-claude-cli` depends on everything — CLI changes are usually isolated to this crate

---

## 3. Crate Responsibilities

### `telemetry` — Identity & Observability

- `ClientIdentity`: app name, runtime, version for HTTP headers
- `AnthropicRequestProfile`: generates API-specific headers and body shaping
- `TelemetrySink` trait + implementations (`Memory`, `Jsonl`)
- `SessionTracer`: correlated session traces
- Constants: `DEFAULT_ANTHROPIC_VERSION`, beta flags

### `plugins` — Plugin Lifecycle

- `PluginManifest`: parsed from `.claude-plugin/plugin.json`
- `PluginManager`: install/update/enable/disable
- `PluginRegistry`: aggregated plugin collection
- `PluginTool`: external command-backed tool wiring
- `HookRunner`: shell hook execution (pre/post tool use)
- `HookEvent`: trigger point enum
- Bundled samples in `bundled/sample-hooks/` and `bundled/example-bundled/`

### `runtime` — Core Engine (37 source files)

**Session & Conversation:**
- `Session`, `ConversationMessage`, `ContentBlock`, `MessageRole`
- `ConversationRuntime`: the core turn loop with tool calls
- `ApiClient` trait: streaming API interface
- `ToolExecutor` trait: tool dispatch interface

**File & Bash Operations:**
- `execute_bash`, `read_file`, `write_file`, `edit_file`
- `glob_search`, `grep_search`
- `BashCommandInput/Output`, file I/O types

**Permissions & Policy:**
- `PermissionMode` (read-only / workspace-write / danger-full-access)
- `PermissionPolicy`, `PermissionPrompter` trait
- `PermissionEnforcer`: validates tool calls
- `PolicyEngine`: executable merge/retry/rebase/escalation rules

**MCP (Model Context Protocol):**
- `McpServerManager`: multi-server lifecycle management
- `McpStdioProcess`: stdio transport spawn
- JSON-RPC: request/response types, tool/resource discovery
- `McpToolRegistry`: bridge MCP tools into main registry
- Lifecycle hardening: degraded mode, failed server classification

**Config:**
- 5-level config resolution (`~/.claw.json` → project-level → local overrides)
- MCP server configs (stdio, remote, SDK, managed proxy, WebSocket)
- OAuth config for Anthropic

**Worker & Task Management:**
- `WorkerRegistry`: worker lifecycle state machine
- `TaskPacket`: structured task format
- `TaskRegistry`, `TeamRegistry`, `CronRegistry`
- `TrustResolver`: trust policy for repos

**Lane Events & Recovery:**
- `LaneEvent`: typed events (started/blocked/failed/finished)
- `RecoveryRecipe`: auto-recovery for common failures
- `StaleBranchPolicy`: freshness detection
- `GreenContract`: test greenness levels
- `SummaryCompression`: actionable event compression

### `api` — Provider Clients

- `ProviderClient`: enum over Anthropic and OpenAI-compatible
- `AnthropicClient`: direct API + OAuth
- `OpenAiCompatClient`: xAI and compatible providers
- `MessageRequest`/`MessageResponse`: API types
- `StreamEvent`: SSE event types (message start/delta/stop, tool use)
- `PromptCache`: on-disk prompt cache
- Model alias resolution: `opus`→`claude-opus-4-6`, `sonnet`→`claude-sonnet-4-6`, `haiku`→`claude-haiku-4-5-20251213`

### `tools` — Tool Registry & Execution

- `mvp_tool_specs()`: all built-in tool definitions
- `execute_tool()`: dispatches tool calls to handlers
- `enforce_permission_check()`: permission validation
- `ToolRegistry`, `GlobalToolRegistry`: manifest + runtime registries
- `lane_completion`: detects coding lane completion
- Global registries: LSP, MCP, team, cron, task, worker (via `OnceLock`)

**Built-in tools:** bash, read_file, write_file, edit_file, glob, grep, web_fetch, agent (sub-loop), MCP bridge, LSP, tasks, workers, teams, cron.

### `commands` — Slash Commands

- `SlashCommandSpec`: command metadata
- `SlashCommand`: parsed command enum
- Handlers for: `/help`, `/status`, `/cost`, `/config`, `/session`, `/model`, `/permissions`, `/compact`, `/export`, `/doctor`, `/diff`, `/review`, `/plugins`, `/mcp`, `/skills`, `/agents`
- `CommandRegistry`: parity tracking manifest

### `compat-harness` — Parity Testing

- Parses upstream TypeScript source files
- Extracts command/tool manifests for comparison
- `BootstrapPlan`: startup sequence extraction

### `rusty-claude-cli` — The `claw` Binary

**Modules:**
- `main.rs`: CLI parsing, OAuth flow, REPL loop, one-shot mode, session resume, MCP startup (~7750 lines)
- `render.rs`: markdown rendering (pulldown-cmark + syntect), spinner, color themes
- `input.rs`: line editor with history (rustyline)
- `init.rs`: project initialization artifacts
- `app.rs`: session config, alternate CLI app types

### `mock-anthropic-service` — Test Infrastructure

- Deterministic mock Anthropic API server (TCP-based)
- Scripted scenarios for parity testing
- `CapturedRequest` for test assertions
- 10 scenarios: streaming text, file ops, bash, permissions, plugins, multi-tool

---

## 4. Development Workflow

### Build & Verify

```bash
cd rust/

# Format check
cargo fmt --all --check

# Lint (must pass with zero warnings)
cargo clippy --workspace --all-targets -- -D warnings

# Run all tests
cargo test --workspace

# Run parity harness specifically
./scripts/run_mock_parity_harness.sh
```

### Run the CLI

```bash
cd rust/

# Build
cargo build --workspace

# Interactive REPL
./target/debug/claw

# One-shot prompt
./target/debug/claw prompt "summarize this repository"

# With model selection
./target/debug/claw --model sonnet prompt "review this diff"

# With permission control
./target/debug/claw --permission-mode read-only prompt "summarize Cargo.toml"

# Resume session
./target/debug/claw --resume latest
```

### Run mock server manually

```bash
cd rust/
cargo run -p mock-anthropic-service -- --bind 127.0.0.1:0
# Prints MOCK_ANTHROPIC_BASE_URL=... for use with ANTHROPIC_BASE_URL
```

---

## 5. Multi-Agent Task Decomposition

### Parallelizable Work Domains

The crate architecture naturally defines independent work domains that can be assigned to parallel agents:

| Domain | Crates Involved | Isolation Level |
|--------|-----------------|-----------------|
| **API/Provider** | `api`, `telemetry` | High — changes rarely cascade |
| **Tool System** | `tools` | Medium — depends on runtime types |
| **Commands** | `commands` | Medium — depends on runtime types |
| **Plugin System** | `plugins` | High — mostly independent |
| **MCP Integration** | `runtime` (mcp_*.rs modules) | Medium — contained within runtime |
| **Permissions/Policy** | `runtime` (permissions.rs, policy_engine.rs, etc.) | Medium |
| **Session/Conversation** | `runtime` (session.rs, conversation.rs, compact.rs) | Low — core types used everywhere |
| **CLI/TUI** | `rusty-claude-cli` | High — top-level consumer |
| **Test Infrastructure** | `mock-anthropic-service`, test files | High — isolated |
| **Parity** | `compat-harness`, Python workspace | High — isolated |

### Recommended Session Splits for Multi-Agent Work

Based on the ROADMAP's own session recommendations:

**Session A — Worker Boot Protocol**
- Focus: trust prompt detection, ready-for-prompt handshake, prompt misdelivery detection
- Files: `runtime/src/worker_boot.rs`, `runtime/src/trust_resolver.rs`, `runtime/src/session_control.rs`

**Session B — Lane Events & Clawhip Integration**
- Focus: canonical lane event schema, failure taxonomy, summary compression
- Files: `runtime/src/lane_events.rs`, `runtime/src/summary_compression.rs`, `tools/src/lane_completion.rs`

**Session C — Branch/Test Intelligence**
- Focus: stale-branch detection, green-level contract, recovery recipes
- Files: `runtime/src/stale_branch.rs`, `runtime/src/green_contract.rs`, `runtime/src/recovery_recipes.rs`

**Session D — MCP Lifecycle Hardening**
- Focus: startup/handshake reliability, degraded-mode reporting, lifecycle testing
- Files: `runtime/src/mcp_*.rs` (6 files), `runtime/src/plugin_lifecycle.rs`

**Session E — Task Packets & Policy Engine**
- Focus: structured task format, retry/merge/escalation rules, autonomous lane closure
- Files: `runtime/src/task_packet.rs`, `runtime/src/policy_engine.rs`, `runtime/src/task_registry.rs`

### Task Assignment Guidelines

1. **Small, contained changes** → single agent, single crate
   - Example: "Add a new slash command" → commands crate only
   - Example: "Fix SSE parsing edge case" → api/src/sse.rs only

2. **Cross-crate feature** → lead agent + support agent
   - Lead agent owns the primary crate change
   - Support agent handles downstream consumer updates
   - Example: "Add new tool type" → Lead: tools crate; Support: rusty-claude-cli integration

3. **Large feature** → parallel agents by domain
   - Example: "MCP WebSocket support" →
     - Agent 1: runtime/mcp_client.rs (transport)
     - Agent 2: runtime/config.rs (config parsing)
     - Agent 3: tools/lib.rs (tool bridging)
     - Agent 4: rusty-claude-cli/main.rs (CLI wiring)

4. **Refactoring** → agent per module boundary
   - Keep changes within one module at a time
   - Run `cargo test --workspace` after each module

5. **Bug fixes** → single agent with full context
   - Read the failing test or error report
   - Trace through the call chain
   - Fix at the correct layer

---

## 6. Code Conventions

### Rust Style

- **No unsafe code** — workspace-level `forbid(unsafe_code)`
- **Clippy pedantic** — all warnings must pass
- **Allowed lints:** `module_name_repetitions`, `missing_panics_doc`, `missing_errors_doc`
- **Error handling:** Use `Result` types, avoid `unwrap()` in library code
- **Naming:** Standard Rust conventions (snake_case functions, CamelCase types)
- **Module pattern:** One module per file, re-export public API from `lib.rs`

### Testing Conventions

- Unit tests in `#[cfg(test)] mod tests` at bottom of each file
- Integration tests in `crate/tests/` directories
- Mock parity tests use `mock-anthropic-service` crate
- Test isolation: use `test_env_lock()` from runtime for env-var-dependent tests
- Test naming: `test_<what_is_being_tested>`

### Adding a New Module to `runtime`

1. Create `rust/crates/runtime/src/new_module.rs`
2. Add `mod new_module;` or `pub mod new_module;` to `lib.rs`
3. Add `pub use new_module::{...}` re-exports to `lib.rs`
4. Write unit tests in the module
5. Run `cargo test -p runtime`

### Adding a New Tool

1. Define tool spec in `tools/src/lib.rs` → `mvp_tool_specs()`
2. Add execution handler in the `execute_tool()` match arms
3. Add permission check in `enforce_permission_check()` if needed
4. Wire into CLI if it needs special handling
5. Add mock parity scenario if testing against mock service

### Adding a New Slash Command

1. Add variant to `SlashCommand` enum in `commands/src/lib.rs`
2. Add `SlashCommandSpec` in `slash_command_specs()`
3. Add handler in `handle_slash_command()` match arm
4. Update `/help` output if needed
5. Wire into CLI's `handle_slash_command` dispatch in `main.rs`

---

## 7. Key Traits (Extension Points)

```rust
// runtime/src/conversation.rs
trait ApiClient {
    fn stream(&self, request: ApiRequest) -> Result<Box<dyn Iterator<Item = AssistantEvent>>, RuntimeError>;
}

trait ToolExecutor {
    fn execute(&self, tool_name: &str, input: &Value) -> Result<Value, ToolError>;
}

// runtime/src/permissions.rs
trait PermissionPrompter {
    fn prompt(&self, request: &PermissionRequest) -> PermissionPromptDecision;
}

// runtime/src/hooks.rs
trait HookProgressReporter {
    fn report(&self, event: HookProgressEvent);
}

// telemetry/src/lib.rs
trait TelemetrySink {
    fn record(&self, event: TelemetryEvent);
}

// api/src/providers/mod.rs
trait Provider {
    fn send_message(&self, request: MessageRequest) -> Result<MessageResponse, ApiError>;
    fn stream_message(&self, request: MessageRequest) -> Result<SseStream, ApiError>;
}
```

---

## 8. Configuration Schema

### `.claw.json` / `.claw/settings.json`

```json
{
  "permissions": {
    "defaultMode": "workspace-write",
    "rules": [
      { "tool": "bash", "allow": true, "pattern": "cargo *" },
      { "tool": "write_file", "allow": true, "path": "rust/**" }
    ]
  },
  "model": "claude-sonnet-4-6",
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["server.js"],
      "env": { "PORT": "3000" }
    }
  },
  "hooks": {
    "preToolUse": "./hooks/pre.sh",
    "postToolUse": "./hooks/post.sh"
  }
}
```

### Config Resolution Order (later overrides earlier)

1. `~/.claw.json`
2. `~/.config/claw/settings.json`
3. `<repo>/.claw.json`
4. `<repo>/.claw/settings.json`
5. `<repo>/.claw/settings.local.json` (gitignored)

---

## 9. Common Agent Tasks & Patterns

### Pattern: Read-Understand-Modify-Test

Every agent task should follow this pattern:

1. **Read** the relevant source files and tests
2. **Understand** the types, traits, and call chains involved
3. **Modify** the code with minimal, focused changes
4. **Test** with `cargo test --workspace` and `cargo clippy`

### Pattern: Parity-Aware Changes

When modifying tools or commands:
1. Check `PARITY.md` for the current status of the feature
2. Check `compat-harness` for upstream expectations
3. Update parity tables if behavior changes
4. Run `./scripts/run_mock_parity_harness.sh` if touching tool execution

### Pattern: Adding Provider Support

1. Create new file in `api/src/providers/`
2. Implement the Provider pattern (see `anthropic.rs` / `openai_compat.rs`)
3. Add variant to `ProviderClient` enum in `client.rs`
4. Add detection logic in `detect_provider_kind()`
5. Add model alias resolution if needed

### Pattern: Session/Persistence Changes

1. Changes to `Session` type affect serialization — ensure backward compatibility
2. Test with existing session files (`.claw/sessions/`)
3. Handle migration from legacy `.json` to current `.jsonl` format
4. Session compaction logic is in `compact.rs` — coordinate changes

---

## 10. Debugging & Troubleshooting

### Common Build Issues

- **Clippy failures:** Fix all warnings — `clippy::pedantic` is strict
- **Format failures:** Run `cargo fmt --all` before committing
- **Missing dependency:** Check workspace `Cargo.toml` for `[workspace.dependencies]`
- **Test flakiness:** `manager_discovery_report` MCP test has known timing issues (currently `#[ignore]`)

### Environment Variables

| Variable | Purpose |
|----------|---------|
| `ANTHROPIC_API_KEY` | API authentication |
| `ANTHROPIC_BASE_URL` | API endpoint override (for mock/proxy) |
| `CLAW_MODEL` | Override default model |
| `CLAW_PERMISSION_MODE` | Override permission mode |
| `MOCK_ANTHROPIC_BASE_URL` | Set by mock service for test harness |

### Tracing Execution

- Start with `main.rs::run()` for CLI flow
- Follow `ConversationRuntime` for the turn loop
- Tool execution routes through `tools::execute_tool()`
- Permission checks are in `runtime::permission_enforcer`
- MCP calls route through `runtime::mcp_stdio`

---

## 11. CI/CD Pipeline

### GitHub Actions (`rust-ci.yml`)

```yaml
Jobs:
  fmt:     cargo fmt --all --check
  test:    cargo test -p rusty-claude-cli

Triggers:
  - Push to: main, gaebal/**, omx-issue-*
  - PR to: main
  - Only when rust/** or CI workflow changes
```

### Local Verification (must pass before push)

```bash
cd rust/
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

---

## 12. Coordination Protocols for Multi-Agent Development

### Branch Strategy

- Feature branches: `feature/<crate>-<description>`
- Bug fixes: `fix/<issue-description>`
- Multi-agent parallel: each agent gets its own branch, merge via PR

### Communication Between Agents

Agents coordinate through:
1. **Git commits** — atomic, well-described changes
2. **PR descriptions** — document what changed and why
3. **PARITY.md updates** — track feature completeness
4. **ROADMAP.md references** — link changes to roadmap items
5. **Test results** — green workspace is the truth

### Conflict Resolution

When parallel agents touch the same files:
1. Smaller, more focused changes reduce conflicts
2. `runtime/src/lib.rs` re-exports are the most common conflict point — keep changes minimal
3. `tools/src/lib.rs` is large (~7000 lines) — coordinate tool additions
4. `main.rs` is large (~7750 lines) — coordinate CLI changes
5. Prefer adding new files/modules over modifying large existing files

### Quality Gates

Before merging any agent's work:
1. `cargo fmt` passes
2. `cargo clippy --workspace --all-targets -- -D warnings` passes
3. `cargo test --workspace` passes
4. No new `#[allow]` attributes without justification
5. Public API changes documented in relevant `.md` files
6. Parity status updated if tool/command surface changes

---

## 13. Python Porting Workspace (Secondary)

The `src/` directory contains a Python workspace for parity tracking:

- **Not the active runtime** — the Rust workspace under `rust/` is canonical
- Loads command/tool snapshots from `reference_data/*.json`
- 28 subsystem placeholder packages mirror archived TS structure
- CLI: `python3 -m src.main summary|manifest|parity-audit|...`
- Tests: `python3 -m unittest discover -s tests -v`

Changes to Python workspace are independent of Rust changes unless parity data updates are needed.

---

## 14. Glossary

| Term | Definition |
|------|------------|
| **claw** | An autonomous coding agent; also the binary name |
| **lane** | A unit of autonomous work (branch + task + verification) |
| **clawhip** | Event and notification router for claw workflows |
| **OmX** | oh-my-codex — workflow layer for structured execution |
| **OmO** | oh-my-openagent — multi-agent coordination layer |
| **clawable** | Designed for autonomous agent operation, not human terminal use |
| **green contract** | Level of test passing (targeted/package/workspace/merge-ready) |
| **lane event** | Typed event emitted during autonomous lane execution |
| **task packet** | Structured, machine-dispatchable task format |
| **parity** | Feature completeness vs upstream TypeScript implementation |
| **MCP** | Model Context Protocol — standard for tool server integration |
| **compaction** | Reducing session token count by summarizing older messages |
