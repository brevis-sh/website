# MCP

> 把引擎变成智能体的工具：读取运行和日志、查询数据、调用 endpoint、触发 workflow 并发送事件，每一项都要凭带权限范围的 token。

*https://brevis.sh/zh/docs/mcp/ · brevis.sh docs (zh-CN)*

---

引擎在 `POST /mcp` 上提供 [Model Context Protocol](https://modelcontextprotocol.io)，因此智能体（Claude Code、Cursor，以及任何通过 HTTP 使用 MCP 的客户端）可以像 [Console](/zh/docs/console/index.md) 那样读取和操作 Brevis。

它是很薄的一层：**每个工具都是引擎自己的一条路由**，以操作者 `mcp:<token name>` 的身份调用。没有任何东西被实现两遍，智能体也做不了 Console 做不了的事。

## 三个开关

MCP 在你开启之前是关闭的，而且三者必须一致，智能体才能用到某个工具：

1. 引擎设置了 `BREVIS_MCP_FILE`，并且该文件开启了这个工具所属的**组**；
2. 调用方出示在 Console 中创建的 **MCP token**；
3. 该 token 的**权限范围**中包含这个组。

任何一项不满足，工具就不会被列出，调用它时的回答与不存在的工具相同。

## 组及其工具

| 组 | 工具 | 智能体用它做什么 |
|---|---|---|
| `workflows` | `list_workflows`, `get_workflow`, `get_workflow_graph` | 读取 workflow：调度、状态、已发布的 YAML、图 |
| `runs` | `list_runs`, `get_run`, `get_run_graph`, `get_run_log`, `get_overview`, `get_attention` | 读取运行及其 step、参数和日志，以及哪些正在失败或已经延迟 |
| `catalog` | `list_destinations`, `get_destination` | 读取每个目的地、由谁写入以及是否按时 |
| `streams` | `list_streams`, `get_stream`, `list_stream_metrics`, `get_stream_metrics`, `list_loads`, `get_load` | 读取 gateway 的 stream、它们的流量，以及加载数据的 step |
| `endpoints` | `list_endpoints`, `get_endpoint`, `list_endpoint_metrics`, `get_endpoint_metrics`, `endpoint_<api>_<name>` | 读取已发布的 endpoint，并**调用那些要求成为工具的 endpoint** |
| `sql` | `sql_tree`, `sql_describe`, `sql_query`, `sql_cost` | 浏览一个连接，并通过 `brevis-sql serve` 运行一条语句 |
| `sql_write` | （没有自己的工具） | 让 `sql_query` 可以访问接受写入的连接 |
| `trigger` | `trigger_workflow`, `cancel_run` | 启动一次运行，立即运行或针对过去的某个 slot，以及停止一次运行 |
| `schedule` | `pause_workflow`, `resume_workflow` | 暂停和恢复 workflow 的调度 |
| `ingest` | `ingest_<gateway>_<stream>` | **向那些要求成为工具的 stream 发送事件** |

前四个组只读取。智能体从不创建或编辑 workflow：那仍然是仓库和 `brevis publish` 的事。

## 开启它

编写这个文件，并让引擎指向它：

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

这个文件只在启动时读取一次，而且是严格读取：未知的键、未知的组，或在这个引擎中无法工作的组，都会让引擎停止启动，并指出是哪个键。开关里的拼写错误既不能被读成关闭，也不能被读成开启。没有 `BREVIS_MCP_FILE` 时，`/mcp` 返回 `404`。

## 创建 token

在 Console 中，**API 令牌 → 新建令牌 → MCP**：一个名称和至少一个权限范围。权限范围就是那十个组的名称。密钥只显示一次。

API 令牌页面会说明 MCP 服务器是否已开启、使用什么名称、开启了哪些组，并标出所属的组被文件关闭的权限范围。

MCP token 与 gateway 的 token 在同一个页面上轮换和吊销。**被吊销的 token 会在 30 秒内停止工作。** Console 的会话不是 MCP token，而 MCP token 除了 `/mcp` 之外什么也打不开。

## 连接客户端

传输就是普通的 HTTP：每条 JSON-RPC 2.0 消息对应一次 `POST /mcp`，并带有 `Authorization: Bearer <token>`。没有会话，没有流，也没有 OAuth 流程，所以必须把这个 header 告诉客户端。

```bash
export BREVIS_URL=https://brevis.example.com
export BREVIS_MCP_TOKEN=...   # from the console, shown once

curl -s "$BREVIS_URL/mcp" \
  -H "Authorization: Bearer $BREVIS_MCP_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Claude Code：

```bash
claude mcp add --transport http brevis "$BREVIS_URL/mcp" \
  --header "Authorization: Bearer $BREVIS_MCP_TOKEN"
```

其他任何客户端：它的 HTTP（或 "streamable HTTP"）服务器类型、URL `<console>/mcp`，以及同样的 header。支持的协议版本是 `2025-06-18`、`2025-03-26` 和 `2024-11-05`。

## 工具返回什么

Console 自己的界面收到的那份 JSON，以文本形式返回。任何回答都不会超过 `limits.max_response_bytes`：会超出的列表从末尾截断，并说明这一点（`"truncated": true`），这样智能体就会请求下一页或缩小筛选范围。

当工具背后的路由拒绝时，结果会带有 `isError: true` 和该路由自己的响应体：智能体读到的拒绝与人读到的相同。

## SQL

`sql_query` 通过 [`brevis-sql serve`](/zh/docs/sql/index.md) 运行一条语句，由它持有引擎不持有的数据仓库凭据。引擎既不运行也不读取这条语句。

:::warning 能否写入由连接决定，而不是由语句决定
没有 `sql_write` 的 token 无法访问任何接受写入的连接，**无论语句写的是什么**，`SELECT` 也不例外。引擎不会解析 SQL 来猜测它的意图。写入需要三样东西：文件中开启了 `sql_write`，token 的权限范围中有 `sql_write`，以及一个由其操作者开放写入的连接。
:::

## 作为工具的 endpoint

`brevis-sql-api` 的 endpoint 本来就具备工具的样子：一个名称、带类型的参数、一条预先准备好的只读查询、限制和缓存。当它的所有者在它自己的 YAML 中这样声明时，它就成为工具：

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

工具名是 `endpoint_<api>_<name>`，它的参数就是 endpoint 的参数，只需发布即可：无需重启。没有 `mcp:` 块的 endpoint 永远不是工具。

引擎用**自己的凭据**调用 API：设置了 `BREVIS_INTERNAL_TOKEN` 后，它为每个 API 派生一个凭据，而从这个引擎获取密钥的 API 会通过它本来就在同步的列表得知该凭据。没有人需要为引擎创建密钥。`BREVIS_ENDPOINTS_KEY` 设置后仍然优先，用于密钥不来自这个引擎的 API。

只有一个凭据，所以**每个智能体都以同一个 tenant 身份读取**：MCP token 选择的是哪些工具，从来不是哪个 tenant。这个 tenant 由 `BREVIS_ENDPOINTS_TENANT` 指定；未指定时，只有声明为 `tenant: none` 的 endpoint 才是工具。

## 运行和调度

`trigger_workflow`、`cancel_run`、`pause_workflow` 和 `resume_workflow` 就是 Console 按钮背后的路由，连同它们的拒绝：workflow 不接受的参数、不在 cron 上的 slot、没有调度的 workflow。

- **暂停和恢复会说明它们想要的状态。** 暂停两次只暂停一次；两者都不会反转状态。
- **是谁做的会被记录**为 `mcp:<token name>`：记在运行上，在它的触发方式旁边，也记在概览的动态里。
- **客户端会被告知每个工具的风险。** `cancel_run` 被标记为破坏性操作，所以会先询问人的客户端会在调用它之前询问。

## 作为工具的 stream

当所有者这样声明时，[gateway](/zh/docs/ingestion/index.md) 的 stream 就成为一个会写入的工具：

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

工具名是 `ingest_<gateway>_<stream>`。引擎在每个事件发出之前按 `input_schema` 校验它，然后像任何生产者一样把它发送到 stream：同样的标识、缓冲和 dead letter。

引擎只向操作者在 `BREVIS_GATEWAY_URLS` 中列出的 gateway 发送，和 endpoint 一样使用自己的凭据（`BREVIS_GATEWAY_KEY` 设置后仍然优先）。它从不跟随 manifest 中携带的地址。

## 它成为工具了吗？

`mcp:` 块只是请求，并不保证。控制台中 endpoint 的页面和 stream 的页面会说明各自的状态：工具的名称和能访问它的 scope，或者它没有被列出的原因。`get_endpoint` 和 `get_stream` 在 `mcp` 字段下给出同样的回答。

| 原因 | 含义 | 怎么办 |
|---|---|---|
| `mcp_off` | 引擎没有 `mcp.yml` | 设置 `BREVIS_MCP_FILE` |
| `group_off` | 文件把 `endpoints` 或 `ingest` 关着 | 打开该组 |
| `not_callable` | 引擎没有该 API 或 gateway 的地址 | 在 `BREVIS_ENDPOINTS_URLS` 或 `BREVIS_GATEWAY_URLS` 中列出 |
| `tenant_unset` | endpoint 是 `tenant: key`，而没有为引擎指定 tenant | 设置 `BREVIS_ENDPOINTS_TENANT` |
| `name_taken` | 另一个工具已经用了这个名称 | 重命名其中一个 |
| `name_too_long` | 名称超过 64 个字符 | 缩短 API 或 endpoint 的名称 |
| `refused` | 工具格式有误；页面会显示引擎的原话 | 修正它指出的问题 |

返回 `401` 且带有 `"code": "engine_key_refused"` 的调用，是 API 或 gateway 拒绝了**引擎的**凭据，而不是智能体的 token：该服务还没有同步密钥列表（启动后最多 30 秒），或者它的密钥不来自这个引擎。

## 记录了什么

每次工具调用都是一行日志（`mcp call`），包含 token、工具、结果、耗时以及参数的**名称**。参数的值不会写入日志，`sql_query` 的语句除外。

请求会在引擎的 `/metrics` 上按 token 计数，所以 Console 中 token 的页面会像 gateway 的 token 那样显示它的流量。
