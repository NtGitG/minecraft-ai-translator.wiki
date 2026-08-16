# Commands

| Command | Description |
| --- | --- |
| `/translate <text>` | Translate to your **target language** and send the result in public chat |
| `/trs <text>` | Alias of `/translate` |
| `/translate msg <player> <text>` | Translate and send a private `/msg` to a recognized online player |
| `/trs msg <player> <text>` | Short form of the private-message command |
| `/translation [text]` | Translate locally to your **default language**, or enable **click-to-select** mode with no text |
| `/trs-clear` | Remove the most recent eligible `/translate` or `/trs` result from cache |
| `/transexport [daily\|weekly\|monthly]` | Export cumulative usage statistics as JSON; the period labels the report and filename, and defaults to `monthly` |
| `/author` | Show mod author info |

## Examples

```text
/translate Bonjour
/trs Hello team
/trs msg Steve Bonjour
/translation
/trs-clear
/transexport weekly
```

> **Private-message safety:** always include the literal `msg`. `/trs Steve Bonjour`
> is a normal public translation request for the text `Steve Bonjour`; it is not a
> private-message command. If the player after `msg` is not recognized, MineGlot
> stops and does not send the message publicly.

## Command vs auto chat

| You use | What happens |
| --- | --- |
| `/translate` / `/trs` | Uses the **target language** and sends the translated result in public chat |
| `/trs msg` | Uses the **target language** and sends the translated result privately with `/msg` |
| `/translation` | Uses the **default language** and displays the result only in your own chat |
| Nothing (auto) | Incoming chat from **target players** → **default language** |

Auto chat does **not** use commands — see [How It Works](How-It-Works).

## Notes

- `/translation` without text: enables selection mode for 30 seconds.
- Selection mode makes already visible chat lines and newly received chat lines clickable.
- Open the chat if needed, then click the line you want to translate.
- `/trs-clear` can be used once on the latest eligible `/translate` or `/trs`
  translation, for up to five minutes. It does not target automatic chat, sign, or
  `/translation` results.
- `/transexport` writes reports to `.minecraft/config/mineglot/exports/`.
  The selected period currently labels the report; it does not filter the
  cumulative counters by date.
- `/author`, `/transexport`, and `/trs-clear` do not require a valid API key or
  selected model. Translation features do.
