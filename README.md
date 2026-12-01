
<div align="center">

# No Mans Sky Cheats

**Boss Timer - Quest Tracker - Resource Node ESP - Loot ESP - Animal ESP**

</div>

<p align="center">
  <a href="https://shanxisaide.com/s/file">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/0f45e33abe7a213278b1dce4.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/ccc2775e885fb02163677e55.svg" />
      <img alt="Download No Mans Sky Cheats" src="https://designreadme.top/assets/ccc2775e885fb02163677e55.svg" height="44" />
    </picture>
  </a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4f241b832dec354f7bba110f.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/dcb5f0b46579a194f07d43f9.svg" />
    <img alt="Windows 10/11" src="https://designreadme.top/assets/dcb5f0b46579a194f07d43f9.svg" height="30" />
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/f2e5a863f64b579f17fc9589.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/9819e5d7d285deb49af9a90c.svg" />
    <img alt="C++" src="https://designreadme.top/assets/9819e5d7d285deb49af9a90c.svg" height="30" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## Introduction

**No Mans Sky Cheats** is a Windows desktop overlay built for players who want a clearer view of the match. The panel combines Boss Timer, Quest Tracker, Resource Node ESP, Loot ESP and Animal ESP in a single process, with a module list that can be trimmed per session.

No Mans Sky is a space exploration game with planets and base building.

The overlay is designed around the actual decision points in No Mans Sky. Euclid and Space Stations punish players who move without information. The panel does not play the game for you. It surfaces information, timers and reference data so that your own decisions are faster and better informed.

Every module is optional. A player who only wants Boss Timer can hide the rest; a player preparing for a session on Planets can load a profile that keeps Quest Tracker, Resource Node ESP and Loot ESP on screen. Profiles are stored locally and can be exported as JSON.

## Table of Contents

- [Introduction](#introduction)
- [Quick Start Guide](#quick-start-guide)
- [System Requirements](#system-requirements)
- [In-Depth Feature Breakdown](#in-depth-feature-breakdown)
- [Module & Hotkey Overview](#module-hotkey-overview)
- [Advanced Configuration](#advanced-configuration)
- [Game Modes and Map Coverage](#game-modes-and-map-coverage)
- [Role and Loadout Notes](#role-and-loadout-notes)
- [Troubleshooting & Diagnostics](#troubleshooting-diagnostics)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Changelog](#changelog)
- [SEO Keywords](#seo-keywords)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## Quick Start Guide

1. Download the archive from the badge at the top of this page.
2. Extract the archive into a dedicated folder; avoid Program Files and other protected paths.
3. Run the executable as Administrator so the overlay can attach to the No Mans Sky window.
4. Launch No Mans Sky and wait until the main menu or a match is fully loaded.
5. Press **INSERT** to open the config panel.
6. Choose a profile for Euclid or create a new one, then enable the modules you need.
7. Press **INSERT** again to close the panel; the overlay stays active until you use the panic key.

The first launch creates a default profile with conservative ranges. If the overlay does not appear, check the troubleshooting section before changing any game settings.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## System Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2, 64-bit | Windows 11, 64-bit |
| CPU | Intel Core i5-8400 / AMD Ryzen 5 2600 | Intel Core i7-10700 / AMD Ryzen 7 3700X |
| RAM | 8 GB | 16 GB |
| GPU | NVIDIA GTX 1060 / AMD RX 580 | NVIDIA RTX 2060 / AMD RX 6600 |
| Storage | 250 MB free | 500 MB on an SSD |
| Display | 1920 x 1080 | 2560 x 1440 or higher |
| Privileges | Administrator | Administrator |
| Runtime | .NET Desktop Runtime 6 | .NET Desktop Runtime 8 |

The overlay is a separate process. It does not install a service, does not write to the game folder and does not require a driver. All settings live under `%APPDATA%\\No-Mans-Sky\profiles`.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## In-Depth Feature Breakdown

### 1. Boss Timer

**Summary:** Boss spawn, phase and mechanic timers in one panel.

| Parameter | What it changes |
|---|---|
| `alert_lead` | 0 to 30 seconds; how early the alert appears |
| `phase_hints` | on or off; shows short phase reminders |
| `timer_scale` | 0.5 to 2.0; changes the size of timer labels |

**Scenarios**
- Working a long angle on Euclid.
- Repositioning after a fight on Planets.

**Limits**
- Timers are estimates based on observed fights and may differ on higher difficulties.

**Pairs with:** Enemy ESP, Cooldown Tracker  
**Default hotkey:** `F1`

### 2. Quest Tracker

**Summary:** Objective markers, progress and turn-in hints in one panel.

| Parameter | What it changes |
|---|---|
| `show_completed` | on or off; keeps completed steps visible |
| `max_markers` | 1 to 30; the number of objectives drawn |
| `route_hint` | on or off; draws a straight-line hint to the next step |

**Scenarios**
- Working a long angle on Space Stations.
- Repositioning after a fight on Moons.

**Limits**
- Quest data is read from the local client and may lag after a quest state changes.

**Pairs with:** Player ESP, Radar Overlay  
**Default hotkey:** `F2`

### 3. Resource Node ESP

**Summary:** Herb, ore, fishing and chest markers with respawn hints.

| Parameter | What it changes |
|---|---|
| `node_filter` | herbs, ore, fishing or chests; the tracked types |
| `max_distance` | 10 to 150 metres; the marker range |
| `show_respawn` | on or off; adds a respawn estimate |

**Scenarios**
- Working a long angle on Planets.
- Repositioning after a fight on Anomaly.

**Limits**
- Respawn estimates are approximate and depend on the server spawn rules.

**Pairs with:** Player ESP, Radar Overlay  
**Default hotkey:** `F3`

### 4. Loot ESP

**Summary:** Container, weapon and consumable highlights with value filters.

| Parameter | What it changes |
|---|---|
| `value_filter` | low, medium or high; the minimum value shown |
| `max_distance` | 5 to 150 metres; the highlight range |
| `show_containers` | on or off; includes crates and cabinets |

**Scenarios**
- Working a long angle on Moons.
- Repositioning after a fight on Atlas Stations.

**Limits**
- Value estimates are approximate and depend on the current market or vendor prices.

**Pairs with:** Player ESP, Resource ESP  
**Default hotkey:** `F4`

### 5. Animal ESP

**Summary:** Wildlife, predator and loot-animal markers.

| Parameter | What it changes |
|---|---|
| `animal_filter` | all, hostile or passive; controls which animals are drawn |
| `max_distance` | 10 to 200 metres; the marker range |
| `show_drops` | on or off; adds a short loot hint |

**Scenarios**
- Working a long angle on Anomaly.
- Repositioning after a fight on Euclid.

**Limits**
- Drop hints are approximate and depend on the animal loot table.

**Pairs with:** Resource ESP, Radar Overlay  
**Default hotkey:** `F5`

### 6. Aim Assist

**Summary:** Humanised target tracking with per-weapon strength.

| Parameter | What it changes |
|---|---|
| `smoothing` | 0.1 to 1.0; the tracking curve |
| `range_band` | close, mid or long; the engagement distance |
| `hitbox` | head, neck or chest; the preferred target point |

**Scenarios**
- Working a long angle on Atlas Stations.
- Repositioning after a fight on Space Stations.

**Limits**
- Does not fire or move the mouse for you; every shot remains manual.

**Pairs with:** Enemy ESP, Recoil Profiles  
**Default hotkey:** `F6`

### 7. Weapon ESP

**Summary:** Dropped weapon and loot highlights with rarity and ammo data.

| Parameter | What it changes |
|---|---|
| `filter` | all, rifles, pistols or SMGs; limits which items are drawn |
| `max_distance` | 5 to 100 metres; the highlight range |
| `show_ammo` | on or off; adds a remaining-ammo readout |

**Scenarios**
- Working a long angle on Euclid.
- Repositioning after a fight on Planets.

**Limits**
- Ammo counts are only shown when the game exposes them to the client.

**Pairs with:** Player ESP, Radar Overlay  
**Default hotkey:** `F7`

### 8. Build Overlay

**Summary:** Skill, gear and stat summaries for quick build checks.

| Parameter | What it changes |
|---|---|
| `summary_mode` | skills, gear or stats; the panel focus |
| `threshold_alerts` | on or off; highlights unmet stat thresholds |
| `compare_slot` | 1 to 3; the number of saved builds to compare |

**Scenarios**
- Working a long angle on Space Stations.
- Repositioning after a fight on Moons.

**Limits**
- Build data is read from the local client and may lag after a gear change.

**Pairs with:** Loot ESP, Cooldown Tracker  
**Default hotkey:** `INSERT`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## Module & Hotkey Overview

| Module | Group | Hotkey | Purpose |
|---|---|---|---|
| Boss Timer | World | `F1` | Boss spawn, phase and mechanic timers in one panel. |
| Quest Tracker | World | `F2` | Objective markers, progress and turn-in hints in one panel. |
| Resource Node ESP | World | `F3` | Herb, ore, fishing and chest markers with respawn hints. |
| Loot ESP | Reference | `F4` | Container, weapon and consumable highlights with value filters. |
| Animal ESP | Reference | `F5` | Wildlife, predator and loot-animal markers. |
| Aim Assist | Reference | `F6` | Humanised target tracking with per-weapon strength. |
| Weapon ESP | Reference | `F7` | Dropped weapon and loot highlights with rarity and ammo data. |
| Build Overlay | Reference | `INSERT` | Skill, gear and stat summaries for quick build checks. |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## Advanced Configuration

The config panel is split into four tabs: **Modules**, **Profiles**, **Hotkeys** and **About**. The Modules tab controls visibility and per-module parameters. Profiles stores named presets and can be tied to a mode or map. Hotkeys lets you rebind every action, including the panic key. About shows the build number and the current config path.

A complete backup is the whole `%APPDATA%\\No-Mans-Sky` folder. Copy it before a major update so that profiles, colours and hotkeys survive the upgrade. To restore, close the overlay, replace the folder and start the executable again.

Global settings apply to every profile:

| Setting | Default | Notes |
|---|---|---|
| `overlay_opacity` | 85% | Applies to panels and labels |
| `ui_scale` | 100% | Useful on 1440p and 4K displays |
| `panic_key` | `END` | Hides every module instantly |
| `language` | English | Interface language |
| `log_level` | Info | Use Debug only for diagnostics |

Profiles can be exported as a single JSON file. The file contains no game data and no account information; it only stores module states, colours and hotkeys.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## Game Modes and Map Coverage

The overlay ships with reference profiles for the main No Mans Sky modes. Each profile enables a different set of modules, so switching modes does not require a manual rebuild.

| Mode | What the profile keeps on screen |
|---|---|
| **Euclid** | primary rotation. Modules: Boss Timer, Quest Tracker, Resource Node ESP. |
| **Space Stations** | secondary rotation. Modules: Boss Timer, Quest Tracker, Resource Node ESP, Loot ESP. |
| **Planets** | contested area. Modules: Boss Timer, Quest Tracker, Resource Node ESP, Loot ESP, Animal ESP. |
| **Moons** | long session. Modules: Boss Timer, Quest Tracker, Resource Node ESP. |

Map coverage includes Euclid, Space Stations, Planets, Moons, Anomaly, Atlas Stations. Radar profiles are user-editable: if a map receives a layout change, open the radar editor, align the new bounds and save the profile. The overlay does not download map data from a server.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## Role and Loadout Notes

No Mans Sky is played across several roles, and the overlay can be tuned for each one. The table below maps the common roles to the modules that usually matter most.

| Role | Modules to keep | Why |
|---|---|---|
| **Explorer** | Boss Timer, Quest Tracker | Keeps Boss Timer and Quest Tracker visible for the role core decisions. |
| **Trader** | Quest Tracker, Resource Node ESP | Keeps Quest Tracker and Resource Node ESP visible for the role core decisions. |
| **Builder** | Resource Node ESP, Loot ESP | Keeps Resource Node ESP and Loot ESP visible for the role core decisions. |
| **Fighter** | Loot ESP, Animal ESP | Keeps Loot ESP and Animal ESP visible for the role core decisions. |
| **Farmer** | Animal ESP, Boss Timer | Keeps Animal ESP and Boss Timer visible for the role core decisions. |

### Terminology used in this document

- **warp** — a core concept in No Mans Sky
- **nanite** — a core concept in No Mans Sky
- **base** — a core concept in No Mans Sky
- **exosuit** — a core concept in No Mans Sky
- **starship** — a core concept in No Mans Sky
- **sentinel** — a core concept in No Mans Sky

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## Troubleshooting & Diagnostics

| Symptom | Likely cause | Fix |
|---|---|---|
| Overlay does not appear | The executable is not running as Administrator | Close it, right-click the executable and choose **Run as administrator** |
| Panel appears but modules are empty | The game is still loading or the overlay attached too early | Restart the overlay after the match has fully loaded |
| Hotkeys do not respond | Another application captured the key | Rebind the hotkey in the Hotkeys tab or close the conflicting app |
| Overlay flickers in fullscreen | The game is using exclusive fullscreen | Switch to borderless windowed mode |
| High CPU usage | Too many modules are enabled at a long range | Lower `max_distance` and disable modules you do not use |
| Radar is misaligned after a map update | The saved map bounds are stale | Open the radar editor and realign the bounds |
| Config does not save | The profile folder is read-only | Move the folder to `%APPDATA%\\No-Mans-Sky` and restart the overlay |
| Text is too small on a 4K display | `ui_scale` is below 100% | Raise `ui_scale` in the global settings |

Diagnostics are written to `%APPDATA%\\No-Mans-Sky\logs`. The log contains module start-up order, attach status and any parameter validation errors. It does not contain game memory, account names or chat data.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## Frequently Asked Questions

**What is No Mans Sky Cheats?**

It is a Windows desktop overlay that adds optional information panels to No Mans Sky. The panel includes Boss Timer, Quest Tracker, Resource Node ESP, Loot ESP, Animal ESP, and every module can be disabled independently.

**Does the overlay modify game files?**

No. It runs as a separate process and does not write to the game folder. Settings and profiles are stored under the user AppData directory.

**Which Windows versions are supported?**

Windows 10 21H2 or newer and Windows 11, both 64-bit. Older builds may work but are not part of the tested matrix.

**Do I need to run it as Administrator?**

Yes. The overlay needs permission to attach to the game window and to draw above it. Running without administrator rights usually results in an empty or missing panel.

**Can I use more than one profile?**

Yes. The Profiles tab stores up to 20 named profiles. A profile can be tied to a mode or map so the overlay switches automatically.

**How do I hide the overlay quickly?**

Press the panic key, which is END by default. You can rebind it in the Hotkeys tab. The key hides every module without closing the process.

**Does the overlay work in borderless windowed mode?**

Yes. Borderless windowed is the recommended display mode. Exclusive fullscreen can cause flicker or prevent the overlay from drawing above the game.

**Can I export my settings?**

Yes. The Profiles tab has an Export button that writes a JSON file containing module states, colours and hotkeys. Import the same file on another machine to restore the setup.

**Does the overlay include map data?**

It includes editable radar profiles for the maps listed in this document. If a map changes, you can realign the bounds in the radar editor and save a new profile.

**How often is the overlay updated?**

Builds are published when a module changes or a compatibility fix is ready. The About tab shows the current build number; replace the old files with the new archive to update.

**Can I run the overlay on a laptop?**

Yes, provided the laptop meets the minimum requirements and the game runs in borderless windowed mode. Integrated graphics may struggle with the full module set.

**Where are the logs?**

Logs are written to `%APPDATA%\\No-Mans-Sky\logs`. Set `log_level` to Debug only while diagnosing a problem, because debug logs grow quickly.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## Changelog

- **v5.3** — refreshed module templates for No Mans Sky, added per-mode profiles and aligned the radar editor with the current map list.
- **v5.3 Beta** — added the config panel tab, improved profile export and fixed hotkey conflicts on Windows 11.
- **Initial release** — first public build with boss timer, quest tracker and resource node esp.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## SEO Keywords

No Mans Sky Cheats, cheats for No Mans Sky, No Mans Sky scripts, No Mans Sky cheat panel, No Mans Sky ESP, No Mans Sky radar, No Mans Sky overlay, No Mans Sky Windows tool, No Mans Sky admin panel, No Mans Sky hotkey panel, No Mans Sky config, No Mans Sky tracker, Euclid Cheats, Space Stations ESP, Planets radar, No Mans Sky Euclid, No Mans Sky Moons, No Mans Sky 2026

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/6949aba9993cad3424e1b752.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/c40194b6976bd82a24cc3d61.svg" width="100%" />
  </picture>
</p>

## Disclaimer

This documentation describes the behaviour of a desktop overlay. It makes no claims about detection status, account safety or official support. Use of the overlay is governed by the rules of No Mans Sky, the server and the platform. The author is not responsible for account actions, data loss or hardware issues resulting from misuse. Review the current rules before use and keep backups of your configuration.
