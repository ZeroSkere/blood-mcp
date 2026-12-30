<p align="center">
  <img src="assets/banner.jpg" alt="blood-mcp — SDK MCP Capability-Safe, Cliente y Harness de Pruebas para Blood" width="760">
</p>

<p align="center">
  <a href="https://github.com/ZeroSkere/blood-mcp/actions/workflows/ci.yml"><img src="https://github.com/ZeroSkere/blood-mcp/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="Licencia: MIT"></a>
  <img src="https://img.shields.io/badge/version-v0.5.0-E11D48" alt="Versión v0.5.0">
  <img src="https://img.shields.io/badge/Blood-v0.0.28%20nativo%202.9%20MB-E11D48" alt="Blood v0.0.28 nativo 2.9 MB">
  <img src="https://img.shields.io/badge/MCP-2026--07--28%20%7C%202025--11--25-111827" alt="MCP Dual-Era">
  <img src="https://img.shields.io/badge/safety-Zero%20Unsafe%20%C2%B7%20Linear%20Process%20%C2%B7%20Verified-10B981" alt="Zero Unsafe Linear Verified">
</p>

<p align="center">
  <b>SDK de Model Context Protocol (MCP) seguro por capacidades, Firewall/Proxy MCP multi-servidor CLI (<code>blood-mcp-gateway</code>), Cliente MCP <code>stdio</code> lineal y sans-I/O, suite de conformidad formal con <code>pkg/verify</code>, Agent <code>SKILL.md</code> y Harness de Pruebas en Memoria para <a href="https://blood-lang.org">Blood</a>.</b>
</p>

<p align="center">
  <a href="README.md">English</a> · <b>Español</b>
</p>

**`blood-mcp`** se construye directamente sobre los paquetes oficiales `pkg/mcp`, `pkg/jsonrpc`, `pkg/verify` y `@derive(std.Json, std.JsonSchema)` de Blood para eliminar el *boilerplate* del protocolo manteniendo **aislamiento de capacidades en tiempo de compilación** (`caps: [.Stdio]`) y **propiedad lineal de subprocesos** (`linear struct StdioClient` — dejar un servidor MCP zombi sin cerrar es un error de compilación).

---

## ¿Por qué `blood-mcp`? (vs `pkg/mcp` oficial)

Blood incluye un núcleo oficial de bajo nivel `pkg/mcp` (*sans-I/O*) únicamente para servidores, pero no incluye el lado cliente, el transporte de subprocesos, el firewall/gateway multi-servidor, la derivación automática de esquemas, el enrutamiento por políticas, la verificación formal de conformidad, la skill para agentes ni pruebas de extremo a extremo. `blood-mcp` cubre cada uno de esos vacíos:

| Capacidad | `pkg/mcp` oficial | **`blood-mcp` v0.5.0** |
| :--- | :---: | :---: |
| **Núcleo servidor MCP sans-I/O** | Sí | Reutilizado directamente (cero duplicación) |
| **JSON Schema en compilación (`inputSchema` + `outputSchema`)** | *Strings* JSON a mano | Automático vía `@derive(std.Json, std.JsonSchema)` |
| **Primitivas completas (Tools, Resources, Prompts, Progress, Logging)** | Structs de bajo nivel | Helpers tipados + decodificadores dual-era Cliente/Servidor |
| **Cliente MCP sans-I/O (`2025-11-25` + `2026-07-28`)** | No incluido | **`ClientSession`** (handshake + stateless `_meta` + `server/discover`) |
| **Cliente `stdio` lineal para subprocesos** | No incluido | **`linear struct StdioClient`** sobre `std.sys.IoChild` + `mcp.LineFramer` |
| **Policy Router con capacidades y Audit Log** | No incluido | **`PolicyRouter`** (allowlist/denylist, guardas destructivas/*open-world*, cuotas) |
| **Firewall/Proxy MCP multi-servidor (`blood-mcp-gateway`)** | No incluido | **Binario nativo 2.9 MB** (`--server`, `--read-only`, `--deny`, `--max-calls`, `--audit-log`) |
| **Model Checking y conformidad formal (`pkg/verify`)** | No incluido | **`Spec.explore` + `Spec.conform`** contra el `ClientSession` real |
| **Harness de pruebas E2E en memoria** | No incluido | **`TestPair`** (cero sockets/procesos, `blood test` en milisegundos) |
| **Skill para agentes de IA (`skills/blood-mcp/SKILL.md`)** | No incluido | Lista para OpenCode, Claude Code y Antigravity |

---

## Métricas reales y verificación (`Blood v0.0.28`)

| Métrica | Resultado medido |
| :--- | :--- |
| **Binario nativo Firewall `blood-mcp-gateway` (`--dev`)** | **2.9 MB** ejecutable único independiente (sin runtime de Python/Node) |
| **Servidor MCP nativo de ejemplo (`notes-mcp`, `--dev`)** | **2.1 MB** (solo `caps: [.Stdio]` — cero acceso a `Fs`, `Net`, `Env` o `Process`) |
| **Verificación de tipos, ownership y capacidades (`blood check`)** | `ok: check` (incremental en subsegundos) |
| **Suite automatizada y verificación formal (`blood test`)** | **20/20 aprobadas** (unitarias + `TestPair` + `PolicyRouter` + `GatewayTable` + `pkg/verify` + `notes_mcp`) |
| **Prueba E2E real multi-proceso y Gateway** | Verificado `blood-mcp-gateway` ↔ `notes-mcp` con `--deny`, `--max-calls` y `--audit-log` JSONL |
| **Linter estático (`blood lint`)** | **0 hallazgos** |

---

## Guía rápida

### 1. Define un servidor MCP tipado y seguro por capacidades (`@derive(std.Json, std.JsonSchema)`)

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
b.tool_structured<AddArgs, AddOut>("add", "Suma dos enteros.")?
let session = b.build()?
```

Tanto `inputSchema` como `outputSchema` se generan exactamente desde los mismos tipos de Blood usados para decodificar y codificar JSON — nunca pueden desincronizarse.

### 2. Prueba Cliente ↔ Servidor de extremo a extremo en memoria (`TestPair`)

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

Cambia `TestPair.modern(move session)` por `TestPair.handshake(move session)?` para probar el flujo legacy `2025-11-25` (`initialize` + `notifications/initialized`) con el mismo servidor.

### 3. Protege herramientas con políticas y auditoría (`PolicyRouter`)

```blood
let router = blood_mcp.PolicyRouter.new(blood_mcp.ToolPolicy.read_only())
let result = router.guard_tool(call, annotations) { c =>
    blood_mcp.dispatch_structured<AddArgs, AddOut>(c) { args =>
        AddOut { sum: args.a + args.b }
    }
}
```

### 4. Conecta con un servidor MCP externo como subproceso (`StdioClient`)

```blood
let cmd = std.sys.command("./notes-mcp")
let client = blood_mcp.StdioClient.connect_modern(cmd, "mi-agente", "0.3.0")?
let tools = client.list_tools()?
let _ = client.close()? // Obligatorio al compilar por ser `linear struct`
```

---

## Compilar, probar y ejecutar el servidor incluido `notes_mcp`

```sh
blood check
blood test --show-output
blood lint
blood build notes_mcp.main -o ./notes-mcp --dev
```

Envía peticiones JSON-RPC MCP `2026-07-28` en vivo por `stdin`/`stdout`:

```sh
printf '%s\n%s\n%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"add_note","arguments":{"title":"Blood","body":"Capability-safe MCP"},"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}' \
  '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"stats","arguments":{},"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}' \
  | ./notes-mcp
```

También puedes compilar y correr el cliente de demostración proceso ↔ proceso contra `./notes-mcp`:

```sh
blood build mcp_client_demo.main -o ./mcp-client-demo --dev
./mcp-client-demo ./notes-mcp
```

---

## Estructura del proyecto

```text
blood-mcp/
├── workspace.blood              # Workspace raíz de Blood (librería + ejemplos)
├── package.blood                # Manifiesto del paquete (mcp, mcp.stdio, jsonrpc, verify)
├── lib.blood                    # Namespace raíz y tipo unificado Error
├── schema.blood                 # Puente std.JsonSchema -> mcp.Schema y mcp.Tool
├── server.blood                 # ServerBuilder, dispatch_tool, dispatch_structured, serve_stdio
├── client.blood                 # Cliente MCP sans-I/O dual-era (ClientSession)
├── stdio_client.blood           # Cliente MCP stdio lineal para subprocesos (std.sys.IoChild)
├── router.blood                 # PolicyRouter con políticas por capacidad y audit trail
├── testing.blood                # Harness en memoria Cliente <-> Servidor (TestPair)
├── verify_tests.blood           # Suite de model checking y conformidad formal (pkg/verify)
├── *_tests.blood                # Pruebas unitarias y de integración E2E
└── examples/
    ├── notes_mcp/               # Servidor MCP ejecutable capability-safe (caps: [.Stdio])
    └── mcp_client_demo/         # Demo E2E real proceso <-> proceso con StdioClient
```

## Roadmap

- [x] **v0.1.0:** Puente de esquemas (`std.JsonSchema`), `ServerBuilder`, despacho tipado, `ClientSession` sans-I/O dual-era, harness `TestPair` en memoria y binario de ejemplo `notes_mcp`.
- [x] **v0.2.0:** Transporte lineal `StdioClient` para subprocesos (`std.sys.IoChild` + `mcp.LineFramer`), suite formal de conformidad con `pkg/verify` y demo proceso ↔ proceso `mcp_client_demo`.
- [x] **v0.3.0:** `PolicyRouter` con políticas por capacidad (allowlist/denylist, guardas destructivas/*open-world*, cuotas de sesión y *audit log*) y CI automático con GitHub Actions.
- [ ] **v0.4.0:** Transporte HTTP Streamable y agregador multi-servidor MCP.

## Licencia

MIT — consulta [LICENSE](LICENSE).
