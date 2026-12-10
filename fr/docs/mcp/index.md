# MCP

> Le moteur en outils pour un agent : lire runs et logs, interroger les données, appeler des endpoints, déclencher des workflows, derrière un jeton à portées.

*https://brevis.sh/fr/docs/mcp/ · brevis.sh docs (fr)*

---

Le moteur sert le [Model Context Protocol](https://modelcontextprotocol.io) sur `POST /mcp`, de sorte qu'un agent (Claude Code, Cursor, tout ce qui parle MCP sur HTTP) lit et opère Brevis comme le fait la [console](/fr/docs/console/index.md).

C'est une couche fine : **chaque outil est l'une des routes du moteur lui-même**, appelée en tant qu'opérateur `mcp:<token name>`. Rien n'est implémenté deux fois, et un agent ne peut rien faire que la console ne puisse faire.

## Trois interrupteurs

MCP est éteint tant que vous ne l'allumez pas, et les trois doivent s'accorder avant qu'un agent n'atteigne un outil :

1. le moteur a `BREVIS_MCP_FILE`, et ce fichier allume le **groupe** de l'outil ;
2. l'appelant présente un **jeton MCP** émis dans la console ;
3. ce jeton porte le groupe parmi ses **portées**.

Un outil qui échoue à l'un d'eux n'est pas listé, et répond comme un outil qui n'existe pas.

## Les groupes et leurs outils

| groupe | outils | ce qu'un agent en fait |
|---|---|---|
| `workflows` | `list_workflows`, `get_workflow`, `get_workflow_graph` | lit les workflows : planification, état, le YAML publié, le graphe |
| `runs` | `list_runs`, `get_run`, `get_run_graph`, `get_run_log`, `get_overview`, `get_attention` | lit les runs, leurs steps, leurs paramètres et leurs logs, et ce qui échoue ou est en retard |
| `catalog` | `list_destinations`, `get_destination` | lit chaque destination, qui l'écrit et si elle est à l'heure |
| `streams` | `list_streams`, `get_stream`, `list_stream_metrics`, `get_stream_metrics`, `list_loads`, `get_load` | lit les streams du gateway, leur volume, et les steps qui chargent des données |
| `endpoints` | `list_endpoints`, `get_endpoint`, `list_endpoint_metrics`, `get_endpoint_metrics`, `endpoint_<api>_<name>` | lit les endpoints publiés et **appelle ceux qui ont demandé à être un outil** |
| `sql` | `sql_tree`, `sql_describe`, `sql_query`, `sql_cost` | explore une connexion et exécute une instruction via `brevis-sql serve` |
| `sql_write` | (pas d'outil à lui) | laisse `sql_query` atteindre une connexion qui accepte les écritures |
| `trigger` | `trigger_workflow`, `cancel_run` | démarre un run, maintenant ou pour un slot passé, et en arrête un |
| `schedule` | `pause_workflow`, `resume_workflow` | met en pause et reprend la planification d'un workflow |
| `ingest` | `ingest_<gateway>_<stream>` | **envoie des événements aux streams qui ont demandé à être un outil** |

Les quatre premiers groupes ne font que lire. Un agent ne crée ni ne modifie jamais un workflow : cela reste un dépôt et `brevis publish`.

## L'allumer

Écrivez le fichier et pointez le moteur dessus :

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

Le fichier est lu une fois, au démarrage, et strictement : une clé inconnue, un groupe inconnu, ou un groupe qui ne peut pas fonctionner dans ce moteur arrête le moteur en nommant la clé. Une faute de frappe dans un interrupteur ne doit se lire ni comme éteint ni comme allumé. Sans `BREVIS_MCP_FILE`, `/mcp` répond `404`.

## Émettre un jeton

Dans la console, **Jetons d'API → Nouveau jeton → MCP** : un nom et au moins une portée. Les portées sont les dix noms de groupes. Le secret est affiché une seule fois.

La page Jetons d'API dit si le serveur MCP est allumé, sous quel nom et avec quels groupes, et marque les portées dont le fichier garde le groupe éteint.

Un jeton MCP est renouvelé et révoqué sur la même page que celui d'un gateway. **Un jeton révoqué cesse de fonctionner en moins de 30 secondes.** Une session de la console n'est pas un jeton MCP, et un jeton MCP n'ouvre rien d'autre que `/mcp`.

## Connecter un client

Le transport est du simple HTTP : un `POST /mcp` par message JSON-RPC 2.0, avec `Authorization: Bearer <token>`. Il n'y a ni session, ni stream, ni flux OAuth, donc l'en-tête doit être indiqué au client.

```bash
export BREVIS_URL=https://brevis.example.com
export BREVIS_MCP_TOKEN=...   # from the console, shown once

curl -s "$BREVIS_URL/mcp" \
  -H "Authorization: Bearer $BREVIS_MCP_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Claude Code :

```bash
claude mcp add --transport http brevis "$BREVIS_URL/mcp" \
  --header "Authorization: Bearer $BREVIS_MCP_TOKEN"
```

Tout autre client : son type de serveur HTTP (ou « streamable HTTP »), l'URL `<console>/mcp`, et le même en-tête. Les versions du protocole parlées sont `2025-06-18`, `2025-03-26` et `2024-11-05`.

## Ce qu'un outil répond

Le JSON que reçoit l'écran de la console lui-même, sous forme de texte. Aucune réponse ne dépasse `limits.max_response_bytes` : une liste qui le ferait est coupée par la fin et le dit (`"truncated": true`), de sorte que l'agent demande la page suivante ou resserre le filtre.

Quand la route derrière un outil refuse, le résultat porte `isError: true` et le corps de la route elle-même : l'agent lit le même refus qu'une personne lirait.

## SQL

`sql_query` exécute une instruction via [`brevis-sql serve`](/fr/docs/sql/index.md), qui détient l'identifiant d'entrepôt que le moteur ne détient pas. Le moteur n'exécute ni ne lit l'instruction.

:::warning Les écritures sont décidées par la connexion, pas par l'instruction
Un jeton sans `sql_write` est tenu à l'écart de toute connexion qui accepte les écritures, **quoi que dise l'instruction**, un `SELECT` compris. Le moteur n'analyse pas le SQL pour deviner son intention. Écrire demande trois choses : `sql_write` allumé dans le fichier, `sql_write` parmi les portées du jeton, et une connexion que son opérateur a ouverte aux écritures.
:::

## Les endpoints comme outils

Un endpoint de `brevis-sql-api` est déjà ce qu'est un outil : un nom, des paramètres typés, une requête préparée en lecture seule, des limites et un cache. Il devient un outil quand son propriétaire le dit, dans son propre YAML :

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

L'outil est `endpoint_<api>_<name>`, ses arguments sont les paramètres de l'endpoint, et publier suffit : pas de redémarrage. Un endpoint sans bloc `mcp:` n'est jamais un outil.

Le moteur appelle l'API avec **un identifiant qui lui est propre** : avec `BREVIS_INTERNAL_TOKEN` défini, il en dérive un par API, et une API qui reçoit ses clés de ce moteur le connaît par la liste qu'elle synchronise déjà. Personne ne crée de clé pour le moteur. `BREVIS_ENDPOINTS_KEY` l'emporte toujours quand elle est définie, pour une API dont les clés ne viennent pas de ce moteur.

Un seul identifiant, donc **chaque agent lit en tant qu'un seul tenant** : un jeton MCP choisit quels outils, jamais quel tenant. `BREVIS_ENDPOINTS_TENANT` le désigne ; sans lui, seuls les endpoints déclarés `tenant: none` sont des outils.

## Runs et planifications

`trigger_workflow`, `cancel_run`, `pause_workflow` et `resume_workflow` sont les routes derrière les boutons de la console, avec leurs refus : un paramètre que le workflow n'accepte pas, un slot hors du cron, un workflow sans planification.

- **La pause et la reprise disent l'état qu'elles veulent.** Mettre en pause deux fois met en pause une fois ; aucune n'inverse jamais.
- **Qui l'a fait est enregistré** sous la forme `mcp:<token name>` : sur le run, à côté de son déclencheur, et dans le fil de la vue d'ensemble.
- **Le client est informé de ce que chacune risque.** `cancel_run` est marqué comme destructif, de sorte qu'un client qui demande d'abord à une personne demande avant lui.

## Les streams comme outils

Un stream d'un [gateway](/fr/docs/ingestion/index.md) devient un outil qui écrit quand son propriétaire le dit :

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

L'outil est `ingest_<gateway>_<stream>`. Le moteur vérifie chaque événement contre `input_schema` avant qu'il ne parte, puis l'envoie par POST au stream comme le fait n'importe quel producteur : la même identité, le même buffer et la même dead letter.

Le moteur n'envoie qu'aux gateways que l'opérateur a listés dans `BREVIS_GATEWAY_URLS`, avec un identifiant qui lui est propre, comme pour les endpoints (`BREVIS_GATEWAY_KEY` l'emporte toujours quand elle est définie). Il ne suit jamais une adresse portée par un manifeste.

## Est-ce un outil ?

Un bloc `mcp:` demande ; il ne garantit rien. La page de l'endpoint et celle du stream dans la console disent où chacun en est : le nom de l'outil et le scope qui l'atteint, ou pourquoi il n'est pas listé. `get_endpoint` et `get_stream` répondent la même chose sous `mcp`.

| raison | ce que cela signifie | que faire |
|---|---|---|
| `mcp_off` | le moteur n'a pas de `mcp.yml` | définissez `BREVIS_MCP_FILE` |
| `group_off` | le fichier garde `endpoints` ou `ingest` désactivé | activez le groupe |
| `not_callable` | le moteur n'a pas d'adresse pour l'API ou le gateway | listez-le dans `BREVIS_ENDPOINTS_URLS` ou `BREVIS_GATEWAY_URLS` |
| `tenant_unset` | l'endpoint est `tenant: key` et aucun tenant n'est défini pour le moteur | définissez `BREVIS_ENDPOINTS_TENANT` |
| `name_taken` | un autre outil porte déjà ce nom | renommez l'un des deux |
| `name_too_long` | le nom dépasse 64 caractères | raccourcissez le nom de l'API ou de l'endpoint |
| `refused` | l'outil est mal formé ; la page montre les mots du moteur | corrigez ce qu'elle désigne |

Un appel qui répond `401` avec `"code": "engine_key_refused"` est l'API ou le gateway qui refuse l'identifiant **du moteur**, jamais le jeton de l'agent : le service n'a pas encore synchronisé sa liste de clés (jusqu'à 30 secondes après un démarrage), ou ses clés ne viennent pas de ce moteur.

## Ce qui est enregistré

Chaque appel d'outil est une ligne de log (`mcp call`) avec le jeton, l'outil, le résultat, le temps pris et les **noms** des arguments. Les valeurs ne sont pas journalisées, sauf l'instruction de `sql_query`.

Les requêtes sont comptées par jeton sur le `/metrics` du moteur, de sorte que la page d'un jeton dans la console montre son trafic comme celle d'un jeton de gateway.
