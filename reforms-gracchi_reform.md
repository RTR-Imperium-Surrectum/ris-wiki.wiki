# The Gracchan Reforms

<div class="reform-banner">

![The Gracchan Reforms](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/reform-images/marian_reform.png)

</div>

**Who gets it:** [Rome](/Tarnholm/ris-wiki/wiki/factions-romans_julii), [Roman Rebels (`roman_rebels_1`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-1), [Roman Rebels (`roman_rebels_2`)](/Tarnholm/ris-wiki/wiki/factions-non-playable#roman-rebels-roman-rebels-2) and [The Roman Senate](/Tarnholm/ris-wiki/wiki/factions-non-playable)

> Tiberius Gracchus, as Tribune of the Plebs sought to heal the growing divide in the Republic by passing the Lex Agraria. This land reform aimed to confiscate excess public lands hoarded by the elite and redistribute them to Rome's landless citizens and impoverished veterans. 
> 
> By bypassing the Senate and appealing directly to the masses, Gracchus championed the cause of the Populares. However, he drew the ire of the Optimates, who saw their wealth, vast estates, and traditional constitutional authority directly threatened by him. Led by conservative senators, a mob attacked Gracchus and his supporters on the Capitoline Hill. The Tribune was beaten to death, and his body was thrown into the Tiber River. 
> 
> This assassination marked a dark turning point in Roman history. The sacred immunity of the tribunate has been violated, opening the door to a terrifying era of political violence in Rome. 
> 
> Tiberius land reforms survived his death; family allies, including his younger brother Gaius, took places on the land commission set up by the law and distributed land over the next few years. A decade later, Gaius too became Tribune of the Plebs and proposed much more wide-ranging reforms, such as the famous 'Bread Dole', subject of popular acclaim, which also led to his death.

## How to get it

It fires when the conditions below are met.

Checked at the start of each turn, all of these hold:

- it is turn 100 (246 BC) or later
- a 35% chance each time it is checked
- [Polybian Reform](/Tarnholm/ris-wiki/wiki/reforms-polybian_reforms) has happened
- at least 5 of these buildings stand in settlements held by any [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman#roman)-culture faction (AI factions included): **Irrigated Great Estates (Crops)**, **Great Estates (Crops)**, **Livestock Estates (Husbandry)**, **Irrigation Aqueducts (Crops)**, **Crop Rotation (Crops)** or **Great Droveways (Husbandry)**
- then a further 35% chance

<details>
<summary>The script, step by step</summary>

**`gracchi_event_done`** is kept by the campaign script. It changes:

- At the start of each turn, if `gracchi_event_done` = 0, it is turn 100 (246 BC) or later, a 35% chance each round, [Polybian Reform](/Tarnholm/ris-wiki/wiki/reforms-polybian_reforms) has happened and `gracchi_farms` >= 5: is set to 1
- `gracchi_farms`:
  - Recounted over every settlement held by any [Roman](/Tarnholm/ris-wiki/wiki/cultures-roman#roman)-culture faction (AI factions included): 1 for each of these buildings standing in one — **Irrigated Great Estates (Crops)**, **Great Estates (Crops)**, **Livestock Estates (Husbandry)**, **Irrigation Aqueducts (Crops)**, **Crop Rotation (Crops)** or **Great Droveways (Husbandry)**

</details>

The game checks this at the end of every round.

Comes after: [Polybian Reform](/Tarnholm/ris-wiki/wiki/reforms-polybian_reforms).

Opens the way to: [The Late Republican Reforms](/Tarnholm/ris-wiki/wiki/reforms-late_republican_reforms), [The Italic Revolt](/Tarnholm/ris-wiki/wiki/revolts-italics).

## What it unlocks

**Message only.** It unlocks, retires and converts no units.

Its only effect is that [The Late Republican Reforms](/Tarnholm/ris-wiki/wiki/reforms-late_republican_reforms) and [The Italic Revolt](/Tarnholm/ris-wiki/wiki/revolts-italics) wait for it.

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
