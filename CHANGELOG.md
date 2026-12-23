# Changelog

All notable releases of PVP+. Newest first.

## PVP+ v0.8.24

### Added

- **Fine volume shortcuts** — press `S` to lower volume by 2% and `D` to raise it by 2% (ignored while typing in a field). The settings shortcut list and README are updated to match.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.24-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

## PVP+ v0.8.23

### Changed

- **Timeline division controls refined** — the divide dropdown now behaves like the Position picker in Live Captions, and the parts number sits inline with it again.
- **Parts field spinner is now dark and legible** — the number field uses a dark colour scheme, so the up/down arrows no longer sit on a white background.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.23-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

## PVP+ v0.8.22

### Changed

- **Timeline division dropdown redesigned** to match the app's visual style (same look as the Live Captions language picker).
- **Part length preview** — the Timeline section now shows how long one part is for the current video. A 2 hr video split into 4 parts shows `Each part: 30 min`; it updates as you change the mode or number of parts.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.22-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

## PVP+ v0.8.21

### Fixed

- **Timeline division markers now stay inside the seek bar** — they no longer stick out above or below the progress bar.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.21-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

## PVP+ v0.8.20

### Added

- **Divide timeline** — split the seek bar into equal parts and see a marker at every division. Choose `Half` or `Equal parts` with any number of parts (2–24) from the new Timeline section in settings. Your choice is remembered.
- **Max Lines is now remembered** — the Live Captions max-lines setting is saved and restored on every launch.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.20-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

## PVP+ v0.8.19

### Added

- **`z` / `x` seek shortcuts** — press `z` to skip backward 10 seconds and `x` to skip forward 10 seconds, exactly like the `←` / `→` arrow keys (clamped to the video bounds).

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.19-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

## PVP+ v0.8.18

### Fixed

- **Dropdown menus now render above the subtitle background layer.** The settings panel, playback-speed dropdown, captions menu, open-video menu and playlist menu all stack on top of subtitles (matching the timeline hover preview), so an open menu is never covered by subtitle text or its background box.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.18-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

## PVP+ v0.8.17

### Changed

- **Dropped the video length line** from the speed dropdown estimate. It now reads just two lines: `Ends in 01:36:00` (full prime colour) and `in 1 hr 36 min at 1.7x speed` (faded prime colour).

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.17-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.16...v0.8.17

## PVP+ v0.8.16

### Changed

- **Less repetition in the speed dropdown estimate** — the block is now three short lines instead of two overlapping ones:
  1. `Ends in 01:36:00` — the timestamp it finishes at, in the full prime colour (not dimmed).
  2. `in 1 hr 36 min at 1.7x speed` — the same figure in plain language, in a faded prime colour.
  3. `Video length 02:00:00` — the actual length of the video, in muted grey.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.16-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.15...v0.8.16

## PVP+ v0.8.15

### Fixed

- **Speed now survives the next playlist video** — when a video finished and the next one in the playlist started (or a file was re-opened), playback could drop back to `1x` while the player still showed the selected `1.5x`. The chosen speed is re-applied as soon as the new video's metadata is ready and again when playback starts, so it carries over automatically.

### Changed

- **Finish estimate lives only in the speed dropdown again** — the always-on-screen chip has been removed.
- **Plain-language time** — the estimate now reads `Ends in 1 hr 32 min` in a slightly faded accent colour (`rgba(116,192,252,.78)` — softer than the prime colour but still clearly visible), with the exact timestamp underneath: `exact 01:32:00 · full video 02:00:00 at 2.0x`.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.15-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.14...v0.8.15

## PVP+ v0.8.14

### Changed

- **Plain-language finish time** — the estimate now shows both forms: the exact timestamp (`Ends in 01:32:00`) and the human wording (`1 hr 32 min`), in the speed dropdown as `1 hr 32 min left at 2.0x · full video takes 02:00:00`.
- **The estimate no longer disappears** — it is now a permanent chip pinned above the bottom-right of the player (`Ends in 01:32:00 · 1 hr 32 min`). Closing the speed dropdown, or the control bar auto-hiding, no longer hides it; it stays on screen for the whole playback and updates in real time. It only steps aside while the timeline hover preview is showing or the dropdown itself is open (where the detailed version is shown), and it disappears when no video is loaded or the video has finished.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.14-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.13...v0.8.14

## PVP+ v0.8.13

### Changed

- **More speed presets** — `1.6x`, `1.8x` and `1.9x` were added to the speed presets, so the list is now `0.5x, 1x, 1.5x, 1.6x, 1.7x, 1.8x, 1.9x, 2x` in the timeline speed dropdown (and the matching Settings list).
- **Real-time finish estimate in the speed dropdown** — under the speed slider the dropdown now shows **Ends in** with a live countdown of the real-world time left until the video finishes at the current speed (a 2:00:00 video at `2.0x` ends in `1:00:00`), plus the full length at that speed. It ticks while playing and refreshes whenever the speed changes. This estimate lives only in the timeline speed dropdown — nowhere else.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.13-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.12...v0.8.13

## PVP+ v0.8.12

### Changed

- **Speed is always visible** — the timeline now shows the playback speed chip (e.g. `1.0x`) at all times, including normal speed, instead of only when it differs from 1x.
- **Speed dropdown on the timeline** — clicking the speed chip opens a "more options" popup right above the controls with the same speed presets as the Settings menu plus the speed slider, so speed can be changed without opening Settings. Picking a preset or dragging the slider applies instantly and the active preset stays highlighted; click the chip again or press `Esc` to close it.
- **Timeline knob follows the progress** — the circular handle stays glued to the end of the played fill (the progress), never jumping to the mouse.
- **Hover position line** — hovering the timeline now shows a thin vertical line exactly where the pointer is, while the preview thumbnail still follows the cursor.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.12-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.11...v0.8.12

## PVP+ v0.8.11

### Changed

- The project link in the About popup now uses the Folder Git icon.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.11-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.10...v0.8.11

## PVP+ v0.8.10

### Changed

- **About popup** — the GitHub/profile and project links are now icon buttons (GitHub mark and a PVP project icon) that open in your default browser, and the donation text is clickable: it closes the About popup and opens the donation popup. The donation text uses the accent colour with no underline.
- Removed the old tagline line under the version in the settings header.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.10-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.9...v0.8.10

## PVP+ v0.8.9

### New Features

- **About us** — a clickable text link next to the donate icon in the settings header opens a short About PVP popup: what PVP is, its core principles, how to support the project, and the author's links.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.9-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.8...v0.8.9

## PVP+ v0.8.8

### Changed

- The Eye comfort and Show top bar toggle buttons in Settings → Fullscreen are slightly smaller.
- The Max Lines slider in Live Captions now uses the same accent colour as the Brightness slider.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.8-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.7...v0.8.8

## PVP+ v0.8.7

### Changed

- **Fullscreen settings polish** — Brightness, Eye comfort and Show top bar rows now share the same layout and margins, their labels use the same colour as the Live Captions section's Language label, and the Eye comfort / Show top bar toggle buttons match the size of the Live subtitles toggle.
- **Version display** — the settings header no longer carries a stale hardcoded version placeholder; it always shows the version baked into the running build.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.7-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.6...v0.8.7

## PVP+ v0.8.6

### Changed

- **Playlist no longer auto-opens in the top bar** — after closing and reopening the app, the last playlist folder is still offered in the Open menu's recent list, but the top bar stays clean until you actually pick a playlist (a previous one or a new folder).
- **Fullscreen settings moved above Subtitles**, and now include a **Brightness** slider (20–200%) and an **Eye comfort** toggle (warm, low-blue filter), both applied to the video and remembered across launches. The top-bar-on-hover toggle lives there too.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.6-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Live Captions requires Windows 11 22H2 or later.

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.5...v0.8.6

## PVP+ v0.8.5

### Changed

- **No more Visual C++ Redistributable requirement** — the MSVC C runtime is now linked statically. The import table of the built executable contains no `VCRUNTIME140*.dll` and no UCRT entries, only Windows system DLLs. (Verified from the CI-built binary's imports; clean-VM launch testing is still pending.)
- **Bundled ffmpeg lookup** — the player now checks for `ffmpeg.exe` next to its own executable (or in `ffmpeg\bin\`) before falling back to system installs, so a portable build can carry its own ffmpeg for TS/AVI/WMV and other containers WebView2 can't play.

### Notes

- WebView2 is still used for the UI (built into Windows 11; delivered to Windows 10 by Edge updates).
- Live Captions still requires Windows 11 22H2 or later.
- See `docs/RUNTIME_INDEPENDENCE.md` for the full runtime audit and the libmpv-vs-FFmpeg evaluation.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.5-win-x64.zip` — both in one archive

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.4...v0.8.5

## PVP+ v0.8.4

### New Features

- **Top bar on hover in fullscreen** — in fullscreen the title bar is hidden until you move the cursor to the top edge of the screen, then it slides down; move away and it slides back up. On by default, and you can turn it off in **Settings → Fullscreen**.

### Fixed

- **Settings are remembered again across launches** — the app was served on a random localhost port each run, and browser storage is scoped per origin (port included), so saved playlist, subtitle style, resume positions, speed and volume were written under a different origin every launch. It now uses a stable port (falling back to a random one only if that port is busy).

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.4-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.3...v0.8.4

## PVP+ v0.8.3

### Fixed

- **Readable sort menu** — the *Sort By* options in the playlist header were washed-out gray (the header's label style leaked onto them). Option text now matches the playlist's own text color, and the selected option keeps its accent highlight.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.3-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.2...v0.8.3

## PVP+ v0.8.2

### Fixed

- **Fullscreen button no longer looks selected** — the icon still swaps between enter/exit fullscreen, but the button no longer turns accent-colored while fullscreen is active.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.2-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.1...v0.8.2

## PVP+ v0.8.1

Small polish pass on the menus and style controls.

### Changed

- **Speed presets trimmed in Settings** — the speed buttons now show only `0.5×`, `1×`, `1.5×`, `1.7×` and `2×`. The `[` / `]` shortcuts still step through the full range up to `5×`, exactly as before.
- **Style popup simplified** — only the **Remember this style** checkbox remains; the separate *Remember settings* toggle is gone.
- **Caption popup removed** — the *Caption + subtitle popup* row is gone from the CC menu (and with it the popup itself).
- **Recent playlists separator** moved above *Add video*, so the playlist section and the video selection buttons are clearly separated.
- **Sort menu text** is now white like the other menu entries, with the selected option highlighted in the accent color.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.1-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.8.0...v0.8.1

## PVP+ v0.8.0

Style and resume controls that stay out of your way.

### New Features

- **Remember subtitle & caption styles** — the subtitle style and live-caption style editors now have a **Remember this style** checkbox. Checked (the default) saves every change and restores it on the next launch; unchecked leaves your saved style untouched on disk while you experiment.
- **Recent playlists** — the video/playlist menu lists your last five opened playlist folders right above *Add video*, most recent at the bottom. Click one to reopen it directly (the folder handle is kept in IndexedDB, so no picker dialog unless Windows asks for permission again).
- **Speed up to 5×** — the `]` shortcut now steps playback speed above 2× all the way to 5× (and `[` back down), matching the extended speed slider and preset list.
- **Resume play toast** — videos always start from the beginning, and a compact toast at the top of the screen offers to jump to where you left off. It dismisses after 20 seconds, can be closed early, and hovering keeps it open until the mouse leaves.
- **Hover / drag seek handle** on the progress bar — hover the timeline to see a seek handle, then drag to scrub precisely.
- **Cleaner settings** — the *General* section is gone; *Remember settings* now lives inside the subtitle/caption style popup next to the new style-memory checkbox.

### Downloads

- `personal-video-player.exe` — one portable file, run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.8.0-win-x64.zip` — both in one archive

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Settings, resume positions, playlist state, and recent-folder handles are stored locally on your machine — nothing is uploaded.

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.7.0...v0.8.0

## PVP+ v0.7.0

Seven new features — no more re-arranging your setup every time you open the app.

### New Features

- **Resume playback** — PVP+ remembers where you stopped. The position is saved every 5 seconds, on pause, and when the window closes. Reopen the same video and a **Continue watching?** prompt offers *Resume* or *Start over*. It matches by path, file identity, **or** file name, so opening from the command line, the file picker, drag-and-drop, or the playlist all find the same saved spot. Finishing a video clears its entry.
- **Remember settings** — a new *Remember settings* toggle in Settings → General (on by default) persists playback speed and volume across launches, so you don't have to re-arrange them every time. Turning it off clears the stored values.
- **Remember playlist** — the last playlist (folder, item order, and the currently selected video) is restored on startup, and reopening the same folder re-applies your exact order and selection.
- **Video-only playlists** — the playlist and drag-and-drop now use a strict filter (known video extensions or a `video/*` MIME type), so non-video files are ignored instead of cluttering the list.
- **Green titles for near-complete videos** — a playlist item within its last 2 minutes (or 25% for short videos) turns green to show you're nearly done, and finished videos stay green. The state is remembered across sessions.
- **Caption + subtitle popup** — a floating popup that shows the Windows Live Captions text and your external `.srt` / `.vtt` subtitle together, each in its own labelled row. Toggle it from Settings → General or the CC menu.
- **Playback speed slider up to 4×** — a slider above the preset speed buttons (0.5×–4×, step 0.1) with a live value readout. The `[` and `]` shortcuts now step through the current slider value too.

### Downloads

- `personal-video-player.exe` — one portable file (4,014,592 bytes), run it anywhere
- `PVP-Setup.exe` — optional installer (4,284,416 bytes)
- `PVP-plus-v0.7.0-win-x64.zip` — both in one archive (3,705,352 bytes)

### Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- Settings, resume positions, and playlist state are stored in the app's local storage on your machine — nothing is uploaded.

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.6.2...v0.7.0

## PVP+ v0.6.2

### Fixed
- **No more live-subtitle splash**: turning Live Captions on no longer flashes the caption window. The park watchdog now also arms for windows it adopts (already-running Live Captions), re-asserting the transparent layered state every 5 ms — Live Captions can no longer paint itself back on screen during startup or re-dock.
- Spawning ffmpeg conversions with `CREATE_NO_WINDOW` — no black console window flashes while converting.

### Changed
- Version bump to v0.6.2; site download links updated.

## PVP+ v0.6.1

**Fixes**
- Update downloads now run natively — fixes `Download failed: Failed to fetch` (browser CORS was blocking GitHub release assets; the downloader now uses the system HTTP stack instead of `fetch`)
- Taskbar / Alt-Tab tooltip now shows the app name (`PVP+`, or `PVP | <file>` while playing) instead of the local server URL
- Settings menu: the update icon now sits directly beside the Donate icon instead of stretching across the row
- About row size text corrected to ~3.8 MB

**Installer — new `PVP-Setup.exe` asset**
- Confirmation dialog when setup finishes, Start Menu shortcut, and an Apps-and-features listing (DisplayVersion, EstimatedSize, uninstall entry)
- Registers double-click-for-videos file associations

**Downloads**
- `personal-video-player.exe` — one portable file (3,994,624 bytes), run it anywhere
- `PVP-Setup.exe` — optional installer
- `PVP-plus-v0.6.1-win-x64.zip` — both in one archive

## What's new in v0.6.0

**Plays MPEG-TS / DVR rips.** Open a `.ts`, `.m2ts`, or a transport-stream file that was renamed `.mp4`, and PVP+ now plays it. The WebView2 engine has no MPEG-TS demuxer, so PVP+ remuxes the file to MP4 on the fly with your system `ffmpeg` (stream copy — no re-encode, no quality loss), then plays the result.

- **Auto-detects the container** by reading the file header, not just the extension — a TS stream named `.mp4` is handled correctly.
- **Conversion UI**: a progress toast shows remux percentage; the temp MP4 is cached in `%TEMP%\pvp-remux`, so the same file plays instantly next time.
- **Graceful fallback**: no `ffmpeg` installed? PVP+ tells you exactly how to get it (`winget install ffmpeg`) instead of failing silently.
- **Drag-and-drop still works**: dropped/selected files are uploaded to a local temp copy first, so odd containers convert just like CLI-opened ones.

Fixes:

- Decode/format errors now surface a real message in the titlebar instead of a generic failure.
- Bumped to v0.6.0.

## Install

Download `personal-video-player.exe` (3.8 MB) and run it — no installer. For MPEG-TS support, install ffmpeg (`winget install ffmpeg`).

## Notes

- Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11; a one-time runtime installer link appears on older/stripped systems).
- The remux needs free disk space roughly equal to the source file (temporary, cleaned from `%TEMP%`).

**Full changelog**: https://github.com/DeepanshuK2002/Personal-Video-Player---PVP/compare/v0.5.0...v0.6.0

Highlights:- Live Captions: style editor outline stroke + box shadow controls, language dropdown with hi-IN, ON badge immediately on toggle, whole-line clipping (no sliced text), 60%-width text wrap - CC menu: style palette icons on both rows, Lucide asterisk icon, ON/OFF left of palette - Timeline hover preview (thumbnail + timestamp), renders above live captions and local subtitles - Volume warning auto-clears, custom select chevrons, donate button in titlebar - Captions never auto-start on launch

**Packages**
- `personal-video-player-v0.5.0.zip` - portable package: player + README + LICENSE (recommended)
- `personal-video-player.exe` - the single 3.7 MB binary, if you just want the file

## PVP+ v0.3.0 - Live Captions

### New Features
- **Live Captions (Speech-to-Text)**: Real-time transcription using Windows native Web Speech API
- **CC Button**: Toggle live captions with Lucide closed-caption outline icon
- **Settings Menu**: Click the PVP logo to open settings with gear icon (appears on hover)
- **Live Captions Settings**: Language, Font Size (12-32px), Font Color, Background Color/Opacity, Position (Bottom/Top/Center), Max Lines (1-5)

### Improvements
- Brandmark hover effect: logo changes to settings icon
- Settings menu includes: Playback Speed, Subtitles, Audio Tracks, Live Captions
- Live captions overlay renders directly over video (not separate window)
- Web Speech API uses Windows on-device speech recognition

### Download
Download personal-video-player.exe from the assets below.

### Requirements
- Windows 10/11
- WebView2 Runtime
- Microphone access for live captions (uses video audio via Web Audio API)

## PVP+ v0.2.0 - Settings Menu with Subtitle & Audio Track Selection

### New Features
- **Settings Menu**: Gear icon appears on hover over video controls (right side)
- **Subtitle Selection**: 
  - Automatic detection of internal subtitle tracks (MKV, MP4 with embedded subs)
  - Load external subtitle files (SRT, VTT)
  - Sync management with offset adjustment (-60s to +60s)
  - Apply/Reset sync buttons
- **Audio Track Selection**:
  - Automatic detection of internal audio tracks
  - Load external audio files
  - Switch between multiple audio tracks

### Improvements
- Clean dropdown menus with track info (language, label, default status)
- External tracks clearly marked
- Subtitle sync controls appear when external subtitle is selected

### Download
Download `personal-video-player.exe` from the assets below.

### Requirements
- Windows 10/11
- WebView2 Runtime (usually pre-installed)

### Usage
```bash
personal-video-player.exe "path\to\video.mp4"
```
Or drag and drop a video file onto the window.

Initial release of Personal Video Player (PVP)

A lightweight, modern video player built with Rust using WebView2.

## Features
- Clean, minimal interface with auto-hiding controls
- Drag & drop video files to play
- Full keyboard shortcuts support
- Playback speed control (0.5x - 2x)
- Volume boost up to 200%
- Fullscreen support
- Progress bar with click-to-seek
- File association support
- stdin piping support

## Download
Download `personal-video-player.exe` from the assets below.

## Requirements
- Windows 10/11
- WebView2 Runtime (usually pre-installed)

## Usage
```bash
personal-video-player.exe "path\to\video.mp4"
```
Or drag and drop a video file onto the window.

