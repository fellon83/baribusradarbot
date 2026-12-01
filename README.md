# 🚌 Bari Bus Radar

[![mcptry](https://mcptry.com/badge/it.fedeleamoruso/bari-bus-radar)](https://mcptry.com/servers/it.fedeleamoruso/bari-bus-radar) [![Bari Bus Radar (AMTAB) MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/it.fedeleamoruso/bari-bus-radar/badges/score.svg)](https://glama.ai/mcp/connectors/it.fedeleamoruso/bari-bus-radar)

Bari Bus Radar dice in tempo reale quali autobus urbani AMTAB stanno per passare da una fermata di Bari. Si usa in due modi: come **bot Telegram** on-demand ([`@BariBusRadarBot`](https://t.me/BariBusRadarBot)) e come **server MCP** pubblico per gli assistenti AI.

I dati sono gli Open Data ufficiali AMTAB: GTFS statico più GTFS-RT.

## 💬 Usa il bot Telegram

Apri [`@BariBusRadarBot`](https://t.me/BariBusRadarBot) e scrivi:

- un **codice palina** (es. `05508101`);
- un **nome di fermata** (es. `Torrente`, `Peucetia`, `Moro`, `Capruzzi`): i pulsanti inline permettono di cambiare lato della strada o direzione, filtrare per linea e salvare i **Preferiti (`⭐`)**;
- una fermata con **filtro per linea** (es. `05508101 02` o `Torrente linea 02`);
- la tua **posizione GPS** allegata in chat: il bot elenca le fermate nel raggio di 500 m raggruppate per direzione, con la distanza e il link a piedi «Portami lì».

Comandi disponibili: `/favorites`, `/line`, `/name`, `/language`, `/support`, `/start`. Il bot risponde in sei lingue (italiano, inglese, spagnolo, francese, tedesco, russo).

## 🤖 Usa il server MCP

Bari Bus Radar è disponibile anche come **MCP Server remoto pubblico** (**Streamable HTTP stateless**, sola lettura, senza login né cookie e privo di PII):

- **Endpoint MCP pubblico:** `https://mcp-bbr.fedeleamoruso.it/mcp`
- **Health check & Privacy:** `https://mcp-bbr.fedeleamoruso.it/health` · `https://mcp-bbr.fedeleamoruso.it/privacy`
- **11 tool `readOnlyHint: true`:** `search_stops`, `find_nearby_stops`, `get_stop_arrivals`, `get_next_buses`, `get_line_status`, `get_service_notices`, `list_lines`, `get_stop_details`, `find_direct_lines`, `get_stop_timetable`, `get_line_timetable` (gli ultimi cinque usano solo l'orario GTFS statico: catalogo linee, scheda fermata, linee dirette tra due fermate senza cambi, orario programmato di una fermata e orario programmato di un'intera linea per un giorno scelto)
- **4 resource `amtab://*`:** `amtab://routes`, `amtab://poi`, `amtab://notices/active`, `amtab://service-status`

### Configurazione rapida per i principali client

- **Claude (`claude.ai` / Desktop / Mobile):** *Settings → Connectors → Add custom connector* → incolla URL `https://mcp-bbr.fedeleamoruso.it/mcp` (nessuna autenticazione richiesta).
- **Claude Code CLI:**
  ```powershell
  claude mcp add --transport http --scope user bari-bus-radar https://mcp-bbr.fedeleamoruso.it/mcp
  ```
- **VS Code (GitHub Copilot) / Cursor (`mcp.json`):**
  ```json
  {
    "servers": {
      "bari-bus-radar": {
        "type": "http",
        "url": "https://mcp-bbr.fedeleamoruso.it/mcp"
      }
    }
  }
  ```
- **Antigravity (`~/.gemini/config/mcp_config.json`):**
  ```json
  {
    "mcpServers": {
      "bari-bus-radar": {
        "url": "https://mcp-bbr.fedeleamoruso.it/mcp"
      }
    }
  }
  ```
- **Gemini CLI (`~/.gemini/settings.json`):**
  ```json
  {
    "mcpServers": {
      "bari-bus-radar": {
        "httpUrl": "https://mcp-bbr.fedeleamoruso.it/mcp"
      }
    }
  }
  ```

Il manifest per l'MCP Registry è [`server.json`](server.json).

## 🛟 Segnalazioni

Qualcosa non torna? Un orario sbagliato, una fermata che non si trova, una risposta poco chiara: apri una [segnalazione](../../issues/new/choose). Non serve essere tecnici, basta dire cosa hai chiesto e cosa ti aspettavi.

Le segnalazioni sono pubbliche: non scrivere dati personali.

Le vulnerabilità di sicurezza si segnalano in privato, come descritto in [`SECURITY.md`](SECURITY.md).

## ⚖️ Note legali

Il codice sorgente di Bari Bus Radar non è pubblico. Copyright © 2026 Bari Bus Radar authors ([`@fellon83`](https://github.com/fellon83)). Tutti i diritti riservati.

I dati di trasporto (GTFS statico, GTFS-RT, avvisi) sono Open Data di AMTAB S.p.A. e restano soggetti alle condizioni d'uso indicate da AMTAB.
