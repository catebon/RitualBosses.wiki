# Conditions & Variables

**Conditions** evaluate whether an ability should execute, abort, or modify its activation probability based on boss state, player state, or world conditions.

---

## Condition Syntax

Each entry in `conditions:` follows the format:
```yaml
conditions:
  - "<left_side> <operator> <right_side> : <action>"
```

### Supported Operators
* Numeric or string comparison: `==`, `!=`, `<`, `>`, `<=`, `>=`
* Substring matching: `contains`, `!contains`
* **Inline arithmetic**: `+`, `-`, `*`, `/` are supported on either side (for example, `%boss_health% < %boss_max_health% * 0.25`).

### Condition Actions
| Action | Behavior When Condition Is TRUE | Behavior When Condition Is FALSE |
|---|---|---|
| `%stop%` | Immediately **cancels** the ability. | Continues to the next condition. |
| `%continue%` | Continues to the next condition. | Immediately **cancels** the ability. |
| `%chance:N%` | Overrides the ability's activation chance to `N%` (e.g. `%chance:80%`). | Keeps the current activation chance. |

---

## Quick Checks

In addition to variable comparisons, you can test the target player directly with quick checks:

```yaml
conditions:
  # Cancel if the target player has this permission node
  - "has_permission:ritualbosses.admin : %stop%"

  # Only continue if the player currently has the SLOWNESS potion effect
  - "has_effect:SLOWNESS : %continue%"

  # Cancel if inside the WorldGuard region named 'spawn'
  - "is_in_region:spawn : %stop%"

  # Guarantee activation if the player is holding or carrying a SHIELD
  - "has_item:SHIELD : %chance:100%"
```

---

## All 39 Built-in Variables (`%...%`)

Variables can be used inside `conditions:` as well as inside `effects:` arguments and text (messages, titles, commands, or numeric parameters):

### Boss Variables
| Variable | Description |
|---|---|
| `%boss_health%` | Current health of the boss. |
| `%boss_max_health%` | Maximum health of the boss. |
| `%boss_health_percent%` | Current health percentage of the boss (`0` to `100`). |
| `%boss_phase%` | Current phase number of the boss (starts at `1`). |
| `%boss_age%` | Seconds elapsed since the boss was spawned. |
| `%boss_name%` | Formatted display name of the boss. |
| `%players_nearby:<radius>%` | Number of players within `<radius>` blocks of the boss. |
| `%minions_alive%` | Number of currently living minions belonging to the boss. |
| `%top_damager%` | Name of the player with the highest total damage dealt to the boss. |
| `%top_damage_amount%` | Total damage dealt by `%top_damager%`. |
| `%new_phase%` | The phase number just entered (during `PHASE_CHANGE`). |
| `%old_phase%` | The previous phase number (during `PHASE_CHANGE`). |
| `%var:<name>%` | Value of a custom per-boss variable set via `SET_VARIABLE` (defaults to `0`). |

### Player / Victim / Combat Variables
| Variable | Description |
|---|---|
| `%victim%` | Name of the target entity or player (`@victim`). |
| `%victim_health%` | Current health of the victim. |
| `%victim_health_percent%` | Current health percentage of the victim (`0` to `100`). |
| `%victim_is_sneaking%` | `true` if the victim is sneaking, `false` otherwise. |
| `%victim_is_sprinting%` | `true` if the victim is sprinting. |
| `%victim_is_flying%` | `true` if the victim is flying. |
| `%victim_in_water%` | `true` if the victim is in water. |
| `%victim_item%` | Material name of the item in the victim's main hand (e.g. `NETHERITE_SWORD`). |
| `%victim_distance%` | Distance in blocks between the boss and the victim. |
| `%attacker%` | Name of the attacker in `DEFENSE` events. |
| `%summoner%` | Name of the player who summoned the boss. |
| `%damage%` | Damage amount of the current hit in `ATTACK` or `DEFENSE`. |
| `%damage_cause%` | Bukkit `DamageCause` name (e.g. `ENTITY_ATTACK`, `PROJECTILE`, `FIRE`). |

### World & Random Variables
| Variable | Description |
|---|---|
| `%world%` | Name of the world (e.g. `world`, `world_nether`). |
| `%biome%` | Biome name at the boss's location (e.g. `SNOWY_PLAINS`). |
| `%time%` | World time in ticks (`0` to `24000`). |
| `%is_day%` | `true` during daytime (`time < 12300` or `> 23850`). |
| `%is_raining%` | `true` if it is currently raining or snowing. |
| `%is_thunder%` | `true` if a thunderstorm is active. |
| `%light_level%` | Block light level (`0` to `15`) at the boss's position. |
| `%y%` | Current Y coordinate of the boss. |
| `%random:<min>-<max>%` | Random integer between `<min>` and `<max>` inclusive (e.g. `%random:1-100%`). |
