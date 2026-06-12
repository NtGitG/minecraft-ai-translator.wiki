# How It Works

MineGlot is a **client-side** mod. Nothing runs on the server: your API key and cache stay on your PC.

## In-Game Context

The HUD shows useful translation context without opening the menu.

![MineGlot HUD](images/hud.png)

## Two Ways To Translate

### 1. Commands

You type text yourself. The mod sends it to the selected AI provider and shows or sends the translated result.

- `/translate <text>` or `/trs <text>` translates text to your selected language.
- `/trs <player> <text>` translates text and sends it as a private message to an online player.
- `/translation` lets you click an already visible or incoming chat line for translation.

Command translations do **not** require a player on the target list.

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

If sign translation is enabled, look at a sign to get a translation.

Sign translation is separate from chat commands and target players.

## Cache

Before calling the API, MineGlot checks:

1. **Memory cache** for fast same-session repeats.
2. **RocksDB cache** on disk for repeats after restarting Minecraft.

Same text + same target language can return instantly without a new API call.

![Cache statistics](images/stats.png)

Use `/trs-clear` to remove the last cached translation if you need a fresh result.

## Language Detection

For incoming chat, Lingua detects the source language when needed.

For `/translate` and `/trs`, you choose the target language in settings. The pipeline uses source detection only where the provider request needs it.

> Note: some servers restrict client mods. Check server rules before using MineGlot online.
