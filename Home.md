# Dynamic Player Model

> **Unofficial community project:** Not an official Minecraft product. Not approved by or associated with Mojang, Microsoft, Hypixel, or Modrinth.

Dynamic Player Model is a lightweight, client-side Fabric mod that customizes third-person player proportions and first-person hand and item rendering. All changes are visual: the mod does not change hitboxes, reach, movement, combat attributes, item data, or server state.

## Features

- Independently scale the player head and body from 5% to 100%.
- Keep the model grounded and its body parts connected after scaling.
- Optionally scale third-person armor and held items with the player model.
- Adjust first-person main-hand and off-hand scale, position, and rotation.
- Shorten or hide empty first-person hands.
- Preserve vanilla map rendering with selectable one-hand or two-hand mode.
- Open settings with a configurable key or through Mod Menu.
- Save all settings locally.

## Requirements

- Minecraft 26.2
- Java 25 or newer
- Fabric Loader 0.19.3 or newer
- Fabric API 0.156.0+26.2 or compatible
- Mod Menu 20.0.1 (optional)

## Installation

1. Install Fabric Loader and Fabric API for Minecraft 26.2.
2. Download Dynamic Player Model from [Modrinth](https://modrinth.com/mod/dynamic-player-hand-view-model).
3. Place the JAR in the Minecraft instance's `mods` folder.
4. Remove standalone View Model or ScaleMe installations because they modify overlapping rendering paths.
5. Start Minecraft and press `F8`, or open the configuration through Mod Menu.

## Configuration

The settings screen contains separate controls for third-person player scaling and first-person hand rendering. The empty-hand visibility shortcut can be assigned from Minecraft's Controls screen.

Configuration is stored in:

```text
config/dynamic_player_model.json
```

## Multiplayer Notice

The mod does not send custom packets or automate gameplay. However, server rules differ, and extreme first-person scaling or hidden hands may reduce screen obstruction. Use conservative settings on multiplayer servers and check the rules of each server. This project does not guarantee approval or protection from moderation actions.

## Compatibility

Dynamic Player Model is designed to coexist with common rendering and performance mods such as Sodium and Iris. Standalone View Model and ScaleMe must not be installed at the same time.

## Links

- [Source code](https://github.com/northwestcloudy/Dynamic-Player-Hand-View-Model)
- [Issue tracker](https://github.com/northwestcloudy/Dynamic-Player-Hand-View-Model/issues)
- [Modrinth page](https://modrinth.com/mod/dynamic-player-hand-view-model)
- [MIT License](https://github.com/northwestcloudy/Dynamic-Player-Hand-View-Model/blob/main/LICENSE)
