# Colonies

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

2 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Small Colony → Large Colony**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to | Excludes |
|:-:|---|---:|---:|---|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__colony_1.png" alt="" width="56"> | [Small Colony](#small-colony) | 6,000 | 6 | town | Large Colony | Homeland at Homeland or above |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__colony_2.png" alt="" width="56"> | [Large Colony](#large-colony) | 12,000 | 10 | large town | — | Homeland at Homeland or above |

Costs in denarii, build time in turns.

## Small Colony

![Small Colony](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__colony_1.png)

**A small Latin colony to gain a cultural, military and economic foothold.**

The intent behind the establishment of Latin coloniae is to project Roman influence into defeated regions which remain hostile and are beyond the reach of territory explicitly controlled by the res publica. They are designed for defence and have relatively large populations: the numbers given by Livy vary from 2500 colonists, that is males with families in tow, at Cales to 6000 at Alba Fucens, giving an average of 3500-4000 (Liv. 8.16.13-4, 10.1.1).

As the name implies, the colonists of a Colonia Latina held Latin rights, rather than full citizen rights. In spite of this, the majority of the colonists were originally full Roman citizens (Livy 9.24, 9.26, 27.9). Both the landless and small landholders apparently felt that exchanging full citizenship for Latin rights plus a relatively large piece of land was a good bargain.

Politically, the Coloniae Latinae were independent city-states allied to Rome, required to supply soldiers to the Roman army. However, they were not subject to taxation or Roman magistrates, and even had the right to coin their own money. In spite of this high degree of political independence, the bond with Rome was very strong. During the second Punic War, most of the cities allied to Rome in Campania, Apulia, Samnium, and southern Italy abandoned her or were captured. Yet every one of the nine Coloniae Latinae in those areas remained loyal, and none fell to Hannibal. During the Social war, only one of the 33 remaining Coloniae Latinae took up arms against Rome.

Strategy

This level enables factional recruitment outside the unit's homeland up to tier 3 and grants a minor trade bonus, but also causes a minor public order penalty. It increases the spread of the factional culture in 50% (unless Homeland is built).

_Wording varies by culture: 3 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 6,000 denarii |
| Build time | 6 turns |
| Minimum settlement | town |
| Upgrades to | Large Colony |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Indirect Rule
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Not Homeland region
- the region does not have the hidden resource `sub_artic` and the region does not have the hidden resource `alpine` (`not_extreme_cold`)
- the region has the hidden resource `irrigation_river` — or — the region has the hidden resource `irrigation_springs` — or — the region has the hidden resource `irrigation_lake` — or — the region has the hidden resource `irrigation_oasis` (`water`) — or — the region has the hidden resource `irrigation_aquifer` — or — the region does not have the hidden resource `desert` (`not_desert`)
- the region does not have the hidden resource `arid` (`not_arid`)

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and gov_tier_2 and nobuilding and not_homeland and not_extreme_cold and water or hidden_resource irrigation_aquifer or not_desert and not_arid`

</details>

**What it does**

- +1 trade income
- +5 taxable income

**Religious belief** — spreads 41 beliefs, by how much depending on what the region already believes.

<details>
<summary>Show the 41 beliefs</summary>

- Aeolian +2 to +8
- Arab +2 to +8
- Arcadian +2 to +8
- Armenian +2 to +8
- Baltic +2 to +8
- Bithynian +2 to +8
- Bosporan +2 to +8
- Cappadocian +2 to +8
- Carian +2 to +8
- Caucasian +2 to +8
- Celtic +2 to +8
- Cilician +2 to +8
- Dardanian +2 to +8
- delmato_pannonian (no name in the text files) +2 to +8
- Dorian +2 to +8
- Egyptian +2 to +8
- Epirote +2 to +8
- Ethiopian +2 to +8
- Germanic +2 to +8
- Greco-Bactrian +2 to +8
- Iberian +2 to +8
- Illyrian +2 to +8
- Indian +2 to +8
- Ionian +2 to +8
- Iranian +2 to +8
- Italic +2 to +8
- Judaean +2 to +8
- Liburnian +2 to +8
- Libyan +2 to +8
- Lycian +2 to +8
- Macedonian +2 to +8
- Mesopotamian +2 to +8
- Northwest Greek +2 to +8
- Paeonian +2 to +8
- Paphlagonian +2 to +8
- Phoenician +2 to +8
- Pisidian +2 to +8
- Scythian +2 to +8
- Thracian +2 to +8
- Triballian +2 to +8
- Venetic +2 to +8

</details>

> **Excludes:** building this rules out Homeland at Homeland or above. Choose deliberately — this is not reversible by demolition in every case.

## Large Colony

![Large Colony](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__colony_2.png)

**A major colony of Roman veterans that solidifies our grip on these lands, our people are here to stay.**

This level enables top tier factional recruitment outside unit's homeland and grants a better trade bonus, but also causes a bigger public order penalty. It increases spread of the factional culture in 80% (unless Homeland is built).

Roman veteran colonies, the Coloniae Militaris, were by far the most numerous type of military settlements established by Rome. Roughly 180 were founded in just over a century, from the time of Marius through the reign of Augustus. The practice of establishing military colonies continued throughout the Principate. The primary purpose of the Coloniae Militaris was much different from the other types of Roman coloniae. They were not meant to secure a frontier (though they certainly did so), but to provide security in retirement for the landless soldiers of the professional army.

In the first century BC, almost all Roman soldiers were Roman citizens and naturally preferred to settle in Italy. As a consequence, about 70 of the 180 Roman military colonies founded in and around the 1st century BC were established in Italy. Yet there was relatively little unsettled land available at this time. Sulla solved this problem by settling his veterans on land confiscated from his political enemies. Caesar and the triumvirs preferred to avoid the political problems this caused and settled more of their veterans outside of Italy. Faced with the problem of reducing the size of the army by hundreds of thousands of men at the end of the civil war period, Augustus was forced to expel some Italians from their land in order take care of his soldiers, but was usually able to offer compensation.

During the 1st century BC, large numbers of coloniae were also founded in Spain (26), Africa (23), Asia Minor (14), Gaul (13), and Mauretania (12).

_Wording varies by culture: 4 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 12,000 denarii |
| Build time | 10 turns |
| Minimum settlement | large town |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Indirect Rule
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Not Homeland region
- the region does not have the hidden resource `desert` (`not_desert`)
- the region does not have the hidden resource `mountains` (`not_mountains`)
- the region does not have the hidden resource `karst_terrain` (`not_karst_terrain`)
- the region does not have the hidden resource `sub_artic` and the region does not have the hidden resource `alpine` (`not_extreme_cold`)
- the region does not have the hidden resource `arid` (`not_arid`) — or — the region has the hidden resource `irrigation_river` — or — the region has the hidden resource `irrigation_springs` — or — the region has the hidden resource `irrigation_lake` — or — the region has the hidden resource `irrigation_oasis` (`water`)

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and gov_tier_2 and nobuilding and not_homeland and not_desert and not_mountains and not_karst_terrain and not_extreme_cold and not_arid or water`

</details>

**What it does**

- +2 trade income
- +10 taxable income

**Religious belief** — spreads 41 beliefs, by how much depending on what the region already believes.

<details>
<summary>Show the 41 beliefs</summary>

- Aeolian +4 to +16
- Arab +4 to +16
- Arcadian +4 to +16
- Armenian +4 to +16
- Baltic +4 to +16
- Bithynian +4 to +16
- Bosporan +4 to +16
- Cappadocian +4 to +16
- Carian +4 to +16
- Caucasian +4 to +16
- Celtic +4 to +16
- Cilician +4 to +16
- Dardanian +4 to +16
- delmato_pannonian (no name in the text files) +4 to +16
- Dorian +4 to +16
- Egyptian +4 to +16
- Epirote +4 to +16
- Ethiopian +4 to +16
- Germanic +4 to +16
- Greco-Bactrian +4 to +16
- Iberian +4 to +16
- Illyrian +4 to +16
- Indian +4 to +16
- Ionian +4 to +16
- Iranian +4 to +16
- Italic +4 to +16
- Judaean +4 to +16
- Liburnian +4 to +16
- Libyan +4 to +16
- Lycian +4 to +16
- Macedonian +4 to +16
- Mesopotamian +10 to +16
- Northwest Greek +4 to +16
- Paeonian +4 to +16
- Paphlagonian +4 to +16
- Phoenician +4 to +16
- Pisidian +4 to +16
- Scythian +4 to +16
- Thracian +4 to +16
- Triballian +4 to +16
- Venetic +4 to +16

</details>

> **Excludes:** building this rules out Homeland at Homeland or above. Choose deliberately — this is not reversible by demolition in every case.


<details>
<summary>What the shorthands in those conditions stand for (10)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `gov_tier_2` | `building_present_min_level governmentB gov2 or building_present_min_level governmentC gov3` |
| `homeland` | any one of 221 alternatives — too long to quote here |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_arid` | `not hidden_resource arid` |
| `not_desert` | `not hidden_resource desert` |
| `not_extreme_cold` | `not hidden_resource sub_artic and not hidden_resource alpine` |
| `not_homeland` | `not homeland and not building_present_min_level governmentD gov4` |
| `not_karst_terrain` | `not hidden_resource karst_terrain` |
| `not_mountains` | `not hidden_resource mountains` |
| `water` | `hidden_resource irrigation_river or hidden_resource irrigation_springs or hidden_resource irrigation_lake or hidden_resource irrigation_oasis` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
