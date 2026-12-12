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
  <img src="https://img.shields.io/badge/version-1.6.6-8a8f98" alt="Version 1.6.6">
</p>

---

## What it does

Three buttons.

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

## Empty a folder you choose

Some folders are not junk, but you still want them cleared: an old export, a
download dump, a temp folder on another drive.

- **Add a Folder to Empty** opens the folder picker and shows the size before
  anything is added.
- The folder goes into a short list on the window. Nothing is deleted yet.
- **Empty These Folders** shows every path and the total, then asks
  *Are you sure?* The answer starts on **No**.
- A whole drive, `Windows`, `System32`, `Program Files`, `AppData`,
  `LocalAppData`, your profile root and the `Users` root are refused.
- **Clean Everything** still never touches a personal folder.

---

## What it never touches

- Cookies and site sessions. Facebook, Google and the bank stay signed in.
- Saved passwords and logins.
- Bookmarks and browsing history.
- Any personal folder: Pictures, Documents, Downloads, Music, Desktop, OneDrive.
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

## Store apps, and the one app that needed a skip

Store apps keep their cache in `LocalCache`. Most of them keep their real data in
`LocalState`, which this program leaves alone.

QSO One is different: it keeps its settings, its database and its saved login
inside `LocalCache`. Cleaning that folder cost the user his setup, so DW Cleaner
skips the whole QSO One package.

---

## Pictures, and what changed in 1.6.5

Older builds (1.6.4 and before) carried one hard-coded target that erased
everything in `C:\Users\davew\Pictures`. It was made for one machine and does not
belong in a download. It is gone from 1.6.5, and the confirmation box no longer
warns about it.

Free to use. It is donationware: Venmo [@Davew41](https://account.venmo.com/u/Davew41).
Support: [dwhitepix.com](https://dwhitepix.com)
