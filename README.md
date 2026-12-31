[![BloodPkg](https://bloodpkg.org/badge/zeroskere/blood-mcp.svg)](https://bloodpkg.org/pkg/zeroskere/blood-mcp/)

<p align="center">
  <img src="assets/banner.jpg" alt="blood-mcp — Capability-Safe MCP SDK, Client &amp; Test Harness for the Blood Programming Language" width="760">
</p>

<p align="center">
  <a href="https://github.com/ZeroSkere/blood-mcp/actions/workflows/ci.yml"><img src="https://github.com/ZeroSkere/blood-mcp/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/version-v0.6.0-E11D48" alt="Version v0.6.0">
  <img src="https://img.shields.io/badge/Blood-v0.0.28%20native%202.9%20MB-E11D48" alt="Blood v0.0.28 native 2.9 MB">
  <img src="https://img.shields.io/badge/MCP-2026--07--28%20%7C%202025--11--25-111827" alt="MCP Dual-Era">
  <img src="https://img.shields.io/badge/bench-3.18%20%C2%B5s%20roundtrip%20%C2%B7%201.4%20MiB%20RSS-10B981" alt="3.18 us roundtrip 1.4 MiB RSS">
</p>

<p align="center">
  <b>Capability-safe Model Context Protocol (MCP) SDK, Multi-Server MCP Firewall CLI (<code>blood-mcp-gateway</code>), Streamable HTTP Loopback Adapter, linear <code>stdio</code> &amp; sans-I/O Client, Formal <code>pkg/verify</code> Conformance Suite, and Agent <code>SKILL.md</code> for <a href="https://blood-lang.org">Blood</a>.</b>
</p>

<p align="center">
  <b>English</b> · <a href="README.es.md">Español</a>
</p>

**`blood-mcp`** layers directly on top of Blood's official `pkg/mcp`, `pkg/jsonrpc`, `pkg/verify`, and `@derive(std.Json, std.JsonSchema)` to eliminate protocol boilerplate while preserving **compile-time capability isolation** (`caps: [.Stdio]`) and **linear subprocess ownership** (`linear struct StdioClient` — leaked zombie MCP server processes are a compile-time error).

---

## Why `blood-mcp`? (vs Official `pkg/mcp`)

| Capability | Official `pkg/mcp` | **`blood-mcp` v0.6.0** |
| :--- | :---: | :---: |
| **Sans-I/O MCP Server Core** | Yes | Reused directly (zero duplication) |
| **Compile-Time JSON Schema (`inputSchema` + `outputSchema`)** | Hand-written JSON strings | Automatic via `@derive(std.Json, std.JsonSchema)` |
| **Full Primitives (Tools, Resources, Prompts, Progress, Logging)** | Low-level structs | Typed helpers + dual-era Client/Server decoders |
| **Sans-I/O MCP Client (`2025-11-25` + `2026-07-28`)** | Not included | **`ClientSession`** (handshake + stateless `_meta` + `server/discover`) |
| **Linear Subprocess `stdio` Client** | Not included | **`linear struct StdioClient`** over `std.sys.IoChild` + `mcp.LineFramer` |
| **Streamable HTTP Loopback Adapter** | Not included | **`handle_mcp_http`** with DNS-rebinding `Origin` guard (`403`/`405`/`413`/`415`/`202`/`200`) |
| **Capability-Gated Policy Router & Audit Log** | Not included | **`PolicyRouter`** (allowlist/denylist, destructive/open-world guards, call budgets) |
| **Multi-Server MCP Firewall CLI (`blood-mcp-gateway`)** | Not included | **2.9 MB native proxy** (`--server`, `--read-only`, `--deny`, `--max-calls`, `--audit-log`) |
| **Formal Model Checking & Conformance (`pkg/verify`)** | Not included | **`Spec.explore` + `Spec.conform`** against real `ClientSession` |
| **In-Memory End-to-End Test Harness** | Not included | **`TestPair`** (zero sockets/processes, sub-second `blood test`) |
| **AI Coding Agent Skill (`skills/blood-mcp/SKILL.md`)** | Not included | Ready for OpenCode, Claude Code &amp; Antigravity |

---

## Verified Benchmarks (`blood bench --samples 5`, `-O3`, Blood `v0.0.28`)

| Benchmark | Median | p95 | Peak RSS |
| :--- | :---: | :---: | :---: |
| **`PolicyRouter.authorize_call`** (allowlist + denylist + annotations) | **44.9 ns** | 47.8 ns | — |
| **Gateway route + JSONL audit format** (`split_namespaced_tool` + `format_audit_jsonl`) | **106.6 ns** | 107.3 ns | **1.3 MiB** |
| **Derived JSON Schema seal** (`schema_of<T>()` from `@derive(std.JsonSchema)`) | **356.8 ns** | 361.6 ns | **1.3 MiB** |
| **Full `2026-07-28` MCP `tools/call` round-trip** (`ClientSession ↔ mcp.Session`, typed JSON) | **3.18 µs** (~314k ops/s) | 3.21 µs | **1.4 MiB** |

> **Reproduce on your machine:** `blood bench --samples 5`
>
> **Verification:** `blood check` (`ok`), `blood test` (**22/22 passed**), `blood lint` (**0 findings**), `notes-mcp` (**2.1 MB**, `caps: [.Stdio]`), `blood-mcp-gateway` (**2.9 MB**).

---

## Quick Start

### 1. Define a typed, capability-safe MCP Server (`@derive(std.Json, std.JsonSchema)`)

```blood
@derive(Copy, std.Json, std.JsonSchema)
@std.Json(deny_unknown_fields)
pub struct AddArgs {
    pub a: i64
    pub b: i64
}

@derive(Copy, std.Json, std.JsonSchema)
pub struct AddOut {
    pub sum: i64
}

let b = blood_mcp.ServerBuilder.new("math-mcp", "0.1.0")
b.tool_structured<AddArgs, AddOut>("add", "Add two integers.")?
let session = b.build()?
```

Both `inputSchema` and `outputSchema` are emitted from the exact same Blood types used to decode and encode JSON — they can never drift out of sync.

### 2. Test Client ↔ Server End-to-End in Memory (`TestPair`)

```blood
let pair = blood_mcp.TestPair.modern(move session)
let tools = pair.list_tools()?
let out = pair.call_tool_structured<AddArgs, AddOut>(
    "add",
    AddArgs { a: 20, b: 22 },
    { call =>
        blood_mcp.dispatch_structured<AddArgs, AddOut>(call) { args =>
            AddOut { sum: args.a + args.b }
        }
    },
)?
assert out.sum == 42
```

Swap `TestPair.modern(move session)` for `TestPair.handshake(move session)?` to test the legacy `2025-11-25` `initialize` + `notifications/initialized` flow with the exact same server.

---

## Build, Test & Run the Included `notes_mcp` Server

```sh
blood check
blood test --show-output
blood lint
blood build notes_mcp.main -o ./notes-mcp --dev
```

Send live `2026-07-28` JSON-RPC MCP requests directly over `stdin`/`stdout`:

```sh
printf '%s\n%s\n%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"add_note","arguments":{"title":"Blood","body":"Capability-safe MCP"},"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}' \
  '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"stats","arguments":{},"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}' \
  | ./notes-mcp
```

---

## Run the Multi-Server MCP Firewall (`blood-mcp-gateway`)

Wrap any downstream MCP server (Blood, Python, Node, or Rust) with tool namespacing, denylists, session call budgets, and JSONL audit logging in one command:

```sh
blood build notes_mcp.main -o ./notes-mcp --dev
blood build mcp_gateway.main -o ./blood-mcp-gateway --dev

./blood-mcp-gateway \
  --server notes=./notes-mcp \
  --deny notes__search_notes \
  --max-calls 10 \
  --audit-log ./gateway-audit.jsonl
```

Add `--handshake` when wrapping legacy `2025-11-25` MCP servers (such as Python/Node MCP servers).

---

## Project Layout

```text
blood-mcp/
├── workspace.blood              # Root Blood workspace (library + examples + gateway)
├── package.blood                # Package manifest (mcp, mcp.stdio, jsonrpc, verify)
├── lib.blood                    # Namespace root & unified Error type
├── schema.blood                 # std.JsonSchema -> mcp.Schema & mcp.JsonObject bridge
├── server.blood                 # ServerBuilder, dispatch_*, Resources/Prompts/Progress, serve_stdio
├── client.blood                 # Pure sans-I/O dual-era MCP ClientSession
├── stdio_client.blood           # Linear subprocess stdio MCP client (std.sys.IoChild)
├── router.blood                 # Capability-gated MCP PolicyRouter & audit trail
├── gateway.blood                # Multi-server tool namespacing, routing & JSONL audit formatter
├── testing.blood                # In-memory Client <-> Server TestPair harness
├── verify_tests.blood           # Formal pkg/verify model checking & conformance suite
├── *_tests.blood                # Unit & end-to-end integration test suites
├── skills/blood-mcp/SKILL.md    # AI coding agent skill for OpenCode / Claude Code / Antigravity
└── examples/
    ├── notes_mcp/               # Capability-safe (caps: [.Stdio]) runnable MCP server
    ├── mcp_client_demo/         # Live process-to-process StdioClient E2E demo
    └── mcp_gateway/             # Multi-server MCP Firewall & Proxy CLI (blood-mcp-gateway)
```

## Roadmap

- [x] **v0.1.0:** Schema bridge (`std.JsonSchema`), `ServerBuilder`, typed dispatch, sans-I/O dual-era `ClientSession`, in-memory `TestPair` harness, and `notes_mcp` example binary.
- [x] **v0.2.0:** Linear `StdioClient` subprocess transport (`std.sys.IoChild` + `mcp.LineFramer`), formal `pkg/verify` conformance suite, and live process-to-process `mcp_client_demo`.
- [x] **v0.3.0:** Capability-gated `PolicyRouter` (allowlist/denylist, destructive/open-world guards, session call budgets, audit log) and GitHub Actions CI.
- [x] **v0.4.0:** Blood `v0.0.28` compatibility, full typed MCP primitives (Resources, Prompts, Progress & Logging), and `skills/blood-mcp/SKILL.md`.
- [x] **v0.5.0:** `blood-mcp-gateway` — 2.9 MB native multi-server MCP Firewall & Proxy CLI with tool namespacing, `--deny`/`--allow`/`--read-only`/`--max-calls`, and JSONL `--audit-log`.
- [ ] **v0.6.0:** Reproducible `blood bench` suite & Streamable HTTP loopback transport.

## License

MIT — see [LICENSE](LICENSE).
