DW CLEANER 1.6.4.

**File**

- `DW_CLEANER_Setup.zip` - Windows 10 and 11, 64-bit. Unzip it, then run the
  setup inside.

Windows may show "Windows protected your PC", because the setup is not signed
with a paid certificate. Click **More info**, then **Run anyway**.

**What changed**

QSO One lost its settings, database and saved login after a clean. Cause: that
app keeps all of it inside `LocalCache`, the one folder a Store-app cache clean
empties.

- DW Cleaner now skips the whole `QSOOne.` package.
- Every other Store app is cleaned as before: `TempState`, `AC\Temp` and
  `LocalCache`.
- Version numbers are now the same everywhere: program, installer and setup name.

**The rest of the program**

- One click clears temp files, update caches, thumbnails, crash dumps, browser
  caches and developer caches.
- Cookies, saved passwords, bookmarks and documents are never touched.
- The registry history wipe writes a `.reg` backup of every key first.

Free to use. It is donationware: Venmo [@Davew41](https://account.venmo.com/u/Davew41).
Support: [dwhitepix.com](https://dwhitepix.com)
