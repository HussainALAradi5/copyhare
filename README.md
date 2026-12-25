<div align="center">

<img src="pictures/logo.svg" alt="" width="96">

# CopyHare

CopyHare is a Windows program that takes over copy and paste.<br>
It copies big folders faster, shows you what is happening, and goes on by itself when a cable was pulled out.

**[Download](#download)** · [Pictures](#pictures) · [Why CopyHare](#why-copyhare) · [When something goes wrong](#when-something-goes-wrong) · [Features](#features) · [Install](#install) · [Help](#help)

</div>

## About

You press Ctrl+C and Ctrl+V as always, and CopyHare does the copying instead of Windows. It works between folders, drives, USB sticks, and Android phones, tablets, and handhelds. It is made for what Windows is slow at: folders with thousands of small files, such as games, photos, and backups.

CopyHare is free, without ads and without an account.

## Download

**[Download the newest version](https://github.com/HussainALAradi5/copyhare/releases/latest)** (about 5 MB, for Windows 11)

## Pictures

**The copy window.** It opens when you paste, and shows the speed, the time left, and where the files go.

![The small copy window during a copy](pictures/copySmall-light.png)

**Several copies at once.** Each copy has its own line, here in the dark look.

![The copy window with two copies](pictures/copyLanes-dark.png)

**The main window.** Your devices and drives with their free space.

![The start page with two devices and a drive](pictures/home-light.png)

## Why CopyHare

| | Windows | CopyHare |
| --- | --- | --- |
| Many small files to an Android device | One after the other | Many together, so it is much faster |
| The cable is pulled out | The copy stops | Waits, and goes on when the device is back |
| The PC restarts in the middle | Start again | Press Resume; only the rest is copied |
| Copying the same folder again | Asks what to do with the files that are there | Can skip them and copy only what is missing or changed |
| Several copies at once | A progress bar for each | Also share the speed, let one go first, or set a limit |
| Afterwards | The window closes | A history with a report for each copy |

Do you want the Windows copy window back? Turn off one switch.

## When something goes wrong

This is where a big copy usually fails: Windows stops and asks, or leaves you to find out what is missing. CopyHare goes on, and tells you at the end.

| What happens | What CopyHare does |
| --- | --- |
| **A USB drive comes back with another letter** | Knows it is the same drive, and goes on |
| **Another drive gets its old letter** | Notices it, and never writes to the wrong one |
| **The target gets full in the middle** | Pauses. Make space and press Resume |
| **Two copies fit alone, but not together** | Tells you before the second one starts |
| **A file is open in another program** | Tries again, then skips only this file and names it in the report |
| **A file changes while it is copied** | Notices it, and names it in the report |
| **You cut and paste, and the cable is pulled out** | No original is deleted before its copy was checked |
| **Two files on the device are named `Map` and `map`** | Copies both to the PC and gives one a number, because Windows sees them as the same name |
| **A name that Windows does not allow, such as `a?.txt`** | Copies it to the PC under a similar name, and lists it |
| **The PC wants to sleep** | Keeps it awake until the copy is done |
| **You start the same copy twice** | Does it once |
| **CopyHare itself is closed or crashes** | Resume goes on at the next start, and Windows pastes as usual meanwhile |

## Features

| Feature | What it does |
| --- | --- |
| **Copy** | Copy and move with Ctrl+C, Ctrl+X, Ctrl+V, or the right-click menu. Pause and resume |
| **Check** | Every file is checked at the end. A move deletes the original only after that |
| **Watch** | The speed, the time left, and from where to where. A turtle when it is slow, a rabbit when it is fast |
| **Find the brake** | Tells you when the cable or the USB port is what slows it down |
| **Manage** | Browse your Android device, make folders, rename, and delete |
| **Look** | Light or dark, larger text, and everything works with the keyboard alone |
| **Update** | Tells you about new versions, or installs them by itself if you like |
| **Scripts** | A command line tool |

## Coming in version 1.1

| Feature | What it does |
| --- | --- |
| **Your device is here** | Plug in your Android device, and CopyHare offers to send what is new or changed. Nothing is sent without your click |
| **What fits** | When a copy is too big, choose what to copy, and see what takes up the space |

## What you need

| For | You need |
| --- | --- |
| **Windows** | Windows 11, 64-bit. Windows 10 (1809 or newer) should work, but is not tested |
| **Space** | About 35 MB |
| **Rights** | No administrator rights |
| **Internet** | For the download, for updates, and once for Google's Android tools. Copying works without it |
| **Android devices** | A USB data cable, and USB debugging switched on. CopyHare shows you how |

## Install

1. [Download](https://github.com/HussainALAradi5/copyhare/releases/latest) the file that ends with `setup.exe` and open it.
2. Windows may say "Windows protected your PC", because the installer has no paid certificate. Choose **More info**, then **Run anyway**. To check the file first, compare it with the SHA-256 number on the release page.

If Smart App Control is on, Windows blocks CopyHare. Please do not switch this protection off only for CopyHare.

## Update and remove

A newer version keeps your history and settings. To remove CopyHare: Windows Settings, Apps, CopyHare, Uninstall.

## Good to know

**What Windows still does itself**
- Cut and paste within one drive, which takes no time
- Network folders, and folders that need administrator rights

**What is different from Windows**
- Ctrl+Z does not undo a paste by CopyHare
- During a big copy, the Android device may disappear from Explorer. It comes back when the copy ends. You can switch this off

**USB sticks and cards**
- Replace on a USB stick is final, because sticks have no Recycle Bin. CopyHare asks first
- FAT32 cannot hold files over 4 GB. CopyHare tells you before it starts

**Not tested or not supported yet**
- Tested with only a few devices so far. SD cards and FAT32 or exFAT sticks are not tested yet
- Not supported: iPhone, copying over Wi-Fi, Mac, and Linux. The program is in English only

## Help

Something does not work, or you have an idea? [Write it here](https://github.com/HussainALAradi5/copyhare/issues).

## Privacy

CopyHare sends nothing about you or your files to anybody.

## Terms

Free at home and at work, without any warranty: [terms](https://github.com/HussainALAradi5/copyhare/blob/main/terms.txt).

You can read the [source code](https://github.com/HussainALAradi5/copyhare-source); it is not under a free license. The licenses of the free software inside CopyHare come with the installer.

Android is a trademark of Google LLC, Windows is a trademark of the Microsoft group of companies. CopyHare is not connected with them.
