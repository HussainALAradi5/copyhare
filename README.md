# CopyHare

**Faster copy and paste for Windows.** Free, no ads, no account.

Press Ctrl+C and Ctrl+V as always. CopyHare does the copying, shows what is really happening, and goes on by itself after a pulled cable.

**[Download CopyHare for Windows](https://github.com/HussainALAradi5/copyhare/releases/latest)** (about 5 MB)

![The small copy window](pictures/copySmall-light.png)

![Two copies at once](pictures/copyLanes-dark.png)

![The start page](pictures/home-light.png)

## Why CopyHare

| | Windows copy | CopyHare |
| --- | --- | --- |
| Folders with many small files to an Android device | One file after the other | Many files together, so it is much faster |
| The cable is pulled out | The copy stops | Waits, and goes on when the device is back |
| The PC restarts | Start again and find out what is missing | Press Resume; only the rest is copied |
| Copying the same folder again | Asks what to do with the files that are there | Sends only what is missing or changed |
| Not enough space | Tells you there is not enough | Tells you before it starts |
| Several copies at once | They compete with each other | Share the speed, let one go first, or set a limit |
| Afterwards | The window closes | A history with a report for each copy |

Nothing new to learn: Ctrl+C, Ctrl+X, Ctrl+V, and right-click Paste work as before. One switch gives you the Windows copy window back.

It is free at home and at work, and sends nothing about you or your files to anybody.

### Coming next, in version 1.1

- **Your device is here:** plug in your phone or handheld, and CopyHare offers to send what is new or changed since the last time. Nothing is sent without your click.
- **What fits:** when a copy is too big, CopyHare shows what fits, lets you choose, and shows what takes up the space.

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
