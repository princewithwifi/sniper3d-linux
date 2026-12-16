<h1 align="center">🎯 Sniper 3D Linux</h1>

<p align="center">
  <strong>First-person 3D sniper shooter inspired by Sniper 3D mobile — built natively in Godot 4</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Engine-Godot_4-478CBF?style=flat-square&logo=godotengine&logoColor=white" alt="Godot 4">
  <img src="https://img.shields.io/badge/Language-GDScript-478CBF?style=flat-square" alt="GDScript">
  <img src="https://img.shields.io/badge/Platform-Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Version-1.0.0-blue?style=flat-square" alt="Version">
</p>

> **In Simple Terms:** **Sniper 3D Linux** is a 3D tactical sniper game made with Godot 4. You pick from 5 sniper rifles, scope in with realistic breathing sway and zoom levels, account for gravity and wind drift, and eliminate targets across 10 progressive mission levels in city and warehouse maps.

---

## ✨ Features

| Feature | Details |
| :--- | :--- |
| 🎯 **Game Modes** | Campaign progression, Single Missions, and an Armory screen |
| 🔫 **5 Sniper Rifles** | Hunter Rifle, M24, AWP, Barrett M82, MSR (procedurally built via `WeaponModels.gd`) |
| 🗺️ **10 Mission Levels** | Progressive difficulty across `Main.tscn` and `Level2.tscn` (city & warehouse) |
| 🌬️ **Pro Ballistics** | Simulated projectile physics (`Bullet.gd`) with wind drift, gravity drop, and stability |
| 🔭 **Scope Mechanics** | Multi-stage zoom, breathing sway, recoil kick, and Shift breath-hold |
| 💰 **Weapon Upgrades** | Spend in-game earnings to upgrade rifle stats |

---

## 🧠 Architecture & How It Works

```text
MainMenu.tscn (MainMenu.gd)
   └──► GameManager.gd (Mission state, currency, weapon unlocks, pause/sensitivity)
           ├── Player.gd       (Mouse look, scope zoom, breath hold, firing, recoil)
           ├── WeaponModels.gd (3D rifle meshes & attachments)
           ├── Bullet.gd       (Projectile velocity, gravity & wind physics)
           └── Target.gd       (Enemy hitboxes, reactions & mission completion)
```

---

## 🎮 Controls & Input Map

| Action | Input |
| :--- | :--- |
| **Aim** | Mouse Movement |
| **Shoot** (`shoot`) | Left Mouse Button |
| **Toggle Scope** (`scope`) | Right Mouse Button |
| **Cycle Zoom** (`toggle_zoom`) | Scroll Wheel |
| **Hold Breath** | `Shift` (while scoped) |
| **Reload** (`reload`) | `R` |
| **Pause / Exit** | `Esc` |

---

## 📁 Project Structure

```text
sniper3d-linux/
├── project.godot       # Godot 4 project configuration
├── docs/README.md      # Extended mechanics & build notes
├── scenes/
│   ├── MainMenu.tscn   # Title, mode & armory UI
│   ├── Main.tscn       # Primary mission arena
│   ├── Level2.tscn     # Secondary environment
│   └── Bullet.tscn     # Projectile scene
└── scripts/
    ├── GameManager.gd  # Core game loop & progression
    ├── Player.gd       # First-person camera & sniper controller
    ├── WeaponModels.gd # Rifle models & upgrades
    ├── Bullet.gd       # Ballistics simulation
    ├── Target.gd       # Target logic & hit detection
    └── MainMenu.gd     # Menu & armory logic
```

---

## 🚀 Setup & Play

1. Install **Godot 4.x** on Linux.
2. Clone and open the project:
   ```bash
   git clone https://github.com/princewithwifi/sniper3d-linux.git
   ```
3. Import `project.godot` in Godot 4 and verify Input Map actions (`shoot`, `scope`, `reload`, `toggle_zoom`).
4. Press **F5** to play.

See [`docs/README.md`](./docs/README.md) for extended development documentation.

---

<p align="center">Created by <a href="https://github.com/princewithwifi">princewithwifi</a></p>
