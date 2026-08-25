# Trade goods

[← all regions](/Tarnholm/ris-wiki/wiki/regions) · [region tag reference](/Tarnholm/ris-wiki/wiki/tags) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

A trade good is a resource placed on the campaign map at a fixed spot. Whoever holds the
region around it has it, and it does three things: it is worth trade income, it may let the
settlement build something, and it may let the region raise troops nobody else can.

RIS declares **46** of them. 42 are placed on the map — 5,547 markers
in total, and between them they reach **every one of the 1,311 regions**, because
one of them is on all of them. The other 4 are declared but placed nowhere at all.

5 have nothing in the mod conditioned on
them: [Slaves](/Tarnholm/ris-wiki/wiki/goods-slaves), [Textiles](/Tarnholm/ris-wiki/wiki/goods-textiles), [Village](/Tarnholm/ris-wiki/wiki/goods-villages), [Old Shipwreck](/Tarnholm/ris-wiki/wiki/goods-shipwrecks), [Aqueduct](/Tarnholm/ris-wiki/wiki/goods-aqueduct). That is a finding, not a gap —
each of those pages says which other files were searched before the claim was made.

<details>
<summary>Where these answers come from, and what an unestablished effect means</summary>

What a good **does** is read off the clauses the mod conditions on it — a requirement on a building level, on a numeric effect, or on a recruitment line, including the ones reached through the building file's own aliases. Negated clauses count: withholding something is an effect. Where nothing in the mod conditions on a good, the page says **no effect established** rather than describing what the word suggests.

</details>

Reading the table: **tier** and **trade value** are the good's own declared numbers — tier its
rank, trade value what a unit of it is worth in trade. 4 goods have their tier line
commented out in the mod file and show **—**, which means not declared, not zero. **Regions**
is how many regions have it; **quantity** is those markers' amounts added up, which is the
number that varies, since a good is placed at most once per region (the single exception in the whole file is Slaves, which has one region carrying two markers).

| | Good | Kind | Tier | Trade value | Regions | Quantity | Builds | Effects | Units |
|:-:|---|---|---:|---:|---:|---:|---:|---:|---:|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/amber.png" alt="" width="24"> | [Amber](/Tarnholm/ris-wiki/wiki/goods-amber) | traded | 3 | 3 | 42 | 69 | 3 | 8 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/aqueduct.png" alt="" width="24"> | [Aqueduct](/Tarnholm/ris-wiki/wiki/goods-aqueduct) | traded | — | 0 | 0 | 0 | — | — | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/camels.png" alt="" width="24"> | [Camels](/Tarnholm/ris-wiki/wiki/goods-camels) | traded | 2 | 1 | 44 | 78 | 3 | 19 | 5 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/coal.png" alt="" width="24"> | [Coal](/Tarnholm/ris-wiki/wiki/goods-coal) | mined | 1 | 1 | 32 | 44 | 5 | 11 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/copper.png" alt="" width="24"> | [Copper](/Tarnholm/ris-wiki/wiki/goods-copper) | mined | 3 | 2 | 125 | 208 | 9 | 15 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/cotton.png" alt="" width="24"> | [Cotton](/Tarnholm/ris-wiki/wiki/goods-cotton) | traded | 3 | 1 | 40 | 65 | 3 | 13 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/dates.png" alt="" width="24"> | [Dates](/Tarnholm/ris-wiki/wiki/goods-dates) | traded | 2 | 1 | 66 | 124 | 3 | 13 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/dyes.png" alt="" width="24"> | [Dyes](/Tarnholm/ris-wiki/wiki/goods-dyes) | traded | 3 | 1 | 85 | 141 | 3 | 4 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/elephants.png" alt="" width="24"> | [Elephants](/Tarnholm/ris-wiki/wiki/goods-elephants) | traded | 4 | 1 | 31 | 57 | 3 | 26 | 5 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/fish.png" alt="" width="24"> | [Fish](/Tarnholm/ris-wiki/wiki/goods-fish) | traded | 1 | 1 | 181 | 333 | 3 | 9 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/flax.png" alt="" width="24"> | [Flax](/Tarnholm/ris-wiki/wiki/goods-flax) | traded | 2 | 0 | 107 | 193 | 6 | 23 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/fruits.png" alt="" width="24"> | [Fruits](/Tarnholm/ris-wiki/wiki/goods-fruits) | traded | 3 | 1 | 157 | 270 | 2 | 32 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/gemstones.png" alt="" width="24"> | [Gemstones](/Tarnholm/ris-wiki/wiki/goods-gemstones) | traded | 5 | 3 | 73 | 125 | 4 | 8 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/glass.png" alt="" width="24"> | [Glass](/Tarnholm/ris-wiki/wiki/goods-glass) | traded | 3 | 2 | 50 | 82 | 4 | 8 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/gold.png" alt="" width="24"> | [Gold](/Tarnholm/ris-wiki/wiki/goods-gold) | mined | 5 | 3 | 110 | 157 | 6 | 20 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/grain.png" alt="" width="24"> | [Grain](/Tarnholm/ris-wiki/wiki/goods-grain) | traded | 2 | 1 | 249 | 410 | 8 | 58 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/wine.png" alt="" width="24"> | [Grapes](/Tarnholm/ris-wiki/wiki/goods-wine) | traded | 3 | 1 | 172 | 310 | 4 | 22 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/hemp.png" alt="" width="24"> | [Hemp](/Tarnholm/ris-wiki/wiki/goods-hemp) | traded | 2 | 0 | 74 | 120 | 3 | 24 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/honey.png" alt="" width="24"> | [Honey](/Tarnholm/ris-wiki/wiki/goods-honey) | traded | 2 | 1 | 117 | 192 | 4 | 26 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/horses.png" alt="" width="24"> | [Horses](/Tarnholm/ris-wiki/wiki/goods-horses) | traded | 3 | 1 | 137 | 272 | 4 | 30 | 98 |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/incense.png" alt="" width="24"> | [Incense](/Tarnholm/ris-wiki/wiki/goods-incense) | traded | 5 | 3 | 38 | 83 | 4 | — | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/iron.png" alt="" width="24"> | [Iron](/Tarnholm/ris-wiki/wiki/goods-iron) | mined | 3 | 1 | 137 | 222 | 9 | 19 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/lead.png" alt="" width="24"> | [Lead](/Tarnholm/ris-wiki/wiki/goods-lead) | mined | 3 | 1 | 63 | 102 | 6 | 12 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/livestock.png" alt="" width="24"> | [Livestock](/Tarnholm/ris-wiki/wiki/goods-livestock) | traded | 3 | 1 | 283 | 465 | 7 | 74 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/marble.png" alt="" width="24"> | [Marble](/Tarnholm/ris-wiki/wiki/goods-marble) | traded | 4 | 2 | 44 | 89 | 3 | 2 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/shipwrecks.png" alt="" width="24"> | [Old Shipwreck](/Tarnholm/ris-wiki/wiki/goods-shipwrecks) | traded | — | 0 | 0 | 0 | — | — | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/olive_oil.png" alt="" width="24"> | [Olives](/Tarnholm/ris-wiki/wiki/goods-olive_oil) | traded | 2 | 1 | 125 | 228 | 4 | 22 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/papyrus.png" alt="" width="24"> | [Papyrus](/Tarnholm/ris-wiki/wiki/goods-papyrus) | traded | 3 | 1 | 24 | 42 | 4 | 25 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/perfumes.png" alt="" width="24"> | [Perfumes & Medicinal Herbs](/Tarnholm/ris-wiki/wiki/goods-perfumes) | traded | 2 | 1 | 126 | 252 | 3 | 19 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/pitch.png" alt="" width="24"> | [Pitch, Bitumen & Tars](/Tarnholm/ris-wiki/wiki/goods-pitch) | traded | 2 | 0 | 85 | 142 | 3 | 15 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/pottery.png" alt="" width="24"> | [Pottery](/Tarnholm/ris-wiki/wiki/goods-pottery) | traded | 2 | 1 | 126 | 213 | 3 | — | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/purple_dye.png" alt="" width="24"> | [Purple Dye](/Tarnholm/ris-wiki/wiki/goods-purple_dye) | traded | 5 | 3 | 34 | 50 | 4 | 4 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/salt.png" alt="" width="24"> | [Salt](/Tarnholm/ris-wiki/wiki/goods-salt) | traded | 3 | 2 | 157 | 289 | 4 | 31 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/sheep.png" alt="" width="24"> | [Sheep](/Tarnholm/ris-wiki/wiki/goods-sheep) | traded | 2 | 1 | 251 | 456 | 3 | 36 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/silk.png" alt="" width="24"> | [Silk](/Tarnholm/ris-wiki/wiki/goods-silk) | traded | 4 | 3 | 78 | 124 | 4 | — | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/silver.png" alt="" width="24"> | [Silver](/Tarnholm/ris-wiki/wiki/goods-silver) | mined | 5 | 3 | 89 | 133 | 6 | 23 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/slave_trade.png" alt="" width="24"> | [Slave Trade](/Tarnholm/ris-wiki/wiki/goods-slave_trade) | traded | 4 | 2 | 99 | 134 | 3 | 36 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/slaves.png" alt="" width="24"> | [Slaves](/Tarnholm/ris-wiki/wiki/goods-slaves) | slaves | — | 1 | 1,311 | 1,312 | — | — | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/spices.png" alt="" width="24"> | [Spices](/Tarnholm/ris-wiki/wiki/goods-spices) | traded | 5 | 3 | 75 | 128 | 3 | — | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/stone.png" alt="" width="24"> | [Stone](/Tarnholm/ris-wiki/wiki/goods-stone) | traded | 2 | 0 | 117 | 216 | 3 | 2 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/sulphur.png" alt="" width="24"> | [Sulphur](/Tarnholm/ris-wiki/wiki/goods-sulphur) | traded | 2 | 1 | 35 | 58 | 3 | 40 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/textiles.png" alt="" width="24"> | [Textiles](/Tarnholm/ris-wiki/wiki/goods-textiles) | traded | 2 | 1 | 0 | 0 | — | — | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/timber.png" alt="" width="24"> | [Timber](/Tarnholm/ris-wiki/wiki/goods-timber) | traded | 3 | 1 | 176 | 311 | 3 | 13 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/tin.png" alt="" width="24"> | [Tin](/Tarnholm/ris-wiki/wiki/goods-tin) | mined | 4 | 1 | 31 | 51 | 6 | 6 | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/villages.png" alt="" width="24"> | [Village](/Tarnholm/ris-wiki/wiki/goods-villages) | traded | — | 0 | 0 | 0 | — | — | — |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/resource-icons/wild_animals.png" alt="" width="24"> | [Wild Animals](/Tarnholm/ris-wiki/wiki/goods-wild_animals) | traded | 3 | 1 | 150 | 267 | 3 | 21 | — |

## Groups

The mod puts some goods into **15** named groups.
None of those 15 names is used as a condition anywhere — every condition in the mod names a single good — so a group is a classification the mod declares rather than a mechanic.
**22** of the 46 goods are in no group at all.

### all minerals

[Gold](/Tarnholm/ris-wiki/wiki/goods-gold) · [Silver](/Tarnholm/ris-wiki/wiki/goods-silver) · [Iron](/Tarnholm/ris-wiki/wiki/goods-iron) · [Tin](/Tarnholm/ris-wiki/wiki/goods-tin) · [Copper](/Tarnholm/ris-wiki/wiki/goods-copper) · [Lead](/Tarnholm/ris-wiki/wiki/goods-lead)

### base minerals

[Iron](/Tarnholm/ris-wiki/wiki/goods-iron) · [Tin](/Tarnholm/ris-wiki/wiki/goods-tin) · [Copper](/Tarnholm/ris-wiki/wiki/goods-copper) · [Lead](/Tarnholm/ris-wiki/wiki/goods-lead)

### fun

[Grapes](/Tarnholm/ris-wiki/wiki/goods-wine) · [Textiles](/Tarnholm/ris-wiki/wiki/goods-textiles) · [Purple Dye](/Tarnholm/ris-wiki/wiki/goods-purple_dye) · [Silk](/Tarnholm/ris-wiki/wiki/goods-silk)

### rarities

[Purple Dye](/Tarnholm/ris-wiki/wiki/goods-purple_dye) · [Incense](/Tarnholm/ris-wiki/wiki/goods-incense) · [Silk](/Tarnholm/ris-wiki/wiki/goods-silk) · [Amber](/Tarnholm/ris-wiki/wiki/goods-amber)

### agricultural goods

[Grain](/Tarnholm/ris-wiki/wiki/goods-grain) · [Olives](/Tarnholm/ris-wiki/wiki/goods-olive_oil) · [Grapes](/Tarnholm/ris-wiki/wiki/goods-wine)

### fabrics dyes

[Textiles](/Tarnholm/ris-wiki/wiki/goods-textiles) · [Purple Dye](/Tarnholm/ris-wiki/wiki/goods-purple_dye) · [Silk](/Tarnholm/ris-wiki/wiki/goods-silk)

### live goods

[Slaves](/Tarnholm/ris-wiki/wiki/goods-slaves) · [Slave Trade](/Tarnholm/ris-wiki/wiki/goods-slave_trade) · [Wild Animals](/Tarnholm/ris-wiki/wiki/goods-wild_animals)

### ambience

[Old Shipwreck](/Tarnholm/ris-wiki/wiki/goods-shipwrecks) · [Aqueduct](/Tarnholm/ris-wiki/wiki/goods-aqueduct)

### building supplies

[Timber](/Tarnholm/ris-wiki/wiki/goods-timber) · [Marble](/Tarnholm/ris-wiki/wiki/goods-marble)

### healing

[Incense](/Tarnholm/ris-wiki/wiki/goods-incense) · [Amber](/Tarnholm/ris-wiki/wiki/goods-amber)

### homewares

[Pottery](/Tarnholm/ris-wiki/wiki/goods-pottery) · [Glass](/Tarnholm/ris-wiki/wiki/goods-glass)

### hunting

[Wild Animals](/Tarnholm/ris-wiki/wiki/goods-wild_animals) · [Livestock](/Tarnholm/ris-wiki/wiki/goods-livestock)

### one god

[Incense](/Tarnholm/ris-wiki/wiki/goods-incense) · [Silk](/Tarnholm/ris-wiki/wiki/goods-silk)

### precious minerals

[Gold](/Tarnholm/ris-wiki/wiki/goods-gold) · [Silver](/Tarnholm/ris-wiki/wiki/goods-silver)

### slaves

[Slaves](/Tarnholm/ris-wiki/wiki/goods-slaves) · [Slave Trade](/Tarnholm/ris-wiki/wiki/goods-slave_trade)

<details>
<summary>How each figure on this page was counted, and checked</summary>

- **Goods** — the non-hidden blocks in descr_sm_resources.txt, found by brace depth with
  comments stripped. The block count was checked a second way against the flat pattern the
  other generators use over the same file; both find 926 blocks,
  880 of them hidden.
- **Markers and regions** — the `resource` lines in descr_strat.txt, each mapped to a region
  through map_regions.tga. Every good's region set was then derived a second, independent way
  from the region each line names in its own trailing comment. The two agree for all
  42 placed goods; a good where they disagreed would be shown as **n/d** here.
- **Builds, effects and units** — counted from export_descr_buildings.txt, alias indirection
  expanded, negated clauses included. The 15 group names were searched for in the
  same file before the Groups section claimed they gate nothing; 0 appear in it.

</details>

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
