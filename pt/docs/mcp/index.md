# MCP

> O engine como ferramentas para um agente: ler runs e logs, consultar dados, chamar endpoints, disparar workflows e enviar eventos, com um token com escopos.

*https://brevis.sh/pt/docs/mcp/ · brevis.sh docs (pt-BR)*

---

O engine serve o [Model Context Protocol](https://modelcontextprotocol.io) em `POST /mcp`, então um agente (Claude Code, Cursor, qualquer coisa que fale MCP por HTTP) lê e opera o Brevis do jeito que o [console](/pt/docs/console/index.md) faz.

É uma camada fina: **toda ferramenta é uma das rotas do próprio engine**, chamada como o operador `mcp:<token name>`. Nada é implementado duas vezes, e um agente não faz nada que o console não faça.

## Três interruptores

O MCP fica desligado até você ligar, e os três precisam concordar antes que um agente alcance uma ferramenta:

1. o engine tem `BREVIS_MCP_FILE`, e esse arquivo liga o **grupo** da ferramenta;
2. quem chama apresenta um **token MCP** emitido no console;
3. esse token carrega o grupo como um dos seus **escopos**.

Uma ferramenta que falha em qualquer um deles não é listada, e responde como uma ferramenta que não existe.

## Os grupos e suas ferramentas

| grupo | ferramentas | o que um agente faz com ele |
|---|---|---|
| `workflows` | `list_workflows`, `get_workflow`, `get_workflow_graph` | lê os workflows: agenda, estado, o YAML publicado, o grafo |
| `runs` | `list_runs`, `get_run`, `get_run_graph`, `get_run_log`, `get_overview`, `get_attention` | lê os runs, seus passos, parâmetros e logs, e o que está falhando ou atrasado |
| `catalog` | `list_destinations`, `get_destination` | lê cada destino, quem escreve nele e se ele está em dia |
| `streams` | `list_streams`, `get_stream`, `list_stream_metrics`, `get_stream_metrics`, `list_loads`, `get_load` | lê os streams do gateway, o volume deles e os passos que carregam dados |
| `endpoints` | `list_endpoints`, `get_endpoint`, `list_endpoint_metrics`, `get_endpoint_metrics`, `endpoint_<api>_<name>` | lê os endpoints publicados e **chama os que pediram para ser uma ferramenta** |
| `sql` | `sql_tree`, `sql_describe`, `sql_query`, `sql_cost` | explora uma conexão e roda um statement pelo `brevis-sql serve` |
| `sql_write` | (nenhuma ferramenta própria) | deixa o `sql_query` alcançar uma conexão que aceita escritas |
| `trigger` | `trigger_workflow`, `cancel_run` | inicia um run, agora ou para um slot passado, e interrompe um |
| `schedule` | `pause_workflow`, `resume_workflow` | pausa e retoma a agenda de um workflow |
| `ingest` | `ingest_<gateway>_<stream>` | **envia eventos aos streams que pediram para ser uma ferramenta** |

Os quatro primeiros grupos só leem. Um agente nunca cria nem edita um workflow: isso continua sendo um repositório e `brevis publish`.

## Como ligar

Escreva o arquivo e aponte o engine para ele:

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

O arquivo é lido uma vez, na subida, e de forma estrita: uma chave desconhecida, um grupo desconhecido ou um grupo que não pode funcionar neste engine impede o engine de subir, com a chave nomeada. Um erro de digitação num interruptor não pode ser lido nem como desligado nem como ligado. Sem `BREVIS_MCP_FILE`, `/mcp` responde `404`.

## Emita um token

No console, **Tokens de API → Novo token → MCP**: um nome e pelo menos um escopo. Os escopos são os dez nomes de grupo. O segredo é mostrado uma vez.

A página Tokens de API diz se o servidor MCP está ligado, com que nome e com quais grupos, e marca os escopos cujo grupo o arquivo mantém desligado.

Um token MCP é rotacionado e revogado na mesma página que o de um gateway. **Um token revogado para de funcionar em até 30 segundos.** Uma sessão do console não é um token MCP, e um token MCP não abre nada além de `/mcp`.

## Conecte um cliente

O transporte é HTTP puro: um `POST /mcp` por mensagem JSON-RPC 2.0, com `Authorization: Bearer <token>`. Não há sessão, nem stream, nem fluxo OAuth, então o cabeçalho precisa ser informado ao cliente.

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

Qualquer outro cliente: o tipo de servidor HTTP (ou "streamable HTTP") dele, a URL `<console>/mcp` e o mesmo cabeçalho. As versões do protocolo faladas são `2025-06-18`, `2025-03-26` e `2024-11-05`.

## O que uma ferramenta responde

O JSON que a própria tela do console recebe, como texto. Nenhuma resposta passa de `limits.max_response_bytes`: uma lista que passaria é cortada a partir do fim e diz isso (`"truncated": true`), então o agente pede a próxima página ou estreita o filtro.

Quando a rota por trás de uma ferramenta recusa, o resultado carrega `isError: true` e o corpo da própria rota: o agente lê a mesma recusa que uma pessoa leria.

## SQL

O `sql_query` roda um statement pelo [`brevis-sql serve`](/pt/docs/sql/index.md), que guarda a credencial de warehouse que o engine não tem. O engine não roda nem lê o statement.

:::warning Escritas são decididas pela conexão, não pelo statement
Um token sem `sql_write` é mantido fora de qualquer conexão que aceite escritas, **diga o statement o que disser**, inclusive um `SELECT`. O engine não analisa o SQL para adivinhar a intenção dele. Escrever exige três coisas: `sql_write` ligado no arquivo, `sql_write` entre os escopos do token e uma conexão que o operador dela abriu para escritas.
:::

## Endpoints como ferramentas

Um endpoint do `brevis-sql-api` já é o que uma ferramenta é: um nome, parâmetros tipados, uma consulta preparada somente-leitura, limites e um cache. Ele vira uma ferramenta quando o dono dele diz isso, no próprio YAML:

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

A ferramenta é `endpoint_<api>_<name>`, os argumentos dela são os parâmetros do endpoint, e publicar é tudo o que é preciso: sem reinício. Um endpoint sem bloco `mcp:` nunca é uma ferramenta.

O engine chama a API com **uma credencial própria**: com `BREVIS_INTERNAL_TOKEN` definido, ele deriva uma por API, e uma API que recebe suas chaves deste engine a conhece pela lista que já sincroniza. Ninguém cria uma chave para o engine. `BREVIS_ENDPOINTS_KEY` ainda prevalece quando definida, para uma API cujas chaves não são deste engine.

Uma credencial, então **todo agente lê como um único tenant**: um token MCP escolhe quais ferramentas, nunca qual tenant. `BREVIS_ENDPOINTS_TENANT` diz qual é; sem ele, só os endpoints declarados `tenant: none` são ferramentas.

## Runs e agendas

`trigger_workflow`, `cancel_run`, `pause_workflow` e `resume_workflow` são as rotas por trás dos botões do console, com as recusas delas: um parâmetro que o workflow não aceita, um slot fora do cron, um workflow sem agenda.

- **Pausar e retomar dizem o estado que querem.** Pausar duas vezes pausa uma vez; nenhum dos dois jamais inverte.
- **Quem fez fica registrado** como `mcp:<token name>`: no run, ao lado do disparo dele, e no feed da visão geral.
- **O cliente é informado do que cada uma arrisca.** `cancel_run` é marcada como destrutiva, então um cliente que pergunta antes a uma pessoa pergunta antes dela.

## Streams como ferramentas

Um stream do [gateway](/pt/docs/ingestion/index.md) vira uma ferramenta que escreve quando o dono dele diz isso:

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

A ferramenta é `ingest_<gateway>_<stream>`. O engine confere cada evento contra o `input_schema` antes que ele saia, e então o envia ao stream como qualquer produtor faz: a mesma identidade, o mesmo buffer e a mesma fila de descarte.

O engine envia apenas aos gateways que o operador listou em `BREVIS_GATEWAY_URLS`, com uma credencial própria, como nos endpoints (`BREVIS_GATEWAY_KEY` ainda prevalece quando definida). Ele nunca segue um endereço que um manifest carrega.

## É uma ferramenta?

Um bloco `mcp:` pede; não garante. A página do endpoint e a do stream no console dizem como cada um está: o nome da ferramenta e o escopo que a alcança, ou por que ela não está listada. `get_endpoint` e `get_stream` respondem o mesmo em `mcp`.

| motivo | o que significa | o que fazer |
|---|---|---|
| `mcp_off` | o engine não tem `mcp.yml` | defina `BREVIS_MCP_FILE` |
| `group_off` | o arquivo mantém `endpoints` ou `ingest` desligado | ligue o grupo |
| `not_callable` | o engine não tem endereço para a API ou o gateway | liste-o em `BREVIS_ENDPOINTS_URLS` ou `BREVIS_GATEWAY_URLS` |
| `tenant_unset` | o endpoint é `tenant: key` e nenhum tenant foi definido para o engine | defina `BREVIS_ENDPOINTS_TENANT` |
| `name_taken` | outra ferramenta já tem esse nome | renomeie uma delas |
| `name_too_long` | o nome passa de 64 caracteres | encurte o nome da API ou do endpoint |
| `refused` | a ferramenta está malformada; a página mostra as palavras do engine | corrija o que ela aponta |

Uma chamada que responde `401` com `"code": "engine_key_refused"` é a API ou o gateway recusando a credencial **do engine**, nunca o token do agente: o serviço ainda não sincronizou a lista de chaves (até 30 segundos depois de subir), ou as chaves dele não são deste engine.

## O que fica registrado

Cada chamada de ferramenta é uma linha de log (`mcp call`) com o token, a ferramenta, o resultado, o tempo que levou e os **nomes** dos argumentos. Os valores não são registrados, exceto o statement do `sql_query`.

As requisições são contadas por token no `/metrics` do engine, então a página de um token no console mostra o tráfego dele como a de um token de gateway.
