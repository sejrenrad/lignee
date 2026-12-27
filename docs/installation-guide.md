# Installing Lignée

[Français](guide-installation.md)

This guide explains how to install Lignée on your computer, what you will see the first time, where your trees are kept, how to
send us your feedback and how to uninstall.

Lignée works **without the Internet**: it never connects, sends nothing and asks for no account. Your trees stay on your
computer.

## 1. Download the right file

The files of the latest version are on the [download page](https://github.com/sejrenrad/lignee/releases/latest).

| Your computer | The file to take |
|---|---|
| **Windows** 10 or 11 | [`Lignee-Windows-installation.exe`](https://github.com/sejrenrad/lignee/releases/latest/download/Lignee-Windows-installation.exe) (or [`Lignee-Windows-portable.exe`](https://github.com/sejrenrad/lignee/releases/latest/download/Lignee-Windows-portable.exe) to try it without installing it, from a USB stick for example) |
| **Mac** bought since late 2020 (Apple chip M1, M2, M3…) | [`Lignee-macOS-arm64.dmg`](https://github.com/sejrenrad/lignee/releases/latest/download/Lignee-macOS-arm64.dmg) |
| Older **Mac** (Intel processor) | [`Lignee-macOS-x64.dmg`](https://github.com/sejrenrad/lignee/releases/latest/download/Lignee-macOS-x64.dmg) |
| **Linux** Ubuntu, Debian, Linux Mint | [`Lignee-Linux-amd64.deb`](https://github.com/sejrenrad/lignee/releases/latest/download/Lignee-Linux-amd64.deb) |
| **Linux**, other distributions | [`Lignee-Linux-x86_64.AppImage`](https://github.com/sejrenrad/lignee/releases/latest/download/Lignee-Linux-x86_64.AppImage) |

To know which Mac you have: Apple menu › “About This Mac”. If the “Chip” line says “Apple M…”, take `arm64`; if a “Processor”
line says “Intel”, take `x64`.

## 2. Install

Lignée is **not signed**: we have not bought the certificates that let Windows and the Mac recognise the publisher. Your system
will therefore warn you that it does not know the software. This is expected; here is how to continue.

### Windows

1. Double-click `Lignee-Windows-installation.exe`.
2. A blue window appears: **“Windows protected your PC”** (Microsoft Defender SmartScreen prevented an unrecognised app from
   starting).
3. Click **“More info”** (the link under the text). The window then says “Publisher: Unknown publisher”.
4. Click **“Run anyway”**.
5. The installer opens. Choose **“Only for me”** (no need to be an administrator), keep the suggested folder, then **Install**.
6. Lignée is in the Start menu and on the desktop.

If your browser (Edge, Chrome) blocks the download itself (“This file isn’t commonly downloaded”): in the list of downloads,
click “…” next to the file › **“Keep”**, then “Show more” › **“Keep anyway”**.

If your antivirus puts the file in quarantine, tell us: it wrongly takes it for a dangerous program, because it is not signed.

### Mac

1. Double-click the `.dmg` file. A window opens with the Lignée icon and the Applications folder.
2. **Drag the Lignée icon onto the Applications folder.** Close the window, then eject “Lignée” in the Finder sidebar.
3. Open Lignée from the Applications folder (or Launchpad). The Mac says: **“‘Lignée’ cannot be opened because Apple cannot check
   it for malicious software”** (or “…is from an unidentified developer”). Click **“OK”** or **“Done”** (not “Move to Bin”).
4. Open **System Settings › Privacy & Security**. Scroll down to “Security”: a line says “‘Lignée’ was blocked…”. Click
   **“Open Anyway”**, then confirm with your password (or Touch ID).
5. A last window asks whether you want to open it: **“Open Anyway”**. From then on, Lignée opens normally.

On an older macOS (Ventura 13 or before), it is often enough to **right-click** (or Ctrl + click) Lignée in Applications ›
**“Open”**, then “Open” in the next window.

If the Mac says **“‘Lignée’ is damaged and can’t be opened”**: it is not; this is the quarantine of downloaded files. Open the
Terminal application, paste this line and press Enter:

```
xattr -dr com.apple.quarantine /Applications/Lignee.app
```

then open Lignée again.

The first time you record a memory with the microphone, the Mac asks for permission to use it: it is the only permission Lignée
needs.

### Linux

**Ubuntu, Debian, Linux Mint (.deb)**: double-click `Lignee-Linux-amd64.deb` (it opens in the software centre or the package
installer) › **Install**, or in a terminal:

```
sudo apt install ./Lignee-Linux-amd64.deb
```

Lignée is then in the applications menu (Office), and a double-click on a `.lignee` file opens it.

**AppImage (all distributions)**: make the file executable (right-click › Properties › Permissions › “Allow executing file as
program”, or `chmod +x Lignee-Linux-x86_64.AppImage`), then double-click it. Nothing is installed: the file is the
application. If nothing happens, install `libfuse2` (`sudo apt install libfuse2`, or `libfuse2t64` on Ubuntu 24.04).

## 3. First steps

Lignée opens in French on a computer in French, and in English on the others. To change: **Settings › Appearance › Language**.

The welcome screen offers:

- **“Explore a sample tree”**: the Martin family, made up, to try everything without breaking anything;
- **“Start a new tree”**;
- **“Open or import”**: your tree from another program (Heredis, or a GEDCOM file exported from Geneanet, Ancestry,
  MyHeritage…). Your original file is never changed: Lignée makes a copy of it.

Your version number is in **Settings › About**: please give it in your feedback.

## 4. Where your trees and backups are

- **Your trees**: where you save them (Lignée suggests the Documents folder). A tree is **a single file** ending in `.lignee`,
  which you can copy, move, or put on a USB stick. The photos and documents copied by Lignée are in a folder called
  “*Name of the tree* - médias” next to the file.
- **Automatic backups**: each time it saves, Lignée keeps a copy of the previous versions. You find them in **File ›
  Backups…** (and Settings › Backups, where you can also choose a second folder, a USB stick for example). They are kept in your
  profile:

| System | Lignée’s profile folder |
|---|---|
| Windows | `C:\Users\<you>\AppData\Roaming\Lignée\` (type `%APPDATA%\Lignée` in the Explorer bar) |
| Mac | `~/Library/Application Support/Lignée/` (Finder › Go › Go to Folder…, then paste this path) |
| Linux | `~/.config/Lignée/` |

The `sauvegardes` subfolder holds one folder per tree. The profile also holds the list of recent files and your preferences.

## 5. Send us your feedback

What helps us most:

- what you were trying to do, what you expected, what happened;
- a **screenshot** (Windows: Windows key + Shift + S; Mac: Cmd + Shift + 4; Linux: Print Screen key);
- your system (Windows 11, macOS 15, Ubuntu 24.04…) and the **version of Lignée** (Settings › About);
- what you liked, too!

Write it on the [feedback page](https://github.com/sejrenrad/lignee/issues) (you need a GitHub account). This page is public: never
put your tree there, or a screenshot that shows real people. The sample tree is perfect for showing a problem.

## 6. Update

Lignée does not check by itself whether there is a new version (it never goes on the Internet). Look at the
[download page](https://github.com/sejrenrad/lignee/releases/latest) from time to time, and install the new version **over** the old
one, in the same way: your trees, your backups and your preferences are kept.

## 7. Uninstall

Your trees (the `.lignee` files) are **never** deleted when you uninstall.

- **Windows**: Settings › Apps › Installed apps › Lignée › “…” › **Uninstall**. The portable version is simply deleted (it is a
  single file).
- **Mac**: drag Lignée from the Applications folder to the Bin.
- **Linux**: `sudo apt remove lignee` (or from the software centre); for the AppImage, delete the file.

The profile (backups, recent files, preferences) is **kept**, in case you install Lignée again. To erase it too, delete the profile
folder given in part 4, after checking that you no longer need the backups it holds.
