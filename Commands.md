# Commands

| Command | Description |
| --- | --- |
| `/translate <text>` | Translate text to your **target language** |
| `/trs <text>` | Same as `/translate` |
| `/trs <player> <text>` | Translate text and send it privately to an online player |
| `/translation [text]` | Translate text, or enable **click-to-select** mode if no text |
| `/trs-clear` | Remove the last translation from cache |
| `/transexport [daily\|weekly\|monthly]` | Export token usage stats (JSON) |
| `/author` | Show mod author info |

## Examples

```text
/translate Bonjour
/trs Hello team
/trs Steve Bonjour
/translation
/trs-clear
/transexport weekly
```

## Command vs auto chat

| You use | What happens |
| --- | --- |
| `/translate` / `/trs` | You choose the text; result uses **target language** from GUI |
| Nothing (auto) | Incoming chat from **target players** → **default language** |

Auto chat does **not** use commands — see [How It Works](How-It-Works).

## Notes

- `/translation` without text: enables selection mode for 30 seconds.
- Selection mode makes already visible chat lines and newly received chat lines clickable.
- Open the chat if needed, then click the line you want to translate.
- `/trs-clear` only affects the **most recent** cached translation entry.
- Commands need a valid API key and selected model in the GUI.
