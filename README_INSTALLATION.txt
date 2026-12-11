TT ISLE OF MAN: RIDE ON THE EDGE 3
TT3 VR MOD V0.1 - ALPHA TEST
INSTALLATION AND BACKUP GUIDE
============================================

1. REQUIREMENTS
- A working PC installation of TT Isle of Man: Ride on the Edge 3.
- An OpenXR-compatible VR headset and an active OpenXR runtime.
- For Meta Quest, connect through Meta Quest Link before starting the game.
- A VR-capable PC. Tested on Meta Quest 3 with an RTX 5090; other setups are not yet verified.
- Visual Studio, Python and the OpenXR SDK are not required for testers.

2. FIND YOUR GAME FOLDER
In Steam, open Library, right-click TT Isle of Man: Ride on the Edge 3,
select Manage > Browse local files. This opens the installation folder.
Close the game before installing or removing the mod.

3. BACK UP YOUR ORIGINAL FILES (IMPORTANT)
Create a folder outside the game directory called TT3 Original Backup.
If any of the following already exist in your game folder, COPY them into
that backup folder, preserving their names and folder structure:
    d3d11.dll
    d3dx.ini
    ShaderFixes (entire folder)
Record which items did not originally exist. Do not delete your backup.
If you already use another graphics mod, back it up too. Compatibility
with other DirectX wrappers or mods has not been verified.

4. INSTALL THE VR MOD
Extract the supplied mod ZIP to a temporary folder. Copy these items into
the main TT3 game folder, alongside the game executable:
    d3d11.dll
    d3dx.ini
    ShaderFixes
Allow replacement of matching files only after backing them up.
Do not put the files inside an extra nested mod folder.
Keep the README files for reference. Do not change unrelated game files.

5. START VR
Connect your headset and make sure its OpenXR runtime is active.
Launch TT3 normally through Steam and enter a race in helmet/cockpit view.
Press F10 to enable head tracking. Sit naturally, look straight ahead and
press F11 to recenter. Press F12 to enable immersive stereoscopic VR.
See README_CONTROLS.txt for seat and HUD adjustment.

6. RECOMMENDED STARTING SETTINGS
Disable motion blur and dynamic resolution. Try FXAA or anti-aliasing Off
if temporal anti-aliasing causes flicker. Use the highest practical game
resolution for your hardware; a small game window can reduce VR clarity.
For Quest Link, 72 Hz is a reasonable starting point. Adjust resolution
and graphics settings to suit your PC. These are recommendations, not
mandatory settings. Stop playing if you experience discomfort.

7. UNINSTALL / RESTORE ORIGINAL GAME
Close TT3. Remove the installed mod d3d11.dll and d3dx.ini, then restore
any original copies from your backup. Remove the installed ShaderFixes
folder and restore your original complete ShaderFixes folder if one
existed. If you added unrelated shaders after installation, save those
separately first. Leave originally absent items absent.
Steam's Verify integrity of game files can help restore official game
files, but may not remove extra mod files. Restart the game normally.

8. ALPHA TEST NOTES
The mod currently uses alternating-eye stereo, not same-frame stereo.
Performance, visual effects and compatibility may vary. The current
build includes experimental diagnostic logging; d3d11_log.txt can grow.
If reporting a problem, include your headset, OpenXR runtime, GPU,
graphics settings, symptoms and relevant log excerpts (check for personal
information before sharing logs).

Unofficial experimental mod. Use at your own discretion.
