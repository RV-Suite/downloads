# FFmpeg for the Ledge Video editor

The Ledge Video editor uses **FFmpeg** to read, cut and export videos. FFmpeg isn't part of Ledge. This folder holds the copy that Ledge downloads, with its licence and its source.

| File | What it is | Size |
|---|---|---|
| [ffmpeg-n8.1-latest-win64-gpl-shared-8.1.zip](ffmpeg-n8.1-latest-win64-gpl-shared-8.1.zip) | FFmpeg 8.1 for Windows 64-bit (ffmpeg.exe, ffprobe.exe and their DLLs) | 89 MB |
| [ffmpeg-source-n8.1.4-54-gc9f829d653.tar.gz](ffmpeg-source-n8.1.4-54-gc9f829d653.tar.gz) | FFmpeg's source code at the exact revision of this build | 16 MB |
| [build-scripts-BtbN-FFmpeg-Builds.tar.gz](build-scripts-BtbN-FFmpeg-Builds.tar.gz) | The scripts this build was made with. They name every library and the version it was built from | 0.1 MB |
| [COPYING.GPLv3.txt](COPYING.GPLv3.txt) | The GNU GPL version 3 | |
| [LICENSE.md](LICENSE.md) | Licence and credits | |
| [ffmpeg.json](ffmpeg.json) | What Ledge reads: file, size, SHA-256 checksum | |

SHA-256 of the zip: `d4c064778505dac957e736b5a167c7e4edf3bb5bd5f7295d3c3e2894ff2f39c6`

## How Ledge gets it (automatic)
1. The first time you open a video, the Video editor asks whether to download FFmpeg (89 MB, once). You can also do it from Settings › Extensions › Video editor › About › Files it uses › **Download**.
2. Ledge downloads the zip from this folder and checks its size and SHA-256. A file that doesn't match is deleted and never used.
3. If this copy is missing or doesn't match, Ledge takes the newest build from the original builder, [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds/releases), and checks it against that release's own checksum list.
4. Only `bin/` (ffmpeg.exe, ffprobe.exe and their DLLs) is kept, in `%APPDATA%\Ledge\extension-data\ledge.video\ffmpeg\bin\`.

## Do it by hand
1. Download the zip above, or any FFmpeg 6 or newer for Windows, for example from https://ffmpeg.org/download.html.
2. Unzip it anywhere.
3. In Ledge, open the Video editor's settings and choose **Use my own FFmpeg…**. Pick the `bin` folder, the one with ffmpeg.exe and ffprobe.exe.

## Where FFmpeg comes from
- FFmpeg: https://ffmpeg.org · source https://github.com/FFmpeg/FFmpeg
- This Windows build: https://github.com/BtbN/FFmpeg-Builds (GPL "win64-gpl-shared" variant)

## For the maintainer: updating this folder
- Replace the zip and the source tarball together (the source must match the build revision; `strings bin/avutil-*.dll | grep ^n8` shows it), then update `ffmpeg.json`, this README and the Video editor's extension.json "files" entry (sha256, size).
- Each file must stay under 100 MB. Git keeps every old copy, so update this folder rarely.
