# Tunnel Vision: User Guide & Help

Tunnel Vision is a lightweight productivity tool designed to eliminate multi-monitor and visual distractions. By shrouding inactive displays and background apps in a customizable blur or solid color, ducking background audio, and providing physical visual cues, it keeps your focus exactly where it needs to be. 

**Privacy First:** Tunnel Vision is 100% local. There is no cloud, no network connectivity, and your data never leaves your machine.

---

## 📥 Installation & Trusting the App

Because Tunnel Vision interacts with low-level Windows APIs to manage windows, graphics (GPU acceleration), and audio, you may encounter system warnings during installation.

### 1. Windows SmartScreen
When running the installer, you might see a blue window stating **"Windows protected your PC."**
* **The Fix:** Click **"More info"** and then select **"Run anyway."**
* **Why:** This occurs because the application is an indie tool not signed with an expensive Microsoft EV certificate. The app is safe, local, and transparent.

### 2. Antivirus Warnings
Some security software flags "Global Hooks" (which we use to detect which app is active). 
* **The Fix:** If the app is blocked, add `tunnel_vision.exe` and `tunnel_vision_host.exe` to your antivirus **Exclusion List**.

---

## ⌨️ Global Keyboard Shortcuts

These hotkeys work anywhere in Windows while Tunnel Vision is running. 

*Note: These are the **default** shortcuts. You can now customize all keybinds in the Settings menu to fit your workflow.*

| Default Shortcut | Action | Description |
| :--- | :--- | :--- |
| **Ctrl + Alt + T** | **Global Toggle** | Enables or Disables both the Visual Shroud and Audio ducking entirely. |
| **Ctrl + Alt + V** | **Toggle Visuals** | Turns the visual shroud on or off independently. |
| **Ctrl + Alt + A** | **Toggle Audio** | Turns audio volume ducking on or off independently. |
| **Ctrl + Shift + V** | **Temp Visual Pass** | Grants the *active* app a temporary pass. It stays completely clear until the app is closed. |
| **Ctrl + Shift + A** | **Temp Audio Pass** | Grants the *active* app a temporary audio pass. It won't be ducked in the background until the app is closed. |

---

## 🖱️ System Tray Menu & UI

Tunnel Vision is designed to be invisible. There is no clunky main window to get in your way. Everything is managed via the **TV Icon** in your system tray (bottom-right taskbar near the clock). Right-click the icon to access:

* **Enable/Disable:** Quick toggle for the current session.
* **Settings:** Opens the configuration interface.
    * **App Dropdown Selector:** Easily select active applications from a dropdown menu to add them to your Permanent Visual or Audio Whitelists (no more typing executable names!).
    * **Keybind Configuration:** Rebind your global shortcuts.
* **Exit:** Fully closes the application and frees up memory.

---

## ⚙️ Advanced Customization

For ultimate control, you can customize the aesthetic and behavior of your focus environment via the Settings menu (or by editing the underlying `config.json`). The app reloads changes instantly upon saving.

### Key Parameters:
* **Focus Opacity / Blur:** Adjust how dark or blurry the inactive areas should be (e.g., `0.0` to `1.0`).
* **Shroud Color:** Use any Hex code (e.g., `#000000` for pure black, `#1a1a2e` for midnight blue) for the background tint.
* **Ducking Volume:** Set the exact volume level (e.g., `0.1` for 10%) for non-focused background audio.
* **Visual Whitelist:** Apps that should **never** be blurred, even when in the background.
* **Audio Whitelist:** Apps (like Spotify) that should stay at 100% volume when in the background.

---

## 🧠 Core Features Explained

### The "Nudge" Pulse
To prevent "zombie scrolling," Tunnel Vision monitors your activity. If you click into an app that isn't on your whitelist (like a distracting social media site on a side monitor), you have **30 seconds** to finish your thought. After 30 seconds, the screen will pulse a soft, warning red. This physical cue breaks the dopamine loop and reminds you to return to your focused task.

### Ultrawide & Multi-Monitor Support
Whether you use vertical monitors, horizontal layouts, or massive ultrawides, Tunnel Vision adapts seamlessly. If you are focused on a minimized or windowed application on a large ultrawide, the app will keep that specific window clear while smartly shrouding the rest of your desktop background and adjacent windows.

---

## ❓ Frequently Asked Questions (FAQ)

**Q: I launched the app, but nothing happened. Where is it?**  
A: Tunnel Vision has no traditional UI to prevent adding to your screen clutter. It runs silently in the background. Look for the "TV" icon in your System Tray (bottom right) or press `Ctrl + Alt + T` to activate it.

**Q: The tutorial text is stuck on my screen!**  
A: Press **Ctrl + Alt + T**. This dismisses the tutorial and tells the app you are ready. It will not show up again.

**Q: I want to see the tutorial again. How?**  
A: Navigate to `%LOCALAPPDATA%/Tunnel Vision/` and delete the file named `tutorial.done`.

**Q: I work on an ultrawide monitor. Will it black out my whole screen if my app isn't maximized?**  
A: No! Tunnel Vision creates a "Spotlight Effect." It isolates the exact dimensions of your active window and shrouds the rest of the screen behind it, making it perfect for ultrawide users who tile their windows.

**Q: How do I stop the red "Nudge" pulse when I'm doing valid research?**  
A: If you need to use a browser for research without being nudged, simply make that window active and press `Ctrl + Shift + V` to give it a Temporary Visual Pass. It will bypass the nudge timer until you close the app.

**Q: My background music keeps getting quiet when I click into Word/VSCode. How do I stop this?**  
A: This is the Smart Audio Ducking feature. To keep your music playing at full volume, open Settings from the System Tray, use the Dropdown Selector to find your music app (e.g., Spotify, Chrome), and add it to your **Audio Whitelist**. Alternatively, use `Ctrl + Alt + A` to toggle Audio Ducking off globally.

**Q: Does this app record my screen or track my data?**  
A: Absolutely not. Tunnel Vision is 100% local and lightweight. It requires no network connection, does not phone home, and does not track your data. The only files it reads or writes are your local configuration and error logs.

**Q: My games are minimizing or stuttering when I alt-tab!**  
A: Tunnel Vision uses GPU acceleration for the shroud. If you are gaming, it is highly recommended to globally disable Tunnel Vision (`Ctrl + Alt + T`) or add your game executable to the Visual Whitelist to prevent the shroud from rendering over your game.

**Q: Where can I find hex codes for custom shroud colors?**  
A: You can use any standard hex color picker! A simple way is to search [Google Color Picker](https://www.google.com/search?q=color+picker), find a color you like, copy the HEX code (including the `#`), and paste it into your Settings.
