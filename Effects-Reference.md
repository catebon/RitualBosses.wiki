# Effects Reference (98 Effects)

Each line in `effects:` or `summon_effects:` follows the syntax:
```text
EFFECT_NAME:arg1:arg2:... @target
```
> **Note:** For effects whose final argument is text (`MESSAGE`, `ACTION_BAR`, `TITLE`, `SUBTITLE`, `CONSOLE_COMMAND`, `PLAYER_COMMAND`, `SET_NAME`, `BOSSBAR_TITLE`), colons (`:`) inside the text are preserved automatically.

---

## 1. Combat & Damage Modifiers (19)

> **Important:** Direct event modifiers (`INCREASE_DAMAGE`, `DECREASE_DAMAGE`, `DOUBLE_DAMAGE`, `HALF_DAMAGE`, `NEGATE_DAMAGE`, `CANCEL_EVENT`, `LIFESTEAL`, `IGNORE_ARMOR_PROTECTION`) must be placed **before any `WAIT`** inside attack or defense triggers (`ATTACK`, `ATTACK_MOB`, `DEFENSE*`).

| Effect & Syntax | Description | Example |
|---|---|---|
| `DAMAGE:<amount>` | Deals damage attributed to the boss (applies armor and knockback). | `DAMAGE:8 @nearby_players:6` |
| `DO_HARM:<amount>` | Deals generic unattributed damage. | `DO_HARM:5 @victim` |
| `REMOVE_HEALTH:<amount>` | Subtracts health directly, bypassing armor. | `REMOVE_HEALTH:4 @victim` |
| `TRUE_DAMAGE:<amount>` | True damage that bypasses armor, resistance, and absorption. | `TRUE_DAMAGE:6 @victim` |
| `INCREASE_DAMAGE:<%>` | Increases the current hit's damage by a percentage. | `INCREASE_DAMAGE:50 @self` |
| `DECREASE_DAMAGE:<%>` | Reduces the current hit's damage by a percentage. | `DECREASE_DAMAGE:40 @self` |
| `DOUBLE_DAMAGE` | Doubles the damage of the current hit (`x2`). | `DOUBLE_DAMAGE @self` |
| `HALF_DAMAGE` | Halves the damage of the current hit (`x0.5`). | `HALF_DAMAGE @self` |
| `NEGATE_DAMAGE:<amount>` | Subtracts a flat amount from the current hit's damage. | `NEGATE_DAMAGE:6 @self` |
| `CANCEL_EVENT` | Cancels the current attack or defense damage event completely. | `CANCEL_EVENT @self` |
| `IGNORE_ARMOR_PROTECTION` | Causes the current hit to ignore armor damage reduction. | `IGNORE_ARMOR_PROTECTION @self` |
| `LIFESTEAL:<%>` | Heals the boss by a percentage of the damage dealt. | `LIFESTEAL:50 @self` |
| `STEAL_HEALTH:<amount>` | Drains `N` health from each target and heals the boss by the same amount. | `STEAL_HEALTH:4 @nearby_players:8` |
| `BLEED:<dmg>:<ticks>:<interval>` | Inflicts periodic bleed damage over `<ticks>` every `<interval>` ticks. | `BLEED:2:100:20 @victim` |
| `BURN:<seconds>` | Sets the target on fire for `N` seconds. | `BURN:5 @victim` |
| `FREEZE:<ticks>` | Applies powder-snow freezing to the target. | `FREEZE:140 @victim` |
| `EXTINGUISH` | Extinguishes fire on the target immediately. | `EXTINGUISH @self` |
| `KILL` | Instantly kills the target entity. | `KILL @minions` |
| `DISARM` | Drops the player's main-hand item onto the ground. | `DISARM @victim` |

---

## 2. Health, Armor & Screen Overlays (13)

| Effect & Syntax | Description | Example |
|---|---|---|
| `HEAL:<amount>` | Restores a flat amount of health to the target. | `HEAL:40 @self` |
| `HEAL_PERCENT:<%>` | Restores a percentage of the target's maximum health. | `HEAL_PERCENT:15 @self` |
| `SET_HEALTH:<amount>` | Sets the target's exact health value. | `SET_HEALTH:300 @self` |
| `INVINCIBLE:<ticks>` | Grants invulnerability (`noDamageTicks`) for `N` ticks (`20 ticks = 1s`). | `INVINCIBLE:60 @self` |
| `REVIVE` | Used inside a `DEATH` trigger to prevent death and resurrect the boss. | `REVIVE @self` |
| `ADD_FOOD:<amount>` | Adds (or subtracts if negative) hunger points on the target player. | `ADD_FOOD:-6 @victim` |
| `REMOVE_ARMOR:<SLOT>` | Unequips an armor slot (`HELMET`, `CHESTPLATE`, `LEGGINGS`, `BOOTS`) into inventory/ground. | `REMOVE_ARMOR:HELMET @victim` |
| `REMOVE_RANDOM_ARMOR` | Unequips a randomly chosen worn armor piece from the player. | `REMOVE_RANDOM_ARMOR @victim` |
| `ADD_DURABILITY_ARMOR:<n>`| Repairs (`+n`) or damages (`-n`) all worn armor pieces on the player. | `ADD_DURABILITY_ARMOR:-10 @victim` |
| `SHUFFLE_HOTBAR` | Randomly shuffles the 9 slots of the player's hotbar. | `SHUFFLE_HOTBAR @victim` |
| `PUMPKIN:<ticks>` | Temporarily places a pumpkin overlay on the player's head/screen. | `PUMPKIN:60 @victim` |
| `SNOWBLIND:<ticks>` | Applies a blinding snowstorm effect to the player. | `SNOWBLIND:80 @victim` |
| `SCREEN_FREEZE:<ticks>` | Displays the frost vignette overlay on the player's screen. | `SCREEN_FREEZE:100 @nearby_players:10` |

---

## 3. Potions & Status Cleansing (4)

| Effect & Syntax | Description | Example |
|---|---|---|
| `POTION:<type>:<level>:<ticks>` | Applies a potion effect (levels start at `1`). | `POTION:SLOWNESS:2:100 @victim` |
| `POTION_OVERRIDE:<type>:<level>:<ticks>` | Forces a potion effect, overwriting existing effects of the same type. | `POTION_OVERRIDE:WEAKNESS:2:120 @victim` |
| `CURE:<type>` | Removes a specific potion effect from the target. | `CURE:POISON @self` |
| `CURE_ALL` | Clears all active potion effects from the target. | `CURE_ALL @self` |

---

## 4. Movement, Teleportation & Crowd Control (13)

| Effect & Syntax | Description | Example |
|---|---|---|
| `BOOST:[dir]:<strength>` | Launches the target (`UP`, `FORWARD`, `BACKWARD`, `LEFT`, `RIGHT`). | `BOOST:UP:1.1 @nearby_players:6` |
| `PULL_CLOSER:<strength>` | Pulls targets toward the boss's position. | `PULL_CLOSER:1.2 @nearby_players:15` |
| `PULL_AWAY:<strength>` | Pushes targets away from the boss's position. | `PULL_AWAY:1.5 @nearby_players:8` |
| `LAUNCH:<x>:<y>:<z>` | Applies an exact velocity vector `(x, y, z)` to the target. | `LAUNCH:0:1.2:0 @victim` |
| `TELEPORT` | Teleports the boss to the `@target` location. | `TELEPORT @random_player:20` |
| `TELEPORT_BEHIND` | Teleports the boss directly behind the `@target`. | `TELEPORT_BEHIND @victim` |
| `TELEPORT_TO_TARGET` | Teleports the boss to its current AI combat target. | `TELEPORT_TO_TARGET @self` |
| `TELEPORT_RANDOM:<radius>`| Teleports each target to a random safe ground position within `<radius>`. | `TELEPORT_RANDOM:12 @self` |
| `SWAP_POSITION` | Swaps the boss's position with the target's position. | `SWAP_POSITION @victim` |
| `STOP_KNOCKBACK` | Cancels knockback from the current hit. | `STOP_KNOCKBACK @self` |
| `DISABLE_KNOCKBACK:<ticks>` | Grants temporary knockback immunity for `N` ticks. | `DISABLE_KNOCKBACK:100 @self` |
| `SET_SPEED:<value>` | Updates the boss's base movement speed attribute. | `SET_SPEED:0.35 @self` |
| `ROOT:<ticks>` | Immobilizes the target in place for `N` ticks. | `ROOT:60 @victim` |

---

## 5. Projectiles & Spawns (10)

| Effect & Syntax | Description | Example |
|---|---|---|
| `PROJECTILE:<type>[:<speed>]` | Fires a projectile (`ARROW`, `TRIDENT`, `SNOWBALL`, `WITHER_SKULL`, `WIND_CHARGE`, etc.) from the boss toward the target. | `PROJECTILE:WITHER_SKULL:1.6 @victim` |
| `FIREBALL` | Launches an explosive fireball from the boss toward the target. | `FIREBALL @victim` |
| `SPAWN_ARROWS:<amount>` | Fires a circular volley of arrows around the target location. | `SPAWN_ARROWS:16 @self` |
| `SPAWN_BLOCKS:<mat>:<damage>` | Launches flying blocks that deal damage upon landing. | `SPAWN_BLOCKS:PACKED_ICE:8 @self` |
| `FALLING_BLOCKS:<mat>:<amt>:<radius>` | Rains falling blocks down within a radius around the target. | `FALLING_BLOCKS:MAGMA_BLOCK:12:8 @self` |
| `SPAWN_ENTITY:<type>:<amt>[:<name>]` | Spawns vanilla entities at the target location. | `SPAWN_ENTITY:BLAZE:2:&6Servant @self` |
| `SPAWN_MINIONS:<type>:<amt>:<hp>` | Spawns tracked boss minions (triggers `MINION_DEATH` and `ALL_MINIONS_DEAD`). | `SPAWN_MINIONS:WITHER_SKELETON:3:40 @self` |
| `GUARD:<type>:<seconds>:<amount>` | Spawns temporary minion guards that automatically despawn after `N` seconds. | `GUARD:VEX:15:3 @self` |
| `SPAWN_BOSS:<boss_id>` | Spawns another RitualBosses boss at the target location. | `SPAWN_BOSS:skeleton_king @self` |
| `SPAWN_MYTHIC_MOB:<id>[:<lvl>][:<amt>]` | Spawns one or more **MythicMobs** entities (tracked as minions if spawned by a boss). | `SPAWN_MYTHIC_MOB:SkeletalKnight:2:3 @self` |

---

## 6. Explosions, Blocks & Environment (10)

| Effect & Syntax | Description | Example |
|---|---|---|
| `LIGHTNING:[true/false]` | Strikes lightning (`false` = visual effect only, `true` = real damage and fire). | `LIGHTNING:false @victim` |
| `EXPLODE:<power>:<fire>:<break>` | Creates an explosion (`true`/`false` for fire and block breaking). | `EXPLODE:3:false:false @victim` |
| `TNT:[damage]:[radius]` | Spawns primed TNT that damages nearby entities without destroying terrain. | `TNT:10:5 @victim` |
| `SHOCKWAVE:<radius>:<dmg>:<kb>` | Expanding ring shockwave that damages and knocks back nearby entities. | `SHOCKWAVE:8:10:1.6 @self` |
| `SET_BLOCK:<material>` | Places a block at the target location (if replaceable). | `SET_BLOCK:COBWEB @victim` |
| `BREAK_BLOCK` | Breaks replaceable blocks at the target location with block particles. | `BREAK_BLOCK @hit_location` |
| `SET_BLOCKS_RADIUS:<mat>:<r>:<ticks>` | Temporarily replaces floor blocks within radius `<r>` and **automatically restores them** after `<ticks>`. | `SET_BLOCKS_RADIUS:BLUE_ICE:6:120 @self` |
| `FIRE_RING:<radius>` | Creates a multi-wave ring of flame and lava particles that ignites entities in the ring. | `FIRE_RING:5 @self` |
| `SET_WEATHER:<CLEAR\|RAIN\|THUNDER>:<ticks>` | Sets the world weather for `N` ticks. | `SET_WEATHER:THUNDER:1200` |
| `SET_TIME:<tick>` | Sets the world time (`0` = dawn, `6000` = noon, `18000` = midnight). | `SET_TIME:18000` |

---

## 7. Visuals, Audio & BossBar (16)

| Effect & Syntax | Description | Example |
|---|---|---|
| `MESSAGE:<text>` | Sends a chat message to target players (`%player%` placeholder supported). | `MESSAGE:&cTremble before me! @all_players_nearby:30` |
| `ACTION_BAR:<text>` | Displays an action bar message to target players. | `ACTION_BAR:&bFreezing blast incoming! @nearby_players:15` |
| `TITLE:<text>` | Displays a title on screen. | `TITLE:&4&lRUN! @nearby_players:12` |
| `SUBTITLE:<text>` | Displays a subtitle on screen. | `SUBTITLE:&7The ground shakes... @nearby_players:20` |
| `TITLE_FULL:<title>:<sub>:<in>:<stay>:<out>` | Displays a title and subtitle with custom fade/stay times in ticks. | `TITLE_FULL:&cPhase 2:&7Unbound Fury:10:50:20 @all_players_nearby:40` |
| `PARTICLE:<type>:<amount>:<offset>` | Spawns Bukkit particles at the target location. | `PARTICLE:SNOWFLAKE:40:1.2 @self` |
| `PARTICLE_LINE:<type>:<amt>:<points>` | Draws a particle beam from the boss to each `@target`. | `PARTICLE_LINE:SOUL_FIRE_FLAME:2:25 @victim` |
| `PARTICLE_CIRCLE:<type>:<r>:<points>` | Draws a horizontal ring of particles around the target. | `PARTICLE_CIRCLE:FLAME:5:40 @self` |
| `PARTICLE_SPIRAL:<type>:<r>:<height>` | Draws an ascending particle spiral at the target. | `PARTICLE_SPIRAL:PORTAL:2.5:4 @self` |
| `PLAY_SOUND:<sound>:<pitch>:<vol>` | Plays a sound only to players in `@target`. | `PLAY_SOUND:ENTITY_ENDERMAN_TELEPORT:1:1 @victim` |
| `PLAY_SOUND_OUTLOUD:<sound>:<pitch>:<vol>`| Broadcasts a positional sound in the world at the target location. | `PLAY_SOUND_OUTLOUD:ENTITY_WITHER_SPAWN:0.8:1.5 @self` |
| `FIREWORK:[color]:[fade]:[type]:[power]`| Launches a firework (`BALL`, `BALL_LARGE`, `STAR`, `BURST`, `CREEPER`). | `FIREWORK:PURPLE:PINK:BALL_LARGE:1 @self` |
| `BLOOD` | Spawns a redstone blood-splatter particle effect on the target. | `BLOOD @victim` |
| `BOSSBAR_COLOR:<color>` | Dynamically changes the BossBar color (`RED`, `BLUE`, `PURPLE`, `PINK`, `YELLOW`, `GREEN`, `WHITE`). | `BOSSBAR_COLOR:RED @self` |
| `BOSSBAR_TITLE:<text>` | Dynamically updates the BossBar title. | `BOSSBAR_TITLE:&4&lBerserk Mode @self` |
| `GLOW:<ticks>` | Applies the glowing outline effect to the target for `N` ticks. | `GLOW:100 @victim` |

---

## 8. Items, Experience & Vault Economy (7)

| Effect & Syntax | Description | Example |
|---|---|---|
| `GIVE_ITEM:<mat\|custom_id>:[amt]` | Gives a vanilla material or `items.yml` item to target players. | `GIVE_ITEM:frost_heart:1 @killer` |
| `TAKE_AWAY:<material>:<amount>` | Removes up to `N` items of that material from the player's inventory. | `TAKE_AWAY:GOLDEN_APPLE:1 @victim` |
| `DROP_ITEM:<mat\|custom_id>:<amt>` | Drops the item naturally at the target location. | `DROP_ITEM:DIAMOND:3 @self` |
| `EXP:<amount>` | Spawns experience orbs at the target location. | `EXP:200 @self` |
| `ADD_MONEY:<amount>` | Deposits money into the player's **Vault** account. | `ADD_MONEY:500 @killer` |
| `REMOVE_MONEY:<amount>` | Withdraws money from the player's **Vault** account. | `REMOVE_MONEY:50 @victim` |
| `STEAL_MONEY:<amount>` | Withdraws money from the player's **Vault** account. | `STEAL_MONEY:100 @victim` |

---

## 9. Flow Control, Commands, Phases & Variables (13)

| Effect & Syntax | Description | Example |
|---|---|---|
| `WAIT:<ticks>` | Pauses ability execution for `N` ticks (`20 ticks = 1s`) before running subsequent lines. | `WAIT:40` |
| `REPEAT:<times>:<interval_ticks>:<effect>` | Repeats an effect `N` times every `<interval>` ticks, inheriting the line's `@target`. | `REPEAT:4:15:LIGHTNING:false @random_player:20` |
| `RUN_ABILITY:<name>` | Immediately executes another ability defined in `abilities/*.yml`. | `RUN_ABILITY:ice_storm @self` |
| `ADD_ABILITY:<name>` | Dynamically attaches an ability to the boss mid-fight. | `ADD_ABILITY:meteor_rain @self` |
| `REMOVE_ABILITY:<name>` | Removes an active ability from the boss. | `REMOVE_ABILITY:basic_slash @self` |
| `DISABLE_ABILITY:<name>:<seconds>` | Temporarily disables an ability on the boss for `N` seconds. | `DISABLE_ABILITY:ice_storm:20 @self` |
| `SET_PHASE:<phase>` | Sets the boss's phase (updates BossBar and fires `PHASE_CHANGE`). | `SET_PHASE:2 @self` |
| `SET_VARIABLE:<name>:<value>` | Stores a custom variable on the boss (read via `%var:<name>%`). | `SET_VARIABLE:shield:1 @self` |
| `ADD_VARIABLE:<name>:<number>` | Adds (or subtracts) a number to `%var:<name>%`. | `ADD_VARIABLE:combo_count:1 @self` |
| `INVERT_VARIABLE:<name>` | Toggles `%var:<name>%` between `0` and `1` (or `true`/`false`). | `INVERT_VARIABLE:shield @self` |
| `RANDOM_EFFECT:<ef1>\|<ef2>\|<ef3>` | Randomly selects and executes one of the pipe-separated effects. | `RANDOM_EFFECT:FIREBALL\|LIGHTNING:true @victim` |
| `CONSOLE_COMMAND:<command>` | Executes a console command (`%player%` placeholder supported). | `CONSOLE_COMMAND:effect give %player% glowing 5 0 @victim` |
| `PLAYER_COMMAND:<command>` | Makes each target player execute a command. | `PLAYER_COMMAND:spawn @victim` |
| `STOP` | Terminates execution of the remaining lines in the current ability. | `STOP` |

---

## 10. Boss Entity Control (7)

| Effect & Syntax | Description | Example |
|---|---|---|
| `SET_NAME:<text>` | Updates the custom name tag above the boss. | `SET_NAME:&#FF0055&lFinal Form @self` |
| `SET_SCALE:<scale>` | Changes the physical scale of the boss in real time (`0.1` to `10.0`). | `SET_SCALE:1.8 @self` |
| `SET_AI:<true/false>` | Enables or disables boss AI movement/pathfinding (ideal during `WAIT` casts). | `SET_AI:false @self` |
| `SET_TARGET` | Forces the boss AI to target the resolved `@target`. | `SET_TARGET @lowest_health_player:25` |
| `CLEAR_TARGET` | Clears the boss's current combat target. | `CLEAR_TARGET @self` |
| `DESPAWN` | Immediately removes the boss without dropping loot. | `DESPAWN @self` |
| `EQUIP:<SLOT>:<mat\|custom_id>` | Equips an item on the boss in real time (`MAIN_HAND`, `OFF_HAND`, `HELMET`, `CHESTPLATE`, `LEGGINGS`, `BOOTS`). | `EQUIP:MAIN_HAND:NETHERITE_AXE @self` |
