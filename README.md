# pr-mortar-calc

Mortar calculator for Project Reality: BF2. Works in a desktop or mobile browser.

**Open online:** https://motya-the-nomad.github.io/pr-mortar-calc/

## Quick start

1. Open the calculator and choose where the maps come from:
   - **Load maps online**: nothing to download, needs internet.
   - **Select local map pack**: use a ZIP file from [Releases](../../releases). Do not unpack it.
   - **Use previous map pack**: reopens your last ZIP file (Chrome and Edge only).
2. Pick a map from the list.
3. Place the mortar (green) and the target (red).
4. Read the firing data in the top bar.

## Controls

| Action | Desktop | Phone / tablet |
|---|---|---|
| Place mortar | Left click | Put the spot under the crosshair, press the green button |
| Place target | Right click | Put the spot under the crosshair, press the red button |
| Zoom | Mouse wheel or Numpad `+` / `-` | Pinch with two fingers |
| Move the map | Zoom out and zoom in on another spot | Drag with one finger |

## Firing data

| Value | Meaning |
|---|---|
| **Deflection** | Compass direction to the target, degrees |
| **Range** | Distance to the target, meters |
| **Barrel Elevation** | Mortar elevation, mils |
| **Height** | Target height relative to the mortar, meters |

- **Height Offset**: a manual correction in meters. Use a positive value if the target is higher than the ground (for example, on a roof), a negative value if it is lower.
- **Out of range**: the target cannot be reached (about 1500 m on flat ground).
- **NO HEIGHT DATA**: heights for this map could not be read, so the ground is treated as flat.

## Settings (gear icon)

Interface, cursor and marker size, mortar range circle, line to target, and rounding of results (on by default).

## Offline use and modification

1. Download `index.html` from this repository and a map pack from [Releases](../../releases).
2. Open `index.html` in a desktop browser. No installation needed.
3. Press **Select local map pack**.

You can edit `index.html` in any text editor.

## Troubleshooting

- **Cannot find the file on Android:** look in the **Downloads** folder.
- **"This is not a ZIP archive" or "No maps found":** download a map pack from Releases, not "Source code".
- **The archive does not open:** update your browser.
- **The old version of the page is shown:** press `Ctrl+F5`.

## Credits

Based on pr-am by Xembie (MIT License). Page by S0pr0mmat (motya_the_nomad).
The full license text is at the top of `index.html`.

This is an unofficial fan-made tool.
