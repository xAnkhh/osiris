# Osiris

**[Download here](https://github.com/xAnkhh/osiris/releases/latest)** · [Windows x64 installer](https://github.com/xAnkhh/osiris/releases/latest/download/Osiris-Setup-x64.exe)

Save the last moments of a game on Windows without an overlay. Osiris runs in the notification area and keeps a rolling buffer on your drive.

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

A two-note chime confirms a successful replay save. Under General, turn **Clip saved** on or off independently of recording and alert sounds. Existing users who muted all sounds can enable just the chime.

Choose a display or exclude apps in settings. Closing the settings window leaves replay running. Turn replay off in the tray to stop buffering, or choose Quit to exit.

## Video and storage

Fresh installs use H.264 SDR video at 60 fps in MP4, with separate AAC tracks for apps and microphone. Some players select just one track. The replay buffer reuses disk space. Saved clips remain until you delete them or enable storage limits. Replay uses the GPU and writes to disk while enabled.

Osiris preserves custom save locations. Older files in Videos\Recorder stay there. To switch formats, choose Capture and video, apply Best for editing, and save changes. A full recording uses an intermediate MKV, so leave room for both files during conversion.

If the buffer drive is almost full, Osiris can temporarily buffer in RAM. The automatic buffer uses up to 512 MB, scaled down according to free and installed memory. Active segments and saves use additional memory. Clips may be shorter when memory is limited. Save your replay when prompted before Osiris switches back to disk and clears the buffer.

For editing, choose H.264 and leave **Smaller buffer (HEVC)** off. The optional HEVC buffer reduces storage at the cost of GPU conversion on save. If conversion fails, Osiris tries to save the original HEVC clip and alerts you.

## Compatibility

Requires Windows 10 or 11 x64 and compatible hardware video encoding. A current NVIDIA driver is recommended. Per-app audio needs Windows build 20348 or newer. Other GPU and editor combinations need further testing.

**Play in borderless windowed mode.** In exclusive fullscreen, some games lose part of their frame rate while Osiris records or buffers (Rocket League's 1% lows dropped by about a third in testing). Borderless showed no measurable loss.

## Updates

Osiris periodically checks this repository for stable releases. It verifies an RSA-signed manifest and the installer hash before installing on a clean quit. Close the settings window and choose Quit from the tray to apply a pending update. The next launch uses the new version. The signature is for the updater and does not provide Windows Authenticode signing. Automatic updates can be disabled under General.

If you used the original portable version, quit it and run Setup once to switch to the installer. Settings and clips stay in place. For a manual update or repair, close Osiris and run the latest installer again. To remove Osiris, use Windows Settings > Apps > Installed apps.

The Windows package includes replaceable FFmpeg shared libraries under the LGPL v3. See FFmpeg-LICENSE.txt and Notices.txt for credits and source locations.
