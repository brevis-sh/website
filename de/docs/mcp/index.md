# MCP

> Die Engine als Tools für einen Agenten: Runs und Logs lesen, Daten abfragen, Endpoints aufrufen, Workflows auslösen, Events senden, per Token mit Scopes.

*https://brevis.sh/de/docs/mcp/ · brevis.sh docs (de)*

---

Die Engine bedient das [Model Context Protocol](https://modelcontextprotocol.io) auf `POST /mcp`, sodass ein Agent (Claude Code, Cursor, alles, was MCP über HTTP spricht) Brevis so liest und bedient, wie es die [Console](/de/docs/console/index.md) tut.

Es ist eine dünne Schicht: **Jedes Tool ist eine der eigenen Routen der Engine**, aufgerufen als der Operator `mcp:<token name>`. Nichts ist zweimal implementiert, und ein Agent kann nichts tun, was die Console nicht kann.

## Drei Schalter

MCP ist aus, bis Sie es einschalten, und alle drei müssen übereinstimmen, bevor ein Agent ein Tool erreicht:

1. die Engine hat `BREVIS_MCP_FILE`, und diese Datei schaltet die **Gruppe** des Tools ein;
2. der Aufrufer legt ein **MCP-Token** vor, das in der Console ausgestellt wurde;
3. dieses Token trägt die Gruppe als einen seiner **Scopes**.

Ein Tool, das an einem davon scheitert, wird nicht aufgelistet und antwortet wie ein Tool, das nicht existiert.

## Die Gruppen und ihre Tools

| Gruppe | Tools | Was ein Agent damit tut |
|---|---|---|
| `workflows` | `list_workflows`, `get_workflow`, `get_workflow_graph` | liest die Workflows: Zeitplan, Zustand, das veröffentlichte YAML, den Graphen |
| `runs` | `list_runs`, `get_run`, `get_run_graph`, `get_run_log`, `get_overview`, `get_attention` | liest Runs, ihre Steps, Parameter und Logs und was fehlschlägt oder verspätet ist |
| `catalog` | `list_destinations`, `get_destination` | liest jedes Ziel, wer es schreibt und ob es pünktlich ist |
| `streams` | `list_streams`, `get_stream`, `list_stream_metrics`, `get_stream_metrics`, `list_loads`, `get_load` | liest die Streams des Gateway, ihr Volumen und die Steps, die Daten laden |
| `endpoints` | `list_endpoints`, `get_endpoint`, `list_endpoint_metrics`, `get_endpoint_metrics`, `endpoint_<api>_<name>` | liest die veröffentlichten Endpoints und **ruft diejenigen auf, die ein Tool sein wollten** |
| `sql` | `sql_tree`, `sql_describe`, `sql_query`, `sql_cost` | erkundet eine Verbindung und führt eine Anweisung über `brevis-sql serve` aus |
| `sql_write` | (kein eigenes Tool) | lässt `sql_query` eine Verbindung erreichen, die Schreibvorgänge annimmt |
| `trigger` | `trigger_workflow`, `cancel_run` | startet einen Run, jetzt oder für einen vergangenen Slot, und stoppt einen |
| `schedule` | `pause_workflow`, `resume_workflow` | pausiert den Zeitplan eines Workflows und setzt ihn fort |
| `ingest` | `ingest_<gateway>_<stream>` | **sendet Events an die Streams, die ein Tool sein wollten** |

Die ersten vier Gruppen lesen nur. Ein Agent legt nie einen Workflow an und bearbeitet nie einen: Das bleibt ein Repository und `brevis publish`.

## Einschalten

Schreiben Sie die Datei und lassen Sie die Engine darauf zeigen:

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

Die Datei wird einmal gelesen, beim Start, und strikt: Ein unbekannter Schlüssel, eine unbekannte Gruppe oder eine Gruppe, die in dieser Engine nicht funktionieren kann, stoppt die Engine unter Nennung des Schlüssels. Ein Tippfehler in einem Schalter darf sich weder als aus noch als an lesen. Ohne `BREVIS_MCP_FILE` antwortet `/mcp` mit `404`.

## Ein Token ausstellen

In der Console, **API-Token → Neuer Token → MCP**: ein Name und mindestens ein Scope. Die Scopes sind die zehn Gruppennamen. Das Secret wird einmal angezeigt.

Die Seite API-Token sagt, ob der MCP-Server an ist, unter welchem Namen und mit welchen Gruppen, und markiert die Scopes, deren Gruppe die Datei ausgeschaltet lässt.

Ein MCP-Token wird auf derselben Seite rotiert und widerrufen wie das eines Gateway. **Ein widerrufenes Token funktioniert innerhalb von 30 Sekunden nicht mehr.** Eine Console-Sitzung ist kein MCP-Token, und ein MCP-Token öffnet nichts außer `/mcp`.

## Einen Client verbinden

Der Transport ist einfaches HTTP: ein `POST /mcp` pro JSON-RPC-2.0-Nachricht, mit `Authorization: Bearer <token>`. Es gibt keine Sitzung, keinen Stream und keinen OAuth-Ablauf, also muss einem Client der Header mitgeteilt werden.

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

Jeder andere Client: sein Servertyp HTTP (oder „streamable HTTP“), die URL `<console>/mcp` und derselbe Header. Gesprochen werden die Protokollversionen `2025-06-18`, `2025-03-26` und `2024-11-05`.

## Was ein Tool antwortet

Das JSON, das der eigene Bildschirm der Console erhält, als Text. Keine Antwort überschreitet `limits.max_response_bytes`: Eine Liste, die es täte, wird vom Ende her gekürzt und sagt das (`"truncated": true`), sodass der Agent die nächste Seite anfordert oder den Filter verengt.

Wenn die Route hinter einem Tool verweigert, trägt das Ergebnis `isError: true` und den eigenen Body der Route: Der Agent liest dieselbe Verweigerung, die ein Mensch läse.

## SQL

`sql_query` führt eine Anweisung über [`brevis-sql serve`](/de/docs/sql/index.md) aus, das die Warehouse-Zugangsdaten hält, die die Engine nicht hält. Die Engine führt die Anweisung weder aus, noch liest sie sie.

:::warning Über Schreibvorgänge entscheidet die Verbindung, nicht die Anweisung
Ein Token ohne `sql_write` wird von jeder Verbindung ferngehalten, die Schreibvorgänge annimmt, **was immer die Anweisung sagt**, ein `SELECT` eingeschlossen. Die Engine parst kein SQL, um seine Absicht zu erraten. Schreiben braucht drei Dinge: `sql_write` in der Datei eingeschaltet, `sql_write` unter den Scopes des Tokens und eine Verbindung, die ihr Operator für Schreibvorgänge geöffnet hat.
:::

## Endpoints als Tools

Ein Endpoint von `brevis-sql-api` ist bereits, was ein Tool ist: ein Name, typisierte Parameter, eine vorbereitete schreibgeschützte Abfrage, Grenzen und ein Cache. Er wird zu einem Tool, wenn sein Eigentümer es sagt, in seinem eigenen YAML:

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

Das Tool ist `endpoint_<api>_<name>`, seine Argumente sind die Parameter des Endpoints, und Veröffentlichen ist alles, was es braucht: kein Neustart. Ein Endpoint ohne `mcp:`-Block ist nie ein Tool.

Die Engine ruft die API mit **einer eigenen Kennung** auf: Ist `BREVIS_INTERNAL_TOKEN` gesetzt, leitet sie pro API eine ab, und eine API, die ihre Schlüssel von dieser Engine bezieht, erfährt sie über die Liste, die sie ohnehin synchronisiert. Niemand erstellt einen Schlüssel für die Engine. `BREVIS_ENDPOINTS_KEY` hat weiterhin Vorrang, wenn er gesetzt ist, für eine API, deren Schlüssel nicht von dieser Engine stammen.

Eine Kennung, also **liest jeder Agent als ein einziger Tenant**: Ein MCP-Token wählt, welche Tools, nie welchen Tenant. `BREVIS_ENDPOINTS_TENANT` benennt ihn; ohne ihn sind nur Endpoints mit `tenant: none` Tools.

## Runs und Zeitpläne

`trigger_workflow`, `cancel_run`, `pause_workflow` und `resume_workflow` sind die Routen hinter den Buttons der Console, mit ihren Verweigerungen: ein Parameter, den der Workflow nicht annimmt, ein Slot außerhalb des Cron, ein Workflow ohne Zeitplan.

- **Pausieren und Fortsetzen nennen den Zustand, den sie wollen.** Zweimal Pausieren pausiert einmal; keines kehrt je um.
- **Wer es getan hat, wird festgehalten** als `mcp:<token name>`: am Run, neben seinem Auslöser, und im Feed der Übersicht.
- **Dem Client wird gesagt, was jedes riskiert.** `cancel_run` ist als destruktiv markiert, sodass ein Client, der zuerst einen Menschen fragt, davor fragt.

## Streams als Tools

Ein Stream eines [Gateway](/de/docs/ingestion/index.md) wird zu einem Tool, das schreibt, wenn sein Eigentümer es sagt:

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

Das Tool ist `ingest_<gateway>_<stream>`. Die Engine prüft jedes Event gegen `input_schema`, bevor es sie verlässt, und sendet es dann per POST an den Stream, wie es jeder Produzent tut: dieselbe Identität, derselbe Buffer und dieselbe Dead Letter.

Die Engine sendet nur an die Gateways, die der Operator in `BREVIS_GATEWAY_URLS` aufgelistet hat, mit einer eigenen Kennung, wie bei den Endpoints (`BREVIS_GATEWAY_KEY` hat weiterhin Vorrang, wenn er gesetzt ist). Sie folgt nie einer Adresse, die ein Manifest trägt.

## Ist es ein Tool?

Ein `mcp:`-Block bittet darum; er garantiert es nicht. Die Seite des Endpoints und die des Streams in der Konsole sagen, wie es um jeden steht: der Name des Tools und der Scope, der es erreicht, oder warum es nicht aufgelistet ist. `get_endpoint` und `get_stream` antworten dasselbe unter `mcp`.

| Grund | was er bedeutet | was zu tun ist |
|---|---|---|
| `mcp_off` | die Engine hat keine `mcp.yml` | `BREVIS_MCP_FILE` setzen |
| `group_off` | die Datei lässt `endpoints` oder `ingest` aus | die Gruppe einschalten |
| `not_callable` | die Engine hat keine Adresse für die API oder das Gateway | in `BREVIS_ENDPOINTS_URLS` oder `BREVIS_GATEWAY_URLS` eintragen |
| `tenant_unset` | der Endpoint ist `tenant: key`, und für die Engine ist kein Tenant benannt | `BREVIS_ENDPOINTS_TENANT` setzen |
| `name_taken` | ein anderes Tool trägt den Namen bereits | eines von beiden umbenennen |
| `name_too_long` | der Name hat mehr als 64 Zeichen | den Namen der API oder des Endpoints kürzen |
| `refused` | das Tool ist fehlerhaft; die Seite zeigt die Worte der Engine | beheben, was sie nennt |

Ein Aufruf, der `401` mit `"code": "engine_key_refused"` antwortet, ist die API oder das Gateway, das die Kennung **der Engine** ablehnt, nie das Token des Agenten: Der Dienst hat seine Schlüsselliste noch nicht synchronisiert (bis zu 30 Sekunden nach einem Start), oder seine Schlüssel stammen nicht von dieser Engine.

## Was festgehalten wird

Jeder Tool-Aufruf ist eine Log-Zeile (`mcp call`) mit dem Token, dem Tool, dem Ergebnis, der Dauer und den **Namen** der Argumente. Werte werden nicht geloggt, außer der Anweisung von `sql_query`.

Anfragen werden pro Token auf dem `/metrics` der Engine gezählt, sodass die Seite eines Tokens in der Console seinen Traffic zeigt wie die eines Gateway-Tokens.
