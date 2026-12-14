# Osiris

Save the last moments of a game on Windows without an overlay. Osiris runs in the notification area and keeps a rolling buffer on your drive.

**[Download Osiris for Windows x64](https://github.com/xAnkhh/osiris/releases/latest/download/Osiris-Setup-x64.exe)**

## Getting started

1. Run **Osiris-Setup-x64.exe** and choose Start menu or desktop shortcuts, or both. Setup installs Osiris for your account without administrator access.
2. Open **Osiris** from your shortcut. On a fresh install, Osiris starts buffering your primary display, app audio and microphone immediately. Click the tray icon to change these settings.
3. Press **Ctrl+Shift+F10** to save up to the last 30 seconds. Choose **Open clips** to see the files in your Videos\Osiris folder.

| Shortcut | Action |
| --- | --- |
| Ctrl+Shift+F10 | Save replay |
| Ctrl+Shift+F9 | Start or stop a full recording |
| Ctrl+Shift+F8 | Pause or resume a full recording |
| Ctrl+Shift+F11 | Mute or unmute the microphone |

The eye on the taskbar and tray opens while recording or buffering. A red dot indicates recording. Select a shortcut and press new keys to replace it. Clear removes it. Save changes to apply your edits.

Choose a display or exclude apps in settings. Closing the settings window leaves replay running. Turn replay off in the tray to stop buffering, or choose Quit to exit.

## Video and storage

Fresh installs use H.264 SDR video at 60 fps in MP4, with separate AAC tracks for apps and microphone. Some players select just one track. The replay buffer reuses disk space. Saved clips remain until you delete them or enable storage limits. Replay uses the GPU and writes to disk while enabled.

Osiris preserves custom save locations. Older files in Videos\Recorder stay there. To switch formats, choose Capture and video, apply Compact for editing, and save changes. A full recording uses an intermediate MKV, so leave room for both files during conversion.

## Compatibility

Requires Windows 10 or 11 x64 and compatible hardware video encoding. A current NVIDIA driver is recommended. Per-app audio needs Windows build 20348 or newer. Other GPU and editor combinations need further testing. If a game stutters in exclusive fullscreen, try borderless windowed mode.

## Updates

Osiris periodically checks this repository for stable releases. It verifies an RSA-signed manifest and the installer hash before installing on a clean quit. Close the settings window and choose Quit from the tray to apply a pending update. The next launch uses the new version. The signature is for the updater and does not provide Windows Authenticode signing. Automatic updates can be disabled under General.

If you used the original portable version, quit it and run Setup once to switch to the installer. Settings and clips stay in place. For a manual update or repair, close Osiris and run the latest installer again. To remove Osiris, use Windows Settings > Apps > Installed apps.

The Windows package includes replaceable FFmpeg shared libraries under the LGPL v3. See FFmpeg-LICENSE.txt and Notices.txt for credits and source locations.
