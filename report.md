# Отчет по ДЗ 5

Я нарешал на 8

## 4. Готовый инструмент на localhost

- `initialize`:
Команда:
```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {
        "name": "my-client",
        "version": "1.0"
      }
    }
  }'
```
Ответ:
```http
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 16:27:16 GMT
server: uvicorn
content-type: application/json
content-length: 275

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "prompts": {
        "listChanged": false
      },
      "resources": {
        "listChanged": false,
        "subscribe": false
      },
      "tools": {
        "listChanged": false
      }
    },
    "protocolVersion": "2025-11-25",
    "serverInfo": {
      "name": "Клубное расписание",
      "version": "0.1.0"
    }
  }
}
```
- `notifications/initialized`:
Команда:
```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
  }'
```
Ответ:
```http
HTTP/1.1 202 Accepted
date: Sat, 19 Dec 2026 16:31:46 GMT
server: uvicorn
content-type: application/json
content-length: 0
```
- `tools/list`:
Команда:
```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/list"
  }'
```
Ответ:
```http
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 16:35:21 GMT
server: uvicorn
content-type: application/json
content-length: 334

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      }
    ]
  }
}
```
- `tools/call`:
Команда:
```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "ping",
      "arguments": {}
    }
  }'
```
Ответ:
```http
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 16:44:39 GMT
server: uvicorn
content-type: application/json
content-length: 131

{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "pong",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "pong"
    }
  }
}
```
В `inputSchema` у `ping` `properties` пустой, а `required` отсутствует, поэтому я передал `"arguments": {}`.

## 6. Поиск аудитории на localhost

- Вывод тестов:
```
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.002s

OK
```
- Список инструментов после регистрации поиска:
```http
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 17:13:25 GMT
server: uvicorn
content-type: application/json
content-length: 767

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```
- Мои вызовы для `orbit` и `ORBIT` и оба результата:
Для `orbit`
Команда:
```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "orbit"
      }
    }
  }'
```
Ответ:
```http
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 17:17:33 GMT
server: uvicorn
content-type: application/json
content-length: 135

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "text": "Б-204",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Б-204"
    }
  }
}
```

Для `ORBIT`
Команда:
```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "ORBIT"
      }
    }
  }'
```
Ответ:
```http
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 17:18:52 GMT
server: uvicorn
content-type: application/json
content-length: 175

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "text": "Клуб не найден",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Клуб не найден"
    }
  }
}
```

## 8. Контейнер (локально)

- Мои команды сборки и запуска:
Сборка:
`docker build -t ipr-hw5-club-server .`
Запуск:
`docker run -d --name ipr-hw5-club-server -p 127.0.0.1:8000:8000 ipr-hw5-club-server`
- Вывод одного сеанса (локально): `docker ps`, список инструментов и вызов поиска с результатом:
```bash
# docker ps
CONTAINER ID   IMAGE                 COMMAND                  CREATED          STATUS          PORTS                                         NAMES
fa2c07635fc6   ipr-hw5-club-server   "python server.py --…"   51 seconds ago   Up 49 seconds   127.0.0.1:8000->8000/tcp                      ipr-hw5-club-server
```
`tools/list`:
```http
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 19:10:05 GMT
server: uvicorn
content-type: application/json
content-length: 767

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```
Вызов поиска:
```http
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "orbit"
      }
    }
  }'

HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 19:12:35 GMT
server: uvicorn
content-type: application/json
content-length: 135

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "text": "Б-204",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Б-204"
    }
  }
}

```

