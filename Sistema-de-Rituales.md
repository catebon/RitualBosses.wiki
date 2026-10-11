# 🕯️ Sistema de Rituales (`rituals/*.yml`)

En **RitualBosses**, los altares están separados de la configuración del boss. Todos los altares se definen dentro de la carpeta `plugins/RitualBosses/rituals/` (por ejemplo en `rituals/rituals.yml` o divididos en varios archivos `.yml`).

Cada clave principal (top-level key) del archivo es el **ID único del ritual**, que luego puedes usar en cualquier boss escribiendo `ritual: Nombre_Del_Ritual`.

---

## 📐 Los 3 Modos de Estructura

Cada ritual debe usar **exactamente uno** de estos tres formatos para describir su forma física:

### 1. `layers` — Capas 3D Horizontales (Recomendado para Altares y Templos)
Lista de capas vistas desde arriba (Norte arriba, Sur abajo, Oeste izquierda, Este derecha), ordenadas **desde el suelo (`Y=0`) hacia arriba (`Y=1`, `Y=2`...)**.

```yaml
void_altar:
  layers:
    - # Capa 0 (Suelo Y=0)
      - "OOO"
      - "OCO"
      - "OOO"
    - # Capa 1 (Pilar medio Y=1)
      - "E E"
      - "   "
      - "E E"
    - # Capa 2 (Techo Y=2)
      - "   "
      - " B "
      - "   "
  legend:
    O: OBSIDIAN
    C: CRYING_OBSIDIAN
    E: END_ROD
    B: END_STONE_BRICKS
  activator:
    type: ITEM_RIGHT_CLICK
    item: void_core      # Ítem de items.yml o Material de Bukkit
    consume_item: true
  consume_blocks: true
  offset:
    x: 0.0
    y: 1.0
    z: 0.0
  summon_effects:
    - "LIGHTNING:false @ritual_center"
    - "PARTICLE_SPIRAL:PORTAL:2:3 @ritual_center"
    - "PLAY_SOUND_OUTLOUD:ENTITY_WARDEN_EMERGE:1:0.8 @ritual_center"
```

---

### 2. `pattern` — Vista Frontal 2D (Estilo Golem / Wither)
Lista de filas vistas de frente, donde la **primera fila es la cima** y la **última fila es la base**. El plugin detecta la figura automáticamente en las 4 rotaciones horizontales.

```yaml
frost_altar:
  pattern:
    - " P "   # Cima: Calabaza tallada
    - "III"   # Brazos y torso: 3 de Hielo Compacto
    - " I "   # Base: 1 de Hielo Compacto
  legend:
    P: CARVED_PUMPKIN
    I: PACKED_ICE
  activator:
    type: ITEM_RIGHT_CLICK
    item: NETHER_STAR
    consume_item: true
  consume_blocks: true
```

---

### 3. `stack` — Columna Vertical 1D (Tótems)
Lista simple de materiales en una sola columna de 1x1, ordenados **de arriba hacia abajo** (no necesita `legend`).

```yaml
skeleton_totem:
  stack:
    - WITHER_SKELETON_SKULL   # Bloque superior (Y=3)
    - SOUL_SAND               # (Y=2)
    - BONE_BLOCK              # (Y=1)
    - BONE_BLOCK              # Base en el suelo (Y=0)
  activator:
    type: ITEM_RIGHT_CLICK
    item: skeleton_crown
    consume_item: true
  consume_blocks: true
```

---

## 🔑 Leyenda (`legend`) y Comodines Especiales

En `legend:` asocias cada carácter de tu `pattern` o `layers` con un material de Minecraft:
* **Espacio `' '` (espacio en blanco)**: Ignora esa coordenada (puede haber aire o cualquier bloque sin afectar el ritual).
* **`AIR`**: Exige obligatoriamente que esa posición esté vacía (aire).
* **`ANY_SOLID`**: Acepta cualquier bloque sólido en esa posición.
* **Cualquier `Material` de Bukkit**: Ej. `OBSIDIAN`, `CRYING_OBSIDIAN`, `GILDED_BLACKSTONE`, `LODESTONE`, etc.

---

## ⚡ Tipos de Activador (`activator.type`)

| Tipo | Cómo se activa | Opciones adicionales |
|---|---|---|
| `ITEM_RIGHT_CLICK` | Haciendo clic derecho sobre **cualquier bloque del altar** con el ítem indicado en la mano principal. | `item: <Material o ID de items.yml>`<br>`consume_item: true/false` |
| `PLACE_LAST_BLOCK` | Automáticamente en cuanto el jugador coloca el último bloque que completa la estructura del altar. | No requiere `item`. |
| `COMMAND` | Mirando al altar y ejecutando `/rb summon <boss>`. | Útil para eventos de servidor o NPCs. |

---

## 👻 Guía Visual en el Juego y Bloques Fantasma (`/rb ritual`)

Si un jugador o administrador no sabe cómo construir un altar, puede ejecutar:
```text
/rb ritual <id_del_boss_o_ritual>
```
1. **Chat**: Muestra las capas (`layers`), vista frontal (`pattern`) o columna (`stack`), leyenda de materiales y activador.
2. **Detección Inteligente**: Si el jugador ya empezó a construir el altar frente a él, el plugin se acopla automáticamente a los bloques ya puestos y detecta la rotación.
3. **Partículas Verdes**: Los bloques que ya están bien colocados brillan con partículas verdes.
4. **Bloques Fantasma**: Donde falte un bloque (o haya uno equivocado), el plugin muestra un **bloque fantasma real** (solo visible para ese jugador) acompañado de partículas con la textura del bloque exacto que falta durante 15 segundos.

---

## 🔗 Invocar un Mob de MythicMobs Directo desde el Ritual (Sin archivo en `bosses/`)

Aunque lo más común es crear un archivo en `bosses/<boss>.yml` con `ritual: mi_ritual`, también puedes conectar un ritual directamente a un mob de **MythicMobs** añadiendo `mythic_mob:` dentro del propio ritual en `rituals/rituals.yml`:

```yaml
altar_demonio_mythic:
  mythic_mob: SkeletalKnight   # Nombre interno del mob en MythicMobs
  mythic_level: 2              # Nivel opcional en MythicMobs
  layers:
    - - "OOO"
      - "OCO"
      - "OOO"
  legend:
    O: OBSIDIAN
    C: CRYING_OBSIDIAN
  activator:
    type: ITEM_RIGHT_CLICK
    item: NETHER_STAR
    consume_item: true
  consume_blocks: true
```
> Si ningún archivo de `bosses/*.yml` apunta a `altar_demonio_mythic`, el plugin registrará automáticamente el ritual para que invoque ese mob de MythicMobs al activarse.
