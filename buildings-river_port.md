# River Ports

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

2 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**River Ports → Inland Trade centre**



## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__river_port1.png" alt="" width="56"> | [River Ports](#river-ports) | 5,000 | 4 | large town | Inland Trade centre |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__river_port2.png" alt="" width="56"> | [Inland Trade centre](#inland-trade-centre) | 7,500 | 6 | city | — |

Costs in denarii, build time in turns.

## River Ports

![River Ports](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__river_port1.png)

**River Ports are important in the development of trade transport and communication.**

River Ports played an important role in the economy of the ancient world. Most of the important fluvial ways of today were used just as heavily in ancient times and enabled the transport of valuable and numerous tradable goods, from food to tin.

_Wording varies by culture: 2 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 5,000 denarii |
| Build time | 4 turns |
| Minimum settlement | large town |
| Upgrades to | Inland Trade centre |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region has the hidden resource `rivertrade`
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `port` is built or queued here (`no_other_port`)

<details>
<summary>Show the condition as the game files write it (the player's part)</summary>

- `factions { all, } and hidden_resource rivertrade and nobuilding and requires_gov and no_other_port`

</details>

**What it does**

- taxable income -10 to -2, scaling with settlement size

<details>
<summary>Show 4 effects that apply only in the circumstances shown</summary>

- trade level +1 — only when `disabling_in_winter`
- +1 trade income — only when `disabling_in_winter and river_bulk_resource`
- Additional trade bonus due to bulk resources: grain, timber, stone, marble — only when `river_bulk_resource`
- Due to extreme climate this building's effects are disabled during winter — only when `not disabling_in_winter`

</details>

## Inland Trade centre

![Inland Trade centre](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__river_port2.png)

**A Merchants' District is the commercial hub of many provinces. Anything imaginable is available to a man with gold in his purse. Artisans, carpenters, wheelmakers, and innkeepers all ply their trades here. Workshops employed both citizens and slaves. Artisans formed guilds and collectively improved their area.**

The growth of fluvial trade led the Romans to improve their infrastructure. The inlands ports became very elaborated and were included in some oppida. Centred on a great jetty, the most important were place under the blessing of the divinities, who were later symbolized with big statues, like in Geneva. Moreover, this development also led to the establishment of a complete customs system all along the rivers.

_Wording varies by culture: 6 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 7,500 denarii |
| Build time | 6 turns |
| Minimum settlement | city |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region has the hidden resource `rivertrade`
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `port` is built or queued here (`no_other_port`)

<details>
<summary>Show the condition as the game files write it (the player's part)</summary>

- `factions { all, } and hidden_resource rivertrade and nobuilding and requires_gov and no_other_port`

</details>

**What it does**

- taxable income -12 to -4, scaling with settlement size

<details>
<summary>Show 5 effects that apply only in the circumstances shown</summary>

- trade level +2 — only when `disabling_in_winter`
- +1 trade income — only when `disabling_in_winter and river_bulk_resource`
- +1 population growth — only when `disabling_in_winter`
- Additional trade bonus due to bulk resources: grain, timber, stone, marble — only when `river_bulk_resource`
- Due to extreme climate this building's effects are disabled during winter — only when `not disabling_in_winter`

</details>


<details>
<summary>What the shorthands in those conditions stand for (6)</summary>

| Shorthand | Stands for |
|---|---|
| `disabling_in_winter` | `not_extreme_cold or not major_event "winter"` |
| `no_other_port` | `no_building_tagged port queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_extreme_cold` | `not hidden_resource sub_artic and not hidden_resource alpine` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD` |
| `river_bulk_resource` | `resource grain or resource timber or resource stone or resource marble` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
