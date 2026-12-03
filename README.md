# Windows XP Sound Theme for KDE Plasma

![Assisted by Gemini](https://img.shields.io/badge/Assisted%20by-Gemini-4285F4?style=flat&logo=googlegemini&logoColor=white)

Classic Windows XP system sound theme converted to Ogg Vorbis (`.oga`) and mapped to the Freedesktop / KDE Plasma `ocean` sound theme specification.

## Features

- **21 Classic Windows XP System Sounds** converted cleanly into high-quality `.oga` format.
- **Full KDE Plasma / Freedesktop Compatibility** using the `ocean` sound theme naming scheme and symlinks (`bell.oga`, `dialog-error-critical.oga`, `complete-media-burn.oga`, `message-sent-instant.oga`, and `theme-demo.oga`).
- **Seamless Fallback:** Inherits missing events directly from the default `ocean` theme (`Inherits=ocean`).

## Included Sounds

| Freedesktop / Ocean Event | Original Windows XP Sound |
| :--- | :--- |
| `desktop-login.oga` | Windows XP Startup |
| `desktop-logout.oga` | Windows XP Shutdown |
| `service-login.oga` (`theme-demo.oga`) | Windows XP Logon Sound |
| `service-logout.oga` | Windows XP Logoff Sound |
| `dialog-error.oga` (`dialog-error-critical.oga`) | Windows XP Critical Stop |
| `dialog-error-serious.oga` | Windows XP Error |
| `dialog-warning.oga` | Windows XP Exclamation |
| `dialog-information.oga` | Windows XP Balloon |
| `bell-window-system.oga` (`bell.oga`) | Windows XP Default |
| `audio-volume-change.oga` | Windows XP Ding |
| `battery-caution.oga` | Windows XP Battery Low |
| `battery-low.oga` | Windows XP Battery Critical |
| `trash-empty.oga` | Windows XP Recycle |
| `completion-success.oga` (`complete-media-burn.oga`) | Windows XP Print complete |
| `completion-fail.oga` | Windows XP Hardware Fail |
| `device-added.oga` | Windows XP Hardware Insert |
| `device-removed.oga` | Windows XP Hardware Remove |
| `message-new-email.oga` | Windows XP Notify |
| `message-new-instant.oga` (`message-sent-instant.oga`) | Windows Notify (`notify.wav`) |
| `phone-incoming-call.oga` | Windows XP Ringin |
| `button-pressed.oga` | Windows XP Menu Command |

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/dhillsr1/kde-windows-xp-sound-theme.git
   ```
2. Copy the theme files into your local user sounds directory:
   ```bash
   mkdir -p ~/.local/share/sounds/windows-xp
   cp -a kde-windows-xp-sound-theme/index.theme kde-windows-xp-sound-theme/stereo ~/.local/share/sounds/windows-xp/
   ```
3. Open **System Settings** → **Appearance & Style** → **Colors & Themes** → **System Sounds**, select **Windows XP**, and click **Apply**.

## Uninstallation

Remove the theme directory from your local sounds folder and switch back to **Ocean** in System Settings:

```bash
rm -rf ~/.local/share/sounds/windows-xp
```

## Disclaimer & Note

All original Windows XP audio assets are the property of Microsoft Corporation. This repository is created strictly for personal desktop customization and nostalgia purposes.

> **Note:** This is my very first GitHub repository, created with the assistance of Gemini. Feel free to report any issues or suggest improvements if you spot any mistakes! :)
