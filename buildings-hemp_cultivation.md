# Hemp Production

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Hemp Farm (Rural) → Hemp Plantation and Ropemaker (Rural) → Cordage Exports (Rural)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__hemp_1.png" alt="" width="56"> | Hemp Farm (Rural) | 600 | 2 | town | Hemp Plantation and Ropemaker (Rural) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__hemp_2.png" alt="" width="56"> | Hemp Plantation and Ropemaker (Rural) | 1,800 | 3 | large town | Cordage Exports (Rural) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__hemp_supply.png" alt="" width="56"> | Cordage Exports (Rural) | 5,400 | 5 | city | — |

Costs in denarii, build time in turns.

## Hemp Farm (Rural)

![Hemp Farm (Rural)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__hemp_1.png)

**A small hemp farm.**

A wonderous fiberous plant has been steadily spreading west across the world, and what better use could it have than to make for some strong ropes. This small farm has specialized in growing hemp and it has become a boon to the fledgling town's economy. Old women sit in the sun and earn some coppers by weaving the hemp into ropes, small cords, bags, sails, fishing nets, bowstrings and sometimes even clothing.

In Iberia and northern Africa meanwhile the hemp plant has not yet appeared, however these areas have something even better, Esparto grass. In the semi-arid hills and plains these resilient prickly shrubs both grow naturally as well as being cultivated. The leaves are harvested with a special stick and after drying and weaving it makes good baskets and the very finest ropes for ships, as esparto ropes are resistant to salt and regular wear and tear. Besides baskets and ropes esparto is also made into slings such as the balearic slingers use!

| | |
|---|---|
| Cost | 600 denarii |
| Build time | 2 turns |
| Minimum settlement | town |
| Upgrades to | Hemp Plantation and Ropemaker (Rural) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the hemp resource
- no building tagged `rural_exploits` is built or queued here (`no_other_rural_exploits`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and nobuilding and resource hemp and no_other_rural_exploits and requires_gov`

</details>

**What it does**

- +6 taxable income

## Hemp Plantation and Ropemaker (Rural)

![Hemp Plantation and Ropemaker (Rural)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__hemp_2.png)

**A sizeable hemp farm with a ropemakers workshop.**

Twisting ropes is no glorious profession but being a ropemaker at least bring the satisfaction of knowing ones creations are making other people's jobs a little easier. At least hemp is not a difficult crop to grow and the ropemaking itself also requires no high learning, but it does require deft hands and patience. The ropemaker has certainly acquired these attributes as his hands have twisted enough cordage for a fleet and a half!

In Iberia and northern Africa meanwhile the hemp plant has not yet appeared, however these areas have something even better, Esparto grass. In the semi-arid hills and plains these resilient prickly shrubs both grow naturally as well as being cultivated. The leaves are harvested with a special stick and after drying and weaving it makes good baskets and the very finest ropes for ships, as esparto ropes are resistant to salt and regular wear and tear. Besides baskets and ropes esparto is also made into slings such as the balearic slingers use!

| | |
|---|---|
| Cost | 1,800 denarii |
| Build time | 3 turns |
| Minimum settlement | large town |
| Upgrades to | Cordage Exports (Rural) |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the hemp resource
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and nobuilding and resource hemp and requires_gov`

</details>

**What it does**

- +12 taxable income

<details>
<summary>Show 4 effects that apply only in the circumstances shown</summary>

- +1 public order (happiness) — only when `not hidden_resource aor_iberian and not hidden_resource aor_libyan and not hidden_resource aor_numidian and factions { indian, scythian, }`
- Additional happiness as people of your culture enjoy using hemp for intoxication — only when `not hidden_resource aor_iberian and not hidden_resource aor_libyan and not hidden_resource aor_numidian and factions { indian, scythian, }`
- +1 trade income — only when `hidden_resource aor_iberian or hidden_resource aor_libyan or hidden_resource aor_numidian`
- Additional trade bonus due to esparto grass instead of hemp in Iberia, Mauretania and Libya — only when `hidden_resource aor_iberian or hidden_resource aor_libyan or hidden_resource aor_numidian`

</details>

## Cordage Exports (Rural)

![Cordage Exports (Rural)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__hemp_supply.png)

**The ropes and sails made here now tie together our fleet and so help tie our empire together.**

What started as a small hemp farm has now become a major industry supplying the naval equipment that our navy, the mercantile fleet and humble fishermen depend on. Like the Fates spin the the cord of life so here the fates of maritime communities all along our coasts are spun, and it must be said their product is a considerably more reliable than that of the Moirai.

In Iberia and northern Africa meanwhile the hemp plant has not yet appeared, however these areas have something even better, Esparto grass. In the semi-arid hills and plains these resilient prickly shrubs both grow naturally as well as being cultivated. The leaves are harvested with a special stick and after drying and weaving it makes good baskets and the very finest ropes for ships, as esparto ropes are resistant to salt and regular wear and tear. Besides baskets and ropes esparto is also made into slings such as the balearic slingers use!

| | |
|---|---|
| Cost | 5,400 denarii |
| Build time | 5 turns |
| Minimum settlement | city |

**Requirements** — all of these must hold before this level can be built.

- any faction
- Local Market at Local Market or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the hemp resource
- anywhere in your empire does not have the hidden resource `hemp_supply_built` (`not_hemp_supply_built`)
- Direct Rule or Homeland

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and building_present_min_level market market and nobuilding and resource hemp and not_hemp_supply_built and direct_govs`

</details>

**What it does**

- +16 taxable income
- (Faction) Ports gain +1 special attack for ships and slingers (does not stack with local hemp, but can stack with pitch and timber on higher level ports)

<details>
<summary>Show 5 effects that apply only in the circumstances shown</summary>

- +2 public order (happiness) — only when `not hidden_resource aor_iberian and not hidden_resource aor_libyan and not hidden_resource aor_numidian and factions { indian, scythian, }`
- Additional happiness as people of your culture enjoy using hemp for intoxication — only when `not hidden_resource aor_iberian and not hidden_resource aor_libyan and not hidden_resource aor_numidian and factions { indian, scythian, }`
- +1 trade income — only when `not hidden_resource aor_iberian and not hidden_resource aor_libyan and not hidden_resource aor_numidian`
- +2 trade income — only when `hidden_resource aor_iberian or hidden_resource aor_libyan or hidden_resource aor_numidian`
- Additional trade bonus due to esparto grass instead of hemp in Iberia, Mauretania and Libya — only when `hidden_resource aor_iberian or hidden_resource aor_libyan or hidden_resource aor_numidian`

</details>


<details>
<summary>What the shorthands in those conditions stand for (5)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `direct_govs` | `building_present governmentC or building_present governmentD` |
| `no_other_rural_exploits` | `no_building_tagged rural_exploits queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_hemp_supply_built` | `not hidden_resource hemp_supply_built factionwide` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
