# Copper Industry

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

A single-level building: there is nothing to upgrade it into.


## Copper Exports (Special exports)

![Copper Exports (Special exports)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__copper_supply.png)

**Copper’s the secret sauce of wealth, trade it, use it, wear it.**

The copper market is where wealth flows as freely as the molten metal itself.

Traders swap ingots, crafted goods, and, let’s be honest, a fair amount of gossip. Copper may not be the flashiest metal, but it’s the one that keeps everything ticking: from armor for your soldiers to the cups in your kitchen.

It’s a bustling hub of industry, commerce, and endless haggling for that extra shiny trinket.

| | |
|---|---|
| Cost | 14,000 denarii |
| Build time | 10 turns |
| Minimum settlement | city |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Market or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the copper resource
- Direct Rule or Homeland
- Mines (Industry) at Deep Mining Complex (Industry) or above is built here
- no building tagged `metals` is built or queued here (`no_other_metals`)
- anywhere in your empire does not have the hidden resource `copper_supply_built` (`not_copper_supply_built`)

<details>
<summary>Show the condition as the game files write it (the player's part)</summary>

- `factions { all, } and building_present_min_level market market and nobuilding and resource copper and direct_govs and building_present_min_level mines mines+1 and no_other_metals and not_copper_supply_built`

</details>

**What it does**

> **"True income is below \| IGNORE:" on the building card.** The number the game prints after that label is this level's mining value (listed below as *mining income*, or as a *mine resource* bonus added to the mine's), and it is a multiplier, not money. Each turn the settlement earns 5 × that value × the worth of the region's minerals (each mineral's trade value times how much of it the region holds). The mod labels the raw number IGNORE because the money you actually get is written out on the card lines underneath it: *Mining income from …: +N per turn*.

- +2 trade income
- -3 public order (happiness)
- -2 population growth
- (Faction) Weaponsmiths gain +1 armour (does not stack with local copper, iron, flax, livestock)
- (Faction) Metalworkers gain a trade bonus, this bonus is further increased if tin is also available (locally or supplied)
- (Faction) Mints gain a tax bonus

<details>
<summary>Show 23 effects that apply only in the circumstances shown</summary>

- mine resource +4 — only when `not no_other_government`
- Mining income from coal: +20 per turn — only when `resource coal and hidden_resource qty_coal_1 and not no_other_government`
- Mining income from copper: +40 per turn — only when `resource copper and hidden_resource qty_copper_1 and not no_other_government`
- Mining income from copper: +80 per turn — only when `resource copper and hidden_resource qty_copper_2 and not no_other_government`
- Mining income from copper: +120 per turn — only when `resource copper and hidden_resource qty_copper_3 and not no_other_government`
- Mining income from copper: +160 per turn — only when `resource copper and hidden_resource qty_copper_4 and not no_other_government`
- Mining income from copper: +200 per turn — only when `resource copper and hidden_resource qty_copper_5 and not no_other_government`
- Mining income from gold: +60 per turn — only when `resource gold and hidden_resource qty_gold_1 and not no_other_government`
- Mining income from gold: +120 per turn — only when `resource gold and hidden_resource qty_gold_2 and not no_other_government`
- Mining income from gold: +180 per turn — only when `resource gold and hidden_resource qty_gold_3 and not no_other_government`
- Mining income from gold: +240 per turn — only when `resource gold and hidden_resource qty_gold_4 and not no_other_government`
- Mining income from iron: +20 per turn — only when `resource iron and hidden_resource qty_iron_1 and not no_other_government`
- Mining income from iron: +40 per turn — only when `resource iron and hidden_resource qty_iron_2 and not no_other_government`
- Mining income from iron: +80 per turn — only when `resource iron and hidden_resource qty_iron_4 and not no_other_government`
- Mining income from lead: +20 per turn — only when `resource lead and hidden_resource qty_lead_1 and not no_other_government`
- Mining income from lead: +40 per turn — only when `resource lead and hidden_resource qty_lead_2 and not no_other_government`
- Mining income from lead: +60 per turn — only when `resource lead and hidden_resource qty_lead_3 and not no_other_government`
- Mining income from silver: +60 per turn — only when `resource silver and hidden_resource qty_silver_1 and not no_other_government`
- Mining income from silver: +120 per turn — only when `resource silver and hidden_resource qty_silver_2 and not no_other_government`
- Mining income from silver: +180 per turn — only when `resource silver and hidden_resource qty_silver_3 and not no_other_government`
- Mining income from tin: +40 per turn — only when `resource tin and hidden_resource qty_tin_1 and not no_other_government`
- Mining income from tin: +80 per turn — only when `resource tin and hidden_resource qty_tin_2 and not no_other_government`
- Mining income from tin: +200 per turn — only when `resource tin and hidden_resource qty_tin_5 and not no_other_government`

</details>


<details>
<summary>What the shorthands in those conditions stand for (5)</summary>

| Shorthand | Stands for |
|---|---|
| `direct_govs` | `building_present governmentC or building_present governmentD` |
| `no_other_government` | `no_building_tagged government queued` |
| `no_other_metals` | `no_building_tagged metals queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_copper_supply_built` | `not hidden_resource copper_supply_built factionwide` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
