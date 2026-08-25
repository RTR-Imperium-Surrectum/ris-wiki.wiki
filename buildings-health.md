# Cisterns (Sanitation) chain

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

5 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Cisterns (Sanitation) → Sewers (Sanitation) → Public Baths (Sanitation) → Aqueduct (Sanitation) → Great Bathhouse (Sanitation)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__cisterns.png" alt="" width="28"> | Cisterns (Sanitation) | 1,500 | 3 | town | Sewers (Sanitation) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__sewers.png" alt="" width="28"> | Sewers (Sanitation) | 4,500 | 6 | large town | Public Baths (Sanitation) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__baths.png" alt="" width="28"> | Public Baths (Sanitation) | 7,500 | 9 | city | Aqueduct (Sanitation) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__aqueduct.png" alt="" width="28"> | Aqueduct (Sanitation) | 12,000 | 14 | large city | Great Bathhouse (Sanitation) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__city_plumbing.png" alt="" width="28"> | Great Bathhouse (Sanitation) | 15,000 | 16 | huge city | — |

Costs in denarii, build time in turns.

## Cisterns (Sanitation)

![Cisterns (Sanitation)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__cisterns.png)

**Cisterns to collect and hold drinking water for later use.**

Clean, or at least clean-ish, drinking water is the primary requirement for human survival and therefore for civilization. In areas where it rains infrequently it is no more than prudent to dig some large reservoirs and wall them up. In these cisterns we can collect and hold what water is available against the proverbial rainy day, which would in this case mean a dry one. If the cisterns are well constructed and protected from contamination many diseases can be easily prevented.

_Wording varies by culture: 3 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 1,500 denarii |
| Build time | 3 turns |
| Minimum settlement | town |
| Upgrades to | Sewers (Sanitation) |

**What it does**

- +1 population health
- taxable income -5 to -1, scaling with settlement size _(player only)_

<details>
<summary>Show 10 effects that apply only in the circumstances shown</summary>

- -1 taxable income — only when `size1 and building_present_min_level health sewers and not is_player`
- -1 taxable income — only when `size2 and building_present_min_level health sewers and not is_player`
- -2 taxable income — only when `size3 and building_present_min_level health sewers and not is_player`
- -2 taxable income — only when `size4 and building_present_min_level health sewers and not is_player`
- -3 taxable income — only when `size5 and building_present_min_level health sewers and not is_player`
- -3 taxable income — only when `size6 and building_present_min_level health sewers and not is_player`
- -4 taxable income — only when `size7 and building_present_min_level health sewers and not is_player`
- -4 taxable income — only when `size8 and building_present_min_level health sewers and not is_player`
- -5 taxable income — only when `size9 and building_present_min_level health sewers and not is_player`
- -5 taxable income — only when `size10 and building_present_min_level health sewers and not is_player`

</details>

## Sewers (Sanitation)

![Sewers (Sanitation)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__sewers.png)

Sewers efficiently wash away the filth and rubbish from a settlement, making the place cleaner. Indeed, one measure of civilization might be the distance between one's nose and the final resting place of one's bowel movements! Sewers therefore help civilization's forward march.

_Wording varies by culture: 3 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 4,500 denarii |
| Build time | 6 turns |
| Minimum settlement | large town |
| Upgrades to | Public Baths (Sanitation) |

**What it does**

- +3 population health
- taxable income -7 to -3, scaling with settlement size _(player only)_

<details>
<summary>Show 10 effects that apply only in the circumstances shown</summary>

- -3 taxable income — only when `size1 and building_present_min_level health sewers and not is_player`
- -3 taxable income — only when `size2 and building_present_min_level health sewers and not is_player`
- -4 taxable income — only when `size3 and building_present_min_level health sewers and not is_player`
- -4 taxable income — only when `size4 and building_present_min_level health sewers and not is_player`
- -5 taxable income — only when `size5 and building_present_min_level health sewers and not is_player`
- -5 taxable income — only when `size6 and building_present_min_level health sewers and not is_player`
- -6 taxable income — only when `size7 and building_present_min_level health sewers and not is_player`
- -6 taxable income — only when `size8 and building_present_min_level health sewers and not is_player`
- -7 taxable income — only when `size9 and building_present_min_level health sewers and not is_player`
- -7 taxable income — only when `size10 and building_present_min_level health sewers and not is_player`

</details>

## Public Baths (Sanitation)

![Public Baths (Sanitation)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__baths.png)

**Public baths play an important part in the social life of the town; they are a place to meet as much as somewhere to get clean. They are also a sign of 'Roman-ness'.**

Public baths are often among the most magnificent of public buildings, and include cunning heating systems and many slaves to look after the needs of the citizens. They play an important role in public life in the Roman world. Baths are not only a place to get clean, but also a place where a man can socialise with his colleagues, argue about politics and catch up on the local gossip.

_Wording varies by culture: 4 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 7,500 denarii |
| Build time | 9 turns |
| Minimum settlement | city |
| Upgrades to | Aqueduct (Sanitation) |

**What it does**

- taxable income -8 to -4, scaling with settlement size _(player only)_

<details>
<summary>Show 12 effects that apply only in the circumstances shown</summary>

- +4 population health — only when `not lead_building_supply`
- +5 population health — only when `lead_building_supply`
- -4 taxable income — only when `size1 and building_present_min_level health baths and not is_player`
- -4 taxable income — only when `size2 and building_present_min_level health baths and not is_player`
- -5 taxable income — only when `size3 and building_present_min_level health baths and not is_player`
- -5 taxable income — only when `size4 and building_present_min_level health baths and not is_player`
- -6 taxable income — only when `size5 and building_present_min_level health baths and not is_player`
- -6 taxable income — only when `size6 and building_present_min_level health baths and not is_player`
- -7 taxable income — only when `size7 and building_present_min_level health baths and not is_player`
- -7 taxable income — only when `size8 and building_present_min_level health baths and not is_player`
- -8 taxable income — only when `size9 and building_present_min_level health baths and not is_player`
- -8 taxable income — only when `size10 and building_present_min_level health baths and not is_player`

</details>

**Religious belief** — spreads 1 belief, by how much depending on what the region already believes.

- Italic +2

## Aqueduct (Sanitation)

![Aqueduct (Sanitation)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__aqueduct.png)

**What have the Romans ever done for us? This, that's what.**

The aqueduct supplies fresh, clean water to the city throughout the year. Apart from that used for drinking and washing, there is usually enough left over for public fountains and gardens as well.

_Wording varies by culture: 3 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 12,000 denarii |
| Build time | 14 turns |
| Minimum settlement | large city |
| Upgrades to | Great Bathhouse (Sanitation) |

**What it does**

- taxable income -10 to -6, scaling with settlement size _(player only)_

<details>
<summary>Show 12 effects that apply only in the circumstances shown</summary>

- +6 population health — only when `not lead_building_supply`
- +7 population health — only when `lead_building_supply`
- -6 taxable income — only when `size1 and building_present_min_level health aqueduct and not is_player`
- -6 taxable income — only when `size2 and building_present_min_level health aqueduct and not is_player`
- -7 taxable income — only when `size3 and building_present_min_level health aqueduct and not is_player`
- -7 taxable income — only when `size4 and building_present_min_level health aqueduct and not is_player`
- -8 taxable income — only when `size5 and building_present_min_level health aqueduct and not is_player`
- -8 taxable income — only when `size6 and building_present_min_level health aqueduct and not is_player`
- -9 taxable income — only when `size7 and building_present_min_level health aqueduct and not is_player`
- -9 taxable income — only when `size8 and building_present_min_level health aqueduct and not is_player`
- -10 taxable income — only when `size9 and building_present_min_level health aqueduct and not is_player`
- -10 taxable income — only when `size10 and building_present_min_level health aqueduct and not is_player`

</details>

**Religious belief** — spreads 1 belief, by how much depending on what the region already believes.

- Italic +2

## Great Bathhouse (Sanitation)

![Great Bathhouse (Sanitation)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__city_plumbing.png)

**A huge bathhouse that forms a linchpin of Roman civilization.**

This huge monumental bathhouse is more than a place to get clean. Its a place where the plebs and the patricians mingle. In its marble corridors the regular people can enjoy the benefits of being Roman. It is a place where weighty matters are debated and the business of state actually gets done, and all in the nude! Besides numerous baths of different temperatures and steam rooms the massive complex holds exercise courts, reading rooms, art galleries, gardens and shops. The mechanisms that heat the baths meanwhile are a marvel of Roman engineering. Truly, to be a Roman is to bathe here and to bathe here is to be a Roman.

_Wording varies by culture: 2 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 15,000 denarii |
| Build time | 16 turns |
| Minimum settlement | huge city |

**What it does**

- taxable income -8 to -4, scaling with settlement size _(player only)_

<details>
<summary>Show 12 effects that apply only in the circumstances shown</summary>

- +7 population health — only when `not lead_building_supply`
- +8 population health — only when `lead_building_supply`
- -4 taxable income — only when `size1 and building_present_min_level health city_plumbing and not is_player`
- -4 taxable income — only when `size2 and building_present_min_level health city_plumbing and not is_player`
- -5 taxable income — only when `size3 and building_present_min_level health city_plumbing and not is_player`
- -5 taxable income — only when `size4 and building_present_min_level health city_plumbing and not is_player`
- -6 taxable income — only when `size5 and building_present_min_level health city_plumbing and not is_player`
- -6 taxable income — only when `size6 and building_present_min_level health city_plumbing and not is_player`
- -7 taxable income — only when `size7 and building_present_min_level health city_plumbing and not is_player`
- -7 taxable income — only when `size8 and building_present_min_level health city_plumbing and not is_player`
- -8 taxable income — only when `size9 and building_present_min_level health city_plumbing and not is_player`
- -8 taxable income — only when `size10 and building_present_min_level health city_plumbing and not is_player`

</details>

**Religious belief** — spreads 1 belief, by how much depending on what the region already believes.

- Italic +4


<details>
<summary>What the shorthands in those conditions stand for (11)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `lead_building_supply` | `resource lead or hidden_resource lead_supply_built factionwide` |
| `size1` | `major_event "empire_size1"` |
| `size10` | `major_event "empire_size10"` |
| `size2` | `major_event "empire_size2"` |
| `size3` | `major_event "empire_size3"` |
| `size4` | `major_event "empire_size4"` |
| `size5` | `major_event "empire_size5"` |
| `size6` | `major_event "empire_size6"` |
| `size7` | `major_event "empire_size7"` |
| `size8` | `major_event "empire_size8"` |
| `size9` | `major_event "empire_size9"` |

</details>

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
