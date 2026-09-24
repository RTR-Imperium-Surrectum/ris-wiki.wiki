# Camel Herd

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Camel Herd (Rural) → Large Camel Herd (Rural) → Camels Supply (Rural)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__camels_1.png" alt="" width="56"> | Camel Herd (Rural) | 1,000 | 2 | town | Large Camel Herd (Rural) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__camels_2.png" alt="" width="56"> | Large Camel Herd (Rural) | 3,500 | 4 | large town | Camels Supply (Rural) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__camel_supply.png" alt="" width="56"> | Camels Supply (Rural) | 7,000 | 6 | city | — |

Costs in denarii, build time in turns.

## Camel Herd (Rural)

![Camel Herd (Rural)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__camels_1.png)

**A herd of humps, fit for desert duty and milk.**

This sturdy herd of camels provides a lifeline to those navigating the arid lands, their ability to carry goods and endure sandy treks unmatched.

The herd is a priceless resource to traders and travelers alike, while also providing milk for those who prefer their drinks… chewy.

| | |
|---|---|
| Cost | 1,000 denarii |
| Build time | 2 turns |
| Minimum settlement | town |
| Upgrades to | Large Camel Herd (Rural) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the camels resource
- no building tagged `rural_exploits` is built or queued here (`no_other_rural_exploits`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and nobuilding and resource camels and no_other_rural_exploits and requires_gov`

</details>

**What it does**

- +1 population growth

## Large Camel Herd (Rural)

![Large Camel Herd (Rural)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__camels_2.png)

**Raising camels, the desert’s true champions and milk givers.**

This large camel herd raises and breeds camels, essential for those traveling the unforgiving desert.

These resilient creatures offer transport, milk, and wool, ensuring the region’s trade routes stay well-stocked and secure.

A good camel from this farm means wealth and comfort for those who brave the dunes.

| | |
|---|---|
| Cost | 3,500 denarii |
| Build time | 4 turns |
| Minimum settlement | large town |
| Upgrades to | Camels Supply (Rural) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the camels resource
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and nobuilding and resource camels and requires_gov`

</details>

**What it does**

- +1 population growth

<details>
<summary>Show 3 effects that apply only in the circumstances shown</summary>

- +1 trade income — only when `not hidden_resource arid`
- +2 trade income — only when `hidden_resource arid`
- Additional trade bonus due to this being a fully arid region — only when `hidden_resource arid`

</details>

## Camels Supply (Rural)

![Camels Supply (Rural)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__camel_supply.png)

**Raising camels, the desert’s true champions and milk givers.**

This large camel herd raises and breeds camels, essential for those traveling the unforgiving desert.

These resilient creatures offer transport, milk, and wool, ensuring the region’s trade routes stay well-stocked and secure.

A good camel from this farm means wealth and comfort for those who brave the dunes.

| | |
|---|---|
| Cost | 7,000 denarii |
| Build time | 6 turns |
| Minimum settlement | city |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Market or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the camels resource
- anywhere in your empire does not have the hidden resource `camel_supply_built` (`not_camel_supply_built`)
- Direct Rule or Homeland

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market market and nobuilding and resource camels and not_camel_supply_built and direct_govs`

</details>

**What it does**

- +2 population growth
- (Faction) Enables recruitment of factional camel units across all your regions

<details>
<summary>Show 3 effects that apply only in the circumstances shown</summary>

- +2 trade income — only when `not hidden_resource arid`
- +3 trade income — only when `hidden_resource arid`
- Additional trade bonus due to this being a fully arid region — only when `hidden_resource arid`

</details>


<details>
<summary>What the shorthands in those conditions stand for (5)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `direct_govs` | `building_present governmentC or building_present governmentD` |
| `no_other_rural_exploits` | `no_building_tagged rural_exploits queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_camel_supply_built` | `not hidden_resource camel_supply_built factionwide` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
