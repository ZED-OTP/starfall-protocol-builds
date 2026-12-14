# Starfall Protocol (playtest builds)

A 2D survivors-like roguelite with loot-driven buildcrafting, for Windows, macOS, Linux and Android. Move and dash through an
ever-growing swarm while your weapons fire on their own; every level-up and every decrypted item reshapes the build. Survive 15 minutes, beat the
boss and extract with your Cipher Caches. Play as the Bulwark or the Specter, in the Orbital Yard, the Cinder Foundry or the Shattered Meridian.

This is an early playtest build. Feedback is very welcome.

## Download

Get the latest build from **[Releases](../../releases/latest)**:

**Windows** (10/11, 64-bit): download `StarfallProtocol-windows.zip`, unzip it anywhere and run `StarfallProtocol.exe`.
The game is not code-signed, so Windows SmartScreen may warn you: click **More info → Run anyway**.

**macOS** (11 Big Sur or newer; Apple Silicon M1/M2/M3/M4 and Intel): download `StarfallProtocol-macos.zip`, unzip it
and move `Starfall Protocol.app` to Applications. The app isn't registered with Apple, so the first launch is blocked:
1. Double-click the app and close the warning ("Apple could not verify…").
2. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to Starfall Protocol.
3. Confirm with **Open** (and your password if asked). After that it opens normally.

**Linux** (64-bit, x86; in builds after 0.3.2): download `StarfallProtocol-linux.zip`, unzip it and run
`StarfallProtocol.x86_64`. If it does not start, make it executable first: `chmod +x StarfallProtocol.x86_64`.
The build is tested by starting it on Ubuntu; other distributions should work but are untried.

**Android** (64-bit phones and tablets): on the device, download `StarfallProtocol-android.apk` and open it.
1. Android asks once to allow installs from your browser or file manager: tap **Settings**, allow it, and go back.
2. Tap **Install**. If Play Protect says it doesn't recognise the developer, choose **Install anyway**.
3. Later versions install over the old one and keep your save.

The Android version is a first test build. It plays in landscape with touch controls, or with a controller.

Your save is stored in `%APPDATA%\Godot\app_userdata\Starfall Protocol\` (Windows),
`~/Library/Application Support/Godot/app_userdata/Starfall Protocol/` (macOS) or
`~/.local/share/godot/app_userdata/Starfall Protocol/` (Linux).

## Controls

| Action | Keyboard / mouse | Controller | Touch |
|---|---|---|---|
| Move | WASD / arrow keys | Left stick | Drag anywhere on the left half |
| Dash | Space | A | Dash button, bottom right |
| Ultimate: Siege Dome or Last Rite Volley (when charged) | E | Y | Ultimate button, above dash |
| Pick a level-up card | 1 / 2 / 3 or click | D-pad + A | Tap the card |
| Reroll / Banish / Skip | Q / B / Tab | X / Y / LB | Tap the button |
| Pause, settings | Esc | Back | Pause button beside the timer, or Android back |
| Fullscreen on / off | F11 | (Settings → Display) | Always fullscreen |
| Return to the hub (run end) | R | Start | Tap the summary |
| Lock an item (hub) | L | Y | Tap the lock |

Pick your class beside Deploy in the hub, and your destination on the Deploy screen. Dash, Ultimate and Move can be
rebound in Settings.

Weapons, grenade and melee fire automatically. See [CHANGELOG.md](CHANGELOG.md) for what changed in each build.

## Reporting a bug or crash

The game writes a log of every session. After a bug or crash, open this folder. On Windows, paste it into the Explorer
address bar:

```
%APPDATA%\Godot\app_userdata\Starfall Protocol\logs
```

On macOS, in Finder choose **Go → Go to Folder…** and paste:

```
~/Library/Application Support/Godot/app_userdata/Starfall Protocol/logs
```

On Linux the folder is:

```
~/.local/share/godot/app_userdata/Starfall Protocol/logs
```

On Android the log is inside the app's private storage, so for now describe what happened in the issue instead.

`godot.log` is the latest session, and the timestamped files are older ones (the 10 newest are kept). Attach the log of
the session with the problem to an [issue](../../issues), with a line on what you were doing. The log holds the
build version, your OS, CPU and graphics card, each run's map seed, level-up picks and how the run ended, plus any
errors. A crash report can also show the folder the game runs from, which may include your user name.

## Feedback

Open an [issue](../../issues) or tell me directly. Most useful: what confused you in the first minute, why you died,
and whether you wanted another run.

## Credits

Made with [Godot Engine](https://godotengine.org) 4.6 (MIT, see `licenses/Godot-LICENSE.txt`). Font: Space Grotesk, SIL Open Font License 1.1
(see `licenses/`).
