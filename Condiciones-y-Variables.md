# 🧮 Condiciones y Variables

Las **Condiciones** permiten decidir si una habilidad debe ejecutarse, cancelarse o cambiar su probabilidad en tiempo real según el estado del boss, del jugador o del mundo.

---

## ⚖️ Sintaxis de Condiciones

Cada línea dentro de `conditions:` tiene el formato:
```yaml
conditions:
  - "<izquierda> <operador> <derecha> : <acción>"
```

### Operadores Soportados
* Comparación numérica o de texto: `==`, `!=`, `<`, `>`, `<=`, `>=`
* Búsqueda de texto: `contains`, `!contains`
* **Aritmética básica permitida**: Puedes usar `+`, `-`, `*`, `/` en cualquiera de los lados (ej. `%boss_health% < %boss_max_health% * 0.25`).

### Acciones Disponibles
| Acción | Qué hace si la condición SE CUMPLE | Qué hace si NO se cumple |
|---|---|---|
| `%stop%` | **Cancela** inmediatamente la habilidad. | Sigue evaluando la siguiente condición. |
| `%continue%` | Permite continuar a la siguiente condición. | **Cancela** inmediatamente la habilidad. |
| `%chance:N%` | Cambia la probabilidad de la habilidad a `N%` (ej. `%chance:80%`). | Conserva la probabilidad original. |

---

## ⚡ Comprobaciones Rápidas (Quick Checks)

Además de comparar variables, puedes evaluar directamente al jugador objetivo con estos chequeos rápidos:

```yaml
conditions:
  # Cancela si el jugador tiene ese permiso
  - "has_permission:ritualbosses.admin : %stop%"

  # Solo continúa si el jugador ya tiene el efecto de poción SLOWNESS
  - "has_effect:SLOWNESS : %continue%"

  # Cancela la habilidad si están dentro de la región protegida 'spawn' de WorldGuard
  - "is_in_region:spawn : %stop%"

  # Duplica la probabilidad si el jugador lleva un escudo o ítem en su inventario
  - "has_item:SHIELD : %chance:100%"
```

---

## 📊 Las 39 Variables Integradas (`%...%`)

Puedes usar cualquiera de estas variables tanto dentro de `conditions:` como dentro de los argumentos y textos de `effects:` (mensajes, títulos, comandos o cantidades numéricas):

### Variables del Boss
| Variable | Descripción |
|---|---|
| `%boss_health%` | Vida actual del boss. |
| `%boss_max_health%` | Vida máxima del boss. |
| `%boss_health_percent%` | Porcentaje de vida actual del boss (`0` a `100`). |
| `%boss_phase%` | Número de fase actual del boss (empieza en `1`). |
| `%boss_age%` | Segundos que lleva vivo el boss desde su invocación. |
| `%boss_name%` | Nombre del boss con formato de colores. |
| `%players_nearby:<radio>%` | Cantidad de jugadores en un radio de `<radio>` bloques del boss. |
| `%minions_alive%` | Cantidad de esbirros del boss que siguen vivos actualmente. |
| `%top_damager%` | Nombre del jugador que más daño le ha hecho al boss. |
| `%top_damage_amount%` | Cantidad total de daño infligida por el `%top_damager%`. |
| `%new_phase%` | Fase nueva a la que acaba de entrar (en `PHASE_CHANGE`). |
| `%old_phase%` | Fase anterior de la que acaba de salir (en `PHASE_CHANGE`). |
| `%var:<nombre>%` | Valor de una variable personalizada del boss (creada con `SET_VARIABLE`). Por defecto `0`. |

### Variables del Jugador / Víctima / Combate
| Variable | Descripción |
|---|---|
| `%victim%` | Nombre de la entidad o jugador objetivo (`@victim`). |
| `%victim_health%` | Vida actual de la víctima. |
| `%victim_health_percent%` | Porcentaje de vida actual de la víctima (`0` a `100`). |
| `%victim_is_sneaking%` | `true` si la víctima está agachada (Shift), `false` si no. |
| `%victim_is_sprinting%` | `true` si la víctima está corriendo. |
| `%victim_is_flying%` | `true` si la víctima está volando. |
| `%victim_in_water%` | `true` si la víctima está dentro del agua. |
| `%victim_item%` | Material del ítem que la víctima tiene en su mano principal (ej. `NETHERITE_SWORD`). |
| `%victim_distance%` | Distancia en bloques entre el boss y la víctima. |
| `%attacker%` | Nombre de quien atacó al boss en un evento `DEFENSE`. |
| `%summoner%` | Nombre del jugador que invocó al boss en el ritual. |
| `%damage%` | Cantidad de daño del golpe actual en `ATTACK` o `DEFENSE`. |
| `%damage_cause%` | Causa del daño de Bukkit (ej. `ENTITY_ATTACK`, `PROJECTILE`, `FIRE`). |

### Variables del Mundo y Azar
| Variable | Descripción |
|---|---|
| `%world%` | Nombre del mundo actual (ej. `world`, `world_nether`). |
| `%biome%` | Bioma en la posición del boss (ej. `SNOWY_PLAINS`). |
| `%time%` | Hora del mundo en ticks (`0` a `24000`). |
| `%is_day%` | `true` si es de día en el mundo (`time < 12300` o `> 23850`). |
| `%is_raining%` | `true` si está lloviendo/nevando en el mundo. |
| `%is_thunder%` | `true` si hay tormenta eléctrica activa. |
| `%light_level%` | Nivel de luz (`0` a `15`) en el bloque donde está el boss. |
| `%y%` | Altura (coordenada Y) actual del boss. |
| `%random:<min>-<max>%` | Genera un número aleatorio entre `<min>` y `<max>` (ej. `%random:1-100%`). |
