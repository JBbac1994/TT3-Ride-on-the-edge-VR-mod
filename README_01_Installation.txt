TT3 CUSTOM VR — BETA
README 01: INSTALLATION AND LAUNCHER GUIDE
=========================================

WHAT THIS IS
------------
An unofficial custom VR mod for TT Isle of Man: Ride on the Edge 3
(TT3), based on the native OpenXR + DirectX 11 TT3 VR project.

The included launcher is designed to install the VR mod, switch between
VR and normal desktop mode, and keep separate graphics configurations.
This is a private test build, not an official game release.

REQUIREMENTS
------------
- Windows 10 or 11, 64-bit.
- TT Isle of Man: Ride on the Edge 3 installed through Steam.
- For VR: a PC VR headset connected through an OpenXR runtime.
- For motorcycle control: a compatible physical/XInput game controller.
- A GPU and VR runtime capable of running the game in stereo.

The developer's tested setup uses a Meta Quest 3, an RTX 5090,
a Ryzen 7 7800X3D and a physical motorcycle controller. Other hardware,
runtimes and game versions require testing.

WHAT IS INCLUDED
----------------
Keep these files in the following arrangement after extracting the ZIP:

TT3VR_CUSTOM_BETA/
  TT3VR-Launcher.exe
  payload/
    TT3VR.asi
    TT3VR.ini
    version.dll
    openxr_loader.dll
  README_01_Installation.txt
  README_02_Features_and_Controls.txt
  LICENSE
  THIRD-PARTY-NOTICES.md
  licenses/

The payload folder MUST remain beside the launcher executable. Do not
move the launcher out of the folder on its own. If you create a desktop
shortcut, link to the executable in this folder.

TT3VR-Launcher.exe is the launcher.
TT3VR.asi is the custom VR mod.
TT3VR.ini contains the mod's settings.
version.dll is the ASI plugin loader.
openxr_loader.dll is the Khronos OpenXR loader.

The launcher artwork and application icon are embedded in the executable.
No separate image file, build script, Visual Studio, or source-code
installation is needed.

INSTALLATION
------------
1. Install TT3 through Steam, if it is not already installed.
2. Extract the entire mod ZIP into a folder of your choice, outside the
   game's installation folder.
3. Close TT3 if it is running.
4. Open TT3VR-Launcher.exe.
5. The launcher will attempt to locate TT3 through Steam. If it cannot,
   select BROWSE and choose the folder containing TT3.exe.
   Example: D:\SteamLibrary\steamapps\common\TT3
   (Your drive and folder may be different.)
6. A clean desktop installation is recommended for first-time testers.
   The launcher creates its local profiles and backups on the first
   mode selection. Do not manually copy files into the game folder.

If you already have a TT3VR mod installed, the launcher may ask whether
to preserve that installation. A different existing VR build is retained
rather than silently replaced by the packaged build. If you want to
test this exact custom beta, back up and remove your previous VR mod
through its original uninstall procedure before using this launcher.
Do not delete unrelated loader files or game data.

FIRST DESKTOP (2D) LAUNCH
------------------------
For best results, configure desktop mode before using VR.

1. Make sure "Switch files only (do not launch TT3)" is UNTICKED.
2. Select PLAY IN 2D.
3. In TT3, open Options / Graphics and choose your preferred desktop
   resolution, display mode, refresh rate and graphics options.
4. Apply the settings and close TT3 normally.

Your desktop graphics configuration will be captured when you next
switch to VR. If the game has not generated Config.json yet, the
launcher can use the current settings until a profile has been saved.

PLAYING IN VR
-------------
1. Close TT3 completely.
2. Connect your headset and start your intended OpenXR runtime
   (for example Meta Quest Link, or another compatible PC VR runtime).
3. Start the launcher and make sure the switch-files-only option is
   UNTICKED.
4. Select PLAY IN VR. The launcher prepares the VR files and requests
   that Steam launch the game.
5. The menus may display on a flat cinema screen in the headset.
6. Enter a ride using the helmet / first-person camera. Stereo VR
   should activate when the mod detects riding.
7. If necessary, use F10 to recenter the VR view. Press F8 for the
   custom settings menu and use the head adjustment controls.

The VR profile is specific to your computer. A profile imported from
another computer is not a guaranteed graphics match. Adjust rendering
quality and seat position for your headset and GPU. Recalibrate Rider
Tuck for your own physical riding position.

SWITCHING BACK TO 2D
-------------------
1. Close the game completely.
2. Open the launcher and select PLAY IN 2D.
3. The launcher saves the outgoing VR graphics configuration, disables
   its managed VR runtime files and restores the saved desktop profile.
4. Steam launches normal desktop mode.

Your TT3VR.ini is retained so Rider Tuck and VR settings are not lost.
Separate graphics profiles are updated when switching modes. On a
first launch without a saved profile, the current graphics settings
may be used until you configure and save that mode.

The launcher manages the specific mod files and the game's Config.json.
It does not replace TT3.exe, game assets or career-save files. Existing
original loader files are preserved where known. In 2D mode, other
unrelated mods may still remain active.

SAFE SWITCHING AND RECOVERY
--------------------------
- Always close TT3 before selecting another mode.
- To test installation or removal without launching the game, tick
  "Switch files only (do not launch TT3)", then select the desired mode.
- OPEN LOCAL BACKUPS opens the launcher-managed backups/profile folder.
- Local profiles and recovery snapshots are stored on your own PC
  under:
    %LOCALAPPDATA%\TT3CustomVRLauncher\Profiles
- The launcher creates a recovery snapshot before changing live files.
- If an interrupted switch is detected, DO NOT launch the game manually.
  Close TT3, then use RECOVER INTERRUPTED SWITCH and follow the prompt.
- If a file mismatch or restore error is reported, stop and contact the
  beta developer rather than overwriting or deleting files manually.

To leave the managed VR mod inactive, close TT3, tick the
switch-files-only option and choose PLAY IN 2D. Once the switch
succeeds, you can close the launcher. Keep your backups and the payload
if you want to return to VR later.

TROUBLESHOOTING
---------------
Launcher says payload is missing:
  Re-extract the whole ZIP. Confirm payload/TT3VR.asi, TT3VR.ini,
  version.dll and openxr_loader.dll are present beside the launcher.

Launcher cannot find the game:
  Browse to the Steam folder containing TT3.exe, not its parent folder.

Game remains flat in VR:
  Check that the PC VR headset and OpenXR runtime were ready before
  launch, that you selected PLAY IN VR, and that you are riding in
  helmet / first-person view. F11 can temporarily switch cinema/VR.

Rider Tuck does not respond:
  Make sure you are riding in VR, the game window has focus, the
  settings menu is closed and Rider Tuck is enabled. Use F6 to
  calibrate neutral or use the calibration controls in the F8 menu.

Poor performance:
  Reduce render scale and in-game graphics quality, and choose a
  target frame rate appropriate for your PC and headset.

REPORTING BETA ISSUES
---------------------
Please report your headset, runtime, GPU, controller, the selected
launcher mode, whether TT3 is using a clean installation and the exact
error or behaviour. For an in-game VR issue, provide TT3VR.log from
the TT3 game folder when available. Check logs for information you
do not wish to share before sending them.

This beta is unofficial and not affiliated with KT Racing or Nacon.
Retain the original project licence and third-party licence notices
when distributing the package.
