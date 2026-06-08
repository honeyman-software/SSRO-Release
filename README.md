# SCUM Server Relay Overlay

**SCUM Server Relay Overlay** is a lightweight Windows overlay for SCUM servers using the HMG Software SCUM Server Relay public feed.

It displays live server information such as:

- Server time
- Day/night cycle
- Next sunrise or sunset
- Online player count
- Feed health/status

This overlay is designed for players who want a small in-game clock-style widget while playing SCUM.

## Download

Download the latest installer from this repository's **Releases** page.

Current public alpha installer:

```text
SCUM-Server-Relay-Overlay-Setup-v0.1.2-alpha-fix8.exe
```

## Requirements

- Windows 10 or Windows 11
- Internet connection
- A SCUM Server Relay public feed URL

The overlay is built as a self-contained Windows app, so players should not need to install .NET separately.

## Default Feed

The overlay currently defaults to:

```text
http://sappershideout.com:8787/status.json
```

Server owners can use their own public SCUM Server Relay feed URL if available.

## How to Install

1. Download the installer `.exe` from the Releases page.
2. Run the installer.
3. Launch **SCUM Server Relay Overlay**.
4. The overlay will appear as a small floating server clock.
5. A tray icon will appear near the Windows clock.

## How to Use

The overlay can be moved around the screen by dragging it.

You can resize it by grabbing the bottom-right corner of the overlay. The resize handle is invisible so the overlay keeps a clean in-game style.

Right-click the tray icon to access:

- Open Control Panel
- Show Overlay
- Hide Overlay
- Refresh Now
- Open Settings File
- Exit

## Control Panel Options

The Control Panel allows you to change:

- Public Feed URL
- Poll interval
- Opacity
- Scale
- Always-on-top mode
- Show in taskbar
- Start hidden
- Lock position
- Click-through mode
- Layout mode

Available layout modes:

- Combined
- Sundial Only
- Mini Clock

## Click-Through Mode

Click-through mode lets mouse clicks pass through the overlay to the game.

This is useful when placing the overlay over SCUM gameplay or inventory screens.

Important: once click-through mode is enabled, you may not be able to click the overlay directly. Use the Windows tray icon to reopen the Control Panel or turn click-through mode off.

## Best SCUM Display Mode

The overlay works best with SCUM running in:

```text
Borderless Windowed
```

or:

```text
Windowed Fullscreen
```

Exclusive fullscreen may hide desktop overlays depending on system settings.

## Uninstall

To uninstall:

1. Right-click the tray icon.
2. Choose **Exit**.
3. Open Windows Settings.
4. Go to **Apps**.
5. Uninstall **SCUM Server Relay Overlay**.

Newer installers attempt to close the overlay automatically during uninstall.

## Privacy and Safety

This overlay is read-only.

It does not control the SCUM server, Discord, webhooks, admin tools, or server settings.

It only reads public status data from a SCUM Server Relay public feed.

## Project

Built by **HMG Software** for Sapper's Hideout and SCUM Server Relay users.