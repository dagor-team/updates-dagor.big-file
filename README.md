# Dagor | 2.02 v9.9.4 engine test

**Private developer test for the English Dagor build.** Use `Dagor-Engine-9.9.4-Additive-Armor-Test.zip` on top of Dagor. Keep the Dagor profile selected in the All-in-One Launcher (AIO). You do not need to install stock 2.02 first.

This build uses the full 2.02 executable with two calls restored to Dagor's additive armor calculation. It includes the new settings menu, English labels, FPS renderer and DXVK. It keeps **2.02's other engine changes**, including multiplayer timing. The file checks passed. Skirmish stability, armor stacking, Arena compatibility and off-host responsiveness still need testing.

## Install

1. Start from a working Dagor installation. If you tried the earlier experimental engine, restore your clean Dagor snapshot first. Record your Dagor version and run a baseline skirmish on the test map. Take the armor measurements below before installing. If possible, also record baseline off-host response with a teammate.
2. Make an AIO snapshot. Close the game, Arena and AIO. Back up any existing files named in the ZIP, including `README.md` and `manifest.json`, outside the game folder, preserving their paths. Note which files are absent. Save a copy of your player profile's `Options.ini` if you plan to change settings.
3. Extract the ZIP to a temporary folder. Find the active ROTWK directory containing `lotrbfme2ep1.exe`, `game.dat` and `__dagor_data.big`. On the reference PC this is `D:\BFME GAMES\BFME 2 ROTWK`. **Do not extract into the repository or the game's `data` folder.**
4. Copy the extracted contents into that ROTWK directory. Merge `apt` and `lang` with the existing folders. Allow replacement of `lotrbfme2ep1.exe`, `apt\Options.big` and `lang\englishstringsdagor.big`. Keep your existing `game.dat` and all `__dagor_*.big` files. If you already use a custom `d3d9.dll` or `dxvk.conf`, save it separately before replacing it.
5. Launch Dagor through AIO. Leave any separate legacy 2.02 delay-fix add-on disabled. In Settings, start at **60 FPS**, enable the FPS counter and turn on **Off-host Delay Fix**. Apply, restart and check that the choices persist.

### Verify the installation

Run this in PowerShell from the ROTWK directory after copying the files. Repeat after launching through AIO if the old menu returns or a player gets a version mismatch. Each tester should see **10 of 10 files matched** before joining a private game.

```powershell
$manifest = Get-Content -LiteralPath .\manifest.json -Raw -ErrorAction Stop | ConvertFrom-Json
$matched = 0
foreach ($item in $manifest.PSObject.Properties) {
    if (!(Test-Path -LiteralPath $item.Name -PathType Leaf)) {
        Write-Warning "Missing $($item.Name)"
    } elseif ((Get-FileHash -LiteralPath $item.Name -Algorithm SHA256).Hash -ne $item.Value) {
        Write-Warning "Changed $($item.Name)"
    } else {
        $matched++
    }
}
"$matched of 10 files matched"
```

The manifest checks the engine package only. Run `Get-FileHash -LiteralPath .\game.dat, .\__dagor_data.big, .\lotrbfme2ep1.exe` and compare the SHA-256 hashes across testers. A different Dagor data build can change the expected results.

| Reference file | SHA-256 |
| --- | --- |
| Patched `lotrbfme2ep1.exe` | `1c05648931ef6ad5a22b3054929a246b61e087b92306c9d061d38bc4d1485029` |
| Existing `game.dat` | `e56dc6d08075f081f6176b18a798ad9f15d146134d80897871cc66eee93d0bd6` |
| Existing `__dagor_data.big` | `d4efd038054ea10e24e0ea7e03d500d9034fe017ed0d6c57ceca51bfe253eb63` |

## Test in order

1. **Menu and skirmish.** Check for missing labels, load the baseline map and play past the first battle. The previous experimental build crashed as the map opened. Recruit units, gain a level, buy an upgrade, cast a spell and return to the menu. Stop and report a crash before testing online.
2. **Rendering.** Compare the same map and camera view at 30 and 60 FPS. Check scrolling, selection, click accuracy and game speed. Try higher FPS only if available. Record the actual FPS and any DXVK fallback message.
3. **Armor.** Run the controlled test below on the baseline and the new build. Record each result.
4. **Private Arena match.** Use the same Dagor version, package and map on both PCs. Issue identical move and stop orders, compare off-host response with the baseline, then swap hosts. Check for lobby errors, disconnects and out-of-sync (OOS) errors. Save the replay and check playback on the same build.

### Armor test with Isengard Uruk Pikemen

Use fresh, level 1 pikemen without upgrades, heroes or nearby bonuses. Keep the same attacker, facing, range and terrain. Use a fixed number of identical hits against the same individual, before it dies. Reload the starting position between runs. Leave Porcupine formation off and finish each War Chant measurement within 30 seconds.

| Stance and spell | Additive damage taken | Multiplicative damage taken |
| --- | ---: | ---: |
| Battle, no spell | 100% | 100% |
| Hold Ground only | 75% | 75% |
| Battle with War Chant | 50% | 50% |
| Hold Ground with War Chant | **25%** | **37.5%** |

Percentages are relative to the unbuffed HP loss. If the pikeman loses 40 HP with War Chant alone, expect a loss of **20 HP** with both buffs under additive stacking or **30 HP** under multiplicative stacking. Allow for rounding. If either single-buff control fails or you cannot measure HP reliably, report the test as inconclusive.

The reference build uses `PikeHordeStanceHoldGround` (25%) and `SpellBookWarChant` (50%) in `data\ini\attributemodifier.ini`. The armor cap in `data\ini\gamedata.ini` is 75%.

## Report and roll back

Send the team your Dagor version, hash-check result, map, factions, FPS setting, GPU, host role, steps to reproduce and expected versus actual results. For crashes, note the time and keep the matching `DUMP_*.dmp`, `lotrbfme2ep1_d3d9.log` or replay if available. Share memory dumps privately.

Close the game, Arena and AIO. Restore your pre-test snapshot or restore the backed-up files to their original paths. Remove only package files that were absent before installation, including any leftover test DLLs, `dxvk.conf`, `README.md` and `manifest.json`. Restore your saved `Options.ini` if needed. Relaunch Dagor and repeat the baseline skirmish.
