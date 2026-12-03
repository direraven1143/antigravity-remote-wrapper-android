# Antigravity Remote Wrapper (Android)

An unofficial, 100% web-only Android wrapper for [Google Antigravity Remote Control](https://antigravity.google.com), built with Kotlin, Jetpack Compose, and Android WebView.

> **Unofficial Project & Privacy:** This app is an independent community wrapper around `https://antigravity.google.com`. It is not affiliated with or endorsed by Google. All authentication and traffic stay strictly between Android WebView and Google's official Antigravity web endpoints—there are no third-party servers, telemetry backends, or local VPN/proxy integrations.

## Features

- **Clean WebRTC Mode (Default ON):** Leaves WebView's native WebRTC/WebSocket/DataChannel stack untouched to prevent wedged sessions, with a diagnostic toggle in the overflow (`⋮`) menu.
- **Usage & Quota HUD:** Live context window fill (`Ctx %`), 5-hour and weekly quota countdowns, token breakdown, and burn-rate estimates surfaced directly in the top bar.
- **Smart Auto-Compact:** Optional automatic `/compact` trigger when live per-turn model usage (`gen_meta`) crosses your chosen threshold (`250k`–`400k`), with a persistent per-conversation lock ledger to prevent repeat compactions.
- **Battery-Optimized Background Keep-Alive:** Lightweight 25-second keep-alive heartbeat that skips redundant pings when traffic is active and automatically pauses in the background after **60 minutes on Wi-Fi**, **15 minutes on cellular**, or immediately under **Android Battery Saver**, resuming automatically when you return to the app.
- **Seamless Wi-Fi / 5G Handover Recovery:** Syncs Android WebView's network state (`setNetworkAvailable` + `online` event) across network switches, masks transient disconnect cards until the workspace is ready, and recovers cleanly via WebView recreation when needed.
- **Native Mobile Polish:** Reliable blob/APK downloads directly to `Downloads/`, fullscreen toggle, quick `/compact` and prompt actions, and edge-to-edge dark/light theming.

## Installation

1. Download the latest signed APK from [GitHub Releases](https://github.com/direraven1143/antigravity-remote-wrapper-android/releases).
2. Install the APK on your Android device (Android 8.0 / API 26 or higher).
3. Sign in to your Google account at `https://antigravity.google.com` and select your remote Antigravity instance.

## Important: Android Battery Settings

For reliable background connectivity and instant resume without session drops, **disable Android battery optimization** for this app:

1. Open Android **Settings → Apps → Antigravity Remote → Battery** (or **App battery usage**).
2. Set it to **Unrestricted** (allow background usage).
3. On devices with aggressive OEM battery managers (Samsung, Xiaomi, OnePlus, Oppo, Pixel Adaptive Battery), also exclude **Antigravity Remote** from deep-sleep / sleeping-app lists.

Without **Unrestricted** battery access, Android Doze can freeze the WebView process within minutes of switching apps, interrupting the background keep-alive and forcing a full reconnect when you return.

## Notification & Keep-Alive Options

Android requires a foreground-service notification (`Antigravity Connected`) while background Keep-Alive is active. You have three ways to manage it depending on your preference:

1. **Default (Recommended — Auto-Pausing Silent Notification):**
   - Keep **Keep-Alive** enabled in the `⋮` menu.
   - The notification uses `IMPORTANCE_LOW` (silent, no sound/vibration, no badge) and includes a quick **Stop** button.
   - To save battery, both the heartbeat and the notification automatically stop after **60 minutes in the background on Wi-Fi**, **15 minutes on cellular**, or immediately if **Battery Saver** is enabled—and restart automatically the next time you open the app.
2. **Keep-Alive ON, Hidden / Minimized Notification (Android System Settings):**
   - Long-press the **Antigravity Connected** notification → **Settings** (or go to **Settings → Apps → Antigravity Remote → Notifications → Connection Keep-Alive**).
   - Enable **Minimize** (or turn off that specific notification channel on Android versions that allow hiding foreground service notifications). Keep-Alive continues running in the background without cluttering your status bar.
3. **Zero Persistent Notification (Keep-Alive OFF):**
   - Open the in-app `⋮` menu and turn **Keep-Alive** off.
   - No background foreground service or notification will run. When you return to the app after Android suspends the WebView, the app will automatically reconnect your remote session.

## Agent Completion Push Notifications (Host-Side Hooks)

Because Android Doze and the Keep-Alive auto-pause intentionally suspend idle WebViews to save battery, **in-app notifications are not reliable** when the app is closed or sleeping. To keep the Android app 100% web-only while still getting reliable push alerts whenever an agent finishes a turn, use an **Antigravity `Stop` lifecycle hook** on your host machine.

### 1. Configure `hooks.json`

Add a `Stop` hook to `~/.gemini/antigravity-cli/hooks.json` (global) or `.agents/hooks.json` (per-project):

```json
{
  "notify-on-stop": {
    "Stop": [
      {
        "type": "command",
        "command": "~/.gemini/antigravity-cli/hooks/notify-stop.sh",
        "timeout": 10
      }
    ]
  }
}
```

Make the script executable (`chmod +x ~/.gemini/antigravity-cli/hooks/notify-stop.sh`) and pick any push service below. Note: hook scripts must output valid JSON (`{}`) on `stdout`.

### 2. Pick a Push Backend

#### Option A: Home Assistant Companion App
Sends a native push notification through your existing Home Assistant instance (and can open Antigravity Remote when tapped):

```bash
#!/usr/bin/env bash
set -euo pipefail
cat >/dev/null # consume stdin JSON payload

HA_URL="https://your-home-assistant-url"
HA_TOKEN="YOUR_LONG_LIVED_ACCESS_TOKEN"
NOTIFY_SERVICE="mobile_app_your_phone"

curl -fsS -m 8 -X POST "$HA_URL/api/services/notify/$NOTIFY_SERVICE" \
  -H "Authorization: Bearer $HA_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Antigravity Ready",
    "message": "Agent finished its turn.",
    "data": {
      "clickAction": "app://io.github.direraven1143.antigravityremote"
    }
  }' >/dev/null 2>&1 || true

echo '{}'
```

#### Option B: ntfy (Simplest — No Account Required / Self-Hostable)
Install the **ntfy** Android app, subscribe to a private random topic name, and post to it:

```bash
#!/usr/bin/env bash
set -euo pipefail
cat >/dev/null

NTFY_TOPIC="your-private-random-topic-name"
curl -fsS -m 8 \
  -H "Title: Antigravity Ready" \
  -d "Agent finished its turn." \
  "https://ntfy.sh/$NTFY_TOPIC" >/dev/null 2>&1 || true

echo '{}'
```

#### Option C: Pushover
```bash
#!/usr/bin/env bash
set -euo pipefail
cat >/dev/null

curl -fsS -m 8 https://api.pushover.net/1/messages.json \
  -F "token=YOUR_APP_TOKEN" \
  -F "user=YOUR_USER_KEY" \
  -F "title=Antigravity Ready" \
  -F "message=Agent finished its turn." >/dev/null 2>&1 || true

echo '{}'
```

#### Option D: Telegram Bot
```bash
#!/usr/bin/env bash
set -euo pipefail
cat >/dev/null

BOT_TOKEN="YOUR_BOT_TOKEN"
CHAT_ID="YOUR_CHAT_ID"
curl -fsS -m 8 -X POST "https://api.telegram.org/bot$BOT_TOKEN/sendMessage" \
  -d "chat_id=$CHAT_ID" \
  -d "text=Antigravity Ready: Agent finished its turn." >/dev/null 2>&1 || true

echo '{}'
```

## Building from Source

### Prerequisites
- JDK 17
- Android SDK (Compile SDK 34, Min SDK 26, Build Tools 34.0.0)
- Gradle 8.9

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/direraven1143/antigravity-remote-wrapper-android.git
   cd antigravity-remote-wrapper-android
   ```
2. (Optional, for signed release builds) Copy `keystore.properties.example` to `keystore.properties` and fill in your own Android signing keystore details:
   ```bash
   cp keystore.properties.example keystore.properties
   ```
3. Run unit tests and build:
   ```bash
   gradle testDebugUnitTest assembleDebug
   # Or, with keystore.properties configured:
   gradle testDebugUnitTest assembleRelease
   ```

## Attribution

Built with **Google Gemini** and **Google Antigravity**.

## License

This project is licensed under the [MIT License](LICENSE).
