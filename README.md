# ToeJam & Earl VR

![ToeJam & Earl VR](docs/images/header.jpg)

A full decompilation of the 1991 Sega Genesis game ToeJam & Earl: every routine of the cartridge's code decompiled and
rebuilt in C, then brought into VR by Game Or Die. Each level of Earth floats as an island on a table in front of you, with
ToeJam, Earl, the Earthlings and the presents in 3D. Stand on the level beside ToeJam, or see through his eyes. Take a
present off your belt and pull it open with both hands, throw tomatoes by swinging, and ride the elevator up with him.
Two players on one PC, and it plays flat on a monitor too. It also runs on its own on Quest 3 and Steam Frame.

## What you need

- To play on a PC: Windows 10 or 11 and a PC VR headset (SteamVR, Virtual Desktop or any OpenXR runtime). No headset: it
  plays flat.
- To play on the headset itself: a Quest 3 or a Steam Frame, and a Windows PC once, to install it.
- Your own cartridge image of ToeJam & Earl (World) (Rev A): 1 MB, usually a .md, .bin or .gen file, or a zip holding
  it. It is not included.

## Install on a PC

**The easy way (Windows):** download **[ToeJam and Earl VR Installer.exe](https://github.com/GameOrDie007/Game-Or-Die-Installer/releases/latest/download/ToeJam.and.Earl.VR.Installer.exe)**, double-click it and press **INSTALL**.
On Linux? [Get the Linux beta](https://github.com/GameOrDie007/Game-Or-Die-Installer/releases/tag/linux).

Or by hand: download `ToeJam-and-Earl-VR-1.0-PCVR.zip`, unzip it, and double-click `Setup.bat`. Setup installs the
game for you (no administrator) and finds your cartridge image in the usual places: your Desktop, Documents and
Downloads (OneDrive too), LaunchBox, RetroArch, RetroBat, and the ROMs, Emulation and Games folders on each drive. If it
does not find it, you can choose the file yourself. It makes a desktop shortcut and, if you want, a Steam library entry
that SteamVR lists.

VR starts by itself when a headset is on. The game's manual is in the Game Tome, in your hand. F1 or the gamepad's
Back button opens Game Or Die Options: the picture (16:9 too), every key and button, the sound, rumble and five save
slots.

The game's folder is portable: your saves, settings and cartridge image are kept inside it (`save` and `roms`), so you
can copy it to another drive or PC. To remove the game, run `Uninstall.bat` in its folder (your saves stay). To send
us logs, run `Collect logs.bat`: it puts one zip on your desktop.

## Install on Quest 3 or Steam Frame

Download `ToeJam-Earl-VR-1.0-Quest-and-Steam-Frame.zip` and unzip it on your PC.

- Quest 3: turn on Developer mode, plug the headset into the PC, and double-click `Setup.bat`. The game is then in the
  headset's Library, under Unknown Sources.
- Steam Frame: turn on Developer Mode, set a user password and install Lepton, then double-click `Setup Steam Frame.bat`.
  The game is then in the Frame's Library.

On the headset itself the game is for one player, without passthrough. The README in the zip has each step. Setup finds your cartridge image on the PC and puts it on the headset, and keeps a copy
of your saves on the PC every time it runs.

## For tools and hubs

`Setup.bat -Quiet -Json [-Detect | -Uninstall | -Collect] [-NoShortcuts] [-AddToSteam | -NoSteam] [-CloseSteam]
[-Install <folder>] [-GamePath "<file or folder>;<file or folder>"]`. Exit codes: 0 done, 1 no cartridge image found,
2 error. With `-Quiet` and no cartridge image found, Setup opens the Windows file picker (`-NoPrompt` keeps it shut).
The installed version is in `version.txt` in the game's folder.

## Support

Mods are always free. If you'd like to support more ports: https://patreon.com/GameOrDie

## License

Free to play; all rights reserved by Game Or Die (see LICENSE). ToeJam & Earl and its names belong to their owners.
Other people's parts keep their own licenses, listed in the download's licenses folder.
