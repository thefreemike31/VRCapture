# Microphone, game audio and editing

## Pick the right devices

Connect your headset before selecting audio. Click **Refresh devices** if a device is missing. With Virtual Desktop, enable microphone passthrough and select **Microphone (Virtual Desktop Audio)**. With Steam Link or Link, select the microphone supplied by that connection, or your usual narration microphone.

**Automatic game output** prefers the game’s active playback session when a take starts. If the game has no identifiable playback session yet, it uses the Windows default. It does not follow a device switch halfway through a take. It captures everything playing through that output, including other applications. To change the route, finish the take, select a device, then arm again.

VRCapture's own alerts are silent during recording. Armed meters use the selected microphone and playback output. When recording begins, healthy endpoints stay open and VRCapture saves audio from the start of the take. If the game uses a different output, VRCapture opens that output and keeps the microphone running. The high start beep plays before audio enters the take. The low stop beep plays after both recorded audio inputs have closed. Use **Settings > Recording start/stop beeps** to switch off these two confirmations. Missing game sound is shown on the desktop and optional wrist panel; it does not play a tone into your recording or reset the silence timer. Real game sound clears that warning normally.

The wrist panel shows the selected microphone by name. Look and hold on its **MIC** row to choose another mic before or during a take. During recording, the old mic stays active until the new one is ready; an unavailable replacement leaves the old mic selected. Game audio is unchanged. A brief microphone gap is possible at the device handoff; recording timing and track layout stay continuous.

## Balance voice and gameplay

The microphone and game sliders independently scale the recorded audio. Start at mic 100% and game 65%, speak at your usual volume, and listen to a short recorded take. Lower the game further if it masks narration. Meters work while armed and recording.

Increasing a quiet microphone also raises its noise. Lowering the recorder slider cannot repair distortion already present at the microphone input. If input is distorted, adjust the headset/input level first. A 120% microphone setting is only a modest boost; it cannot overcome an overwhelmingly loud game mix.

## Separate tracks for DaVinci Resolve

Choose **Editing: Mix + Microphone + Game** before arming. The MP4 contains:

| Audio stream | Contents |
| --- | --- |
| 1 — Mix | Microphone and game together, for normal playback |
| 2 — Microphone | Narration alone, with the microphone slider applied |
| 3 — Game | Game output alone, with the game slider applied |

Import the MP4 into Resolve. Depending on its import settings, you may need **Clip Attributes > Audio** to expose the embedded streams as separate tracks. **Mute the Mix track when using Microphone and Game**, or the audio will be doubled. These are separate streams inside one MP4, not three finished audio files next to it.

For one combined playback track, choose **Mixed (game + microphone)** instead. Track mode is selected before arming; the volume sliders can be adjusted during recording.

**Pause / Resume** removes the paused interval from video and all audio tracks together. Resume continues the same file with aligned tracks; it does not insert silence or frozen video for the break. Input meters remain live while paused, but that interval is excluded from the saved recording. Stop or game exit finalizes the take, even while paused.
