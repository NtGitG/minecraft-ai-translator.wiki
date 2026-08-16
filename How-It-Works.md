# How It Works

MineGlot is a **client-side** mod. Nothing needs to be installed on the server.
Your API key and cache are stored on your PC; the key is transmitted only to
the selected OpenAI or Anthropic HTTPS API when validating it or translating.

## In-Game Context

The HUD shows useful translation context without opening the menu.

![MineGlot HUD](images/hud.png)

## Two Ways To Translate

### 1. Commands

You type text yourself. The mod sends it to the selected AI provider and shows or sends the translated result.

- `/translate <text>` or `/trs <text>` translates to your **target language** and
  sends the result in public chat.
- `/trs msg <player> <text>` (or `/translate msg ...`) translates to your
  **target language** and sends the result privately with `/msg` after validating
  the online recipient.
- `/translation [text]` translates to your **default language** and displays the
  result locally. With no text, it lets you click an already visible or incoming
  chat line.

Command translations do **not** require a player on the target list.

> The word `msg` is mandatory for private translations. `/trs Steve Bonjour` is
> treated as a normal public translation of the whole text `Steve Bonjour`.

### 2. Incoming Chat

When another player writes in chat, MineGlot can translate the message into your default language.

Requirements:

1. The sender is on your **target players** list.
2. The sender is not you.
3. The chat format is recognized by the parser.

![Target player screen](images/select-player.png)

Flow:

```text
Chat message -> parse player + text -> target filter
             -> cache check -> API if needed -> show translation in chat
```

## Signs

If sign translation is enabled, right-click a sign block to translate it.

Sign translation is separate from chat commands and target players.

## Cache

Before calling the API, MineGlot checks:

1. **Memory cache** for fast same-session repeats.
2. **RocksDB cache** on disk for repeats after restarting Minecraft.

Same text + same target language can return instantly without a new API call.

![Cache statistics](images/stats.png)

`/trs-clear` can remove the latest eligible `/translate` or `/trs` cache entry
once, within five minutes. It does not clear automatic chat, sign, or
`/translation` results.

## Language Detection

MineGlot first checks its unified cache. On a cache miss, Lingua attempts source
language detection for commands, incoming chat, and signs. If detection is not
available, the provider request falls back to `auto`.

The destination still depends on the action: `/translate`, `/trs`, and `/trs msg`
use the target language; incoming chat, signs, and `/translation` use the default
language.

## Update checks

MineGlot 1.0.3 and later start one asynchronous check per session against the
latest stable GitHub release. If a newer semantic version exists, the prompt is
shown from the Minecraft main menu. Downloading and installation always remain
manual. See [Updates](Updates).

> Note: some servers restrict client mods. Check server rules before using MineGlot online.
