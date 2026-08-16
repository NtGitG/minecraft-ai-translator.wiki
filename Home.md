# MineGlot

A client-side AI translator for **Minecraft 1.8.9 Forge**.

MineGlot translates your own messages, selected player chat, private messages,
and signs using OpenAI or Claude. Your API key is stored on your computer and
sent only to the selected provider over HTTPS for validation and translations.

**Minecraft 1.8.9** - **Forge 11.15.1.2318** - **Java 8** - **Client Side Only**

**Current stable release:** [MineGlot 1.0.3](https://github.com/NtGitG/minecraft-ai-translator/releases/tag/v1.0.3)

## Preview

![MineGlot main menu](images/menu-haut.png)

## Highlights

- **Chat translation** - translate your own messages with `/trs` or `/translate`.
- **Clickable chat translation** - use `/translation` and click a visible chat line.
- **Private messages** - send a translated `/msg` safely with `/trs msg <player> <text>`.
- **Target players** - choose whose chat should be auto-translated.
- **Sign translation** - translate signs in the world.
- **Provider support** - OpenAI and Claude with model selection from the GUI.
- **Cache-first flow** - memory + RocksDB reduce repeated API calls.
- **Update notification** - learn about a newer stable release without automatic installation.

## Screenshots

| HUD | Configuration |
| --- | --- |
| ![MineGlot HUD](images/hud.png) | ![MineGlot configuration](images/configuration.png) |

## Docs Map

| Page | For |
| --- | --- |
| [Getting Started](Getting-Started) | Install and first setup |
| [How It Works](How-It-Works) | Commands, auto chat, cache, targets |
| [Configuration](Configuration) | GUI settings and local files |
| [Commands](Commands) | Slash commands |
| [Languages & Models](Languages-and-Models) | Supported languages and AI models |
| [Updates](Updates) | Release checks, download safety, and manual installation |
| [Architecture](Architecture) | Code layout for developers |
| [Troubleshooting](Troubleshooting) | Common fixes |
| [FAQ](FAQ) | Quick answers |
| [Contributing](Contributing) | How to contribute |

## Quick Start

1. Download the final jar from the [latest GitHub release](https://github.com/NtGitG/minecraft-ai-translator/releases/latest).
2. Remove older MineGlot jars, then put the new jar in `.minecraft/mods`.
3. Launch Minecraft with Forge 1.8.9.
4. Open the MineGlot GUI and set your API key, language, and model.
5. Test with `/trs Bonjour`.

See [Getting Started](Getting-Started) for the full guide.
