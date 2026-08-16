# Getting Started

## Requirements

- Minecraft `1.8.9`
- Forge `11.15.1.2318`
- Java `8`
- One OpenAI or Claude API key

## Install

1. Open the [latest MineGlot release](https://github.com/NtGitG/minecraft-ai-translator/releases/latest).
2. Download the final `MineGlot-<version>.jar`. Do not install a `-dev` or `-thin` jar.
3. Close Minecraft completely.
4. Remove any older MineGlot jar from `%APPDATA%/.minecraft/mods` to avoid loading two versions.
5. Copy the new jar to `%APPDATA%/.minecraft/mods`.
6. Launch Minecraft with the Forge 1.8.9 profile.

For the current release, the file is
[`MineGlot-1.0.3.jar`](https://github.com/NtGitG/minecraft-ai-translator/releases/download/v1.0.3/MineGlot-1.0.3.jar).

> MineGlot 1.0.3 is the first public version with the update checker. Players
> using the older public 1.0.2 jar must install 1.0.3 manually. Future stable
> versions can then be announced inside the mod. See [Updates](Updates).

## Open MineGlot

MineGlot adds an entry point to the Minecraft game menu.

![MineGlot button in the game menu](images/game-menu.png)

Open MineGlot to access the main client menu.

![MineGlot main menu](images/menu-haut.png)

## First Setup

1. Open **API key** and add your OpenAI or Claude key.
2. Open **Model** and choose your provider/model.
3. Open **Language** and choose the language you want to translate into.
4. Open **Default language** and choose the language you read incoming chat in.
5. Optional: open **Target players** and select online players to auto-translate.
6. Test with `/translate Bonjour` or `/trs Bonjour`.

| API key | Model |
| --- | --- |
| ![API key screen](images/api-key.png) | ![Model screen](images/model.png) |

| Translation language | Default language |
| --- | --- |
| ![Language screen](images/language.png) | ![Default language screen](images/default-language.png) |

> Tip: if nothing happens, verify the API key, provider, model, and selected languages.

## Build From Source

```powershell
.\gradlew.bat clean build
```

Jar output: `build/libs/`. The distributable file has no `-dev` or `-thin`
suffix (for example, `MineGlot-1.0.3.jar`).

Quick compile:

```powershell
.\gradlew.bat compileJava -x test --no-daemon
```

Run tests:

```powershell
.\gradlew.bat test --no-daemon
```
