# SmoothStudio

One iPhone app with four video tools, so everything uses a single sideload slot.

## Tabs

- **Home** — dashboard with library and download counts, and quick access to every tool.
- **Play (SmoothPlay)** — VLC-style player with live frame interpolation: AI Quality mode (Apple low-latency frame interpolation plus upscale) and Fast 2x mode (lightweight blended intermediate frame). Subtitles, audio tracks, equaliser, gestures, sleep timer, picture-in-picture, network streams, MKV support and projector/HDMI external-display mode.
- **Convert (SmoothClip)** — convert videos to smooth 60 fps, slow motion, MKV convert/play, resumable chunked conversion and thermal throttling.
- **Download (UltraGrab)** — 4K video downloader for direct links and HLS streams, with audio included, in-app browser detection and background downloads.
- **Edit (MagicCut)** — AI video editor with auto captions, silence cut, background blur, filters, text overlay, music, speed, aspect crop and HEVC export up to 4K.

Downloads are saved under `Documents/Videos/Downloads`, so they appear in the Play library automatically.

## Language

The app language is Indian English (en-IN).

## Limitations

- Protected platforms (Netflix, Prime Video, YouTube and similar DRM streams) cannot be played or downloaded. Only your own files and direct links work.
- MKV playback prepares an MP4 copy in the cache first (stream copy where possible), so the first play of a file takes a little time.
- AI Quality smoothing and background-blur export use a lot of power; the phone will heat up and battery will drain faster. Keep it plugged in for long sessions.
- Caption accuracy varies, especially with mixed Hindi/English speech.

## Build

Source is committed as `SmoothStudio.zip` with a root `codemagic.yaml`. Codemagic unzips, runs XcodeGen and builds an unsigned IPA for sideloading.
