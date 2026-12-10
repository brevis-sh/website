# MCP

> 에이전트를 위한 도구로서의 엔진입니다. run과 로그를 읽고, 데이터를 조회하고, 엔드포인트를 호출하고, workflow를 트리거하고, 이벤트를 보냅니다. 모두 스코프가 있는 토큰 뒤에 있습니다.

*https://brevis.sh/ko/docs/mcp/ · brevis.sh docs (ko)*

---

엔진은 `POST /mcp`에서 [Model Context Protocol](https://modelcontextprotocol.io)을 제공합니다. 그래서 에이전트(Claude Code, Cursor, HTTP로 MCP를 말하는 무엇이든)는 [Console](/ko/docs/console/index.md)과 같은 방식으로 Brevis를 읽고 조작합니다.

이것은 얇은 계층입니다. **모든 도구는 엔진 자체의 라우트 중 하나**이며, 운영자 `mcp:<token name>`으로 호출됩니다. 두 번 구현된 것은 없고, 에이전트는 Console이 할 수 없는 일을 아무것도 할 수 없습니다.

## 스위치 세 개

MCP는 켜기 전까지 꺼져 있으며, 에이전트가 도구에 도달하려면 세 가지가 모두 맞아야 합니다.

1. 엔진에 `BREVIS_MCP_FILE`이 있고, 그 파일이 도구의 **그룹**을 켭니다.
2. 호출자가 Console에서 발급한 **MCP 토큰**을 제시합니다.
3. 그 토큰이 **스코프** 중 하나로 그 그룹을 가집니다.

이 중 하나라도 충족하지 못한 도구는 목록에 나오지 않으며, 존재하지 않는 도구로 응답합니다.

## 그룹과 그 도구

| 그룹 | 도구 | 에이전트가 그것으로 하는 일 |
|---|---|---|
| `workflows` | `list_workflows`, `get_workflow`, `get_workflow_graph` | workflow를 읽습니다. 스케줄, 상태, 게시된 YAML, 그래프 |
| `runs` | `list_runs`, `get_run`, `get_run_graph`, `get_run_log`, `get_overview`, `get_attention` | run과 그 step, 매개변수, 로그, 그리고 무엇이 실패하거나 늦고 있는지 읽습니다 |
| `catalog` | `list_destinations`, `get_destination` | 모든 목적지와, 누가 거기에 쓰는지, 제때 갱신되는지 읽습니다 |
| `streams` | `list_streams`, `get_stream`, `list_stream_metrics`, `get_stream_metrics`, `list_loads`, `get_load` | 게이트웨이의 stream, 그 볼륨, 데이터를 적재하는 step을 읽습니다 |
| `endpoints` | `list_endpoints`, `get_endpoint`, `list_endpoint_metrics`, `get_endpoint_metrics`, `endpoint_<api>_<name>` | 게시된 엔드포인트를 읽고 **도구가 되기를 요청한 것을 호출합니다** |
| `sql` | `sql_tree`, `sql_describe`, `sql_query`, `sql_cost` | 연결을 탐색하고 `brevis-sql serve`를 통해 문장을 실행합니다 |
| `sql_write` | (자체 도구 없음) | `sql_query`가 쓰기를 허용하는 연결에 도달할 수 있게 합니다 |
| `trigger` | `trigger_workflow`, `cancel_run` | 지금 또는 과거 slot에 대해 run을 시작하고, run을 중지합니다 |
| `schedule` | `pause_workflow`, `resume_workflow` | workflow의 스케줄을 일시중지하고 재개합니다 |
| `ingest` | `ingest_<gateway>_<stream>` | **도구가 되기를 요청한 stream에 이벤트를 보냅니다** |

처음 네 그룹은 읽기만 합니다. 에이전트는 workflow를 만들거나 편집하지 않습니다. 그것은 여전히 저장소와 `brevis publish`의 일입니다.

## 켜기

파일을 작성하고 엔진이 그 파일을 가리키게 합니다.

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

파일은 시작할 때 한 번, 엄격하게 읽습니다. 알 수 없는 키, 알 수 없는 그룹, 또는 이 엔진에서 동작할 수 없는 그룹이 있으면 엔진은 그 키의 이름을 알리며 멈춥니다. 스위치의 오타는 꺼짐으로도 켜짐으로도 읽혀서는 안 됩니다. `BREVIS_MCP_FILE`이 없으면 `/mcp`는 `404`로 응답합니다.

## 토큰 발급

Console에서 **API 토큰 → 새 토큰 → MCP**로 갑니다. 이름 하나와 스코프 하나 이상이 필요합니다. 스코프는 열 개의 그룹 이름입니다. 시크릿은 한 번만 표시됩니다.

API 토큰 페이지는 MCP 서버가 켜져 있는지, 어떤 이름과 어떤 그룹으로 켜져 있는지 알려 주고, 파일이 그룹을 꺼 둔 스코프를 표시합니다.

MCP 토큰은 게이트웨이의 토큰과 같은 페이지에서 교체하고 폐기합니다. **폐기된 토큰은 30초 안에 동작을 멈춥니다.** Console 세션은 MCP 토큰이 아니며, MCP 토큰은 `/mcp` 외에는 아무것도 열지 못합니다.

## 클라이언트 연결

전송 방식은 일반 HTTP입니다. JSON-RPC 2.0 메시지 하나마다 `POST /mcp` 한 번이며, `Authorization: Bearer <token>`을 함께 보냅니다. 세션도, 스트림도, OAuth 흐름도 없으므로 클라이언트에 헤더를 알려 주어야 합니다.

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

그 밖의 클라이언트에서는 HTTP(또는 "streamable HTTP") 서버 유형, URL `<console>/mcp`, 그리고 같은 헤더를 지정합니다. 지원하는 프로토콜 버전은 `2025-06-18`, `2025-03-26`, `2024-11-05`입니다.

## 도구가 응답하는 것

Console 자체의 화면이 받는 JSON을 텍스트로 돌려줍니다. 어떤 응답도 `limits.max_response_bytes`를 넘지 않습니다. 넘게 될 목록은 끝에서부터 잘리고 그 사실을 알리므로(`"truncated": true`), 에이전트는 다음 페이지를 요청하거나 필터를 좁힙니다.

도구 뒤의 라우트가 거부하면 결과에는 `isError: true`와 라우트 자체의 본문이 담깁니다. 에이전트는 사람이 읽을 것과 같은 거부를 읽습니다.

## SQL

`sql_query`는 [`brevis-sql serve`](/ko/docs/sql/index.md)를 통해 문장 하나를 실행하며, 이 서비스는 엔진이 갖지 않는 웨어하우스 자격 증명을 가지고 있습니다. 엔진은 문장을 실행하지도 읽지도 않습니다.

:::warning 쓰기는 문장이 아니라 연결이 결정합니다
`sql_write`가 없는 토큰은 쓰기를 허용하는 어떤 연결에도 접근할 수 없습니다. **문장이 무엇이든** 마찬가지이며, `SELECT`도 예외가 아닙니다. 엔진은 의도를 추측하려고 SQL을 파싱하지 않습니다. 쓰기에는 세 가지가 필요합니다. 파일에서 `sql_write`가 켜져 있고, 토큰의 스코프에 `sql_write`가 있으며, 운영자가 쓰기에 열어 둔 연결이어야 합니다.
:::

## 도구로서의 엔드포인트

`brevis-sql-api`의 엔드포인트는 이미 도구 그 자체입니다. 이름, 타입이 있는 매개변수, 준비된 읽기 전용 쿼리, 상한, 캐시가 있습니다. 소유자가 자기 YAML에서 그렇게 지정하면 도구가 됩니다.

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

도구는 `endpoint_<api>_<name>`이고, 그 인자는 엔드포인트의 매개변수이며, 게시만 하면 됩니다. 재시작은 필요 없습니다. `mcp:` 블록이 없는 엔드포인트는 결코 도구가 되지 않습니다.

엔진은 **자체 자격 증명**으로 API를 호출합니다. `BREVIS_INTERNAL_TOKEN`이 설정되어 있으면 엔진은 API마다 자격 증명을 하나씩 파생하고, 이 엔진에서 키를 받는 API는 이미 동기화하는 목록을 통해 그것을 알게 됩니다. 엔진을 위해 키를 발급하는 사람은 없습니다. `BREVIS_ENDPOINTS_KEY`는 설정되어 있으면 여전히 우선하며, 키가 이 엔진의 것이 아닌 API를 위한 것입니다.

자격 증명이 하나이므로 **모든 에이전트는 하나의 테넌트로서 읽습니다**. MCP 토큰은 어떤 도구인지를 고를 뿐, 어떤 테넌트인지는 고르지 않습니다. 그 테넌트는 `BREVIS_ENDPOINTS_TENANT`로 지정하며, 지정하지 않으면 `tenant: none`으로 선언된 엔드포인트만 도구가 됩니다.

## run과 스케줄

`trigger_workflow`, `cancel_run`, `pause_workflow`, `resume_workflow`는 Console의 버튼 뒤에 있는 라우트이며, 거부도 그대로입니다. workflow가 받지 않는 매개변수, cron에서 벗어난 slot, 스케줄이 없는 workflow는 거부됩니다.

- **일시중지와 재개는 원하는 상태를 말합니다.** 두 번 일시중지해도 한 번 일시중지됩니다. 어느 쪽도 상태를 뒤집지 않습니다.
- **누가 했는지는 기록됩니다.** `mcp:<token name>`으로, run의 트리거 옆과 개요의 피드에 남습니다.
- **클라이언트는 각 도구의 위험을 전달받습니다.** `cancel_run`은 파괴적이라고 표시되므로, 사람에게 먼저 묻는 클라이언트는 실행하기 전에 묻습니다.

## 도구로서의 stream

[게이트웨이](/ko/docs/ingestion/index.md)의 stream은 소유자가 그렇게 지정하면 쓰기를 하는 도구가 됩니다.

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

도구는 `ingest_<gateway>_<stream>`입니다. 엔진은 각 이벤트가 나가기 전에 `input_schema`에 맞는지 검증한 다음, 여느 프로듀서처럼 stream에 POST합니다. 아이덴티티, 버퍼, dead letter도 같습니다.

엔진은 운영자가 `BREVIS_GATEWAY_URLS`에 나열한 게이트웨이에만, 엔드포인트와 마찬가지로 자체 자격 증명으로 POST합니다(`BREVIS_GATEWAY_KEY`는 설정되어 있으면 여전히 우선합니다). manifest에 담긴 주소는 결코 따라가지 않습니다.

## 도구가 되었는가

`mcp:` 블록은 요청일 뿐, 보장이 아닙니다. 콘솔의 엔드포인트 페이지와 stream 페이지가 각각의 상태를 알려 줍니다. 도구의 이름과 그것에 닿는 스코프, 또는 목록에 없는 이유입니다. `get_endpoint`와 `get_stream`도 `mcp` 아래에 같은 내용을 답합니다.

| 이유 | 의미 | 할 일 |
|---|---|---|
| `mcp_off` | 엔진에 `mcp.yml`이 없음 | `BREVIS_MCP_FILE`을 설정 |
| `group_off` | 파일이 `endpoints` 또는 `ingest`를 꺼 둠 | 그룹을 켬 |
| `not_callable` | 엔진에 API 또는 게이트웨이의 주소가 없음 | `BREVIS_ENDPOINTS_URLS` 또는 `BREVIS_GATEWAY_URLS`에 나열 |
| `tenant_unset` | 엔드포인트가 `tenant: key`인데 엔진의 테넌트가 지정되지 않음 | `BREVIS_ENDPOINTS_TENANT`를 설정 |
| `name_taken` | 다른 도구가 이미 그 이름을 씀 | 둘 중 하나의 이름을 바꿈 |
| `name_too_long` | 이름이 64자를 넘음 | API 또는 엔드포인트의 이름을 줄임 |
| `refused` | 도구의 형식이 잘못됨. 페이지에 엔진의 말이 표시됨 | 가리키는 부분을 고침 |

`401`과 `"code": "engine_key_refused"`로 답하는 호출은 API 또는 게이트웨이가 **엔진의** 자격 증명을 거부한 것이며, 에이전트의 토큰 문제가 아닙니다. 그 서비스가 아직 키 목록을 동기화하지 않았거나(시작 후 최대 30초), 그 키가 이 엔진의 것이 아닙니다.

## 기록되는 것

도구 호출 하나는 로그 한 줄(`mcp call`)이 되며, 토큰, 도구, 결과, 걸린 시간, 그리고 인자의 **이름**이 담깁니다. 값은 로그에 남지 않으며, `sql_query`의 문장만 예외입니다.

요청은 엔진의 `/metrics`에서 토큰별로 집계되므로, Console의 토큰 페이지는 게이트웨이 토큰처럼 그 트래픽을 보여 줍니다.
