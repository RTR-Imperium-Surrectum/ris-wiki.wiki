# Mast Pasturing (Adaptive husbandry) chain

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Mast Pasturing (Adaptive husbandry) → Forest Gardening (Adaptive husbandry) → Managed Woodland Pastures (Adaptive husbandry)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__farms.png" alt="" width="28"> | Mast Pasturing (Adaptive husbandry) | 800 | 1 | town | Forest Gardening (Adaptive husbandry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__farms_1.png" alt="" width="28"> | Forest Gardening (Adaptive husbandry) | 1,600 | 3 | large town | Managed Woodland Pastures (Adaptive husbandry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__farms_2.png" alt="" width="28"> | Managed Woodland Pastures (Adaptive husbandry) | 2,400 | 4 | city | — |

Costs in denarii, build time in turns.

## Mast Pasturing (Adaptive husbandry)

![Mast Pasturing (Adaptive husbandry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__farms.png)

_The game ships no picture of its own for this level and shows the Farms picture instead._

**Allowing livestock to graze freely within the forest**

Forests naturally support much animal life so it is no surprise that some domesticed animals can pretty much take care of themselves when let loose in the woods. Pigs especially do very well feeding on acorns and other nuts which gives their meat an excellent quality. As these herds require little supervision apart from guarding against predators the herdsmen may spend part of their time hunting and gathering the bounty of the forest. With the hunting of predators for their pelts truly killing two birds with one stone.

Forest pastoralism is available here because this is a forest region.

Note on the effects

Some levels of this building chain might have both positive and negative growth modifiers on the same building, this is due to a modding limitation. In these cases, all effects apply. So if it says +3 growth and -0.5 growth, your total growth is +2.5. Tip: put any building in the building queue (and only that one) and look at the 'Settlement income' and 'Settlement details' tabs to see its complete effects highlighted in green and red.

| | |
|---|---|
| Cost | 800 denarii |
| Build time | 1 turn |
| Minimum settlement | town |
| Upgrades to | Forest Gardening (Adaptive husbandry) |

**What it does**

- -2 population growth _(player only)_

<details>
<summary>Show 4 effects that apply only in the circumstances shown</summary>

- +3 farming level — only when `not resource livestock and not resource elephants`
- +4 farming level — only when `resource livestock or resource elephants`
- -2 population growth — only when `not is_player and building_present_min_level forest_pastoralism forest_grazing`
- +1 trade income — only when `forest_trade_animals`

</details>

## Forest Gardening (Adaptive husbandry)

![Forest Gardening (Adaptive husbandry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__farms_1.png)

_The game ships no picture of its own for this level and shows the Farms+1 picture instead._

**Managing specific areas within the forest as fruit groves and pastures**

As the pastoralists of this forest region have gained an unprecedented understanding of the forest and the interplay between plants and animals and how to utilize this to their advantage they have begun to intersperse planted fruit and nut trees in the natural forest enviroment both to broaden the community's access to different food sources but also to improve the diets of their flocks who shift through the underbrush in search of the husks, leaves and prematurely fallen fruits of these trees.

Forest pastoralism is available here because this is a forest region.

Note on the effects

Some levels of this building chain might have both positive and negative growth modifiers on the same building, this is due to a modding limitation. In these cases, all effects apply. So if it says +3 growth and -0.5 growth, your total growth is +2.5. Tip: put any building in the building queue (and only that one) and look at the 'Settlement income' and 'Settlement details' tabs to see its complete effects highlighted in green and red.

| | |
|---|---|
| Cost | 1,600 denarii |
| Build time | 3 turns |
| Minimum settlement | large town |
| Upgrades to | Managed Woodland Pastures (Adaptive husbandry) |

**What it does**

- -2 population growth _(player only)_

<details>
<summary>Show 6 effects that apply only in the circumstances shown</summary>

- +4 farming level — only when `not resource livestock and not resource elephants`
- +5 farming level — only when `resource livestock or resource elephants`
- -2 population growth — only when `not is_player and building_present_min_level forest_pastoralism managed_forest_pastures`
- +1 trade income — only when `salt_building_supply and not forest_trade_animals`
- +1 trade income — only when `not salt_building_supply and forest_trade_animals`
- +2 trade income — only when `salt_building_supply and forest_trade_animals`

</details>

## Managed Woodland Pastures (Adaptive husbandry)

![Managed Woodland Pastures (Adaptive husbandry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__farms_2.png)

_The game ships no picture of its own for this level and shows the Farms+2 picture instead._

**The most advanced form of adaptive, forest-based animal husbandry**

Walking these woods it may not at first become apparent that this green landscape is in fact a product of agriculture and of an imense and sustained effort. This effort has not only the aim of feeding the local towns but also of maintaining the forest itself so that it can provide for generations to come. Resources are allowed to recover before they are harvested again and various different fruits, nuts, honey, vegetables and grains are collected from small plots that form part of the woodland fabric. The herds are moved around regularly while harmfull plants and animals are carefully removed.

Forest pastoralism is available here because this is a forest region.

Note on the effects

Some levels of this building chain might have both positive and negative growth modifiers on the same building, this is due to a modding limitation. In these cases, all effects apply. So if it says +3 growth and -0.5 growth, your total growth is +2.5. Tip: put any building in the building queue (and only that one) and look at the 'Settlement income' and 'Settlement details' tabs to see its complete effects highlighted in green and red.

| | |
|---|---|
| Cost | 2,400 denarii |
| Build time | 4 turns |
| Minimum settlement | city |

**What it does**

- -5 population growth _(player only)_

<details>
<summary>Show 6 effects that apply only in the circumstances shown</summary>

- +7 farming level — only when `not resource livestock and not resource elephants`
- +8 farming level — only when `resource livestock or resource elephants`
- -5 population growth — only when `not is_player and building_present_min_level forest_pastoralism expanded_forest_pastures`
- +1 trade income — only when `salt_building_supply and not forest_trade_animals`
- +1 trade income — only when `not salt_building_supply and forest_trade_animals`
- +2 trade income — only when `salt_building_supply and forest_trade_animals`

</details>


<details>
<summary>What the shorthands in those conditions stand for (2)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `forest_trade_animals` | `resource livestock or resource sheep or resource honey or resource wild_animals` |
| `salt_building_supply` | `resource salt or hidden_resource salt_supply_built factionwide` |

</details>

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
