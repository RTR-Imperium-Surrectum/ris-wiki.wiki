# Horse Trainer

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Horse Trainer (Rural) → Horse Breeder (Rural) → Fine Horses Exports (Rural)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__horse_1.png" alt="" width="56"> | Horse Trainer (Rural) | 2,500 | 3 | town | Horse Breeder (Rural) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__horse_2.png" alt="" width="56"> | Horse Breeder (Rural) | 5,000 | 5 | large town | Fine Horses Exports (Rural) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__horse_supply.png" alt="" width="56"> | Fine Horses Exports (Rural) | 15,000 | 8 | city | — |

Costs in denarii, build time in turns.

## Horse Trainer (Rural)

![Horse Trainer (Rural)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__horse_1.png)

**Turning wild steeds into war-ready wonders.**

To train a horse is to tame thunder on four legs.

Here, the delicate art of transforming wild stallions into loyal companions takes place. These trainers know that a horse is more than a beast of burden, it’s a partner in battle, a symbol of wealth, and a trusted friend in difficult times. With careful skill and a nose for the finest stock, the horse trainers craft steeds that make men and gods alike envious.

Soon, every soldier and noble dreams of riding a horse bred here, galloping into battle like the very wind.

| | |
|---|---|
| Cost | 2,500 denarii |
| Build time | 3 turns |
| Minimum settlement | town |
| Upgrades to | Horse Breeder (Rural) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the horses resource
- no building tagged `rural_exploits` is built or queued here (`no_other_rural_exploits`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and nobuilding and resource horses and no_other_rural_exploits and requires_gov`

</details>

**What it does**

- +1 trade income
- +8 taxable income

## Horse Breeder (Rural)

![Horse Breeder (Rural)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__horse_2.png)

**Breeding tomorrow’s champions, hoof by hoof.**

This renowned stable produces steeds with strength, speed, and spirit, shaping each generation to be faster and mightier than the last. The breeder’s careful eye and experience yield a stock of horses that captivate nobles, and soon every hero worth his sword demands a steed from these lands.

These horses are fit for everything, from chariot races to the heat of battle, each hoofbeat resounding like thunder across the plains.

_Wording varies by culture: 2 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 5,000 denarii |
| Build time | 5 turns |
| Minimum settlement | large town |
| Upgrades to | Fine Horses Exports (Rural) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the horses resource
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and nobuilding and resource horses and requires_gov`

</details>

**What it does**

- +2 trade income
- +16 taxable income

<details>
<summary>Show 2 effects that apply only in the circumstances shown</summary>

- +2 public order (happiness) — only when `factions { scythian, }`
- Additional happiness as people of your culture enjoy fermented mare milk — only when `factions { scythian, }`

</details>

## Fine Horses Exports (Rural)

![Fine Horses Exports (Rural)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__horse_supply.png)

**Where we harness the power of the wild to serve our mighty armies (for a price)!**

Gold glitters, but a fine horse inspires.

This region has become famous for its high-quality horses, steeds bred and trained to carry nobility and warriors alike with pride.

These aren’t mere beasts; they are symbols of status and tools of conquest. From heavy cavalry that strikes fear into enemy lines to noble mounts for parades, each horse here is a prized asset.

Taxes from wealthy buyers and foreign nobles fill the coffers, and generals eye these fine steeds to increase the cavalry ranks.

For with every hoofbeat, these horses bring prestige, power, and profit to the empire.

| | |
|---|---|
| Cost | 15,000 denarii |
| Build time | 8 turns |
| Minimum settlement | city |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Market or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the horses resource
- anywhere in your empire does not have the hidden resource `horse_supply_built` (`not_horse_supply_built`)
- Direct Rule or Homeland

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market market and nobuilding and resource horses and not_horse_supply_built and direct_govs`

</details>

**What it does**

- +3 trade income
- +18 taxable income
- (Faction) Enables recruitment of factional elite cavalry across all your regions

<details>
<summary>Show 2 effects that apply only in the circumstances shown</summary>

- +2 public order (happiness) — only when `factions { scythian, }`
- Additional happiness as people of your culture enjoy fermented mare milk — only when `factions { scythian, }`

</details>


<details>
<summary>What the shorthands in those conditions stand for (5)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `direct_govs` | `building_present governmentC or building_present governmentD` |
| `no_other_rural_exploits` | `no_building_tagged rural_exploits queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_horse_supply_built` | `not hidden_resource horse_supply_built factionwide` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
