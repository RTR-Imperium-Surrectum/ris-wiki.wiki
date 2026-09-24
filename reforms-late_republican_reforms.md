# The Late Republican Reforms

<div class="reform-banner">

![The Late Republican Reforms](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/reform-images/marian_reform.png)

</div>

**Who gets it:** [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii), [Roman Rebels (`roman_rebels_1`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-1), [Roman Rebels (`roman_rebels_2`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-2) and [The Roman Senate](/Tarnholm/ris-wiki/wiki/factions-non-playable) — once it fires it applies to all of them at once

> The continuous wars of our Republic have shown the limits of our levy system and stretched it to its breaking point. The traditional property requirements for military service have left us with a severe manpower crisis, unable to call upon sufficient man to enlist in the various armies needed to protect Rome's borders. 
> 
> In response, extensive military reforms have been enacted on the recruitment, equipment, deployment and training of the Roman legions. Despite the opposition of some, the property qualifications have been abolished, allowing the landless masses, the capite censi, to enlist. The state now provides their arms and armour, standardising their equipment. The lines of Hastati, Principes, and Triarii have been replaced by a unified formation: the Cohort. 
> 
> Rome can now put in the field professional, full-time standing armies. However, a dangerous precedent has been set. Recruited from the impoverished masses, these men rely on their commanders for their pay, plunder, and eventual land to settle after service. Their loyalty is shifting away from the Senate, and toward these ambitious generals who lead them. 
> 
> Who will be able to stop them if their commander decides to cross the Rubicon and march against Rome?

## How to get it

It fires when the conditions below are met.

For 2 turns, counted at the start of each turn, all of these hold:

- `italic_revolt_done` has been set — checked at the end of a faction's turn, all of these hold:
  - it is turn 120 (241 BC) or later
  - [The Gracchan Reforms](/Tarnholm/ris-wiki/wiki/reforms-gracchi_reform) has happened
  - at least 20 of these buildings stand in settlements that lie in the [Camillan](/Tarnholm/ris-wiki/wiki/tags-specialty-recruitment#camillan) recruitment area: **Small Colony** or **Large Colony**
  - a 35% chance each time it is checked
- the faction [Italics](/Tarnholm/ris-wiki/wiki/factions-italics) has been destroyed

<details>
<summary>The script, step by step</summary>

**`italic_cw1_gate`** is kept by the campaign script. It changes:

- At the start of each turn, if `italic_revolt_done` = 1 and the faction [Italics](/Tarnholm/ris-wiki/wiki/factions-italics) has been destroyed: goes up by 1

</details>

The game checks this at the end of every round.

Comes after: [The Gracchan Reforms](/Tarnholm/ris-wiki/wiki/reforms-gracchi_reform), [The Italic Revolt](/Tarnholm/ris-wiki/wiki/revolts-italics).

## What it unlocks

**2 units can be recruited once it fires:**

| Unit | Who can raise it | |
|---|---|---|
| [Legionary Cohort](/Tarnholm/ris-wiki/wiki/units-legionary_cohort) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii), [Roman Rebels (`roman_rebels_1`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-1), [Roman Rebels (`roman_rebels_2`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-2), [The Roman Senate](/Tarnholm/ris-wiki/wiki/factions-non-playable) | |
| [Leves Armaturae](/Tarnholm/ris-wiki/wiki/units-roman_leves_armaturae) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii), [Roman Rebels (`roman_rebels_1`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-1), [Roman Rebels (`roman_rebels_2`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-2), [The Roman Senate](/Tarnholm/ris-wiki/wiki/factions-non-playable) | |

**Units already in your armies are converted:**

| Before | After |
|---|---|
| [Velites](/Tarnholm/ris-wiki/wiki/units-roman_velite_remastered) | [Leves Armaturae](/Tarnholm/ris-wiki/wiki/units-roman_leves_armaturae) |
| [Hastati (Polybian)](/Tarnholm/ris-wiki/wiki/units-roman_polybian_hastati) | [Legionary Cohort](/Tarnholm/ris-wiki/wiki/units-legionary_cohort) |
| [Principes (Polybian)](/Tarnholm/ris-wiki/wiki/units-roman_polybian_principes) | [Legionary Cohort](/Tarnholm/ris-wiki/wiki/units-legionary_cohort) |
| [Triarii (Polybian)](/Tarnholm/ris-wiki/wiki/units-roman_polybian_triarii) | [Legionary Cohort](/Tarnholm/ris-wiki/wiki/units-legionary_cohort) |
| [Latin Cohort](/Tarnholm/ris-wiki/wiki/units-latin_cohort) | [Legionary Cohort](/Tarnholm/ris-wiki/wiki/units-legionary_cohort) |
| [Socii Cohort](/Tarnholm/ris-wiki/wiki/units-roman_polybian_socii_cohort) | [Legionary Cohort](/Tarnholm/ris-wiki/wiki/units-legionary_cohort) |
| [Socii Extraordinarii](/Tarnholm/ris-wiki/wiki/units-roman_polybian_socii_extraordinarii) | [Legionary Cohort](/Tarnholm/ris-wiki/wiki/units-legionary_cohort) |
| [Socii Cavalry Extraordinarii](/Tarnholm/ris-wiki/wiki/units-roman_polybian_socii_cavalry_ext) | [Equites (Polybian)](/Tarnholm/ris-wiki/wiki/units-roman_polybian_equites) |
| [Roman General's Bodyguard](/Tarnholm/ris-wiki/wiki/units-roman_general) | [Roman Late Republican General's Bodyguard](/Tarnholm/ris-wiki/wiki/units-roman_late_republican_general) |

**13 units can no longer be recruited:**

| Unit | Who can raise it | |
|---|---|---|
| [Equites (Polybian)](/Tarnholm/ris-wiki/wiki/units-roman_polybian_equites) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii), [Roman Rebels (`roman_rebels_1`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-1), [Roman Rebels (`roman_rebels_2`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-2), [The Roman Senate](/Tarnholm/ris-wiki/wiki/factions-non-playable) | |
| [Hastati (Polybian)](/Tarnholm/ris-wiki/wiki/units-roman_polybian_hastati) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii), [Roman Rebels (`roman_rebels_1`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-1), [Roman Rebels (`roman_rebels_2`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-2), [The Roman Senate](/Tarnholm/ris-wiki/wiki/factions-non-playable) | |
| [Latin Cohort](/Tarnholm/ris-wiki/wiki/units-latin_cohort) | any faction in its recruitment area | AI only |
| [Latin Equites](/Tarnholm/ris-wiki/wiki/units-latin_equites) | any faction in its recruitment area | AI only |
| [Latin Hastati](/Tarnholm/ris-wiki/wiki/units-latin_hastati) | any faction in its recruitment area | AI only |
| [Latin Principes](/Tarnholm/ris-wiki/wiki/units-latin_principes) | any faction in its recruitment area | AI only |
| [Latin Triarii](/Tarnholm/ris-wiki/wiki/units-latin_triarii) | any faction in its recruitment area | AI only |
| [Principes (Polybian)](/Tarnholm/ris-wiki/wiki/units-roman_polybian_principes) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii), [Roman Rebels (`roman_rebels_1`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-1), [Roman Rebels (`roman_rebels_2`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-2), [The Roman Senate](/Tarnholm/ris-wiki/wiki/factions-non-playable) | |
| [Socii Cavalry Extraordinarii](/Tarnholm/ris-wiki/wiki/units-roman_polybian_socii_cavalry_ext) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii), [Roman Rebels (`roman_rebels_1`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-1), [Roman Rebels (`roman_rebels_2`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-2), [The Roman Senate](/Tarnholm/ris-wiki/wiki/factions-non-playable) | |
| [Socii Cohort](/Tarnholm/ris-wiki/wiki/units-roman_polybian_socii_cohort) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii), [Roman Rebels (`roman_rebels_1`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-1), [Roman Rebels (`roman_rebels_2`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-2), [The Roman Senate](/Tarnholm/ris-wiki/wiki/factions-non-playable) | |
| [Socii Extraordinarii](/Tarnholm/ris-wiki/wiki/units-roman_polybian_socii_extraordinarii) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii), [Roman Rebels (`roman_rebels_1`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-1), [Roman Rebels (`roman_rebels_2`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-2), [The Roman Senate](/Tarnholm/ris-wiki/wiki/factions-non-playable) | |
| [Triarii (Polybian)](/Tarnholm/ris-wiki/wiki/units-roman_polybian_triarii) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii), [Roman Rebels (`roman_rebels_1`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-1), [Roman Rebels (`roman_rebels_2`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-2), [The Roman Senate](/Tarnholm/ris-wiki/wiki/factions-non-playable) | |
| [Velites](/Tarnholm/ris-wiki/wiki/units-roman_velite_remastered) | [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii), [Roman Rebels (`roman_rebels_1`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-1), [Roman Rebels (`roman_rebels_2`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-2), [The Roman Senate](/Tarnholm/ris-wiki/wiki/factions-non-playable) | |

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
