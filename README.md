# @promptsurface/mcp

> **Renamed to `@promptsurface/mcp`.** This package was published as `@doclight/mcp`; `@doclight/mcp` is deprecated and gets no new releases.
> Replace `@doclight/mcp` with `@promptsurface/mcp` in `package.json` and in your imports. Use withPromptSurface, getPromptSurfaceMcp and createPromptSurfaceMcp in place of the Doclight names.
> Keys that start with `aeok_` keep working; new keys start with `ps_`.

Automatic instrumentation for [MCP](https://modelcontextprotocol.io) servers via the PromptSurface Agent Observability SDK. Wraps `@promptsurface/node` with a `trackTool` convenience layer so each tool call is automatically timed and recorded without boilerplate.

## Install

```bash
npm install @promptsurface/mcp
```

## Compatibility

- `@modelcontextprotocol/sdk` `>=1.12.0` (tested against 1.29). Supported API: **`McpServer`** with `server.tool()` and `server.registerTool()`.
- `withPromptSurface` relies on `McpServer` internals (`_registeredTools`), so a future SDK major may need an update.
- The low-level `Server` class (`setRequestHandler`) is **not** auto-instrumented; use the manual quickstart below.
- Not wrapped: handlers swapped later via `registeredTool.update({ callback })` and task-based tools (`registerToolTask`).

## Before / after

```ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js"
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js"
import { withPromptSurface, getPromptSurfaceMcp } from "@promptsurface/mcp"

// Before — plain MCP server
const server = new McpServer({ name: "my-server", version: "1.0.0" })

// After — automatic instrumentation (+1 call)
withPromptSurface(server, {
  apiKey: process.env.PROMPTSURFACE_API_KEY!,
  projectId: process.env.PROMPTSURFACE_PROJECT_ID!,
})

// Tools registered before OR after withPromptSurface() are instrumented.
server.registerTool("my_tool", { description: "..." }, async () => ({
  content: [{ type: "text", text: "ok" }],
}))

await server.connect(new StdioServerTransport())

// You own shutdown: flush buffered events before exiting.
process.on("SIGINT", async () => {
  await getPromptSurfaceMcp(server)?.shutdown()
  process.exit(0)
})
```

`withPromptSurface` wraps tool handlers so every call records a session, its duration and its outcome. Handler arguments, return values, `this` and thrown errors are passed through unchanged, and telemetry failures never affect tool behavior. Calling `withPromptSurface` again on the same server is a no-op (no duplicate telemetry).

Outcome: a thrown error **or** an MCP result with `isError: true` is recorded as `failed`; otherwise `success`.

## Flush / shutdown ownership

`withPromptSurface` registers **no** process signal handlers and writes nothing to stdout, so it cannot corrupt the stdio JSON-RPC stream. The application owns lifecycle: call `getPromptSurfaceMcp(server)?.flush()` or `.shutdown()` (both never reject) before exit. With `createPromptSurfaceMcp` use `mcp.flush()` / `mcp.shutdown()`.

## Batch limits

The ingest backend accepts at most 500 events per batch. Each tool call emits about 3 events, so `transport.batchSize` (counted in events) must be `<= 500`; larger values throw a `RangeError`. These tool/session batches are separate from website telemetry sent by other PromptSurface SDKs.

## Manual quickstart (without `withPromptSurface`)

```ts
import { createPromptSurfaceMcp } from "@promptsurface/mcp"
import { Server } from "@modelcontextprotocol/sdk/server/index.js"
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js"
import { CallToolRequestSchema } from "@modelcontextprotocol/sdk/types.js"

const mcp = createPromptSurfaceMcp({
  apiKey: process.env.PROMPTSURFACE_API_KEY!,
  projectId: process.env.PROMPTSURFACE_PROJECT_ID!,
})

const server = new Server({ name: "my-mcp-server", version: "1.0.0" })

server.setRequestHandler(CallToolRequestSchema, async (request) => {
  const sessionId = mcp.startSession(request.params.name)
  try {
    const result = await mcp.trackTool(
      request.params.name,
      sessionId,
      () => runTool(request.params),
    )
    mcp.endSession(sessionId, "success")
    return result
  } catch (err) {
    mcp.endSession(sessionId, "failed")
    throw err
  }
})

const transport = new StdioServerTransport()
await server.connect(transport)

process.on("SIGINT", async () => {
  await mcp.shutdown()
  process.exit(0)
})
```

## API

### `getPromptSurfaceMcp(server)`

Returns the context attached by `withPromptSurface`, or `undefined`.

### `createPromptSurfaceMcp(config)`

Returns a `PromptSurfaceMcp` context. Lifecycle hooks are disabled by default so the MCP server process owns its own shutdown sequence. Pass `lifecycleHooks: true` to re-enable them.

| Method | Description |
| --- | --- |
| `startSession(goal?)` | Open a new session; returns `sessionId` |
| `endSession(sessionId, outcome)` | Close the session |
| `trackTool(name, sessionId, fn)` | Run `fn`, record duration + outcome |
| `flush()` | Flush buffered events immediately (never rejects) |
| `shutdown()` | Flush and close the transport (never rejects) |
| `client` | The underlying `PromptSurface` instance |

---

[Example MCP server →](https://github.com/promptsurface/promptsurface-example-mcp)

[Full documentation →](https://promptsurface.com/docs)

## Source and issues

- Source: https://github.com/promptsurface/sdk-mcp
- Issues: https://github.com/promptsurface/sdk-mcp/issues
