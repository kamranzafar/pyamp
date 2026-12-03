# Third-party software in PyAmp releases

PyAmp is free software under the GNU General Public License, version 3 or (at your
option) any later version; see `LICENSE`. Release builds bundle the components
below, each under its own licence. Where a licence requires it (GPL, LGPL), the
corresponding source is available at the links given. PyAmp's own source, with the
scripts that build and package it, is `pyamp-<version>-source.tar.gz` on each release
at <https://github.com/kamranzafar/pyamp/releases>.

## Audio engine (macOS: `Contents/Frameworks/libmpv/libmpv.dylib`)

PyAmp's own audio-only build: one library with mpv, FFmpeg and their libraries linked
in, built by `packaging/libmpv/build.sh` from the sources pinned in
`packaging/libmpv/sources.lock` (with a one-line change to mpv's build files so its
CoreAudio output builds without Cocoa; see the script). The builds for arm64 and x86_64,
their exact sources, and the files that built them (`libmpv-build-files-<date>.tar.gz`)
are at <https://github.com/kamranzafar/pyamp/releases/tag/libmpv-macos-audio-20261127>.

| Component | Licence | Source |
|---|---|---|
| mpv 0.42.0 (libmpv) | GPL-2.0-or-later | <https://github.com/mpv-player/mpv> |
| FFmpeg 9.1 (built with `--enable-version3`, for Mbed TLS) | LGPL-3.0-or-later | <https://ffmpeg.org/download.html> |
| Mbed TLS 3.6.8 | Apache-2.0 | <https://github.com/Mbed-TLS/mbedtls> |
| libplacebo 7.387.0 | LGPL-2.1-or-later | <https://code.videolan.org/videolan/libplacebo> |
| libass 0.17.5 | ISC | <https://github.com/libass/libass> |
| FreeType 2.15.0 | FreeType License (FTL) | <https://freetype.org> |
| HarfBuzz 15.2.0 | MIT ("Old MIT") | <https://github.com/harfbuzz/harfbuzz> |
| GNU FriBidi 1.0.18 | LGPL-2.1-or-later | <https://github.com/fribidi/fribidi> |

The combination is distributed under the GPL (version 3, because of Mbed TLS's Apache
licence), compatible with PyAmp's GPL-3.0-or-later.

## Audio engine (Windows: `_internal\libmpv\libmpv-2.dll`)

PyAmp's own audio-only build: one DLL with mpv, FFmpeg and their libraries linked in,
cross-compiled by `packaging/libmpv/build.sh` from the sources pinned in
`packaging/libmpv/sources.lock`. The build, its exact sources, and the files that built
it (`libmpv-build-files-<date>.tar.gz`) are at
<https://github.com/kamranzafar/pyamp/releases/tag/libmpv-windows-audio-20261126>.

| Component | Licence | Source |
|---|---|---|
| mpv 0.42.0 (libmpv) | GPL-2.0-or-later | <https://github.com/mpv-player/mpv> |
| FFmpeg 9.1 | LGPL-2.1-or-later | <https://ffmpeg.org/download.html> |
| libplacebo 7.387.0 | LGPL-2.1-or-later | <https://code.videolan.org/videolan/libplacebo> |
| libass 0.17.5 | ISC | <https://github.com/libass/libass> |
| FreeType 2.15.0 | FreeType License (FTL) | <https://freetype.org> |
| HarfBuzz 15.2.0 | MIT ("Old MIT") | <https://github.com/harfbuzz/harfbuzz> |
| GNU FriBidi 1.0.18 | LGPL-2.1-or-later | <https://github.com/fribidi/fribidi> |
| zlib 1.4 | Zlib | <https://zlib.net> |
| GCC runtime (libgcc, libstdc++), mingw-w64 runtime and winpthreads | GPL-3.0-or-later with the GCC Runtime Library Exception; mingw-w64's own (ZPL-2.1, MIT) | <https://gcc.gnu.org>, <https://www.mingw-w64.org> |

The combination is distributed under the GPL, compatible with PyAmp's GPL-3.0-or-later.

## Application runtime

| Component | Licence | Source |
|---|---|---|
| Python | PSF-2.0 | <https://www.python.org> |
| Libraries that come with Python: OpenSSL, SQLite, libffi, mpdecimal, XZ Utils (liblzma), bzip2, zlib, Expat | Apache-2.0, public domain, MIT, BSD-2-Clause, 0BSD, bzip2 licence, Zlib, MIT | <https://docs.python.org/3/license.html> |
| Qt 6 / PySide6 (incl. Qt Multimedia's FFmpeg, LGPL build) | LGPL-3.0 | <https://code.qt.io> |
| python-mpv | GPL-2.0-or-later / LGPL-2.1-or-later | <https://github.com/jaseg/python-mpv> |
| mutagen | GPL-2.0-or-later | <https://github.com/quodlibet/mutagen> |
| NumPy | BSD-3-Clause | <https://numpy.org> |
| platformdirs | MIT | <https://github.com/tox-dev/platformdirs> |
| PyObjC (macOS) | MIT | <https://github.com/ronaldoussoren/pyobjc> |
| keyring (with jaraco.classes, jaraco.context, jaraco.functools, more-itertools) | MIT | <https://github.com/jaraco/keyring> |
| pywin32-ctypes (Windows) | BSD-3-Clause | <https://github.com/enthought/pywin32-ctypes> |
| PyWinRT: winrt-runtime, winrt-Windows.Media and friends (Windows) | MIT | <https://github.com/pywinrt/pywinrt> |

## Sounds

The metronome's counting voice (`pyamp/resources/count/1.wav` to `6.wav`) was spoken by
Piper (GPL-3.0, <https://github.com/OHF-Voice/piper1-gpl>) with its LJSpeech voice
(MIT, <https://huggingface.co/rhasspy/piper-voices>), trained on the LJ Speech dataset,
which is in the public domain (<https://keithito.com/LJ-Speech-Dataset/>). Neither Piper
nor the voice is bundled: only the six recordings, made with
`packaging/make_count_voice.py`.
