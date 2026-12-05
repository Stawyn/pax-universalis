# Pax Universalis

Pax Universalis is a playable grand-strategy simulation on Roblox. A campaign starts in 1444 and lets players manage provinces, develop a national economy, negotiate alliances, and command armies on the same map.

[Play Pax Universalis on Roblox](https://www.roblox.com/games/136936677436130/Pax-Universalis)

## Engineering scope

A shared campaign ties map state, player decisions, and time-based simulation together. Each system presents a different consistency or performance problem.

| System | Engineering problem | What you can inspect in the game |
| --- | --- | --- |
| Provinces and economy | Updating economic views as territorial state and development change | Inspect a province, develop it, and follow the related economic view |
| Diplomacy | Presenting relationship state and valid decisions when multiple players act in one campaign | Open a diplomatic view and inspect the available relationship actions |
| Armies and the map | Keeping orders, selection, and feedback legible as units move across the campaign map | Issue an order and follow the map feedback as the unit moves |

## How to evaluate performance

Use separate scenarios for the periodic economy update and for player commands. For the economy, measure a fixed simulation interval with the same starting save and rules. For a command, measure elapsed time from input to visible feedback and repeat with the same route and unit count. Keep the Roblox version, device, and player count fixed when comparing runs.

This page documents the playable experience and observable engineering scenarios. The implementation and profiler captures are maintained in the private project. The game listing has the current controls and release status.
