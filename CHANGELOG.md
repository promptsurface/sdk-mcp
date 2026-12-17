## Unreleased

## 0.2.0

### Minor Changes

- 3f3a3c3: Renamed from `@doclight/mcp` to `@promptsurface/mcp` (Doclight is now PromptSurface). Use withPromptSurface, getPromptSurfaceMcp and createPromptSurfaceMcp in place of the Doclight names. The default ingest endpoint is now `https://ingest.promptsurface.com`; the old host keeps being served.

- `withDoclight` is idempotent per server, skips non-function handlers, preserves `this`/arguments/results/errors and isolates telemetry failures.
- MCP `isError: true` results are recorded as `failed`; error messages are never captured (class name only).
- Added `getDoclightMcp(server)` for flush/shutdown ownership; `flush()`/`shutdown()` never reject.
- `createDoclightMcp` rejects `transport.batchSize` above the 500-event ingest limit.
- Peer range tightened to `@modelcontextprotocol/sdk >=1.12.0`; README now documents `McpServer` only.
