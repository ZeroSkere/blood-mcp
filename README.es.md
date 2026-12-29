<p align="center">
  <img src="assets/banner.jpg" alt="blood-mcp — SDK MCP Capability-Safe, Cliente y Harness de Pruebas para Blood" width="760">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="Licencia: MIT"></a>
  <img src="https://img.shields.io/badge/version-v0.1.0-E11D48" alt="Versión v0.1.0">
  <img src="https://img.shields.io/badge/Blood-v0.0.26%20nativo%202.1%20MB-E11D48" alt="Blood v0.0.26 nativo 2.1 MB">
  <img src="https://img.shields.io/badge/MCP-2026--07--28%20%7C%202025--11--25-111827" alt="MCP Dual-Era">
  <img src="https://img.shields.io/badge/safety-Zero%20Unsafe%20%C2%B7%20Capability--Safe-10B981" alt="Zero Unsafe Capability-Safe">
</p>

<p align="center">
  <b>SDK de Model Context Protocol (MCP) seguro por capacidades, Cliente MCP sans-I/O y Harness de Pruebas en Memoria para el lenguaje <a href="https://blood-lang.org">Blood</a> — pensado para OpenCode, Antigravity, Claude Code y Codex CLI.</b>
</p>

<p align="center">
  <a href="README.md">English</a> · <b>Español</b>
</p>

**`blood-mcp`** se apoya directamente en los paquetes oficiales `pkg/mcp`, `pkg/jsonrpc` y `@derive(std.Json, std.JsonSchema)` de Blood para eliminar todo el *boilerplate* del protocolo manteniendo **aislamiento de capacidades en tiempo de compilación** (`caps: [.Stdio]` — tu servidor MCP literalmente no puede tocar disco, red ni subprocesos si no se le concede permiso explícito).

---

## ¿Qué añade `blood-mcp` sobre el `pkg/mcp` oficial?

| Característica | `pkg/mcp` oficial | **`blood-mcp` v0.1.0** |
| :--- | :---: | :---: |
| **Núcleo servidor MCP sans-I/O** | Sí | Reutilizado directamente |
| **JSON Schema en compilación (`inputSchema` + `outputSchema`)** | *Strings* JSON a mano | Automático vía `@derive(std.Json, std.JsonSchema)` |
| **Despacho tipado y salida estructurada (`structuredContent`)** | `while` / `match` manual | `ServerBuilder` + `dispatch_structured<Args, Out>` |
| **Cliente MCP sans-I/O (`2025-11-25` + `2026-07-28`)** | No incluido | **`ClientSession`** (handshake + stateless `_meta` + `server/discover`) |
| **Harness de pruebas E2E en memoria** | No incluido | **`TestPair`** (cero sockets/procesos, `blood test` en milisegundos) |
| **Sandboxing por capacidades al compilar** | Manual | Verificado por paquete (`examples/notes_mcp` usa solo `caps: [.Stdio]`) |

---

## Comandos rápidos

```sh
blood check
blood test --show-output
blood lint
blood build notes_mcp.main -o ./notes-mcp --dev
```

Consulta la documentación completa y ejemplos de código en [README.md](README.md).

## Licencia

MIT — consulta [LICENSE](LICENSE).
