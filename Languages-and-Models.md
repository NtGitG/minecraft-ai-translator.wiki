# Languages & Models

Quick reference for the languages and models supported by MineGlot.

## Translation languages

These are the languages you can set as **default** (what you read) or **target** (what you write) in the GUI.

| Code | Language |
| --- | --- |
| `en` | English |
| `fr` | French |
| `de` | German |
| `nl` | Dutch |
| `cs` | Czech |
| `es` | Spanish |
| `it` | Italian |
| `pt` | Portuguese |
| `ru` | Russian |
| `pl` | Polish |
| `tr` | Turkish |
| `ar` | Arabic |
| `he` | Hebrew |
| `zh` | Chinese |
| `ja` | Japanese |
| `ko` | Korean |
| `hi` | Hindi |
| `bn` | Bengali |
| `ur` | Urdu |
| `vi` | Vietnamese |
| `id` | Indonesian |

> **Note** — `auto` is an internal source-detection value and cannot be selected
> in either language screen. Lingua recognizes a wide range of languages for
> incoming chat; the table lists the languages available in the GUI.

Source of truth: `core/model/SupportedLanguage.java`.

## AI models

Pick a provider, then a model, in the GUI.

### OpenAI

| Model ID | Display | Provider status |
| --- | --- | --- |
| `gpt-4o` | GPT-4o | Available |
| `gpt-4o-mini` | GPT-4o-mini | Available |
| `gpt-4-turbo` | GPT-4-Turbo | Deprecated by OpenAI |
| `gpt-4` | GPT-4 | Deprecated by OpenAI |
| `gpt-3.5-turbo` | GPT-3.5t | Deprecated by OpenAI |

The deprecated IDs remain visible in MineGlot 1.0.3 for compatibility, but may
stop working in the future. Prefer `gpt-4o-mini` for lower-cost chat translation
or `gpt-4o` when you need the larger model. Check the
[official OpenAI model catalog](https://developers.openai.com/api/docs/models/all)
for current provider status.

### Anthropic Claude

| Model ID | Display |
| --- | --- |
| `claude-sonnet-4-6` | Claude Sonnet 4.6 |
| `claude-opus-4-8` | Claude Opus 4.8 |

> **Tip** — `gpt-4o-mini` and Claude Sonnet 4.6 are the practical cost/speed
> choices for chat. `gpt-4o` and Claude Opus 4.8 are intended for harder text and
> can cost more.

Providers change model availability over time. If a model stops working, pick another in the GUI.

These are the model IDs exposed by MineGlot 1.0.3. Anthropic may offer newer
models that are not yet present in the mod; consult its
[models overview](https://platform.claude.com/docs/en/about-claude/models/overview)
and [model ID guide](https://platform.claude.com/docs/en/about-claude/models/model-ids-and-versions).

Source of truth: `core/model/AIModel.java`.
