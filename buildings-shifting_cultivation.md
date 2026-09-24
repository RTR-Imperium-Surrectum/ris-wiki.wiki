# Forest Clearance Farming (crops)

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

5 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Slash and Burn (Crops) → Assart Clearings (Crops) → Rotational Grove Fields (Crops) → Lowland Deforestation (Crops) → Reclaimed Woodland Estates (Crops)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__shifting_cultivation_fields.png" alt="" width="56"> | Slash and Burn (Crops) | 1,000 | 2 | town | Assart Clearings (Crops) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__slash_and_burn.png" alt="" width="56"> | Assart Clearings (Crops) | 2,000 | 3 | large town | Rotational Grove Fields (Crops) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__rotational_grove_fields.png" alt="" width="56"> | Rotational Grove Fields (Crops) | 3,000 | 4 | city | Lowland Deforestation (Crops) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__deforestation_efforts.png" alt="" width="56"> | Lowland Deforestation (Crops) | 6,800 | 10 | large city | Reclaimed Woodland Estates (Crops) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__reclaimed_estates.png" alt="" width="56"> | Reclaimed Woodland Estates (Crops) | 9,200 | 12 | huge city | — |

Costs in denarii, build time in turns.

## Slash and Burn (Crops)

![Slash and Burn (Crops)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__shifting_cultivation_fields.png)

**Burning sections of forest to temporarily enrich the soil for farming before moving on**

This community survives in great forests by cutting down some trees, burning them and farming the cleared land. Sadly, this method can exhaust the soil, though it lasts longer in temperate forests. When the soil fails, the village must find a new patch of forest. This prevents formation of true towns and keeps the tribe near subsistence levels, augmented with hunting and gathering. On the bright side, it prevents concentration of farmland ownership, making for a more egalitarian society.

Note: Some levels may have both positive and negative growth modifiers due to modding limitations. All effects apply, so +3 growth and -0.5 growth means +2.5 total growth.

Strategy

Forest Clearance Farming is the growth option for forest regions, comparable to rainfed farming but starting cheaper. Available tiers differ between factions. Factions not adapted to forests get only 2 tiers; forest-adapted factions get tier 3; factions known for deforestation get all 5 tiers (though 4&5 are more expensive). It gains farming bonus (+1 = +80 income & +0.5 growth) with grain resource, sulphur (tiers 3-5), or uniquely with elephants (for Indian forests). Offers trade bonus for forest cash crops (fruits, honey, hemp, medicinal herbs). On tiers 4&5 (deforested), bonus changes to fruits, honey, grapes, hemp, olives, flax. At tiers 4-5, slave trade hub enables a tax bonus.

Availability

Only available in forest terrain regions. Forest regions allow only Forest Clearance Farming and Forest Pastoralism. Not available in sub-arctic and alpine climates.

Limited to: Tier 5: forest

| | |
|---|---|
| Cost | 1,000 denarii |
| Build time | 2 turns |
| Minimum settlement | town |
| Upgrades to | Assart Clearings (Crops) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- the region has the hidden resource `forest`
- the region does not have the hidden resource `sub_artic` and the region does not have the hidden resource `alpine` (`not_extreme_cold`)

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and hidden_resource forest and not_extreme_cold`

</details>

**What it does**

- +1 farming level
- +1 population growth

<details>
<summary>Show 4 effects that apply only in the circumstances shown</summary>

- +1 trade income — only when `resource fruits or resource honey or resource hemp or resource perfumes`
- From tier 2 onwards this line will gain +1 farming due to resources: grain, elephants — only when `resource grain or resource elephants`
- From tier 3 onwards this line will gain +1 farming due to resource: sulphur — only when `sulphur_building_supply and not resource grain and not resource elephants`
- Trade bonus due to resources: fruits, honey, hemp, medicinal herbs&perfumes — only when `resource fruits or resource honey or resource hemp or resource perfumes`

</details>

## Assart Clearings (Crops)

![Assart Clearings (Crops)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__slash_and_burn.png)

**Clearing patches of forest for sustained cultivation and permanent settlement**

Patches in the great forest are carefully chosen for quality soil and flat land to be cleared for sustained cultivation. As people can now stay put, new villages and small towns spring up in these clearings. The growth of such settlements creates a need for more clearings to support them. Where once there were only trees, numerous small openings now appear in the forest with smoke rising above the canopy.

Note: Some levels may have both positive and negative growth modifiers due to modding limitations. All effects apply, so +3 growth and -0.5 growth means +2.5 total growth.

Strategy

Forest Clearance Farming is the growth option for forest regions, comparable to rainfed farming but starting cheaper. Available tiers differ between factions. Factions not adapted to forests get only 2 tiers; forest-adapted factions get tier 3; factions known for deforestation get all 5 tiers (though 4&5 are more expensive). It gains farming bonus (+1 = +80 income & +0.5 growth) with grain resource, sulphur (tiers 3-5), or uniquely with elephants (for Indian forests). Offers trade bonus for forest cash crops (fruits, honey, hemp, medicinal herbs). On tiers 4&5 (deforested), bonus changes to fruits, honey, grapes, hemp, olives, flax. At tiers 4-5, slave trade hub enables a tax bonus.

Availability

Only available in forest terrain regions. Forest regions allow only Forest Clearance Farming and Forest Pastoralism. Not available in sub-arctic and alpine climates.

Limited to: Tier 5: forest

| | |
|---|---|
| Cost | 2,000 denarii |
| Build time | 3 turns |
| Minimum settlement | large town |
| Upgrades to | Rotational Grove Fields (Crops) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- the region has the hidden resource `forest`
- the region does not have the hidden resource `sub_artic` and the region does not have the hidden resource `alpine` (`not_extreme_cold`)

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and hidden_resource forest and not_extreme_cold`

</details>

**What it does**

<details>
<summary>Show 6 effects that apply only in the circumstances shown</summary>

- +2 farming level — only when `not resource grain and not resource elephants`
- +3 farming level — only when `resource grain or resource elephants`
- +1 trade income — only when `resource fruits or resource honey or resource hemp or resource perfumes`
- Additional +1 farming due to resources: grain, elephants — only when `resource grain or resource elephants`
- From tier 3 onwards this line will gain +1 farming due to resource: sulphur — only when `sulphur_building_supply and not resource grain and not resource elephants`
- Trade bonus due to resources: fruits, honey, hemp, medicinal herbs&perfumes — only when `resource fruits or resource honey or resource hemp or resource perfumes`

</details>

## Rotational Grove Fields (Crops)

![Rotational Grove Fields (Crops)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__rotational_grove_fields.png)

**Sustained agriculture in forest clearings combined with rotated use of the remaining woodland**

A significant settlement now relies on regular food from villages in the cleared parts of the forest. Yet the people remain forest people, supplementing grain harvests with hunting and gathering. While parts have been subjected to man's axe, most is carefully preserved and managed so its resources recover before being harvested. The forest surrounding the clearings has become an extension of farm fields, no longer as wild as the forests our fathers walked.

Note: Some levels may have both positive and negative growth modifiers due to modding limitations. All effects apply, so +3 growth and -0.5 growth means +2.5 total growth.

Strategy

Forest Clearance Farming is the growth option for forest regions, comparable to rainfed farming but starting cheaper. Available tiers differ between factions. Factions not adapted to forests get only 2 tiers; forest-adapted factions get tier 3; factions known for deforestation get all 5 tiers (though 4&5 are more expensive). It gains farming bonus (+1 = +80 income & +0.5 growth) with grain resource, sulphur (tiers 3-5), or uniquely with elephants (for Indian forests). Offers trade bonus for forest cash crops (fruits, honey, hemp, medicinal herbs). On tiers 4&5 (deforested), bonus changes to fruits, honey, grapes, hemp, olives, flax. At tiers 4-5, slave trade hub enables a tax bonus.

Availability

Only available in forest terrain regions. Forest regions allow only Forest Clearance Farming and Forest Pastoralism. Not available in sub-arctic and alpine climates.

Limited to: Tier 5: forest

| | |
|---|---|
| Cost | 3,000 denarii |
| Build time | 4 turns |
| Minimum settlement | city |
| Upgrades to | Lowland Deforestation (Crops) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- the region has the hidden resource `forest`
- the region does not have the hidden resource `sub_artic` and the region does not have the hidden resource `alpine` (`not_extreme_cold`)
- `faction_forest_adaptanddeforest_farming`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and hidden_resource forest and not_extreme_cold and faction_forest_adaptanddeforest_farming`

</details>

**What it does**

- -1 population growth _(player only)_

<details>
<summary>Show 6 effects that apply only in the circumstances shown</summary>

- +3 farming level — only when `not resource grain and not sulphur_building_supply and not resource elephants`
- +4 farming level — only when `resource grain or sulphur_building_supply or resource elephants`
- -1 population growth — only when `building_present_min_level shifting_cultivation rotational_grove_fields and not is_player`
- +1 trade income — only when `resource fruits or resource honey or resource hemp or resource perfumes`
- Additional +1 farming due to resources: grain, elephants, sulphur — only when `resource grain or sulphur_building_supply or resource elephants`
- Trade bonus due to resources: fruits, honey, hemp, medicinal herbs&perfumes — only when `resource fruits or resource honey or resource hemp or resource perfumes`

</details>

## Lowland Deforestation (Crops)

![Lowland Deforestation (Crops)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__deforestation_efforts.png)

**Organized, large-scale clearing of forests to create permanent farmland in the lowlying areas.**

As the population has grown, the extensive forests have outlived their usefulness. The separate clearings have been connected so all fertile lowland is now cleared and dedicated to growing food the civilized way. While barbarians may lament the loss of the deep forest they could hide in, the townsfolk and settled farmers rejoice in efforts that will secure their livelihoods for generations.

Note: Some levels may have both positive and negative growth modifiers due to modding limitations. All effects apply, so +3 growth and -0.5 growth means +2.5 total growth.

Strategy

Forest Clearance Farming is the growth option for forest regions, comparable to rainfed farming but starting cheaper. Available tiers differ between factions. Factions not adapted to forests get only 2 tiers; forest-adapted factions get tier 3; factions known for deforestation get all 5 tiers (though 4&5 are more expensive). It gains farming bonus (+1 = +80 income & +0.5 growth) with grain resource, sulphur (tiers 3-5), or uniquely with elephants (for Indian forests). Offers trade bonus for forest cash crops (fruits, honey, hemp, medicinal herbs). On tiers 4&5 (deforested), bonus changes to fruits, honey, grapes, hemp, olives, flax. At tiers 4-5, slave trade hub enables a tax bonus.

Availability

Only available in forest terrain regions. Forest regions allow only Forest Clearance Farming and Forest Pastoralism. Not available in sub-arctic and alpine climates.

Limited to: Tier 5: forest

| | |
|---|---|
| Cost | 6,800 denarii |
| Build time | 10 turns |
| Minimum settlement | large city |
| Upgrades to | Reclaimed Woodland Estates (Crops) |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- the region has the hidden resource `forest`
- the region does not have the hidden resource `sub_artic` and the region does not have the hidden resource `alpine` (`not_extreme_cold`)
- `faction_deforest_farming`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and hidden_resource forest and not_extreme_cold and faction_deforest_farming`

</details>

**What it does**

<details>
<summary>Show 7 effects that apply only in the circumstances shown</summary>

- +5 farming level — only when `not resource grain and not sulphur_building_supply or resource elephants`
- +6 farming level — only when `resource grain or sulphur_building_supply or resource elephants`
- +1 trade income — only when `resource fruits or resource honey or resource wine or resource hemp or resource olive_oil or resource flax`
- +5 taxable income — only when `slave_trade_building_supply`
- Additional +1 farming due to resources: grain, elephants, sulphur — only when `resource grain or sulphur_building_supply or resource elephants`
- Trade bonus due to resources: fruits, honey, hemp, grapes, olives, flax — only when `resource fruits or resource honey or resource wine or resource olive_oil or resource flax`
- Tax bonus is due to local slave trade or factionwide supply — only when `slave_trade_building_supply`

</details>

## Reclaimed Woodland Estates (Crops)

![Reclaimed Woodland Estates (Crops)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__reclaimed_estates.png)

**Vast farming estates built upon permanently cleared forest land.**

The great forests that once stood here have been reduced to mere patches of trees on ridges and outskirts, while great agricultural Latifundia have taken over the landscape. The unstoppable march of civilization has tamed the chaos of the wilderness. Our nobles profit greatly from this advance, as does our state treasury. Where before this landscape could hardly support scattered villages, we now see a surfeit of food being brought to great cities' markets.

Note: Some levels may have both positive and negative growth modifiers due to modding limitations. All effects apply, so +3 growth and -0.5 growth means +2.5 total growth.

Strategy

Forest Clearance Farming is the growth option for forest regions, comparable to rainfed farming but starting cheaper. Available tiers differ between factions. Factions not adapted to forests get only 2 tiers; forest-adapted factions get tier 3; factions known for deforestation get all 5 tiers (though 4&5 are more expensive). It gains farming bonus (+1 = +80 income & +0.5 growth) with grain resource, sulphur (tiers 3-5), or uniquely with elephants (for Indian forests). Offers trade bonus for forest cash crops (fruits, honey, hemp, medicinal herbs). On tiers 4&5 (deforested), bonus changes to fruits, honey, grapes, hemp, olives, flax. At tiers 4-5, slave trade hub enables a tax bonus.

Availability

Only available in forest terrain regions. Forest regions allow only Forest Clearance Farming and Forest Pastoralism. Not available in sub-arctic and alpine climates.

Limited to: Tier 5: forest

_Wording varies by culture: 2 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 9,200 denarii |
| Build time | 12 turns |
| Minimum settlement | huge city |

**Requirements** — all of these must hold before this level can be built.

- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- no building tagged `food` is built or queued here (`no_other_farm`)
- the region has the hidden resource `forest`
- the region does not have the hidden resource `sub_artic` and the region does not have the hidden resource `alpine` (`not_extreme_cold`)
- `faction_deforest_farming`

<details>
<summary>Show the condition as the game files write it</summary>

- `nobuilding and requires_gov and no_other_farm and hidden_resource forest and not_extreme_cold and faction_deforest_farming`

</details>

**What it does**

- -1 population growth _(player only)_
- -2 public order (happiness) _(player only)_

<details>
<summary>Show 9 effects that apply only in the circumstances shown</summary>

- +7 farming level — only when `not resource grain and not sulphur_building_supply or resource elephants`
- +8 farming level — only when `resource grain or sulphur_building_supply or resource elephants`
- -1 population growth — only when `not is_player and building_present_min_level shifting_cultivation reclaimed_estates`
- +2 trade income — only when `resource fruits or resource honey or resource wine or resource hemp or resource olive_oil or resource flax`
- +10 taxable income — only when `slave_trade_building_supply`
- -2 public order (happiness) — only when `not is_player and building_present_min_level shifting_cultivation reclaimed_estates`
- Additional +1 farming due to resources: grain, elephants, sulphur — only when `resource grain or sulphur_building_supply or resource elephants`
- Trade bonus due to resources: fruits, honey, hemp, grapes, olives, flax — only when `resource fruits or resource honey or resource wine or resource hemp or resource olive_oil or resource flax`
- Tax bonus is due to local slave trade or factionwide supply — only when `slave_trade_building_supply`

</details>


<details>
<summary>What the shorthands in those conditions stand for (8)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `faction_deforest_farming` | `factions { armenia, colchians, iberians, sophene, commagene, acarnania, achaea, acragas, aetolia, argos, athens, boeotia, bosporan, byzantium, chersonesus, chios, cius, elis, emporion, gortyn, heraclea_pontica, issa, knossos, kydonia, lyttos, massalia, messene, miletus, olbia, pentapolis, priene, rhodes, selge, sinope, sparta, syracuse, taras, thessaly, sarsinates, trapezus, histria, cyzicus, antigonid, bactria, cyrene, epirus, lysiad, megalopolis, pergamon, ptolemaic, seleucid, ptolemaic_rebels, seleucid_rebels, seleucid_rebels2, arse, volsinii, capua, arados, tyre, sidon, chorasmia, carthage, gades, roman, romans_julii, roman_rebels_1, roman_rebels_2, roman_senate, }` |
| `faction_forest_adaptanddeforest_farming` | `factions { caledonii, brigantes, iverni, anartes, costoboci, buri, teurisci, aedui, belgae, boii, insubres, scordisci, tylis, volcae, apuani, ingauni, veneti_gallia, bituriges, osismii, senones, sequani, sotiates, aulerci, nervii, cadurci, volcae_gallia, arverni, chatti, cimbri, lugii, suebi, helvetii, vindelici, frisii, ubii, usipetes, tencteri, eburones, treveri, sugambri, chauci, cherusci, gauts, bastarnae, langobardi, marcomanni, quadi, hermunduri, venedae, ambrones, lusitani, astures, basti, arevaci, vaccaei, vettones, cantabri, celtici, gallaeci, ilergetes, lacetani, vascones, iapodes, delmatae, daesitiates, dardania, mauryan, indians, picentes, samnites, lucanians, corsi, sardinians, siraces, armenia, colchians, iberians, sophene, commagene, acarnania, achaea, acragas, aetolia, argos, athens, boeotia, bosporan, byzantium, chersonesus, chios, cius, elis, emporion, gortyn, heraclea_pontica, issa, knossos, kydonia, lyttos, massalia, messene, miletus, olbia, pentapolis, priene, rhodes, selge, sinope, sparta, syracuse, taras, thessaly, trapezus, sarsinates, histria, cyzicus, antigonid, bactria, cyrene, epirus, lysiad, megalopolis, pergamon, ptolemaic, seleucid, ptolemaic_rebels, seleucid_rebels, seleucid_rebels2, arse, volsinii, capua, arados, tyre, sidon, chorasmia, carthage, gades, roman, romans_julii, roman_rebels_1, roman_rebels_2, roman_senate, }` |
| `no_other_farm` | `no_building_tagged food queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_extreme_cold` | `not hidden_resource sub_artic and not hidden_resource alpine` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |
| `slave_trade_building_supply` | `resource slave_trade or hidden_resource slave_supply_built factionwide` |
| `sulphur_building_supply` | `hidden_resource sulphur_supply_built factionwide` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
