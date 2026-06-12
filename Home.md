# MineGlot

A client-side AI translator for **Minecraft 1.8.9 (Forge)**.

Translate chat faster, keep your flow in-game, and reduce repeated API calls with persistent caching.

**Minecraft 1.8.9** · **Forge 11.15.1.2318** · **Java 8** · **Client Side Only**

## Highlights

- **Fast translation path** — Cache-first flow (memory + RocksDB) to reduce latency and API calls.
- **Provider support** — OpenAI and Claude with model selection from the GUI.
- **Auto language detection** — Lingua-based detection initialized asynchronously.
- **In-game control panel** — API key setup, language, model, cache controls, and stats export.
- **Target players** — Choose whose chat is auto-translated on multiplayer servers.

## Docs map

| Page | For |
| --- | --- |
| [Getting Started](Getting-Started) | Install and first setup |
| [How It Works](How-It-Works) | Commands vs auto chat, cache, targets |
| [Configuration](Configuration) | Files, toggles, reset |
| [Commands](Commands) | All slash commands |
| [Languages & Models](Languages-and-Models) | Supported languages and AI models |
| [Architecture](Architecture) | Code layout (developers) |
| [Troubleshooting](Troubleshooting) | Common fixes |
| [FAQ](FAQ) | Quick answers |
| [Contributing](Contributing) | How to contribute |

## Quick start

1. Put the MineGlot `.jar` in `.minecraft/mods`.
2. Launch Minecraft with Forge 1.8.9.
3. Open the MineGlot GUI and set your API key, language, and model.
4. Test with `/trs Bonjour`.

See [Getting Started](Getting-Started) for the full guide.
