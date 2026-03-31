# Human Design MCP Server

The first full-featured Human Design calculator for AI assistants.

Calculate rave charts, transits, and compatibility — directly from Claude, Cursor, or any MCP-compatible client.

## Features

| Feature | Status |
|---|---|
| Type, Profile, Authority, Strategy | ✅ |
| All 36 channels with circuit info | ✅ |
| All 64 gates with lines | ✅ |
| 9 centers (defined/open) | ✅ |
| Incarnation Cross (angle + name) | ✅ |
| Variables (4 arrows: Color/Tone/Base) | ✅ |
| Definition type (Single/Split/Triple/Quad) | ✅ |
| Transit overlay on natal chart | ✅ |
| Composite chart (compatibility) | ✅ |
| Electromagnetic/Dominance/Compromise channels | ✅ |
| Auto timezone by city (historical accuracy) | ✅ |
| Bilingual output (English + Russian) | ✅ |

## Quick Start

### Install

```bash
git clone https://github.com/systemno/hd-mcp-server.git
cd hd-mcp-server
python -m venv .venv
source .venv/bin/activate
pip install -e .
```

### Configure Claude Desktop

Add to `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "human-design": {
      "command": "/path/to/hd-mcp-server/.venv/bin/python",
      "args": ["-m", "server"]
    }
  }
}
```

### Configure Cursor / VS Code

Add to `.cursor/mcp.json` or equivalent:

```json
{
  "mcpServers": {
    "human-design": {
      "command": "/path/to/hd-mcp-server/.venv/bin/python",
      "args": ["-m", "server"]
    }
  }
}
```

## Tools

### `calculate_chart`

Calculate a complete Human Design rave chart.

```
calculate_chart(
    birth_year=1979,
    birth_month=5,
    birth_day=10,
    birth_hour=9,
    birth_minute=29,
    birth_place="Киров"  # Auto-detects UTC+4 for 1979!
)
```

Returns: type, profile, authority, strategy, signature, not-self theme, defined/open centers, active channels, gates with lines/color/tone/base, incarnation cross, variables, definition type.

### `get_transits`

Calculate current (or dated) transit positions. Optional natal chart overlay shows temporarily activated channels.

```
get_transits(
    birth_year=1979, birth_month=5, birth_day=10,
    birth_hour=9, birth_minute=29, birth_place="Киров"
)
```

### `compare_charts`

Composite chart and compatibility analysis between two people.

```
compare_charts(
    person1_year=1979, person1_month=5, person1_day=10,
    person1_hour=9, person1_minute=29, person1_place="Киров",
    person2_year=1985, person2_month=3, person2_day=15,
    person2_hour=14, person2_minute=0, person2_place="Москва",
    person1_name="Артём", person2_name="Партнёр"
)
```

Returns: each person's type/profile/authority, electromagnetic channels (attraction), dominance channels, compromise channels, composite type, chemistry score.

## Timezone Handling

The server automatically detects **historically correct** timezones using the IANA timezone database.

This matters! For example:
- **Kirov, Russia** was UTC+4 before October 2014, then became UTC+3
- **Samara, Russia** was UTC+4, became UTC+3 in 2010, then returned to UTC+4 in 2014

Using `birth_place="Киров"` with a 1979 birth date correctly resolves to UTC+4.

You can also pass `utc_offset=4.0` explicitly if you know the correct offset.

## Architecture

Python port of [SharpAstrology.HumanDesign](https://github.com/CReizner/SharpAstrology.HumanDesign) (MIT) logic, using:

- **[pyswisseph](https://github.com/astrorigin/pyswisseph)** — Swiss Ephemeris bindings for precision astronomical calculations
- **[fastmcp](https://github.com/jlowin/fastmcp)** — MCP protocol implementation
- **[timezonefinder](https://github.com/jannikmi/timezonefinder)** — Offline timezone detection by coordinates

## Verification

Calculations verified against [humdes.com](https://humdes.com) — the leading Russian-language Human Design calculator.

## License

MIT — use freely for any purpose, commercial or personal.

## Author

Built by [Systemno](https://systemno.ru) — Bitrix24 integrator & "Life as Project" platform.
