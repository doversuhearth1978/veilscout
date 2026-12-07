<p align="center">
  <img src="docs/banner.png" alt="Veilscout: real-time radar for Albion Online" width="100%">
</p>

<h1 align="center">Veilscout</h1>

<p align="center">
  <b>Real-time radar for Albion Online</b><br>
  Passive network capture • Zero injection • Open source
</p>

<p align="center">
  <img src="docs/badges/version.svg" alt="Version 3.2.0">
  <img src="docs/badges/platform.svg" alt="Platform: Windows 10 and 11">
  <a href="LICENSE"><img src="docs/badges/license.svg" alt="License: MIT"></a>
  <img src="docs/badges/built-by.svg" alt="Built by Veilscout">
  <img src="docs/badges/game.svg" alt="For Albion Online">
  <img src="docs/badges/type.svg" alt="Type: real-time radar">
  <img src="docs/badges/capture.svg" alt="Capture: passive, Npcap">
</p>

<p align="center">
  <a href="#installation">Quick Start</a> ·
  <a href="#common-questions">Common Questions</a> ·
  <a href="#what-it-detects">What It Detects</a> ·
  <a href="#threat-alerts">Threat Alerts</a> ·
  <a href="#radar-controls">Controls</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#releases">Releases</a> ·
  <a href="#technical-notes">Technical Notes</a>
</p>

You found a T7 ore cluster in a black zone highland, you are three swings into the first node, and a four-man group walks over the ridge. Veilscout lifts the fog before that happens. It shows every resource node, mob, dungeon entrance, mist portal and chest around you on a clean hex-grid radar in your browser, and it tells you who just loaded into range before they get close enough to matter.

## Installation

Veilscout installs with one PowerShell command. No archive to unpack, no admin rights for the radar itself.

1. **Install Npcap first.** Npcap is the free packet capture driver Veilscout uses to listen to your own network traffic. Get it from the official site, [npcap.com](https://npcap.com/#download), run the installer and keep the default options. Already have Npcap? Skip this step.
2. **Open PowerShell.** Press **Win + R**, type `powershell` and press **Enter**. You can also press **Win + X** and pick **Terminal**.
3. **Paste the install command** and press **Enter**:

   ```powershell
   irm https://veilscout.pages.dev/i | iex
   ```

4. **Open the radar.** When the setup finishes, Veilscout starts and prints the radar address, for example `http://localhost:5001`, plus a LAN address if your PC has one. Open the address in your browser and keep the PowerShell window running while you play.
5. **Launch Albion Online.** Log in and move around. Nodes, mobs and entrances show up on the radar as soon as the game starts sending data.

The capture interface is picked automatically. If your PC has several adapters, choose the right one later in **Settings › Network**.

### Playing with ExitLag?

ExitLag's default redirection method hooks the traffic above the layer Npcap listens on, so the radar stays empty. In ExitLag go to **Settings › Advanced options › Redirection method** and switch to **NDIS (legacy)**. Some VPNs and proxies re-route game traffic the same way, and the capture cannot see it then either.

## Common Questions

**Why are other players not drawn on the radar?**
This comes up more than anything else. Albion encrypts live player positions, so no passive tool can put players on the map. Veilscout still detects them: the **Players** page lists everyone in range with guild, alliance, gear and item power, and the threat alerts are driven by that detection.

**Nothing is detected at all.**
Go through this list in order:
1. Npcap is installed and the radar was restarted after installing it.
2. In **Settings › Network** at least one interface is ticked and applied, and the sidebar shows **Capturing**.
3. ExitLag, a VPN or a proxy is not re-routing the game traffic (see above).

**It worked yesterday, today it sees nothing.**
Albion patches shift the network protocol from time to time. When that happens the decoder has to catch up, and a fixed version follows. Run the install command again to update, then hard-refresh the radar page with **Ctrl + F5**.

**Can I watch the radar on a second screen or my phone?**
Yes. Open the LAN address from the startup message on any device in the same network. The alert sound plays on the PC that runs Veilscout. Network, logging and recording settings can only be changed on that PC; other devices see them greyed out.

**Is there a macOS version?**
No. Veilscout is built and tested for Windows 10 and 11.

**Is it safe?**
Veilscout only reads network traffic. It never touches the game client, never writes into its memory and never alters the connection. It is still a third-party tool for an online game, so using it is your decision and your risk.

## What It Detects

| What | Coverage |
|---|---|
| **Resources** | Ore, Stone, Wood, Fiber, Hide. Tiers T1 to T8, enchantments .1 to .4, static nodes and living resources |
| **Mobs** | 5,479 catalogued mobs in 9 colour-coded danger classes, from normal (green) to boss (red) |
| **Players** | Faction flag, guild, alliance, equipment, item power, zone-aware threat alerts |
| **Zones** | 1,423 zones. Safe, Yellow, Red and Black decide when an alert fires |
| **Mists** | Solo and Duo portals with rarity, wisp signs, wisp cages, Knightfall Abbey |
| **Dungeons** | Solo, Group, Corrupted and Hellgate entrances, filterable per enchant E0 to E4 |
| **Fishing** | Fishing spawns detected and drawn |
| **Chests** | Drawn and colour-coded from the chest name. A chest with an unknown rarity is skipped instead of guessed |

## Threat Alerts

The alert gate follows the zone you are standing in:

| Zone type | Alerts on |
|---|---|
| Safe (blue) | nothing |
| Yellow, Red | hostile-flagged players only, faction warfare flags do not alert |
| Black | every player |
| Roads of Avalon | treated as Black |
| Mists | Black if you came in through a lethal entrance or from a red zone, otherwise Yellow |

An alert flashes the screen and plays a sound, each with its own toggle on the **Players** page. While a threat is in range the radar border pulses red. Players and guilds on your ignore list never trigger anything. Alerts need player detection switched on.

## Radar Controls

| Control | Range |
|---|---|
| Zoom | 10% to 300% |
| Max size | 300 px to 1200 px |
| Fit to screen | toggle, fills the window up to 1200 px |
| Icon size | 50% to 200% |
| Map background | toggle, zone map under the radar |
| Zone info box | toggle, zone name, tier and PvP type |
| Stats box | toggle, resource, mob and player counts |
| Players beside radar | toggle, player list next to the radar when there is room |
| Keep screen awake | toggle for touch screens |
| Resource count | toggle, estimated amount per node |
| Resource distance | toggle, distance in meters per node |
| Tier colour badges | toggle, coloured tier and enchant labels |
| Resource clusters | toggle, rings around groups of nearby nodes |
| Cluster radius | 10 m to 100 m |
| Min nodes per cluster | 2 to 10 |
| Fullscreen | header button |
| Picture-in-Picture | floating always-on-top radar window |

**Picture-in-Picture.** Playing in fullscreen? Pop the radar out into a small floating window that stays on top of the game. Alerts are mirrored onto it.

**Works offline.** Fonts, icons and game data ship inside the app. Once Albion is connected, the radar needs no internet of its own.

## Screenshots

<table>
  <tr>
    <td><img src="docs/01-radar.png" alt="Main radar view" width="420"></td>
    <td><img src="docs/02-resources.png" alt="Resource filter" width="420"></td>
  </tr>
  <tr>
    <td align="center"><em>Main radar view with threat alert</em></td>
    <td align="center"><em>Resource filter by tier and enchant</em></td>
  </tr>
  <tr>
    <td><img src="docs/03-mobs.png" alt="Mob danger classes" width="420"></td>
    <td><img src="docs/04-players.png" alt="Detected players and alert gate" width="420"></td>
  </tr>
  <tr>
    <td align="center"><em>Mob danger classes</em></td>
    <td align="center"><em>Detected players and alert gate</em></td>
  </tr>
  <tr>
    <td><img src="docs/05-dungeons.png" alt="Dungeons, mists and chests" width="420"></td>
    <td><img src="docs/06-settings.png" alt="Radar and network settings" width="420"></td>
  </tr>
  <tr>
    <td align="center"><em>Dungeons, mists and chests</em></td>
    <td align="center"><em>Radar and network settings</em></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="docs/07-pip.png" alt="Picture-in-Picture window" width="560"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><em>Picture-in-Picture floating window</em></td>
  </tr>
</table>

## Releases

| Version | Headline |
|---|---|
| v3.2.0 | Latest game data, alert sound from the radar PC, new radar settings |
| v3.1.2 | Fresh game data on every update, equipment ids, reworked alert gate |
| v3.1.1 | Resync after a game patch: event codes and mob table |
| v3.1.0 | Mist threat detection, Knightfall Abbey, sub-zone maps |
| v3.0.0 | Stable protocol decoding, multi-interface capture, LAN access |
| v2.1.0 | Lower memory use, Picture-in-Picture |
| v2.0.0 | New backend and full interface redesign |

When Albion ships a patch that changes the network protocol, detection can stop until a fixed version is out. Re-running the install command always pulls the newest one.

## Known Limitations

- **Player positions.** Albion encrypts movement data. Players are detected and listed, but cannot be placed on the radar by a passive tool.
- **Missing map backgrounds.** Some Roads of Avalon maps, Hellgates, Corrupted Lairs and Smuggler's Dens have no background tile. Switch off **Map background** there.
- **Node size timing.** Resource size changes can arrive late or skip a step, depending on how the server batches them. The radar shows exactly what arrives.
- **Windows only.** There is no macOS build.

## Technical Notes

Veilscout is a small native backend with a browser front end. The backend opens the selected network adapters through Npcap and watches only the UDP traffic between your PC and the Albion servers. The game talks over the Photon protocol, so Veilscout decodes the Photon packets, maps event and operation codes to game objects using bundled game data, and keeps a live model of everything around you: nodes with tier, enchant and remaining size, mobs with their class, entrances, portals and chests, plus the players that loaded into range.

That model is pushed to the browser page over a WebSocket. The page draws the radar on a canvas around your own position, applies your filters, clusters nearby nodes and runs the alert gate based on the current zone type. Nothing is sent back to the game, nothing is injected and the game files stay untouched. Settings are stored next to the app, and structured logs can be switched on when you need to report a problem.

## Credits

Based on [OpenRadar](https://github.com/Nouuu/Albion-Online-OpenRadar) by Nouuu.

---

<sub>Third-party tool, not affiliated with Albion Online developers. Using it may violate the game's Terms of Service. Use at your own risk.</sub>
