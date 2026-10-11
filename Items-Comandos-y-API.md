# 🛠️ Ítems Personalizados, Comandos, Idiomas y API

---

## 💎 1. Ítems Personalizados (`items/*.yml`)

Puedes crear tantos ítems personalizados como quieras dentro de `plugins/RitualBosses/items/items.yml` (o en archivos `.yml` adicionales dentro de `items/`). Estos ítems se identifican de forma segura mediante **PersistentDataContainer (PDC)**, por lo que los jugadores no pueden falsificarlos renombrando objetos en un yunque.

### Ejemplo de Configuración
```yaml
void_core:
  material: ENDER_EYE
  name: "&#9B30FF&lNúcleo del Vacío"
  lore:
    - "&7Un cristal inestable extraído del End."
    - ""
    - "&eHaz clic derecho en el &5Altar del Vacío"
    - "&epara invocar al &dEnd Guardian&e."
  glow: true
  custom_model_data: 1004

guardian_blade:
  material: NETHERITE_SWORD
  name: "&#9B30FF&lEspada del Guardián"
  lore:
    - "&8Trofeo de Jefe"
    - "&7Forjada en la oscuridad interdimensional."
  enchantments:
    - "SHARPNESS:6"
    - "UNBREAKING:4"
    - "LOOTING:3"
  glow: true
  custom_model_data: 1005
```

### ¿Dónde puedes usar el ID de un ítem personalizado?
1. En `activator.item` de un ritual en `rituals/*.yml`.
2. En la tabla `drops.items` de un boss (`item: guardian_blade`).
3. En los efectos `GIVE_ITEM:guardian_blade:1`, `DROP_ITEM:guardian_blade:1` o `EQUIP:MAIN_HAND:guardian_blade`.
4. Con el comando `/rb give <jugador> <item_id> [cantidad]`.

---

## ⌨️ 2. Comandos y Permisos

El comando principal es `/ritualbosses` (alias corto: **`/rb`**) con autocompletado completo por `TAB`:

| Comando | Descripción | Permiso |
|---|---|---|
| `/rb help` | Muestra la lista de comandos en el chat. | `ritualbosses.admin` |
| `/rb reload` | Recarga `config.yml`, idiomas, ítems, habilidades, rituales y bosses. | `ritualbosses.admin` |
| `/rb list` | Lista todos los bosses cargados y sus rituales asociados. | `ritualbosses.admin` |
| `/rb ritual <boss\|ritual>` | Muestra las capas del altar en chat y proyecta **bloques fantasma** en el mundo durante 15s. | `ritualbosses.admin` |
| `/rb spawn <boss> [jugador\|x y z mundo]` | Invoca un boss directamente sin necesidad de altar. | `ritualbosses.admin` |
| `/rb summon <boss>` | Activa un ritual de tipo `COMMAND` mirando a la estructura. | `ritualbosses.admin` |
| `/rb kill <boss\|all>` | Elimina instancias activas de un boss o de todos los bosses. | `ritualbosses.admin` |
| `/rb active` | Muestra los bosses vivos actualmente, su vida, fase, mundo y coordenadas. | `ritualbosses.admin` |
| `/rb give <jugador> <item> [cant]` | Entrega un ítem personalizado de `items/*.yml`. | `ritualbosses.admin` |
| `/rb trigger <boss> <habilidad>` | Fuerza a los bosses activos de ese tipo a ejecutar una habilidad inmediatamente. | `ritualbosses.admin` |
| `/rb info <categoría> [nombre]` | Diccionario interactivo en el juego (`effect`, `trigger`, `condition`, `target`, `variable`). | `ritualbosses.admin` |
| `/rb validate` | Analiza todos tus archivos YAML buscando errores de sintaxis o nombres inválidos. | `ritualbosses.admin` |
| `/rb lang <código\|list>` | Cambia el idioma de los mensajes del plugin en caliente (`en`, `es`, etc.). | `ritualbosses.admin` |

### Permisos de Jugadores
* `ritualbosses.summon.<boss_id>` — Permite al jugador invocar ese boss mediante su altar (configurable por boss en `limits.permission`).
* `ritualbosses.summon.*` — Permite invocar cualquier boss.
* `ritualbosses.bypass.cooldown` — Ignora los tiempos de espera personales y globales al activar altares.

---

## 🌐 3. Idiomas (`lang/en.yml` y `lang/es.yml`)

Los mensajes del sistema, errores de límites/cooldowns y las descripciones de `/rb info` están traducidos en `plugins/RitualBosses/lang/`.
* Para cambiar el idioma activo a español: ejecuta **`/rb lang es`** o pon `language: es` en `config.yml`.
* Los nombres y diálogos de tus bosses se configuran directamente en tus archivos `bosses/*.yml` y `abilities/*.yml` con soporte completo para códigos `&` y hexadecimales `&#RRGGBB`.

---

## 💻 4. API para Desarrolladores (Java)

Puedes obtener la instancia de la API mediante `RitualBossesAPI.get()`:

```java
RitualBossesAPI api = RitualBossesAPI.get();

// 1. Invocar un boss por código
ActiveBoss boss = api.spawnBoss("end_guardian", location, player);

// 2. Consultar bosses activos
Collection<ActiveBoss> activeBosses = api.getActiveBosses();

// 3. Registrar un nuevo Efecto personalizado desde otro plugin
api.registerEffect(new SimpleEffect(
    "MI_EFECTO",
    "MI_EFECTO:<fuerza>",
    "MI_EFECTO:2.5 @victim",
    call -> {
        double fuerza = call.num(0, 1.0);
        for (Player p : call.players()) {
            p.setVelocity(p.getLocation().getDirection().multiply(-fuerza));
        }
    }
));
```

### Eventos de Bukkit Disponibles (`com.ritualbosses.api.event.*`)
* **`BossSummonEvent`** *(Cancelable)*: Se lanza justo cuando un jugador completa un ritual antes de consumir los bloques y spawnear al boss.
* **`BossSpawnEvent`**: Se lanza cuando el boss ya apareció en el mundo.
* **`BossDamageEvent`** *(Cancelable)*: Se lanza cuando el boss hace o recibe daño.
* **`BossPhaseChangeEvent`**: Se lanza cuando el boss cambia de fase (`getOldPhase()`, `getNewPhase()`).
* **`BossDeathEvent`**: Se lanza al morir el boss, permitiendo consultar o modificar el ranking de daño.
* **`AbilityTriggerEvent`** *(Cancelable)*: Se lanza antes de que un boss ejecute una habilidad.
