# MCP

> Engine как инструменты для агента: читать запуски и логи, запрашивать данные, вызывать endpoints, запускать workflow — по токену с областями доступа.

*https://brevis.sh/ru/docs/mcp/ · brevis.sh docs (ru)*

---

Engine обслуживает [Model Context Protocol](https://modelcontextprotocol.io) на `POST /mcp`, поэтому агент (Claude Code, Cursor, всё, что говорит по MCP через HTTP) читает Brevis и управляет им так же, как [консоль](/ru/docs/console/index.md).

Это тонкий слой: **каждый инструмент — это один из собственных маршрутов engine**, вызванный от имени оператора `mcp:<token name>`. Ничто не реализовано дважды, и агент не может сделать ничего, чего не может консоль.

## Три переключателя

MCP выключен, пока вы его не включите, и все три условия должны сойтись, прежде чем агент доберётся до инструмента:

1. у engine задан `BREVIS_MCP_FILE`, и этот файл включает **группу** инструмента;
2. вызывающий предъявляет **MCP-токен**, созданный в консоли;
3. эта группа есть среди **областей доступа** токена.

Инструмент, не прошедший хотя бы одно из условий, не попадает в список и отвечает как несуществующий.

## Группы и их инструменты

| группа | инструменты | что агент с ней делает |
|---|---|---|
| `workflows` | `list_workflows`, `get_workflow`, `get_workflow_graph` | читает workflow: расписание, состояние, опубликованный YAML, граф |
| `runs` | `list_runs`, `get_run`, `get_run_graph`, `get_run_log`, `get_overview`, `get_attention` | читает запуски, их шаги, параметры и логи, а также то, что падает или опаздывает |
| `catalog` | `list_destinations`, `get_destination` | читает каждое место назначения: кто в него пишет и вовремя ли оно обновляется |
| `streams` | `list_streams`, `get_stream`, `list_stream_metrics`, `get_stream_metrics`, `list_loads`, `get_load` | читает потоки gateway, их объём и шаги, которые загружают данные |
| `endpoints` | `list_endpoints`, `get_endpoint`, `list_endpoint_metrics`, `get_endpoint_metrics`, `endpoint_<api>_<name>` | читает опубликованные endpoints и **вызывает те, что попросили стать инструментом** |
| `sql` | `sql_tree`, `sql_describe`, `sql_query`, `sql_cost` | исследует подключение и выполняет инструкцию через `brevis-sql serve` |
| `sql_write` | (собственного инструмента нет) | позволяет `sql_query` достать до подключения, принимающего записи |
| `trigger` | `trigger_workflow`, `cancel_run` | начинает запуск, сейчас или для прошедшего слота, и останавливает запуск |
| `schedule` | `pause_workflow`, `resume_workflow` | приостанавливает и возобновляет расписание workflow |
| `ingest` | `ingest_<gateway>_<stream>` | **отправляет события в потоки, которые попросили стать инструментом** |

Первые четыре группы только читают. Агент никогда не создаёт и не редактирует workflow: это остаётся делом репозитория и `brevis publish`.

## Включение

Напишите файл и укажите на него engine:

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

Файл читается один раз, при старте, и строго: неизвестный ключ, неизвестная группа или группа, которая не может работать в этом engine, останавливают engine с указанием ключа. Опечатка в переключателе не должна читаться ни как «выключено», ни как «включено». Без `BREVIS_MCP_FILE` `/mcp` отвечает `404`.

## Создание токена

В консоли: **API-токены → Новый токен → MCP** — имя и хотя бы одна область доступа. Области доступа — это имена десяти групп. Секрет показывается один раз.

Страница API-токенов сообщает, включён ли MCP-сервер, под каким именем и с какими группами, и отмечает области доступа, группу которых файл держит выключенной.

MCP-токен заменяется и отзывается на той же странице, что и токен gateway. **Отозванный токен перестаёт работать в течение 30 секунд.** Сессия консоли — не MCP-токен, а MCP-токен не открывает ничего, кроме `/mcp`.

## Подключение клиента

Транспорт — обычный HTTP: один `POST /mcp` на каждое сообщение JSON-RPC 2.0, с `Authorization: Bearer <token>`. Нет ни сессии, ни потоковой передачи, ни OAuth, поэтому заголовок нужно сообщить клиенту.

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

Любой другой клиент: его тип сервера HTTP (или "streamable HTTP"), URL `<console>/mcp` и тот же заголовок. Поддерживаются версии протокола `2025-06-18`, `2025-03-26` и `2024-11-05`.

## Что отвечает инструмент

Тот же JSON, который получает экран самой консоли, в виде текста. Ни один ответ не превышает `limits.max_response_bytes`: список, который превысил бы его, обрезается с конца и сообщает об этом (`"truncated": true`), так что агент запрашивает следующую страницу или сужает фильтр.

Когда маршрут, стоящий за инструментом, отказывает, результат содержит `isError: true` и собственное тело ответа маршрута: агент читает тот же отказ, что прочитал бы человек.

## SQL

`sql_query` выполняет одну инструкцию через [`brevis-sql serve`](/ru/docs/sql/index.md), который хранит учётные данные хранилища, которых нет у engine. Engine не выполняет и не читает инструкцию.

:::warning Запись определяется подключением, а не инструкцией
Токен без `sql_write` не допускается ни к одному подключению, принимающему записи, **что бы ни говорила инструкция**, включая `SELECT`. Engine не разбирает SQL, чтобы угадать его намерение. Для записи нужны три вещи: `sql_write` включён в файле, `sql_write` есть среди областей доступа токена, и подключение открыто для записи его оператором.
:::

## Endpoints как инструменты

Endpoint из `brevis-sql-api` уже и есть то, чем является инструмент: имя, типизированные параметры, подготовленный запрос только для чтения, лимиты и кэш. Он становится инструментом, когда так говорит его владелец, в его собственном YAML:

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

Инструмент называется `endpoint_<api>_<name>`, его аргументы — это параметры endpoint, и достаточно публикации: без перезапуска. Endpoint без блока `mcp:` никогда не является инструментом.

Engine вызывает API **собственными учётными данными**: когда задан `BREVIS_INTERNAL_TOKEN`, он выводит их отдельно для каждого API, а API, который получает ключи от этого engine, узнаёт их из списка, который и так синхронизирует. Никто не создаёт ключ для engine. `BREVIS_ENDPOINTS_KEY`, если задан, по-прежнему имеет приоритет: он нужен для API, ключи которого не от этого engine.

Учётные данные одни, поэтому **каждый агент читает как один tenant**: MCP-токен выбирает, какие инструменты доступны, и никогда не выбирает tenant. Его задаёт `BREVIS_ENDPOINTS_TENANT`; без него инструментами становятся только endpoints, объявленные с `tenant: none`.

## Запуски и расписания

`trigger_workflow`, `cancel_run`, `pause_workflow` и `resume_workflow` — это маршруты, стоящие за кнопками консоли, вместе с их отказами: параметр, которого workflow не принимает, слот вне cron, workflow без расписания.

- **Пауза и возобновление называют состояние, которого хотят.** Две паузы подряд дают одну паузу; ни одна из операций никогда не инвертирует состояние.
- **Кто это сделал, записывается** как `mcp:<token name>`: в запуске, рядом с его триггером, и в ленте обзора.
- **Клиенту сообщается, чем рискует каждый инструмент.** `cancel_run` помечен как разрушительный, поэтому клиент, который сначала спрашивает человека, спросит перед его вызовом.

## Потоки как инструменты

Поток [gateway](/ru/docs/ingestion/index.md) становится инструментом, который пишет, когда так говорит его владелец:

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

Инструмент называется `ingest_<gateway>_<stream>`. Engine проверяет каждое событие по `input_schema` до того, как оно уйдёт, а затем отправляет его в поток, как любой производитель: та же идентичность, тот же буфер и тот же dead letter.

Engine отправляет события только в те gateway, которые оператор перечислил в `BREVIS_GATEWAY_URLS`, с собственными учётными данными, как и для endpoints (`BREVIS_GATEWAY_KEY`, если задан, по-прежнему имеет приоритет). Он никогда не идёт по адресу, который несёт манифест.

## Стал ли он инструментом?

Блок `mcp:` просит, но не гарантирует. Страница endpoint и страница потока в консоли показывают, что с каждым из них: имя инструмента и scope, который до него дотягивается, или причину, по которой его нет в списке. `get_endpoint` и `get_stream` отвечают то же самое в поле `mcp`.

| причина | что она значит | что делать |
|---|---|---|
| `mcp_off` | у engine нет `mcp.yml` | задайте `BREVIS_MCP_FILE` |
| `group_off` | файл держит `endpoints` или `ingest` выключенным | включите группу |
| `not_callable` | у engine нет адреса API или gateway | укажите его в `BREVIS_ENDPOINTS_URLS` или `BREVIS_GATEWAY_URLS` |
| `tenant_unset` | endpoint объявлен с `tenant: key`, а tenant для engine не задан | задайте `BREVIS_ENDPOINTS_TENANT` |
| `name_taken` | это имя уже занято другим инструментом | переименуйте один из них |
| `name_too_long` | имя длиннее 64 символов | сократите имя API или endpoint |
| `refused` | инструмент описан неверно; страница показывает слова engine | исправьте то, на что она указывает |

Вызов, который отвечает `401` с `"code": "engine_key_refused"`, означает, что API или gateway отклонил учётные данные **самого engine**, а не токен агента: сервис ещё не синхронизировал список ключей (до 30 секунд после запуска), или его ключи не от этого engine.

## Что записывается

Каждый вызов инструмента — это одна строка лога (`mcp call`) с токеном, инструментом, исходом, затраченным временем и **именами** аргументов. Значения в лог не попадают, кроме инструкции `sql_query`.

Запросы считаются по токенам в `/metrics` engine, поэтому страница токена в консоли показывает его трафик так же, как страница токена gateway.
