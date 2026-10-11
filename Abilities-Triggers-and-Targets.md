# Abilities, Triggers & Target Selectors

Abilities are defined across any number of `.yml` files inside `plugins/RitualBosses/abilities/`. Every top-level key in an ability file is the **unique ability ID** referenced in a boss's `abilities:` list.

---

## Ability Structure

```yaml
ice_storm:
  description: "Periodically freezes and damages nearby players"
  trigger: TIMER                 # Trigger name (see the 22 triggers below)
  time: 12s                      # Interval when trigger is TIMER (minimum 0.25s)
  instant_apply: false           # If true, TIMER fires immediately upon spawn
  chance: 100                    # Activation probability (0 to 100%)
  cooldown: 8s                   # Minimum delay before this ability can fire again
  once: false                    # If true, only fires once per boss lifetime
  radius: 10                     # Detection radius for PLAYER_NEAR / PLAYER_LEAVE_RANGE
  value: 50                      # Health percentage threshold for HEALTH_BELOW / HEALTH_ABOVE
  phases: [1, 2]                 # Active only during these boss phases (empty = all phases)
  enabled: true
  conditions:
    - "%players_nearby:20% < 1 : %stop%"
  effects:
    - "PARTICLE_CIRCLE:SNOWFLAKE:6:35 @self"
    - "PLAY_SOUND_OUTLOUD:BLOCK_GLASS_BREAK:0.8:1.2 @self"
    - "WAIT:20"
    - "DAMAGE:8 @nearby_players:8"
    - "FREEZE:100 @nearby_players:8"
```

---

## All 22 Triggers

| Trigger | When It Fires | Default Target | Key Parameters |
|---|---|---|---|
| `SPAWN` | Immediately when the boss entity spawns. | `@self` | — |
| `TIMER` | Periodically every `time` interval while the boss is alive. | `@self` | `time: 10s`, `instant_apply: false` |
| `ATTACK` | When the boss deals melee damage to a player. | `@victim` (the player hit) | Supports damage modifiers before `WAIT` |
| `ATTACK_MOB` | When the boss deals damage to a non-player living entity. | `@victim` (the mob hit) | Supports damage modifiers before `WAIT` |
| `DEFENSE` | When the boss takes damage from **any** source. | `@attacker` | Supports `CANCEL_EVENT`, `HALF_DAMAGE`, etc. |
| `DEFENSE_PLAYER` | When the boss takes damage from a player. | `@attacker` (the player) | Supports damage modifiers before `WAIT` |
| `DEFENSE_PROJECTILE` | When the boss is hit by a projectile. | `@attacker` (the shooter) | Supports damage modifiers before `WAIT` |
| `HEALTH_BELOW` | When boss health drops below `value` percent. | `@self` | `value: 50` (recommended: `once: true`) |
| `HEALTH_ABOVE` | When boss health rises above `value` percent. | `@self` | `value: 80` |
| `PLAYER_NEAR` | When a player is within `radius` blocks (periodic check). | `@victim` (the nearby player) | `radius: 10` |
| `PLAYER_LEAVE_RANGE` | When a player who was inside `radius` moves outside of it. | `@victim` (the leaving player)| `radius: 18` |
| `PROJECTILE_HIT` | When a projectile fired by the boss hits an entity or block. | `@victim` / `@hit_location` | — |
| `KILL_PLAYER` | When the boss kills a player. | `@victim` (the slain player) | — |
| `TARGET_CHANGE` | When the boss AI switches combat target. | `@victim` (the new target) | — |
| `ENTER_COMBAT` | When the boss acquires its first combat target. | `@victim` | — |
| `LEAVE_COMBAT` | When the boss loses all combat targets. | `@self` | — |
| `MINION_DEATH` | When one of the boss's minions (`SPAWN_MINIONS` / `GUARD`) dies. | `@victim` (the minion) | — |
| `ALL_MINIONS_DEAD` | When the **last** remaining minion of the boss dies. | `@self` | Ideal for breaking phase shields |
| `PHASE_CHANGE` | When the boss enters a new phase via `SET_PHASE:<n>`. | `@self` | Filter by new phase using `phases: [2]` |
| `DEATH` | When the boss dies. | `@self` | Supports `REVIVE` to resurrect the boss |
| `DESPAWN` | When the boss despawns due to `despawn_after` timeout. | `@self` | — |
| `RITUAL_FAIL` | When a player attempts a ritual that fails due to limits/cooldowns/permissions. | `@victim` (the summoner) | — |
| `COMMAND` | Never fires automatically; invoked via `/rb trigger` or `RUN_ABILITY`. | `@self` | — |

---

## All 20 Target Selectors (`@targets`)

Append `@target` at the end of any effect line to specify who or where the effect applies (for example, `DAMAGE:6 @nearby_players:10`):

| Target Selector | Resolved Entities / Locations |
|---|---|
| `@self` | The boss entity itself. |
| `@victim` | The event subject (player hit, player entering range, slain minion, etc.). |
| `@attacker` | The entity or player that damaged the boss in `DEFENSE` / `DEFENSE_PLAYER`. |
| `@summoner` | The player who originally activated the ritual. |
| `@killer` | The player who killed the boss (or top damager on `DEATH`). |
| `@boss_target` | The boss AI's current target (`getTarget()`). |
| `@top_damager` | The player with the highest cumulative damage against the boss. |
| `@nearest_player` | The closest player to the boss (within 64 blocks). |
| `@random_player[:<radius>]` | One randomly chosen player within `<radius>` (default 32 blocks). |
| `@nearby_players[:<radius>]` | All Survival/Adventure players within `<radius>` (default 16 blocks). |
| `@all_players_nearby[:<radius>]` | All players within `<radius>` regardless of gamemode (default 32 blocks). |
| `@all_players` | All players in the same world as the boss. |
| `@lowest_health_player[:<radius>]` | The player with the lowest current health within `<radius>` (default 24 blocks). |
| `@highest_health_player[:<radius>]`| The player with the highest current health within `<radius>` (default 24 blocks). |
| `@minions` | All living minions belonging to this boss. |
| `@nearby_entities:<radius>` | All living entities (excluding the boss) within `<radius>`. |
| `@ritual_center` | The center coordinates where the ritual was activated. |
| `@boss_location` | The boss's current location. |
| `@random_location:<radius>` | A random ground location within `<radius>` blocks of the boss. |
| `@hit_location` | The exact impact location in `PROJECTILE_HIT`. |
