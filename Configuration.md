# Configuration

MineGlot is configured from the in-game GUI. The mod is client-side only, and your API key stays stored locally on your computer.

## File Locations

| What | Path |
| --- | --- |
| Main config | `.minecraft/config/mineglot.cfg` |
| Translation cache | `.minecraft/config/mineglot/translations` |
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

Your key is stored locally in `mineglot.cfg`. It is only used to send translation requests to the AI provider you choose.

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

## Safe Reset

1. Close Minecraft.
2. Backup `mineglot.cfg` if you want to keep settings.
3. To clear only cached translations, delete the `mineglot/translations` folder.
4. Restart and test with `/translate hello`.
