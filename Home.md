# RitualBosses Documentation

**RitualBosses** is a lightweight, high-performance custom boss and altar summoning engine for **Paper 1.21.x** Minecraft servers. It allows server administrators and content creators to design physical 1D, 2D, and 3D structures in the world that summon custom bosses or **MythicMobs** entities, driven by a declarative YAML ability engine (**Triggers → Conditions → Effects → Targets**).

---

## Documentation Index

| Guide | Contents |
|---|---|
| **[Ritual System](Ritual-System)** | Defining structures in `rituals/*.yml` using `layers` (3D), `pattern` (2D), or `stack` (1D), activators, summon effects, and the `/rb ritual` ghost-block preview. |
| **[Boss Configuration & MythicMobs](Boss-Configuration)** | Configuring `bosses/*.yml`, linking rituals (`ritual: <id>`), integrating `mythic_mob`, multi-phase BossBars, limits, cooldowns, and drop distribution (`TOP_DAMAGE`, `KILLER`, `ALL_PARTICIPANTS`). |
| **[Abilities, Triggers & Targets](Abilities-Triggers-and-Targets)** | Structure of `abilities/*.yml`, complete reference table for all **22 Triggers** and all **20 Target Selectors (`@target`)**. |
| **[Effects Reference (98)](Effects-Reference)** | Complete syntax, description, and YAML examples for all **98 built-in effects** across 10 categories. |
| **[Conditions & Variables](Conditions-and-Variables)** | Mathematical conditions, quick checks (`has_permission`, `is_in_region`), all **39 built-in variables**, and custom boss variables (`%var:<name>%`). |
| **[Items, Commands & Developer API](Items-Commands-and-API)** | Creating custom items in `items/*.yml`, command and permission tables, localization (`lang/*.yml`), and the Java Developer API. |
| **[Advanced Example: 3-Phase Boss](Advanced-Example-Multi-Phase-Boss)** | Production-ready configuration for a 3-phase boss (**Malakor, Emperor of the Eclipse**) featuring an invulnerable minion shield and one-time resurrection. |

---

## Core Features

* **Decoupled Rituals and Bosses**: Define physical altars independently in `rituals/*.yml` and link them to any boss in `bosses/*.yml` via `ritual: <ritual_id>`.
* **Native MythicMobs Support**: Summon MythicMobs bosses from RitualBosses altars while preserving or overriding their stats, or spawn MythicMobs minions mid-fight with `SPAWN_MYTHIC_MOB`.
* **Client-Side Ghost Block Preview (`/rb ritual`)**: Projects client-side ghost blocks (`sendBlockChange`) and block particles showing players exactly which blocks are missing to complete an altar, without modifying real server blocks.
* **4-Way Horizontal Rotation Detection**: 2D and 3D structures are automatically recognized facing North, South, East, or West.
* **Zero Background Lag**:
  * Structures are only checked on player interaction or block placement—never via continuous chunk scanning.
  * Entities are configured inside Paper's pre-spawn consumer so attributes, scale, and equipment are sent in a single network packet.
  * Altar consumption bypasses cascading block physics updates.
* **Configuration Validator (`/rb validate`)**: Audits all YAML files and reports exact file paths, keys, and suggestions for invalid materials, sounds, particles, abilities, or missing translation keys.

---

## 5-Minute Quick Start

1. Place `RitualBosses-1.0.0.jar` into your server's `plugins/` folder and start the server.
2. The plugin generates the default configuration tree inside `plugins/RitualBosses/`:
   ```text
   plugins/RitualBosses/
   ├── config.yml
   ├── rituals/
   │   └── rituals.yml          # Altars (frost_altar, skeleton_totem, nether_shrine, void_altar)
   ├── bosses/
   │   ├── frost_golem.yml      # Iron Golem boss (2D pattern ritual)
   │   ├── skeleton_king.yml    # Wither Skeleton boss (1D stack ritual)
   │   ├── nether_lord.yml      # Piglin Brute boss (3D layers + PLACE_LAST_BLOCK)
   │   └── end_guardian.yml     # Enderman boss (3D layers + custom item activator)
   ├── abilities/
   │   ├── example_combat.yml
   │   ├── example_phases.yml
   │   └── example_utility.yml
   ├── items/
   │   └── items.yml
   └── lang/
       ├── en.yml
       └── es.yml
   ```
3. Useful in-game commands to test right away:
   * `/rb list` — List all loaded bosses.
   * `/rb ritual end_guardian` — Display the altar layout in chat and project ghost blocks in the world.
   * `/rb give <player> void_core` — Give yourself the custom activator item for the End Guardian.
   * `/rb spawn frost_golem` — Spawn a boss directly at your location.
