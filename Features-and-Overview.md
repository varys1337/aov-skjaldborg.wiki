### Skjaldborg Wiki

**Practical guides for players and Game Masters using Age of Vikings — Skjaldborg in Foundry VTT.**

Skjaldborg adds guided combat actions, declaration and movement planning, additional combat consequences, and a quick-access character interface. It works alongside the Age of Vikings system: your character sheet, core checks, combat cards, hit locations and wounds still come from Age of Vikings.

---
## Settings startup.

The **Enable Skjaldborg full combat workflow** world setting starts **off**. The GM must enable it to use the Planning–Movement–Resolution–Bookkeeping combat workflow. Its status is separate from the client-specific action interface controls.

Open these configuration menus to prepare your table:

| Menu | What it configures |
| --- | --- |
| **Configure combat phases** | Which phases appear; the streamlined preset; current-turn tracking. |
| **Configure combat tracking** | Declaration requirements, movement and engagement options, reaction tracking, GM references. |
| **Configure action interface** | Your personal actor hotbar, Token HUD ring, shortcut count and appearance. |
| **Configure phase reports** | Which round/phase updates appear in chat and who receives them. |

**Tip:** Action interface settings are **per user**. A GM enabling their own hotbar does not configure every player's screen.

---

## Turn cheat-sheet

1. **Select your character's token.** If enabled, the actor hotbar shows the character you control. The hotbar requires one unambiguous owned actor; you may not see it when no suitable actor is selected.
2. **Choose an action.** Use the **Combat** section for Attack, Missile, Grapple, Knockback, Evade, Magic, Disengage, Wait, Delay, Utility or Other, as available.
3. **Declare your intent.** On a Combat action button, **right-click** to set or change your declared action. **Left-click** usually opens or performs the action. For **Utility**, right-click opens its equipment/options dialog instead.
4. **Move when appropriate.** During the planning part of combat, an eligible token's normal movement can be recorded as a plan instead of moving immediately. Watch for the movement confirmation and status in the tracker.
5. **Resolve your action.** When the GM reaches Resolution, use the relevant dialog and follow the Age of Vikings combat card and any defender prompts.

## Quick controls worth remembering

- **Left-click the portrait** to open the actor sheet; **right-drag the portrait** to reposition the hotbar.
- **Drag a hotbar action** to an empty quick-access circle to create a shortcut. **Right-click a filled shortcut** to remove it.
- **Use the Token HUD's action-ring button** to open the same shortcuts around a token.
- The **reactions** counter on the Combat bar can be adjusted manually: **left-click adds**, **right-click removes**. The GM may also enable automatic tracking for committed parries and dodges.

---
## What still needs a player or GM

| Feature | Important boundary |
| --- | --- |
| **Missile range** | You choose the correct Effective, Medium or Long range band. The module does not automatically determine it from scene measurements in every case. |
| **Shots into melee** | The correct combatant count must be entered; the module does not derive it automatically from all token positions. |
| **Spell results** | Rune Script and Seiður procedures are tracked, but arbitrary spell descriptions are not universally parsed into automatic effects. |
| **Grapple and throw consequences** | Some landing damage or special consequences may require manual application when the module reports this. |
| **Forced displacement** | Knockback and throw destinations do not have proven collision-aware handling of every path segment. |
| **Hit/damage provenance** | An attack card is not always authoritative proof of which later wound or damage application originated from it. Some special follow-ups may not run if the linkage is uncertain. |
| **Injury, bleeding and treatment** | No full automatic bleeding clock, timed rescue/stabilization system, medical success tracking or all-injury ledger is provided. |
| **Shieldwall** | Recording the state does not imply automatic adjudication of every shieldwall benefit. |
| **Combat recovery** | The GM inspector is read-only; it cannot safely replay or undo an uncertain action. |
| **Live validation** | Release 0.7.0 includes source/contracts/regression checks, but its own release documentation says full live Foundry multiplayer gameplay testing is outstanding. |
