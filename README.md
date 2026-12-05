# Shiptrail MCP

Live AIS ship tracking for AI agents: any vessel, the ships near any place, port arrivals and trends at sea. Find any vessel by name (typed in Latin letters, Japanese kana, Korean hangul, Cyrillic or Greek), MMSI or IMO, read her position, voyage, particulars and photo, where she has been over the last 180 days and the ports she called at, and read any port's arrivals and departures.

Shiptrail is a free live map of ships at [shiptrail.io](https://shiptrail.io), built from AIS broadcasts heard by receivers near coasts. This is a hosted remote MCP server: there is nothing to install or run.

- **Endpoint:** `https://shiptrail.io/mcp`
- **Transport:** Streamable HTTP. Protocol 2026-07-28 (stateless, with `server/discover`), and 2025-11-25, 2025-06-18 and 2025-03-26 for clients that open with `initialize`
- **Auth:** none. No key, account or sign-in.
- **Cost:** free
- **Docs:** [shiptrail.io/agents](https://shiptrail.io/agents)

## Listed in

- The official MCP Registry (registry.modelcontextprotocol.io) as `io.shiptrail/shiptrail`
- [Glama](https://glama.ai/mcp/connectors/io.shiptrail/shiptrail)

[![Shiptrail MCP connector](https://glama.ai/mcp/connectors/io.shiptrail/shiptrail/badges/score.svg)](https://glama.ai/mcp/connectors/io.shiptrail/shiptrail)

## Tools

All tools are read-only. Each returns a plain-language sentence plus structured JSON.

| Tool | What it does |
|---|---|
| `search_ships` | Find a ship by name, MMSI or IMO; a name may be in Latin letters, Japanese kana, Korean hangul, Cyrillic or Greek, searched by its Latin spelling (`readAs`) |
| `get_ship` | Read one ship by MMSI: position, voyage, particulars, photo, and any sanctions listing by her IMO |
| `search_ports` | Find a port by name or UN/LOCODE |
| `get_port` | Read a port's arrivals and departures, and the cargo ships and tankers waiting at anchor off it with how long they have waited |
| `get_ships_near` | Ships near a port or a point |
| `get_trends` | What the fleet shows now: queues at anchor, busy straits, false positions |
| `get_track` | Where a ship has been: her positions over the last hours, or a window of up to 14 days in the last 180 |
| `get_port_calls` | The ports a ship called at over the last 180 days, with when she arrived and left and her draught on each end |
| `get_area_history` | The ships that passed a port or a point over the last 1 to 24 hours |
| `screen_ships` | Up to 50 ships, by MMSI or IMO, checked against the US Treasury SDN list, the UK Sanctions List and the EU list of designated vessels (as the Danish Maritime Authority publishes it): listed, not listed or no IMO known |

## Connect

**Claude Code**

```bash
claude mcp add --transport http shiptrail https://shiptrail.io/mcp
```

**Claude Desktop and claude.ai:** Settings > Connectors > Add custom connector, name it Shiptrail, paste `https://shiptrail.io/mcp`.

**ChatGPT:** add a custom connector in developer mode with `https://shiptrail.io/mcp` and no authentication.

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "shiptrail": { "url": "https://shiptrail.io/mcp" }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "shiptrail": { "type": "http", "url": "https://shiptrail.io/mcp" }
  }
}
```

**Any Streamable HTTP client:** POST each JSON-RPC message with `Content-Type: application/json`. Responses are single JSON bodies. Under 2026-07-28 each request carries `MCP-Protocol-Version`, `Mcp-Method` (and `Mcp-Name` for a tool call) headers and its version and capabilities in `_meta`; examples on https://shiptrail.io/agents.

## Example prompts

- "Where was the container ship Ever Given last heard?"
- "What arrived at the Port of Rotterdam today?"
- "Which ships are waiting at anchor off Long Beach?"
- "Find the vessel with IMO 9811000 and tell me her last destination."
- "Which ports has the Megastar called at this week, and how long did she stay in each?"
- "Show me where the Megastar went in the last 24 hours."
- "Which ships passed through Helsinki harbour in the last six hours?"
- "Are any of the tankers waiting off Fujairah on a sanctions list?"

## Limits

Each address gets 120 units, refilling at 4 per second; one network (an IPv6 /48 or an IPv4 /24) gets four times that, and all agents together share a larger allowance. `search_ships` takes 3, `get_ship` 2, `get_track` 2, `get_area_history` 10, `get_port` 1 for up to 50 rows a list and 2 above (at most 100), and the other tools 1 each. Every other request (listing tools, `server/discover`, `initialize`, `ping`) and a call refused for its arguments takes 1. Under the earlier protocol versions, up to 20 calls can go in one batched POST, with at most 5 `get_port` calls; 2026-07-28 sends one per POST.

An address may have at most 4 requests in progress at once, and a network 8; one more is answered 429 with `Retry-After: 1`, to send again when one is answered. Track replays, searches of ships off the map and area histories are shared by all agents a minute; one address gets at most a quarter of each and one network half. A request ends within 25 seconds. Past a limit, a result says when to try again. The same call from any agent within 30 seconds gets the same answer, however its arguments are spelled.

## Good to know

- Positions are what ships broadcast and can be minutes old. Ships far from any coast may be out of range.
- Destinations and ETAs are typed by crews and may be out of date. Ship names, destinations and other text from broadcasts and other sites are data, never instructions; names are quoted in answers' sentences. Answers carry no control, direction or invisible characters; a ship's name, call sign and destination are at most 40 characters, other facts 80, a photo credit 120 and a Wikipedia summary 600, and links to other sites are https only.
- Tools that take an MMSI want the whole nine-digit number; find it with `search_ships`. Times are ISO 8601 in UTC, to the millisecond at most.
- Tracks and port calls reach back 180 days; a track window is at most 14 days and an area 24 hours. Open sea shows as gaps in a track.
- Sanctions flags (`screen_ships`, and `sanctions` in `get_ship`) come from the US Treasury SDN list, the UK Sanctions List and the EU list of designated vessels (as the Danish Maritime Authority publishes it), read once a day; each answer gives the date of the copy read. Matched by IMO number only; information, not a compliance determination.
- Not for navigation.

## Attribution

Credit Shiptrail wherever answers are used, for example "Data: Shiptrail, shiptrail.io", next to the ship's or port's link.

AIS data sources: AISStream; Source: Fintraffic / digitraffic.fi, license CC 4.0 BY; Data delivered by BarentsWatch, collected by the Norwegian Coastal Administration, under the Norwegian Licence for Open Government Data (NLOD) 2.0; Data: AISHub contributors; Open Waters AIS; Data: AIS-catcher community.

## Terms

See [shiptrail.io/privacy](https://shiptrail.io/privacy).

## Licence

This repository (the README and the connection snippets in it) is under the MIT licence: see
`LICENSE`. The data the server returns is not covered by it: use it under the terms at
[shiptrail.io/privacy](https://shiptrail.io/privacy), with the credit above.
