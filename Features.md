### Skjaldborg Wiki

**Practical guides for players and Game Masters using Age of Vikings — Skjaldborg in Foundry VTT.**

Skjaldborg adds guided combat actions, declaration and movement planning, additional combat consequences, and a quick-access character interface. It works **alongside** the Age of Vikings system: your character sheet, core checks, combat cards, hit locations and wounds still come from Age of Vikings.

## Combat guides

- [[Combat-Phases-and-Tracker]] — Planning, Movement, Resolution, Bookkeeping.
- [[Declaring-Your-Intent]] — choosing, changing and committing actions.
- [[Initiative-and-Action-Order]] — DEX order, delays, waiting and carryovers.
- [[Movement-Planning]] — plot routes, waypoints and resolve planned movement.
- [[Engagement-and-Disengaging]] — engaged foes, retreating and fleeing.
- [[Melee-Attacks]] — make a normal attack and resolve the combat card.
- [[Defending-and-Reactions]] — parries, dodges and defensive penalties.
- [[Missile-Attacks]] — bows, thrown weapons, range and ammunition.
- [[Aimed-Blows]] — attack locations or opponents' equipment.
- [[Disarming-and-Stunning]] — specialized weapon attacks.
- [[Grappling]] — holds, immobilization and throws.
- [[Knockback]] — push opponents and resolve recovery.
- [[Split-Attacks-and-Two-Weapon-Fighting]] — multiple or divided attacks.
- [[Prone-Evasion-and-Conditions]] — status effects and positional modifiers.
- [[Rune-Magic-and-Seidur]] — preparation, casting and rituals.

## Character interface and GM tools

- [[Actor-Hotbar]] — character tabs and on-canvas controls.
- [[Quick-Access-and-Action-Ring]] — customize shortcuts and use the Token HUD ring.
- [[Weapons-Shields-and-Equipment]] — readied weapons, shield protection and utility options.
- [[Wellbeing-and-Wounds]] — hit-location view and wound management.
- [[Tactical-Overlays]] — reach, engagement, intents and movement previews.
- [[Phase-Reports]] — combat reports in chat.
- [[GM-Settings-Reference]] — a readable guide to every major option.
- [[Troubleshooting-and-FAQ]] — problems, permissions and safe recovery.
- [[Known-Limitations]] — what is automated and what is not.

## Who controls what?

**Players** can use actions and interfaces for actors they own, declare intentions, plan eligible movement, manage appropriate character controls and respond to rolls. **The GM** controls combat phase progression and world-wide combat settings. 

---


## Turn on the features you need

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

Skjaldborg is designed to keep your most common actions close to the battlefield.

## Your five main steps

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

## What you still need to decide

Skjaldborg does not choose targets or combat tactics for you. You will still select weapons, targets, defenses, maneuvers and appropriate modifiers. Some automatic effects depend on the underlying AoV combat card being completed.

---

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

If your character is already **Engaged**, ordinary movement planning can be blocked. Use a suitable **Disengage**, **Retreat** or **Flee** declaration instead, and follow the rules for leaving close combat. See [[Engagement-and-Disengaging]].

## How far can you move?

The module records and measures planned routes and uses them in applicable DEX/movement procedures. It does not decide whether your plan is tactically sensible, nor does it invent new movement allowances. Use the character's Age of Vikings movement values and your GM's ruling.

**Visibility:** The GM decides who can preview routes by hovering over tokens: everyone, authorized observers/owners/GM, or nobody. A hidden preview does not mean that a plan was not recorded.

**Limit:** The module does not guarantee collision-aware trajectory resolution for every forced displacement. Do not equate a valid planned route with an automatically adjudicated knockback/throw path.

Related: [[Combat-Phases-and-Tracker]], [[Engagement-and-Disengaging]], [[Tactical-Overlays]].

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


## Common situations

**I cannot move my engaged token normally.** This is an expected restriction of the engagement workflow. Choose an appropriate disengagement option instead of dragging the token repeatedly.

**I am fighting a mounted opponent.** The module warns that a normal retreat from a mounted foe may not be allowed without circumstances such as an obstacle or other protection. Ask the GM to adjudicate an exception, or consider **Flee**.

**I am retreating but my Attack action is blocked.** A fighting retreat allows defensive actions rather than a normal offensive turn under the implemented workflow.

---

## Melee Attacks

The **Attack Roll** dialog helps you assemble a melee attack before passing the check to the normal Age of Vikings combat-card workflow.

## Make a basic attack

1. **Ready a suitable weapon** on your actor. Some natural or hand-to-hand attacks may be available depending on the actor's data.
2. **Target an enemy token** on the scene. The ordinary attack workflow resolves one target at a time.
3. Select your actor and choose **Attack** from the Skjaldborg Combat interface.
4. In **Attack Roll**, confirm the **Target** and **Weapon**.
5. Review the displayed attack chance and any **Situation** modifier.
6. If you want a basic attack, leave optional maneuvers off and click **Attack**.
7. Follow the **Age of Vikings opposed combat card**: resolve the appropriate defender response, attack result and any offered damage application.

## Understanding the dialog

| Control | What it does |
| --- | --- |
| **Target** | Identifies the opponent receiving the attack. |
| **Weapon** | Selects which attack-ready weapon is used. |
| **Situation** | Applies a chosen difficulty or circumstance modifier. |
| **Damage** | Shows damage/type information; some weapon types allow switching between permitted damage modes. |
| **Augmentation** | Opens options such as Aimed, Disarm, Stun or a custom modifier. |
| **Split Attack / Two-Weapon** | Appears when the character and attack meet the applicable requirements. |

The displayed summary combines relevant sources such as base skill, situation and selected special-action adjustments. It is a preview; the normal system combat result is still authoritative.

## When the action cannot open

- There is no available targeted token.
- The token does not represent a usable actor.
- The attacker has no attack-ready weapon, natural attack or suitable hand-to-hand option.
- A previous Age of Vikings combat card is still unresolved.

Related: [[Defending-and-Reactions]], [[Aimed-Blows]], [[Disarming-and-Stunning]], [[Split-Attacks-and-Two-Weapon-Fighting]].

---

# Defending and Reactions

When a Skjaldborg melee or missile attack enters the Age of Vikings opposed-combat workflow, the defender may receive an opportunity to respond using the defenses supported by that situation.

## Answering a defense prompt

1. Read the attacker, target and attack information in the combat card or resulting prompt.
2. Choose the appropriate available defense, such as a **Parry** or **Dodge**.
3. Confirm the weapon or relevant skill if prompted.
4. Resolve the defender's check and complete the Age of Vikings card.
5. Review any resulting hit-location, damage, special-action or condition information.

Skjaldborg coordinates these steps; Age of Vikings still supplies the underlying combat checks and much of the damage resolution.

## Keeping track of reactions

The **Combat** part of the actor hotbar includes a reaction count:

- **Left-click** the reaction control to add a reaction.
- **Right-click** to subtract one.
- Its tooltip can show the penalty affecting the **next Parry/Dodge**.

A GM may enable **Configure combat tracking → Automatically track Parry/Dodge reactions**. This option is **off by default**. When enabled, committed parry/dodge prompts update the reaction count through the combat workflow.

Do not manually increment reactions **and** use automatic tracking for the same defense unless you intend an additional reaction to be counted.

## Evade and Fighting Defensively

**Evade** is a selectable combat intent. It records an evading condition for supported checks, including the relevant penalty applied to ranged attacks against an evading target.

The GM can enable **Treat Evade as Fighting Defensively**. In this mode, the intent carries the fighting-defensively consequences: the combatant gives up attacks/actions for the round and the initial substituted Dodge does not add to cumulative defensive penalties. When that option is off, Evade does **not** automatically mean the full Fighting Defensively procedure.

## What Skjaldborg does not decide

You still need to decide whether to risk a defense, which weapon or skill to use, and whether an attempted maneuver changes which defenses are valid. Pay attention to specific action dialogs: for example, Flee opportunity attacks have their own defense restrictions.

---

# Missile Attacks

Skjaldborg gives bows, other projectile weapons and suitable thrown weapons a dedicated **Missile Roll** dialog.

## Fire or throw a weapon

1. **Ready** the missile or thrown weapon.
2. Ensure any ammunition required by that weapon is carried and available.
3. **Target a token** on the scene.
4. Open **Missile** from the Combat interface.
5. Check the **Target**, **Weapon**, **Ammunition** and displayed attack chance.
6. Apply any relevant **Situation** modifier.
7. Expand **Aimed**, **Into Melee**, **Range**, or **Custom** options if needed.
8. Confirm the choice and click **Missile**. Follow the Age of Vikings combat card and related results.

**Ammunition:** The module deducts required ammunition **when the attack request is submitted**, not only after a successful hit. Make sure you selected the correct ammunition before submitting. Avoid pressing the attack again if a chat card is slow to appear.

## Range choices

The range control offers:

| Band | Attack chance |
| --- | --- |
| **Effective** | Normal applicable chance. |
| **Medium** | Half chance. |
| **Long** | Quarter chance. |

The medium and long options apply to eligible projectile weapons. **You choose the correct range band**; the module does not reliably calculate it automatically from the map.

## Shooting into melee

Activate **Into Melee** when your shot passes into a close-combat group and the tabletop rules call for that procedure.

1. Turn on **Into Melee**.
2. Set **Combatants** to the correct number of bodies involved. The field begins at **2**.
3. Review the resulting attack summary.
4. Resolve the shot. When required, Skjaldborg can present the random-target follow-up if the intended target was missed.

**Important:** The module does **not** determine the correct body count from token geometry for you. Confirm it with the GM.

## Shields and aimed shots

Skjaldborg can account for configured **shield-covered hit locations** when a supported missile hit resolves. The shield may absorb damage before any remaining damage reaches the target. Aimed missile attacks can select a suitable hit location or item, using an appropriate penalty.

## When a missile action is unavailable

Check that the weapon is **readied**, the target is valid, and the actor has any required carried ammunition. Missing ammunition must be fixed in the character's gear, not by repeatedly trying the shot.

---

# Aimed Blows

An **Aimed** attack is used when you want to strike something specific rather than let a normal random hit-location roll decide.

## Aim at a body location

1. Open a **Melee Attack** or **Missile** dialog against a valid target.
2. Under **Augmentation**, enable **Aimed**.
3. Select the desired hit location from **Location**.
4. Review the displayed **Aimed penalty** and updated total attack chance.
5. Confirm the attack and resolve the Age of Vikings combat card.

The attack dialog distinguishes limb and torso difficulties. The displayed penalty reflects the selected option—for example, a limb aim can use **-20%**, while a torso aim can use **-40%**.

## Aim at equipment

When available, the same selector can include a **weapon or shield** carried by the target. Choose the equipment entry instead of a body part. If the attack hits and a supported damage event can be linked to it, the module follows the equipment-damage procedure.

## Check the native roll prompt

For a Skjaldborg aimed attack, the following Age of Vikings roll-options prompt can show an **aim summary** and an **Additional modifier** field. The aimed penalty should already be included; do not enter it again. For example, an aimed **-20%** penalty plus an extra **+10%** adjustment contributes **-10%** overall.

## What to watch for

- The targeted location or weapon must still be available when the attack resolves.
- If it is no longer present, the workflow can fall back to a normal location procedure.
- Certain special effects depend on identifying the later damage result and may not be applied when the origin cannot be reliably linked.

For ordinary attacks that do not require a precise target, leave Aimed off.

---

# Disarming and Stunning

The **Attack Roll** dialog has special options for taking away an opponent's weapon or stunning them rather than making a conventional strike.

## Disarm: make an opponent lose their weapon

1. Target an opponent who has a suitable equipped weapon or shield.
2. Open **Attack** with your own readied weapon.
3. Under **Augmentation**, select **Disarm**.
4. Choose the **Target weapon**.
5. Choose the **Method**:
   - **Strike the Weapon**
   - **Hit with the Flat**
   - **Entangle**
6. Review any two-handed-weapon detail and the displayed **Disarm penalty**.
7. Submit the attack and complete the opposed-combat card.
8. Read the resulting disarm outcome and confirm whether the defender's equipment state changed.

If the opponent has no eligible equipped item, the Disarm option may be disabled. The available methods have different requirements and penalties; use the details shown by the dialog and the Age of Vikings rules to decide which applies.

## Stun: attempt to incapacitate temporarily

1. Target an opponent with a usable hit location for the special attack.
2. Open **Attack**.
3. Under **Augmentation**, select **Stun**.
4. Confirm the **Stun Location** and penalty. The special attack includes a head-targeted option with a **-40%** penalty.
5. Resolve the attack card and follow the related stun-resistance prompt.
6. If the opponent is stunned, watch the condition and its subsequent recovery procedure.

Skjaldborg has dedicated stun condition and recovery handling for supported outcomes. Whether a particular action qualifies, and when the condition ends, depend on the recorded result and the relevant rules.

## Important distinction

The **Disarm** and **Stun** checkboxes are **attack modifiers/branches**, not instant effects. The target must still be eligible, the attack still needs to resolve, and its outcome determines what happens next.

---

# Grappling

Grappling lets you seize and control an opponent instead of dealing normal weapon damage. Skjaldborg gives it a dedicated **Grapple Roll** dialog.

## Step 1 — Establish a hold

1. Target the opponent and choose **Grapple** from your Combat actions.
2. In **Grapple Roll**, choose **Establish Hold**.
3. Review the target, the **Grapple** skill and any situational modifier.
4. Choose the default **Roll D20 location** procedure, or a permitted **Manual override** if the GM needs one.
5. Click **Grapple** and resolve the Age of Vikings opposed-combat card.
6. On a successful supported result, the module records a hold, including the grasped location or relevant item.

**Defenses matter.** A successful Dodge or suitable block can prevent the initial hold. In some cases, a weapon or shield parry changes what was grabbed—for example, a weapon arm or a shield.

## Step 2 — Immobilize the held location

1. Keep the target grappled and start the appropriate next Grapple action.
2. Choose **Immobilize Held Location**.
3. Follow the resistance procedure shown by the dialog: **grappler STR vs target STR**.
4. Check the resulting status. On success, the held location may become **Immobilized**; on a failed immobilization the original hold can remain.

## Step 3 — Throw a grappled target

1. Choose **Throw Grappled Target** while a valid hold remains.
2. Follow the resistance procedure: **grappler STR+DEX vs target SIZ+DEX**.
3. On success, choose a permitted throw direction or destination using the presented options.
4. Resolve the target's **DEX×5 landing** procedure and any offered landing damage.
5. Review the target's final position, conditions and wound/damage information.

**If the module says landing damage must be applied manually**, follow that instruction; do not assume every throw automatically writes a wound.

## Typical messages

- **No matching active Grappled hold was found:** The module cannot link the follow-up move to a valid maintained hold; establish or verify the hold first.
- **Hold broken:** The hold ended, so an immobilization or throw cannot continue from it.
- **Target dodges or blocks:** No initial grapple is established.

---

# Knockback

Use **Knockback** to force an opponent away from you, potentially breaking engagement or knocking them prone.

## Attempt a knockback

1. Target an opponent and select **Knockback**.
2. In **Knockback Roll**, confirm your weapon and modifiers.
3. Submit **Knockback** to create the underlying Age of Vikings attack card.
4. Resolve the normal attack and defense steps.
5. If the attack succeeds and qualifies, follow the **Knockback resistance** procedure shown by the module.

The displayed resistance is **attacker STR+SIZ vs target SIZ+DEX**. The attack success alone does not mean the opponent automatically moves.

## What can happen next?

Depending on the result, the module may ask for or display:

- A **knockback distance** roll and displacement.
- The target **falling prone**.
- The target **dropping held weapons or a shield**.
- An attacker **DEX×5 recovery** check after a failed knockback.
- A choice to **fall prone** or **bounce back** when the recovery outcome calls for it.
- A **Fumbles table** roll if the GM has configured the required table and the result calls for one.

Read each prompt and finish the branch that applies to the actual rolled result.

## Leaving engagement through knockback

The **Disengage** options can also identify Knockback as a way to break close-combat engagement with a particular opponent. The attempt still needs to succeed before the relationship changes.

## Important limitation: displaced paths

Knockback can calculate and record displacement, but the released module does **not** guarantee full collision-aware handling of every point along a forced-movement path. Where walls, difficult terrain, blocked cells or other obstacles matter, the GM should check the endpoint and adjudicate the movement rather than assume a completely simulated push.

Related: [[Engagement-and-Disengaging]], [[Prone-Evasion-and-Conditions]], [[GM-Settings-Reference]].

---

# Split Attacks and Two-Weapon Fighting

These are two different ways of making more than one attack. Both must satisfy their own requirements.

## Split attacks

A **Split Attack** divides an eligible attack chance between separate attacks instead of using the full chance on one attack.

1. Start an eligible **Attack** or **Missile** action.
2. If available, turn on **Split Attack**.
3. Enter the chance for the **First** and **Second** attack in the fields shown.
4. Confirm the displayed percentages and targets.
5. Resolve each attack separately through its Age of Vikings combat card.

Skjaldborg shows the split option only when the underlying conditions allow it. The two allocation fields have a minimum of **50%** in the current dialog. If the split toggle is unavailable, do not treat that as a visual bug by default: first check whether the actor and chosen attack qualify.

## Two-weapon fighting

**Two-Weapon Fighting** is an equipment-based option and is distinct from dividing one high attack chance.

1. Open the hotbar's **Utility** dialog.
2. Check the weapons readied in **Right hand** and **Left hand**.
3. Open the **Two-Weapon** tab or section.
4. If eligible, enable the **two-weapon attack option** and confirm the **Primary** and **Secondary** weapons.
5. Return to combat. In an eligible **Attack Roll** dialog, review the **½ Skill** option and the displayed attack chances.

The Utility dialog identifies the eligibility requirement as **two eligible readied non-natural weapons with skill of 100% or higher**. This is not a blanket permission for every character holding two objects.

## Before rolling

Make sure both hands show the intended weapons and that you understand which attack is being resolved. An unresolved action queue entry should not be manually replayed merely because the interface still displays a multiple-attack option.

---

# Prone, Evasion and Combat Conditions

Skjaldborg maintains several temporary conditions that would otherwise need close manual tracking.

## Common conditions

| Condition | What it represents |
| --- | --- |
| **Engaged** | A combatant is involved in tracked close combat. |
| **Evading** | A combatant has declared or entered an evading state. |
| **Grappled** | A hold has been established. |
| **Immobilized** | A held location or target is restrained by a successful immobilization procedure. |
| **Disengaging** | A retreat/flee procedure is underway. |
| **Reaction penalty** | Accumulating defense penalty information. |
| **Impaled** | A supported attack has left a weapon impaled. |
| **Injury** | An injury-severity marker or description associated with supported damage. |
| **Mounted** | Mounted-combat-related state, where applicable. |

Some condition displays are standard Age of Vikings or Foundry effects, while others are managed by Skjaldborg. The exact icon/overlay depends on configuration.

## Prone and grounded opponents

The module contains supported rules for attacks involving **Prone** or **Immobilized** combatants. The attack display may show a prone/grounded modifier, and the subsequent damage process may apply special limitations appropriate to the state.

For example, the module recognizes cases where a prone attack uses **basic weapon damage** without ordinary damage-modifier or special-damage boosts, and where a standing humanoid target uses a different hit-location die. These are **context-sensitive** rules; do not apply every listed modifier to every attack involving a prone token.

## Evade and ranged attackers

An **Evading** target may affect a missile attack's chance. Skjaldborg supports the specific Age of Vikings ranged moving-target penalty recorded for an evading opponent. The setting **Treat Evade as Fighting Defensively** adds further defensive-action restrictions and the first substituted Dodge treatment when enabled by the GM.

## Impalement and injuries

Where Skjaldborg can identify an eligible source attack and consequence, it can add **Impaled** or injury-related indicators. An impaled marker describes continuing constraints and possible follow-up actions; it is **not** a universal auto-damage timer or an automated weapon-extraction procedure.

The module **does not** implement comprehensive automatic bleeding loss, stabilization, injury rescue clocks or every treatment outcome. Keep following the Age of Vikings rules and the GM's injury rulings.

---

# Rune Magic and Seiður

Skjaldborg provides a **Runic Magic** dialog for two distinct magical traditions. It assists with their recorded skills, Magic Point costs, preparation and result tracking; it does not invent or automatically apply every possible narrative spell effect.

## Before you begin

Your character needs the appropriate **Rune Script** or **Seiður** item recorded on the Age of Vikings actor. If the Runic Magic dialog shows **No magic**, check the actor sheet first.

## Rune Scripts: carving and singing

A rune script is more than a one-click spell. The module provides a workflow that follows its preparation and galdur (singing) stages.

1. Choose **Magic** from the Combat interface.
2. In **Runic Magic**, select **Rune Script** mode if a mode selector appears.
3. Choose the script from **Rune Script**. The entry summarizes its **number of runes**, **Magic Point cost** and maximum effects.
4. Confirm the relevant **DEX rank penalty** and any Craft choice displayed for preparation.
5. Start the appropriate carving/crafting procedure and follow the resulting check or GM adjudication.
6. Watch for a readiness message. The module tracks whether the script is **Carving**, **Ready**, **Failed** or **Disrupted**.
7. Once ready, follow the **Cast** procedure and the required Rune Magic skill check and resistance prompts, if applicable.

The current calculation displays **2 Magic Points per rune** for rune scripts. The module also tracks the distinction between Magic Points spent and those **locked** during relevant script procedures.

### If carving is disrupted

A wound received while carving can disrupt the work. The module records this state and indicates that a new preparation attempt is needed at the appropriate round. Do not assume an interrupted carving attempt remains ready to use.

### If the casting fails

A failed singing of the galdur and a failed carving attempt are not identical situations. Read the exact result message: the module records a failed Rune Magic manifestation and its associated locked Magic Point consequences according to the supported workflow.

## Seiður: long rituals

Seiður is a **ritual** rather than the two-round Rune Script sequence.

1. Open **Runic Magic** and select **Seiður** mode.
2. Choose a recorded **Seiður Spell**.
3. Review its **realm**, Magic Point investment and **locked Magic Points**.
4. Review the displayed ritual time. The implemented tracking is **10 minutes per Magic Point invested**.
5. Select any intended target where appropriate and follow the spellcasting/resistance procedure.
6. Record the narrative result and any effect that still requires GM interpretation.

**Important:** A tracked ritual duration is not proof that the module automatically advances world time or applies every resulting magical effect to a token.

## What the dialog can show

A Rune Script or Seiður result may report a **Critical**, **Special**, **Success**, **Failure** or **Fumble** with the relevant outcome text. Resistance against selected targets can use the supported magical resistance procedure. With no targets, the dialog can offer an unopposed Rune Magic test.

---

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

---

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

# Troubleshooting and FAQ

Use this page when a button is missing, an action is blocked, or you are unsure whether the module already applied a result.

## The hotbar is missing

**Check:**

1. Is **Enable actor hotbar** turned on in your **Configure action interface** menu?
2. Have you selected **one actor/token you own**? An ambiguous or unowned selection may not produce the actor hotbar.
3. Is the hotbar collapsed, behind another interface, or moved off your usual screen position? Try **Reset position** in settings.
4. Does the actor use the expected Age of Vikings data? Open the native actor sheet to confirm.

## I cannot see the Action Ring

The ring requires an owned actor, the normal **Token HUD**, and **Enable token action ring**. Open the Token HUD and look for **Open action ring** near its standard controls. Its shortcuts come from the actor hotbar's quick-access circles.

## I cannot declare an intent

Check that you used **right-click** on the Combat action, not left-click. Make sure you control the actor and that an active GM is connected during the encounter. The **Utility** button is an exception: right-click opens Utility.

If you see a message that the combat state changed, **reopen or refresh the hotbar** and try the current action again. If the strict commit option is on, the GM may be unable to advance until everyone has confirmed.

## The token won't move

If it is **Engaged**, ordinary movement may be blocked. Use **Disengage**, **Retreat** or **Flee** according to the situation. If the phase is **Movement** and another route is executing, allow it to finish. If the tracker reports unfinished or synchronizing plans, **clear and re-plan the route** rather than forcing the phase forward.

## Attack or Missile is disabled

Check the **target**, the weapon's **readied** state, and whether a previous Age of Vikings attack card is still open. For **Missile**, also check **carried ammunition and quantity**. The module expects an actual actor target and suitable attack-ready item.

## I clicked the attack, but nothing obvious happened

**Do not immediately click the same action again.** The first request might already have begun or reserved an action, created a chat card, or deducted ammunition. Check chat, the attack queue and the actor's gear first. A client can be warned that an action started but its result is unconfirmed; this requires GM review rather than blind replay.

## My ammunition decreased, but I cannot find the result card

Ammunition is deducted when a missile request is submitted. A failed or missing chat result is **not proof** that the resource should be refunded. The GM should compare the actor's ammunition, the chat history and any saved action evidence before making a correction.

## Can I automatically recover a broken combat action?

Not through the 0.7.0 inspector. **Combat Action Recovery** is a **GM-only, read-only** tool visible when **Debug logging** is enabled. It can inspect source actions, linked cards and ammunition evidence, but it **does not** replay, refund, repair or clear action records.

## Do I need to enable both manual and automatic reactions?

No. If the GM turns on **Automatically track Parry/Dodge reactions**, the module can increment the counter for supported committed defenses. Manually adding a reaction for the same defense may double-count it.

## Why don't movement preview lines appear?

The GM may have set route previews to **permission based** or **hidden**. Your client may also have the optional reach visualizer disabled; these are two different overlays.

## Does the module fully manage wounds, bleeding and healing?

No. It provides a useful wound interface, selected injury/impalement indicators and some combat consequences. It does **not** run a comprehensive automatic bleeding, stabilization or timed injury-treatment simulation.

## What should I provide in a bug report?

Include the **Skjaldborg version**, **Foundry version**, **AoV system version**, whether you were a **GM or player**, the action and phase, and the exact warning or unexpected result. If possible, test once in a fresh scene and say which optional modules were active. **Do not share private world data or unrelated user details.**

Open an issue: https://github.com/varys1337/aov-skjaldborg/issues

---

# Known Limitations and Automation Boundaries

Skjaldborg automates **supported steps of a combat workflow**. It is not a replacement for the tabletop rules, the Age of Vikings engine, or the Game Master's judgment.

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
