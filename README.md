# Save Anywhere

A BepInEx mod for **Casualties: Unknown** (formerly Scav Prototype) that saves your run anywhere: where you stand and the whole layer around you. Loading puts you right back there.

- Version: **1.8.1**
- Download: [Nexus Mods](https://www.nexusmods.com/scavprototype/mods/885)
- Source: [opensource.smellypawz.com](https://opensource.smellypawz.com/save-anywhere/) and [GitHub](https://github.com/casualexpie/save-anywhere)
- License: [casualexpie Source-Available License](LICENSE.md). You can read it and build it for yourself, but you can't redistribute it.

## Files

| File | What it is |
| --- | --- |
| `SaveAnywhere.cs` | The whole mod, one C# file |
| `build.ps1` | Builds `SaveAnywhere.dll` with the C# compiler that comes with Windows |

## Internet use

Save Anywhere works fully offline. It only goes online for these:

| Address | When | What is sent |
| --- | --- | --- |
| `updates.smellypawz.com/v1/latest` | Once on the main menu | The mod's version number. If a newer version is out, a banner links to mymods.smellypawz.com. The mod **never downloads or installs anything by itself**. |
| `cloud.smellypawz.com` | Only if you turn on **Cloud saves** (off by default, the game asks first) | Your save slots and their details (layer, character, run type, run time, when it was saved), a random account id and token. No name, email or password. |
| `cloud.smellypawz.com/v1/share` | Only when you click **SHARE THIS SAVE** or load a share code | A copy of that one save slot. The code expires after 7 days. |

Both servers are run by casualexpie on Cloudflare. Nothing is sent to anyone else, and there's no telemetry or analytics.

## Building

You need:

- Windows (the C# compiler `csc.exe` from .NET Framework 4 is already part of Windows)
- Casualties: Unknown from Steam, with BepInEx 5 installed

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1 -GameDir "C:\Program Files (x86)\Steam\steamapps\common\Casualties Unknown"
```

This makes `SaveAnywhere.dll` next to the script. Put it in `BepInEx\plugins`.

The release build also embeds a small Cloudflare logo for the cloud panel. It isn't included here, so your build draws a plain orange cloud instead. Everything else is the same.
