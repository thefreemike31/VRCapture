# Wrist controls in VR

Before arming, open **Settings** and choose **Wrist panel: Left** or **Right**. The default is Off. Choose Near wrist, Offset from wrist, or Farther out to avoid a game's own wrist HUD.

Raise that wrist and look toward the front of the panel. **Always show** relaxes the viewing-angle requirement; the controller must still be tracked and the panel in view. The panel shows recording state, elapsed/saved time, the selected microphone's name, and microphone/game meters.

## Use the controls

On OpenXR, raise the panel, point the other controller at a button, and press and release that controller’s thumbstick. The dot switches to controller aim and the header reads **Click stick**. Press and release over the same button. **Stop recording** still asks you to select **Confirm stop** separately.

Head aiming works on both OpenXR and the native SteamVR source. Hold the dot on a button for **0.9 seconds**. Use this method if the game or controller does not expose an aim pose or stick click.

- **Arm:** prepare recording before launching or returning to a supported game.
- **Cancel:** cancel an armed take that has not begun.
- **Pause / Resume:** the left button pauses or continues the current take. Paused video and audio are excluded, and resumed footage stays in the same MP4. Look away after activation before dwelling again.
- **Stop recording:** reveals a separate **Confirm Stop** target; aim at that target and dwell again.
- **MIC row:** opens a compact microphone picker. Use **Previous** / **Next**, then **Use microphone**, or **Back** to leave it unchanged. Available microphones are refreshed when you open the picker. **Off** intentionally stops microphone capture.

You can select the microphone before arming or during a recording. During a take, VRCapture keeps the current microphone until the replacement is delivering audio; a failed switch keeps the previous mic and shows a notice. The game-audio device and recording continue unchanged. A device handoff may have a brief microphone gap. The selected microphone is saved for the next take.

If the selected mic is unavailable, look at **Select microphone** on the wrist panel, choose an available input or **Off**, then hold on **Use microphone**. Speak while the recorder checks the replacement. The panel returns to **Ready** after the choice is confirmed. Use **Arm recording** when you want to start a take.

During a take, **Mic lost** means VRCapture is trying to reopen the same input. Video and game sound continue for up to eight seconds while it retries. If it reconnects, check the level. If the mic stays unavailable, capture stops and four short beeps sound. Let the take finish saving before choosing a replacement. An **Audio clipped** warning means you should lower the affected volume.

The aiming dot now refreshes about 60 times per second while aimed at the panel, while text and meters retain their lighter refresh rate. With VRCapture open and the wrist panel enabled, **Arm recording** also works from inside an already-running supported game; capture begins after preparation completes.

While paused, the panel says **PAUSED**, the elapsed recording timer freezes, and input meters remain live. You can still change microphones or stop. Exiting the game also saves the take while paused. After saving completes, you can re-arm.

During recording, warnings are silent and appear on the desktop and this panel. A silent-game warning says **No game audio for 15 seconds**. A short high beep confirms the start and a short low beep confirms capture has stopped, whether you use gaze, Quick Record, or the desktop. Change **Recording start/stop beeps** in Settings. The stop beep can play while the MP4 is still saving. A visual notice cannot survive a failed headset/runtime connection.

## Quick Record on OpenXR

Under **Settings → Quick Record**, choose a shortcut. New installations start with Quick Record off. An existing enabled thumb-rest recording shortcut moves to the Touch combination.

- **Hold both grips + X + B (Touch)** leaves both stick clicks available for Virtual Desktop. Squeeze both grips and hold left X and right B together for **0.8 seconds**. The mixed face-button pair avoids games that use A + X to pause.
- **Hold both stick clicks** uses the same hold time. A quick click of both sticks does nothing in VRCapture. Virtual Desktop or a game may still respond to the physical clicks.

Release every button in the combination before using it again. The first hold arms a take in the current game. A fresh hold while recording or paused stops and saves it. Quick Record works with the recording panel off. If the recorder reports that it is waiting for controller input, focus the game and check the selected binding. Native SteamVR compositor capture uses the wrist panel controls.

## Choose a desktop source in VR

With OpenXR capture, choose **Live view** on the recording wrist, browse with **Previous** and **Next**, and select **Use source**. Choose a single window or an **Entire display**, then raise the presenter wrist to see it. Open the picker again to refresh the list after opening another app. **Off / show saved notes** ends the live view. The same choices appear under **Settings → Presenter live view** on the desktop, including during a take.

An entire display shows everything visible on that monitor, including notifications. An individual window limits the view to that window. The selected source also appears beside the game preview on the desktop. OpenXR keeps it out of the saved game picture. If you select a minimized window, VRCapture restores it without activating it. A later minimize pauses the live view until you restore or reselect the window. Some apps stop drawing when hidden or covered.

## Keep it out of the video

**OpenXR source:** leave **Include wrist panel in recording** off. The headset receives the panel after the recorder captures game layers. Turn inclusion on to demonstrate VRCapture. Normal crop/framing can still put a wrist outside the recorded image. This capture path also applies to supported OpenXR games running on SteamVR; compatibility must be tested with your setup.

**SteamVR / OpenVR compositor source:** a visible panel is already part of SteamVR's mirror and appears in the recording. Its settings explain this limitation. Turning the wrist panel off removes it from both headset and recording. Independent exclusion for native OpenVR is not part of this beta.

Some SteamVR controller drivers may lack the grip-pose data used for placement. The recorder reports a wrist error and hides the panel in that case; video capture is separate. Describe your controller/runtime when reporting positioning problems.

## Presenter notes

Open **Presenter...** above the desktop preview for the separate notes sheet. It has its own wrist and visibility controls and supports Vulkan alongside the other OpenXR graphics paths. See [presenter setup and recording behavior](presenter-notes.md).
