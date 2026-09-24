# Barcid Reforms

<div class="reform-banner">

![Barcid Reforms](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/reform-images/player_faction_strongest_carthaginian.png)

</div>

**Who gets it:** [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) and [Gades](/Tarnholm/ris-wiki/wiki/factions-gades)

> The Libyans have undergone major transformations during the course of the wars with the Romans, or the Punic Wars as they are often known. Under the influence of these repeated military encounters, many of their techniques (and much of their equipment) started to be 'borrowed' from their Roman foe. The Libyans moved more towards the Roman way of fighting, and although nowhere near a manipular army, they definitely separated more from the Greek influence of their predecessors. During Hannibal's Italian campaign, most famously, many of his soldiers were re-equiped with Roman weapons looted from the battlefield.
> 
> The reform unit available for recruitment now reflects this development. Check the recruitment scroll to view its details.

## How to get it

It fires when **any one** of these holds:

- the conditions below are met
- the faction is [Gades](/Tarnholm/ris-wiki/wiki/factions-gades) (not [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage)) and it is turn 122 (240 BC) or later

At least 2 settlements that lie in Italy (41 regions) are held by [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) (counted at the end of its turn).

<details>
<summary>The script, step by step</summary>

**`italian_cities_owned`** is kept by the campaign script. It changes:

- At the end of [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage)'s turn: is set to `italian_tally`
- `italian_tally`:
  - At the end of the turn, for each settlement that lies in Italy (41 regions): goes up by 1

</details>

At least 5 settlements that lie in Sicily (17 regions) are held by [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage) (counted at the end of its turn).

<details>
<summary>The script, step by step</summary>

**`sicilian_cities_owned`** is kept by the campaign script. It changes:

- At the end of [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage)'s turn: is set to `sicilian_tally`
- `sicilian_tally`:
  - At the end of the turn, for each settlement that lies in Sicily (17 regions): goes up by 1

</details>

The game checks this at the end of every round.

## What it unlocks

**2 units can be recruited once it fires:**

| Unit | Who can raise it | |
|---|---|---|
| [African Infantry](/Tarnholm/ris-wiki/wiki/units-african_infantry) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage), [Gades](/Tarnholm/ris-wiki/wiki/factions-gades) | |
| [Carthaginian Lonchophoroi](/Tarnholm/ris-wiki/wiki/units-carthaginian_lonchophoroi) | [Carthage](/Tarnholm/ris-wiki/wiki/factions-carthage), [Gades](/Tarnholm/ris-wiki/wiki/factions-gades) | |

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
