# CopyHare

**Fast copy and paste for Windows, Android devices, and drives.** Free, no ads, no account. **Only for Windows** (64-bit): the program runs on your PC, and nothing is installed on the Android device.

Press Ctrl+C and Ctrl+V as always. CopyHare does the copying, shows what is really happening, and goes on by itself after a pulled cable.

**[Download CopyHare for Windows](https://github.com/HussainALAradi5/copyhare/releases/latest)** (about 5 MB)

![The small copy window](pictures/copySmall-light.png)

![Two copies at once](pictures/copyLanes-dark.png)

![The start page](pictures/home-light.png)

## Why CopyHare

**1. Big folders reach your Android device in minutes, not hours.**
Windows sends files to a phone or handheld one by one and waits for an answer after each. With many small files that takes forever. CopyHare sends them as a few continuous streams.

| The same folder: 183,018 files, 50.5 GB, USB 2.0 cable | Time |
| --- | --- |
| Windows, its own estimate while copying | about 16 hours |
| CopyHare, measured | 25.5 minutes |

Measured on one PC with one device, an AYN Thor. Your times depend on your cable, your device, and your files.

**2. Many files reach your USB stick sooner.** CopyHare writes in the order and in the pieces a stick likes best.

| To the same USB 3 stick | Windows | CopyHare |
| --- | --- | --- |
| 436 files, small and big, 170 MB | 22.0 s | 16.4 s |
| 8 files of 20 MB | 22.9 s | 13.4 s |
| One file of 400 MB | about the same | about the same |

The middle of several rounds, taking turns, with one stick. Sticks differ a lot, and the same stick gets slower after much writing.

**3. A pulled cable or stick is not the end.** CopyHare waits, and goes on where it stopped when the device is back. If the PC restarts, press Resume: only what is missing is sent.

**4. Nothing new to learn.** Ctrl+C, Ctrl+X, Ctrl+V, and right-click Paste work as before. One switch gives you the Windows copy window back.

**5. Free at home and at work.** No paid version, no locked features.

**6. Private.** CopyHare sends nothing about you or your files to anybody.

## Compared with other copy programs

What each maker says on its own pages, as of December 2026. "Not mentioned" means we did not find it there.

| | CopyHare | TeraCopy | FastCopy | Ultracopier |
| --- | --- | --- | --- | --- |
| Made for Android devices over USB | **Yes** | Not mentioned | Not mentioned | Has an Android version; USB not mentioned |
| Takes over copy and paste in Explorer | Yes, between folders and drives of the PC, and with Android devices | Yes | Optional, off at first | Replaces the copy window |
| Goes on when a drive or device is back | Yes | Yes | Not mentioned | Not mentioned |
| Can go on after a restart of the PC | **Yes**, with Resume | Not mentioned | Continues some interrupted copies in the paid version; a restart is not mentioned | Not mentioned |
| Several copies at the same time | Yes, with priority | One after another | One after another on the same drive; at the same time if you choose | Not mentioned |
| Speed limit | Yes | Not mentioned | Yes | Paid version |
| Compares the content of the files | Yes, optional | Yes, many methods | Yes, many methods | Paid version |
| Free at work | **Yes** | No | No | Not mentioned |
| Paid version | None | 49.95 USD | 48 USD, or 9.99 USD a year | $15 |

**When another program fits better:**
- You only copy between drives and need many checksum methods or checksum files: TeraCopy or FastCopy.
- You use an older Windows than 10: FastCopy or Ultracopier.
- You use a Mac or Linux: Ultracopier; TeraCopy also has a Mac version.
- Between two drives we have only compared our speed with Windows, not with theirs, so we do not claim to be faster than them.

## Features

**Copying**
- From the PC to Android, from Android to the PC or straight to a USB stick, and between folders and drives
- Copy and move; a move deletes an original only after its copy was checked
- Pause and Resume, also after a restart of the PC; goes on by itself after a pulled cable
- Several copies at once, also to different devices: share the speed equally, let one go first, or set a limit
- Copying again sends only what is missing or changed
- Every file is checked at the end; comparing the full content is optional

**Seeing what happens**
- A small copy window with the speed, the time left, and where from and where to
- A time left that learns from your earlier copies, and says so while it cannot know yet
- You choose whether copies show in the small window, the main window, or both
- A turtle when it is slow, a rabbit when it is fast, and a drawing of your device
- Tells you when a USB 2.0 cable or port is the limit
- A speed graph, a report for each copy, and a history

**Managing**
- Browse your Android device, make folders, rename, delete, and see the free space
- "Send with CopyHare" and "Move with CopyHare" in the right-click menu
- A command line tool for scripts

**Comfort**
- Light and dark, larger text, a moving or a still background
- Can be used with the keyboard alone, and is made for screen readers
- Looks for updates once a day and tells you. If you like, it also installs them by itself, but only while it waits in the tray and no copy is running or paused; this is off at first

## What you need

| | |
| --- | --- |
| Windows | Windows 11, 64-bit (x64). Built to run on Windows 10 (1809 or newer) too, but not tested there |
| Download | About 5 MB |
| Space on the PC | About 35 MB, with the Android tools |
| Memory | About 170 MB while it waits in the tray; more during a big copy |
| Rights | No administrator rights |
| Internet | For the download, once for Google's Android tools, and for updates. Copying works without it |
| Android device | USB debugging switched on; CopyHare shows how. Not needed for copies between drives |
| Cable | Any USB data cable. For more than about 40 MB/s: a USB 3 cable, port, and device |

## Install

1. Download `CopyHare-1.0.1-setup.exe` and open it.
2. Windows says "Windows protected your PC", because the installer has no paid certificate. Choose **More info**, then **Run anyway**.
3. If you like, compare the file first with the SHA-256 number on the release page: `Get-FileHash CopyHare-1.0.1-setup.exe` in PowerShell.

**If Smart App Control is on, Windows blocks CopyHare.** Windows has no exception for a single program. Please do not switch this protection off only for CopyHare.

A newer installer updates CopyHare and keeps your history and settings.

To remove it: Windows Settings, Apps, CopyHare, Uninstall. It asks whether your history and settings should go too.

## Good to know

- In Explorer, CopyHare takes over every copy it can: between folders, drives, and Android devices. Windows keeps cut and paste within one drive, which takes no time, and folders that need administrator rights or are on the network. Ctrl+Z in Explorer does not undo a paste by CopyHare.
- A very small right-click Paste may be done by Windows before CopyHare can take it. Ctrl+V has no such limit.
- Replace on a USB stick is final: sticks have no Recycle Bin. CopyHare asks first, and leaves files with other names alone.
- Tested with two Android devices so far, the AYN Thor and the HONOR Magic7 Pro (Android 17), and with one USB stick (NTFS). Others should work; tell us if yours does not.
- Not tested yet: SD cards, and sticks with FAT32 or exFAT. FAT32 cannot hold files over 4 GB; CopyHare tells you before it starts.
- During a big copy the device may disappear from Explorer for a while (photo mode). It comes back when the copy ends; this can be switched off.
- iPhones, network copies over Wi-Fi, Mac, and Linux are not supported.
- English only for now.

## Terms

Free to use at home and at work, without any warranty: [terms](https://github.com/HussainALAradi5/copyhare/blob/main/terms.txt). You can read the [source code](https://github.com/HussainALAradi5/copyhare-source); it is not under a free license. CopyHare contains free software by others; their licenses come with the installer.

Android is a trademark of Google LLC, Windows is a trademark of the Microsoft group of companies. The other names belong to their owners. CopyHare is not connected with any of them.
