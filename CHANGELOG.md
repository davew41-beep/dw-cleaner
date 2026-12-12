# Changelog

All notable changes to DW Cleaner are documented here. Versions follow [Semantic Versioning](https://semver.org/).

---

## [1.6.6] — 2026-12-12

### Empty a folder you choose
Clean Everything is for junk. Some users also want a folder of their own emptied: an old export, a download dump, a temp folder on another drive. That is now a button of its own, and it never runs on its own.

- **Add a Folder to Empty** opens a folder picker and shows how much is inside before anything is added
- The folder goes into a short list on the window, and stays there until you empty it or close the app
- **Empty These Folders** shows every path and the total size, and asks *Are you sure?* first. The answer starts at **No**
- A whole drive, `Windows`, `Program Files`, `LocalAppData`, `AppData`, your profile root and the `Users` root are refused. Folders further inside are fine
- Clean Everything still never touches a personal folder

---

## [1.6.5] — 2026-12-12

### The Pictures full wipe is gone
1.6.4 and every build before it carried a target that erased every file in `C:\Users\davew\Pictures`. It was a one-machine path, and a cleaner that deletes a photo library does not belong in a download.

- The target and its warning are removed. Clean Everything no longer touches Pictures, or any other personal folder
- Nothing else changed: the Store-app cache step still skips QSO One

---

## [1.6.4] — 2026-12-12

### QSO One settings are no longer deleted
Some Store apps keep their real data inside `LocalCache`, not in `LocalState`. QSO One is one of them: settings, the database and the saved login all sit in `LocalCache\Roaming\com.qsoone\qso_one`.

- The Store-app cache step now skips the whole `QSOOne.` package, so a clean leaves that app untouched
- Every other package is cleaned as before

---

## [1.6.1] — 2026-12-08

### You now get told what the boot pass did
1.6.0 could clean at startup and then said nothing about it — a SYSTEM process writes to its own hidden profile, so the log was somewhere you'd never look, and the window never mentioned it.

- Boot report now goes to **`C:\ProgramData\DW Cleaner\`** (`boot-clean.log` + `last-boot-clean.txt`), readable by your account
- On the **next launch** the app shows: *"The cleanup you queued for startup ran on 08 Dec 14:21 and removed 640 MB"* — shown once, remembered in `HKCU\Software\DWTools\DW Cleaner`
- If nothing was left locked, the report says so instead of going quiet: *"Nothing was left locked — no boot pass needed this time."*

Also note: an **installed 1.4.1** has none of the 1.5/1.6 features (no boot pass, none of the new targets). Install or run 1.6.1 to get them.

---

## [1.6.0] — 2026-12-08

### Boot-time cleanup for the files Windows refuses to release
Browser caches, `C:\Windows\Temp`, servicing logs — if something holds them open, no mid-session sweep can touch them. The app now tells you what was left and offers to finish the job at startup.

- After a run, when **5 MB or more** was left locked, you get: *“There was XXX MB left that couldn't be removed — clean that automatically the next time this PC starts?”*
- **Yes** registers a **one-shot scheduled task** (`DW Cleaner - clean locked files at startup`), which runs as `SYSTEM` with highest privileges at boot and then **deletes itself** — nothing is left behind.
- It then asks **“Restart now?”** (`shutdown /r /t 15`); declining still leaves the boot pass armed for the next start.
- The boot pass cleans in silence: `%TEMP%`, `C:\Windows\Temp`, `SystemTemp`, `WinSxS\Temp`, `C:\Windows\Logs`, thumbnail/icon caches, every Chromium profile cache, and Store-app caches.
- Result is written to `%LOCALAPPDATA%\DW Cleaner\boot-clean.log`.
- Manual test run: `"DW Cleaner.exe" --boot-clean` — runs headless, no window, no prompts.

---

## [1.5.0] — 2026-12-08

### Coverage: the AppData / user-area junk 1.4 never reached
Measured on a real machine this list recovered **5.7 GB** in one pass (plus 18.3 GB of rebuildable `bin`/`obj`, cleaned separately because they live in project folders).

**Added:**
- **Service Worker caches** — `Chrome` / `Edge` / `Brave` / `Opera` / `WebView2`, **every profile** (`Default`, `Profile *`), including `CacheStorage`, `ScriptCache`, `GrShaderCache`, `GraphiteDawnCache`, `component_crx_cache`, `screen_ai`, `Crashpad`
- **Store (UWP) app caches** — `Packages\*\LocalCache`, `TempState`, `AC\Temp` (package `LocalState` untouched)
- **Adobe Camera Raw cache** (`%APPDATA%\Adobe\CameraRaw`) — 1.4 only had Media Cache
- **NVIDIA ComputeCache** (`%APPDATA%\NVIDIA\ComputeCache`)
- **WinSxS Temp**, **Windows SystemTemp**, **`C:\Windows\Logs`** (whole tree, not just CBS/DISM), **`Installer\$PatchCache$`**, **Windows.old**, **`C:\$WinREAgent`**
- **Dev caches** — NuGet `v3-cache`, `pip\cache`, `uv\cache`, `npm-cache\_cacache`
- **Icon DB cache** (`Microsoft\Windows\Caches`)

**Unchanged on purpose:** DxO PhotoLab 6–9 `Cache` paths stay exactly as they were — those are the ones photo users actually need cleaned.

### Hardened against ever touching logins
- New **allow-list** (`ChromiumCacheNames`): the browser sweep can only address those exact folder names, so no path can resolve to a profile root
- `ForceCleanFolder` now **refuses any folder containing `Login Data`, `Cookies`, `Bookmarks` or `Network`** and skips identity subfolders during recursion
- Passwords, cookies, bookmarks, history, Local Storage, IndexedDB: still never touched, now enforced in two more places

---

## [1.4.1] — 2026-08-05

### Critical safety fix — stop logging everyone out
**1.4.0 deleted browser cookies on purpose.** That logs you out of Facebook, Google, banks, etc. Most people stay signed in via cookies, so it felt like “wiped my passwords” even though `Login Data` was blocked.

**Fixed in 1.4.1:**
- **Removed all cookie cleaning** from Clean Everything (Chrome / Edge / Brave / Opera / Firefox)
- Firefox now cleans **cache folders only** (no more `cookies.sqlite`)
- Hard-block cookies + session files: `Cookies`, `cookies.sqlite`, etc.
- Hard-block browser identity folders: `Network`, `Local Storage`, `Session Storage`, `IndexedDB`, …
- Confirm dialog now states cookies / site logins are never touched

### Still cleans
- Temp, Windows Update downloads, DO, prefetch, recycle bin, thumbnails, dumps, logs
- Browser **cache** only (space reclaim, no logout)
- DxO PhotoLab Cache, Adobe media cache, app caches

### Still never touches
- Cookies, passwords, bookmarks, history, personal files, DxO AI models, driver shaders

---

## [1.4.0] — 2026-08-05

### Goal
Behave like **CCleaner / BleachBit** for everyday junk — without wrecking the machine or wiping saved logins.

### Cleans (the normal stuff)
- Temp files (`%TEMP%`, `C:\Windows\Temp`, `C:\Temp`)
- Windows Update download cache + Delivery Optimization
- Prefetch, recycle bin, thumbnails, icon cache, DNS flush
- Crash dumps, WER, common Windows logs
- Browser **cache** (Chrome / Edge / Brave / Opera / Firefox / WebView2)
- Browser **cookies** only (logs you out of sites; passwords stay) — **removed in 1.4.1**
- **DxO PhotoLab 6–9 `\Cache`** folders (preview junk)
- Adobe media cache + common app caches (Discord, Teams, Slack, Steam HTML, etc.)

### Never touches
- Saved passwords (`Login Data`, `logins.json`, `key4.db`) — hard-blocked by filename
- Bookmarks, history, form data files
- Documents / Photos / Downloads / Desktop / OneDrive
- DxO AI models (`CompiledModelsCache`, `Models`)
- Driver/game shader caches (disk thrash)

### Critical fix
- Pattern cleans (`Cookies*`, `setup*.log`, `thumbcache_*.db`) **only delete matching files**. They no longer recursively remove sibling folders (old `CleanFolder` could attempt to wipe subdirs of `C:\Windows` when cleaning log patterns).

---

## [1.3.2] — 2026-08-05

### Safety audit — what was NOT safe (and is now gone)

These targets either already got the disk into trouble or could do so again. Documented here so they never come back.

| Target (old) | Why it was unsafe |
| --- | --- |
| **Screenshots as “junk” without isolation** | Wiped real `Pictures\Screenshots` with no boundary vs the rest of Photos. |
| **Windows.old** | Removed Windows rollback / previous install recovery. |
| **Offline Files (`C:\Windows\CSC`)** | Broke offline file sync. |
| **Release/Renew IP** | Dropped network mid-clean; renewal could fail. |
| **Old Log Files (recursive AppData/ProgramData)** | Walked entire profile trees, pegged the disk at 100%, deleted app logs. |
| **Empty AppData Folders** | Deleted folder trees apps still expect. |
| **Broken Shortcuts** | False-positives on UWP / shell: / offline-drive shortcuts. |
| **Event Logs (`wevtutil cl` everything)** | Wiped the whole Windows audit trail. |
| **D3DSCache / NVIDIA DXCache / AMD DXCache / NVIDIA GLCache** | Driver shader wipe → hours of GPU recompile thrash (felt like a dead HDD). |
| **Whole `%LOCALAPPDATA%\Microsoft\EdgeWebView`** | Not “cache only” — nuked embedded-browser state for many apps. |
| **Spotify `\Data`** | Offline downloads, not pure cache. |
| **Resolve DVIP video cache** | Forced multi-hour re-renders of projects. |
| **Office FileCache** | Could disrupt Office offline / co-auth caches. |
| **Registry `App Paths`** | **Not an MRU** — maps app names → EXEs; wiping breaks launches. |
| **Registry `MountPoints2`** | Broke USB / drive-letter associations. |
| **User Temp wiping `%TEMP%\.net`** | Single-file .NET apps (including this cleaner) extract runtime there; deleting it mid-run crashed exit. |

### Still safe / kept on purpose
- **DxO PhotoLab 8/9 `\Cache` only** — preview/cache junk. `CompiledModelsCache` and `Models` are hard-blocked.
- **Screenshots** — only `Pictures\Screenshots` (Win+PrtScn clutter). Rest of Pictures / Documents / Downloads / Desktop / OneDrive stay protected.
- Temps, browser caches, crash dumps, recycle bin, DNS flush, app Cache/Code Cache/GPUCache folders, logs.

### Fixed in 1.3.2
- Removed remaining thrash / break targets listed above that were still present after 1.3.1.
- WebView2 now cleans only `EBWebView\Default\{Cache,Code Cache,GPUCache}`.
- `IsProtectedPath` **fails closed** (unknown path = skip).
- DxO model folders added to the protected-roots list.

---

## [1.3.1] — 2026-08-05

### Fixed (safety)
- **Removed targets that could delete personal files or disrupt the system:**
  - `Screenshots` — this deleted the user's **actual screenshots** in `Pictures\Screenshots` (user content, not junk). **Removed.**
  - `Windows.old` — deleting it permanently removed the ability to roll back a recent Windows update. **Removed.**
  - `Offline Files` (`C:\Windows\CSC`) — could disrupt offline file sync. **Removed.**
  - `Release/Renew IP` — dropped the network connection during a "cleanup"; if renewal failed the user lost internet. **Removed** (DNS flush is retained — it is harmless).
- **Removed the aggressive recursive sweeps:**
  - `Old Log Files` — recursively walked all of `%LOCALAPPDATA%` / `%APPDATA%` / `%ProgramData%` and deleted every `.log` older than 14 days; this pegged the disk at 100% for long periods and silently destroyed app log history. **Removed.**
  - `Empty AppData Folders` — recursively deleted empty app folders, breaking apps that expect their folder structure to exist. **Removed.**
  - `Broken Shortcuts` — could false-positive on UWP / `shell:` / temporarily-unavailable-drive shortcuts. **Removed.**
  - `Event Logs` (`wevtutil cl` for every log) — wiped the entire Windows event/audit trail. **Removed.**
- `RunTargets` no longer executes any PowerShell scripts; only the in-process folder cleaner, `Clear-RecycleBin`, and `ipconfig /flushdns` remain.

### Added (CCleaner-parity targets — the same safe locations CCleaner cleans)
- **Browsers:** Chrome Media Cache, Edge Media Cache (Chromium `Media Cache` folders)
- **Chat:** Slack (Cache / Code Cache / GPU Cache), Microsoft Teams (Cache / Code Cache / GPU Cache / logs)
- **Music:** Spotify cache (`%LOCALAPPDATA%\Spotify\Data`)
- **Games:** Steam HTTP cache (`appcache\httpcache` — resolved from the registry `SteamPath`, falls back to the default install)
- **Streaming:** OBS Studio (logs / crashedDumps)
- **Firefox:** per-profile legacy `cache` and `OfflineCache` folders added to the existing `cache2` / `startupCache` / `shader-cache` / Crash Reports set

### Hard safety block (new)
- **User-content deny-list.** Before any folder is cleaned, its resolved path is checked against a protected-roots list (Photos, Documents, Downloads, Music, Videos, Desktop, OneDrive, and `Pictures\Screenshots` — read from the shell's `User Shell Folders` registry so relocated folders are covered too). Anything inside those is **skipped with a warning** — it is now structurally impossible to wipe screenshots or other personal files, even if a bad target is ever added later.
- **CCleaner-style file handling.** `CleanFolder` now clears read-only attributes and retries briefly on transient locks (antivirus scans, in-use files); genuinely locked files are skipped silently instead of partially deleting folder trees.

### Guarantees (now true without caveats)
- Clean Everything only touches the same kind of nonessential data that CCleaner cleans: temp files, browser/app caches, system logs, crash dumps, and similar.
- It **never** touches passwords, bookmarks, cookies, history, or any personal files (photos, documents, screenshots, downloads, music). Protected folders are hard-blocked in code, and the confirmation dialog states this explicitly.

---

## [1.3.0] — 2026-08-05

### Changed
- **One-button clean.** The single **🧹 Clean Everything** button now does it all — no separate deep-clean button. The main run now also performs Wise-style extras:
  - Windows **event logs** (`wevtutil cl` for every log — the ~400 MB on the author's machine)
  - **Log files older than 14 days** across AppData / ProgramData (pattern sweep)
  - **Empty AppData folders** older than 30 days
  - **Broken shortcuts** on Desktop and Start Menu (validated via COM target check)
  - **Extra browser caches**: Chrome / Edge / Opera / Brave DawnGraphite, DawnWebGPU, Shader caches
  - **Firefox per-profile caches**: `cache2`, `startupCache`, `shader-cache`, Crash Reports

### Guarantees
- Cleaning **never touches passwords, bookmarks, cookies, history, or saved form data** — browsers' user-data files (Cookies, Login Data, Bookmarks, History, Web Data) are outside every target. The confirmation dialog states this explicitly.

---

## [1.2.0] — 2026-08-05

### Added
- **33 new safe cleanup targets** (system cleanup now 69 targets):
  - *Windows-level:* LiveKernel Reports, DISM Logs, Panther Setup Logs, System WER Reports (ProgramData), Driver Setup Logs, Windows.old
  - *Browsers:* Opera (Cache / Code Cache / GPU Cache), Edge Chromium (Cache / Code Cache / GPU Cache), Chrome GPU Cache + Crash Reports, Brave GPU Cache, WebView2 caches
  - *Apps & games:* Battle.net (Cache / BrowserCaches / Logs), Discord (Cache / Code Cache / GPU Cache), VS Code (Cache / CachedData), Cursor (Cache / CachedData), Steam (HTML cache / Logs), NVIDIA (GFE / GL caches)
  - *Media:* DaVinci Resolve video cache (DVIP) + logs, Adobe Media Cache (Roaming)

### Fixed
- **Executable now carries the DW icon** — added `<ApplicationIcon>dw.ico</ApplicationIcon>` to the project so the portable exe (and any build) shows the proper icon instead of the default .NET one.
- **REAL exit-crash fix** (`System.DllNotFoundException ... __scrt_uninitialize_type_info`). Root cause: single-file .NET apps extract their native runtime to `%TEMP%\.net\...` at launch, and the **User Temp** target was deleting that folder while the app ran — so the C++ runtime couldn't unload at exit. `CleanFolder` now skips `.net` subfolders everywhere, so the cleaner can no longer delete its own (or any running app's) extracted runtime. Compression was disabled as a first attempt; it is not the cause and remains off.
- Verified: a full **Clean Everything** run exits with code 0 and produces no WER/Application Error events, and `%TEMP%\.net\DW Cleaner\*\vcruntime140_cor3.dll` survives the clean.

### Deliberately excluded
- **DxO AI-model caches** (`CompiledModelsCache`) and all model files — these would trigger re-downloads/recompiles and are not junk.
- **Game shader caches** (Steam `shadercache`, driver DX caches for games) — deleting them forces hours of shader recompilation on next launch.

---

## [1.1.0] — 2026-06-27

### Added
- **Registry backup safety net.** Every HKCU key targeted by **Clean Registry History** is exported via `reg.exe` to `%USERPROFILE%\Documents\DW Cleaner\Registry Backups\{timestamp}\{key}.reg` *before* any value is touched. If the export fails, that key's wipe is **skipped** and a warning is logged. To restore, double-click the relevant `.reg` file.
- Scrollable read-only **report pane** — see live progress as targets run.
- **Admin-elevation hint** explains which targets require it.

### Changed
- UI restyled to match the **DW Tools family** palette (dark gray + orange accent) and to use the same `DarkButton` / `AccentButton` styles as DW Cull, DW Diet, DW Magic Fix V2, etc.
- Family-style **header strip**, friendly labels, and removal of all in-joke copy.
- Window resized to 540 × 620 and given proper visual hierarchy so the report pane has room to breathe.

### Fixed
- Removed placeholder "Dave Edition" subtitle for distribution consistency.

---

## [1.0.0] — prior internal release

First usable build with the full 36-target system-cleanup list and 10-target registry MRU cleanup.
