TT3 CUSTOM VR — BETA FEATURES, CONTROLS AND RIDER TUCK
===========================================

OVERVIEW
--------
TT3 Custom VR adds native OpenXR virtual reality support to TT Isle
of Man: Ride on the Edge 3 (TT3). This custom build is designed for
a seated motorcycle simulation setup and adds physical headset-driven
rider tuck and upright movement, a custom in-headset settings menu,
three-point calibration and live input preview.

The beta builds on the existing open-source TT3 VR project. It is
unofficial and is intended for private compatibility testing before
a wider release.

MAIN FEATURES
-------------
NATIVE VR
- Native DirectX 11 / OpenXR integration.
- Stereo 3D rendering in both eyes.
- Same-frame dual-eye rendering in the tested configuration.
- Six-degree-of-freedom headset tracking: rotation and position.
- Natural, direct head tracking around the cockpit.
- Adjustable head/seat height and forward/back position.
- Adjustable world scale, IPD/depth, FOV and rendering-related options.
- Automatic cinema/VR switching for supported menus and riding states.
- Manual cinema/VR toggle.
- VR view recentering.

CONTROLLER AND SIMULATOR
- The custom build preserves physical motorcycle controller input,
  including steering, throttle and braking, on the tested setup.
- Compatible XInput controller input is used for Rider Tuck.
- Only the relevant left-stick Y input is overridden when Rider Tuck
  is active. Steering, triggers and other controller functions are
  intended to remain untouched.

CUSTOM VR SETTINGS MENU
- F8 VR In Game menu.
- Quick Settings and Advanced Settings pages.
- Dedicated Rider Tuck Settings submenu.
- Keyboard navigation and live setting adjustment.
- Save settings to TT3VR.ini and restore Rider Tuck defaults.
- Rendering and comfort options from the existing VR mod remain
  available where supported in the custom menu.

DESKTOP / VR LAUNCHER
- Play in VR and Play in 2D mode selection.
- Steam installation detection, with manual folder browsing.
- Installation of the mod from the supplied payload.
- Independent, local VR and 2D graphics profiles.
- Backup and recovery mechanism for managed file switching.
- Checks that TT3 is closed before switching.
- Test-only file switching option, without launching the game.
- Custom TT3 artwork, executable icon and shortcut reference.

The launcher has been developed and compiled for Windows. Full
launcher switching and portability verification is part of this beta.

KEYBOARD SHORTCUTS
------------------
Use these shortcuts with the game window focused.

 F1 / F2  - Adjust head/seat height up / down.
 F3 / F4  - Adjust head/seat position forward / back.
 F5       - Enable or disable Rider Tuck while riding.
 F6       - Calibrate Rider Tuck neutral head position while riding.
 F8       - Open or close the custom VR settings menu.
 F10      - Recenter the VR view.
 F11      - Temporarily switch between cinema / stereo VR.

MENU NAVIGATION
 Up / Down     - Move between menu items.
 Left / Right  - Adjust values.
 Enter         - Select an action, open a page or confirm a setting.
 Esc           - Return to the previous page / close the menu.
 F8            - Open or close the VR menu.

RIDER TUCK: HOW IT WORKS
-----------------------
Rider Tuck uses the physical vertical position of your headset to
control the in-game rider's posture. It does not replace or scale the
normal VR camera tracking.

 Lower your head  -> Rider tucks in.
 Raise your head  -> Rider moves upright.
 Neutral position -> Zero simulated tuck-axis output.

When enabled and valid during VR riding, the mod converts the change
in headset height into the controller's left-stick Y axis. When the
feature is disabled, it passes the physical controller input through.

The override is paused while the custom VR menu is open and when the
mod is not in its active riding state. Loss of tracking or game focus
also prevents the active Rider Tuck override.

TEST STATUS AND CURRENT LIMITATIONS
-----------------------------------
The completed Rider Tuck and live preview were tested by the developer
on a Meta Quest 3 PC VR setup with a physical motorcycle controller.
Reported regression tests passed for stereo eyes, direct head tracking,
steering, throttle, brakes, physical dashboard, F8 menu, seat adjustments,
cinema/VR switching, calibration, saved settings and live preview.


STILL TO WORK ON 
----------------

The in-game HUD investigation is paused. Proper rendering of every
original game HUD element in VR is not claimed for this beta.
Other headsets, controller arrangements and fresh installations need
testing. Keep the original game backups and report any problems.

CREDITS AND LICENCES
--------------------
This custom build is based on the TT3 native VR mod by Alex Ashman
and TT3 VR contributors, with upstream credits including itsloopyo
(engine/camera research), ThirteenAG (Ultimate ASI Loader), Khronos
(OpenXR), Tsuda Kageyu (MinHook) and AMD FidelityFX CAS.

See the supplied LICENSE, THIRD-PARTY-NOTICES.md and licences folder
for the original project and third-party licence terms.

TT Isle of Man: Ride on the Edge 3 is developed by KT Racing and
published by Nacon. This mod is unofficial and is not affiliated with
or endorsed by the game's developers or publisher.
