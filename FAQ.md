# FAQ

## Is MineGlot free?

The mod is free. You pay your **own** AI provider (OpenAI or Claude) for API usage.

## Does it work on Hypixel / multiplayer?

It is client-side and does not change the server. But some servers restrict client mods — check the server rules before using it online.

## Do other players see my translations?

It depends on the command:

- Automatic incoming-chat translations, sign translations, and `/translation` results are shown
  **only in your own chat**.
- `/translate <text>` and `/trs <text>` send the translated result in public chat.
- `/trs msg <player> <text>` or `/translate msg <player> <text>` sends the
  translated result privately with `/msg`.

Always include the literal `msg` for a private translation. If the named player
is not recognized, MineGlot stops without falling back to a public send.

## Why is the first launch slow?

The language detector (Lingua) and the cache database load in the background on startup. It is faster afterwards.

## Why did a translation appear instantly?

It was already cached (memory or RocksDB). Same text + same target language is
reused without a new API call. `/trs-clear` can remove only the latest eligible
`/translate` or `/trs` entry, once and within five minutes. It cannot clear an
automatic chat, sign, or `/translation` result.

## Which language does it translate to?

- **Public/private sending commands** (`/translate`, `/trs`, `/trs msg`) → your
  **target language**.
- **Incoming chat, signs, and `/translation`** → your **default language**.

Set both in the GUI. See [How It Works](How-It-Works).

## Nothing gets translated in chat

Most common cause: the sender is **not on your target players list**, or the chat
format is not recognized. See [Troubleshooting](Troubleshooting).

## Is my API key safe?

It is stored locally in `.minecraft/config/mineglot.cfg` and sent only to your
selected provider over HTTPS for key validation and translation requests. It is
not sent to GitHub. Never share that file or any screenshot containing the key.

## How do updates work?

MineGlot 1.0.3 and later check once per session for the latest stable GitHub
release. If a newer semantic version exists, a notification appears from the
Minecraft main menu. **Download** opens the official release page after
confirmation; **Later** dismisses the notice for that session.

MineGlot does not download, replace, or install its own jar. See [Updates](Updates).

## Why did MineGlot 1.0.2 not announce 1.0.3?

The older public 1.0.2 jar did not contain the update checker. Version 1.0.3 must
be installed manually once. It can then announce later stable releases.

## Why does a model return an API error?

Provider model availability changes over time. Select another model in the GUI
and check [Languages & Models](Languages-and-Models). Some legacy OpenAI models
still displayed in MineGlot 1.0.3 are deprecated by the provider.

## Can I use it on Forge 1.20 / Fabric?

Not as-is. This build targets **Forge 1.8.9**. A newer version would be a separate port.
