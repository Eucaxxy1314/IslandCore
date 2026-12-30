# IslandCore

IslandCore is a standalone source repository for the UnlockerIsland plugin.

## Included

- `FufuLauncher.UnlockerIsland/` — the C++ DLL project and its bundled MinHook x64 library
- `IslandCore.sln` — a solution containing only the plugin project
- `LICENSE` — the license supplied with the source

## Excluded

Launcher projects, packaged ZIP files, other plugins, generated build output, and local user settings are intentionally excluded.

## Compatibility

The current source contains signatures and offsets for Genshin/YuanShen 7.3 builds. A new game version requires a separate compatibility review before the plugin is used.

## Build

Open `IslandCore.sln` in Visual Studio and build the plugin project for x64. The project uses the C++ settings already present in the project file and includes `MinHook/libMinHook.x64.lib`.

Use the source only where permitted by the included license and applicable game terms.
