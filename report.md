# Отчет по ДЗ 5

Выполнено на 10 баллов

## 4. Готовый инструмент на localhost

`initialize`

```
curl -sS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

`notifications/initialized`

```
curl -sS -i http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
HTTP/1.1 202 Accepted
content-length: 0
```

`tools/list`

```
curl -sS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

`tools/call`

```
curl -sS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}'
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

В `inputSchema` у `ping` пустой объект `properties`, обязательных полей нет. Поэтому передал `arguments: {}`.

## 6. Поиск аудитории на localhost

Вывод тестов

```
.venv/bin/python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

Повторил `tools/list` после регистрации поиска.

```
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

Вызовы для `orbit` и `ORBIT`

```
curl -sS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

```
curl -sS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'
{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ВМ

При работающем интернете можно собрать и запустить контейнер так.

```bash
cd starter
docker build -t hw5-clubs .
docker run -d --name hw5-clubs -p 127.0.0.1:8000:8000 hw5-clubs
```

Использовал Ubuntu 24.04 в WSL 2 на своём ПК. Из-за таймаутов заранее загрузил образ Python в Docker, а пакеты из PyPI — в `/tmp/hw5wheels`. Для сборки указал локальный источник в копии requirements.txt.

```bash
cd starter
mkdir -p /tmp/hw5-build
cp Dockerfile server.py tools.py schedule.json /tmp/hw5-build/
printf '%s\n' '--no-index' '--find-links http://127.0.0.1:8765/' > /tmp/hw5-build/requirements.txt
cat requirements.txt >> /tmp/hw5-build/requirements.txt
python3 -m http.server 8765 --bind 127.0.0.1 --directory /tmp/hw5wheels >/dev/null 2>&1 &
pid=$!
trap 'kill $pid' EXIT
wsl.exe -d Ubuntu-24.04 -u root -- docker build --network=host -t hw5-clubs /tmp/hw5-build
wsl.exe -d Ubuntu-24.04 -u root -- docker run -d --name hw5-clubs -p 127.0.0.1:8000:8000 hw5-clubs
```

После `docker ps` повторил инициализацию из пункта 4 и проверил поиск.

```
wsl.exe -d Ubuntu-24.04 -u root -- docker ps
CONTAINER ID   IMAGE       COMMAND                  CREATED          STATUS          PORTS                      NAMES
35e8a47b414e   hw5-clubs   "python server.py --…"   15 seconds ago   Up 14 seconds   127.0.0.1:8000->8000/tcp   hw5-clubs

curl -sS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

curl -sS http://127.0.0.1:8000/mcp -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25' -d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'
{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

## 10. Вопрос ассистенту

Codex CLI 0.179.0, подключение по HTTP к контейнеру через `http://127.0.0.1:8000/mcp`. Имя сервера в Codex — `clubs`.

**Вопрос.** Где встречается клуб с идентификатором orbit?

Вызов из журнала Codex (`--json`)

```json
{"type":"item.completed","item":{"id":"item_3","type":"mcp_tool_call","server":"clubs","tool":"lookup_club_room","arguments":{"club_id":"orbit"},"result":{"content":[{"type":"text","text":"Б-204"}],"structured_content":{"result":"Б-204"}},"error":null,"status":"completed"}}
```

**Ответ Codex.** Клуб `orbit` встречается в аудитории **Б-204**.
