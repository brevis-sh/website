# MCP

> エージェントのためのツールとしてのエンジン。run とログを読み、データを問い合わせ、エンドポイントを呼び出し、ワークフローを起動し、イベントを送ります。いずれもスコープ付きのトークンの背後にあります。

*https://brevis.sh/ja/docs/mcp/ · brevis.sh docs (ja)*

---

エンジンは `POST /mcp` で [Model Context Protocol](https://modelcontextprotocol.io) を提供します。そのため、エージェント(Claude Code、Cursor、そのほか HTTP 上で MCP を話すもの)は、[Console](/ja/docs/console/index.md) と同じように Brevis を読み、操作します。

これは薄い層です。**すべてのツールはエンジン自身のルートの 1 つ**であり、オペレーター `mcp:<token name>` として呼び出されます。二重に実装されているものはなく、エージェントは Console にできないことを何もできません。

## 3 つのスイッチ

MCP は、オンにするまでオフです。エージェントがツールに届くには、3 つすべてが揃う必要があります。

1. エンジンに `BREVIS_MCP_FILE` があり、そのファイルがツールの**グループ**をオンにしている。
2. 呼び出し元が、Console で発行した **MCP トークン**を提示する。
3. そのトークンが、**スコープ**の 1 つとしてそのグループを持っている。

いずれかを満たさないツールは一覧に表示されず、存在しないツールとして応答します。

## グループとそのツール

| グループ | ツール | エージェントがそれで行うこと |
|---|---|---|
| `workflows` | `list_workflows`, `get_workflow`, `get_workflow_graph` | ワークフローを読みます。スケジュール、状態、公開された YAML、グラフ |
| `runs` | `list_runs`, `get_run`, `get_run_graph`, `get_run_log`, `get_overview`, `get_attention` | run、そのステップ、パラメータ、ログ、そして何が失敗しているか、遅れているかを読みます |
| `catalog` | `list_destinations`, `get_destination` | すべての宛先について、誰が書き込むか、時間どおりかを読みます |
| `streams` | `list_streams`, `get_stream`, `list_stream_metrics`, `get_stream_metrics`, `list_loads`, `get_load` | gateway のストリーム、その量、データをロードするステップを読みます |
| `endpoints` | `list_endpoints`, `get_endpoint`, `list_endpoint_metrics`, `get_endpoint_metrics`, `endpoint_<api>_<name>` | 公開されたエンドポイントを読み、**ツールになることを求めたものを呼び出します** |
| `sql` | `sql_tree`, `sql_describe`, `sql_query`, `sql_cost` | 接続を探索し、`brevis-sql serve` を通して文を実行します |
| `sql_write` | (専用のツールはありません) | `sql_query` が、書き込みを受け付ける接続に届けるようにします |
| `trigger` | `trigger_workflow`, `cancel_run` | 今すぐ、または過去の slot に対して run を開始し、run を停止します |
| `schedule` | `pause_workflow`, `resume_workflow` | ワークフローのスケジュールを一時停止し、再開します |
| `ingest` | `ingest_<gateway>_<stream>` | **ツールになることを求めたストリームにイベントを送ります** |

最初の 4 つのグループは読み取りだけです。エージェントがワークフローを作成したり編集したりすることはありません。それは引き続き、リポジトリと `brevis publish` の役割です。

## オンにする

ファイルを書き、エンジンにその場所を指定します。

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

ファイルは起動時に一度だけ、厳密に読まれます。未知のキー、未知のグループ、またはこのエンジンでは動作できないグループがあると、エンジンはそのキーの名前を示して停止します。スイッチの打ち間違いが、オフとしてもオンとしても読まれてはならないからです。`BREVIS_MCP_FILE` がなければ、`/mcp` は `404` で応答します。

## トークンを発行する

Console で、**APIトークン → 新しいトークン → MCP** を開きます。名前と、少なくとも 1 つのスコープを指定します。スコープは 10 個のグループ名です。シークレットは一度だけ表示されます。

APIトークン ページは、MCP サーバーがオンかどうか、どの名前で、どのグループが有効かを示し、ファイルがグループをオフにしているスコープに印を付けます。

MCP トークンは、gateway のトークンと同じページでローテーションし、取り消します。**取り消されたトークンは 30 秒以内に使えなくなります。** Console のセッションは MCP トークンではなく、MCP トークンで開けるのは `/mcp` だけです。

## クライアントを接続する

トランスポートは素の HTTP です。JSON-RPC 2.0 のメッセージ 1 つにつき `POST /mcp` を 1 回、`Authorization: Bearer <token>` を付けて送ります。セッションも、ストリームも、OAuth フローもないため、クライアントにはヘッダーを指定する必要があります。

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

そのほかのクライアントでは、HTTP(または「streamable HTTP」)のサーバータイプ、URL `<console>/mcp`、そして同じヘッダーを指定します。対応するプロトコルバージョンは `2025-06-18`、`2025-03-26`、`2024-11-05` です。

## ツールが返すもの

Console 自身の画面が受け取る JSON を、テキストとして返します。`limits.max_response_bytes` を超える応答はありません。超えてしまう一覧は末尾から切り詰められ、その旨が示されます(`"truncated": true`)。そのため、エージェントは次のページを求めるか、フィルタを絞り込みます。

ツールの背後にあるルートが拒否すると、結果には `isError: true` とルート自身のボディが含まれます。エージェントは、人が読むのと同じ拒否を読みます。

## SQL

`sql_query` は、[`brevis-sql serve`](/ja/docs/sql/index.md) を通して 1 つの文を実行します。このサービスは、エンジンが持たないウェアハウスの認証情報を保持しています。エンジンは文を実行することも、読むこともありません。

:::warning 書き込みは文ではなく接続によって決まります
`sql_write` を持たないトークンは、書き込みを受け付けるどの接続にも届きません。**文が何を言っていても**同じで、`SELECT` も例外ではありません。エンジンは、意図を推測するために SQL をパースしません。書き込みには 3 つのことが必要です。ファイルで `sql_write` がオンであること、トークンのスコープに `sql_write` があること、そしてオペレーターが書き込みに開いた接続であることです。
:::

## ツールとしてのエンドポイント

`brevis-sql-api` のエンドポイントは、すでにツールそのものです。名前、型付きのパラメータ、準備済みの読み取り専用クエリ、上限、キャッシュがあります。所有者が自身の YAML でそう指定すると、ツールになります。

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

ツールは `endpoint_<api>_<name>` で、その引数はエンドポイントのパラメータです。必要なのは公開することだけで、再起動は不要です。`mcp:` ブロックのないエンドポイントがツールになることはありません。

エンジンは**自身の認証情報**で API を呼び出します。`BREVIS_INTERNAL_TOKEN` が設定されていると、エンジンは API ごとに認証情報を導出し、このエンジンからキーを受け取る API は、すでに同期しているリストを通じてそれを知ります。エンジンのためにキーを発行する人はいません。`BREVIS_ENDPOINTS_KEY` は、設定されていれば引き続き優先されます。キーがこのエンジンのものではない API のためです。

認証情報は 1 つなので、**すべてのエージェントは 1 つのテナントとして読み取ります**。MCP トークンが選ぶのはどのツールかであり、どのテナントかではありません。そのテナントは `BREVIS_ENDPOINTS_TENANT` で指定します。指定がなければ、`tenant: none` と宣言されたエンドポイントだけがツールになります。

## run とスケジュール

`trigger_workflow`、`cancel_run`、`pause_workflow`、`resume_workflow` は、Console のボタンの背後にあるルートであり、拒否も同じです。ワークフローが受け取らないパラメータ、cron から外れた slot、スケジュールのないワークフローは拒否されます。

- **一時停止と再開は、求める状態を指定します。** 2 回一時停止しても、一時停止は 1 回です。どちらも状態を反転させることはありません。
- **誰が行ったかは記録されます。** `mcp:<token name>` として、run 上のトリガーの横と、概要のフィードに残ります。
- **クライアントには、それぞれのリスクが伝えられます。** `cancel_run` は破壊的と印が付いているため、先に人に確認するクライアントは、実行の前に確認します。

## ツールとしてのストリーム

[gateway](/ja/docs/ingestion/index.md) のストリームは、所有者がそう指定すると、書き込むツールになります。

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

ツールは `ingest_<gateway>_<stream>` です。エンジンは、各イベントを送り出す前に `input_schema` に照らして検証し、そのあと、どのプロデューサーとも同じようにストリームへ POST します。識別、バッファ、dead letter も同じです。

エンジンが POST するのは、オペレーターが `BREVIS_GATEWAY_URLS` に列挙した gateway だけで、エンドポイントと同じく自身の認証情報を使います(`BREVIS_GATEWAY_KEY` は、設定されていれば引き続き優先されます)。マニフェストに書かれたアドレスをたどることは決してありません。

## ツールになっているか

`mcp:` ブロックは希望であって、保証ではありません。コンソールのエンドポイントのページとストリームのページが、それぞれの状態を示します。ツールの名前とそれに届くスコープ、またはリストに載らない理由です。`get_endpoint` と `get_stream` も `mcp` の下で同じ内容を返します。

| 理由 | 意味 | 対処 |
|---|---|---|
| `mcp_off` | エンジンに `mcp.yml` がない | `BREVIS_MCP_FILE` を設定する |
| `group_off` | ファイルが `endpoints` または `ingest` をオフにしている | そのグループをオンにする |
| `not_callable` | エンジンに API または gateway のアドレスがない | `BREVIS_ENDPOINTS_URLS` または `BREVIS_GATEWAY_URLS` に列挙する |
| `tenant_unset` | エンドポイントが `tenant: key` で、エンジンのテナントが指定されていない | `BREVIS_ENDPOINTS_TENANT` を設定する |
| `name_taken` | 別のツールがすでにその名前を使っている | どちらかの名前を変える |
| `name_too_long` | 名前が 64 文字を超えている | API またはエンドポイントの名前を短くする |
| `refused` | ツールの形式が正しくない。ページにエンジンの言葉が表示される | 示された箇所を直す |

`401` と `"code": "engine_key_refused"` を返す呼び出しは、API または gateway が**エンジンの**認証情報を拒否したもので、エージェントのトークンの問題ではありません。そのサービスがまだキーのリストを同期していない(起動後最大 30 秒)か、そのキーがこのエンジンのものではありません。

## 記録されるもの

ツールの呼び出しは、1 回につき 1 行のログ(`mcp call`)になります。トークン、ツール、結果、かかった時間、そして引数の**名前**が含まれます。値はログに記録されません。例外は `sql_query` の文だけです。

リクエストは、エンジンの `/metrics` でトークンごとに数えられます。そのため、Console のトークンのページには、gateway のトークンと同じようにそのトラフィックが表示されます。
