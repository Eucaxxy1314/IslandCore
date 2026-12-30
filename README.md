# IslandCore
IslandCore 是 UnlockerIsland 插件的独立源码仓库。

## 包含内容
- `UnlockerIsland/` — C++ DLL 项目，以及配套的 64 位 MinHook 库
- `IslandCore.sln` — 仅包含该插件项目的解决方案文件
- `LICENSE` — 源码附带的许可证文件

## 未包含内容
启动器项目、打包压缩包、其他插件、编译生成的输出文件以及本地用户配置文件均已主动剔除。

## 兼容性
当前源码内置适用于原神 7.3 版本的特征码与偏移地址。游戏更新新版本后，需要单独做兼容性核查，才能继续使用该插件。

## 编译方式
在 Visual Studio 中打开 `IslandCore.sln`，选择 x64 平台编译插件项目。项目已在配置文件中预设好 C++ 参数，并且引入了 `MinHook/libMinHook.x64.lib`。

仅可在许可证条款以及对应游戏用户协议允许的范围内使用这份源码。
------------------------------------------------------------------------------------------------------------------------------------------------------------
# IslandCore

IslandCore is a standalone source repository for the UnlockerIsland plugin.

## Included

- `UnlockerIsland/` — the C++ DLL project and its bundled MinHook x64 library
- `IslandCore.sln` — a solution containing only the plugin project
- `LICENSE` — the license supplied with the source

## Excluded

Launcher projects, packaged ZIP files, other plugins, generated build output, and local user settings are intentionally excluded.

## Compatibility

The current source contains signatures and offsets for Genshin/YuanShen 7.3 builds. A new game version requires a separate compatibility review before the plugin is used.

## Build

Open `IslandCore.sln` in Visual Studio and build the plugin project for x64. The project uses the C++ settings already present in the project file and includes `MinHook/libMinHook.x64.lib`.

Use the source only where permitted by the included license and applicable game terms.
