# Salt Extraction

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Saltworks (Industry) → Salt Refiner (Industry) → Salt Exports (Industry)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__salt_1.png" alt="" width="28"> | Saltworks (Industry) | 1,600 | 3 | town | Salt Refiner (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__salt_2.png" alt="" width="28"> | Salt Refiner (Industry) | 4,000 | 5 | large town | Salt Exports (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__salt_supply.png" alt="" width="28"> | Salt Exports (Industry) | 14,400 | 8 | city | — |

Costs in denarii, build time in turns.

## Saltworks (Industry)

![Saltworks (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__salt_1.png)

**A modest salt extraction site has begun operations, keeping life a little less tasteless.**

Without salt, by Jupiter, one cannot have a civilized life - Well, Pliny the Elder wasn’t wrong about that...

A dedicated saltwork exploitation industry has been established here, providing the region with this precious minerale, which some call "white gold".

Well, it may not be gold, but its value is in every kitchen and at every table. The workers here sweat and toil, gathering the mineral by allowing solar evaporation in coastal salt pans (salinae). To achieve this, seawater is channeled into shallow clay basins, where the sun evaporates the water, leaving behind crystallized sea salt. In salt marshes, this delicate, meticulous process relies on the natural evaporation of saltwater from the Ocean in successive basins. The ocean water is conveyed to large basins where it is clarified. This salt water is then directed into several smaller settling basins, where it concentrates its salt content under the effect of the sun and wind. Finally, the high salt concentration allows crystallization and the birth of salt.

Gold may shine, but salt preserves food and life.

_Wording varies by culture: 6 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 1,600 denarii |
| Build time | 3 turns |
| Minimum settlement | town |
| Upgrades to | Salt Refiner (Industry) |

**What it does**

- +1 trade income

<details>
<summary>Show 2 effects that apply only in the circumstances shown</summary>

- +2 taxable income — only when `not slave_trade_building_supply`
- +5 taxable income — only when `slave_trade_building_supply`

</details>

## Salt Refiner (Industry)

![Salt Refiner (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__salt_2.png)

**A significant salt extraction center has been established, supplying the region and beyond.**

As increasingly amounts of salt are extracted, more profits reach the treasury in Rome! Truth be said, much of the prosperity in this region now depends on these precious crystals.

Salt production has expanded, and the once-small site has grown, attracting traders and workers from afar.

Salt is no longer just a local commodity; it’s an exportable treasure, as prized for preserving food as for ensuring the soldiers’ loyalty.

The salt from here pays the armies marching and promotes trade in the entire region, its white shine in the sunlight is almost as brilliant as gold.

Salt might not build temples, but it’s what keeps the granaries filled and the legions fed, and for every shipment sent, a small fortune comes home.

_Wording varies by culture: 3 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 4,000 denarii |
| Build time | 5 turns |
| Minimum settlement | large town |
| Upgrades to | Salt Exports (Industry) |

**What it does**

- +2 trade income
- +1 population growth
- -1 public order (happiness) _(player only)_

<details>
<summary>Show 3 effects that apply only in the circumstances shown</summary>

- +4 taxable income — only when `not slave_trade_building_supply`
- +8 taxable income — only when `slave_trade_building_supply`
- -1 public order (happiness) — only when `not is_player and building_present_min_level salt_production salt_2`

</details>

## Salt Exports (Industry)

![Salt Exports (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__salt_supply.png)

**Salt is now being exported on a large scale, enriching the region and beyond.**

Gold may shine, but salt preserves.

The salt industry in this region has become a massive operation, exporting vast quantities of this highly valued resource.

Fields of salt shine under the sun, like white gold, filling amphorae destined for distant markets and ensuring that this mineral reaches every corner of the empire. The salt extracted from here is prosperity itself. Whether it’s seasoning a feast or preserving food for winter, salt from this region fortifies both the body and our treasury, proving that the smallest mineral can be the pillar on which a powerful and wealthy nation can stand.

_Wording varies by culture: 4 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 14,400 denarii |
| Build time | 8 turns |
| Minimum settlement | city |

**What it does**

- +3 trade income
- +1 population growth
- -2 public order (happiness) _(player only)_

<details>
<summary>Show 3 effects that apply only in the circumstances shown</summary>

- +6 taxable income — only when `not slave_trade_building_supply`
- +10 taxable income — only when `slave_trade_building_supply`
- -2 public order (happiness) — only when `not is_player and building_present_min_level salt_production salt_supply`

</details>


<details>
<summary>What the shorthands in those conditions stand for (1)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `slave_trade_building_supply` | `resource slave_trade or hidden_resource slave_supply_built factionwide` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
