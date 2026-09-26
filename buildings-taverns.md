# Taverns

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

2 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Tavern (Leisure) → Feasting Hall (Leisure)**



## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__tavern.png" alt="" width="56"> | Tavern (Leisure) | 3,000 | 3 | large town | Feasting Hall (Leisure) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/greek__bardic_circle.png" alt="" width="56"> | Feasting Hall (Leisure) | 6,000 | 6 | city | — |

Costs in denarii, build time in turns.

## Tavern (Leisure)

![Tavern (Leisure)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/greek__tavern.png)

Drink! Drink! Drink! Life is short! The tavern fire is warm! There are heroic stories to tell! Let everyone hear how great it is to be one of our people! A Tavern is the perfect place for everyone to enjoy themselves, and let worries be drowned in ale and mead. Any man who leaves without a smile on his face and an urge to empty his bladder hasn't really been drinking like a true warrior!

_Wording varies by culture: 2 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 3,000 denarii |
| Build time | 3 turns |
| Minimum settlement | large town |
| Upgrades to | Feasting Hall (Leisure) |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of `barbarian, germanic, dacian, celtiberian, brittonic, thracian, illyrian, scythian`
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `entertainment` is built or queued here (`no_other_entertainment`)

<details>
<summary>Show the condition as the game files write it (the player's part)</summary>

- `factions { barbarian, germanic, dacian, celtiberian, brittonic, thracian, illyrian, scythian, } and nobuilding and requires_gov and no_other_entertainment`

</details>

**What it does**

- +1 public order (happiness)
- taxable income -10 to -5, scaling with settlement size

<details>
<summary>Show 1 effect that apply only in the circumstances shown</summary>

- +1 population health — only when `is_toggled "tavern changes"`

</details>

**Religious belief** — spreads 13 beliefs, by how much depending on what the region already believes.

<details>
<summary>Show the 13 beliefs</summary>

- Baltic +1
- Bithynian +1
- Celtic +1
- Dardanian +1
- delmato_pannonian (no name in the text files) +1
- Germanic +1
- Illyrian +1
- Liburnian +1
- Paeonian +1
- Scythian +1
- Thracian +1
- Triballian +1
- Venetic +1

</details>

## Feasting Hall (Leisure)

![Feasting Hall (Leisure)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/greek__bardic_circle.png)

**Feasting your men is how bonds of loyalty are made strong.**

A noble warlord should always be generous to his men and reward their loyal service with never ending feasting and drinking! Good companionship and strong ale wash away strife and the friendships made here will mean a stronger battle-line when the time of need comes again. The Greeks may scoff at our drinking of ales and unwatered wine, but does this not speak more to how feeble they are? A true man and warrior has his drink unadulterated and he honours the gods by his inebriation.

| | |
|---|---|
| Cost | 6,000 denarii |
| Build time | 6 turns |
| Minimum settlement | city |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of `barbarian, germanic, dacian, celtiberian, brittonic, thracian, illyrian, scythian`
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `entertainment` is built or queued here (`no_other_entertainment`)

<details>
<summary>Show the condition as the game files write it (the player's part)</summary>

- `factions { barbarian, germanic, dacian, celtiberian, brittonic, thracian, illyrian, scythian, } and nobuilding and requires_gov and no_other_entertainment`

</details>

**What it does**

- +2 public order (happiness)
- taxable income -15 to -10, scaling with settlement size

<details>
<summary>Show 2 effects that apply only in the circumstances shown</summary>

- +1 population health — only when `is_toggled "tavern changes"`
- +1 public order (law) — only when `is_toggled "tavern changes"`

</details>

**Religious belief** — spreads 13 beliefs, by how much depending on what the region already believes.

<details>
<summary>Show the 13 beliefs</summary>

- Baltic +2
- Bithynian +2
- Celtic +2
- Dardanian +2
- delmato_pannonian (no name in the text files) +2
- Germanic +2
- Illyrian +2
- Liburnian +2
- Paeonian +2
- Scythian +2
- Thracian +2
- Triballian +2
- Venetic +2

</details>


<details>
<summary>What the shorthands in those conditions stand for (3)</summary>

| Shorthand | Stands for |
|---|---|
| `no_other_entertainment` | `no_building_tagged entertainment queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
