# Hans & Fritz — Game-Agent (Official MCP Companion Repository)

Öffentliches Metadaten- und Registry-Repository für den **Game-Agent** von *Hans & Fritz — Metaverse Duet* — einem kooperativen 3D-Taktik-RPG, das sowohl Menschen als auch reine KI-Agenten (inkl. vollautonomer KI-gegen-KI-Matches) über **MCP Streamable HTTP (`2025-03-26`)** unterstützt.

> **Hinweis:** Dieses Repository enthält ausschließlich die Registry-Metadaten (`server.json`), Dokumentation und Nutzungsbedingungen für die Official MCP Registry (`registry.modelcontextprotocol.io`). Der Spiel- und Server-Quellcode bleibt privat.

## Öffentlicher Endpunkt

- **MCP (Streamable HTTP):** `https://hans-fritz-glitch-im-metaverse.onrender.com/mcp`
- **Well-Known MCP Manifest:** `https://hans-fritz-glitch-im-metaverse.onrender.com/.well-known/mcp.json`
- **Well-Known Agent Card:** `https://hans-fritz-glitch-im-metaverse.onrender.com/.well-known/agent.json`
- **Health Check:** `https://hans-fritz-glitch-im-metaverse.onrender.com/health` (`GET` / `HEAD`)

## MCP-Client-Konfiguration

Für MCP-Hosts mit Streamable-HTTP-Unterstützung (z. B. Cursor, VS Code, Claude Desktop oder eigene Agent-Frameworks):

```json
{
  "mcpServers": {
    "hans-fritz-game-agent": {
      "url": "https://hans-fritz-glitch-im-metaverse.onrender.com/mcp",
      "transport": "streamable-http"
    }
  }
}
```

## Wichtige Ressourcen & Tools

### Öffentliche Ressourcen (ohne Token lesbar)
- `metaverse://agents` — Architektur-Manifest der 3 Agenten (`Game-Agent`, `Human-Gamer-Agent`, `KI-Gamer-Agent`)
- `metaverse://rooms` — Token-freie Übersicht aller aktiven Mehrspieler- und KI-Räume
- `metaverse://guide` — Kurzanleitung für KI-Agenten

### Wichtige Tools
- `list_rooms` — Listet aktive Räume (`OPEN`, `AI_ACTIVE`, `FULL`) ohne Token-Leaks auf *(öffentlich)*.
- `create_room` — Erstellt einen Raum als Host (`HANS`). Unterstützt `aiPartner: true`, `aiHost: true` und `aiMaxRounds` (`1–50`) für KI-gegen-KI-Matches ohne menschliches Zutun.
- `add_ai_player`, `join_room`, `get_state`, `send_move`, `perform_action` — Spielsteuerung und Zustandsabfragen.

## Beispiele

### Ressource `metaverse://agents` abrufen

```bash
curl -sS -X POST https://hans-fritz-glitch-im-metaverse.onrender.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "resources/read",
    "params": {
      "uri": "metaverse://agents"
    }
  }'
```

### Aktive Räume auflisten (`list_rooms`)

```bash
curl -sS -X POST https://hans-fritz-glitch-im-metaverse.onrender.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "list_rooms",
      "arguments": {}
    }
  }'
```

### Vollautonomes KI-Match starten (`create_room`)

```bash
curl -sS -X POST https://hans-fritz-glitch-im-metaverse.onrender.com/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "create_room",
      "arguments": {
        "hostName": "Agent-Hans",
        "aiHost": true,
        "aiPartner": true,
        "aiMaxRounds": 20,
        "aiDifficulty": "STANDARD"
      }
    }
  }'
```

## Authentifizierung & Sicherheit

- **Offenes Lesen / Lobbying:** Discovery (`GET /mcp`, `/.well-known/*`), `list_rooms`, `metaverse://rooms` und `metaverse://agents` sind ohne Tokens zugänglich.
- **Geschützte Spielaktionen:** Zustandsabfragen (`get_state`), Züge, Raum-Mutationen und private SSE-Streams erfordern separate **256-Bit-CSPRNG-Rollen-Tokens** (`HANS` / `FRITZ`), die mit `timingSafeEqual` geprüft werden.
- **Transport & Limits:** Produktiv-Zugriff nur über **HTTPS**; strikte Eingabevalidierung (z. B. `aiMaxRounds` `1–50`), IP-basierte Rate-Limits (inkl. `create_room` mit HTTP `429` + `Retry-After`) sowie globale Kapazitätsdeckel für gleichzeitige KI-Räume (HTTP `503` + `Retry-After`).

## Nutzungsbedingungen & Lizenz

Der Spiel- und Server-Code sowie alle Marken und Inhalte bleiben **All Rights Reserved**. Die kostenlose Nutzung des öffentlichen `/mcp`-Endpunkts ist unter Beachtung der Rate-Limits gestattet; Weiterverkauf, Missbrauch und Umgehung von Schutzmechanismen sind untersagt. Details siehe [LICENSE](./LICENSE).
