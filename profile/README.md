
## ModLoader

These repos are on this [GodotModding](https://github.com/GodotModding) GitHub org.

| Name | Description |
| ---- | ----------- |
| [ModLoader](https://github.com/GodotModding/godot-mod-loader) | Universal mod loader for any Godot game |
| [ModLoader Examples](https://github.com/GodotModding/godot-mod-loader-examples) | Heavily commented examples of ModLoader mods |
| [Development Tool](https://github.com/GodotModding/godot-mod-tool) | Tool to improve the development experience when creating Godot Mod Loader mods |
| [Mod Loader Wiki](https://github.com/GodotModding/gmlwiki) | Better documentation for the Mod Loader |

## Other Repos

These aren't part of the GodotModding org, but the code here is still worth checking out. 

### ModLoader (External)

External orgs and repos that are related to ModLoader.

| Name | Notes | Discord |
| ---- | ----- | ------- |
| ⚙ [Godot Workshop Utility](https://github.com/thomasgvd/godot-workshop-utility) | Tool for uploading ModLoader mods via the Steam Workshop, built by Blobfish | - |
| [Godot Mod Overlap](https://github.com/RemusRD/godot-mod-overlap) | Compare mod ZIPs locally in a browser to find shared GDScript methods and line numbers. | - |
| ![](https://avatars.githubusercontent.com/u/120222733?s=20&v=4)&nbsp;[BrotatoMods](https://github.com/BrotatoMods) | Unofficial GitHub org for [Brotato](https://store.steampowered.com/app/1942280/Brotato/) mods. | [Discord](https://discord.gg/j39jE6k) |
| ![](https://avatars.githubusercontent.com/u/138197518?s=20&v=4)&nbsp;[DomeKeeperMods](https://github.com/DomeKeeperMods/) | Official GitHub org for [Dome Keeper](https://store.steampowered.com/app/1637320/Dome_Keeper/) mods. Features an extensive [wiki](https://github.com/DomeKeeperMods/Docs/wiki) and a nice beginner tutorial. | [Discord](https://discord.gg/AxYpX7AaFP) |
| [Windowkill Modding](https://torcado.com/windowkill/mods/modding.html) | Official guide to getting started with modding in [Windowkill](https://store.steampowered.com/app/2726450/Windowkill/) | [Discord](https://discord.gg/RNGxeZJTHr) |
| ![](https://avatars.githubusercontent.com/u/221388887?s=20&v=4)&nbsp;[The Deadseat Modding](https://github.com/DeadseatModding) | Offical Github org for [The Deadseat](https://store.steampowered.com/app/3667230/The_Deadseat/) mods. | [Discord](https://discord.com/invite/hnAY7DGPcS) |

### Moddable Godot games using different systems

Other Godot games with modding support, or modding communities. Most of these were developed and published before [ModLoader](https://github.com/GodotModding/godot-mod-loader).

| Game | Repo | Discord | Notes |
| ---- | ---- | ------- | ----- |
| [Delta-V](https://store.steampowered.com/app/846030/V_Rings_of_Saturn/) | [Delta-V-Modding](https://gitlab.com/Delta-V-Modding/Mods/-/tree/main) | [Discord](https://discord.com/invite/dv) | The basis for [ModLoader](https://github.com/GodotModding/godot-mod-loader) |
| [YomiHustle](https://ivysly.itch.io/your-only-move-is-hustle) | [YomiModding](https://gitlab.com/ZT2wo/YomiModding/-/blob/main/MODDING.md) | [Discord](https://discord.gg/yomimodding) | "Your Only Move is Hustle". Based on the Delta-V loader. |
| [Cruelty Squad](https://store.steampowered.com/app/1388770/Cruelty_Squad/) | [crus-modloader](https://github.com/crustyrashky/crus-modloader) | [Discord](https://discord.com/invite/qNDjTTw) | See also: [crus-modbase](https://github.com/crustyrashky/crus-modbase) |
| [Luck be a Landlord](https://store.steampowered.com/app/1404850/Luck_be_a_Landlord/) | [LBAL-Modding](https://github.com/TrampolineTales/LBAL-Modding-Docs/wiki) | [Discord](https://trampolinetales.com/discord) | Official API from the game's devs. <br>The game also has Steam Workshop support. |


### Tooling

These tools range from helpful to basically mandatory for Godot modding.

| Name | Description |
| ---- | ----------- |
| [GDRETools](https://github.com/bruvzg/gdsdecomp) | Decompile Godot PCKs into a project you can open in the Godot editor.<br>Required for any level of modding |
| [GodotPckTool](https://github.com/hhyyrylainen/GodotPckTool) | Lightweight CLI tool for adding files to PCKs, plus lots of other features.<br>Used by ModLoader's setup process, to inject ModLoader into existing PCKs. |
| [GodotPCKExplorer](https://github.com/DmitriySalnikov/GodotPCKExplorer) | Lightweight GUI tool. Includes a feature to extract embedded PCKs from EXEs. |
| [GodotSteam](https://github.com/Gramps/GodotSteam) | A version of Godot with inbuilt Steam SDK support. Be sure to download the editor version from the Releases page, not the plugin. |

### Modding Alternatives

Other approaches to modding that differ from ModLoader, and which aren't specific to a single game.

| Name | Description |
| ---- | ----------- |
| [godot-wasm](https://github.com/ashtonmeuser/godot-wasm) | Interact with WebAssembly modules from Godot. |
| [Godot Lua API](https://github.com/WeaselGames/godot_luaAPI) | allows you to create custom Modding API's in a sandboxed environment |
| [GDLuau](https://github.com/Manonox/GDLuau) | Enables modding with Luau |
| [mod.io godot](https://github.com/aNaOH/modio-godot) | Mod.io UGC and mod toolkit integration |
| [GodotCSharpMod](https://github.com/SlejmUr/GodotCSharpMod) | New C# mod loader for Godot |
| [Modot](https://github.com/Carnagion/Modot) | C# mod loader for Godot *(doesn't appear to be actively maintained)* |
| [godot-sandbox](https://github.com/libriscv/godot-sandbox) | Work in progress. Safe, low-latency and fast sandbox, currently supports modding in C++ and Rust |
| [GDWeave](https://github.com/NotNite/GDWeave) | a mod loader & runtime script patcher for godot 3.5 |
| [GDPatch](https://github.com/NotNite/GDWeave) | A versatile cross-platform cross-version Godot mod loader, built around script patching and runtime hooks. |

## Links

- [GodotModding Discord](https://discord.gg/J5AvdFK4mw)
