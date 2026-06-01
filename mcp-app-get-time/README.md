# Get Time — MCP App

A minimal [MCP App](https://modelcontextprotocol.io/) that displays the current
server time in an interactive UI. Built following the official
[Build an MCP App](https://modelcontextprotocol.io/) guide.

MCP Apps combine an MCP **tool** with an MCP **resource**: the tool returns data
and references a `ui://` resource, which the host renders in a sandboxed iframe.
The UI talks back to the server over the MCP App bridge.

## What it does

- Registers a `get-time` tool that returns the current server time (ISO 8601).
- Serves a bundled HTML UI as a `ui://get-time/mcp-app.html` resource.
- The UI displays the time pushed by the host when the tool is first called, and
  a **Get Server Time** button that proactively calls the tool again on demand.

## Project layout

```
mcp-app-get-time/
├── package.json        # scripts + dependencies
├── tsconfig.json       # TypeScript config (server + UI)
├── vite.config.ts      # bundles the UI into a single HTML file
├── server.ts           # MCP server: registers the tool + UI resource
├── mcp-app.html        # UI entry point
└── src/
    └── mcp-app.ts       # UI logic (uses the ext-apps App bridge)
```

## Prerequisites

- Node.js 18 or higher.

## Install

```bash
npm install
```

## Build & run

```bash
npm run build    # bundle the UI into dist/mcp-app.html
npm run serve    # start the MCP server on http://localhost:3001/mcp
```

Or do both at once:

```bash
npm start
```

> The UI must be built before serving — the server reads `dist/mcp-app.html` when
> a host requests the UI resource.

## Verifying it works

With the server running, you can exercise it directly over HTTP:

```bash
# List tools
curl -s -X POST http://localhost:3001/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'

# Call the get-time tool
curl -s -X POST http://localhost:3001/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"get-time","arguments":{}}}'
```

## Testing in a host

To see the UI actually render, you need an MCP host that supports MCP Apps:

- **Claude (web / desktop):** expose the local server with a tunnel
  (`npx cloudflared tunnel --url http://localhost:3001`) and add the generated
  URL as a custom connector. (Custom connectors require a paid Claude plan.)
- **basic-host:** the
  [`ext-apps`](https://github.com/modelcontextprotocol/ext-apps) repository ships
  a test host. From `ext-apps/examples/basic-host/`, run
  `SERVERS='["http://localhost:3001/mcp"]' npm start` and open
  `http://localhost:8080`.

## How it fits together

- `server.ts` uses `registerAppTool` to declare the tool with
  `_meta.ui.resourceUri`, and `registerAppResource` to serve the bundled HTML
  with the `text/html;profile=mcp-app` MIME type.
- `src/mcp-app.ts` creates an `App`, calls `app.connect()` to handshake with the
  host, handles the initial result via `app.ontoolresult`, and calls
  `app.callServerTool()` when the button is clicked.

See the [API documentation](https://apps.extensions.modelcontextprotocol.io/api/)
for the full `App` surface.
