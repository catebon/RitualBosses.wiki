# ⚔️ Bienvenido a la Wiki Oficial de RitualBosses

**RitualBosses** es un motor de jefes y altares de invocación ligero, modular y de alto rendimiento para servidores de Minecraft **Paper 1.21.x**. Permite crear altares físicos en 1D, 2D o 3D en el mundo para invocar bosses propios o de **MythicMobs**, con un sistema completo de habilidades programables en YAML mediante **Disparadores (Triggers) → Condiciones → Efectos → Objetivos (@targets)**.

---

## 📚 Navegación Rápida

| Sección de la Wiki | Qué encontrarás |
|---|---|
| 🕯️ **[Sistema de Rituales (Altares)](Sistema-de-Rituales)** | Cómo crear altares separados en `rituals/*.yml` usando `pattern` (2D), `layers` (3D) o `stack` (1D), activadores, efectos de invocación y la guía de bloques fantasma (`/rb ritual`). |
| 👑 **[Configuración de Bosses y MythicMobs](Configuracion-de-Bosses)** | Cómo configurar `bosses/*.yml`, vincular un ritual (`ritual: nombre`), usar `mythic_mob`, barras de vida multifase, límites, cooldowns y reparto de drops (`TOP_DAMAGE`, `KILLER`, `ALL_PARTICIPANTS`). |
| ⚡ **[Habilidades, Triggers y Targets](Habilidades-Disparadores-y-Objetivos)** | Estructura de `abilities/*.yml`, tabla completa de los **22 Triggers** y los **20 Selectores de Objetivo (`@target`)**. |
| 🔥 **[Lista Completa de Efectos (98)](Lista-Completa-de-Efectos)** | Diccionario detallado de los **98 efectos** disponibles (daño, sangrado, ondas expansivas, meteoritos, fases, `WAIT`, `REPEAT`, `REVIVE`, `SPAWN_MYTHIC_MOB`, etc.). |
| 🧮 **[Condiciones y Variables](Condiciones-y-Variables)** | Cómo usar condiciones matemáticas, chequeos rápidos (`has_permission`, `is_in_region`), las **39 variables integradas** y variables personalizadas (`%var:nombre%`). |
| 🛠️ **[Ítems, Comandos, Idiomas y API](Items-Comandos-y-API)** | Creación de ítems en `items/*.yml`, lista de comandos y permisos, traducción de mensajes (`lang/*.yml`) y API de Java + Eventos Bukkit. |
| 🌑 **[Ejemplo Avanzado: Boss de 3 Fases](Ejemplo-Avanzado-Boss-Multifase)** | Configuración lista para copiar y pegar de un boss complejo (**Malakor, Emperador del Eclipse**) con 3 fases, escudo invulnerable mientras viven sus esbirros y resurrección. |

---

## ✨ Características Principales

* **Altares y Bosses Desacoplados**: Define tus estructuras físicas en `rituals/*.yml` y asígnalas a cualquier boss en `bosses/*.yml` con `ritual: id_del_ritual`.
* **Compatibilidad Nativa con MythicMobs**: Invoca bosses de MythicMobs desde un altar de RitualBosses conservando o sobrescribiendo sus estadísticas, o genera esbirros de MythicMobs con `SPAWN_MYTHIC_MOB`.
* **Guía Visual con Bloques Fantasma (`/rb ritual`)**: Si a un jugador le cuesta armar el altar, el comando proyecta bloques fantasma client-side (`sendBlockChange`) y partículas del material exacto donde faltan piezas, sin alterar el mundo real.
* **Reconocimiento en 4 Rotaciones (N/S/E/O)**: Los jugadores pueden construir altares 2D y 3D mirando hacia cualquier punto cardinal.
* **Rendimiento Optimizado (Cero Lag)**:
  * Los altares solo se verifican al interactuar o colocar el bloque activador (nunca escanea chunks en segundo plano).
  * Pre-spawn de entidades en un solo paquete de red y remoción de altares sin cascadas de físicas.
* **Validador Integrado (`/rb validate`)**: Revisa todos tus archivos YAML e informa exactamente el archivo, línea/clave y sugerencia si escribiste mal un material, sonido, partícula, habilidad o ritual.

---

## 🚀 Inicio Rápido en 5 Minutos

1. Coloca `RitualBosses-1.0.0.jar` en tu carpeta `plugins/` y arranca el servidor.
2. Se generará la estructura completa en `plugins/RitualBosses/`:
   ```text
   plugins/RitualBosses/
   ├── config.yml
   ├── rituals/
   │   └── rituals.yml          # Altares (frost_altar, skeleton_totem, nether_shrine, void_altar)
   ├── bosses/
   │   ├── frost_golem.yml      # Golem de Hielo (Ritual 2D pattern)
   │   ├── skeleton_king.yml    # Rey Esqueleto (Ritual 1D stack)
   │   ├── nether_lord.yml      # Señor del Nether (Ritual 3D layers + colocar último bloque)
   │   └── end_guardian.yml     # Guardián del End (Ritual 3D layers + ítem personalizado)
   ├── abilities/
   │   ├── example_combat.yml
   │   ├── example_phases.yml
   │   └── example_utility.yml
   ├── items/
   │   └── items.yml
   └── lang/
       ├── en.yml
       └── es.yml
   ```
3. Entra al servidor y prueba:
   * `/rb list` — Ver los bosses cargados.
   * `/rb ritual end_guardian` — Ver en el mundo los bloques fantasma de cómo se construye su altar.
   * `/rb give <tu_nombre> void_core` — Darte el ítem activador del Guardián del End.
   * `/rb spawn frost_golem` — Invocar directamente un boss en tu posición.
