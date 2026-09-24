# Jeweller Industry

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

4 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Jewellery Crafter (Industry) → Artisan Jeweller (Industry) → Jewellers Quarter (Industry) → Jewellery Exports (Industry)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__trader.png" alt="" width="56"> | Jewellery Crafter (Industry) | 2,500 | 3 | large town | Artisan Jeweller (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__market.png" alt="" width="56"> | Artisan Jeweller (Industry) | 5,000 | 5 | city | Jewellers Quarter (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__forum.png" alt="" width="56"> | Jewellers Quarter (Industry) | 7,500 | 6 | large city | Jewellery Exports (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__great_forum.png" alt="" width="56"> | Jewellery Exports (Industry) | 12,500 | 9 | huge city | — |

Costs in denarii, build time in turns.

## Jewellery Crafter (Industry)

![Jewellery Crafter (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__trader.png)

_The game ships no picture of its own for this level and shows the Local Barter picture instead._

**Tinkering with valuable materials to make beautiful trinkets.**

Deep in the earth, nature has hidden treasures that make emperors giddy and merchants rub their hands together in greedy anticipation. Even more so when they are turned into the fashion of status.

Whether precious metals or fiery ruby or mysterious emerald, they all promise untold wealth, power, and maybe even some magical protection (or at least a good excuse to flaunt them at dinner parties). These deposits are the starting point for the region's jewelry industry, where raw rocks are pulled from the earth and then handed over to artisans with a keen eye for turning them into glittering symbols of fortune and favor.

Jewellers provided the ancient world with one of the most potent methods of displaying wealth and status. The art of smithing precious metals was re-introduced to the western Mediterranean from the east, which also acted as the source for most of the raw ingredients.

The inevitable associations with far off places made jewellery all the more prestigious, as ownership signalled extensive trade connections. In time, the Greco-Roman world developed its own unique styles with ever increasing sophistication.

The cameo, a method of carving a layered gem with a raised relief of contrasting colour, is arguably the finest example, and was highly sought after at the time.

| | |
|---|---|
| Cost | 2,500 denarii |
| Build time | 3 turns |
| Minimum settlement | large town |
| Upgrades to | Artisan Jeweller (Industry) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Barter or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- no building tagged `heavy_ind` is built or queued here (`no_other_heavy_ind`)
- Government Building
- the region has the gemstones resource — or — the region has the gold resource — or — the region has the silver resource

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market trader and nobuilding and no_other_heavy_ind and requires_gov and resource gemstones or resource gold or resource silver`

</details>

**What it does**

- +1 public order (happiness)

<details>
<summary>Show 6 effects that apply only in the circumstances shown</summary>

- +1 trade income — only when `not jeweller_primary_resource and jeweller_secondary_resource`
- +1 trade income — only when `jeweller_primary_resource and not jeweller_secondary_resource`
- +2 trade income — only when `jeweller_primary_resource and jeweller_secondary_resource`
- No additional trade bonus due to only base jewellery resources: gold, silver, elephants (ivory). But no decoration jewellery resources: gemstones, amber, glass — only when `jeweller_primary_resource and not jeweller_secondary_resource`
- No additional trade bonus due to only decoration jewellery resources: gemstones, amber, glass. But no base jewellery resources: gold, silver, elephants (ivory) — only when `not jeweller_primary_resource and jeweller_secondary_resource`
- Additional trade bonus due to both base jewellery resources: gold, silver, elephants (ivory), and decoration jewellery resources: gemstones, amber, glass — only when `jeweller_primary_resource and jeweller_secondary_resource`

</details>

## Artisan Jeweller (Industry)

![Artisan Jeweller (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__market.png)

_The game ships no picture of its own for this level and shows the Local Market picture instead._

**Turning out shiny things that will make anyone’s eyes water.**

Once plucked from the earth, these humble stones ans shiny metals are ready to become the stars of the show.

Enter the gem cutters, goldsmiths, artists, and precision fanatics who can turn a dull rock into a shiny bauble worthy of the gods. These workshops hum with the sound of chisels and files as each gem is sliced and polished to perfection.

Whether it's a crown for the Basileus or a ring for his favorite champion, each gem is given the royal treatment, making the once ordinary stone as brilliant as its new owner’s ego. The jeweller will have even greater opportunities to create items of opulence if they can get their hands on exotic fine materials like ivory, amber, coloured glass or the gems of the distant east.

| | |
|---|---|
| Cost | 5,000 denarii |
| Build time | 5 turns |
| Minimum settlement | city |
| Upgrades to | Jewellers Quarter (Industry) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Market or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- no building tagged `heavy_ind` is built or queued here (`no_other_heavy_ind`)
- Government Building
- the region has the gemstones resource — or — the region has the gold resource — or — the region has the silver resource

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market market and nobuilding and no_other_heavy_ind and requires_gov and resource gemstones or resource gold or resource silver`

</details>

**What it does**

- +1 public order (happiness)
- -1 population growth _(player only)_

<details>
<summary>Show 7 effects that apply only in the circumstances shown</summary>

- +3 trade income — only when `not jeweller_primary_resource and jeweller_secondary_resource`
- +3 trade income — only when `jeweller_primary_resource and not jeweller_secondary_resource`
- +4 trade income — only when `jeweller_primary_resource and jeweller_secondary_resource`
- No additional trade bonus due to only base jewellery resources: gold, silver, elephants (ivory). But no decoration jewellery resources: gemstones, amber, glass — only when `jeweller_primary_resource and not jeweller_secondary_resource`
- No additional trade bonus due to only decoration jewellery resources: gemstones, amber, glass. But no base jewellery resources: gold, silver, elephants (ivory) — only when `not jeweller_primary_resource and jeweller_secondary_resource`
- Additional trade bonus due to both base jewellery resources: gold, silver, elephants (ivory), and decoration jewellery resources: gemstones, amber, glass — only when `jeweller_primary_resource and jeweller_secondary_resource`
- -1 population growth — only when `not is_player and building_present_min_level jewelry jewelry_2`

</details>

## Jewellers Quarter (Industry)

![Jewellers Quarter (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__forum.png)

_The game ships no picture of its own for this level and shows the Forum picture instead._

**Where gold and gems meet, and the rich get richer.**

In the jeweller's hands, gold is more than a shiny metal or a coin to be traded about, it's the stuff of dreams (and sometimes nightmares if you don’t get your proportions right).

Here, gold and silver are meticulously crafted into more than just jewellry; they are symbols of status, power, and probably a little bit of divine favor.

Whether it's a ring that shows you're richer than your neighbor, or a brooch that says you're one of the wealthiest, this is where your nation’s elite comes to adorn themselves.

The jeweller isn’t just making baubles; they’re making statements.

| | |
|---|---|
| Cost | 7,500 denarii |
| Build time | 6 turns |
| Minimum settlement | large city |
| Upgrades to | Jewellery Exports (Industry) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Forum or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- no building tagged `heavy_ind` is built or queued here (`no_other_heavy_ind`)
- Government Building
- the region has the gemstones resource — or — the region has the gold resource — or — the region has the silver resource

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market forum and nobuilding and no_other_heavy_ind and requires_gov and resource gemstones or resource gold or resource silver`

</details>

**What it does**

- +2 public order (happiness)
- -2 population growth _(player only)_

<details>
<summary>Show 7 effects that apply only in the circumstances shown</summary>

- +4 trade income — only when `not jeweller_primary_resource and jeweller_secondary_resource`
- +4 trade income — only when `jeweller_primary_resource and not jeweller_secondary_resource`
- +5 trade income — only when `jeweller_primary_resource and jeweller_secondary_resource`
- No additional trade bonus due to only base jewellery resources: gold, silver, elephants (ivory). But no decoration jewellery resources: gemstones, amber, glass — only when `jeweller_primary_resource and not jeweller_secondary_resource`
- No additional trade bonus due to only decoration jewellery resources: gemstones, amber, glass. But no base jewellery resources: gold, silver, elephants (ivory) — only when `not jeweller_primary_resource and jeweller_secondary_resource`
- Additional trade bonus due to both base jewellery resources: gold, silver, elephants (ivory), and decoration jewellery resources: gemstones, amber, glass — only when `jeweller_primary_resource and jeweller_secondary_resource`
- -2 population growth — only when `not is_player and building_present_min_level jewelry jewelry_3`

</details>

## Jewellery Exports (Industry)

![Jewellery Exports (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__great_forum.png)

_The game ships no picture of its own for this level and shows the Large Forum picture instead._

**These jewels might not make you immortal, but they will certainly make you look like you’re trying.**

The sparkle of this land isn't just in the gems, gold and silver themselves, but in the hands of skilled artisans who turn these shiny rocks into the most sought-after treasures in the empire.

Whether it’s a flashy necklace or a crown fit for a conqueror, jewellry from this region is traded far and wide, ensuring the land’s prominence in the marketplace of luxury.

These jewels might not make you immortal, but they will certainly make you look like you’re trying.

This region now supplies your capital with the most elaborated pieces of jewellry, generating additional income for its trade.

| | |
|---|---|
| Cost | 12,500 denarii |
| Build time | 9 turns |
| Minimum settlement | huge city |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Large Forum or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- anywhere in your empire does not have the hidden resource `jewelry_supply_built` (`not_jewelry_supply_built`)
- Direct Rule or Homeland
- the region has the gemstones resource — or — the region has the gold resource — or — the region has the silver resource

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market great_forum and nobuilding and not_jewelry_supply_built and direct_govs and resource gemstones or resource gold or resource silver`

</details>

**What it does**

- +2 public order (happiness)
- -2 population growth _(player only)_
- (Capital) Trade bonus: +20%

<details>
<summary>Show 7 effects that apply only in the circumstances shown</summary>

- +5 trade income — only when `not jeweller_primary_resource and jeweller_secondary_resource`
- +5 trade income — only when `jeweller_primary_resource and not jeweller_secondary_resource`
- +7 trade income — only when `jeweller_primary_resource and jeweller_secondary_resource`
- No additional trade bonus due to only base jewellery resources: gold, silver, elephants (ivory). But no decoration jewellery resources: gemstones, amber, glass — only when `jeweller_primary_resource and not jeweller_secondary_resource`
- No additional trade bonus due to only decoration jewellery resources: gemstones, amber, glass. But no base jewellery resources: gold, silver, elephants (ivory) — only when `not jeweller_primary_resource and jeweller_secondary_resource`
- Additional trade bonus due to both base jewellery resources: gold, silver, elephants (ivory), and decoration jewellery resources: gemstones, amber, glass — only when `jeweller_primary_resource and jeweller_secondary_resource`
- -2 population growth — only when `not is_player and building_present_min_level jewelry jewelry_3`

</details>


<details>
<summary>What the shorthands in those conditions stand for (7)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `direct_govs` | `building_present governmentC or building_present governmentD` |
| `jeweller_primary_resource` | `resource gold or resource silver or resource elephants` |
| `jeweller_secondary_resource` | `resource gemstones or resource amber or resource glass` |
| `no_other_heavy_ind` | `no_building_tagged heavy_ind queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_jewelry_supply_built` | `not hidden_resource jewelry_supply_built factionwide` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
