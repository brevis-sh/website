# MCP

> Engine, एजेंट के लिए टूल के रूप में: run और लॉग पढ़ना, डेटा query करना, endpoints कॉल करना, workflows ट्रिगर करना, events भेजना, scopes वाले token के पीछे।

*https://brevis.sh/hi/docs/mcp/ · brevis.sh docs (hi)*

---

Engine `POST /mcp` पर [Model Context Protocol](https://modelcontextprotocol.io) परोसता है, इसलिए एक एजेंट (Claude Code, Cursor, जो भी HTTP पर MCP बोलता है) Brevis को वैसे ही पढ़ता और चलाता है जैसे [console](/hi/docs/console/index.md) करता है।

यह एक पतली परत है: **हर टूल engine का अपना ही कोई route है**, जिसे ऑपरेटर `mcp:<token name>` के रूप में कॉल किया जाता है। कुछ भी दो बार लागू नहीं किया गया है, और एजेंट ऐसा कुछ नहीं कर सकता जो console नहीं कर सकता।

## तीन स्विच

MCP तब तक बंद है जब तक आप उसे चालू न करें, और एजेंट के किसी टूल तक पहुँचने से पहले तीनों का सहमत होना ज़रूरी है:

1. engine के पास `BREVIS_MCP_FILE` है, और वह फ़ाइल टूल के **समूह** को चालू करती है;
2. caller console में बनाया गया **MCP token** प्रस्तुत करता है;
3. उस token के **scopes** में वह समूह शामिल है।

जो टूल इनमें से किसी में भी विफल हो वह सूची में नहीं आता, और ऐसे टूल की तरह जवाब देता है जो मौजूद ही नहीं है।

## समूह और उनके टूल

| समूह | टूल | एजेंट इससे क्या करता है |
|---|---|---|
| `workflows` | `list_workflows`, `get_workflow`, `get_workflow_graph` | workflows पढ़ता है: शेड्यूल, स्थिति, प्रकाशित YAML, ग्राफ़ |
| `runs` | `list_runs`, `get_run`, `get_run_graph`, `get_run_log`, `get_overview`, `get_attention` | run, उनके steps, params और लॉग पढ़ता है, और यह कि क्या विफल हो रहा है या देर से है |
| `catalog` | `list_destinations`, `get_destination` | हर गंतव्य पढ़ता है, उसे कौन लिखता है और वह समय पर है या नहीं |
| `streams` | `list_streams`, `get_stream`, `list_stream_metrics`, `get_stream_metrics`, `list_loads`, `get_load` | gateway के streams, उनकी मात्रा, और डेटा लोड करने वाले steps पढ़ता है |
| `endpoints` | `list_endpoints`, `get_endpoint`, `list_endpoint_metrics`, `get_endpoint_metrics`, `endpoint_<api>_<name>` | प्रकाशित endpoints पढ़ता है और **उन्हें कॉल करता है जिन्होंने टूल बनना माँगा** |
| `sql` | `sql_tree`, `sql_describe`, `sql_query`, `sql_cost` | एक कनेक्शन को खँगालता है और `brevis-sql serve` के ज़रिए एक स्टेटमेंट चलाता है |
| `sql_write` | (अपना कोई टूल नहीं) | `sql_query` को ऐसे कनेक्शन तक पहुँचने देता है जो writes स्वीकार करता है |
| `trigger` | `trigger_workflow`, `cancel_run` | एक run शुरू करता है, अभी या किसी बीते slot के लिए, और एक को रोकता है |
| `schedule` | `pause_workflow`, `resume_workflow` | workflow के शेड्यूल को pause और resume करता है |
| `ingest` | `ingest_<gateway>_<stream>` | **उन streams को events भेजता है जिन्होंने टूल बनना माँगा** |

पहले चार समूह सिर्फ़ पढ़ते हैं। एजेंट कभी कोई workflow नहीं बनाता या बदलता: वह रिपॉज़िटरी और `brevis publish` का काम बना रहता है।

## इसे चालू करें

फ़ाइल लिखें और engine को उसकी ओर इंगित करें:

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

फ़ाइल एक बार पढ़ी जाती है, शुरू होते समय, और सख़्ती से: अज्ञात key, अज्ञात समूह, या ऐसा समूह जो इस engine में काम नहीं कर सकता, engine को रोक देता है और उस key का नाम बताता है। किसी स्विच में टाइपो न बंद पढ़ा जाना चाहिए, न चालू। `BREVIS_MCP_FILE` के बिना, `/mcp` `404` जवाब देता है।

## Token बनाएँ

Console में, **API टोकन → नया टोकन → MCP**: एक नाम और कम से कम एक scope। Scopes दस समूहों के नाम हैं। Secret एक बार दिखाया जाता है।

API टोकन पेज बताता है कि MCP server चालू है या नहीं, किस नाम से और किन समूहों के साथ, और उन scopes को चिह्नित करता है जिनका समूह फ़ाइल बंद रखती है।

MCP token उसी पेज पर बदला और रद्द किया जाता है जिस पर gateway का token। **रद्द किया गया token 30 सेकंड के भीतर काम करना बंद कर देता है।** Console का session MCP token नहीं है, और MCP token `/mcp` के सिवा कुछ नहीं खोलता।

## क्लाइंट कनेक्ट करें

Transport सादा HTTP है: हर JSON-RPC 2.0 संदेश के लिए एक `POST /mcp`, `Authorization: Bearer <token>` के साथ। कोई session नहीं, कोई stream नहीं और कोई OAuth प्रवाह नहीं, इसलिए क्लाइंट को header बताना पड़ता है।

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

कोई और क्लाइंट: उसका HTTP (या "streamable HTTP") server प्रकार, URL `<console>/mcp`, और वही header। बोले जाने वाले प्रोटोकॉल संस्करण `2025-06-18`, `2025-03-26` और `2024-11-05` हैं।

## टूल क्या जवाब देता है

वही JSON जो console की अपनी स्क्रीन पाती है, टेक्स्ट के रूप में। कोई जवाब `limits.max_response_bytes` से ऊपर नहीं जाता: जो सूची जाती, वह अंत से काटी जाती है और यह बताती है (`"truncated": true`), ताकि एजेंट अगला पेज माँगे या फ़िल्टर को संकरा करे।

जब टूल के पीछे का route मना करता है, तो नतीजे में `isError: true` और route का अपना body होता है: एजेंट वही इनकार पढ़ता है जो कोई व्यक्ति पढ़ता।

## SQL

`sql_query` एक स्टेटमेंट [`brevis-sql serve`](/hi/docs/sql/index.md) के ज़रिए चलाता है, जो warehouse का वह क्रेडेंशियल रखता है जो engine नहीं रखता। Engine स्टेटमेंट को न चलाता है, न पढ़ता है।

:::warning Writes का फ़ैसला कनेक्शन करता है, स्टेटमेंट नहीं
`sql_write` के बिना token को writes स्वीकार करने वाले हर कनेक्शन से दूर रखा जाता है, **स्टेटमेंट चाहे जो कहे**, `SELECT` भी। Engine SQL को parse करके उसकी मंशा का अनुमान नहीं लगाता। लिखने के लिए तीन चीज़ें चाहिए: फ़ाइल में `sql_write` चालू, token के scopes में `sql_write`, और ऐसा कनेक्शन जिसे उसके ऑपरेटर ने writes के लिए खोला हो।
:::

## टूल के रूप में endpoints

`brevis-sql-api` का endpoint पहले से वही है जो एक टूल होता है: एक नाम, typed पैरामीटर, एक तैयार केवल-पढ़ने वाली query, सीमाएँ और एक cache। वह टूल तब बनता है जब उसका मालिक ऐसा कहे, उसके अपने YAML में:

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

टूल `endpoint_<api>_<name>` है, उसके arguments endpoint के पैरामीटर हैं, और प्रकाशित करना ही काफ़ी है: कोई restart नहीं। जिस endpoint में `mcp:` block नहीं है वह कभी टूल नहीं होता।

Engine API को **अपने ही क्रेडेंशियल** से कॉल करता है: `BREVIS_INTERNAL_TOKEN` सेट होने पर वह हर API के लिए एक क्रेडेंशियल निकालता है, और जो API अपनी keys इसी engine से लेता है, वह उसे उसी सूची से जान लेता है जिसे वह पहले से सिंक करता है। Engine के लिए कोई key नहीं बनाता। `BREVIS_ENDPOINTS_KEY` सेट होने पर अब भी वही चलता है, उस API के लिए जिसकी keys इस engine की नहीं हैं।

एक क्रेडेंशियल, इसलिए **हर एजेंट एक ही tenant के रूप में पढ़ता है**: MCP token यह चुनता है कि कौन-से टूल, यह कभी नहीं कि कौन-सा tenant। `BREVIS_ENDPOINTS_TENANT` उसे तय करता है; उसके बिना सिर्फ़ `tenant: none` घोषित endpoints ही टूल होते हैं।

## Run और शेड्यूल

`trigger_workflow`, `cancel_run`, `pause_workflow` और `resume_workflow` console के बटनों के पीछे के routes हैं, उनके इनकारों के साथ: ऐसा पैरामीटर जो workflow नहीं लेता, cron से बाहर का slot, बिना शेड्यूल का workflow।

- **Pause और resume वह स्थिति कहते हैं जो वे चाहते हैं।** दो बार pause करना एक बार pause करता है; दोनों में से कोई कभी उलटता नहीं।
- **किसने किया, यह दर्ज होता है** `mcp:<token name>` के रूप में: run पर, उसके trigger के बगल में, और अवलोकन की फ़ीड में।
- **क्लाइंट को बताया जाता है कि हर एक में क्या जोखिम है।** `cancel_run` विनाशकारी के रूप में चिह्नित है, इसलिए जो क्लाइंट पहले किसी व्यक्ति से पूछता है वह इससे पहले पूछता है।

## टूल के रूप में streams

[Gateway](/hi/docs/ingestion/index.md) का stream लिखने वाला टूल तब बनता है जब उसका मालिक ऐसा कहे:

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

टूल `ingest_<gateway>_<stream>` है। Engine हर event को निकलने से पहले `input_schema` पर परखता है, फिर उसे stream पर वैसे ही post करता है जैसे कोई भी producer करता है: वही पहचान, buffer और dead letter।

Engine सिर्फ़ उन gateways पर post करता है जिन्हें ऑपरेटर ने `BREVIS_GATEWAY_URLS` में सूचीबद्ध किया है, अपने ही क्रेडेंशियल के साथ, जैसे endpoints में (`BREVIS_GATEWAY_KEY` सेट होने पर अब भी वही चलता है)। वह कभी उस पते का पीछा नहीं करता जो कोई manifest लेकर आता है।

## क्या यह टूल है?

`mcp:` ब्लॉक माँगता है; गारंटी नहीं देता। कंसोल में endpoint का और stream का पेज बताता है कि हर एक की स्थिति क्या है: टूल का नाम और उस तक पहुँचने वाला scope, या वह सूची में क्यों नहीं है। `get_endpoint` और `get_stream` यही बात `mcp` के तहत बताते हैं।

| कारण | इसका मतलब | क्या करें |
|---|---|---|
| `mcp_off` | engine के पास `mcp.yml` नहीं है | `BREVIS_MCP_FILE` सेट करें |
| `group_off` | फ़ाइल `endpoints` या `ingest` को बंद रखती है | ग्रुप चालू करें |
| `not_callable` | engine के पास API या gateway का पता नहीं है | उसे `BREVIS_ENDPOINTS_URLS` या `BREVIS_GATEWAY_URLS` में सूचीबद्ध करें |
| `tenant_unset` | endpoint `tenant: key` है और engine के लिए कोई tenant तय नहीं है | `BREVIS_ENDPOINTS_TENANT` सेट करें |
| `name_taken` | किसी और टूल का यही नाम है | दोनों में से एक का नाम बदलें |
| `name_too_long` | नाम 64 अक्षरों से लंबा है | API या endpoint का नाम छोटा करें |
| `refused` | टूल ग़लत बना है; पेज engine के शब्द दिखाता है | जो वह बताए उसे ठीक करें |

जो कॉल `401` के साथ `"code": "engine_key_refused"` लौटाए, उसमें API या gateway ने **engine का** क्रेडेंशियल अस्वीकार किया है, एजेंट का token नहीं: उस सेवा ने अभी अपनी key सूची सिंक नहीं की (शुरू होने के बाद 30 सेकंड तक), या उसकी keys इस engine की नहीं हैं।

## क्या दर्ज होता है

हर टूल कॉल एक लॉग पंक्ति (`mcp call`) है जिसमें token, टूल, नतीजा, लगा समय और arguments के **नाम** होते हैं। मान लॉग नहीं होते, `sql_query` के स्टेटमेंट को छोड़कर।

Requests engine के `/metrics` पर प्रति token गिने जाते हैं, इसलिए console में token का पेज उसका ट्रैफ़िक gateway के token की तरह दिखाता है।
