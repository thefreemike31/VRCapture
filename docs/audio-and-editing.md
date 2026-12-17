# Microphone, game audio and editing

## Pick the right devices

Connect your headset before selecting audio. Click **Refresh devices** if a device is missing. Choose your usual narration mic, including a separate USB or wireless mic. If you want the headset mic through Virtual Desktop, enable microphone passthrough and choose **Microphone (Virtual Desktop Audio)**. The microphone and game output can be different devices.

**Automatic game output** prefers the game’s active playback session when a take starts. If the game has no identifiable playback session yet, it uses the Windows default. It does not follow a device switch halfway through a take. It captures everything playing through that output, including other applications. To change the route, finish the take, select a device, then arm again.

Beta.11 and later fix a timing issue that could discard game sound when playback resumed after a quiet wait. It affects how VRCapture places incoming sound on the recording timeline. You can keep using Automatic or select the playback device directly.

The armed meters show incoming sound. When recording starts, VRCapture opens a fresh stream for a USB mic and keeps healthy virtual inputs open. The high start beep plays before audio enters the take. The low stop beep plays after both recorded inputs close. Use **Settings > Recording start/stop beeps** to switch off these two confirmations.

## Warnings during a take

- **No game audio for 15 seconds.** A quiet menu can trigger this warning. If it persists during gameplay, check the saved game sound and the output named in the [capture report](troubleshooting.md#my-voice-is-there-but-the-game-is-silent).
- **Mic lost.** VRCapture retries the same input for up to eight seconds. Video and game sound continue during that time. Check the mic level when it reconnects. If it stays unavailable, recording stops and four short beeps sound after capture ends. Wait for saving to finish. The reports beside the MP4 give approximate interruption times. Missing words cannot be restored.
- **Audio clipped.** Lower the affected slider. If only Mix clips, try lowering the louder input. The `.mp4.txt` report identifies the first clipped block on each affected output and the longest quiet stretch on each input. Times are in milliseconds from the beginning of the saved video. Muted inputs and deliberate silence also count as quiet.

The wrist panel shows the selected microphone by name. Look and hold on its **MIC** row to choose another mic before or during a take. During recording, the old mic stays active until the new one is ready; an unavailable replacement leaves the old mic selected. Game audio is unchanged. A brief microphone gap is possible at the device handoff; recording timing and track layout stay continuous.

## Balance voice and gameplay

The microphone and game sliders independently scale the recorded audio. Start at mic 100% and game 65%, speak at your usual volume, and listen to a short recorded take. Lower the game further if it masks narration. Meters work while armed and recording.

Increasing a quiet microphone also raises its noise. Lowering the recorder slider cannot repair distortion already present at the microphone input. If input is distorted, adjust the headset/input level first. A 120% microphone setting is only a modest boost; it cannot overcome an overwhelmingly loud game mix.

## Separate tracks for DaVinci Resolve

Choose **Editing** before recording to save two stereo AAC streams in one MP4.

| Audio stream | Contents |
| --- | --- |
| 1 — Microphone | Voice only, selected by default in most players |
| 2 — Game | Game sound or the selected PC playback device in Desktop mode |

In Resolve, use **Clip Attributes > Audio** if you need to expose both streams separately. An input set to Off retains a silent stream so track order stays consistent. Older three-track recordings have Mix first, Microphone second and Game third.

Choose **Mixed** for one track with both inputs together. You can adjust the volume sliders during a take.

**Pause / Resume** removes the paused interval from video and all audio tracks together. Resume continues the same file with aligned tracks; it does not insert silence or frozen video for the break. Input meters remain live while paused, but that interval is excluded from the saved recording. Stop or game exit finalizes the take, even while paused.
