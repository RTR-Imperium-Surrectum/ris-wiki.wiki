# Blacksmith (Industry) chain

[← all buildings](/Tarnholm/ris-wiki/wiki/buildings) · [wiki index](/Tarnholm/ris-wiki/wiki/README)

3 levels, each replacing the one before it — you upgrade in place rather than building alongside.

**Blacksmith (Industry) → Armourer (Industry) → Foundry (Industry)**

Pictures are the game's own building art. Where a culture ships none of its own, the game falls back to another culture's, and that is what is shown here.


## Levels at a glance

| | Level | Cost | Build time | Minimum settlement | Upgrades to |
|:-:|---|---:|---:|---|---|
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__blacksmith.png" alt="" width="28"> | Blacksmith (Industry) | 2,500 | 4 | large town | Armourer (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__smiths_workshop.png" alt="" width="28"> | Armourer (Industry) | 4,500 | 8 | city | Foundry (Industry) |
| <img src="https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/icons/roman__foundry.png" alt="" width="28"> | Foundry (Industry) | 9,000 | 10 | large city | — |

Costs in denarii, build time in turns.

## Blacksmith (Industry)

![Blacksmith (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__blacksmith.png)

**A blacksmith provides superior quality weaponry for any troops trained in the settlement. This building can be developed further.**

Starting small-scale, the blacksmith provides superior quality weaponry for any troops trained in the settlement. His skills in metal working are exceptional, far beyond those of ordinary smiths. He is an important man in the community, as good weapons are always valued by men who use them. A Blacksmith who can make a strong sword that won't break in combat is a great asset to his people.

Strategy

Blacksmiths in RIS do not confer weapon or armour bonuses without access to specific resources. Iron is most useful, providing +1 to heavy (melee) attack, +1 light (melee) attack, +1 missile attack and +1 armour. Without local iron, you can build a single 'Iron exports' anywhere in your faction to supply all regions with iron. Besides iron, copper, flax and livestock all give +1 armour as they were used extensively for armourmaking (bronze, linen, leather armour respectively). These do not stack with the iron bonus or each other. Coal does not provide a unit upgrade by itself, but when iron is available too, it increases the heavy attack bonus to +2 - the only way to get that high an upgrade.

Note that you just need the resource in the region, you don't need to build up that resource's specific exploitation chain, just the blacksmith. This building also provides income, increased further when coal or iron are present, or an iron supply has been built. Special attack bonuses (for slingers and ships) come from the port buildings instead (with timber or hemp). The top tier is also where you recruit artillery from, if your faction has access to them.

| | |
|---|---|
| Cost | 2,500 denarii |
| Build time | 4 turns |
| Minimum settlement | large town |
| Upgrades to | Armourer (Industry) |

**What it does**

- -1 population growth _(player only)_
- -2 public order (happiness) _(player only)_

<details>
<summary>Show 6 effects that apply only in the circumstances shown</summary>

- improves simple weapons (1) — only when `iron_building_supply or resource coal`
- improves bladed weapons (1) — only when `iron_building_supply or resource coal`
- improves missile weapons (1) — only when `iron_building_supply or resource coal`
- improves armour (1) — only when `resource flax or resource livestock or copper_building_supply`
- -1 population growth — only when `building_present_min_level smith blacksmith and not is_player`
- -2 public order (happiness) — only when `building_present_min_level smith blacksmith and not is_player`

</details>

## Armourer (Industry)

![Armourer (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__smiths_workshop.png)

**An armourer works closely with a blacksmith, and produces fine armour to match the smith's superior weapons.**

The ancients made even temple doors of brass. The double portico to the Flaminian Circus was erected with brazen capitals as pillars. The Temple of Vesta was covered with a coating of bronze. The capitals of the pillars placed by M. Agrippa in the Pantheon are made of similar metal. Even the opulence of private individuals was wrested to similar purposes - Spurius Carvilius accused Camillus of having brazen doors in his house. Oh for the days of this opulence! Now, our women despise any bath not made of silver. Even our soldiers have sword hilts of chased silver, scabbards jingling with silver chains, and belts inlaid with silver plates. Women wear gold upon their arms, fingers, necks, ears, and hair. Oh, the times!

History

In Etruria metalworking was immensely important: workshops are located within urban areas, and votive objects were almost entirely metal. From the 4th century onwards, production of metal objects increased profusely. Status objects consisted mostly of goods for elite women - mirrors and cistae (metal caskets decorated with mythological scenes). By contrast, in Samnium, where metals were scarcer, metalwork was more limited to militaristic contexts.

Strategy

Blacksmiths in RIS do not confer weapon or armour bonuses without access to specific resources. Iron is most useful, providing +1 to heavy (melee) attack, +1 light (melee) attack, +1 missile attack and +1 armour. Without local iron, you can build a single 'Iron exports' anywhere in your faction to supply all regions. Besides iron, copper, flax and livestock all give +1 armour. Coal does not provide a unit upgrade by itself, but when iron is available too, it increases the heavy attack bonus to +2. This building also provides income, increased when coal or iron are present. Special attack bonuses come from port buildings (with timber or hemp). The top tier is where you recruit artillery from, if your faction has access.

_Wording varies by culture: 8 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 4,500 denarii |
| Build time | 8 turns |
| Minimum settlement | city |
| Upgrades to | Foundry (Industry) |

**What it does**

- -1 population growth _(player only)_
- -3 public order (happiness) _(player only)_

<details>
<summary>Show 6 effects that apply only in the circumstances shown</summary>

- improves simple weapons (1) — only when `iron_building_supply or resource coal`
- improves bladed weapons (1) — only when `iron_building_supply or resource coal`
- improves missile weapons (1) — only when `iron_building_supply or resource coal`
- improves armour (1) — only when `resource flax or resource livestock or copper_building_supply or iron_building_supply`
- -1 population growth — only when `building_present_min_level smith smiths_workshop and not is_player`
- -3 public order (happiness) — only when `building_present_min_level smith smiths_workshop and not is_player`

</details>

**Recruitment** — unlocks 2 units. Which of them you can actually raise depends on your faction, your government and the region, exactly as the game files state it.

- Ballistas (3 experience)
- Lithoboloi (3 experience)

## Foundry (Industry)

![Foundry (Industry)](https://raw.githubusercontent.com/Tarnholm/ris-wiki/main/art/roman__foundry.png)

**The industries of this province are manifold, and well-regulated by you now, O Patres Conscripti. Their wealth shall surely enrich the urbs itself.**

A foundry is the final metalworking development found only in larger cities: a factory where very high quality armour and weaponry can be produced quickly, and in quantity. Any troops trained here will be equipped to the highest standard possible, making them formidable in combat, provided they are well motivated and properly commanded!

Strategy

Blacksmiths in RIS do not confer weapon or armour bonuses without access to specific resources. Iron is most useful, providing +1 to heavy (melee) attack, +1 light (melee) attack, +1 missile attack and +1 armour. Without local iron, you can build a single 'Iron exports' anywhere in your faction to supply all regions. Besides iron, copper, flax and livestock all give +1 armour as they were used for armourmaking (bronze, linen, leather respectively). These do not stack with the iron bonus or each other. Coal does not provide a unit upgrade by itself, but when iron is available too, it increases the heavy attack bonus to +2 - the only way to get that high an upgrade.

Note that you just need the resource in the region, you don't need to build up that resource's exploitation chain, just the blacksmith. This building also provides income, increased when coal or iron are present, or an iron supply has been built. Special attack bonuses (for slingers and ships) come from the port buildings instead (with timber or hemp). The top tier is also where you recruit artillery from, if your faction has access to them.

_Wording varies by culture: 3 versions of this description exist in the game files._

| | |
|---|---|
| Cost | 9,000 denarii |
| Build time | 10 turns |
| Minimum settlement | large city |

**What it does**

- +2 trade income
- -2 population growth _(player only)_
- -4 public order (happiness) _(player only)_

<details>
<summary>Show 10 effects that apply only in the circumstances shown</summary>

- improves simple weapons (1) — only when `iron_building_supply and not resource coal`
- improves simple weapons (1) — only when `not iron_building_supply and resource coal`
- improves simple weapons (2) — only when `iron_building_supply and resource coal`
- improves bladed weapons (1) — only when `iron_building_supply and not resource coal`
- improves bladed weapons (1) — only when `not iron_building_supply and resource coal`
- improves bladed weapons (2) — only when `iron_building_supply and resource coal`
- improves missile weapons (1) — only when `iron_building_supply or resource coal`
- improves armour (1) — only when `resource flax or resource livestock or copper_building_supply or iron_building_supply`
- -2 population growth — only when `building_present_min_level smith foundry and not is_player`
- -4 public order (happiness) — only when `building_present_min_level smith foundry and not is_player`

</details>

**Recruitment** — unlocks 3 units. Which of them you can actually raise depends on your faction, your government and the region, exactly as the game files state it.

- Ballistas (3 experience)
- Large Lithoboloi (3 experience)
- Lithoboloi (3 experience)


<details>
<summary>What the shorthands in those conditions stand for (2)</summary>

These are the mod's own, quoted from the game files unchanged.

| Shorthand | Stands for |
|---|---|
| `copper_building_supply` | `resource copper or hidden_resource copper_supply_built factionwide` |
| `iron_building_supply` | `resource iron or hidden_resource iron_supply_built factionwide` |

</details>

---

<!-- TEAM-NOTES -- everything below this line is kept when the wiki is re-imported -->

## Team notes

*Nothing yet. Click **Edit** above and write below the line -- it will survive the next import.*
