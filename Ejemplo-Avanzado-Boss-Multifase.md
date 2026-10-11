# 🌑 Ejemplo Avanzado: Boss de 3 Fases con Escudo y Resurrección

Este ejemplo completo muestra cómo combinar **altares 3D**, **variables personalizadas (`%var:...%`)**, **escudo de inmunidad mientras viven sus súbditos**, **3 fases con cambio de escala y arma** y **resurrección única al morir (`REVIVE`)**.

---

## 1. Ritual (`rituals/rituals.yml`)

```yaml
eclipse_cathedral_altar:
  layers:
    # Capa 0: Suelo (5x5)
    - - "DGGGD"
      - "GTTTG"
      - "GTCTG"
      - "GTTTG"
      - "DGGGD"
    # Capa 1: Base de los pilares y catalizador central
    - - "O   O"
      - "     "
      - "  S  "
      - "     "
      - "O   O"
    # Capa 2: Pilares medios y núcleo
    - - "C   C"
      - "     "
      - "  L  "
      - "     "
      - "C   C"
    # Capa 3: Faroles de almas en las 4 esquinas
    - - "A   A"
      - "     "
      - "     "
      - "     "
      - "A   A"
  legend:
    D: POLISHED_DEEPSLATE
    G: GILDED_BLACKSTONE
    T: DEEPSLATE_TILES
    O: OBSIDIAN
    C: CRYING_OBSIDIAN
    S: SCULK_CATALYST
    L: LODESTONE
    A: SOUL_LANTERN
  activator:
    type: ITEM_RIGHT_CLICK
    item: eclipse_sigil
    consume_item: true
  consume_blocks: true
  offset:
    x: 0.0
    y: 1.0
    z: 0.0
  summon_effects:
    - "SET_TIME:18000"
    - "SET_WEATHER:THUNDER:6000"
    - "PLAY_SOUND_OUTLOUD:BLOCK_END_PORTAL_SPAWN:1.5:0.6 @ritual_center"
    - "PARTICLE_SPIRAL:SCULK_SOUL:3.5:5 @ritual_center"
    - "PARTICLE_CIRCLE:PORTAL:4:60 @ritual_center"
    - "TITLE_FULL:&#5A00FF&lEL ECLIPSE COMIENZA:&7El sello ancestral se ha roto...:10:50:20 @all_players_nearby:50"
    - "WAIT:20"
    - "LIGHTNING:false @ritual_center"
    - "PARTICLE:SONIC_BOOM:3:0.2 @ritual_center"
    - "PLAY_SOUND_OUTLOUD:ENTITY_WARDEN_ROAR:2.0:0.7 @ritual_center"
    - "SHOCKWAVE:7:4:1.4 @ritual_center"
    - "MESSAGE:&#8A2BE2&l[Ritual] &f%summoner% &7ha despertado a &#FF0055&lMalakor, Emperador del Eclipse&7! @all_players"
```

---

## 2. Boss (`bosses/eclipse_emperor.yml`)

```yaml
name: "&#8A2BE2&lMalakor, Emperador del Eclipse"
type: WITHER_SKELETON
ritual: eclipse_cathedral_altar

health: 1200
damage: 18
speed: 0.31
armor: 18
knockback_resistance: 0.95
scale: 1.35
glowing: true
ai: true

equipment:
  helmet:
    material: NETHERITE_HELMET
    enchantments: ["PROTECTION:4", "UNBREAKING:3"]
  chestplate:
    material: NETHERITE_CHESTPLATE
    enchantments: ["PROTECTION:4", "THORNS:3"]
  leggings:
    material: NETHERITE_LEGGINGS
    enchantments: ["PROTECTION:4"]
  boots:
    material: NETHERITE_BOOTS
    enchantments: ["PROTECTION:4", "SOUL_SPEED:3"]
  main_hand:
    material: NETHERITE_SWORD
    enchantments: ["SHARPNESS:5", "FIRE_ASPECT:2"]
  off_hand:
    material: TOTEM_OF_UNDYING

bossbar:
  enabled: true
  title: "&#8A2BE2&lMalakor, Emperador del Eclipse &7[Fase I]"
  color: PURPLE
  style: SEGMENTED_20
  visible_radius: 75
  phases:
    2:
      title: "&#FF6600&lMalakor &8- &#FF2222&lEscudo de Almas &7[Fase II]"
      color: YELLOW
    3:
      title: "&#FF0055&lMalakor, Avatar del Vacío &7[Fase III - ECLIPSE TOTAL]"
      color: RED

limits:
  player_cooldown: 45m
  global_cooldown: 15m
  max_active: 1
  max_active_per_player: 1
  allowed_worlds: [world, world_nether, world_the_end]
  permission: "ritualbosses.summon.eclipse_emperor"
  despawn_after: 25m
  min_distance_between_bosses: 60

abilities:
  - eclipse_init
  - eclipse_cleave_attack
  - eclipse_projectile_deflect
  - eclipse_shield_immunity
  - eclipse_gravity_collapse
  - eclipse_meteor_shower
  - eclipse_shadow_ambush
  - eclipse_coward_punish
  - eclipse_enter_phase_2
  - eclipse_phase_2_setup
  - eclipse_minions_broken
  - eclipse_enter_phase_3
  - eclipse_phase_3_setup
  - eclipse_void_cataclysm
  - eclipse_undying_revive

drops:
  exp: 3500
  distribution: TOP_DAMAGE
  items:
    - { item: eclipse_blade, amount: "1", chance: 35 }
    - { item: eclipse_sigil, amount: "1", chance: 50 }
    - { material: NETHERITE_INGOT, amount: "2-4", chance: 100 }
    - { material: ECHO_SHARD, amount: "6-12", chance: 100 }
  commands:
    - "xp add %killer% 10 levels"

messages:
  on_death: "&#8A2BE2&l[Eclipse] &#FF0055&lMalakor &7ha sido erradicado definitivamente. Mayor daño: &e%top_damager% &8(&c%top_damage_amount% ❤&8)"
```

---

## 3. Habilidades (`abilities/eclipse_abilities.yml`)

```yaml
eclipse_init:
  trigger: SPAWN
  effects:
    - "SET_VARIABLE:shield_active:0 @self"
    - "SET_VARIABLE:revived:0 @self"
    - "POTION:FIRE_RESISTANCE:1:99999 @self"
    - "POTION:SPEED:2:200 @self"

eclipse_cleave_attack:
  trigger: ATTACK
  chance: 45
  cooldown: 4s
  effects:
    - "LIFESTEAL:50 @self"
    - "BLEED:2:80:20 @victim"
    - "PARTICLE:SWEEP_ATTACK:3:0.5 @victim"
    - "PLAY_SOUND:ENTITY_PLAYER_ATTACK_SWEEP:0.7:1.2 @victim"
    - "ADD_DURABILITY_ARMOR:-8 @victim"

eclipse_projectile_deflect:
  trigger: DEFENSE_PROJECTILE
  chance: 60
  cooldown: 5s
  conditions:
    - "%var:shield_active% == 1 : %stop%"
  effects:
    - "HALF_DAMAGE @self"
    - "PARTICLE:ENCHANTED_HIT:25:0.4 @self"
    - "PLAY_SOUND_OUTLOUD:ITEM_SHIELD_BLOCK:1.4:0.8 @self"
    - "FIREBALL @attacker"

eclipse_shield_immunity:
  trigger: DEFENSE_PLAYER
  conditions:
    - "%var:shield_active% != 1 : %stop%"
  effects:
    - "CANCEL_EVENT @self"
    - "PARTICLE:SOUL_FIRE_FLAME:20:0.6 @self"
    - "PLAY_SOUND:BLOCK_RESPAWN_ANCHOR_DEPLETE:1.5:1.0 @attacker"
    - "ACTION_BAR:&#FF5555&l¡ESCUDO ACTIVO! &7Mata primero a los &eGuardianes del Eclipse&7. @attacker"

eclipse_gravity_collapse:
  trigger: TIMER
  time: 16s
  phases: [1, 2, 3]
  conditions:
    - "%players_nearby:25% < 1 : %stop%"
  effects:
    - "SET_AI:false @self"
    - "PLAY_SOUND_OUTLOUD:BLOCK_BEACON_DEACTIVATE:1.0:1.5 @self"
    - "TITLE_FULL:&5&l¡SINGULARIDAD!:&d¡Aléjate de Malakor!:5:30:10 @all_players_nearby:20"
    - "REPEAT:3:10:PULL_CLOSER:0.9 @nearby_players:20"
    - "REPEAT:3:10:PARTICLE_CIRCLE:PORTAL:6:40 @self"
    - "WAIT:35"
    - "PLAY_SOUND_OUTLOUD:ENTITY_WARDEN_SONIC_BOOM:1.0:1.8 @self"
    - "PARTICLE:EXPLOSION_EMITTER:2:0.5 @self"
    - "SHOCKWAVE:9:14:1.8 @self"
    - "POTION:DARKNESS:1:80 @nearby_players:10"
    - "SET_AI:true @self"

eclipse_meteor_shower:
  trigger: TIMER
  time: 22s
  phases: [1, 2]
  conditions:
    - "%players_nearby:30% < 1 : %stop%"
  effects:
    - "SET_BLOCKS_RADIUS:CRYING_OBSIDIAN:5:120 @self"
    - "FALLING_BLOCKS:MAGMA_BLOCK:14:10 @self"
    - "WAIT:25"
    - "LIGHTNING:false @random_player:20"
    - "DAMAGE:8 @nearby_players:10"
    - "FIRE_RING:6 @self"

eclipse_shadow_ambush:
  trigger: TIMER
  time: 14s
  phases: [2, 3]
  conditions:
    - "%players_nearby:25% < 1 : %stop%"
    - "%var:shield_active% == 1 : %stop%"
  effects:
    - "PARTICLE:SMOKE:40:0.5 @self"
    - "PLAY_SOUND_OUTLOUD:ENTITY_ENDERMAN_TELEPORT:0.7:1.5 @self"
    - "TELEPORT_BEHIND @lowest_health_player:25"
    - "WAIT:5"
    - "DAMAGE:10 @lowest_health_player:6"
    - "POTION:BLINDNESS:1:50 @lowest_health_player:6"

eclipse_coward_punish:
  trigger: PLAYER_LEAVE_RANGE
  radius: 22
  cooldown: 10s
  effects:
    - "PULL_CLOSER:1.8 @victim"
    - "POTION:SLOWNESS:3:60 @victim"
    - "LIGHTNING:false @victim"

eclipse_enter_phase_2:
  trigger: HEALTH_BELOW
  value: 65
  once: true
  effects:
    - "SET_PHASE:2 @self"

eclipse_phase_2_setup:
  trigger: PHASE_CHANGE
  phases: [2]
  once: true
  effects:
    - "SET_VARIABLE:shield_active:1 @self"
    - "TITLE_FULL:&#FFAA00&lFASE II - ESCUDO DE ALMAS:&eElimina a los Guardianes para dañar a Malakor:10:60:20 @all_players_nearby:40"
    - "SPAWN_MINIONS:WITHER_SKELETON:4:60 @self"
    - "SET_BLOCKS_RADIUS:SCULK:7:200 @self"

eclipse_minions_broken:
  trigger: ALL_MINIONS_DEAD
  effects:
    - "SET_VARIABLE:shield_active:0 @self"
    - "PLAY_SOUND_OUTLOUD:ITEM_TOTEM_USE:0.8:1.5 @self"
    - "PARTICLE:TOTEM_OF_UNDYING:60:1.2 @self"
    - "MESSAGE:&#55FF55&l[!] &a¡El Escudo de Almas de Malakor se ha roto! @all_players_nearby:40"
    - "REMOVE_HEALTH:50 @self"

eclipse_enter_phase_3:
  trigger: HEALTH_BELOW
  value: 30
  once: true
  effects:
    - "SET_PHASE:3 @self"

eclipse_phase_3_setup:
  trigger: PHASE_CHANGE
  phases: [3]
  once: true
  effects:
    - "SET_VARIABLE:shield_active:0 @self"
    - "SET_NAME:&#FF0055&lMalakor, Avatar del Vacío @self"
    - "SET_SCALE:1.6 @self"
    - "SET_SPEED:0.36 @self"
    - "EQUIP:MAIN_HAND:NETHERITE_AXE @self"
    - "TITLE_FULL:&#FF0055&lFASE III - ECLIPSE TOTAL:&cMalakor ha liberado su forma verdadera:10:60:20 @all_players_nearby:50"
    - "SHOCKWAVE:12:12:2.0 @self"
    - "FIRE_RING:8 @self"

eclipse_void_cataclysm:
  trigger: TIMER
  time: 11s
  phases: [3]
  conditions:
    - "%players_nearby:25% < 1 : %stop%"
  effects:
    - "PARTICLE_CIRCLE:SCULK_SOUL:8:50 @self"
    - "SCREEN_FREEZE:100 @nearby_players:15"
    - "STEAL_HEALTH:8 @nearby_players:12"
    - "RANDOM_EFFECT:LIGHTNING:true|FIRE_RING:5|SPAWN_ARROWS:16 @self"

eclipse_undying_revive:
  trigger: DEATH
  conditions:
    - "%var:revived% == 1 : %stop%"
  effects:
    - "SET_VARIABLE:revived:1 @self"
    - "REVIVE @self"
    - "SET_HEALTH:300 @self"
    - "INVINCIBLE:60 @self"
    - "PLAY_SOUND_OUTLOUD:ITEM_TOTEM_USE:0.6:2.0 @self"
    - "PARTICLE:TOTEM_OF_UNDYING:100:1.5 @self"
    - "TITLE_FULL:&#FF0000&l¡NO TAN RÁPIDO!:&7«¡La oscuridad es eterna!» (Malakor ha resucitado):10:60:20 @all_players_nearby:50"
    - "SHOCKWAVE:10:15:2.2 @self"
```

---

## 4. Ítems (`items/items.yml`)

```yaml
eclipse_sigil:
  material: ECHO_SHARD
  name: "&#8A2BE2&lSello del Eclipse Eterno"
  lore:
    - "&7Una reliquia forjada en el abismo."
    - "&eClic derecho en la &5Catedral del Eclipse"
    - "&epara invocar a &#FF0055&lMalakor&e."
  glow: true
  custom_model_data: 2001

eclipse_blade:
  material: NETHERITE_SWORD
  name: "&#FF0055&lFilo del Emperador del Eclipse"
  lore:
    - "&8Arma Mítica de Jefe"
    - "&7Empapada en la esencia del vacío."
  enchantments:
    - "SHARPNESS:6"
    - "FIRE_ASPECT:2"
    - "LOOTING:4"
    - "UNBREAKING:5"
    - "MENDING:1"
  glow: true
  custom_model_data: 2002
```
