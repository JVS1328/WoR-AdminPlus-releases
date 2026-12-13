# WoR-AdminPlus-releases

Public release files for **AdminPlus**, an in-game admin-tools mod for War of Rights, read by the
[WoR Mod Manager](https://github.com/JVS1328/WoR-ModManager-releases). The mod's source lives in the private
`WoR-AdminPlus` repo; this repo only holds what players download.

AdminPlus is a client-side DLL (`AdminPlus.dll`) that installs into `War of Rights\bin\win_x64\mods`, loaded by the WoR Mod Loader (`winmm.dll`, which the Mod Manager installs). The Mod Manager
installs, enables, disables and updates it like any mod. It is client-only and can't be put on a server.

## What the manager reads

| File | Where | What it's for |
|---|---|---|
| `thumbnail.png` | this repo | Picture on the mod's card (16:9). |
| `description.txt` | this repo | Card text. |
| `manifest.txt` | this repo | The current version: `AdminPlus.dll` with its checksum and the release that holds it. Written by `release.ps1`. |
| Releases | Releases tab | Tag = version (`v1.0.0`). Each holds `AdminPlus.dll` + `changelog.txt` + `gamebuild.txt`. |

## Releasing a new version

1. Build `AdminPlus.dll` in `..\WoR-AdminPlus` (`.\build.bat`).
2. Write this version's notes in `changelog.txt`.
3. `.\release.ps1 1.0.1 -DryRun` to check, then `.\release.ps1 1.0.1` to publish.

`gamebuild.txt` records the Steam build AdminPlus was last checked against; the manager warns players whose game is a
different build. AdminPlus finds the game code it patches by pattern at startup, so it usually keeps working after an
update; on a build where a pattern no longer matches it does nothing until updated.
