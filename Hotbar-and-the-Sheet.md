### Actor Hotbar

The **actor hotbar** is Skjaldborg's on-screen character control panel. It saves time by bringing common sheet information, checks, equipment and combat actions onto the scene.

## Make it appear

1. Open **Configure action interface** in the Skjaldborg settings.
2. Enable **Enable actor hotbar** for your own client. It starts enabled unless you or your local settings have changed it.
3. Select **one owned character/token**. The hotbar is intended for one unambiguous actor you control.
4. Open the appropriate tab using the icons along the bar.

The separate **Replace the core macro hotbar** setting hides Foundry's default macro bar when the custom hotbar has a suitable owned actor. Macros remain accessible in the hotbar's **Macros** section.

## The sections

| Tab | Use it for |
| --- | --- |
| **Combat and intent** | Combat actions, declared intent, phase, final DEX and reactions. |
| **Wellbeing and wounds** | Hit locations, HP/armour information, active wounds, treatment states. |
| **Statistics** | Characteristic checks and related statistics. |
| **Skills** | Skill rolls and relevant experience controls. |
| **Equipment** | Weapons, gear, armour, quantity and equipment state. |
| **Magic and Powers** | Rune Scripts, Seiður and other available magical actions. |
| **History and family** | Recorded history, passions, family, thralls, farms and similar actor data. |
| **User macros** | Your accessible Foundry macros. |

Not every tab is shown for every actor. Tabs and values reflect information present in the Age of Vikings character or NPC data.

## Move, resize or collapse it

- **Right-drag the actor portrait** to move the whole hotbar.
- **Click the collapse/expand rail** to hide or show the action panel.
- **Drag around the portrait from the rail** to dock the panel on the **left, right, top or bottom**.
- Use **Configure action interface** to adjust **scale**, **action-bar maximum width**, **resting opacity** and the interface **theme**.
- Use **Reset position** to move the hotbar back to its default screen location.

Resting opacity is the idle transparency; the bar becomes fully visible while hovered, focused or dragged.

## Mouse shortcuts

**Left-click** the actor portrait to open its character sheet. Combat action buttons use **left-click** to open or perform the action and generally **right-click** to set intent. The reaction control has its own **left-click +1 / right-click -1** behavior.

## Why a tab may be empty

The module does not create missing actor skills, weapons, Rune Scripts, wounds or history entries. If a tab says **No magic**, **No equipment** or **No skills**, first check the records on the actual Age of Vikings actor sheet.

Related: [[Quick-Access-and-Action-Ring]], [[Weapons-Shields-and-Equipment]], [[Wellbeing-and-Wounds]].

---

## Quick Access and Action Ring

Skjaldborg has two connected shortcut surfaces: the **quick-access circles** around the actor hotbar portrait and the **Action Ring** opened from a token. Both surfaces use the **same configured shortcuts** for the represented actor.

## Add a quick-access action

1. Select an actor you own and open the **Actor Hotbar**.
2. Find a suitable action in one of its sections (for example a skill, weapon attack, item, spell or other available action).
3. **Drag the action onto an empty quick-access circle** around the portrait.
4. Alternatively, **drop an action onto the portrait** to place it into the first empty circle.
5. Click the new shortcut to use it.

To **remove** a shortcut, **right-click** the filled quick-access circle. You can also drag a different action onto an occupied circle to replace or reorganize shortcuts where supported.

## Change the number of circles

Open **Configure action interface** and adjust **Quick-access circles**. The current setting allows **6 to 12** visible circles, shared by the actor hotbar and Token HUD action ring.

If all circles are occupied, you can remove a shortcut, replace one or increase the visible circle count.

## Open the Action Ring

1. Select a token with an actor you own.
2. Open the normal **Token HUD**.
3. Click **Open action ring**, the extra control added by Skjaldborg.
4. Choose one of the actions arranged around the token.
5. Use the center **Close** button when finished.

**Right-clicking the action-ring control in the Token HUD** opens the actor's sheet instead. Right-clicking a ring action can show details for relevant items, when available.

The action ring is a **quick selector**, not a second independent inventory or shortcut list. Adjust its contents from the actor hotbar's quick-access circles.

## When the button is missing

Check **Enable token action ring** in **Configure action interface**. The ring is shown for a suitable owned actor/token; it cannot be opened as an unrelated player's actor. If you have no visible quick-access entries, first assign actions in the hotbar.

---

# Weapons, Shields and Equipment

Skjaldborg's **Utility** dialog and actor hotbar provide convenient controls for readying weapons and using shield coverage. Your Age of Vikings actor's inventory remains the source of item information.

## Open Utility

Choose **Utility** from the hotbar's Combat controls. **Right-clicking the Utility button** also opens the Utility dialog. Its main sections are **Weapons**, **Two-Weapon**, **Shield** and **Shieldwall**.

## Ready a weapon

1. Make sure the weapon exists on the actor and is **carried**.
2. Open **Utility → Weapons**, or the equivalent weapon-ready controls on the actor hotbar.
3. Select the weapon you want and the appropriate **Right hand** or **Left hand**.
4. Choose **Draw** or the relevant readiness control.
5. Confirm that the weapon now appears as **readied**.

To put a weapon away, use **Sheathe**. To remove it from the readied hand without sheathing, use **Drop** where offered.

| Action | Combat consequence in Skjaldborg |
| --- | --- |
| **Draw** | Ready a carried weapon; **-5 DEX** when used in an active Skjaldborg combat. |
| **Sheathe** | Clear a readied weapon; **-5 DEX** in an active combat. |
| **Drop** | Clear the readied weapon **without that DEX change**. |

Outside combat, the readied state can still be changed, but there is no active combat initiative document to adjust.

## Two weapons

In **Utility → Two-Weapon**, inspect the primary and secondary readied weapons. The feature reports when the two-weapon option is available, including the underlying eligible weapon/skill requirement. See [[Split-Attacks-and-Two-Weapon-Fighting]].

## Shields and covered locations

1. Open **Utility → Shield**.
2. Choose a suitable shield.
3. Review the **Covered hit locations**.
4. Confirm the intended coverage before a relevant missile attack is resolved.

The dialog notes that RAW shield cover normally protects **exactly three hit locations**. If the selection is incomplete or inconsistent, review it with the GM.

## Shieldwall

The **Shieldwall** section can record whether shieldwall is active. This is primarily a **declared state for manual adjudication**; do not assume it calculates every tactical benefit automatically.

## Inventory vs. readied equipment

Owning a bow does not automatically make it ready to shoot, and owning arrows does not guarantee ammunition is properly available for a missile attack. Check the actor's item quantities and readiness before opening combat dialogs.

---

# Wellbeing and Wounds

The **Wellbeing** tab brings hit-location and wound information from the Age of Vikings character into the on-screen actor hotbar.

## Read the hit-location view

1. Select an actor that has hit locations.
2. Open the hotbar's **Wellbeing** tab.
3. Review the body map or hit-location list.
4. Check the **Armour Points (AP)** and **current/maximum HP** for each available location.
5. Look for injury-related highlighting and grappled/immobilized location markers.

Click a hit-location name to open its underlying item details where available. Some actor types use a compact list rather than a body map.

## Review active wounds

The **Wounds** section lists recorded active wounds or applicable NPC location damage with location, damage and status information.

Possible controls include:

- **Add a wound**, for actors that support creating one.
- **Add NPC wound damage**, where offered for the actor type.
- Open a wound's underlying item.
- Adjust a recorded damage field where the actor allows editing.
- Toggle a wound's **Treated / Untreated** record if the control is available.
- Remove a wound using its delete control, with the action's double-click safeguard where provided.

## Treatment is a recorded status, not a full medical simulation

Marking a wound **Treated** records the treatment state in the actor data. It does **not** automatically prove that a First Aid roll succeeded, bleeding was stabilized, lost HP was restored or every injury-specific deadline was satisfied.

## Injuries and impalements

Skjaldborg can show injury severity and impalement markers for some supported outcomes. These are useful prompts for applying the tabletop consequences. It does not provide a fully automated per-injury bleeding timer or complete stabilization procedure.

## If the numbers look wrong

Open the **Age of Vikings character sheet** and verify the underlying wound item, hit location and equipment. The hotbar is a companion interface, not a separate wound database.

---

# Tactical Overlays and Battlefield Indicators

Skjaldborg can display information directly on the map, so players do not have to rely only on the combat tracker.

## Reach visualizer

The **Reach Visualizer** draws a helpful guide around tokens based on their **currently readied weapon**.

To enable it:

1. Open **Configure Settings → Skjaldborg → Configure combat tracking**.
2. Find **Reach visualizer** and click **Configure reach visualizer**.
3. Turn on the reach visualizer for your client.
4. Choose **Visibility** and **Shape**.
5. Adjust opacity and line width if needed.

The current settings offer a **grid** or **circle** shape and visibility choices such as **Dynamic**, **Hover** or **Always**. You can independently adjust general, passive and active appearance.

A Token Controls option can also show or hide readied-weapon reach where the overlay is available.

**Note:** Reach is a visual aid. Confirm unusual weapon handling and edge cases against Age of Vikings rules and the GM's judgment.

## Engagement indicators

When two combatants are engaged, Skjaldborg can show **Engaged** visually. The GM's **Engaged visual mode** setting chooses:

- **ActiveEffect mirror:** the status is displayed using an actor/status effect.
- **Token overlay only:** a canvas marker indicates engagement for the relevant token copy.
- **Overlay and ActiveEffect:** show both.

The default is **ActiveEffect mirror**. If you do not see the same icon as another player, check the selected visual mode and whether you are looking at the same token.

## Declared intent indicators

Combatants can show their declared action category in the tracker and in supporting canvas indicators. These are meant to make Planning easier to follow. They do not expose arbitrary hidden GM information beyond the module's normal visibility rules.

## Planned movement previews

The GM chooses who can see a token's planned movement route while hovering over it:

| Setting | Who sees route previews |
| --- | --- |
| **Everyone sees planned trajectories** | All users. |
| **Permission based** | GM and users with the relevant Owner/Observer permissions. |
| **Do not show planned trajectories** | Nobody sees the route preview. |

The default is **permission based**. The plan still exists even when the route preview is hidden.

## Keep the map readable

If several indicators overlap, consider enabling only the ones that help your group. Reduce opacity or turn off the reach visualizer when it distracts from the map. These are presentation choices, not replacements for the relevant combat procedures.
---

# Phase Reports

**Phase Reports** are optional combat summaries posted in Foundry chat when the encounter enters selected phases. They help the GM track what changed without inspecting every combatant separately.

## Configure reports

The GM opens **Game Settings → Configure Settings → Skjaldborg → Configure phase reports**.

1. Under **Report phases**, check the phases for which you want a report.
2. Choose a **Delivery mode**:
   - **Public chat card**: one report visible to everyone.
   - **Whispered chat card**: private, audience-specific reports.
3. If using whispers, choose **Whisper recipients**:
   - **Gamemasters only**, or
   - **Gamemasters and players**.
4. If players receive whispers, set their **Player report scope**:
   - **All capable combatants**, or
   - **Player-owned combatants only**.
5. Save the configuration and test a phase transition.

## What is included?

Depending on the combat state and selected scope, a report can summarize the **round**, **phase**, combatants and DEX information such as changes from movement or weapon readiness.

## Who can see what?

- **Public delivery** creates a report intended for everyone.
- With **GM-only whispers**, the report is visible only to the GM audience.
- With **GM-and-player whispers**, the module creates separate reports with their appropriate scope.
- **GM-private intent text is not included in player report content** according to the module's report settings.

The **Player report scope** option applies to player whispers. It does not reduce the detail in a full GM report or a deliberately public report.

## Suggested starting point

For a new table, choose **whispered reports to GMs only** and enable the phases you most want to audit. Add player delivery later if it helps the group.
