<p align="center">
  <img src="images/logo.png" alt="DW CLEANER" width="160">
</p>

<h1 align="center">DW CLEANER</h1>

<p align="center">
  <b>Clear the junk off a Windows PC in one click.</b><br>
  Temp files, caches, old update downloads and stale history lists. No cookies,
  no saved passwords, no bookmarks.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?logo=windows&logoColor=white" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/price-free%20%C2%B7%20donationware-2ea44f" alt="Free and donationware">
  <img src="https://img.shields.io/badge/version-1.6.4-8a8f98" alt="Version 1.6.4">
</p>

---

## What it does

Two buttons.

- **Clean Everything** - temp files, Windows Update download cache, Delivery
  Optimization, prefetch, Recycle Bin, thumbnail and icon caches, crash dumps,
  Windows logs, WinSxS temp, SystemTemp.
- **Clean Registry History** - MRU lists, search history, recent documents and
  open/save dialog history. Every key is exported to a `.reg` file before a value
  is removed.

It also clears caches, never settings:

- Browser **cache only**, for Chrome, Edge, Brave, Firefox, Opera and WebView2,
  in every profile.
- DxO PhotoLab cache, Adobe media cache, Adobe Camera Raw cache, NVIDIA
  ComputeCache.
- Store app caches: `TempState` and `AC\Temp`.
- Developer caches: NuGet, pip, uv, npm.

---

## What it never touches

- Cookies and site sessions. Facebook, Google and the bank stay signed in.
- Saved passwords and logins.
- Bookmarks and browsing history.
- Documents, Downloads, Music, Desktop, OneDrive, and any photo library outside
  the folder you point it at.
- DxO AI models, driver caches, game shader caches.

The rule is enforced in code, not by good intentions:

- A deny list for user folders.
- A hard block on cookie, password and session files (`Cookies`, `Login Data`,
  `cookies.sqlite` and the rest).
- Browser identity folders such as `Network` and `Local Storage` are never
  deleted. Only known cache folders are addressed.
- Pattern cleans (`*.log`) delete matching files only. They never wipe a parent
  folder.
- Files that are in use are skipped.

---

## The registry wipe can be undone

1. Before a value is deleted, the key is exported with `reg.exe` to
   `%USERPROFILE%\Documents\DW Cleaner\Registry Backups\<timestamp>\<key>.reg`.
2. If the export fails for any reason, that key is skipped and a warning is
   written.
3. To restore, double-click the `.reg` file.

---

## Download

Go to [Releases](../../releases/latest) and take **`DW_CLEANER_Setup.zip`**.

1. Unzip it.
2. Run the setup inside.
3. Press **Clean Everything**.

Windows may say "Windows protected your PC", because the setup is not signed
with a paid certificate. Click **More info**, then **Run anyway**.

A single-file portable is built beside the installer. It needs nothing
installed: Windows 10 or 11, 64-bit.

---

## What this build clears that other cleaners do not

Store apps keep their cache in `LocalCache`. Most of them also keep their real
data in `LocalState`, which this program leaves alone.

One app, QSO One, keeps its settings, its database and its saved login inside
`LocalCache`. Cleaning that folder therefore costs the user his setup. DW Cleaner
1.6.4 skips the whole QSO One package, so a clean leaves that app as it is.

---

## Notes on this release

This program is the author's own daily cleaner, published as it is.

Its Pictures target points at one fixed folder, `C:\Users\davew\Pictures`. On any
other PC that folder does not exist, so the target does nothing.

Free to use. It is donationware: Venmo [@Davew41](https://account.venmo.com/u/Davew41).
Support: [dwhitepix.com](https://dwhitepix.com)
