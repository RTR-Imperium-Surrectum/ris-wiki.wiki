# Centralized Mint

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

2 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**State Mint (Civic) → Great Mint (Civic)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to | Excludes |
|:-:|---|---:|---:|---|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/carthaginian__centralized_mint.png" alt="" width="56"> | State Mint (Civic) | 10,000 | 5 | city | Great Mint (Civic) | Local Mint (Civic) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__scriptorium.png" alt="" width="56"> | Great Mint (Civic) | 17,500 | 10 | huge city | — | — |

Costs in denarii, build time in turns.

## State Mint (Civic)

![State Mint (Civic)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__ludus_magnus.png)

_The game ships no picture of its own for this level and shows the Great Academy (Civic) picture instead._

**A State Mint strengthens control and boosts the economy, but they remind the locals that independence is still a distant dream.**

He who controls the coin, controls the people.

A Centralized Mint is a statement of authority. No matter where you are in the empire, the coin is the same, and it bears the mark of the ruling faction. By centralizing the mint, the ruling faction maintains control over the currency, thus unifying trade, at least for now, and ensuring that all wealth flows back to the capital. Of course, the locals in more far away lands ruled by us won’t be happy about it, and unrest may rise as they grumble about the foreign designs and the subtle reminder of their dependence. Still, the economic benefits are undeniable, as long as you keep things under control.

Also, let’s be honest: no one really likes paying with someone else’s face on their coins for too long.

Historically, the mint was a source of wealth and control. The Ptolemies, for example, tried to make an inner economy and only allowed to use their coins. The mint in many cases was a symbol of independence. In case of Bosporan Kingdom, during the time of consolidation of power, kings allowed mint only in the capital, while before there were at least 5-6 another mints. The decentralization of the kingdom in the II BCE, even without any written sources, could be seen through the sudden appearance of new minting locations. The person who controlled the mint influenced all others who used those coins, as he decided: what will be on coin (propaganda), from which metal it will be made, and how much was the coin worth.

_Wording varies by culture: 2 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 10,000 denarii |
| Build time | 5 turns |
| Minimum settlement | city |
| Upgrades to | Great Mint (Civic) |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 16 factions, listed in the condition below (`minting_factions`)
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Local Market at Forum or above is built here
- no building tagged `civic` is built or queued here (`no_other_civic`)
- Not Autonomous Mint
- Direct Rule or Homeland

<details>
<summary>Show the condition as the game files write it</summary>

- `minting_factions and nobuilding and building_present_min_level market forum and no_other_civic and not_autonomous_mint and direct_govs`

</details>

**What it does**

<details>
<summary>Show 18 effects that apply only in the circumstances shown</summary>

- +10 taxable income — only when `not copper_building_supply and not resource silver and minting_factions`
- +14 taxable income — only when `minting_factions and copper_building_supply and not resource silver`
- +14 taxable income — only when `minting_factions and not copper_building_supply and resource silver`
- +14 taxable income — only when `minting_factions and copper_building_supply and resource silver`
- Additional tax bonus due to resources: silver, copper — only when `minting_factions and copper_building_supply and not resource silver`
- Additional tax bonus due to resources: silver, copper — only when `minting_factions and not copper_building_supply and resource silver`
- Additional tax bonus due to resources: silver, copper — only when `minting_factions and copper_building_supply and resource silver`
- No additional tax bonus due to lack of resources: silver, copper — only when `minting_factions and not copper_building_supply and not resource silver`
- +1 trade income — only when `minting_factions and not resource gold and not resource silver`
- +2 trade income — only when `minting_factions and not resource gold and resource silver`
- +2 trade income — only when `minting_factions and resource gold and not resource silver`
- +2 trade income — only when `minting_factions and resource gold and resource silver`
- Additional trade bonus due to resources: gold, silver — only when `minting_factions and resource gold and not resource silver`
- Additional trade bonus due to resources: gold, silver — only when `minting_factions and not resource gold and resource silver`
- Additional trade bonus due to resources: gold, silver — only when `minting_factions and resource gold and resource silver`
- No additional trade bonus due to lack of resources: gold, silver — only when `minting_factions and not resource gold and not resource silver`
- +1 public order (law) — only when `minting_factions`
- This place of coin-making serves no purpose to our people. Take what can be carried and burn it down — only when `not minting_factions`

</details>

> **Excludes:** building this rules out Local Mint (Civic). Choose deliberately — this is not reversible by demolition in every case.

## Great Mint (Civic)

![Great Mint (Civic)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__scriptorium.png)

_The game ships no picture of its own for this level and shows the Academy (Civic) picture instead._

**An Imperial Mint strengthens control and boosts the economy, not just of this city, but of the realm**

This city has been granted the highest honour, to produce the coinage that fuels our empire.

The royal mints are usually established in very important, as well as very secure cities. This also means that whoever the regional governor was, he controlled a source of great wealth and ideological importance, making him an important and dangerous figure.

_Wording varies by culture: 2 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 17,500 denarii |
| Build time | 10 turns |
| Minimum settlement | huge city |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 16 factions, listed in the condition below (`minting_factions`)
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Local Market at Great Forum or above is built here
- no building tagged `civic` is built or queued here (`no_other_civic`)
- Direct Rule or Homeland
- This building requires empire size 6 or above to be constructed
- anywhere in your empire does not have the hidden resource `royal_mint_built` (`not_royal_mint_built`)

<details>
<summary>Show the condition as the game files write it</summary>

- `minting_factions and nobuilding and building_present_min_level market curia and no_other_civic and direct_govs and size+5 and not_royal_mint_built`

</details>

**What it does**

<details>
<summary>Show 21 effects that apply only in the circumstances shown</summary>

- +1 public order (law) — only when `not resource gold and minting_factions`
- +2 public order (law) — only when `resource gold and minting_factions`
- Additional law bonus due to resource: gold — only when `resource gold and minting_factions`
- No additional law bonus due to lack of resource: gold — only when `not resource gold and minting_factions`
- +14 taxable income — only when `not copper_building_supply and not resource silver and minting_factions`
- +20 taxable income — only when `minting_factions and copper_building_supply and not resource silver`
- +20 taxable income — only when `minting_factions and not copper_building_supply and resource silver`
- +20 taxable income — only when `minting_factions and copper_building_supply and resource silver`
- Additional tax bonus due to resources: silver, copper — only when `minting_factions and copper_building_supply and not resource silver`
- Additional tax bonus due to resources: silver, copper — only when `minting_factions and not copper_building_supply and resource silver`
- Additional tax bonus due to resources: silver, copper — only when `minting_factions and copper_building_supply and resource silver`
- No additional tax bonus due to lack of resources: silver, copper — only when `minting_factions and not copper_building_supply and not resource silver`
- +2 trade income — only when `minting_factions and not resource gold and not resource silver`
- +3 trade income — only when `minting_factions and not resource gold and resource silver`
- +3 trade income — only when `minting_factions and resource gold and not resource silver`
- +3 trade income — only when `minting_factions and resource gold and resource silver`
- Additional trade bonus due to resources: gold, silver — only when `minting_factions and resource gold and not resource silver`
- Additional trade bonus due to resources: gold, silver — only when `minting_factions and not resource gold and resource silver`
- Additional trade bonus due to resources: gold, silver — only when `minting_factions and resource gold and resource silver`
- No additional trade bonus due to lack of resources: gold, silver — only when `minting_factions and not resource gold and not resource silver`
- This place of coin-making serves no purpose to our people. Take what can be carried and burn it down — only when `not minting_factions`

</details>


<details>
<summary>What the shorthands in those conditions stand for (13)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `copper_building_supply` | `resource copper or hidden_resource copper_supply_built factionwide` |
| `direct_govs` | `building_present governmentC or building_present governmentD` |
| `minting_factions` | `factions { carthaginian, barbarian, iberian, celtiberian, eastern, anatolian, illyrian, egyptian, thracian, iranian, arab, indian, greek, w_hellenistic, e_hellenistic, roman, }` |
| `no_other_civic` | `no_building_tagged civic queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_autonomous_mint` | `not building_present autonomous_mint` |
| `not_royal_mint_built` | `not hidden_resource royal_mint_built factionwide` |
| `size+5` | `size6 or size7 or size8 or size9 or size10` |
| `size10` | `major_event "empire_size10"` |
| `size6` | `major_event "empire_size6"` |
| `size7` | `major_event "empire_size7"` |
| `size8` | `major_event "empire_size8"` |
| `size9` | `major_event "empire_size9"` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
