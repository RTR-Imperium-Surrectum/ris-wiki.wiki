# Region Information

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

A single-level building: there is nothing to upgrade it into.

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.

## Region Information Scroll

![Region Information Scroll](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__region_base.png)

**A comprehensive record of regional characteristics and available local troops based on government type.**

This comprehensive administrative document catalogs all regional particularities, scripted mechanics and available Area of Recruitment units within the province.

Carefully maintained by your skilled scribes, the region information scroll is an essential reference for governors to understand local resources, special conditions, and military recruitment possibilities.

When your faction controls regions with local AOR units, these forces can be recruited as factional units regardless of the established government type.

However, access to pure AOR units varies according to administrative structure: Dependency status allows recruitment of all tiers including elite AOR units, Indirect Rule grants access up to tier 3 AOR units, Direct Rule permits up to tier 2 AOR units, while Homeland Government provides no access to local AOR forces, relying instead on standard factional units.

| | |
|---|---|
| Cost | 100 denarii |
| Build time | 1 turn |
| Minimum settlement | town |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and nobuilding`

</details>

**What it does**

- +75 taxable income at every settlement size _(player only)_
- Empire Size I: One settlement
- Empire Size II: 2 to 4 regions
- Empire Size III: 5 to 8 regions
- Empire Size IV: 9 to 15 regions
- Empire Size V: 16 to 29 regions
- Empire Size VI: 30 to 50 regions
- Empire Size VII: 51 to 100 regions
- Empire Size VIII: 101 to 200 regions
- Empire Size IX: 201 to 400 regions
- Empire Size X: 401 or more regions
- +100 taxable income at every settlement size _(AI only — does not apply to you)_

<details>
<summary>Show 215 effects that apply only in the circumstances shown</summary>

- -5 taxable income — only when `hidden_resource undersiege1`
- -5 trade income — only when `hidden_resource undersiege1`
- trade level -10 — only when `hidden_resource undersiege1`
- -5 population growth — only when `hidden_resource undersiege1`
- -5 taxable income — only when `hidden_resource undersiege2`
- -5 population growth — only when `hidden_resource undersiege2`
- -5 taxable income — only when `hidden_resource undersiege3`
- -5 population growth — only when `hidden_resource undersiege3`
- -5 taxable income — only when `hidden_resource undersiege4`
- -5 population growth — only when `hidden_resource undersiege4`
- -5 taxable income — only when `hidden_resource undersiege5`
- -5 population growth — only when `hidden_resource undersiege5`
- -5 taxable income — only when `hidden_resource undersiege6`
- -5 population growth — only when `hidden_resource undersiege6`
- -10 trade income — only when `hidden_resource blockaded`
- -10 trade income — only when `hidden_resource blockaded`
- -5 population growth — only when `hidden_resource blockaded`
- +75 taxable income — only when `size2 and hidden_resource capital and not is_player`
- +15 taxable income — only when `size2 and not hidden_resource capital and not is_player`
- +65 taxable income — only when `size2 and hidden_resource capital and is_player`
- +10 taxable income — only when `size2 and not no_other_government and not hidden_resource capital and is_player`
- -2 trade income — only when `size2 and building_present_min_level core_building governors_palace`
- -1 trade income — only when `size2 and not building_present_min_level core_building governors_palace`
- +50 taxable income — only when `size3 and hidden_resource capital and not is_player`
- +10 taxable income — only when `size3 and not hidden_resource capital and not is_player`
- +40 taxable income — only when `size3 and hidden_resource capital and is_player`
- +5 taxable income — only when `size3 and not no_other_government and not hidden_resource capital and is_player`
- -3 trade income — only when `size3 and building_present_min_level core_building governors_palace`
- -1 trade income — only when `size3 and not building_present_min_level core_building governors_palace`
- +2 public order (law) — only when `size3 and not building_present_min_level core_building governors_palace`
- -3 public order (happiness) — only when `size3 and not building_present_min_level core_building governors_palace`
- +1 public order (law) — only when `size3 and building_present_min_level core_building governors_palace`
- -3 public order (happiness) — only when `size3 and building_present_min_level core_building governors_palace`
- +50 taxable income — only when `size4 and hidden_resource capital and not is_player`
- +5 taxable income — only when `size4 and not hidden_resource capital and not is_player`
- +50 taxable income — only when `size4 and hidden_resource capital and is_player`
- -3 trade income — only when `size4 and building_present_min_level core_building governors_palace`
- -1 trade income — only when `size4 and not building_present_min_level core_building governors_palace`
- +3 public order (law) — only when `size4 and not building_present_min_level core_building governors_palace`
- -4 public order (happiness) — only when `size4 and not building_present_min_level core_building governors_palace`
- +2 public order (law) — only when `size4 and building_present_min_level core_building governors_palace`
- -4 public order (happiness) — only when `size4 and building_present_min_level core_building governors_palace`
- +50 taxable income — only when `size5 and hidden_resource capital and not is_player`
- -5 taxable income — only when `size5 and not hidden_resource capital and not is_player`
- +40 taxable income — only when `size5 and hidden_resource capital and is_player`
- -10 taxable income — only when `size5 and not no_other_government and not hidden_resource capital and is_player`
- -3 trade income — only when `size5 and building_present_min_level core_building governors_palace`
- -1 trade income — only when `size5 and not building_present_min_level core_building governors_palace`
- +4 public order (law) — only when `size5 and not building_present_min_level core_building governors_palace`
- -5 public order (happiness) — only when `size5 and not building_present_min_level core_building governors_palace`
- +3 public order (law) — only when `size5 and building_present_min_level core_building governors_palace`
- -5 public order (happiness) — only when `size5 and building_present_min_level core_building governors_palace`
- +50 taxable income — only when `size6 and hidden_resource capital and not is_player`
- -15 taxable income — only when `size6 and not hidden_resource capital and not is_player`
- +30 taxable income — only when `size6 and hidden_resource capital and is_player`
- -20 taxable income — only when `size6 and not hidden_resource capital and is_player`
- -4 trade income — only when `size6 and building_present_min_level core_building governors_palace`
- -1 trade income — only when `size6 and not building_present_min_level core_building governors_palace`
- +4 public order (law) — only when `size6 and not building_present_min_level core_building governors_palace`
- -5 public order (happiness) — only when `size6 and not building_present_min_level core_building governors_palace`
- +3 public order (law) — only when `size6 and building_present_min_level core_building governors_palace`
- -5 public order (happiness) — only when `size6 and building_present_min_level core_building governors_palace`
- +50 taxable income — only when `size7 and hidden_resource capital and not is_player`
- -25 taxable income — only when `size7 and not hidden_resource capital and not is_player`
- +25 taxable income — only when `size7 and hidden_resource capital and is_player`
- -30 taxable income — only when `size7 and not no_other_government and not hidden_resource capital and is_player`
- -4 trade income — only when `size7 and building_present_min_level core_building governors_palace`
- -1 trade income — only when `size7 and not building_present_min_level core_building governors_palace`
- +5 public order (law) — only when `size7 and not building_present_min_level core_building governors_palace`
- -7 public order (happiness) — only when `size7 and not building_present_min_level core_building governors_palace`
- +4 public order (law) — only when `size7 and building_present_min_level core_building governors_palace`
- -7 public order (happiness) — only when `size7 and building_present_min_level core_building governors_palace`
- +40 taxable income — only when `size8 and hidden_resource capital and not is_player`
- -35 taxable income — only when `size8 and not hidden_resource capital and not is_player`
- +20 taxable income — only when `size8 and hidden_resource capital and is_player`
- -40 taxable income — only when `size8 and not no_other_government and not hidden_resource capital and is_player`
- -5 trade income — only when `size8 and building_present_min_level core_building governors_palace`
- -1 trade income — only when `size8 and not building_present_min_level core_building governors_palace`
- +6 public order (law) — only when `size8 and not building_present_min_level core_building governors_palace`
- -7 public order (happiness) — only when `size8 and not building_present_min_level core_building governors_palace`
- +5 public order (law) — only when `size8 and building_present_min_level core_building governors_palace`
- -7 public order (happiness) — only when `size8 and building_present_min_level core_building governors_palace`
- +50 taxable income — only when `size9 and hidden_resource capital and not is_player`
- -45 taxable income — only when `size9 and not hidden_resource capital and not is_player`
- +15 taxable income — only when `size9 and hidden_resource capital and is_player`
- -50 taxable income — only when `size9 and not no_other_government and not hidden_resource capital and is_player`
- -5 trade income — only when `size9 and building_present_min_level core_building governors_palace`
- -1 trade income — only when `size9 and not building_present_min_level core_building governors_palace`
- +6 public order (law) — only when `size9 and not building_present_min_level core_building governors_palace`
- -8 public order (happiness) — only when `size9 and not building_present_min_level core_building governors_palace`
- +5 public order (law) — only when `size9 and not building_present_min_level core_building governors_palace`
- -8 public order (happiness) — only when `size9 and not building_present_min_level core_building governors_palace`
- +50 taxable income — only when `size10 and hidden_resource capital and not is_player`
- -55 taxable income — only when `size10 and not hidden_resource capital and not is_player`
- +20 taxable income — only when `size10 and hidden_resource capital and is_player`
- -60 taxable income — only when `size10 and not no_other_government and not hidden_resource capital and is_player`
- -6 trade income — only when `size10 and building_present_min_level core_building governors_palace`
- -1 trade income — only when `size10 and not building_present_min_level core_building governors_palace`
- +6 public order (law) — only when `size10 and not building_present_min_level core_building governors_palace`
- -8 public order (happiness) — only when `size10 and not building_present_min_level core_building governors_palace`
- +5 public order (law) — only when `size10 and building_present_min_level core_building governors_palace`
- -8 public order (happiness) — only when `size10 and building_present_min_level core_building governors_palace`
- +5 taxable income — only when `factions { romans_julii, roman_rebels_1, roman_rebels_2, parni, carthage, aetolia, achaea, pontus, } and not is_player and size1`
- recruits gain 1 experience — only when `factions { romans_julii, roman_rebels_1, roman_rebels_2, parni, carthage, aetolia, achaea, pontus, } and not is_player and size1`
- extra construction points 1 — only when `factions { romans_julii, roman_rebels_1, roman_rebels_2, parni, carthage, aetolia, achaea, pontus, } and not is_player and size1`
- +4 taxable income — only when `factions { romans_julii, roman_rebels_1, roman_rebels_2, parni, carthage, aetolia, achaea, pontus, } and not is_player and size2`
- recruits gain 1 experience — only when `factions { romans_julii, roman_rebels_1, roman_rebels_2, parni, carthage, aetolia, achaea, pontus, } and not is_player and size2`
- extra construction points 1 — only when `factions { romans_julii, roman_rebels_1, roman_rebels_2, parni, carthage, aetolia, achaea, pontus, } and not is_player and size2`
- +3 taxable income — only when `factions { romans_julii, roman_rebels_1, roman_rebels_2, parni, carthage, aetolia, achaea, pontus, } and not is_player and size3`
- recruits gain 1 experience — only when `factions { romans_julii, roman_rebels_1, roman_rebels_2, parni, carthage, aetolia, achaea, pontus, } and not is_player and size3`
- extra construction points 1 — only when `factions { romans_julii, roman_rebels_1, roman_rebels_2, parni, carthage, aetolia, achaea, pontus, } and not is_player and size3`
- +2 taxable income — only when `factions { romans_julii, roman_rebels_1, roman_rebels_2, parni, carthage, aetolia, achaea, pontus, } and not is_player and size4`
- recruits gain 1 experience — only when `factions { romans_julii, roman_rebels_1, roman_rebels_2, parni, carthage, aetolia, achaea, pontus, } and not is_player and size4`
- extra construction points 1 — only when `factions { romans_julii, roman_rebels_1, roman_rebels_2, parni, carthage, aetolia, achaea, pontus, } and not is_player and size4`
- +1 taxable income — only when `factions { romans_julii, roman_rebels_1, roman_rebels_2, parni, carthage, aetolia, achaea, pontus, } and not is_player and size5`
- recruits gain 1 experience — only when `factions { romans_julii, roman_rebels_1, roman_rebels_2, parni, carthage, aetolia, achaea, pontus, } and not is_player and size5`
- extra construction points 1 — only when `factions { romans_julii, roman_rebels_1, roman_rebels_2, parni, carthage, aetolia, achaea, pontus, } and not is_player and size5`
- construction time bonus military 25 — only when `not is_player and hidden_resource ai_start1`
- construction cost bonus military 25 — only when `not is_player and hidden_resource ai_start1`
- construction time bonus military 25 — only when `not is_player and hidden_resource ai_start2`
- construction cost bonus military 25 — only when `not is_player and hidden_resource ai_start2`
- construction time bonus military 25 — only when `not is_player and hidden_resource ai_start3`
- construction cost bonus military 25 — only when `not is_player and hidden_resource ai_start3`
- +10 taxable income — only when `homeland and not is_player`
- recruits gain 1 experience — only when `homeland and not is_player`
- -2 public order (happiness) — only when `not homeland and not is_player`
- -5 taxable income — only when `not homeland and not is_player`
- +5 taxable income — only when `not is_player and not homeland`
- +1 trade income — only when `not is_player and not homeland`
- -1 public order (happiness) — only when `not is_player and not homeland`
- -150 taxable income — only when `no_gov_built and is_player and no_other_government`
- -15 trade income — only when `no_gov_built and is_player and no_other_government`
- This region is part of your people's ancestral homeland — only when `homeland`
- +2 population growth — only when `hidden_resource capital and hidden_resource olive_supply_built factionwide`
- construction cost bonus other +10 — only when `hidden_resource capital and hidden_resource marble_supply_built factionwide`
- extra construction points 1 — only when `hidden_resource capital and hidden_resource stone_supply_built factionwide`
- -10 taxable income — only when `hidden_resource capital and hidden_resource stone_supply_built factionwide`
- +2 population health — only when `hidden_resource capital and hidden_resource honey_supply_built factionwide`
- +2 trade income — only when `hidden_resource capital and hidden_resource jewelry_supply_built factionwide`
- +2 trade income — only when `hidden_resource capital and hidden_resource spices_supply_built factionwide`
- -2 population growth — only when `hidden_resource wetlands`
- -2 public order (happiness) — only when `hidden_resource wetlands`
- -1 public order (law) — only when `hidden_resource hills or hidden_resource mountain_valley or hidden_resource forest or hidden_resource karst_terrain`
- -2 public order (law) — only when `hidden_resource steppe`
- -4 public order (law) — only when `hidden_resource mountains or hidden_resource desert`
- construction time bonus military -40 — only when `extreme_cold`
- construction time bonus religious -40 — only when `extreme_cold`
- construction time bonus defensive -40 — only when `extreme_cold`
- construction time bonus other -40 — only when `extreme_cold`
- construction time bonus military -20 — only when `not_extreme_cold and hidden_resource desert or hidden_resource mountains or hidden_resource wetlands`
- construction time bonus religious -20 — only when `not_extreme_cold and hidden_resource desert or hidden_resource mountains or hidden_resource wetlands`
- construction time bonus defensive -20 — only when `not_extreme_cold and hidden_resource desert or hidden_resource mountains or hidden_resource wetlands`
- construction time bonus other -20 — only when `not_extreme_cold and hidden_resource desert or hidden_resource mountains or hidden_resource wetlands`
- Terrain: Hills (-5% law) — only when `hidden_resource hills`
- Terrain: Mountain valley (-5% law) — only when `hidden_resource mountain_valley`
- Terrain: Grassland — only when `hidden_resource grassland`
- Terrain: River valley — only when `hidden_resource river_valley`
- Terrain: Mountains (-20% law and +20% constr. time) — only when `hidden_resource mountains`
- Terrain: Desert (-20% law and +20% constr. time) — only when `hidden_resource desert`
- Terrain: Plateau — only when `hidden_resource plateau`
- Terrain: Forest (-5% law) — only when `hidden_resource forest`
- Terrain: Floodplains — only when `hidden_resource floodplains_delta`
- Terrain: Small islands/Rocky coast — only when `hidden_resource small_islands_and_rocky_coast`
- Terrain: Wetlands (-2 health and +20% constr. time) — only when `hidden_resource wetlands`
- Terrain: Steppe (-10% law) — only when `hidden_resource steppe`
- Terrain: Karst terrain (-5% law) — only when `hidden_resource karst_terrain`
- Climate: Mediterranean — only when `hidden_resource mediterranean`
- Climate: Continental — only when `hidden_resource continental`
- Climate: Oceanic — only when `hidden_resource oceanic`
- Climate: Arid — only when `hidden_resource arid`
- Climate: Cold semi-arid — only when `hidden_resource cold_semi_arid`
- Climate: Hot semi-arid — only when `hidden_resource hot_semi_arid`
- Climate: Dry sub-tropical — only when `hidden_resource dry_sub_tropical`
- Climate: Humid sub-tropical — only when `hidden_resource humid_sub_tropical`
- Climate: Temperate — only when `hidden_resource temperate`
- Climate: Monsoon — only when `hidden_resource monsoon`
- Climate: Alpine (buildings disabled in winter, +20% constr. time) — only when `hidden_resource alpine`
- Climate: Sub-artic (buildings disabled in winter, +20% constr. time) — only when `hidden_resource sub_artic`
- Climate: Tropical — only when `hidden_resource tropical`
- Natural harbour level: Shipwright (tier 2) — only when `hidden_resource base_port_level_2`
- Natural harbour level: Trade Port (tier 1) — only when `hidden_resource base_port_level_1`
- Natural harbour level: Dockyard (tier 3) — only when `hidden_resource base_port_level_3`
- Natural harbour level: No sea port — only when `hidden_resource base_port_level_0`
- Navigable river: This region can build riverports — only when `hidden_resource rivertrade`
- Watersource: River(s) — only when `hidden_resource irrigation_river`
- Watersource: Spring(s) — only when `hidden_resource irrigation_springs`
- Watersource: Lake(s) — only when `hidden_resource irrigation_lake`
- Watersource: Aquifer(s) — only when `hidden_resource irrigation_aquifer`
- Watersource: Oasis — only when `hidden_resource irrigation_oasis`
- -1 population growth — only when `hidden_resource farm1`
- -2 population growth — only when `hidden_resource farm2`
- -3 population growth — only when `hidden_resource farm3`
- -4 population growth — only when `hidden_resource farm4`
- -5 population growth — only when `hidden_resource farm5`
- -6 population growth — only when `hidden_resource farm6`
- -7 population growth — only when `hidden_resource farm7`
- -8 population growth — only when `hidden_resource farm8`
- -9 population growth — only when `hidden_resource farm9`
- -10 population growth — only when `hidden_resource farm10`
- -11 population growth — only when `hidden_resource farm11`
- -12 population growth — only when `hidden_resource farm12`
- -13 population growth — only when `hidden_resource farm13`
- -14 population growth — only when `hidden_resource farm14`
- +2 population growth — only when `not building_present core_building`
- +1 population growth — only when `not is_player and homeland and size1 or size2 or size3`
- +1 population growth — only when `not is_player and hidden_resource capital and not homeland and size1 or size2 or size3`
- +2 population growth — only when `not is_player and homeland and size4 or size5 or size6`
- +2 population growth — only when `not is_player and hidden_resource capital and not homeland and size4 or size5 or size6`
- +3 population growth — only when `not is_player and homeland and size7 or size8 or size9 or size10`
- +3 population growth — only when `not is_player and hidden_resource capital and not homeland and size7 or size8 or size9 or size10`
- +1 population growth — only when `not building_present_min_level core_building governors_villa`
- -1 population growth — only when `building_present_min_level core_building governors_villa and not building_present_min_level core_building governors_palace`
- -2 population growth — only when `building_present_min_level core_building governors_palace and not building_present_min_level core_building proconsuls_palace`
- -4 population growth — only when `building_present_min_level core_building proconsuls_palace and not building_present_min_level core_building imperial_palace`
- -5 population growth — only when `building_present_min_level core_building imperial_palace`

</details>

**Religious belief** — spreads 51 beliefs, by how much depending on what the region already believes.

<details>
<summary>Show the 51 beliefs</summary>

- Aeolian +2 to +16
- Arab +2 to +16
- Arcadian +2 to +16
- Armenian +2 to +16
- Assyrian +2 to +16
- Baltic +2 to +16
- Bithynian +2 to +16
- Bosporan +2 to +16
- Cappadocian +2 to +16
- Carian +2 to +16
- Caucasian +2 to +16
- Celtic +2 to +16
- Cilician +2 to +16
- Cypriot Greek +2 to +8
- Dardanian +2 to +16
- delmato_pannonian (no name in the text files) +2 to +16
- Dorian +2 to +16
- Egyptian +2 to +16
- Epirote +2 to +16
- Ethiopian +2 to +16
- Germanic +2 to +16
- Greco-Bactrian +2 to +16
- Iberian +2 to +16
- Illyrian +2 to +16
- Indian +2 to +16
- Indo-Greek +2 to +8
- Ionian +2 to +16
- Iranian +2 to +16
- Isaurian +2 to +8
- Italic +2 to +16
- Judaean +2 to +16
- Liburnian +2 to +16
- Libyan +2 to +16
- Lycaonian +2 to +8
- Lycian +2 to +16
- Lydian +2 to +8
- Macedonian +2 to +16
- Mesopotamian +2 to +16
- Mysian +2 to +8
- Northwest Greek +2 to +16
- Paeonian +2 to +16
- Pamphylian +2 to +8
- Pamphylian Greek +2 to +8
- Paphlagonian +2 to +16
- Phoenician +2 to +16
- Phrygian +2 to +8
- Pisidian +2 to +16
- Scythian +2 to +16
- Thracian +2 to +16
- Triballian +2 to +16
- Venetic +2 to +16

</details>

**Recruitment** — unlocks 449 units. Which of them you can actually raise depends on your faction, your government and the region, exactly as the game files state it.

<details>
<summary>Show the 449 units</summary>

- Achaian Hoplites
- Achaian Peltasts
- Achaian Slingers
- Achaian Thorakitai
- Achaian Xystophoroi
- Achaian Xystophoroi (Reformed)
- Aeduan Cavalry
- Aestian Clubmen
- Agrianian Archers
- Agrianian Infantry
- Aitolian Cavalry
- Aitolian Hoplites
- Aitolian Peltasts
- Aitolian Prodromoi
- Aitolian Slingers
- Aitolian Thorakitai
- Aitolian Thureophoroi
- Akarnanian Hoplites
- Akarnanian Slingers
- Akontistai
- Alabandian Aspidophoroi
- Alanic Horse Archers
- Albanian Cataphracts
- Allobrogian Infantry
- Ambrakiote Phalangites
- Ankonitan Archers
- Ankonitan Hoplites
- Arab Archers
- Arab Camel Archers
- Arab Camel Warriors
- Arab Infantry
- Arab Levy Spearmen
- Arab Skirmishers
- Arab Slingers
- Arab Spearmen
- Arab Warriors
- Arabian Archers
- Arcadian Peltasts
- Armenian Cavalry
- Armenian Hoplites
- Armenian Horse Archers
- Armenian Noble Archers
- Armenian Thureophoroi
- Arvernian Elite Skirmisher
- Arvernian Heavy Spearmen
- Asascenian Cavalry
- Asian Archers
- Asian Light Spearmen
- Asian Skirmishers
- Asian Slingers
- Athamanian Peltasts
- Athenian Epibatai
- Athenian Hoplites
- Athenian Peripoloi
- Athenian Xystophoroi
- Autariatai Nobles
- Autariatai Swordsmen
- Babylonian Horse Archers
- Bactrian Hoplites
- Bactrian Thureophoroi
- Bastarnian Infantry
- Bastarnian Swordsmen
- Belgic Champions
- Belgic Infantry
- Bessian Swordsmen
- Bithynian Cavalry
- Bithynian Epibatai
- Bithynian Hoplites
- Bithynian Noble Cavalry
- Bithynian Thureophoroi Cavalry
- Boii Elite Skirmishers
- Boiotian Hoplites
- Boiotian Thureophoroi
- Bosporan Archers
- Bosporan Hoplites
- Bosporan Thureophoroi
- Brittonic Skirmishers
- Brittonic Slingers
- Brittonic Spearmen
- Brittonic Swordsmen
- Byzantine Epibatai
- Caetrati Cavalry
- Caetrati Infantry
- Caledonian Swordsmen
- Campanian Cavalry
- Campanian Heavy Cavalry
- Campanian Hoplites
- Campanian Javelinmen
- Campanian Thureophoroi
- Cantabrian Cavalry
- Cappadocian Archers
- Cappadocian Cavalry
- Cappadocian Javelinmen
- Cappadocian Levy Spearmen
- Cappadocian Light Cavalry
- Cappadocian Light Infantry
- Cappadocian Skirmisher Cavalry
- Cappadocian Slingers
- Cappadocian Thureophoroi
- Caucasian Hillmen
- Caucasian Slingers
- Celtic Cavalry
- Celtic Heavy Swordsmen
- Celtic Light Cavalry
- Celtic Noble Cavalry
- Celtic Skirmishers
- Celtic Slingers
- Celtic Spearmen
- Celtic Swordsmen
- Chattian Freemen
- Chaucian Fardimen
- Chersonesian Hoplites
- Chian Horophylakes
- Cilician Brigands
- Cilician Cavalry
- Cilician Neocretan Archers
- Cilician Pirates
- Cilician Renowned Pirates
- Cilician Spearmen
- Cilician Thureophoroi
- Cimbrian Naked Spearmen
- Cretan Archers
- Cretan Hoplites
- Cretan Slingers
- Cypriote Tarentine Cavalry
- Dacian Horse Archers
- Dacian Skirmisher Cavalry
- Daesitiates Cavalry
- Daesitiates Footmen
- Dahaean Horse Archers
- Dahaean Noble Cavalry
- Dalmatian Footmen
- Dalmatian Thureophoroi
- Dardanian Light Cavalry
- Dardanian Spearmen
- Deuteroi
- Dii Swordsmen
- Dravidian Warriors
- Egyptian Longspearmen
- Egyptian Skirmishers
- Egyptian Slingers
- Elian Hoplites
- Emporionite Hoplites
- Etennian Hoplites
- Etruscan Elite Swordsmen
- Etruscan Heavy Cavalry
- Etruscan Hoplites
- Etruscan Javelinmen
- Etruscan Lancer Cavalry
- Etruscan Light Swordsmen
- Etruscan Slingers
- Etruscan Spearmen
- Etruscan Thureophoroi
- Euzonoi
- Faliscan Hoplites
- Freemen
- Freemen Cavalry
- Frentani Cavalry
- Galatian Noble Cavalry
- Galatian Skirmishers
- Galatian Slingers
- Galatian Swordsmen
- Galatian Warband
- Galato-Thracian Warband
- Gautic Freemen
- Getic Archers
- Getic Heavy Infantry
- Getic Light Infantry
- Getic Noble Cavalry
- Getic Peltasts
- Getic Slingers
- Gortynian Archers
- Gortynian Hippeis
- Gortynian Hoplites
- Gortynian Thureophoroi
- Greek Archers
- Greek Hoplites
- Greek Peltasts
- Greek Slingers
- Greek Thorakitai
- Harian Night Fighters
- Herakleiote Epibatai
- Herakleiote Hoplites
- Herakleiote Horophylakes
- Histri Axe Cavalry
- Histri Swordsmen
- Hyrkanian Foot Archers
- Hyrkanian Horsemen
- Iapodian Elite Spearmen
- Iapodian Swordsmen
- Iberian Heavy Infantry
- Iberian Noble Cavalry
- Iberian Skirmishers
- Iberian Slingers
- Iberian Tribesmen
- Illyrian Axe Cavalry
- Illyrian Epilektoi
- Illyrian Thureophoroi Cavalry
- Indian Archers
- Indian Cavalry
- Indian Javelinmen
- Indian Levy Spearmen
- Indian Light Cavalry
- Indian Longbowmen
- Indian Peltasts
- Indian Spearmen
- Indian Swordsmen
- Indian War Elephants
- Indo-Greek Hoplites
- Insubrian Infantry
- Ionian Epibatai
- Isaurian Marauders
- Issaian Epibatai
- Issaian Heavy Infantry
- Issaian Hoplites
- Istrian Archers
- Italiote Epibatai
- Italiote Hoplites
- Judaean Spearmen
- Kabylian Lancers
- Karian Heavy Infantry
- Karian Hoplites
- Karian Light Infantry
- Karian Thureophoroi
- Kian Archers
- Kietaian Hillmen
- Knossian Agelai
- Knossian Archers
- Knossian Hippeis
- Knossian Hoplites
- Kushite Axemen
- Kushite Javelinmen
- Kushite Light Cavalry
- Kushite Spearmen
- Kydonian Archers
- Kyrenaian Hoplites
- Kyzikan Aspidophoroi
- Kyzikan Epibatai
- Kyzikan Hoplites
- Labeataean Light Infantry
- Labeataean Thureophoroi
- Latin Cohort
- Latin Equites
- Latin Hastati
- Latin Principes
- Latin Triarii
- Leves
- Liburnian Marines
- Liburnian Pirates
- Liburnian Thureophoroi
- Libyan Light Infantry
- Libyan Phalangites
- Libyan Skirmishers
- Libyan Slingers
- Lucanian Light Swordsmen
- Lycian Archers
- Lycian Drepanophoroi
- Lycian Hoplites
- Lycian Marines
- Lydian Akontistai
- Lydian Hippakontistai
- Lyttian Archers
- Lyttian Hetairoi
- Macedonian Hoplites
- Machairophoroi Cavalry
- Machimoi Archers
- Machimoi Cavalry
- Maeotian Archers
- Maeotian Mounted Archers
- Mariandynian Javelinmen
- Marrucini Spearmen
- Marsi Swordsmen
- Masdyenian Infantry
- Maskat Pirates
- Massagetae Cataphracts
- Massaliote Archers
- Massaliote Epibatai
- Massaliote Hoplites
- Massaliote Thorakitai
- Median Cataphracts
- Median Horse Archers
- Median Light Cavalry
- Median Spearmen
- Mercenary Balearic Slingers
- Messapian Heavy Cavalry
- Messapian Hoplite
- Messapian Javelinmen
- Messapian Lancer Cavalry
- Messapian Light Cavalry
- Messapian Light Spearmen
- Messapian Skirmisher Cavalry
- Messapian Thureophoroi
- Messenian Hoplites
- Milesian Hoplites
- Milesian Horophylakes
- Mixhellenic Archers
- Mysian Archers
- Mysian Cavalry
- Mysian Javelinmen
- Mysian Thureophoroi
- Neocretan Archers
- Northern Illyrian Axemen
- Northern Illyrian Cavalry
- Northern Illyrian Levy
- Northern Illyrian Skirmishers
- Northern Illyrian Spearmen
- Nubian Cavalry
- Nubian Spearmen
- Numidian Archers
- Numidian Cavalry
- Numidian Javelinmen
- Numidian Light Infantry
- Numidian Royal Cavalry
- Numidian Slingers
- Olbiopolite Archers
- Olbiopolite Hoplites
- Oscan Axemen
- Oscan Cavalry
- Oscan Heavy Skirmishers
- Oscan Hoplites
- Oscan Javelinmen
- Oscan Light Cavalry
- Oscan Spearmen
- Oscan Thureophoroi
- Outsider Skirmish Rabble
- Outsider Slinger Rabble
- Paeligni Skirmishers
- Paionian Cavalry
- Pamphylian Heavy Javelinmen
- Pamphylian Hoplites
- Pamphylian Slingers
- Pannonian Cavalry
- Paphlagonian Javelinmen
- Paphlagonian Levy Spearmen
- Paphlagonian Light Cavalry
- Paphlagonian Light Infantry
- Paphlagonian Skirmisher Cavalry
- Paphlagonian Slingers
- Penestae Axemen
- Pergamene Hoplites
- Perrhaibian Cavalry
- Persian Noble Cavalry
- Persian Sparabara
- Persian Spearmen-Archers
- Persian Takabara
- Phrygian Cavalry
- Phrygian Javelinmen
- Phrygian Slingers
- Phrygian Spearmen
- Picentine Heavy Cavalry
- Picentine Heavy Spearmen
- Picentine Light Cavalry
- Picentine Light Spearmen
- Picentine Skirmishers
- Picentine Swordsmen
- Pisidian Javelinmen
- Pisidian Thureophoroi
- Prienian Epilektoi
- Prienian Hippotrophoi
- Prienian Hoplites
- Prodromoi
- Ptolemaic Machairophoroi
- Rhodian Epibatai
- Rhodian Hoplites
- Rhodian Slingers
- Rorarii
- Sabellian Cavalry
- Sabellian Hunters
- Sabellian Slingers
- Sabellian Spearmen
- Salluvian Swordsmen
- Samnite Axemen
- Samnite Hoplites
- Samnite Thureophoroi
- Sardinian Archers
- Scordisci Skirmishers
- Scordisci Swordsmen
- Scordiscian Noble Cavalry
- Scutarii Cavalry
- Scutarii Spearmen
- Scythian Archers
- Scythian Cataphracts
- Scythian Horse Archers
- Scythian Noble Cavalry
- Scythian Royal Infantry
- Scytho-Bosporan Archers
- Scytho-Bosporan Horse Archers
- Scytho-Bosporan Infantry
- Selgian Slingers
- Sicel Peltophoroi
- Sicel Thureophoroi
- Sindian Archers
- Sindian Infantry
- Sindian Mounted Archers
- Sinopian Archers
- Sinopian Epibatai
- Sinopian Epilektoi
- Smyrnaian Ephebes
- Sogdian Heavy Horse Archers
- Southern Illyrian Axemen
- Southern Illyrian Cavalry
- Southern Illyrian Levy
- Southern Illyrian Skirmishers
- Southern Illyrian Spearmen
- Southern Oscan Spearmen
- Spear Warband
- Steppe Archers
- Steppe Axemen
- Steppe Cavalry
- Suebian Freemen Cavalry
- Sugambrian Wolf Warriors
- Sword Warband
- Syracusan Hoplites
- Syracusan Thorakitai
- Syrian Archers
- Tarantine Cavalry
- Taurian Archers
- Taurian Pirates
- Taurian Skirmishers
- Thessalian Cavalry
- Thessalian Peltasts
- Thracian Archers
- Thracian Hillmen
- Thracian Hippakontistai
- Thracian Light Lancers
- Thracian Longspearmen
- Thracian Noble Cavalry
- Thracian Peltasts
- Thracian Peltasts (Reform)
- Thracian Rhomphaiophoroi
- Thracian Sica Cavalry
- Thracian Slingers
- Thureophoroi
- Thureophoroi Cavalry
- Thynoi Clubmen
- Towered Forest Elephants
- Tylisian Heavy Spearmen
- Umbrian Heavy Cavalry
- Umbrian Heavy Spearmen
- Umbrian Hoplites
- Umbrian Light Cavalry
- Umbrian Light Spearmen
- Umbrian Skirmishers
- Umbrian Swordsmen
- Venedic Infantry
- Vestini Axemen
- Volcaean Axemen
- Xystophoroi
- Yuezhi Cataphracts

</details>


<details>
<summary>What the shorthands in those conditions stand for (16)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `extreme_cold` | `hidden_resource sub_artic or hidden_resource alpine` |
| `homeland` | any one of 221 alternatives — too long to quote here |
| `no_gov_built` | `not building_present governmentA and not building_present governmentB and not building_present governmentC and not building_present governmentD` |
| `no_other_government` | `no_building_tagged government queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_extreme_cold` | `not hidden_resource sub_artic and not hidden_resource alpine` |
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

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
