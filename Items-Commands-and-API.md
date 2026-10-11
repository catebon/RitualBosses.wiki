# Items, Commands, Localization & Developer API

---

## 1. Custom Items (`items/*.yml`)

Custom items are defined in `plugins/RitualBosses/items/items.yml` (or across multiple `.yml` files in `items/`). Every item is tagged via **PersistentDataContainer (PDC)**, preventing players from forging ritual activators by renaming vanilla items on an anvil.

### Configuration Example
```yaml
void_core:
  material: ENDER_EYE
  name: "&#9B30FF&lVoid Core"
  lore:
    - "&7An unstable crystal extracted from the End."
    - ""
    - "&eRight-click the &5Void Altar &eto"
    - "&esummon the &dEnd Guardian&e."
  glow: true
  custom_model_data: 1004

guardian_blade:
  material: NETHERITE_SWORD
  name: "&#9B30FF&lGuardian Blade"
  lore:
    - "&8Boss Trophy"
    - "&7Forged in interdimensional darkness."
  enchantments:
    - "SHARPNESS:6"
    - "UNBREAKING:4"
    - "LOOTING:3"
  glow: true
  custom_model_data: 1005
```

### Where Custom Item IDs Can Be Used
1. In `activator.item` inside any ritual in `rituals/*.yml`.
2. In a boss's `drops.items` list (`item: guardian_blade`).
3. In ability effects: `GIVE_ITEM:guardian_blade:1`, `DROP_ITEM:guardian_blade:1`, or `EQUIP:MAIN_HAND:guardian_blade`.
4. Via the command `/rb give <player> <item_id> [amount]`.

---

## 2. Commands & Permissions

The main command is `/ritualbosses` (alias: **`/rb`**) with full tab-completion:

| Command | Description | Permission |
|---|---|---|
| `/rb help` | Displays the command reference in chat. | `ritualbosses.admin` |
| `/rb reload` | Reloads `config.yml`, languages, items, abilities, rituals, and bosses. | `ritualbosses.admin` |
| `/rb list` | Lists all loaded bosses and their linked rituals. | `ritualbosses.admin` |
| `/rb ritual <boss\|ritual>` | Displays the structure layout in chat and projects **ghost blocks** in the world for 15s. | `ritualbosses.admin` |
| `/rb spawn <boss> [player\|x y z world]` | Spawns a boss directly without building an altar. | `ritualbosses.admin` |
| `/rb summon <boss>` | Activates a `COMMAND`-type ritual at the targeted block. | `ritualbosses.admin` |
| `/rb kill <boss\|all>` | Removes active instances of a specific boss or all active bosses. | `ritualbosses.admin` |
| `/rb active` | Lists currently active bosses with health, phase, world, and coordinates. | `ritualbosses.admin` |
| `/rb give <player> <item> [amount]` | Gives a custom item from `items/*.yml` to a player. | `ritualbosses.admin` |
| `/rb trigger <boss> <ability>` | Forces active instances of a boss to execute an ability immediately. | `ritualbosses.admin` |
| `/rb info <category> [name]` | Interactive in-game documentation (`effect`, `trigger`, `condition`, `target`, `variable`). | `ritualbosses.admin` |
| `/rb validate` | Validates all YAML files for syntax errors, invalid enums, or missing references. | `ritualbosses.admin` |
| `/rb lang <code\|list>` | Switches or lists the active plugin message language (`en`, `es`, etc.). | `ritualbosses.admin` |

### Player Permissions
* `ritualbosses.summon.<boss_id>` — Allows a player to summon that specific boss via its ritual (customizable per boss in `limits.permission`).
* `ritualbosses.summon.*` — Allows summoning any ritual boss.
* `ritualbosses.bypass.cooldown` — Bypasses player and global summoning cooldowns.

---

## 3. Localization (`lang/en.yml` & `lang/es.yml`)

System messages, command outputs, cooldown notices, and `/rb info` descriptions are stored in `plugins/RitualBosses/lang/`.
* Switch language live in-game with **`/rb lang en`** or **`/rb lang es`** (or set `language: en` in `config.yml`).
* To add a new language, copy `en.yml` to `lang/<code>.yml`, translate the values while keeping `%placeholder%` tokens intact, and run `/rb validate` to verify no keys are missing.

---

## 4. Developer API (Java)

Retrieve the API singleton via `RitualBossesAPI.get()`:

```java
RitualBossesAPI api = RitualBossesAPI.get();

// 1. Spawn a boss programmatically
ActiveBoss boss = api.spawnBoss("end_guardian", location, player);

// 2. Query active bosses
Collection<ActiveBoss> activeBosses = api.getActiveBosses();

// 3. Register a custom effect from an external plugin
api.registerEffect(new SimpleEffect(
    "CUSTOM_PUSH",
    "CUSTOM_PUSH:<strength>",
    "CUSTOM_PUSH:2.5 @victim",
    call -> {
        double strength = call.num(0, 1.0);
        for (Player p : call.players()) {
            p.setVelocity(p.getLocation().getDirection().multiply(-strength));
        }
    }
));
```

### Custom Bukkit Events (`com.ritualbosses.api.event.*`)
* **`BossSummonEvent`** *(Cancellable)*: Fired when a player completes a ritual, before altar blocks are consumed and before the boss spawns.
* **`BossSpawnEvent`**: Fired immediately after the boss entity spawns in the world.
* **`BossDamageEvent`** *(Cancellable)*: Fired when a boss deals or receives damage.
* **`BossPhaseChangeEvent`**: Fired when a boss changes phase (`getOldPhase()`, `getNewPhase()`).
* **`BossDeathEvent`**: Fired when a boss dies, exposing the damage leaderboard before rewards are distributed.
* **`AbilityTriggerEvent`** *(Cancellable)*: Fired before a boss executes an ability.
