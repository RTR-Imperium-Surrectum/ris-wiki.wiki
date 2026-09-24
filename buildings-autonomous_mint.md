# Local Mint

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

A single-level building: there is nothing to upgrade it into.

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.

## Local Mint (Civic)

![Local Mint (Civic)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__academy.png)

_The game ships no picture of its own for this level and shows the Small School (Civic) picture instead._

**An Autonomous Mint increases happiness but breeds local independence, and with it, a desire for more freedom, as they will mint coins representing their city/culture.**

Freedom is in the air, and in the pockets!

Granting the settlement its own mint is a gift and a curse. It will please the citizens, who will now see their own culture stamped onto their currency, and will be a boost to trade. But beware, too much freedom leads to dangerous ambitions. When settlements feel more independent, they might start imagining themselves free. Letting them mint their own coins might make them happy, but it’s only a matter of time before they start wanting more than just money. Proceed with caution!

Historically, the mint was a source of wealth and control. The Ptolemies, for example, tried to make an inner economy and only allowed to use their coins. The mint in many cases was a symbol of independence. In case of Bosporan Kingdom, during the time of consolidation of power, kings allowed mint only in the capital, while before there were at least 5-6 another mints. The decentralization of the kingdom in the II BCE, even without any written sources, could be seen through the sudden appearance of new minting locations. The person who controlled the mint influenced all others who used those coins, as he decided: what will be on coin (propaganda), from which metal it will be made, and how much was the coin worth.

| | |
|---|---|
| Cost | 8,000 denarii |
| Build time | 5 turns |
| Minimum settlement | city |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 16 factions, listed in the condition below (`minting_factions`)
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Local Market at Forum or above is built here
- Not Centralized Mint or Treasury
- no building tagged `civic` is built or queued here (`no_other_civic`)
- Dependency or Indirect Rule — or — the settlement is the AI's
- Not Homeland region

<details>
<summary>Show the condition as the game files write it</summary>

- `minting_factions and nobuilding and building_present_min_level market forum and not_centralized_mint and no_other_civic and indirect_govs or not is_player and not_homeland`

</details>

**What it does**

<details>
<summary>Show 17 effects that apply only in the circumstances shown</summary>

- +6 taxable income — only when `not copper_building_supply and not resource silver and minting_factions`
- +10 taxable income — only when `minting_factions and copper_building_supply and not resource silver`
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
- +4 public order (happiness) — only when `minting_factions`
- -1 public order (law) — only when `minting_factions`
- This place of coin-making serves no purpose to our people. Take what can be carried and burn it down — only when `not minting_factions`

</details>

> **Excludes:** building this rules out Homeland at Homeland or above, State Mint (Civic). Choose deliberately — this is not reversible by demolition in every case.


<details>
<summary>What the shorthands in those conditions stand for (8)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `copper_building_supply` | `resource copper or hidden_resource copper_supply_built factionwide` |
| `homeland` | any one of 221 alternatives — too long to quote here |
| `indirect_govs` | `building_present governmentA or building_present governmentB` |
| `minting_factions` | `factions { carthaginian, barbarian, iberian, celtiberian, eastern, anatolian, illyrian, egyptian, thracian, iranian, arab, indian, greek, w_hellenistic, e_hellenistic, roman, }` |
| `no_other_civic` | `no_building_tagged civic queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_centralized_mint` | `not building_present centralized_mint` |
| `not_homeland` | `not homeland and not building_present_min_level governmentD gov4` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
