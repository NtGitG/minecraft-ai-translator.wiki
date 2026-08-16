# Configuration

MineGlot is configured from the in-game GUI. The mod is client-side only. Your
API key is stored locally and is transmitted only to the selected AI provider
over HTTPS when MineGlot validates the key or requests a translation.

## File Locations

| What | Path |
| --- | --- |
| Main config | `.minecraft/config/mineglot.cfg` |
| Translation cache | `.minecraft/config/mineglot/translations` |
| Statistics exports | `.minecraft/config/mineglot/exports` |
| UI language files | Inside the mod jar: `assets/mineglot/lang/` |

## Main Configuration Screen

![MineGlot configuration screen](images/configuration.png)

From this screen you can access the important setup pages:

- API key
- Model
- Language
- Default language
- Target players
- Statistics

## API Key

![API key screen](images/api-key.png)

Your key is stored locally in `mineglot.cfg`. It is sent only to the OpenAI or
Anthropic HTTPS API selected in the GUI for validation and translation requests.
The GitHub update check never receives your provider key.

Do not share `mineglot.cfg`, logs, or screenshots that show private keys.

## Provider And Model

![Model screen](images/model.png)

MineGlot supports OpenAI and Claude. Choose the provider/model you want to use before testing translations.

## Languages

| Translation language | Default language |
| --- | --- |
| ![Language screen](images/language.png) | ![Default language screen](images/default-language.png) |

- **Language**: used for outgoing translations with `/translate` or `/trs`.
- **Default language**: used for incoming chat translations from selected players.

## Target Players

![Target player screen](images/select-player.png)

Use this screen to select online players whose chat should be translated automatically.

- Your own messages are never auto-translated.
- The target player list resets when you disconnect.
- Commands like `/trs <text>` do not require a target player.

## Statistics

![Statistics screen](images/stats.png)

The statistics screen shows cache entries, success rate, memory usage, cache hits, and misses.

## Update checks

MineGlot 1.0.3 and later check once per game session for a newer stable GitHub
release. The check runs in the background and failures do not block the mod.
There is currently no setting to disable or customize it.

The notification opens only the official GitHub release page after confirmation;
MineGlot never replaces its own jar. See [Updates](Updates) for the complete flow.

## Safe Reset

1. Close Minecraft.
2. Backup `mineglot.cfg` if you want to keep settings.
3. To clear only cached translations, delete the `mineglot/translations` folder.
4. Restart and test with `/translate hello`.
