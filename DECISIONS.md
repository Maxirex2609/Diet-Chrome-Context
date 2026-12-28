# DECISIONS.md — Diet Chrome Architectural Decision Log

## 1. Pure C + Native Win32 Shell Over Electron / Qt / C++
- Compiles to ~300 KB (`diet_chrome.exe`) and idles at ~0.1-1.4 MB vs. 80-250 MB framework overhead.
- Trade-off: manual GDI hit-testing and pure-C COM vtables.

## 2. Pivot From Custom C Engine (v0.1-v0.3) to WebView2 (v1.0)
- v0.1-v0.3 hit 9-20 MB on static pages but lacked JS, modern DOM, and logins. Wrapping system-installed Windows 11 WebView2 unlocks YouTube 4K60, X, and IG Reels without bundling 150 MB+ of Chromium.
- Trade-off: inherits ~45-85 MB baseline WebView2 overhead instead of "zero Chromium."

## 3. Env-Var Flag Injection Over `ICoreWebView2EnvironmentOptions`
- Uses `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` to avoid `QueryInterface` crashes across `Options2..8` runtime updates in pure C.

## 4. Four-Layer RAM Starvation & Stability Tuning
- Combines V8/Chromium boot caps + C `WebResourceRequested` ad blocker + 60s tab hibernation + 4s `EmptyWorkingSet` process-tree trimming.
- Relaxed initial 96 MB V8 / 1 renderer / 64 MB GPU / 15s sleep (caused 3-tab OOMs and killed logins) to 256 MB / 3 renderers / 128 MB GPU / 60s sleep.
- Trade-off: `EmptyWorkingSet` can cause micro-stutters on page fault; 3-renderer cap weakens full site isolation; 60s sleep drops unsaved form state/audio.

## 5. OAuth Popup Passthrough & Local-Only Data
- Native popups for OAuth keep `window.opener` intact (fixes X Google Sign-In freeze). Profile/history stay in `%LOCALAPPDATA%\DietChrome\`; `diet://home` is embedded in `src/home_ui.h` with a `BACK TO 1976` mode halting `requestAnimationFrame`.
