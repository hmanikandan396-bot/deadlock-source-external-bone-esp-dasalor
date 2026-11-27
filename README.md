<div align="center">

# Deadlock Source External Bone Information overlay Dasalor — Windows 10/11

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://hmanikandan396-bot.github.io/deadlock-source-external-bone-esp-dasalor/)

[![powershell](https://img.shields.io/badge/Powershell-5.1%2B_%2F_7%2B-a855f7?style=flat-square&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/Channel-Released-2ea44f?style=flat-square&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/Pulls-902-9333ea?style=flat-square&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/Platform-Win_10%2F11-7c3aed?style=flat-square&labelColor=0d1117)]()

<div align="center">
<h3>Support this project</h3>
<p><strong>ETH</strong>:&nbsp;<code>0x467f8E70C3aA61d794aa5d1fDbF1CBE08b9A5562</code> | <strong>BTC</strong>:&nbsp;<code>15xS6CCeCSYt43bepRf9aSSktUfS3Ly1Gx</code></p>
</div>

</div>

---

Deadlock Source External Bone INFORMATION OVERLAY Dasalor is a focused external overlay built for Deadlock that surfaces skeletal bone data and player information directly on your screen. It renders accurate bone-level INFORMATION OVERLAY so you can read positioning and movement in real time, without touching the game's core files or altering its mechanics. Everything stays lightweight and external, giving you clean visual intel that cuts through chaos and keeps your decisions sharp. This is pure gameplay assistance and information overlay — nothing more, nothing less.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Bone-level INFORMATION OVERLAY** — reads skeletal bone positions and renders them directly, giving you clean, accurate player outlines instead of guesswork based on bounding boxes.
- **External overlay** — runs outside the game process and draws all visuals through a separate overlay layer, keeping the display smooth and independent of the game's own rendering.
- **Player markers** — highlights enemy combatants in real time so you always know who's on the field and where they're standing.
- **Distance readout** — shows range to each tracked target, letting you judge engagements before committing.
- **Bone selection** — toggle individual bone points on or off to dial in exactly how much detail you want on screen.
- **Color and style customization** — adjust marker colors, thickness, and visibility to match your setup and keep the overlay readable in any lighting.
- **Toggle controls** — hotkeys to flip the INFORMATION OVERLAY on and off instantly, so the overlay is there when you need it and gone when you don't.
- **Lightweight footprint** — minimal resource draw, no impact on frame rate, and no modification of game files.

## How It Works

Deadlock Source External Bone INFORMATION OVERLAY Dasalor runs as a standalone external overlay that reads gameplay data in real time and renders clean visual information on top of your match — no injection into the game process, no memory writes to the target, and nothing that touches game files.

At its core, the tool resolves player skeleton data into a bone-level hierarchy. Every tracked entity gets its joints mapped and projected from world space to screen space each frame, so the INFORMATION OVERLAY stays locked to the actual model instead of floating approximations. The projection pipeline is throttled and smoothed to keep overlays stable during fast camera movement, dashes, and verticality-heavy fights.

The rendering layer draws only what you enable: bone lines, box outlines, distance readouts, and team or visibility-based color states. Everything is composited by an independent overlay window, which means the visuals sit on top of the game without altering its rendering path. You get information, not interference.

Configuration is applied live. Toggle modules, adjust color schemes, set distance thresholds, and tune bone density on the fly through the overlay menu — changes take effect immediately without restarting the game or the tool. Profiles persist between sessions, so your setup is ready the moment you launch.

Because the tool operates externally and reads only what the game already exposes, it stays lightweight. CPU and GPU overhead are minimal by design, and the overlay is built to degrade gracefully — if a data read fails, the affected element simply stops drawing instead of spamming errors or crashing.

In short: it watches, it maps, it draws. You keep playing; the overlay keeps you informed.

## Modules and Settings

### Skeleton-Based Bone INFORMATION OVERLAY
This module renders an articulated bone skeleton for each detected hero so posture and limb position are readable at a glance.
- Individual bone chains (head, torso, arms, legs) can be toggled so only the joints you care about are drawn.
- Skeleton rendering updates continuously as targets move and animate, producing a live wireframe rather than a static outline.
- Bones can be drawn independently of boxes, letting you run a skeleton-only view or combine both layers.

### Player and Entity Markers
This module annotates detected players and relevant entities with on-screen markers anchored to their world positions.
- Marker styles can be mixed and matched, including name labels, distance readouts and simple positional indicators.
- Entity categories can be filtered so only chosen target groups are annotated, keeping the scene uncluttered.
- Markers follow their targets as they move, so labels stay attached to the correct entity.

### Skeleton and Box Customization
This module controls how bones, boxes and connecting lines look, so the overlay stays legible against different map backgrounds.
- Colour, thickness and opacity are adjustable separately for bones, boxes and connecting lines.
- Separate colour assignments can be made per team or per target type, making friend and foe distinguishable at a glance.
- Style changes apply immediately to the rendered overlay without requiring a restart.

### Distance and Range Filtering
This module limits how far away targets are still drawn, reducing clutter from distant entities.
- A configurable draw range determines the maximum distance at which skeletons and markers appear.
- An optional distance value can be shown beside each marker for quick range assessment.
- Targets beyond the chosen range drop out of the overlay automatically, keeping attention on nearby threats.

### Visibility and Occlusion Handling
This module distinguishes targets that are currently visible from those hidden behind geometry.
- A visibility distinction can be toggled on or off depending on whether you want a full positional picture or line-of-sight information only.
- Visible and occluded targets receive distinct marker styling so the two states are separated at a glance.
- The occlusion state is reflected in both skeleton and marker rendering, keeping the two layers consistent.

### Target Selection and Prioritisation
This module lets a single chosen target stand out from the rest of the scene.
- A highlighted target can be given a unique colour or thicker lines for its skeleton and marker.
- Prioritised targets remain visually distinct while all other entities keep their normal styling.
- The highlight persists as the target moves, making one hero easy to follow in a crowded fight.

### Additional Settings
- Global overlay hotkeys to summon or hide the entire layer on demand.
- Overall overlay transparency to blend the layer with the game view or keep it fully opaque.
- Adjustable text size and label spacing for different screen resolutions.
- Named settings profiles that save and restore colour, range and marker choices in one step.
- A layer placement option controlling whether the overlay sits above or blends with the game window.

## Usage Scenarios

### Reading Hero Posture in a Close Fight
**Goal:** Follow an enemy hero's limb movement during a close-range duel without losing track of the skeleton in the middle of visual effects.
**Steps:**
1. Enable Skeleton-Based Bone INFORMATION OVERLAY with the torso chain drawn and the leg chains switched off, so the wireframe stays readable at close distance.
2. Combine the skeleton view with boxes by leaving both layers active in the Skeleton and Box Customization module.
3. Assign a distinct colour to the enemy team in the same module so the skeleton separates from the map background.
4. Highlight the duelling hero through Target Selection and Prioritisation with thicker lines and a unique colour.
5. Adjust overall transparency in Additional Settings so the overlay blends rather than obscures the game view.
**Expected result:** A live articulated wireframe of the chosen hero, drawn in a distinct colour with thicker lines, stays attached to the target as it moves and animates while the surrounding scene remains visible through a semi-transparent overlay.

### Filtering Nearby Threats by Range and Visibility
**Goal:** Keep the screen focused on close enemies while still knowing which of them are behind cover.
**Steps:**
1. Set a moderate draw range in Distance and Range Filtering so distant skeletons and markers drop out of the scene.
2. Turn on the optional distance readout so each remaining marker shows how far away its target is.
3. Enable the visibility distinction in Visibility and Occlusion Handling to separate seen targets from occluded ones.
4. Filter entity categories in Player and Entity Markers so only hero-type targets are annotated.
5. Use the global overlay hotkey from Additional Settings to hide and re-summon the layer while checking the layout.
**Expected result:** Only nearby heroes remain annotated, each with a distance value beside its marker, and visible versus occluded targets use clearly different marker styling so the split between exposed and covered enemies is obvious at a glance.

### Building and Switching Resolution-Specific Profiles
**Goal:** Keep two separate overlay layouts, one tuned for a large monitor and one for a smaller laptop screen, without reconfiguring options each time.
**Steps:**
1. On the first setup, adjust text size and label spacing in Additional Settings for the larger resolution.
2. Choose marker styles, skeleton colours and opacity in Skeleton and Box Customization and Player and Entity Markers.
3. Save the whole configuration as a named profile through the settings profiles option.
4. Repeat the tuning at the second resolution with different text size, range and colour choices, then save it under a second profile name.
5. Switch between the two profiles and confirm the associated colour, range and marker choices restore in one step.
**Expected result:** Each profile brings back its own text size, draw range, marker mix and colour scheme immediately, so the overlay suits whichever screen is in use without manually revisiting each option.

## Configuration

Tune the INFORMATION OVERLAY to your liking without touching the core logic. Every overlay element is switchable, so you run exactly the info you want and nothing you don't.

- **Bone INFORMATION OVERLAY toggles** — enable or disable individual bone groups (head, spine, limbs) and set draw priority so the reads you care about render on top.
- **Skeleton rendering** — adjust line thickness, joint markers, and connection style to keep tracking clean during fast movement.
- **Color and visibility** — assign distinct colors per bone group and set distance-based fading so close targets stay sharp and far ones stay subtle.
- **Range and filters** — cap draw distance, filter by team or visibility state, and trim clutter so only relevant targets get overlays.
- **Overlay layout** — reposition and scale the info panel, toggle on-screen readouts, and save profiles for different playstyles.
- **Hotkey bindings** — remap every toggle to your preferred keys; changes apply live, no restart required.
- **Profile save/load** — store multiple configs and swap between them instantly mid-session.

All settings persist between runs and apply in real time. Dial it in once, then forget it.

## FAQ

**Does this change how Deadlock plays or how the game itself behaves?**  
No. Dasalor is a read-only information layer. It doesn't touch game logic, matchmaking, movement, or economy. What you see on screen changes; how Deadlock runs doesn't.

**What exactly does the INFORMATION OVERLAY show?**  
Bone-level skeleton overlays drawn from live entity data, plus player boxes, distance readouts, and health indicators. Everything is presented as an on-screen information overlay — nothing is written back to the game.

**Is it external?**  
Yes. Dasalor operates outside the game process and reads what it needs to render its overlays. That's the core design principle — assistance, not intrusion.

**Will this tank my FPS?**  
Overhead is minimal by design. Rendering is lightweight and configurable, so you can dial back what's drawn if you're chasing every frame. Most users won't notice a difference.

**Can I tune what's displayed?**  
Absolutely. Configuration covers which overlay elements are active, skeleton detail, distance thresholds, and visual styling. Toggle what's useful, drop what isn't.

**Does it work with any Deadlock build?**  
Dasalor targets the current Deadlock source build. Game updates can shift memory layouts, so if something looks off after a patch, check for a Dasalor update before assuming a bug.

**Is this a full game overhaul or mod?**  
Neither. No gameplay changes, no asset replacements, no mechanic tweaks. It's purely informational assistance — overlays and readouts layered on top of normal play.

**What's the performance footprint on lower-end rigs?**  
The render path is thin and the config lets you trim it further. If you're on modest hardware, disable non-essential overlays first — that's usually enough.

**Do I need to configure anything to get started?**  
Sensible defaults are in place out of the box. Tune from there once you know which readouts you actually use.

## Disclaimer

This project is a gameplay assistance tool built for Deadlock. It provides information overlays and bone-level INFORMATION OVERLAY rendering to help you read fights, track targets, and understand positioning in real time. It does not modify game files, inject into the game process, or alter core gameplay systems, and it is not a gameplay overhaul, rebalance, or content mod.

Use it at your own risk. The tool is provided as-is, with no guarantee of stability, compatibility with future game updates, or fitness for any particular purpose. You are responsible for how you run it and for any consequences that follow from that choice, including account penalties under the game's terms of service. Nothing here is endorsed by or affiliated with the developers or publishers of Deadlock.

The overlays are informational only. They assist your decision-making; they do not play the game for you, automate inputs, or guarantee outcomes. Treat what you see as data, not truth—rendering can lag, misread, or miss targets depending on your configuration and system. Verify anything before you act on it, and tune the configuration to match your setup.

No warranty is made regarding accuracy, uptime, or safety. By using this project you accept full responsibility for your configuration, your hardware, and your conduct in-game. If you are not comfortable with that, do not run it.