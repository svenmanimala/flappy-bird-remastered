#  🐦 Flappy Bird: Remastered

A single-file, offline-ready **16-bit HTML5 Canvas** arcade game featuring 6 progressive weather stages, risk-reward power-ups, near-miss grazing, dynamic chiptune music, and unlockable cosmetics—built with **zero external assets**.

---

## ✨ Features

### 🎨 100% Procedural Pixel Art & Audio
- **Single-File Architecture:** All HTML, CSS, JavaScript, pixel sprites, `5×7` bitmap typography, and Web Audio synthesis live inside one self-contained `.html` file.
- **Crisp 16:9 Widescreen (`960×540`):** Scales cleanly to any screen with `ctx.imageSmoothingEnabled = false`.
- **Retro Boot & Animated Title Screen:** Pre-caches offscreen sprite sheets during a retro boot loader, transitioning into a live scrolling Stage 1 title screen with a clickable **Abilities Guide (`ABILITIES [?]`)** pop-up.

### 🌪️ 6 Progressive Stages & Weather Hazards
| Stage | Name | Score | Scroll Speed | Pipe Gap | New Mechanics & Hazards |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **1** | The Gentle Breeze | `0–10` | `150 px/s` | `150px` | Classic sunny skies, standard power-ups |
| **2** | The Active Rush | `11–25` | `195 px/s` | `135px` | Sunset sky, Ground Spikes, Fireballs, Supernova unlock |
| **3** | Turbulent Twilight | `26–45` | `240 px/s` | `120px` | Oscillating pipes, Spiky Orbiters, light wind gusts |
| **4** | Stormy Downpour | `46–70` | `285 px/s` | `105px` | Rain, lightning, Seeker Sparks, Headwinds |
| **5** | The Tempest | `71–99` | `330 px/s` | `95px` | Heavy storm, tornado silhouette, Up/Downdrafts |
| **6** | The Storm Gale | `100+` | `360 px/s` | `90px` | Crimson apocalypse gale shifting wind every `6s` |

### ⚡ Off-Course Power-Ups & Abilities
Power-ups spawn strictly in high-risk, off-course zones (above ground spikes or tucked behind pipe corners):
- 🔵 **Shield:** Absorbs 1 hit from any pipe, spike, or hazard (`+1` Star Feather).
- 🟢 **Dash (`SHIFT`):** Surges `150px` forward with `0.2s` phasing + `0.4s` post-dash invulnerability (`15s` cooldown).
- 🟡 **Tiny:** Shrinks bird sprite and hitbox by `50%` for `8s` (`+1` Star Feather).
- 🟣 **Ghost:** Phases safely through the next pipe or obstacle touched (`+1` Star Feather).
- 🔴 **Supernova Blast (`SHIFT`, Ultra-Rare):** Vaporizes all visible pipes and hazards on screen, awarding `+1` Score per target destroyed and `+3` Star Feathers.

### 🎮 Fairness Safeguards & Arcade "Juice"
- **Delta-Time Physics:** Clamped (`dt <= 0.05s`) for consistent speed across 60Hz, 120Hz, and 144Hz displays.
- **Anti-Frustration Rules:** Soft ceiling clamp, `60%` unobstructed pipe corridor guarantee on hazard spawns, and `3px` inward hitbox shrink.
- **Near-Miss Graze:** Skimming within `10px` of pipes, spikes, or hazards triggers sparks and `+1 GRAZE!` bonus points.
- **Hitstop & Camera Shake:** `50ms` freeze-frame and directional screen shake on shield breaks, Supernovas, and crashes.

### 🔊 Dynamic 8-Bit Music & Sound Effects
- Synthesized **Web Audio API** chiptune soundtrack that runs continuously across menus and gameplay.
- **Per-Stage Escalation:** Tempo increases (`132` → `207 BPM`), pitch steps up each stage, and extra harmony arpeggios and percussion layer in at higher stages.

### 🏪 Meta-Progression & Practice Mode
Saved automatically in `localStorage` (`flappy_remaster_save`):
- **Star Feather Shop:** Unlock and equip 4 Bird Skins (*Classic Bird, Cyber Neon, Shadow Crow, Golden Phoenix*) and 4 Flap Trails (*White Puffs, Fire Embers, Lightning, Rainbow Sparks*).
- **Stage Select:** Practice directly on any unlocked Stage (`1–6`).

### 📱 Mobile Ready
- **Mandatory Landscape Lock:** Automatically pauses gameplay and prompts portrait mobile users to rotate to landscape.
- **Touch Controls:** Tap anywhere to flap and use the bottom-right **Ability** touch button to trigger Dash or Supernova.

---

## 🕹️ Controls

| Action | Desktop | Mobile / Touch |
| :--- | :--- | :--- |
| **Flap / Start / Retry** | `Space`, `W`, `Up Arrow`, or Left Click | Tap screen |
| **Use Ability (Dash / Supernova)** | `Shift` | Bottom-right `ABILITY` button |
| **Pause / Resume** | `P`, `Esc`, or click `[P] PAUSE` | Tap `[P] PAUSE` in top-right HUD |
| **Mute / Unmute Audio** | `M` or click `[M] TO MUTE` | Tap `[M] TO MUTE` in bottom bar |

---

## 🚀 Getting Started

1. Clone or download this repository.
2. Open `flappy-bird-remastered.html` (or `index.html`) directly in any modern web browser—no server, build step, or internet connection required.

*(Optional: Enable **GitHub Pages** in your repository settings to play online from any desktop or mobile browser.)*

---

## 🛠️ Tech Stack
- **HTML5 Canvas 2D**
- **Vanilla JavaScript (ES6+)**
- **CSS3** (Responsive `16:9` scaling & portrait-lock overlay)
- **Web Audio API** (Procedural 8-bit synthesizer & music sequencer)
- **Web Storage API** (`localStorage` save persistence)
