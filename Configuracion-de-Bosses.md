# 👑 Configuración de Bosses (`bosses/*.yml`) y MythicMobs

Cada archivo `.yml` dentro de `plugins/RitualBosses/bosses/` define un boss cuyo **ID interno** es el nombre del archivo sin la extensión `.yml` (por ejemplo, `bosses/end_guardian.yml` → ID `end_guardian`).

---

## 📋 Estructura Completa de un Boss

```yaml
# Nombre visible sobre la entidad y en placeholders (%boss_name%)
# Soporta códigos & clásicos y colores hexadecimales &#RRGGBB
name: "&#9B30FF&lEnd Guardian"

# Tipo de entidad viva de Minecraft (opcional si usas mythic_mob)
type: ENDERMAN

# Opcional: si quieres que el boss sea un mob de MythicMobs
# mythic_mob: EndGuardianMythic
# mythic_level: 1

# ID del ritual definido en rituals/*.yml
ritual: void_altar

# Estadísticas base (si usas mythic_mob y omites alguna, se conserva la de MythicMobs)
health: 650
damage: 18
speed: 0.32
armor: 14
knockback_resistance: 0.9
scale: 1.4
glowing: true
ai: true

# Equipamiento por ranura: helmet, chestplate, leggings, boots, main_hand, off_hand
equipment:
  main_hand:
    material: NETHERITE_SWORD
    enchantments:
      - "SHARPNESS:5"
  helmet:
    material: NETHERITE_HELMET
    enchantments:
      - "PROTECTION:4"

# Barra de vida superior (Adventure BossBar) con soporte de fases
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

# Límites de invocación y tiempos de reutilización
limits:
  player_cooldown: 30m              # Cooldown por jugador (soportado: ms, t, s, m, h, d)
  global_cooldown: 10m              # Cooldown global del servidor para este boss
  max_active: 1                     # Máximo de este boss vivos simultáneamente en el servidor
  max_active_per_player: 1          # Máximo vivos invocados por el mismo jugador
  allowed_worlds:                   # Mundos donde se permite el ritual
    - world
    - world_the_end
  permission: "ritualbosses.summon.end_guardian"
  despawn_after: 20m                # Tiempo tras el cual desaparece si no lo matan
  min_distance_between_bosses: 50   # Distancia mínima en bloques respecto a otro boss activo

# Lista de habilidades de abilities/*.yml
abilities:
  - spawn_intro
  - void_pull
  - enter_phase_2
  - death_finale

# Recompensas al morir
drops:
  exp: 1200
  distribution: TOP_DAMAGE          # KILLER | TOP_DAMAGE | ALL_PARTICIPANTS
  items:
    - item: guardian_blade          # Ítem personalizado de items/*.yml
      amount: "1"
      chance: 35
    - material: ENDER_PEARL         # Material vanilla de Minecraft
      amount: "8-16"                # Soporta número fijo o rango min-max
      chance: 100
  commands:
    - "give %killer% diamond 5"

# Mensaje global al morir (deja vacío "" si prefieres manejarlo con una habilidad DEATH)
messages:
  on_death: "&#9B30FF&lEnd Guardian &7fue derrotado! Mayor daño: &e%top_damager% &8(&c%top_damage_amount% ❤&8)"
```

---

## 🤝 Integración con MythicMobs

Si tu servidor utiliza **MythicMobs**, puedes combinar lo mejor de ambos plugins:

1. **Enlazar un Boss de MythicMobs a un Altar**:
   En `bosses/mi_boss.yml`, añade:
   ```yaml
   name: "&#FF4500&lRey Igneo"
   mythic_mob: IgnisKing    # Nombre interno del mob en MythicMobs
   mythic_level: 3          # Nivel opcional
   ritual: nether_shrine    # Altar de rituals/*.yml
   ```
2. **Respeto inteligente de estadísticas**:
   * Si en el YAML de RitualBosses **NO** pones `health`, `damage`, `speed`, `armor`, `scale`, `equipment` o `name`, la entidad conservará exactamente la vida, daño, equipamiento, modelo de ModelEngine y habilidades que tenga en MythicMobs.
   * Si **SÍ** defines por ejemplo `health: 1500` o `bossbar:`, RitualBosses aplicará esa vida y mostrará la BossBar multifase, además de controlar los límites de invocación, cooldowns, ranking de daño (`%top_damager%`), drops y habilidades extras de RitualBosses.
3. **Invocar Esbirros de MythicMobs en Habilidades**:
   Usa el efecto `SPAWN_MYTHIC_MOB:<nombre_interno>[:<nivel>][:<cantidad>]` en cualquier habilidad de `abilities/*.yml`.

---

## 🎁 Modos de Reparto de Drops (`drops.distribution`)

* **`TOP_DAMAGE`**: Las recompensas y los comandos `%killer%` se entregan al jugador que haya hecho **más daño total** al boss durante toda la pelea.
* **`KILLER`**: Se entregan al jugador que dio el último golpe (si murió por causas ambientales, pasa automáticamente al `TOP_DAMAGE`).
* **`ALL_PARTICIPANTS`**: Cada jugador que haya dañado al boss recibe su propia tirada de drops y ejecuta los comandos de recompensa para sí mismo.
