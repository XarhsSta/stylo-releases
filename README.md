# Stylo

**Stylo** is a free, lightweight markdown editor for Windows, with betas for Linux and Android. You
write plain `.md` files with a live preview next to them, or in a clean writing view that hides the
markdown symbols. It has a Files column for a folder of notes, links between notes, math, diagrams,
light and dark themes, a short guide to writing markdown, and export to PDF, Word and HTML. No
account, no cloud, no telemetry.

**Website:** <https://xarhssta.github.io/stylo-releases/>

![Stylo: the editor with the preview beside it](docs/images/editor-preview.webp)

## Download

Everything is on the **[latest release](https://github.com/XarhsSta/stylo-releases/releases/latest)**.

### Windows

`Stylo_X.Y.Z_x64-setup.exe`, about 10 MB.

- Windows 10 or 11, 64-bit.
- It installs for your user only, without administrator rights.
- If WebView2 is missing (rare on Windows 10/11), the installer sets it up.

### Linux (beta)

Pick the file for your system:

| File | For | Install |
| --- | --- | --- |
| `Stylo_X.Y.Z_amd64.deb` | Ubuntu, Debian, Linux Mint, Pop!_OS | `sudo apt install ./Stylo_X.Y.Z_amd64.deb` |
| `Stylo-X.Y.Z-1.x86_64.rpm` | Fedora, openSUSE | `sudo dnf install ./Stylo-X.Y.Z-1.x86_64.rpm` |
| `Stylo_X.Y.Z_amd64.AppImage` | any other distribution, without installing | `chmod +x Stylo_X.Y.Z_amd64.AppImage`, then run it |

- 64-bit (x86_64): Ubuntu 22.04, Debian 12, Fedora 37 or newer.
- The AppImage needs FUSE 2; on Ubuntu 24.04 that is `sudo apt install libfuse2t64`.
- Not there yet on Linux: spelling suggestions and page numbers in PDFs.

### Android (beta)

`Stylo_X.Y.Z_arm64.apk`, about 16 MB.

- Android 11 or later, 64-bit (ARM), on a phone or tablet.
- Open the file; Android asks once to allow installs from your browser.
- On its first start Stylo asks for access to all files, to open and save your notes where they are.
- It does not update itself: install a newer `.apk` over the old one. Your notes and settings stay.

### Updates

Once installed on Windows or Linux, Stylo checks this repository for new versions when it starts and
offers to install them, each with the same kind of file you installed. You can turn that off in
Settings → General.

## "Windows protected your PC"

On Windows, the installer is not code-signed: Stylo is a free, non-profit project, and a certificate costs money
every year. So on the first run, Windows SmartScreen shows *"Windows protected your PC"*. Click
**More info**, then **Run anyway**.

To make sure the file is the one published here, compare its SHA-256 with the `.sha256` file on the
same release page (the Linux and Android files have one too: `sha256sum -c
Stylo_X.Y.Z_amd64.deb.sha256`). In PowerShell, in the folder you downloaded both to:

```powershell
Get-FileHash .\Stylo_1.0.0_x64-setup.exe -Algorithm SHA256
Get-Content .\Stylo_1.0.0_x64-setup.exe.sha256
```

The two hashes must be the same (letter case does not matter). Or, in one line that prints `True`:

```powershell
(Get-FileHash .\Stylo_1.0.0_x64-setup.exe).Hash -eq (Get-Content .\Stylo_1.0.0_x64-setup.exe.sha256).Split(' ')[0]
```

## Privacy

Stylo collects nothing. The only request it makes on its own is the update check to GitHub, which
you can turn off. "Report a bug" opens a pre-filled GitHub issue in your browser, for you to read and
send yourself. Your documents stay where you save them; settings, unsaved drafts, version history and
a small local error log stay in `%LOCALAPPDATA%\gr.stylo.app` on Windows,
`~/.local/share/gr.stylo.app` on Linux, and the app's own storage on Android.

## Bugs and ideas

[Open an issue](https://github.com/XarhsSta/stylo-releases/issues/new/choose). The quickest way to
report a bug is **Report a bug** inside Stylo (the bug icon in the title bar), which fills in the version and system details for you.

## Licence

Stylo is **freeware**: free to download, use and share unmodified, but not open source, and not for
sale. See [LICENSE](LICENSE). It is built on open-source software, listed with its licences in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## About this repository

It holds Stylo's releases, its website (`docs/`) and its issues. The source code is private; its
release workflows publish every version here. The permanent **updater** release holds what installed
copies read to update themselves, `windows.json` and `linux.json` (signed with Stylo's update key),
and the current installers under fixed names (`Stylo-Windows-setup.exe`, `Stylo-Linux.deb`,
`Stylo-Linux.rpm`, `Stylo-Linux.AppImage`, `Stylo-Android.apk`), which the website's download buttons
link to.
