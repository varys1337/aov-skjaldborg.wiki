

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
