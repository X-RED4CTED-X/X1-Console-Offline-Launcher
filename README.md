# X1-CONSOLE â€” X1.2.2

Licensed Windows launcher for private offline DayZ mission testing.

## Download and start

[Download the current package](https://github.com/X-RED4CTED-X/X1-Console-Offline-Launcher/releases/download/v1.2.2/X1-CONSOLE-X1.2.2.zip), extract the ZIP, then open `X1-CONSOLE/LAUNCH.exe`.
Keep `LAUNCH.exe` and `LAUNCH.exe.sig` together. DayZ and the relevant DLC must be installed separately. Supply your own complete mission folders inside `XMISSIONSX`.

Activation and support: https://discord.gg/2fD37Wmngu

## Desktop icon with two choices

Create a desktop shortcut to `LAUNCH.exe`. In its Properties, append ` --desktop-menu` after the quoted executable path in Target. Keep the X1 folder in place while using this shortcut.

The stamp shortcut opens the included choice panel:

- **Open Launcher** starts X1 or restores the existing instance.
- **Mission Files** opens the real mission folder for editing or FTP use.
- The PlayStation stamp closes the choice panel.
- **Hide X1 folder** hides the installation folder when checked; clear it to make the folder visible again. The panel reads the current folder state whenever it opens. Nothing is deleted or moved.

The shortcut is separate from the program folder. Deleting the shortcut does not delete the installation, missions or saves. If you move the installation, update the shortcut target and Start in path.

## Verify a fresh download

Close DayZ and every running X1 window first. Move or retain your previous installation as a backup, then extract this download into a separate writable folder and open its own `LAUNCH.exe`. A fresh copy needs activation. Moving an existing complete installation retains its Data folder and license.

Do not copy your previous Data folder into the fresh copy if you want to test the first-run activation process. Keep any mission files and saves you want to retain safely in the old installation.

## This build

X1.2.2 includes the branded desktop choice panel, PlayStation stamp executable icon, persistent native night-lighting presets, and the current map-menu/controller updates. The selected lighting preset takes effect at the next map launch. Physical Bluetooth control parity still requires in-game acceptance testing.

The proposed animated intro and audio are not installed in this release.

## License and updates

This is the licensed recipient package, not an open-source release. The existing device-bound offline activation and private-testing license apply. See `X1-CONSOLE/LICENSE.txt`.

Updates use one replacement download. No automatic updater is included. No activation keys, owner tools, private signing keys, game files, maps or saves are included.
