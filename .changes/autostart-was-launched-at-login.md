---
autostart: minor
autostart-js: minor
---

Added `AutoLaunchManager::was_launched_at_login` and `wasLaunchedAtLogin` to check whether the app was launched at login. On macOS it returns `true` when the system opened the app as a login item, so no launch argument is needed. A launch by `MacosLauncher::LaunchAgent` starts the app directly and gives `false`, as do Windows and Linux. The new `autostart:allow-was-launched-at-login` permission is part of `autostart:default`.
