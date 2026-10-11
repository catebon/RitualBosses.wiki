# Ritual System (`rituals/*.yml`)

In **RitualBosses**, physical altar definitions are decoupled from boss configurations. All rituals are stored inside `plugins/RitualBosses/rituals/` (for example in `rituals/rituals.yml` or split across multiple `.yml` files).

Each top-level key in a ritual file is the **unique ritual ID**, which is referenced in a boss file via `ritual: <ritual_id>`.

---

## Structure Formats

Every ritual must use **exactly one** of the following three structure formats:

### 1. `layers` — 3D Horizontal Slices (Recommended for Altars and Shrines)
A list of horizontal top-down slices (North = top row, South = bottom row, West = left column, East = right column), ordered **from the bottom layer (`Y=0`) to the top layer (`Y=1`, `Y=2`, ...)**.

```yaml
void_altar:
  layers:
    - # Layer 0 (Floor, Y=0)
      - "OOO"
      - "OCO"
      - "OOO"
    - # Layer 1 (Middle pillars, Y=1)
      - "E E"
      - "   "
      - "E E"
    - # Layer 2 (Capstone, Y=2)
      - "   "
      - " B "
      - "   "
  legend:
    O: OBSIDIAN
    C: CRYING_OBSIDIAN
    E: END_ROD
    B: END_STONE_BRICKS
  activator:
    type: ITEM_RIGHT_CLICK
    item: void_core      # Custom item ID from items.yml or Bukkit Material
    consume_item: true
  consume_blocks: true
  offset:
    x: 0.0
    y: 1.0
    z: 0.0
  summon_effects:
    - "LIGHTNING:false @ritual_center"
    - "PARTICLE_SPIRAL:PORTAL:2:3 @ritual_center"
    - "PLAY_SOUND_OUTLOUD:ENTITY_WARDEN_EMERGE:1:0.8 @ritual_center"
```

---

### 2. `pattern` — 2D Front View (Golem / Wither Style)
A list of strings representing a vertical front view, where the **first row is the top** and the **last row is the bottom**. Recognized automatically in all 4 horizontal rotations.

```yaml
frost_altar:
  pattern:
    - " P "   # Top row: Carved Pumpkin
    - "III"   # Middle row: 3 Packed Ice
    - " I "   # Bottom row: 1 Packed Ice
  legend:
    P: CARVED_PUMPKIN
    I: PACKED_ICE
  activator:
    type: ITEM_RIGHT_CLICK
    item: NETHER_STAR
    consume_item: true
  consume_blocks: true
```

---

### 3. `stack` — 1D Vertical Column (Totems)
A vertical `1x1` column of materials listed **from top to bottom** (does not require a `legend` section).

```yaml
skeleton_totem:
  stack:
    - WITHER_SKELETON_SKULL   # Top block (Y=3)
    - SOUL_SAND               # (Y=2)
    - BONE_BLOCK              # (Y=1)
    - BONE_BLOCK              # Base block on the ground (Y=0)
  activator:
    type: ITEM_RIGHT_CLICK
    item: skeleton_crown
    consume_item: true
  consume_blocks: true
```

---

## Legend Keys and Wildcards

The `legend` map binds each single character in `layers` or `pattern` to a block matcher:
* **Space `' '` (whitespace)**: Ignored cell (any block or air is allowed at that coordinate).
* **`AIR`**: Explicitly requires air at that position.
* **`ANY_SOLID`**: Accepts any solid block at that position.
* **Any Bukkit `Material` name**: e.g. `OBSIDIAN`, `CRYING_OBSIDIAN`, `GILDED_BLACKSTONE`, `LODESTONE`.

---

## Activator Types (`activator.type`)

| Type | Activation Method | Additional Options |
|---|---|---|
| `ITEM_RIGHT_CLICK` | Right-clicking **any block of the completed structure** with the required item in the main hand. | `item: <Material or custom item ID>`<br>`consume_item: true/false` |
| `PLACE_LAST_BLOCK` | Triggers automatically as soon as a player places the final block that completes the structure. | No `item` required. |
| `COMMAND` | Looking at the structure and running `/rb summon <boss>`. | Useful for server events or NPCs. |

---

## In-Game Ghost Block Guide (`/rb ritual`)

Players or administrators can inspect how to build any ritual by running:
```text
/rb ritual <boss_or_ritual_id>
```
1. **Chat Diagram**: Displays the layers, front pattern, or vertical stack along with the material legend and activator details.
2. **Smart Structure Snapping**: If the player has already placed part of the altar nearby, the preview automatically snaps to their existing blocks and rotation.
3. **Matched Blocks**: Correctly placed blocks are highlighted with green particles.
4. **Missing Ghost Blocks**: Missing positions render client-side **ghost blocks** (`sendBlockChange`) and matching block particles for 15 seconds without altering the real world state.

---

## Summoning a MythicMobs Entity Directly from a Ritual

In addition to linking a ritual inside `bosses/<boss>.yml`, you can bind a ritual directly to a **MythicMobs** internal mob name inside `rituals/rituals.yml`:

```yaml
skeletal_knight_altar:
  mythic_mob: SkeletalKnight   # Internal mob name in MythicMobs
  mythic_level: 2              # Optional MythicMobs level
  layers:
    - - "OOO"
      - "OCO"
      - "OOO"
  legend:
    O: OBSIDIAN
    C: CRYING_OBSIDIAN
  activator:
    type: ITEM_RIGHT_CLICK
    item: NETHER_STAR
    consume_item: true
  consume_blocks: true
```
If no file in `bosses/*.yml` references `skeletal_knight_altar`, the plugin automatically creates a wrapper definition so activating the altar spawns that MythicMobs entity.
