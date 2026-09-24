# Named Legions are now available

<div class="reform-banner">

![Named Legions are now available](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/reform-images/marian_reform.png)

</div>

**Who gets it:** [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii), [Roman Rebels (`roman_rebels_1`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-1), [Roman Rebels (`roman_rebels_2`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-2) and [The Roman Senate](/Tarnholm/ris-wiki/wiki/factions-non-playable) — once it fires it applies to all of them at once

> Hooray

## How to get it

Once 25 turns (about 6 years) have passed since Rome's first civil war was decided, it has a 35% chance to fire each round.

The first civil war counts as decided once the losing side — Rome or the Roman Rebels — is down to its last settlement. 25 turns is roughly halfway to the second civil war, which cannot begin until the same count passes 50.

<details>
<summary>The script, step by step</summary>

**`cw2_wait`** (“turns elapsed since war one resolved”) is kept by the campaign script. It changes:

- At the start of each turn, if you are playing [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii), `cw_enabled` = 1 (“0 turns the entire CW off”), `cw1_done` = 1 (“1 once the split has happened”), `cw1_resolved` = 1 (“1 once war one's revolt has actually landed”), `cw1_landed` = 1 (“1 once war one's provinces ACTUALLY changed hands”), `cw2_armed` = 0 (“1 once the conditions are met”), `cw2_wait_done` = 0 (“1 once the fuse has burned down”) and exactly 1 settlement is held by [Roman Rebels (`roman_rebels_1`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-1): goes up by 1
- At the start of each turn, if you are playing [Roman Rebels (`roman_rebels_1`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-1), `cw_enabled` = 1 (“0 turns the entire CW off”), `cw1_done` = 1 (“1 once the split has happened”), `cw1_resolved` = 1 (“1 once war one's revolt has actually landed”), `cw1_landed` = 1 (“1 once war one's provinces ACTUALLY changed hands”), `cw2_armed` = 0 (“1 once the conditions are met”), `cw2_wait_done` = 0 (“1 once the fuse has burned down”) and exactly 1 settlement is held by [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii): goes up by 1
- At the start of each turn, if `cw_enabled` = 1 (“0 turns the entire CW off”), `cw1_done` = 1 (“1 once the split has happened”), `cw1_resolved` = 1 (“1 once war one's revolt has actually landed”), `cw1_landed` = 1 (“1 once war one's provinces ACTUALLY changed hands”), `cw2_armed` = 0 (“1 once the conditions are met”), `cw2_wait_done` = 0 (“1 once the fuse has burned down”) and `cw2_is_local_roman` = 0 (“1 when the player is julii or rebels_1”): goes up by 1

</details>

The game checks this at the end of every round.

Comes after: [The Italic Revolt](/Tarnholm/ris-wiki/wiki/revolts-italics), [The Roman Civil Wars](/Tarnholm/ris-wiki/wiki/revolts-rome_two_civil_wars).

## What it unlocks

**Message only.** It unlocks, retires and converts no units.

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
