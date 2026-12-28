# AGENTS.md — Diet Chrome Systems Architecture & Memory Invariants

## 1. Repository & Directory Map (v1.0)
- Local: `C:\Users\Mohan\OneDrive\Desktop\Diet Chrome`
- Public repo: `https://github.com/Maxirex2609/Diet-Chrome` (context docs gitignored; stored in private `Maxirex2609/Diet-Chrome-Context`).
- Active v1.0 files: `build.bat`, `src/main.c`, `src/webview.h`, `src/webview.c`, `src/history.h`, `src/history.c`, `src/home_ui.h`, `src/WebView2.h`, plus untracked `WebView2Loader.dll` beside `diet_chrome.exe`.
- Legacy v0.1-v0.3 files (unlinked in v1.0): `src/arena.h/.c`, `src/net.h/.c`, `src/html.h/.c`, `src/layout.h/.c`, `src/image.h/.c`, `src/video.h/.c`.

## 2. Build & Run (Windows 11 x64, MSYS2 UCRT64 GCC)
    gcc -O2 -Wall -Wextra src/main.c src/webview.c src/history.c -o diet_chrome.exe -luser32 -lgdi32 -lpsapi -lole32 -luuid -mwindows
    .\diet_chrome.exe

## 3. Module Boundaries & Memory Lifecycle
- `src/main.c`: `CoInitializeEx(NULL, COINIT_APARTMENTTHREADED)`, fixed `static Tab g_tabs[16]`.
  - `TIMER_RAM` (1500ms): sums Working Set across `diet_chrome.exe` + child `msedgewebview2.exe` processes and pushes to `diet://home`.
  - `TIMER_DIET` (4000ms + tab switch + `STARVE`): walks process tree (`CreateToolhelp32Snapshot`/`OpenProcess`) and calls `EmptyWorkingSet`.
  - `TIMER_HIBERNATE` (5000ms poll, `HIBERNATE_MS 60000`): destroys background WebView2 controllers idle >= 60s (`[ZZZ]`).
- `src/webview.c`: Injects Chromium/V8 caps via `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` (`--max-old-space-size=256 --optimize-for-size --memory-reducer`, `--enable-low-end-device-mode`, `--renderer-process-limit=3`, `--process-per-site`, `--force-gpu-mem-available-mb=128`, 8 MB disk/media caches, no `BackForwardCache`/`Prerender2`/extensions/sync/telemetry).
- COM invariants: Always `AddRef` environment/controller in `Invoke`. `NewWindowHandler` leaves OAuth popups (`accounts.google.com`, `/gsi/`, `/oauth`, `appleid.apple.com`) unhandled (`return S_OK`) to preserve `window.opener`. `cb_url_changed` ignores empty, `about:blank`, and `data:text/html`.

## 4. Hard Invariants
1. Pure C + Win32 libs (`user32`, `gdi32`, `psapi`, `ole32`, `uuid`) + `WebView2Loader.dll` only.
2. Zero personal data in Git (`%LOCALAPPDATA%\DietChrome\` stays local).
3. Bounded `str_copy`, explicit `CloseHandle`, `CoTaskMemFree`, and controller teardown on close/hibernation/`WM_DESTROY`.
