# Purple Dye Industry

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

4 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Murex Snail Collectors (Industry) → Purple Dye Works (Industry) → Purple Dye Factory (Industry) → Purple Dye Exports (Industry)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__trader.png" alt="" width="56"> | Murex Snail Collectors (Industry) | 2,500 | 2 | large town | Purple Dye Works (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__market.png" alt="" width="56"> | Purple Dye Works (Industry) | 5,000 | 4 | city | Purple Dye Factory (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__forum.png" alt="" width="56"> | Purple Dye Factory (Industry) | 7,500 | 6 | large city | Purple Dye Exports (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__great_forum.png" alt="" width="56"> | Purple Dye Exports (Industry) | 15,000 | 8 | huge city | — |

Costs in denarii, build time in turns.

## Murex Snail Collectors (Industry)

![Murex Snail Collectors (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__trader.png)

_The game ships no picture of its own for this level and shows the Local Barter picture instead._

**A small workshop for extracting purple dye from sea snails has been established, keep your nose plugged!**

No need to kill the poor creature, just prod it until it gives up the goods.

The production of purple dye is just getting started in this region, though the smell of snail extract is already enough to keep most people at a safe distance.

Tyrian Purple, prized since the Bronze Age, is a dye extracted from the murex shellfish which was first produced by the Phoenician city of Tyre. Its difficulty of manufacture, striking purple to red colour range, and resistance to fading made clothing dyed using Tyrian purple highly desirable and expensive, with an ounce of this dye more valuable than gold, at least to aristocrats.

For everyone else, it’s just a bad-smelling job. But a profitable one!

_Wording varies by culture: 2 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 2,500 denarii |
| Build time | 2 turns |
| Minimum settlement | large town |
| Upgrades to | Purple Dye Works (Industry) |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 14 factions, listed in the condition below (`advanced_crafts_factions`)
- Local Market at Local Barter or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the purple dye resource
- no building tagged `heavy_ind` is built or queued here (`no_other_heavy_ind`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `advanced_crafts_factions and building_present_min_level market trader and nobuilding and resource purple_dye and no_other_heavy_ind and requires_gov`

</details>

**What it does**

- +2 trade income
- -1 public order (happiness) _(player only)_

<details>
<summary>Show 1 effect that apply only in the circumstances shown</summary>

- -1 public order (happiness) — only when `not is_player and building_present_min_level purple_dye_production purple_dye_1`

</details>

## Purple Dye Works (Industry)

![Purple Dye Works (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__market.png)

_The game ships no picture of its own for this level and shows the Local Market picture instead._

**A large purple dye industry is flourishing, meeting the demands of the wealthy and influential, and the smell, well, it’s just part of the process.**

The city of Rome wants purple? The city gets purple. Time to expand!

As the demand for Tyrian purple grows across the Roman Republic, so too does the scale of this peculiar industry, filling the air with the unmistakable odor of murex snail dye.

More snails, more dye, more purple cloth, just what every aristocrat dreams of.

Phoenician myth tells the tale of a beautiful sea nymph, Tyrus, and the god Melqart, who sought to win her heart, proving that even gods had to get creative to win over a lover. Melqart dispatched his faithful hound to scour the beaches of modern-day Lebanon in search of a gift for her. When the dog returned, his muzzle was stained violet. When Melqart looked closer, he found in the dog’s teeth a crushed sea snail, oozing and purple. The god’s dog had certainly stumbled on a treasure, and Melqart showed it to Tyrus. Immediately smitten with the color, Tyrus agreed to marry Melqart if he could fashion her a robe in the same vibrant hue. Determined and resourceful, Melqart collected enough sea snails to fulfill the wish of his beloved, and thus “Tyrian purple” was born.

Today, it's not love but wealth that drives the dye industry, so bring on the snails, the dye, and the riches. Just remember to not breathe too deeply.

_Wording varies by culture: 3 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 5,000 denarii |
| Build time | 4 turns |
| Minimum settlement | city |
| Upgrades to | Purple Dye Factory (Industry) |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 14 factions, listed in the condition below (`advanced_crafts_factions`)
- Local Market at Local Market or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the purple dye resource
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `advanced_crafts_factions and building_present_min_level market market and nobuilding and resource purple_dye and requires_gov`

</details>

**What it does**

- +4 trade income
- +1 public order (law)
- -2 public order (happiness) _(player only)_

<details>
<summary>Show 1 effect that apply only in the circumstances shown</summary>

- -2 public order (happiness) — only when `not is_player and building_present_min_level purple_dye_production purple_dye_2`

</details>

## Purple Dye Factory (Industry)

![Purple Dye Factory (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__forum.png)

_The game ships no picture of its own for this level and shows the Forum picture instead._

**Massive-scale purple dye extraction has been established, turning this region into a centre of high-status fashion, despite the smell.**

Nothing says ‘luxury’ quite like a warehouse full of dead snails.

Purple dye production has become a huge industry in this region, with a small city’s worth of snails sacrificed for the nobles desires.

As the wealthy Romans cannot get enough of Tyrian purple, this region is happy to oblige, if you can handle the smell.

While the dye fetches a fortune, the foul stench from the murex sea snail fills the air. From submerging traps to boiling snail glands for days, the process is as laborious as it is putrid.

But the payout is unmatched, as nobles, generals, and even foreign royalty pay a fortune for a robe in Tyrian purple, a dye often compared to the price of gold.

Sure, some may question your wisdom for entering this line of work, but your coffers will silence them all! Money does not stink after all...

_Wording varies by culture: 3 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 7,500 denarii |
| Build time | 6 turns |
| Minimum settlement | large city |
| Upgrades to | Purple Dye Exports (Industry) |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 14 factions, listed in the condition below (`advanced_crafts_factions`)
- Local Market at Forum or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the purple dye resource
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `advanced_crafts_factions and building_present_min_level market forum and nobuilding and resource purple_dye and requires_gov`

</details>

**What it does**

- +6 trade income
- +1 public order (law)
- -3 public order (happiness) _(player only)_

<details>
<summary>Show 1 effect that apply only in the circumstances shown</summary>

- -3 public order (happiness) — only when `not is_player and building_present_min_level purple_dye_production purple_dye_3`

</details>

## Purple Dye Exports (Industry)

![Purple Dye Exports (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__great_forum.png)

_The game ships no picture of its own for this level and shows the Large Forum picture instead._

**Purple dye is being exported far and wide, making the region renowned for this rare and coveted color, bringing in a tidal wave of wealth, and a reputation as the source of aristocratic luxury.**

Even Roman emperors know where to get the finest purple!

With the dye business booming, your region is now the prime exporter of Tyrian purple, being sent across all the Mediterranean.

From kings to emperors, everyone who’s anyone is draping themselves in your luxury fabric.

This region’s coffers are filling with gold as fast as the snails are harvested, and your merchants are enjoying a high-status life themselves.

Their names are mentioned in foreign courts, not for politics or war, but for the finest purple robes that money can buy.

This region now supplies your empire with purple dye, owning the colour of royalty gives us not only riches, but also a law bonus in all our regions.

_Wording varies by culture: 7 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 15,000 denarii |
| Build time | 8 turns |
| Minimum settlement | huge city |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 14 factions, listed in the condition below (`advanced_crafts_factions`)
- Local Market at Large Forum or above is built here
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the purple dye resource
- anywhere in your empire does not have the hidden resource `purple_dye_supply_built` (`not_purple_dye_supply_built`)
- Direct Rule or Homeland

<details>
<summary>Show the condition as the game files write it</summary>

- `advanced_crafts_factions and building_present_min_level market great_forum and nobuilding and resource purple_dye and not_purple_dye_supply_built and direct_govs`

</details>

**What it does**

- +7 trade income
- -4 public order (happiness) _(player only)_
- (Faction) Minor, large and huge cities gain +5% law
- (Faction) Textile industries (tier 2-3) gain +10% trade, on tier 3 textiles purple dye can stack with 'regular' dyes

<details>
<summary>Show 1 effect that apply only in the circumstances shown</summary>

- -4 public order (happiness) — only when `not is_player and building_present_min_level purple_dye_production purple_dye_3`

</details>


<details>
<summary>What the shorthands in those conditions stand for (6)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `advanced_crafts_factions` | `factions { carthaginian, eastern, anatolian, egyptian, iranian, indian, greek, w_hellenistic, e_hellenistic, roman, ethiopian, arab, libyan, iberian, }` |
| `direct_govs` | `building_present governmentC or building_present governmentD` |
| `no_other_heavy_ind` | `no_building_tagged heavy_ind queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_purple_dye_supply_built` | `not hidden_resource purple_dye_supply_built factionwide` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
