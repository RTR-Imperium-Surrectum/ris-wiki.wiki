# Traders

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

5 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Local Barter → Local Market → Forum → Large Forum → Great Forum**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__trader.png" alt="" width="56"> | [Local Barter](#local-barter) | 1,000 | 2 | town | Local Market |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__market.png" alt="" width="56"> | [Local Market](#local-market) | 2,500 | 4 | large town | Forum |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__forum.png" alt="" width="56"> | [Forum](#forum) | 4,000 | 6 | city | Large Forum |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__great_forum.png" alt="" width="56"> | [Large Forum](#large-forum) | 7,000 | 8 | large city | Great Forum |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__curia.png" alt="" width="56"> | [Great Forum](#great-forum) | 12,000 | 10 | huge city | — |

Costs in denarii, build time in turns.

## Local Barter

![Local Barter](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__trader.png)

**The Local Barter trades some local produce to other settlements increasing - in a small way - the wealth of the community.**

The people of this outpost have started trading, despite the lack of a formal market stand. Grain, wine, and simple wares pass between hands under makeshift roofs. Without weights or coinage, bartering is guided by custom and the reputation of the traders. A retired centurion might offer cured pork in return for local cloth; a freedman trades in gossip as much as goods. In time, this small space will give rise to paved stalls, porticoes, and a bustling forum, but for now, it is the best place to barter.

It's still the best place to make a quick coin or a thousand! The Local Barter also allows you to take the local produce to other settlements, increasing - in a small way - the wealth of the community. Bartering carries risks, but it is an excellent way of increasing wealth, because settlements and nations flourish when they are mutually supporting, not attempting to be entirely self sufficient.

Trade can, of course, be taxed. It can also be improved when this building is upgraded.

_Wording varies by culture: 9 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 1,000 denarii |
| Build time | 2 turns |
| Minimum settlement | town |
| Upgrades to | Local Market |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and nobuilding and requires_gov`

</details>

**What it does**

- +2 taxable income

<details>
<summary>Show 5 effects that apply only in the circumstances shown</summary>

- +2 trade income — only when `port`
- +6 trade income — only when `not port and not hidden_resource inland_trade_centre`
- +8 trade income — only when `not port and hidden_resource inland_trade_centre`
- Additonal trade bonus due to this being an inland region — only when `not port`
- Additonal trade bonus due to this being an important inland trade centre — only when `hidden_resource inland_trade_centre`

</details>

## Local Market

![Local Market](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__market.png)

**An organised Market allows locals to trade and brings in outside traders too. Many goods are available, including information - at the right price.**

As a settlement grows the returns on trade improve too, as long as merchants are encouraged to do business. An organised Market allows locals to trade and brings in outside traders too. It's a place for people to meet, buy and sell, and catch up on gossip. Many goods are available, including information - at the right price.

Trade can, of course, be taxed. It can also be improved when this building is upgraded.

The Market is also a place to hire those who specialise in the information business.

_Wording varies by culture: 3 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 2,500 denarii |
| Build time | 4 turns |
| Minimum settlement | large town |
| Upgrades to | Forum |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and nobuilding and requires_gov`

</details>

**What it does**

- +1 public order (happiness)
- +3 taxable income
- up to 1 Assassin can be recruited in this settlement
- up to 1 Spy can be recruited in this settlement

<details>
<summary>Show 6 effects that apply only in the circumstances shown</summary>

- +3 trade income — only when `port`
- +9 trade income — only when `not port and not hidden_resource inland_trade_centre`
- +12 trade income — only when `not port and hidden_resource inland_trade_centre`
- allows recruiting Spies — only when `requires_gov`
- Additonal trade bonus due to this being an inland region — only when `not port`
- Additonal trade bonus due to this being an important inland trade centre — only when `hidden_resource inland_trade_centre`

</details>

## Forum

![Forum](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__forum.png)

Trade flourishes where it is encouraged. The Forum is a meeting place as much as a trading centre, and almost anything can be bought here, when the price is right.

In the hustle and bustle of this busy market anything and everything is for sale, even a man's secrets - or his sudden death!

Trade can, of course, be taxed. It can also be improved when this building is upgraded.

_Wording varies by culture: 6 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 4,000 denarii |
| Build time | 6 turns |
| Minimum settlement | city |
| Upgrades to | Large Forum |

**Requirements** — all of these must hold before this level can be built.

- any faction
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { all, } and nobuilding and requires_gov`

</details>

**What it does**

- +1 public order (happiness)
- +4 taxable income
- +1 population growth
- up to 1 Assassin can be recruited in this settlement
- up to 2 Spies can be recruited in this settlement

<details>
<summary>Show 7 effects that apply only in the circumstances shown</summary>

- +4 trade income — only when `port`
- +12 trade income — only when `not port and not hidden_resource inland_trade_centre`
- +16 trade income — only when `not port and hidden_resource inland_trade_centre`
- allows recruiting Spies — only when `requires_gov`
- allows recruiting Assassins — only when `requires_gov`
- Additonal trade bonus due to this being an inland region — only when `not port`
- Additonal trade bonus due to this being an important inland trade centre — only when `hidden_resource inland_trade_centre`

</details>

## Large Forum

![Large Forum](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__great_forum.png)

If it can't be bought or sold somewhere among the traders in the Great Forum, then 'it' probably isn't worth bothering about, whatever it might be. This is the great centre of all business in a city, a place where goods from across the known world can be found. Anything - even a man's loyalty, his secrets or his demise - can be bought when the price is right.

Such extensive trading activity can, of course, be taxed. It can also be improved when this building is upgraded.

_Wording varies by culture: 5 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 7,000 denarii |
| Build time | 8 turns |
| Minimum settlement | large city |
| Upgrades to | Great Forum |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 15 factions, listed in the condition below
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { carthaginian, iberian, eastern, anatolian, iranian, arab, ethiopian, indian, libyan, parni, egyptian, greek, w_hellenistic, e_hellenistic, roman, } and nobuilding and requires_gov`

</details>

**What it does**

- +2 public order (happiness)
- +5 taxable income
- +1 population growth
- up to 1 Assassin can be recruited in this settlement
- up to 2 Spies can be recruited in this settlement

<details>
<summary>Show 7 effects that apply only in the circumstances shown</summary>

- +5 trade income — only when `port`
- +15 trade income — only when `not port and not hidden_resource inland_trade_centre`
- +20 trade income — only when `not port and hidden_resource inland_trade_centre`
- allows recruiting Spies — only when `requires_gov`
- allows recruiting Assassins — only when `requires_gov`
- Additonal trade bonus due to this being an inland region — only when `not port`
- Additonal trade bonus due to this being an important inland trade centre — only when `hidden_resource inland_trade_centre`

</details>

## Great Forum

![Great Forum](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__curia.png)

The Great Forum is the commercial hub of many provinces, a place where the great and the good meet. Anything imaginable is available to a man with gold in his purse. Trade flourishes when the merchant and ruling classes mingle.

The merchants control all trade within a region, bringing in riches and exotic goods in the process. They supply luxuries to guarantee the goodwill of the political class; that trade is taxed (to the hilt, if need be) as well is just another part of the cost of doing business.

_Wording varies by culture: 4 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 12,000 denarii |
| Build time | 10 turns |
| Minimum settlement | huge city |

**Requirements** — all of these must hold before this level can be built.

- your faction is one of 13 factions, listed in the condition below
- the region does not have the hidden resource `nobuild` (`nobuilding`)
- Government Building

<details>
<summary>Show the condition as the game files write it</summary>

- `factions { carthaginian, iberian, libyan, eastern, arab, ethiopian, indian, anatolian, iranian, greek, w_hellenistic, e_hellenistic, roman, } and nobuilding and requires_gov`

</details>

**What it does**

- +3 public order (happiness)
- +5 taxable income
- +1 population growth
- up to 2 Spies can be recruited in this settlement
- up to 1 Assassin can be recruited in this settlement

<details>
<summary>Show 7 effects that apply only in the circumstances shown</summary>

- +6 trade income — only when `port`
- +18 trade income — only when `not port and not hidden_resource inland_trade_centre`
- +24 trade income — only when `not port and hidden_resource inland_trade_centre`
- allows recruiting Spies — only when `requires_gov`
- allows recruiting Assassins — only when `requires_gov`
- Additonal trade bonus due to this being an inland region — only when `not port`
- Additonal trade bonus due to this being an important inland trade centre — only when `hidden_resource inland_trade_centre`

</details>


<details>
<summary>What the shorthands in those conditions stand for (2)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `nobuilding` | `not hidden_resource nobuild` |
| `requires_gov` | `building_present governmentA or building_present governmentB or building_present governmentC or building_present governmentD or not is_player` |

</details>

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->
