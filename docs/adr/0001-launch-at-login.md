# Launch at login via LaunchAgent on 10.11–12 and SMAppService on 13+

The settings app is becoming a menu-bar agent, so it needs to launch at login. The deployment target is macOS 10.11, where `SMAppService` is unavailable, so we install a LaunchAgent plist into `~/Library/LaunchAgents` on 10.11–12 and use `SMAppService.mainApp` on 13+. A single "Launch at login" toggle in the popover reads and writes whichever mechanism applies.

## Considered Options

- **Login-item helper via `SMLoginItemSetEnabled`**: works on 10.11 but requires a second bundled executable and an extra Xcode target, so rejected.
- **LaunchAgent plist only**: works on every supported version, but Apple documents `SMAppService` as its replacement and it needs manual `launchctl` handling; kept only as the legacy fallback.
- **`SMAppService` only**: cleanest, but leaves users on 10.11–12 without launch at login unless the deployment target moves to 13+, dropping current users.

## Consequences

- Uninstalling the app can leave an orphaned LaunchAgent plist on 10.11–12; the toggle must remove it, and the uninstall README should mention it.
- The toggle's state must be derived from the active mechanism, not a single stored boolean.
- A user who upgrades from 10.11–12 to 13+ with launch at login already enabled can end up with both a legacy plist and an `SMAppService` registration. On first run at 13+ the app should remove the legacy plist.
