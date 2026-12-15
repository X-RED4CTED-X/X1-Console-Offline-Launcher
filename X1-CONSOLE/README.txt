X1-CONSOLE / X-RED4CTED-X Gaming(TM)
Build X1.2 / private offline mission testing. Read LICENSE.txt before use.

1. Extract the entire package to a writable local folder. Keep the EXE and SIG together.
2. Put complete console mission folders in XMISSIONSX, for example:
   XMISSIONSX/dayzOffline.chernarusplus
   XMISSIONSX/dayzOffline.enoch
   XMISSIONSX/dayzOffline.sakhal
   XMISSIONSX/dayzOffline.nasdara
   Other folder prefixes are supported; the final .world suffix must match.
   X1-CONSOLE automatically recognizes offline-mode folders and gives them the
   standard XOffline_MapX.<world> name. Chernarus and Livonia folder suffixes
   are recognized as ChernarusPlus and Enoch. Mission file contents stay intact.
   Conflicting folders are never merged or overwritten. One complete mission
   per map is shown, with a clear notice when extra folders were preserved.
3. Open LAUNCH.exe. Send its device code to X-RED4CTED-X Gaming, then paste the key
   provided by the owner. The key is for this Windows installation only.
   No init.c or BAT file is required in these console map folders. Startup is
   embedded in the signed launcher and prepared only in its disposable runtime.
4. Click a map card to launch its mission directly. Installed DayZ is detected from Steam.
   If it is not detected, select the installed DayZ_x64.exe once.

BACKSPACE = free camera on/off. WASD + mouse = fly/look. Q/Z = up/down. SHIFT = fast.
Y = god mode on. Press Y again = off. Starts off. No menu.
ON restores and maintains health, blood, shock, food, water and stamina; keeps
temperature safe and clears bleeding/disease agents. The survival indicators
are green while ON. A persistent GOD MODE ON marker confirms protection; OFF
shows briefly and stops stat maintenance, restoring the previous damage setting.
M = map. Double-click a destination to teleport. M, Esc or X closes the map.
ESC = map-launcher device, limited to the four installed official maps.
Choose a tile to close the current test and launch that map. RESTART starts a fresh
test of this map; LAUNCHER returns to X1-CONSOLE. No character/gear transfer is performed.
Freecam returns to the original player position. Normal inventory/settings remain.

Current official maps: Chernarus, Livonia, Sakhal, Nasdara.
The in-game map launcher uses two columns, with scrolling retained for expansion.
Future mission suffixes are recognized when the matching DLC directory is present
inside the installed game and its PBOs have DayZ signature sidecars. Workshop paths
and third-party mod selections are never searched or mounted.
The corresponding official PC game/DLC files must be installed to render the map.
This Windows program does not run on Xbox or PlayStation.

Drop-file originals are never edited. X1-CONSOLE prepares a temporary mission copy and
supplies its own minimal internal init.c. Your dropped init.c is not executed. XML, JSON,
environment and other mission data are copied as supplied. Native gameplay JSON,
CE and spawn-gear presets are loaded. No automatic repair, extraction, editors,
Workshop mounting, Bob, companion, agents, player-transfer or helper service runs.
Old core/AI/helper/mod/cache/storage directories are excluded from preparation.

Exit DayZ normally to return to X1-CONSOLE. Temporary test-world storage is removed after
the game exits, so changes to mission inputs are tested fresh on the next launch.
Engine logs and license data remain in Data/Profiles and Data. Original mission
files and the full X4 installation are not changed. Do not run two DayZ sessions.

The loading screen uses the approved stencil map title and console subtitle, with
the original corporate banner. Loading colors follow real engine progress.
Day speed and night factor use console server behavior: night speed equals day
speed multiplied by night factor. Defaults are 6 and 1; actual daylight/night
durations depend on the terrain and calendar date. Values persist between launches.

This lightweight package contains no map/mission data or DayZ engine binaries.
Any unsupported custom assets referenced by mission files must be removed by their
author; X1-CONSOLE deliberately does not load Workshop mods.





