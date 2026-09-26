# Military Industrial Complex

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

4 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Training Grounds → Basic Armoury → Barracks and Armoury → Barracks and Foundry Complex**



## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to | Excludes |
|:-:|---|---:|---:|---|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__mic_1.png" alt="" width="56"> | [Training Grounds](#training-grounds) | 3,000 | 4 | town | Basic Armoury | Local Garrisons |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__mic_2.png" alt="" width="56"> | [Basic Armoury](#basic-armoury) | 6,000 | 6 | large town | Barracks and Armoury | Local Garrisons |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__mic_3.png" alt="" width="56"> | [Barracks and Armoury](#barracks-and-armoury) | 10,000 | 7 | city | Barracks and Foundry Complex | Local Garrisons |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__mic_4.png" alt="" width="56"> | [Barracks and Foundry Complex](#barracks-and-foundry-complex) | 13,000 | 10 | large city | — | Local Garrisons |

Costs in denarii, build time in turns.

## Training Grounds

![Training Grounds](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__mic_1.png)

**Where recruits learn to march, wield arms, and become the heart of the Republic’s army.**

Here, the humble sons of Rome become the backbone of her empire, molded with discipline as their shield and unity as their sword.

The Training Grounds serve as the very beginning of a soldier’s journey into the ranks of the legion. Under the stern gaze of veteran centurions, the raw recruits learn to march as one, hold the line, and wield the essential tools of a legionary. Though the facility is humble, its purpose is noble: to ingrain unity, discipline, and the Roman way of warfare into each recruit.

As these men drill in formation and learn the value of unbreakable ranks, they become the stones in the wall of Rome’s invincible legions.

Strategy

Unit recruitment requires more than just these barracks. To recruit units from your factional roster you either need a homeland government and these barracks OR a direct rule/indirect rule AND a colony OR the factional unit. While local units (AOR-Area of Recruitment, units with the diadem icon) often require less direct forms of government. See the Region Information Scroll for the AOR units that this region offers and hover over the units to see the requirements for recruitment.

_Wording varies by culture: 6 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 3,000 denarii |
| Build time | 4 turns |
| Minimum settlement | town |
| Upgrades to | Basic Armoury |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- not `building_present garrison queued` (`not_garrison`) — or — the region does not have the hidden resource `ai_cant_recruit` and the region does not have the hidden resource `island_settlement` — or — the region has the hidden resource `island_settlement` and the region has the hidden resource `capital` (`noisland`)

<details>
<summary>Show the condition as the game files write it (the player's part)</summary>

- `factions { all, } and nobuilding and requires_gov and not_garrison or noisland`

</details>

**What it does**

- taxable income -7 to -3, scaling with settlement size

**Recruitment** — unlocks 3 units. Which of them you can actually raise depends on your faction, your government and the region, exactly as the game files state it.

- Celtic Light Cavalry
- Celtic Spearmen
- Celtic Swordsmen

> **Excludes:** building this rules out Local Garrisons. Choose deliberately — this is not reversible by demolition in every case.

## Basic Armoury

![Basic Armoury](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__mic_2.png)

**A fortified hub of training, providing Roman troops with superior arms and strategies for battlefield dominance.**

At the Basic Armoury, men are tempered with iron and skill, prepared to serve not just with courage but with cunning on the battlefield.

Here, the Training Grounds meet their evolution, as raw recruits gain access to better arms and the skills to wield them effectively. In the Basic Armoury, each soldier is equipped with tools crafted to advance the might of Rome. Instructors, who’ve seen the dust and sweat of many campaigns, impart advanced combat skills and tactical thinking to ensure these soldiers become not just strong but strategically sharp.

From here, they march with weapons and training that bring respect, and often fear, to Rome’s name on every front.

Strategy

Unit recruitment requires more than just these barracks. To recruit units from your factional roster you either need a homeland government and these barracks OR a direct rule/indirect rule AND a colony OR the factional unit. While local units (AOR-Area of Recruitment, units with the diadem icon) often require less direct forms of government. See the Region Information Scroll for the AOR units that this region offers and hover over the units to see the requirements for recruitment.

_Wording varies by culture: 6 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 6,000 denarii |
| Build time | 6 turns |
| Minimum settlement | large town |
| Upgrades to | Barracks and Armoury |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- not `building_present garrison queued` (`not_garrison`) — or — the region does not have the hidden resource `ai_cant_recruit` and the region does not have the hidden resource `island_settlement` — or — the region has the hidden resource `island_settlement` and the region has the hidden resource `capital` (`noisland`)

<details>
<summary>Show the condition as the game files write it (the player's part)</summary>

- `factions { all, } and nobuilding and requires_gov and not_garrison or noisland`

</details>

**What it does**

- taxable income -10 to -6, scaling with settlement size

**Recruitment** — unlocks 3 units. Which of them you can actually raise depends on your faction, your government and the region, exactly as the game files state it.

- Celtic Light Cavalry
- Celtic Spearmen
- Celtic Swordsmen

> **Excludes:** building this rules out Local Garrisons. Choose deliberately — this is not reversible by demolition in every case.

## Barracks and Armoury

![Barracks and Armoury](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__mic_3.png)

**The heart of military excellence, crafting elite soldiers with the best Rome has to offer.**

From these barracks stride Rome’s finest, clad in iron and ambition, ready to make their mark on history.

The Barracks and Armoury form the military core of the settlement, where seasoned soldiers are armed with the Republic’s finest weapons and armor. Skilled blacksmiths transform iron and bronze into shields, swords, and helmets worthy of the finest heavy infantry, archers, and cavalry. It is here that the Republic's elite warriors are readied, with the echo of hammer strikes and the hiss of cooling steel serving as a constant reminder of Rome's readiness for conquest.

Only the best emerge from these walls, ready to honour Rome with courage and steel.

Strategy

Unit recruitment requires more than just these barracks. To recruit units from your factional roster you either need a homeland government and these barracks OR a direct rule/indirect rule AND a colony OR the factional unit. While local units (AOR-Area of Recruitment, units with the diadem icon) often require less direct forms of government. See the Region Information Scroll for the AOR units that this region offers and hover over the units to see the requirements for recruitment.

_Wording varies by culture: 6 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 10,000 denarii |
| Build time | 7 turns |
| Minimum settlement | city |
| Upgrades to | Barracks and Foundry Complex |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- not `building_present garrison queued` (`not_garrison`) — or — the region does not have the hidden resource `ai_cant_recruit` and the region does not have the hidden resource `island_settlement` — or — the region has the hidden resource `island_settlement` and the region has the hidden resource `capital` (`noisland`)

<details>
<summary>Show the condition as the game files write it (the player's part)</summary>

- `factions { all, } and nobuilding and requires_gov and not_garrison or noisland`

</details>

**What it does**

- taxable income -12 to -8, scaling with settlement size
- recruits gain 1 experience

**Recruitment** — unlocks 3 units. Which of them you can actually raise depends on your faction, your government and the region, exactly as the game files state it.

- Celtic Light Cavalry
- Celtic Spearmen
- Celtic Swordsmen

> **Excludes:** building this rules out Local Garrisons. Choose deliberately — this is not reversible by demolition in every case.

## Barracks and Foundry Complex

![Barracks and Foundry Complex](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__mic_4.png)

**The height of Rome’s military power, producing elite troops and war machines to uphold the Republic’s honour and might.**

Behold, the pinnacle of Roman might, where the iron of Rome is forged into legions, and her ambitions into reality.

The Barracks and Foundry Complex stands as the zenith of Roman military engineering and organization. This towering fortress of war is where the finest warriors are readied and outfitted with advanced arms, from devastating siege engines to armor that gleams like Roman pride. It is a place of thunderous industry, where the Republic’s commitment to dominion is forged in metal and flesh. Here, Rome’s most elite forces gather, embodying her unrelenting will to bring all nations under her banner.

This complex is not just a building; it is a declaration of Rome’s unstoppable march toward greatness.

Strategy

Unit recruitment requires more than just these barracks. To recruit units from your factional roster you either need a homeland government and these barracks OR a direct rule/indirect rule AND a colony OR the factional unit. While local units (AOR-Area of Recruitment, units with the diadem icon) often require less direct forms of government. See the Region Information Scroll for the AOR units that this region offers and hover over the units to see the requirements for recruitment.

_Wording varies by culture: 6 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 13,000 denarii |
| Build time | 10 turns |
| Minimum settlement | large city |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- not `building_present garrison queued` (`not_garrison`) — or — the region does not have the hidden resource `ai_cant_recruit` and the region does not have the hidden resource `island_settlement` — or — the region has the hidden resource `island_settlement` and the region has the hidden resource `capital` (`noisland`)

<details>
<summary>Show the condition as the game files write it (the player's part)</summary>

- `factions { all, } and nobuilding and requires_gov and not_garrison or noisland`

</details>

**What it does**

- taxable income -14 to -10, scaling with settlement size
- recruits gain 1 experience

<details>
<summary>Show 3 effects that apply only in the circumstances shown</summary>

- extra recruitment points +1 — only when `not building_present_min_level smith foundry`
- extra recruitment points +2 — only when `building_present_min_level smith foundry`
- 1 additional recruitment point due to having a foundry in this city — only when `building_present_min_level smith foundry`

</details>

**Recruitment** — unlocks 3 units. Which of them you can actually raise depends on your faction, your government and the region, exactly as the game files state it.

- Celtic Light Cavalry (1 experience)
- Celtic Spearmen (1 experience)
- Celtic Swordsmen (1 experience)

> **Excludes:** building this rules out Local Garrisons. Choose deliberately — this is not reversible by demolition in every case.


<details>
<summary>What the shorthands in those conditions stand for (6)</summary>

| Shorthand | Stands for |
|---|---|
| `island_capital` | `hidden_resource island_settlement and hidden_resource capital` |
| `land_recruitment` | `not hidden_resource ai_cant_recruit and not hidden_resource island_settlement` |
| `nobuilding` | `not hidden_resource nobuild` |
| `noisland` | `land_recruitment or island_capital` |
| `not_garrison` | `not building_present garrison queued` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
