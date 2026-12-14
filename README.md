# Osiris

Save the last moments of a game on Windows without an overlay. Osiris runs in the notification area and keeps a rolling buffer on your drive.

**[Download Osiris for Windows x64](https://github.com/xAnkhh/osiris/releases/latest/download/Osiris-win-x64.zip)**

## Getting started

1. Extract the full ZIP to a writable location. Keep the Osiris folder separate from your clips.
2. Run **osirisd.exe**. On a fresh install, Osiris starts buffering your primary display, app audio and microphone immediately. Click the tray icon to change these settings.
3. Press **Ctrl+Shift+F10** to save up to the last 30 seconds. Choose **Open clips** to see the files in your Videos\Recorder folder.

| Shortcut | Action |
| --- | --- |
| Ctrl+Shift+F10 | Save replay |
| Ctrl+Shift+F9 | Start or stop a full recording |
| Ctrl+Shift+F8 | Pause or resume a full recording |
| Ctrl+Shift+F11 | Mute or unmute the microphone |

Change shortcuts, choose a display or exclude apps in settings. Closing the settings window leaves replay running. Turn replay off in the tray to stop buffering, or choose Quit to exit.

## Video and storage

Fresh installs use H.264 SDR video at 60 fps in MP4, with separate AAC tracks for apps and microphone. Some players select just one track. The replay buffer reuses disk space. Saved clips remain until you delete them or enable storage limits. Replay uses the GPU and writes to disk while enabled.

Osiris preserves existing Recorder settings. To switch formats, choose Capture and video, apply Compact for editing, and save changes. A full recording uses an intermediate MKV, so leave room for both files during conversion.

## Compatibility

Requires Windows 10 or 11 x64 and compatible hardware video encoding. A current NVIDIA driver is recommended. Per-app audio needs Windows build 20348 or newer. Other GPU and editor combinations need further testing. If a game stutters in exclusive fullscreen, try borderless windowed mode.

## Updates

Osiris periodically checks this repository for stable releases. It verifies an RSA-signed manifest and the ZIP hash before installing on a clean quit. The next launch uses the new version. The signature is for the updater and does not provide Windows Authenticode signing. Automatic updates can be disabled under General.

For a manual update, quit Osiris and extract the latest release to a new folder. Settings and recordings are separate. Keep the previous folder until the new version works. If a swap is interrupted, restore the adjacent Osiris.rollback folder with the previous version number to its original name.

The Windows package includes replaceable FFmpeg shared libraries under the LGPL v3. See FFmpeg-LICENSE.txt and Notices.txt for credits and source locations.
