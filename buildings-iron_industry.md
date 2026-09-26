# Iron Industry

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

A single-level building: there is nothing to upgrade it into.


## Iron Exports (Special exports)

![Iron Exports (Special exports)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__iron_supply.png)

**Here, metal can be poured, moulded and shaped into strength, wealth, and occasional cooking implements.**

At the foundry, molten iron flows like fine wine at a victory feast, only it's less drinkable and more deadly.

Here, everything gets the iron treatment: from weapons that will cleave through shields to plows that will turn your fields into lunch.

This place is where iron gets beaten into submission, shaped into anything from armor to the occasional badly made frying pan. If it’s made of iron, it came from here.

| | |
|---|---|
| Cost | 15,000 denarii |
| Build time | 10 turns |
| Minimum settlement | city |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Market or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Direct Rule or Homeland
- no building tagged `metals` is built or queued here (`no_other_metals`)
- anywhere in your empire does not have the hidden resource `iron_supply_built` (`not_iron_supply_built`)
- the region has the iron resource and Mines (Industry) at Deep Mining Complex (Industry) or above is built here (`iron_exports_mine`) — or — the region has the hidden resource `iron_trade_centre` and Trade Port at Trade Port or above is built here (`iron_exports_locations`)

<details>
<summary>Show the condition as the game files write it (the player's part)</summary>

- `factions { all, } and building_present_min_level market market and nobuilding and direct_govs and no_other_metals and not_iron_supply_built and iron_exports_mine or iron_exports_locations`

</details>

**What it does**

> **"True income is below \| IGNORE:" on the building card.** The number the game prints after that label is this level's mining value (listed below as *mining income*, or as a *mine resource* bonus added to the mine's), and it is a multiplier, not money. Each turn the settlement earns 5 × that value × the worth of the region's minerals (each mineral's trade value times how much of it the region holds). The mod labels the raw number IGNORE because the money you actually get is written out on the card lines underneath it: *Mining income from …: +N per turn*.

- +2 trade income
- (Faction) You can now build Weaponsmiths in all regions
- (Faction) You can now build Metalworkers in all regions
- (Faction) Weaponsmiths gain +1 melee attack (can stack with coal on Tier 3) and +1 missile attack. Tier 2 Weaponsmiths also gain +1 armour (does not stack with local iron, copper, flax, livestock)
- (Faction) Metalworkers gain a tax bonus (does not stack with local iron, lead or lead supply)

<details>
<summary>Show 25 effects that apply only in the circumstances shown</summary>

- -2 public order (happiness) — only when `not hidden_resource iron_trade_centre`
- -1 population growth — only when `not hidden_resource iron_trade_centre`
- mine resource +3 — only when `not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from coal: +15 per turn — only when `resource coal and hidden_resource qty_coal_1 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from coal: +30 per turn — only when `resource coal and hidden_resource qty_coal_2 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from copper: +30 per turn — only when `resource copper and hidden_resource qty_copper_1 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from copper: +60 per turn — only when `resource copper and hidden_resource qty_copper_2 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from copper: +90 per turn — only when `resource copper and hidden_resource qty_copper_3 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from copper: +120 per turn — only when `resource copper and hidden_resource qty_copper_4 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from gold: +45 per turn — only when `resource gold and hidden_resource qty_gold_1 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from gold: +90 per turn — only when `resource gold and hidden_resource qty_gold_2 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from gold: +135 per turn — only when `resource gold and hidden_resource qty_gold_3 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from iron: +15 per turn — only when `resource iron and hidden_resource qty_iron_1 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from iron: +30 per turn — only when `resource iron and hidden_resource qty_iron_2 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from iron: +45 per turn — only when `resource iron and hidden_resource qty_iron_3 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from iron: +60 per turn — only when `resource iron and hidden_resource qty_iron_4 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from iron: +75 per turn — only when `resource iron and hidden_resource qty_iron_5 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from lead: +15 per turn — only when `resource lead and hidden_resource qty_lead_1 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from lead: +30 per turn — only when `resource lead and hidden_resource qty_lead_2 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from lead: +45 per turn — only when `resource lead and hidden_resource qty_lead_3 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from silver: +45 per turn — only when `resource silver and hidden_resource qty_silver_1 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from silver: +90 per turn — only when `resource silver and hidden_resource qty_silver_2 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from silver: +135 per turn — only when `resource silver and hidden_resource qty_silver_3 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from tin: +30 per turn — only when `resource tin and hidden_resource qty_tin_1 and not no_other_government and not hidden_resource iron_trade_centre`
- Mining income from tin: +60 per turn — only when `resource tin and hidden_resource qty_tin_2 and not no_other_government and not hidden_resource iron_trade_centre`

</details>


<details>
<summary>What the shorthands in those conditions stand for (7)</summary>

| Shorthand | Stands for |
|---|---|
| `direct_govs` | `building_present governmentC or building_present governmentD` |
| `iron_exports_locations` | `hidden_resource iron_trade_centre and building_present_min_level port_buildings port` |
| `iron_exports_mine` | `resource iron and building_present_min_level mines mines+1` |
| `no_other_government` | `no_building_tagged government queued` |
| `no_other_metals` | `no_building_tagged metals queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_iron_supply_built` | `not hidden_resource iron_supply_built factionwide` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
