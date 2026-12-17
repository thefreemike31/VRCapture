# VRCapture

**PCVR recording, built for creators.** By thefreemike.

Arm on your desktop, put on your headset, and launch your game. VRCapture records supported VR images and your commentary, then saves when you leave the game. No OBS setup required.

![VRCapture desktop interface](images/recorder.jpg)

**0.1.0-beta.12 · Windows x64 · Closed source**

**New in beta.12** · Choose **VR** or **Desktop** at the top of the recorder. VR stays selected at launch. For a [desktop tutorial](docs/quick-start.md#record-a-desktop-tutorial), pick a window or display and click **Record desktop**. Your VR video settings stay separate.

**Editing now saves two audio tracks.** Track 1 is Microphone and track 2 is Game (PC audio in Desktop mode). Choose **Mixed** for one track with both inputs. Existing recordings stay unchanged.

If a microphone briefly disconnects, VRCapture tries the same input for up to eight seconds while video and game sound continue. The desktop and wrist show reconnect and clipping warnings. The [audio guide](docs/audio-and-editing.md) explains how to find a gap in a take and what four short beeps mean.

[Download beta.12](https://github.com/thefreemike31/VRCapture/releases/tag/v0.1.0-beta.12) · [Start here](docs/quick-start.md) · [Audio & editing](docs/audio-and-editing.md) · [Wrist controls](docs/wrist-panel.md) · [Troubleshooting](docs/troubleshooting.md)

## What you can do

- Record at 1080p, 1440p, 4K or 2560×1080 ultrawide, targeting 60 fps, with H.264, HEVC or AV1 hardware encoding where supported by your GPU.
- Choose **Full view (keep hands visible)** to retain the complete submitted eye image with bars where needed, or **Fill** for a widescreen crop. Quest 3 and Native source always use Full view.
- Capture 32-bit and 64-bit OpenXR games using D3D11/D3D12/OpenGL/Vulkan, or use the SteamVR compositor source.
- Adjust microphone and game volume independently. Choose one mixed track or two separate tracks for editing.
- Pause and resume from the desktop or wrist panel, keeping one video file with paused picture and sound excluded.
- Open a resizable borderless preview with **Windowed / F10**, or use **Fullscreen / F11**. Drag the picture to move, drag edges to resize, and use **Escape** to return. Preview sizing leaves the recording unchanged.
- Let an agent record OpenXR clips without a window or audible cues. Keep one recorder process running between clips and switch the next take between half-native, native or preset resolutions.
- See the selected microphone on a wrist panel and change it before or during recording. Use head aiming or supported OpenXR controller pointing to operate the controls.
- Read multi-page talking points on another wrist, with a live desktop preview, direct page cueing and optional Touch double-tap visibility. OpenXR notes stay out of your recording.
- See desktop/wrist warnings during recording, hear setup and post-capture failure alarms, and recover saved components after an interruption.

## Your first VR take

The bundled demo uses generated sound. For a quick check of your own setup, record a short take with speech and game sound, then play the saved MP4. In Editing mode, check **1 Microphone** and **2 Game** separately.

To update, close your game and VRCapture, then extract the complete ZIP over your existing installation. Keep your `capture-settings.ini`, `presenter-notes.txt` and recordings; the ZIP contains none of them. If you move to a new folder, follow the relocation steps in the [quick-start guide](docs/quick-start.md).

1. Download the release ZIP and **extract everything** to a permanent, writable folder.
2. Close other copies of VRCapture and run **Test recording.cmd**. Play its generated demo to check encoding and saving.
3. Connect your headset, open **VRCapture.exe**, choose **Auto (recommended)** for VR source, and select your microphone. Start with **H.264 / 1080p60 / Auto bitrate**.
4. Click **Arm recording**, wait for **ARMED**, then launch your game. The first OpenXR setup may request Windows administrator approval.
5. Make a short take with speech, gameplay and a menu. Exit the game, let saving finish, and check the MP4 before a longer session.

Auto prefers the OpenXR capture path for supported games such as F.E.A.R. VR, including when SteamVR is their runtime. It uses the SteamVR compositor when that is the available capture source. Manual source choices remain available. See the [source guide](docs/quick-start.md#choose-your-capture-source) for detection and overlay limits.

## Compatibility and beta limits

Requires Windows 10/11 x64, Windows Media Foundation and a compatible hardware encoder. VR capture requires a working PCVR setup. Desktop capture uses Windows Graphics Capture and works without a headset. Windows N editions may need the Media Feature Pack. The recorder and game must use the same GPU. No separate OBS, FFmpeg or C++ runtime installation is needed. The optional `headless-client.py` helper needs Python 3; agents can also use the file-command interface without Python.

Headless mode currently captures OpenXR only. It does not provide SteamVR/OpenVR compositor capture, pause/resume, wrist controls or presenter notes. It needs a normal Windows user session; Windows service/session-0 operation is not validated. Audio defaults to Off and must be selected explicitly. Headless mode does not register capture layers or switch your runtime.

OpenXR capture supports D3D11, D3D12, OpenGL and Vulkan, including wrist controls and presenter notes. It captures 8-bit SDR RGBA/BGRA game images; HDR/10-bit/float capture and native Oculus SDK capture are not implemented. OpenGL needs compatible `WGL_NV_DX_interop2` support. Vulkan needs Vulkan 1.1+ with Windows external texture/fence sharing on the same GPU. SteamVR capture uses its compositor mirror and has different framing/overlay limits. Standalone Quest games and Quest/Virtual Desktop system UI are outside this PC capture path.

Hardware, games and runtimes vary. Recovery can preserve media already saved. It cannot reconstruct unsaved footage or missing sound. Check desktop and wrist warnings promptly. Alerts stay silent while recording to keep them out of your audio. The app is currently unsigned.

## Downloads, feedback and source

This repository hosts **release downloads, user guides and issue reports**. VRCapture's application source is not published. You can use the beta to make personal or monetized videos; see [the license](LICENSE.txt).

For a problem, include your version, GPU, headset connection, game, capture source, settings and a short reproduction. Review diagnostic text before attaching it: it can contain local paths and audio-device names. Do not upload full recordings unless you intend to share them.

VRCapture bundles a separate [FFmpeg](https://ffmpeg.org/) helper under LGPL 2.1 or later. Its corresponding source and build instructions are included in each [release ZIP](https://github.com/thefreemike31/VRCapture/releases), under `tools/source`. OpenVR, OpenXR and Vulkan notices are also included. These components retain their own licenses; see [third-party notices](THIRD-PARTY-NOTICES.txt).
