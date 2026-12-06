# Presenter notes in VR

Open **Presenter...** above the desktop preview to write or edit your script, including during a session. Check **Enable presenter notes** to see the current page beside the game preview immediately. The recording wrist and presenter sheet each have a preview. The line below the picture shows which overlays are on. When the VR runtime reports the panel, the line also shows whether it is visible. The haptics plate appears in its selected corner even before a game opens. Its status changes to **live** when supported game output arrives.

## Prepare a long script

Paste or type your script on the left. It wraps into pages using the headset font size. Put `---` on a line by itself to start a new page for a cue or topic. Resize or maximize the editor for more room. Use **Previous**, **Next**, or a page number and **Go** to check a page and scroll the script to its first line. **Save** keeps your current headset page where possible. **Save and cue page** shows the previewed page on the wrist, switching back from a live source if one was selected. Closing the editor saves your edits.

## Read and turn pages

By default, raise the presenter wrist and look toward it. Its default placement is opposite the recording wrist. On supported OpenXR controllers, point the other controller at **Previous** or **Next** and click and release its stick. Head aiming for about 0.35 seconds also turns the page. Navigation stops at the first and last pages.

On supported Touch controllers, you can enable **Double-tap thumb rest to show / hide**. Lift your thumb once after startup or a tracking interruption, then tap and lift twice in quick succession. A single tap or a resting thumb leaves the sheet and page in place. Existing thumb-rest users get this two-tap gesture automatically.

## Live desktop view

To see chat, a reference window, or a whole display on the presenter wrist, select **Live view** on the recording wrist or **Settings → Presenter live view** on the desktop. You can choose a source after the OpenXR session starts and change it during a take. Select **Entire display** to see apps as they open there. Use **Off / show saved notes** to return to your text. Raise the presenter wrist and look toward it to see the live source. For double-tap visibility on supported Touch controllers, enable **Double-tap thumb rest to show / hide** in the desktop live view menu. Saved notes keep their own thumb-rest preference.

A window source can stay at its normal size behind the game or other windows. **[Minimized]** in the picker means selecting the window will restore it in the background. If you minimize it again, live view pauses until you restore it or select it again. Hidden windows can resume if they reappear. Apps that suspend their own rendering can still stop updating. The panel and desktop identify a minimized, hidden, or closed source.

## What appears in the recording

With the **OpenXR source**, presenter notes stay out of the saved video, including supported D3D11, D3D12, OpenGL and Vulkan games. This also applies when SteamVR runs the OpenXR game. The recording wrist panel has its own inclusion setting. The desktop monitor sits beside the picture. F10 and F11 show the recording picture, including any enabled haptics plate.

With the **SteamVR / OpenVR compositor source**, visible notes can appear in the saved mirror image. Independent exclusion is unavailable for that source. Make a short test before recording a presentation.

## Save and update

Text is saved locally in `presenter-notes.txt` beside the recorder; preferences and the current page are in `capture-settings.ini`. Keep both when updating. Neither personal file is included in the release ZIP. Notes support multiple pages, line breaks and up to 131,072 UTF-16 text units. Edit on the desktop; there is no in-headset text editor.

Extract the entire update, including the `input` folder and both `layers` folders. Close the game and recorder before replacing files. If notes are missing, check enablement, the chosen wrist, controller tracking and the desktop status. Try head aiming if thumb input is unavailable. See [troubleshooting](troubleshooting.md) and [recording wrist controls](wrist-panel.md).
