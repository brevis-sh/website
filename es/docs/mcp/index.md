# MCP

> El engine como herramientas para un agente: leer runs y logs, consultar datos, llamar endpoints, disparar workflows y enviar eventos, con un token con alcances.

*https://brevis.sh/es/docs/mcp/ · brevis.sh docs (es)*

---

El engine sirve el [Model Context Protocol](https://modelcontextprotocol.io) en `POST /mcp`, de modo que un agente (Claude Code, Cursor, cualquier cosa que hable MCP por HTTP) lee y opera Brevis como lo hace la [console](/es/docs/console/index.md).

Es una capa fina: **cada herramienta es una de las rutas del propio engine**, llamada como el operador `mcp:<token name>`. Nada se implementa dos veces, y un agente no puede hacer nada que la console no pueda.

## Tres interruptores

MCP está apagado hasta que lo enciendes, y los tres deben coincidir antes de que un agente llegue a una herramienta:

1. el engine tiene `BREVIS_MCP_FILE`, y ese archivo enciende el **grupo** de la herramienta;
2. quien llama presenta un **token MCP** emitido en la console;
3. ese token lleva el grupo como uno de sus **alcances**.

Una herramienta que falla en cualquiera de ellos no aparece en la lista, y responde como una herramienta que no existe.

## Los grupos y sus herramientas

| grupo | herramientas | qué hace un agente con él |
|---|---|---|
| `workflows` | `list_workflows`, `get_workflow`, `get_workflow_graph` | lee los workflows: programación, estado, el YAML publicado, el grafo |
| `runs` | `list_runs`, `get_run`, `get_run_graph`, `get_run_log`, `get_overview`, `get_attention` | lee los runs, sus steps, parámetros y logs, y lo que está fallando o retrasado |
| `catalog` | `list_destinations`, `get_destination` | lee cada destino, quién escribe en él y si está al día |
| `streams` | `list_streams`, `get_stream`, `list_stream_metrics`, `get_stream_metrics`, `list_loads`, `get_load` | lee los streams del gateway, su volumen y los steps que cargan datos |
| `endpoints` | `list_endpoints`, `get_endpoint`, `list_endpoint_metrics`, `get_endpoint_metrics`, `endpoint_<api>_<name>` | lee los endpoints publicados y **llama a los que pidieron ser una herramienta** |
| `sql` | `sql_tree`, `sql_describe`, `sql_query`, `sql_cost` | explora una conexión y ejecuta una sentencia a través de `brevis-sql serve` |
| `sql_write` | (ninguna herramienta propia) | permite que `sql_query` llegue a una conexión que acepta escrituras |
| `trigger` | `trigger_workflow`, `cancel_run` | inicia un run, ahora o para un slot pasado, y detiene uno |
| `schedule` | `pause_workflow`, `resume_workflow` | pausa y reanuda la programación de un workflow |
| `ingest` | `ingest_<gateway>_<stream>` | **envía eventos a los streams que pidieron ser una herramienta** |

Los cuatro primeros grupos solo leen. Un agente nunca crea ni edita un workflow: eso sigue siendo un repositorio y `brevis publish`.

## Cómo encenderlo

Escribe el archivo y apunta el engine hacia él:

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

El archivo se lee una vez, al arrancar, y de forma estricta: una clave desconocida, un grupo desconocido o un grupo que no puede funcionar en este engine detiene el engine, con la clave nombrada. Un error de tipeo en un interruptor no debe leerse ni como apagado ni como encendido. Sin `BREVIS_MCP_FILE`, `/mcp` responde `404`.

## Emite un token

En la console, **Tokens de API → Nuevo token → MCP**: un nombre y al menos un alcance. Los alcances son los diez nombres de grupo. El secreto se muestra una sola vez.

La página Tokens de API dice si el servidor MCP está encendido, con qué nombre y con qué grupos, y marca los alcances cuyo grupo el archivo mantiene apagado.

Un token MCP se rota y se revoca en la misma página que el de un gateway. **Un token revocado deja de funcionar en un máximo de 30 segundos.** Una sesión de la console no es un token MCP, y un token MCP no abre nada más que `/mcp`.

## Conecta un cliente

El transporte es HTTP simple: un `POST /mcp` por mensaje JSON-RPC 2.0, con `Authorization: Bearer <token>`. No hay sesión, ni stream, ni flujo OAuth, así que al cliente hay que indicarle el header.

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

Cualquier otro cliente: su tipo de servidor HTTP (o "streamable HTTP"), la URL `<console>/mcp` y el mismo header. Las versiones del protocolo que se hablan son `2025-06-18`, `2025-03-26` y `2024-11-05`.

## Qué responde una herramienta

El JSON que recibe la propia pantalla de la console, como texto. Ninguna respuesta supera `limits.max_response_bytes`: una lista que lo haría se corta desde el final y lo dice (`"truncated": true`), de modo que el agente pide la página siguiente o acota el filtro.

Cuando la ruta detrás de una herramienta rechaza, el resultado lleva `isError: true` y el cuerpo de la propia ruta: el agente lee el mismo rechazo que leería una persona.

## SQL

`sql_query` ejecuta una sentencia a través de [`brevis-sql serve`](/es/docs/sql/index.md), que guarda la credencial de warehouse que el engine no tiene. El engine no ejecuta ni lee la sentencia.

:::warning Las escrituras las decide la conexión, no la sentencia
Un token sin `sql_write` queda fuera de cualquier conexión que acepte escrituras, **diga lo que diga la sentencia**, incluido un `SELECT`. El engine no parsea el SQL para adivinar su intención. Escribir requiere tres cosas: `sql_write` encendido en el archivo, `sql_write` entre los alcances del token y una conexión que su operador abrió a las escrituras.
:::

## Endpoints como herramientas

Un endpoint de `brevis-sql-api` ya es lo que es una herramienta: un nombre, parámetros tipados, una consulta preparada de solo lectura, límites y una caché. Se convierte en herramienta cuando su dueño lo dice, en su propio YAML:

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

La herramienta es `endpoint_<api>_<name>`, sus argumentos son los parámetros del endpoint, y publicar es todo lo que hace falta: sin reinicio. Un endpoint sin bloque `mcp:` nunca es una herramienta.

El engine llama a la API con **una credencial propia**: con `BREVIS_INTERNAL_TOKEN` definido, deriva una por API, y una API que recibe sus claves de este engine la conoce por la lista que ya sincroniza. Nadie crea una clave para el engine. `BREVIS_ENDPOINTS_KEY` sigue prevaleciendo cuando está definida, para una API cuyas claves no son de este engine.

Una credencial, así que **cada agente lee como un único tenant**: un token MCP elige qué herramientas, nunca qué tenant. `BREVIS_ENDPOINTS_TENANT` dice cuál es; sin él, solo los endpoints declarados `tenant: none` son herramientas.

## Runs y programaciones

`trigger_workflow`, `cancel_run`, `pause_workflow` y `resume_workflow` son las rutas detrás de los botones de la console, con sus rechazos: un parámetro que el workflow no acepta, un slot fuera del cron, un workflow sin programación.

- **Pausar y reanudar dicen el estado que quieren.** Pausar dos veces pausa una vez; ninguna de las dos invierte nunca.
- **Quién lo hizo queda registrado** como `mcp:<token name>`: en el run, junto a su disparador, y en el feed del resumen.
- **Al cliente se le dice qué arriesga cada una.** `cancel_run` está marcada como destructiva, así que un cliente que le pregunta primero a una persona pregunta antes de ella.

## Streams como herramientas

Un stream del [gateway](/es/docs/ingestion/index.md) se convierte en una herramienta que escribe cuando su dueño lo dice:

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

La herramienta es `ingest_<gateway>_<stream>`. El engine comprueba cada evento contra `input_schema` antes de que salga, y luego lo envía al stream como lo hace cualquier productor: la misma identidad, el mismo buffer y el mismo dead letter.

El engine envía solo a los gateways que el operador listó en `BREVIS_GATEWAY_URLS`, con una credencial propia, como en los endpoints (`BREVIS_GATEWAY_KEY` sigue prevaleciendo cuando está definida). Nunca sigue una dirección que lleva un manifiesto.

## ¿Es una herramienta?

Un bloque `mcp:` lo pide; no lo garantiza. La página del endpoint y la del stream en la consola dicen cómo está cada uno: el nombre de la herramienta y el scope que la alcanza, o por qué no aparece en la lista. `get_endpoint` y `get_stream` responden lo mismo en `mcp`.

| motivo | qué significa | qué hacer |
|---|---|---|
| `mcp_off` | el engine no tiene `mcp.yml` | define `BREVIS_MCP_FILE` |
| `group_off` | el archivo mantiene `endpoints` o `ingest` apagado | activa el grupo |
| `not_callable` | el engine no tiene dirección para la API o el gateway | lístalo en `BREVIS_ENDPOINTS_URLS` o `BREVIS_GATEWAY_URLS` |
| `tenant_unset` | el endpoint es `tenant: key` y no se definió un tenant para el engine | define `BREVIS_ENDPOINTS_TENANT` |
| `name_taken` | otra herramienta ya tiene ese nombre | renombra una de ellas |
| `name_too_long` | el nombre supera los 64 caracteres | acorta el nombre de la API o del endpoint |
| `refused` | la herramienta está mal formada; la página muestra las palabras del engine | corrige lo que señala |

Una llamada que responde `401` con `"code": "engine_key_refused"` es la API o el gateway rechazando la credencial **del engine**, nunca el token del agente: el servicio aún no sincronizó su lista de claves (hasta 30 segundos después de arrancar), o sus claves no son de este engine.

## Qué queda registrado

Cada llamada a una herramienta es una línea de log (`mcp call`) con el token, la herramienta, el resultado, el tiempo que tardó y los **nombres** de los argumentos. Los valores no se registran, salvo la sentencia de `sql_query`.

Las solicitudes se cuentan por token en el `/metrics` del engine, así que la página de un token en la console muestra su tráfico como la de un token de gateway.
