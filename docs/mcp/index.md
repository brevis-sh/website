# MCP

> The engine as tools for an agent: read runs and logs, query data, call endpoints, trigger workflows and send events, each behind a token with scopes.

*https://brevis.sh/docs/mcp/ · brevis.sh docs (en-US)*

---

The engine serves the [Model Context Protocol](https://modelcontextprotocol.io) on `POST /mcp`, so an agent (Claude Code, Cursor, anything that speaks MCP over HTTP) reads and operates Brevis the way the [console](/docs/console/index.md) does.

It is a thin layer: **every tool is one of the engine's own routes**, called as the operator `mcp:<token name>`. Nothing is implemented twice, and an agent can do nothing the console cannot.

## Three switches

MCP is off until you turn it on, and all three must agree before an agent reaches a tool:

1. the engine has `BREVIS_MCP_FILE`, and that file turns the tool's **group** on;
2. the caller presents an **MCP token** minted in the console;
3. that token carries the group as one of its **scopes**.

A tool that fails any of them is not listed, and answers as a tool that does not exist.

## The groups and their tools

| group | tools | what an agent does with it |
|---|---|---|
| `workflows` | `list_workflows`, `get_workflow`, `get_workflow_graph` | reads the workflows: schedule, state, the published YAML, the graph |
| `runs` | `list_runs`, `get_run`, `get_run_graph`, `get_run_log`, `get_overview`, `get_attention` | reads runs, their steps, params and logs, and what is failing or late |
| `catalog` | `list_destinations`, `get_destination` | reads every destination, who writes it and whether it is on time |
| `streams` | `list_streams`, `get_stream`, `list_stream_metrics`, `get_stream_metrics`, `list_loads`, `get_load` | reads the gateway's streams, their volume, and the steps that load data |
| `endpoints` | `list_endpoints`, `get_endpoint`, `list_endpoint_metrics`, `get_endpoint_metrics`, `endpoint_<api>_<name>` | reads the published endpoints and **calls the ones that asked to be a tool** |
| `sql` | `sql_tree`, `sql_describe`, `sql_query`, `sql_cost` | explores a connection and runs a statement through `brevis-sql serve` |
| `sql_write` | (no tool of its own) | lets `sql_query` reach a connection that accepts writes |
| `trigger` | `trigger_workflow`, `cancel_run` | starts a run, now or for a past slot, and stops one |
| `schedule` | `pause_workflow`, `resume_workflow` | pauses and resumes a workflow's schedule |
| `ingest` | `ingest_<gateway>_<stream>` | **sends events to the streams that asked to be a tool** |

The first four groups only read. An agent never creates or edits a workflow: that stays a repository and `brevis publish`.

## Turn it on

Write the file and point the engine at it:

```yaml
# mcp.yml
name: brevis            # the server's name, as a client shows it

instructions: |         # optional: told to the agent when it connects
  Prefer a declared endpoint over ad-hoc SQL.

tools:                  # a group that is absent is off
  workflows: true
  runs: true
  catalog: true
  streams: true
  endpoints: false      # needs BREVIS_ENDPOINTS_URLS
  sql: false            # needs BREVIS_SQL_SERVE_URL
  sql_write: false      # needs sql
  trigger: false
  schedule: false
  ingest: false         # needs BREVIS_GATEWAY_URLS

limits:
  max_response_bytes: 256KiB
```

```bash
BREVIS_MCP_FILE=/etc/brevis/mcp.yml
```

The file is read once, at start, and strictly: an unknown key, an unknown group, or a group that cannot work in this engine stops the engine with the key named. A typo in a switch must read neither as off nor as on. Without `BREVIS_MCP_FILE`, `/mcp` answers `404`.

## Mint a token

In the console, **API tokens → New token → MCP**: a name and at least one scope. The scopes are the ten group names. The secret is shown once.

The API tokens page says whether the MCP server is on, under which name and with which groups, and marks the scopes whose group the file keeps off.

An MCP token is rotated and revoked on the same page as a gateway's. **A revoked token stops working within 30 seconds.** A console session is not an MCP token, and an MCP token opens nothing but `/mcp`.

## Connect a client

The transport is plain HTTP: one `POST /mcp` per JSON-RPC 2.0 message, with `Authorization: Bearer <token>`. There is no session, no stream and no OAuth flow, so a client must be told the header.

```bash
export BREVIS_URL=https://brevis.example.com
export BREVIS_MCP_TOKEN=...   # from the console, shown once

curl -s "$BREVIS_URL/mcp" \
  -H "Authorization: Bearer $BREVIS_MCP_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Claude Code:

```bash
claude mcp add --transport http brevis "$BREVIS_URL/mcp" \
  --header "Authorization: Bearer $BREVIS_MCP_TOKEN"
```

Any other client: its HTTP (or "streamable HTTP") server type, the URL `<console>/mcp`, and the same header. The protocol versions spoken are `2025-06-18`, `2025-03-26` and `2024-11-05`.

## What a tool answers

The JSON the console's own screen receives, as text. No answer goes over `limits.max_response_bytes`: a list that would is cut from the end and says so (`"truncated": true`), so the agent asks for the next page or narrows the filter.

When the route behind a tool refuses, the result carries `isError: true` and the route's own body: the agent reads the same refusal a person would.

## SQL

`sql_query` runs one statement through [`brevis-sql serve`](/docs/sql/index.md), which holds the warehouse credential the engine does not. The engine neither runs nor reads the statement.

:::warning Writes are decided by the connection, not by the statement
A token without `sql_write` is kept off any connection that accepts writes, **whatever the statement says**, a `SELECT` included. The engine does not parse SQL to guess its intent. Writing takes three things: `sql_write` on in the file, `sql_write` among the token's scopes, and a connection its operator opened to writes.
:::

## Endpoints as tools

An endpoint of `brevis-sql-api` is already what a tool is: a name, typed parameters, a prepared read-only query, limits and a cache. It becomes a tool when its owner says so, in its own YAML:

```yaml
endpoints:
  - name: clicks
    path: /v1/clicks
    mcp:
      description: Clicks per day for one campaign. Use it for trend questions.
    params:
      campaign: {type: string, max_len: 64, required: true, description: Campaign slug.}
    sql_file: endpoints/clicks.sql
```

The tool is `endpoint_<api>_<name>`, its arguments are the endpoint's parameters, and publishing is all it takes: no restart. An endpoint with no `mcp:` block is never a tool.

The engine calls the API with **a credential of its own**: with `BREVIS_INTERNAL_TOKEN` set, it derives one per API, and an API that takes its keys from this engine learns it in the list it already syncs. Nobody mints a key for the engine. `BREVIS_ENDPOINTS_KEY` still wins when set, for an API whose keys are not this engine's.

One credential, so **every agent reads as one tenant**: an MCP token chooses which tools, never which tenant. `BREVIS_ENDPOINTS_TENANT` names it; with none named, only endpoints declared `tenant: none` are tools.

## Runs and schedules

`trigger_workflow`, `cancel_run`, `pause_workflow` and `resume_workflow` are the routes behind the console's buttons, with their refusals: a parameter the workflow does not take, a slot off the cron, a workflow with no schedule.

- **Pause and resume say the state they want.** Pausing twice pauses once; neither ever inverts.
- **Who did it is recorded** as `mcp:<token name>`: on the run, beside its trigger, and in the overview's feed.
- **The client is told what each one risks.** `cancel_run` is marked destructive, so a client that asks a person first asks before it.

## Streams as tools

A [gateway](/docs/ingestion/index.md) stream becomes a tool that writes when its owner says so:

```yaml
streams:
  - name: events
    path: /v1/events
    format: json
    mcp:
      description: Record one product event. Use it only when asked to log one.
      input_schema:                 # optional: the shape of one event
        type: object
        required: [name]
        properties:
          name: {type: string}
```

The tool is `ingest_<gateway>_<stream>`. The engine holds each event to `input_schema` before it leaves, then posts it to the stream as any producer does: the same identity, buffer and dead letter.

The engine posts only to the gateways the operator listed in `BREVIS_GATEWAY_URLS`, with a credential of its own, as for the endpoints (`BREVIS_GATEWAY_KEY` still wins when set). It never follows an address a manifest carries.

## Is it a tool?

An `mcp:` block asks; it does not guarantee. The endpoint's and the stream's page in the console say where each one stands: the tool's name and the scope that reaches it, or why it is not listed. `get_endpoint` and `get_stream` answer the same under `mcp`.

| reason | what it means | what to do |
|---|---|---|
| `mcp_off` | the engine has no `mcp.yml` | set `BREVIS_MCP_FILE` |
| `group_off` | the file keeps `endpoints` or `ingest` off | turn the group on |
| `not_callable` | the engine has no address for the API or the gateway | list it in `BREVIS_ENDPOINTS_URLS` or `BREVIS_GATEWAY_URLS` |
| `tenant_unset` | the endpoint is `tenant: key` and no tenant is named for the engine | set `BREVIS_ENDPOINTS_TENANT` |
| `name_taken` | another tool already has the name | rename one of them |
| `name_too_long` | the name is over 64 characters | shorten the API's or the endpoint's name |
| `refused` | the tool is malformed; the page shows the engine's words | fix what it names |

A call that answers `401` with `"code": "engine_key_refused"` is the API or the gateway refusing the **engine's** credential, never the agent's token: it has not synced its key list yet (up to 30 seconds after a start), or its keys are not this engine's.

## What is recorded

Every tool call is one log line (`mcp call`) with the token, the tool, the outcome, the time it took and the **names** of the arguments. Values are not logged, except the statement of `sql_query`.

Requests are counted per token on the engine's `/metrics`, so a token's page in the console shows its traffic like a gateway token's.
