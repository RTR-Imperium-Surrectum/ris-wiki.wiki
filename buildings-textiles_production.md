# Textile Production

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Weavery (Urban) → Textile Factory (Urban) → Luxury Clothiers Quarter(Urban)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__textiles_1.png" alt="" width="56"> | Weavery (Urban) | 1,200 | 2 | large town | Textile Factory (Urban) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__textiles_2.png" alt="" width="56"> | Textile Factory (Urban) | 3,200 | 5 | city | Luxury Clothiers Quarter(Urban) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__forum.png" alt="" width="56"> | Luxury Clothiers Quarter(Urban) | 6,400 | 8 | large city | — |

Costs in denarii, build time in turns.

## Weavery (Urban)

![Weavery (Urban)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__textiles_1.png)

**A small textile workshop has been established, where wool and linen are transformed into garments fit for mere mortals. Simple clothes for simple folks, but it's a start.**

Even the gods need new tunics!

A modest beginning for textile production, where local spinners and weavers are hard at work, weaving dreams into every bolt of cloth. Simple tunics, cloaks, and linens emerge, one thread at a time, with the occasional fancy pattern thrown in for a bit of pride.

The locals imagine a future where even the wealthy and powerful might drape themselves in fabrics made right here. It's a small start, but a hopeful one, and already the air is thick with the promise of cozy cloaks, sturdy tunics, and perhaps a daring attempt at a toga.

Who knows? Someday, these humble weavers may cloth kings!

| | |
|---|---|
| Cost | 1,200 denarii |
| Build time | 2 turns |
| Minimum settlement | large town |
| Upgrades to | Textile Factory (Urban) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Barter or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- no building tagged `urban_exploits` is built or queued here (`no_other_urban_exploits`)
- Government Building
- the region has the sheep resource — or — the region has the flax resource — or — the region has the cotton resource

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market trader and nobuilding and no_other_urban_exploits and requires_gov and resource sheep or resource flax or resource cotton`

</details>

**What it does**

- +4 taxable income
- +1 trade income

## Textile Factory (Urban)

![Textile Factory (Urban)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__textiles_2.png)

**A large textile industry is thriving, weaving fine fabrics that bring both warmth and profit.**

Cloth, glorious cloth! Enough to clothe an army, or two.

With more looms and more hands at work, our textile production in the region is booming. Rows of bolts, tunics, and cloaks fill the shelves, creating a buzz among traders who come from far and wide to purchase finely woven garments, fit for citizens and soldiers alike.

At one time, the creation of fine goods was the work of individual craftsmen, most operating alone or with a small group of family helpers.

Now, textile production has grown to a bustling operation, with slaves, craftsmen, and the occasional overseer ensuring the fabric flows without end. Cloth in every color and pattern rolls out, ready to clothe soldiers, citizens, and perhaps the odd noble.

With each bolt of cloth, we gain not only warmth but reputation, and every thread we weave strengthens our ties to the world beyond.

| | |
|---|---|
| Cost | 3,200 denarii |
| Build time | 5 turns |
| Minimum settlement | city |
| Upgrades to | Luxury Clothiers Quarter(Urban) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Market or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- the region has the sheep resource — or — the region has the flax resource — or — the region has the cotton resource

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market market and nobuilding and requires_gov and resource sheep or resource flax or resource cotton`

</details>

**What it does**

- +8 taxable income

<details>
<summary>Show 3 effects that apply only in the circumstances shown</summary>

- +2 trade income — only when `not purple_dye_building_supply and not dyes_building_supply`
- +3 trade income — only when `purple_dye_building_supply or dyes_building_supply`
- Additional +10% trade bonus due to resources: dyes or purple dye — only when `purple_dye_building_supply or dyes_building_supply`

</details>

## Luxury Clothiers Quarter(Urban)

![Luxury Clothiers Quarter(Urban)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__forum.png)

_The game ships no picture of its own for this level and shows the Forum picture instead._

**A massive textile industry dominates the region, crafting goods that kings and generals would fight to wear.**

Linens and wools so fine, you could convince the high priest to wear them!

Our textile production has grown into a respected institution, and word has spread that we create garments so exquisite, even the gods might envy a robe woven here.

Linen, wool, silk, fur and even cotton are worked with such precision and flair that these fabrics are admired and sought after across the land. Artisans now weave pieces of near-legendary quality, while traders line up for a chance to carry our fabrics to far-off cities.

As the many looms keep pace with demand, every fine thread spun adds to the allure of this region and the prestige of those who wear its finery.

| | |
|---|---|
| Cost | 6,400 denarii |
| Build time | 8 turns |
| Minimum settlement | large city |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Forum or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building
- the region has the sheep resource — or — the region has the flax resource — or — the region has the cotton resource

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market forum and nobuilding and requires_gov and resource sheep or resource flax or resource cotton`

</details>

**What it does**

- +12 taxable income

<details>
<summary>Show 7 effects that apply only in the circumstances shown</summary>

- +4 trade income — only when `purple_dye_building_supply and dyes_building_supply`
- +3 trade income — only when `purple_dye_building_supply and not dyes_building_supply`
- +3 trade income — only when `not purple_dye_building_supply and dyes_building_supply`
- +2 trade income — only when `not purple_dye_building_supply and not dyes_building_supply`
- Additional +10% trade bonus due to resources: dyes or purple dye — only when `purple_dye_building_supply and not dyes_building_supply`
- Additional +10% trade bonus due to resources: dyes or purple dye — only when `not purple_dye_building_supply and dyes_building_supply`
- Additional +20% trade bonus due to resources: dyes and purple dye — only when `purple_dye_building_supply and dyes_building_supply`

</details>


<details>
<summary>What the shorthands in those conditions stand for (5)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `dyes_building_supply` | `resource dyes or hidden_resource dyes_supply_built factionwide` |
| `no_other_urban_exploits` | `no_building_tagged urban_exploits queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `purple_dye_building_supply` | `resource purple_dye or hidden_resource purple_dye_supply_built factionwide` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
