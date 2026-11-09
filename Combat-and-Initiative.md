# Combat Phases and Tracker

Skjaldborg expands the normal Age of Vikings encounter with a configurable, four-stage rhythm. It helps everyone know **what they are doing**, **when they move**, and **when their actions resolve**.

## The four phases

| Phase | What you do | What Skjaldborg helps manage |
| --- | --- | --- |
| **Planning** | Declare attacks, defenses, spells, movement or other intended actions. | Commit status, prepared actions and movement declarations. |
| **Movement** | Carry out eligible planned movement. | Captured routes, movement execution and changing engagements. |
| **Resolution** | Resolve actions in the combat sequence. | DEX ordering, delays, simultaneous groups, native combat cards and follow-up actions. |
| **Bookkeeping** | Confirm round outcomes and prepare the next round. | End-of-round bookkeeping and reset/transition of relevant combat information. |

## Understanding the tracker

The Skjaldborg tracker supplements the Age of Vikings combat tracker with:

- A **phase bar** showing the configured phases.
- Status for each combatant's declared intent.
- Information about planned movement, engagement, action order and unresolved actions, where available.
- A movement execution status such as **Planned**, **Moving** or **Completed**.

Only a **GM** can activate phase buttons. The module uses the existing encounter and combatants; it does not replace the system's character sheets or its combat-check engine.

**Strict declarations:** In **Configure combat tracking**, the GM can turn on **Require all capable combatants to commit**. With this option on, Planning will not advance until every capable combatant has a **Committed** or **Held** intent. With it off, the GM may proceed more freely.

## Customize the phase structure

Open **Game Settings → Configure Settings → Skjaldborg → Configure combat phases**.

- **Use all four phases** retains the full tactical structure.
- **Use Streamlined Combat** keeps **Resolution** as the visible DEX countdown. Declarations and movement happen when announced, with required bookkeeping handled without displaying the full four-stage sequence.
- Individual phases can be enabled or disabled; **at least one must remain**.
- **Track current turn** determines whether that phase follows a single combatant cursor. Turn tracking can be disabled for phases intended to happen simultaneously.

**Important:** Hiding a phase does **not** mean skipping every rule associated with it. Required processing is retained at the appropriate transition.

---

# Declaring Your Intent

An **intent** is the action you announce before it is resolved. It gives the GM and other players a clear picture of the coming exchange.

## How to declare an action

1. Select a token you control and open the hotbar's **Combat** section.
2. Find the action you plan to take, such as **Attack**, **Missile**, **Grapple**, **Evade** or **Magic**.
3. **Right-click** that action to set or toggle its declaration. A left-click instead performs or opens the corresponding action.
4. Check the combat tracker or hotbar status to confirm your intent has been recorded.
5. If you need to change the plan, right-click the relevant action again and confirm the updated state.

**Exception:** The **Utility** button's secondary click opens the Utility dialog; it does not behave like an ordinary intent toggle.

## What the statuses mean

| Status | Meaning |
| --- | --- |
| **Open** | No committed declaration has been recorded for this combatant. |
| **Committed** | The combatant has confirmed a declaration. |
| **Held** | A declaration is held in the combat workflow and counts as ready for the optional commit requirement. |

Your possible categories include **Attack, Missile, Knockback, Grapple, Evade, Magic, Disengage, Wait, Delay, Flee, Utility** and **Other**. Availability and interaction depend on the current character and combat state.

## The Other declaration

Use **Other** when your character plans something that does not fit a predefined action. The module provides an **Other Intent** prompt with a description field. Enter a short, public description that other participants may see, such as “Shout a warning while reaching for the door.”


## Why an intent might not be accepted

- You do not own the actor or combatant.
- A GM user is technically unavailable to process the action during an active encounter.
- The phase or combat state has changed since you opened the interface.
- Strict phase validation requires another combatant to finish declaring before the GM can advance.

**An intent is not the attack roll itself.** Declare during Planning; resolve through the appropriate attack, missile, magic or special-action dialog when the encounter reaches that action.

---

# Initiative and Action Order

Skjaldborg works with Age of Vikings' DEX-based combat sequencing and helps keep delayed, split and simultaneous actions organized.

## What the numbers show

- **Base DEX** is the actor's starting value for the relevant calculation.
- **DEX changes** reflect applicable adjustments, such as weapon readiness or movement.
- **Final DEX** is the rank used for the module's action order after those adjustments.

The actor hotbar and phase reports may display these values where available. The module can also track actions that cannot finish during the current round and must carry over.

## Drawing and sheathing weapons

The hotbar can **Draw** or **Sheathe** a carried weapon. In an active Skjaldborg encounter, either action applies the module's **-5 DEX** adjustment through the combat workflow. **Drop** clears the readied weapon without that same adjustment.

## Delay and wait

**Delay** is used when a combatant deliberately acts later in the Resolution order.

1. Choose **Delay** from the available combat actions.
2. In the **Delay Action** dialog, select whether to delay to a later **DEX rank** or relative to another combatant.
3. If delaying relative to another combatant, choose the combatant and whether to resolve **before** or **after** them.
4. Confirm **Apply Delay** and check the tracker for the updated status.

**Wait** represents waiting to act or interrupt at an appropriate point. Follow any further prompt and the GM's adjudication of the chosen trigger.

## Split and simultaneous actions

Skjaldborg maintains a resolution queue that can account for split attacks and supported simultaneous action groups. A combatant may therefore have more than one unresolved action at a given point in the round.

## Player initiative visibility

The GM can choose whether players see visible combatants' initiative scores and order via **Configure combat tracking → Show initiative to players**. This begins **off**. When off, player-visible rows are displayed alphabetically with scores hidden; the GM's view is unchanged. This is a display preference, **not** a rule that removes player access to combatant documents.

---

# Movement Planning

Instead of every combatant moving immediately as a player drags a token, the full Skjaldborg workflow can **capture movement at ordering and execute it together later**.

## Plan a route

1. Start an encounter and reach **Planning** (or another configured movement-planning point in Streamlined Combat).
2. Select a combatant token that you control.
3. Use Foundry's normal token movement/ruler controls to draw the intended route. Routes may include waypoints and corners.
4. Complete the movement input. During the full planning workflow, Skjaldborg records the route as a **movement plan** rather than simply treating it as an ordinary immediate move.
5. Look for **Movement plan captured** and the tracker status **Planned**.
6. During **Movement**, the module resolves eligible recorded routes and updates the tracker to show progress and completion.

**Waypoint tip:** The module handles Foundry v14 movement waypoints, including explicitly authored ruler corners. During a drag, a draft can be shown before the final movement input confirms the route. **An unfinished draft is not an executable plan.**

## Movement states

- **No plan:** No usable movement route has been recorded.
- **Planned:** A route is stored and awaiting its appropriate execution point.
- **Moving:** The route is being executed.
- **Completed:** The planned movement has finished.
- **Stopped / Failed:** Execution was interrupted or could not complete; ask the GM to review the situation.

## Being engaged changes what you can do

If your character is already **Engaged**, ordinary movement planning can be blocked. Use a suitable **Disengage**, **Retreat** or **Flee** declaration instead, and follow the rules for leaving close combat. See **Engagement-and-Disengaging**.

## How far can you move?

The module records and measures planned routes and uses them in applicable DEX/movement procedures. It does not decide whether your plan is tactically sensible, nor does it invent new movement allowances. Use the character's Age of Vikings movement values and your GM's ruling.

**Visibility:** The GM decides who can preview routes by hovering over tokens: everyone, authorized observers/owners/GM, or nobody. A hidden preview does not mean that a plan was not recorded.

**Limit:** The module does not guarantee collision-aware trajectory resolution for every forced displacement. Do not equate a valid planned route with an automatically adjudicated knockback/throw path.

---

# Engagement and Disengaging

**Engaged** means your combatant is tied up in close combat with an opponent. Skjaldborg tracks supported engagement relationships and helps you handle attempts to leave them.

## Seeing who is engaged

Depending on the GM's settings, an engaged combatant can show a status icon, an on-map overlay, or both. The combat tracker can also identify **Engaged with [names]**.

Engagement information is updated as appropriate when combatants move or are displaced. The module uses combat and token information; it is not a substitute for the GM's ruling on unusual positioning.

## Leaving close combat

Use **Disengage** from your available combat actions. The dialog offers supported methods:

| Method | What it means |
| --- | --- |
| **Retreat** | Spend the round making a fighting withdrawal. The dialog describes a retreat as allowing only **Parry or Dodge**, with engagement clearing before the next Planning phase. |
| **Flee** | Run immediately and allow the selected engaged opponents their indicated opportunity attacks. These attacks cannot be parried or dodged. |
| **Knockback** | Attempt a knockback attack that may break engagement with the opponent pushed away. |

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

## Common situations

**I cannot move my engaged token normally.** 
- This is an expected restriction of the engagement workflow. Choose an appropriate disengagement option instead of dragging the token repeatedly.

**I am fighting a mounted opponent.** 
- The module warns that a normal retreat from a mounted foe may not be allowed without circumstances such as an obstacle or other protection. Ask the GM to adjudicate an exception, or consider **Flee**.

**I am retreating but my Attack action is blocked.** 
- A fighting retreat allows defensive actions rather than a normal offensive turn under the implemented workflow.