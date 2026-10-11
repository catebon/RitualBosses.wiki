# Boss Configuration (`bosses/*.yml`) & MythicMobs Integration

Each `.yml` file inside `plugins/RitualBosses/bosses/` defines a boss whose **internal ID** is the filename without `.yml` (for example, `bosses/end_guardian.yml` → ID `end_guardian`).

---

## Complete Boss Schema

```yaml
# Display name above the entity and in %boss_name% placeholders
# Supports legacy & codes and &#RRGGBB hex colors
name: "&#9B30FF&lEnd Guardian"

# Living Bukkit EntityType (optional when mythic_mob is specified)
type: ENDERMAN

# Optional: spawn a MythicMobs entity instead of a vanilla mob
# mythic_mob: EndGuardianMythic
# mythic_level: 1

# Ritual ID defined in rituals/*.yml
ritual: void_altar

# Base attributes (when using mythic_mob, omitted attributes keep their MythicMobs values)
health: 650
damage: 18
speed: 0.32
armor: 14
knockback_resistance: 0.9
scale: 1.4
glowing: true
ai: true

# Equipment slots: helmet, chestplate, leggings, boots, main_hand, off_hand
equipment:
  main_hand:
    material: NETHERITE_SWORD
    enchantments:
      - "SHARPNESS:5"
  helmet:
    material: NETHERITE_HELMET
    enchantments:
      - "PROTECTION:4"

# Adventure BossBar with per-phase overrides
bossbar:
  enabled: true
  title: "&#9B30FF&lEnd Guardian"
  color: PURPLE          # PINK | BLUE | RED | GREEN | YELLOW | PURPLE | WHITE
  style: SEGMENTED_20    # PROGRESS | SEGMENTED_6 | SEGMENTED_10 | SEGMENTED_12 | SEGMENTED_20
  visible_radius: 70
  phases:
    2:
      title: "&#FF00FF&lVoid-Unbound Guardian"
      color: PINK
    3:
      title: "&#FF2222&lApocalyptic Guardian"
      color: RED

# Summoning limits and cooldowns
limits:
  player_cooldown: 30m              # Per-player cooldown (units: ms, t, s, m, h, d)
  global_cooldown: 10m              # Server-wide cooldown for this boss
  max_active: 1                     # Maximum concurrent active instances on the server
  max_active_per_player: 1          # Maximum concurrent instances per summoner
  allowed_worlds:                   # Worlds where the ritual is allowed
    - world
    - world_the_end
  permission: "ritualbosses.summon.end_guardian"
  despawn_after: 20m                # Auto-despawn timeout if not defeated
  min_distance_between_bosses: 50   # Minimum distance in blocks from any other active boss

# Abilities defined in abilities/*.yml
abilities:
  - spawn_intro
  - void_pull
  - enter_phase_2
  - death_finale

# Loot table and reward distribution
drops:
  exp: 1200
  distribution: TOP_DAMAGE          # KILLER | TOP_DAMAGE | ALL_PARTICIPANTS
  items:
    - item: guardian_blade          # Custom item ID from items/*.yml
      amount: "1"
      chance: 35
    - material: ENDER_PEARL         # Vanilla Bukkit Material
      amount: "8-16"                # Fixed integer or min-max range
      chance: 100
  commands:
    - "give %killer% diamond 5"

# Broadcast message on death (leave empty "" if handled by a DEATH ability)
messages:
  on_death: "&#9B30FF&lEnd Guardian &7was defeated! Top damage: &e%top_damager% &8(&c%top_damage_amount% HP&8)"
```

---

## MythicMobs Integration

If **MythicMobs** is installed on your server, RitualBosses integrates with it seamlessly:

1. **Linking a MythicMob to a Ritual**:
   In `bosses/my_boss.yml`, specify:
   ```yaml
   name: "&#FF4500&lIgnis King"
   mythic_mob: IgnisKing    # Internal mob name in MythicMobs
   mythic_level: 3          # Optional level
   ritual: nether_shrine    # Ritual ID from rituals/*.yml
   ```
2. **Selective Attribute Overrides**:
   * Any stat omitted from the RitualBosses YAML (`health`, `damage`, `speed`, `armor`, `scale`, `equipment`, `name`) preserves the value configured in MythicMobs (including custom 3D models attached via MythicMobs).
   * Any stat or section explicitly defined in RitualBosses (`health`, `bossbar`, `limits`, `abilities`, `drops`) is applied on top, giving you multi-phase BossBars, summoning limits, cooldowns, damage leaderboards (`%top_damager%`), and RitualBosses abilities.
3. **Spawning MythicMobs Minions in Abilities**:
   Use the effect `SPAWN_MYTHIC_MOB:<internal_name>[:<level>][:<amount>]` inside any ability in `abilities/*.yml`.

---

## Drop Distribution Modes (`drops.distribution`)

* **`TOP_DAMAGE`**: Item drops and `%killer%` reward commands are awarded to the player who dealt the **highest total damage** during the fight.
* **`KILLER`**: Awarded to the player who landed the final blow (falls back to `TOP_DAMAGE` if the boss died to environmental damage).
* **`ALL_PARTICIPANTS`**: Every player who dealt damage to the boss receives an independent loot roll and reward command execution.
