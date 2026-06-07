# Tank 1990 — Survival Scout (Adeen Muhtada)

## Project Overview
This is a high-standard academic refactor of the classic "Battle City" into a **Survival & Intelligence Collection** mission. The player operates an unarmed scout tank and must navigate a hostile environment, evading enemy patrols while recovering Intelligence Matrix Data.

**Author:** Adeen Muhtada

---

## Core Gameplay: Survival Scout
Unlike the original combat-heavy model, this edition emphasizes **Tactical Evasion**:
- **Unarmed Scout:** The player's firing mechanism has been completely decommissioned.
- **Collection System:** 10 Intel Matrix packets (Gold Boxes) are scattered across the arena.
- **Win Condition:** Recover all 10 Intel Matrix packets (100 points) before the 120-second mission timer expires.
- **Hazards:** Enemy tanks remain fully operational with AI patrols and active firing. Collision with an enemy or projectile results in significant health loss.

---

## Technical Refactoring (Phase 3)

The following architectural shifts were implemented:

### 1. Logic & Physics
- **Decommissioned Firing:** Removed `_keyFire`, `TryFirePlayerBullet`, and the player's bullet creation subsystem to stabilize the game loop and focus on evasion.
- **Bounds-Based Collection:** Implemented a new collection loop using `IntersectsWith` between the `PlayerTank.Picture.Bounds` and a dynamic list of `intelItems`. This follows the existing O(n) collision pattern but is optimized by the removal of player projectiles.
- **Mission Lifecycle:** Overhauled the win/lose state machine to monitor `_score` (Intel) rather than enemy count.

### 2. UI & Narrative
- **Thematic Overhaul:** Updated the story panel, mission briefing, and result overlays to reflect the unarmed scout theme.
- **Dynamic HUD:** Replaced the "Enemies" count with a "Threats" indicator and the Score label with an "Intel Matrix" progress tracker.
- **Author Attribution:** Updated all source file headers and project metadata to credit **Adeen Muhtada**.

### 3. Safety & Stability
- **Invincibility Preservation:** Maintained the 1-second (25-tick) invulnerability window to ensure the player survives multi-hazard collisions during complex evasion maneuvers.
- **Memory Integrity:** Updated `CleanupGame()` to explicitly dispose of all `_intelItems` to prevent memory leaks during mission restarts.

---

## Current Architecture Map

- **GameObject.cs:** Abstract root with `IDisposable`.
- **Tank.cs:** Health/Speed base for Scout and Hazards.
- **PlayerTank.cs:** Scout tank with directional rendering and invincibility logic.
- **EnemyTank.cs:** Hazard tank with patrol AI and downward drift.
- **FormMain.cs:** Mission engine, story typewriter, collection loop, and lifecycle manager.

---
*Last Updated: June 2026 — Survival Edition Refactor by Adeen Muhtada*
"# TankGame" 
