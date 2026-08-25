# Tar Gatherer (Industry) chain

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Tar Gatherer (Industry) → Pitch Rendering Kilns (Industry) → Pitch Exports (Industry)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__trader.png" alt="" width="28"> | Tar Gatherer (Industry) | 1,000 | 2 | town | Pitch Rendering Kilns (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__market.png" alt="" width="28"> | Pitch Rendering Kilns (Industry) | 2,000 | 4 | large town | Pitch Exports (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__forum.png" alt="" width="28"> | Pitch Exports (Industry) | 6,000 | 6 | city | — |

Costs in denarii, build time in turns.

## Tar Gatherer (Industry)

![Tar Gatherer (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__trader.png)

_The game ships no picture of its own for this level and shows the Local Barter picture instead._

**A site for gathering pitch.**

At this remote site workers gather the mysterious and usefull substances that can make any surface waterproof, especially handy for ships, which you generally want to be watertight. In Mesopotamia and at the dead sea liquid naptha and bitumen naturally bubble up from depths unknown. While in the forests of the mediterranean and the north resinous woods like pine are gathered and burned in clay pits to produce tar. No matter the source the work is dirty, smelly and difficult.

| | |
|---|---|
| Cost | 1,000 denarii |
| Build time | 2 turns |
| Minimum settlement | town |
| Upgrades to | Pitch Rendering Kilns (Industry) |

**What it does**

- +8 taxable income

## Pitch Rendering Kilns (Industry)

![Pitch Rendering Kilns (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__market.png)

_The game ships no picture of its own for this level and shows the Local Market picture instead._

**Pitch processing kilns further refine the gathered pitch.**

The pitch that is gathered here was previously directly brought to town, but now that we have build up the kilns necessary to further refine the pitch we can create a more valuable product.

| | |
|---|---|
| Cost | 2,000 denarii |
| Build time | 4 turns |
| Minimum settlement | large town |
| Upgrades to | Pitch Exports (Industry) |

**What it does**

- +10 taxable income
- +1 trade income
- -1 population growth _(player only)_
- -1 public order (happiness) _(player only)_

<details>
<summary>Show 3 effects that apply only in the circumstances shown</summary>

- construction cost bonus defensive +10 — only when `hidden_resource aor_babylonian or hidden_resource assyrian`
- -1 population growth — only when `building_present_min_level pitch_gathering pitch_2 and not is_player`
- -1 public order (happiness) — only when `building_present_min_level pitch_gathering pitch_2 and not is_player`

</details>

## Pitch Exports (Industry)

![Pitch Exports (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__forum.png)

_The game ships no picture of its own for this level and shows the Forum picture instead._

**A great industry supplying pitch to our factions shipyards.**

All over the coasts great shipyards turn out and maintain numerous warships and ships of trade. But to do so they require massive amounts of pitch to keep our sailors from a watery grave. This region has developed the production capacity to meet this demand. Throughout the evening and the night the sky lights up from the fires of the rendering kilns.

| | |
|---|---|
| Cost | 6,000 denarii |
| Build time | 6 turns |
| Minimum settlement | city |

**What it does**

- +12 taxable income
- +2 trade income
- -1 population growth _(player only)_
- -1 public order (happiness) _(player only)_

<details>
<summary>Show 3 effects that apply only in the circumstances shown</summary>

- construction cost bonus defensive +15 — only when `hidden_resource aor_babylonian or hidden_resource assyrian`
- -1 population growth — only when `building_present_min_level pitch_gathering pitch_supply and not is_player`
- -1 public order (happiness) — only when `building_present_min_level pitch_gathering pitch_supply and not is_player`

</details>

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
