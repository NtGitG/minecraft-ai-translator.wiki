# Troubleshooting

## No translation at all

- [ ] API key set in GUI
- [ ] Provider and model selected
- [ ] Default + target language set
- [ ] Internet connection

If one model returns an API error while another works, verify its current status
on [Languages & Models](Languages-and-Models). Provider deprecation is different
from an invalid API key.

## A private translation appeared publicly

Use `/trs msg <player> <text>` or `/translate msg <player> <text>`. The word
`msg` is mandatory. A command such as `/trs Steve Bonjour` is treated as a normal
public translation request for the whole text `Steve Bonjour`, not as a private
message.

With the correct `msg` syntax, an unrecognized recipient causes an error and
nothing is sent publicly.

## Commands work, but chat does not auto-translate

- [ ] Player is on **Target players** list
- [ ] Message looks like normal player chat (`Player: message`, `<Player> msg`, etc.)
- [ ] Sender is not you

See [How It Works](How-It-Works).

## `/translation` does not click an old message

- [ ] Run `/translation` without text first
- [ ] Open the chat, then click the line within 30 seconds
- [ ] The line must not be a command line starting with `/`

## Wrong language

- **Commands** use **target language** (GUI).
- **Incoming chat** uses **default language** (GUI).
- Short messages are harder for Lingua to detect — try a longer phrase.

## Slow first launch

Normal: Lingua models and RocksDB init run in the background.

## Sign translation does not start

- [ ] Sign translation is enabled in MineGlot
- [ ] Right-click the sign block; looking at it alone does not trigger translation
- [ ] API key, model, default language, and target language are valid

## Same text always returns old translation

Cache is working. `/trs-clear` applies only to the latest eligible `/translate`
or `/trs` entry, once and within five minutes. To clear other cached results,
close the game and delete `.minecraft/config/mineglot/translations`.

## API errors (401, 403, rate limit)

- Check key is valid and copied without spaces
- Check model name is still available for your provider
- Wait and retry if rate-limited

## No update notification

- The older public MineGlot 1.0.2 cannot announce 1.0.3; install 1.0.3 manually.
- MineGlot 1.0.3 correctly shows nothing while 1.0.3 is still the latest release.
- The check runs once per session and the prompt appears only from the main menu.
- **Later** and the Back button dismiss the prompt until Minecraft is fully restarted.
- Drafts and pre-releases are intentionally ignored.
- A network or GitHub failure is ignored safely; try again after restarting later.

See [Updates](Updates) and the
[latest official release](https://github.com/NtGitG/minecraft-ai-translator/releases/latest).

## The Download button does not install the update

This is expected. MineGlot asks for link confirmation and opens the official
GitHub release page. Download the final jar, close Minecraft, replace the older
MineGlot jar in `.minecraft/mods`, and restart the game.

## Garbled characters in logs

Use UTF-8 in your terminal or log viewer.

## On multiplayer servers

Respect server rules. MineGlot is client-only but some networks restrict certain mods.
