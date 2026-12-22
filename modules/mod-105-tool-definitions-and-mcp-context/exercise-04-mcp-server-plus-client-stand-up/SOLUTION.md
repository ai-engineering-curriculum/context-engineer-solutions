# Exercise 04 — MCP Server + Client Stand-Up — Solution

## 1. Solution overview

Model Context Protocol (MCP) is the industry's open wire format for connecting LLM applications ("hosts") to external context sources and tool implementations ("servers"). Standing up a working client/server pair, end-to-end, is the fastest way to see how MCP factors the agent problem: the host owns the LLM; the server owns the tools, resources, and prompts; the client in the host owns the session plumbing.

This exercise produces a runnable reference stack:

- A minimal MCP server (`orders-server`) with one tool (`search_orders`), one resource (`orders://{id}`), and one prompt template (`summarize_order`).
- A minimal MCP client embedded in a tiny host that calls the server over the recommended **stdio** transport, lists the server's capabilities, invokes the tool, and renders the server's result into the LLM envelope using the shape built in exercise-03.
- A capability-negotiation walk-through that matches the MCP spec's `initialize` → `initialized` handshake.
- A short security section calling out the hard-earned lessons: allowlists, prompt-injection surface, logging, and consent.

The implementation uses the official **`mcp` Python SDK**, which is the reference client/server library maintained by the MCP project. The same shape is available in TypeScript via `@modelcontextprotocol/sdk`.

## 2. Worked answer / implementation

### 2.1 Project layout

```
exercise-04/
├── pyproject.toml
├── orders_server/
│   ├── __init__.py
│   └── server.py           # stdio server: tool + resource + prompt
├── orders_host/
│   ├── __init__.py
│   └── host.py             # host with embedded MCP client + LLM call
└── tests/
    ├── test_server.py      # in-process test using the SDK's test harness
    └── test_host.py        # host calls server over stdio, asserts result envelope
```

### 2.2 Dependencies

```
mcp>=1.0           # official Python MCP SDK
pydantic>=2.6
pytest>=8
pytest-asyncio>=0.23
```

Pin to a specific minor at check-in: MCP is a young spec and SDK versions move. Verify each pin against the MCP releases page before upgrading.

### 2.3 The server (`orders_server/server.py`)

Uses the SDK's `FastMCP` helper, which is the ergonomic wrapper over the lower-level `Server` class. Tools, resources, and prompts are registered with decorators.

```python
from __future__ import annotations

from typing import Any

from mcp.server.fastmcp import FastMCP


app = FastMCP("orders-server")

# ----- Fake store -----
ORDERS: dict[str, dict[str, Any]] = {
    "42": {"id": "42", "customer": "jane@example.com", "status": "shipped",
           "placed": "2026-11-29", "total_usd": 129.00},
    "77": {"id": "77", "customer": "zed@example.com",  "status": "cancelled",
           "placed": "2026-12-01", "total_usd":  15.00},
}


# ----- Tool -----
@app.tool(
    name="search_orders",
    description=(
        "Search the orders database by free-text query and/or status. "
        "Use this when the user asks about order state, history, or shipment. "
        "Returns at most 20 rows ordered by most recent first."
    ),
)
def search_orders(query: str, status: str | None = None, limit: int = 10) -> dict[str, Any]:
    """Return matching orders.

    Args:
        query: Free-text search over id, customer, or address. Required.
        status: One of pending|paid|shipped|delivered|cancelled|refunded.
        limit: 1–20; capped at 20.
    """
    if not query:
        raise ValueError("query is required")
    limit = max(1, min(int(limit), 20))
    allowed = {"pending", "paid", "shipped", "delivered", "cancelled", "refunded"}
    if status is not None and status not in allowed:
        raise ValueError(f"status must be one of {sorted(allowed)}")

    q = query.lower()
    rows = [o for o in ORDERS.values()
            if q in o["id"].lower() or q in o["customer"].lower()]
    if status:
        rows = [o for o in rows if o["status"] == status]
    rows.sort(key=lambda o: o["placed"], reverse=True)
    return {"items": rows[:limit], "count": min(len(rows), limit)}


# ----- Resource -----
# URI template; the SDK extracts {id} and injects it into the handler.
@app.resource("orders://{id}")
def read_order(id: str) -> str:
    row = ORDERS.get(id)
    if not row:
        raise FileNotFoundError(f"order {id} not found")
    # Resource contents are text (or binary) blobs; return a canonical JSON serialisation.
    import json
    return json.dumps(row, indent=2, sort_keys=True)


# ----- Prompt template -----
@app.prompt(name="summarize_order")
def summarize_order(order_id: str) -> str:
    """Prompt template the host can render into a user message."""
    return (
        "You are a terse support agent. Summarise the order below in one sentence. "
        "Cite the status and placed-on date.\n\n"
        f"Read order from resource `orders://{order_id}` before answering."
    )


if __name__ == "__main__":
    # stdio transport is the MCP recommendation for local, same-host integrations.
    app.run(transport="stdio")
```

Notes on what the SDK is doing for you:

- The tool decorator introspects the Python function's type hints and docstring to build the MCP tool's `inputSchema` (JSON Schema) and `description`.
- The resource decorator wires a URI template to a handler and advertises the resource under `resources/list`.
- The prompt decorator exposes a reusable, named prompt template under `prompts/list`.
- `app.run(transport="stdio")` starts the JSON-RPC 2.0 message loop over stdin/stdout, which is the MCP spec's stdio transport.

### 2.4 The host (`orders_host/host.py`)

The host owns the LLM, starts the server as a subprocess, drives the MCP session, and renders the server's reply into a tool-result envelope the model consumes.

```python
from __future__ import annotations

import asyncio
import json
import sys
from contextlib import AsyncExitStack

from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client


async def run(user_prompt: str) -> None:
    server_cmd = [sys.executable, "-m", "orders_server.server"]
    params = StdioServerParameters(command=server_cmd[0], args=server_cmd[1:])

    async with AsyncExitStack() as stack:
        read, write = await stack.enter_async_context(stdio_client(params))
        session: ClientSession = await stack.enter_async_context(ClientSession(read, write))

        # 1. Capability negotiation.
        init_result = await session.initialize()
        print("server:", init_result.serverInfo)
        print("capabilities:", init_result.capabilities)

        # 2. Discover what the server offers.
        tools     = (await session.list_tools()).tools
        resources = (await session.list_resources()).resources
        prompts   = (await session.list_prompts()).prompts
        print("tools:",     [t.name for t in tools])
        print("resources:", [r.uri for r in resources])
        print("prompts:",   [p.name for p in prompts])

        # 3. Call the tool the LLM would have selected for this prompt.
        #    In a real host, the LLM makes this call; here we inline the selection
        #    to keep the example focused on MCP.
        tool_result = await session.call_tool(
            "search_orders",
            arguments={"query": "42"},
        )

        # 4. Render into the exercise-03 result envelope.
        envelope = render_envelope("search_orders", tool_result)
        print(envelope)


def render_envelope(tool_name: str, call_result) -> str:
    """Translate the MCP `CallToolResult` into the provider-agnostic envelope."""
    if call_result.isError:
        return json.dumps({
            "status": "error",
            "tool_name": tool_name,
            "error": {"code": "upstream_dependency",
                      "message": _text(call_result.content)},
            "retryable": True,
            "duration_ms": 0,
            "schema_version": "1.0",
        })
    # Prefer MCP's structuredContent when present; fall back to parsing text content.
    data = getattr(call_result, "structuredContent", None) or _parse_json(_text(call_result.content))
    return json.dumps({
        "status": "ok",
        "tool_name": tool_name,
        "data": data,
        "retryable": False,
        "duration_ms": 0,
        "schema_version": "1.0",
    })


def _text(content) -> str:
    # content is a list of TextContent / ImageContent / etc.
    parts = []
    for c in content:
        if getattr(c, "type", None) == "text":
            parts.append(c.text)
    return "\n".join(parts)


def _parse_json(text: str):
    try:
        return json.loads(text)
    except Exception:
        return {"raw": text}


if __name__ == "__main__":
    asyncio.run(run("Where is order 42?"))
```

Run end-to-end:

```bash
python -m orders_host.host
```

Expected output (abridged):

```
server: serverInfo(name='orders-server', version='...')
capabilities: ServerCapabilities(tools=..., resources=..., prompts=...)
tools: ['search_orders']
resources: ['orders://{id}']
prompts: ['summarize_order']
{"status": "ok", "tool_name": "search_orders", "data": {"items": [{"id": "42", ...}], "count": 1}, "retryable": false, ...}
```

### 2.5 Capability negotiation — what `initialize` actually does

The client and server exchange versions and capability flags before any other request. The MCP spec defines this as the first handshake over the transport.

| Step | Direction | Message | Purpose |
|---|---|---|---|
| 1 | client → server | `initialize` request with `protocolVersion`, `clientInfo`, `capabilities` | Advertise what the client supports (sampling? roots?). |
| 2 | server → client | `initialize` result with `protocolVersion`, `serverInfo`, `capabilities` | Advertise what the server supports (tools? resources? prompts? subscribe to list changes?). |
| 3 | client → server | `notifications/initialized` | Confirms the handshake. Nothing else may be sent before this. |
| 4 | either | `tools/list`, `resources/list`, `prompts/list`, `tools/call`, ... | The session is open; discovery and calls flow normally. |

Breaking rule 3 is the most common bug when hand-writing an MCP client — the SDK handles it for you, but if you ever drop to the raw JSON-RPC level, send the `notifications/initialized` before anything else.

### 2.6 The three primitives, side-by-side

| Primitive | Server advertises via | Client fetches via | Semantics |
|---|---|---|---|
| **Tool** | `tools/list` | `tools/call` | A side-effectful action the model may invoke with structured arguments. Result envelope is a `CallToolResult`. |
| **Resource** | `resources/list` (+ `resources/templates/list` for URI templates) | `resources/read` | Read-only content identified by a URI. Host decides whether to inline into context or hand to the model as a reference. |
| **Prompt** | `prompts/list` | `prompts/get` | A reusable, named prompt template with arguments. The server owns the template; the host renders it as a message. |

Using the right primitive is the design choice: `search_orders` is a **tool** because it is action-shaped; `orders://{id}` is a **resource** because it is content-shaped; `summarize_order` is a **prompt** because it is a reusable instruction the server authors on behalf of the host.

### 2.7 Tests

```python
# tests/test_server.py — in-process test, no stdio, no subprocess.
import pytest

from orders_server.server import app, search_orders, read_order


def test_search_orders_requires_query():
    with pytest.raises(ValueError):
        search_orders(query="")


def test_search_orders_hits_known_id():
    out = search_orders(query="42")
    assert out["count"] == 1
    assert out["items"][0]["id"] == "42"


def test_search_orders_rejects_bad_status():
    with pytest.raises(ValueError):
        search_orders(query="42", status="SHIPPED")


def test_resource_round_trip():
    import json
    body = read_order("42")
    parsed = json.loads(body)
    assert parsed["status"] == "shipped"


def test_resource_not_found():
    with pytest.raises(FileNotFoundError):
        read_order("missing")
```

```python
# tests/test_host.py — spawns the server as a subprocess over stdio.
import asyncio
import sys

import pytest
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client


@pytest.mark.asyncio
async def test_host_can_initialize_and_call_tool():
    params = StdioServerParameters(
        command=sys.executable, args=["-m", "orders_server.server"]
    )
    async with stdio_client(params) as (read, write):
        async with ClientSession(read, write) as session:
            init = await session.initialize()
            assert init.serverInfo.name == "orders-server"

            tools = (await session.list_tools()).tools
            assert any(t.name == "search_orders" for t in tools)

            result = await session.call_tool(
                "search_orders", arguments={"query": "42"}
            )
            assert result.isError is False
```

## 3. Validation steps

1. **Server boots and advertises.** `python -m orders_server.server` starts without error. Driving it from the SDK's inspector (`npx @modelcontextprotocol/inspector python -m orders_server.server`) renders the three primitives in the UI.
2. **Capability handshake passes.** `test_host_can_initialize_and_call_tool` passes — `initialize` returns a `serverInfo.name` and `capabilities` matching the server's registrations.
3. **Tool invocation is round-trip clean.** Calling `search_orders(query="42")` via the client returns a `CallToolResult` with `isError=False` and a `structuredContent` or JSON `TextContent` matching the server's in-process function output.
4. **Resource read.** `resources/read` on `orders://42` returns the serialised JSON for the known record; `orders://missing` returns an error.
5. **Prompt get.** `prompts/get` for `summarize_order` with `{"order_id": "42"}` returns a prompt message array the host can route into its LLM envelope.
6. **Transport conformance.** If the server is driven over raw stdio (no SDK), sending any request before `notifications/initialized` returns an error; sending it after succeeds. (SDK-driven clients handle this; raw tests should verify it.)
7. **Envelope rendering.** The host's `render_envelope` for a tool error and a tool success both produce objects that pass the `ToolResult` schema from exercise-03.
8. **Allowlist test.** The host rejects a server-advertised tool whose name is not on the host's allowlist — even if the server advertises `delete_all_orders`, the host must not expose it to the LLM.

## 4. Rubric / review checklist

| Criterion | Weight | Passing bar |
|---|---|---|
| Server exposes tool, resource, and prompt | 15% | All three primitives registered and discoverable. |
| Tool has a hardened definition | 10% | Specific name, action verb + object, docstring expanded into `description`, type hints become `inputSchema`, bounds on `limit`, enum enforced for `status`. |
| Resource uses a URI template | 5% | `orders://{id}` registered as a template; `resources/read` on a concrete URI succeeds. |
| Prompt template takes arguments | 5% | `summarize_order(order_id: str)` is listed by `prompts/list` and retrievable by `prompts/get`. |
| Host uses the MCP client to discover and call | 15% | `initialize` → `list_*` → `call_tool` sequence present in the host code. |
| Capability handshake documented and tested | 10% | §2.5 table reproduced; integration test asserts `initialize` succeeds and server advertises expected capabilities. |
| Result rendered into the exercise-03 envelope | 15% | Both success and error `CallToolResult` translate correctly. |
| Tests cover server unit, host-stdio integration, and error paths | 15% | §2.7 or equivalent; includes a negative case per primitive. |
| Security notes | 5% | Allowlist, prompt-injection surface, consent, and logging each called out with a mitigation (§5 bullets). |
| References to the MCP spec and SDK | 5% | Spec URLs cited; SDK pinned to a specific version. |

Threshold: **80%**. A submission that implements only a tool (no resource, no prompt) fails — the exercise is about the shape of MCP, not just function calling.

## 5. Common mistakes

- Treating MCP as "function calling with extra steps." Resources and prompts are the point — they are how servers ship context *and* reusable instructions, not just actions.
- Skipping `notifications/initialized`. Raw-JSON clients that blast `tools/list` immediately after `initialize` see an error and conclude "MCP is broken." The spec is explicit: no other traffic before `initialized`.
- Serving a server to an LLM without a host-side allowlist. A third-party MCP server can advertise any tool it wants, including destructive ones. The host, not the server, decides what the model sees — this is a direct application of OWASP LLM08 Excessive Agency.
- Forgetting the prompt-injection surface in resources. A resource whose contents are user-controlled (a wiki page, an email body) will land in the model's context as if trusted. Label it in the envelope and keep it out of system persona (OWASP LLM01 Prompt Injection).
- Running `app.run(transport="stdio")` and pointing a remote host at the same process over the network. stdio is for local co-processes; HTTP/SSE transports exist for remote servers — pick the right one per deployment.
- Returning tool results as free-text summaries. The model loses the ability to validate; the host loses the ability to attribute. Keep results structured (§2.4) and let the model synthesize on top.
- Pinning to `mcp>=0.0.*`. The protocol is young; minor versions can move. Pin to a specific minor and bump intentionally.
- Not logging tool calls. The host should write a session log of every `tools/call` with arguments and result shape, redacted of PII, for audit and incident response — this is a Measure/Manage activity under NIST AI RMF.

## 6. References

- Model Context Protocol — specification — <https://modelcontextprotocol.io/specification> (lifecycle, transports, JSON-RPC 2.0 base).
- MCP — Tools — <https://modelcontextprotocol.io/specification/server/tools> (`tools/list`, `tools/call`, `CallToolResult`, `inputSchema`).
- MCP — Resources — <https://modelcontextprotocol.io/specification/server/resources> (`resources/list`, `resources/read`, URI templates).
- MCP — Prompts — <https://modelcontextprotocol.io/specification/server/prompts> (`prompts/list`, `prompts/get`, argument schema).
- MCP — Transports — <http://web.archive.org/web/20251210050911/http://web.archive.org/web/20251210050911/https://modelcontextprotocol.io/specification/basic/transports> (stdio and HTTP/SSE shapes).
- MCP — Python SDK — <https://github.com/modelcontextprotocol/python-sdk> (`FastMCP`, `ClientSession`, `stdio_client`).
- MCP — Inspector — <https://github.com/modelcontextprotocol/inspector> (interactive capability discovery).
- JSON-RPC 2.0 — <https://www.jsonrpc.org/specification> (transport-level semantics).
- OWASP Top 10 for LLM Applications — <https://genai.owasp.org/llm-top-10/> (LLM01 Prompt Injection via resources; LLM07 Insecure Plugin Design; LLM08 Excessive Agency).
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/>.
- MITRE ATLAS — <https://atlas.mitre.org/> (techniques against LLM systems that abuse tool/resource surfaces).
- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework> (session logging and per-call audit as **Manage** controls).
