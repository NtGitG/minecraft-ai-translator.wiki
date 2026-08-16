# Architecture

High-level map of the mod — enough to find your way in the code, not a full class diagram.

## Startup

```text
MineGlot (Forge) → MineGlotLifecycle
                 → configuration + i18n
                 → ServiceManager (DB, cache, translation services)
                 → commands + Forge event listeners + Lingua preload
                 → UpdateCheckService (one asynchronous check per session)
                 → ClientShutdownManager + JVM shutdown hook (clean exit)
```

## Translation paths

### Commands

```text
/translate, /trs → TranslateCommandHandler → TranslationOrchestrator
                                           → ValidationService
                                           → TranslationCacheApiFlow (cache → API → render)
```

```text
/translation <text> → TranslationCommandHandler → local translation
/translation without text → ChatSelectionDecorator
                          → existing GuiNewChat lines become clickable
                          → click runs /translation <line>
```

### Incoming chat

```text
ClientChatReceivedEvent → ChatMessageInterceptor
                       → ChatMessageParser (player + message)
                       → ChatTranslationFilter (target list, chat shape)
                       → TranslationOrchestrator (same cache/API flow)
```

While selection mode is active, `ChatSelectionEventHandler` also marks newly received chat lines as clickable.

## Update flow

```text
MineGlotLifecycle → UpdateCheckService (background)
                  → GitHubLatestReleaseClient
                  → /releases/latest (stable releases only)
                  → UpdateNotificationController waits for main menu
                  → UpdateAvailableGui
                       → Download: confirm + open trusted GitHub release page
                       → Later / Back: dismiss for this session
```

The updater never writes to `.minecraft/mods` and never replaces its own jar.

## Cache and API flow

```text
TranslationOrchestrator
    → fast unified cache hit? (text + target lang, skip language detection)
    → else TranslationContextResolver (Lingua if needed)
    → TranslationCacheApiFlow
          → contextual cache (text + source + target + model)
          → API via AbstractAIEngine (OpenAI / Claude)
          → store memory + RocksDB
```

| Layer | Role |
| --- | --- |
| `TranslationMemoryCache` | Hot entries in RAM |
| `TranslationStorage` / RocksDB | Persistent cache on disk |
| Recent miss TTL | Avoids hammering DB on repeated misses |

## Main packages

| Area | Key classes |
| --- | --- |
| Translation | `TranslationOrchestrator`, `TranslationCacheApiFlow`, `TranslationRenderer` |
| Chat | `ChatMessageParser`, `ChatTranslationFilter`, `ChatMessageInterceptor` |
| Cache / DB | `TranslationCache`, `DatabaseService`, `TranslationStorage` |
| AI | `AbstractAIEngine`, parsers for OpenAI / Claude |
| Config | `ConfigurationManager`, `ModConfig` |
| UI | `ScreenManager`, screens under `ui/gui/screens/` |
| Commands | `CommandManager`, handlers under `core/command/` |
| Updates | `UpdateCheckService`, `GitHubLatestReleaseClient`, `UpdateNotificationController` |

## Tests

Logic that does not need a running Minecraft client is covered under
`src/test/java`: parsers, cache and storage, retry policy, request builders,
commands, models, signs, semantic versions, release URL validation, update
checks, notification UI behavior, and i18n.

Run:

```powershell
.\gradlew.bat test --no-daemon
```
