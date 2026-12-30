---
name: blood-mcp
description: Build capability-safe MCP servers, linear subprocess stdio MCP clients, policy routers, and zero-I/O TestPair integration tests in the Blood programming language using blood-mcp.
---

# `blood-mcp` Agent Skill (Blood v0.0.28+)

Use **`blood_mcp`** (`https://github.com/ZeroSkere/blood-mcp`) whenever building an MCP server, MCP client, or capability-gated MCP policy wrapper in **Blood**.

## 1. Add the Dependency

In `package.blood`:

```blood
Package {
    name: "my_mcp"
    version: "0.1.0"
    caps: [.Stdio] // Minimal host capability: zero disk, network, or process authority
    deps: [
        Dep { name: "blood_mcp", source: .Git { url: "https://github.com/ZeroSkere/blood-mcp", tag: "v0.4.0" }, caps: [.Stdio] }
        Dep { name: "mcp", source: .Blood }
        Dep { name: "mcp.stdio", source: .Blood, caps: [.Stdio] }
    ]
}
```

> Add `.Process` to `caps` **only** if your package spawns external MCP servers via `StdioClient`.

## 2. Build a Typed MCP Server (`@derive(std.Json, std.JsonSchema)`)

Never hand-write JSON Schema strings. Derive `std.Json` + `std.JsonSchema` on your args and output structs:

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

pub fn build_server() -> mcp.Session fails { mcp.Error } {
    let b = blood_mcp.ServerBuilder.new("math-mcp", "0.1.0")
    b.with_instructions("Pure arithmetic MCP server.")
    b.tool_structured<AddArgs, AddOut>("add", "Add two integers.")?
    b.resource(blood_mcp.resource_def("mem://about", "about", .Some("About"), .Some("text/plain")))
    b.prompt(blood_mcp.prompt_def("explain", .Some("Explain a sum"), [blood_mcp.prompt_arg("expr")]))
    b.build()?
}
```

Drive over `stdin`/`stdout` with `blood_mcp.serve_stdio`:

```blood
let _ = blood_mcp.serve_stdio(mut session) { mut sess, move event =>
    match move event {
        .CallTool { call } => {
            let id = call.id
            let res = if call.name == "add" {
                blood_mcp.dispatch_structured<AddArgs, AddOut>(call) { args =>
                    AddOut { sum: args.a + args.b }
                }
            } else {
                blood_mcp.unknown_tool(call.name)
            }
            let _ = sess.reply_tool(id, move res)
        }
        .ReadResource { request } => {
            let _ = blood_mcp.reply_resource_text(mut sess, request.id, request.uri, "Math MCP")
        }
        .GetPrompt { request } => {
            let _ = blood_mcp.reply_prompt_text(mut sess, request.id, .None, .User, "Explain 2+2")
        }
        _ => ()
    }
}?
```

## 3. Test End-to-End in Memory (`TestPair`)

Test both Modern (`2026-07-28`) and Legacy Handshake (`2025-11-25`) eras in milliseconds with zero I/O:

```blood
test "math-mcp E2E" {
    let .Ok(server) = try build_server() else { assert false; return }
    let pair = blood_mcp.TestPair.modern(move server) // or TestPair.handshake(move server)?
    let tools = pair.list_tools()?
    assert tools.len() == 1
    let out = pair.call_tool_structured<AddArgs, AddOut>(
        "add",
        AddArgs { a: 20, b: 22 },
        { call => blood_mcp.dispatch_structured<AddArgs, AddOut>(call) { a => AddOut { sum: a.a + a.b } } },
    )?
    assert out.sum == 42
}
```

## 4. Enforce Tool Policies (`PolicyRouter`)

Wrap tool calls with `PolicyRouter` for allowlists, denylists, read-only guards, call budgets, and audit logs:

```blood
let router = blood_mcp.PolicyRouter.new(blood_mcp.ToolPolicy.read_only())
let res = router.guard_tool(call, annotations) { c =>
    blood_mcp.dispatch_structured<AddArgs, AddOut>(c) { a => AddOut { sum: a.a + a.b } }
}
```

## 5. Call External MCP Servers (`linear struct StdioClient`)

`StdioClient` is a `linear struct`: Blood refuses to compile unless you explicitly call `client.close()` or `client.abort()`.

```blood
let cmd = std.sys.command("./notes-mcp")
let client = blood_mcp.StdioClient.connect_modern(cmd, "my-agent", "0.4.0")?
let tools = client.list_tools()?
let _ = client.close()?
```

## 6. Verification Checklist

Always run before finishing:

```sh
blood check
blood test --show-output
blood lint
```
