# HANDOFF.md — Diet Chrome Archive & Resume Snapshot

## 1. Archive Status
- Shipped & Archived at **v1.0** (`https://github.com/Maxirex2609/Diet-Chrome`, Public; Release: `DietChrome-v1.0-win64.zip`).
- Proved: ~300 KB pure-C Win32 shell hosting WebView2 via hand-written COM vtables, C-layer ad blocking, 60s tab hibernation, and OS `EmptyWorkingSet` trimming cuts RAM up to ~80% vs. Chrome/Opera GX while running YouTube 4K60, X, and IG Reels.

## 2. Verified Footprint (v1.0)
- Shell (`diet_chrome.exe`): ~0.1-1.4 MB in Task Manager.
- Idle / light pages (full tree): ~15-85 MB.
- 4-5 active heavy tabs: ~50-350 MB typical (<500 MB ceiling) vs. ~1,000-2,500+ MB in Chrome/Opera GX.

## 3. Known Quirks & Incomplete Pieces
- Task Manager search for `diet` shows only the parent shell; toolbar sums shell + all child `msedgewebview2.exe` processes.
- `MAX_TABS` fixed at 16; 60s hibernation drops unsaved form text/scroll/background audio.
- Unsigned `.exe` triggers SmartScreen (`More info -> Run anyway` or build from source); `WebView2.h` emits benign GCC IID warnings.
- No bookmarks bar, download manager UI, or `Ctrl+Tab`/`F11`/`Alt+Left`/`Alt+Right` yet.

## 4. Rebuild & Run Months From Now (Windows 11 x64)
1. Install MSYS2 UCRT64 `gcc` (`pacman -S mingw-w64-ucrt-x86_64-gcc`).
2. `git clone https://github.com/Maxirex2609/Diet-Chrome.git && cd Diet-Chrome`
3. Put x64 `WebView2Loader.dll` beside `diet_chrome.exe` (from v1.0 Release ZIP or NuGet `Microsoft.Web.WebView2`).
4. Run `.\build.bat` then `.\diet_chrome.exe`.
