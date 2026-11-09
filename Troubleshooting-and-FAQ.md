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

## I cannot move my engaged token normally.** 
This is an expected restriction of the engagement workflow. Choose an appropriate disengagement option instead of dragging the token repeatedly.

## I am fighting a mounted opponent.** 
The module warns that a normal retreat from a mounted foe may not be allowed without circumstances such as an obstacle or other protection. Ask the GM to adjudicate an exception, or consider **Flee**.

## I am retreating but my Attack action is blocked.** 
A fighting retreat allows defensive actions rather than a normal offensive turn under the implemented workflow.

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