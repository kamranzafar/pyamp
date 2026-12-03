<p align="center">
  <img src="assets/pyamp-header.svg" alt="PyAmp: a lightweight, Winamp-inspired music player written in Python" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue" alt="License: GPL-3.0-or-later"></a>
  <img src="https://img.shields.io/badge/python-3.13%2B-3776ab?logo=python&amp;logoColor=white" alt="Python 3.13+">
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey" alt="Platforms: macOS, Windows, Linux">
  <img src="https://img.shields.io/badge/UI-PySide6%20%28Qt%206%29-41cd52?logo=qt&amp;logoColor=white" alt="UI: PySide6 (Qt 6)">
</p>

PyAmp is a lightweight, Winamp-inspired music player for your own music files, written
in Python. This is where its releases are published: the apps for macOS and Windows,
and its source to run it as a Python app on any of them, Linux included.

- Plays local files and folders, `.m3u`/`.pls` playlists, internet radio, and music
  from Subsonic and DLNA/UPnP servers, gaplessly, with an equaliser, ReplayGain and a
  visualiser.
- A library with search, smart playlists, smart shuffle and "play similar", found by
  analysing your songs in the background.
- The chords of the song playing, with chord shapes, the scale to solo with, synced
  lyrics and a practice mode (loop, slow down, count in), and a metronome that follows
  the song.
- Karaoke, a waveform seek bar, media keys, and a check for new versions.

## Installing on macOS

Download `PyAmp-<version>-macos-<arch>.dmg` from the
[latest release](../../releases/latest) (`arm64` for Apple Silicon, `x86_64` for
Intel Macs), open it and drag **PyAmp** to Applications. Everything it needs is
bundled.

The app is signed and notarised by Apple, so it opens like any other downloaded app.
If something doesn't work, run
`/Applications/PyAmp.app/Contents/MacOS/PyAmp --self-test` and include the output
in a bug report.

## Installing on Windows

Download one of these from the [latest release](../../releases/latest):

- **`PyAmp-<version>-windows-x86_64-setup.exe`** (recommended): the installer. It
  installs for your user only (no administrator rights), adds PyAmp to the Start menu,
  upgrades an earlier version in place and can be removed from **Settings → Apps**.
- `PyAmp-<version>-windows-x86_64-portable.zip`: the portable version, e.g. for a USB
  stick. **Extract it first** (right-click → **Extract All…**), then run `PyAmp.exe`
  from the extracted folder; it doesn't run from inside the zip. To upgrade, replace
  the whole folder.

64-bit Windows 10 or 11 (on ARM it runs under emulation). Everything it needs is
bundled.

The Windows builds aren't code-signed yet, so SmartScreen will warn the first time
("Windows protected your PC"): click **More info** → **Run anyway**. If something
doesn't work, run `pyamp-console.exe --self-test` from PyAmp's folder (the
installer puts it in `%LOCALAPPDATA%\Programs\PyAmp`) and include the output in a
bug report.

## Running it as a Python app

Each release has its source, `pyamp-<version>-source.tar.gz`. It needs Python 3.13 or
later, and libmpv for the `mpv` audio backend (the default: gapless playback, the
equaliser, streams):

- macOS: `brew install mpv`
- Debian and Ubuntu: `sudo apt install libmpv2`
- Fedora: `sudo dnf install mpv-libs` (from RPM Fusion)
- Windows, or a Mac without Homebrew's mpv (e.g. Intel, where Homebrew builds it from
  source): the libmpv the apps bundle, from the newest
  [`libmpv-*-audio-*` pre-release](../../releases): `libmpv-audio-x86_64-….zip` for
  Windows, `libmpv-audio-macos-<arch>-….tar.gz` for macOS. Unpack it into PyAmp's
  libmpv folder: `%LOCALAPPDATA%\pyamp\pyamp\libmpv\` on Windows,
  `~/Library/Application Support/pyamp/libmpv/` on macOS (or point the
  `PYAMP_LIBMPV` environment variable at it).

Without libmpv, PyAmp plays through Qt Multimedia instead (no gapless playback or
equaliser), and says so. `pyamp --version` shows which libmpv it uses.

With [uv](https://docs.astral.sh/uv/):

```bash
tar xzf pyamp-<version>-source.tar.gz
cd pyamp-<version>
uv sync
uv run pyamp                      # restores your last playlist
uv run pyamp ~/Music/album/       # files, folders or .m3u/.pls playlists
```

Or with pip, in a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate         # Windows: .venv\Scripts\activate
pip install .
pyamp
```

`pyamp --help` lists the options, e.g. `--backend qt` to play through Qt Multimedia,
and `pyamp --self-test` checks that everything it needs works.

## Keys

| Key            | Action                     |
|----------------|----------------------------|
| `Z X C V B`    | Prev / Play / Pause / Stop / Next (classic Winamp) |
| `←` `→`        | Seek -/+ 5 s               |
| `S` / `R`      | Shuffle / cycle repeat (off → all → one) |
| `Shift+S`      | Smart shuffle              |
| `Enter`, double-click | Play selected track |
| `Delete`       | Remove selected tracks     |
| `J`            | Jump to track              |
| `K` / `M`      | Chords / Metronome         |
| `Ctrl+N` / `F2` | New / rename playlist     |
| Click the time | Toggle elapsed / remaining |

Drag and drop files or folders onto the window to add them.

## Updates

A few seconds after it starts, PyAmp asks GitHub for its latest release here. If
there's a newer version, the status bar says so; click it to open the release's page.
PyAmp never updates itself, and the check sends nothing about you or your music. Turn
it off with **Help → Check for Updates Automatically**.

## Reporting a problem

Open an [issue](../../issues) with what happened, your system, PyAmp's version
(**Help → About**) and the output of `--self-test`.

## License

Copyright (C) 2026 Kamran Zafar

PyAmp is free software: you can redistribute it and/or modify it under the terms
of the GNU General Public License as published by the Free Software Foundation,
either version 3 of the License, or (at your option) any later version. See
[LICENSE](LICENSE) for the full text.

[Additional terms](ADDITIONAL-TERMS.md) apply under section 7 of the GPL: modified
versions must be marked as changed and distributed under a different name and
branding, and the PyAmp name may not be used to endorse them.

The apps bundle libmpv, FFmpeg, Qt and other components under their own licences; see
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), which also says where their sources
are.
