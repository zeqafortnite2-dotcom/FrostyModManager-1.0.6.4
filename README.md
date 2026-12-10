# Frosty Mod Manager 1.0.6.4 made by Zeqa and Darkness93_ttv

Built from the official FrostyToolsuite `v1.0.6.3` source (`CadeEvs/FrostyToolsuite`, commit `e400dcb`), recompiled, version-stamped **1.0.6.4**, and packaged against the exact Frosty assemblies from your own 1.0.6.3 install.

## What is actually in here

| File / folder | What it is |
| --- | --- |
| `FrostyModManager.exe` | Rebuilt from source. `AssemblyVersion` and `AssemblyFileVersion` both read `1.0.6.4`. 152 metadata types, 542,208 bytes. |
| `FrostySdk.dll`, `FrostyCore.dll`, `FrostyControls.dll`, `FrostyModSupport.dll`, `FrostyHash.dll` | Your own 1.0.6.3 binaries, unchanged. |
| `Plugins/` | 33 plugins rebuilt from the same 1.0.6.3 source tree, so nothing is version-skewed against the SDK. |
| `Plugins/MeshSetPlugin.dll` | Rebuilt with the type-5 shader block patch, `PluginVersion` 1.0.2.0. |
| `Plugins-1.0.6.3-original/` | Your original five plugin DLLs, untouched, in case you want to roll back. |
| `ThirdParty/` | Native + managed dependencies. `FrostySdk` loads its native libs from `thirdparty/` (`liblz4`, `libzstd.*`, `zlibwapi.dll`), so the folder name matters and must stay lowercase-compatible on Windows. SharpDX and NAudio are included because the rebuilt mesh/texture/sound plugins link against them. |
| `Profiles/` | The 25 SDK profiles from your install, including `StarWarsIISDK.dll`. |
| `FrostyCore.dll` | Rebuilt with diagnostics in the SDK generation pipeline plus a fallback so one unreadable asset cannot abort a dump. Writes `SdkDebug.log`. |

## The one thing this cannot fix

The December 9 Battlefront II update changed the game's EBX data. Frosty does not read EBX from the game at runtime; it reads a pre-generated SDK assembly, `Profiles/StarWarsIISDK.dll`, whose class definitions are a snapshot of the old game build. A `1.0.6.4` version bump does not and cannot regenerate that file.

That file has to be produced by a Frosty build that can open the patched game and dump its EBX type definitions. Until that exists, the expected behaviour on the patched game is:

- The manager launches, scans your library, and reads mod archives fine.
- Launching the game with mods applied, or loading an EBX editor for a changed asset, will throw or misbehave, because the profile's field offsets no longer match the game data.

So this build is the correct foundation — verified, source-consistent, version-stamped — but modding the patched game also needs a regenerated `StarWarsIISDK.dll`, which is a separate and much larger job.

## Install

1. Back up your existing Frosty Mod Manager folder.
2. Extract this folder somewhere *outside* the Frosty install (e.g. `C:\Frosty\FrostyMM-1.0.6.4`).
3. Run the included .NET Framework 4.7.2 / VC++ redist installers if the app fails to start on a clean machine. This build targets .NET Framework 4.8; on Windows 10 1903+ and Windows 11, 4.8 is already present.
4. Point it at your Battlefront II install on first launch as usual.

Note: `FrostyModManager.exe.config` is included and must stay next to the exe — it carries the assembly binding redirects.

## Verify it is the new build

Right-click `FrostyModManager.exe` → Properties → Details. File version reads `1.0.6.4`. In the app, the title bar / About window shows the assembly version.

## Generating a new SDK for the Dec 9 patch

The SDK is dumped from the game's process memory, so this has to run on your PC with a Windows build of the game.

1. Start Battlefront II and get to the main menu. Leave it running.
2. Delete the `.cache` file in the FrostyModManager root (the version check only runs when no cache exists).
3. Launch `FrostyModManager.exe`, elevated if the game is elevated.
4. When the update prompt appears, press Next. Stages: wait for process, scan for type info offset, dump types from memory, cross-reference assets, create SDK.
5. A new `Profiles/StarWarsIISDK.dll` is written, then restart the manager.

Every stage now writes to `SdkDebug.log` next to the exe. If something fails, that file names the failing stage and, for the asset pass, the exact asset and exception. If the asset pass fails entirely, the builder falls back to constructing the SDK from the memory dump alone and logs a warning rather than aborting.

Baseline for comparison: the 2022 SDK is 9,446,400 bytes with 12,076 types. A dumped post-patch SDK should differ in both.

## Known limitations of the type-5 patch

Carried over unchanged from the patch you provided, for completeness:

- Type-5 blocks are read-only. They are excluded from `ModifiedShaderBlockDepot` and from `AddResource`, and saving a depot that has no layout throws.
- The binary layout was written against the documented field sizes, not validated against real patched-game data.
- An unknown block type now raises `InvalidDataException` instead of being silently skipped, which is deliberate but will surface as a hard error rather than a warning.

## Build provenance

```
Source:   github.com/CadeEvs/FrostyToolsuite  tag v1.0.6.3  (e400dcb)
Manager:  FrostyModManager (WPF, net48, x64)
Plugins:  32 plugins + MeshSetPlugin (patched)
Compiler: Roslyn via .NET SDK 10.0.115, reference assemblies 1.0.3
```

One source-level substitution was required: the original project uses a `COMReference` to the Windows Script Host type library (`IWshRuntimeLibrary`, `tlbimp`), which cannot be generated on a non-Windows toolchain. The single consumer is the "create desktop shortcut" feature in `ManageModDataWindow.xaml.cs`. It is replaced by an equivalent managed implementation that late-binds to the real `WScript.Shell` COM object at runtime, so behaviour on Windows is unchanged. The three unused WSH interfaces (`IWshShell`, `IWshShell2`, `IWshShell3`) are therefore not present in the exe; nothing in the source references them.
