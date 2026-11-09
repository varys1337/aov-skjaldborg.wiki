# GM Settings Reference

This page explains the major Skjaldborg settings in everyday language. **World settings** are shared across the encounter and usually managed by the GM. **Client settings** affect an individual's own interface.

> **Settings location:** **Game Settings → Configure Settings → Skjaldborg**. Some options are grouped into submenus rather than appearing as individual switches.

## Main switches

| Setting | Default | What it means |
| --- | --- | --- |
| **Enable Skjaldborg full combat workflow** | **Off** | Adds the module's Planning, Movement, Resolution and Bookkeeping sequence to Age of Vikings combat. |
| **Debug logging** | **Off** | Enables optional diagnostics and the GM-only read-only combat recovery inspector. Use when diagnosing an issue; turn off for ordinary play. |

## Configure combat phases (GM)

**All four phases** is the default tactical structure. The available phases are **Planning**, **Movement**, **Resolution** and **Bookkeeping**. You can uncheck individual phases, select **Use all four phases**, or use **Streamlined Combat**. At least one phase must remain enabled.

Each phase also has **Track current turn**. Enable it for a phase that should move from one combatant to another. Disable it for phases intended to be simultaneous, where advancing the turn may advance the workflow instead.

**Streamlined Combat** keeps Resolution as the visible DEX countdown and performs necessary planning, movement and bookkeeping work in the simplified sequence.

## Configure combat tracking (GM)

### Navigation

| Setting | Default | Effect |
| --- | --- | --- |
| **Use simultaneous live initiative during Planning** | Off | Removes the sequential current-turn cursor during Planning and updates the initiative presentation live. Advanced option. |
| **Show initiative to players** | Off | Shows scores and order for combatants already visible to each player. Off means their rows are alphabetical and scores hidden. |
| **Require all capable combatants to commit** | Off | Prevents the GM from leaving Planning while any capable combatant is still Open. |

### Movement and DEX

- **Movement DEX penalty rounding:** controls how fractions of a **3 m / 10 ft** movement unit affect DEX. Choices: **Round up** (default), **Round down**, **Nearest**.
- **Movement tick delay:** time between movement checkpoints; default **250 ms**. Change only when you understand the impact on scene pacing and movement display.
- **Movement plan preview visibility:** **Everyone**, **Permission based** (default), or **Do not show**. This controls previews, not the stored plans.

### Engagement and combat options

- **Engaged visual mode:** **ActiveEffect mirror** (default), **Token overlay only**, or **Overlay and ActiveEffect**.
- **Treat Evade as Fighting Defensively:** off by default. Adds the fighting-defensively consequences to Evade rather than just the supported evasion/missile relationship.
- **Automatically track Parry/Dodge reactions:** off by default. Increments reaction usage from committed defense prompts.
- **Knockback Fumbles table:** drag a suitable Foundry **RollTable** into the setting if you want Skjaldborg to offer the configured table in relevant fumble situations.
- **Reach visualizer:** opens a further **client-specific** settings panel for map reach indicators.

### Reach visualizer (per user)

- **Enable** the overlay (off by default).
- Set **Visibility** (Dynamic, Hover, Always).
- Set **Shape** (Grid, Circle).
- Adjust **Opacity**, **Passive opacity**, **Active opacity** and **Line width**.

## Configure action interface (per user)

| Setting | Default | Use |
| --- | --- | --- |
| **Enable token action ring** | On | Adds the shortcut ring control to the Token HUD. |
| **Quick-access circles** | 6 | Choose **6–12** visible shortcut slots shared by ring and portrait. |
| **Enable actor hotbar** | On | Shows the selected-owned-actor panel. |
| **Replace the core macro hotbar** | On | Hides the default macro bar only while a suitable owned actor's Skjaldborg hotbar is active. |
| **Actor hotbar scale** | 100% equivalent | Enlarges or reduces the full panel. |
| **Actor action-bar maximum width** | 420 (setting units) | Controls the maximum width of action lists and macro grid. |
| **Actor hotbar resting opacity** | 100% | Controls transparency when not interacting with the panel. |
| **Action interface theme** | As configured | Choose the AoV-themed or Classic appearance. |
| **Reset position** | — | Returns the draggable panel to its default placement. |

## Configure phase reports (GM)

- Select which **phases** post reports.
- Choose **Public** or **Whispered** delivery; whispered is the default.
- Choose whether whispers go to **GMs only** (default) or **GMs and players**.
- For player whispers, choose **all capable combatants** or **player-owned combatants only** (default).

See [[Phase-Reports]] for examples and privacy considerations.

## Diagnostic and advanced settings

The module also contains internal and advanced settings for movement diagnostics, optimization and recovery inspection. You generally do not need to change these for normal play. The **Combat Action Recovery** menu appears with **Debug logging** enabled and is **inspection-only**: it cannot replay attacks, refund ammunition or repair wounds automatically.

## A sensible baseline

Start with **all four phases**, **normal sequential Planning**, **strict commit off**, **automatic reactions off**, **permission-based route previews**, and optional overlays disabled until wanted. Once a few practice rounds run correctly, enable additional features one at a time.

Related: [[Quick-Start-for-GMs]], [[Combat-Phases-and-Tracker]], [[Tactical-Overlays]].

---