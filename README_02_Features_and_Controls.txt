TT3 CUSTOM VR — BETA
README 02: FEATURES, CONTROLS AND RIDER TUCK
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
- Quest controller emulation and optional motion-controller steering
  are not enabled in this custom build.
- The physical motorcycle dashboard worked during the developer's
  regression tests.

CUSTOM VR SETTINGS MENU
- Black and red in-headset F8 menu.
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

 F9       - Existing projection-debug toggle; disabled by default.
            Leave disabled unless troubleshooting with the developer.

MENU NAVIGATION
 Up / Down     - Move between menu items.
 Left / Right  - Adjust values.
 Enter         - Select an action, open a page or confirm a setting.
 Esc           - Return to the previous page / close the menu.
 F8            - Open or close the VR menu.

The keys listed above are the custom build's standard controls.
Rider Tuck F5 and F6 are fixed shortcuts; no extra modifier-based or
configurable hotkeys are necessary.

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

QUICK START
-----------
1. Enter a ride in stereo VR.
2. Sit in your comfortable normal riding posture.
3. Use F5 to enable Rider Tuck if it is off.
4. Press F6 to calibrate your neutral position.
5. Lower and raise your head to test the rider's movement.

For precise adjustment, use the three-point calibration below while
stationary in-game.

THREE-POINT RIDER CALIBRATION
-----------------------------
Open F8 -> Rider Tuck Settings.

1. CALIBRATE NEUTRAL
   Sit normally and press Enter on this item.
   This records your neutral headset height.

2. CALIBRATE FULL TUCK
   Lower your head into your natural fully tucked position and press
   Enter on this item. The mod measures your head drop and updates
   the Tuck Distance setting.

3. CALIBRATE FULL UPRIGHT
   Raise your head into a comfortable fully upright riding position
   and press Enter on this item. The mod measures your upward movement
   and updates the Upright Distance setting.

4. Check the live preview, select SAVE SETTINGS and return to riding.

The expected capture range is 3 to 80 cm from neutral. If a
calibration is rejected, check the direction of your movement and
calibrate neutral first. Stay within your own comfortable movement
range rather than forcing a posture.

Neutral height is session-specific because the OpenXR tracking origin
can change. The manually calibrated neutral is retained when toggling
Rider Tuck during the same session. F6 recalibrates neutral at any time
during active riding. Calibrated movement distances and settings can
be saved permanently.

RIDER TUCK ADJUSTABLE SETTINGS
------------------------------

SETTING                 DEFAULT       DESCRIPTION
Rider Tuck              Off           Enables head-controlled posture.
Tuck Distance           20 cm         Head drop for full tuck.
Upright Distance        10 cm         Head rise for full upright.
Deadzone                2 cm          Movement ignored near neutral.
Smoothing               100 ms        Smooths posture transitions.
Overall Sensitivity     1.00          Overall response multiplier.
Tuck Sensitivity        1.00          Response when lowering the head.
Upright Sensitivity     1.00          Response when raising the head.
Maximum Tuck            100%          Limits maximum tuck output.
Maximum Upright         100%          Limits maximum upright output.
Response Curve          1.00          Linear response at 1.00.
Invert Axis             Off           Reverses the axis direction.

These are reset defaults; the supplied INI may contain the developer's
previously saved preferences. Adjust and save your own settings.

HOW TO FINE-TUNE
----------------
- Tuck Distance / Upright Distance: a smaller distance requires less
  physical movement to reach full output.
- Deadzone: increase it if normal small head movements cause unwanted
  changes in the rider's posture.
- Smoothing: higher values slow transitions and reduce jitter.
  A value of zero removes the smoothing filter.
- Overall Sensitivity: adjusts both directions together.
- Tuck / Upright Sensitivity: tune each direction independently.
- Maximum Tuck / Upright: caps the simulated axis range. For example,
  Maximum Tuck at 50% limits the positive tuck command to half of
  the maximum axis magnitude with normal (not inverted) axis direction.
- Response Curve: 1.00 is linear. A higher curve softens the response
  near neutral; a lower curve increases the initial response.
- Invert Axis: reverses the direction of the simulated axis; leave
  off unless the controller/rider direction needs reversing.

The deadzone is constrained to stay below both movement ranges.
Adjustments affect the simulated rider input, not the VR camera's
actual head tracking.

LIVE RIDER TUCK PREVIEW
-----------------------
The bottom of the Rider Tuck submenu shows:
- Head Drop: measured vertical movement relative to neutral, in cm.
  Positive values mean the head has moved down.
- Target: calculated output before smoothing, as a signed percentage.
- Smoothed: predicted output after the smoothing filter.
- Axis: predicted XInput Y value, from -32767 to +32767.
- Movement bar: visual display of upright, neutral and tucked output.

The preview uses the same mapping calculation as actual riding input,
with independent preview smoothing. It remains a prediction; the
custom rider override is paused in the menu. It does not send the
preview value to the game.

Use this panel to test sensitivity, output limits, deadzone, smoothing
and inversion without leaving the menu.

SAVING SETTINGS AND RESETTING
----------------------------
Choose SAVE SETTINGS in the Rider Tuck submenu or the existing
settings save action in the main/advanced menu. Settings are stored
in TT3VR.ini alongside TT3.exe.

Choose RESET TO DEFAULTS in the Rider Tuck submenu to restore its
defaults, disable Rider Tuck and clear the current session calibration.
Save after resetting if you want the restored defaults retained.

To adjust the mode-specific game graphics, change graphics in TT3
while in that mode, close the game normally and switch with the launcher.
The launcher captures the outgoing Config.json profile on switching.

TEST STATUS AND CURRENT LIMITATIONS
-----------------------------------
The completed Rider Tuck and live preview were tested by the developer
on a Meta Quest 3 PC VR setup with a physical motorcycle controller.
Reported regression tests passed for stereo eyes, direct head tracking,
steering, throttle, brakes, physical dashboard, F8 menu, seat adjustments,
cinema/VR switching, calibration, saved settings and live preview.

No additional stuttering or crashes were reported in those test runs.
Performance and compatibility depend on the PC, headset, controller,
OpenXR runtime and game version. Future TT3 updates may change
rendering or input behaviour.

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
