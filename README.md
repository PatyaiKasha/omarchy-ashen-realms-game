# Ashen Realms

A procedural 2.5D dungeon roguelite for [Omarchy Game Vibes](https://omarchy.org) and web browsers (Windows / Linux / macOS), built as a single HTML file with Three.js, procedural textures, Web Audio synthesis, and theme support.

## How to Play

### 1. In the Browser (Windows / Linux / macOS, no download required)
Play directly at:
**https://patyaikasha.github.io/omarchy-ashen-realms-game/**

### 2. Offline on Windows (portable archive)
1. Download `ashen-realms-windows.zip` from the latest release:
   **https://github.com/PatyaiKasha/omarchy-ashen-realms-game/releases/latest**
2. Extract the archive and run `Play-Ashen-Realms.bat` (or open `ashen-realms\index.html` in Chrome, Edge, or Firefox).

### 3. In Omarchy Game Vibes (Linux)
```bash
omarchy games vibes install https://github.com/PatyaiKasha/omarchy-ashen-realms-game
```
Or via the Omarchy menu: **Install → Gaming → Game Vibes**.

## Concept & Core Systems

- **Procedural dungeon generation** — each floor (Realm) generates a connected map of rooms (entrance hall, combat rooms with pillars and traps, treasure rooms, ancient shrines, and a boss arena) with a HUD minimap.
- **Combat & controls** — responsive movement, directional **Ember Slash** (every 3rd combo hit unleashes a piercing **Ember Wave**), **Ash Dash** with invulnerability frames, hit flashes, knockback, camera shake, and particles.
- **Enemies & AI** — **Ash Stalker** (melee lunge), **Cinder Cultist** (telegraphed beam/orb shot), and **Brimstone Brute** (heavy area slam).
- **Floor bosses** — **The Ashen Warden**, **Cinder Sovereign**, **Hollow Pyromancer**, and **Eternal Ash Lord** with phases and telegraphed attacks (radial volley, line dash, meteor shower).
- **Traps, treasure & events** — spike plates (damaging both the player and enemies), breakable urns, relic chests, and **Ancient Ash Shrines** with risk/reward choices.
- **Relics & in-run upgrades** — 8 stackable relics (*Chain Spark*, *Vampiric Fang*, *Frost Edge*, *Twin Ember*, *Iron Ward*, *Swift Gale*, *Crit Sigil*, *Blazing Trail*) and soul collection to level up.
- **Persistent meta-progression & skill tree** — **Ash Shards** persist after death and are spent in the permanent **Ashen Skill Tree** (*Ashen Heart*, *Keen Edge*, *Cinder Stride*, *Alchemist Satchel*, *Ash Harvester*, *Phoenix Ember*).
- **Save system** — current run progress auto-saves when clearing and switching rooms, while meta-progression and best scores are saved permanently.
- **Player profiles & statistics** — player profile switching, leaderboard (best/average score, floor, kills, bosses, time), detailed player stat card (damage, crits, relics, rooms cleared), and recent run history (`L`).

## Controls

| Keys | Action |
| --- | --- |
| `W A S D` / `Arrow Keys` | Move |
| `Space` / `LMB` | Ember Slash (3rd hit unleashes Ember Wave) |
| `Shift` / `RMB` / `K` | Ash Dash (dash with invulnerability) |
| `E` | Open chest / activate shrine / enter portal |
| `F` | Drink Healing Flask |
| `1` `2` `3` | Choose a relic or shrine blessing |
| `T` | Open permanent skill tree (Ashen Skill Tree) |
| `L` | Player profiles, leaderboard, and run history |
| `Esc` / `P` | Pause (`Q` while paused — quit to Game Vibes) |
| `M` | Mute / unmute audio |
| `?` | Controls help |
