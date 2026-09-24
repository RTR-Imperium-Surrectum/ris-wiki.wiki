# Ivory Trade

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Elephant Hunters (Rural) → Ivory Workshop (Rural) → Ivory Trader (Rural)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__ivory_1.png" alt="" width="56"> | Elephant Hunters (Rural) | 2,500 | 3 | town | Ivory Workshop (Rural) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__ivory_2.png" alt="" width="56"> | Ivory Workshop (Rural) | 4,000 | 4 | large town | Ivory Trader (Rural) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__ivory_3.png" alt="" width="56"> | Ivory Trader (Rural) | 6,000 | 6 | city | — |

Costs in denarii, build time in turns.

## Elephant Hunters (Rural)

![Elephant Hunters (Rural)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__ivory_1.png)

**Where courage meets colossal tusks, bringing back ivory and a hint of legend.**

They venture where only the brave or the foolish go!

Braving wild lands, the elephant hunters track giants to collect their ivory, a treasure that brings both risk and respect.

Each tusk carries a tale of bravery, with hunters hailed as heroes, at least, those who make it back!

Ivory is the symbol of wealth and status; every gleaming tusk whispers of audacious feats, wily tracking, and the luck to dodge a stomping herd.

| | |
|---|---|
| Cost | 2,500 denarii |
| Build time | 3 turns |
| Minimum settlement | town |
| Upgrades to | Ivory Workshop (Rural) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Barter or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the elephants resource
- no building tagged `rural_exploits` is built or queued here (`no_other_rural_exploits`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market trader and nobuilding and resource elephants and no_other_rural_exploits and requires_gov`

</details>

**What it does**

- +1 trade income

## Ivory Workshop (Rural)

![Ivory Workshop (Rural)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__ivory_2.png)

**Turning tusks into treasures for those who live to impress, or at least try.**

From tusks to treasure, the hands of artisans shape wonders.

Here, skilled artisans work the ivory with delicate tools and even more delicate patience, transforming rough tusks into masterpieces fit for gods and kings alike.

Sculptures of mythic heroes, divine figures, and luxurious ornaments emerge from this workshop, each piece a testament to skill and elegance. And of course, the finest patrons of the city pay handsomely for these ornate carvings, eager to show off their taste (and silver) to the world.

| | |
|---|---|
| Cost | 4,000 denarii |
| Build time | 4 turns |
| Minimum settlement | large town |
| Upgrades to | Ivory Trader (Rural) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Market or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the elephants resource
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market market and nobuilding and resource elephants and requires_gov`

</details>

**What it does**

- +3 trade income

## Ivory Trader (Rural)

![Ivory Trader (Rural)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__ivory_3.png)

**A trading house of rare wonders, where ivory is weighed by tusk, price, and ego alike.**

A shop of treasures that glows like an Mida’s treasury.

The ivory trader’s establishment is a haven of elegance, with gleaming ivory on display, tusks sculpted into gods, creatures, and emblems of wealth. It’s a place where the well-to-do and the envious alike come to gawk at these rare items from distant lands, each piece a small fortune on its own.

Ivory has a way of proclaiming status, and the more a patron spends, the more their reputation grows, as does the trader’s purse, which fills as quickly as his pride.

| | |
|---|---|
| Cost | 6,000 denarii |
| Build time | 6 turns |
| Minimum settlement | city |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Forum or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the elephants resource
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market forum and nobuilding and resource elephants and requires_gov`

</details>

**What it does**

- +5 trade income


<details>
<summary>What the shorthands in those conditions stand for (3)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `no_other_rural_exploits` | `no_building_tagged rural_exploits queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
