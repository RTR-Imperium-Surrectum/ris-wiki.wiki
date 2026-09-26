# Lead Industry

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

A single-level building: there is nothing to upgrade it into.


## Lead Exports (Special exports)

![Lead Exports (Special exports)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__lead_supply.png)

**Making aqueducts run and baths just a little bit more dangerous by spreading lead through the empire, one pipe at a time.**

This region provides the empire with a steady flow of lead, filling pipes, tiles, and, occasionally, that weird little trinket you don’t really need but feel good buying.

As lead spreads throughout the nation, so does your people luxury, after all, how else would they drink water or pretend to care about their sanitation?

The pipes may leak a bit, but that’s just the price of progress.

| | |
|---|---|
| Cost | 13,000 denarii |
| Build time | 10 turns |
| Minimum settlement | city |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Market or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the lead resource
- anywhere in your empire does not have the hidden resource `lead_supply_built` (`not_lead_supply_built`)
- Direct Rule or Homeland
- Mines (Industry) at Deep Mining Complex (Industry) or above is built here
- no building tagged `metals` is built or queued here (`no_other_metals`)

<details>
<summary>Show the condition as the game files write it (the player's part)</summary>

- `factions { all, } and building_present_min_level market market and nobuilding and resource lead and not_lead_supply_built and direct_govs and building_present_min_level mines mines+1 and no_other_metals`

</details>

**What it does**

> **"True income is below \| IGNORE:" on the building card.** The number the game prints after that label is this level's mining value (listed below as *mining income*, or as a *mine resource* bonus added to the mine's), and it is a multiplier, not money. Each turn the settlement earns 5 × that value × the worth of the region's minerals (each mineral's trade value times how much of it the region holds). The mod labels the raw number IGNORE because the money you actually get is written out on the card lines underneath it: *Mining income from …: +N per turn*.

- +2 trade income
- -5 public order (happiness)
- -3 population growth
- (Faction) Water and Sanitation buildings (tier 3-5) gain +1 health (does not stack with local lead)
- (Faction) Metalworkers gain a tax bonus (does not stack with local lead, iron or iron supply)

<details>
<summary>Show 22 effects that apply only in the circumstances shown</summary>

- mine resource +3 — only when `not no_other_government`
- Mining income from coal: +15 per turn — only when `resource coal and hidden_resource qty_coal_1 and not no_other_government`
- Mining income from coal: +30 per turn — only when `resource coal and hidden_resource qty_coal_2 and not no_other_government`
- Mining income from copper: +30 per turn — only when `resource copper and hidden_resource qty_copper_1 and not no_other_government`
- Mining income from copper: +60 per turn — only when `resource copper and hidden_resource qty_copper_2 and not no_other_government`
- Mining income from copper: +90 per turn — only when `resource copper and hidden_resource qty_copper_3 and not no_other_government`
- Mining income from gold: +45 per turn — only when `resource gold and hidden_resource qty_gold_1 and not no_other_government`
- Mining income from gold: +90 per turn — only when `resource gold and hidden_resource qty_gold_2 and not no_other_government`
- Mining income from gold: +135 per turn — only when `resource gold and hidden_resource qty_gold_3 and not no_other_government`
- Mining income from iron: +15 per turn — only when `resource iron and hidden_resource qty_iron_1 and not no_other_government`
- Mining income from iron: +30 per turn — only when `resource iron and hidden_resource qty_iron_2 and not no_other_government`
- Mining income from iron: +45 per turn — only when `resource iron and hidden_resource qty_iron_3 and not no_other_government`
- Mining income from lead: +15 per turn — only when `resource lead and hidden_resource qty_lead_1 and not no_other_government`
- Mining income from lead: +30 per turn — only when `resource lead and hidden_resource qty_lead_2 and not no_other_government`
- Mining income from lead: +45 per turn — only when `resource lead and hidden_resource qty_lead_3 and not no_other_government`
- Mining income from silver: +45 per turn — only when `resource silver and hidden_resource qty_silver_1 and not no_other_government`
- Mining income from silver: +90 per turn — only when `resource silver and hidden_resource qty_silver_2 and not no_other_government`
- Mining income from silver: +135 per turn — only when `resource silver and hidden_resource qty_silver_3 and not no_other_government`
- Mining income from silver: +180 per turn — only when `resource silver and hidden_resource qty_silver_4 and not no_other_government`
- Mining income from tin: +30 per turn — only when `resource tin and hidden_resource qty_tin_1 and not no_other_government`
- Mining income from tin: +60 per turn — only when `resource tin and hidden_resource qty_tin_2 and not no_other_government`
- Mining income from tin: +90 per turn — only when `resource tin and hidden_resource qty_tin_3 and not no_other_government`

</details>


<details>
<summary>What the shorthands in those conditions stand for (5)</summary>

| Shorthand | Stands for |
|---|---|
| `direct_govs` | `building_present governmentC or building_present governmentD` |
| `no_other_government` | `no_building_tagged government queued` |
| `no_other_metals` | `no_building_tagged metals queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_lead_supply_built` | `not hidden_resource lead_supply_built factionwide` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
