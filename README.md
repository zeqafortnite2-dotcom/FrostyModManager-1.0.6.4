#  Frosty Mod Manager 1.0.6.4 Built by Zeqa and [Darkness93_ttv](https://www.twitch.tv/darkness93_ttv) On Twitch
Frosty Mod Manager 1.0.6.4 is
A community-compiled release of Frosty Mod Manager built directly from the official `CadeEvs/FrostyToolsuite` `v1.0.6.3` source (`e400dcb`), version-stamped to **1.0.6.4**. This release fixes several underlying bugs, adds a type-5 shader block patch, and introduces resilient SDK generation diagnostics.

---

## ⚠️ Important: Post-Patch Game Compatibility (Dec 9 Update)
The December 9 *Star Wars Battlefront II* update altered the game's EBX data structures. Because Frosty relies on a pre-generated SDK assembly (`Profiles/StarWarsIISDK.dll`) rather than reading EBX structures dynamically at runtime, **upgrading the executable version alone will not immediately fix broken mods.**

*   **What works out of the box:** Launching the manager, scanning your mod library, reading mod archives, and general stability improvements from bug fixes.
*   **What requires an SDK dump:** Launching the game with mods applied or opening an EBX editor on modified assets. You **must** generate a fresh `StarWarsIISDK.dll` from your patched game memory (instructions below) before modding the updated build.

---

## 🛠️ Generating a New SDK (Dec 9 Patch)
Because the SDK is dumped directly from active process memory, you must run this process locally while the patched Windows version of the game is running:

1.  Launch *Star Wars Battlefront II*, load into the **main menu**, and leave it running in the background.
2.  Delete any existing `.cache` file in your Frosty Mod Manager root folder *(the version check only triggers when no cache is present)*.
3.  Run `FrostyModManager.exe` *(run as Administrator if your game is running elevated)*.
4.  When the SDK update prompt appears, click **Next** and let it run through the pipeline:
    *   *Wait for process → Scan for type info offset → Dump types from memory → Cross-reference assets → Create SDK*
5.  Once the new `Profiles/StarWarsIISDK.dll` is written, restart Frosty Mod Manager.

### SDK Diagnostics & Fallback (`SdkDebug.log`)
Every stage of the SDK generation pipeline logs to `SdkDebug.log` in the root folder.

*   If an error occurs, the log identifies the exact failing stage and asset exception.
*   If the asset cross-reference pass fails completely, the builder will log a warning and automatically fall back to generating the SDK from the memory dump alone instead of aborting.
*   **Baseline reference:** The legacy 2022 SDK is `9,446,400` bytes (`12,076` types). Your newly generated post-patch SDK should differ in both metrics.

---

## 📦 Package Contents

| **File / Directory** | **Description** |
|---|---|
| `FrostyModManager.exe` | Recompiled from source with bug fixes (`1.0.6.4` Assembly/File version, 152 metadata types, 542,208 bytes). |
| `FrostyCore.dll` | Rebuilt with SDK generation logging (`SdkDebug.log`) and memory-dump fallback support. |
| `FrostySdk.dll`, `FrostyControls.dll`, `FrostyModSupport.dll`, `FrostyHash.dll` | Standard `1.0.6.3` core binaries. |
| `Plugins/` | 33 plugins compiled against the `1.0.6.3` source tree to prevent version skew. |
| `Plugins/MeshSetPlugin.dll` | Rebuilt with the type-5 shader block patch (`PluginVersion 1.0.2.0`). |
| `Plugins-1.0.6.3-original/` | Backup of the five original `1.0.6.3` plugin DLLs for easy rollback. |
| `ThirdParty/` | Native (`liblz4`, `libzstd.*`, `zlibwapi.dll`) and managed (`SharpDX`, `NAudio`) dependencies. *Do not rename this folder.* |
| `Profiles/` | Contains the 25 game SDK profiles, including `StarWarsIISDK.dll`. |

---

## ⚠️ Known Limitations (Type-5 Shader Patch)
*   **Read-Only Type-5 Blocks:** Type-5 blocks are excluded from `ModifiedShaderBlockDepot` and `AddResource`. Attempting to save a depot without a layout will throw an exception.
*   **Unvalidated Binary Layout:** The binary layout was implemented using documented field sizes and has not been validated against live post-patch game data.
*   **Strict Block Validation:** Encountering an unknown block type intentionally throws an `InvalidDataException` (hard error) rather than silently skipping it.

---

## 🔧 Build Provenance & Technical Notes
*   **Upstream Source:** `https://github.com` (`tag v1.0.6.3`, commit `e400dcb`)
*   **Target:** WPF / `.NET Framework 4.8` / `x64`
*   **Included Modules:** `FrostyModManager`, 32 standard plugins, and patched `MeshSetPlugin`
*   **Compiler:** Roslyn via `.NET SDK 10.0.115` (Reference Assemblies `1.0.3`)

### Toolchain Adaptation
To compile cleanly without relying on a Windows-only `COMReference` (`IWshRuntimeLibrary` / `tlbimp`), the desktop shortcut creation feature in `ManageModDataWindow.xaml.cs` was replaced with a managed implementation that late-binds to `WScript.Shell` at runtime. Runtime behavior on Windows remains identical, though the unused WSH interfaces (`IWshShell`, `IWshShell2`, `IWshShell3`) are omitted from the compiled assembly.
