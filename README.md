# Taplight

**Can a regular laptop respond to a tap on its screen?** Taplight uses a camera to estimate where you tapped and a microphone to estimate when. Try it on six large tiles, compare two camera setups, and optionally turn taps into single left clicks in a desktop window.

Taplight is an experimental prototype built with ChatGPT. It cannot detect physical contact directly. A glance in the wrong direction or a sharp sound can produce an unintended click. Start in the practice pad and use only gentle fingertip taps.

## Downloads

> [!WARNING]
> **Antivirus alerts have been reported for both desktop downloads.** Windows security software flagged `Taplight-Windows.zip` and `Taplight-Mac.zip` as a Trojan. The cause is still unknown. If your security software blocks a file, leave it quarantined. Do not disable protection, add an exclusion or run the flagged file.

### Browser version for testing and calibration

**[Download Taplight.zip](./Taplight.zip?raw=true)** · Windows and macOS

Extract the ZIP and open its only file, `Taplight.html`, in Google Chrome or Microsoft Edge. Allow camera and microphone access when prompted. You can try both tracking modes, calibrate with nine targets, check your accuracy and use the six-tile practice pad.

**Taps work only inside the demo.** This version has no native desktop helper or launcher, requires no Python installation and cannot click in other apps. Antivirus software may still flag the ZIP or HTML file. If it does, leave the file blocked.

### Desktop versions for native mouse clicks

These experimental packages include a helper that can send clicks to other applications. **We recommend waiting for the reported detections to be resolved before using either desktop package.**

| Platform | ZIP | Desktop launcher | Requirements |
| --- | --- | --- | --- |
| Windows 10 or 11, x64 | [Download for Windows](./Taplight-Windows.zip?raw=true) | `Start Taplight.cmd` | Python runtime included |
| macOS, Intel or Apple silicon | [Download for Mac](./Taplight-Mac.zip?raw=true) | `Start Taplight.command` | Python 3.9+ and Accessibility permission for desktop clicks |

## Choose your camera

| Mode | What the camera sees | How to set it up |
| --- | --- | --- |
| **Laptop only** | Your eyes and head | Sit comfortably, keep your face well lit, look at each target, pause briefly, then tap. Looking at a different tile can select that tile instead. |
| **Phone or USB webcam** | Your index fingertip | Connect the camera so it appears as a webcam on your computer. Mount it over one shoulder with all four screen corners and your pointing hand visible. Keep the lid and camera still. |

Use the laptop microphone in both modes. The phone option requires an existing webcam connection. Taplight does not pair with a phone itself.

## Try your first taps

1. Choose a mode, select **Connect camera & mic** and allow the browser to use both devices. Check the device names.
2. Look for green circles around your eyes or a ring on your fingertip. Try a light tap. If **Tap heard** never appears, raise sensitivity. Never hit the screen harder.
3. Choose **Calibrate**. Wait for each of the nine targets to turn bright green before tapping it. Use **Backspace** to undo a sample within the current stage or **Esc** to cancel.
4. Tap six new targets. The blue dot marks the estimated position. The score counts correct tiles. Median error measures the distance from the intended targets in browser pixels. Only accepted taps are scored.
5. Choose **Open tap pad**. Tap **2 → 6 → 2**. Only tile 6 should remain lit.
6. Press **Esc**, then **Stop & switch** to test the other setup. The page keeps the previous score until you reload.

Even a perfect tile score can hide an error large enough to miss a small icon. Recalibrate after moving the camera, changing the lid angle or shifting your posture.

## Enable desktop clicks

Desktop control is optional and starts off. Use a blank drawing canvas for your first test. Keep sensitive apps and unsaved work out of the test window. Taplight sends one left click per accepted tap. It does not implement dragging, scrolling, multitouch or pinch gestures.

### Windows

Extract the entire ZIP. Keep the `runtime` folder beside the other files. Double-click `Start Taplight.cmd` and leave the console open. No separate Python installation is required.

### macOS

1. For desktop mode, install [Python 3 for macOS](https://www.python.org/downloads/macos/) if needed. No pip packages are required.
2. Review the launcher and helper before running them. Double-click `Start Taplight.command` in the extracted folder. The launcher is unsigned. If your Mac blocks it, leave it blocked.
3. To enable clicks, open **System Settings → Privacy & Security → Accessibility**. Add or enable the terminal app running the helper, usually Terminal. Quit and reopen Terminal and relaunch Taplight. This permission is broad and can be removed after testing. See [Apple’s Accessibility permission guide](https://support.apple.com/guide/mac-help/mh43185/mac).
4. If your function keys control media playback, use **Fn + F8**. If macOS requests Input Monitoring for the shortcut, review [Apple’s Input Monitoring guide](https://support.apple.com/guide/mac-help/mchl4cedafb6/mac) before deciding whether to allow it.

### Start and stop a session

1. Keep the helper open. If the launcher opens another browser, copy the private local address from the console into Chrome or Edge and close the first tab.
2. On your primary display, calibrate in full screen and complete the six-target test. The desktop option requires background camera support and at least four correct tiles. The threshold is only a basic check.
3. Select **Prepare Windows clicks** or **Prepare Mac clicks**. Keep the tab open, switch to your test window, press **F8**, then wait one second.
4. Tap slowly, leaving about a second between taps. The helper checks the active window and rejects points it cannot match to that window.
5. Press **Esc** or **F8** to stop. Changing windows or reaching 30 seconds also ends the session. Preparation lasts up to ten minutes. Select **Disable** in Taplight to cancel preparation.

Close the console or press **Ctrl+C** in it to shut down the helper. Click **Stop & switch** or close the browser tab to stop media capture.

## Troubleshooting

| Symptom | What to try |
| --- | --- |
| Preview is blank | Check browser and system camera permissions. Close other programs using the camera. |
| Taps are missed or triggered by speech | Select the laptop mic, mute speakers and adjust sensitivity in a quiet room. Some microphones filter out tapping sounds. |
| The finger marker lags | Adjust **Camera delay** before recalibrating. Wireless cameras may need a larger delay. |
| No desktop option | This is expected in the standalone browser version. Desktop clicks require the native helper. |
| F8 starts a session but clicks are ignored | Wait a second, release modifier keys, stop moving the mouse and try a normal window with large controls. Some Mac apps do not expose enough window information for the safety check. |

## How it works and privacy

The HTML file bundles Google MediaPipe models and the tracking code. Laptop mode fits gaze and head position to your calibration points. External mode maps fingertip coordinates onto the display. A Web Audio processor looks for short sounds resembling the calibration taps.

Taplight processes camera frames and audio on your computer and does not save recordings. The optional Python helper listens only on the local loopback address. It receives session commands and estimated click coordinates, checks shortcut and input state, and uses native mouse APIs. Keep its temporary local URL private. A phone webcam service may handle its own connection separately.

## Project status

The browser workflow and helper safeguards have been tested with simulated inputs. Native desktop clicks and physical tracking accuracy still need verification on real Windows and Mac hardware. The tutorial’s simulated scores are examples, not accuracy guarantees.

Each desktop ZIP includes the HTML app, helper source, launcher, tests and third-party notices. MediaPipe credits are in `ThirdParty.txt`. The Windows runtime includes its own license.
