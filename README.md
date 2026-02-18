# Tunnel Vision: User Guide & Help

Tunnel Vision is a lightweight productivity tool designed to eliminate multi-monitor distractions. By shrouding inactive displays in a customizable Acrylic blur or solid color, it keeps your focus exactly where it needs to be.

---

## 📥 Installation & Trusting the App

Because Tunnel Vision interacts with low-level Windows APIs to manage windows and audio, you may encounter system warnings during installation.

### 1. Windows SmartScreen
When running the installer, you might see a blue window stating **"Windows protected your PC."**
* **The Fix:** Click **"More info"** and then select **"Run anyway."**
* **Why:** This occurs because the application is not signed with an expensive Microsoft EV certificate. The app is safe and open-source.

### 2. Antivirus Warnings
Some security software flags "Global Hooks" (which we use to detect which app is active). 
* **The Fix:** If the app is blocked, add `tunnel_vision.exe` and `tunnel_vision_host.exe` to your antivirus **Exclusion List**.

---

## ⌨️ Global Keyboard Shortcuts

These hotkeys work anywhere in Windows while Tunnel Vision is running.

| Shortcut | Action | Description |
| :--- | :--- | :--- |
| **Ctrl + Alt + T** | **Global Toggle** | Enables or Disables both the Shroud and Audio ducking. |
| **Ctrl + Alt + V** | **Toggle Visuals** | Turns the monitor blur (shroud) on or off. |
| **Ctrl + Alt + A** | **Toggle Audio** | Turns audio volume ducking on or off. |
| **Ctrl + Shift + V** | **Temp Visual Pass** | Grants the *active* app a temporary pass. It won't be blurred until the app is restarted. |
| **Ctrl + Shift + A** | **Temp Audio Pass** | Grants the *active* app a temporary audio pass. It won't be ducked until the app is restarted. |

---

## 🖱️ System Tray Menu

Look for the **TV Icon** in your system tray (bottom-right taskbar).

* **Enable/Disable:** Quick toggle for the current session.
* **Settings:** Opens your `config.json` file. The app reloads changes automatically upon saving.
* **Exit:** Fully closes the application and the background worker.

---

## ⚙️ Configuration Settings

Opening **Settings** will launch your default text editor.

### Key Parameters:
* `"focus_opacity"`: (0.0 to 1.0) How dark/opaque the inactive monitors should be.
* `"shroud_color"`: Hex code (e.g., `"#000000"`) for the background tint.
* `"visual_whitelist"`: List of executable names (e.g., `["code.exe"]`) that should **never** be blurred.
* `"audio_whitelist"`: List of apps that should stay at full volume when in the background.
* `"ducking_volume"`: (0.0 to 1.0) The volume level for "non-focused" background audio.

---

## ❓ FAQ

**Q: The tutorial text is stuck on my screen!**
A: Press **Ctrl + Alt + T**. This dismisses the tutorial and tells the app you are ready. It will not show up again.

**Q: I want to see the tutorial again. How?**
A: Navigate to `%LOCALAPPDATA%/Tunnel Vision/` and delete the file named `tutorial.done`.

**Q: How do I know which app name to put in the whitelist?**
A: Most apps match their name in Task Manager (e.g., `chrome.exe`, `spotify.exe`). You can also check the Log output if running in Verbose mode.
