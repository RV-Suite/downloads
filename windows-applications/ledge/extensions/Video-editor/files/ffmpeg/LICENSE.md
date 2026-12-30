# Licence and credits

**FFmpeg** is free software by the FFmpeg developers (https://ffmpeg.org). This build, revision `n8.1.4-54-gc9f829d653` made by BtbN/FFmpeg-Builds, includes GPL libraries such as x264 and x265. So the whole build is under the **GNU General Public License, version 3 or later**. The full text is in [COPYING.GPLv3.txt](COPYING.GPLv3.txt).

## Source
- FFmpeg at the exact revision: [ffmpeg-source-n8.1.4-54-gc9f829d653.tar.gz](ffmpeg-source-n8.1.4-54-gc9f829d653.tar.gz), also at https://github.com/FFmpeg/FFmpeg/commit/c9f829d653.
- How it was built, and the version of every library: [build-scripts-BtbN-FFmpeg-Builds.tar.gz](build-scripts-BtbN-FFmpeg-Builds.tar.gz), also at https://github.com/BtbN/FFmpeg-Builds. Each library's script there names its source repository and revision.
- Libraries built in, each under its own licence:
 libaom libaribb24 libaribcaption libass libbluray libdav1d libdavs2 libdvdnav libdvdread libfreetype libfribidi libgme libharfbuzz libjxl libkvazaar liblcevc libmp3lame liboapv libopencore libopenh264 libopenjpeg libopenmpt libopus libplacebo librav1e librist librsvg librubberband libshaderc libsnappy libsoxr libsrt libssh libsvtav1 libtheora libtwolame libuavs3d libvidstab libvmaf libvorbis libvpl libvpx libvvenc libwebp libx264 libx265 libxavs2 libxml2 libxvid libzimg libzmq


## How Ledge uses it
FFmpeg is a separate program. Ledge starts ffmpeg.exe and ffprobe.exe as their own processes and doesn't link to them. FFmpeg's licence doesn't change Ledge's, and Ledge's doesn't change FFmpeg's. Ledge doesn't modify FFmpeg.

FFmpeg is a trademark of Fabrice Bellard, originator of the FFmpeg project.
