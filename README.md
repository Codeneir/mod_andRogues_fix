<p align="center"><img src="images/banner.png" alt="andRogues mod for Wizards &amp; Warriors" width="100%"></p>

# Wizards & Warriors — andRogues mod (beta)

An unofficial fix and gameplay mod for **Wizards & Warriors** (Heuristic Park, 2000), GOG release.
It runs the original game: a small plugin patches it in memory when it starts.
**Game files and saved games are never changed**, and every change can be switched off.

> **Beta.** The mod is played and tested, but not on many machines yet. Diagnostics are on, so the log
> is detailed: please send it with any problem (see *Reporting a problem*).

## Project goals

1. Bring the game back to full working order and make it as stable as possible on modern systems.
2. Where possible, restore what the developers intended but did not finish.
3. Optionally rework the gameplay to make it more comfortable, deeper and more responsive.
4. Bring back the multiplayer: it is off by default, but you can already try it with `[Net] Enabled=1` in the ini file.
5. Make the mod run on Windows 98 — done: one build runs on Windows 98 to 11 (tested on a real Windows 98 SE machine).
6. A launcher where every fix and balance change can be set up to your taste (in progress).

## What's new in v17

- **One build for Windows 98 to 11**, in two archives (see *Requirements*). Tested on a real Windows 98 SE
  machine (Pentium II 350) and on Windows 11.
- **The mod's own loader** (`dinput.dll`) on every system instead of Ultimate ASI Loader.
- Screen transitions in software mode, building unfolding in Direct3D, the opposite magic school is weaker,
  Gareth's dream fixes and more - see [CHANGELOG.txt](CHANGELOG.txt).

**Upgrading from v16.97:** unpack the new archive over the old files. `mod_andRogues_fix.ini` is replaced
too - if you changed settings, keep a copy first.

## What it does

Crash and hang fixes, many game bugs fixed, comfort features, restored cut content, reworked rules and
balance, and the original multiplayer brought back (testing stage, off by default).
The full list is in [CHANGELOG.txt](CHANGELOG.txt).

## Screenshots

<p>
<img src="images/screenshot1.png" width="49%" alt="">
<img src="images/screenshot2.png" width="49%" alt="">
</p>
<p>
<img src="images/screenshot3.png" width="49%" alt="">
<img src="images/screenshot4.png" width="49%" alt="">
</p>

## Requirements

- Wizards & Warriors, **GOG version** (`deep6.exe`). Other versions are not checked: the mod compares every
  place it changes with the expected bytes and skips what does not match, so it will not break another
  version, but most fixes will not apply.
- Windows 98, ME, 2000, XP, 7, 8, 10 or 11. Tested on Windows 98 SE (Pentium II 350) and Windows 10/11;
  the systems in between are expected to work but are not tested.

| Archive | For | Contents |
|---|---|---|
| `andRogues_mod_v17_Win7-11.zip` | Windows 7, 8, 10, 11 | the mod + dgVoodoo 2 (the game's graphics on modern video drivers) |
| `andRogues_mod_v17_Win98-XP.zip` | Windows 98, ME, 2000, XP | the mod only (the game's own DirectX path) |

## Installation

1. Download the archive for your Windows from [Releases](../../releases) (see the table above).
2. In the game folder (where `deep6.exe` is), make a copy of `dinput.dll`, `DDraw.dll`, `D3DImm.dll` and
   `dgVoodoo.conf`, if you have them.
3. Unpack the archive into the game folder, replacing files. Windows 98 cannot open `.zip` itself — unpack on
   another computer or with 7-Zip/WinZip/WinRAR for 98.
4. Start the game as usual. A file `mod_andRogues_fix.log` appears in the game folder: the mod is working.

All files of the mod start with `mod_andRogues_`, so they are easy to find in the folder.

| File | What it is |
|---|---|
| `mod_andRogues_fix.asi` | the mod |
| `mod_andRogues_fix.ini` | settings, every option explained |
| `mod_andRogues_text_en.txt` | all texts of the mod (for translation) |
| `mod_andRogues_*.txt`, `mod_andRogues_keys.kbd` | data: items, creatures, NPCs, spell and trait help, alignment, default keys |
| `mod_andRogues_deep6.sym` | names of the game's functions, for readable crash reports |
| `dinput.dll` | the mod's own small loader — loads the mod (log: `mod_andRogues_loader.log`) |
| `DDraw.dll`, `D3DImm.dll`, `dgVoodoo.conf` | dgVoodoo 2 with settings for this game (Windows 7–11 archive only) |

## Settings

Open `mod_andRogues_fix.ini` in any text editor. Each option has a comment; `0` turns a change off.
Whole groups can be switched in the `[Groups]` section.
**Multiplayer** (testing stage) is off by default: `[Net] Enabled=1`. All players need the same version of the
mod, the same rules settings and the same data files, or the games drift apart. The mod does not check this
itself: compare the line `FIX gameplay signature` in your logs, it must be the same for everybody.

## Uninstall

Delete the files `mod_andRogues_*` and `dinput.dll` (and `DDraw.dll`, `D3DImm.dll`, `dgVoodoo.conf` of the
Windows 7–11 archive); put back the copies you made in step 2.
Saved games stay playable without the mod.

## Reporting a problem

Please attach:
- `mod_andRogues_fix.log` (and `mod_andRogues_fix.log.old` if there is one) and `mod_andRogues_loader.log`;
- after a crash, the newest `mod_andRogues_crash_*.dmp` (not written on Windows 98);
- what you did just before, and a saved game if the problem can be repeated.

The line `***ERROR*** DD4 is still referenced` at the end of the log is written by the original game at
every exit in Direct3D mode. It is harmless.

## Windows 98: long first start

On some Windows 98 machines the **first** start of the game after switching the computer on takes from
45 seconds to over two minutes (later starts are quick). The game is not frozen: Windows is trying to install
WDM sound components (SysAudio, Kernel Mixer and others) it has no files for, and an "insert disk" window may
be hidden behind the game. The mod's log shows it as a long `DirectSoundCreate`.

A sound card with an old VxD driver (most cards of that time) does not need these components. For experienced
users: export (back up) and then delete the key `Devices` of the *Plug and Play Software Device Enumerator* in
`HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services\Class\System\<number>\Devices`, remove the unknown
devices in Device Manager and restart. Do not do this if your sound card uses a WDM driver.

## Translation

Copy `mod_andRogues_text_en.txt` to `mod_andRogues_text_xx.txt` (`xx` = language code), translate it and
set `Language=xx` in the `[Text]` section of the ini. Missing lines stay in English.

## Credits

- dgVoodoo 2 by Dege — http://dege.fw.hu/ (redistributed unmodified, under its author's terms; not covered by
  this mod's licence).
- Wizards & Warriors © its rights holders. This project contains no game files.

## Licence

Free to download and play. All rights reserved by the author; the source code is not published yet.
