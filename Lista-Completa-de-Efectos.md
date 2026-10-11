# 🔥 Lista Completa de Efectos (98 Efectos)

Cada línea dentro de `effects:` en una habilidad o en `summon_effects:` sigue el formato:
```text
NOMBRE_DEL_EFECTO:arg1:arg2:... @objetivo
```
> **Nota:** En efectos que llevan texto al final (`MESSAGE`, `ACTION_BAR`, `TITLE`, `SUBTITLE`, `CONSOLE_COMMAND`, `PLAYER_COMMAND`, `SET_NAME`, `BOSSBAR_TITLE`), el texto puede contener dos puntos (`:`) sin problema.

---

## ⚔️ 1. Combate y Modificadores de Daño (19)

> ⚠️ Los modificadores directos del evento (`INCREASE_DAMAGE`, `DECREASE_DAMAGE`, `DOUBLE_DAMAGE`, `HALF_DAMAGE`, `NEGATE_DAMAGE`, `CANCEL_EVENT`, `LIFESTEAL`, `IGNORE_ARMOR_PROTECTION`) deben colocarse **antes de cualquier `WAIT`** dentro de triggers de ataque o defensa (`ATTACK`, `DEFENSE*`).

| Efecto y Sintaxis | Descripción | Ejemplo |
|---|---|---|
| `DAMAGE:<cantidad>` | Inflige daño atribuido al boss (aplica armadura y knockback). | `DAMAGE:8 @nearby_players:6` |
| `DO_HARM:<cantidad>` | Inflige daño genérico sin atribuirlo a una entidad. | `DO_HARM:5 @victim` |
| `REMOVE_HEALTH:<cantidad>` | Resta vida directamente ignorando la armadura. | `REMOVE_HEALTH:4 @victim` |
| `TRUE_DAMAGE:<cantidad>` | Daño verdadero que ignora armadura, resistencia y absorción. | `TRUE_DAMAGE:6 @victim` |
| `INCREASE_DAMAGE:<%>` | Aumenta el daño del golpe actual en un porcentaje. | `INCREASE_DAMAGE:50 @self` |
| `DECREASE_DAMAGE:<%>` | Reduce el daño recibido/infligido en un porcentaje. | `DECREASE_DAMAGE:40 @self` |
| `DOUBLE_DAMAGE` | Duplica el daño del evento actual (`x2`). | `DOUBLE_DAMAGE @self` |
| `HALF_DAMAGE` | Reduce a la mitad el daño del evento actual (`x0.5`). | `HALF_DAMAGE @self` |
| `NEGATE_DAMAGE:<cantidad>` | Resta una cantidad fija al daño del golpe actual. | `NEGATE_DAMAGE:6 @self` |
| `CANCEL_EVENT` | Cancela por completo el golpe o evento actual (daño 0). | `CANCEL_EVENT @self` |
| `IGNORE_ARMOR_PROTECTION` | Hace que el golpe actual ignore la reducción por armadura. | `IGNORE_ARMOR_PROTECTION @self` |
| `LIFESTEAL:<%>` | Cura al boss un porcentaje del daño infligido en el golpe. | `LIFESTEAL:50 @self` |
| `STEAL_HEALTH:<cantidad>` | Drena `N` de vida a cada objetivo y cura esa misma cantidad al boss. | `STEAL_HEALTH:4 @nearby_players:8` |
| `BLEED:<daño>:<ticks>:<intervalo>` | Aplica sangrado periódico durante `<ticks>` cada `<intervalo>` ticks. | `BLEED:2:100:20 @victim` |
| `BURN:<segundos>` | Prende fuego al objetivo durante `N` segundos. | `BURN:5 @victim` |
| `FREEZE:<ticks>` | Aplica congelación de nieve polvo al objetivo. | `FREEZE:140 @victim` |
| `EXTINGUISH` | Apaga el fuego del objetivo inmediatamente. | `EXTINGUISH @self` |
| `KILL` | Mata instantáneamente al objetivo. | `KILL @minions` |
| `DISARM` | Hace que el jugador suelte el ítem de su mano principal al suelo. | `DISARM @victim` |

---

## ❤️ 2. Salud, Armadura y Pantalla (13)

| Efecto y Sintaxis | Descripción | Ejemplo |
|---|---|---|
| `HEAL:<cantidad>` | Cura una cantidad fija de vida al objetivo. | `HEAL:40 @self` |
| `HEAL_PERCENT:<%>` | Cura un porcentaje de la vida máxima del objetivo. | `HEAL_PERCENT:15 @self` |
| `SET_HEALTH:<cantidad>` | Fija la vida exacta del objetivo. | `SET_HEALTH:300 @self` |
| `INVINCIBLE:<ticks>` | Hace invulnerable al objetivo durante `N` ticks (`20 ticks = 1s`). | `INVINCIBLE:60 @self` |
| `REVIVE` | Usado en un trigger `DEATH`, impide que el boss muera y lo resucita. | `REVIVE @self` |
| `ADD_FOOD:<cantidad>` | Suma (o resta si es negativo) puntos de hambre al jugador. | `ADD_FOOD:-6 @victim` |
| `REMOVE_ARMOR:<SLOT>` | Desequipa una pieza (`HELMET`, `CHESTPLATE`, `LEGGINGS`, `BOOTS`) y la pasa al inventario/suelo. | `REMOVE_ARMOR:HELMET @victim` |
| `REMOVE_RANDOM_ARMOR` | Desequipa una pieza de armadura al azar del jugador. | `REMOVE_RANDOM_ARMOR @victim` |
| `ADD_DURABILITY_ARMOR:<n>`| Repara (`+n`) o desgasta (`-n`) toda la armadura equipada del jugador. | `ADD_DURABILITY_ARMOR:-10 @victim` |
| `SHUFFLE_HOTBAR` | Desordena aleatoriamente los 9 espacios de la barra rápida del jugador. | `SHUFFLE_HOTBAR @victim` |
| `PUMPKIN:<ticks>` | Coloca temporalmente la vista de calabaza en la pantalla del jugador. | `PUMPKIN:60 @victim` |
| `SNOWBLIND:<ticks>` | Aplica ceguera helada con partículas de nieve al jugador. | `SNOWBLIND:80 @victim` |
| `SCREEN_FREEZE:<ticks>` | Muestra el borde de escarcha congelada en la pantalla del jugador. | `SCREEN_FREEZE:100 @nearby_players:10` |

---

## 🧪 3. Pociones y Limpieza de Estados (4)

| Efecto y Sintaxis | Descripción | Ejemplo |
|---|---|---|
| `POTION:<tipo>:<nivel>:<ticks>` | Aplica un efecto de poción (los niveles empiezan en `1`). | `POTION:SLOWNESS:2:100 @victim` |
| `POTION_OVERRIDE:<tipo>:<nivel>:<ticks>` | Sobrescribe el efecto aunque el jugador tenga uno de mayor duración. | `POTION_OVERRIDE:WEAKNESS:2:120 @victim` |
| `CURE:<tipo>` | Elimina un efecto de poción específico del objetivo. | `CURE:POISON @self` |
| `CURE_ALL` | Limpia todos los efectos de poción activos del objetivo. | `CURE_ALL @self` |

---

## 💨 4. Movimiento, Teletransporte y Control (13)

| Efecto y Sintaxis | Descripción | Ejemplo |
|---|---|---|
| `BOOST:[dir]:<fuerza>` | Impulsa al objetivo (`UP`, `FORWARD`, `BACKWARD`, `LEFT`, `RIGHT`). | `BOOST:UP:1.1 @nearby_players:6` |
| `PULL_CLOSER:<fuerza>` | Atrae a los objetivos hacia la posición del boss. | `PULL_CLOSER:1.2 @nearby_players:15` |
| `PULL_AWAY:<fuerza>` | Empuja a los objetivos lejos del boss. | `PULL_AWAY:1.5 @nearby_players:8` |
| `LAUNCH:<x>:<y>:<z>` | Asigna un vector de velocidad exacto `(x, y, z)` al objetivo. | `LAUNCH:0:1.2:0 @victim` |
| `TELEPORT` | Teletransporta al boss hacia la ubicación del `@target`. | `TELEPORT @random_player:20` |
| `TELEPORT_BEHIND` | Teletransporta al boss justo a la espalda del `@target`. | `TELEPORT_BEHIND @victim` |
| `TELEPORT_TO_TARGET` | Teletransporta al boss hacia su objetivo actual de combate. | `TELEPORT_TO_TARGET @self` |
| `TELEPORT_RANDOM:<radio>`| Teletransporta a cada objetivo a un punto seguro al azar en el radio. | `TELEPORT_RANDOM:12 @self` |
| `SWAP_POSITION` | Intercambia la posición del boss con la del objetivo. | `SWAP_POSITION @victim` |
| `STOP_KNOCKBACK` | Cancela el retroceso (knockback) del golpe actual. | `STOP_KNOCKBACK @self` |
| `DISABLE_KNOCKBACK:<ticks>` | Hace que el objetivo sea inmune al knockback durante `N` ticks. | `DISABLE_KNOCKBACK:100 @self` |
| `SET_SPEED:<valor>` | Cambia la velocidad de movimiento base del boss. | `SET_SPEED:0.35 @self` |
| `ROOT:<ticks>` | Inmoviliza en el sitio al objetivo durante `N` ticks. | `ROOT:60 @victim` |

---

## 🏹 5. Proyectiles e Invocaciones (10)

| Efecto y Sintaxis | Descripción | Ejemplo |
|---|---|---|
| `PROJECTILE:<tipo>[:<vel>]` | El boss dispara un proyectil (`ARROW`, `TRIDENT`, `SNOWBALL`, `WITHER_SKULL`, `WIND_CHARGE`, etc.) hacia el objetivo. | `PROJECTILE:WITHER_SKULL:1.6 @victim` |
| `FIREBALL` | El boss lanza una bola de fuego explosiva hacia el objetivo. | `FIREBALL @victim` |
| `SPAWN_ARROWS:<cantidad>` | Lluvia circular de flechas alrededor del objetivo. | `SPAWN_ARROWS:16 @self` |
| `SPAWN_BLOCKS:<mat>:<daño>` | Lanza bloques voladores que dañan al caer cerca. | `SPAWN_BLOCKS:PACKED_ICE:8 @self` |
| `FALLING_BLOCKS:<mat>:<cant>:<radio>` | Lluvia de meteoritos/bloques en un radio alrededor del objetivo. | `FALLING_BLOCKS:MAGMA_BLOCK:12:8 @self` |
| `SPAWN_ENTITY:<tipo>:<cant>[:<nombre>]` | Invoca entidades vanilla en la ubicación del objetivo. | `SPAWN_ENTITY:BLAZE:2:&6Siervo @self` |
| `SPAWN_MINIONS:<tipo>:<cant>:<vida>` | Invoca esbirros vinculados al boss (activan `MINION_DEATH` y `ALL_MINIONS_DEAD`). | `SPAWN_MINIONS:WITHER_SKELETON:3:40 @self` |
| `GUARD:<tipo>:<segundos>:<cant>` | Invoca guardias temporales que desaparecen solos tras `N` segundos. | `GUARD:VEX:15:3 @self` |
| `SPAWN_BOSS:<boss_id>` | Invoca otro boss de RitualBosses en la ubicación objetivo. | `SPAWN_BOSS:skeleton_king @self` |
| `SPAWN_MYTHIC_MOB:<id>[:<nivel>][:<cant>]` | Invoca uno o varios mobs de **MythicMobs** (si pertenecen a un boss, se registran como sus esbirros). | `SPAWN_MYTHIC_MOB:SkeletalKnight:2:3 @self` |

---

## 🌋 6. Explosiones, Bloques y Clima (10)

| Efecto y Sintaxis | Descripción | Ejemplo |
|---|---|---|
| `LIGHTNING:[true/false]` | Lanza un rayo (`false` = solo visual/sonido, `true` = hace daño real e incendia). | `LIGHTNING:false @victim` |
| `EXPLODE:<potencia>:<fuego>:<romper>` | Crea una explosión configurable (`true`/`false` para fuego y romper bloques). | `EXPLODE:3:false:false @victim` |
| `TNT:[daño]:[radio]` | Genera una TNT que detona dañando en el radio sin destruir el mapa. | `TNT:10:5 @victim` |
| `SHOCKWAVE:<radio>:<daño>:<empuje>` | Onda expansiva que daña, lanza por los aires y muestra partículas en anillo. | `SHOCKWAVE:8:10:1.6 @self` |
| `SET_BLOCK:<material>` | Coloca un bloque en la ubicación objetivo (si es reemplazable). | `SET_BLOCK:COBWEB @victim` |
| `BREAK_BLOCK` | Rompe el bloque en la ubicación objetivo con partículas. | `BREAK_BLOCK @hit_location` |
| `SET_BLOCKS_RADIUS:<mat>:<radio>:<ticks>` | Transforma el suelo en un radio y **lo restaura automáticamente** tras `<ticks>`. | `SET_BLOCKS_RADIUS:BLUE_ICE:6:120 @self` |
| `FIRE_RING:<radio>` | Anillo ígneo en oleadas con partículas de fuego/lava que quema a quienes lo pisen. | `FIRE_RING:5 @self` |
| `SET_WEATHER:<CLEAR\|RAIN\|THUNDER>:<ticks>` | Cambia el clima del mundo durante `N` ticks. | `SET_WEATHER:THUNDER:1200` |
| `SET_TIME:<tick>` | Cambia la hora del mundo (`0` = mañana, `6000` = mediodía, `18000` = medianoche). | `SET_TIME:18000` |

---

## ✨ 7. Efectos Visuales, Audio y BossBar (16)

| Efecto y Sintaxis | Descripción | Ejemplo |
|---|---|---|
| `MESSAGE:<texto>` | Envía un mensaje en el chat a los jugadores objetivo (`%player%` disponible). | `MESSAGE:&c¡Temblad ante mí! @all_players_nearby:30` |
| `ACTION_BAR:<texto>` | Muestra un texto encima del inventario de los jugadores objetivo. | `ACTION_BAR:&b¡Congelación inminente! @nearby_players:15` |
| `TITLE:<texto>` | Muestra un título grande en pantalla. | `TITLE:&4&l¡CORRE! @nearby_players:12` |
| `SUBTITLE:<texto>` | Muestra un subtítulo en pantalla. | `SUBTITLE:&7El suelo tiembla... @nearby_players:20` |
| `TITLE_FULL:<título>:<subtítulo>:<in>:<stay>:<out>` | Título y subtítulo con tiempos en ticks personalizados. | `TITLE_FULL:&cFase 2:&7Furia desatada:10:50:20 @all_players_nearby:40` |
| `PARTICLE:<tipo>:<cant>:<offset>` | Genera partículas de Bukkit en el objetivo. | `PARTICLE:SNOWFLAKE:40:1.2 @self` |
| `PARTICLE_LINE:<tipo>:<cant>:<puntos>` | Traza un rayo de partículas desde el boss hasta el `@target`. | `PARTICLE_LINE:SOUL_FIRE_FLAME:2:25 @victim` |
| `PARTICLE_CIRCLE:<tipo>:<radio>:<puntos>` | Dibuja un círculo horizontal de partículas alrededor del objetivo. | `PARTICLE_CIRCLE:FLAME:5:40 @self` |
| `PARTICLE_SPIRAL:<tipo>:<radio>:<altura>` | Dibuja una espiral ascendente de partículas. | `PARTICLE_SPIRAL:PORTAL:2.5:4 @self` |
| `PLAY_SOUND:<sonido>:<pitch>:<vol>` | Reproduce un sonido solo para los jugadores en `@target`. | `PLAY_SOUND:ENTITY_ENDERMAN_TELEPORT:1:1 @victim` |
| `PLAY_SOUND_OUTLOUD:<sonido>:<pitch>:<vol>`| Reproduce un sonido posicional en el mundo que escuchan todos alrededor. | `PLAY_SOUND_OUTLOUD:ENTITY_WITHER_SPAWN:0.8:1.5 @self` |
| `FIREWORK:[color]:[fade]:[tipo]:[potencia]`| Lanza fuegos artificiales (`BALL`, `BALL_LARGE`, `STAR`, `BURST`, `CREEPER`). | `FIREWORK:PURPLE:PINK:BALL_LARGE:1 @self` |
| `BLOOD` | Efecto de salpicadura de sangre (partículas de redstone) en el objetivo. | `BLOOD @victim` |
| `BOSSBAR_COLOR:<color>` | Cambia en vivo el color de la BossBar (`RED`, `BLUE`, `PURPLE`, `PINK`, `YELLOW`, `GREEN`, `WHITE`). | `BOSSBAR_COLOR:RED @self` |
| `BOSSBAR_TITLE:<texto>` | Cambia en vivo el título de la BossBar del boss. | `BOSSBAR_TITLE:&4&lModo Berserker @self` |
| `GLOW:<ticks>` | Hace brillar el contorno de la entidad o jugador durante `N` ticks. | `GLOW:100 @victim` |

---

## 💰 8. Ítems, Experiencia y Economía Vault (7)

| Efecto y Sintaxis | Descripción | Ejemplo |
|---|---|---|
| `GIVE_ITEM:<mat\|custom_id>:[cant]` | Entrega un material o ítem de `items.yml` al jugador. | `GIVE_ITEM:frost_heart:1 @killer` |
| `TAKE_AWAY:<material>:<cant>` | Retira hasta `N` unidades de ese material del inventario del jugador. | `TAKE_AWAY:GOLDEN_APPLE:1 @victim` |
| `DROP_ITEM:<mat\|custom_id>:<cant>` | Suelta el ítem en el suelo en la posición objetivo. | `DROP_ITEM:DIAMOND:3 @self` |
| `EXP:<cantidad>` | Genera orbes de experiencia en la posición objetivo. | `EXP:200 @self` |
| `ADD_MONEY:<cantidad>` | Da dinero al jugador mediante **Vault**. | `ADD_MONEY:500 @killer` |
| `REMOVE_MONEY:<cantidad>` | Quita dinero al jugador mediante **Vault**. | `REMOVE_MONEY:50 @victim` |
| `STEAL_MONEY:<cantidad>` | Roba dinero al jugador mediante **Vault**. | `STEAL_MONEY:100 @victim` |

---

## 🔄 9. Control de Flujo, Comandos, Fases y Variables (13)

| Efecto y Sintaxis | Descripción | Ejemplo |
|---|---|---|
| `WAIT:<ticks>` | Pausa la secuencia de efectos durante `N` ticks (`20 ticks = 1 segundo`) antes de continuar con las líneas siguientes. | `WAIT:40` |
| `REPEAT:<veces>:<intervalo_ticks>:<efecto>` | Repite un efecto `N` veces cada `<intervalo>` ticks heredando el `@target`. | `REPEAT:4:15:LIGHTNING:false @random_player:20` |
| `RUN_ABILITY:<nombre>` | Ejecuta inmediatamente otra habilidad definida en `abilities/*.yml`. | `RUN_ABILITY:ice_storm @self` |
| `ADD_ABILITY:<nombre>` | Añade dinámicamente una habilidad al boss durante la pelea. | `ADD_ABILITY:meteor_rain @self` |
| `REMOVE_ABILITY:<nombre>` | Quita una habilidad activa del boss. | `REMOVE_ABILITY:basic_slash @self` |
| `DISABLE_ABILITY:<nombre>:<seg>` | Desactiva temporalmente una habilidad del boss durante `N` segundos. | `DISABLE_ABILITY:ice_storm:20 @self` |
| `SET_PHASE:<fase>` | Cambia la fase actual del boss (actualiza la BossBar y dispara `PHASE_CHANGE`). | `SET_PHASE:2 @self` |
| `SET_VARIABLE:<nombre>:<valor>` | Guarda una variable personalizada en el boss (consultable con `%var:<nombre>%`). | `SET_VARIABLE:shield:1 @self` |
| `ADD_VARIABLE:<nombre>:<num>` | Suma (o resta) un número al valor actual de `%var:<nombre>%`. | `ADD_VARIABLE:combo_count:1 @self` |
| `INVERT_VARIABLE:<nombre>` | Alterna el valor de `%var:<nombre>%` entre `0` y `1` (o `true`/`false`). | `INVERT_VARIABLE:shield @self` |
| `RANDOM_EFFECT:<ef1>\|<ef2>\|<ef3>` | Elige y ejecuta uno de los efectos separados por `\|` al azar. | `RANDOM_EFFECT:FIREBALL\|LIGHTNING:true @victim` |
| `CONSOLE_COMMAND:<comando>` | Ejecuta un comando desde la consola del servidor (`%player%` disponible). | `CONSOLE_COMMAND:effect give %player% glowing 5 0 @victim` |
| `PLAYER_COMMAND:<comando>` | Hace que el jugador objetivo ejecute un comando. | `PLAYER_COMMAND:spawn @victim` |
| `STOP` | Detiene la ejecución del resto de líneas de la habilidad actual. | `STOP` |

---

## 🤖 10. Control Directo del Boss (7)

| Efecto y Sintaxis | Descripción | Ejemplo |
|---|---|---|
| `SET_NAME:<texto>` | Cambia el nombre flotante sobre la cabeza del boss. | `SET_NAME:&#FF0055&lFase Final @self` |
| `SET_SCALE:<escala>` | Cambia el tamaño físico del boss en tiempo real (`0.1` a `10.0`). | `SET_SCALE:1.8 @self` |
| `SET_AI:<true/false>` | Congela o reactiva la IA/movimiento del boss (ideal para casteos con `WAIT`). | `SET_AI:false @self` |
| `SET_TARGET` | Obliga a la IA del boss a fijar como objetivo al `@target`. | `SET_TARGET @lowest_health_player:25` |
| `CLEAR_TARGET` | Hace que el boss olvide a su objetivo actual. | `CLEAR_TARGET @self` |
| `DESPAWN` | Elimina al boss del mundo inmediatamente sin soltar drops. | `DESPAWN @self` |
| `EQUIP:<SLOT>:<mat\|custom_id>` | Cambia el ítem equipado del boss en tiempo real (`MAIN_HAND`, `OFF_HAND`, `HELMET`, `CHESTPLATE`, `LEGGINGS`, `BOOTS`). | `EQUIP:MAIN_HAND:NETHERITE_AXE @self` |
