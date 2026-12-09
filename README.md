<div align="center">
  <h1>CnC-TA Tunnel Range</h1>
  <p><strong>Tunnel range visualisation and alliance OFF analysis for Command & Conquer: Tiberium Alliances</strong></p>
  <p>
    <img src="https://img.shields.io/badge/version-0.2.52-blue" alt="Version 0.2.52">
    <img src="https://img.shields.io/badge/languages-DE%20%7C%20EN%20%7C%20ES%20%7C%20FR-2ea44f" alt="Languages: German, English, Spanish and French">
    <img src="https://img.shields.io/badge/userscript-Tampermonkey-orange" alt="Userscript">
    <img src="https://img.shields.io/badge/license-Harzi%20Free%20Use%20License-noncommercial-blue" alt="Harzi Free Use License: non-commercial">
  </p>
</div>

**CnC-TA Tunnel Range** is a userscript that visualises tunnel ranges on the world map and evaluates how nearby alliance bases contribute to tunnel activation. It combines a map overlay with an in-game control panel and an OFF analysis for each configured tunnel.

> **Current status — v0.2.52:** This is an active development/diagnostic version. The script can identify outposts inside tunnel ranges, but it does **not yet prove which tunnel originally spawned an outpost** when ranges overlap. Such outposts are therefore marked neutrally instead of being assigned to one tunnel without evidence.

---

## Features

### Tunnel and range visualisation

- Display the **7-field tunnel spawn range** around each configured tunnel.
- Optional transparent fill for the tunnel range.
- Switch to visualise **U-weapon ranges of 8, 10 and 12 fields**.
- Give each configured tunnel its own range colour.
- Show a coordinate crosshair with field markings around the tunnel.
- Add tunnels either by entering world coordinates or by selecting a map tile directly.
- Enable, disable, remove, show or hide configured tunnel ranges individually.

### Outpost detection and labels

- Scan the 7-field range for NPC camps with **CampType 3** (outposts).
- Ordinary camps (for example CampType 2) are excluded from the outpost list.
- Optionally show an in-game map label for each detected outpost, including its level to two decimal places.
- Outposts found in the range of more than one enabled tunnel receive a **neutral grey label**. This indicates an ambiguous range match; it is not a confirmed origin assignment.

### Alliance activation analysis

For every enabled tunnel, the script evaluates alliance bases within a 4-field radius:

- Retrieves the alliance member list and the members' public base information through the game's client interface.
- Loads nearby alliance bases to read their actual OFF level.
- Uses the tunnel level and the server's configured POI activation-level difference to calculate the required OFF. If that setting cannot be read, the script falls back to a difference of 6.
- Each qualifying base contributes 20 percentage points, up to a maximum of **100% (five bases)**.
- Calculates the average OFF of the five strongest qualifying bases (or fewer, if fewer qualify).
- Displays the bases in a per-tunnel list with status markers:
  - `★` — included in the five strongest qualifying bases
  - `✓` — meets the required OFF
  - `×` — OFF is too low
  - `?` — OFF could not be retrieved
- Clicking a base coordinate in the list centres the map on that position.
- OFF data can be refreshed manually from the panel.

### Panel and usability

- Integrated entry in the game's **Scripts** menu.
- Draggable control panel; its screen position is remembered.
- Interface available in **German, English, Spanish and French**.
- Settings such as range mode, transparent fill, outpost labels, coordinate crosshair and initial OFF-list visibility are saved locally in the browser.

---

## Screenshots

The screenshots below are stored in the repository root and are displayed directly from those files.

### 1. Script menu entry

The script registers **Tunnel Spawn Range** in the in-game Scripts menu.

![Tunnel Spawn Range in the in-game Scripts menu](Screenshot_1.png)

### 2. Control panel and settings

The panel provides coordinate entry, map selection, range modes and display options.

![Tunnel Spawn Range control panel](Screenshot_2.png)

### 3. Selecting a tunnel directly on the map

Activate the map-selection button and click the desired map tile to add a tunnel.

![Selecting a tunnel by clicking a map tile](Screenshot_3.png)

### 4–6. Additional in-game views

Further examples of the map display and script in use:

| | |
|:---:|:---:|
| ![Additional in-game view 4](Screenshot_4.png) | ![Additional in-game view 5](Screenshot_5.png) |
| ![Additional in-game view 6](Screenshot_6.png) | |

---

## Installation

### Requirements

- A browser with a userscript manager such as **Tampermonkey**.
- Access to **Command & Conquer: Tiberium Alliances**.
- An active alliance is required for the alliance OFF analysis. Range drawing and outpost scanning can be used independently of that analysis.

### Install from this repository

The userscript file must be present in the repository root for the direct installation and automatic update links to work. The intended filename is:

`CnC-TA-Tunnel-Range.user.js`

After that file has been uploaded to the `main` branch, open this raw file URL in the browser:

```text
https://raw.githubusercontent.com/Harzi66/CnC-TA_Tunnel-_Range/main/CnC-TA-Tunnel-Range.user.js
```

Tampermonkey should offer to install the script. Future updates can then be delivered through the script's `@updateURL` and `@downloadURL` metadata.

### Manual installation

1. Open Tampermonkey and choose **Create a new script**.
2. Replace the editor contents with the complete contents of `CnC-TA-Tunnel-Range.user.js`.
3. Save the script and reload the game page.
4. Open the game's **Scripts** menu and select **Tunnel Spawn Range**.

---

## How to use

1. Open **Scripts → Tunnel Spawn Range** in the game.
2. Add a tunnel by entering its coordinates in `X:Y` format and pressing `+`, or use **Place tunnel directly on map** and click the desired tile.
3. The script draws the selected range around the tunnel. Each tunnel can be enabled or disabled independently.
4. Choose between **Tunnel Range (7 fields)** and **U-Weapon Range (8 / 10 / 12 fields)**.
5. Use the checkboxes to control the transparent fill, outpost labels, OFF base list on startup and coordinate crosshair.
6. Press the refresh button (`↻`) to refresh outpost detection and alliance OFF data.
7. Use **Range – Show/Hide** to toggle the overlay, or **Stop script** to stop the current runtime and clear the configured tunnels for that session.

---

## Important notes and current limitations

- **Outpost origin is not yet determined.** A detected outpost is currently associated with every enabled tunnel whose 7-field range contains it. If more than one tunnel range contains the same outpost, the label is neutral grey.
- This is intentional: distance alone is not treated as proof of the actual spawning tunnel.
- The configured tunnel coordinates are currently held for the active game session; they are not saved as a persistent tunnel list.
- Display settings and the panel position are saved locally in the browser.
- OFF analysis depends on the game client returning alliance member, public base and OFF data. Missing or failed data is shown as incomplete instead of being treated as a valid OFF value.
- The U-weapon mode visualises the 8-, 10- and 12-field ranges; it does not calculate weapon damage or execute attacks.
- Version 0.2.52 includes additional object-structure diagnostics used during the ongoing investigation of outpost origin data. Diagnostic messages may appear in the browser console.

## Technical details

| Item | Value |
|---|---|
| Script name | CnC-TA Tunnel Range |
| Current version | `0.2.52` |
| Author | **Harzi66** |
| Repository | [Harzi66/CnC-TA_Tunnel-_Range](https://github.com/Harzi66/CnC-TA_Tunnel-_Range) |
| Game URL match | `https://*.alliances.commandandconquer.com/*/index.aspx*` |
| Userscript grants | `none` |
| Interface languages | German, English, Spanish, French |

The script uses the game's own ClientLib and communication interface for alliance and base information. It does not require a separate third-party API service.

## Support and feedback

For bug reports, suggestions or questions, please use the repository's [GitHub Issues](https://github.com/Harzi66/CnC-TA_Tunnel-_Range/issues).

Please include the script version, browser/userscript-manager details and relevant console messages when reporting a problem. Remove player names or other information that you do not want to share publicly.

## Author and licence

Created and maintained by **Harzi66**.

**No open-source licence has currently been specified for this repository.** The source code is publicly viewable, but public visibility alone does not grant permission to modify, redistribute or publish modified versions. Please contact the author for permission until an explicit licence is added.

---

<div align="center">
  <sub>CnC-TA Tunnel Range · Developed by Harzi66 · Version 0.2.52</sub>
</div>


