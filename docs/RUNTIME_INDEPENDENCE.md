# Runtime independence audit

This document records what PVP+ actually depends on at runtime, what was
changed, and what still has to be verified on a clean machine. It does not
claim anything that has not been tested.

## Audit of the shipped v0.8.4 executable

PE import table (inspected with `pefile`):

- `VCRUNTIME140.dll`, `VCRUNTIME140_1.dll` - Microsoft Visual C++ runtime (needs the VC++ Redistributable)
- `api-ms-win-crt-*` - Universal CRT (part of Windows 10/11)
- `KERNEL32`, `USER32`, `GDI32`, `ole32`, `oleaut32`, `combase`, `shell32`, `shlwapi`,
  `dwmapi`, `comctl32`, `imm32`, `WS2_32`, `ADVAPI32`, `bcryptprimitives`, `ntdll` - Windows components

WebView2 is not a DLL import: `wry` links the loader statically and the
runtime is activated over COM at startup. The Edge WebView2 Runtime is
preinstalled on Windows 11 and installed on Windows 10 by Edge updates.

Media: playback is HTML `<video>` inside WebView2 (Chromium's media stack).
For containers it cannot open (TS/AVI/WMV...), `src/main.rs` looks for a
system `ffmpeg.exe` and remuxes to MP4. ffmpeg was an optional external
install, not bundled.

## Changes in this branch

1. `.cargo/config.toml` links the MSVC C runtime statically
   (`-C target-feature=+crt-static`), removing the VC++ Redistributable need.
2. `ffmpeg_path()` now looks next to the player executable first
   (`ffmpeg.exe` or `ffmpeg\bin\ffmpeg.exe`), so a portable build can ship
   its own ffmpeg instead of requiring a system install.

## Playback engine evaluation (libmpv vs FFmpeg)

The current UI is embedded HTML/CSS/JS. Subtitles, subtitle styling, the
caption overlay, the timeline hover preview and every menu are HTML.

- **libmpv** renders into a native video surface. Embedding it would replace
  the HTML `<video>` element, and the HTML subtitle overlay / style editor /
  hover preview would no longer be able to draw over the video. It also
  requires shipping mpv + ffmpeg libraries and a render context (OpenGL).
  This is a large rewrite with a high risk of regressing preserved features.
- **FFmpeg** is already integrated as the container conversion engine. It can
  be bundled as `ffmpeg.exe` next to the player, which extends format support
  while keeping every existing UI feature intact.

Decision: keep the WebView2 UI (feature-preservation priority) and bundle
FFmpeg for media independence. Full WebView2 removal is documented as an
open alternative: it would require a native UI toolkit rewrite of the entire
interface, which conflicts with preserving the existing UI exactly. If a
fully WebView2-free build is required, the recommended path is bundling the
Fixed Version WebView2 Runtime in the installer instead.

## Live Captions requirements

Live Captions keeps its existing Windows UI Automation architecture
(`src/captions/livecaptions.rs`). It drives the Windows Live Captions app and
therefore requires **Windows 11 22H2 or later** with the Live Captions feature
and speech models installed. It does not work on Windows 10 and PVP+ does not
claim otherwise. The `C` shortcut, language selection, model management,
styling, positioning and error handling are unchanged.

## Verification status

- Verified in CI (run 48061327414 on `windows-latest`): the project compiles
  with the static CRT, and the built executable's import table no longer
  contains `VCRUNTIME140.dll`, `VCRUNTIME140_1.dll` or any `api-ms-win-crt-*`
  entry. Remaining imports are Windows system DLLs only (KERNEL32, USER32,
  ole32, oleaut32, combase, shell32, shlwapi, dwmapi, comctl32, imm32, gdi32,
  WS2_32, ADVAPI32, bcryptprimitives, ntdll, api-ms-win-core-synch-l1-2-0).
- NOT yet verified (needs a clean Windows 10/11 x64 VM): launch without the
  VC++ Redistributable, playback of every supported format, bundled ffmpeg
  conversion, Live Captions, installer/updater, and data migration.
