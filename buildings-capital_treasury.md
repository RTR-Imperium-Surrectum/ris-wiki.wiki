# Capital Treasury

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

4 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Small Treasury → Treasury → Great Treasury → Imperial Treasury**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__treasury.png" alt="" width="56"> | [Small Treasury](#small-treasury) | 5,000 | 2 | town | Treasury |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__large_treasury.png" alt="" width="56"> | [Treasury](#treasury) | 10,000 | 8 | large town | Great Treasury |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__great_treasury.png" alt="" width="56"> | [Great Treasury](#great-treasury) | 15,000 | 12 | city | Imperial Treasury |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__imperial_treasury.png" alt="" width="56"> | [Imperial Treasury](#imperial-treasury) | 19,000 | 14 | large city | — |

Costs in denarii, build time in turns.

## Small Treasury

![Small Treasury](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__treasury.png)

**This building represents the wealth this region has amassed. By capturing other factional treasuries, you will drastically hurt your enemies and cripple their economy.**

Even a small capital must keep its coin somewhere, lest it end up in the hands of thieves, or worse, politicians.

Every city requires a secure place to store its wealth, and this small treasury ensures that tax revenue does not mysteriously vanish between collection and expenditure. Guarded by trusted officials (or at least the ones who haven't been caught yet), it holds the funds necessary for governance, military upkeep, and the occasional lavish festival to keep the people from rioting.

_Wording varies by culture: 5 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 5,000 denarii |
| Build time | 2 turns |
| Minimum settlement | town |
| Upgrades to | Treasury |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 13 factions, listed in the condition below
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the hidden resource `capital`
- Direct Rule or Homeland — or — the settlement is the AI's

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { carthaginian, iberian, eastern, anatolian, illyrian, thracian, iranian, arab, indian, greek, w_hellenistic, e_hellenistic, roman, } and nobuilding and hidden_resource capital and direct_govs or not is_player`

</details>

**What it does**

<details>
<summary>Show 4 effects that apply only in the circumstances shown</summary>

- +1 trade income — only when `hidden_resource capital`
- +5 taxable income — only when `hidden_resource capital`
- +1 public order (law) — only when `hidden_resource capital`
- Treasury bonuses only apply in your own current capital, if you moved your capital destroy it in the old capital. If you've captured another factions capital this is yours to plunder! — only when `not hidden_resource capital`

</details>

## Treasury

![Treasury](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__large_treasury.png)

**This building represents the wealth this region has amassed. By capturing other factional treasuries, you will drastically hurt your enemies and cripple their economy.**

A great city needs a great treasury, and great accountants to ensure nobody ‘misplaces’ the coin.

As Rome expands, so too does its need for financial oversight. This treasury, reinforced and watched by the quaestors, the elected officials who supervise the state treasury and conduct audits, houses the growing wealth of the Republic: tax revenues, tributes from allies (both willing and unwilling), and the vast spoils of war. From these coffers, roads are paved, temples rise, and legions march forth. Just don't ask where last year's surplus went.

In Roman mythology, Saturn ruled during the Golden Age, and he continued to be associated with wealth. His temple housed the treasury, the aerarium, where the Roman Republic's reserves of gold and silver were stored. The state archives and the insignia and official scale for the weighing of metals were also housed there.

_Wording varies by culture: 5 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 10,000 denarii |
| Build time | 8 turns |
| Minimum settlement | large town |
| Upgrades to | Great Treasury |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 13 factions, listed in the condition below
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the hidden resource `capital`
- Direct Rule or Homeland — or — the settlement is the AI's

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { carthaginian, iberian, eastern, anatolian, illyrian, thracian, iranian, arab, indian, greek, w_hellenistic, e_hellenistic, roman, } and nobuilding and hidden_resource capital and direct_govs or not is_player`

</details>

**What it does**

<details>
<summary>Show 4 effects that apply only in the circumstances shown</summary>

- +2 trade income — only when `hidden_resource capital`
- +10 taxable income — only when `hidden_resource capital`
- +1 public order (law) — only when `hidden_resource capital`
- Treasury bonuses only apply in your own current capital, if you moved your capital destroy it in the old capital. If you've captured another factions capital this is yours to plunder! — only when `not hidden_resource capital`

</details>

## Great Treasury

![Great Treasury](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__great_treasury.png)

**This building represents the wealth this region has amassed. By capturing other factional treasuries, you will drastically hurt your enemies and cripple their economy.**

The Senate and People of Rome ensure that every coin is accounted for. Mostly.

Now housed within mighty vaults, the Republic’s wealth is greater than ever. Taxed from the provinces, seized from defeated enemies, and "gifted" by foreign rulers seeking our favour, these vast reserves stored in the Temple of Saturn fund Rome’s roads, armies, and less-than-subtle bribes. Guarded by the state, managed by officials, and eyed enviously by ambitious men, this treasury is the beating heart of Roman power.

In Roman mythology, Saturn ruled during the Golden Age, and he continued to be associated with wealth. His temple housed the treasury, the aerarium, where the Roman Republic's reserves of gold and silver were stored. The state archives and the insignia and official scale for the weighing of metals were also housed there.

_Wording varies by culture: 6 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 15,000 denarii |
| Build time | 12 turns |
| Minimum settlement | city |
| Upgrades to | Imperial Treasury |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 13 factions, listed in the condition below
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the hidden resource `capital`
- Direct Rule or Homeland — or — the settlement is the AI's

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { carthaginian, iberian, eastern, anatolian, illyrian, thracian, iranian, arab, indian, greek, w_hellenistic, e_hellenistic, roman, } and nobuilding and hidden_resource capital and direct_govs or not is_player`

</details>

**What it does**

<details>
<summary>Show 4 effects that apply only in the circumstances shown</summary>

- +2 trade income — only when `hidden_resource capital`
- +15 taxable income — only when `hidden_resource capital`
- +2 public order (law) — only when `hidden_resource capital`
- Treasury bonuses only apply in your own current capital, if you moved your capital destroy it in the old capital. If you've captured another factions capital this is yours to plunder! — only when `not hidden_resource capital`

</details>

## Imperial Treasury

![Imperial Treasury](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__imperial_treasury.png)

**This building represents the wealth this region has amassed. By capturing other factional treasuries, you will drastically hurt your enemies and cripple their economy.**

Rome’s might is built on its wealth. And its wealth is built on everyone else’s misfortune.

The Republic is no more; an Empire rises in its place. With provinces stretched across the known world, the imperial treasury overflows with tax revenues, war spoils, and tributes from humbled rulers. Coin flows like the Tiber, making sure that the legions are never unpaid, building monuments, and ensuring Rome’s eternal rule. Of course, with such great wealth comes even greater corruption, but what is Rome without a few scandals?

_Wording varies by culture: 4 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 19,000 denarii |
| Build time | 14 turns |
| Minimum settlement | large city |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 13 factions, listed in the condition below
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- the region has the hidden resource `capital`
- Direct Rule or Homeland — or — the settlement is the AI's

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { carthaginian, iberian, eastern, anatolian, illyrian, thracian, iranian, arab, indian, greek, w_hellenistic, e_hellenistic, roman, } and nobuilding and hidden_resource capital and direct_govs or not is_player`

</details>

**What it does**

<details>
<summary>Show 4 effects that apply only in the circumstances shown</summary>

- +3 trade income — only when `hidden_resource capital`
- +20 taxable income — only when `hidden_resource capital`
- +2 public order (law) — only when `hidden_resource capital`
- Treasury bonuses only apply in your own current capital, if you moved your capital destroy it in the old capital. If you've captured another factions capital this is yours to plunder! — only when `not hidden_resource capital`

</details>


<details>
<summary>What the shorthands in those conditions stand for (2)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `direct_govs` | `building_present governmentC or building_present governmentD` |
| `nobuilding` | `not hidden_resource nobuild` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
