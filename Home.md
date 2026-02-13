# Veil of Ages: Whispers of Kalixoria

**Veil of Ages** is a 2D necromancy kingdom simulation built with Godot 4.6 and C#. Lead a necromancer's journey from outcast to ruler, creating a unique society where the living and undead coexist.

> **Status: Pre-Alpha (v0.1.0)** — The core simulation is functional but the game is in early development. Expect missing features and rough edges.

## Current Features (v0.1.0)

- Procedurally generated village with 6 building types
- Multi-threaded entity AI with trait-based composition
- Need system (hunger, energy) driving autonomous behavior
- Memory and perception — entities only know what they've personally observed
- Resource economy: farming → milling → baking production chain
- Skill system with 5 skills and XP progression
- Day/night cycle with seasonal variation
- Time controls from pause to 25x speed
- Entity types: three villager jobs (farmer, baker, distributor), two undead types (zombies, skeletons), and player necromancer
- Cross-platform builds (Windows, Linux, macOS)
- JSON-driven data definitions for buildings, items, skills, and reactions

See the [CHANGELOG](https://github.com/azrazalea/Veil-of-Ages/blob/main/CHANGELOG.md) for release history.

## Documentation

### Design Documents

These documents describe the **full game vision**, not just what's currently implemented. See the feature list above for what's in the latest release.

- [Game Design Document](Game-Design-Document) — Core game vision, mechanics, and design philosophy
- [World & Beings Document](World-&-Beings-Document) — Lore, entity types, and world design
- [Systems Design Document](Systems-Design-Document) — Detailed system specifications
- [Technical Design Document](Technical-Design-Document) — Architecture and implementation details
- [Game Time and Calendar](Game-time-and-Calendar) — Time system, needs pacing, and calendar details

### Development

- [Development Information](Development-Information) — Links to all developer docs
- [Contributing](https://github.com/azrazalea/Veil-of-Ages/blob/main/CONTRIBUTING.md) — How to contribute

## Getting Started

Download the latest release from the [Releases page](https://github.com/azrazalea/Veil-of-Ages/releases), or see the [README](https://github.com/azrazalea/Veil-of-Ages#development-setup) for development setup instructions.
