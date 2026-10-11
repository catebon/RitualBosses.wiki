# ⚡ Habilidades, Disparadores (`Triggers`) y Objetivos (`@targets`)

Las habilidades se guardan en cualquier archivo `.yml` dentro de `plugins/RitualBosses/abilities/`. Puedes organizar tus habilidades en tantos archivos como quieras (`example_combat.yml`, `mis_habilidades.yml`, etc.).

---

## 🧬 Anatomía de una Habilidad

```yaml
ice_storm:
  description: "Congela y daña a los jugadores cercanos cada 12 segundos"
  trigger: TIMER                 # Disparador (ver tabla de los 22 triggers abajo)
  time: 12s                      # Intervalo si trigger es TIMER (mínimo 0.25s)
  instant_apply: false           # Si es true, el TIMER se ejecuta nada más spawnear
  chance: 100                    # Probabilidad de activarse (0 a 100%)
  cooldown: 8s                   # Tiempo mínimo antes de poder volver a activarse
  once: false                    # Si es true, solo se ejecuta 1 vez en toda la vida del boss
  radius: 10                     # Radio usado por PLAYER_NEAR / PLAYER_LEAVE_RANGE
  value: 50                      # Porcentaje de vida usado por HEALTH_BELOW / HEALTH_ABOVE
  phases: [1, 2]                 # Fases en las que esta habilidad está activa (vacío = todas)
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

## 🎯 Los 22 Disparadores (`Triggers`)

| Trigger | Cuándo se activa | Objetivo por defecto | Parámetros clave |
|---|---|---|---|
| `SPAWN` | Justo cuando el boss aparece en el mundo. | `@self` | — |
| `TIMER` | Periódicamente cada `time` mientras el boss está vivo. | `@self` | `time: 10s`, `instant_apply: false` |
| `ATTACK` | Cuando el boss golpea a un jugador cuerpo a cuerpo. | `@victim` (el jugador golpeado) | Soporta modificadores de daño antes de `WAIT` |
| `ATTACK_MOB` | Cuando el boss golpea a otra entidad que no es jugador. | `@victim` (el mob golpeado) | Soporta modificadores de daño antes de `WAIT` |
| `DEFENSE` | Cuando el boss recibe daño de **cualquier** fuente. | `@attacker` | Soporta `CANCEL_EVENT`, `HALF_DAMAGE`, etc. |
| `DEFENSE_PLAYER` | Cuando el boss recibe daño de un jugador. | `@attacker` (el jugador) | Soporta modificadores de daño antes de `WAIT` |
| `DEFENSE_PROJECTILE` | Cuando el boss es impactado por una flecha/proyectil. | `@attacker` (quien disparó) | Soporta modificadores de daño antes de `WAIT` |
| `HEALTH_BELOW` | Cuando la vida del boss baja del porcentaje `value`. | `@self` | `value: 50` (recomendado `once: true`) |
| `HEALTH_ABOVE` | Cuando la vida del boss sube por encima de `value` %. | `@self` | `value: 80` |
| `PLAYER_NEAR` | Cuando un jugador está dentro de `radius` bloques (chequeo periódico). | `@victim` (el jugador cercano) | `radius: 10` |
| `PLAYER_LEAVE_RANGE` | Cuando un jugador que estaba dentro de `radius` se aleja y sale del rango. | `@victim` (el jugador que huye) | `radius: 18` |
| `PROJECTILE_HIT` | Cuando un proyectil lanzado por el boss impacta en algo. | `@victim` / `@hit_location` | — |
| `KILL_PLAYER` | Cuando el boss mata a un jugador. | `@victim` (el jugador muerto) | — |
| `TARGET_CHANGE` | Cuando la IA del boss cambia de objetivo de ataque. | `@victim` (nuevo objetivo) | — |
| `ENTER_COMBAT` | Cuando el boss adquiere su primer objetivo de combate. | `@victim` | — |
| `LEAVE_COMBAT` | Cuando el boss se queda sin objetivos de combate. | `@self` | — |
| `MINION_DEATH` | Cuando muere uno de los esbirros invocados con `SPAWN_MINIONS` o `GUARD`. | `@victim` (el esbirro) | — |
| `ALL_MINIONS_DEAD` | Cuando muere el **último** esbirro vivo del boss. | `@self` | Ideal para romper escudos de fase |
| `PHASE_CHANGE` | Cuando el boss entra en una nueva fase vía `SET_PHASE:<n>`. | `@self` | Filtra la fase nueva con `phases: [2]` |
| `DEATH` | Cuando el boss muere. | `@self` | Permite usar `REVIVE` para resucitarlo |
| `DESPAWN` | Cuando el boss desaparece por agotar su tiempo `despawn_after`. | `@self` | — |
| `RITUAL_FAIL` | Cuando un jugador intenta activar el ritual pero falla por límites/cooldown/permiso. | `@victim` (el invocador) | — |
| `COMMAND` | Nunca se dispara solo; se invoca con `/rb trigger` o desde otra habilidad con `RUN_ABILITY`. | `@self` | — |

---

## 🧭 Los 20 Selectores de Objetivo (`@targets`)

Al final de cada línea de efecto puedes indicar sobre quién actúa escribiendo `@objetivo` (ej. `DAMAGE:6 @nearby_players:10`):

| Selector | A quién apunta |
|---|---|
| `@self` | La propia entidad del boss. |
| `@victim` | La víctima del evento actual (jugador golpeado, quien entró al radio, etc.). |
| `@attacker` | La entidad o jugador que atacó al boss en `DEFENSE` / `DEFENSE_PLAYER`. |
| `@summoner` | El jugador que invocó originalmente al boss en el altar. |
| `@killer` | El jugador que mató al boss (o el mayor dañador en `DEATH`). |
| `@boss_target` | El objetivo actual de la IA del boss (`getTarget()`). |
| `@top_damager` | El jugador que lleva más daño acumulado contra el boss. |
| `@nearest_player` | El jugador más cercano al boss (hasta 64 bloques). |
| `@random_player[:<radio>]` | Un jugador elegido al azar dentro del radio (por defecto 32 bloques). |
| `@nearby_players[:<radio>]` | Todos los jugadores en supervivencia/aventura dentro del radio (por defecto 16). |
| `@all_players_nearby[:<radio>]` | Todos los jugadores dentro del radio (por defecto 32). |
| `@all_players` | Todos los jugadores conectados en el mismo mundo del boss. |
| `@lowest_health_player[:<radio>]` | El jugador con menos vida actual dentro del radio (por defecto 24). |
| `@highest_health_player[:<radio>]`| El jugador con más vida actual dentro del radio (por defecto 24). |
| `@minions` | Todos los esbirros vivos invocados por este boss. |
| `@nearby_entities:<radio>` | Todas las entidades vivas (excepto el boss) dentro del radio. |
| `@ritual_center` | La ubicación exacta donde se activó el altar de invocación. |
| `@boss_location` | Las coordenadas actuales del boss. |
| `@random_location:<radio>` | Una coordenada aleatoria en el suelo dentro del radio alrededor del boss. |
| `@hit_location` | El punto exacto de impacto en `PROJECTILE_HIT`. |
