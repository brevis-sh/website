# MCP

> Engine sebagai tool untuk agen: membaca run dan log, meng-query data, memanggil endpoint, memicu workflow, dan mengirim event, di balik token dengan scope.

*https://brevis.sh/id/docs/mcp/ · brevis.sh docs (id)*

---

Engine melayani [Model Context Protocol](https://modelcontextprotocol.io) pada `POST /mcp`, sehingga sebuah agen (Claude Code, Cursor, apa pun yang berbicara MCP lewat HTTP) membaca dan mengoperasikan Brevis seperti yang dilakukan [console](/id/docs/console/index.md).

Ia adalah lapisan tipis: **setiap tool adalah salah satu rute milik engine sendiri**, dipanggil sebagai operator `mcp:<token name>`. Tidak ada yang diimplementasikan dua kali, dan agen tidak dapat melakukan apa pun yang tidak dapat dilakukan console.

## Tiga sakelar

MCP mati sampai Anda menyalakannya, dan ketiganya harus sepakat sebelum sebuah agen menjangkau sebuah tool:

1. engine memiliki `BREVIS_MCP_FILE`, dan file itu menyalakan **grup** tool tersebut;
2. pemanggil menyajikan **token MCP** yang dibuat di console;
3. token itu membawa grup tersebut sebagai salah satu **scope**-nya.

Tool yang gagal pada salah satunya tidak didaftarkan, dan menjawab sebagai tool yang tidak ada.

## Grup dan tool-nya

| grup | tool | apa yang dilakukan agen dengannya |
|---|---|---|
| `workflows` | `list_workflows`, `get_workflow`, `get_workflow_graph` | membaca workflow: jadwal, state, YAML yang dipublikasikan, graf |
| `runs` | `list_runs`, `get_run`, `get_run_graph`, `get_run_log`, `get_overview`, `get_attention` | membaca run, step, params, dan log-nya, serta apa yang gagal atau terlambat |
| `catalog` | `list_destinations`, `get_destination` | membaca setiap tujuan, siapa yang menulisnya, dan apakah ia tepat waktu |
| `streams` | `list_streams`, `get_stream`, `list_stream_metrics`, `get_stream_metrics`, `list_loads`, `get_load` | membaca stream milik gateway, volumenya, dan step yang memuat data |
| `endpoints` | `list_endpoints`, `get_endpoint`, `list_endpoint_metrics`, `get_endpoint_metrics`, `endpoint_<api>_<name>` | membaca endpoint yang dipublikasikan dan **memanggil yang meminta menjadi tool** |
| `sql` | `sql_tree`, `sql_describe`, `sql_query`, `sql_cost` | menjelajahi sebuah koneksi dan menjalankan sebuah statement lewat `brevis-sql serve` |
| `sql_write` | (tidak punya tool sendiri) | membiarkan `sql_query` menjangkau koneksi yang menerima penulisan |
| `trigger` | `trigger_workflow`, `cancel_run` | memulai sebuah run, sekarang atau untuk slot yang sudah lewat, dan menghentikan sebuah run |
| `schedule` | `pause_workflow`, `resume_workflow` | menjeda dan melanjutkan jadwal sebuah workflow |
| `ingest` | `ingest_<gateway>_<stream>` | **mengirim event ke stream yang meminta menjadi tool** |

Empat grup pertama hanya membaca. Agen tidak pernah membuat atau mengedit workflow: itu tetap urusan repositori dan `brevis publish`.

## Menyalakannya

Tulis file-nya dan arahkan engine ke sana:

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

File dibaca sekali, saat start, dan secara ketat: key yang tidak dikenal, grup yang tidak dikenal, atau grup yang tidak dapat bekerja di engine ini menghentikan engine dengan menyebut key-nya. Salah ketik pada sebuah sakelar tidak boleh terbaca sebagai mati maupun sebagai menyala. Tanpa `BREVIS_MCP_FILE`, `/mcp` menjawab `404`.

## Membuat token

Di console, **Token API → Token baru → MCP**: sebuah nama dan setidaknya satu scope. Scope-nya adalah sepuluh nama grup. Secret ditampilkan sekali.

Halaman Token API menyatakan apakah server MCP menyala, dengan nama apa dan dengan grup mana, dan menandai scope yang grupnya dibiarkan mati oleh file.

Token MCP dirotasi dan dicabut di halaman yang sama dengan token gateway. **Token yang dicabut berhenti bekerja dalam 30 detik.** Sesi console bukanlah token MCP, dan token MCP tidak membuka apa pun selain `/mcp`.

## Menghubungkan klien

Transport-nya adalah HTTP biasa: satu `POST /mcp` per pesan JSON-RPC 2.0, dengan `Authorization: Bearer <token>`. Tidak ada sesi, tidak ada stream, dan tidak ada alur OAuth, sehingga klien harus diberi tahu header-nya.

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

Klien lain mana pun: tipe server HTTP (atau "streamable HTTP") miliknya, URL `<console>/mcp`, dan header yang sama. Versi protokol yang digunakan adalah `2025-06-18`, `2025-03-26`, dan `2024-11-05`.

## Apa yang dijawab sebuah tool

JSON yang diterima layar console sendiri, sebagai teks. Tidak ada jawaban yang melebihi `limits.max_response_bytes`: daftar yang akan melebihinya dipotong dari ujung dan menyatakannya (`"truncated": true`), sehingga agen meminta halaman berikutnya atau mempersempit filter.

Ketika rute di balik sebuah tool menolak, hasilnya membawa `isError: true` dan body milik rute itu sendiri: agen membaca penolakan yang sama dengan yang akan dibaca seseorang.

## SQL

`sql_query` menjalankan satu statement lewat [`brevis-sql serve`](/id/docs/sql/index.md), yang memegang kredensial warehouse yang tidak dimiliki engine. Engine tidak menjalankan maupun membaca statement itu.

:::warning Penulisan diputuskan oleh koneksi, bukan oleh statement
Token tanpa `sql_write` dijauhkan dari koneksi mana pun yang menerima penulisan, **apa pun yang dikatakan statement-nya**, termasuk sebuah `SELECT`. Engine tidak mem-parse SQL untuk menebak maksudnya. Menulis membutuhkan tiga hal: `sql_write` menyala di file, `sql_write` di antara scope token, dan koneksi yang dibuka operatornya untuk penulisan.
:::

## Endpoint sebagai tool

Sebuah endpoint `brevis-sql-api` sudah merupakan apa yang disebut tool: sebuah nama, parameter bertipe, query read-only yang disiapkan, batas, dan cache. Ia menjadi tool ketika pemiliknya menyatakannya, di YAML-nya sendiri:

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

Tool-nya adalah `endpoint_<api>_<name>`, argumennya adalah parameter endpoint itu, dan mempublikasikan sudah cukup: tanpa restart. Endpoint tanpa blok `mcp:` tidak pernah menjadi tool.

Engine memanggil API dengan **kredensial miliknya sendiri**: bila `BREVIS_INTERNAL_TOKEN` diatur, engine menurunkan satu kredensial per API, dan API yang mengambil key-nya dari engine ini mengenalinya lewat daftar yang sudah disinkronkannya. Tidak ada yang membuat key untuk engine. `BREVIS_ENDPOINTS_KEY` tetap diutamakan bila diatur, untuk API yang key-nya bukan dari engine ini.

Satu kredensial, sehingga **setiap agen membaca sebagai satu tenant**: token MCP memilih tool yang mana, tidak pernah tenant yang mana. `BREVIS_ENDPOINTS_TENANT` menentukannya; tanpa itu, hanya endpoint yang dideklarasikan `tenant: none` yang menjadi tool.

## Run dan jadwal

`trigger_workflow`, `cancel_run`, `pause_workflow`, dan `resume_workflow` adalah rute di balik tombol-tombol console, beserta penolakannya: parameter yang tidak diterima workflow, slot di luar cron, workflow tanpa jadwal.

- **Jeda dan lanjutkan menyebut state yang diinginkannya.** Menjeda dua kali menjeda sekali; tidak satu pun pernah membalik.
- **Siapa yang melakukannya dicatat** sebagai `mcp:<token name>`: pada run, di samping pemicunya, dan di feed ringkasan.
- **Klien diberi tahu apa risiko masing-masing.** `cancel_run` ditandai destruktif, sehingga klien yang bertanya dulu kepada seseorang akan bertanya sebelum menjalankannya.

## Stream sebagai tool

Sebuah stream [gateway](/id/docs/ingestion/index.md) menjadi tool yang menulis ketika pemiliknya menyatakannya:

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

Tool-nya adalah `ingest_<gateway>_<stream>`. Engine menahan setiap event pada `input_schema` sebelum ia berangkat, lalu mem-post-nya ke stream seperti yang dilakukan producer mana pun: identitas, buffer, dan dead letter yang sama.

Engine hanya mem-post ke gateway yang didaftarkan operator di `BREVIS_GATEWAY_URLS`, dengan kredensial miliknya sendiri, seperti pada endpoint (`BREVIS_GATEWAY_KEY` tetap diutamakan bila diatur). Ia tidak pernah mengikuti alamat yang dibawa sebuah manifest.

## Apakah ini sebuah tool?

Blok `mcp:` meminta; tidak menjamin. Halaman endpoint dan halaman stream di konsol menyebutkan keadaan masing-masing: nama tool dan scope yang menjangkaunya, atau mengapa tool itu tidak terdaftar. `get_endpoint` dan `get_stream` menjawab hal yang sama di bawah `mcp`.

| alasan | artinya | yang perlu dilakukan |
|---|---|---|
| `mcp_off` | engine tidak punya `mcp.yml` | atur `BREVIS_MCP_FILE` |
| `group_off` | file membiarkan `endpoints` atau `ingest` mati | nyalakan grupnya |
| `not_callable` | engine tidak punya alamat untuk API atau gateway | daftarkan di `BREVIS_ENDPOINTS_URLS` atau `BREVIS_GATEWAY_URLS` |
| `tenant_unset` | endpoint-nya `tenant: key` dan tidak ada tenant yang ditentukan untuk engine | atur `BREVIS_ENDPOINTS_TENANT` |
| `name_taken` | tool lain sudah memakai nama itu | ganti nama salah satunya |
| `name_too_long` | namanya lebih dari 64 karakter | pendekkan nama API atau endpoint |
| `refused` | tool-nya salah bentuk; halaman menampilkan kata-kata engine | perbaiki yang disebutkannya |

Panggilan yang menjawab `401` dengan `"code": "engine_key_refused"` berarti API atau gateway menolak kredensial **milik engine**, bukan token agen: layanan itu belum menyinkronkan daftar key-nya (hingga 30 detik setelah mulai), atau key-nya bukan dari engine ini.

## Apa yang dicatat

Setiap panggilan tool adalah satu baris log (`mcp call`) dengan token, tool, hasil, waktu yang dibutuhkan, dan **nama** argumennya. Nilai tidak dicatat di log, kecuali statement dari `sql_query`.

Request dihitung per token pada `/metrics` milik engine, sehingga halaman sebuah token di console menampilkan trafiknya seperti halaman token gateway.
