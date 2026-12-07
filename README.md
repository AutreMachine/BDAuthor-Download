# BD Author — official downloads

**BD Author** is a Windows application that creates and burns video Blu-ray discs:
launch menu with one button per video, multiple audio languages, subtitles
(internal tracks, .srt, .sup, .ass), Blu-ray compliance check, and burning to
BD-R/BD-RE (UDF 2.50) — or building a BDMV folder / ISO image to test first.

This repository exists **to distribute installer binaries only**.
The application source code is **not published here**.

## Download

➡️ **[Get the latest installer](https://github.com/AutreMachine/BDAuthor-Download/releases/latest)** — grab `BdAuthor-x.y.z-setup.exe` from the [Releases](https://github.com/AutreMachine/BDAuthor-Download/releases) page.

- Windows 10/11, 64-bit. Per-user install, no administrator rights required.
- **Everything is bundled**: ffmpeg, ffprobe and tsMuxeR are included — no download or configuration needed.
- The installer is **not code-signed**: if Windows SmartScreen appears, click **More info → Run anyway**.
- Each release states the **SHA-256** of its file. Verify after downloading with:
  `Get-FileHash .\BdAuthor-1.0.0-setup.exe`

## Third-party tools

The installer bundles ffmpeg and ffprobe (GPL builds) and tsMuxeR (GPLv3),
redistributed unmodified. Their license notices are installed in the `tools\`
folder of the application.
