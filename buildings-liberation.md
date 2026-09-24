# Government (liberation)

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

A single-level building: there is nothing to upgrade it into.

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.

## Abandon Settlement

![Abandon Settlement](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__liberation.png)

**A choice has been made to grant the citizens of this settlement full autonomy!**

By choosing this policy, you will abandon this settlement, withdrawing your garrison from it at the end of this turn!

Sometimes, withdrawal is the best option for a general. Our Republic reach is never without limit, and holding every conquered town comes at a cost, in grain, in coin, in soldiers who might be better used elsewhere. Rather than lose men and treasure defending a place of little worth, commanders often have to pull back, leaving the population to fend for itself.

Such decisions are rarely made lightly. A garrison withdrawn is a city lost, and a city lost may not remain empty for long. If old loyalties still burn beneath the surface, the departure of one master often means the return of another.

Strategy

By constructing this building, your garrison will withdraw from this settlement at the end of the turn. The population will rise against what remains of your authority, and any troops left behind will be expelled. Should this settlement lie within the historical heartland of another faction that still survives, it has a strong chance of falling back under that faction's rule.

_Wording varies by culture: 7 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 100 denarii |
| Build time | 1 turn |
| Minimum settlement | town |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the settlement is yours
- Building this item requires the destruction of an existing government building
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region does not have the hidden resource `capital` (`not_capital`)
- Not Homeland region

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and is_player and no_other_government and nobuilding and not_capital and not_homeland`

</details>

_No effects are declared for this level._

> **Excludes:** building this rules out Homeland at Homeland or above. Choose deliberately — this is not reversible by demolition in every case.


<details>
<summary>What the shorthands in those conditions stand for (5)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `homeland` | any one of 221 alternatives — too long to quote here |
| `no_other_government` | `no_building_tagged government queued` |
| `nobuilding` | `not hidden_resource nobuild` |
| `not_capital` | `not hidden_resource capital` |
| `not_homeland` | `not homeland and not building_present_min_level governmentD gov4` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
