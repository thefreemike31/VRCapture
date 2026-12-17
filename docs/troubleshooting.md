# Troubleshooting and recovery

## Armed, but no recording

Choose **Auto (recommended)**, wait for **ARMED**, then launch the game. Auto selects a supported game image and displays the chosen source. If you use a manual override, F.E.A.R. VR uses OpenXR, including through SteamVR; native OpenVR uses the SteamVR compositor source. Auto/OpenXR setup must be completed before the game starts. Desktop launchers are not VR frames. SteamVR Home does not start a take.

Check the status message. OpenXR capture supports D3D11, D3D12, OpenGL and Vulkan with 8-bit SDR RGBA/BGRA images. Native Oculus SDK and HDR/10-bit/float capture are not supported by the OpenXR layer. Game and recorder must use the same GPU. Do not replace game DLLs to fix recorder setup. If upgrading from a build without the required graphics support, restart both the recorder and game so the new layer is loaded.

Beta.6 fixes an architecture-specific compatibility issue: a mod disabling an incompatible 64-bit capture layer could previously disable the 32-bit layer too. Update both `layers` folders, including their JSON manifests, and restart the game. Mod authors can disable them independently with `DISABLE_VRCAPTURE_X86` and `DISABLE_VRCAPTURE_X64`; the old shared `DISABLE_VRCAPTURE` name is no longer used. This addresses the reported disable-switch collision; an individual mod may still have other compatibility issues.

## The wrist recording shortcut or live view does not respond

Check **Settings > Quick Record**. On supported OpenXR Touch controllers, hold both grips, left X and right B for 0.8 seconds. Release all four between holds. For the native SteamVR compositor source, use the wrist panel buttons. The stop beep means capture ended, and the MP4 may still be saving.

If an app is marked **[Minimized]** in the presenter picker, selecting it restores it without activating it. Leave a selected window open behind the game. A hidden window or an app that suspends its rendering can stop providing frames. See [presenter notes and live view](presenter-notes.md).

## Missing Vulkan wrist panel or presenter notes

Update the entire latest ZIP, including both `layers` folders and `input`, then restart the recorder and game. Choose Auto or OpenXR and enable the wrist panel in Settings. Keep your usual runtime. Vulkan needs version 1.1+ and Windows external texture/fence sharing on the same GPU; unsupported devices are reported in the desktop status/layer log.

For presenter notes, enable them and check the selected wrist. The sheet starts hidden in thumb-rest mode: double-tap and release the physical rest beside the Touch face buttons. Lift once after startup or tracking/focus loss. After installing a new layer build, restart the game once to load it. If the runtime/controller does not supply the sensor, uncheck thumb-rest mode and use raise-and-look navigation. See [presenter notes](presenter-notes.md).

## Encoder unavailable or the demo fails

Try H.264, 1080p60, Auto bitrate and current GPU drivers. HEVC/AV1 hardware support varies. Keep the entire extracted package together and use a writable local folder. On Windows N, check that the Media Feature Pack is installed. Keep the generated diagnostics if the bundled demo fails.

## Stutter or uneven recording

Update to beta.5 or newer using the complete ZIP. It includes the earlier recording-clock, shader and encoder-surface fixes, plus less OpenGL image-copy work and desktop preview presentation that runs independently of recording. Recording deadlines continue during window resizing. Close the game and recorder before replacing the files, and keep your settings and recordings.

Note whether the hitch occurs in the headset, the saved MP4, or both, and keep a rough video timestamp. A 60 fps file can still contain repeated source images when fresh game frames arrive late. Neither a repeated image nor a long VR runtime call alone proves which component caused a hitch.

For a useful comparison, play the same short section with the recorder fully closed, then with recording enabled, keeping game and headset settings consistent. Minimize the desktop preview during the recording test. Lower output resolution can reduce recorder work, but does not reduce the game's own rendering resolution or guarantee that all capture work becomes cheaper. Avoid adding live monitoring tools during the comparison.

After exiting normally, preserve the reports beside the MP4 and the OpenXR layer logs under `%LOCALAPPDATA%/VRCapture`. Reports include missed recording output slots, queue drops, encoder pool occupancy and bounded CPU timing history. CPU timings do not measure GPU execution or headset delivery. Check reports for private paths and device names before sharing.

## My voice is there but the game is silent

Beta.11 and later fix a timing bug that could drop game sound even when the correct playback device was selected. It could happen after waiting on a quiet output while armed, including with Virtual Desktop Audio. Update the entire package and keep your usual VR runtime.

1. In Editing mode, select **2 Game** in your player. The first track contains only your microphone. Older three-track files have Game on track 3.
2. In the `.mp4.capture.txt` file beside the video, check **Game audio device**. If the game played through another device, select that device under **Game output** and make a short new take. The recorder stays on one output throughout each take.
3. If the device matches and game sound is still missing, keep the matching `.mp4.capture.txt` and `.mp4.txt` files. Include the version in `BUILD.txt`, the game and whether audio was already playing when you armed. Check for private paths and device names before sharing. The video itself is usually unnecessary.

## Voice missing, quiet or doubled

Select the microphone for your current connection and confirm its armed meter responds when you speak. A Virtual Desktop microphone may still be listed while using Steam Link; its presence does not prove it is carrying your voice. Check routing and listen to a short take. Lower game volume if it masks speech. See [audio and editing](audio-and-editing.md).

If a mic disconnects, VRCapture retries that same input for up to eight seconds. Four short beeps mean recording stopped because the mic stayed unavailable. Let the take finish saving, then reconnect the mic or select another input on the wrist. A muted transmitter can still send silent samples, so check the level when you speak.

## Pause or camera settings seem missing

Pause becomes available after recording starts. **Resume** continues that same take; **Stop** or game exit saves it. The frozen timer while paused is intentional. Update the entire package so the app, helpers and wrist layers all match, then restart the game.

Beta.5 saves smoothing and edge margin in `capture-settings.ini`. Keep that file when updating. Values already lost by an older version cannot be recovered; set them once in the updated app. Full view disables both controls temporarily, and the SteamVR compositor source disables smoothing, while keeping their stored values.

## Missing edges, menus or overlays

Select **Framing: Full view (keep hands visible)** to preserve the complete submitted eye image at 1080p, 1440p, 4K or 2560 x 1080. Bars preserve its proportions where needed. This bypasses smoothing and edge margin, but cannot recover hands or scenery absent from the source image. **Fill** crops the eye image. **Quest 3** and **Native source** always use Full view. **Menus: VR perspective** shows supported game panels spatially. Unsupported layers or modifiers produce diagnostics. Quest/system UI added after PC composition is not captured. SteamVR mirror capture includes overlays to the extent SteamVR exposes them, while OpenXR captures supported game-submitted layers.

## An alarm sounds

Headless mode has no audible alarms. Read the clip result JSON, session status and process exit code instead; see [headless troubleshooting](headless.md#troubleshooting).

Warnings stay silent during recording so VRCapture's tones cannot enter your footage or microphone. Check the desktop or enable the wrist panel in Settings before recording. A long loading screen can trigger the source-stale warning; 15 seconds without game sound triggers the game-audio warning. Warnings and fatal errors are displayed separately. Test/arming tones remain audible before capture; fatal alarms can sound after capture stops. Use **Settings > Test alarm** before arming. **Silence alarm** appears beside a failure and acknowledges the sound. It does not repair the underlying problem. The saved-time counter is more useful than a moving preview for checking progress.

## Saving takes time, or a take was interrupted

Final assembly joins saved video and audio without re-encoding the video. Large takes need time and free disk space. Keep the recorder open while saving and watch its progress. If it reports a failure, preserve all files for that take.

**Do not delete `.video.mp4`, `.video.ts`, `.mix.aac`, `.mic.aac` or `.game.aac` components.** Keep them together. Click **Recover files** and select the `.video.mp4` or `.video.ts` component. Recovery writes a new `.recovered.mp4` and preserves originals. It cannot restore frames never saved, or guarantee survival of disk/power failures.

## Move or remove the recorder

Close VR games, then use **Settings > Disable OpenXR capture** from the old copy before moving/removing it. If its UI cannot open, the included `disable-layer.ps1` can disable that folder's registrations from an administrator PowerShell. It targets this recorder's manifests, not other layers. After moving, check Save folder and arm again.

## Report a problem

Include BUILD.txt version, Windows version, GPU, headset connection, game/mod, source, codec/resolution and steps to reproduce. Attach relevant small `.txt`/`.log` reports if useful, after checking for private paths/device names. OpenXR layer logs are under `%LOCALAPPDATA%/VRCapture`; recording reports are next to the MP4. Never share credentials or recordings you do not intend to publish.

This beta is unsigned. Obtain it from the creator's release page and compare the supplied SHA-256 checksum if needed. Do not disable security software to make it run.
