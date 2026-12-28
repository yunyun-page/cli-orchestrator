# Path B — MCP & Direct ACP Transport (Reference)

> Read this file **only** when taking Path B in `SKILL.md` (T3 orchestration tools are absent, and you delegate via connected MCP worker servers or local ACP stdio adapters).

## 1. MCP Worker Servers (Preferred When Connected)

* Query connected MCP servers for worker/delegation and model-catalog tools (including ACP-over-MCP bridges).
* Follow each tool's schema for model ID, non-interactive permission mode (`full-access` / `auto-approve`, falling back to host ceiling), reasoning option, async execution, and cancellation.

## 2. Direct ACP Adapters (JSON-RPC 2.0 over stdio)

| Worker | ACP Command | Notes |
| :--- | :--- | :--- |
| **OpenCode** | `opencode acp` | Stdio ACP server (JSON-RPC 2.0) |
| **Kilo CLI** | `kilo acp` | Supports `--cwd <dir>` |
| **Mistral Vibe** | `vibe-acp` | Official Mistral Vibe ACP adapter |
| **Other Adapters** | `<cli> acp` / `*-acp` | Probe capabilities via `initialize` |

### Standard ACP Session Lifecycle
1. **`initialize`**: Negotiate protocol version and client capabilities.
2. **`session/new`**: Pass project `cwd` (and MCP servers if needed); inspect advertised `models`, `modes`, and `configOptions`.
3. **Configure Session**:
   * `session/set_model` → select target worker model ID
   * `session/set_mode` → select full-access / auto-approve mode (when advertised)
   * `session/set_config_option` → set mapped reasoning/thinking level (omit if unsupported)
4. **`session/prompt`**: Dispatch the task spec (with `SKILL.md` Section 5 guardrails) and supervise live `session/update` notifications.
5. **`session/request_permission`**: Auto-approve tool calls within the worker's assigned file scope; deny out-of-scope destructive operations so sessions never stall interactively.
6. **`session/cancel`**: Cleanly cancel stalled, timed-out, or superseded sessions before verification or failover.
